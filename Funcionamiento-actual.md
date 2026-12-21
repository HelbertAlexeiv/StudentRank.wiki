# Funcionamiento actual y decisiones de uso

Esta guía complementa los requerimientos y el modelo de datos con reglas operativas de la implementación actual. Las páginas originales de la wiki se conservan; esta página aclara límites y decisiones que se concretaron durante el desarrollo.

## Cursos y grupos

- Un curso se identifica por la combinación de nombre y semestre; no se pueden crear dos cursos con la misma combinación, aunque cambien las mayúsculas.
- Cada curso admite hasta 15 grupos inscritos.
- Una actividad puede asignarse a varios cursos. Su visibilidad general se controla desde la actividad, mientras que la publicación de notas y de revisión se administra por cada curso.

## Actividades y preguntas

### Cantidad y puntaje

- No hay un máximo funcional configurado para la cantidad de preguntas. El campo de orden de pregunta es un entero pequeño positivo con límite técnico de 32.767; no debe interpretarse como una cantidad recomendada.
- El puntaje total de una actividad debe estar entre 1 y 100. La suma de los puntajes de sus preguntas debe coincidir exactamente con el total antes de publicarla.
- Hay preguntas numéricas con tolerancia, de selección única, de selección múltiple y abiertas. Las respuestas cerradas se califican automáticamente; las abiertas requieren revisión docente.
- Para publicar una actividad se necesita asignarla al menos a un curso y agregar preguntas válidas.
- No se permiten títulos de actividad repetidos dentro de un mismo curso, sin distinguir mayúsculas y minúsculas. El mismo título sí puede usarse en cursos distintos.

### Edición y eliminación

- Cuando ningún grupo ha iniciado un intento, el docente puede editar las preguntas y el puntaje, además de los demás datos de la actividad.
- Al crearse el primer intento en cualquiera de los cursos asignados, las preguntas y el puntaje quedan bloqueados. Se pueden ajustar datos no estructurales, como fechas e instrucciones, y cambiar la visibilidad de la actividad.
- No se puede retirar de la actividad un curso que ya tenga intentos.
- La actividad solo se puede eliminar si todavía no tiene intentos en ninguno de sus cursos. El botón se oculta en ese caso y el servidor también rechaza el borrado.
- Si ya hay intentos y se quiere impedir que nuevos grupos respondan, se puede desactivar la visibilidad en lugar de eliminar la actividad; así se conservan las respuestas existentes.

## Intentos y reinicio

- Cada grupo tiene un intento por actividad y curso. Las respuestas se guardan automáticamente y el envío cierra el intento.
- Como excepción operativa, el docente puede reiniciar desde **Envíos** un intento que todavía no se haya enviado y cuyo tiempo no haya vencido. El reinicio elimina las respuestas guardadas de ese borrador para permitir un intento nuevo.
- No se puede reiniciar un intento enviado ni uno cuyo plazo ya venció.

## Calificación, notas y revisión

### Calificar

- Las preguntas cerradas se califican al enviar. El docente puede corregir manualmente un puntaje automático.
- Las respuestas abiertas las califica el docente con un puntaje y, opcionalmente, un comentario. Los comentarios se permiten solo para preguntas abiertas.
- La publicación de notas espera a que la actividad cierre y a que todos los intentos enviados estén calificados.

### Publicar notas

- El ranking y la nota se calculan por actividad y curso, con la fórmula de [Reglas de ranking y nota](Reglas-de-ranking-y-nota).
- El docente puede publicar las notas desde el panel **Envíos** o desde el detalle de **Rankings**. Antes de publicarlas, puede revisar una vista previa docente.
- La nota y el ranking quedan visibles para los grupos inscritos en ese curso solo después de publicarlos. La publicación se controla por actividad y curso.
- En el detalle docente, la selección de grupos solo filtra las filas que aparecen en la tabla. Todos comienzan seleccionados; cambiar la selección no recalcula posiciones ni notas, no modifica la publicación y no limita lo que pueden consultar los estudiantes.

### Publicar revisión

- La revisión es independiente de la publicación de notas. El docente puede mostrar u ocultar las respuestas correctas, las respuestas del grupo y los comentarios disponibles desde **Envíos**, para cada curso.
- La revisión puede publicarse aunque la actividad siga pendiente de calificación o el ranking no se haya publicado. Los grupos con un intento enviado pueden verla cuando el docente la habilita.
- Publicar la revisión no hace visibles las notas finales: para eso se debe publicar el ranking por separado.

## Formularios y confirmaciones

- Los formularios validan campos obligatorios, fechas, puntajes y duplicados antes de guardar; el servidor vuelve a validar los datos.
- Después de crear un curso, grupo o inscripción, los campos de creación se limpian y el formulario se cierra cuando corresponde. Al editar, los datos guardados se mantienen en el formulario para poder revisarlos.
- En las operaciones que usan la notificación global, los avisos de éxito y error aparecen en la parte superior de la pantalla y desaparecen después de unos segundos.

