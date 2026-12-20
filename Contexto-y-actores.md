La plataforma es una alternativa ligera a Moodle centrada en retos: el profesor publica formularios con fecha de inicio, fecha de fin y duración máxima; cada grupo de estudiantes los resuelve una sola vez y cada reto genera su propio ranking, que se convierte en una nota entre 3.50 y 5.00. Stack: Django + DRF (backend), React + Vite + Tailwind (frontend), despliegue en Oracle Cloud Infrastructure.

**Actores**

| Actor | Qué hace en el sistema |
| --- | --- |
| Profesor | Único profesor de la plataforma. Crea cursos, administra grupos, gestiona los retos, califica preguntas abiertas, publica rankings y exporta notas. |
| Grupo | Cuenta que registra un estudiante con el nombre del grupo y sus participantes. Se une a cursos, resuelve retos, revisa sus respuestas y consulta rankings publicados. |
| Visitante (demo) | Prueba una versión solo-frontend con datos simulados, sin cuenta. |

**Glosario**

- **Curso**: espacio de una clase en un semestre (ej. Ingeco J2, Ingeco E2).
- **Grupo**: equipo de estudiantes con nombre único en la plataforma; lo registra uno de sus participantes o lo crea el profesor; un curso tiene como máximo 15.
- **Participante**: estudiante que pertenece a un grupo; se registra con nombres y apellidos y no tiene usuario propio.
- **Reto / actividad**: formulario con preguntas, ventana de fechas, duración máxima y ranking propio.
- **Intento**: la única resolución que un grupo hace de un reto; empieza al abrirlo y termina al enviarlo o al agotarse el tiempo.
- **Ranking**: orden de los grupos en un reto; oculto hasta que el profesor lo publica.

## Fuera de alcance

- Cuentas individuales por estudiante: los participantes solo existen como nombres dentro de su grupo.
- Subida de archivos.
- Entregas tardías o segundos intentos.
- Medidas antitrampa (barajar preguntas, detectar cambio de pestaña).
- Avisos por correo; el único correo que envía el sistema es el de recuperación de contraseña.
- Integración directa con Moodle o con el sistema de notas de la institución (se entrega el Excel).
- App móvil nativa; la web será responsive.
- Mantenimiento después del semestre de prueba, salvo acuerdo económico aparte.
