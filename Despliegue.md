# Despliegue

Cada cambio que llega a `main` (y cada tag `vX.Y.Z`) se publica como imagen versionada en GHCR y se despliega automáticamente con Docker Compose en la máquina del equipo, a través de un runner autohospedado. El despliegue solo se da por bueno si pasan la prueba de humo y el SLO.

```mermaid
flowchart LR
    gh["GitHub Actions<br/>cd.yml"] -->|"publicar: build + Trivy + SBOM + push + firma"| ghcr["GHCR<br/>ghcr.io/ethianwhor/dyas-devsecops"]
    gh -->|"job desplegar"| runner["Runner dyas-wsl<br/>(Ubuntu 24.04 en WSL2, usuario runner)"]
    runner -->|"1. verificar firma (cosign)"| ghcr
    runner -->|"2. docker compose up por digest"| app["app :8090"]
    app --> db[("postgres<br/>127.0.0.1:5433")]
    runner -->|"3. prueba de humo<br/>4. k6 (SLO)"| app
```

## Runner autohospedado

| Dato | Valor |
|---|---|
| Nombre | `dyas-wsl` |
| Máquina | `DESKTOP-1GV8PRS`, Ubuntu 24.04 sobre WSL2, Docker Desktop con integración WSL |
| Etiquetas | `self-hosted`, `Linux`, `X64`, `dyas` |
| Usuario | `runner` (sin privilegios de administrador, miembro del grupo `docker`) |
| Servicio | `actions.runner.EthianWhor-DYAS-DevSecOps.dyas-wsl.service` (systemd, arranca solo) |
| Estado | `online` |

Evidencia (API de GitHub y `systemctl` en la máquina):

```text
== Runners registrados
dyas-wsl | Linux | online | etiquetas: self-hosted, Linux, X64, dyas

● actions.runner.EthianWhor-DYAS-DevSecOps.dyas-wsl.service - GitHub Actions Runner (EthianWhor-DYAS-DevSecOps.dyas-wsl)
     Loaded: loaded (/etc/systemd/system/actions.runner.EthianWhor-DYAS-DevSecOps.dyas-wsl.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-11-02 21:34:37 -05
```

Los jobs que usan el runner (`desplegar` y `revertir`) solo existen en `cd.yml`, que no se dispara con `pull_request`; además solo corren si la variable del repositorio `DESPLIEGUE` vale `activo`.

## Environment `produccion`

| Configuración | Valor |
|---|---|
| Ramas y tags permitidos | `main` (rama) y `v*` (tag) |
| Secretos | `POSTGRES_PASSWORD`, `GESTOR_CLAVE`, `CONSULTA_CLAVE` (generados aleatoriamente, 32 caracteres; los valores no se muestran y GitHub no permite volver a leerlos) |
| Variables | `POSTGRES_DB=reservas`, `POSTGRES_USER=reservas`, `GESTOR_USUARIO=gestor`, `CONSULTA_USUARIO=consulta`, `APP_URL=http://192.168.1.71:8090` |
| Variable del repositorio | `DESPLIEGUE=activo` |
| Aprobación manual | No (despliegue continuo). Ver la reflexión sobre entrega continua. |

En los logs, los secretos aparecen como `***`.

## `main` protegida

Ruleset `proteger-main` (activo, sobre la rama por defecto):

- Pull Request obligatorio con **1 aprobación**.
- Los cinco checks obligatorios: `Build, pruebas, cobertura y arquitectura`, `SAST (CodeQL)`, `SCA (dependencias con Trivy)`, `Secretos (Gitleaks)` e `Imagen Docker y escaneo (Trivy)`.
- Bloqueo de *force push* y de borrado de la rama.

Como el equipo tiene un solo integrante y GitHub no permite aprobar el propio Pull Request, el rol **administrador** del repositorio puede saltarse la aprobación **solo dentro de un Pull Request** (`bypass_mode: pull_request`). Los cinco checks se esperaron en verde antes de fusionar cada PR, y un push directo a `main` sigue bloqueado.

## Primer despliegue en verde

Al fusionar el [PR #1](https://github.com/EthianWhor/DYAS-DevSecOps/pull/1) (`integrantes.txt`) corrió [CD #41567374852](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41567374852) con los ocho jobs en verde:

```text
CI / Build, pruebas, cobertura y arquitectura   ✓
CI / SAST (CodeQL)                               ✓
CI / SCA (dependencias con Trivy)                ✓
CI / Secretos (Gitleaks)                         ✓
CI / Imagen Docker y escaneo (Trivy)             ✓
Publicar la imagen en GHCR                       ✓
Desplegar y verificar                            ✓   (runner "dyas-wsl")
Reversión manual                                 —   (omitido: solo con Run workflow)
```

**Publicar la imagen en GHCR** ([job](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41567374852/job/125692950941)): la misma imagen con dos etiquetas, el escaneo, el SBOM y la firma.

```text
==> Quality gate: CRITICAL con corrección disponible
==> SBOM en reportes/sbom-imagen.cdx.json: 223 componentes (85 librerías Java, 136 paquetes del sistema operativo)
sha-fe7565d: digest: sha256:f012522ef4b9154fb50bd3076fb452b093e1051ef9ddc5618ad3546cbcbd4316 size: 856
1.0.0: digest: sha256:f012522ef4b9154fb50bd3076fb452b093e1051ef9ddc5618ad3546cbcbd4316 size: 856
Pushing signature to: ghcr.io/ethianwhor/dyas-devsecops
```

**Desplegar y verificar** ([job](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41567374852/job/125693513727)), en el runner `dyas-wsl`:

```text
==> Verificando la firma de ghcr.io/ethianwhor/dyas-devsecops@sha256:f012522ef4b9154fb50bd3076fb452b093e1051ef9ddc5618ad3546cbcbd4316
==> Firma válida: ghcr.io/ethianwhor/dyas-devsecops@sha256:f012522ef4b9154fb50bd3076fb452b093e1051ef9ddc5618ad3546cbcbd4316
==> Desplegando ghcr.io/ethianwhor/dyas-devsecops:sha-fe7565d@sha256:f012522e...
==> ghcr.io/ethianwhor/dyas-devsecops:sha-fe7565d@sha256:f012522e... desplegada y saludable
NAME                  IMAGE                                                         STATUS
reservas-app-1        ghcr.io/ethianwhor/dyas-devsecops:sha-fe7565d@sha256:f0125... Up 16 seconds (healthy)
reservas-postgres-1   postgres:18.6-alpine                                          Up 22 seconds (healthy)
==> Prueba de humo contra http://localhost:8090
  ok  health UP
  ok  versión 1.0.0+sha.fe7565d
  ok  sin credenciales responde 401
  ok  reserva creada (19696432-fe7f-40d7-a45a-7554a88f1462)
  ok  reserva consultada
  ok  reserva cancelada
==> Prueba de humo superada
  █ THRESHOLDS
    ✓ 'rate>0.99' rate=100.00%
    ✓ 'p(95)<500' p(95)=18.32ms
    ✓ 'rate<0.01' rate=0.00%
    http_reqs......................: 839    28.47577/s
```

El reporte de k6 quedó como [artefacto `reporte-slo`](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41567374852/artifacts/13199623407). La imagen se despliega **por digest** (`:sha-fe7565d@sha256:...`), así que aunque alguien moviera la etiqueta en el registro, se despliega exactamente lo que se verificó.

Comprobación desde otro equipo de la red:

```sh
curl -s http://192.168.1.71:8090/actuator/info
```

```json
{"app":{"version":"1.0.0+sha.fe7565d"}}
```

Logs completos: [publicar](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/cd1-publicar.log) · [desplegar](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/cd1-desplegar.log) · [configuración de GitHub](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/configuracion-github.txt)

## Versión `v1.1.0` publicada y desplegada

En el [PR #8](https://github.com/EthianWhor/DYAS-DevSecOps/pull/8) se actualizó `<version>` del `pom.xml` a `1.1.0` y se agregó el `CHANGELOG.md`. Después de fusionarlo se creó el tag:

```sh
git checkout main && git pull
git tag v1.1.0
git push origin v1.1.0
```

El tag disparó [CD #41571280624](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41571280624), en verde. La versión de la imagen sale del nombre del tag (`v1.1.0` → `1.1.0`):

```text
sha-d47bc70: digest: sha256:0540df763430290dd81edf0e6ad3d4e3470865d9dc076f9e8505eaf3929de15a size: 856
1.1.0: digest: sha256:0540df763430290dd81edf0e6ad3d4e3470865d9dc076f9e8505eaf3929de15a size: 856
==> Firma válida: ghcr.io/ethianwhor/dyas-devsecops@sha256:0540df763430290dd81edf0e6ad3d4e3470865d9dc076f9e8505eaf3929de15a
  ok  versión 1.1.0+sha.d47bc70
    ✓ 'p(95)<500' p(95)=18.51ms
```

```sh
curl -s http://192.168.1.71:8090/actuator/info
```

```json
{"app":{"version":"1.1.0+sha.d47bc70"}}
```

Los cambios de la versión quedaron en el [Release v1.1.0](https://github.com/EthianWhor/DYAS-DevSecOps/releases/tag/v1.1.0) y en `CHANGELOG.md`.

Logs completos: [publicar v1.1.0](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/tag-v1.1.0-publicar.log) · [desplegar v1.1.0](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/tag-v1.1.0-desplegar.log)

## Historial de despliegues

| Ejecución | Origen | Versión | Resultado |
|---|---|---|---|
| [41567374852](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41567374852) | PR #1 (integrantes) | `1.0.0+sha.fe7565d` | ✓ desplegado |
| [41568945319](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41568945319) | PR #6 (ejercicio 5) | `1.0.0+sha.fbcd901` | ✗ SLO incumplido, reversión automática a `fe7565d` |
| [41570380875](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41570380875) | PR #7 (revert) | `1.0.0+sha.0bfcb6d` | ✓ desplegado |
| [41571170510](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41571170510) | PR #8 (versión 1.1.0) | `1.1.0+sha.d47bc70` | ✓ desplegado |
| [41571280624](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41571280624) | tag `v1.1.0` | `1.1.0+sha.d47bc70` | ✓ desplegado |
| [41572518803](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41572518803) | *Run workflow* `sha-0bfcb6d` | `1.0.0+sha.0bfcb6d` | ✓ reversión manual |
| [41572681888](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41572681888) | *Run workflow* `1.1.0` | `1.1.0+sha.d47bc70` | ✓ vuelta a la última versión |

## Imagen en GHCR

[`ghcr.io/ethianwhor/dyas-devsecops`](https://github.com/EthianWhor/DYAS-DevSecOps/pkgs/container/dyas-devsecops): cada versión publicada tiene la etiqueta de versión (`1.0.0`, `1.1.0`) y la del commit (`sha-<commit>`), además de la firma y la atestación del SBOM. Nunca se publica `latest`.
