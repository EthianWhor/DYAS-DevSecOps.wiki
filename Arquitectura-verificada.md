# Arquitectura verificada

Dos tipos de funciones de aptitud cuidan los atributos de calidad del servicio: las **reglas de dependencias** de la arquitectura hexagonal (ArchUnit, en cada cambio) y el **SLO de rendimiento** (k6, después de cada despliegue). Las dos detienen el pipeline.

## Reglas de ArchUnit

Las reglas salen del ADR-001 (arquitectura hexagonal) y están en `src/test/java/edu/unisabana/dyas/reservas/ArquitecturaTest.java`. El job **Build, pruebas, cobertura y arquitectura** las ejecuta como un paso propio (*Reglas de arquitectura*) antes del resto de las pruebas.

| Regla | Qué verifica | Por qué importa |
|---|---|---|
| `dominioNoDependeDeCapasExternas` | Ninguna clase de `dominio` usa `aplicacion`, `adaptadores` ni `configuracion`. | Las reglas de negocio no dependen de cómo se exponen ni de cómo se guardan. |
| `dominioNoDependeDeFrameworks` | El dominio no usa Spring, JPA, Hibernate, Bean Validation ni Jackson. | El dominio se prueba y se reutiliza sin levantar ningún framework (modificabilidad). |
| `aplicacionSoloDependeDelDominioYDeSusPuertos` | `aplicacion` solo usa el dominio, sus puertos y `java.*`. | Los casos de uso hablan con el exterior únicamente por los puertos. |
| `adaptadoresAisladosEntreSi` | Los adaptadores dependen hacia adentro y no se conocen entre sí (`onionArchitecture`). | Cambiar PostgreSQL por otra base no toca el controlador REST, y viceversa. |

### Ejecución en verde

En local, sobre `main` (`mvn -B test -Dtest=ArquitecturaTest -Dsurefire.failIfNoSpecifiedTests=false`):

```text
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 4.499 s -- in edu.unisabana.dyas.reservas.ArquitecturaTest
[INFO] BUILD SUCCESS
```

Y `mvn -B verify` completo: 60 pruebas unitarias, 4 de integración con PostgreSQL en Testcontainers y la cobertura del dominio por encima del 80 %:

```text
[INFO] Tests run: 60, Failures: 0, Errors: 0, Skipped: 0
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

### Ejecución en rojo (ejercicio 3)

**Cambio** ([PR #4](https://github.com/EthianWhor/DYAS-DevSecOps/pull/4)): en `Reserva.java`, reemplazar la validación de `registradaPor` por una utilidad de Spring.

```java
import org.springframework.util.StringUtils;
...
if (!StringUtils.hasText(registradaPor)) {
```

El código compila y todas las pruebas de negocio pasan, pero [falla el job de build](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41560105650/job/125668437611) en el paso de arquitectura:

```text
[ERROR] Tests run: 4, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 2.295 s <<< FAILURE! -- in edu.unisabana.dyas.reservas.ArquitecturaTest
Architecture Violation [Priority: MEDIUM] - Rule 'no classes that reside in a package '..dominio..' should depend on classes
that reside in any package ['org.springframework..', 'jakarta.persistence..', 'org.hibernate..', 'jakarta.validation..',
'tools.jackson..', 'com.fasterxml.jackson..'], because las reglas de negocio deben poder probarse y reutilizarse sin Spring ni JPA' was violated (1 times):
Method <edu.unisabana.dyas.reservas.dominio.Reserva.nueva(...)> calls method <org.springframework.util.StringUtils.hasText(java.lang.String)> in (Reserva.java:62)
[INFO] BUILD FAILURE
```

Como el job falla, el job **Imagen** (que depende de él) ni siquiera corre.

### Recuperación

Se subió un segundo commit al mismo PR que vuelve a validar con Java estándar (`registradaPor == null || registradaPor.isBlank()`). [La nueva ejecución quedó en verde](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41560603284/job/125670017645):

```text
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.452 s -- in edu.unisabana.dyas.reservas.ArquitecturaTest
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

El PR se cerró sin fusionar: su objetivo era mostrar la violación y la corrección.

**Lo que la regla no ve:** si en lugar de `StringUtils` el dominio hubiera usado `java.net.http.HttpClient`, ninguna regla fallaría, porque nadie escribió una regla que prohíba `java.net..` en el dominio. Las reglas protegen exactamente lo que está escrito como prueba.

Logs completos: [rojo](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/ej3-build-archunit.log) · [recuperado](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/ej3-build-recuperado.log)

## SLO con k6

El SLO del servicio: **el 95 % de las peticiones responde en menos de 500 ms y menos del 1 % falla**. Está escrito como `thresholds` en `perf/slo.js`:

```js
thresholds: {
  http_req_duration: ['p(95)<500'],
  http_req_failed: ['rate<0.01'],
  checks: ['rate>0.99'],
},
```

La prueba genera 20 iteraciones por segundo durante 30 segundos (4 de cada 5 consultan reservas y 1 de cada 5 crea y cancela una). Si un umbral no se cumple, k6 termina con el código `99` y el paso falla.

### Ejecución en verde (local)

`scripts/slo.sh` contra el sistema levantado con Docker Compose:

```text
  █ THRESHOLDS
    checks
    ✓ 'rate>0.99' rate=100.00%
    http_req_duration
    ✓ 'p(95)<500' p(95)=20.13ms
    http_req_failed
    ✓ 'rate<0.01' rate=0.00%

    http_reqs......................: 804    26.800816/s
    iterations.....................: 600    20.000609/s
```

### Ejecución en rojo (ejercicio 5, local)

Con `Thread.sleep(600)` en el método `listar` del controlador, la imagen `reservas:lento` desplegada con `scripts/deploy.sh`:

```text
    http_req_duration
    ✗ 'p(95)<500' p(95)=668.18ms
level=error msg="thresholds on metrics 'http_req_duration' have been crossed"
código de salida: 99
```

Después de `scripts/rollback.sh reservas:v2`, el p95 volvió a **20.04 ms**.

La ejecución del SLO **contra el entorno desplegado** por el pipeline, con el artefacto `reporte-slo`, está en [[Despliegue]], y la del ejercicio 5 en GitHub con su reversión automática, en [[Reversion]].

Logs completos: [SLO verde](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/04-slo.log) · [SLO rojo](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/ej5-slo-lento.log) · [SLO recuperado](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/ej5-slo-recuperado.log)

## Trazabilidad

| Atributo de calidad | Decisión arquitectónica | Prueba que lo evidencia | Etapa del pipeline | Umbral |
|---|---|---|---|---|
| Rendimiento | Consulta por día con índice; servicio sin estado | `perf/slo.js` | `desplegar` → Prueba de carga del SLO | p95 ≥ 500 ms o errores ≥ 1 % |
| Modificabilidad | Hexagonal: puerto `RepositorioReservas` | `ArquitecturaTest` | `build-pruebas` → Reglas de arquitectura | Una clase del dominio depende de Spring, JPA o un adaptador |
| Integridad | Regla `seCruzaCon` en el dominio | `ReservaTest`, `ServicioReservasTest`, `ReservasApiIT` | `build-pruebas` → Pruebas | Falla una prueba o la cobertura del dominio < 80 % |
| Seguridad | HTTP Basic + roles GESTOR y CONSULTA | `ReservaControllerTest`, `smoke-test.sh` | `build-pruebas` y `desplegar` → Prueba de humo | Sin credenciales no responde 401 o CONSULTA puede crear |
