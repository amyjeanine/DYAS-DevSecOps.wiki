# Cadena de suministro y desempeño (opcional)

Esta página recoge lo que va más allá de los umbrales obligatorios: cómo sé que la imagen que corre en mi máquina **es la que construyó mi pipeline**, y qué dicen las métricas DORA de cómo me fue. No suma puntos en la rúbrica, pero sirve de evidencia para el proyecto del curso.

## Firma de la imagen (paso 11)

El job *Publicar la imagen en GHCR* **firma el digest de la imagen con cosign** en modo *keyless* (Sigstore, identidad OIDC del workflow `cd.yml`) y le adjunta su **SBOM** (CycloneDX) como atestación. Después, `desplegar` y `revertir` ejecutan `scripts/verificar-firma.sh` antes de tocar nada:

- si la imagen **no está firmada**, o la firmó **otro workflow**, o alguien **movió la etiqueta** a otra imagen, el despliegue se detiene con `FIRMA NO VÁLIDA`;
- si todo está bien, se despliega **por digest** (`imagen:sha-…@sha256:…`), no por etiqueta.

La verificación manual desde mi terminal termina en `==> Firma válida` y muestra la referencia por digest:

![Firma válida y versión desplegada](images/11g-firma-valida.png)

El resumen de la publicación muestra el digest y el SBOM adjunto:

![Resumen con digest firmado](images/11d-summary-url.png)

> La firma *keyless* queda registrada en Rekor, un registro de transparencia **público**. Por eso en un repositorio privado la imagen no se firma (hallazgo **H-08** de `docs/seguridad.md`): el nombre del repositorio quedaría expuesto. Mi repositorio es público, así que la firma sí aplica.

### SBOM

El SBOM lista los 223 componentes de la imagen (85 librerías Java y 136 paquetes del sistema operativo). Sirve para responder "¿estoy afectado?" cuando aparece un CVE nuevo, sin tener que reconstruir nada. Queda como artefacto `sbom-imagen` y como atestación adjunta a la imagen:

![SBOM generado](images/05d-sbom.png)

## Ejercicio 6: una imagen que no construyó el pipeline

Simulé que alguien con acceso al registro sube una imagen propia con una etiqueta que parece legítima. Desde mi máquina construí una imagen cualquiera (versión `9.9.9`) y la subí a GHCR como `sha-manual`, con mi sesión de `gh` (permiso `write:packages`):

```sh
docker build --build-arg VERSION=9.9.9 -t ghcr.io/amyjeanine/dyas-devsecops:sha-manual .
docker push ghcr.io/amyjeanine/dyas-devsecops:sha-manual
```

![Push de la imagen sha-manual a GHCR](images/E6a-push-manual.png)

Luego pedí la reversión manual a esa etiqueta (*Actions → CD → Run workflow*, tag `sha-manual`):

![Run workflow con el tag sha-manual](images/E6b-run-workflow-sha-manual.png)

El resultado (CD #9): falló el job *Reversión manual* a los 24 s, y los jobs de CI, publicar y desplegar ni siquiera se ejecutaron:

![CD #9 en rojo](images/E6d-run-rojo.png)

En el log se ve exactamente por qué: el paso **Verificar la firma de la imagen** obtiene el digest de `sha-manual`, busca una firma emitida por el workflow `cd.yml` de mi repositorio (desde `main` o un tag `vX.Y.Z`), **no encuentra ninguna** (`no signatures found`) y termina con `FIRMA NO VÁLIDA … No se despliega.`. El paso siguiente, *Volver a desplegar la versión indicada*, quedó **omitido**:

![Log: FIRMA NO VÁLIDA, la imagen no se despliega](images/E6c-firma-no-valida.png)

Compruebo que no cambió nada en producción: `/actuator/info` sigue respondiendo la versión que ya estaba (`1.1.0+sha.6c17b00`), no `9.9.9`.

![La versión desplegada no cambió](images/E6e-version-sin-cambio.png)

**Lo importante:** esa imagen habría pasado el escaneo de Trivy, porque no tiene ninguna vulnerabilidad conocida. Lo que la delata es que **no la firmó mi workflow**. Al terminar borré la versión `sha-manual` de la página del paquete y revoqué el token de prueba.

## Métricas DORA

Ejecuté el workflow **Métricas DORA** (*Actions → Métricas DORA → Run workflow*):

![Workflow Métricas DORA ejecutado](images/13a-dora-tabla.png)

Con 5 despliegues revisados (4 exitosos, 1 fallido; se cuenta el job «Desplegar y verificar»):

| Métrica | Valor |
|---|---|
| Frecuencia de despliegue | 4 despliegues exitosos por semana |
| Tiempo de espera de los cambios (mediana) | 12 min |
| Tasa de fallos de los cambios | 20 % |
| Tiempo de restauración (mediana) | 1,8 h |

### Interpretación (después de leer `scripts/metricas-dora.sh`)

Estos números **no se leen al pie de la letra**; hay matices que salen del propio script:

- **Frecuencia:** el script divide por el tiempo de observación con un **piso de una semana**. Como mi historial es de un par de días, "4 por semana" significa "4 despliegues exitosos en una ventana muy corta, tomada como una semana", no que pueda sostener ese ritmo.
- **Tiempo de espera de los cambios (12 min):** es el tiempo desde el commit hasta que el despliegue termina. Es bajo porque mi pipeline es rápido y automático. Si subiera el umbral de cobertura y el pipeline tardara más, esta es la métrica que **empeoraría**.
- **Tasa de fallos (20 %, 1 de 5):** el único fallo fue el del ejercicio 5, que incumplió el SLO a propósito. Para esta métrica cuenta solo el **último intento** de cada ejecución: la ejecución que se me cortó por internet y repetí con `--failed` no cuenta como fallo, porque el resultado final fue exitoso.
- **Tiempo de restauración (1,8 h):** se mide desde el despliegue fallido hasta el **siguiente despliegue exitoso**, no hasta la reversión automática (que ocurrió en minutos). Por eso es mayor de lo que "se sintió" en la práctica: incluye el rato que me tomó abrir el PR de `git revert`, esperar sus checks y fusionarlo.
- **Cuál mejora con el SLO en el pipeline:** si la prueba de carga detecta un problema *antes* de que llegue a producción, baja la tasa de fallos que llegan a los usuarios (y el tiempo de restauración, porque la reversión es automática).

Lo más importante: son cuatro números de un historial **muy corto y deliberadamente ensuciado** con un fallo de demostración. Sirven para aprender qué mide cada una, no para evaluar a un equipo.
