[![CI](https://github.com/ML-Ingesoft-II/Prestamos-Grupo4/actions/workflows/ci.yml/badge.svg)](https://github.com/ML-Ingesoft-II/Prestamos-Grupo4/actions/workflows/ci.yml)

# Prestamos-Grupo4

Laboratorio 6 — Ingeniería de Software II (UNAL 2026-II).

## Stack de pruebas elegido

| Pieza | Herramienta | Dependencia / Artefacto |
|-------|-------------|-------------------------|
| Framework de pruebas | JUnit 5 | `org.junit.jupiter:junit-jupiter` |
| Librería de dobles (mocks) | Mockito | `org.mockito:mockito-core` + `org.mockito:mockito-junit-jupiter` |
| Cliente HTTP + JSON | `java.net.http.HttpClient` + Jackson | `com.fasterxml.jackson.core:jackson-databind` |
| Servidor HTTP de prueba | OkHttp MockWebServer | `com.squareup.okhttp3:mockwebserver` |
| Herramienta de cobertura | JaCoCo | `org.jacoco:jacoco-maven-plugin` |

## Requisitos

- Java 17
- Maven 3.9+

## Comandos

Verificación completa (compila, ejecuta las pruebas, valida la cobertura y empaqueta). Es el mismo comando que corre el pipeline de CI:

```bash
mvn -B verify
```

Ejecutar las pruebas:

```bash
mvn test
```

Generar el reporte de cobertura:

```bash
mvn clean test
```

El reporte HTML queda disponible en:

```
target/site/jacoco/index.html
```

## Pipeline de CI

El flujo de integración continua ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) se ejecuta en cada `push` a `main` y en cada `pull_request`:

- **Jobs:**
  - `test`: compila, ejecuta las pruebas unitarias y de integración, y valida la cobertura mínima del 80 % con JaCoCo (`mvn -B verify`).
  - `build`: depende de `test` (`needs: test`), empaqueta la aplicación (`mvn -B package -DskipTests`) usando Java 21 y publica el `.jar`.
- **Matriz:** el job `test` se ejecuta en paralelo sobre `ubuntu-latest` con Java `17` y `21` (distribución `temurin`).
- **Caché:** `actions/setup-java@v6` utiliza `cache: maven` para reutilizar las dependencias descargadas en `~/.m2/repository` entre ejecuciones.
- **Artefactos:**
  - `reportes-java-17` y `reportes-java-21`: reportes de Surefire (`target/surefire-reports`) y JaCoCo (`target/site/jacoco`), publicados siempre (`if: always()`).
  - `aplicacion`: archivo empaquetado (`target/*.jar`) producido por el job `build`.
- **Checks exigidos:** la rama `main` está protegida mediante *ruleset* (sin `push` directo; requiere *pull request* aprobado) y exige que pasen los checks `test (17)` y `test (21)`.
