[Volver al indice](Home)

# 7. Anexo A: matriz de vistas por rol

La navegación se genera a partir del rol de la sesión. Un perfil no ve, ni puede alcanzar por dirección directa, las vistas de otro perfil.

| Perfil | Vista | Dirección |
|---|---|---|
| Alumno | Inicio | `#/student/dashboard` |
| Alumno | Notificaciones | `#/student/notifications` |
| Alumno | Tareas y Notas | `#/student/tasks` |
| Alumno | Mis Reportes | `#/student/reports` |
| Alumno | Calendario | `#/student/calendar` |
| Alumno | Configuración | `#/student/settings` |
| Docente | Mis Cátedras | `#/teacher/dashboard` |
| Docente | Gestor de Clases | `#/teacher/classes` |
| Docente | Estudiantes | `#/teacher/students` |
| Docente | Cargar Materiales | `#/teacher/upload` |
| Docente | Gestión de Materiales | `#/teacher/materials` |
| Docente | Bandeja de Correcciones | `#/teacher/corrections` |
| Docente | Correcciones Transcripción | `#/teacher/transcription-corrections` |
| Docente | Glosario | `#/teacher/glossary` |
| Docente | RAG Sandbox | `#/teacher/rag-sandbox` |
| Docente | Analítica | `#/teacher/analytics` |
| Director | Panel Directivo | `#/director/dashboard` |
| Director | SAT por Prompt | `#/director/sat-analytics` |
| Director | Intervenciones | `#/director/interventions` |
| Director | Gestión de Clases | `#/director/classes` |
| Director | Gestión de Materias | `#/director/subjects` |
| Director | Alumnos | `#/director/students` |
| Administrador técnico | Panel Técnico | `#/admin/dashboard` |
| Administrador técnico | Usuarios | `#/admin/users` |
| Administrador técnico | Configuración Técnica | `#/admin/settings` |
| Administrador técnico | Modelo de IA | `#/admin/model-config` |
| Administrador técnico | Retención | `#/admin/retention` |
| Administrador técnico | Gestión de Prompts | `#/admin/prompts` |
| Administrador técnico | Cumplimiento | `#/admin/compliance` |
| Administrador técnico | Archivo en Frío | `#/admin/archive-usage` |

Los perfiles Alumno y Docente agregan el acceso **Guía de inicio**, que abre el recorrido introductorio del rol y no constituye una vista de gestión.

**Fuente:** `frontend/src/components/Sidebar.js` (objeto `NAV`).

