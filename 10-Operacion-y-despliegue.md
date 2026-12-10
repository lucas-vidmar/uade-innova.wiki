# Operación y despliegue

Página para sistemas de UADE: entornos, pipeline, infraestructura como código, configuración, observabilidad, costos y recuperación.

## 1. Entornos y URLs

| Elemento | Valor |
|---|---|
| Suscripción | La suscripción de UADE (identificador en el portal, no se versiona) |
| Resource group | `RG_UADE_INNOVA_DEV` |
| Function App / API | `func-dashboard-ingest-q47bia47kk3na` / `https://func-dashboard-ingest-q47bia47kk3na.azurewebsites.net/api` |
| Static Web App | `stapp-dashboard-q47bia47kk3na` |
| URL pública | `https://agreeable-beach-002ff0c0f.6.azurestaticapps.net` |
| Key Vault | `kv-edu-q47bia47kk3na` |
| Application Insights | `appi-dashboard-q47bia47kk3na` |

Hay un solo conjunto de recursos: `uade-dev` sirve a producción y no existe un resource group aparte.

El workflow de `staging` apunta a los mismos nombres de Function App y Static Web App. No es un entorno aislado, sino una compuerta previa al merge sobre la misma infraestructura.

Los entornos efímeros `wt-<slug>` se crean con `scripts/new-worktree-env.sh` en el mismo resource group y reciben recursos propios; se dan de baja con `scripts/cleanup-worktree-env.sh`. En local, backend en `http://localhost:7071` y frontend en `http://localhost:5173`.

La URL de la SWA sale del secret `SMOKE_SWA_URL`; si falta, cae a `https://stapp-dashboard-q47bia47kk3na.azurestaticapps.net`.

## 2. Despliegue

Un push a `main` dispara `Deploy to Production`; un push a `staging` dispara `Staging`. Ambos admiten `workflow_dispatch`.

| Orden | Job | Qué hace |
|---|---|---|
| 1 | `secrets-check` | Valida secrets y falla cerrado si falta una credencial. |
| 2 | `backend-tests` | Node 22, `npm ci` y `npm test`. |
| 3 | `frontend-tests` | Node 20, `npm ci`, Playwright Chromium y `npm run test:e2e`. |
| 4 | `deploy` | Publica frontend y backend. |
| 5 | `smoke-test` / `health-check` | Espera 30 segundos y ejecuta los probes. |

Backend y frontend corren en paralelo tras `secrets-check`; `deploy` requiere ambos y el smoke requiere `deploy`.

`secrets-check` exige siempre el token de la SWA y `SMOKE_SWA_URL`. Con `SMOKE_AUTH_ENABLED=true` exige la identidad de prueba; con `RAG_CANARY_ENABLED=true`, URL, Front Door ID y un email por rol; con `SMOKE_ALLOWLIST_ENABLED=true`, un email por rol y la identidad no listada; con `SMOKE_BROWSER_CHECK=true`, las contraseñas.

En producción, `deploy` escribe `frontend/.env` con `VITE_API_BASE_URL=https://func-dashboard-ingest-q47bia47kk3na.azurewebsites.net/api`, sube el frontend con `Azure/static-web-apps-deploy@v1`, instala el backend con `npm ci --omit=dev` y lo publica con `Azure/functions-action@v1` y el publish profile. En staging, el frontend se publica igual y el backend usa OIDC con `azure/login@v2` y `azd deploy backend`.

`create-pr` abre un PR de `staging` a `main` si no existe.

El repo no declara duración. El único tiempo fijo es `sleep 30`; el resto depende de Actions, `npm ci` y Chromium.

## 3. Infraestructura con Bicep y azd

`azure.yaml` declara `provider: bicep`, `path: infra`, `module: main` y `resourceGroup: RG_UADE_INNOVA_DEV`. `infra/main.bicep` usa `targetScope = 'resourceGroup'`, sin permisos de suscripción.

```bash
azd env select uade-dev
azd env get-values
azd provision
azd deploy
azd deploy backend
azd deploy frontend
```

`azd provision` crea:

- Log Analytics `PerGB2018` con 30 días de retención y Application Insights asociado.
- Azure OpenAI `S0` con `gpt-4o-mini` (modelo `gpt-4.1-mini`) y `text-embedding-3-small`, más un AIServices para herramientas de desarrollo.
- Storage `Standard_LRS` con contenedores, tablas, colas y lifecycle.
- Key Vault con RBAC, soft delete de 7 días y red en Deny con bypass para servicios de Azure.
- Function App Linux Y1, Node 20, identidad del sistema y escala máxima 10.
- Static Web App Free y dos workbooks; tres alertas, solo si `notificationEmail` tiene valor.

Un cambio se aplica editando `infra/*.bicep` y ejecutando `azd provision` en el entorno autorizado. CI no ejecuta `azd provision`: solo despliega la aplicación.

Desde el portal no se crean ni modifican recursos, SKU, app settings, CORS, lifecycle, alertas ni deployments: todo vive en `infra/*.bicep`. No se ejecuta `azd down` sobre `uade-dev`; la única baja es la de `wt-*`.

Front Door está deshabilitado porque la suscripción no registra `Microsoft.Cdn`; el módulo de presupuesto también está comentado.

## 4. Secretos y configuración

Los secretos viven en `kv-edu-q47bia47kk3na`: `AZURE-OPENAI-API-KEY`, `AI-FOUNDRY-DEEPSEEK-KEY`, `PINECONE-API-KEY`, `AZURE-STORAGE-CONNECTION-STRING`, `AZURE-STORAGE-ACCESS-KEY`, `ALLOWED-USERS-JSON`, `SWA-ROLES-SECRET` y las credenciales de Entra y Graph.

Las app settings de Functions se declaran en `functions.bicep` y en su mayoría usan referencias `@Microsoft.KeyVault(SecretUri=...)`. Mientras `Key Vault Secrets User` siga pendiente, storage y Azure OpenAI se inyectan como valores planos calculados con `listKeys`. No se corrige editando app settings: se corrige asignando el rol.

Las app settings de la SWA (`VITE_*`) son de build y públicas; no llevan secretos.

Precaución con el PUT: app settings se reemplaza completo. Un PUT con un subconjunto borra las demás claves, incluidas las referencias a Key Vault, y deja la app sin storage, OpenAI o Pinecone. Los cambios van por `azd provision`, que aplica el conjunto de Bicep. Si un cambio puntual es inevitable, se lee con `az functionapp config appsettings list` y se reenvía completo.

Los secrets de Actions se rotan en GitHub, nunca en el repo.

## 5. Observabilidad

Application Insights escribe en `log-dashboard-q47bia47kk3na`, con retención de 30 días. La connection string se inyecta en Functions y en la SWA.

| Tabla o evento | Uso |
|---|---|
| `requests` | Latencia y código HTTP por endpoint. |
| `dependencies` | Llamadas a Pinecone, OpenAI, AI Foundry y storage. |
| `RAGInteraction` | `subjectId`, `sourceMix`, `durationMs`, `networkSetupMs`, `ttftMs`, `totalTokens`. |
| `IngestionInteraction` | `materialId`, `status` y `durationMs` de ingesta. |
| `PollingEvent`, `CaudalEvent`, `VectorQuarantineRun` | Sondeo, caudal y cuarentenas. |
| `traces`, `exceptions` | Log de aplicación y errores. |

`withCorrelation` toma `x-correlation-id` o genera un UUID, parsea `traceparent`, lo propaga a las dependencias y devuelve ambos encabezados. En HTTP, `requests` y `customEvents` comparten `operation_Id`; en pipelines asíncronos el nexo es `customDimensions.correlationId`.

```kusto
customEvents
| where name == "RAGInteraction"
| where customDimensions.correlationId == "<id>"
| project timestamp, operation_Id,
          durationMs = todouble(customMeasurements.durationMs)
```

Las uniones con Pinecone están en `docs/kql-correlation-queries.md`. Hay dos workbooks (costo por interacción y percentiles de latencia). Las alertas cubren tokens en 500.000 y 750.000, TTFT P95 sobre 2.000 ms en 15 minutos y más de 50 denegaciones sostenidas.

## 6. Costos

Se factura por consumo:

- Funciones Y1: ejecuciones y GB-segundo; escala a cero e incluye 1.000.000 de ejecuciones mensuales.
- Storage `Standard_LRS`: capacidad, transacciones y movimiento entre tiers.
- Log Analytics: ingesta por GB y retención de 30 días.
- Tokens de Azure OpenAI y de DeepSeek vía AI Foundry.
- Transferencia de la SWA; el tier Free incluye 100 GB mensuales.

Pinecone se contrata fuera de Azure. Los costos se consultan en Cost Management, con alcance de suscripción, y requieren `Cost Management Reader`:

```bash
az ad sp create-for-rbac \
  --name sp-cost-mgmt-dashboard \
  --role "Cost Management Reader" \
  --scope /subscriptions/<identificador-de-la-suscripcion>
```

El dashboard del director usa `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`, `AZURE_TENANT_ID` y `AZURE_SUBSCRIPTION_ID`. Sin ese rol cae al cálculo estimado por tokens. `infra/modules/budget.bicep` define alertas al 50, 80 y 100 por ciento, pero está comentado en `main.bicep`: no hay presupuesto desplegado.

## 7. Runbooks

### Reindexar vectores

```bash
node backend/scripts/reindex-vector-classid.js --dry-run
node backend/scripts/reindex-vector-classid.js
```

El dry-run no escribe. Para un material puntual:

```bash
node backend/scripts/quarantine-reindex-vectors.js --reindex-material <subjectId>:<materialId> --dry-run
node backend/scripts/quarantine-reindex-vectors.js --reindex-material <subjectId>:<materialId>
```

Exit codes del runner de cuarentena: 0 completo, 1 incompleto (reanudar con `--resume`), 2 aborto antes de mutar. El backup queda en `vector-quarantine/`.

### Poner en cuarentena entradas del índice

```bash
node backend/scripts/quarantine-reindex-vectors.js --dry-run
node backend/scripts/quarantine-reindex-vectors.js
node backend/scripts/quarantine-reindex-vectors.js --resume
```

Audita contra `materials`, marca `quarantined: true` en los conflictivos y normaliza el resto. Vía HTTP:

```bash
curl -s -X POST "$FUNC/api/vector-index/quarantine" \
  -H 'Content-Type: application/json' \
  -d '{"subjectId":"<subjectId>","materialIds":["<materialId>"],"reason":"<motivo>"}'
```

Acepta 200 materiales, escanea 20.000 vectores y exige Docente con matrícula, Director o Admin. `GET /api/vector-index?subjectId=<subjectId>` lista los veredictos `ok`, `orphan`, `mismatch` y `metadata-incomplete`.

### Restaurar desde archivo

```bash
AZURE_STORAGE_ACCOUNT_NAME=<cuenta> node scripts/restore-archive.js --prefix <prefijo>
```

Recorre `class-materials` y `processed` e hidrata a Hot los blobs en Archive. Usa `DefaultAzureCredential` (`az login` con `Storage Blob Data Contributor`); puede demorar hasta 15 horas. Para revertir una cuarentena se re-upsertea `vector-quarantine/{runId}.json` sin `quarantined`.

### Purgar datos de prueba

```bash
node backend/scripts/cleanup-test-data.js
node backend/scripts/cleanup-test-data.js --live --yes
node backend/scripts/cleanup-test-data.js --reseed --yes
node backend/scripts/cleanup-test-data.js --verify
```

El primero es dry-run. `--live` elimina artefactos de prueba y `--reseed` siembra las fixtures piloto. Sobre storage piloto se bloquean salvo `ALLOW_CLEANUP_PILOT=true`; con `DRY_RUN=true` quedan en preview. Pinecone requiere `--with-pinecone`.

### Dar de baja un entorno efímero

```bash
./scripts/cleanup-worktree-env.sh --list
./scripts/cleanup-worktree-env.sh <slug>
./scripts/cleanup-worktree-env.sh --all
```

Selecciona `wt-<slug>`, pide confirmación (se omite con `--yes`) y ejecuta `azd down --force --purge`. Rehúsa purgar `uade-dev` y vuelve a ese entorno.

### Detectar un material detenido

```bash
curl -s "$FUNC/api/material-status?subjectId=<subjectId>&materialIds=<id1>,<id2>"
```

La respuesta trae `status` y `updatedAt`. Un material en `processing` o `pending` con `updatedAt` viejo está detenido. Para reencolarlo:

```bash
curl -s -X POST "$FUNC/api/materials/<materialId>/reprocess?subjectId=<subjectId>"
```

Exige Docente o Director, borra vectores y blob procesado, re-sube el archivo y lo deja en `pending`. En desarrollo, `node scripts/retrigger-processing.js` toca todos los blobs con subcarpeta; no usar contra producción.

## 8. Verificación posterior a un despliegue

| Verificación | Resultado esperado |
|---|---|
| `GET /api/hello` | 200, 401 o 403; 401 o 403 prueban que el host responde. |
| `GET` a la URL de la SWA | 200. Solo en producción. |
| `x-mock-role` y `x-edu-uid` sobre `/api/manage/users` | Distinto de 200. Un 200 indica mock activo. |
| `x-edu-uid` sobre `/api/class-views` | Distinto de 200. |
| `smoke-prod-application-state.js` | `/.auth/me` 200 con `clientPrincipal`; `/.auth/login/aad` redirige a `login.microsoftonline.com`; raíz 200 con `id="app"` y entry point JS. |
| `canary-rag-source-isolation.js` | Cada fuente pertenece al `subjectId` y a las clases pedidas; `sources[]` vacío falla. |
| `smoke-allowlist-identities.js` | Cada rol obtiene 200 con rol y scope esperados; la identidad no listada obtiene 403 `ACCESS_DENIED`. |

Los checks de navegador verifican `data-app-state="authenticated"` y el hash `#/{role}/dashboard`; los no habilitados imprimen `SKIP`.

## 9. Problemas frecuentes

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| Falla `secrets-check` | Secret faltante o bandera sin credenciales. | Cargar el secret del log. |
| `/api/hello` 5xx | Host caído o app setting ausente. | Ver `exceptions` y `requests`; `az functionapp logs tail -n func-dashboard-ingest-q47bia47kk3na -g RG_UADE_INNOVA_DEV`. |
| Login sin identidad | EasyAuth sin `clientPrincipal` o allowlist sin resolver. | Ver `/.auth/me`, `ALLOWED-USERS-JSON` y el rol `Key Vault Secrets User`. |
| 403 `ACCESS_DENIED` masivo | Allowlist vacía o email distinto. | Revisar el secret; falla cerrada. |
| RAG con fuentes de otra materia | Vectores sin cuarentena. | Dry-run y run live de cuarentena; luego canary. |
| Material en `processing` | Trigger no ejecutado o pipeline abortado. | `material-status` y reproceso. |
| Deploy backend 401 en Kudu | Autenticación básica deshabilitada. | `scm` y `ftp` en `allow: true` desde Bicep. |
| Costos sin datos | Falta `Cost Management Reader`. | Asignar el rol y revisar `AZURE_CLIENT_*`. |

## Fuentes

- `.github/workflows/deploy-production.yml`
- `.github/workflows/staging.yml`
- `azure.yaml`
- `infra/main.bicep`
- `infra/modules/functions.bicep`
- `infra/modules/keyvault.bicep`
- `infra/modules/budget.bicep`
- `docs/deployment-guide.md`
- `docs/secrets-inventory.md`
- `docs/azure-cost-setup.md`
- `docs/correlation-middleware.md`
- `docs/kql-correlation-queries.md`
- `docs/quarantine-reindex-runbook.md`
- `docs/cleanup-reseed-procedure.md`
- `docs/reindex-vector-classid-migration.md`
- `backend/scripts/reindex-vector-classid.js`
- `backend/scripts/quarantine-reindex-vectors.js`
- `backend/scripts/cleanup-test-data.js`
- `backend/src/functions/vector-index-api.js`
- `backend/src/functions/classes-api.js`
- `scripts/restore-archive.js`
- `scripts/retrigger-processing.js`
- `scripts/cleanup-worktree-env.sh`
- `README.md`
- `AGENTS.md`
