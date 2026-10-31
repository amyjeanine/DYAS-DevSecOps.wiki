# El pipeline

Hay tres workflows en `.github/workflows/`: `ci.yml` (integración continua), `cd.yml` (despliegue continuo) y `dora.yml` (métricas). Esta página explica qué hace cada pieza y, sobre todo, **por qué existe cada umbral**.

## Idea general

```text
Pull Request ──► CI (5 jobs, deben pasar todos) ──► merge a main
                                                       │
                                                       ▼
        CD:  CI ─► Publicar imagen en GHCR ─► Desplegar y verificar ─► (si falla) Reversión automática
                    (firma + SBOM)              (runner "dyas", environment produccion)
```

La regla de oro: **nada llega a `main` sin pasar por un Pull Request con los cinco checks en verde**, y **nada llega a producción sin pasar por la prueba de humo y el SLO**.

## `ci.yml`: los cinco jobs

Corre en cada *push* y en cada Pull Request. Cada job es un *quality gate*: si encuentra algo por encima del umbral, el job falla y el PR no se puede fusionar.

| Job | Qué hace con mis palabras | Umbral (cuándo falla) | Por qué ese umbral |
|---|---|---|---|
| **Build, pruebas, cobertura y arquitectura** | Compila, corre las pruebas unitarias y de integración, mide la cobertura con JaCoCo y ejecuta las reglas de ArchUnit | Cobertura de líneas del **dominio < 80 %**, cualquier prueba en rojo o **cualquiera de las 4 reglas de ArchUnit rota** | El dominio es lo que más vale proteger: si ahí hay poca cobertura, los cambios no se pueden hacer con confianza. Medir solo el dominio evita inflar el número con código de configuración |
| **SAST (CodeQL)** | Analiza el código fuente buscando patrones inseguros (inyecciones, CSRF desactivado, etc.) | Hallazgo con `security-severity` **≥ 7.0** que no esté registrado en `docs/seguridad.md` y en `.github/codeql/excepciones-sast.txt` | 7.0 es donde empieza la categoría "alta". Una excepción solo vale si está justificada por escrito: no se puede silenciar sin dejar rastro |
| **SCA (dependencias con Trivy)** | Revisa las librerías del `pom.xml` contra bases de CVEs conocidos | **HIGH o CRITICAL con corrección disponible** (`--ignore-unfixed`) | Si ya existe una versión corregida, no actualizar es una decisión, no un accidente. Sin corrección no hay nada que yo pueda hacer, así que no bloquea |
| **Secretos (Gitleaks)** | Busca llaves, tokens y contraseñas en **todo el historial** de git | **Cualquier** secreto en cualquier commit | Un secreto filtrado ya está comprometido aunque se borre la línea: se tiene que rotar. Por eso el umbral es cero |
| **Imagen Docker y escaneo (Trivy)** | Construye la imagen, la escanea y genera su SBOM (CycloneDX) | **CRITICAL con corrección** (`--ignore-unfixed`) | Ver la [Reflexión final](Reflexion-final): la imagen base de Ubuntu siempre trae vulnerabilidades menores sin parche; bloquear por todas ellas pararía el pipeline sin que yo pueda hacer nada |

Cada job publica su reporte como **artefacto** (`reportes-pruebas`, `reporte-sast`, `reporte-sca`, `reporte-secretos`, `reporte-imagen`, `sbom-imagen`), para poder revisarlo después sin repetir la ejecución.

![Los cinco checks en verde de un Pull Request](images/11a-pr-checks-verdes.png)

## `main` protegida (ruleset `proteger-main`)

En *Settings → Rules → Rulesets* creé `proteger-main` con: Pull Request obligatorio, bloqueo de *force push* y de borrado de la rama, y **los cinco checks como obligatorios**. Así, aunque yo quiera, no puedo subir directo a `main`.

![Ruleset proteger-main activo](images/08b-ruleset.png)
![Reglas del ruleset: PR, status checks, sin force push](images/08b2-ruleset-reglas.png)
![Los cinco checks requeridos](images/08b3-checks-requeridos.png)

> **Sobre la aprobación humana.** El taller sugiere exigir una aprobación de otro integrante. Como mi taller es individual, no existe "otro integrante" y GitHub no permite aprobar el propio PR; por eso dejé el requisito de aprobaciones en 0 y mantuve todo lo demás (PR + 5 checks). En un equipo lo subiría a 1. Lo comento en la [Reflexión final](Reflexion-final).

## `cd.yml`: de `main` a producción

Se dispara con *push* a `main`, con tags `vX.Y.Z` y con *Run workflow* (reversión manual). Sus jobs encadenados:

| Job | Qué hace | Dónde corre |
|---|---|---|
| **CI** (reutilizado) | Vuelve a ejecutar los cinco jobs sobre lo que quedó en `main` | Runners de GitHub |
| **Publicar la imagen en GHCR** | Construye la imagen, la escanea otra vez (*quality gate de la imagen*), la sube a GHCR con las etiquetas `X.Y.Z` y `sha-<commit>`, la **firma con cosign** (sin llaves, por OIDC) y le adjunta su SBOM | Runners de GitHub |
| **Desplegar y verificar** | Verifica la firma, despliega **por digest** con Docker Compose, corre la prueba de humo y la prueba de carga del SLO (k6) | **Mi runner autohospedado** (etiqueta `dyas`, environment `produccion`) |
| **Reversión automática** (paso del job anterior) | Si algo del despliegue falla, vuelve a desplegar la versión anterior y vuelve a correr la prueba de humo | Mi runner |
| **Reversión manual** | Se activa con *Run workflow* y un tag de imagen; verifica la firma, despliega y hace la prueba de humo | Mi runner |

Umbrales del despliegue:

- **Salud:** la aplicación debe quedar `healthy` en **≤ 180 s**.
- **Prueba de humo:** health arriba, versión correcta, 401 sin credenciales, y un ciclo crear → consultar → cancelar una reserva.
- **SLO:** con k6, 20 iteraciones/s durante 30 s, **p95 < 500 ms** y **errores < 1 %**. Si no se cumple, el job falla y se activa la reversión automática.

![Ejecución completa de CD en verde](images/11b-cd-verde-completo.png)

## `dora.yml`

Calcula las cuatro métricas DORA con la API de GitHub. Está explicado, con mis números, en [Cadena de suministro y desempeño](Cadena-de-suministro-y-desempeno).
