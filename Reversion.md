# Reversión

Revertir es volver a desplegar una imagen anterior. Funciona porque las imágenes son inmutables (`sha-<commit>`, desplegadas por digest) y los datos de PostgreSQL viven en un volumen aparte: cambiar la imagen de la aplicación no toca los datos. `scripts/deploy.sh` guarda en `~/.reservas-despliegue/` qué imagen estaba antes (`anterior`) y cuál está ahora (`actual`), y `scripts/rollback.sh` vuelve a la anterior (o a la que se le indique) y ejecuta la prueba de humo.

Se probó de tres formas: en local, automática en el pipeline (ejercicio 5) y manual desde *Run workflow*.

## 1. En local

Con dos imágenes construidas en la máquina (`reservas:v1` y `reservas:v2`):

```text
$ scripts/deploy.sh reservas:v1 && scripts/smoke-test.sh 1.0.0-v1      # ok
$ scripts/deploy.sh reservas:v2 && scripts/smoke-test.sh 1.0.0-v2      # ok
$ cat ~/.reservas-despliegue/actual ~/.reservas-despliegue/anterior
reservas:v2
reservas:v1
$ scripts/rollback.sh
==> Reversión a reservas:v1
==> Desplegando reservas:v1
==> reservas:v1 desplegada y saludable
==> Prueba de humo contra http://localhost:8090
  ok  health UP
  ok  versión desplegada: {"app":{"version":"1.0.0-v1"}}
  ok  sin credenciales responde 401
  ok  reserva creada (172f59a1-8517-4c61-b0a8-699b37bd0c64)
  ok  reserva consultada
  ok  reserva cancelada
==> Prueba de humo superada
```

Y la prueba de humo detecta una versión equivocada:

```text
$ scripts/smoke-test.sh 9.9.9
==> Prueba de humo contra http://localhost:8090
  ok  health UP
PRUEBA DE HUMO FALLIDA: se esperaba la versión 9.9.9 y responde {"app":{"version":"1.0.0-v1"}}
código de salida: 1
```

## 2. Reversión automática (ejercicio 5)

**Cambio** ([PR #6](https://github.com/EthianWhor/DYAS-DevSecOps/pull/6)): `Thread.sleep(600)` en el método `listar` de `ReservaController`, para simular una consulta lenta. Las pruebas pasan y los cinco checks del PR quedaron en verde: **el CI no lo detecta**. Se fusionó a `main` a propósito.

**Resultado** ([CD #41568945319](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41568945319), job [Desplegar y verificar](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41568945319/job/125699538321)): la versión nueva se desplegó y pasó la prueba de humo, pero **incumplió el SLO**, y el paso *Reversión automática* volvió a la versión anterior:

```text
==> Firma válida: ghcr.io/ethianwhor/dyas-devsecops@sha256:5fd51324c28e77ac829ac1b427004a0c5803782e7c612e56e25c3d0cb56e2f26
==> ghcr.io/ethianwhor/dyas-devsecops:sha-fbcd901@sha256:5fd51324... desplegada y saludable
==> Prueba de humo contra http://localhost:8090
  ok  versión 1.0.0+sha.fbcd901
  ...
==> Prueba de humo superada
##[group]Run scripts/slo.sh
    ✓ 'rate>0.99' rate=100.00%
    ✗ 'p(95)<500' p(95)=612.07ms
    ✓ 'rate<0.01' rate=0.00%
level=error msg="thresholds on metrics 'http_req_duration' have been crossed"
##[error]Process completed with exit code 99.
##[group]Run scripts/rollback.sh
==> Reversión a ghcr.io/ethianwhor/dyas-devsecops:sha-fe7565d@sha256:f012522ef4b9154fb50bd3076fb452b093e1051ef9ddc5618ad3546cbcbd4316
==> ghcr.io/ethianwhor/dyas-devsecops:sha-fe7565d@sha256:f012522e... desplegada y saludable
==> Prueba de humo contra http://localhost:8090
  ok  health UP
  ok  versión desplegada: {"app":{"version":"1.0.0+sha.fe7565d"}}
  ok  sin credenciales responde 401
  ok  reserva creada (433ece13-a8a5-40d5-8b64-0626e73eeb03)
  ok  reserva consultada
  ok  reserva cancelada
==> Prueba de humo superada
```

El pipeline queda en **rojo** aunque la reversión funcionó: la versión nueva no pasó la verificación. El sistema siguió respondiendo con la versión anterior (`1.0.0+sha.fe7565d`). Después se revirtió el commit con `git revert` en el [PR #7](https://github.com/EthianWhor/DYAS-DevSecOps/pull/7), que se desplegó en verde.

**Un intento anterior que vale la pena contar:** la primera ejecución de este job falló **antes** de desplegar, en *Verificar la firma de la imagen*, porque la máquina perdió por un momento la resolución de DNS hacia `tuf-repo-cdn.sigstore.dev` (cosign no pudo descargar la raíz de confianza de Sigstore). El script trató la falta de verificación como una firma inválida y **no desplegó**: el control falla cerrado. Restablecida la red, se volvió a ejecutar el job y ocurrió lo esperado (SLO incumplido y reversión).

Logs completos: [reversión automática](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/ej5-cd-desplegar.log) · [intento con fallo de DNS](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/ej5-cd-intento1-fallo-dns-sigstore.log)

## 3. Reversión manual (*Run workflow*)

Con `1.1.0` desplegada, se pidió volver a la versión anterior desde *Actions → CD → Run workflow* con el tag `sha-0bfcb6d` ([CD #41572518803](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41572518803), job [Reversión manual](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41572518803/job/125708485921)). Solo corre ese job; CI, publicar y desplegar quedan omitidos:

```text
  TAG: sha-0bfcb6d
==> Verificando la firma de ghcr.io/ethianwhor/dyas-devsecops@sha256:5ce1b20a4adf160fd3a7d09b3d2238c6824ee38b76984b2ddcd9c9889980ba58
==> Firma válida: ghcr.io/ethianwhor/dyas-devsecops@sha256:5ce1b20a4adf160fd3a7d09b3d2238c6824ee38b76984b2ddcd9c9889980ba58
==> Reversión a ghcr.io/ethianwhor/dyas-devsecops:sha-0bfcb6d@sha256:5ce1b20a...
==> ghcr.io/ethianwhor/dyas-devsecops:sha-0bfcb6d@sha256:5ce1b20a... desplegada y saludable
==> Prueba de humo contra http://localhost:8090
  ok  health UP
  ok  versión desplegada: {"app":{"version":"1.0.0+sha.0bfcb6d"}}
  ok  sin credenciales responde 401
  ok  reserva creada (b055b788-d4a8-4a9c-b6b4-f88021f212c3)
  ok  reserva consultada
  ok  reserva cancelada
==> Prueba de humo superada
```

La reversión también es un despliegue: primero verifica que la imagen la haya firmado `cd.yml` de este repositorio. El tag que llega por el formulario se valida (`^[A-Za-z0-9._-]+$`) y se pasa por variable de entorno, nunca directo dentro del script.

Al terminar, se volvió a la última versión con otra ejecución manual, con el tag `1.1.0`.

Log completo: [reversión manual](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/reversion-manual.log)
