Diagrama entidad-relación de los modelos de Django (`backend/*/models.py`). La app `rankings` no tiene modelos: calcula el ranking, la nota y el Excel a partir de las demás.

```mermaid
erDiagram
    USUARIO ||--o| GRUPO : "es la cuenta de"
    GRUPO ||--o{ PARTICIPANTE : "tiene"
    GRUPO ||--o{ INSCRIPCION_CURSO : "se inscribe"
    CURSO ||--o{ INSCRIPCION_CURSO : "admite (max 15)"
    CURSO ||--o{ RETO_CURSO : "recibe"
    RETO ||--o{ RETO_CURSO : "se asigna a"
    RETO |o--o{ RETO : "es copia de"
    RETO ||--o{ PREGUNTA : "contiene"
    PREGUNTA ||--o{ CAMPO_RESPUESTA : "tiene"
    CAMPO_RESPUESTA ||--o{ OPCION_RESPUESTA : "ofrece"
    RETO_CURSO ||--o{ INTENTO : "recibe"
    GRUPO ||--o{ INTENTO : "realiza"
    INTENTO ||--o{ RESPUESTA : "incluye"
    PREGUNTA ||--o{ RESPUESTA : "es respondida en"
    RESPUESTA ||--o{ RESPUESTA_ELEMENTO : "detalla"
    CAMPO_RESPUESTA ||--o{ RESPUESTA_ELEMENTO : "es respondido en"
    RESPUESTA_ELEMENTO }o--o{ OPCION_RESPUESTA : "marca"

    USUARIO {
        bigint id PK
        string email UK
        string password "hash"
        string rol "PROFESOR | GRUPO"
        bool is_active
        datetime date_joined
    }
    GRUPO {
        bigint id PK
        bigint usuario_id FK,UK
        string nombre UK "sin distinguir mayusculas"
        datetime creado_en
    }
    PARTICIPANTE {
        bigint id PK
        bigint grupo_id FK
        string nombres
        string apellidos
    }
    CURSO {
        bigint id PK
        string nombre
        string semestre
        text descripcion
        string codigo_invitacion UK
        bool codigo_activo
        bool archivado
        datetime creado_en
    }
    INSCRIPCION_CURSO {
        bigint id PK
        bigint curso_id FK
        bigint grupo_id FK
        datetime inscrito_en
    }
    RETO {
        bigint id PK
        bigint reto_origen_id FK "nullable"
        string titulo
        text instrucciones
        datetime fecha_inicio
        datetime fecha_fin
        duration duracion_maxima
        int puntaje_total "1 a 100"
        bool publicado "falso = borrador"
        datetime creado_en
        datetime actualizado_en
    }
    RETO_CURSO {
        bigint id PK
        bigint reto_id FK
        bigint curso_id FK
        bool ranking_publicado
        datetime ranking_publicado_en "nullable"
    }
    PREGUNTA {
        bigint id PK
        bigint reto_id FK
        int orden
        text enunciado
        decimal puntaje
    }
    CAMPO_RESPUESTA {
        bigint id PK
        bigint pregunta_id FK
        int orden
        string tipo "NUMERICA | SELECCION_UNICA | SELECCION_MULTIPLE | ABIERTA"
        int peso
        decimal respuesta_numerica "nullable"
        decimal tolerancia
    }
    OPCION_RESPUESTA {
        bigint id PK
        bigint campo_id FK
        int orden
        string texto
        bool es_correcta
    }
    INTENTO {
        bigint id PK
        bigint reto_curso_id FK
        bigint grupo_id FK
        datetime iniciado_en
        datetime enviado_en "nullable, desempate"
        bool envio_automatico
        decimal puntaje "nullable"
    }
    RESPUESTA {
        bigint id PK
        bigint intento_id FK
        bigint pregunta_id FK
        decimal puntaje "nullable"
        bool puntaje_manual
        text comentario
        datetime actualizado_en
    }
    RESPUESTA_ELEMENTO {
        bigint id PK
        bigint respuesta_id FK
        bigint campo_id FK
        decimal valor_numerico "nullable"
        text texto
        bool es_correcta "nullable"
        decimal puntaje "nullable"
    }
```

## Entidades y requerimientos que cubren

| Entidad | Para qué existe | RF |
| --- | --- | --- |
| USUARIO | Cuenta de acceso, con correo como identificador. Rol PROFESOR (una sola cuenta) o GRUPO. | RF-01, 05, 06, 07 |
| GRUPO | Equipo con nombre único; una cuenta de usuario por grupo. | RF-02, 03, 12 |
| PARTICIPANTE | Estudiante sin usuario propio: nombres y apellidos en campos separados. | RF-02, 04, 44 |
| CURSO | Clase de un semestre con código de invitación regenerable o desactivable. | RF-08, 09 |
| INSCRIPCION_CURSO | Relación N:M grupo–curso. Único (curso, grupo); máximo 15 por curso. | RF-10, 11, 12 |
| RETO | Formulario con ventana de fechas, duración máxima y puntaje total. `reto_origen_id` registra de qué reto se copió. | RF-14, 15, 16, 19 |
| RETO_CURSO | Asignación N:M reto–curso. Aquí vive la publicación del ranking, porque cada reto tiene un ranking por curso. | RF-16, 37, 38, 39 |
| PREGUNTA | Enunciado y parte del puntaje del reto, armada en el editor visual. | RF-20, 23 |
| CAMPO_RESPUESTA | Campo donde responde el grupo, con su tipo. El puntaje de la pregunta se reparte según `peso`. | RF-20, 21, 22, 24 |
| OPCION_RESPUESTA | Opciones de un campo de selección única o múltiple. | RF-21 |
| INTENTO | Única resolución de un grupo en un reto de un curso. Único (grupo, reto_curso). La fecha límite se calcula. | RF-26 a 32 |
| RESPUESTA | Respuesta a una pregunta: puntaje (corregible) y comentario del profesor en abiertas. Único (intento, pregunta). | RF-28, 33 a 36, 42, 43 |
| RESPUESTA_ELEMENTO | Lo que el grupo escribió o marcó en cada campo y si acertó. | RF-28, 33, 42 |

## Campos incorporados en la implementación actual

Este complemento conserva el diagrama anterior y documenta campos añadidos posteriormente:

- `CURSO.color`: color identificador que el profesor puede personalizar para distinguir sus cursos.
- `RETO_CURSO.revision_publicada`: controla por separado, para cada actividad y curso, si los grupos pueden consultar la revisión de sus intentos. No sustituye a `ranking_publicado`, que controla la publicación de notas y posiciones.

Para las reglas de edición, eliminación, reinicio de intentos y publicación, consulta [Funcionamiento actual y decisiones de uso](Funcionamiento-actual).
