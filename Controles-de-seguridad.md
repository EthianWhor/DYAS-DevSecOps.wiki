# Controles de seguridad

El pipeline tiene cuatro controles de análisis que funcionan como *quality gates*. Para demostrar que detienen el pipeline, cada uno se probó con un Pull Request que introduce el problema a propósito. **Ninguno se fusionó.**

| Control | Herramienta | Umbral | Pull Request | Job que falló | Resultado |
|---|---|---|---|---|---|
| SCA | Trivy `fs` | HIGH o CRITICAL con corrección | [#2](https://github.com/EthianWhor/DYAS-DevSecOps/pull/2) | SCA + Imagen | Bloqueado, cerrado sin fusionar |
| Secretos | Gitleaks | Un secreto en cualquier commit | [#3](https://github.com/EthianWhor/DYAS-DevSecOps/pull/3) | Secretos | Bloqueado, cerrado sin fusionar |
| Arquitectura | ArchUnit | Una regla violada | [#4](https://github.com/EthianWhor/DYAS-DevSecOps/pull/4) | Build, pruebas, cobertura y arquitectura | Bloqueado, corregido y cerrado sin fusionar (ver [[Arquitectura verificada]]) |
| SAST | CodeQL + `umbral-sast.sh` | Severidad ≥ 7.0 sin tratar | [#5](https://github.com/EthianWhor/DYAS-DevSecOps/pull/5) | SAST (CodeQL) | Bloqueado, cerrado sin fusionar |
| Imagen | Trivy `image` | CRITICAL con corrección | [#2](https://github.com/EthianWhor/DYAS-DevSecOps/pull/2) | Imagen Docker y escaneo | Bloqueado (misma librería, dentro del `app.jar`) |

Además están activos **Dependabot alerts** y **Dependabot security updates** (*Settings → Advanced Security*), y las actualizaciones de versión semanales de `.github/dependabot.yml` (Maven, Docker, Docker Compose y GitHub Actions).

Antes de los Pull Requests, los mismos scripts se ejecutaron en local sobre `main`, todos en verde: ver la sección *Controles en local* al final.

---

## Ejercicio 1: dependencia con una vulnerabilidad conocida (SCA)

**Cambio** ([PR #2](https://github.com/EthianWhor/DYAS-DevSecOps/pull/2)): agregar al `pom.xml`

```xml
<dependency>
  <groupId>org.apache.commons</groupId>
  <artifactId>commons-text</artifactId>
  <version>1.9</version>
</dependency>
```

**Resultado:** fallan dos jobs. [SCA (dependencias con Trivy)](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41560100415/job/125668419727):

```text
pom.xml (pom)
=============
Total: 1 (HIGH: 0, CRITICAL: 1)

│             Library             │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                      Title                      │
│ org.apache.commons:commons-text │ CVE-2022-42889 │ CRITICAL │ fixed  │ 1.9               │ 1.10.0        │ apache-commons-text: variable interpolation RCE │
##[error]Process completed with exit code 1.
```

y [Imagen Docker y escaneo (Trivy)](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41560100415/job/125669013494), porque la librería quedó empaquetada dentro de la imagen:

```text
Total: 1 (CRITICAL: 1)
│ org.apache.commons:commons-text (app.jar) │ CVE-2022-42889 │ CRITICAL │ fixed  │ 1.9               │ 1.10.0        │ apache-commons-text: variable interpolation RCE │
```

**Explicación:** CVE-2022-42889 (*Text4Shell*) permite ejecución remota de código mediante la interpolación de variables de `StringSubstitutor`. Nuestro código ni siquiera usa la clase: basta con que la librería esté en el classpath. El hallazgo tiene corrección (1.10.0), así que el umbral lo cuenta. La corrección sería subir la versión; el PR se cerró sin fusionar.

Logs completos: [SCA](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/ej1-sca.log) · [Imagen](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/ej1-imagen.log)

---

## Ejercicio 2: una llave en un archivo de configuración (secretos)

**Cambio** ([PR #3](https://github.com/EthianWhor/DYAS-DevSecOps/pull/3)): una llave **inventada**, generada en la máquina con `openssl rand -hex 16`, al final de `application.properties`:

```sh
echo "notificaciones.api-key=$(openssl rand -hex 16)" >> src/main/resources/application.properties
git commit -am "Configura el proveedor de notificaciones"
```

**Resultado:** falla [Secretos (Gitleaks)](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41560103524/job/125668430561):

```text
Finding:     notificaciones.api-key=REDACTED
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     3.702820
File:        src/main/resources/application.properties
Line:        35
Commit:      095fb04cabd7fed6b4f455796b37f1d8ba77d37a
INF 10 commits scanned.
WRN leaks found: 1
##[error]Process completed with exit code 1.
```

**Segundo paso del ejercicio:** se subió otro commit que borra la línea. El archivo quedó idéntico al de `main`, pero [el job vuelve a fallar](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41560241871/job/125668862228) con el mismo commit `095fb04`:

```text
RuleID:      generic-api-key
Commit:      095fb04cabd7fed6b4f455796b37f1d8ba77d37a
INF 11 commits scanned.
WRN leaks found: 1
```

**Explicación:** Gitleaks revisa todo el historial (`gitleaks git` con `fetch-depth: 0`). Borrar la línea no borra el commit: con un secreto real habría que **rotarlo** y, si es necesario, reescribir el historial.

**Lo que no esperábamos:** mientras la rama del ejercicio 2 existía en el repositorio, el job de secretos **también falló en los otros Pull Requests abiertos** (#1, #2, #4 y #5), señalando el mismo commit `095fb04` ([ejemplo en el PR #2](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41560100415/job/125668419741)). La razón es que `actions/checkout` con `fetch-depth: 0` descarga todas las ramas, y Gitleaks revisa todos los commits alcanzables. Un secreto en cualquier rama compromete al repositorio entero. Se cerró el PR #3, se borró la rama y se volvió a ejecutar el job de secretos en los demás Pull Requests, que pasó a verde.

Logs completos: [con la llave](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/ej2-secretos-con-llave.log) · [después de borrar la línea](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/ej2-secretos-tras-borrar-la-linea.log) · [efecto en el PR #2](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/ej2-efecto-en-pr1-secretos.log)

---

## Ejercicio 3: una regla de arquitectura rota

Ver [[Arquitectura verificada]].

---

## Ejercicio 4: un hallazgo de SAST sin tratar

**Cambio** ([PR #5](https://github.com/EthianWhor/DYAS-DevSecOps/pull/5)): borrar de `.github/codeql/excepciones-sast.txt` la línea del hallazgo H-01.

**Resultado:** falla [SAST (CodeQL)](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41560109811/job/125668450738):

```text
==> Hallazgos de SAST con severidad >= 7.0
  [PENDIENTE] 8.8 java/spring-disabled-csrf-protection src/main/java/edu/unisabana/dyas/reservas/configuracion/SeguridadConfig.java:47 CSRF vulnerability due to protection being disabled.
==> 1 hallazgo(s) altos o críticos, 1 sin tratar
QUALITY GATE DE SAST FALLIDO: corrija los hallazgos o regístrelos en docs/seguridad.md
```

**Explicación:** CodeQL encuentra que la protección CSRF está desactivada (severidad 8.8). En `main` el hallazgo está tratado como **riesgo aceptado** (H-01 en `docs/seguridad.md`): la API es *stateless*, no usa cookies de sesión y solo acepta `application/json`, así que un formulario de otro sitio no puede hacer la petición. Al quitar la excepción el hallazgo vuelve a contar y el pipeline se detiene. Una excepción solo es válida si está registrada con su justificación; quitarla sin corregir el código deja el pipeline en rojo, y agregarla sin registro sería desactivar el control.

Log completo: [SAST](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/ej4-sast.log)

---

## Controles en local (sobre `main`)

Los jobs llaman a los mismos scripts, así que el resultado en la máquina coincide con el del pipeline.

**SCA** (`scripts/sca.sh`):

```text
│ Target  │ Type │ Vulnerabilities │
├─────────┼──────┼─────────────────┤
│ pom.xml │ pom  │        0        │
└─────────┴──────┴─────────────────┘
```

Con las versiones que trae Spring Boot 4.1.1 este control falla (Tomcat 11.0.24 y Jackson 3.1.5); el `pom.xml` fija `tomcat.version` y `jackson-bom.version` por los hallazgos H-03 y H-04 de `docs/seguridad.md`.

**Imagen** (`scripts/escaneo-imagen.sh reservas:local`):

```text
│            Target             │  Type  │ Vulnerabilities │
│ reservas:local (ubuntu 24.04) │ ubuntu │        0        │
│ app/app.jar                   │  jar   │        0        │
```

**Secretos** (`scripts/secretos.sh`):

```text
INF 15 commits scanned.
INF no leaks found
```

La primera ejecución local **falló** con el mismo commit `095fb04` del ejercicio 2: la rama seguía existiendo en la copia local. Se borró la rama local y su referencia remota, y el escaneo volvió a verde. Es la misma lección del ejercicio, ahora en la máquina de un integrante.

**SAST:** CodeQL solo corre en GitHub. En `main` el [job](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41567374852/job/125692032265) encuentra un hallazgo, H-01, que está tratado como riesgo aceptado ([log](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/main-sast.log)):

```text
==> Hallazgos de SAST con severidad >= 7.0
  [tratado] 8.8 java/spring-disabled-csrf-protection src/main/java/edu/unisabana/dyas/reservas/configuracion/SeguridadConfig.java:47 ...
==> 1 hallazgo(s) altos o críticos, 0 sin tratar
```

Logs completos: [SCA](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/05-sca.log) · [imagen](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/05-escaneo-imagen.log) · [secretos](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/05-secretos.log)

## Otras protecciones configuradas

- **Dependabot alerts** y **Dependabot security updates** activos.
- Repositorio público con **aprobación obligatoria para workflows de colaboradores externos** (*Settings → Actions → General*), para que un Pull Request desde un fork ajeno no ejecute nada sin revisión.
- **CodeQL** con la configuración avanzada (el workflow), no la configuración por defecto, para no duplicar el análisis.
