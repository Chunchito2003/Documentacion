# Documentación Base de Datos - Sistema de Adopción de Mascotas

## Estructura General
La base de datos está diseñada para gestionar un sistema de adopciones, refugios y tratamientos veterinarios.  
Contiene entidades relacionadas con personas, roles, refugios, mascotas, historiales clínicos, historiales de refugios y tokens de recuperación de contraseñas.

---

## Tabla: `persona`
Representa a los usuarios del sistema, tanto adoptantes como administradores.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|----------------|--------------|
| `id` | BIGINT | PK, autoincrement | Identificador único de la persona |
| `nombre` | VARCHAR | NOT NULL | Nombre completo |
| `email` | VARCHAR | NOT NULL, UNIQUE | Correo electrónico |
| `telefono` | VARCHAR | NULL | Teléfono de contacto |
| `contrasena` | VARCHAR | NOT NULL | Contraseña cifrada |
| `token_recuperacion` | VARCHAR | NULL | Token para recuperación de contraseña |
| `token_expiracion` | DATETIME | NULL | Fecha de expiración del token |
| `fecha_registro` | DATE | NULL | Fecha de alta en el sistema |
| `activo` | BOOLEAN | DEFAULT TRUE | Estado lógico de la persona |

### Relaciones
- **1:N con `roles`** → una persona puede tener múltiples roles.
- **1:N con `adopcion`** → una persona puede realizar varias adopciones.

---

## Tabla: `roles`
Define los roles que una persona puede tener dentro del sistema.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|----------------|--------------|
| `id` | BIGINT | PK, autoincrement | Identificador único |
| `tipo_rol` | VARCHAR | NOT NULL | Tipo de rol (e.g., `usuario`, `admin_refugio`) |
| `persona_id` | BIGINT | FK → `persona.id` | Persona asociada |
| `refugio_id` | BIGINT | FK → `refugio.id`, NULLABLE | Refugio asociado (solo para admins) |

---

## Tabla: `refugio`
Representa los refugios donde residen las mascotas.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|----------------|--------------|
| `id` | BIGINT | PK, autoincrement | Identificador único |
| `nombre` | VARCHAR | NOT NULL | Nombre del refugio |
| `email` | VARCHAR | NULL | Correo electrónico |
| `telefono` | VARCHAR | NULL | Teléfono |
| `direccion` | VARCHAR | NULL | Dirección física |
| `descripcion` | TEXT | NULL | Información general del refugio |
| `alias` | VARCHAR | NULL | Nombre corto o alias (para donaciones) |
| `latitud` | DOUBLE | NULL | Coordenada geográfica |
| `longitud` | DOUBLE | NULL | Coordenada geográfica |
| `fecha_registro` | DATE | NULL | Fecha de registro |
| `activo` | BOOLEAN | DEFAULT TRUE | Estado lógico |

### Relaciones
- **1:N con `mascota`** → un refugio puede tener varias mascotas.
- **1:N con `roles`** → un refugio puede tener varios administradores.

---

## Tabla: `mascota`
Contiene los datos de las mascotas disponibles o adoptadas.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|----------------|--------------|
| `id` | BIGINT | PK, autoincrement | Identificador único |
| `tipo_mascota` | VARCHAR | NOT NULL | Tipo (`PERRO`, `GATO`, etc.) |
| `nombre` | VARCHAR | NOT NULL | Nombre de la mascota |
| `edad` | INT | NULL | Edad aproximada |
| `tamano` | VARCHAR | NULL | Tamaño (`GRANDE`, `MEDIANO`, `PEQUEÑO`) |
| `sexo` | VARCHAR | NULL | Sexo (`HEMBRA`, `MACHO`) |
| `descripcion` | TEXT | NULL | Información adicional |
| `activo` | BOOLEAN | DEFAULT TRUE | Estado lógico |
| `estado` | ENUM | DEFAULT `DISPONIBLE` | Estado actual (disponible, adoptado, etc.) |
| `refugio_id` | BIGINT | FK → `refugio.id` | Refugio actual donde se encuentra |

### Relaciones
- **N:1 con `refugio`**
- **1:N con `adopcion`**
- **1:N con `historial_clinico`**
- **1:N con `historial_refugio`**

---

## Tabla: `tratamientos`
Define los tipos de tratamientos médicos disponibles para las mascotas.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|----------------|--------------|
| `id` | BIGINT | PK, autoincrement | Identificador único |
| `tipo_tratamiento` | VARCHAR | NOT NULL | Nombre o tipo del tratamiento |

### Relaciones
- **1:N con `historial_clinico`** → un tratamiento puede aplicarse a varias mascotas.

---

## Tabla: `historial_clinico`
Registro de tratamientos veterinarios aplicados a las mascotas.  
Usa una **clave compuesta** entre mascota y tratamiento.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|----------------|--------------|
| `mascota_id` | BIGINT | PK + FK → `mascota.id` | Mascota tratada |
| `tratamiento_id` | BIGINT | PK + FK → `tratamientos.id` | Tratamiento aplicado |
| `fecha_tratamiento` | DATE | NOT NULL | Fecha del tratamiento |

### Clave compuesta
`HistorialClinicoID(mascotaId, tratamientoId)`

---

## Tabla: `historial_refugio`
Registra los movimientos de una mascota entre refugios.  
También usa una **clave compuesta**.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|----------------|--------------|
| `refugio_id` | BIGINT | PK + FK → `refugio.id` | Refugio en el que estuvo |
| `mascota_id` | BIGINT | PK + FK → `mascota.id` | Mascota involucrada |
| `fecha_in` | DATE | NOT NULL | Fecha de ingreso |
| `fecha_out` | DATE | NULL | Fecha de salida |

### Clave compuesta
`HistorialRefugioID(refugioId, mascotaId)`

---

## Tabla: `password_reset_token`
Guarda los tokens generados para recuperación de contraseñas.

| Campo | Tipo | Restricciones | Descripción |
|-------|------|----------------|--------------|
| `id` | BIGINT | PK, autoincrement | Identificador único |
| `token` | VARCHAR | NOT NULL, UNIQUE | Token de recuperación |
| `persona_id` | BIGINT | FK → `persona.id` | Usuario asociado |
| `fecha_expiracion` | DATETIME | NOT NULL | Expiración del token |

---

## Resumen de Relaciones

| Relación | Tipo | Descripción |
|-----------|------|--------------|
| Persona ↔ Roles | 1:N | Una persona puede tener varios roles |
| Persona ↔ Adopciones | 1:N | Una persona puede adoptar varias mascotas |
| Refugio ↔ Mascotas | 1:N | Un refugio puede alojar varias mascotas |
| Refugio ↔ Roles | 1:N | Un refugio puede tener varios administradores |
| Mascota ↔ Historial Clínico | 1:N | Cada mascota tiene su historial de tratamientos |
| Mascota ↔ Historial Refugio | 1:N | Cada mascota tiene su historial de refugios |
| Tratamiento ↔ Historial Clínico | 1:N | Un tratamiento puede aplicarse a varias mascotas |
| Persona ↔ PasswordResetToken | 1:N | Cada usuario puede tener varios tokens de recuperación |

---

## Observaciones Generales
- Se implementa **borrado lógico** mediante el campo `activo` en las entidades principales.
- Los historiales (`historial_clinico`, `historial_refugio`) utilizan **claves compuestas embebidas (`@Embeddable`)**.
- Las contraseñas y tokens deben almacenarse **encriptados o con hash seguro**.
- Todas las relaciones están mapeadas con **JPA/Hibernate** utilizando anotaciones estándar.

---

© 2025 – Documentación generada automáticamente a partir de entidades JPA.
