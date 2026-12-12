---
titulo: "De generar código a fabricar software"
curso: "Fábricas de software"
posicion: "Capítulo 01 de 26"
url: https://aaramirez.github.io/fabricas-de-software/01-de-generar-codigo-a-fabricar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# De generar código a fabricar software

*Un asistente de programación te ayuda a escribir código; una fábrica de software recibe un requerimiento y entrega un producto verificado, publicado, restaurable y mantenido. La diferencia no está en el modelo: está en todo lo que lo rodea.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/01-de-generar-codigo-a-fabricar.html.

## Del asistente de programación a la fábrica: qué cambia cuando el pedido es un requerimiento

**Código Ejemplo** es una agencia de software de nueve personas que construye y mantiene sitios y aplicaciones para sus clientes. Gaspar Rebolledo, su ingeniero de plataforma, usa todos los días un **asistente de programación** (*coding assistant*, un programa con un modelo de lenguaje que lee tu proyecto, propone cambios y ejecuta comandos mientras tú lo miras). Es muy bueno. Pero la agencia tiene un problema que el asistente no resuelve: cada cliente nuevo exige más gente, porque alguien tiene que dirigir al asistente, revisar lo que escribe, probarlo, publicarlo y vigilarlo después.

Un día Joaquín Ferrer, administrador de **Clínica Ejemplo**, escribe: «Necesitamos un sitio corporativo para la clínica: inicio, servicios, horarios y contacto». Fíjate en la forma del pedido. No dice «escribe una función» ni «cambia este archivo». Es un **requerimiento** (*requirement*): una necesidad de negocio, con un resultado esperado, sin decir cómo se hace.

Con un asistente, ese pedido se convierte en cientos de pequeños pedidos que hace una persona: «crea el proyecto», «agrega la página de servicios», «arregla este enlace». La persona decide el orden, lee cada cambio, corre las pruebas, sube el código y avisa al cliente. El asistente acelera las manos, pero la cabeza, la memoria y la responsabilidad siguen siendo de quien lo dirige.

Con una **fábrica de software** (*software factory*) el pedido entra entero. La fábrica lo convierte en una **misión** (*mission*), una unidad de trabajo con objetivo, criterios de aceptación, presupuesto y estados. Coordina varios agentes de IA, cada uno con una función y permisos distintos. Verifica el resultado con controles independientes. Publica una versión que se puede restaurar y deja un registro de quién hizo qué. Y cuando el sitio ya existe, sigue cuidándolo: detecta un enlace roto, actualiza una dependencia, corrige.

> **Imagínalo así.** Piensa en un carpintero con un ayudante que corta y lija muy rápido. Cada vez que llega un cliente, el carpintero dibuja, decide, supervisa cada corte y entrega el mueble. Eso es un asistente. Una fábrica de muebles es otra cosa: el cliente deja un pedido («cien sillas con estas medidas»), y la fábrica tiene diseño, líneas de producción, control de calidad que no depende de quien fabricó, despacho y servicio de garantía. Nadie en la fábrica «escribe un mueble»: la fábrica produce muebles, y lo que importa es que cada uno salga igual de bien.

La diferencia se ve mejor en una tabla. Son las mismas preguntas hechas a los dos modelos de trabajo.

| Pregunta | Asistente de programación | Fábrica de software |
|---|---|---|
| ¿Cuál es la unidad de trabajo? | Un mensaje: «haz este cambio» | Una misión con objetivo, criterios y presupuesto |
| ¿Quién la descompone? | La persona | La fábrica, con un flujo definido de antemano |
| ¿Quién verifica? | La persona que lee el *diff* (la lista de líneas que cambiaron) | Una revisión independiente de quien escribió el código |
| ¿Dónde corre? | En tu computadora, con tus permisos | En un espacio aislado, sin tus credenciales |
| ¿Qué queda registrado? | La conversación, si la guardas | Cada decisión, aprobación y costo, por misión |
| ¿Qué pasa si falla a mitad? | Se pierde el hilo | Se reanuda donde quedó |
| ¿Qué entrega? | Código en tu carpeta | Una versión publicada que se puede restaurar |
| ¿Qué pasa después? | Nada, hasta que vuelvas a pedir | Vigila, detecta y abre su propia misión |

No es que un modelo sea mejor que el otro. El asistente es la herramienta correcta para explorar, aprender o resolver un problema puntual. La fábrica solo se justifica cuando hay **muchos productos que mantener con poca gente** y cuando importa que el resultado sea repetible y auditable. El asistente que usa Gaspar sigue ahí: dentro de la fábrica, trabajando como uno de los agentes, con límites.

*Diagrama: **El mismo pedido, dos formas de trabajo.** A la izquierda, el asistente: la persona (verde azulado) descompone el pedido en muchos mensajes y el asistente (rosa) escribe código; después la persona revisa, prueba y publica. A la derecha, la fábrica: el requerimiento entra una sola vez y se convierte en una misión (ámbar); agentes aislados (rosa) trabajan, puertas de calidad independientes (ladrillo) verifican y se publica una versión restaurable (verde). Las personas aparecen solo en las dos aprobaciones: el alcance y la producción.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/01-de-generar-codigo-a-fabricar.html#01-diagrama-1))

El laboratorio pone los dos modos lado a lado con el pedido de Joaquín. Elige el pedido y compara qué entrega cada modo; fíjate en lo que queda sin hacer cuando el pedido es solo «escribe el código».

> **Laboratorio interactivo: Un mismo pedido, un asistente y una fábrica: lo que entrega cada uno**
>
> Elige el pedido y mira, entre los diez entregables que necesita un sitio en línea, cuáles llegan con cada modo de trabajo y quién los hace. Cambia cómo trabaja la persona con el asistente («solo el código» o «paso a paso») y compara cuántos quedan a su cargo.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/01-de-generar-codigo-a-fabricar.html#01-lab-2

Esa lista de diez cosas es lo que hace falta para que un sitio exista de verdad. El código es una parte. La especificación aprobada, las pruebas, la revisión, la publicación, el plan para volver atrás y el mantenimiento son las otras, y son justo las que un asistente deja en manos de la persona.

### Práctica (en el navegador): Ubica el bucle, las herramientas y los permisos de un agente de código abierto

Vas a recorrer, sin instalar nada, el repositorio y la documentación de un agente de código abierto: OpenCode, uno de los agentes que más adelante usaremos como ejemplo del mercado. Solo lees.

1. Abre el [repositorio de OpenCode](https://github.com/anomalyco/opencode). Anota la licencia y mira la carpeta `packages/`: cada subcarpeta es un módulo (la interfaz, el servidor, el SDK, los complementos).
2. Abre la página de [herramientas](https://opencode.ai/docs/tools/) de su documentación. Haz una lista de las herramientas que le da al modelo: leer, buscar, editar, escribir y ejecutar comandos de la terminal.
3. Abre la página de [permisos](https://opencode.ai/docs/permissions/). Busca las tres respuestas posibles ante una acción (permitir, denegar o preguntar) y qué hace el agente cuando ninguna regla coincide.
4. Entra a la [página de agentes](https://opencode.ai/docs/agents/) y busca cómo se define un agente con otro nombre, otras reglas y otro modelo.
5. Vuelve al repositorio, pulsa `t` (buscador de archivos de GitHub) y escribe `permission`. Mira cuántos archivos mencionan el tema: los permisos no son un detalle, son una pieza del código.

**Qué observar:** el agente ya trae bucle, herramientas y permisos, pero todo eso gobierna **a un agente en tu computadora**. Nada de lo que viste habla de requerimientos, de aprobar un alcance, de publicar una versión ni de restaurarla. Eso es lo que le falta a un asistente para ser una fábrica, y lo que construye este curso. Los nombres de carpetas y de páginas cambian entre versiones; las tres piezas siguen ahí.

## Plataforma, fábrica y producto: tres niveles que no se mezclan

Para construir una fábrica sin que se vuelva un enredo hace falta separar tres niveles. El error más común de quien empieza es mezclarlos: poner reglas de un cliente en el orquestador o copiar el mismo código de seguridad en cada línea de producción.

La **plataforma** (*platform*) es lo común a todo: la puerta por la que se llama a los modelos, los registros de agentes y de *skills* (guías escritas que le enseñan a un agente cómo hacer un tipo de tarea), los espacios aislados de trabajo, el orquestador que reanuda las misiones, la auditoría, las identidades y los costos. Es lo que construye y opera Gaspar, y no sabe nada de sitios web ni de apps.

Una **fábrica** (*factory*) es una línea de producción especializada **configurada sobre la plataforma**: un tipo de producto con sus agentes, skills, plantillas, flujos de trabajo y criterios de calidad. La primera es `static-web`, que produce sitios estáticos. Después vendrán `web-app` y `mobile`. Agregar una fábrica no debe obligar a cambiar la plataforma.

Un **producto** (*product*) es la cosa concreta que se mantiene viva: `sitio-clinica`, el sitio corporativo de Clínica Ejemplo; `pagina-rocio`, la página personal de Rocío Andrade, la ilustradora que ya tiene su sitio y le pide a Código Ejemplo que lo mantenga; `citas-clinica`, una aplicación web que llegará más adelante. Un producto pertenece a una fábrica, tiene su repositorio, sus entornos y sus políticas, y **dura años**.

Falta una pieza que cruza los tres niveles: la **misión**. Es temporal: nace con un pedido («construye el sitio», «agrega la sección de Vacunación»), recorre un flujo y termina. El producto permanece; las misiones pasan.

> **Imagínalo así.** Un parque industrial. La **plataforma** es el parque: la electricidad, el agua, la vigilancia, el almacén y el comedor, que sirven a todos. Cada **fábrica** es una nave con su línea de ensamblado: una hace bicicletas y otra hace motos, y comparten el parque. Cada **producto** es una bicicleta concreta que ya salió y a la que se sigue atendiendo en garantía. Una **misión** es una orden de trabajo: «ensambla esta bicicleta» o «cambia esta cadena». La orden se archiva; la bicicleta sigue rodando.

*Diagrama: **Tres niveles y la misión que los cruza.** Abajo, la plataforma (azul) con sus servicios comunes. Encima, las fábricas (violeta): `static-web` ya existe y `web-app` y `mobile` están en punteado porque aún no se construyen. En lo alto, los productos (verde) de Código Ejemplo, cada uno colgado de su fábrica. La flecha naranja es una misión: baja desde un producto, usa la fábrica de ese producto y los servicios de la plataforma, y termina.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/01-de-generar-codigo-a-fabricar.html#01-diagrama-2))

La regla para ubicar cualquier cosa es una pregunta. Si cambia **por producto**, vive en el producto: su repositorio, su perfil tecnológico, su aprobador. Si cambia **por tipo de producto**, vive en una fábrica: los agentes y plantillas para sitios estáticos no sirven para una app móvil. Si es igual **para todos**, vive en la plataforma: cómo se llaman los modelos, cómo se aísla un espacio de trabajo, cómo se registra una aprobación.

| Nivel | Qué contiene | Ejemplo de Código Ejemplo | Cambia cuando… |
|---|---|---|---|
| Plataforma | Puerta a modelos, registros, sandboxes, orquestador, auditoría | La puerta que ofrece los alias `coding-default` y `general-default` | Se mejora la infraestructura común |
| Fábrica | Agentes, skills, plantillas, workflows, puertas de calidad | `static-web`, con su agente `static-web-developer` | Se mejora la línea de un tipo de producto |
| Producto | Repositorio, perfil, entornos, políticas, releases | `sitio-clinica`, con aprobación de Lucía para producción | Cambia el cliente o su software |
| Misión | Objetivo, criterios, presupuesto, estado | M-0001: «Construye el sitio corporativo de la clínica» | Nace con cada pedido y termina |

Cuando un texto de este curso diga «la fábrica», se refiere a todo el sistema que recibe misiones. Cuando diga «la plataforma» o «una fábrica» en particular, será a uno de estos niveles. Los capítulos 2 y 3 le ponen nombre y estructura a cada uno.

## Los departamentos virtuales: producto, arquitectura, diseño, ingeniería, calidad, seguridad, operaciones y finanzas

Una tentación fuerte es construir **un solo agente que haga todo**: que entienda el negocio, diseñe, programe, pruebe y publique. Funciona en una demostración. Falla en producción por dos razones. Primero, un agente con todos los permisos es un agente peligroso: si se equivoca o lo engañan, puede hacer cualquier cosa. Segundo, quien escribe el código no debería ser quien lo califica: se confía demasiado en el propio trabajo.

La alternativa es copiar cómo se organiza una empresa de software, con **departamentos virtuales** (*virtual departments*): cada uno con responsabilidades, herramientas, permisos y criterios de aceptación propios.

- **Producto:** convierte el pedido en una especificación con criterios de aceptación.
- **Arquitectura:** decide la estructura, los contratos y las tecnologías.
- **Diseño:** propone la estructura visual y el sistema de diseño.
- **Ingeniería:** escribe el código dentro de un espacio aislado.
- **Calidad:** revisa el resultado de forma independiente: pruebas, accesibilidad, enlaces.
- **Seguridad:** controla credenciales, permisos y dependencias.
- **Operaciones:** publica, vigila y restaura.
- **Finanzas:** mide y limita el costo de cada misión.

No todo departamento es un agente. Calidad en gran parte son puertas automáticas, y operaciones es sobre todo un servicio determinista que publica y restaura: **un agente puede pedir publicar, pero no decide publicar**. Seguridad tiene personas (Damián Sepúlveda, responsable de seguridad de Código Ejemplo, aprueba los cambios de políticas) y reglas que ningún agente puede modificar. Finanzas son presupuestos que corta la plataforma.

En la primera fábrica del curso, seis agentes cubren lo que sí es trabajo de razonamiento:

| Agente (`id`) | Departamento | Entrega |
|---|---|---|
| `product-analyst` | Producto | `spec.json`: la especificación del pedido |
| `repository-analyst` | Arquitectura | `inventory.json`: qué hay en un repositorio existente |
| `designer` | Diseño | Estructura y diseño del sitio |
| `static-web-developer` | Ingeniería | Un *commit* (un cambio guardado en el historial de Git) en una rama aislada, es decir, una copia de trabajo separada |
| `qa-reviewer` | Calidad | Un informe de calidad independiente |
| `maintenance-analyst` | Operaciones | Un diagnóstico a partir de alertas y dependencias |

Cada agente es **un componente configurable, no solo un prompt**, o sea el texto de instrucciones que se le da al modelo: tiene un identificador, una versión, un modelo, skills, permisos y límites. Así se ve el del desarrollador, escrito como datos. El campo `runtime` nombra el programa que ejecuta al agente (aquí OpenCode, un agente de código abierto) y `model` es el alias del modelo que usa, no un modelo concreto:

```
id: static-web-developer
version: 0.1.0
runtime: opencode
model: coding-default
skills: [static-web@0.1.0, git-workflow@0.1.0, accessibility@0.1.0]
permissions: [workspace.read, workspace.write, test.run]
limits:
  maxAttempts: 3
  timeoutSeconds: 900
  maxCostUsd: 5
```

Fíjate en lo que **no** tiene: ningún permiso para publicar, para tocar la configuración de seguridad ni para aprobar nada. Puede escribir en su espacio de trabajo y correr pruebas, tres intentos como máximo, quince minutos y cinco dólares. Los capítulos 7 y 8 entran en cada campo.

*Diagrama: **Los departamentos virtuales y el camino de un requerimiento.** Arriba, el requerimiento entra por producto y avanza por arquitectura, diseño, ingeniería, calidad y operaciones hasta un producto en línea; la flecha punteada que vuelve es la retroalimentación (un enlace roto o una alerta abre una nueva misión). Seguridad y finanzas no están en la fila: cruzan toda la línea como controles. Debajo de cada departamento, quién lo realiza: un agente, una puerta automática o una persona.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/01-de-generar-codigo-a-fabricar.html#01-diagrama-3))

## Los niveles de autonomía, de L0 asistida a L5 adaptativa, y por qué se apunta a L3

¿Cuánto debe hacer la fábrica sin preguntar? No es una pregunta de sí o no. Se describe con una escala de seis **niveles de autonomía** (*autonomy levels*), parecida a la de los autos que se manejan solos:

| Nivel | Nombre | Qué significa |
|---|---|---|
| L0 | Asistida | La IA sugiere y la persona hace todo el trabajo |
| L1 | Delegación | La persona le entrega tareas sueltas a un agente y este las cumple |
| L2 | Coordinación | Varios agentes se reparten una funcionalidad completa |
| L3 | Autonomía supervisada | La fábrica lleva un proyecto entero y se detiene a pedir permiso en las decisiones críticas |
| L4 | Autonomía operacional | La fábrica construye y mantiene el producto dentro de reglas fijadas; la persona solo interviene en los casos fuera de lo normal |
| L5 | Autonomía adaptativa | La fábrica sugiere cómo mejorar sus propias formas de trabajar |

El curso **apunta a L3**. En L3 una misión avanza sola, pero hay tres momentos en que se detiene para que una persona decida: **aprobar el alcance** antes de construir (Lucía Paredes, dueña de producto de la clínica, confirma que el sitio incluye lo que Joaquín pidió), **aprobar el paso a producción** y **aprobar las misiones de mantenimiento** que la propia fábrica propone cuando vigila el producto (por ejemplo, arreglar un enlace roto). Entre las dos primeras aprobaciones la fábrica diseña, construye, revisa y publica en un entorno de pruebas sin molestar a nadie. L4 se vuelve posible después, para tareas de bajo riesgo (por ejemplo, una actualización menor de una dependencia que pasa todas las pruebas), y solo cuando haya métricas que lo respalden.

L5 tiene una condición que no se negocia: la fábrica puede **proponer** cambios a sus propios procesos, incluso a su propio código, pero **nunca elevar por su cuenta sus permisos ni modificar sus controles de seguridad**. Una fábrica que puede darse más poder no tiene controles.

*Diagrama: **La escalera de autonomía.** Seis peldaños de L0 a L5; a mayor altura, más decisiones recaen en la fábrica. El peldaño L3 está marcado como el objetivo del curso. A la derecha de cada peldaño, quién decide: de «la persona ejecuta» a «la fábrica propone cambios sobre sí misma». La franja de color ladrillo, abajo, recuerda el único límite que no cambia en ningún nivel: aprobar producción y modificar permisos siguen siendo decisiones humanas.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/01-de-generar-codigo-a-fabricar.html#01-diagrama-4))

Mueve el control en el laboratorio. Para un pedido completo hay nueve decisiones, desde escribir la especificación hasta cambiar los procesos de la fábrica. Mira qué parte decide cada uno y cuántas veces interviene una persona.

> **Laboratorio interactivo: Mueve el nivel de autonomía de L0 a L5 y mira quién decide cada paso**
>
> Elige un nivel con el deslizador o con los botones. Cada fila es una decisión de un pedido; el color dice si decide una persona, la fábrica o la fábrica con aprobación de una persona. Compara L2, L3 y L4.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/01-de-generar-codigo-a-fabricar.html#01-lab-1

Tres cosas para notar. De L0 a L2, la persona deja de hacer el trabajo, pero sigue decidiendo todo. En L3 cambia algo más profundo: la persona deja de **dirigir** y empieza a **aprobar**. Y de L3 en adelante, subir de nivel no elimina a la persona, la mueve hacia las decisiones que de verdad importan.

> **En la práctica.** Una agencia como Código Ejemplo suele pasar por los niveles uno por uno: primero usa asistentes (L0 y L1), luego prueba flujos con varios agentes sobre un producto (L2) y recién cuando mide que la revisión independiente atrapa los fallos pasa a misiones completas con aprobaciones (L3). Saltar de L0 a L3 sin las puertas de calidad es la receta del incidente: el código llega a producción con una persona que aprobó sin poder juzgar. El nivel no se declara, se gana con medidas: cuántas misiones terminan sin intervención, cuántas se aceptan al primer intento, cuántos despliegues fallan.

## Construir horizontal la plataforma y vertical las líneas de producción

Hay dos formas de repartir el trabajo de construcción. **Vertical** es construir una línea completa de punta a punta para un tipo de producto. **Horizontal** es construir una capa común para todos. La fábrica necesita las dos, y el orden importa.

Primero va **la capa horizontal**: lo que cualquier línea va a necesitar. La puerta a los modelos, el plano de control con su base de datos, los registros, los espacios aislados, el orquestador y la trazabilidad. Si se empieza por una línea vertical sin esto, cada línea inventa su propia versión y después hay que reconciliarlas.

Después va **una sola línea vertical, la más simple**: sitios estáticos. No es casualidad. Un sitio estático se construye de forma determinista, no tiene base de datos que migrar, se publica copiando archivos y se restaura cambiando un puntero, una referencia que dice cuál versión es la activa. Eso lo hace el mejor terreno para **validar la plataforma completa** sin que los problemas del producto tapen los problemas de la plataforma. Cuando una misión de `static-web` termina en un sitio en línea, publicado y restaurable, la plataforma funciona.

Recién entonces se agregan líneas: aplicaciones web con base de datos y autenticación, y aplicaciones móviles con compilación y tiendas. Cada una reusa la plataforma y solo agrega su configuración.

> **Imagínalo así.** Se construye una ciudad con calles, agua y electricidad antes que los edificios. Y se construye primero un edificio sencillo para comprobar que el agua llega al último piso, antes de levantar el hospital. La capa horizontal son las calles; las líneas verticales son los edificios.

*Diagrama: **Horizontal primero, vertical después.** La base ancha (azul) es la plataforma, que se construye completa y sirve a todas las líneas. Sobre ella, tres columnas (violeta): `static-web`, la primera y la que valida todo; `web-app` y `mobile`, en punteado porque vienen después y reusan la misma base. Los números ①②③ indican el orden de las líneas, y cada columna dice en qué capítulos se construye.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/01-de-generar-codigo-a-fabricar.html#01-diagrama-5))

Hay una trampa conocida: querer abarcar todo desde el principio. Un diseño de referencia lo dice así: no ampliar a aplicaciones completas antes de pasar las puertas de la primera versión. Cada línea nueva que se agrega sin que la anterior esté sólida duplica los lugares donde puede fallar.

## La fábrica que se construye en el curso: de la página estática a la aplicación móvil

Este curso construye una fábrica mínima y la hace crecer. Los **26 capítulos** forman siete partes:

1. **La idea de una fábrica** (capítulos 1 a 3): qué es, el modelo de dominio y la arquitectura.
2. **Los cimientos de la plataforma** (4 a 7): el repositorio, la puerta a los modelos, el plano de control y los registros.
3. **Ejecutar agentes con seguridad** (8 a 11): el runtime, la puerta de herramientas, los espacios aislados y la orquestación persistente.
4. **La primera línea: sitios estáticos** (12 a 15): la fábrica `static-web`, el workflow de creación, las puertas de calidad y los releases.
5. **Mantener productos vivos** (16 a 18): incorporar un producto existente, cambiarlo sin romperlo y mantenerlo de forma proactiva.
6. **Gobierno, costo y medición** (19 a 21): identidad y políticas, observabilidad y costos, y evaluación de la fábrica.
7. **Nuevas líneas** (22 a 26): sitios con CMS (un panel para que el cliente edite sus contenidos), formularios y APIs (puertas por las que un programa le pide datos a otro), aplicaciones web, aplicaciones móviles, la Meta Factory y el proyecto final.

*Diagrama: **El mapa del curso.** Siete partes de abajo hacia arriba, como los pisos de un edificio. Los cimientos (partes 1 y 2) son la plataforma; la parte 3 la vuelve segura; la 4 agrega la primera línea de producción; la 5 la mantiene viva; la 6 la gobierna y la mide; la 7 agrega más líneas y una fábrica que administra fábricas. Cada recuadro lleva el número del capítulo.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/01-de-generar-codigo-a-fabricar.html#01-diagrama-6))

El hilo del curso es una historia. Código Ejemplo construye su fábrica, y esta atiende productos reales (inventados):

| Producto (`id`) | Fábrica | Qué es | Cómo entra |
|---|---|---|---|
| `sitio-clinica` | `static-web` | El sitio corporativo de Clínica Ejemplo, con inicio, servicios, horarios y contacto | Creado desde cero (misión M-0001) |
| `pagina-rocio` | `static-web` | La página personal de Rocío Andrade, en HTML y CSS sin herramientas de compilación | Incorporada tal como está (M-0006) |
| `citas-clinica` | `web-app` | La aplicación web de citas de la clínica | Capítulo 23 (M-0101) |
| `citas-clinica-movil` | `mobile` | La app de citas para los pacientes | Capítulo 24 (M-0201) |

Y el primer hito son cinco misiones sobre `sitio-clinica`, que atraviesan casi todo lo que la fábrica sabe hacer: **M-0001** crea el sitio y lo publica; **M-0002** agrega la sección de Vacunación; **M-0003** corrige un enlace roto que detectó un monitor; **M-0004** actualiza una dependencia que propuso un bot; y **M-0005** restaura la versión anterior cuando un despliegue rompe el menú en el teléfono. Si la fábrica hace bien esas cinco cosas, con aprobación humana, auditoría y costos medidos, es una fábrica.

Las piezas que construimos no son todas nuestras. La fábrica integra **herramientas del mercado** para lo genérico: un servidor de modelos (LiteLLM), un orquestador de flujos persistentes (Temporal), un agente de código (OpenCode), un servidor de Git (Gitea). Se presentan como **ejemplos del mercado**, no como recomendaciones, y sus versiones se verifican en la documentación oficial antes de usarlas. Lo que sí escribimos nosotros es lo que diferencia a una fábrica: el modelo de dominio, el plano de control, los registros de agentes y skills, los flujos de trabajo y las puertas de calidad.

Este curso no repite lo que enseñan otros. El **arnés de un agente por dentro** (su bucle, sus herramientas, su aislamiento) está en [Cómo construir un arnés](https://aaramirez.github.io/arneses/temario.html); cómo **llamar a un modelo** y qué es MCP (*Model Context Protocol*, un protocolo para que los modelos usen herramientas externas de forma estándar), en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html); y Git, la integración continua y la operación, en [DevOps](https://aaramirez.github.io/devops/). Aquí se cuenta lo justo de cada uno para entender la fábrica, y se enlaza al curso que lo explica.

**La pieza de la fábrica:** El requerimiento, no el código, es la unidad de trabajo.

### Pruébate

- **¿Qué cambia en el pedido cuando se pasa de un asistente a una fábrica?**
  Respuesta: En el asistente, el pedido es un cambio de código y la persona lo descompone, lo revisa, lo prueba y lo publica. En la fábrica, el pedido es un requerimiento de negocio que se convierte en una misión, y la fábrica coordina agentes, verifica con controles independientes, publica una versión restaurable y sigue cuidando el producto.
- **¿Cuáles son los tres niveles que no se deben mezclar y qué es la misión?**
  Respuesta: Plataforma (lo común: modelos, registros, aislamiento, orquestación, auditoría), fábrica (una línea de producción especializada sobre la plataforma) y producto (lo que se mantiene vivo). La misión es temporal y cruza los tres: nace con un pedido y termina; el producto permanece.
- **¿Dónde vive una regla que cambia por cliente, como «Lucía aprueba producción»?**
  Respuesta: En el producto, en sus políticas. Si viviera en la plataforma, todos los productos heredarían una regla que es de uno.
- **¿Por qué no se construye un único agente que haga todo?**
  Respuesta: Porque un agente con todos los permisos es peligroso si se equivoca o lo engañan, y porque quien escribe el código no debería ser quien lo califica. Los departamentos virtuales separan responsabilidades, permisos y criterios de aceptación.
- **¿Qué decisiones se quedan en una persona en el nivel L3?**
  Respuesta: Aprobar el alcance antes de construir, aprobar el paso a producción y aprobar las misiones de mantenimiento que la fábrica propone. Entre las dos primeras, la fábrica avanza sola. Cambiar sus propias políticas y permisos sigue siendo humano en todos los niveles.
- **¿Por qué se construye primero la plataforma y después una línea de sitios estáticos?**
  Respuesta: La plataforma es lo que todas las líneas necesitan; hacerla primero evita que cada línea invente la suya. Los sitios estáticos son el producto más simple de construir, publicar y restaurar, así que validan la plataforma sin que los problemas del producto los tapen.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un modelo de lenguaje «agéntico» y en qué se diferencia de uno que solo responde mensajes?
   Pista: busca «agentic LLM tool use».
2. Se habló de aprobar un alcance. ¿Qué es un criterio de aceptación y cómo se escribe uno que se pueda comprobar?
   Pista: busca «acceptance criteria Given When Then».
3. ¿Qué niveles de automatización de la conducción propone la norma SAE J3016 y en qué se parecen a los niveles de autonomía de la fábrica?
   Pista: busca «SAE J3016 levels».
4. ¿Qué es una dependencia de software y por qué un sitio tiene que actualizarlas aunque «funcione bien»?
   Pista: busca «software dependencies security updates».
5. ¿Qué es una prueba de regresión y por qué una fábrica la necesita antes de publicar un cambio?
   Pista: busca «regression testing».

### Para saber más

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · lectura, en inglés
- [Documentación de OpenCode](https://opencode.ai/docs/) · documentación, en inglés
- [Cómo construir un arnés: modelo más arnés](https://aaramirez.github.io/arneses/01-modelo-y-arnes.html) · curso hermano
- [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html) · curso hermano
