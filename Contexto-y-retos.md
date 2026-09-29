# Contexto y retos

## Qué es CampusFix

En un campus se dañan cosas todo el tiempo: un proyector que no enciende, una puerta que no cierra, el WiFi caído. Hoy reportarlo depende de que alguien avise y de que el aviso llegue a la persona correcta. CampusFix es un módulo para la **App Sabana** que ordena ese proceso: reporte simple, clasificación automática, aviso al área y seguimiento.

La interfaz de la app existe como maqueta en el repositorio `Interfaz_Arquitectura` (HTML y CSS, móvil). CampusFix aporta la lógica que hay detrás y una pantalla de demostración propia.

## Corte 1: diseño con patrones

Se modeló el dominio (`Incidencia`) aplicando **SOLID** y cuatro patrones de diseño:

- **Factory Method:** crear el tipo correcto de incidencia (tecnológica o de infraestructura).
- **Strategy:** tratamiento distinto según el tipo.
- **Adapter:** hablar con el sistema externo de mantenimiento.
- **Observer:** avisar a los interesados cuando se crea una incidencia.

Detalle en [Patrones de diseño](Patrones-de-diseno).

## Corte 2: los tres retos

El enunciado pide **evolucionar** el proyecto respondiendo a tres retos, cada uno con una decisión arquitectónica justificada, pruebas y evidencia:

1. **Reportes que no queden en el olvido.** Alertas sobre los objetos reportados y correos al área de tecnología.
2. **Clasificación automática** (tecnología / infraestructura) y decidir qué es prioritario.
3. **Simular QR** para reportar de forma más eficiente, y cómo se leen esos QR.

## Entregables del Corte 2

| Entregable | Dónde |
|---|---|
| Comparación de estilos y decisión (ADR) | [ADR-001](ADR-001-Arquitectura-hexagonal) |
| Diagramas C4 (contexto, contenedores, componentes) | [Diagramas C4](Diagramas-C4) |
| Código reorganizado al estilo | [Mapa del código](Mapa-del-codigo) |
| Pruebas unitarias, de integración y de carga | [Pruebas](Pruebas), [Pruebas de carga](Pruebas-de-carga) |
| Trazabilidad reto → decisión → prueba → resultado | [Trazabilidad de retos](Trazabilidad-de-retos) |
| Documentación de arquitectura | [Arquitectura](Arquitectura) |

## Atributos de calidad que dominan

- **Modificabilidad:** hoy el correo y el QR son simulados; mañana serán SMTP real, push y cámara del celular.
- **Testeabilidad:** las reglas de negocio se prueban sin base de datos ni red.
- **Disponibilidad del reporte:** un aviso que falla no debe perder el reporte.
- **Rendimiento:** picos de reportes moderados.
