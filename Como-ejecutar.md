# Cómo ejecutar CampusFix

## Requisitos

- **Docker 24+ con Compose v2** (para correrlo en contenedor)
- **JDK 21 o superior** (`java -version`)
- **Maven 3.9+** (`mvn -v`)
- **k6** solo para las pruebas de carga (`winget install k6`)

## Con Docker (recomendado)

Solo necesitas Docker con Compose.

```
git clone https://github.com/Jcstevez/CampusFix.git
cd CampusFix
cp .env.example .env
docker compose up --build
```

Cuando `docker compose ps` muestre `healthy`, abre `http://localhost:8080`. La salud está en `http://localhost:8080/salud`. Los datos quedan en el volumen `campusfix-data`. Detalle completo en la [Guía de implementación](Guia-de-implementacion).

## Sin Docker (para desarrollo)

### Descargar y correr

```
git clone https://github.com/Jcstevez/CampusFix.git
cd CampusFix
mvn compile exec:java
```

Cuando diga `CampusFix escuchando en http://localhost:8080`, abre esa dirección en el navegador. Para detener la app: `Ctrl + C`.

Otro puerto: variable de entorno `PORT`.

## Comandos de Maven

| Comando | Qué hace |
|---|---|
| `mvn test` | Pruebas unitarias (`*Test`) |
| `mvn verify` | Unitarias + integración (`*IT`: H2 embebida, QR real, HTTP de caja negra) + cobertura |
| `mvn clean verify` | Igual, partiendo de cero |
| `mvn compile exec:java` | Arranca la aplicación |

Reportes: `target/surefire-reports`, `target/failsafe-reports` y la cobertura en `target/site/jacoco/index.html`.

## Pruebas de carga

```
powershell -ExecutionPolicy Bypass -File perf\ejecutar.ps1
```

Arranca la app, corre los tres escenarios (baseline, carga, estrés) y la apaga. En Linux o macOS: `bash perf/ejecutar.sh`. Resúmenes en `perf/reports/`. Ver [Pruebas de carga](Pruebas-de-carga).

## Problemas frecuentes

| Síntoma | Causa y solución |
|---|---|
| `release version 23 not supported` | El JDK de Maven es más viejo que el del pom. Con el pom actual (release 21) basta JDK 21 o superior |
| No aparece la pantalla o falta `src/main/resources/web` | Tienes una copia vieja. `git fetch origin` y `git pull origin main` |
| `curl` falla en PowerShell | En PowerShell `curl` es otro comando: usa `curl.exe` |
| Puerto 8080 ocupado | Cierra la otra instancia o cambia `PORT` |
| Maven lento dentro de OneDrive | La carpeta `target/` genera muchos archivos: clona fuera de OneDrive (por ejemplo `C:\dev`) |
| Los reportes desaparecen | Con `mvn exec:java` H2 está en memoria. Con Docker, revisa que `.env` tenga `JDBC_URL=jdbc:h2:file:/data/campusfix` |
