# Cadena de suministro y desempeño

*Sección opcional del taller: no suma puntos en la rúbrica, pero deja la evidencia de la firma de imágenes, el SBOM y las métricas DORA.*

## Firma de la imagen (paso 11.5)

El job **Publicar la imagen en GHCR** firma el **digest** de la imagen con cosign, sin llaves: Sigstore emite un certificado de corta duración a partir del token OIDC del workflow, y ese certificado dice qué workflow, de qué repositorio y desde qué rama firmó. Antes de cada despliegue, `scripts/verificar-firma.sh` exige que la firma la haya hecho `cd.yml` de **este** repositorio desde `main` o un tag `vX.Y.Z`.

Verificación desde la máquina del equipo, con la identidad correcta:

```text
$ GITHUB_REPOSITORY=EthianWhor/DYAS-DevSecOps scripts/verificar-firma.sh ghcr.io/ethianwhor/dyas-devsecops:sha-fe7565d
==> Verificando la firma de ghcr.io/ethianwhor/dyas-devsecops@sha256:f012522ef4b9154fb50bd3076fb452b093e1051ef9ddc5618ad3546cbcbd4316
    identidad esperada: ^https://github\.com/EthianWhor/DYAS-DevSecOps/\.github/workflows/cd\.yml@refs/(heads/main|tags/v[0-9]+\.[0-9]+\.[0-9]+)$
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The code-signing certificate was verified using trusted certificate authority certificates
==> Firma válida: ghcr.io/ethianwhor/dyas-devsecops@sha256:f012522ef4b9154fb50bd3076fb452b093e1051ef9ddc5618ad3546cbcbd4316
código de salida: 0
```

La **misma imagen**, exigiendo que la haya firmado el workflow de otro repositorio (el del profesor):

```text
$ GITHUB_REPOSITORY=CesarAVegaF312/DYAS-DevSecOps scripts/verificar-firma.sh ghcr.io/ethianwhor/dyas-devsecops:sha-fe7565d
    identidad esperada: ^https://github\.com/CesarAVegaF312/DYAS-DevSecOps/\.github/workflows/cd\.yml@refs/(heads/main|tags/v[0-9]+\.[0-9]+\.[0-9]+)$
Error: no matching attestations: failed to verify certificate identity: no matching CertificateIdentity found,
last error: expected SAN value to match regex "^https://github\.com/CesarAVegaF312/DYAS-DevSecOps/...", got "https://github.com/EthianWhor/DYAS-DevSecOps/..."
FIRMA NO VÁLIDA: ghcr.io/ethianwhor/dyas-devsecops:sha-fe7565d no fue firmada por el workflow cd.yml de CesarAVegaF312/DYAS-DevSecOps. No se despliega.
código de salida: 1
```

La imagen no cambió: lo que cambia es **quién se exige que la haya construido**. Eso es lo que el escaneo de Trivy no puede responder.

## SBOM

Cada imagen tiene su SBOM en formato CycloneDX: se publica como artefacto (`sbom-imagen`) y se adjunta a la imagen como atestación firmada.

```text
==> SBOM en reportes/sbom-imagen.cdx.json: 223 componentes (85 librerías Java, 136 paquetes del sistema operativo)
```

Qué versión de Tomcat quedó dentro de la imagen, sin reconstruirla:

```text
$ grep -o '"purl": *"pkg:maven/org.apache.tomcat.embed/tomcat-embed-core@[^"]*' reportes/sbom-imagen.cdx.json
"purl": "pkg:maven/org.apache.tomcat.embed/tomcat-embed-core@11.0.26
```

Es la versión que fija el `pom.xml` por el hallazgo H-03, no la 11.0.24 que trae Spring Boot. Si mañana se publica un CVE de Tomcat 11.0.26, el SBOM de cada imagen publicada dice cuáles están afectadas.

La atestación del SBOM también está firmada por el pipeline:

```text
$ cosign verify-attestation --type cyclonedx \
    --certificate-identity-regexp "^https://github\.com/EthianWhor/DYAS-DevSecOps/" \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com \
    ghcr.io/ethianwhor/dyas-devsecops:sha-fe7565d > /dev/null && echo "SBOM firmado por el pipeline"
Verification for ghcr.io/ethianwhor/dyas-devsecops:sha-fe7565d --
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The code-signing certificate was verified using trusted certificate authority certificates
SBOM firmado por el pipeline
```

Logs completos: [verificación de firma y SBOM](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/11-verificar-firma.log) · [SBOM local](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/05-sbom.log)

### Ejercicio 6 (imagen que no construyó el pipeline)

No se ejecutó: requiere un token personal con permiso `write:packages` para subir a mano una imagen al registro, y la credencial disponible en la máquina no lo tiene. Lo que ese ejercicio demuestra queda cubierto por la verificación de arriba con otra identidad: una imagen sin la firma de `cd.yml` de este repositorio no pasa `verificar-firma.sh`, y tanto `desplegar` como `revertir` la ejecutan antes de tocar el sistema. Además, en el ejercicio 5 se vio que el control **falla cerrado**: cuando cosign no pudo contactar a Sigstore por un fallo de DNS, la imagen no se desplegó.

## Métricas DORA

[Ejecución de `dora.yml`](https://github.com/EthianWhor/DYAS-DevSecOps/actions/runs/41572910071) a mano (*Run workflow*). Al ser un fork, GitHub deja desactivados los workflows con `schedule`; hubo que habilitarlo en *Actions → Métricas DORA → Enable workflow*.

```text
## Métricas DORA de EthianWhor/DYAS-DevSecOps

Despliegues revisados: 5 (exitosos: 4, fallidos: 1). Job contado: "Desplegar y verificar".

| Métrica | Valor |
|---|---|
| Frecuencia de despliegue | 4 despliegues exitosos por semana |
| Tiempo de espera de los cambios (mediana) | 6 min |
| Tasa de fallos de los cambios | 20 % |
| Tiempo de restauración (mediana) | 11 min |
```

### Interpretación

- **Frecuencia de despliegue (4 por semana):** los cuatro despliegues exitosos ocurrieron el mismo día, al hacer el taller: integrantes (#1), la reversión del ejercicio 5 (#7), la fusión de la versión 1.1.0 (#8) y el tag `v1.1.0`. Con un solo día de historial, "por semana" sobreestima el ritmo real; la métrica se vuelve significativa después de varias semanas de trabajo.
- **Tiempo de espera de los cambios (6 min, mediana):** del commit al despliegue en verde. Casi todo es el pipeline: CI (unos 4 a 5 minutos, dominados por CodeQL y las pruebas de integración con Testcontainers), publicar y desplegar. No hay espera humana porque es despliegue continuo; con *Required reviewers* en el environment este tiempo incluiría la espera de la aprobación.
- **Tasa de fallos de los cambios (20 %):** 1 de 5 despliegues falló, el del ejercicio 5, que se hizo fallar a propósito. Es el resultado esperado: el error lo detectó el pipeline (SLO) y no un usuario.
- **Tiempo de restauración (11 min, mediana):** desde el despliegue fallido hasta el siguiente despliegue exitoso (el del PR #7 con `git revert`). En la práctica el servicio no estuvo caído: la reversión automática dejó funcionando la versión anterior en segundos. La métrica mide cuándo `main` vuelve a estar sana, no cuánto tiempo estuvo afectado el usuario.

Respondiendo a las preguntas del taller: si se sube el umbral de cobertura y el pipeline tarda más, empeora el **tiempo de espera de los cambios**. Si la prueba de carga detecta en el pipeline un problema que antes llegaba a producción, mejora la **tasa de fallos** vista por el usuario y el **tiempo de restauración**, porque la reversión es automática.

Log completo: [dora](https://raw.githubusercontent.com/wiki/EthianWhor/DYAS-DevSecOps/evidencias/dora.log)
