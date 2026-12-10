# Rol Administrador tecnico

[Volver al indice](Home) | [Glosario](08-Glosario)

El administrador técnico opera la plataforma: cuentas y accesos, parámetros técnicos, modelo de IA, retención de datos y salud de la infraestructura. No participa de la cursada ni administra calificaciones. Ingresa con email institucional y contraseña contra la base de usuarios.

## Vistas del rol

### Panel Técnico

**Propósito**: reunir el costo de uso de IA, el estado del índice de conocimiento y el presupuesto mensual.

**Qué muestra**: costo por materia de los últimos 30 días (precio de entrada y salida por millón de tokens, costo total, costo por interacción, costo promedio por alumno, proyección de fin de mes y gráfico de líneas); salud del índice vectorial (proveedor, índice, documentos, saturación, latencias p50 y p95, fallos y muestras); contenido del índice de la unidad activa; presupuesto con límite, gasto, porcentaje usado y proyectado.

![Costo del servicio de IA y proyección de cierre de mes.](images/admin-01-costos.jpg)

![Salud del índice de búsqueda e inspeccion por unidad.](images/admin-02-indice.jpg)



**Acciones disponibles**: inspeccionar la unidad activa, sacar del índice las entradas en conflicto con confirmación y lista de materiales, y actualizar la lista tras la purga.

**Reglas y estados**: los importes van en dólares. Sin actividad, el gráfico queda vacío. Si el presupuesto no responde, se muestra el límite por defecto de la infraestructura. La inspección exige unidad activa y avisa si falta. Cada material recibe un veredicto (correcto, sin registro, no coincide con su registro, metadata incompleta). La purga deja auditoría y verificación posterior.

**Resultado esperado**: gasto e índice relevados, con retiro controlado de fragmentos ajenos a la unidad.

### Usuarios

**Propósito**: administrar cuentas institucionales, roles, materias y contraseñas.

**Qué muestra**: tabla con nombre e identificador, email, rol (Alumno, Docente, Director, Admin), estado (Activo o Deshabilitado), marca de cambio de contraseña, cantidad de materias y acciones Editar, Materias, Reset PW y Eliminar; arriba, Nuevo usuario.

![Cuentas, roles y materias asignadas.](images/admin-03-usuarios.jpg)



**Acciones disponibles**: crear usuario (identificador, nombre, apellido, email institucional, rol, contraseña u generación aleatoria); editar datos y estado; asignar o quitar materias; resetear la contraseña, que se muestra una vez; eliminar con confirmación.

**Reglas y estados**: el email debe ser del dominio institucional y único; el identificador solo admite letras, números, guiones y guiones bajos, y es único; el rol debe ser uno de los cuatro. El alta queda marcada como "Requiere cambio". El reseteo revoca las demás sesiones y vuelve a marcarla. La baja revoca todas las sesiones e impide volver a ingresar. Los errores se muestran en el formulario.

**Resultado esperado**: cuentas creadas o actualizadas y accesos revocados.

### Configuración Técnica

**Propósito**: ajustar parámetros generales de almacenamiento y preferencias.

**Qué muestra**: retención de archivos procesados en días (los eliminados se recuperan hasta treinta días después); contenedor de materiales y URL base de la API en modo lectura; límite de tamaño por archivo; limpieza automática de temporales; optimización de imágenes; y una tarjeta para cambiar la contraseña propia.

![Parámetros tecnicos de almacenamiento y preferencias.](images/admin-10-config.jpg)



**Acciones disponibles**: guardar la configuración, restablecer los valores por defecto y cambiar la contraseña personal.

**Reglas y estados**: el contenedor y la URL no son editables ni se persisten. La retención admite entre 1 y 365 días y el tamaño entre 1 y 500 megabytes, con validación en el servidor. Los cambios se aplican en la próxima actualización. El cambio de contraseña exige la actual, ocho caracteres como mínimo, y revoca las demás sesiones abiertas.

**Resultado esperado**: parámetros persistidos y contraseña propia actualizada.

### Modelo de IA

**Propósito**: definir el modelo de chat y los parámetros de generación del asistente.

**Qué muestra**: el modelo de chat activo, con una única opción (DeepSeek V4 Flash) y su etiqueta de estado; los embeddings, fijos, con dimensión y etiqueta de prototipo; y los parámetros de temperatura, máximo de tokens por respuesta y Top P.

![Motor que responde y parametros de generación.](images/admin-04-modelo.jpg)



**Acciones disponibles**: seleccionar el modelo ofrecido, ajustar temperatura y Top P, fijar el máximo de tokens, guardar la configuración y restablecer los valores por defecto.

**Reglas y estados**: la interfaz ofrece un solo modelo, aunque el servidor admite otro identificador; ampliar la oferta requiere modificar la vista. Los embeddings no se cambian ni se persisten. Temperatura y Top P admiten valores entre 0 y 1, y el máximo de tokens entre 256 y 8192. Los cambios rigen para las respuestas siguientes.

**Resultado esperado**: parámetros de generación guardados y vigentes.

### Retención

**Propósito**: definir cuánto tiempo se conservan los datos y qué ocurre al vencer cada plazo.

**Qué muestra**: una tabla con seis tipos de dato: transcripciones, presentaciones y apuntes con bibliografía se archivan en frío; historial de chat, logs y notificaciones se eliminan de forma permanente. Cada fila indica período, acción y estado. Debajo, la configuración de archivado y la tarjeta de cumplimiento.

![Politicas de retencion por tipo de dato.](images/admin-06-retencion.jpg)

![Configuracion del archivado en frío y la baja permanente.](images/admin-07-archivado.jpg)



**Acciones disponibles**: habilitar el archivo en frío, fijar los días de archivado y de eliminación, activar el aviso a docentes y la eliminación automática, guardar y exportar las políticas en CSV.

**Reglas y estados**: la eliminación debe ser posterior al archivado: los días de borrado deben superar a los de archivo cuando el archivado está habilitado, y la vista rechaza la combinación inválida. La baja permanente no se puede desactivar desde esta pantalla: se conserva el valor vigente. Si la política no está persistida, los estados figuran como Pendiente. La fecha de revisión de la tarjeta de cumplimiento es un texto fijo del prototipo.

**Resultado esperado**: política guardada y evidencia exportable.

### Gestión de Prompts

**Propósito**: administrar las versiones de los prompts que gobiernan las respuestas del asistente.

**Qué muestra**: los tipos de prompt con descripción, versión activa, modelo, cantidad de versiones y estructura (partes de sistema y de usuario, con variables). Al gestionar un tipo se ve la tabla de versiones con estado, modelo, fechas, autor y activación, y el historial de activaciones.

![Tipos de instrucción y versiones activas.](images/admin-05-prompts.jpg)



**Acciones disponibles**: crear una versión, editar una existente, activar una versión y eliminar una versión inactiva.

**Reglas y estados**: requiere una unidad activa; sin materias vinculadas muestra un estado vacío. La activación exige un motivo, registrado con autor y fecha, y reemplaza a la versión vigente. La versión activa no ofrece activar ni eliminar. La edición ajusta descripción, modelo y contenido según la estructura del tipo.

**Resultado esperado**: una versión vigente identificada y un historial consultable.

### Cumplimiento

**Propósito**: presentar la evidencia de las políticas de retención aplicadas sobre el almacenamiento.

**Qué muestra**: la fecha y hora de la última evaluación, la tabla de reglas (nombre, estado, acción, días de retención y prefijos), la regla de borrado lógico y una nota: las políticas se definen en la infraestructura y la exportación solo contiene metadatos. Si no está configurada, lo informa con un aviso.

![Evidencia de cumplimiento exportable.](images/admin-08-cumplimiento.jpg)



**Acciones disponibles**: exportar la evidencia en CSV o en JSON.

**Reglas y estados**: las exportaciones no incluyen datos personales ni claves. El acceso requiere un rol habilitado; si no, se muestra acceso denegado.

**Resultado esperado**: archivo de evidencia descargado para auditoría.

### Archivo en Frío

**Propósito**: dimensionar el almacenamiento trasladado al nivel de archivo de Azure.

**Qué muestra**: cantidad de blobs archivados, espacio total en gigabytes, un gráfico por materia, una tabla por semestre, filtros por materia y semestre.

![Volumen archivado por materia y semestre.](images/admin-09-archivo-frio.jpg)



**Acciones disponibles**: filtrar por materia o por semestre y volver a consultar.

**Reglas y estados**: sin blobs archivados muestra un estado vacío. Si el rol no tiene acceso, muestra una tarjeta de permisos en lugar de la tabla.

**Resultado esperado**: lectura del volumen archivado por materia y por semestre.

## Recorridos típicos

1. **Alta de una cuenta docente**
   1. Ingresar a Usuarios y elegir Nuevo usuario.
   2. Completar identificador, nombre, apellido y email institucional.
   3. Seleccionar el rol Docente.
   4. Elegir contraseña manual o aleatoria.
   5. Confirmar la creación y comunicar la contraseña generada.

2. **Reseteo de contraseña**
   1. Localizar la cuenta.
   2. Elegir Reset PW.
   3. Confirmar en el diálogo.
   4. Comunicar la contraseña nueva.
   5. Verificar la marca de cambio requerido.

3. **Ajuste del modelo y control de costo**
   1. Abrir Modelo de IA y revisar el modelo activo.
   2. Ajustar temperatura, máximo de tokens y Top P.
   3. Guardar la configuración.
   4. Abrir Panel Técnico y revisar costo por interacción y proyección.

4. **Revisión del índice de conocimiento**
   1. Abrir Panel Técnico con una unidad activa.
   2. Pulsar Inspeccionar la unidad.
   3. Revisar los materiales en conflicto.
   4. Sacar del índice las entradas en conflicto y confirmar.
   5. Comprobar la verificación y el registro.

## Reglas funcionales del rol

- **Acceso**: email institucional y contraseña contra la base de usuarios. La sesión dura siete días y los intentos se limitan por minuto.
- **Alcance**: solo las rutas de administración; otra ruta redirige al panel.
- **Alta**: email institucional único, identificador único, rol entre los cuatro y contraseña de ocho caracteres o generada.
- **Roles**: se resuelven en cada petición, así que un cambio alcanza al usuario en su siguiente solicitud. Las escrituras exigen rol Admin.
- **Baja**: revoca todas las sesiones y no admite restauración ni papelera.
- **Retención**: el borrado permanente vence después del archivado y no se desactiva desde la vista. La recuperación se anuncia por treinta días.
- **Cumplimiento**: las exportaciones solo contienen metadatos, sin datos personales ni claves; la política guarda autor y fecha.
- **Registro de cambios**: la configuración y las activaciones guardan autor y fecha; la purga del índice deja auditoría; las altas y bajas quedan en el registro del servidor, no en el panel.
- **Límites**: el índice se inspecciona de a una unidad, las materias se asignan cuenta por cuenta, el contenedor y la URL son de solo lectura, el modelo de chat es único y los embeddings son fijos.

## Trazabilidad

- `frontend/src/pages/admin/Dashboard.js`
- `frontend/src/pages/admin/UserManagement.js`
- `frontend/src/pages/admin/Settings.js`
- `frontend/src/pages/admin/ModelConfig.js`
- `frontend/src/pages/admin/Retention.js`
- `frontend/src/pages/director/PromptManager.js`
- `frontend/src/pages/director/Compliance.js`
- `frontend/src/pages/director/ArchiveUsage.js`
- `frontend/src/main.js`
- `frontend/src/components/Sidebar.js`
- `frontend/src/services/admin.api.js`
- `backend/src/functions/admin-api.js`
- `backend/src/functions/admin-config-api.js`
- `backend/src/functions/compliance-api.js`
- `backend/src/functions/prompts-api.js`
- `backend/src/functions/archive-usage.js`
- `backend/src/services/users-store.js`
- `backend/src/services/admin-settings.js`
- `backend/src/middleware/with-auth.js`
- `backend/src/functions/auth-api.js`
- `backend/src/config.js`
