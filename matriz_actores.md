Matriz de Actores — UniHelp
Fase 2: Actores, permisos y acceso a módulos
Base: análisis aprobado de la fase 1.
Esta matriz define los roles funcionales de UniHelp y servirá como insumo para el diseño de casos de uso, modelo de permisos y arquitectura.

## 1. Matriz de actores, responsabilidades, operaciones y permisos

| **Actor** | **Tipo de actor** | **Responsabilidades principales** | **Operaciones permitidas** | **Datos a los que tiene acceso** | **Participación por operación** |
| --- | --- | --- | --- | --- | --- |
| **Alumno** | Principal en el registro y consulta de incidencias personales. Secundario en la atención y reportes. | Reportar problemas que afecten su actividad universitaria y consultar el seguimiento de sus propios reportes. | Solicitar registro de cuenta con correo institucional; iniciar sesión una vez aprobado; crear incidencias; editar sus incidencias mientras estén en estado **Pendiente**; consultar estado, historial y solución final de sus propias incidencias. | Su perfil; sus propias incidencias; historial de sus incidencias; solución aplicada; nombre del soporte que resolvió su incidencia. | **Principal:** registro de cuenta, creación y edición de incidencia pendiente, consulta personal. **Secundario:** asignación, atención, catálogos, indicadores y reportes. |
| **Docente** | Principal en el registro y consulta de incidencias personales. Secundario en la atención y reportes. | Reportar problemas que afecten actividades académicas y consultar el seguimiento de sus propios reportes. | Solicitar registro de cuenta con correo institucional; iniciar sesión una vez aprobado; crear incidencias; editar sus incidencias mientras estén en estado **Pendiente**; consultar estado, historial y solución final de sus propias incidencias. | Su perfil; sus propias incidencias; historial de sus incidencias; solución aplicada; nombre del soporte que resolvió su incidencia. | **Principal:** registro de cuenta, creación y edición de incidencia pendiente, consulta personal. **Secundario:** asignación, atención, catálogos, indicadores y reportes. |
| **Personal de soporte** | Principal en la atención, actualización de estados y resolución. Secundario en registro de cuentas, administración y reportes. | Atender y resolver las incidencias que le sean asignadas dentro de las categorías para las cuales fue autorizado. | Iniciar sesión con cuenta creada por el administrador; consultar incidencias asignadas; ver nombre y correo institucional del reportante; cambiar estado de **Asignada** a **En proceso**; cambiar estado de **En proceso** a **Resuelta**; registrar una breve descripción de la solución final. | Su perfil; incidencias asignadas; descripción, categoría, prioridad y ubicación de incidencias asignadas; historial de estas; nombre y correo institucional del reportante; solución registrada por sí mismo. | **Principal:** atención, cambio de estado y resolución de incidencias asignadas. **Secundario:** aprobación de cuentas, asignaciones, catálogos, reportes e indicadores. |
| **Administrador** | Principal en la administración operativa y global del sistema. | Administrar usuarios, roles, catálogos, autorizaciones de soporte, asignaciones e información global del sistema. | Crear cuentas de soporte y coordinador; aprobar o activar cuentas de alumno y docente; desactivar cuentas; administrar roles; administrar categorías, prioridades y ubicaciones; asociar soporte a categorías; asignar incidencias; consultar indicadores y reportes globales en pantalla. | Todos los usuarios y estados de cuenta; catálogos; todas las incidencias; historial de incidencias; asignaciones; indicadores y reportes globales. | **Principal:** gestión de cuentas, roles, catálogos, autorizaciones por categoría, asignaciones e indicadores globales. **Secundario:** atención operativa de incidencias, salvo que se defina expresamente otra facultad. |
| **Coordinador** | Principal en supervisión y consulta de gestión por área. Secundario en la operación de incidencias. | Supervisar el comportamiento de las incidencias de su área mediante indicadores y reportes consultados en pantalla. | Iniciar sesión con cuenta creada por el administrador; consultar indicadores y reportes correspondientes a su área. | Indicadores y reportes de su área; el detalle exacto de incidencias y datos personales visibles requiere confirmación. | **Principal:** consulta de indicadores y reportes por área. **Secundario:** gestión de cuentas, catálogos, asignaciones, actualización de estados y resolución. |

## 2. Matriz de actores por módulo

| **Módulo** | **Alumno** | **Docente** | **Personal de soporte** | **Administrador** | **Coordinador** |
| --- | --- | --- | --- | --- | --- |
| **Cuentas** | Puede solicitar una cuenta usando correo institucional. Su cuenta queda pendiente hasta aprobación. Puede iniciar sesión solo si está activa. No administra usuarios ni roles. | Puede solicitar una cuenta usando correo institucional. Su cuenta queda pendiente hasta aprobación. Puede iniciar sesión solo si está activa. No administra usuarios ni roles. | No se registra libremente. Su cuenta es creada por el administrador. Puede iniciar sesión mientras esté activa. | Crea cuentas de soporte y coordinador; revisa solicitudes de alumno y docente; confirma rol; activa o desactiva cuentas; administra usuarios y roles. | No se registra libremente. Su cuenta es creada por el administrador. Puede iniciar sesión mientras esté activa. No administra cuentas ni roles. |
| **Incidencias** | Crea incidencias propias. Mientras estén **Pendientes**, puede editar descripción, categoría, prioridad y ubicación. Consulta exclusivamente sus incidencias, historial y solución final. No puede cancelar, asignar, resolver ni reabrir. | Crea incidencias propias. Mientras estén **Pendientes**, puede editar descripción, categoría, prioridad y ubicación. Consulta exclusivamente sus incidencias, historial y solución final. No puede cancelar, asignar, resolver ni reabrir. | Consulta únicamente las incidencias que tenga asignadas. Puede revisar descripción, categoría, prioridad, ubicación e historial. No crea, edita datos iniciales, reasigna ni consulta incidencias de otros técnicos. | Consulta todas las incidencias y su historial para fines de gestión y asignación. Puede revisar datos de reportantes, categorías, prioridades, ubicaciones y estados. | Consulta reportes e indicadores de su área. Debe confirmarse si puede acceder al detalle individual de incidencias o solo a información consolidada. |
| **Asignaciones** | No asigna ni reasigna incidencias. Solo puede consultar quién resolvió finalmente su incidencia cuando esté resuelta. | No asigna ni reasigna incidencias. Solo puede consultar quién resolvió finalmente su incidencia cuando esté resuelta. | No se autoasigna ni reasigna. Atiende únicamente las incidencias asignadas a su cuenta. | Único rol que asigna incidencias. Solo puede asignar a soporte activo autorizado para la categoría de la incidencia. Administra las categorías que puede atender cada técnico. | No asigna ni reasigna incidencias. Puede supervisar resultados del proceso de asignación mediante indicadores y reportes de su área, según el alcance de datos que se confirme. |
| **Seguimiento** | Consulta estado e historial de sus propias incidencias. Ve creación, ediciones propias, asignación, cambios de estado y solución final. No agrega comentarios ni cambia estados. | Consulta estado e historial de sus propias incidencias. Ve creación, ediciones propias, asignación, cambios de estado y solución final. No agrega comentarios ni cambia estados. | Actualiza solo incidencias asignadas: **Asignada → En proceso** y **En proceso → Resuelta**. Para resolver, registra descripción breve de la solución. No agrega comentarios intermedios. | Consulta el historial completo de cualquier incidencia. No se acordó que cambie estados operativos; esa facultad corresponde al soporte asignado. | Consulta indicadores y reportes de seguimiento de su área. Debe definirse si ve el historial detallado de cada incidencia o únicamente métricas agregadas. |
| **Catálogos** | Usa categorías, prioridades y ubicaciones existentes al crear o editar incidencias pendientes. No crea, modifica ni elimina catálogos. | Usa categorías, prioridades y ubicaciones existentes al crear o editar incidencias pendientes. No crea, modifica ni elimina catálogos. | Consulta los valores de categoría, prioridad y ubicación de incidencias asignadas. No administra catálogos. | Gestiona categorías, prioridades, ubicaciones, roles y asociaciones de categorías con personal de soporte. | No administra catálogos. |
| **Reportes e indicadores** | No consulta reportes institucionales ni indicadores globales. Solo consulta sus propias incidencias. | No consulta reportes institucionales ni indicadores globales. Solo consulta sus propias incidencias. | No tiene acceso definido a indicadores personales o reportes de carga de trabajo; por ahora, consulta sus incidencias asignadas. | Consulta indicadores y reportes globales en pantalla. No habrá exportación en la primera versión. | Consulta indicadores y reportes en pantalla correspondientes a su área. No habrá exportación en la primera versión. |

## 3. Resumen de visibilidad de información

| **Tipo de información** | **Alumno** | **Docente** | **Soporte** | **Administrador** | **Coordinador** |
| --- | --- | --- | --- | --- | --- |
| Datos de su propia cuenta | Sí | Sí | Sí | Sí | Sí |
| Datos de otras cuentas | No | No | Solo nombre y correo del reportante de incidencias asignadas | Sí, gestión total | No definido |
| Incidencias propias | Sí | Sí | No aplica, salvo que también sea reportante y ello se habilite | Sí | Depende del área y del nivel de detalle por definir |
| Incidencias asignadas | No | No | Sí, solo las propias | Sí | Depende del área y del nivel de detalle por definir |
| Todas las incidencias | No | No | No | Sí | No; solo alcance de su área, pendiente de precisar |
| Historial de incidencias propias | Sí | Sí | Sí, para sus asignadas | Sí | Pendiente de definir |
| Nombre y correo del reportante | Solo los propios | Solo los propios | Sí, únicamente para incidencias asignadas | Sí | Pendiente de definir |
| Catálogos y asociaciones soporte-categoría | Solo consulta valores disponibles | Solo consulta valores disponibles | Solo consulta valores asociados a incidencias asignadas | Administración total | No |
| Indicadores y reportes | No | No | No definido | Globales | De su área |


4. Conflictos y permisos por resolver antes de diseñar la arquitectura
4.1 Desactivación de una persona de soporte con incidencias abiertas
Existe un conflicto entre dos reglas aprobadas:
- El administrador puede desactivar cuentas y bloquear su inicio de sesión.
- Una incidencia, una vez asignada, no puede reasignarse en la primera versión.
Si se desactiva a un técnico que tiene incidencias en estado Asignada o En proceso, ocurriría lo siguiente con las reglas actuales:
1. El técnico ya no podría iniciar sesión.
2. No podría cambiar las incidencias a En proceso ni Resuelta.
3. El administrador no podría reasignarlas a otro técnico.
4. Las incidencias quedarían bloqueadas permanentemente en su estado actual.
Por tanto, antes de diseñar la arquitectura debe aprobarse una excepción o restricción. Opciones recomendadas:
1. Impedir la desactivación si existen incidencias abiertas asignadas.
   El administrador debe esperar a que el técnico resuelva todas sus incidencias antes de desactivar su cuenta.
2. Permitir desactivar, pero obligar a resolver primero las incidencias abiertas mediante una reasignación excepcional.
   Esta opción contradice la regla actual de “sin reasignación”, pero evita incidencias bloqueadas.
3. Permitir desactivar y marcar las incidencias como bloqueadas o pendientes de decisión administrativa.
   Requeriría agregar un estado, una excepción de flujo o una acción administrativa adicional, lo cual amplía el alcance funcional.
Para el punto 4.1 elijo la opción 1. El administrador podrá desactivar la cuenta de una persona de soporte únicamente cuando ya no tenga incidencias en estado “Asignada” o “En proceso”.

Elijo esta regla porque en la primera versión las incidencias no se pueden reasignar. Si se desactiva la cuenta antes de terminar su trabajo, las incidencias quedarían abiertas sin que el técnico pudiera resolverlas.

Muéstrame cómo queda redactada esta regla para pegarla en mi matriz. Después explícame únicamente el punto 4.2 con un ejemplo de lo que vería el coordinador en su pantalla y espera mi decisión.
4.2 Alcance real del coordinador sobre los reportes de su área
Está acordado que el coordinador consulta indicadores y reportes de su área, pero debe definirse:
- Si los reportes mostrarán solo datos agregados, como cantidades por estado, categoría o prioridad.
- Si el coordinador podrá abrir el detalle de las incidencias pertenecientes a su área.
- Si podrá consultar el historial de dichas incidencias.
- Si podrá ver datos personales del reportante, como nombre o correo institucional.
Esta decisión afecta el modelo de autorización y la protección de datos personales.
4.3 Definición de “área” y pertenencia de una incidencia
Para que el coordinador consulte únicamente reportes de su área, debe definirse cómo se determina el área de una incidencia:
- Por ubicación.
- Por edificio, facultad, departamento o campus.
- Por categoría.
- Por una combinación de ubicación y categoría.
- Por asignación manual del administrador.
También debe definirse si un coordinador puede estar asociado a más de un área.
4.4 Cambio de categoría después de asignar una incidencia
El reportante puede editar la categoría solo mientras la incidencia está pendiente. Sin embargo, durante la atención puede detectarse que la categoría inicial es incorrecta.

Actualmente:
- El soporte no puede editar categoría.
- El administrador gestiona catálogos, pero no se ha acordado explícitamente si puede modificar la categoría de una incidencia ya asignada.
- No existe reasignación.
- El técnico asignado está autorizado según la categoría original.
Debe definirse si el administrador puede corregir la categoría de una incidencia asignada y qué ocurriría si el técnico asignado deja de ser válido para esa nueva categoría.
4.5 Incidencias de un reportante cuya cuenta fue desactivada
Aunque se acordó que las incidencias e historial se conservan al desactivar una cuenta, debe concretarse:
- Si el usuario podrá volver a acceder a sus incidencias si el administrador reactiva la cuenta.
- Si el administrador podrá crear una nueva cuenta para la misma persona y relacionarla con el historial anterior.
- Si las incidencias de cuentas desactivadas seguirán apareciendo en indicadores y reportes; la recomendación es que sí, para conservar la trazabilidad histórica.
4.6 Rechazo de solicitudes de alumno o docente
La fase 1 definió la aprobación de cuentas, pero no el tratamiento de solicitudes rechazadas. Debe definirse:
- Si existe un estado de cuenta Rechazada.
- Qué mensaje verá la persona al intentar iniciar sesión.
- Si el administrador debe registrar un motivo de rechazo.
- Si la persona podrá volver a enviar una solicitud de registro.
4.7 Gestión histórica de catálogos
El administrador gestiona categorías, prioridades y ubicaciones, pero debe definirse si puede eliminarlas físicamente.

La recomendación es evitar eliminar elementos utilizados en incidencias históricas y, en su lugar, permitir:
- Crear nuevos elementos.
- Editar su nombre cuando no afecte la interpretación histórica.
- Desactivar elementos para impedir su uso en nuevos reportes, manteniéndolos visibles en incidencias anteriores.
4.8 Indicadores mínimos de la primera versión
Antes de la arquitectura deben definirse los indicadores que se mostrarán, al menos para coordinador y administrador. Por ejemplo:
- Total de incidencias registradas.
- Incidencias por estado.
- Incidencias por categoría.
- Incidencias por prioridad.
- Incidencias por ubicación o área.
- Incidencias resueltas.
- Tiempo promedio de resolución.
- Incidencias abiertas por integrante de soporte.
La definición concreta determinará qué datos deben almacenarse, cómo se relacionan con las áreas y qué consultas deberá soportar el sistema.