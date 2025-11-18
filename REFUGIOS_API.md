# API Refugios – Documentación

**Base URL:**  
```
http://localhost:8080/api/refugios
```

**CORS habilitado para:**  
```
http://localhost:63342
```

---

## 1. Listar todos los refugios

**Método:** `GET`  
**URL:** `/api/refugios`

### Descripción
Devuelve una lista con todos los refugios registrados.

### Respuesta exitosa (200 OK)
```json
[
  {
    "id": 7,
    "nombre": "Refugio Chunchito",
    "email": "nachocasteluche@gmail.com",
    "telefono": "1122334455",
    "direccion": "Calle Falsa 123",
    "descripcion": "Refugio para perros y gatos",
    "alias": "San Martín",
    "latitud": -34.6037,
    "longitud": -58.3816,
    "activo": true,
    "fechaRegistro": "2025-10-02"
  },
  {
    "id": 8,
    "nombre": "Refugio San Juan",
    "email": "contacto@sanmartin.org",
    "telefono": "1122334455",
    "direccion": "Calle Falsa 123",
    "descripcion": "Refugio para perros y gatos",
    "alias": "San Martín",
    "latitud": -34.6037,
    "longitud": -58.3816,
    "activo": true,
    "fechaRegistro": "2025-10-02"
  },
  {
    "id": 9,
    "nombre": "Refugio San Juan",
    "email": "contacto@sanmartin.org",
    "telefono": "1122334455",
    "direccion": "Calle Falsa 123",
    "descripcion": "Refugio para perros y gatos",
    "alias": "San Martín",
    "latitud": -34.6037,
    "longitud": -58.3816,
    "activo": true,
    "fechaRegistro": "2025-10-02"
  }
]
```

### Excepciones
| Código | Motivo |
|--------|--------|
| **204 No Content** | No hay refugios registrados. |
| **500 Internal Server Error** | Error inesperado del servidor. |

---

## 2. Obtener un refugio por ID

**Método:** `GET`  
**URL:** `/api/refugios/{id}`

### Descripción
Obtiene la información completa de un refugio específico.

### Ejemplo de solicitud
```
GET /api/refugios/9
```

### Respuesta exitosa (200 OK)
```json
{
  "id": 9,
  "nombre": "Refugio San Juan",
  "email": "contacto@sanmartin.org",
  "telefono": "1122334455",
  "direccion": "Calle Falsa 123",
  "descripcion": "Refugio para perros y gatos",
  "alias": "San Martín",
  "latitud": -34.6037,
  "longitud": -58.3816,
  "activo": true,
  "fechaRegistro": "2025-10-02"
}
```

### Excepciones
| Código | Motivo |
|--------|--------|
| **404 Not Found** | Refugio no encontrado o inactivo. |

---

## 3. Crear un nuevo refugio

**Método:** `POST`  
**URL:** `/api/refugios`

### Descripción
Registra un nuevo refugio en el sistema.  
Todos los usuarios existentes recibirán automáticamente el rol "usuario" en este refugio.

### JSON de entrada
```json
{
  "nombre": "Refugio Cordoba",
  "email": "contacto@cordobapets.org",
  "telefono": "1122334485",
  "direccion": "Calle Falsa 123",
  "descripcion": "Refugio para perros y gatos",
  "alias": "cordoba.pets",
  "latitud": -34.6037,
  "longitud": -58.3816
}
```

### Respuesta exitosa (200 Ok)
```json
{
  "id": 10,
  "nombre": "Refugio Cordoba",
  "email": "contacto@cordobapets.org",
  "telefono": "1122334485",
  "direccion": "Calle Falsa 123",
  "descripcion": "Refugio para perros y gatos",
  "alias": "cordoba.pets",
  "latitud": -34.6037,
  "longitud": -58.3816,
  "activo": true,
  "fechaRegistro": "2025-10-28"
}
```

### Excepciones
| Código | Motivo |
|--------|--------|
| **400 Bad Request** | Datos inválidos o faltantes. |
| **500 Internal Server Error** | Error inesperado al crear el refugio. |

---

## 4. Modificar un refugio

**Método:** `PUT`  
**URL:** `/api/refugios/{id}/{personaAdminId}`

### Descripción
Permite que un administrador modifique los datos de un refugio existente.

### JSON de entrada
```json
{
  "nombre": "Refugio San Pepe",
  "email": "contacto@sanmartin.org",
  "telefono": "1122334455",
  "direccion": "Calle Falsa 123",
  "descripcion": "Refugio para perros y gatos",
  "alias": "San Martín",
  "latitud": -34.6037,
  "longitud": -58.3816
}
```

### Respuesta exitosa (200 OK)
```json
{
  "id": 7,
  "nombre": "Refugio San Pepe",
  "email": "contacto@sanmartin.org",
  "telefono": "1122334455",
  "direccion": "Calle Falsa 123",
  "descripcion": "Refugio para perros y gatos",
  "alias": "San Martín",
  "latitud": -34.6037,
  "longitud": -58.3816,
  "activo": true,
  "fechaRegistro": "2025-10-02"
}
```

### Excepciones
| Código | Motivo |
|--------|--------|
| **404 Not Found** | Refugio no encontrado. |
| **403 Forbidden** | La persona no tiene permisos de administrador. |

---

## 5. Eliminar (desactivar) un refugio

**Método:** `DELETE`  
**URL:** `/api/refugios/{id}/{personaAdminId}`

### Descripción
Desactiva un refugio (soft delete). Solo un administrador puede hacerlo.

### Respuesta exitosa (204 No Content)
Sin cuerpo de respuesta.

### Excepciones
| Código | Motivo |
|--------|--------|
| **404 Not Found** | Refugio no encontrado. |
| **403 Forbidden** | El usuario no tiene rol administrador. |

---

## 6. Listar adoptantes

**Método:** `GET`  
**URL:** `/api/refugios/adoptantes/{id}/{adminId}`

### Descripción
Devuelve la lista de personas que han realizado solicitudes de adopción vinculadas a un refugio específico. El endpoint valida que la persona que hace la petición sea administradora (admin_refugio) del refugio indicado; si no, se rechaza con 403.

Nota: id es el id del refugio y adminId es el id de la persona que realiza la petición (debe ser admin del refugio).

### Respuesta exitosa (200 OK)
```json
[
  {
    "personaId": 45,
    "personaNombre": "Maria Galles",
    "mascotaId": 1,
    "mascotaNombre": "Firulais",
    "fechaIn": "2025-10-09",
    "fechaOut": "2025-10-09",
    "tratamientos": []
  },
  {
    "personaId": 43,
    "personaNombre": "Juan Perez",
    "mascotaId": 2,
    "mascotaNombre": "Kaiser",
    "fechaIn": "2025-10-09",
    "fechaOut": "2025-10-09",
    "tratamientos": []
  },
  {
    "personaId": 43,
    "personaNombre": "Juan Perez",
    "mascotaId": 4,
    "mascotaNombre": "mia",
    "fechaIn": "2025-10-10",
    "fechaOut": null,
    "tratamientos": []
  },
  {
    "personaId": 43,
    "personaNombre": "Juan Perez",
    "mascotaId": 5,
    "mascotaNombre": "timiy",
    "fechaIn": "2025-10-10",
    "fechaOut": null,
    "tratamientos": []
  },
  {
    "personaId": 45,
    "personaNombre": "Maria Galles",
    "mascotaId": 5,
    "mascotaNombre": "timiy",
    "fechaIn": "2025-10-09",
    "fechaOut": null,
    "tratamientos": []
  },
  {
    "personaId": 46,
    "personaNombre": "ALfredo Memes",
    "mascotaId": 6,
    "mascotaNombre": "bolita de pelo",
    "fechaIn": "2025-10-16",
    "fechaOut": null,
    "tratamientos": []
  }
]
```

### Excepciones
| Código | Motivo |
|--------|--------|
| **404 Not Found** | Refugio no encontrado o sin mascotas. |
| **403 Forbidden** | La persona no tiene rol admin_refugio o intenta acceder a datos de otro refugio.. |


# Tratamientos – Documentación

## 1. Listar todos los tratamientos

**Método:** `GET`  
**URL:** `/api/refugios/tratamientos`

### Descripción 
Devuelve la lista completa de tratamientos registrados en el sistema.

### Respuesta exitosa (200 OK)
```json
[
  {
    "id": 1,
    "tipoTratamiento": "Vacunación"
  },
  {
    "id": 2,
    "tipoTratamiento": "Desparasitación"
  }
]
```
## 2. Crear un tratamiento

**Método:** `POST`  
**URL:** `/api/refugios/tratamientos/{adminId}`

### Descripción
Crea un nuevo tratamiento. Solo puede hacerlo un usuario con rol admin_refugio.

Parámetros de ruta

adminId — ID del administrador que crea el tratamiento.
### JSON de entrada
```json
{
  "tipoTratamiento": "Vacunación"
}
```


### Respuesta exitosa (201 CREATED)
```json
[
  {
    "id": 1,
    "tipoTratamiento": "Vacunación"
  },
  {
    "id": 2,
    "tipoTratamiento": "Desparasitación"
  }
]
```
### Excepciones
| Código | Motivo                                |
|--------|---------------------------------------|
| **409 CONFLICT** | ya existe un tratamiento con ese nombre.. |
| **403 Forbidden** | El usuario no tiene el rol adecuado.  |

## 3. Modificar tratamiento

**Método:** `PUT`  
**URL:** `/api/refugios/tratamientos/{id}/{personaAdminId}`

### Descripción
Permite modificar el nombre (tipo) de un tratamiento existente.
Solo un admin_refugio puede realizar esta acción.

Parámetros de ruta

id — ID del tratamiento a modificar.

personaAdminId — ID del administrador que realiza la modificación.

### Ejemplo de solicitud
```
´PUT /api/refugios/tratamientos/44
```
### JSON de entrada
```json
{
  "tipoTratamiento": "Vacunación"
}
```


### Respuesta exitosa (201 CREATED)
```json
  {
    "id": 1,
    "tipoTratamiento": "Vacunación"
  }
```
### Excepciones
| Código | Motivo                              |
|--------|-------------------------------------|
| **409 CONFLICT** | ya existe un tratamiento con ese nombre. |
| **404 NOT FOUND** | tratamiento o persona no encontrada. |
| **403 Forbidden** | el usuario no tiene permisos.  |

## 4. Eliminar tratamiento

**Método:** `DELETE`  
**URL:** `/api/refugios/tratamientos/{id}`

### Descripción
Elimina un tratamiento si no está asociado a un historial clínico.
Si el tratamiento está en uso, la operación no se permite.

Parámetros de ruta

id — ID del tratamiento a eliminar.

### Respuesta exitosa (204 NO CONTENT)

### Excepciones
| Código | Motivo                              |
|--------|-------------------------------------|
| **409 CONFLICT** | el tratamiento tiene historial clínico asociado. |
| **404 NOT FOUND** | tratamiento no encontrado. |

## 5. Aplicar un tratamiento a una mascota

**Método:** `POST`  
**URL:** `/api/refugios/tratamientos/aplicar`

### Descripción
Registra la aplicación de un tratamiento a una mascota del refugio.
Solo puede hacerlo un admin_refugio activo del refugio al que pertenece la mascota.

### Ejemplo de solicitud
```
´POST /api/refugios/tratamientos/aplicar
```
### JSON de entrada
```json
{
  "idPersona": 44,
  "mascotaId": 7,
  "tratamientoId": 3
}
```
Validaciones principales

El administrador debe tener rol admin_refugio.

El administrador debe pertenecer al refugio de la mascota.

La mascota debe estar en estado DISPONIBLE.

El tratamiento debe existir.

### Respuesta exitosa (200 OK)
```json
  {
  "mascotaId": 7,
  "mascotaNombre": "Luna",
  "tratamientoId": 3,
  "tipoTratamiento": "Vacunación",
  "fechaTratamiento": "2025-10-28"
}
```
### Excepciones
| Código | Motivo                               |
|--------|--------------------------------------|
| **409 CONFLICT** | la mascota no está disponible.       |
| **404 NOT FOUND** | persona, mascota o tratamiento no encontrados. |
| **403 Forbidden** | el usuario no tiene permisos o no pertenece al refugio.       |