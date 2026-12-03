# Pregunta 1 - Planificación de una funcionalidad nueva  - Programar reportes PDF automáticos por email.

## Contexto

Un cliente te pide una nueva funcionalidad para su plataforma: quiere que los usuarios puedan programar reportes PDF automáticos por email cada semana, con datos personalizados según su perfil.

## Ejercicio

Describe los pasos que seguirías para diseñar e implementar esta funcionalidad desde cero.

Incluye:

- Qué preguntas harías al cliente antes de empezar

Para empezar, me gustaría entender bien qué os está pasando ahora y qué queréis solucionar con estos reportes. Y quién los va a leer en el día a día.
Cuando habláis de que cada uno reciba datos según su perfil, contadme cómo os lo imagináis. ¿Depende de su puesto o departamento, de lo que tiene permiso para ver, o quiere cada persona elegir lo que le interesa?
También quiero saber cuánta libertad les damos: si pueden decidir qué día y a qué hora les llega y qué incluye, o preferís darles algo ya montado. Hemos hablado de un envío semanal, pero ¿creéis que más adelante os lo pedirán diario o mensual? Y cuando decís "semanal", ¿pensáis en la semana de lunes a domingo o en los siete días anteriores al envío?
Sobre la información, ayudadme a situar de dónde sale. ¿Está toda en la plataforma o hay que traer algo de otras herramientas?
Si tenéis algún ejemplo del reporte, aunque sea un Excel o un boceto, me vendría genial verlo. Así sabemos si necesita gráficas o varios idiomas. Y si una semana alguien no tiene nada que contar, ¿le escribimos igualmente o mejor no molestar?
Para dimensionarlo bien, ¿de cuántas personas estamos hablando hoy y cuántas esperáis tener dentro de un tiempo?
Hay un tema que quiero cuidar especialmente: ¿los reportes van a incluir información personal o delicada? Según lo que sea, vemos si se puede adjuntar al correo o es más seguro que entren a la plataforma para descargarlo. De paso, me gustaría saber cuánto tiempo queréis guardar esos documentos y si alguien en vuestro equipo lleva la parte de protección de datos.
Por último, ¿os imagináis que estos reportes lleguen a alguien de fuera, como una gestoría o un cliente vuestro?

- Qué decisiones técnicas evaluarías (lenguaje, herramientas, estructura)
Lenguaje utilizaria PHP porque ya existe una funcionalidad muy parecida que podriamos utilizar.
En este caso podria ser con Laravel, porque su estructura es mucho mas sencilla y comoda a la hora de entrender y enviar mails.

- Cómo lo dividirías en tareas para el equipo
Lo primero sería explicar la funcionalidad a todo el equipo, para que todos sepamos en qué estamos trabajando y por qué se envían estos correos. No quiero que nadie conozca solo su parte sin entender el conjunto.
Después repartiría las tareas según la experiencia de cada persona y dónde crea que puede aportar más. Yo tendría la visión global y apoyaría a quien lo necesite.
Aunque cada uno tenga su responsabilidad, me gustaría que todos participaran en el proyecto, con reuniones cortas de seguimiento y revisando el código entre nosotros. Así es más fácil detectar errores, compartir ideas y encontrar entre todos la mejor solución.
Por ejemplo, una persona se encargaría de los datos y la generación del PDF, otra de la programación y los envíos, otra de la interfaz, y entre todos haríamos las pruebas.

- Cómo asegurarías su correcto funcionamiento en producción
Primero lo probaría en local y haría tests automáticos de lo más importante: que cada persona reciba solo sus datos, que el correo llegue el día y la hora correctos y que no se envíe dos veces.
Después lo pasaría a devel para comprobar el proceso completo, también con muchos usuarios a la vez y forzando errores, para ver cómo responde.
Al subirlo a producción, empezaría con un grupo pequeño de usuarios y, si todo va bien, lo abriría al resto.
Una vez en marcha, revisaría los logs y pondría avisos para enterarnos si un reporte falla o no se envía, sin esperar a que nos lo diga el cliente. Los envíos fallidos se reintentarían, y tendríamos la opción de pausarlos si surge un problema grave.

# Pregunta 2 - Migración de base de datos en entorno crítico

## Contexto

Tu equipo debe migrar la base de datos de una aplicación en producción de MySQL a MariaDB. El sistema tiene alta disponibilidad y está operativo 24/7, con usuarios activos en tiempo real. Cualquier corte puede tener impacto comercial.

## Ejercicio

Explica cómo planificarías esta migración paso a paso.

Incluye:

 - Qué comprobaciones harías antes de migrar (compatibilidad, dependencias, rendimiento)
 Lo primero que miraria son las versiones donde lo tenemos y a donde lo queremos migrar.
 revisaría las columnas JSON (su formato es distinto), las collations y el método de autenticación del usuario de replicación, además de procedimientos, triggers y consultas complejas.
 Haría una lista de todo lo que usa la base de datos, como la aplicación, tareas programadas, informes e integraciones. Para ver donde podria fallar en caso de error.
 Y miraria los tiempos de ejecucion y cuanto ganamos haciendo este cambio.

 - Cómo garantizarías integridad de datos y cero pérdida.
 Lo primero que haria seria una copia de seguridad de toda la base de datos completa. Y aunque pasemos los datos a MariaDB seguiria con la base de datos MYSQL activa por si acaso tenemos que volver durante las primeras semanas.


 - Cómo ejecutarías la migración con mínima o nula interrupción
 Miraria la hora en la que se tiene menos transito, normalmente en la madrugada. Avisaria de que a esa hora se hara una migracion de la base de datos para que no trabajen durante esos minutos y una vez terminara y realizara la pruebas oportunas avisaria de que ya se puede utilizar de nuevo.

 - Qué pruebas y planes de reversión implementarías
Probaria en devel con una carga parecida de datos apuntrado a la otra base de datos. Que habria cargado con los datos de la Copia de seguridad y ahi poder probar fallos y ver el rendimiento.
Comprobaria las dependencias y miraria si todo esta correcto.
