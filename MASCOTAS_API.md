# MASCOTAS_API.md

## Base URL
`http://localhost:9525/api/mascotas`

## Endpoints

### 1. Listar todas las mascotas activas de un refugio
**GET** `/mascota/{id}`

- **Parámetros de ruta:**
  - `id` : ID del refugio
- **Respuesta:** Lista de `MascotasResponseDTO`

### Respuesta exitosa (200 OK)
```json
[
  {
    "id": 4,
    "tipoMascota": "Gato",
    "nombre": "mia",
    "edad": 5,
    "tamano": "Mediano",
    "sexo": "Hembra",
    "descripcion": "Es muy juguetón",
    "activo": true,
    "refugioId": 7,
    "refugioNombre": "Refugio San Pepe"
  },
  {
    "id": 6,
    "tipoMascota": "Gato",
    "nombre": "bolita de pelo",
    "edad": 1,
    "tamano": "Pequeño",
    "sexo": "Macho",
    "descripcion": "Es muy travieso",
    "activo": true,
    "refugioId": 7,
    "refugioNombre": "Refugio San Pepe"
  }
]
```

### 2. Obtener una mascota por ID
**GET** `/{id}`

- **Parámetros de ruta:**
  - `id` : ID de la mascota
- **Respuesta:** Objeto con `mascota` y `tratamientos`
### Respuesta exitosa (200 OK)

```json
{
  "mascota": {
    "id": 6,
    "tipoMascota": "Gato",
    "nombre": "bolita de pelo",
    "edad": 1,
    "tamano": "Pequeño",
    "sexo": "Macho",
    "descripcion": "Es muy travieso",
    "activo": true,
    "refugioId": 7,
    "refugioNombre": "Refugio San Pepe"
  },
  "tratamientos": [
    {
      "tipoTratamiento": "Desparasitacion",
      "fechaTratamiento": "2025-10-16"
    },
    {
      "tipoTratamiento": "Moquillo",
      "fechaTratamiento": "2025-10-16"
    },
    {
      "tipoTratamiento": "Parvovirus",
      "fechaTratamiento": "2025-10-16"
    }
  ]
}
```

### 3. Obtener historial de refugios de una mascota
**GET** `/historial/{mascotaId}`

- **Parámetros de ruta:**
  - `mascotaId` : ID de la mascota
- **Respuesta:** `HistorialRefugioResponseDTO`
### Respuesta exitosa (200 OK)
```json
{
  "mascotaId": 1,
  "historial": [
    {
      "fechaIn": "2025-01-01",
      "fechaOut": "2025-06-01",
      "refugioId": 7
    },
    {
      "fechaIn": "2025-06-02",
      "fechaOut": null,
      "refugioId": 8
    }
  ]
}
```

### 4. Guardar una nueva mascota
**POST** `/{adminId}`

- **Parámetros de ruta:**
  - `adminId` : ID del administrador del refugio
- **Cuerpo JSON:**
```json
{
  "tipoMascota": "Gato",
  "nombre": "Bolita de pelo",
  "edad": 1,
  "tamano": "Pequeño",
  "sexo": "Macho",
  "descripcion": "Es muy travieso",
  "refugioId": 7
}
```
- **Respuesta:** `MascotasResponseDTO`
### Respuesta exitosa (201 CREATED)
```json
{
  "id": 7,
  "tipoMascota": "Gato",
  "nombre": "bolita de pelo",
  "edad": 5,
  "tamano": "Pequeño",
  "sexo": "Macho",
  "descripcion": "Es muy travieso",
  "activo": true,
  "refugioId": 7,
  "refugioNombre": "Refugio San Pepe"
}
```

### 5. Mover mascota a otro refugio
**PUT** `/mover/{mascotaId}/{refugioId}/{adminId}`

- **Parámetros de ruta:**
  - `mascotaId` : ID de la mascota
  - `refugioId` : ID del nuevo refugio
  - `adminId` : ID del administrador que realiza la acción
- **Respuesta:** `MascotasResponseDTO`

### Respuesta exitosa (200 OK)
```json
{
  "id": 1,
  "tipoMascota": "Perro",
  "nombre": "Firulais",
  "edad": 3,
  "tamano": "Mediano",
  "sexo": "Macho",
  "descripcion": "Es muy juguetón y amigable",
  "activo": true,
  "refugioId": 7,
  "refugioNombre": "Refugio San Pepe"
}
```

### 6. Modificar mascota
**PUT** `/{id}/{adminId}`

- **Parámetros de ruta:**
  - `id` : ID de la mascota
  - `adminId` : ID del administrador del refugio
- **Cuerpo JSON:** `MascotaRequestDTO`

```json
{
  "tipoMascota": "Gato",
  "nombre": "jony",
  "edad": 2,
  "tamano": "Pequeño",
  "sexo": "Macho",
  "descripcion": "Es muy travieso y alegre"
}
```
### Respuesta exitosa (200 OK)
- **Respuesta:** `MascotasResponseDTO`
```json
{
  "id": 6,
  "tipoMascota": "Gato",
  "nombre": "jony",
  "edad": 2,
  "tamano": "Pequeño",
  "sexo": "Macho",
  "descripcion": "Es muy travieso y alegre",
  "activo": true,
  "refugioId": 7,
  "refugioNombre": "Refugio San Pepe"
}
```

### 7. Desactivar (eliminar) mascota
**DELETE** `/{id}/{adminId}`

- **Parámetros de ruta:**
  - `id` : ID de la mascota
  - `adminId` : ID del administrador del refugio
- **Respuesta:** `204 No Content`

## DTOs

### MascotasResponseDTO
```json
{
  "id": 1,
  "tipoMascota": "Gato",
  "nombre": "Bolita de pelo",
  "edad": 1,
  "tamano": "Pequeño",
  "sexo": "Macho",
  "descripcion": "Es muy travieso",
  "activo": true,
  "refugioId": 7,
  "refugioNombre": "Refugio Patitas"
}
```

### MascotaRequestDTO
```json
{
  "tipoMascota": "Gato",
  "nombre": "Bolita de pelo",
  "edad": 1,
  "tamano": "Pequeño",
  "sexo": "Macho",
  "descripcion": "Es muy travieso",
  "refugioId": 7
}
```

### HistorialRefugioResponseDTO
```json
{
  "mascotaId": 1,
  "historial": [
    {
      "fechaIn": "2025-01-01",
      "fechaOut": "2025-06-01",
      "refugioId": 7
    }
  ]
}
```