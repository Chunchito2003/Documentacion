# API Usuarios – Documentación

**Base URL:**  
```
http://localhost:8080/api/usuarios
```

**CORS habilitado para:**  
```
http://localhost:63342
```

---

## 1. Listar todos los usuarios

**Método:** `GET`  
**URL:** `/api/usuarios`

### Descripción
Devuelve una lista con todos los usuarios activos e inactivos del sistema.

### Respuesta exitosa (200 OK)
```json
[
  {
    "nombre": "Juan Pérez",
    "email": "juan@test.com",
    "telefono": "123456789",
    "fechaRegistro": "2025-10-28",
    "roles": ["usuario"],
    "activo": true
  }
]
```

### Excepciones
| Código | Motivo |
|--------|--------|
| **204 No Content** | No hay usuarios registrados. |
| **500 Internal Server Error** | Error inesperado del servidor. |

---

## 2. Obtener un usuario por ID

**Método:** `GET`  
**URL:** `/api/usuarios/{id}`

### Descripción
Obtiene los datos de un usuario específico mediante su ID.

### Ejemplo de solicitud
```
GET /api/usuarios/3
```

### Respuesta exitosa (200 OK)
```json
{
  "nombre": "Juan Pérez",
  "email": "juan@test.com",
  "telefono": "123456789",
  "fechaRegistro": "2025-10-28",
  "roles": ["usuario"],
  "activo": true
}
```

### Excepciones
| Código | Motivo |
|--------|--------|
| **404 Not Found** | Usuario no encontrado o inactivo. |

---

## 3. Crear un nuevo usuario

**Método:** `POST`  
**URL:** `/api/usuarios`

### Descripción
Registra un nuevo usuario y le asigna automáticamente el rol `"usuario"` en todos los refugios existentes.

### JSON de entrada
```json
{
  "nombre": "Carlos Gómez",
  "email": "carlos@test.com",
  "telefono": "1122334455",
  "contrasena": "miPasswordSeguro"
}
```

### Respuesta exitosa (201 Created)
```json
{
  "nombre": "Carlos Gómez",
  "email": "carlos@test.com",
  "telefono": "1122334455",
  "fechaRegistro": "2025-10-28",
  "roles": ["usuario"],
  "activo": true
}
```

### Excepciones
| Código | Motivo |
|--------|--------|
| **400 Bad Request** | Error al crear usuario (datos inválidos o duplicados). |
| **500 Internal Server Error** | Error inesperado al guardar el usuario. |

---

## 4. Login de usuario

**Método:** `POST`  
**URL:** `/api/usuarios/login`

### Descripción
Valida las credenciales de un usuario (email y contraseña).

### JSON de entrada
```json
{
  "email": "carlos@test.com",
  "contrasena": "miPasswordSeguro"
}
```

### Respuesta exitosa (200 OK)
```json
{
  "nombre": "Carlos Gómez",
  "email": "carlos@test.com",
  "telefono": "1122334455",
  "fechaRegistro": "2025-10-28",
  "roles": ["usuario"],
  "activo": true
}
```

### Excepciones
| Código | Motivo |
|--------|--------|
| **401 Unauthorized** | Usuario no encontrado o contraseña incorrecta. |

---

## 5. Modificar un usuario

**Método:** `PUT`  
**URL:** `/api/usuarios/{id}`

### Descripción
Permite modificar los datos de un usuario.  
Solo los usuarios con rol `"usuario"` pueden hacerlo.

### JSON de entrada
```json
{
  "nombre": "Carlos Gómez",
  "email": "nuevoCorreo@test.com",
  "telefono": "1199887766",
  "contrasena": "nuevaContrasenaOpcional"
}
```

### Respuesta exitosa (200 OK)
```json
{
  "nombre": "Carlos Gómez",
  "email": "nuevoCorreo@test.com",
  "telefono": "1199887766",
  "fechaRegistro": "2025-10-28",
  "roles": ["usuario"],
  "activo": true
}
```

### Excepciones
| Código | Motivo |
|--------|--------|
| **404 Not Found** | Usuario no encontrado. |
| **403 Forbidden** | El usuario no tiene rol permitido para modificar. |

---

## 6. Eliminar (desactivar) un usuario

**Método:** `DELETE`  
**URL:** `/api/usuarios/{id}`

### Descripción
Desactiva un usuario sin eliminarlo físicamente (soft delete).

### Respuesta exitosa (204 No Content)
Sin cuerpo de respuesta.

### Excepciones
| Código | Motivo |
|--------|--------|
| **404 Not Found** | Usuario no encontrado. |

---

## 7. Obtener registro de adopciones de un usuario

**Método:** `GET`  
**URL:** `/api/usuarios/solicitudes/{idUsuario}`

### Descripción
Devuelve todas las solicitudes de adopción realizadas por un usuario.

### Respuesta exitosa (200 OK)
```json
[
  {
    "estado": "APROBADA",
    "fechaSolicitud": "2025-10-09",
    "id": 1,
    "mascota": "Firulais",
    "refugio": "Refugio San Pepe"
  },
  {
    "estado": "RECHAZADA",
    "fechaSolicitud": "2025-10-09",
    "id": 5,
    "mascota": "timiy",
    "refugio": "Refugio San Pepe"
  }
]
```

### Excepciones
| Código | Motivo |
|--------|--------|
| **403 Forbidden** | Solo los usuarios con rol "usuario" pueden consultar su registro. |
| **404 Not Found** | Usuario inexistente o sin adopciones registradas. |

---

## Manejo de Errores Globales

Formato genérico de error devuelto:
```json
{
  "timestamp": "2025-10-28T18:23:11.234+00:00",
  "status": 404,
  "error": "Not Found",
  "message": "Usuario no encontrado",
  "path": "/usuarios/5"
}
```
## 8. Recuperación de Contraseña – Documentación

**Método:** `POST`  
**URL:** `/api/usuarios/recuperar`

### Flujo general

* El usuario solicita restablecer su contraseña enviando su email registrado.

* El backend genera un token temporal (único, seguro y con vencimiento) y lo guarda asociado al usuario.

* Se envía un correo electrónico al usuario que contiene el token.

* El front envía la nueva contraseña y el token al backend, que valida y actualiza la contraseña en la base de datos.

### JSON de entrada
```json
{
  "email":"pedro@gmail.com"
}
```
### Respuesta Exitosa(200 OK)
Se ha enviado un correo con el token de recuperación

### Ejemplo del correo enviado:
Hola!

Para restablecer tu contraseña, usá este token: bd725f1b-368b-4aea-a53c-25c0de64a738

Este token expira en 7 minutos.

Equipo de RefugioAR.

### Excepciones
| Código | Motivo |
|--------|--------|
| **500 Internal Server Error** | Error al generar el token o al enviar el correo. |
| **404 Not Found** | No existe un usuario con el email indicado. |

---

## 9. Restablecer contraseña – Documentación

**Método:** `POST`  
**URL:** `/api/usuarios/reset-password`

### Descripcion

Permite establecer una nueva contraseña usando el token recibido por correo.
El token se valida por tiempo de expiración y por correspondencia con el usuario.

### JSON de entrada
```json
{
  "token": "bd725f1b-368b-4aea-a53c-25c0de64a738",
  "nuevaContrasena": "nacho1234ignacio"
}
```
### Respuesta Exitosa(200 OK)
La contraseña ha sido restablecida correctamente

### Excepciones
| Código | Motivo |
|--------|--------|
| **500 Internal Server Error** | Error inesperado al actualizar la contraseña. |
| **400 Bad Request** | Token inválido, expirado o ya utilizado. |
| **404 Not Found** | Usuario asociado al token no encontrado. |

---
## Ejemplo de manejo de token (interno)

El backend almacena los tokens en una tabla o entidad auxiliar:

| Campo              | Tipo          | Descripción                             |
| ------------------ | ------------- | --------------------------------------- |
| `token`            | String        | UUID único generado para cada solicitud |
| `usuario_id`       | Long          | ID del usuario asociado                 |
| `fecha_creacion`   | LocalDateTime | Fecha de emisión                        |
| `fecha_expiracion` | LocalDateTime | Fecha límite (por ejemplo, 15 minutos)  |
| `usado`            | Boolean       | Indica si el token ya fue utilizado     |

### Manejo de errores globales
```json
{
  "timestamp": "2025-10-30T18:23:11.234+00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "El token de recuperación ha expirado",
  "path": "/api/usuarios/restablecer"
}
```

