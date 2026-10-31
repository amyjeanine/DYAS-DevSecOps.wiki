# Taller DevSecOps y Despliegue Continuo — Reservas de salas

Bienvenido/a a la Wiki de mi taller de **Diseño y Arquitectura de Software** (Universidad de La Sabana, prof. César Vega). Aquí documento, con mis propias palabras y con evidencia, cómo dejé funcionando el pipeline de integración y despliegue continuo del servicio de reservas de salas de estudio.

## Integrante

El taller es **individual**, así que el equipo soy yo:

| Nombre | Correo institucional | Usuario de GitHub |
|---|---|---|
| Amy Jeanine Nossa Ramírez | amynora@unisabana.edu.co | [amyjeanine](https://github.com/amyjeanine) |

Repositorio: <https://github.com/amyjeanine/DYAS-DevSecOps> (público, con el historial de **Actions** visible).

## Propósito del taller

El servicio (API REST de reservas con Spring Boot y PostgreSQL) ya venía hecho. Mi trabajo no fue programar funcionalidades, sino **construir el camino seguro que lleva un cambio desde mi computador hasta producción**, y demostrar que ese camino de verdad frena lo que tiene que frenar:

1. Un pipeline de **CI** con cinco jobs que actúan como *quality gates* (pruebas y arquitectura, SAST, SCA, secretos e imagen).
2. Un pipeline de **CD** que publica la imagen firmada en GHCR, la despliega en mi runner autohospedado, verifica el SLO y revierte sola si algo sale mal.
3. **Evidencia** de que los controles funcionan: Pull Requests que introducen problemas a propósito y que el pipeline bloquea.

## Mapa de la Wiki

| Página | Qué encuentras |
|---|---|
| [El pipeline](El-pipeline) | Qué hace cada job de `ci.yml` y `cd.yml` y por qué cada umbral vale lo que vale |
| [Arquitectura verificada](Arquitectura-verificada) | ArchUnit y SLO, con una ejecución en verde y otra en rojo |
| [Controles de seguridad](Controles-de-seguridad) | Los cuatro Pull Requests bloqueados (ejercicios 1 a 4) con el log que falló |
| [Despliegue](Despliegue) | Runner, environment `produccion`, CD en verde y tag de versión |
| [Reversión](Reversion) | Reversión automática (ejercicio 5) y manual con *Run workflow* |
| [Cadena de suministro y desempeño](Cadena-de-suministro-y-desempeno) | Firma de la imagen, SBOM y métricas DORA |
| [Reflexión final](Reflexion-final) | Las seis preguntas del taller, conectadas con mi proyecto del curso |


