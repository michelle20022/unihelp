UniHelp | Fase 1. Conversación con Cline
Último avance registrado. Cline entregó el análisis consolidado de la fase 1 para revisión del equipo. El documento reúne las reglas de cuentas, prioridades, asignaciones e historial. La entrega está registrada antes del anexo con la propuesta inicial.

Aclaración sobre las asignaciones. En la propuesta inicial Cline incluyó al coordinador entre quienes podían asignar incidencias. En mi respuesta a los puntos 9 y 10 reservé las asignaciones al administrador. El coordinador supervisa su área y consulta los indicadores y reportes correspondientes.

Mi mensaje inicial
Actúa como analista de sistemas. Estoy desarrollando UniHelp, una aplicación web para mi universidad. Actualmente las fallas de internet, computadoras, proyectores, mobiliario e instalaciones se reportan de manera informal. Esto dificulta saber quién atiende cada problema y si ya quedó resuelto.

Considera cinco actores: alumno, docente, personal de soporte, administrador y coordinador. El sistema debe permitir el registro e inicio de sesión, el reporte de incidencias con descripción, categoría y prioridad, la asignación de responsables y el seguimiento por estados: pendiente, asignada, en proceso y resuelta. También debe conservar el historial y mostrar indicadores y reportes.

Presenta en el chat la descripción formal del problema, el objetivo general, los objetivos específicos, el alcance inicial, los requerimientos funcionales y no funcionales, las reglas de negocio y los riesgos.

Señala qué decisiones de permisos necesitan mi confirmación. Espera mi revisión antes de proponer tecnologías o escribir código.

## Preguntas iniciales de Cline sobre permisos
El análisis que dio origen a estas preguntas se conserva completo en el anexo. A continuación aparecen los diez temas que Cline propuso revisar.

Decisiones de permisos que requieren tu confirmación

Antes de definir tecnologías o implementar, necesito confirmar estas reglas de autorización:
1. Registro de cuentas
¿Quién puede crear cuentas?
- ¿Los alumnos y docentes se registran libremente con correo institucional?
- ¿El personal de soporte, administradores y coordinadores son creados únicamente por un administrador?
- ¿Las cuentas requieren aprobación antes de poder utilizarse?
2. Creación de incidencias
¿Todos los roles pueden registrar incidencias?
- Alumno.
- Docente.
- Personal de soporte.
- Administrador.
- Coordinador.
Mi propuesta inicial: todos pueden registrar, pero con diferentes capacidades de consulta y administración.
3. Visibilidad de incidencias
¿Quién puede ver qué reportes?

Decisiones necesarias:
- ¿Alumnos y docentes solo ven sus propias incidencias?
- ¿Pueden ver incidencias generales de su edificio, área o facultad?
- ¿El personal de soporte puede ver todas las incidencias o solo las asignadas y las de su especialidad?
- ¿El coordinador ve las incidencias de una unidad específica o de toda la universidad?
- ¿El administrador tiene acceso total?
4. Asignación y reasignación
¿Quién puede asignar responsables?

Opciones a confirmar:
1. Solo el administrador.
2. Administrador y coordinador.
3. Administrador, coordinador y personal de soporte mediante autoasignación.
4. El sistema asigna automáticamente según categoría o área.
También debe definirse quién puede reasignar una incidencia ya atendida.
5. Cambio de prioridad
¿Quién puede modificar la prioridad?

## Propuesta inicial:
- Alumno y docente: seleccionan una prioridad sugerida al reportar.
- Personal de soporte: puede proponer ajuste, pero no confirmarlo.
- Coordinador y administrador: pueden establecer o modificar la prioridad definitiva.
Esto debe confirmarse, especialmente para evitar que todos los reportes se marquen como críticos.
6. Cambio de estados
Debe confirmarse qué roles pueden realizar cada transición:

| Acción | Roles propuestos |
| --- | --- |
| Crear incidencia pendiente | Todos los roles autorizados |
| Cambiar a asignada | Administrador y coordinador |
| Cambiar a en proceso | Responsable asignado, coordinador y administrador |
| Marcar como resuelta | Responsable asignado, coordinador y administrador |
| Reabrir una incidencia | Por definir |


7. Confirmación de solución
¿El alumno o docente que reportó debe confirmar que la incidencia fue solucionada?

Opciones:
1. El soporte puede cerrar directamente como resuelta.
2. El soporte la marca como resuelta y el reportante puede confirmar o solicitar reapertura.
3. Solo el coordinador o administrador puede cerrar definitivamente.
4. Se usa un estado adicional de “en validación”; esto ampliaría el flujo inicialmente solicitado.
8. Edición y eliminación de incidencias
Debe definirse:
- ¿El reportante puede editar una incidencia después de crearla?
- ¿Puede cancelar una incidencia si ya no es necesaria?
- ¿Se permite eliminar incidencias o solo archivarlas?
- ¿Quién puede modificar categoría, ubicación o descripción una vez que ya fue asignada?
9. Gestión de catálogos y usuarios
¿Quién puede administrar categorías, prioridades, ubicaciones, cuentas, roles y estados?

## Mi propuesta inicial: 
solo administrador, con coordinadores posiblemente autorizados para gestionar categorías o asignaciones de su área.
10. Acceso a reportes e indicadores
¿Quién podrá consultar y exportar indicadores y reportes?

## Propuesta inicial:
- Alumno y docente: solo sus propios reportes.
- Personal de soporte: sus incidencias asignadas y estadísticas personales.
- Coordinador: indicadores y reportes de su área.
- Administrador: indicadores y reportes globales.
Quedo a la espera de tu revisión, especialmente de las decisiones de permisos anteriores. No propondré tecnologías ni escribiré código hasta contar con tu validación.
Mi respuesta general y la interpretación inicial de Cline
Mi respuesta a los diez temas
todo esta correcto

## Respuesta de Cline

Perfecto. Queda aprobada la definición inicial de UniHelp, incluyendo el alcance, requisitos, reglas de negocio, riesgos y la propuesta de permisos.

Como base de trabajo, se tomarán las siguientes decisiones:
- Todos los roles autorizados pueden registrar incidencias.
- Alumnos y docentes consultan únicamente sus propios reportes.
- Personal de soporte consulta sus incidencias asignadas y sus indicadores personales.
- Coordinadores consultan, asignan y supervisan las incidencias de su área.
- Administradores cuentan con acceso global al sistema, usuarios, catálogos, incidencias, indicadores y reportes.
- La asignación y reasignación será responsabilidad de administradores y coordinadores.
- El responsable asignado podrá cambiar una incidencia a en proceso y marcarla como resuelta, dejando constancia de la solución.
- Los cambios de prioridad definitivos serán gestionados por coordinadores y administradores.
- Las incidencias no se eliminarán de forma habitual; se conservarán para fines de trazabilidad e historial.
- Los reportantes podrán consultar el avance y la resolución de sus propias incidencias.
- Los indicadores se segmentarán por nivel de acceso: personales para soporte, por área para coordinación y globales para administración.
Quedan como políticas operativas a concretar en una siguiente fase, sin afectar el análisis base:
- Si el reportante podrá solicitar la reapertura de una incidencia marcada como resuelta.
- Si se añadirá un estado futuro de “en validación” antes del cierre definitivo.
- Si habrá aprobación manual de cuentas nuevas o validación automática mediante correo institucional.
- Si las incidencias podrán incluir evidencias, como fotografías o archivos adjuntos.
- Si el sistema enviará notificaciones automáticas por correo u otro canal.
No propondré tecnologías ni escribiré código todavía, conforme a tu indicación. El siguiente paso recomendado sería elaborar los casos de uso, la matriz formal de permisos y el modelo de datos conceptual.
Mi primera aclaración sobre las asignaciones y los reportes
Mi mensaje a Cline
Quiero distinguir las incidencias personales de los reportes de gestión. Alumnos y docentes consultan el seguimiento de sus propias incidencias. Soporte atiende las que le asignen. El administrador gestiona usuarios, categorías y asignaciones. El coordinador supervisa y consulta indicadores y reportes. Para la primera versión propongo consultarlos en pantalla y dejar la exportación para después. Con esta aclaración, muéstrame la siguiente decisión pendiente de una en una y espera mi respuesta

## Respuesta de Cline

Entendido. Actualizo la distribución de permisos inicial:
- Alumnos y docentes: registran y consultan únicamente el seguimiento de sus propias incidencias.
- Personal de soporte: atiende las incidencias que le sean asignadas.
- Administrador: gestiona usuarios, categorías y asignaciones.
- Coordinador: supervisa la operación y consulta indicadores y reportes.
- Indicadores y reportes: se consultarán solo en pantalla en la primera versión; la exportación queda fuera del alcance inicial.
Siguiente decisión pendiente: registro y activación de cuentas

¿Las cuentas de alumnos y docentes deben quedar activas automáticamente cuando se registren con un correo institucional, o deben requerir aprobación previa de un administrador?

Opciones:
1. Activación automática con correo institucional.
2. Aprobación manual por un administrador antes de habilitar el acceso.
3. Registro deshabilitado: el administrador crea todas las cuentas.
Mi respuesta específica a los puntos 9 y 10
Mi mensaje a Cline
Sobre los puntos 9 y 10, propongo estas reglas para UniHelp:
1. Solo el administrador gestiona usuarios, roles, categorías, prioridades, ubicaciones y asignaciones.
2. Los estados serán pendiente, asignada, en proceso y resuelta. El personal de soporte puede actualizar el estado de las incidencias que tenga asignadas.
3. Los alumnos y docentes pueden consultar sus propias incidencias y ver su historial. El coordinador puede consultar indicadores y reportes de su área. El administrador puede consultar los reportes globales.
4. Para esta primera versión, los reportes se consultarán en pantalla. Dejaremos la exportación como una mejora posterior.
Incorpora estas decisiones al análisis. Después, hazme una sola de las preguntas que todavía falten por resolver y espera mi respuesta.

Respuesta de Cline

He incorporado las siguientes decisiones al análisis de UniHelp:
Gestión administrativa
Solo el administrador podrá gestionar:
- Usuarios.
- Roles.
- Categorías.
- Prioridades.
- Ubicaciones.
- Asignaciones de incidencias.
Estados y atención de incidencias
Los estados oficiales serán:
1. Pendiente.
2. Asignada.
3. En proceso.
4. Resuelta.
El personal de soporte podrá actualizar el estado únicamente de las incidencias que le hayan sido asignadas.

Se mantiene la obligación de conservar el historial de cada cambio de estado, indicando usuario, fecha y hora.
Consulta de incidencias, indicadores y reportes
- Alumnos y docentes: podrán consultar exclusivamente sus propias incidencias y su historial.
- Personal de soporte: atenderá únicamente las incidencias asignadas a su cuenta.
- Coordinador: podrá consultar indicadores y reportes correspondientes a su área.
- Administrador: podrá consultar reportes e indicadores globales del sistema.
Reportes
En la primera versión, los reportes e indicadores estarán disponibles solo para consulta en pantalla.

La exportación a formatos como PDF, Excel o CSV quedará registrada como una mejora futura y no formará parte del alcance inicial.
Activación de las cuentas de alumnos y docentes
Siguiente decisión pendiente: activación de cuentas

Cuando un alumno o docente se registre usando su correo institucional, ¿cómo debe activarse su cuenta?
1. Activación automática: puede iniciar sesión inmediatamente después de registrarse.
2. Aprobación administrativa: queda pendiente hasta que un administrador la active.
3. Sin autorregistro: únicamente el administrador puede crear cuentas.
Mi respuesta a Cline
Elijo la opción 2. Cuando un alumno o docente se registre con su correo institucional, su cuenta quedará pendiente de aprobación.

Si intenta iniciar sesión mientras está pendiente, verá el mensaje “Tu cuenta está pendiente de aprobación por el administrador”.

El administrador revisará la solicitud, confirmará si le corresponde el rol de alumno o docente y activará la cuenta. A partir de ese momento podrá iniciar sesión. Las cuentas de soporte y coordinador las creará el administrador.

Incorpora esta regla al análisis de UniHelp. Si quedan decisiones pendientes, hazme la siguiente pregunta de una en una. Cuando terminemos, muéstrame el análisis completo de la fase 1 para revisarlo.

Confirmación de Cline

He incorporado la siguiente regla al análisis de UniHelp:
Registro, aprobación y activación de cuentas
Los alumnos y docentes podrán registrarse usando su correo institucional.

Después del registro, la cuenta se creará con el estado pendiente de aprobación.

Mientras la cuenta esté pendiente, el usuario no podrá iniciar sesión y verá el mensaje:
“Tu cuenta está pendiente de aprobación por el administrador”.

El administrador revisará la solicitud, verificará si el usuario corresponde al rol de alumno o docente y, si procede, activará la cuenta.

Una vez activada, la persona podrá iniciar sesión y utilizar las funciones autorizadas para su rol.

Las cuentas de personal de soporte y coordinadores no se registrarán libremente; serán creadas directamente por el administrador.

El administrador será responsable de gestionar la activación, desactivación y asignación de roles de las cuentas.

Motivo que anoté en mi evidencia personal

Elegí la aprobación administrativa porque cada persona puede hacer su propio registro y el administrador puede revisar qué permisos le corresponden. Por ejemplo, si un alumno solicita por error el rol de docente, el administrador puede corregirlo antes de activar la cuenta. Así, desde el primer inicio de sesión, cada usuario tiene acceso a las funciones que le corresponden.
Validación y cierre de una incidencia resuelta
Siguiente decisión pendiente: validación de una incidencia resuelta

Cuando el personal de soporte marque una incidencia como resuelta, ¿qué debe ocurrir?
1. Cierre inmediato: la incidencia queda resuelta definitivamente cuando soporte registra la solución.
2. Confirmación del reportante: soporte la marca como resuelta, pero el alumno o docente puede confirmar que la solución fue satisfactoria o solicitar su reapertura.
3. Validación del administrador: soporte propone la resolución y el administrador debe validarla antes de que la incidencia quede resuelta.
Mi respuesta a Cline
Elijo la opción 1, cierre inmediato. La persona de soporte asignada podrá cambiar la incidencia de “En proceso” a “Resuelta” al registrar una breve descripción de la solución aplicada.

“Resuelta” será el estado final. En el historial quedarán la solución, el nombre de quien la registró, la fecha y la hora. El alumno o docente que reportó la incidencia podrá consultar esos datos.

Elegí esta opción porque quiero que el proceso sea sencillo y que la persona que hizo el reporte pueda saber cómo se resolvió su problema.

Incorpora esta regla al análisis de UniHelp. Hazme la siguiente pregunta pendiente de la fase 1. Si ya resolvimos todas, muéstrame el análisis completo para revisarlo.

Confirmación de Cline

He incorporado esta regla al análisis de UniHelp:
Resolución y cierre de incidencias
El estado “Resuelta” será el estado final de una incidencia.

La persona de soporte asignada podrá cambiar una incidencia de “En proceso” a “Resuelta”.

Para realizar este cambio, deberá registrar una breve descripción de la solución aplicada.

Al resolver una incidencia, el sistema guardará en el historial:
- La descripción de la solución.
- El nombre de la persona de soporte que la registró.
- La fecha y hora de la resolución.
- El cambio de estado de “En proceso” a “Resuelta”.
El alumno o docente que creó el reporte podrá consultar el estado final y los datos de la solución aplicada.

Una incidencia resuelta no podrá reabrirse en la primera versión. Si el problema continúa o reaparece, deberá registrarse una nueva incidencia.
Edición o cancelación de incidencias pendientes
Siguiente decisión pendiente: edición o cancelación de incidencias

Antes de que una incidencia sea asignada, ¿el alumno o docente que la reportó podrá modificarla o cancelarla?
1. Puede editar y cancelar: mientras la incidencia esté en estado “Pendiente”, el reportante puede corregir la descripción, categoría, prioridad, ubicación o cancelar el reporte.
2. Solo puede editar: mientras esté “Pendiente”, puede corregir la información, pero no cancelarla.
3. No puede editar ni cancelar: una vez enviada, la incidencia solo podrá modificarse mediante la gestión del administrador.
Mi respuesta a Cline
Elijo la opción 2. Mientras una incidencia esté en estado “Pendiente”, solo el alumno o docente que la creó podrá editar su reporte. Podrá corregir la descripción y seleccionar otra categoría, prioridad o ubicación entre las opciones existentes. El administrador seguirá siendo quien gestione esos catálogos.

Cuando la incidencia pase a “Asignada”, el reportante podrá consultar su estado e historial. La cancelación por parte del reportante quedará fuera de esta primera versión.

Elegí esta opción porque permite corregir errores de captura antes de que soporte reciba el trabajo y evita que cambien los datos del reporte mientras alguien lo atiende.

Incorpora esta decisión al análisis. Hazme la siguiente pregunta pendiente de la fase 1. Si ya resolvimos todas, muéstrame el análisis completo para revisarlo.

Confirmación de Cline

He incorporado esta decisión al análisis de UniHelp:
Edición de incidencias por parte del reportante
Mientras una incidencia permanezca en estado “Pendiente”, únicamente el alumno o docente que la creó podrá editarla.

Durante ese estado, podrá modificar:
- Descripción.
- Categoría.
- Prioridad.
- Ubicación.
Las categorías, prioridades y ubicaciones disponibles serán administradas exclusivamente por el administrador.

Cuando la incidencia cambie al estado “Asignada”, el reportante ya no podrá modificarla; solo podrá consultar su estado, historial y, finalmente, la solución registrada.

La cancelación de incidencias por parte del reportante queda fuera del alcance de la primera versión.

Los cambios realizados durante la edición deberán quedar registrados en el historial de la incidencia, indicando qué se modificó, quién lo hizo, la fecha y la hora.
Ubicación de la incidencia
Siguiente decisión pendiente: ubicación de la incidencia

¿La ubicación debe ser un campo obligatorio al registrar una incidencia?
1. Obligatoria para todas las incidencias: el alumno o docente debe seleccionar una ubicación antes de enviar el reporte.
2. Opcional para todas las incidencias: se puede enviar el reporte sin indicar ubicación.
3. Obligatoria solo para ciertas categorías: por ejemplo, mobiliario, instalaciones, proyectores y computadoras; opcional para incidencias de internet.
Decisión registrada (resumen)

Se eligió la opción 3. La ubicación es obligatoria para computadoras, proyectores, mobiliario e instalaciones y opcional para internet y conectividad.

Confirmación de Cline

He incorporado esta decisión al análisis de UniHelp:
Ubicación de la incidencia
1. La ubicación será un campo disponible al registrar una incidencia.
2. Será obligatoria para las categorías:
   - Computadoras.
   - Proyectores.
   - Mobiliario.
   - Instalaciones.
3. Será opcional para la categoría:
   - Internet y conectividad.
4. Cuando una incidencia de internet afecte un espacio específico, el alumno o docente podrá indicar voluntariamente el aula, laboratorio, edificio u otra ubicación correspondiente.
5. El usuario seleccionará la ubicación entre las opciones previamente administradas por el administrador.
6. El sistema no permitirá enviar una incidencia de las categorías físicas indicadas si no se selecciona una ubicación válida.
Niveles y criterios de prioridad
Siguiente decisión pendiente: niveles de prioridad

¿Qué niveles de prioridad deberá ofrecer el sistema al crear o editar una incidencia pendiente?
1. Tres niveles: baja, media y alta.
2. Cuatro niveles: baja, media, alta y crítica.
3. Tres niveles con otra nomenclatura: por ejemplo, normal, urgente y crítica.
Decisión incorporada por Cline (resumen)

Se eligió la opción 1, con prioridad baja, media y alta.

Confirmación de Cline

He incorporado la decisión:
Prioridad de incidencias
El sistema manejará tres niveles de prioridad:
1. Baja.
2. Media.
3. Alta.
Los alumnos y docentes seleccionarán una prioridad al crear la incidencia o al editarla mientras permanezca en estado Pendiente. Las opciones de prioridad serán gestionadas únicamente por el administrador.

Pregunta de Cline sobre los criterios

Para que los reportes se clasifiquen de manera consistente, ¿confirmas los siguientes criterios?
1. Baja: el problema afecta de forma limitada y no interrumpe una actividad académica inmediata.
2. Media: el problema dificulta una actividad académica o administrativa, pero existe una alternativa temporal.
3. Alta: el problema impide o afecta gravemente una clase, servicio o actividad importante y requiere atención prioritaria.
Resultado en el análisis consolidado. Los tres criterios quedaron registrados en el apartado 7.
Desactivación de cuentas
Pregunta de Cline

¿El administrador podrá desactivar cuentas de usuarios cuando ya no deban acceder a UniHelp?
1. Sí, desactivación sin eliminar historial: la cuenta no podrá iniciar sesión, pero sus incidencias e historial se conservarán.
2. No: todas las cuentas aprobadas permanecerán activas.
3. Solo soporte y coordinadores: el administrador podrá desactivar esas cuentas, pero las de alumnos y docentes permanecerán activas.

## Resultado en el análisis consolidado.
 RF-05 y RF-06 establecen que solo las cuentas activas pueden iniciar sesión. El administrador puede desactivar una cuenta y se conservan la cuenta, sus incidencias y su historial.
## Entrega del análisis consolidado
Cline entregó el documento Análisis de Sistemas — UniHelp y lo marcó como listo para revisión. El entregable del proyecto corresponde a docs/analisis_problema.md. Contiene 25 requerimientos funcionales, 12 no funcionales y 33 reglas de negocio.

La versión entregada incluye estas decisiones de alcance:
- Alumnos y docentes con cuenta activa registran incidencias. Pueden editar las propias mientras están pendientes.
- Solo el administrador asigna incidencias y elige personal de soporte activo autorizado para la categoría. La reasignación queda fuera de la primera versión.
- El seguimiento incluye estados, historial automático y solución final. Los comentarios durante la atención se dejan para una versión posterior.
- Los coordinadores consultan indicadores y reportes de su área. El administrador puede consultarlos globalmente. La consulta se realiza en pantalla.

El apartado 13 deja siete detalles para diseño: la relación entre coordinadores, incidencias y áreas, los indicadores específicos, los campos adicionales de cuenta, la recuperación de contraseña, el tratamiento de cuentas rechazadas, la organización de ubicaciones y la eliminación o desactivación de registros de catálogos.
Anexo. Análisis inicial de Cline
## Esta fue la primera propuesta de Cline, anterior a la revisión de permisos y a las decisiones documentadas arriba.
Descripción formal del problema
En la universidad, las incidencias relacionadas con conectividad a internet, equipos de cómputo, proyectores, mobiliario e instalaciones se comunican actualmente por medios informales, como mensajes verbales, llamadas, chats o correos aislados. Este método provoca pérdida de información, duplicidad de reportes, demora en la atención y falta de trazabilidad.

No existe un mecanismo centralizado que permita identificar con precisión:
- Qué incidencias se han reportado.
- Quién las reportó y cuándo.
- Qué área o persona es responsable de atenderlas.
- En qué estado se encuentra cada caso.
- Cuánto tiempo tarda su resolución.
- Si el problema fue resuelto satisfactoriamente.
- Qué tipos de incidencias ocurren con mayor frecuencia.
UniHelp busca resolver esta situación mediante una aplicación web que centralice el registro, asignación, seguimiento, historial y análisis de incidencias universitarias.

## Objetivo general
Diseñar y desarrollar una aplicación web denominada UniHelp que permita gestionar de forma centralizada las incidencias reportadas por la comunidad universitaria, facilitando su registro, asignación, atención, seguimiento, resolución e identificación mediante indicadores y reportes.

## Objetivos específicos
- Permitir el registro e inicio de sesión de usuarios según su rol institucional.
- Facilitar el registro de incidencias con información clara y estructurada.
- Clasificar las incidencias por categoría y prioridad.
- Permitir la asignación de responsables para atender cada incidencia.
- Controlar el ciclo de vida de una incidencia mediante los estados: pendiente, asignada, en proceso y resuelta.
- Conservar un historial de cambios y actividades realizadas sobre cada reporte.
- Permitir a los usuarios consultar el avance de sus incidencias.
- Proporcionar a administradores y coordinadores indicadores para conocer el volumen, estado, prioridad y tiempos de atención de los reportes.
- Generar reportes que apoyen la toma de decisiones y la identificación de problemas recurrentes.

## Alcance inicial
La primera versión de UniHelp incluirá:
## Gestión de usuarios
- Registro de usuarios.
- Inicio y cierre de sesión.
- Gestión de perfiles y roles.
- Recuperación de acceso, si se define como requisito inicial.
## Registro de incidencias
- Creación de reportes de incidencias.
- Captura de descripción, categoría y prioridad.
- Registro automático de fecha, hora y usuario que reporta.
- Consulta de incidencias registradas.
## Seguimiento
- Visualización del estado actual de cada incidencia.
- Asignación de un responsable.
- Cambio controlado de estado.
- Registro de comentarios o actualizaciones.
- Conservación del historial de movimientos.
## Gestión administrativa
- Consulta y filtrado de incidencias por categoría, prioridad, estado, fecha, responsable y usuario reportante.
- Panel con indicadores básicos.
- Generación de reportes operativos.
## Categorías iniciales
- Internet y conectividad.
- Computadoras y equipo tecnológico.
- Proyectores y recursos audiovisuales.
- Mobiliario.
- Instalaciones.
- Otra categoría, si se considera necesaria.
Fuera del alcance inicial
Para evitar que la primera versión crezca demasiado, inicialmente quedarían fuera, salvo que decidas incluirlos:
- Integración con correo institucional, WhatsApp o sistemas externos.
- Notificaciones automáticas por correo, SMS o push.
- Aplicación móvil nativa.
- Carga de fotografías, videos o archivos adjuntos.
- Geolocalización o mapas de los edificios.
- Inventario detallado de activos tecnológicos.
- Medición formal de acuerdos de nivel de servicio (SLA).
- Integración con sistemas académicos o de identidad institucional.

## Requerimientos funcionales
RF-01. Registro de usuarios
El sistema deberá permitir que los usuarios se registren proporcionando, como mínimo, nombre, correo institucional, contraseña y rol, sujeto a las reglas de autorización que se definan.
RF-02. Inicio de sesión
El sistema deberá permitir que los usuarios autenticados ingresen mediante correo institucional y contraseña.
RF-03. Administración de perfiles
El sistema deberá permitir visualizar y actualizar la información básica del perfil de usuario.
RF-04. Registro de incidencias
El sistema deberá permitir a los usuarios autorizados crear un reporte de incidencia que incluya:
- Título o asunto.
- Descripción detallada.
- Categoría.
- Prioridad.
- Ubicación afectada, si se incluye en el alcance.
- Fecha y hora de registro.
- Usuario reportante.
RF-05. Identificación de incidencias
El sistema deberá asignar un identificador único a cada incidencia para facilitar su consulta y seguimiento.
RF-06. Consulta de incidencias
El sistema deberá permitir consultar incidencias individuales y listados de incidencias según los permisos del usuario.
RF-07. Clasificación por categoría
El sistema deberá permitir clasificar las incidencias en las categorías definidas por la institución.
RF-08. Priorización
El sistema deberá permitir asignar un nivel de prioridad a cada incidencia, por ejemplo: baja, media, alta y crítica.
RF-09. Asignación de responsables
El sistema deberá permitir asignar una incidencia a un miembro del personal de soporte responsable de atenderla.
RF-10. Cambio de estados
El sistema deberá permitir actualizar el estado de una incidencia conforme al flujo definido:
- Pendiente.
- Asignada.
- En proceso.
- Resuelta.
RF-11. Comentarios y actualizaciones
El sistema deberá permitir registrar comentarios o actualizaciones sobre una incidencia durante su atención.
RF-12. Historial de incidencias
El sistema deberá conservar un historial que registre, como mínimo:
- Creación del reporte.
- Cambios de prioridad.
- Cambios de estado.
- Asignaciones o reasignaciones.
- Comentarios agregados.
- Usuario que realizó cada acción.
- Fecha y hora de cada movimiento.
RF-13. Confirmación o cierre de resolución
El sistema deberá permitir registrar la solución aplicada al marcar una incidencia como resuelta. Debe definirse si el reportante puede confirmar o rechazar la solución.
RF-14. Filtros y búsqueda
El sistema deberá permitir buscar y filtrar incidencias por identificador, categoría, prioridad, estado, responsable, reportante, fecha y ubicación, según los permisos aplicables.
RF-15. Indicadores
El sistema deberá mostrar indicadores, como:
- Número total de incidencias.
- Incidencias pendientes.
- Incidencias asignadas.
- Incidencias en proceso.
- Incidencias resueltas.
- Incidencias por categoría.
- Incidencias por prioridad.
- Incidencias por responsable.
- Tiempo promedio estimado de resolución, si se define cómo calcularlo.
RF-16. Reportes
El sistema deberá permitir generar reportes filtrables y exportables —por ejemplo, en PDF o Excel/CSV, si se incluye— sobre la atención de incidencias.
RF-17. Gestión de catálogos
El sistema deberá permitir gestionar las categorías, prioridades, ubicaciones y usuarios, según los permisos administrativos que se definan.

## Requerimientos no funcionales
RNF-01. Seguridad
El sistema deberá proteger las credenciales mediante almacenamiento seguro de contraseñas y control de acceso basado en roles.
RNF-02. Privacidad
La información personal de los usuarios y los datos de las incidencias deberán ser visibles únicamente para los roles autorizados.
RNF-03. Usabilidad
La interfaz deberá ser clara, intuitiva y utilizable por alumnos, docentes, personal de soporte, administradores y coordinadores con una curva de aprendizaje baja.
RNF-04. Disponibilidad
El sistema deberá estar disponible desde navegadores web modernos durante los horarios definidos por la institución.
RNF-05. Rendimiento
Las operaciones comunes, como iniciar sesión, registrar una incidencia o consultar listados, deberán responder en un tiempo razonable bajo la carga esperada.
RNF-06. Compatibilidad
La aplicación deberá funcionar correctamente en versiones actuales de navegadores de escritorio y dispositivos móviles.
RNF-07. Integridad de datos
El sistema deberá evitar la pérdida o alteración no autorizada de la información y conservar registros históricos de las acciones relevantes.
RNF-08. Trazabilidad
Toda modificación importante de una incidencia deberá poder atribuirse a un usuario, fecha y hora.
RNF-09. Mantenibilidad
La solución deberá estructurarse de forma modular para permitir cambios futuros, como nuevas categorías, roles, estados o canales de notificación.
RNF-10. Accesibilidad
La interfaz debería considerar prácticas básicas de accesibilidad: contraste adecuado, etiquetas en formularios, navegación por teclado y mensajes de error comprensibles.
RNF-11. Respaldo y recuperación
La información deberá contar con mecanismos de respaldo y recuperación definidos antes de una puesta en producción.

## Reglas de negocio
1. Cada incidencia deberá tener un identificador único.
2. Toda incidencia deberá ser creada con el estado inicial pendiente.
3. No podrá marcarse una incidencia como asignada sin un responsable asociado.
4. Solo podrá pasar a en proceso una incidencia que haya sido asignada.
5. Para marcar una incidencia como resuelta, deberá registrarse una descripción de la solución aplicada.
6. Una incidencia resuelta conservará todo su historial; no deberá eliminarse físicamente sin un criterio administrativo excepcional.
7. Los cambios de estado, prioridad, responsable y categoría deberán registrarse en el historial.
8. El usuario reportante deberá poder consultar al menos las incidencias creadas por él, junto con sus estados y actualizaciones permitidas.
9. Un personal de soporte solo podrá atender las incidencias que le hayan sido asignadas, salvo que se autorice una política de autoasignación.
10. La prioridad podrá ser ajustada por un rol autorizado cuando la clasificación inicial no corresponda al impacto real.
11. Una incidencia podrá ser reasignada cuando el responsable original no corresponda al área competente o no pueda atenderla.
12. Las incidencias duplicadas deberán poder identificarse y relacionarse, sin perder el reporte original.
13. Debe definirse si una incidencia resuelta puede reabrirse y bajo qué condiciones.
14. Debe definirse si las incidencias se eliminan, se archivan o únicamente se desactivan de la visualización habitual.
15. El sistema deberá impedir que usuarios sin autorización consulten información sensible, como reportes de otros usuarios o incidencias de áreas restringidas.

### Riesgos identificados

| Riesgo | Impacto | Medida inicial de mitigación |
| --- | --- | --- |
| Requisitos ambiguos de permisos | Alto | Definir una matriz de permisos por rol antes del desarrollo. |
| Datos incompletos en los reportes | Medio | Validar campos obligatorios y ofrecer categorías/prioridades claras. |
| Reportes duplicados | Medio | Incluir búsqueda previa y una opción para relacionar duplicados. |
| Falta de adopción por parte de usuarios | Alto | Diseñar una interfaz simple y capacitar a los usuarios clave. |
| Resistencia del personal de soporte | Alto | Definir responsabilidades, beneficios operativos e indicadores transparentes. |
| Asignaciones incorrectas | Medio | Establecer responsables por categoría o área y permitir reasignaciones controladas. |
| Exposición de información sensible | Alto | Implementar autenticación, autorización por roles y trazabilidad. |
| Priorización inconsistente | Medio | Definir criterios institucionales para cada nivel de prioridad. |
| Información histórica alterada o eliminada | Alto | Usar bitácora de auditoría y políticas de conservación de datos. |
| Crecimiento del alcance inicial | Alto | Mantener una primera versión limitada y priorizar funcionalidades esenciales. |
| Falta de mantenimiento posterior | Medio | Documentar el sistema y definir responsables operativos y técnicos. |
| Dependencia de conectividad institucional | Medio | Considerar procedimientos de contingencia para registrar incidencias cuando el sistema no esté disponible. |