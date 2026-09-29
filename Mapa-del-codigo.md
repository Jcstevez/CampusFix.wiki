# Mapa del código

Estilo: **hexagonal (puertos y adaptadores)**. La dependencia siempre va hacia adentro: `adapter → application → domain`.

```mermaid
flowchart LR
    subgraph ENTRADA[Adaptadores de entrada]
        HTTP[adapter.in.http<br/>ServidorHttp + pantalla web]
    end
    subgraph APP[Aplicación]
        PIN[port.in<br/>casos de uso]
        SVC[IncidenciaService<br/>ReporteQrService<br/>SeguimientoService]
        POUT[port.out<br/>puertos de salida]
    end
    subgraph CORE[Núcleo]
        DOM[domain<br/>Incidencia · Clasificador · CodigoQr · PoliticaSla]
        PAT[factory · strategy · observer]
    end
    subgraph SALIDA[Adaptadores de salida]
        JDBC[persistence<br/>JDBC + H2]
        NOT[notification<br/>bandeja simulada]
        QR[qr<br/>ZXing]
        CAT[catalog<br/>objetos con QR]
        MAN[mantenimiento<br/>Adapter del Corte 1]
    end
    HTTP --> PIN --> SVC --> POUT
    SVC --> DOM
    SVC --> PAT
    POUT -.implementan.-> JDBC & NOT & QR & CAT & MAN
```

## Paquetes

| Paquete | Qué contiene |
|---|---|
| `domain.incidencia` | `Incidencia` (estado, validaciones, vencimiento), `IncidenciaTecnologica`, `IncidenciaInfraestructura`, `Prioridad`, `EstadoIncidencia`, `TipoIncidencia` |
| `domain.clasificacion` | `ClasificadorIncidencia` (interfaz), `ClasificadorPorReglas`, `Clasificacion` |
| `domain.catalogo` | `ObjetoCampus`, `CodigoQr` (formato `campusfix://objeto/<ID>`) |
| `domain.seguimiento` | `PoliticaSla` (plazos por prioridad) |
| `domain.error` | Excepciones de negocio (no encontrado, QR inválido, QR ilegible, repositorio) |
| `factory` | `IncidenciaCreator`, `TecnologiaCreator`, `InfraestructuraCreator` |
| `strategy` | `EstrategiaIncidencia`, `EstrategiaTecnologica`, `EstrategiaInfraestructura` |
| `observer` | `IncidenciaSubject` (tolerante a fallas y seguro para hilos), `IncidenciaObserver` |
| `application` | `IncidenciaService`, `ReporteQrService`, `SeguimientoService` y los tres observers de aviso |
| `application.port.in` | `ReportarIncidenciaUseCase`, `ReportarPorQrUseCase`, `GestionarIncidenciasUseCase`, `SeguimientoUseCase` |
| `application.port.out` | `IncidenciaRepositorio`, `CatalogoObjetos`, `Notificador`, `MantenimientoPuerto`, `DecodificadorQr`, `GeneradorQr` |
| `adapter.in.http` | `ServidorHttp` (API JSON y pantalla web) |
| `adapter.out.persistence` | `IncidenciaRepositorioJdbc` (JDBC puro sobre H2) |
| `adapter.out.notification` | `NotificadorSimulado` (bandeja en memoria acotada a 10 000) |
| `adapter.out.qr` | `ZxingAdapter` (genera PNG y lee imágenes) |
| `adapter.out.catalog` | `CatalogoObjetosEnMemoria` (6 objetos de ejemplo) |
| `adapter.out.mantenimiento` | `MantenimientoAdapter` + `ExternalMaintenanceClient` |
| `bootstrap` | `Aplicacion` (raíz de composición) y `CampusFixApp` (punto de entrada) |

`src/main/resources/web/index.html` es la pantalla de demostración.

## Reglas de dependencia (verificadas por una prueba)

`ArquitecturaTest` lee los imports de `src/main` y falla si alguien rompe una regla:

- El núcleo no importa aplicación ni adaptadores, ni SQL, HTTP, JSON o ZXing.
- La aplicación no importa adaptadores.
- Los adaptadores de entrada y de salida no se conocen entre sí.
- Solo `bootstrap` conoce las implementaciones concretas.

## Flujo de un reporte

1. El adaptador HTTP recibe el reporte y llama al caso de uso (`ReportarIncidenciaUseCase` o `ReportarPorQrUseCase`).
2. El servicio **clasifica** (tipo y prioridad), el **Factory Method** crea la incidencia del tipo correcto y se **guarda** por el puerto `IncidenciaRepositorio`.
3. El **Subject** avisa a los observers: alerta en la app, correo a TI (solo tecnología) y ticket a mantenimiento (solo infraestructura).
4. Un observer que falla no rompe el reporte ni a los demás.

El diagrama de secuencia está en [Diagramas C4](Diagramas-C4).
