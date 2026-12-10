[Volver al indice](Home)

# Límites y transferencia

Esta página declara lo que la versión entregada no resuelve por sí sola y ordena el traspaso, para que la prueba y la presentación se hagan sobre información exacta.

## Límites de la versión

| Tema | Estado |
|---|---|
| Identidad institucional | El acceso es con email y contraseña contra la base de usuarios del sistema. La integración con el proveedor de identidad institucional queda para la etapa siguiente; el backend ya contempla ese modo. |
| Índice vectorial | Corre en un servicio externo a la suscripción de Azure. Es funcional para el prototipo y se traslada dentro de Azure si el uso se escala; el traslado es acotado en tiempo y esfuerzo. |
| Modelo de IA | La vista administrativa ofrece una sola opción de modelo, aunque el servidor admite más de una. Ampliar la oferta requiere modificar la interfaz. |
| Embeddings | Están fijos y no se persisten desde la vista administrativa. |
| Configuración de almacenamiento | El contenedor de materiales y la dirección base de la API son de solo lectura desde la interfaz. |
| Borrado permanente | No se puede desactivar desde la vista de Retención; se conserva el valor vigente. |
| Dominio | La aplicación publicada corre en una dirección provista por Azure Static Web Apps, sin dominio de UADE. |
| Código fuente | El repositorio está público y debe pasar a privado o transferirse a la cuenta que designe UADE. |
| Datos del entorno | No hay una cursada real: las cuentas, materias y materiales son de prueba. Las métricas deben leerse sobre esa base. |
| Indicadores de maqueta | Promedio, Asistencia y la fecha de revisión de cumplimiento son valores fijos, según [Reglas funcionales](06-Reglas-funcionales#69-valores-de-maqueta-que-no-son-datos). |

## Pendientes y responsabilidad

| Pendiente | Quién lo resuelve |
|---|---|
| Designar la cuenta de GitHub que recibe el acceso al repositorio, o pedir su transferencia | UADE |
| Confirmar con el equipo de sistemas la capacidad de sostener la plataforma después de la transferencia | UADE |
| Definir el dominio institucional para la versión de producción | UADE |
| Conectar el proveedor de identidad institucional cuando el entorno lo permita | UADE, con acompañamiento del autor |
| Trasladar el índice vectorial dentro de Azure si el uso se escala | UADE, con el procedimiento documentado |
| Entregar las cuentas de prueba con sus roles por un canal fuera del repositorio | Autor |
| Rotar las claves de los servicios antes del traspaso definitivo | Autor con UADE |

## Lista de verificación para el traspaso

1. Cuenta de GitHub designada y agregada como colaboradora del repositorio.
2. Repositorio en privado, o transferido a la organización de UADE.
3. Acceso de lectura al resource group `RG_UADE_INNOVA_DEV` verificado con una cuenta de UADE.
4. Roles asignados en la suscripción: quien vaya a operar necesita poder desplegar y leer la configuración; quien vaya a auditar costos necesita lectura de Cost Management, que el rol Contributor no incluye.
5. Cuentas de prueba entregadas y probadas por el equipo de UADE, una por rol.
6. Dominio definido y apuntado a la Static Web App.
7. Proveedor de identidad institucional conectado y las cuentas locales desactivadas.
8. Índice vectorial trasladado dentro de Azure, si corresponde.
9. Claves rotadas y guardadas en el almacén de secretos de UADE.
10. Acta de transferencia firmada por ambas partes.

## Cómo probar la plataforma

El recorrido útil va del perfil con más permisos al de menos, porque cada uno prepara el terreno del siguiente:

1. **Administrador técnico.** Revisar cuentas, roles y materias asignadas.
2. **Director.** Crear la materia, asignar el docente y matricular alumnos.
3. **Docente.** Crear las clases, cargar materiales, esperar el estado Listo, revisar el texto extraído, ajustar los derivados y publicar.
4. **Alumno.** Consultar una clase publicada, usar el asistente, rendir la autoevaluación, revisar tareas y reportar una respuesta.

Qué conviene observar durante la prueba:

- Que ninguna vista muestre una lista vacía ante un error de lectura.
- Que el contenido sin publicar no aparezca del lado del alumno.
- Que cada respuesta del asistente traiga fuentes numeradas.
- Que una fuente retirada no se cite en ninguna respuesta.
- Que cada decisión sensible pida fundamento y quede registrada con autor y fecha.

## Registro de observaciones

Cada observación de la prueba se anota acá, con el comportamiento observado y el resultado esperado. Una observación sin vista y sin pasos de reproducción no se puede corregir.

| Fecha | Perfil | Vista | Qué se observó | Qué se esperaba | Estado |
|---|---|---|---|---|---|
| | | | | | |
