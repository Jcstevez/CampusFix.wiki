# API HTTP

Servidor HTTP del JDK (sin framework), JSON en español. Por defecto en `http://localhost:8080`. La lógica no vive aquí: este adaptador solo traduce HTTP a casos de uso y errores a códigos HTTP.

## Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/` | Pantalla web de demostración |
| GET | `/salud` | Estado del servicio: `{"estado":"ok"}` |
| POST | `/incidencias` | Reporte manual `{titulo, descripcion, ubicacion}` |
| POST | `/incidencias/qr` | Reporte por QR: JSON `{qr, descripcion}` **o** imagen (`Content-Type: image/*`) con `?descripcion=` |
| GET | `/incidencias` | Lista; filtro opcional `?estado=ABIERTA` |
| GET | `/incidencias/{id}` | Detalle |
| POST | `/incidencias/{id}/atender` | Pasa a `EN_PROCESO` |
| POST | `/incidencias/{id}/resolver` | Pasa a `RESUELTA` |
| POST | `/seguimiento/revisar` | Escala lo vencido; responde `{"escaladas": N}` |
| GET | `/notificaciones` | Bandeja simulada de correos y alertas |
| GET | `/qr/{objetoId}.png` | Imagen del QR del objeto ("imprimir la etiqueta") |

## Respuesta de una incidencia

```json
{
  "id": "0b8f5c1e-…",
  "tipo": "TECNOLOGIA",
  "titulo": "Proyector no enciende",
  "descripcion": "No enciende y hay clase",
  "ubicacion": "Edificio B - Salón 302",
  "prioridad": "MEDIA",
  "estado": "ABIERTA",
  "creadaEn": "2026-09-29T20:47:01Z"
}
```

## Códigos de error

| Código | Cuándo |
|---|---|
| 400 | Datos inválidos: falta un campo, JSON mal formado, estado desconocido, QR con formato incorrecto, imagen sin QR legible, cuerpo de más de 5 MB |
| 404 | La incidencia o el objeto no existen; ruta desconocida |
| 409 | Transición de estado no permitida (p. ej. resolver algo ya resuelto) |
| 500 | Error interno (se registra en el log; el mensaje al cliente es genérico) |

El cuerpo de un error es `{"error": "mensaje"}`.

## Ejemplos

Con PowerShell usa `curl.exe` (en PowerShell `curl` es otro comando). En CMD las comillas dobles internas se escapan con `\"`.

```
# Reporte manual
curl -X POST localhost:8080/incidencias -H "Content-Type: application/json" -d "{\"titulo\":\"Proyector no enciende\",\"descripcion\":\"No enciende y hay clase\",\"ubicacion\":\"Edificio B - Salon 302\"}"

# Imprimir el QR y reportar con él
curl -o proyector.png localhost:8080/qr/PROY-B302.png
curl -X POST localhost:8080/incidencias/qr -H "Content-Type: application/json" -d "{\"qr\":\"campusfix://objeto/PROY-B302\",\"descripcion\":\"No enciende\"}"
curl -X POST "localhost:8080/incidencias/qr?descripcion=No%20enciende" -H "Content-Type: image/png" --data-binary @proyector.png

# Avisos y seguimiento
curl localhost:8080/notificaciones
curl -X POST localhost:8080/seguimiento/revisar
```

## Detalles de implementación

- Un hilo virtual por petición (`newVirtualThreadPerTaskExecutor`).
- `TCP_NODELAY` activado: sin eso cada respuesta GET tardaba ~44 ms por la interacción entre Nagle y el ACK retardado; con el ajuste bajó a ~2 ms (hallazgo de las pruebas de carga).
- Límite de 5 MB por cuerpo.
