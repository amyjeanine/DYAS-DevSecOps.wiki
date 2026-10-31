# Arquitectura verificada

La arquitectura del servicio es **hexagonal** (ADR-001): el dominio no puede depender de Spring, JPA ni de nada de infraestructura. Lo interesante del taller es que esa decisión **no queda en un documento: se convierte en una prueba que el pipeline ejecuta** en cada cambio.

## Entorno y punto de partida

Primero dejé el entorno listo: Docker funcionando dentro de WSL, y el sistema compilando y corriendo "desde cero" siguiendo el README.

![Docker funcionando](images/00-docker-wsl.png)

## `mvn -B verify` en verde

60 pruebas (incluidas 4 de integración), cobertura del dominio por encima del umbral y `BUILD SUCCESS`:

![mvn verify en verde](images/01-mvn-verify.png)

Reporte de JaCoCo: el paquete `dominio` tiene **100 % de instrucciones, 95 % de ramas y 71 líneas** cubiertas (el umbral es 80 %):

![Cobertura JaCoCo del dominio](images/01b-jacoco-dominio.png)

## Las 4 reglas de ArchUnit

`ArquitecturaTest` verifica, entre otras cosas, que **el dominio no dependa de frameworks** (`org.springframework..`, `jakarta.persistence..`, etc.). Con el código original, las 4 pruebas pasan:

![ArchUnit en verde: 4 pruebas, 0 fallas](images/02-archunit-verde.png)

### Una ejecución en rojo y su recuperación (ejercicio 3)

Para comprobar que la regla de verdad protege, en una rama (`ejercicio-3-arquitectura`) cambié en `Reserva.java` la validación

```java
if (registradaPor == null || registradaPor.isBlank()) {
```

por una utilidad de Spring:

```java
import org.springframework.util.StringUtils;
...
if (!StringUtils.hasText(registradaPor)) {
```

El código compila y las pruebas de negocio pasan, **pero ArchUnit lo detecta**: `Reserva.nueva` llama a `StringUtils.hasText` dentro del paquete `dominio`.

![ArchUnit en rojo en local](images/E3a-local-archunit-rojo.png)

Al abrir el Pull Request (#8), el job *Build, pruebas, cobertura y arquitectura* falla y el PR queda bloqueado:

![PR #8 bloqueado](images/E3b-pr-bloqueado.png)
![Log del job que falló: Architecture Violation](images/E3c-log-build.png)

La recuperación es simple: volví a `main` y **cerré el PR sin fusionar** (la rama de demostración se borró). El dominio sigue puro.

> **Lo que me llevo:** la violación no es un error de sintaxis ni de negocio; es un error de *diseño*. Sin ArchUnit lo habría detectado, con suerte, un revisor humano. Con ArchUnit lo detecta el pipeline en menos de un minuto.

## Sistema sano con Docker Compose

`docker compose up -d --build` deja la API y PostgreSQL en estado `healthy`. Dos detalles de seguridad que se ven en la captura: PostgreSQL solo se publica en `127.0.0.1:5433` y el proceso de la aplicación corre con el usuario sin privilegios `uid=10001(reservas)`:

![Compose healthy y uid=10001](images/03a-compose-ps.png)

Prueba de humo local, con sus seis comprobaciones (health, versión, 401 sin credenciales, crear, consultar, cancelar):

![Prueba de humo local](images/03b-smoke-local.png)

## El SLO (prueba de carga con k6)

El SLO es: **p95 < 500 ms** y **errores < 1 %** con 20 iteraciones por segundo durante 30 s. En local el p95 fue de **52,55 ms** y 0 % de errores:

![SLO local: umbrales cumplidos](images/04-slo-local.png)
![Detalle de la ejecución de k6](images/04b-slo-detalle.png)

En el pipeline, el SLO se ejecuta **contra el entorno ya desplegado** (job *Desplegar y verificar*) y el reporte queda como artefacto `reporte-slo`:

![Artefactos de la ejecución, incluido reporte-slo](images/11e-artefactos.png)

### Una ejecución en rojo del SLO (ejercicio 5)

Agregué a propósito `Thread.sleep(600)` en `ReservaController.listar`. Las pruebas pasan (el negocio es correcto), pero **la prueba de carga detecta que el servicio dejó de ser lo bastante rápido**: p95 = **632,16 ms**.

![SLO en rojo: p95 = 632,16 ms](images/E5a-slo-rojo.png)

Eso activó la reversión automática; el detalle está en la página de [Reversión](Reversion).
