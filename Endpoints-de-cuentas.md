Endpoints de la app `cuentas` (`backend/cuentas/urls.py`): registro, sesión, recuperación de contraseña y gestión de grupos.

## Convenciones

- Todas las rutas empiezan por `/api/` y terminan en `/`. Se envía y se recibe JSON.
- Las rutas protegidas requieren `Authorization: Bearer <access>` (JWT). El token de acceso dura 5 minutos y el de renovación 1 día.
- El correo se guarda en minúsculas y no distingue mayúsculas al iniciar sesión.
- Las contraseñas deben tener al menos 8 caracteres, no ser comunes y no ser solo números. Al restablecerlas, o cuando el profesor las cambia, tampoco pueden parecerse al correo.
- Errores de validación (400): un objeto `campo → lista de mensajes`. Los demás errores traen `detail`.
- 401: falta el token o no es válido. 403: el rol no tiene permiso (RF-06).

## Resumen

| Método y ruta | Acceso | Para qué | RF |
| --- | --- | --- | --- |
| `POST /api/auth/registro/` | Público | Crear la cuenta de un grupo | RF-01, 02, 03 |
| `POST /api/auth/login/` | Público | Obtener tokens | RF-05 |
| `POST /api/auth/refresh/` | Público | Renovar el token de acceso | RF-05 |
| `GET /api/auth/me/` | Autenticado | Datos de la sesión | RF-06 |
| `POST /api/auth/password-reset/` | Público | Pedir el correo de recuperación | RF-05 |
| `POST /api/auth/password-reset/confirm/` | Público | Fijar la nueva contraseña | RF-05 |
| `GET, PUT, PATCH /api/grupo/perfil/` | Grupo | Ver y editar el propio grupo | RF-04 |
| `GET, POST /api/grupos/` | Profesor | Listar y crear grupos | RF-12 |
| `GET, PUT, PATCH, DELETE /api/grupos/{id}/` | Profesor | Consultar, editar y eliminar un grupo | RF-12 |

No hay endpoint de cierre de sesión: el cliente descarta sus tokens y el servidor no los revoca.

## Autenticación

### `POST /api/auth/registro/`

Crea el usuario con rol `GRUPO`, el grupo y sus participantes en una sola transacción. No inicia sesión: después hay que llamar a `login`.

```json
{
  "email": "equipo@example.com",
  "password": "Strong-team-password-93!",
  "nombre": "Equipo Verde",
  "participantes": [{ "nombres": "Ana María", "apellidos": "Pérez Ruiz" }]
}
```

Todos los campos son obligatorios, con al menos un participante. `nombre` admite hasta 100 caracteres.

**201**

```json
{
  "id": 3,
  "email": "equipo@example.com",
  "rol": "GRUPO",
  "grupo": {
    "id": 2,
    "nombre": "Equipo Verde",
    "participantes": [{ "id": 2, "nombres": "Ana María", "apellidos": "Pérez Ruiz" }]
  }
}
```

**400**: correo ya registrado, nombre de grupo ya usado (sin distinguir mayúsculas), contraseña débil, campos vacíos o participantes repetidos. Los errores de un participante llegan indexados por su posición:

```json
{
  "password": ["Esta contraseña es demasiado común."],
  "participantes": { "0": { "nombres": ["Este campo no puede estar en blanco."] } }
}
```

### `POST /api/auth/login/`

```json
{ "email": "equipo@example.com", "password": "Strong-team-password-93!" }
```

**200**: `{ "access": "...", "refresh": "..." }`

**400**: falta `email` o `password`. **401**: credenciales incorrectas, con el mensaje en inglés (`No active account found with the given credentials`).

### `POST /api/auth/refresh/`

Recibe `{ "refresh": "..." }` y responde **200** con `{ "access": "..." }`. **401** si el token no es válido o venció.

### `GET /api/auth/me/`

**200**: el mismo objeto que devuelve el registro. Para el profesor, `grupo` es `null`.

### `POST /api/auth/password-reset/`

Recibe `{ "email": "..." }`. Responde siempre **200** con el mismo mensaje, exista o no la cuenta. Si existe y está activa, envía un correo con el enlace `{FRONTEND_URL}/reset-password/{uid}/{token}`. En desarrollo, el correo se imprime en la consola del backend.

### `POST /api/auth/password-reset/confirm/`

```json
{ "uid": "...", "token": "...", "password": "New-strong-password-94!" }
```

**200**: contraseña actualizada. **400**: enlace inválido o vencido (`detail`), o contraseña débil (`password`). El enlace vence a los 3 días y deja de servir al cambiar la contraseña.

## Perfil del grupo

### `GET /api/grupo/perfil/`

**200**

```json
{
  "id": 2,
  "nombre": "Equipo Verde",
  "email": "equipo@example.com",
  "participantes": [{ "id": 2, "nombres": "Ana María", "apellidos": "Pérez Ruiz" }]
}
```

### `PUT` y `PATCH /api/grupo/perfil/`

Editan `nombre` y `participantes`; `email` es de solo lectura. `PUT` exige ambos campos y `PATCH` acepta solo uno.

`participantes` es la **lista completa**:

- Con `id`: se actualiza ese participante.
- Sin `id`: se crea.
- Los que no aparezcan en la lista se eliminan.

Cada elemento debe traer `nombres` y `apellidos`. Debe quedar al menos un participante, sin repetidos.

## Gestión de grupos (profesor)

### `GET /api/grupos/`

**200**: lista de grupos ordenada por nombre, sin paginación. Cada elemento tiene la forma del perfil (`id`, `email`, `nombre`, `participantes`).

### `POST /api/grupos/`

```json
{
  "nombre": "Equipo Azul",
  "email": "azul@example.com",
  "password": "Strong-group-password-93!",
  "participantes": [{ "nombres": "Luis", "apellidos": "Díaz" }],
  "curso": 1
}
```

`curso` es opcional: si se envía, el grupo queda inscrito en él. Los participantes no pueden traer `id`.

**201**: el grupo creado. **400**: datos inválidos o repetidos, curso inexistente o archivado, o curso con 15 grupos (RF-11).

### `GET /api/grupos/{id}/`

**200**: el grupo. **404**: no existe.

### `PUT` y `PATCH /api/grupos/{id}/`

Pueden cambiar `nombre`, `email`, `password` y `participantes` (con las mismas reglas que en el perfil). `PUT` exige `nombre`, `email` y `participantes`; `password` es opcional. `curso` no tiene efecto al editar.

### `DELETE /api/grupos/{id}/`

**204**: grupo eliminado. **400**: el grupo tiene intentos registrados.

```json
["No puedes eliminar un grupo con intentos registrados."]
```

## Errores conocidos

Comportamientos actuales que responden **500** o dejan datos inconsistentes:

| Caso | Qué pasa |
| --- | --- |
| `PATCH` de `perfil/` o de `grupos/{id}/` con un participante sin `nombres` o sin `apellidos` | 500 en lugar de 400 |
| `PUT` o `PATCH` de `perfil/` con el nombre de otro grupo | 500 en lugar de 400 (RF-03) |
| `DELETE /api/grupos/{id}/` | Borra el grupo pero no su usuario: el correo sigue ocupado, la cuenta puede iniciar sesión y `GET /api/auth/me/` responde 500 |
