# El pipeline

El pipeline tiene tres workflows. `ci.yml` revisa cada cambio, `cd.yml` publica y despliega lo que llega a `main` (o a un tag `vX.Y.Z`) y `dora.yml` mide el desempeño de la entrega. La regla general es que **cada etapa es un job independiente**: si un job falla, el Pull Request no se puede fusionar y el despliegue no ocurre.

```mermaid
flowchart LR
    pr["Push a una rama<br/>o Pull Request"] --> ci
    main["Push a main<br/>o tag vX.Y.Z"] --> ci
    subgraph ci["ci.yml"]
        direction TB
        build["build-pruebas"]
        sast["sast (CodeQL)"]
        sca["sca (Trivy fs)"]
        sec["secretos (Gitleaks)"]
        img["imagen (Trivy image)"]
        build --> img
    end
    ci -->|"solo main o tag"| pub["publicar en GHCR<br/>SBOM + firma"]
    pub --> dep["desplegar en el runner autohospedado<br/>verificar firma + humo + SLO"]
    dep -->|"si falla"| rb["reversión automática"]
```

## `ci.yml`: integración continua

Corre en cada push a una rama distinta de `main` y en cada Pull Request hacia `main`. En `main` no corre solo: lo llama `cd.yml` como primera etapa (`workflow_call`), para no ejecutarlo dos veces por cambio. Por defecto los jobs solo tienen `contents: read`.

| Job | Qué hace | Cuándo detiene el pipeline |
|---|---|---|
| **Build, pruebas, cobertura y arquitectura** | Compila con Maven, ejecuta primero las 4 reglas de ArchUnit (`ArquitecturaTest`) y luego `mvn verify`: 60 pruebas unitarias, 4 de integración contra un PostgreSQL real levantado con Testcontainers y el reporte de JaCoCo. Publica los reportes como artefacto `reportes-pruebas`. | No compila, se viola una regla de arquitectura, falla una prueba o la cobertura de líneas del paquete `dominio` baja de **80 %**. |
| **SAST (CodeQL)** | Analiza el código Java sin ejecutarlo y sube los resultados a *Security → Code scanning*. CodeQL por sí solo no detiene nada: `scripts/umbral-sast.sh` lee el SARIF y aplica el umbral, descontando los hallazgos registrados en `.github/codeql/excepciones-sast.txt`. | Hay un hallazgo con `security-severity` **≥ 7.0** que no está registrado como tratado. |
| **SCA (dependencias con Trivy)** | `scripts/sca.sh` descarga las dependencias con Maven y le pasa a Trivy la caché `~/.m2` para revisar cada librería y su versión contra la base de CVE. | Hay una vulnerabilidad **HIGH o CRITICAL con corrección** disponible. |
| **Secretos (Gitleaks)** | `scripts/secretos.sh` ejecuta Gitleaks sobre **todo el historial** (`fetch-depth: 0`), no solo sobre los archivos actuales. | Aparece **un** secreto en cualquier commit. |
| **Imagen Docker y escaneo (Trivy)** | Depende del build. Valida el `docker-compose.yml`, construye la imagen, la escanea con Trivy (sistema operativo + `app.jar`) y genera el SBOM CycloneDX. | Hay una vulnerabilidad **CRITICAL con corrección** dentro de la imagen. |

Estos cinco jobs son los *status checks* obligatorios del ruleset `proteger-main`.

## `cd.yml`: despliegue continuo

Corre en cada push a `main`, en cada tag `v*.*.*` y a mano (*Run workflow*) para la reversión. Usa `concurrency` para que solo haya un despliegue a la vez: uno nuevo espera al anterior en lugar de cancelarlo.

| Job | Dónde corre | Qué hace |
|---|---|---|
| **CI** | GitHub | Llama a `ci.yml` completo. Si un job falla, no se publica nada. |
| **Publicar la imagen en GHCR** | GitHub | Calcula dos etiquetas: la versión del `pom.xml` (o del tag) y `sha-<commit>`. Construye la imagen, vuelve a escanearla (se escanea exactamente lo que se publica), genera el SBOM, publica las dos etiquetas en `ghcr.io/ethianwhor/dyas-devsecops`, firma el **digest** con cosign sin llaves (identidad OIDC del workflow) y adjunta el SBOM como atestación. Es el **único** job con `packages: write` e `id-token: write`. |
| **Desplegar y verificar** | Runner autohospedado (`self-hosted, linux, dyas`), environment `produccion` | Verifica la firma de la imagen (`verificar-firma.sh`), la despliega **por digest** con Docker Compose (`deploy.sh`), ejecuta la prueba de humo con la versión esperada (`smoke-test.sh`) y la prueba de carga del SLO con k6 (`slo.sh`). Si algo falla después de desplegar, el paso **Reversión automática** ejecuta `rollback.sh` y el pipeline queda en rojo. |
| **Reversión manual** | Runner autohospedado | Solo con *Run workflow*: valida el tag recibido, verifica que la imagen esté firmada por este workflow y vuelve a esa versión con prueba de humo. |

Los jobs del runner solo corren si la variable del repositorio `DESPLIEGUE` vale `activo`, y **nunca** con eventos `pull_request`: un Pull Request de un tercero no puede ejecutar código en la máquina del runner.

## `dora.yml`: métricas DORA

Cada lunes o a mano. `scripts/metricas-dora.sh` lee con la API de GitHub el historial del job **Desplegar y verificar** y calcula frecuencia de despliegue, tiempo de espera de los cambios, tasa de fallos y tiempo de restauración. Solo lee: no despliega.

## Umbrales

| Etapa | Detiene el pipeline cuando... | Dónde vive el umbral |
|---|---|---|
| Construcción | No compila. | `pom.xml` |
| Arquitectura | Se viola una de las 4 reglas de `ArquitecturaTest`. | `src/test/.../ArquitecturaTest.java` |
| Pruebas unitarias | Falla una prueba o la cobertura del dominio es menor que **80 %** (el enunciado exige 70 %). | `jacoco.cobertura.dominio` en `pom.xml` |
| Pruebas de integración | Falla una prueba. | `ReservasApiIT.java` |
| SAST | Hallazgo con severidad **≥ 7.0** sin tratar. | `scripts/umbral-sast.sh` |
| SCA | Vulnerabilidad **HIGH o CRITICAL con corrección**. | `scripts/sca.sh` |
| Secretos | **Un** secreto en cualquier commit. | `scripts/secretos.sh` |
| Imagen | Vulnerabilidad **CRITICAL con corrección**. | `scripts/escaneo-imagen.sh` |
| Firma | La imagen no la firmó `cd.yml` de este repositorio desde `main` o un tag. | `scripts/verificar-firma.sh` |
| Despliegue | El contenedor no queda sano, falla la prueba de humo, **p95 ≥ 500 ms** o **errores ≥ 1 %**. | `scripts/deploy.sh`, `scripts/smoke-test.sh`, `perf/slo.js` |

Todos los umbrales están versionados en el repositorio, no en la configuración de GitHub. Por eso el resultado es el mismo en local y en el pipeline: los jobs llaman exactamente a los mismos scripts que se ejecutaron en la máquina (ver [[Arquitectura verificada]] y [[Controles de seguridad]]).
