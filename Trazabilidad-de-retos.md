# Trazabilidad de los retos

Cada reto → atributo de calidad → decisión arquitectónica → dónde está en el código → prueba que lo verifica → resultado medido.


Cada reto → atributo de calidad → decisión → dónde está → prueba → resultado.
Resultados medidos el 28-sep-2026 con `mvn clean verify` (156 unitarias + 40 de
integración, 0 fallas, cobertura 96,6 % instrucciones / 82,0 % ramas) y k6
(detalle y salvedades en `docs/pruebas.md`, sección 3).

| Reto | Atributo de calidad | Decisión arquitectónica | Dónde está | Prueba | Resultado |
|---|---|---|---|---|---|
| **1a.** Alertas sobre los objetos reportados y correos a tecnología, sin que un fallo pierda el reporte | Modificabilidad, disponibilidad | Puertos `Notificador`/`MantenimientoPuerto` + Observer tolerante a fallas; adaptadores intercambiables (correo hoy simulado) | `application/AlertaObjetoReportadoObserver`, `CorreoTecnologiaObserver`, `MantenimientoInfraestructuraObserver`; `observer/IncidenciaSubject`; `adapter/out/notification`, `adapter/out/mantenimiento` | Unitarias `ObserversDeNotificacionTest`, `IncidenciaSubjectTest` (un observer que falla no afecta a los demás); integración `FlujoHttpIT` (correo a TI y alerta) | Unitarias 156/156 ✔ · `FlujoHttpIT` 26/26 ✔ con H2 y ZXing reales. **Límite:** correo simulado, avisos síncronos |
| **1b.** Que ningún reporte quede en el olvido | Confiabilidad / seguimiento | Estado de ciclo de vida + `PoliticaSla` por prioridad + caso de uso de revisión que escala y avisa | `domain/incidencia/Incidencia` (estado, `estaVencida`), `domain/seguimiento/PoliticaSla`, `application/SeguimientoService` | Unitarias `SeguimientoServiceTest` (límites 1 min antes / justo en el plazo; por prioridad; sin re-avisar), `IncidenciaTest`; `FlujoHttpIT` con reloj controlable; k6 `carga` (`POST /seguimiento/revisar`) | Unitarias ✔ · HTTP ✔ · `POST /seguimiento/revisar` p95 33,8 ms con 50 VUs (SLO ≤ 1000 ms) ✔. **Límite:** se dispara a mano (falta scheduler) |
| **2.** Clasificar automáticamente tecnología/infraestructura y decidir la prioridad | Modificabilidad, testeabilidad | Estrategia de clasificación detrás de la interfaz `ClasificadorIncidencia` (reglas hoy, ML mañana) + Factory Method elige el tipo | `domain/clasificacion/*`, `factory/*`, `application/IncidenciaService` | Unitarias `ClasificadorPorReglasTest` (clases de equivalencia, empate, palabras cortas, ubicación sensible); `FlujoHttpIT`; k6 `POST /incidencias` | Unitarias ✔ (incl. mutación: 7 defectos detectados) · HTTP ✔ · `POST /incidencias` p95 3,2 ms con 50 VUs (SLO ≤ 500 ms) ✔. **Límite:** palabras clave, sin contexto ni medición de precisión con datos reales |
| **3.** Simular QR y leerlos para reportar más eficiente | Usabilidad (menos pasos), modificabilidad | El QR solo lleva el id del objeto; catálogo resuelve tipo/ubicación; QR detrás de puertos `GeneradorQr`/`DecodificadorQr` (adaptador ZXing) | `domain/catalogo/CodigoQr`, `application/ReporteQrService`, `adapter/out/qr/ZxingAdapter`, `adapter/out/catalog` | Unitarias `CodigoQrTest`, `ReporteQrServiceTest`; integración `ZxingAdapterIT` (generar→leer, imagen sin QR); `FlujoHttpIT` (imprimir→escanear); k6 `POST /incidencias/qr` | Unitarias ✔ · HTTP ✔ · `ZxingAdapterIT` 6/6 ✔ (ZXing real) · `POST /incidencias/qr` p95 3,1 ms con 50 VUs (SLO ≤ 500 ms) ✔. **Límite:** no hay cámara real; se recibe imagen o texto |
| **Arquitectura** (transversal) | Modificabilidad | Regla de dependencia hexagonal | Toda la estructura de paquetes | `ArquitecturaTest` (lee los imports de `src/main`) | 8/8 ✔ |

## Estructura del repositorio

```
src/main/java/com/campusfix   domain · factory · strategy · observer · application · adapter · bootstrap
src/test/java/com/campusfix   pruebas unitarias (*Test) e integración (*IT) + support (dobles)
perf/                         SLO, scripts k6 y reportes
docs/                         arquitectura, ADR, diagramas, pruebas y documentos del Corte 1
```
