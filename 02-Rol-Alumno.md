# Rol Alumno

[Volver al indice](Home) | [Glosario](08-Glosario)

El rol Alumno corresponde a la persona con inscripción activa en una o más materias. Ingresa con su email institucional y contraseña, y todas las vistas trabajan sobre una materia activa, elegida en el selector de la barra superior. El alumno no crea ni edita contenidos: consume lo que el docente publica, consulta al asistente sobre los materiales, gestiona sus entregas y reporta errores. El alcance está acotado por materia: sin inscripción activa no se muestran datos y el chat queda deshabilitado con un aviso.

## Vistas del rol

### Inicio

**Propósito**: reunir la consulta al asistente, las entregas próximas y el acceso a las clases de la materia activa.

**Qué muestra**: un buscador con el texto "Buscar en <materia>", los indicadores Promedio y Asistencia, el asistente en la columna central y tres paneles: "Tareas próximas" con hasta tres entregas etiquetadas como Vencido, Próximo, Esta semana o Pendiente; "Clases de la materia", ordenadas por fecha descendente; y "Chats recientes".

![Tablero del alumno: asistente, tareas próximas y clases de la materia.](images/alumno-02-tablero.jpg)



**Acciones disponibles**: filtrar la lista de clases escribiendo en el buscador; abrir Resultados de búsqueda con Enter; abrir una clase; abrir o eliminar una conversación; ir a Tareas y Notas con "Ver todas"; iniciar un "Nuevo chat"; cambiar de materia.

**Reglas y estados**: sin materias inscriptas se muestra "No tenés materias asignadas" y no se dibuja el tablero. Cada clase lleva la etiqueta Nuevo, Visto o No listo. El promedio surge de las tareas calificadas de la materia y muestra "s/d" si no hay ninguna. El porcentaje de Asistencia es un valor fijo en la implementación actual, ajeno al sistema académico.

**Resultado esperado**: el alumno ve qué tiene pendiente, qué clases puede estudiar y llega al asistente sin pasos intermedios.

### Detalle de clase

**Propósito**: presentar el contenido de un encuentro para estudiarlo, autoevaluarlo o consultarlo.

**Qué muestra**: dos pestañas. Contenido reúne el Resumen IA, el Mapa Conceptual, el Podcast de Estudio, el Timeline con hit-points, la Transcripción Navegable por bloques y los Materiales de Referencia. Autoevaluación ofrece la cantidad de preguntas (5, 8 o 10) y el último resultado.

![Detalle del encuentro: lo que viene, resumen generado y accesos a los derivados.](images/alumno-09-clase.jpg)

![Mapa conceptual navegable del resumen.](images/alumno-10-mapa.jpg)

![Línea de hitos y transcripción navegable del encuentro.](images/alumno-11-timeline.jpg)

![Autoevaluación sobre el contenido de la clase.](images/alumno-12-autoevaluacion.jpg)



**Acciones disponibles**: desplegar el resumen con "Mostrar más"; ampliar y desplazar el mapa; reproducir el podcast, elegir velocidad y descargar el audio; saltar de un hit-point a su bloque; "Abrir en chat"; "Consultar esta clase"; reportar texto seleccionado; generar el cuestionario, responder, ver resultados y "Volver a intentar".

**Reglas y estados**: solo se abre contenido publicado; si no, se informa "Clase no disponible". Resumen, mapa y podcast dependen de lo que habilitó el docente; sin guión avalado, el podcast se informa como no disponible. La transcripción visible se limita a cincuenta secciones. Los reportes exigen tres caracteres y se asocian al derivado. El cuestionario se corrige en el servidor, aprueba con sesenta por ciento o más, compara con el intento anterior y exige consentimiento.

**Resultado esperado**: el alumno estudia el encuentro, comprueba su comprensión y pasa al chat de esa clase.

### Tareas y Notas

**Propósito**: ordenar las entregas pendientes y consultar las calificaciones de la materia activa.

**Qué muestra**: los indicadores Tareas pendientes, Completadas y Promedio ponderado; la tabla Pendientes con puesto, peso, vencimiento, urgencia, motivo del puesto y estado; y la tabla Completadas con peso, nota y estado.

![Tareas ordenadas por prioridad, con el criterio declarado.](images/alumno-07-tareas.jpg)



**Acciones disponibles**: "Ver detalle" de una tarea, con descripción, peso, vencimiento y clases relacionadas; "Consultar con IA" sobre una tarea calificada, que abre el chat con una pregunta precargada sobre criterios de evaluación; "Disputar nota", con un texto de al menos veinte caracteres enviado al docente.

**Reglas y estados**: la prioridad combina peso y cercanía del vencimiento, y la pantalla declara el criterio aplicado; una entrega sin fecha se ordena solo por peso y así se indica. Si una lectura falla se informa el error con un botón "Reintentar". Al enviar una disputa, el estado pasa a "En disputa" y el botón desaparece.

**Resultado esperado**: el alumno sabe qué entregar primero y por qué, y puede reclamar una nota con fundamento.

### Calendario

**Propósito**: ubicar en el tiempo las clases y las fechas comprometidas de la materia activa.

**Qué muestra**: las vistas Mes, Semana y Cuatrimestre (marzo a junio), con marcas distintas para clase y deadline y el día actual destacado.

![Calendario de la materia con clases y fechas comprometidas.](images/alumno-08-calendario.jpg)



**Acciones disponibles**: navegar con anterior, siguiente y "Hoy"; alternar entre las tres vistas; abrir el panel de un día con clases (temas, materiales y "Preguntar sobre esta clase") o con fechas comprometidas; exportar con las opciones Google Calendar, Outlook Calendar y Descargar .ics.

**Reglas y estados**: cada evento exportado incluye el nombre de la materia en el título. Google y Outlook abren el próximo evento futuro en modo alta; sin eventos futuros se descarga el .ics completo y se avisa. Si falla la lectura de clases o vencimientos, se informa y se ofrece reintentar.

**Resultado esperado**: el alumno traslada sus fechas a su calendario personal y anticipa cada encuentro.

### Notificaciones

**Propósito**: reunir el historial de avisos de la materia activa.

**Qué muestra**: el total y la cantidad sin leer, filtros por tipo (Todos, Nota, Resumen, Deadline, Material, Recordatorio), un buscador y la lista de avisos con tipo, fecha relativa y estado de lectura.

![Historial de avisos con filtros por tipo.](images/alumno-14-notificaciones.jpg)



**Acciones disponibles**: filtrar, buscar, "Marcar todas leídas", marcar un aviso individual y "Cargar más".

**Reglas y estados**: la lista se pagina de a veinticinco avisos. Al abrir un aviso se lo marca como leído y se navega al destino asociado. Si la lectura falla se informa "No se pudieron cargar los avisos" con un botón "Reintentar". Sin materia activa se pide seleccionar una.

**Resultado esperado**: el alumno reconstruye qué novedades recibió y vuelve al punto exacto de cada una.

### Mis Reportes

**Propósito**: seguir el estado de los reportes de calidad que el alumno envió sobre respuestas del asistente.

**Qué muestra**: los indicadores Pendientes y Resueltos, el total de reportes y la lista con la consulta, el detalle enviado, la fecha y el estado: Pendiente, Resuelto, Verificado o Revisado.

![Seguimiento de los reportes de calidad enviados por el alumno.](images/alumno-13-reportes.jpg)



**Acciones disponibles**: consultar la respuesta del docente en los casos resueltos.

**Reglas y estados**: Resuelto, Verificado y Revisado se agrupan como resueltos. Si la cuenta no tiene permisos o no figura matriculada, se muestra un aviso específico en lugar de una lista vacía. No hay acciones de edición ni de reapertura.

**Resultado esperado**: el alumno verifica si su observación fue atendida y con qué respuesta.

### Resultados de búsqueda

**Propósito**: encontrar material, clases, tareas e historial de chats de la materia activa a partir de un término.

**Qué muestra**: el campo de búsqueda con el término aplicado, el total de resultados y pestañas por categoría (Todo, Chats, Materiales de clase, Tareas, Clases) con la cantidad de cada una. Cada resultado indica relevancia y un fragmento.

![Resultados de la búsqueda global sobre el material de la materia.](images/alumno-06-buscador.jpg)



**Acciones disponibles**: reescribir el término y buscar con Enter; limpiar el campo; cambiar de pestaña; abrir un resultado, que lleva a la clase, a Tareas o al chat según la categoría.

**Reglas y estados**: las pestañas sin resultados no se muestran. Sin coincidencias se sugiere revisar los términos o verificar que la materia tenga materiales. Ante un error se informa y se ofrece reintentar.

**Resultado esperado**: el alumno llega al material buscado en un clic.

### Configuración

**Propósito**: administrar el consentimiento de IA, las preferencias del asistente, los recordatorios y la contraseña.

**Qué muestra**: el estado del consentimiento (Aceptado o No aceptado); los controles de tono (Formal, Didáctico, Resumido), longitud (Concisa, Detallada) e "Incluir fuentes por defecto"; el interruptor de recordatorios con tres frecuencias (48 y 24 horas, solo 48, solo 24); y la tarjeta de cambio de contraseña.

![Consentimiento de IA, preferencias del asistente y recordatorios.](images/alumno-15-configuracion.jpg)



**Acciones disponibles**: aceptar o revocar el consentimiento; guardar preferencias del asistente; activar o desactivar recordatorios y elegir frecuencia; cambiar la contraseña indicando la actual, la nueva y su confirmación.

**Reglas y estados**: sin consentimiento el chat no opera y pide aceptarlo. Revocarlo lo deshabilita de inmediato. La contraseña nueva exige un mínimo de ocho caracteres y la actual se verifica en el servidor. Si falla la lectura de recordatorios, los controles quedan deshabilitados y se advierte que no se conoce el estado guardado.

**Resultado esperado**: el alumno ajusta cómo responde el asistente y cómo y cuándo se le recuerdan las entregas.

## Recorridos típicos

1. **Primera consulta.** Ingresar con email institucional y contraseña. Aceptar los términos en el pedido de consentimiento. Elegir la materia en el selector superior. Seleccionar una o más clases en "Fuentes de consulta". Escribir la pregunta y enviarla. Leer la respuesta, abrir las fuentes numeradas y descargar el material citado si hace falta.

2. **Estudiar un encuentro.** Entrar desde Inicio a una clase con etiqueta Nuevo. Leer y desplegar el Resumen IA. Recorrer el Mapa Conceptual con zoom y arrastre. Escuchar o descargar el Podcast de Estudio. Saltar de un hit-point del timeline a su bloque de transcripción. Pasar a Autoevaluación.

3. **Organizar las entregas.** Entrar a Tareas y Notas y leer el criterio de prioridad. Abrir "Ver detalle" de la primera entrega y sus clases relacionadas. Revisar el vencimiento en Calendario y exportarlo a Google, Outlook o .ics. Ajustar los recordatorios en Configuración.

4. **Reportar un error de la IA.** Usar "Respuesta incorrecta" en una respuesta del chat. Describir qué se esperaba, con al menos diez caracteres, y enviar. También puede reportarse, desde el resumen o el mapa, una afirmación o relación sin respaldo. Seguir el caso en Mis Reportes.

## Reglas funcionales del rol

- El alcance es por materia: solo se listan materias con inscripción activa. Una clase de otra unidad se abre solo si el alumno está matriculado allí; si no, se informa "No cursás esta unidad".
- El contenido derivado es visible solo cuando el docente lo publicó; el estado explícito de publicación prevalece sobre los indicadores secundarios.
- El chat exige consentimiento vigente, inscripción en la materia y al menos una clase seleccionada; superar cinco clases advierte menor precisión.
- La corrección, el puntaje y los temas flojos del cuestionario los resuelve el servidor; el navegador solo declara la opción elegida.
- Todo reporte exige evidencia escrita y queda asociado a la materia, a la clase y al derivado afectado (transcripción, resumen o mapa).
- Las preferencias del asistente y el tema visual se guardan en el perfil del servidor y viajan entre equipos; la materia activa y los recordatorios viven en la sesión del navegador.
- La sesión se cierra sola tras sesenta minutos sin interacción. Eliminar una conversación borra el hilo completo y no se puede deshacer.
- Cuando una lectura falla, la vista informa el problema y ofrece reintentar; nunca lo presenta como lista vacía.

## Trazabilidad

- `frontend/src/main.js`
- `frontend/src/components/Sidebar.js`
- `frontend/src/components/BottomNav.js`
- `frontend/src/components/Header.js`
- `frontend/src/components/ChatWidget.js`
- `frontend/src/components/Autoevaluacion.js`
- `frontend/src/components/AudioPlayer.js`
- `frontend/src/components/PrivacyModal.js`
- `frontend/src/components/ChangePasswordForm.js`
- `frontend/src/pages/student/Dashboard.js`
- `frontend/src/pages/student/ClassDetail.js`
- `frontend/src/pages/student/Tasks.js`
- `frontend/src/pages/student/Calendar.js`
- `frontend/src/pages/student/Notifications.js`
- `frontend/src/pages/student/Reports.js`
- `frontend/src/pages/student/SearchResults.js`
- `frontend/src/pages/student/Settings.js`
- `frontend/src/pages/student/OnboardingSteps.js`
- `frontend/src/services/auth.js`
- `frontend/src/services/onboarding.js`
- `frontend/src/services/theme.js`
- `frontend/src/services/inactivity.js`
- `frontend/src/services/notifications.api.js`
- `frontend/src/services/deadlines.api.js`
- `frontend/src/services/classes.api.js`
- `frontend/src/services/corrections.api.js`
- `frontend/src/services/rag.api.js`
