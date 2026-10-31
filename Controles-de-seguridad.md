# Controles de seguridad

Cuatro controles de análisis (SAST, SCA, secretos e imagen) frenan el pipeline si encuentran algo por encima del umbral. Para **demostrar** que funcionan hice lo que pide el enunciado: en una rama nueva introduje un problema a propósito, abrí el Pull Request, revisé qué job fallaba y por qué, y lo **cerré sin fusionar**. Cada ejercicio lo corrí primero en local (con los mismos scripts del pipeline) y luego en GitHub.

## Línea base: todo limpio antes de romper nada

Con el código original, los controles dan limpio en local:

| Control | Resultado | Evidencia |
|---|---|---|
| SCA (Trivy `fs`) | `pom.xml`: 0 vulnerabilidades | ![SCA local](images/05a-sca-local.png) |
| Imagen (Trivy `image`) | `ubuntu 24.04` y `app.jar`: 0 | ![Imagen local](images/05b-imagen-local.png) |
| Secretos (Gitleaks) | 7 commits revisados, sin fugas | ![Secretos local](images/05c-secretos-local.png) |
| SBOM (CycloneDX) | 223 componentes (85 librerías Java y 136 paquetes del sistema operativo) | ![SBOM](images/05d-sbom.png) |

---

## Ejercicio 1 — SCA e imagen: una dependencia vulnerable (PR #6)

**Cambio:** agregué al `pom.xml` `org.apache.commons:commons-text:1.9` (5 líneas).

**Resultado en local:** `CVE-2022-42889`, severidad **CRITICAL**, estado *fixed*, versión instalada 1.9, corregida en **1.10.0** (ejecución remota de código por interpolación de variables).

![SCA local falla](images/E1a-local-sca-falla.png)

**En GitHub:** el PR #6 queda bloqueado: fallan **SCA** e **Imagen** (el `.jar` vulnerable viaja dentro de la imagen), mientras los demás checks siguen en verde.

![PR #6 bloqueado](images/E1b-pr-bloqueado.png)
![Checks en rojo](images/E1b2-checks-rojos.png)

**Log del job que falló** (*Quality gate de SCA*): `Total: 1 (HIGH: 0, CRITICAL: 1)` y el proceso termina con código 1.

![Log del job SCA](images/E1c-log-sca.png)

**Lo que aprendí:** la dependencia no es mía, pero **yo respondo por ella**. Que el escaneo de la imagen *también* falle muestra que SCA y la imagen se complementan: una mira el `pom.xml` y la otra lo que realmente quedó empaquetado.

---

## Ejercicio 2 — Secretos: una llave en el código (PR #7)

**Cambio:** agregué a `application.properties` una línea `notificaciones.api-key=<32 caracteres aleatorios>` (llave inventada, generada con `openssl rand -hex 16`) y la subí en un commit.

**Resultado en local:** Gitleaks reporta `RuleID: generic-api-key`, archivo `application.properties`, línea 35.

![Gitleaks falla en local](images/E2a-local-secreto-falla.png)

**La parte importante:** borré la línea y, en **otro commit** (`git revert`), volví a ejecutar el script. **Sigue fallando**: ahora son 17 commits escaneados y el hallazgo persiste, porque el secreto vive en el historial.

![Sigue fallando después de revertir](images/E2b-sigue-fallando.png)

**En GitHub (PR #7):** el job *Secretos (Gitleaks)* falla tanto en el evento `push` como en `pull_request`, y el PR queda bloqueado aunque el último commit ya no tenga la llave.

![PR #7 bloqueado](images/E2c-pr-bloqueado.png)
![Checks del PR #7](images/E2c2-checks.png)
![Log de Gitleaks en el job](images/E2d-log-gitleaks.png)

**Lo que aprendí:** con un secreto *real*, borrar la línea no sirve de nada. Hay que **rotarlo** (invalidarlo y crear uno nuevo) y, si hace falta, reescribir el historial. Por eso el umbral es cero y por eso Gitleaks mira todo el historial.

---

## Ejercicio 3 — Arquitectura: una regla de ArchUnit rota (PR #8)

Este ejercicio está explicado en detalle en [Arquitectura verificada](Arquitectura-verificada). Resumen: usar `StringUtils` de Spring dentro de `Reserva` rompe la regla "el dominio no depende de frameworks"; falla el job *Build, pruebas, cobertura y arquitectura* y el PR #8 queda bloqueado.

![PR #8 bloqueado](images/E3b-pr-bloqueado.png)

---

## Ejercicio 4 — SAST: un hallazgo sin tratar (PR #9)

**Cambio:** borré de `.github/codeql/excepciones-sast.txt` la línea `spring-disabled-csrf-protection`, que registra el hallazgo **H-01** (CSRF desactivado) como riesgo aceptado.

**Resultado:** CodeQL sigue encontrando el mismo hallazgo (`java/spring-disabled-csrf-protection`, severidad **8.8**, `SeguridadConfig.java:47`), pero ahora ya no está tratado:

```text
[PENDIENTE] 8.8 java/spring-disabled-csrf-protection src/main/java/.../SeguridadConfig.java:47
==> 1 hallazgo(s) altos o críticos, 1 sin tratar
QUALITY GATE DE SAST FALLIDO
```

![PR #9 bloqueado por CodeQL](images/E4a-pr-bloqueado.png)
![Log del job SAST](images/E4b-log-sast.png)

**Por qué H-01 es un riesgo aceptado y no corregido:** la API es *stateless* (sin sesiones ni cookies) y solo acepta `application/json`; CSRF afecta a navegadores que envían cookies de sesión automáticamente. Está justificado en `docs/seguridad.md`. La corrección real sería cambiar HTTP Basic por tokens Bearer (OAuth 2.0 / OIDC).

**Lo que aprendí:** el control no me obliga a corregir *todo*; me obliga a **decidir por escrito**. Quitar el registro sin corregir el código deja el pipeline en rojo.

---

## Los Pull Requests quedaron cerrados sin fusionar

![PRs de demostración cerrados](images/E-prs-cerrados.png)

(El #5 y el #4 fueron fusionados de verdad —versión 1.1.0 e integrantes—; el #10 y el #11 son la historia del ejercicio 5, en [Reversión](Reversion).)

---

## Dependabot

Activé **alertas** y **actualizaciones de seguridad** de Dependabot, y el archivo `dependabot.yml` abrió sus primeros Pull Requests de actualización (Maven, imagen base y GitHub Actions):

![Dependabot activado](images/08a-dependabot.png)
![PRs que abrió Dependabot](images/08c-dependabot-prs.png)

**Decisión consciente:** dejé abiertos los PRs que suben Java a la versión 24 y Maven, porque son saltos de versión mayor que no quiero meter sin probarlos. Son sugerencias, no obligaciones; fusionarlos a ciegas sería lo contrario de lo que enseña el taller.
