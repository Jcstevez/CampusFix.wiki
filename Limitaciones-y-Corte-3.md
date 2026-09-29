# Limitaciones y trabajo para el Corte 3

Se dejan por escrito para que nadie las descubra en la demo.

| Limitación | Consecuencia | Qué habría que hacer |
|---|---|---|
| Correo y alertas **simulados** | No sale ningún correo real | Adaptador SMTP o push detrás del puerto `Notificador` (solo un adaptador nuevo) |
| Avisos **síncronos** dentro de la petición | Un notificador lento sube la latencia del reporte | Cola asíncrona o hilo aparte |
| Clasificación por palabras clave | No entiende contexto (negaciones), sinónimos fuera de la lista, y ante empate asume infraestructura; sin medición de precisión con datos reales | Medir con un conjunto etiquetado; reemplazar por ML detrás de `ClasificadorIncidencia` |
| El seguimiento se dispara **a mano** | Nadie lo ejecuta solo | Scheduler; evitar avisos duplicados con bloqueo |
| Sin autenticación ni identificación del reportante | Cualquiera puede reportar y cambiar estados | Integrar con el login de la App Sabana |
| Catálogo de objetos con QR **en memoria** y de ejemplo | Solo 6 objetos | Catálogo en base de datos |
| H2 en memoria, una conexión por operación (sin pool) | Se pierden los datos al reiniciar; candidato a cuello de botella | Base de datos persistente y pool de conexiones |
| Monolito modular | No escala por componente | Ningún reto lo exige; se decidió a propósito (ver [ADR-001](ADR-001-Arquitectura-hexagonal)) |
| Pruebas de carga con cliente y servidor en la misma máquina | Cifras optimistas, no dimensionan producción; el estrés no llegó al punto de quiebre | Repetir en máquinas separadas y subir la carga |
| Una petición de 52,9 s en el estrés | Sin causa confirmada | Repetir el estrés y registrar peticiones lentas (ver [Pruebas de carga](Pruebas-de-carga)) |
| Sin pruebas de interfaz (Selenium/Cypress) | Bonus opcional del curso no hecho | Cypress básico sobre la pantalla |

## Corte 3

El siguiente corte automatiza todo esto en **CI/CD con prácticas DevSecOps**: construcción y pruebas en cada cambio, análisis de seguridad y despliegue reproducible.
