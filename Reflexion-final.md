# Reflexión final

### ¿Qué diferencia hay entre un hallazgo de SAST, uno de SCA y uno del escaneo de la imagen?

Los tres buscan vulnerabilidades, pero en capas distintas de lo que termina corriendo:

- **SAST** mira **el código que escribimos nosotros**, sin ejecutarlo. En este repositorio CodeQL encontró `java/spring-disabled-csrf-protection` (8.8) en `SeguridadConfig.java`: la decisión de desactivar CSRF es nuestra, y la corrección también (o la justificación, que es lo que se registró como H-01).
- **SCA** mira **las librerías de terceros** que declaramos en el `pom.xml` y sus versiones. En el ejercicio 1, `commons-text 1.9` trae CVE-2022-42889 aunque nuestro código no tenga ningún error; lo mismo pasó con Tomcat 11.0.24 y Jackson 3.1.5 que traía Spring Boot (H-03 y H-04). La corrección es subir la versión.
- **El escaneo de la imagen** mira **todo lo que quedó dentro del contenedor**: los paquetes del sistema operativo (Ubuntu 24.04 de la imagen base) y el `app.jar`. Puede encontrar un `openssl` o `glibc` vulnerable que no aparece en ningún archivo del repositorio, y por eso es el único que ve problemas introducidos por la imagen base (H-05).

En el proyecto del curso el mapeo es el mismo: SAST sobre el código de los casos de uso y los controladores (por ejemplo, una consulta armada con concatenación), SCA sobre las dependencias del gestor de paquetes (una versión vieja del driver de la base de datos o del framework web), y el escaneo de imagen sobre la imagen base elegida en el `Dockerfile`.

### ¿Por qué Gitleaks revisa todo el historial y no solo los archivos actuales?

Porque borrar un secreto del archivo no lo borra del repositorio: cualquiera que clone el repo puede hacer `git log -p` y leerlo. Lo comprobamos en el ejercicio 2: después del segundo commit, que quita la línea, el archivo quedó idéntico al de `main` y Gitleaks **siguió fallando**, porque el commit `095fb04` con la llave sigue existiendo. Además vimos un efecto que no esperábamos: como el checkout usa `fetch-depth: 0`, se descargan todas las ramas, y la llave de la rama del ejercicio 2 hizo fallar también el job de secretos de los otros Pull Requests abiertos al mismo tiempo. Un secreto en cualquier rama compromete todo el repositorio. Con un secreto real la respuesta correcta es **rotarlo** (invalidarlo y generar uno nuevo) y, si hace falta, reescribir el historial; borrar la línea no sirve.

### ¿Por qué el umbral de la imagen es menos estricto que el de las dependencias? ¿Lo endurecerían?

Las dependencias las controlamos directamente: si una tiene una HIGH con corrección, basta con cambiar una versión en el `pom.xml`. Los paquetes de la imagen base dependen del ritmo de publicación de la distribución y de los mantenedores de `eclipse-temurin`; exigir cero HIGH bloquearía el pipeline por problemas que no podemos corregir hoy. Por eso la imagen solo se detiene con CRITICAL con corrección y el resto queda en el reporte (H-05).

En el proyecto lo endureceríamos en dos pasos: primero usar una imagen base más pequeña (una `-alpine` o *distroless* del JRE) para reducir la superficie, y después subir el umbral a `HIGH,CRITICAL` con corrección, con Dependabot actualizando la imagen base cada semana.

### ¿Qué riesgo introduce el runner autohospedado y cómo lo mitigaron?

El runner ejecuta en nuestra máquina lo que diga el workflow, con acceso a Docker (que equivale a acceso de administrador sobre los contenedores). Si un Pull Request pudiera cambiar `runs-on` a `self-hosted`, cualquiera con un fork podría ejecutar comandos en ella (amenaza A7). Las mitigaciones:

- Los jobs del runner (`desplegar` y `revertir`) solo existen en `cd.yml`, que no se dispara con `pull_request`; todos los jobs de Pull Request corren en runners de GitHub.
- El environment `produccion` solo acepta despliegues desde `main` y tags `v*`.
- `main` está protegida con el ruleset `proteger-main`: Pull Request obligatorio y los cinco checks en verde.
- El runner corre con un usuario sin privilegios (`runner`) dentro de una distribución WSL dedicada, no como administrador.
- El runner abre una conexión **saliente** hacia GitHub: no hay puertos de entrada abiertos para el pipeline.
- El repositorio es público, así que se exige aprobación para los workflows de colaboradores externos.

### ¿Qué tendrían que cambiar para pasar de despliegue continuo a entrega continua?

Agregar **Required reviewers** al environment `produccion`. El job **Desplegar y verificar** quedaría esperando la aprobación de un integrante antes de empezar: cada cambio sigue quedando listo (imagen publicada, firmada y escaneada), pero una persona decide cuándo sale. No hay que tocar el código ni los workflows. Una variante es tener dos environments, `pruebas` con despliegue automático y `produccion` con aprobación.

### ¿Qué ataque evita la verificación de la firma que no evita el escaneo de la imagen?

El de alguien que consigue una credencial con permiso de escritura en el registro y sube **su propia imagen** con una etiqueta legítima (`sha-...` o `1.0.0`). Esa imagen puede estar construida desde nuestro mismo código con una puerta trasera discreta, y Trivy la aprobaría porque no tiene CVE conocidos: el escaneo responde "¿tiene vulnerabilidades conocidas?", no "¿quién la construyó?". La firma sin llaves responde la segunda pregunta: el certificado dice qué workflow, de qué repositorio y desde qué rama firmó el digest. `verificar-firma.sh` rechaza todo lo que no firmó `cd.yml` de `EthianWhor/DYAS-DevSecOps`, y como se despliega por digest, mover la etiqueta tampoco sirve.

### Aprendizajes

- Un control que no detiene el pipeline es un reporte, no un control. CodeQL publica hallazgos pero no falla; el umbral lo pone `umbral-sast.sh`.
- Ejecutar en local los mismos scripts que el pipeline ahorró muchas vueltas: lo que falló en GitHub ya había fallado igual en la máquina.
- Las excepciones son parte del control: quitar una línea de `excepciones-sast.txt` (ejercicio 4) o agregarla sin registro en `docs/seguridad.md` cambia el resultado tanto como cambiar el código.
- Las reglas de arquitectura solo protegen lo que alguien escribió como prueba: ArchUnit detecta `StringUtils` de Spring en el dominio, pero no detectaría un `java.net.http.HttpClient` si nadie escribe esa regla.
