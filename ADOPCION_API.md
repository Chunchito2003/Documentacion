# API de Adopciones

## Base URL
```
http://localhost:9525/api/adopciones
```

---

## Endpoints

### 1. Solicitar adopción
**POST** `/solicitar`

Recibe un JSON con los datos del adoptante y la mascota:

```json
{
  "personaId": 1,
  "mascotaId": 5
}
```

**Respuesta Exitosa (200 OK):**

```json
{
  "personaId": 1,
  "personaNombre": "Juan Perez",
  "mascotaId": 5,
  "mascotaNombre": "Bolita de pelo",
  "fechaIn": "2025-10-28",
  "fechaOut": null,
  "tratamientos": [
    {
      "id": 1,
      "tipoTratamiento": "Vacunación"
    }
  ]
}
```

**Errores comunes:**
- 404 Not Found: Persona o mascota no encontrada.
- 403 Forbidden: Usuario no tiene rol de `usuario` o está marcado como `no_deseado`.
- 409 Conflict: Mascota no disponible.
- 400 Bad Request: Ya tiene solicitudes pendientes máximas.

---

### 2. Resolver adopción (aprobar/rechazar)
**POST** `/resolver`

Recibe un JSON indicando si se aprueba o rechaza la adopción:
ACEPTAR
```json
{
  "personaId": 43,
  "mascotaId": 4,
  "aprobado": true,
  "justificacion": "Todo en regla, hogar aprobado.",
  "adminId": 44
}
```
RECHAZAR JUSTIFICADO
```json
{
  "personaId": 43,
  "mascotaId": 4,
  "aprobado": false,
  "justificacion": "Documentación incompleta.",
  "adminId": 44
}
```
RECHAZAR INJUSTIFICADO
```json
{
  "personaId": 43,
  "mascotaId": 4,
  "aprobado": false,
  "adminId": 44
}
```
**Respuesta Exitosa (200 OK):**
```
Adopción aprobada correctamente
```
o
```
Adopción rechazada correctamente
```

**Notas importantes:**
- Solo `admin_refugio` del refugio dueño de la mascota puede aprobar/rechazar.
- Si la adopción es aprobada:
  - La mascota pasa a estado `ADOPTADA` y se desactiva.
  - La adopción pasa a estado `APROBADA` y se registra `fechaOut`.
- Si se rechaza y no hay justificación:
  - La persona adoptante se marca como `no_deseada` y se desactiva.

---

## DTOs

### AdopcionRequestDTO
```java
@Data
public class AdopcionRequestDTO {
    @NotNull
    private Long personaId;

    @NotNull
    private Long mascotaId;
}
```

### ResolverAdopcionRequestDTO
```java
@Data
public class ResolverAdopcionRequestDTO {
    @NotNull
    private Long personaId;

    @NotNull
    private Long mascotaId;

    @NotBlank
    private boolean aprobado;

    private String justificacion;

    @NotNull
    private Long adminId;
}
```

### AdopcionResponseDTO
```java
@Value
public class AdopcionResponseDTO {
    Long personaId;
    String personaNombre;
    Long mascotaId;
    String mascotaNombre;
    LocalDate fechaIn;
    LocalDate fechaOut;
    List<TratamientoResponseDTO> tratamientos;
}
```

### AdopcionPDFDTO
```java
@Value
public class AdopcionPDFDTO {
    Long personaId;
    String personaNombre;
    Long mascotaId;
    String mascotaNombre;
    LocalDate fechaIn;
    LocalDate fechaOut;
    List<TratamientoResponseDTO> tratamientos;
    List<HistorialClinicoResponseDTO> historialClinico;
}
```
---
## Excepciones
| Código HTTP     | Situación                       | Mensaje                                                                  |
| --------------- | ------------------------------- | ------------------------------------------------------------------------ |
| 404 Not Found   | Persona no encontrada           | "Persona no encontrada"                                                  |
| 403 Forbidden   | Persona sin rol de usuario      | "La persona no tiene rol de usuario"                                     |
| 403 Forbidden   | Persona marcada como no deseada | "Tu cuenta está marcada como no deseada, no puedes solicitar adopciones" |
| 400 Bad Request | Solicitudes pendientes >= 2     | "Ya tienes 2 solicitudes de adopción pendientes."                        |
| 404 Not Found   | Mascota no encontrada           | "Mascota no encontrada"                                                  |
| 409 Conflict    | Mascota no disponible           | "La mascota no está disponible"                                          |



---

## Flujo de negocio resumido

1. El usuario solicita adopción:
   - Se valida que la persona exista y tenga rol `usuario`.
   - Se verifica que no tenga más de 2 solicitudes pendientes.
   - La mascota debe estar disponible.
   - Se crea registro de adopción con estado `PENDIENTE`.
   - Se notifica al refugio por email.

2. El admin del refugio resuelve adopción:
   - Debe ser `admin_refugio` del refugio correspondiente.
   - Si aprueba: mascota se adopta, adopción pasa a `APROBADA`, se genera DTO para PDF.
   - Si rechaza: mascota vuelve a `DISPONIBLE`.
   - Si rechazo no justificado: persona adoptante se marca `no_deseada` y se desactiva.

