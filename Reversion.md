# Reversión

Un despliegue seguro no es el que nunca falla, sino el que **sabe volver atrás**. Probé las dos formas de reversión que tiene `cd.yml`: la **automática** (ejercicio 5) y la **manual** (*Run workflow*).

## A. Reversión automática (ejercicio 5)

### 1. El cambio que rompe el SLO

En la rama `ejercicio-5-slo` agregué en `ReservaController.listar` una demora de 600 ms (`Thread.sleep(600)`). Las pruebas pasan, porque el negocio sigue siendo correcto, así que **el PR sale en verde** y no hay nada que lo bloquee (PR #10):

![PR #10 con todos los checks en verde](images/E5-pr-verde.png)

Este es justo el punto del ejercicio: hay problemas que **un Pull Request no puede ver**, porque solo aparecen cuando el sistema corre bajo carga.

### 2. El despliegue falla y el pipeline revierte solo

Fusioné el PR #10 y `cd.yml` desplegó la nueva versión. Entonces la prueba de carga del SLO midió **p95 = 632,16 ms** (umbral: 500 ms) y falló. El job *Desplegar y verificar* terminó en rojo (CD #5):

![CD #5 en rojo: falla Desplegar y verificar](images/E5e-run-rojo-diagrama.png)
![SLO incumplido: p95 = 632,16 ms](images/E5a-slo-rojo.png)

En el log del job se ve la secuencia: *Prueba de carga del SLO* ✗ → **Reversión automática** ✓ (el paso se ejecuta solo cuando algo del despliegue falla):

![Log: el SLO falla y se ejecuta la reversión automática](images/E5b-reversion-automatica.png)

### 3. Verificación de la versión anterior

Después de la reversión, la API volvió a responder con la versión estable `1.1.0+sha.71daa11`:

![/actuator/info tras la reversión automática](images/E5c-version-anterior.png)

### 4. Limpieza: revertir el commit con un Pull Request

La reversión automática arregla el *sistema desplegado*, pero `main` sigue teniendo el código lento. Lo correcto es corregir la causa: hice `git revert` en una rama (`revierte-ejercicio-5`), abrí el PR #11, pasó los 11 checks y lo fusioné con *squash*.

La ejecución de CD de ese PR (#6, «Revert "Simula consulta lenta (#10)" (#11)») terminó en **verde**, y el SLO volvió a cumplirse con **p95 = 235,56 ms**:

![CD en verde tras revertir el commit lento](images/E5d-recuperacion-verde.png)
![SLO verde: p95 = 235,56 ms](images/E5f-slo-verde-tras-revert.png)

### Un incidente real durante la recuperación

En esa ejecución se me cortó el internet. El job *Desplegar y verificar* **cumplió todos sus pasos** (despliegue, prueba de humo, SLO) pero falló al final, al subir el reporte del SLO: `Failed to CreateArtifact … 403 Forbidden: job is completed`. No era un error del código ni del pipeline, sino de conectividad. Lo resolví con `gh run rerun <id> --failed`, que repite solo lo que falló, y la ejecución terminó en verde.

![Error al subir el artefacto por la caída de red](images/E5x-incidente-red.png)

Lo dejo documentado porque es parte de la realidad de tener un runner **en mi propia máquina**: depende de mi conexión, mi energía y mi WSL.

## B. Reversión manual (*Run workflow*)

Esta es la forma "con intención": yo decido volver a una versión concreta.

1. En *Actions → CD → Run workflow* escribí el tag de la imagen (`1.0.0`):

![Formulario de Run workflow con el tag 1.0.0](images/12a-run-workflow-form.png)

2. La ejecución quedó en cola mientras el runner la tomaba (CD #7):

![Ejecución en cola](images/12d-run-en-cola.png)

3. El job **Reversión manual** verificó la firma de esa imagen, la desplegó y corrió la prueba de humo (CD #8, 45 s, en verde):

![Reversión manual en verde](images/12b-reversion-manual.png)

4. Verificación: `/actuator/info` devuelve la versión anterior, `1.0.0+sha.973b46c`:

![Versión tras la reversión manual](images/12c-info-tras-reversion.png)

## Local: la misma idea con scripts

Antes de hacerlo en GitHub, practiqué la reversión en mi máquina con `scripts/rollback.sh`, que vuelve a la imagen anterior, espera a que quede saludable y repite la prueba de humo:

![Rollback local](images/06a-rollback-local.png)

Y comprobé que la prueba de humo **no es decorativa**: si le pido una versión que no está desplegada (`9.9.9`), falla con código de salida 1:

![La prueba de humo falla si la versión no coincide](images/06b-humo-falla.png)

## Qué aprendí

- La reversión automática es una **red de seguridad**, no un sustituto de corregir el código: tras ella siempre hay que arreglar `main`.
- Verificar la versión resultante con `/actuator/info` es lo que convierte la reversión de "creo que funcionó" a "está probado".
- Desplegar por **digest** firmado hace que revertir sea seguro: lo que vuelve es exactamente lo que se firmó.
