# Arquitectura

## Encuadre

UADE Innova es el dashboard educativo con IA que la Universidad Argentina de la Empresa evalúa para un piloto de una materia con 65 alumnos. Reúne, por materia y por clase, el material que carga el docente (transcripciones, presentaciones, apuntes y bibliografía), lo procesa con un pipeline RAG y lo devuelve en cuatro formas: resumen, mapa conceptual, guion de podcast y asistente conversacional que responde con fuentes. Administra además calendario, entregas, matrículas, intervenciones y métricas de adopción.

El problema que resuelve es la distancia entre lo que se dicta y lo que el alumno puede recuperar después. Una grabación de dos horas no se consulta, una presentación sin índice no se busca y la bibliografía queda fuera del horario de clase. El sistema convierte ese material en fragmentos recuperables, cita el archivo y la clase de origen y deja al docente el control: puede retirar una fuente sin borrarla, corregir una respuesta y verificar una respuesta para que el asistente la reutilice.

## Diagrama de contexto

Los nombres de recursos se derivan en `infra/main.bicep` con `uniqueString(suscripción, entorno, región)`. El token del despliegue compartido es `q47bia47kk3na`; con ese valor resultan los nombres que muestra el diagrama. Azure OpenAI aloja los embeddings `text-embedding-3-small` y un deployment de chat. El chat productivo usa DeepSeek V4 Flash en la cuenta AIServices `aiservices-dashboard` de Azure AI Foundry, que no se crea en el Bicep y se recibe por parámetro.

```mermaid
flowchart LR
    ALU["Alumno"] --> SWA
    DOC["Docente"] --> SWA
    DIR["Director"] --> SWA
    ADM["Admin"] --> SWA

    SWA["stapp-dashboard-q47bia47kk3na<br/>Azure Static Web Apps Free"]
    FUNC["func-dashboard-ingest-q47bia47kk3na<br/>Azure Functions Y1 · Node 20"]
    AOAI["cog-dashboard-q47bia47kk3na<br/>Azure OpenAI"]
    FOUNDRY["aiservices-dashboard<br/>Azure AI Foundry"]
    PC["dashboard-edu-pilot<br/>Pinecone Serverless"]
    ST["stdashboardq47bia47kk3na<br/>Blob · Table · Queue"]
    AI["appi-dashboard-q47bia47kk3na<br/>Application Insights"]
    KV["kv-edu-q47bia47kk3na<br/>Key Vault"]

    SWA -->|"HTTPS · token Bearer"| FUNC
    FUNC -->|"embeddings"| AOAI
    FUNC -->|"chat y reescritura"| FOUNDRY
    FUNC -->|"vectores"| PC
    FUNC -->|"archivos, estado y colas"| ST
    FUNC -->|"eventos y trazas"| AI
    FUNC -->|"secretos por referencia"| KV
```

La Static Web App sirve el SPA sin lógica de negocio. La Function App es el único componente que habla con el modelo, el índice y el almacenamiento; el navegador nunca recibe claves.

## Diagrama de contenedores

El frontend es una SPA de JavaScript sin framework, construida con Vite 5. `main.js` registra las rutas por hash, importa cada página de forma diferida y aplica el guard de rol antes de renderizar. Los servicios están separados por dominio y `api.js` actúa como punto de reexportación; `core.js` centraliza la URL base, el timeout y las cabeceras de correlación.

```mermaid
flowchart TB
    subgraph FE["Frontend · SPA vanilla y Vite"]
        MAIN["main.js<br/>router hash y guard por rol"]
        PAGES["src/pages/student · teacher · director · admin"]
        COMP["src/components<br/>Sidebar · Header · ChatWidget · FileUpload · AudioPlayer"]
        SVC["src/services<br/>core.js · auth.js · rag.api.js · materials.api.js · classes.api.js"]
        MAIN --> PAGES
        PAGES --> COMP
        PAGES --> SVC
    end

    subgraph BE["Backend · Azure Functions"]
        MW["src/middleware<br/>with-auth · with-correlation · with-rate-limit"]
        FN["src/functions por dominio<br/>auth · classes · ingest · rag · corrections · analytics · admin"]
        SRV["src/services<br/>pipeline · parser · ai · vector-store · state-store · storage · rag-ranking"]
        MW --> FN
        FN --> SRV
    end

    SVC -->|"HTTPS /api"| MW
    SRV --> EXT1["Azure OpenAI"]
    SRV --> EXT2["Azure AI Foundry"]
    SRV --> EXT3["Pinecone"]
    SRV --> EXT4["Blob y Table Storage"]
```

El backend es una Function App Node.js 20 en Consumption Y1. Las funciones HTTP se agrupan por dominio (identidad, clases, RAG, correcciones, analítica y administración) y conviven con temporizadores y un blob trigger. Las funciones de negocio pasan por correlación, rate limit y resolución de identidad. Los servicios concentran el pipeline, el parser, los clientes de IA, el acceso a Pinecone y el acceso a Table y Blob Storage.

## Ingesta de material

El recorrido empieza en la pantalla del docente, que elige materia, una o más clases y uno de los cuatro tipos de material. El endpoint valida la sesión, el rol, la matrícula de docente activa, el cupo de carga y el contenido real del archivo por extensión y magic bytes. Si todo pasa, crea la fila en `materials` con estado `pending`, sube el archivo a `class-materials/{subjectId}/{materialId}.{ext}` y deja el estado en `processing` antes de responder 202.

```mermaid
sequenceDiagram
    autonumber
    participant DOC as Docente
    participant UI as UploadMaterials
    participant ING as ingest-material
    participant BLB as Blob class-materials
    participant PRC as process-material
    participant PIPE as pipeline
    participant EMB as Azure OpenAI
    participant PC as Pinecone
    participant DER as Blobs derivados
    participant TBL as Tabla materials

    DOC->>UI: Elige materia, clases y tipo de material
    UI->>ING: POST /api/ingest-material multipart
    ING->>ING: Valida sesión, rol y matrícula docente
    ING->>ING: Verifica cupo, extensión y magic bytes
    ING->>TBL: Alta con estado pending
    ING->>BLB: Sube el archivo a subjectId/materialId.ext
    ING->>TBL: Estado processing
    ING-->>UI: 202 con materialId
    BLB->>PRC: Dispara el blob trigger
    PRC->>PIPE: runPipeline con metadatos del blob
    PIPE->>PIPE: Extrae texto y aplica tope de tokens
    PIPE->>PIPE: Chunking de 512 tokens con 50 de solape
    PIPE->>EMB: Embeddings por lotes de 100 chunks
    EMB-->>PIPE: Vectores de 1536 dimensiones
    PIPE->>PC: Upsert por lotes de 100
    alt transcript o notes
        PIPE->>DER: Resumen en class-summaries y mapa en class-maps
        PIPE->>DER: Guion de podcast en class-audio-scripts
    end
    alt transcript
        PIPE->>DER: Timeline en class-timelines
    end
    PIPE->>TBL: Estado ready con chunkCount
    PIPE->>DER: JSON procesado en processed/materialId.json
    UI->>TBL: Consulta material-status hasta el estado terminal
    Note over PC,DER: Con estado ready, los vectores quedan consultables
    Note over TBL,PC: Un fallo deja estado error con errorMessage
```

El blob trigger `process-material` recupera los metadatos del blob y llama a `runPipeline`. El pipeline extrae el texto, aplica un tope de tokens, divide en fragmentos de 512 tokens con 50 de solape, genera embeddings en lotes de 100 y hace upsert en Pinecone con lotes de 100. Cada vector lleva `subjectId`, `classId`, `classIds`, `materialId`, `materialType`, `materialPriority`, `chunkIndex`, `sourceFilename`, `lectureDate`, `text` y `quarantined: false`. Para transcripciones y apuntes genera en paralelo resumen y mapa conceptual; el guion de podcast se deriva del resumen. Al cerrar, escribe `ready` con `chunkCount` y el JSON en `processed/{materialId}.json`.

Los estados del material son `pending`, `processing`, `ready` y `error`. El retiro de una fuente es ortogonal: `retirementState` vale `activa` o `retirada`, y una fuente retirada deja de citarse sin desaparecer del inventario. Un material borrado durante el proceso no revive: el pipeline descarta el estado final.

## Consulta RAG

El alumno elige el alcance antes de preguntar: toda la materia o una selección de clases. El alcance viaja en `subjectId` y `classIds` y se conserva en cada turno del hilo. El backend no acepta el rol que declara el navegador: resuelve la sesión, el usuario, la matrícula y el consentimiento de IA antes de buscar.

```mermaid
sequenceDiagram
    autonumber
    participant USR as Usuario
    participant CW as ChatWidget
    participant RQ as rag-query
    participant AUTH as Identidad
    participant PC as Pinecone
    participant LLM as AI Foundry
    participant LOG as Logs y telemetría

    USR->>CW: Elige alcance y escribe la pregunta
    CW->>RQ: POST /api/rag-query con subjectId y classIds
    RQ->>AUTH: Valida token, usuario, matrícula y consentimiento
    RQ->>RQ: Reescribe la pregunta con el hilo si es seguimiento
    RQ->>LLM: Genera el embedding de la consulta
    RQ->>PC: Busca respuesta verificada con score mayor a 0.85
    alt Hay respuesta verificada en alcance
        PC-->>RQ: Fragmento verified-answer
        RQ-->>CW: Respuesta del docente con verified true
    else No hay respuesta verificada
        RQ->>PC: Recupera 10 candidatos con filtro de materia y clases
        PC-->>RQ: Fragmentos con metadatos
        RQ->>RQ: Descarta cuarentena, materia ajena, clase fuera de alcance y fuente retirada
        RQ->>RQ: Pondera por tipo, prioridad y pesos de materia
        RQ->>LLM: Genera con el prompt activo y hasta 4 fragmentos
        LLM-->>RQ: Respuesta en streaming
        RQ->>RQ: Marca abstención si falta evidencia o el modelo rechaza
        RQ-->>CW: Eventos metadata, delta y done con fuentes
    end
    RQ->>LOG: Guarda chat-log, SessionMetrics y RAGInteraction
    opt Sin respuesta útil
        RQ->>LOG: Registra la consulta en UnansweredQueries
    end
```

Primero reescribe la pregunta con el historial acotado (hasta 5 turnos y 6000 caracteres) para que un seguimiento sea autónomo. Después intenta el atajo de glosario y el de respuesta verificada: si existe un vector `verified-answer` con score mayor a 0.85 dentro del alcance, responde con ese texto y no llama al modelo. Si no, genera el embedding, recupera 10 candidatos con filtro de materia y clases y aplica descartes por cuarentena, `subjectId` ajeno, clase fuera de alcance y fuente retirada. Luego pondera por tipo de material, prioridad y pesos de la materia, arma un contexto de hasta 4 fragmentos con un máximo de 2 por archivo y genera con el prompt activo.

La verificación es explícita: el backend marca `abstained` cuando no hubo contexto, cuando el modelo rechazó o cuando la respuesta quedó vacía, y devuelve `evidenceCount` y `sources` para que la interfaz muestre la evidencia. El reporte cierra el circuito: guarda el `chat-log` en `chat-logs/{userId}/{subjectId}/{interactionId}.json`, escribe `SessionMetrics`, emite `RAGInteraction` a Application Insights y, si no hubo respuesta útil, registra la consulta en `UnansweredQueries` para que el docente la vea.

## Modelo de datos

| Almacén | Qué guarda | Clave o ruta |
|---|---|---|
| Tabla `materials` | Estado de cada material, tipo, clases, prioridad, `chunkCount` y error | `PartitionKey` subjectId, `RowKey` materialId |
| Tabla `classes` | Configuración de encuentros, temas y materiales asociados | subjectId, classId |
| Tablas `Enrollments`, `UserProfiles`, `UserConsent` | Matrícula, perfil y consentimiento de IA | subjectId o userId |
| Tablas `Users`, `Sessions` | Identidad con hash scrypt y sesiones opacas con vencimiento | userId, token |
| Tablas `Corrections`, `CorrectionsPending`, `Conversations`, `ConversationRatings`, `UnansweredQueries` | Correcciones, hilos guardados, ratings y consultas sin respuesta | subjectId o userId |
| Tablas `SessionMetrics`, `UserEvents`, `Interventions`, `RiskThresholds`, `SubjectWeights` | Telemetría de sesión, eventos, riesgo y pesos por materia | subjectId o userId |
| Blob `class-materials` | Archivo original del docente | `{subjectId}/{materialId}.{ext}` |
| Blob `processed` | Texto extraído, chunks y estado final | `{materialId}.json` |
| Blobs `class-summaries`, `class-maps`, `class-audio-scripts`, `class-audio`, `class-timelines` | Resumen, mapa, guion, audio y timeline por clase | `{subjectId}/{classId}.json` o `.mp3` |
| Blob `chat-logs` | Interacción RAG con pregunta, respuesta, fuentes y tokens | `{userId}/{subjectId}/{interactionId}.json` |
| Blobs `glossary-files`, `compliance`, `vector-snapshots`, `monitor-state`, `deleted` | Glosario, retención, snapshots, estado del monitor y borrados | por materia o por ejecución |
| Pinecone `dashboard-edu-pilot` | Vectores de 1536 dimensiones, métrica cosine | metadata por fragmento |

La tabla es la fuente de verdad operativa; el blob conserva el artefacto y Pinecone solo lo recuperable. Un vector que no cierra contra el registro de `materials` o contra la materia se descarta cuando el registro está disponible, aunque el índice lo devuelva. `processed` sirve además para reprocesar sin pedir el archivo otra vez. El audio se sirve desde `class-audio` y su guion vive en `class-audio-scripts`. Las tablas `Users`, `Sessions`, `UnansweredQueries`, `PromptVersions` y las de quizzes se crean desde el código; el Bicep no las declara.

## Entornos

| Entorno | Recursos | Configuración |
|---|---|---|
| Local | Functions en 7071 con Azurite, Vite en 5173, sin Key Vault | `AZURE_FUNCTIONS_ENVIRONMENT=Development`, identidades mock habilitadas, CORS a `localhost:4280` y `localhost:5173`, secretos en `.env.local` |
| Compartido `uade-dev` | `RG_UADE_INNOVA_DEV` con `func-dashboard-ingest-q47bia47kk3na`, `stapp-dashboard-q47bia47kk3na`, `stdashboardq47bia47kk3na`, `cog-dashboard-q47bia47kk3na`, `kv-edu-q47bia47kk3na` y `appi-dashboard-q47bia47kk3na` | `NODE_ENV=production`, mock deshabilitado, CORS solo al origen del SWA, secretos por referencia a Key Vault con respaldo en app settings mientras falta RBAC |
| Efímero `wt-<slug>` | Function App, SWA y Storage propios dentro del mismo grupo de recursos, con token distinto | Igual configuración que el compartido, pero aislado por `azd env`; comparte el índice Pinecone |

No hay un segundo grupo de recursos de producción: el entorno compartido `uade-dev` es el que opera el piloto. La rama `main` despliega con `deploy-production.yml` sobre esos recursos y `staging.yml` valida la rama `staging` antes de abrir el PR. Cambia el origen de la identidad (mock contra sesión), el de los secretos (archivo contra Key Vault o app settings) y el CORS (localhost contra el dominio del SWA).

## Seguridad y control de acceso

La autenticación es propia y no depende de los roles de EasyAuth. `POST /api/auth/login` valida email y contraseña contra la tabla `Users`; la contraseña se guarda como `salt:hash` de scrypt y se compara con `timingSafeEqual`. El login devuelve un token opaco de 32 bytes que se persiste en `Sessions` con vencimiento de 7 días y se envía como `Authorization: Bearer`. Los intentos están limitados a 5 por minuto y un email inexistente responde igual que una contraseña incorrecta.

Cada endpoint protegido pasa por `withAuth`, que resuelve el token contra `Sessions`, luego el usuario contra `Users` y el alcance contra `Enrollments`. Si el token no existe o venció responde 401; si el usuario está deshabilitado o el rol no es válido responde 403. Los cuatro roles de negocio son `Alumno`, `Docente`, `Director` y `Admin`, y los endpoints declaran cuáles admiten. El guard del frontend solo evita renderizar una pantalla; no autoriza nada. La matrícula se vuelve a verificar en cada consulta y en la ingesta, y el chat exige consentimiento de IA para alumnos.

Las cabeceras de desarrollo son inertes en producción. `x-edu-uid` y `x-mock-role` solo se leen si `AUTH_MOCK_ENABLED=true` o si el entorno es Development; `parseClientPrincipal` no confía en `x-ms-client-principal` salvo que `SWA_PRINCIPAL_TRUSTED=true` o el entorno sea Development, porque la Function App es alcanzable de forma directa. El pipeline de producción envía ambas cabeceras y falla el despliegue si obtienen 200. El módulo de Front Door está comentado en el Bicep y no se despliega; la comprobación de `x-azure-fdid` queda inerte al no definirse `FRONT_DOOR_ID`, así que no debe contarse como control de borde.

Key Vault concentra `PINECONE-API-KEY`, `AZURE-OPENAI-API-KEY`, `AI-FOUNDRY-DEEPSEEK-KEY`, `ALLOWED-USERS-JSON`, `ENTRA-TENANT-ID`, `ENTRA-CLIENT-ID`, `SWA-ROLES-SECRET` y las credenciales de Graph. Las Functions las consumen con referencias `@Microsoft.KeyVault(SecretUri=...)`. Mientras UADE no asigne `Key Vault Secrets User`, los secretos con respaldo plano se inyectan directo para no dejar el servicio sin acceso; esa deuda está declarada y debe cerrarse antes de considerar terminada la postura de secretos. La cuenta AIServices rechaza tokens Bearer, por lo que DeepSeek se autentica con `api-key` y no con identidad administrada. El Blob no admite acceso público, exige TLS 1.2 y el CORS está restringido al origen del SWA. El rate limit se aplica por identidad y por caudal total, y la carga tiene cupo por docente.

## Diagramas exportados

Los cuatro diagramas se exportan a imagen para usarlos fuera de la wiki: presentaciones, informes o el paquete técnico.

| Diagrama | Imagen |
|---|---|
| Contexto | `images/diagrama-contexto.png` |
| Contenedores | `images/diagrama-componentes.png` |
| Ingesta de material | `images/diagrama-ingesta.png` |
| Consulta RAG | `images/diagrama-consulta.png` |

Se regeneran a partir del código de esta página; si se edita un diagrama, se vuelve a exportar para que la imagen y el texto no diverjan.

## Fuentes

- `infra/main.bicep`
- `infra/modules/storage.bicep`
- `infra/modules/functions.bicep`
- `infra/modules/openai.bicep`
- `infra/modules/staticwebapp.bicep`
- `infra/modules/keyvault.bicep`
- `infra/abbreviations.json`
- `backend/src/config.js`
- `backend/src/functions/ingest-material.js`
- `backend/src/functions/process-material.js`
- `backend/src/functions/rag-query.js`
- `backend/src/functions/classes-api.js`
- `backend/src/services/pipeline.js`
- `backend/src/services/ai.js`
- `backend/src/services/auth-utils.js`
- `backend/src/services/sessions-store.js`
- `backend/src/services/users-store.js`
- `backend/src/middleware/with-auth.js`
- `frontend/src/main.js`
- `frontend/src/services/auth.js`
- `frontend/src/components/ChatWidget.js`
- `docs/data-models-backend.md`
- `docs/architecture-backend.md`
- `docs/architecture-review.md`
- `docs/architecture-frontend.md`
- `docs/deployment-guide.md`
- `.github/workflows/deploy-production.yml`
- `AGENTS.md`
