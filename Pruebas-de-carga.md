# Pruebas de carga

Herramienta: **k6**. Scripts versionados en [`perf/`](https://github.com/Jcstevez/CampusFix/blob/main/perf) (`baseline.js`, `carga.js`, `estres.js`). Los objetivos se fijaron **antes** de ejecutar.


> Estos objetivos se fijaron antes de correr las pruebas. Si se cambian,
> hay que hacerlo antes de ejecutar y dejar constancia en `docs/pruebas.md`.

Sistema bajo prueba: CampusFix corriendo localmente (`mvn compile exec:java`),
con H2 en memoria. Los tiempos son de **latencia del servidor medida por el
cliente k6 en la misma maquina**.

| Endpoint (nombre en k6)        | Reto / atributo de calidad                              |
|--------------------------------|---------------------------------------------------------|
| `POST /incidencias`            | Reto 2 (clasificacion automatica) · rendimiento         |
| `POST /incidencias/qr`         | Reto 3 (reporte eficiente por QR) · rendimiento         |
| `GET /incidencias/:id`        | Reto 1 (consultar el seguimiento) · rendimiento         |
| `POST /seguimiento/revisar`    | Reto 1 (que nada quede en el olvido) · escalabilidad    |

## Escenarios y objetivos

| Escenario | Tipo | Perfil | SLO (todos deben cumplirse) |
|-----------|------|--------|------------------------------|
| `baseline` | linea base | 1 usuario virtual, 30 s | p95 <= 100 ms por endpoint · errores = 0 % |
| `carga`    | carga esperada | rampa a 50 VUs (30 s), 50 VUs sostenidos (60 s), rampa a 0 (30 s); ademas `seguimiento/revisar` cada 5 s | p95 <= 500 ms por endpoint (`revisar` <= 1000 ms) · errores < 1 % |
| `estres`   | estres (buscar el limite) | 50 -> 100 -> 200 -> 300 -> 400 VUs, 45 s por escalon | Referencia: p95 <= 1000 ms y errores < 5 %. Se documenta **en que escalon deja de cumplirse** y por que |

Justificacion de los numeros: 50 usuarios simultaneos reportando es un
escenario generoso para un campus mediano (los reportes son eventos
esporadicos, no consultas continuas); 500 ms es el umbral en el que una
accion se siente "inmediata" en una app movil.

## Como se ejecutan

Ver [`perf/README.md`](https://github.com/Jcstevez/CampusFix/blob/main/perf/README.md).


## Resultados

Medidos con k6 el 28-sep-2026 (Windows 11, JDK 21, cliente y servidor en la misma máquina).

| Escenario | Endpoint | p95 (ms) | Throughput (req/s) | Errores | SLO | Resultado |
|---|---|---|---|---|---|---|
| baseline (1 VU, 30 s) | POST /incidencias | 5,9 | 9,2 (total) | 0 % | p95 ≤ 100 ms | Cumple |
| baseline | POST /incidencias/qr | 6,5 | | 0 % | p95 ≤ 100 ms | Cumple |
| baseline | GET /incidencias/:id | 2,8 | | 0 % | p95 ≤ 100 ms | Cumple |
| carga (hasta 50 VUs, 2 min) | POST /incidencias | 3,2 | 352 (total) | 0 % | p95 ≤ 500 ms, err < 1 % | Cumple |
| carga | POST /incidencias/qr | 3,1 | | 0 % | idem | Cumple |
| carga | GET /incidencias/:id | 2,0 | | 0 % | idem | Cumple |
| carga | POST /seguimiento/revisar | 33,8 | | 0 % | p95 ≤ 1000 ms | Cumple |
| estrés (hasta 400 VUs, 4 min) | POST /incidencias | 2,7 | 1480 (total) | 0 % | p95 ≤ 1000 ms, err < 5 % | Cumple |
| estrés | POST /incidencias/qr | 2,7 | | 0 % | idem | Cumple |
| estrés | GET /incidencias/:id | 3,0 | | 0 % | idem | Cumple |

Volumen: baseline 277 peticiones, carga 42 286, estrés 355 275; ninguna falló.
**Con 400 usuarios virtuales no se llegó al punto de quiebre**: no hubo errores
ni degradación del p95, así que el límite real del sistema es mayor que lo
probado (y la máquina compartida con k6 pudo ser la restricción).


## Análisis del cuello de botella

**Lo que sí muestran los datos**

1. `POST /seguimiento/revisar` es, de lejos, el endpoint más lento en carga
   (p95 33,8 ms frente a 2–3 ms de los demás, unas 10 veces más). Es coherente
   con su diseño: recorre todas las incidencias abiertas, así que su costo crece
   con los reportes acumulados. Es el primer candidato a cuello de botella.
2. El baseline mostró ~44 ms por GET antes de activar `TCP_NODELAY` en el
   servidor; tras el cambio bajó a ~2 ms (fue un hallazgo de la medición, no de
   la teoría).
3. Un solo `POST /incidencias/qr` del escenario de estrés tardó **52,9 s**
   (máximo), mientras su p95 fue 2,7 ms. Es una petición aislada entre miles y
   **no está explicada**: hipótesis, cola de conexiones del servidor
   (`backlog` por defecto) al subir a 400 VUs, o una pausa del JVM. Habría que
   repetir el estrés y registrar cuántas peticiones superan 1 s antes de
   afirmar la causa.

**Hipótesis que los datos no confirmaron ni descartaron:** la conexión JDBC por
operación (sin pool) no se vio como problema hasta 1480 req/s; y los avisos
síncronos son baratos porque la bandeja es en memoria (con SMTP real serían el
primer problema).

**Qué ofrece la arquitectura para mitigar:** el repositorio está detrás de un
puerto, así que agregar un pool o consultar solo lo vencido en `revisarPendientes`
es cambiar **un adaptador**; los avisos pueden pasar a una cola asíncrona
cambiando el `Notificador`. Lo que **no** ofrece: escalado horizontal
independiente (monolito modular con base embebida).


## Cómo repetirlo

```
winget install k6
powershell -ExecutionPolicy Bypass -File perf\ejecutar.ps1
```

Cada escenario deja su resumen en `perf/reports/<escenario>.md`.
