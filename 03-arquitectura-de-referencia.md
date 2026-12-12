---
titulo: "La arquitectura de referencia y el viaje de una misión"
curso: "Fábricas de software"
posicion: "Capítulo 03 de 26"
url: https://aaramirez.github.io/fabricas-de-software/03-arquitectura-de-referencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La arquitectura de referencia y el viaje de una misión

*Una fábrica tiene muchas piezas, pero se entiende con un mapa corto: seis capas, seis componentes básicos y un dueño para cada tipo de estado. Con ese mapa se puede seguir una misión de punta a punta, de la petición de Joaquín al sitio publicado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/03-arquitectura-de-referencia.html.

## Las capas: interfaz, plano de control, orquestación, ejecución de agentes, entrega de software y servicios transversales

Con el modelo de dominio del capítulo 2 ya sabemos **qué cosas** maneja la fábrica. Ahora hace falta saber **dónde viven y quién las toca**. Una **arquitectura de referencia** (*reference architecture*) es un mapa de las piezas de un sistema y de cómo se conectan, lo bastante simple para tenerlo en la cabeza y lo bastante preciso para decidir, ante cada pieza nueva, a qué capa pertenece.

La fábrica se organiza en seis capas. Se leen de arriba hacia abajo, como el recorrido de un pedido, con una sexta que atraviesa a todas.

1. **Interfaz** (*interface*): por donde entra el trabajo. La línea de comandos `factory`, un portal más adelante, y los **eventos** que llegan de afuera (una alerta del monitor, un pull request, o sea una propuesta de unir un cambio al código principal, que abre un bot). Sin lógica de negocio: solo traduce lo que alguien pide a una llamada de la API.
2. **Plano de control** (*control plane*): la API de la fábrica y el registro de productos. Autentica, valida, guarda el estado de negocio (productos, misiones, aprobaciones) y decide qué se permite. No ejecuta trabajo largo.
3. **Orquestación** (*orchestration*): el motor que lleva una misión de paso en paso, sobrevive a caídas y espera aprobaciones que tardan días. Aquí vive el orquestador persistente (en el curso, Temporal).
4. **Ejecución de agentes** (*agent execution*): donde trabajan los agentes: el *runtime* (el programa que arranca y vigila a cada agente) que los lanza, la puerta a los modelos, la puerta de herramientas y los espacios aislados (*sandboxes*) donde corre el código.
5. **Entrega de software** (*software delivery*): Git con las ramas y los pull requests, las puertas de calidad, el motor de releases, el hosting y el monitoreo. Es lo que convierte un commit (un cambio guardado en el historial) en un sitio publicado.
6. **Servicios transversales** (*cross-cutting services*): identidad, secretos, políticas, observabilidad, auditoría y costos. No son un paso del camino: cada capa los usa.

> **Imagínalo así.** Piensa en un hospital. En la **recepción** (interfaz) alguien recoge tu pedido y lo traduce a un formulario. La **administración** (plano de control) abre tu expediente, verifica quién eres y qué cubre tu seguro. La **coordinación de quirófanos** (orquestación) agenda, reprograma si se cae algo y espera la autorización de la familia sin perder el turno. El **quirófano** (ejecución) es el lugar aislado, con reglas estrictas, donde se trabaja. El **alta y la farmacia** (entrega) te devuelven al mundo con un resultado. Y la **historia clínica, la seguridad y la contabilidad** (servicios transversales) tocan todo lo anterior.

*Diagrama: **Las seis capas de la fábrica.** De arriba hacia abajo, el camino de un pedido: interfaz, plano de control, orquestación, ejecución de agentes y entrega de software. A la derecha, una columna vertical (ladrillo) para los servicios transversales, que se conectan a todas. Dentro de cada capa, los componentes que la implementan, con el capítulo del curso en que se construyen.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/03-arquitectura-de-referencia.html#03-diagrama-1))

La regla de las capas es sencilla: **una capa solo habla con la de al lado**. La interfaz no llama al orquestador; llama al plano de control. Los agentes no tocan Git directamente: piden la operación a la puerta de herramientas. Esa disciplina es lo que permite reemplazar una pieza (otro orquestador, otro agente de código) sin reescribir lo demás.

## Los seis básicos: puerta a modelos, agentes, herramientas mediadas, sandboxes, orquestador y trazabilidad

Si hubiera que dejar solo seis componentes para tener una fábrica que funcione, serían estos. Cada uno es un tema de un capítulo posterior.

- **Puerta a los modelos** (*model gateway*): un solo servicio por el que pasan **todas** las llamadas a modelos de lenguaje. Ningún agente llama a un proveedor directamente. La puerta pone los alias (`coding-default`, `general-default`), reparte las llamadas, aplica los presupuestos y registra los costos. Capítulo 5.
- **Agentes y skills**: las definiciones versionadas de quién trabaja y cómo, junto con el runtime que las ejecuta y un adaptador que lo hace reemplazable. Capítulos 7 y 8.
- **Herramientas mediadas** (*mediated tools*): el agente no toca Git, la terminal ni el despliegue; le pide a una **puerta de herramientas** que lo haga, con permisos por agente y credenciales que caducan. Capítulo 9.
- **Sandboxes**: el espacio aislado, sin red por omisión y con límites de CPU, memoria y tiempo, donde el agente escribe y prueba código. Capítulo 10.
- **Orquestador**: el motor que reanuda las misiones tras una caída y espera las aprobaciones. Capítulo 11.
- **Trazabilidad** (*traceability*): trazas, registros, auditoría y costos, para poder reconstruir qué pasó en una misión. Capítulo 20.

Los detalles de cada pieza por dentro (cómo funciona el bucle de un agente, cómo se define una herramienta, cómo se aísla una credencial) ya están explicados en el curso [Cómo construir un arnés](https://aaramirez.github.io/arneses/temario.html). Aquí cada capítulo cuenta **el ángulo de la fábrica**: qué le pide la fábrica a esa pieza y qué le agrega.

*Diagrama: **Los seis componentes básicos y cómo se conectan.** El orquestador (violeta, arriba) reparte las tareas. Un agente (rosa) pide un modelo a la puerta a los modelos y una acción a la puerta de herramientas; esta última la ejecuta en un sandbox o en Git y entrega (verde) con permisos y credenciales mínimos. La trazabilidad (ladrillo, abajo) recibe una línea de cada componente. Fíjate en lo que **no** hay: ninguna flecha del agente directo al proveedor de modelos ni a Git.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/03-arquitectura-de-referencia.html#03-diagrama-2))

Una regla de seguridad que volverá varias veces: ningún agente recibe credenciales de producción ni puede llegar al sistema que aloja los contenedores. Lo que exige privilegios (levantar y borrar sandboxes, ejecutar las operaciones que la puerta autorizó) lo hace un **worker de confianza**, un proceso de la plataforma, con más permisos que el agente y controlado por la fábrica; un *worker* es un proceso que ejecuta tareas en segundo plano. Aunque alguien engañe a un agente, lo máximo que logra es escribir en su propia rama aislada.

## Estado de negocio en el plano de control, estado de ejecución en el orquestador y código en Git

La decisión más útil de toda la arquitectura es **un dueño para cada tipo de estado**. En un sistema con tantas piezas, el peor problema no es que algo se caiga: es que dos componentes crean que son dueños del mismo dato y lleguen a verdades distintas.

| Tipo de estado | Qué es | Dónde vive | Ejemplo |
|---|---|---|---|
| **De negocio** | Productos, misiones, aprobaciones, releases, eventos, auditoría | El plano de control, en PostgreSQL | M-0001 está en `awaiting_approval` |
| **De ejecución** | En qué paso va cada misión, qué falta por reintentar, qué señal se espera | El orquestador, en su historia de eventos | La ejecución de M-0001 espera la aprobación de Lucía |
| **De código** | El código del producto, sus ramas, sus pull requests | Git | La rama `mission/M-0001` con tres commits |
| **De artefactos** | Archivos producidos, identificados por su huella | El almacén de artefactos | `sha256:3f9a7c21e0b4` |

*Diagrama: **Un dueño para cada estado.** Cuatro almacenes (cilindros): PostgreSQL con el estado de negocio, la historia de Temporal con el estado de ejecución, Git con el código y el almacén de artefactos con los archivos por huella. Debajo de cada uno, qué ocurre si se pierde: sin PostgreSQL se pierde el inventario de productos y misiones; sin la historia, las misiones en curso no se pueden reanudar; sin Git se pierde el código; sin artefactos se puede reconstruir desde Git, pero no con la misma huella garantizada. Por eso cada uno tiene su copia de respaldo, y por eso ninguno guarda lo que es del otro.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/03-arquitectura-de-referencia.html#03-diagrama-3))

¿Por qué no guardar todo en un solo lugar? Porque cada almacén es bueno para algo distinto. PostgreSQL responde preguntas de negocio («¿qué misiones del producto están abiertas?») con consultas y transacciones. El orquestador guarda cada paso de una ejecución en orden para poder repetirlo y retomarlo, pero no sirve para consultar el negocio. Git guarda versiones de archivos con historia y fusiones; una base de datos no. Mezclarlos produce lo peor de cada uno.

De este reparto sale una regla práctica: el plano de control **no sabe en qué paso va una misión**, solo su estado (`running`); el orquestador **no sabe quién es el dueño del producto**, solo recibe lo que necesita; y el código nunca se copia a la base de datos, solo se guarda su commit. Cuando una pieza necesita un dato que es de otra, se lo pide.

> **En la práctica.** El síntoma clásico de este error es una misión que «dice» `running` en el panel y no tiene ninguna ejecución viva, porque el estado de negocio y el de ejecución se actualizan en dos sitios y uno se quedó atrás. Un diseño con un solo dueño por dato se defiende con dos prácticas: el orquestador es la fuente de verdad de lo que pasa en una ejecución, y el plano de control **reconcilia** su estado con eventos que el orquestador emite, nunca al revés.

## El viaje de una misión en diez pasos

Ya tenemos las piezas. Ahora sigamos a **M-0001** desde que Joaquín la pide hasta que el sitio queda en línea. Es el viaje más completo que hace la fábrica; las demás misiones son variantes de él.

1. **La petición.** Gaspar, a pedido de Joaquín, escribe en la interfaz `factory run static-web --request "Construye el sitio corporativo de la clínica"`. La CLI arma una llamada HTTP, el formato estándar con que los programas se piden cosas por la red.
2. **El plano de control la recibe.** Autentica, valida la forma de lo pedido, revisa la clave de idempotencia (un código que impide procesar dos veces un pedido repetido) y, **en una sola transacción** (un grupo de cambios que se guardan todos o ninguno), guarda la misión M-0001 en estado `queued` junto con un evento de inicio. Responde de inmediato `202 Accepted` con el identificador: el trabajo seguirá después de la respuesta.
3. **Se despacha a la orquestación.** Un proceso lee el evento guardado y le pide al orquestador que inicie el workflow `create@0.1.0` (la receta de pasos del capítulo 2) con un identificador determinista, `mission-M-0001`. La misión pasa a `running`.
4. **El analista de producto escribe la especificación.** Un worker lanza `product-analyst` en un sandbox. El agente pide un modelo a la puerta (alias `general-default`), lee el contexto del producto y entrega `spec.json`, un artefacto con huella.
5. **Una persona aprueba el alcance.** El workflow se detiene y espera una señal. La misión pasa a `awaiting_approval`. Lucía Paredes ve la especificación, aprueba **esa huella** y la misión continúa.
6. **Se diseña y se construye.** El diseñador y `static-web-developer` trabajan en una rama aislada (`mission/M-0001`) dentro de un sandbox, con las herramientas que la puerta les permite. Cada commit queda en Git. Si una tarea falla, el orquestador la reintenta (hasta tres veces).
7. **Revisión independiente.** `qa-reviewer`, que no escribió el código, lo construye, lo prueba y revisa accesibilidad y enlaces. Si encuentra fallos, la tarea vuelve al desarrollador; si no, produce un informe. En M-0001 la primera vuelta rechaza un enlace interno roto (`/horario`), el desarrollador lo corrige en su segundo intento y la segunda vuelta aprueba.
8. **Pull request, merge y construcción.** La fábrica abre un pull request, un servicio determinista lo fusiona (*merge*: unir los cambios de la rama al código principal) según la política y construye el sitio de forma reproducible. El resultado es un artefacto con huella.
9. **Staging y aprobación de producción.** El motor de releases publica el artefacto en *staging* (el entorno de pruebas previo a producción, `127.0.0.1:8081`) y corre comprobaciones de humo. La misión vuelve a esperar: Lucía aprueba el paso a producción.
10. **Producción y release.** El **mismo artefacto**, sin reconstruirlo, se promueve a producción. Si las comprobaciones pasan, se registra el release `r-0001`, el despliegue queda `healthy`, la misión termina `succeeded` y el producto pasa a `active`.

Mientras todo esto ocurre, la capa transversal anota cada paso: quién actuó, qué recurso tocó, cuánto costó cada llamada a un modelo.

*Diagrama: **El viaje de M-0001 en diez pasos.** Seis participantes arriba (interfaz, plano de control, orquestador, agentes con sus puertas, Git y entrega) y el tiempo hacia abajo. Las flechas numeradas son los diez pasos; las dos pausas con una persona (pasos 5 y 9) son los mensajes que llegan desde Lucía, y entre ellos la misión espera sin correr ni gastar. A la derecha, el estado de la misión después de cada paso.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/03-arquitectura-de-referencia.html#03-diagrama-4))

Recórrelo en el laboratorio: cada paso enciende la capa que actúa y dice qué lee y qué escribe, y los cuatro almacenes se llenan a medida que avanza la misión.

> **Laboratorio interactivo: Lanza una misión y síguela capa por capa, con lo que cada componente lee y escribe**
>
> Avanza paso a paso con «Siguiente» o «Reproducir». En cada paso se enciende la capa que actúa; abajo, los cuatro almacenes muestran qué se escribió en cada uno. Fíjate en las dos esperas por aprobación y en qué almacén cambia en cada paso.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/03-arquitectura-de-referencia.html#03-lab-1

Una virtud de este recorrido es que **separa quién decide de quién ejecuta**. Las personas aparecen solo en los pasos 1, 5 y 9. Los agentes aparecen en 4, 6 y 7, siempre dentro de un sandbox. Y en el resto trabajan servicios deterministas: el plano de control, el despachador, el merge, la construcción y el motor de releases. Si todo el viaje dependiera de agentes, no habría nada en qué apoyarse cuando algo salga mal.

¿Y si algo se detiene? Esa es la pregunta del segundo laboratorio. Apaga componentes y mira en qué paso se corta el viaje, y qué estado queda guardado.

> **Laboratorio interactivo: Apaga un componente y mira qué parte del viaje se detiene y qué estado se conserva**
>
> Marca los componentes que quieres apagar. El viaje avanza hasta el primer paso que necesita uno apagado y se detiene ahí. Abajo se explica qué se conserva y qué ocurre al volver a encender. Prueba apagar el orquestador, la puerta a los modelos y el plano de control, uno por uno.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/03-arquitectura-de-referencia.html#03-lab-2

## Construir o integrar: código abierto para lo genérico, código propio para lo que diferencia

Con un mapa de seis capas, la tentación es escribir cada caja. Es el error más caro. La pregunta que se hace para cada pieza es doble: **¿es genérica?** (todas las fábricas la necesitan igual) y **¿nos diferencia?** (es lo que hace que nuestra fábrica sea buena).

Lo **genérico** se integra: una base de datos, un orquestador, un proxy de modelos, un servidor de Git, un comprobador de enlaces. Ya existen, están probadas por miles de usuarios y mejorarlas no hace mejor a la fábrica. Lo que **diferencia** se escribe: el modelo de dominio, el plano de control, los registros de agentes y skills, los workflows y las puertas de calidad compuestas para cada línea. Ahí está lo que una fábrica sabe y otra no, y es donde conviene invertir.

| Pieza | Opción del mercado | Decisión |
|---|---|---|
| La API y la CLI de la fábrica | TypeScript con Fastify | **Propio** |
| Datos de negocio | PostgreSQL | Integrar |
| Flujos que sobreviven a caídas | Temporal con su SDK (el kit para usarlo desde TypeScript) | Integrar |
| Salida hacia los modelos | LiteLLM como proxy (un intermediario que recibe las llamadas y las reenvía) | Integrar |
| El agente que escribe código | OpenCode, detrás de un adaptador escrito por nosotros | Integrar |
| Modelos en servidores propios | vLLM | Diferir |
| Catálogo de agentes y skills | Archivos YAML y Markdown en Git, con un registro nuestro | **Propio** |
| Acciones que puede pedir el agente | MCP (un protocolo estándar para dar herramientas a un modelo) y adaptadores con tipos | Integrar y extender |
| Código e incidencias | Gitea | Integrar |
| Revisión de calidad | Playwright, axe-core, Lighthouse y un comprobador de enlaces | Integrar |
| Actualizaciones y vulnerabilidades | Renovate para las primeras; Trivy y Semgrep para las segundas | Integrar |
| Ver qué ocurre por dentro | OpenTelemetry y Langfuse | Integrar |
| Usuarios, claves y reglas de acceso | Keycloak, OpenBao y OPA | Diferir (primero, reglas simples escritas a mano) |
| Panel web para administrar | React | Diferir hasta que el motor funcione |

Esta tabla es el punto de partida de un diseño, no una auditoría. Los productos son **candidatos del mercado**, presentados como ejemplos; antes de usar uno hay que fijar su versión y verificar su interfaz, su licencia y sus dependencias en la documentación oficial. Y «diferir» no significa «nunca»: significa que se empieza con algo más simple (por ejemplo, reglas de permisos escritas en el propio código) y se incorpora la herramienta cuando el uso lo justifique, como la identidad y la gestión de secretos cuando haya varios usuarios.

*Diagrama: **Una matriz para decidir: construir, integrar o diferir.** Dos ejes: si la pieza es genérica o es lo que diferencia a la fábrica, y si hace falta ahora o puede esperar. Arriba a la izquierda (genérica y necesaria ahora) se integra: PostgreSQL, Temporal, LiteLLM, Gitea. Arriba a la derecha (diferencia y necesaria ahora) se construye: plano de control, registros, workflows. Abajo (puede esperar) se difiere: vLLM, identidad, secretos, políticas, portal.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/03-arquitectura-de-referencia.html#03-diagrama-5))

Hay una trampa conocida del código abierto «primero»: no asumir que todas las herramientas de un agente respetan automáticamente tus controles. Un agente de código integrado trae sus propias herramientas de archivos y de terminal; si se le deja solo, puede saltarse la puerta de herramientas. La defensa no es confiar en que la respete, es **restringirlo desde afuera**: con el sandbox y con adaptadores que filtren lo que puede pedir. Integrar es elegir bien, no delegar la seguridad.

## Decisiones de arquitectura escritas: los ADR

Cuando se integra o se construye, se toma una decisión, y dentro de seis meses nadie recordará por qué. Un **ADR** (*Architecture Decision Record*, registro de decisión de arquitectura) es un documento corto, de una página, que anota **una decisión**: qué se decidió, por qué y a qué costo. Es una idea de Michael Nygard, y la práctica común es guardarlos como archivos de Markdown dentro del repositorio, numerados, en `docs/adr/`.

Un ADR útil tiene cinco partes:

- **Título y número:** `ADR-0001: Usar Temporal para orquestar las misiones`.
- **Estado:** propuesta, aceptada, rechazada o sustituida por otro ADR.
- **Contexto:** el problema y las fuerzas en juego, sin adelantar la respuesta.
- **Decisión:** lo que se hará, en una frase directa.
- **Consecuencias:** lo bueno y lo malo que trae, incluidas las alternativas que se descartaron.

> **Imagínalo así.** Una libreta de bitácora de obra. El arquitecto no anota cada ladrillo, pero sí «se cambió la viga de madera por una de acero porque el tramo era más largo; costó más y se avisó al dueño». Años después, cuando alguien pregunta por qué esa viga es distinta, la respuesta está en la bitácora, no en la memoria de nadie.

*Diagrama: **Anatomía de un ADR.** A la izquierda, el ADR-0001 de Código Ejemplo con sus cinco partes en colores: título, estado, contexto, decisión y consecuencias. A la derecha, el ciclo de vida del estado: una propuesta pasa a aceptada o rechazada; una aceptada puede quedar sustituida por un ADR posterior, que la enlaza. Los ADR no se borran ni se reescriben: se sustituyen, y su historia queda en Git.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/03-arquitectura-de-referencia.html#03-diagrama-6))

Un ADR **no se borra ni se reescribe** cuando cambia la realidad: se escribe otro que lo sustituye y se cambia el estado del primero. Así queda la historia de cómo pensó el equipo. Y como viven en Git junto al código, se revisan con pull requests, igual que el resto.

### Práctica (en la terminal): Escribe tu primer ADR en Markdown y versiónalo con Git

Vas a crear un repositorio con dos ADR y a ver cómo Git guarda su historia. Necesitas Git instalado. Si Git te pide tu nombre y tu correo la primera vez que confirmes un cambio, configúralos con `git config --global user.name` y `git config --global user.email`.

```
mkdir fabrica-practicas
cd fabrica-practicas
mkdir cap03
cd cap03
mkdir software-factory
cd software-factory
git init
mkdir docs
mkdir docs/adr
```

Con tu editor, crea el archivo `docs/adr/0001-temporal-para-orquestar.md` con este contenido:

```
# ADR-0001: Usar Temporal para orquestar las misiones

- Estado: aceptada
- Fecha: 2026-12-14
- Responsable: Gaspar Rebolledo

## Contexto
Una misión puede durar horas y esperar días la aprobación de una persona. Si el proceso que la coordina se reinicia, la misión no puede perderse ni repetir su efecto (un pull request, un release).

## Decisión
Se usará Temporal como orquestador persistente. El plano de control guarda el estado de negocio; Temporal guarda el estado de ejecución.

## Consecuencias
- Bueno: las misiones se reanudan tras una caída y las aprobaciones pueden esperar días.
- Costo: un servicio más que aprender y operar; el código de los workflows debe ser determinista.
- Alternativas descartadas: una cola de trabajos con estado en PostgreSQL (habría que programar a mano la reanudación) y un script secuencial (no sobrevive a un reinicio).
```

```
git add docs/adr
git commit -m "ADR-0001: usar Temporal para orquestar las misiones"
```

Ahora crea `docs/adr/0002-postgresql-para-el-negocio.md`, con la misma estructura: la decisión de guardar el estado de negocio (productos, misiones, aprobaciones) en PostgreSQL, el contexto (consultas y transacciones) y al menos una alternativa descartada. Luego:

```
git add docs/adr
git commit -m "ADR-0002: usar PostgreSQL para el estado de negocio"
git log --oneline
```

Ahora cambia de opinión. Edita el ADR-0001 y reemplaza la línea `- Estado: aceptada` por `- Estado: sustituida por ADR-0003`, sin tocar nada más. Después escribe un `0003` corto que explique la nueva decisión, y confirma los dos cambios:

```
git add docs/adr
git commit -m "ADR-0003: sustituye al ADR-0001"
git log --oneline
git log -p -- docs/adr/0001-temporal-para-orquestar.md
```

**Qué observar:** el ADR-0001 sigue existiendo y conserva su contexto y sus consecuencias; solo cambió su estado, y `git log -p` muestra exactamente qué línea cambió y cuándo. La historia de la decisión queda junto al código, sin una wiki aparte que se desactualice. Compara tus ADR con las cinco partes de la figura.

## Los tres principios: centrado en el producto, código abierto primero y listo para agentes

Todo lo anterior se resume en tres principios. Sirven como filtro: cada pieza nueva que alguien proponga debe pasarlos, y un cambio que los rompa pide un ADR.

**1. Centrado en el producto.** La unidad que permanece es el producto, no el proyecto ni el repositorio. La fábrica tiene que poder **incorporar un producto que ya existe**, conservar su tecnología y mantenerlo después. Esto explica por qué la entrada `onboard` existe desde la primera versión y por qué el estado de producto es más importante que el de la misión. Una fábrica que solo sabe crear cosas nuevas se queda a mitad de camino: lo difícil, y lo que más pagan los clientes, es mantener lo que ya existe.

**2. Código abierto primero.** Para toda pieza genérica se busca primero una herramienta abierta y madura, con licencia y comunidad verificables, y se escribe código propio solo donde está la diferencia. Esto reduce el costo y, sobre todo, evita quedar atado a un proveedor: la puerta a los modelos y los adaptadores existen para que el cambio de una pieza no cueste una reescritura.

**3. Listo para agentes** (*agent-ready*). La plataforma se diseña sabiendo que sus usuarios serán, cada vez más, agentes. Eso pide cosas concretas: contratos escritos y versionados con esquemas que se pueden validar; una API con errores que dicen qué corregir; una CLI con salida legible por máquinas, y conocimiento del proyecto (ADR, perfil del producto, convenciones) **en el repositorio**, no en la cabeza de alguien. La misma disciplina que ayuda a un agente ayuda a una persona nueva en el equipo. Y hay una consecuencia para el futuro: una fábrica que está lista para agentes puede, con revisión externa y permisos acotados, usar agentes para mejorar su propio código, sin dejar que se otorguen más privilegios por su cuenta.

**La pieza de la fábrica:** Una arquitectura en capas con un dueño para cada estado.

### Pruébate

- **¿Cuáles son las seis capas de la fábrica y cuál es la regla entre ellas?**
  Respuesta: Interfaz, plano de control, orquestación, ejecución de agentes, entrega de software y servicios transversales. Una capa solo habla con la de al lado, y los servicios transversales (identidad, auditoría, costos) los usan todas.
- **¿Qué estado guarda el plano de control, cuál el orquestador y cuál Git?**
  Respuesta: El plano de control guarda el estado de negocio (productos, misiones, aprobaciones, releases) en PostgreSQL; el orquestador, el estado de ejecución (en qué paso va cada misión); Git, el código con sus ramas y pull requests.
- **¿Por qué ningún agente llama a un proveedor de modelos ni a Git directamente?**
  Respuesta: Porque la puerta a los modelos y la puerta de herramientas son los puntos donde se aplican alias, presupuestos, permisos y registros. Un agente que las saltara dejaría acciones sin control ni auditoría y se podría engañar para hacer daño.
- **En el viaje de M-0001, ¿en qué pasos intervienen personas y por qué solo ahí?**
  Respuesta: En la petición (1), en la aprobación del alcance (5) y en la aprobación de producción (9). Son las decisiones que importan; el resto lo hacen agentes en sandboxes o servicios deterministas.
- **¿Cómo decides si una pieza se construye o se integra?**
  Respuesta: Si es genérica (todas las fábricas la necesitan igual) se integra una herramienta abierta y madura. Si es lo que diferencia a la fábrica (modelo de dominio, plano de control, registros, workflows) se construye. Lo que puede esperar se difiere con una versión simple.
- **¿Por qué un ADR no se reescribe cuando cambia la decisión?**
  Respuesta: Porque su valor es conservar cómo y por qué se pensó. Se escribe un ADR nuevo que lo sustituye y se cambia el estado del primero; Git guarda el historial.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el patrón «plano de control y plano de datos» y en qué otros sistemas aparece?
   Pista: busca «control plane vs data plane».
2. ¿Qué es el modelo C4 para dibujar arquitecturas y cuáles son sus cuatro niveles?
   Pista: busca «C4 model Simon Brown».
3. ¿Qué licencias de código abierto permiten usar una herramienta dentro de un producto comercial y cuáles lo restringen?
   Pista: busca «MIT Apache GPL AGPL differences».
4. ¿Qué significa que un workflow sea «determinista» y por qué importa para poder reanudarlo?
   Pista: busca «Temporal deterministic workflow».
5. ¿Qué es la arquitectura hexagonal (puertos y adaptadores) y qué relación tiene con un adaptador de runtime reemplazable?
   Pista: busca «hexagonal architecture ports and adapters».

### Para saber más

- [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) · artículo original de Michael Nygard, en inglés
- [Architectural Decision Records](https://adr.github.io) · sitio con plantillas y herramientas, en inglés
- [The C4 model for visualising software architecture](https://c4model.com) · sitio de referencia, en inglés
- [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) · artículo, en inglés
