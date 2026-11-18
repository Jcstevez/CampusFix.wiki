# Límites del sistema final

Lo que CampusFix **todavía no hace** al cerrar el Corte 3. Cómo se resolvió cada pendiente del Corte 2 está en [Evolución](Evolucion) §4.

| Límite | Consecuencia | Qué habría que hacer |
|---|---|---|
| Sin autenticación ni roles | Cualquiera puede reportar o cambiar estados (riesgo aceptado en [Seguridad](Seguridad)) | Integrar el SSO de La Sabana y restringir `/atender`, `/resolver` y `/seguimiento/revisar` al personal |
| Correo y alertas **simulados** | No sale ningún correo real; los avisos quedan en `GET /notificaciones` | Adaptador SMTP detrás del puerto `Notificador` (el dominio no cambia) |
| Avisos síncronos | Un notificador lento sube la latencia del reporte | Cola asíncrona |
| Clasificación por palabras clave | No entiende contexto ni sinónimos; sin medición de precisión con datos reales | Conjunto etiquetado y, si hace falta, ML detrás de `ClasificadorIncidencia` |
| La revisión de plazos se dispara a mano | Nadie la ejecuta si no se programa | Cron cada 15 min ([Guía de implementación](Guia-de-implementacion) A6/B10) |
| H2 sin pool de conexiones; disco efímero en Render Free | Los datos se pierden al redesplegar en el plan gratis | Disco persistente o PostgreSQL gestionado |
| Una sola instancia | Breve indisponibilidad en cada despliegue | Plan con varias instancias y base externa |
| Punto de quiebre no medido; valor atípico de 52,9 s sin explicar | No se sabe el límite real en producción | Prueba de estrés contra el entorno desplegado |
| Paquete `strategy` con código sin uso | Deuda señalada por el profesor en el Corte 2 | Eliminarlo; el Strategy vive en `ClasificadorIncidencia` y `PoliticaSla` |
