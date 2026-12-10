# UADE Innova

Dashboard educativo inteligente con IA. Proyecto desarrollado para la Distinción Presidencial UADE: una plataforma web que reúne el material de cada materia, lo procesa con inteligencia artificial y lo devuelve al alumnado como resumen, mapa conceptual, podcast, autoevaluación y asistente con fuentes verificables.

Esta wiki documenta el producto, su arquitectura y su operación. Está escrita para dos lectores: quien tiene que usarlo y presentarlo, y quien tiene que sostenerlo después de la transferencia.

| Dato | Valor |
|---|---|
| Repositorio | [lucas-vidmar/uade-innova](https://github.com/lucas-vidmar/uade-innova) |
| Entorno de producción | `https://agreeable-beach-002ff0c0f.6.azurestaticapps.net` |
| Frontend | JavaScript con Vite sobre Azure Static Web Apps |
| Backend | Node sobre Azure Functions, consumo Y1 |
| Modelos | Azure AI Foundry (chat) y OpenAI `text-embedding-3-small` (embeddings) |
| Índice vectorial | Pinecone |
| Almacenamiento | Azure Storage (blobs y tablas) |
| Observabilidad | Application Insights y Log Analytics |

## Cómo está organizada

| Sección | Qué contiene |
|---|---|
| [Acceso y sesión](01-Acceso-y-sesion) | Ingreso, duración de la sesión, contraseña, navegación y contexto de materia. Común a los cuatro perfiles. |
| [Rol Alumno](02-Rol-Alumno) | Las ocho vistas del alumnado, con capturas, reglas y recorridos. |
| [Rol Docente](03-Rol-Docente) | Las doce vistas de la cátedra: clases, materiales, correcciones, glosario, banco de pruebas y analítica. |
| [Rol Director](04-Rol-Director) | Panel institucional, intervenciones tempranas, materias, alumnos y satisfacción por versión. |
| [Rol Administrador técnico](05-Rol-Administrador-tecnico) | Costos, índice, usuarios, modelo, prompts, retención y cumplimiento. |
| [Reglas funcionales](06-Reglas-funcionales) | Las reglas transversales: identidad, publicación, integridad del índice, asistente, evidencias, métricas y retención. |
| [Matriz de vistas](07-Matriz-de-vistas) | Qué vista y qué dirección corresponde a cada perfil. |
| [Glosario](08-Glosario) | Los términos del producto, con el significado que tienen en la plataforma. |
| [Arquitectura](09-Arquitectura) | Diagramas de contexto, componentes, ingesta y consulta. Dónde vive cada dato. |
| [Operación y despliegue](10-Operacion-y-despliegue) | Entornos, CI/CD, secretos, observabilidad, costos y runbooks. |
| [Desarrollo local](11-Desarrollo-local) | Cómo levantar el proyecto, correr las pruebas y agregar una vista o un endpoint. |
| [Límites y transferencia](12-Limites-y-transferencia) | Qué queda pendiente, cómo probar el sistema y dónde registrar las observaciones. |

## Los cuatro perfiles

| Perfil | Responsabilidad | Alcance de lectura |
|---|---|---|
| Alumno | Consume el material publicado, consulta al asistente y gestiona sus entregas. | Sus materias con inscripción activa. |
| Docente | Carga el material, revisa los derivados, publica y atiende los reportes de calidad. | Las materias donde figura inscripto como docente. |
| Director | Observa la adopción y el riesgo académico, y administra materias y matrícula. | Todas las materias de la institución. |
| Administrador técnico | Opera cuentas, modelo, prompts, retención y costos. | Configuración global. |

## Estado de la entrega

El prototipo está completo y desplegado: las cuatro vistas de rol funcionan sobre datos de prueba, el pipeline de ingesta procesa materiales y el asistente responde con fuentes citadas. Lo que queda pendiente es la transferencia operativa, detallada en [Límites y transferencia](12-Limites-y-transferencia): designación de la cuenta de GitHub, conexión del proveedor de identidad institucional, dominio propio y traslado del índice vectorial si el uso se escala.

## Aviso sobre los datos

El entorno no contiene una cursada real: las cuentas, materias y materiales son de prueba. Cuatro indicadores de la interfaz son valores fijos de la maqueta y no provienen de ningún sistema académico; están identificados en [Reglas funcionales](06-Reglas-funcionales#69-valores-de-maqueta-que-no-son-datos).
