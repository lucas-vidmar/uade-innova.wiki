# Desarrollo local

Cómo levantar el dashboard en una máquina de trabajo, qué exige el entorno y dónde vive cada pieza del código, sobre la rama `main` de `lucas-vidmar/uade-innova`.

## Requisitos

| Herramienta | Versión | Para qué |
|---|---|---|
| Node.js | >= 20.0.0 | Runtime de frontend y backend (`engines` de `backend/package.json`) |
| Azure Functions Core Tools | 4.x | Ejecutar Functions en local (`func start`) |
| Azure Developer CLI (`azd`) | última | Provisionar y desplegar infraestructura |
| Azurite | última | Emulador de Azure Storage en local (viene como devDependency del backend) |
| Azure CLI (`az`) | última | Leer secretos de Key Vault y autenticarse |
| GitHub CLI (`gh`) | última | Consultar Issues del repositorio |
| Playwright | última | Suite E2E (se instala con el frontend) |

Playwright descarga Chromium en el `postinstall` del frontend. La suite completa requiere autorización explícita (ver Convenciones de trabajo).

## Primer arranque

1. Instalar dependencias por separado: no hay workspace en la raíz.

```bash
git clone https://github.com/lucas-vidmar/uade-innova
cd uade-innova
cd backend && npm install
cd ../frontend && npm install
```

2. Preparar variables de entorno. El template canónico es `.env.local.template` en la raíz.

```bash
cd ..                       # volver a la raíz
cp .env.local.template .env.local
azd provision
azd env get-values > .env.local
```

Los valores que salen de `azd` son `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_CHAT_DEPLOYMENT`, `AZURE_OPENAI_EMBEDDING_DEPLOYMENT`, `AZURE_STORAGE_ACCOUNT_NAME`, `APPLICATIONINSIGHTS_CONNECTION_STRING` y `AZURE_KEY_VAULT_URI`. Quedan marcados `[MANUAL]` y hay que completarlos a mano: `AZURE_OPENAI_API_KEY`, `PINECONE_API_KEY`, `PINECONE_ENVIRONMENT`, `AZURE_STORAGE_CONNECTION_STRING` y `AZURE_TENANT_ID`. `AZURE_CLIENT_ID` se deja vacío para que `DefaultAzureCredential` use la sesión de `az login`.

Alternativa automática: `./scripts/bootstrap-local-secrets.sh --vault <kv-edu-*>`. Lee cinco secretos con `az keyvault secret show` y escribe `.env.local` en la raíz más `backend/local.settings.json`. Si `backend/local.settings.json` ya existe, lo conserva.

3. Configurar el backend. Azure Functions lee `backend/local.settings.json`, no el `.env.local` de la raíz.

```bash
cd backend
cp local.settings.json.template local.settings.json   # si no lo generó el script del paso 2
npm run azurite    # terminal 1: emulador de Storage (.azurite)
npm start          # terminal 2: func start
```

`local.settings.json` trae `AzureWebJobsStorage=UseDevelopmentStorage=true`, así que Azurite tiene que estar corriendo antes de `npm start`. El backend queda en `http://localhost:7071/api`; el health check es `GET http://localhost:7071/api/hello`.

4. Levantar el frontend.

```bash
cd ../frontend
npm run dev        # Vite en http://localhost:5173
```

En `localhost`, `frontend/src/services/core.js` usa por defecto `http://localhost:7071/api` como base de API, de modo que no hace falta archivo de entorno para apuntar al backend local. Vite solo lee archivos `.env*` dentro de `frontend/`, por lo que el `VITE_API_BASE_URL` del template en la raíz no lo consume: si hace falta otro valor, crear `frontend/.env.local`. Los orígenes permitidos por CORS en el template ya cubren `http://localhost:5173` (Vite) y `http://localhost:4280` (SWA CLI, `npm start` en frontend).

## Estructura del código

```text
frontend/src/
├── main.js              # Shell de la app y router por hash: ROUTES, SECTION_ROUTES, guard por rol
├── diagnostic.js        # Log de configuración en modo DEV
├── components/          # Piezas reutilizables: Sidebar (NAV por rol), ChatWidget, Header, Dialog, Toast...
├── pages/
│   ├── student/         # Vistas del alumno; cada archivo exporta renderX(container)
│   ├── teacher/         # Vistas del docente
│   ├── director/        # Vistas del directivo
│   └── admin/           # Vistas de administración técnica
├── services/            # core.js (cliente HTTP), api.js (hub), *.api.js (un dominio por archivo),
│                        # auth, theme, onboarding, notification-stream, mocks/
└── styles/              # design-system.css, components.css, pages.css, globals.css

backend/src/
├── index.js             # Entry point: importa cada módulo de functions (así se registran las rutas)
├── config.js            # Defaults de tablas y configuración, leídos de process.env
├── functions/           # Un archivo por endpoint con app.http(...); subcarpetas corrections/,
│                        # corrections-transcription/ y glossary/ agrupan endpoints relacionados
├── middleware/          # with-auth, with-correlation, with-rate-limit, with-access-trace
├── services/            # Lógica de dominio y stores de tablas
├── prompts/             # Prompts versionados (v1-baseline.md, v2-empathetic.md)
└── test-utils/          # Helpers compartidos por las pruebas
```

## Pruebas

Backend, con el runner nativo de Node:

```bash
cd backend && npm test
```

El script ejecuta `node --experimental-test-module-mocks --test "src/**/*.test.js" "scripts/**/*.test.js"`. Medición de referencia en esta máquina: 1557 pruebas, 11 suites, 0 fallos, 10901 ms de suite y 11,09 s de pared. Las pruebas viven junto a cada módulo y mockean `@azure/functions` para capturar los handlers sin levantar el host.

Frontend y E2E, con Playwright:

```bash
cd frontend && npm run test:e2e
```

`frontend/playwright.config.js` fija `testDir: './tests'`, timeout de 30 s, `baseURL: http://localhost:3000` y un `webServer` que corre `npm run dev -- --host localhost --port 3000` con `reuseExistingServer: true`. Hay 70 archivos `*.spec.js`.

Limitaciones conocidas al correrlas en local:

- 31 de los 70 specs declaran `test.use({ channel: 'chrome' })`: requieren Google Chrome instalado en el sistema, no alcanza el Chromium que baja el `postinstall`. Si falta, el spec falla al iniciar el navegador.
- El puerto 3000 es fijo. Si está ocupado, el `webServer` falla; y con `reuseExistingServer` Playwright puede engancharse a un servidor ajeno.
- 67 de los 70 specs interceptan la red con `page.route`, así que no necesitan el backend levantado. Los tres restantes esperan un backend real.
- La suite no corre contra `npm run dev` del puerto 5173: Playwright levanta su propia instancia en 3000.

## Convenciones de trabajo

`AGENTS.md` fija las reglas del repositorio.

- **Commits:** se permiten localmente, en español o inglés, con prefijos `feat:`, `fix:`, `docs:`, `refactor:` o `test:`.
- **Push, merge y PR:** el agente no los ejecuta. Entrega el commit local con SHA, archivos, pruebas y riesgos, y pide autorización humana indicando rama, commit y destino. Nunca se ejecuta `azd down`.
- **Tracking:** la única fuente de verdad es GitHub Issues del repositorio (`gh issue list`, `gh issue view`). Está prohibido crear o mantener réplicas locales de épicas, stories o walkthroughs en archivos `.md`.
- **Playwright:** prohibido por defecto, tanto MCP como CLI o scripts `*.spec.js`. La excepción es una autorización expresa del usuario para un caso puntual; la verificación habitual de UI se hace con el navegador embebido de Orca contra `http://localhost:5173`.
- **Secretos:** `backend/local.settings.json` y `.env.local` están gitignoreados y no se commitean. Revisar `git status` antes de commitear.
- **Infraestructura:** todo recurso de Azure se declara en `infra/*.bicep`; no se crean recursos a mano en el portal.
- **Despliegue:** no se despliega al entorno compartido desde un worktree paralelo. La verificación por defecto es local.

## Cómo agregar una vista nueva o un endpoint nuevo

Vista nueva:

1. `frontend/src/pages/teacher/MiVista.js`: exportar `renderMiVista(container)`, que arma el HTML y devuelve el contenido del contenedor que recibe el router.
2. `frontend/src/main.js`: agregar la ruta en `ROUTES`, por ejemplo `'/teacher/mi-vista': () => import('./pages/teacher/MiVista.js').then(m => m.renderMiVista)`.
3. `frontend/src/components/Sidebar.js`: agregar el ítem en `NAV.teacher` con `id`, `icon`, `label` y `path: '#/teacher/mi-vista'`.
4. `frontend/src/services/`: si consume datos nuevos, crear `<dominio>.api.js` y registrarlo en `frontend/src/services/api.js`, importando las funciones y sumándolas al objeto `api`.
5. `frontend/tests/`: agregar el spec E2E correspondiente.

Endpoint nuevo:

1. `backend/src/functions/mi-endpoint.js`: declarar con `app.http('mi-endpoint', { methods, authLevel, handler })`, envolviendo el handler con `withCorrelation(withAuth(...))` como en `hello.js`.
2. `backend/src/index.js`: agregar el `import './functions/mi-endpoint.js'`. Sin ese import el módulo existe y sus pruebas pasan, pero el host nunca registra la ruta y responde 404; `backend/src/functions-registration.test.js` falla si se olvida.
3. `backend/src/functions/mi-endpoint.test.js`: prueba con `node:test` mockeando `@azure/functions` para capturar el handler.
4. Si hay lógica reutilizable, va en `backend/src/services/` con su propio `*.test.js`.

## Errores frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| `func start` falla o las tablas no responden | Azurite no está corriendo y `AzureWebJobsStorage=UseDevelopmentStorage=true` | `cd backend && npm run azurite` en otra terminal |
| `403 Forbidden - Invalid Front Door ID` | `validateFrontDoorId` exige el header `x-azure-fdid` cuando `AZURE_FUNCTIONS_ENVIRONMENT` o `NODE_ENV` no valen exactamente `Development` (mayúscula inicial) y hay un `FRONT_DOOR_ID` configurado | Dejar `FRONT_DOOR_ID` vacío en local o fijar `NODE_ENV=Development` |
| `401 INVALID_SESSION` o redirección al login | No hay sesión válida contra la tabla `Sessions` | En dev el mock de auth está activo; elegir un rol demo en la UI para trabajar sin backend de identidad |
| El frontend pega contra el backend desplegado | `vite.config.js` proxya `/api` a `func-dashboard-ingest-q47bia47kk3na.azurewebsites.net`, así que las rutas relativas salen a Azure | Confirmar que la base es `http://localhost:7071/api` (default en localhost) o fijarla en `frontend/.env.local` |
| El endpoint nuevo responde 404 | Falta el import en `backend/src/index.js` | Agregarlo; la prueba de registro lo verifica |
| Playwright no encuentra el navegador | Specs con `channel: 'chrome'` y Chrome no instalado | Instalar Google Chrome o excluir esos specs |
| `webServer` no arranca en E2E | Puerto 3000 ocupado o un servidor ajeno escuchando | Liberar el puerto 3000 antes de correr la suite |
| Cambios de `VITE_*` no impactan | Vite solo lee `.env*` dentro de `frontend/`, no el `.env.local` de la raíz | Crear `frontend/.env.local` y reiniciar `npm run dev` |

## Fuentes

- `.env.local.template`
- `AGENTS.md`
- `README.md`
- `docs/development-guide.md`
- `docs/index.md`
- `docs/source-tree-analysis.md`
- `backend/package.json`
- `backend/local.settings.json.template`
- `backend/src/index.js`
- `backend/src/config.js`
- `backend/src/functions/hello.js`
- `backend/src/functions-registration.test.js`
- `backend/src/services/auth-utils.js`
- `frontend/package.json`
- `frontend/playwright.config.js`
- `frontend/vite.config.js`
- `frontend/swa-cli.config.json`
- `frontend/src/main.js`
- `frontend/src/components/Sidebar.js`
- `frontend/src/services/core.js`
- `frontend/src/services/api.js`
- `frontend/src/services/auth.js`
- `scripts/bootstrap-local-secrets.sh`
