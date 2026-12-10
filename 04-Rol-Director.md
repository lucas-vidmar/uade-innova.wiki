# Rol Director

[Volver al indice](Home) | [Glosario](08-Glosario)

El rol Director observa la plataforma en clave institucional: adopción, uso del asistente, producción docente y riesgo académico agregado. Opera sobre el catálogo de materias, la composición de sus equipos docentes, la matrícula y el seguimiento de estudiantes en riesgo. No administra cuentas, credenciales ni configuración del modelo: esas tareas son del Admin Técnico y sus rutas no son accesibles desde este rol. El alcance de lectura es transversal a las materias; algunas operaciones (umbrales de riesgo, clases, SAT) se resuelven sobre la materia activa elegida en el selector superior.

## Vistas del rol

### Panel Directivo

**Propósito.** Concentrar en una pantalla el estado de adopción, el volumen de uso y el riesgo académico de la institución.

**Qué muestra.** La tarjeta Tasa Fallo Seguro: interacciones del asistente completadas sin bloqueos de seguridad ni fallos categorizados, ventana de 30 días, estado (Saludable, En observación o Crítico) y variación 7 contra 30 días. Cuatro indicadores: usuarios activos del día, clases cargadas, clases procesadas (con criterio declarado y aviso si el servidor no informa el conteo) y adopción global. Visualización de clases (clases vistas, alumnos que vieron y su cociente), gráfico de interacciones con ventanas de 7, 15, 30 y 60 días, carga de materiales por docente, usuarios activos semanales por materia y alertas tempranas por nivel de riesgo y tramos de asistencia.

![Tablero directivo con los indicadores de la unidad.](images/director-01-tablero.jpg)

![Actividad de la unidad y materiales cargados por docente.](images/director-02-actividad.jpg)



**Acciones disponibles.** Cambiar la ventana del gráfico, ordenar la tabla de docentes, abrir el detalle del cálculo de riesgo, ir a Intervenciones y Cumplimiento, exportar en CSV o PDF.

**Reglas y estados.** Es agregada y anonimizada: no expone datos personales. Si una fuente falla, el panel se muestra igual con los datos disponibles. La exportación en PDF descarga un informe HTML imprimible.

**Resultado esperado.** Un diagnóstico rápido del piloto y el punto de partida para intervenir.

### SAT por Prompt

**Propósito.** Comparar la satisfacción de las respuestas del asistente entre versiones de prompt.

**Qué muestra.** Filtros de materia activa, ventana de 7, 14 o 30 días y clase opcional. Tres indicadores: total de calificaciones, cantidad de versiones y SAT global. Una tabla por versión con calificaciones, positivas, SAT Score y barra de proporción. La columna Ganador distingue Ganador, Empate o Insuficiente.

![Satisfaccion comparada entre versiones del asistente.](images/director-07-sat.jpg)



**Acciones disponibles.** Elegir la ventana, seleccionar una clase y presionar Filtrar para recalcular la tabla.

**Reglas y estados.** Requiere materia activa; sin ella informa que no hay materias vinculadas. El acceso es para Docente y Director. El servidor solo admite ventanas de 7, 14 y 30 días: otro valor se resuelve en 30. El SAT Score es la proporción de calificaciones positivas sobre el total calificado. Sin calificaciones, la tabla queda vacía con un mensaje.

**Resultado esperado.** Identificación de la versión con mejor satisfacción y de si la diferencia es concluyente o insuficiente.

### Intervenciones

**Propósito.** Gestionar el seguimiento de los estudiantes que el cálculo de riesgo marca como casos que requieren atención.

**Qué muestra.** La cantidad de estudiantes que requieren atención y una tabla con identificador, nivel de riesgo (Alto, Medio, Bajo), puntaje, motivo, estado (Asignado, Contactado, Resuelto) y fecha de creación.

![Estudiantes en riesgo y seguimiento de cada intervención.](images/director-04-intervenciones.jpg)



**Acciones disponibles.** Recalcular, que vuelve a computar el riesgo de todas las materias. Consultar el detalle del cálculo. Configurar umbrales. Filtrar por estado y por nivel. Abrir el detalle de cada fila y, desde allí, cambiar el estado con nota opcional y consultar el historial.

**Reglas y estados.** Solo los niveles medio y alto generan intervención; el bajo no se registra. Los cambios de umbral no recalculan solos: se aplican en el próximo cálculo. La configuración valida rangos y el orden bajo, medio y alto; un valor inválido bloquea el guardado con el detalle del error.

**Resultado esperado.** Un registro de seguimiento con estado y trazabilidad de cada transición.

### Gestión de Clases

**Propósito.** Administrar el listado de encuentros de la materia activa y el estado de sus contenidos derivados.

**Qué muestra.** La cantidad de alumnos asignados y un directorio de clases con identificador, título y estado de publicación (Borrador, Pendiente de aval, Publicado), fecha, cantidad de archivos, etiquetas y accesos a Resumen IA, Podcast y Timeline.

![Estado de las clases de la unidad, en modo auditoría.](images/director-08-clases.jpg)



**Acciones disponibles.** Crear una clase con título, fecha y temas. Editar en línea título y fecha. Administrar etiquetas. Curar los hit points del timeline: conservar o descartar los detectados, editar etiqueta y segundo, agregar manuales. Abrir el resumen o el audio para revisión. Eliminar una clase. Ir a la gestión de alumnos.

**Reglas y estados.** Sin materia activa no hay directorio y se ofrece ir a Gestión de Materias. No se puede eliminar una clase con materiales asociados. Los cambios en línea se guardan al confirmar y se avisan.

**Resultado esperado.** Una estructura de cursada coherente con los materiales y con el estado de publicación.

### Editor de Clase

**Propósito.** Revisar, editar y avalar el resumen, el mapa conceptual y el guion del podcast antes de que el alumnado los vea.

**Qué muestra.** Título, fecha y estado de la clase. Un panel con el estado actual, quién y cuándo lo cambió, el motivo y el estado de cada derivado. Tres pestañas (Resumen, Mapa Conceptual, Podcast) con control de visibilidad y acción de regeneración.

![Editor del encuentro: estado de publicación y derivados.](images/docente-05-editor-clase.jpg)



**Acciones disponibles.** Editar contenido. Alternar la visibilidad por derivado. Enviar a revisión. Pasar a borrador. Guardar cambios. Aprobar y publicar. Reenviar el aviso cuando ya está publicada. Registrar un motivo del cambio.

**Reglas y estados.** Borrador y Pendiente de aval no son visibles para el alumnado; Publicado sí es visible para los alumnos de la unidad. Volver regresa a Gestión de Clases.

**Resultado esperado.** Contenidos publicados con registro de autor, fecha y motivo del cambio.

### Gestión de Materias

**Propósito.** Mantener el catálogo de materias, sus profesores responsables y el acceso a la matrícula.

**Qué muestra.** El total de materias activas y columnas de identificador, nombre con comentario corto, profesores asignados, cantidad de alumnos inscriptos y acciones. Incluye buscador, filtros por columna (con y sin profesor), ordenamiento y paginación de ocho por página.

![Directorio de materias con profesores y matricula.](images/director-05-materias.jpg)



**Acciones disponibles.** Crear una materia con nombre y comentario; el identificador se genera desde el nombre. Editar en línea nombre y comentario. Agregar y quitar profesores. Abrir la gestión de alumnos de una materia. Eliminar con confirmación.

**Reglas y estados.** Asignar un profesor actualiza las clases de la materia y crea su matrícula docente activa; quitarlo elimina esa matrícula. Si la materia tiene clases o materiales, la eliminación exige una segunda confirmación en cascada, que borra también vectores de búsqueda y resúmenes y es irreversible. Una materia nueva queda activa.

**Resultado esperado.** Un catálogo consistente entre oferta, equipo docente y matrícula.

### Alumnos

**Propósito.** Inscribir y desinscribir alumnos en cada materia desde una única matriz.

**Qué muestra.** Alumnos en filas y materias en columnas, con la cantidad de inscriptos por materia en el encabezado. Incluye buscador por nombre, email o legajo y un modo de foco sobre una materia.

![Matriz de alumnos por materia.](images/director-06-alumnos.jpg)



**Acciones disponibles.** Marcar o desmarcar la casilla de una materia para inscribir o quitar al alumno. Buscar. Quitar el foco para ver todas las columnas.

**Reglas y estados.** Cada cambio crea o elimina una matrícula activa y se confirma con un aviso que nombra al alumno. Si la materia del acceso directo ya no existe, el foco se descarta. Sin resultados, la tabla muestra un mensaje.

**Resultado esperado.** Matrícula actualizada y coherente con el acceso que tendrá cada alumno.

### Cumplimiento Normativo

**Propósito.** Presentar evidencia de las políticas de retención y disposición de datos aplicadas al almacenamiento.

**Qué muestra.** La fecha de la última evaluación y un aviso cuando la política no está configurada. Una tabla de reglas con nombre, estado (Activa o Inactiva), acción (Eliminación o Archivar), días de retención y prefijos alcanzados. Agrega la fila de Soft Delete con sus días de gracia.

![Evidencia de las políticas de retencion aplicadas.](images/director-09-cumplimiento.jpg)



**Acciones disponibles.** Exportar la evidencia en CSV o en JSON.

**Reglas y estados.** Se accede desde el enlace del Panel Directivo, no desde el menú lateral. Sin política configurada, se informan los valores por defecto de Azure Storage y se advierte esa condición. La exportación incluye solo metadatos de configuración, sin información personal ni claves.

**Resultado esperado.** Un registro descargable para auditoría o pedidos formales.

## Recorridos típicos

1. **Lectura semanal del panel.** Ingresar con email institucional y contraseña. Abrir Panel Directivo. Revisar Tasa Fallo Seguro, usuarios activos, clases procesadas y adopción. Leer la tabla de alertas tempranas. Abrir Intervenciones desde el enlace de esa tarjeta.
2. **Seguimiento de un caso.** Entrar a Intervenciones. Filtrar por riesgo alto. Abrir Detalle en la fila del estudiante. Registrar el cambio de estado con una nota. Verificar el historial. Volver a la lista y recalcular si hubo cambios de umbral.
3. **Ajuste de umbrales.** Seleccionar la materia en el selector superior. Abrir Intervenciones. Presionar Configurar umbrales. Revisar días de inactividad, mínimo de consultas y asistencia mínima. Guardar y confirmar el aviso. Recalcular para aplicar.
4. **Alta de materia con equipo y matrícula.** Abrir Gestión de Materias. Crear la materia. Agregar profesores. Abrir Gestionar en la columna de alumnos. Inscribir a los alumnos. Volver a Gestión de Clases y crear el primer encuentro.

## Reglas funcionales del rol

- **Lectura institucional, operación por materia.** El panel y las intervenciones reúnen datos de todas las materias. Los umbrales se guardan para la materia activa; sin configuración propia hereda los valores por defecto.
- **Agregación sin datos personales.** El panel y la tabla de alertas no muestran identidad de estudiantes; las exportaciones declaran no contener información personal identificable.
- **Riesgo aditivo.** Inactividad (hasta 8 puntos), consultas (hasta 4) y asistencia (+3). Alto desde 7, medio entre 4 y 6, bajo por debajo de 4. Sin actividad registrada se asignan 8 puntos.
- **Solo lo no resuelto es riesgo vigente.** El resumen de alertas excluye las intervenciones resueltas.
- **Adopción con base real.** Usuarios activos únicos sobre matrículas activas, con tope de 100 por ciento. Sin base de matrícula el valor es cero; no se estima una cohorte.
- **Clases procesadas con criterio explícito.** Cuenta la clase con al menos una síntesis o un mapa avalado; con material pero sin derivado avalado cuenta como cargada. Las clases sin dato suficiente se informan aparte.
- **Exportaciones con formato fijo.** Panel: CSV o informe HTML imprimible. Cumplimiento: CSV o JSON. Otro formato es rechazado por el servidor.
- **Eliminación en cascada irreversible.** Borrar una materia con clases o materiales exige confirmación adicional y elimina también vectores de búsqueda y resúmenes.
- **Acceso acotado.** Las rutas quedan limitadas al prefijo del rol; el panel técnico, los usuarios y la configuración del modelo no están disponibles. Intervenciones, umbrales y exportación de KPI requieren rol Director en el servidor.

## Trazabilidad

- `frontend/src/main.js`
- `frontend/src/components/Sidebar.js`
- `frontend/src/pages/director/Dashboard.js`
- `frontend/src/pages/director/SatAnalytics.js`
- `frontend/src/pages/director/Interventions.js`
- `frontend/src/pages/director/SubjectManagement.js`
- `frontend/src/pages/director/StudentManagement.js`
- `frontend/src/pages/director/ClassManagement.js`
- `frontend/src/pages/director/Compliance.js`
- `frontend/src/pages/teacher/ClassManager.js`
- `frontend/src/pages/teacher/ClassEditor.js`
- `frontend/src/components/risk-breakdown.js`
- `frontend/src/services/api.js`
- `frontend/src/services/sga.api.js`
- `frontend/src/services/admin.api.js`
- `backend/src/functions/classes-api.js`
- `backend/src/functions/interventions-api.js`
- `backend/src/functions/sat-analytics.js`
- `backend/src/functions/director-kpi-export.js`
- `backend/src/functions/analytics.js`
- `backend/src/functions/compliance-api.js`
- `backend/src/services/error-categories.js`
- `backend/src/services/safety-rate.js`
