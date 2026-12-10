[Volver al indice](Home)

# 6. Reglas funcionales transversales

Las reglas de esta sección valen para todos los perfiles y explican por qué la plataforma se comporta igual ante las mismas situaciones, más allá de la vista desde la que se acceda.

## 6.1. Identidad, roles y alcance

- Existen cuatro roles: Alumno, Docente, Director y Admin. El rol se resuelve en el servidor en cada petición, no se toma del navegador. Un cambio de rol alcanza al usuario en su siguiente solicitud.
- La navegación se arma por rol y el servidor rechaza las rutas y operaciones que no corresponden. Escribir una dirección de otro rol en la barra del navegador redirige al panel propio.
- Además del rol, toda operación se acota por materia: se exige una inscripción activa en la materia sobre la que se opera. Sin esa inscripción, la vista informa la situación y no muestra datos; no se presenta como lista vacía.
- Las cuentas se habilitan por alta en el panel de usuarios. Una cuenta dada de baja pierde todas sus sesiones y no puede volver a ingresar; no hay papelera ni restauración.

## 6.2. Autenticación y sesión

- El acceso es con email institucional y contraseña contra la base de usuarios del sistema. No interviene un proveedor de identidad externo en el prototipo.
- La sesión se cierra a los sesenta minutos sin interacción y la credencial del servidor vence a los siete días.
- Cambiar la contraseña, resetearla desde administración o deshabilitar la cuenta revoca las sesiones abiertas.
- Los intentos de ingreso están limitados por período; superado el límite, la pantalla pide esperar unos minutos.

## 6.3. Ciclo de vida del contenido

- El estado de publicación es único por clase y se comparte con sus derivados (resumen, mapa conceptual y guion de podcast). Los estados son Borrador, Pendiente de aval y Publicado. Solo el último es visible para el alumnado.
- Publicar exige que exista un resumen con contenido. Si falta, el servidor rechaza la operación.
- Guardar cambios y cambiar la visibilidad son operaciones distintas: guardar no publica ni retira.
- Todo cambio de estado admite un motivo y registra autor y fecha. Publicar emite el aviso al alumnado; volver a borrador lo retira.
- El material cargado recorre estados explícitos (En cola, Procesando, Listo, Error, Pendiente, Archivo muy grande). La marca de revisado solo se habilita sobre un material en Listo y condiciona qué recibe el alumnado.

## 6.4. Integridad del índice de conocimiento

- Editar el texto extraído de un material lo reindexa: las respuestas siguientes se apoyan en el texto corregido.
- Retirar una fuente no la borra. Deja de citarse en las respuestas, incluso en el entorno de prueba del docente, y conserva fila, autor, fecha, motivo e historial.
- Eliminar un material quita sus fragmentos del índice, mueve el archivo a retención por treinta días y exige confirmar la pérdida de acceso.
- Un material conserva siempre al menos una clase asociada.

## 6.5. Asistente de IA

- El chat exige consentimiento vigente e inscripción en la materia. Sin consentimiento no opera y pide aceptarlo; revocarlo lo deshabilita de inmediato.
- El alcance de cada consulta lo fija la selección de clases: el asistente responde sobre las clases elegidas y la bibliografía vinculada. Sin al menos una clase seleccionada no se envía la consulta.
- Toda respuesta se acompaña de fuentes numeradas con archivo, fragmento, tipo y puntaje. Las fuentes retiradas nunca se citan.
- Las preferencias de tono, longitud e inclusión de fuentes se guardan en el perfil del servidor y acompañan al usuario entre equipos.

## 6.6. Reportes, disputas y evidencias

- Todo reporte de calidad exige texto: diez caracteres como mínimo para reportar una respuesta del chat, tres para reportar un fragmento del resumen o del mapa, y veinte para disputar una nota.
- Un reporte queda asociado a la materia, a la clase, al derivado afectado y al autor. Los estados son Pendiente, Revisado, Verificado y Resuelto.
- Una disputa de nota exige motivo y una nota entre 0 y 10; la decisión se notifica al alumno y queda registrada.
- Las decisiones sensibles del docente (cambios de estado, ponderación de fuentes, rechazo de enmiendas de transcripción, activación de versiones de prompt) exigen fundamento escrito y guardan autor y fecha.

## 6.7. Métricas y umbrales

- La adopción se calcula sobre matrículas activas, con tope de cien por ciento. Sin base de matrícula el valor es cero: no se estima una cohorte.
- El riesgo académico es aditivo: inactividad hasta 8 puntos, consultas hasta 4 y asistencia 3. Alto desde 7, medio entre 4 y 6, bajo por debajo de 4. Sin actividad registrada se asignan 8 puntos.
- Solo los niveles medio y alto generan intervención. Los cambios de umbral no recalculan por sí solos: se aplican en el siguiente cálculo.

## 6.8. Retención y disposición de datos

- Los materiales se archivan en frío y luego se eliminan; el historial de chat, los logs y las notificaciones se eliminan de forma permanente.
- La eliminación debe vencer después del archivado: la vista rechaza una combinación en la que el borrado ocurra antes.
- Las exportaciones de cumplimiento contienen solo metadatos de configuración, sin datos personales ni claves.

## 6.9. Valores de maqueta que no son datos

Cuatro indicadores visibles en la interfaz son valores fijos del prototipo y no provienen de ningún sistema académico. Se declaran para que no se lean como información real:

| Indicador | Dónde aparece | Estado |
|---|---|---|
| Promedio 8.5 y Asistencia 92 % | Barra superior de los perfiles Docente, Director y Admin | Valores fijos de la maqueta |
| Asistencia 92 % | Inicio del perfil Alumno | Valor fijo de la maqueta |
| Fecha de revisión de la tarjeta de cumplimiento | Vista de Retención | Texto fijo del prototipo |

El promedio del Inicio del alumno sí se calcula: surge de las tareas calificadas de la materia activa y muestra "s/d" cuando no hay ninguna.

## 6.10. Comportamiento ante errores

Cuando una lectura falla, la vista informa el problema en lenguaje de producto y ofrece reintentar. Nunca presenta un fallo como una lista vacía ni expone el mensaje técnico crudo.

## 6.11. Trazabilidad

Reglas compiladas a partir de las secciones 2 a 5 de este manual. Las fuentes primarias son:

- `backend/src/middleware/with-auth.js` y `backend/src/services/auth-utils.js` (roles y alcance por petición)
- `backend/src/services/sessions-store.js` (vigencia de sesión)
- `backend/src/services/class-publication.js` (estados de publicación)
- `backend/src/functions/rag-query.js` (alcance de consulta y citas)
- `backend/src/services/material-retirement.js` y `backend/src/services/publication-state.js` (retiro y revisado)
- `backend/src/functions/interventions-api.js` y `backend/src/services/safety-rate.js` (riesgo y métricas)
- `backend/src/functions/compliance-api.js` (evidencia de cumplimiento)
- `frontend/src/components/Header.js` y `frontend/src/pages/student/Dashboard.js` (indicadores fijos)

