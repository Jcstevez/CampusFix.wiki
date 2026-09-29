# Pantalla de demo

Además de la API, la app sirve una **pantalla web** en `http://localhost:8080`. No es la maqueta del repositorio `Interfaz_Arquitectura` (esa es solo HTML y CSS y no está conectada): es una interfaz propia, móvil primero, que usa la misma API y permite mostrar los tres retos en vivo. Vive en `src/main/resources/web/index.html` y la sirve el adaptador HTTP; no tiene reglas de negocio.

> Para verla como celular en el navegador: F12 y el ícono de dispositivo móvil.

## Reportar

![Reportar con QR](images/reportar.png)

- **Con QR (Reto 3):** los 6 objetos del catálogo aparecen con su QR. Se filtran por tipo (Todos, Tecnología, Infraestructura); al tocar uno se "escanea". Hay un campo de **salón** opcional y la descripción. También se puede **subir una imagen** de un QR.
- **Manual (Reto 2):** título, descripción, **edificio** (A, B, C, D, E, F, G, H o Ad Portas) y un campo de texto para el **salón o espacio**, porque hay muchos y no se conocen de antemano. La ubicación queda como `Edificio D - Salón 12`.

## Incidencias

![Lista de incidencias con filtros](images/incidencias.png)

Lista con etiquetas de prioridad, estado y tipo. Filtros por **estado, prioridad, tipo y edificio**, más una **búsqueda** por título, descripción o salón, con contador ("2 de 2 incidencias"). Botones **Atender** y **Resolver** en cada tarjeta.

## Avisos

- Botón **Revisar pendientes ahora** (escala lo vencido según el SLA).
- **Bandeja simulada** de correos y alertas generados por los reportes (Reto 1).

## Guion de demostración (3 minutos)

1. **Reto 3, QR.** Reportar → toca *Proyector* → escribe "no enciende" → *Enviar*. Mensaje verde con tipo y prioridad.
2. **Reto 2, clasificación.** Reporte manual "Cortocircuito", descripción "hay chispas y humo en el tomacorriente" → sale **infraestructura / ALTA**. Otro: "Pared rayada" con "una raya estética" → **BAJA**. Otro: "Proyector no enciende" en el edificio C, salón "Laboratorio 101" → **ALTA por ubicación sensible**.
3. **Filtros.** Pestaña Incidencias: filtra por prioridad ALTA, luego por tipo y edificio; busca por texto.
4. **Reto 1, avisos.** Pestaña Avisos: el correo simulado a tecnología y la alerta en la app. Botón *Revisar pendientes* (no escala nada porque los reportes son recientes; el SLA está probado con un reloj controlable).
5. Cierra con Atender / Resolver en una incidencia.

## Limitaciones

- Los datos están en memoria: se borran al cerrar la app.
- Los correos y las alertas son simulados.
- El catálogo de objetos con QR trae solo 6 de ejemplo (bloques A, B y C); el campo de salón del reporte con QR se agrega a la descripción y no cambia la ubicación del catálogo.
