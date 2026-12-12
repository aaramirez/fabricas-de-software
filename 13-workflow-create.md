---
titulo: "El workflow Create: de la solicitud al sitio en staging"
curso: "Fábricas de software"
posicion: "Capítulo 13 de 26"
url: https://aaramirez.github.io/fabricas-de-software/13-workflow-create.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El workflow Create: de la solicitud al sitio en staging

*Crear un producto no es una llamada a un modelo: es un recorrido de quince pasos con dos personas que aprueban, un revisor que puede devolver el trabajo y un artefacto que viaja intacto hasta producción. Este capítulo sigue ese recorrido con la misión M-0001.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/13-workflow-create.html.

## Registrar el producto y escribir la especificación

El lunes 1 de febrero de 2027 a las 09:10, Joaquín Ferrer, administrador de Clínica Ejemplo, le pide a Código Ejemplo un sitio corporativo. Gaspar Rebolledo, ingeniero de plataforma, lo lanza desde la terminal de la fábrica:

```
factory run static-web --request "Construye el sitio corporativo de la clínica"
```

El comando no ejecuta nada por sí mismo: llama al plano de control (capítulo 6) y recibe una respuesta de **aceptación** (`202 Accepted`) con el identificador `M-0001`. El recorrido termina en **staging** (*staging*, un entorno de ensayo igual al de producción donde las personas miran el sitio antes que el público). Detrás ocurre lo que los capítulos anteriores prepararon:

1. El plano de control **registra el producto** `sitio-clinica` en el registro de productos, en estado `draft` (borrador): existe en la fábrica, pero todavía no tiene repositorio ni sitio. Un producto es permanente; la misión que lo crea es temporal.
2. Crea la **misión** `M-0001` de tipo `create`, con presupuesto de 5 USD y la **clave de idempotencia** (*idempotency key*, un identificador que hace que repetir el pedido no cree otra misión) `sitio-clinica-create-001`. Si Gaspar repite el comando por un corte de red, la misma clave devuelve la misma misión en vez de crear otra.
3. Guarda la misión y el evento de inicio en una sola transacción (el patrón **outbox** del capítulo 6, en español «bandeja de salida»: el aviso queda guardado junto con los datos y un despachador lo entrega después), y ese despachador arranca el workflow en **Temporal** (*Temporal*, el motor de orquestación persistente del capítulo 11) con el identificador determinista `mission-M-0001`, en la cola `fabrica-misiones`. Una misión, un workflow (capítulo 11).

> **Imagínalo así.** Al abrir una cuenta en un banco, primero se llena un formulario de apertura: quién eres, qué producto quieres, con qué condiciones. Nadie empieza a mover dinero hasta que ese formulario existe y está firmado. La especificación es el formulario de apertura de un producto: antes de gastar un **token** (*token*, la unidad de texto que cobra un modelo) en construir, se escribe qué se va a construir.

El primer agente en actuar es el analista de producto (capítulo 12). Lee el pedido y el contexto del producto, y entrega `spec.json`: cuatro páginas, dos servicios con su duración y precio, el horario, el contacto y cinco criterios de aceptación. Pide los datos que no tiene; en este caso, el horario y los servicios los toma de la ficha de la clínica y deja fuera de alcance las citas en línea, porque son otro producto. La misión pasa a `awaiting_approval`, y el analista termina con un costo simulado de 0,12 USD en unos 45 segundos.

Dos propiedades de este paso importan más que el contenido del archivo:

- **La especificación se valida contra su esquema** antes de seguir. Un criterio sin comprobación asociada se devuelve al analista, sin molestar a una persona.
- **Queda con huella.** El plano de control calcula la huella (*digest*) del archivo con **SHA-256** (*Secure Hash Algorithm* de 256 bits: una función que convierte cualquier archivo en una cadena fija de caracteres que cambia por completo si el archivo cambia un solo carácter), abreviada aquí como `sha256:b81d4e07c9a2`. Esa huella viaja con la misión: es la identidad del contrato que se va a aprobar.

*Diagrama: **El workflow Create de punta a punta.** Tres filas que se leen de izquierda a derecha y de arriba abajo. Cada fila tiene cinco pasos, los quince de la misión. Primera fila: registrar el producto, especificación, aprobación del alcance, diseño y generar el repositorio. Segunda: construcción, QA, pull request, merge y build reproducible. Tercera: staging, aprobación de producción, promoción del mismo artefacto, pruebas de humo y registro del release. Los pasos en rojo ladrillo son puertas humanas (Lucía), en violeta los agentes, en verde los servicios deterministas de la plataforma. La flecha de QA al desarrollador es la vuelta cuando QA rechaza.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/13-workflow-create.html#13-diagrama-1))

## Aprobar el alcance antes de construir

La razón de pedir una aprobación aquí y no al final es económica. Si el analista entendió mal el pedido, corregirlo cuesta un par de líneas de JSON y unos minutos de Lucía. Si se descubre después de construir, cuesta el diseño, el código, la revisión y el rehacer. **Las aprobaciones valen más cuando se piden cuanto antes se puede equivocar uno.**

Lucía Paredes, dueña de producto de la clínica, recibe la especificación y la lee. Su aprobación no es un clic genérico, es un registro (entidad `Approval` del capítulo 2) con cuatro datos:

| Campo | Valor en M-0001 |
|---|---|
| Actor | Lucía Paredes, con su identidad de persona |
| Alcance | `scope`: el contenido del `spec.json` |
| Huella aprobada | `sha256:b81d4e07c9a2` |
| Fecha | 1-2-2027, 09:25 |

La huella es lo que hace seria la aprobación. Si después alguien cambia el archivo, aunque sea una coma, su huella ya no coincide y la aprobación deja de valer: el workflow no avanza hasta que Lucía vuelva a aprobar *ese* contenido. También quien aprueba es una persona identificada por el sistema, no un nombre que escribe un agente en un campo. La identidad la saca la plataforma de la credencial verificada (capítulo 19); el analista no puede «firmar» por Lucía.

Lucía puede hacer tres cosas: aprobar, devolver con comentarios o rechazar. Devolver lleva el flujo de regreso al analista, que corrige y produce una especificación nueva con otra huella y otra aprobación pendiente. Si rechaza, la misión se cancela (`cancelled`) y nada más se gasta. Mientras espera, la misión no consume nada: el workflow está dormido en Temporal esperando una señal, como viste en el capítulo 11. Puede esperar un día o una semana.

*Diagrama: **Los tres estados que cambian durante M-0001.** Una línea de tiempo con tres carriles. Arriba, el estado de la misión: `queued`, `running`, `awaiting_approval` (esperando el alcance), `running`, `awaiting_approval` (esperando producción), `running` y `succeeded`. En medio, el estado del producto: `draft` hasta el primer release saludable, y `active` desde entonces. Abajo, el estado del despliegue de staging y de producción: `pending`, `deploying` y `healthy`. Las horas son las del 1-2-2027, hora de Quito. Mira que la misión no se declara exitosa hasta que el despliegue está sano.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/13-workflow-create.html#13-diagrama-2))

## Diseño y estructura del sitio

Con el alcance aprobado, el trabajo pasa al **diseñador** (*designer*), que lee `spec.json` y la plantilla `astro-corporativo`, y entrega un documento de diseño: el mapa del sitio, qué componentes de la plantilla usa cada página, qué tokens de marca se cambian y el texto de los títulos y descripciones de cada página. No escribe código del sitio: escribe un plan que el desarrollador seguirá.

¿Por qué separar diseño y construcción en dos agentes? Por dos razones prácticas.

- **Las decisiones de estructura se pueden revisar.** Un diseño es un archivo corto; si el diseñador pone «Horarios» dentro de «Contacto» cuando el contrato pide páginas separadas, el error se ve aquí y no en doscientas líneas de código.
- **Cada agente carga menos contexto.** El desarrollador no necesita las ideas descartadas del diseño; recibe el resultado. Menos contexto es menos costo y menos distracciones.

El diseño de M-0001 cuesta en la simulación 0,30 USD y unos 70 segundos. En él, `Servicios` usa el componente `Tarjeta` una vez por servicio, `Horarios` usa una tabla con encabezados y `Contacto` usa el correo `contacto@clinica.ejemplo.com` como enlace. Todos los colores son tokens de la plantilla: el diseñador no inventa colores, y por eso la accesibilidad de fábrica sobrevive.

## Construir en una rama aislada dentro del sandbox

Ahora entra el **desarrollador** (`static-web-developer`). Lo que hace distinto a una fábrica de un asistente de código es *dónde* trabaja y *qué puede tocar*.

1. La fábrica crea un **repositorio** en el Git de la fábrica, `git.codigo.ejemplo.com/fabrica/sitio-clinica`, a partir de la plantilla. El primer **commit** (*commit*, una foto guardada de los cambios en Git) de `main` es la plantilla sin cambios.
2. El plano de control pide un **sandbox** (*sandbox*, un espacio de trabajo aislado y desechable; capítulo 10) con la huella de la imagen de trabajo y el commit base. El sandbox clona el repositorio, sin acceso a la red salvo lo autorizado y sin ningún secreto.
3. El agente trabaja en una **rama exclusiva** de la misión, `mission/M-0001`. Una rama es una línea de historia separada de `main`; lo que ocurre en ella no afecta a nadie más hasta que se une con un *merge*. Las credenciales de Git del desarrollador solo permiten empujar a ramas `mission/*`: aunque quisiera, no podría escribir en `main`.
4. Lee el diseño, edita páginas, contenido y tokens, corre el build y las pruebas de la plantilla dentro del sandbox, y hace uno o varios commits con el formato de `git-workflow`. Lo que cambió entre dos puntos de la historia es el **diff** (*diff*, la comparación línea a línea): es lo que leerá QA.

*Diagrama: **Dónde ocurre la construcción.** A la izquierda, `main` en el repositorio de la fábrica, que nadie del flujo de desarrollo puede escribir. A la derecha, el sandbox de M-0001: un espacio de trabajo desechable con el clon, la rama `mission/M-0001`, el build y las pruebas. El agente entra al sandbox solo por la puerta de herramientas, y la única cosa que sale es un `git push` a la rama de la misión (flecha verde). Las flechas rojas cruzadas son lo que el sandbox no permite: leer secretos, salir a internet y escribir en `main`.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/13-workflow-create.html#13-diagrama-3))

El tiempo y el dinero de esta tarea están acotados por los límites del agente: 3 intentos, 900 segundos y 5 USD por tarea, dentro de los 5 USD de la misión. En la simulación del curso, el primer intento del desarrollador cuesta 1,10 USD y tarda unos 310 segundos; los reintentos son más baratos porque solo corrigen lo que el revisor señaló, y cuestan 0,70 USD cada uno. Esas cifras son **simuladas**: dependen del modelo, del tamaño del sitio y de los precios del momento.

### Práctica (en la terminal): Genera una página en una rama nueva, revisa el diff con Git y ábrela localmente

Vas a hacer, a mano, lo que hace el desarrollador en su sandbox: trabajar en una rama de misión sin tocar `main`. Parte del sitio que creaste en el capítulo 12 (`fabrica-practicas/cap12/sitio-clinica`). La variante «con un agente» necesita una clave de un proveedor de modelos y un agente de código en la terminal; aquí no hace falta nada de eso: el agente eres tú, y el procedimiento de Git es idéntico.

```
cd fabrica-practicas
cd cap12
cd sitio-clinica
git init -b main
git config user.name "Practica"
git config user.email "practica@ejemplo.com"
```

Crea un archivo `.gitignore` con dos líneas (`node_modules/` y `dist/`), y haz el commit inicial y la rama de la misión:

```
git add -A
git commit -m "chore: sitio base"
git switch -c mission/M-0001
```

Crea `src/pages/horarios.astro` con este contenido:

```
---
---
<html lang="es">
  <head><meta charset="utf-8" /><title>Horarios · Clínica Ejemplo</title></head>
  <body>
    <h1>Horarios</h1>
    <p>Lunes a viernes de 08:00 a 17:00, con almuerzo de 12:00 a 13:00.</p>
  </body>
</html>
```

Ahora mira qué cambió antes de guardarlo, guárdalo y compara contra `main`:

```
git status --short
git add src/pages/horarios.astro
git commit -m "feat(sitio): página de horarios"
git diff main --stat
git log --oneline --graph --decorate --all
```

Por último, comprueba que `main` no se enteró de nada:

```
git switch main
```

Lista `src/pages` (`dir src\pages` en Windows, `ls src/pages` en macOS y Linux): `horarios.astro` no está. Vuelve a la rama de la misión y mira la página en el navegador:

```
git switch mission/M-0001
npm run build
npm run preview -- --host 127.0.0.1 --port 8081
```

1. Compara las dos listas de `src/pages`: en `main`, `horarios.astro` desapareció; al volver a la rama, regresó.
2. Abre `http://127.0.0.1:8081/horarios/`. Detén el servidor con Ctrl+C.
3. Lee la salida de `git diff main --stat`: es lo que recibiría el revisor de QA y lo que verá Lucía en el pull request.
4. Cambia una palabra de la página, sin hacer commit, y corre `git diff`: ese es el cambio sin guardar.

**Qué observar:** una rama separa el trabajo de la misión de la historia que ya está aceptada. El diff es la evidencia de lo que cambió y la única cosa que el revisor tiene que leer. Si algo sale mal, se descarta la rama sin haber tocado `main`. Si ya tienes un agente de código, puedes pedirle que haga el mismo cambio en una rama y comparar su diff con el tuyo.

## QA independiente y vuelta al desarrollador cuando falla

Cuando el desarrollador termina, **no se aprueba a sí mismo**: el workflow pasa al **revisor de QA** (`qa-reviewer`). Es otro agente, con otro alias de modelo, otros skills y permisos de solo lectura más ejecución de pruebas. Recibe tres cosas: el diff de la rama contra `main`, la especificación aprobada y el resultado del build. No recibe el relato del desarrollador sobre lo que cree haber hecho. Lee el contrato y lee el diff, y compara.

El revisor corre las puertas del capítulo 14 y lee lo que ninguna herramienta lee: si el precio de «Control» en la página es el del contrato, si una página nueva quedó sin enlace en el menú, si el agente tocó archivos que no debía. Entrega `qa-report.json`: una lista de hallazgos, cada uno con el criterio de aceptación que viola, su evidencia y una decisión final: `pass` o `fail`.

En M-0001, el primer informe es `fail`: el menú del encabezado apunta a `/horario` y la página se llama `/horarios`, lo que viola AC-3 (sin enlaces internos rotos). Esa evidencia vuelve al desarrollador como entrada. Se ejecuta un **segundo intento**, que cambia una línea; el segundo informe es `pass`.

> **Imagínalo así.** En una imprenta, la persona que compone el texto no es la que corrige las pruebas. Una prueba de imprenta que vuelve marcada con una corrección es normal y barata. Lo caro es el libro ya impreso con la errata en la portada. La vuelta de QA al desarrollador es la corrección de pruebas, no un fracaso.

La vuelta tiene reglas, porque un bucle sin salida es un incendio de dinero:

- **Máximo de intentos.** El desarrollador tiene 3. Al tercer rechazo la tarea falla y la misión pasa a `failed` sin publicar nada.
- **Presupuesto.** Cada intento y cada revisión suman al costo de la misión. Si el siguiente paso no cabe en lo que queda de los 5 USD, la misión se cancela: no se empieza un trabajo que no se puede terminar.
- **El informe lleva evidencia**, no opiniones: una ruta, un criterio, una salida de prueba. El desarrollador corrige hallazgos, no adivina.
- **Los hallazgos repetidos escalan.** Si el mismo criterio falla dos veces seguidas, es probable que el desarrollador no lo entienda o que la especificación esté mal, y el siguiente reintento lo ve el analista antes que el desarrollador.

*Diagrama: **El bucle del desarrollador y QA.** A la izquierda, el desarrollador produce un commit; a la derecha, QA emite su informe. Una columna por intento. El intento 1 termina en `fail` por el enlace roto; el intento 2 en `pass`. Debajo de cada intento, el costo acumulado en dólares simulados contra la línea del presupuesto de 5 USD: 1,77, 2,72. Una flecha punteada indica el límite de tres intentos: pasar de ahí es una falla y no una publicación.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/13-workflow-create.html#13-diagrama-4))

Los números de M-0001 son: analista 0,12 USD, diseñador 0,30, primer intento del desarrollador 1,10, primera revisión 0,25, reintento 0,70 y segunda revisión 0,25. Total simulado: **2,72 USD**, el 54 % del presupuesto. Prueba qué pasa cuando QA es más exigente o el presupuesto es más corto.

> **Laboratorio interactivo: QA rechaza una vez, o varias: mira los intentos, el costo acumulado y el límite**
>
> Empieza con un rechazo, como en M-0001 (2,72 USD). Elige cuántas veces rechaza QA, cuántos intentos permite el desarrollador y cuánto presupuesto tiene la misión. Mira cada intento, el costo acumulado frente al presupuesto y qué resultado final tiene la misión. Busca la combinación en que se acaba el presupuesto antes que los intentos, y la que termina en `failed`.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/13-workflow-create.html#13-lab-1

## Pull request, merge autorizado y build reproducible

Con el informe en `pass`, el desarrollador **no hace el merge**. La fábrica abre un **pull request** (PR, solicitud de integración): una propuesta formal de unir `mission/M-0001` a `main`, con el diff, la especificación, el informe de QA y los resultados de las puertas adjuntos. Es el registro permanente de por qué el cambio entró. El de M-0001 es el PR #1.

El **merge autorizado** lo ejecuta un servicio de la plataforma, el motor de releases, con su propia identidad de servicio (capítulo 19), y solo si se cumplen todas estas condiciones a la vez:

- el informe de QA es `pass` y corresponde al **commit exacto** del PR (si el desarrollador empuja otro commit después, el informe ya no vale);
- todas las puertas obligatorias pasaron sobre ese commit;
- la aprobación del alcance sigue vigente (misma huella de la especificación);
- `main` no avanzó desde el commit base; si avanzó, se revalida sobre la base nueva (el tema del capítulo 17).

Ninguna de estas condiciones la juzga un agente. Son reglas del servicio, escritas en política (capítulo 19).

Con `main` actualizado, ocurre el **build reproducible**: el servicio, en un sandbox propio y no en el del desarrollador, hace `npm ci` (instala exactamente las versiones del archivo de bloqueo, sin recalcular), corre `astro build`, y empaqueta la carpeta `dist` en un archivo con orden fijo de entradas, fechas fijas y sin datos de la máquina. Un build es **reproducible** (*reproducible*) si, con las mismas entradas, produce byte por byte el mismo resultado; esa propiedad es la que permite que una huella identifique un artefacto. Para M-0001 resulta `sha256:3f9a7c21e0b4`, y a ese release se le asigna el identificador `r-0001`, en el commit `a41c9e7`. Cómo se calcula y por qué importa que sea reproducible, en el capítulo 15. El reproducible build es un tema general que estudia el proyecto de *Reproducible Builds*: https://reproducible-builds.org/docs/definition/.

La integración continua (CI) general, y cómo se escriben sus flujos, es de DevOps: https://aaramirez.github.io/devops/03-integracion-continua.html. Aquí lo que importa es la **separación**: quien construye el artefacto de publicación no es quien escribió el código.

*Diagrama: **Del pull request al mismo artefacto en producción.** Cinco cuadros de izquierda a derecha: PR #1 con sus adjuntos, merge autorizado por el motor de releases, build reproducible que produce `r-0001` con `sha256:3f9a7c21e0b4`, staging y producción. Las dos flechas finales salen del mismo cuadro del artefacto: no hay un segundo build para producción. Debajo, las dos personas y las comprobaciones: las pruebas de humo en staging y la aprobación de Lucía antes de promover.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/13-workflow-create.html#13-diagrama-5))

## Staging, aprobación de producción y promoción del mismo artefacto

El motor de releases **despliega el artefacto en staging**: copia el contenido a `releases/sitio-clinica/r-0001/` y apunta el puntero `staging` a esa carpeta. El despliegue pasa de `pending` a `deploying` y, cuando las pruebas de humo (*smoke tests*) pasan, a `healthy`. Las pruebas de humo son comprobaciones rápidas de que el sitio responde: la portada, `/servicios/`, `/horarios/` y `/contacto/` dan 200, y un archivo de versión dice el commit esperado. Staging está en `http://127.0.0.1:8081`. Esa pieza completa, con el puntero, es el capítulo 15.

En staging Lucía abre el sitio, hace clic en el menú, lee los precios y compara con lo que pidió. Aquí también aparece el valor de los criterios de aceptación: Lucía no tiene que adivinar qué mirar; la especificación se lo dice.

Después viene la **segunda aprobación**: la de producción. Es otro registro `Approval`, esta vez atado a `r-0001` y a su huella `sha256:3f9a7c21e0b4`. Lucía lo firma a las 15:40, y es obligatoria siempre: producción nunca se publica sin una persona, ni siquiera cuando todas las puertas pasaron. Aprobar la huella exacta del artefacto significa que lo que Lucía vio en staging es **bit por bit** lo que se publica.

La **promoción** (*promotion*) mueve el mismo artefacto: no se vuelve a construir, no se vuelve a correr el agente, no se vuelve a instalar nada. El motor apunta el puntero de producción, `actual`, a `r-0001` (15:43), corre las pruebas de humo contra producción y cuando dan `healthy` (15:44) registra el release. Recién entonces:

- el despliegue de producción queda `healthy`;
- el producto `sitio-clinica` pasa de `draft` a `active`;
- la misión M-0001 pasa de `running` a `succeeded`.

Ese orden importa: **generar el sitio no es publicarlo**. Una misión puede producir un sitio perfecto y fallar en el despliegue; el sistema no debe llamar a eso un éxito.

> **Laboratorio interactivo: El workflow Create completo: aprueba o rechaza en cada puerta y mira el camino que toma la misión**
>
> Avanza paso a paso por los quince pasos de M-0001. En cada puerta (alcance, QA, merge y producción) decide si aprobar o rechazar. Mira el estado de la misión, el del producto, el costo acumulado, el puntero de producción y el registro de auditoría. En la puerta del alcance puedes aprobar, devolver con comentarios (vuelve al analista y la especificación cambia de huella) o rechazar (la misión se cancela). Prueba a devolver el alcance dos veces, o a rechazar la producción después de ver staging.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/13-workflow-create.html#13-lab-2

> **Un caso real.** Un operador de software con una fábrica parecida decidió, para ir más rápido, que las aprobaciones de alcance fueran opcionales cuando el pedido «parecía claro». Durante un mes ahorró unos minutos por misión. La primera vez que el analista interpretó mal un pedido (entendió «una página de sucursales» como un buscador con mapa), el desarrollador construyó, QA aprobó lo construido contra una especificación equivocada y el cliente lo rechazó en staging. Se perdió el costo completo de la misión. Volvieron a hacer obligatoria la aprobación del alcance, con la huella.

> **En la práctica.** Muchos equipos tratan el pull request como un trámite de revisión humana. En una fábrica es además un **registro de evidencia**: contiene el diff, la especificación, el informe de QA, el resultado de cada puerta y el identificador de la misión. Seis meses después, cuando alguien pregunta por qué el menú de la clínica tiene tres enlaces y no cuatro, la respuesta está en un PR que enlaza a una misión que enlaza a una especificación aprobada. La auditoría del capítulo 20 se alimenta de eso.

**Un workflow de creación con aprobaciones en los puntos de riesgo.** Una especificación que se aprueba por su huella, un desarrollador que trabaja aislado, un revisor que no es él, un merge y un build que hace la plataforma, y una promoción que mueve el mismo artefacto. El capítulo 14 abre las puertas de calidad que decidieron en este recorrido, y el 15 el mecanismo de releases.

### Pruébate

- **¿Por qué se pide la aprobación del alcance antes de construir y no al final?**
  Respuesta: Porque un error de interpretación cuesta unas líneas de JSON y unos minutos de una persona si se corrige en la especificación, y cuesta diseño, código y revisión si se descubre después.
- **¿Qué hace que la aprobación de Lucía valga solo para una especificación concreta?**
  Respuesta: Va atada a la huella (SHA-256) del `spec.json`. Si el archivo cambia, la huella cambia y la aprobación deja de valer.
- **¿Qué recibe el revisor de QA y qué no?**
  Respuesta: Recibe el diff, la especificación aprobada y el resultado del build. No recibe el relato del desarrollador sobre lo que cree haber hecho.
- **Si QA rechaza tres veces, ¿qué pasa con la misión?**
  Respuesta: El desarrollador agotó sus tres intentos: la tarea falla, la misión pasa a `failed` y no se publica nada.
- **¿Por qué el merge lo hace un servicio y no el desarrollador?**
  Respuesta: Porque debe comprobar condiciones que un agente no puede certificar sobre sí mismo: informe de QA del commit exacto, puertas pasadas, aprobación vigente y base actual.
- **¿Por qué producción no vuelve a construir el sitio?**
  Respuesta: Porque lo que se publica debe ser el mismo artefacto, byte por byte, que se probó en staging y aprobó Lucía. Un segundo build podría dar otro resultado.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una cola de tareas (*task queue*) como `fabrica-misiones` en un motor como Temporal y cómo la toma un trabajador (*worker*)?
   Pista: busca «Temporal task queue worker».
2. ¿Qué diferencias hay entre un *merge*, un *rebase* y un *squash* en Git y qué historia deja cada uno?
   Pista: busca «git merge vs rebase vs squash».
3. ¿Qué es el patrón *outbox* y qué problema resuelve cuando se guarda en una base de datos y se avisa a otro sistema?
4. ¿Cómo se calcula SHA-256 y por qué dos archivos distintos casi nunca dan la misma huella?
5. ¿Qué significan los códigos HTTP 200 y 202 y cuándo se usa cada uno?

### Para saber más

- [Documentación de Git: ramas](https://git-scm.com/book/es/v2/Ramificaciones-en-Git-%C2%BFQu%C3%A9-es-una-rama%3F) · libro Pro Git, en español
- [Reproducible Builds: definición](https://reproducible-builds.org/docs/definition/) · documentación, en inglés
- [Gitea: ramas protegidas](https://docs.gitea.com/usage/access-control/protected-branches) · documentación, en inglés
- [Cómo orquestar la espera de una aprobación (capítulo 11 de este curso)](https://aaramirez.github.io/fabricas-de-software/11-orquestacion-persistente.html) · otro capítulo del curso
