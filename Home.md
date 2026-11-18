# CampusFix

Sistema de gestión y seguimiento de **incidencias del campus** (tecnología e infraestructura), diseñado como una nueva función de la **App Sabana** ("Reportar alerta").
Proyecto de *Diseño y Arquitectura de Software* — Universidad de La Sabana.

Repositorio: https://github.com/Jcstevez/CampusFix · Sistema desplegado: https://campusfix-chbc.onrender.com

![Pantalla de reporte con QR](images/reportar.png)

## En una frase

Un estudiante escanea el QR pegado en un objeto dañado (o lo reporta a mano), el sistema **clasifica** el reporte y decide su **prioridad** automáticamente, **avisa** al área responsable y **vigila** que no se quede sin atender.

## Qué se hizo en el Corte 2

| Reto | Respuesta |
|---|---|
| **1.** Que los reportes no queden en el olvido | Alertas en la app, correo a tecnología y ticket a mantenimiento; seguimiento con plazos (SLA) que escala lo vencido |
| **2.** Clasificación automática y prioridad | Clasificador por reglas detrás de una interfaz (reemplazable por ML) |
| **3.** Simular y leer QR | QR con el id del objeto, catálogo que resuelve qué es y dónde está, generación y lectura de imágenes con ZXing |

Todo sobre una **arquitectura hexagonal** (puertos y adaptadores), con pruebas unitarias, de integración y de carga, y una pantalla web de demostración.

## Resultados en números

| | |
|---|---|
| Pruebas unitarias | 156 correctas, 0 fallas |
| Pruebas de integración | 40 correctas, 0 fallas (H2, ZXing y HTTP reales) |
| Cobertura (JaCoCo) | 96,6 % instrucciones · 82,0 % ramas |
| Carga | Todos los SLO se cumplen, 0 % de errores hasta 400 usuarios virtuales (~1480 req/s) |
| Pipeline (Corte 3) | 8 checks obligatorios en cada PR, ~3 min; CD automático a Render con humo y k6 sobre los endpoints de los retos |
| Seguridad (Corte 3) | SAST, SCA, secretos e imagen en 0 hallazgos bloqueantes; PR #22 (Log4Shell) y PR #20 (arquitectura) bloqueados |
| Entrega | Release v1.0.0, rollback probado, [sistema desplegado](https://campusfix-chbc.onrender.com) |

## Índice

| Página | Contenido |
|---|---|
| [Contexto y retos](Contexto-y-retos) | Qué es CampusFix, qué se hizo en el Corte 1 y qué pidió el Corte 2 |
| [Arquitectura](Arquitectura) | Arquitectura inicial vs. evolucionada, cómo responde a cada reto |
| [ADR-001](ADR-001-Arquitectura-hexagonal) | Comparación de 4 estilos y decisión |
| [Diagramas C4](Diagramas-C4) | Contexto, contenedores, componentes y secuencia |
| [Mapa del código](Mapa-del-codigo) | Paquetes, puertos, adaptadores y dónde vive cada cosa |
| [Patrones de diseño](Patrones-de-diseno) | Factory Method, Strategy, Adapter y Observer en el código |
| [Reglas de negocio](Reglas-de-negocio) | Clasificación, prioridad, estados, SLA y QR |
| [API HTTP](API-HTTP) | Endpoints, ejemplos y códigos de error |
| [Pantalla de demo](Pantalla-de-demo) | La interfaz web y un guion para mostrarla |
| [Cómo ejecutar](Como-ejecutar) | Instalar, correr la app, las pruebas y la carga |
| [Pruebas](Pruebas) | Estrategia por niveles y resultados |
| [Pruebas de carga](Pruebas-de-carga) | SLO, resultados y cuello de botella |
| [Trazabilidad de retos](Trazabilidad-de-retos) | Reto → decisión → código → prueba → resultado |
| [Límites del sistema final](Limitaciones-y-Corte-3) | Lo que CampusFix todavía no hace |

## Corte 3: entrega continua y segura

| Página | Contenido |
|---|---|
| [Evolución](Evolucion) | Los tres cortes, qué se mantuvo, qué cambió y la retroalimentación del Corte 2 |
| [DevOps](DevOps) | Pipeline, etapas, umbrales, despliegue y rollback |
| [Seguridad](Seguridad) | Modelo de amenazas STRIDE, compuertas, hallazgos y PR bloqueado |
| [Vista de despliegue](Vista-de-despliegue) | Dónde corre cada contenedor y cómo se comunican |
| [ADR-002](ADR-002-Estrategia-de-despliegue) · [ADR-003](ADR-003-Seguridad-del-pipeline) | Decisiones de despliegue y de seguridad del pipeline |
| [Guía de implementación](Guia-de-implementacion) | Cómo instalar y operar CampusFix, para el equipo técnico del negocio |
| [SLO](SLO) · [Changelog](Changelog) | Objetivos de servicio y versiones |
