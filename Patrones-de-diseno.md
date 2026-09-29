# Patrones de diseño

Los cuatro patrones del Corte 1 siguen vivos en el Corte 2; lo que cambió es dónde encajan dentro de la arquitectura hexagonal.

| Patrón | Para qué | Clases | En el Corte 2 |
|---|---|---|---|
| **Factory Method** | Crear el tipo correcto de incidencia sin que el cliente conozca la clase concreta | `IncidenciaCreator`, `TecnologiaCreator`, `InfraestructuraCreator` | El servicio elige el creador según lo que decide el clasificador |
| **Strategy** | Tratar cada tipo de forma distinta | `EstrategiaIncidencia`, `EstrategiaTecnologica`, `EstrategiaInfraestructura` | Sin cambios; vive en el núcleo |
| **Adapter** | Traducir al contrato del sistema externo de mantenimiento | `MantenimientoAdapter`, `ExternalMaintenanceClient` | Ahora es un **adaptador de salida** que implementa el puerto `MantenimientoPuerto` |
| **Observer** | Avisar a varios interesados al crear una incidencia | `IncidenciaSubject`, `IncidenciaObserver` | Tolerante a fallas: si un observer falla, los demás siguen; seguro para hilos (`CopyOnWriteArrayList`) |

## Observers concretos (Reto 1)

| Observer | Cuándo actúa | Qué hace |
|---|---|---|
| `AlertaObjetoReportadoObserver` | Siempre | Alerta en la app: "Nuevo reporte: …" |
| `CorreoTecnologiaObserver` | Solo tecnología | Correo al área de TI |
| `MantenimientoInfraestructuraObserver` | Solo infraestructura | Ticket a mantenimiento por el puerto `MantenimientoPuerto` |

## Documentos originales del Corte 1

- [Factory Method](Patron-Factory-Method)
- [Strategy](Patron-Strategy)
- [Adapter](Patron-Adapter)

## Por qué siguen sirviendo

Los patrones eran la base de la modificabilidad que el Corte 2 pedía. Por ejemplo, el Adapter ya aislaba al sistema externo; con la arquitectura hexagonal esa idea se generalizó a **todo** lo que está fuera del núcleo (base de datos, correo, QR, catálogo).
