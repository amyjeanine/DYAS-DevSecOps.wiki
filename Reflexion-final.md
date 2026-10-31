# Reflexión final

Lo más valioso del taller no fue ver los checks en verde, sino ver **por qué se ponían en rojo**. Cada pregunta la contesto con lo que me pasó en mi repositorio y la conecto con el proyecto grupal del curso (el sistema de soporte técnico para las aulas de la Universidad, que pasó de Java en el Corte 1 a JavaScript/Expo en el Corte 2).

## 1. ¿Qué diferencia hay entre un hallazgo de SAST, uno de SCA y uno del escaneo de la imagen?

La diferencia está en **qué se está mirando**:

| Control | Qué analiza | Quién escribió lo analizado | Ejemplo en mi repositorio |
|---|---|---|---|
| **SAST** (CodeQL) | **Mi código fuente**, sin ejecutarlo, buscando patrones inseguros | Yo | `java/spring-disabled-csrf-protection` (8.8) en `SeguridadConfig.java:47` (H-01) |
| **SCA** (Trivy `fs` + Dependabot) | Las **librerías de terceros** declaradas en el `pom.xml`, contra una base de CVEs | Otros | `commons-text 1.9` con `CVE-2022-42889` CRITICAL (ejercicio 1) |
| **Escaneo de la imagen** (Trivy `image`) | **Todo lo que quedó empaquetado**: el `.jar` con sus librerías *y* el sistema operativo de la imagen base | Mezcla | Paquetes de Ubuntu 24.04 de la imagen `eclipse-temurin` con vulnerabilidades MEDIUM/LOW sin parche (H-05) |

En el ejercicio 1 vi cómo se complementan: la misma dependencia vulnerable hizo fallar SCA *y* la imagen, pero la imagen además puede fallar por cosas que **no están en mi `pom.xml`** (el sistema operativo base), y SAST encuentra problemas que ninguna base de CVEs conoce porque son **míos**.

## 2. ¿Por qué Gitleaks revisa todo el historial y no solo los archivos actuales?

Porque en git **borrar no es olvidar**. En el ejercicio 2 lo comprobé: borré la línea con la llave, hice otro commit y Gitleaks **siguió fallando**, ahora con un commit más escaneado. Cualquiera que clone el repositorio puede ver el commit viejo. Un secreto que alguna vez estuvo en el historial hay que darlo por comprometido: se **rota** (se invalida y se crea uno nuevo) y, si hace falta, se reescribe el historial.

Esto me hace pensar en el Corte 2: nuestro proyecto entró en **un solo commit**, y además de que eso ocultó cómo se repartió el trabajo, también significa que un secreto, si lo hubiéramos metido, no se habría podido auditar por commits. El historial es evidencia, para bien y para mal.

## 3. ¿Por qué el umbral de la imagen es menos estricto que el de las dependencias? ¿Lo endurecería?

El umbral de dependencias es **HIGH o CRITICAL con corrección**; el de la imagen es solo **CRITICAL con corrección**. La razón es práctica: la imagen incluye el **sistema operativo de la imagen base** (Ubuntu), que siempre trae muchas vulnerabilidades MEDIUM/LOW **sin parche publicado** (H-05). Yo no puedo corregirlas, solo esperar a que el mantenedor de la imagen base las arregle. Si el umbral las incluyera, el pipeline estaría en rojo permanente por cosas fuera de mi control y la gente aprendería a ignorarlo, que es peor que no tener control.

Las dependencias, en cambio, **las elijo yo** y casi siempre existe una versión corregida a la que subir, así que puedo ser más estricta.

¿Lo endurecería en mi proyecto? Sí, en dos pasos: (1) subir a **HIGH con corrección** también en la imagen, una vez que el SCA esté limpio y estable; y (2) reconstruir la imagen base de forma periódica (Dependabot ya propone las nuevas versiones) para que los parches del sistema operativo lleguen sin esfuerzo. No lo haría de golpe: un umbral que falla siempre no protege a nadie.

## 4. ¿Qué riesgo introduce el runner autohospedado y cómo lo mitigué?

El riesgo: el runner ejecuta código de los workflows **en mi propia computadora**, con acceso a Docker y a mis archivos. Si un atacante lograra que un workflow suyo corriera ahí (por ejemplo, un Pull Request malicioso desde un *fork*), controlaría mi máquina y los secretos de `produccion`.

Cómo lo mitigué (todo está en [Despliegue](Despliegue)):

- Los **PRs corren en runners de GitHub**, no en el mío; `cd.yml` ni siquiera se dispara con `pull_request`.
- El runner solo atiende `main`, tags `v*` y la reversión manual, dentro del **environment `produccion`**, que además restringe qué ramas y tags pueden desplegar.
- **Aprobación obligatoria para todos los colaboradores externos** en *Settings → Actions → General*.
- Los secretos viven en el environment, no en el repositorio, y en los logs salen como `***`.
- La aplicación corre en el contenedor con `uid=10001`, `cap_drop: ALL`, `no-new-privileges` y sistema de archivos de solo lectura, para limitar el daño si la app misma se compromete.

Un riesgo que **no** se mitiga del todo: el runner depende de mi máquina y de mi conexión. Lo viví en el ejercicio 5, cuando se me cortó el internet a mitad de un despliegue (ver [Reversión](Reversion)).

## 5. ¿Qué tendría que cambiar para pasar de despliegue continuo a entrega continua?

Hoy hago **despliegue continuo**: cada cambio que pasa todos los checks llega a producción *automáticamente*. En **entrega continua** el pipeline deja el cambio siempre listo para desplegar, pero **una persona decide cuándo**. Tendría que cambiar:

- Añadir **revisores requeridos** (*required reviewers*) al environment `produccion`: el job *Desplegar y verificar* se pausaría hasta que alguien lo apruebe.
- Dejar de desplegar en cada *push* a `main` y desplegar solo al crear un **tag de versión** (o con *Run workflow*), manteniendo la imagen publicada y firmada de cada commit.
- Mantener intactas la prueba de humo, el SLO y la reversión: la decisión humana cambia el *cuándo*, no el *cómo se verifica*.

Un detalle sobre mi taller: el enunciado sugiere exigir una aprobación humana en el ruleset de `main`. Como el trabajo es **individual** no tengo a quién pedírsela (GitHub no deja aprobar el propio PR), así que la dejé en 0 y conservé el resto (PR + 5 checks). En un equipo real la pondría en 1; ahí la entrega continua tendría un segundo par de ojos.

## 6. ¿Qué ataque evita la verificación de la firma que no evita el escaneo de la imagen?

Evita que se despliegue **una imagen que no construyó mi pipeline** aunque se vea perfecta. Imaginemos que se filtra un token con permiso para escribir en el registro. Un atacante sube a GHCR una imagen propia con una etiqueta que parece legítima (`sha-manual`) y pide desplegarla:

- **El escaneo de Trivy la aprobaría**, porque puede ser una imagen sin ninguna vulnerabilidad conocida (con una puerta trasera propia que ninguna base de CVEs conoce).
- **La verificación de la firma la rechaza** (`FIRMA NO VÁLIDA`): solo el workflow `cd.yml` de mi repositorio, ejecutándose desde `main` o un tag `vX.Y.Z`, puede producir una firma válida, y el atacante no tiene esa identidad OIDC.

El escaneo responde "¿esta imagen *tiene vulnerabilidades conocidas*?", la firma responde "¿esta imagen *es la que yo construí*?". Son preguntas distintas, y por eso van las dos. Esto no es teoría: lo probé en el ejercicio 6 (ver [Cadena de suministro y desempeño](Cadena-de-suministro-y-desempeno)). Subí una imagen propia como `sha-manual`, pedí la reversión a esa etiqueta y el pipeline se detuvo con `FIRMA NO VÁLIDA` sin desplegar nada. Es la amenaza A3 de `docs/seguridad.md`.

## Qué me llevo para el proyecto del curso

1. **Las reglas de arquitectura deben ser pruebas.** En el Corte 2 teníamos una regla hexagonal con prueba y ESLint; este taller me mostró por qué eso vale tanto: una violación se detecta en un minuto, sin depender de que alguien la vea en la revisión.
2. **Los controles hay que probarlos rompiéndolos.** Un quality gate que nunca ha fallado no demuestra nada. Los cuatro PRs bloqueados son la evidencia de que los controles frenan lo que dicen frenar.
3. **El historial importa.** Commits pequeños y frecuentes, con mensajes claros, son parte de la entrega, no un adorno.
4. **Si cambiamos de tecnología, hay que justificarlo.** La decisión de pasar de Java a Node se descontó en la retroalimentación del Corte 2 por no quedar bien argumentada en el ADR; aquí cada decisión (riesgo aceptado, umbral, `Thread.sleep` a propósito) quedó escrita y con su razón. Lo quiero repetir en el proyecto.
5. **El pipeline es de verdad parte del producto.** Tener CI/CD con SAST, SCA, secretos y firma para un backend en Node/Expo sería el siguiente paso natural (por ejemplo `npm audit`/Trivy para SCA, Gitleaks igual y CodeQL para JavaScript).
