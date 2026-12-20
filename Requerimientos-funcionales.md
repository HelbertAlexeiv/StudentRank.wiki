Son 47 requerimientos agrupados en 10 módulos.

## 1. Registro y cuentas

- **RF-01** Un estudiante registra la cuenta del grupo con su nombre, un correo cualquiera y una contraseña.
- **RF-02** En el mismo registro ingresa el nombre del grupo y los demás participantes, cada uno con nombres y apellidos en dos campos separados; quien registra queda como participante. No hay límite de participantes por grupo.
- **RF-03** El sistema rechaza un nombre de grupo que ya exista. Se asume que no habrá participantes con el mismo nombre completo.
- **RF-04** El grupo puede agregar, editar o quitar participantes en cualquier momento después del registro.
- **RF-05** Cualquier usuario inicia y cierra sesión, y recupera su contraseña por correo.
- **RF-06** El sistema maneja dos roles, Profesor y Grupo, y restringe cada vista y endpoint según el rol.
- **RF-07** Existe una sola cuenta de profesor, creada al desplegar el sistema; no hay autorregistro de profesores.

## 2. Cursos y grupos

- **RF-08** El profesor crea, edita y archiva cursos (nombre, semestre, descripción).
- **RF-09** Cada curso tiene un código de invitación que el profesor puede regenerar o desactivar.
- **RF-10** Un grupo se une a un curso ingresando el código.
- **RF-11** Un curso admite como máximo 15 grupos; al llegar a ese número, el código deja de aceptar inscripciones.
- **RF-12** El profesor administra los grupos desde su panel: los crea, consulta, edita (nombre y participantes), elimina y los retira de un curso. Al crear un grupo, el profesor define el correo y la contraseña de su cuenta.
- **RF-13** El grupo ve sus cursos y, dentro de cada uno, sus actividades y rankings.

## 3. Panel de actividades

- **RF-14** El profesor crea, edita, duplica y elimina retos desde un panel.
- **RF-15** Cada reto tiene título, instrucciones, fecha y hora de inicio, fecha y hora de fin y una duración máxima del intento (obligatoria).
- **RF-16** Un reto se asigna a uno o varios cursos y se puede reutilizar en otro semestre copiándolo.
- **RF-17** Las preguntas de un reto quedan bloqueadas para edición en cuanto un grupo lo inicia.
- **RF-18** El profesor ve una vista previa del reto tal como lo verá un grupo.
- **RF-19** Cada reto muestra su estado: borrador, programado, abierto, cerrado, calificado, ranking publicado.

## 4. Preguntas

- **RF-20** El profesor agrega preguntas y tipos de respuestas de forma visual
- **RF-21** Tipos soportados: numérica con tolerancia, selección única y selección múltiple, (considerar agregar más tipos si se puede).
- **RF-22** Existe un tipo de pregunta abierta, calificada manualmente por el profesor.
- **RF-23** El profesor define el puntaje total del reto, entre 1 y 100, y asigna a cada pregunta una parte de ese total; el sistema avisa si la suma no coincide.
- **RF-24** Al guardar, el sistema valida que la pregunta esté completa (enunciado, al menos un campo de respuesta, y la respuesta correcta en los campos de calificación automática), señala los errores y muestra la vista previa de la pregunta.

## 5. Resolución del reto

- **RF-25** El grupo ve los retos de su curso con su estado, fechas y duración máxima.
- **RF-26** El grupo puede iniciar el reto en cualquier momento dentro de la ventana de fechas; el inicio queda registrado.
- **RF-27** Hay un único intento: no se puede reiniciar ni editar después de enviarlo.
- **RF-28** Las respuestas se guardan automáticamente; si se cae la conexión, el grupo retoma donde iba y el tiempo sigue corriendo.
- **RF-29** Se muestra el tiempo restante: lo que ocurra primero entre el fin de la duración máxima y la hora de cierre del reto.
- **RF-30** El sistema pide confirmación antes de enviar.
- **RF-31** Al agotarse el tiempo, el intento se envía automáticamente con lo que lleve respondido.
- **RF-32** El servidor guarda la fecha y hora de envío (campo datetime) de cada intento; es el criterio de desempate del ranking.

## 6. Calificación

- **RF-33** Las preguntas cerradas se califican automáticamente al enviar.
- **RF-34** El profesor ve la lista de envíos de un reto y califica cada pregunta abierta con puntaje y comentario escrito.
- **RF-35** El profesor puede corregir manualmente un puntaje automático.
- **RF-36** El panel muestra el avance de calificación (ej. 12 de 15 envíos calificados).

## 7. Ranking

- **RF-37** Cada reto tiene su propio ranking en cada curso.
- **RF-38** El ranking está oculto para los grupos hasta que el profesor lo publica con el botón de visibilidad (“ojito”); el profesor lo ve siempre.
- **RF-39** El botón de publicar solo se habilita con el reto cerrado y todos los envíos calificados.
- **RF-40** El orden y la nota siguen las reglas de la sección de reglas de negocio.
- **RF-41** Los grupos ven posición, nombre del grupo, puntaje, fecha y hora de envío y nota; nunca los nombres de los participantes.

## 8. Revisión de respuestas

- **RF-42** Con el ranking publicado, el grupo revisa su intento: sus respuestas, cuáles acertó, las respuestas correctas y los comentarios del profesor en las preguntas abiertas.
- **RF-43** Solo las preguntas abiertas llevan comentario del profesor.

## 9. Exportación

- **RF-44** El profesor descarga un Excel por curso con una hoja por actividad; cada hoja tiene dos columnas, nombre completo y nota, con una fila por participante y la nota de su grupo, en orden de ranking.
- **RF-45** La hoja incluye a los participantes actuales de todos los grupos inscritos; los de grupos con nota 0.00 también aparecen.

## 10. Demo pública

- **RF-46** Existe una versión demo que funciona solo en el frontend con datos simulados, sin registro.
- **RF-47** La demo permite cambiar entre vista de profesor y de grupo, y se reinicia al recargar la página.
