# Taller de DevSecOps y Despliegue Continuo

**Curso:** Diseño y Arquitectura de Software · Ingeniería Informática · Universidad de La Sabana
**Taller original:** [CesarAVegaF312/DYAS-DevSecOps](https://github.com/CesarAVegaF312/DYAS-DevSecOps), del profesor César Augusto Vega Fernández

## Integrantes

| Nombre | Correo institucional | GitHub |
|---|---|---|
| Ethian Daniel White Ortiz | ethianwhor@unisabana.edu.co | [EthianWhor](https://github.com/EthianWhor) |

## Propósito del taller

Incorporar la seguridad y la verificación de la arquitectura dentro del pipeline, y desplegar automáticamente cada versión aprobada. Un cambio solo llega a producción si:

1. compila y pasa las pruebas unitarias y de integración, con cobertura del dominio ≥ 80 %;
2. respeta las reglas de la arquitectura hexagonal (ArchUnit);
3. no introduce vulnerabilidades conocidas en el código (CodeQL), en las dependencias (Trivy) ni en la imagen (Trivy), ni secretos en el historial (Gitleaks);
4. la imagen la construyó y la firmó el propio pipeline (cosign sin llaves);
5. una vez desplegada, pasa la prueba de humo y cumple el SLO (k6: p95 < 500 ms y errores < 1 %).

Si algo de lo anterior falla después de desplegar, el pipeline vuelve solo a la versión anterior.

El sistema es una API REST de reservas de salas de estudio de la biblioteca (Java 21, Spring Boot 4.1, PostgreSQL), con arquitectura hexagonal.

## Enlaces rápidos

| Qué | Dónde |
|---|---|
| Repositorio | https://github.com/EthianWhor/DYAS-DevSecOps |
| Ejecuciones del pipeline | [Actions](https://github.com/EthianWhor/DYAS-DevSecOps/actions) |
| Imagen publicada | [ghcr.io/ethianwhor/dyas-devsecops](https://github.com/EthianWhor/DYAS-DevSecOps/pkgs/container/dyas-devsecops) |
| Pull Requests de los ejercicios | [Cerrados](https://github.com/EthianWhor/DYAS-DevSecOps/pulls?q=is%3Apr+is%3Aclosed) |
| Sistema desplegado (red local) | `http://192.168.1.71:8090` |

## Contenido del Wiki

1. [[El pipeline]]: cada job de `ci.yml`, `cd.yml` y `dora.yml`, y cada umbral.
2. [[Arquitectura verificada]]: reglas de ArchUnit y SLO, con ejecuciones en verde y en rojo.
3. [[Controles de seguridad]]: los cuatro Pull Requests bloqueados (ejercicios 1 a 4).
4. [[Despliegue]]: runner autohospedado, environment `produccion` y ejecución de CD en verde.
5. [[Reversion]]: reversión automática (ejercicio 5) y manual.
6. [[Cadena de suministro y desempeno]]: verificación de la firma, SBOM y métricas DORA.
7. [[Reflexion final]].

## Nota sobre el fork

El repositorio es un fork del taller del profesor. Los commits del profesor se conservan tal como están en el repositorio original; los cambios propios del taller (integrantes, ejercicios y versión) son commits de EthianWhor que llegaron a `main` por Pull Request.
