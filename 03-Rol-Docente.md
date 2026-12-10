# Rol Docente

[Volver al indice](Home) | [Glosario](08-Glosario)

El rol Docente trabaja sobre las materias en las que figura inscripto como docente activo. Organiza las clases, carga y gobierna los materiales que alimentan al asistente de IA, revisa los derivados generados (resumen, mapa conceptual y guion de podcast), atiende reportes de calidad y disputas de nota, corrige transcripciones, mantiene el glosario técnico, define la ponderación de fuentes, prueba consultas y consulta la analítica pedagógica. No administra usuarios, roles, prompts ni configuración técnica. El ingreso es con email institucional y contraseña, contra la tabla de sesiones propia del sistema; no interviene un proveedor de identidad externo.

## Vistas del rol

### Mis Cátedras

**Propósito.** Es el punto de entrada del rol: resume el estado de la materia activa y reúne el seguimiento de la cursada.

**Qué muestra.** Tres indicadores (clases completas, en procesamiento y sin material). El cronograma con fecha, temas, archivos y estado (Listo, Procesando, Pendiente revisión, Sin material). Los deadlines activos. Hasta cinco reportes de calidad de la IA. Una tabla de progreso por alumno y clase con porcentaje visto, y la ponderación de fuentes.

![Tablero de la cátedra: estado del material y control de calidad del índice.](images/docente-01-tablero.jpg)

![Cronograma de la materia y progreso por alumno y clase.](images/docente-02-cronograma.jpg)



**Acciones disponibles.** Crear tareas y deadlines (título, clase, vencimiento, descripción, avisos), editarlos con motivo y eliminarlos. Revisar reportes de calidad. Resolver o rechazar disputas con nota y motivo. Ajustar la ponderación o restablecer los valores por defecto.

**Reglas y estados.** El progreso solo incluye alumnos inscriptos y activos y se calcula sobre las clases publicadas. Una disputa exige motivo de al menos diez caracteres y nota entre 0 y 10; la decisión se notifica al alumno. La ponderación no se guarda sin fundamento escrito.

**Resultado esperado.** Lectura rápida de clases listas, materiales en proceso y decisiones pendientes.

### Gestor de Clases

**Propósito.** Concentra el alta, la edición y el gobierno de las clases y da acceso a la revisión de sus derivados.

**Qué muestra.** Un directorio con identificador, título, fecha, cantidad de materiales, tags, estado de publicación, estado del resumen, estado del audio y acceso a la línea de tiempo.

![Directorio de encuentros con el estado de cada derivado.](images/docente-04-gestor-clases.jpg)



**Acciones disponibles.** Crear una clase con título, fecha y temas (uno por línea). Editar título y fecha en la celda. Administrar tags. Eliminar una clase. Revisar el resumen o el audio. Curar los hit-points de la línea de tiempo: conservar o quitar los detectados, editar etiqueta y segundo de inicio, y agregar hit-points manuales.

**Reglas y estados.** No se elimina una clase con materiales asociados. El estado de publicación se muestra tal cual (Borrador, Pendiente de aval, Publicado) y no se deduce del resumen. La clase nueva recibe un identificador libre a partir de los existentes.

**Resultado esperado.** La cursada queda estructurada y cada clase lista para recibir materiales.

### Editor de Clase

**Propósito.** Permite revisar, corregir, regenerar y publicar el resumen, el mapa conceptual y el guion de podcast de una clase.

**Qué muestra.** El estado de publicación con su constancia de autor y fecha, más el estado de cada derivado. Tres pestañas: Resumen (editor enriquecido con vista de código), Mapa Conceptual (código y vista previa con zoom) y Podcast (guion). Cada pestaña indica si la sección está visible u oculta para los alumnos.

![Editor del encuentro: estado de publicación y derivados.](images/docente-05-editor-clase.jpg)



**Acciones disponibles.** Editar el contenido. Ocultar o mostrar cada sección. Regenerar una sección con IA. Guardar cambios sin alterar la visibilidad. Aprobar y publicar. Enviar a revisión. Pasar a borrador.

**Reglas y estados.** Guardar y cambiar la visibilidad son acciones distintas: guardar no publica ni retira. Publicar exige un resumen con contenido; si falta, el servidor rechaza la operación. El paso a borrador retira el aviso anterior y conserva el contenido. Todo cambio de estado admite un motivo registrado.

**Resultado esperado.** El docente decide qué ve el alumnado y con qué texto.

### Estudiantes

**Propósito.** Administra la nómina de alumnos de la materia activa.

**Qué muestra.** La materia, la cantidad de alumnos asignados y un listado en etiquetas con el nombre de cada alumno.

![Nómina de alumnos asignados a la materia.](images/docente-06-estudiantes.jpg)



**Acciones disponibles.** Abrir el selector de alumnos disponibles y asignar uno a la materia. Quitar un alumno asignado.

**Reglas y estados.** El selector solo ofrece usuarios con rol alumno que todavía no están asignados. La asignación crea una inscripción activa y la baja la elimina. Los alumnos asignados acceden a las clases y materiales de la materia.

**Resultado esperado.** La nómina queda consistente y define quién ve el contenido publicado.

### Cargar Materiales

**Propósito.** Incorpora a una o varias clases los materiales que alimentan al pipeline de IA.

**Qué muestra.** El selector múltiple de clases destino, con una barra que confirma cuántas y cuáles se seleccionaron. Cuatro pestañas: Transcripción, Presentación, Apuntes y Bibliografía. Los archivos ya cargados del tipo activo y, cuando corresponde, la Validación de Resumen IA.

![Carga de materiales con destino múltiple y tipo de contenido.](images/docente-07-carga.jpg)



**Acciones disponibles.** Subir archivos por pestaña. Marcar una bibliografía como Fuente Maestra, con prioridad en las respuestas. Con varias clases, repartir cada archivo a su encuentro antes de confirmar el lote.

**Reglas y estados.** Sin clase seleccionada no se sube. Con varias clases, ninguna pieza se envía hasta asignarle destino y confirmar el lote; las que fallan quedan visibles con su motivo. La marca de Fuente Maestra solo aparece en Bibliografía. La validación se muestra solo si la clase principal ya tiene resumen, y sus tres botones abren el mismo modal de revisión.

**Resultado esperado.** Los materiales quedan encolados en la clase correcta.

### Gestión de Materiales

**Propósito.** Es el inventario de materiales y el lugar donde se corrige su metadata y su peso en las respuestas.

**Qué muestra.** Una tabla consolidada por archivo, con tipo, prioridad (Primaria o Secundaria), clases asociadas, estado (Listo, Procesando, En cola, Archivo muy grande, Error, Pendiente) y marca de revisado.

![Inventario de materiales con tipo, prioridad, clases y estado.](images/docente-08-materiales.jpg)



**Acciones disponibles.** Cambiar el tipo, editar el nombre, alternar la prioridad, agregar o quitar clases, marcar como revisado, ver y editar el texto extraído con reindexación, extraer el archivo por enlace temporal, reintentar el procesamiento, retirar o reponer la fuente y eliminar el material.

**Reglas y estados.** Un material conserva al menos una clase. La marca de revisado solo está disponible en Listo y condiciona lo que recibe el alumnado. El reintento aparece ante errores recuperables y ante un procesamiento detenido por más de diez minutos. Retirar no borra: la fuente deja de citarse y conserva fila, autor, fecha, motivo e historial. Eliminar quita los chunks del índice, mueve el archivo a retención por treinta días y exige confirmar la pérdida de acceso.

**Resultado esperado.** El índice queda alineado con lo que el asistente debe usar.

### Bandeja de Correcciones

**Propósito.** Reúne los reportes de alumnos sobre respuestas incorrectas de la IA.

**Qué muestra.** Indicadores de pendientes, revisados y resueltos, un filtro por clase con la cantidad de reportes y el listado con pregunta, extracto de la respuesta original, fecha, clase, autor y motivo.

![Bandeja de reportes de calidad enviados por el alumnado.](images/docente-09-bandeja.jpg)



**Acciones disponibles.** Marcar un reporte como Revisado o Resuelto desde la lista. Abrir el detalle para corregir la respuesta.

**Reglas y estados.** Los estados son Pendiente, Revisado, Verificado y Resuelto; el listado se ordena por estado y luego por fecha. Un pendiente se marca como revisado; pendiente, revisado y verificado admiten el cierre como resuelto. El acceso exige rol docente o directivo sobre la materia.

**Resultado esperado.** Cada reporte queda atendido y trazable.

### Corregir Respuesta

**Propósito.** Permite redactar y publicar la respuesta correcta de un reporte puntual.

**Qué muestra.** El detalle del reporte (autor, fecha, pregunta y motivo), la respuesta original de la IA marcada como no verificada y el formulario de corrección.



**Acciones disponibles.** Publicar la corrección, que se entrega al alumno. Volver a la bandeja. Si el reporte ya no está pendiente, la vista es de solo lectura y permite marcarlo como Resuelto.

**Reglas y estados.** La corrección exige al menos diez caracteres. Al publicarse, el reporte pasa a verificado y deja de ofrecer el formulario.

**Resultado esperado.** La consulta queda respondida con texto revisado por el docente.

### Correcciones de Transcripción

**Propósito.** Presenta las enmiendas que la IA propone sobre las transcripciones, a partir del glosario de la materia.

**Qué muestra.** Filtros por Pendientes, Aplicadas, Rechazadas y Todas, y tarjetas con estado, fecha de detección, fragmento, corrección sugerida, material y clase. En las decididas, quién resolvió y cuándo; en las rechazadas, el motivo.

![Enmiendas propuestas sobre la transcripción, a partir del glosario.](images/docente-11-transcripcion.jpg)



**Acciones disponibles.** Aplicar todas las pendientes con confirmación. Abrir el detalle para aplicar o rechazar una sugerencia. Al rechazar se exige un motivo escrito.

**Reglas y estados.** Aplicar una enmienda reescribe el tramo y reindexa el material: las respuestas pasan a apoyarse en el texto corregido. Un rechazo deja el tramo intacto y registra autor, fecha y motivo.

**Resultado esperado.** La transcripción mejora de forma controlada y cada decisión queda auditable.

### Glosario

**Propósito.** Fija el vocabulario técnico de la materia que el sistema usa para detectar errores de transcripción.

**Qué muestra.** Una tabla editable de términos con forma preferida, alias separados por coma y definición, la cantidad de términos y la constancia de quién fijó el vocabulario y cuándo.

![Vocabulario controlado de la materia.](images/docente-10-glosario.jpg)



**Acciones disponibles.** Agregar y eliminar filas, editar los campos y guardar el glosario completo.

**Reglas y estados.** No se guarda una fila con alias o definición pero sin término: se marca para completarla o quitarla. Si dos filas se contradicen, el guardado se rechaza y se señalan las filas en conflicto.

**Resultado esperado.** El glosario vigente queda versionado con su autor y alimenta las sugerencias.

### RAG Sandbox

**Propósito.** Permite probar cómo respondería el asistente con los materiales de la materia antes de publicarlos.

**Qué muestra.** El aviso de que cada consulta consume tokens del presupuesto de IA, el selector de clases que acota las fuentes, la respuesta en streaming con fuentes numeradas (archivo, fragmento, tipo y puntaje) y un historial de la sesión.

![Entorno de prueba de consultas con comparación entre versiones.](images/docente-12-sandbox.jpg)



**Acciones disponibles.** Seleccionar o quitar clases como fuentes. Activar Simular alumno, que limita el contexto a lo que vería un alumno matriculado. Enviar consultas. Limpiar el historial.

**Reglas y estados.** Sin al menos una clase no se envía la consulta. Las fuentes retiradas nunca se citan, ni siquiera en el entorno de prueba. El historial se guarda en el navegador por materia y no se registra en el backend; la consulta sí consume presupuesto. La función está reservada a docentes y directores.

**Resultado esperado.** El docente comprueba la calidad antes de publicar.

### Analítica Pedagógica

**Propósito.** Ofrece evidencia sobre el uso del asistente y las dificultades de la cursada.

**Qué muestra.** La tasa de fallo seguro con su estado, alertas docentes (material reportado y bajo engagement), las consultas más frecuentes de los últimos treinta días, los temas con más fricción y su porcentaje sin resolver, los vacíos temáticos calculados por fricción, cobertura y volumen, y la tabla de progreso de alumnos.

![Analitica de la materia: tasa de fallo seguro, fricción y progreso.](images/docente-13-analitica.jpg)



**Acciones disponibles.** Expandir cada vacío temático para ver las consultas relacionadas y los temas sugeridos para reforzar en clase. Reintentar la carga ante un error.

**Reglas y estados.** Solo considera alumnos inscriptos y activos y excluye registros sin identificación válida. Si la identidad no figura como docente activo de la materia, la pantalla informa la situación y no muestra datos.

**Resultado esperado.** El docente identifica qué temas requieren intervención.

## Recorridos típicos

1. **Preparar una materia nueva.** Elegir la materia; crear las clases con título, fecha y temas; asignar alumnos desde Estudiantes.
2. **Publicar una clase.** Subir materiales; esperar el estado Listo en Gestión de Materiales; marcar el texto como revisado; ajustar resumen, mapa y guion en el Editor y usar Aprobar y Publicar.
3. **Atender la calidad de las respuestas.** Revisar reportes en la Bandeja; corregir y publicar la respuesta; marcar Resuelto al cerrar el caso; verificar la mejora en el RAG Sandbox.
4. **Sanear transcripciones y vocabulario.** Cargar los términos en el Glosario; aplicar las enmiendas correctas y rechazar con motivo las demás; confirmar que la reindexación dejó el material en Listo.

## Reglas funcionales del rol

- El acceso se resuelve por rol: la aplicación redirige a la vista inicial ante una ruta ajena y el servidor valida la identidad en cada operación.
- El alcance es por materia: las vistas y operaciones dependen de una inscripción activa como docente. Fuera de eso, el backend responde con error de permisos y la interfaz lo explica sin mostrar datos.
- El estado de publicación es único por clase y se comparte con sus derivados. Solo se publica con resumen existente, y cada cambio registra autor, fecha y motivo.
- Las clases en Borrador o Pendientes de aval no son visibles para el alumnado. Publicar emite el aviso; retirar lo retira.
- La integridad del índice es responsabilidad del rol: editar el texto reindexa, eliminar quita chunks, retirar excluye la fuente y la marca de revisado decide qué materiales alcanzan al alumnado.
- Las decisiones sensibles exigen fundamento escrito: disputas, cambios de estado, ponderación y rechazo de enmiendas.
- Las acciones destructivas piden confirmación y advierten sobre la pérdida de acceso.
- Promedio y Asistencia de la barra superior son valores fijos de la maqueta.
- El selector de rol del panel de perfil es un control de desarrollo, no una función del producto.

## Trazabilidad

- `frontend/src/main.js`
- `frontend/src/components/Sidebar.js`
- `frontend/src/components/Header.js`
- `frontend/src/services/auth.js`
- `frontend/src/services/api.js`
- `frontend/src/pages/teacher/Dashboard.js`
- `frontend/src/pages/teacher/ClassManager.js`
- `frontend/src/pages/teacher/ClassEditor.js`
- `frontend/src/pages/teacher/Students.js`
- `frontend/src/pages/teacher/UploadMaterials.js`
- `frontend/src/pages/teacher/MaterialManager.js`
- `frontend/src/pages/teacher/CorrectionInbox.js`
- `frontend/src/pages/teacher/CorrectionDetail.js`
- `frontend/src/pages/teacher/TranscriptionCorrections.js`
- `frontend/src/pages/teacher/TranscriptionCorrectionDetail.js`
- `frontend/src/pages/teacher/GlossaryManager.js`
- `frontend/src/pages/teacher/RagSandbox.js`
- `frontend/src/pages/teacher/Analytics.js`
- `frontend/src/pages/teacher/SubjectWeights.js`
- `frontend/src/pages/teacher/OnboardingSteps.js`
- `backend/src/functions/classes-api.js`
- `backend/src/services/class-publication.js`
- `backend/src/functions/rag-query.js`
- `backend/src/functions/analytics.js`
- `backend/src/functions/enrollments-api.js`
- `backend/src/functions/corrections-transcription/reject-suggestion/index.js`
