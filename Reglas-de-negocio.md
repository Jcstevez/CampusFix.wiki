# Reglas de negocio

## Estados de una incidencia

```mermaid
stateDiagram-v2
    [*] --> ABIERTA
    ABIERTA --> EN_PROCESO: atender
    ESCALADA --> EN_PROCESO: atender
    ABIERTA --> ESCALADA: plazo vencido
    EN_PROCESO --> ESCALADA: plazo vencido
    ABIERTA --> RESUELTA: resolver
    EN_PROCESO --> RESUELTA: resolver
    ESCALADA --> RESUELTA: resolver
    RESUELTA --> [*]
```

Una transición no permitida (por ejemplo, atender algo ya resuelto) devuelve error 409 en la API.

## Validaciones de una incidencia

| Campo | Regla |
|---|---|
| `titulo` | Obligatorio, máximo 200 caracteres |
| `descripcion` | Opcional, máximo 2000 caracteres |
| `ubicacion` | Obligatoria, máximo 200 caracteres |
| `prioridad`, fecha de creación, estado | Obligatorios |

Los textos se recortan (`strip`) antes de validar.

## Clasificación automática (Reto 2)

Implementada en `ClasificadorPorReglas`, detrás de la interfaz `ClasificadorIncidencia`.

**Tipo.** Se cuentan las palabras clave de cada categoría en el texto (las del **título pesan doble**). Gana la categoría con más coincidencias; si no hay ninguna **o hay empate**, se asigna **INFRAESTRUCTURA**.

- Tecnología: proyector, computador, wifi, internet, router, servidor, software, pantalla, monitor, teclado, mouse, hdmi, usb, moodle, correo, contraseña, aula virtual, entre otras.
- Infraestructura: puerta, ventana, techo, gotera, pared, piso, escalera, ascensor, cerradura, baño, grifo, tubería, fuga, silla, mesa, tablero, aire acondicionado, luz, bombillo, interruptor, tomacorriente, entre otras.

**Prioridad.**

| Condición | Prioridad |
|---|---|
| Hay una palabra crítica (incendio, humo, chispa, cortocircuito, gas, inundación, riesgo, peligro, emergencia, urgente, "sin luz", "sin agua"…) | **ALTA** |
| Solo hay palabras menores o estéticas (raya, estético, manchado, desgastado, sugerencia…) | **BAJA** |
| Cualquier otro caso | **MEDIA** |
| Queda MEDIA pero la ubicación es sensible (laboratorio, biblioteca, auditorio, servidor, urgencias, enfermería) | sube a **ALTA** |

Las palabras se comparan sin tildes ni mayúsculas. Las de 3 letras o menos deben coincidir exactas; las más largas coinciden por prefijo ("computador" acepta "computadores").

### Ejemplos

| Reporte | Resultado |
|---|---|
| "Proyector no enciende" en un aula | Tecnología · MEDIA |
| "Cortocircuito: hay chispas y humo en el tomacorriente" | Infraestructura · ALTA |
| "Proyector no enciende" en *Laboratorio 101* | Tecnología · ALTA (ubicación sensible) |
| "Pared rayada: una raya estética" | Infraestructura · BAJA |

## Seguimiento y SLA (Reto 1)

`SeguimientoService.revisarPendientes()` recorre las incidencias `ABIERTA` y `EN_PROCESO`. Si una superó el plazo de su prioridad, la **escala** y avisa por la app y por correo al área responsable.

| Prioridad | Plazo máximo sin atención |
|---|---|
| ALTA | 2 horas |
| MEDIA | 24 horas |
| BAJA | 72 horas |

El límite es **inclusivo**: una incidencia con exactamente el plazo cumplido ya está vencida. Pruebas de frontera: 1 minuto antes / justo en el plazo.

En esta versión la revisión se dispara a mano (botón "Revisar pendientes ahora" o `POST /seguimiento/revisar`); en producción sería un scheduler.

## Avisos generados

| Cuándo | Canal | Destinatario |
|---|---|---|
| Nuevo reporte (siempre) | App | `app-sabana` |
| Nuevo reporte de tecnología | Correo | `soporte-ti@unisabana.edu.co` |
| Nuevo reporte de infraestructura | Ticket al sistema de mantenimiento | Mantenimiento |
| Incidencia escalada por SLA | App y correo | `coordinacion-campus` y el área (TI o mantenimiento) |

Los correos son **simulados**: quedan en una bandeja en memoria que se consulta en `GET /notificaciones` o en la pestaña Avisos.

## Códigos QR (Reto 3)

- Formato: `campusfix://objeto/<ID>`, con ID alfanumérico de hasta 40 caracteres (letras, números y guion).
- El QR **solo lleva el id**; el catálogo resuelve qué objeto es, dónde está y de qué tipo. Por eso el usuario solo escanea y la descripción es opcional.
- Se puede reportar con el **texto** ya leído por la cámara o con la **imagen** del QR (PNG/JPG), que se decodifica con ZXing.

### Catálogo de ejemplo

| ID | Objeto | Ubicación | Tipo |
|---|---|---|---|
| `PROY-B302` | Proyector | Bloque B - Aula 302 | Tecnología |
| `PC-C101-01` | Computador 01 | Bloque C - Laboratorio 101 | Tecnología |
| `WIFI-A2` | Punto de acceso WiFi | Bloque A - Piso 2 | Tecnología |
| `PUERTA-A201` | Puerta del aula | Bloque A - Aula 201 | Infraestructura |
| `LUZ-A201` | Iluminación del aula | Bloque A - Aula 201 | Infraestructura |
| `BANO-B1` | Baño | Bloque B - Piso 1 | Infraestructura |
