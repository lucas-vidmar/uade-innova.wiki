[Volver al indice](Home)

# 1. Acceso a la plataforma

Esta sección describe lo que es común a los cuatro perfiles. Las particularidades de cada rol se tratan en su sección.

## 1.1. Inicio de sesión

El ingreso se realiza en la pantalla de inicio de sesión con dos datos: el email institucional y la contraseña. El campo de email valida el formato y muestra el ejemplo `nombre@uade.edu.ar`. El botón **Ingresar** queda deshabilitado mientras se procesa la solicitud y recupera su estado al terminar, de modo que no se generan envíos duplicados.

La plataforma no tiene recuperación automática de contraseña. El restablecimiento se pide a administración, que lo ejecuta desde el panel técnico.

Los mensajes de error posibles son los siguientes:

| Situación | Mensaje |
|---|---|
| Email o contraseña incorrectos | Credenciales inválidas. Verificá tu email y contraseña. |
| Cuenta deshabilitada o fuera de la nómina habilitada | Tu cuenta está deshabilitada. Contactá a administración. |
| Exceso de intentos en un período corto | Demasiados intentos. Esperá unos minutos e intentá de nuevo. |
| Campo vacío | Ingresá tu email y contraseña. |
| Servicio caído o red sin conexión | Servicio no disponible. Intentá de nuevo en unos minutos. / No se pudo conectar con el servidor. |

Cuando la cuenta existe pero no está habilitada para el acceso, la plataforma deriva a una pantalla de **Acceso denegado** con dos acciones: reintentar y cerrar sesión. No se muestran detalles técnicos en pantalla.

Al autenticarse, cada perfil aterriza en su propio panel: el alumno en Inicio, el docente en Mis Cátedras, el director en el Panel Directivo y el administrador técnico en el Panel Técnico. El sistema no permite escribir una dirección de otro rol: ante una ruta que no corresponde a la sesión activa, redirige al panel del rol autenticado.

## 1.2. Duración y cierre de la sesión

La sesión se cierra sola tras sesenta minutos sin interacción. Cualquier clic, tecla o navegación dentro de la aplicación reinicia el contador.

El cierre manual se hace desde el panel de perfil, que se abre al hacer clic sobre las iniciales en el extremo superior derecho. Allí se muestran el nombre, el rol, el legajo, el email y el botón **Cerrar Sesión**. El cierre revoca la sesión en el servidor; si el servidor no responde, la sesión se limpia igual en el navegador.

La credencial de sesión se guarda en el almacenamiento de la pestaña del navegador, no en cookies persistentes. Consecuencia práctica: al cerrar la pestaña se requiere un nuevo ingreso, y abrir la plataforma en otra pestaña no hereda la sesión.

Del lado del servidor la sesión tiene una vigencia de siete días desde su emisión. Ese plazo no reemplaza al cierre por inactividad: el cierre a los sesenta minutos lo aplica el navegador y la vigencia de siete días la aplica el servidor. Cambiar la contraseña o deshabilitar una cuenta revoca las sesiones abiertas.

## 1.3. Cambio de contraseña

La tarjeta **Cambiar contraseña** se encuentra en la vista de Configuración de los perfiles que la exponen. Solicita la contraseña actual, la nueva y la confirmación. Reglas:

- La contraseña actual se verifica contra el servidor antes de aceptar el cambio.
- La nueva contraseña debe tener ocho caracteres como mínimo.
- La nueva y la confirmación deben coincidir.
- El cambio exitoso revoca las demás sesiones abiertas de esa cuenta.

## 1.4. Navegación

La estructura de navegación se arma según el rol de la sesión y no incluye opciones de otros perfiles. En escritorio se presenta como un rail vertical a la izquierda, con el nombre de la plataforma en el extremo superior; en pantallas angostas se transforma en una barra inferior con los mismos destinos.

La barra superior contiene el selector de materia, el conmutador de tema claro y oscuro, el centro de notificaciones (solo en el perfil Alumno) y el panel de perfil. Los perfiles Alumno y Docente cuentan además con el acceso **Guía de inicio**, que repite el recorrido introductorio de la plataforma cuando el usuario lo necesita.

## 1.5. Contexto de materia

El selector de materia del encabezado fija la materia activa y condiciona el contenido de todas las vistas del rol. Al elegir otra materia, la aplicación recarga con el nuevo contexto. Si la cuenta no tiene materias asignadas, el selector muestra **Sin materias asignadas** y esa opción no es seleccionable, para evitar un estado sin materia activa.

## 1.6. Centro de notificaciones

Disponible en el perfil Alumno, se abre con el ícono de campana e indica la cantidad de notificaciones sin leer. Incluye filtros por tipo, la acción **Marcar todas leídas**, el enlace **Ver todo** hacia la vista de Notificaciones y un indicador del estado de la conexión en tiempo real. El contenido completo se detalla en la sección del rol Alumno.

## 1.7. Entornos de ejecución

El prototipo se ejecuta en dos entornos separados de Azure: uno de desarrollo y uno de producción, con direcciones distintas y despliegue automático a partir del repositorio. El control **Cambiar Rol (Demo)** que aparece en el panel de perfil existe únicamente cuando está habilitada la autenticación simulada propia del entorno de desarrollo; en producción ese bloque no se muestra y las cabeceras de identidad de desarrollo son ignoradas por el backend.

## 1.8. Trazabilidad

- `frontend/src/main.js` (pantalla de inicio de sesión, acceso denegado, arranque y redirección por rol)
- `frontend/src/services/auth.js` (sesión, cierre, cambio de contraseña, detección de entorno simulado)
- `frontend/src/services/inactivity.js` (cierre por inactividad, 60 minutos)
- `frontend/src/components/Sidebar.js` (rail de navegación por rol, selector de materia, panel de perfil, centro de notificaciones)
- `frontend/src/components/ChangePasswordForm.js` (reglas de cambio de contraseña)
