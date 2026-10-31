# Despliegue

Aquí está todo lo que hace falta para que el despliegue ocurra *solo*: el runner, el environment `produccion`, una ejecución de CD en verde, la imagen en GHCR y un tag de versión.

## 1. Primer despliegue (CD #1)

Con el primer push a `main`, `cd.yml` corrió completo: CI → Publicar la imagen en GHCR → Desplegar y verificar (6 min 43 s). El job *Reversión manual* aparece "omitido" porque solo se activa con *Run workflow*.

![Primera ejecución de CD en verde](images/07a-primer-cd.png)

## 2. El runner autohospedado

El job *Desplegar y verificar* necesita llegar a Docker en mi máquina, así que registré un **runner autohospedado** con la etiqueta `dyas` (en Ubuntu/WSL, instalado como servicio de `systemd` para que sobreviva al cierre de la terminal). En *Settings → Actions → Runners* aparece en estado **Idle**:

![Runner registrado y en espera](images/09a-runner-idle.png)

### El riesgo del runner y cómo lo mitigué

Un runner propio ejecuta código en **mi** computador. Si un desconocido pudiera lanzar un workflow en él, tendría acceso a mi máquina. Medidas:

- Los **Pull Requests corren en runners de GitHub**; el runner `dyas` solo atiende jobs de `main`, tags y la reversión manual, y solo dentro del environment `produccion`.
- `cd.yml` **no se dispara con `pull_request`**.
- En *Settings → Actions → General* activé **"Require approval for all external contributors"**: los workflows de colaboradores externos (forks) no corren sin que yo los apruebe.
- Los jobs del runner están protegidos por la variable `DESPLIEGUE=activo`: sin ella no hacen nada.

![Aprobación obligatoria para workflows de forks](images/09b-aprobacion-forks.png)

## 3. El environment `produccion`

Creé el environment `produccion` con sus **secretos** (`POSTGRES_PASSWORD`, `GESTOR_CLAVE`, `CONSULTA_CLAVE`) y **variables** (`POSTGRES_DB`, `POSTGRES_USER`, `GESTOR_USUARIO`, `CONSULTA_USUARIO`, `APP_URL`). Los valores de los secretos no se pueden volver a leer en GitHub, y por eso aquí solo se ven sus nombres:

![Environment produccion](images/10a-environment.png)
![Secretos del environment (solo nombres)](images/10c-secrets.png)
![Variables del environment](images/10d-variables.png)

Además restringí **qué ramas y tags pueden desplegar**: la rama `main` y los tags `v*` (el segundo, creado como regla de tipo *tag*). La cabecera dice "1 branch and 1 tag allowed" una vez que existe un tag que coincide.

![Ramas y tags autorizados a desplegar](images/10b-ramas-tags.png)

## 4. Una ejecución de CD en verde, paso a paso

El Pull Request #4 (agregar mi información a `integrantes`) pasó los cinco checks, se fusionó, y `cd.yml` desplegó la versión `1.0.0+sha.973b46c`.

![CD completo en verde (6 min 53 s, 7 artefactos, enlace de la app)](images/11b-cd-verde-completo.png)

El job **Desplegar y verificar**, con todos sus pasos en verde: descargar código, iniciar sesión en GHCR, **verificar la firma de la imagen**, **desplegar con Docker Compose**, **prueba de humo**, **prueba de carga del SLO (k6)** y publicar el reporte (la *reversión automática* queda en gris porque no hizo falta).

![Pasos del job Desplegar y verificar](images/11c-desplegar-pasos.png)

El resumen de la ejecución muestra la cobertura del dominio, las etiquetas de la imagen y su **digest** firmado:

![Resumen con imagen, digest y SBOM adjunto](images/11d-summary-url.png)

Verificación desde la terminal: la API responde con la versión desplegada, y el digest coincide con el publicado:

![curl a /actuator/info y firma válida](images/11f-info-version.png)

## 5. La imagen en GHCR

La imagen se publica en `ghcr.io/amyjeanine/dyas-devsecops` con las etiquetas de versión y `sha-<commit>`:

![Paquete publicado en GHCR](images/07c-packages.png)

Resumen de la primera publicación (imagen `1.0.0` / `sha-60bf8bf`, digest y SBOM adjunto):

![Resumen de la firma y del SBOM](images/07b-resumen-firma.png)

## 6. Un tag de versión publicado y desplegado (v1.1.0)

Siguiendo el paso 11 del README: cambié la versión del `pom.xml` a `1.1.0` en una rama `release/1.1.0`, abrí el PR #5 (checks en verde), lo fusioné y creé el tag:

```sh
git checkout main && git pull
git tag v1.1.0
git push origin v1.1.0
```

![PR #5 de la versión 1.1.0 con sus checks en verde](images/11l-release-pr.png)

El tag disparó `cd.yml`: se publicó la imagen con las etiquetas `1.1.0` y `sha-71daa11` y se desplegó (CD en verde, 7 min 4 s).

![CD disparado por el tag v1.1.0](images/11h-tag-despliegue.png)
![Imagen con etiquetas 1.1.0 y sha-71daa11 en GHCR](images/11i-packages-tags.png)

Comprobación final: el contenedor corre esa imagen y `/actuator/info` responde `1.1.0+sha.71daa11`:

![docker ps con la imagen desplegada](images/11j-docker-ps.png)
![Versión 1.1.0 en /actuator/info](images/11k-info-1-1-0.png)

## 7. Historial de Actions

El historial completo, visible en el repositorio, incluye ejecuciones verdes, la fallida del ejercicio 5 y las reversiones:

![Historial de ejecuciones de CD](images/07d-historial-actions.png)
