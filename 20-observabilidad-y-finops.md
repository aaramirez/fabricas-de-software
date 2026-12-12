---
titulo: "Observabilidad, auditoría y FinOps"
curso: "Fábricas de software"
posicion: "Capítulo 20 de 26"
url: https://aaramirez.github.io/fabricas-de-software/20-observabilidad-y-finops.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Observabilidad, auditoría y FinOps

*Una misión toca decenas de piezas: un flujo de trabajo, cuatro agentes, un modelo detrás de una puerta, un sandbox (un entorno aislado de ejecución), un repositorio y un despliegue. Este capítulo le da a cada misión una traza que une todo eso, un registro de auditoría que dice quién hizo qué, un presupuesto que corta el gasto a tiempo (lo que se llama FinOps: gestionar con datos el costo de la nube y de los modelos) y copias de seguridad que se han restaurado de verdad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/20-observabilidad-y-finops.html.

## Trazas con OpenTelemetry: de la misión a cada llamada

El lunes, Joaquín Ferrer escribe a Gaspar Rebolledo: «la misión M-0001 tardó 52 minutos en llegar a staging (el entorno de prueba previo a producción) y la de ayer, 31. ¿Qué pasó?». Gaspar abre el plano de control y ve el estado de la misión: `succeeded`. Ve el costo total. No ve **dónde** se fue el tiempo. ¿Esperó al modelo? ¿Corrió una instalación de dependencias lenta? ¿Una puerta de calidad (*gate*) falló y el agente reintentó? Sin una traza, la respuesta es una conjetura.

> **Imagínalo así.** Piensa en el seguimiento de un paquete por correo. No te basta saber que «llegó»: quieres ver cada escala, cuánto esperó en cada una y quién lo tuvo en sus manos. Una **traza** (*trace*) es ese seguimiento para una misión: una línea de tiempo con todas sus escalas.

**OpenTelemetry** (abreviado OTel) es el estándar abierto para producir y enviar señales de observabilidad: **trazas** (*traces*), métricas y registros. La observabilidad en general, con las tres señales y sus paneles, está en el curso DevOps: [el capítulo de observabilidad de DevOps](https://aaramirez.github.io/devops/09-observabilidad.html). Aquí solo hace falta el vocabulario de las trazas:

- Un **tramo** (*span*) es una operación con inicio, fin y atributos: «llamar al modelo», «correr `astro build`», «esperar la aprobación».
- Los tramos se anidan: un tramo tiene un **padre** (*parent*). El tramo raíz es la misión; sus hijos son las tareas; los hijos de una tarea son las llamadas al modelo y a las herramientas.
- Todos los tramos de una misión comparten el mismo **identificador de traza** (*trace id*). Con ese número se juntan, en cualquier sistema, las piezas dispersas de una misma misión.

En la fábrica, la regla es simple: **una misión, una traza**. Cuando el plano de control crea la misión `M-0001`, genera su `trace_id` y lo guarda en la fila de la misión. El flujo de trabajo, el *worker* (el proceso que ejecuta los pasos del flujo), el *runtime* del agente (el entorno donde corre) y la puerta de modelos reciben ese identificador y cada uno abre sus tramos como hijos. Si la traza se pierde en una frontera, la investigación se corta ahí.

*Diagrama: **La traza de una misión, tramo a tramo.** Arriba, el tramo raíz `mision M-0001` con su `trace_id`. Debajo, una columna por tarea: `product-analyst`, `designer`, `static-web-developer` y `qa-reviewer`. Cada tarea contiene sus llamadas al modelo (en azul) y a herramientas (en verde). El desarrollador tiene dos intentos y, entre ellos, QA hace su primera vuelta: el gate de enlaces internos falla (en rojo ladrillo) y QA rechaza por el enlace `/horario`; tras el segundo intento, QA aprueba en su segunda vuelta. La espera de la aprobación humana (en verde azulado) es un tramo más, sin costo. La figura resume los tramos principales y una línea al pie da el orden. Todo lo que se une con la misma traza se puede consultar con un solo identificador.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/20-observabilidad-y-finops.html#20-diagrama-1))

¿Qué lleva cada tramo? Además de su duración, **atributos**: pares clave-valor que responden preguntas después. La convención de OpenTelemetry para modelos de lenguaje (las *GenAI semantic conventions*) define nombres comunes: `gen_ai.operation.name` para el tipo de operación (por ejemplo `chat`), `gen_ai.provider.name` para el proveedor (antes se llamaba `gen_ai.system`), `gen_ai.request.model` para el modelo y `gen_ai.usage.input_tokens` y `gen_ai.usage.output_tokens` para los tokens. También da nombre al tramo: la operación y el modelo, como `chat coding-default`; aquí lo abreviamos como `llm.llamada`. Esa convención está todavía en evolución: verifica sus nombres en la documentación vigente antes de fijarlos. Los atributos propios de la fábrica conviene prefijarlos, por ejemplo `factory.mission_id`, `factory.product_id`, `factory.agent` y `factory.cost_usd`.

Dos reglas evitan problemas:

1. **Nada secreto en los atributos.** Una traza viaja a otros sistemas y la ven más personas que el agente. Se registran identificadores, tamaños y nombres de herramientas; no se registran claves, ni el contenido completo de un prompt si puede traer datos del cliente. El curso Aplicaciones con IA lo trata a fondo, en [su capítulo de observabilidad](https://aaramirez.github.io/aplicaciones-con-ia/17-observabilidad.html).
2. **El identificador de traza no es la identidad.** Sirve para correlacionar, no para autorizar. Quién es quién lo dicen las identidades del capítulo 19.

El código que instrumenta una pieza es corto. Este fragmento abre un tramo por llamada al modelo y le pone los atributos de la convención:

```
def llamar_modelo(alias, tokens_in, tokens_out):
    with tracer.start_as_current_span("llm.llamada") as tramo:
        respuesta = puerta.completar(alias, ...)       # la llamada de verdad
        tramo.set_attribute("gen_ai.request.model", alias)
        tramo.set_attribute("gen_ai.usage.input_tokens", tokens_in)
        tramo.set_attribute("gen_ai.usage.output_tokens", tokens_out)
```

Cada tramo llega a un **colector** (*collector*), un proceso que recibe las señales por el protocolo OTLP (*OpenTelemetry Protocol*, el formato común en que viajan las señales), las procesa y las manda a uno o varios destinos. Así la fábrica cambia de destino sin tocar el código de las piezas. Abre una misión y recórrela por dentro.

> **Laboratorio interactivo: La traza de una misión: abre cada tramo y mira duración, modelo y costo**
>
> Elige cómo ver la traza de M-0001: por tipo de tramo, por agente o por costo. Haz clic en un tramo para abrir sus atributos. Oculta las herramientas para quedarte con las llamadas al modelo. Busca en qué tramo se fue más tiempo y en cuál se fue más dinero: no siempre es el mismo.
>
> Simulación con la misión M-0001, del lunes 1-2-2027 de las 09:10 a las 10:02, cuando el staging queda healthy. La aprobación a producción (15:40) queda fuera de la escala. Precios simulados: coding-default 3,00 / 15,00 USD y general-default 0,50 / 2,00 USD por millón de tokens (entrada / salida). La figura del capítulo resume los tramos principales; aquí están todos. Trace id de ejemplo: 4bf92f3577b34da6a3ce929d0e0e4736. El alcance se aprueba a las 09:25; QA rechaza en su primera vuelta por el gate de enlaces internos y el desarrollador hace un segundo intento.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/20-observabilidad-y-finops.html#20-lab-1

### Práctica (en la terminal): Instrumenta un script de Python con OpenTelemetry y mira los tramos en la consola

Vas a simular una misión (la `M-0002`, agregar la sección de Vacunación) con tres llamadas a modelos y a mirar sus tramos en la consola. No usa la red ni claves. Necesitas Python 3.10 o más nuevo. Prepara la carpeta de trabajo y el entorno virtual:

```
# Windows
mkdir fabrica-practicas\cap20
cd fabrica-practicas\cap20
python -m venv .venv
.venv\Scripts\python -m pip install opentelemetry-sdk

# macOS y Linux
mkdir -p fabrica-practicas/cap20
cd fabrica-practicas/cap20
python3 -m venv .venv
.venv/bin/python -m pip install opentelemetry-sdk
```

Crea un archivo `traza_mision.py` con este contenido:

```
# traza_mision.py: una misión simulada con trazas de OpenTelemetry en la consola
import time
from opentelemetry import trace
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor, ConsoleSpanExporter

proveedor = TracerProvider(resource=Resource.create({"service.name": "fabrica-worker"}))
proveedor.add_span_processor(BatchSpanProcessor(ConsoleSpanExporter()))
trace.set_tracer_provider(proveedor)
tracer = trace.get_tracer("fabrica.mision")

def llamar_modelo(alias, tokens_in, tokens_out, segundos):
    with tracer.start_as_current_span("llm.llamada") as tramo:
        time.sleep(segundos)  # simula la espera al modelo
        tramo.set_attribute("gen_ai.request.model", alias)
        tramo.set_attribute("gen_ai.usage.input_tokens", tokens_in)
        tramo.set_attribute("gen_ai.usage.output_tokens", tokens_out)

with tracer.start_as_current_span("mision M-0002") as raiz:
    raiz.set_attribute("mision.id", "M-0002")
    raiz.set_attribute("mision.tipo", "update")
    raiz.set_attribute("producto.id", "sitio-clinica")
    with tracer.start_as_current_span("tarea static-web-developer"):
        llamar_modelo("coding-default", 9200, 1800, 0.30)
        llamar_modelo("coding-default", 11400, 900, 0.20)
    with tracer.start_as_current_span("tarea qa-reviewer"):
        llamar_modelo("general-default", 6100, 700, 0.10)

proveedor.shutdown()
```

Córrelo:

```
# Windows
.venv\Scripts\python traza_mision.py

# macOS y Linux
.venv/bin/python traza_mision.py
```

1. La consola imprime un bloque JSON por tramo. Cuenta cuántos hay: deberían ser seis.
2. Mira el orden en que salen: los tramos se imprimen **al cerrarse**, así que los hijos aparecen antes que sus padres y la misión sale al final.
3. Compara los `trace_id` de todos los bloques y los `parent_id` de las tres llamadas al modelo. ¿Cuál es el tramo con `parent_id` igual a `null`?
4. Resta `start_time` a `end_time` en el tramo de `tarea static-web-developer` y compara con la suma de sus dos llamadas.
5. Cambia `tarea qa-reviewer` para que `llamar_modelo` se invoque dos veces y vuelve a correrlo.

**Qué observar:** los seis tramos comparten un solo `trace_id`, y el árbol se reconstruye con `parent_id`: nada más hace falta para saber qué contiene qué. La tarea dura un poco más que la suma de sus llamadas porque incluye el tiempo entre una y otra. Los números de `trace_id` y `span_id` cambian en cada corrida.

## Langfuse para las llamadas a modelos y sus costos

Una traza genérica sabe cuánto tarda un tramo. Para una llamada a un modelo se quiere más: qué modelo respondió, cuántos tokens entraron y salieron, cuánto costó y, si hace falta, el texto enviado y recibido. **Langfuse** es un ejemplo del mercado de una plataforma de observabilidad para aplicaciones con modelos de lenguaje: de código abierto, con servicio en la nube y con instalación propia. Su modelo de datos coincide con el de la fábrica: una **traza** agrupa **observaciones** (*observations*), que pueden ser tramos, **generaciones** (*generations*, las llamadas a un modelo) y eventos, y varias trazas pueden agruparse en una **sesión** (*session*). Su documentación del modelo de datos está en [su modelo de datos](https://langfuse.com/docs/observability/data-model).

¿Por qué no basta con la traza genérica? Porque la pantalla de una herramienta pensada para modelos ya sabe leer una generación: muestra la entrada y la salida, suma tokens y calcula el costo con una tabla de precios por modelo. Esa tabla (precio por millón de tokens de entrada y de salida) es lo que convierte tokens en dinero. En la fábrica, el costo de una llamada se calcula así:

`costo = tokens de entrada × precio de entrada + tokens de salida × precio de salida`

Los precios de ejemplo de este capítulo son **simulados** y están en esta tabla. Ningún proveedor real es «el» de la fábrica:

| Alias | Entrada (USD por millón de tokens) | Salida (USD por millón de tokens) |
|---|---|---|
| `coding-default` | 3,00 | 15,00 |
| `general-default` | 0,50 | 2,00 |

Con esos precios, una llamada del desarrollador con 120.000 tokens de entrada y 14.000 de salida cuesta 120.000 × 3,00 / 1.000.000 + 14.000 × 15,00 / 1.000.000 = 0,36 + 0,21 = **0,57 USD**.

¿Quién manda los datos a Langfuse? No cada agente. La puerta de modelos del capítulo 5 ve **todas** las llamadas, así que es el lugar natural: LiteLLM, que usamos como ejemplo de puerta, puede enviar cada llamada a Langfuse y a OpenTelemetry con sus *callbacks* de registro (ganchos que se ejecutan en cada llamada; [documentación de registro](https://docs.litellm.ai/docs/proxy/logging)). La puerta etiqueta cada llamada con la misión y el agente (`mission_id`, `agent`), y Langfuse permite entonces filtrar «todas las llamadas de M-0001» o «todo lo que gastó `qa-reviewer` esta semana».

> **En la práctica.** Langfuse instalado por tu cuenta no es un solo programa: necesita una base transaccional (PostgreSQL), una base analítica (ClickHouse, pensada para consultar grandes volúmenes de datos), una cola (Redis o Valkey, almacenes en memoria que se usan como cola) y almacenamiento de objetos, y su documentación recomienda Kubernetes para producción y reserva la instalación con contenedores para pruebas locales. Si la fábrica es de un equipo pequeño, es razonable empezar con el servicio en la nube de Langfuse o con las trazas y la tabla de costos de la propia fábrica, y pasar a la instalación propia cuando los datos no puedan salir de la empresa. Es una decisión de operación; la práctica de este capítulo no la necesita. Los detalles: [la guía de instalación propia](https://langfuse.com/self-hosting).

La observabilidad de una aplicación con modelos en general (qué registrar, latencias, KPIs, datos personales) es del curso Aplicaciones con IA, en [su capítulo de observabilidad](https://aaramirez.github.io/aplicaciones-con-ia/17-observabilidad.html). Lo que aquí se agrega es el ángulo de la fábrica: **el costo se cuenta por misión**, no por usuario ni por conversación.

## El evento de auditoría: actor, acción, recurso, resultado y traza

La traza dice qué pasó y cuánto tardó. No es una prueba. Una traza se muestrea, se recorta y se borra a las pocas semanas. Para responder «¿quién aprobó el paso a producción de `r-0002`?» hace falta otra cosa: un registro que no se altera y que no se muestrea. Es el **registro de auditoría** (*audit log*), y cada línea es un **evento de auditoría** (*audit event*).

El diseño de la fábrica fija sus campos mínimos: **actor, acción, recurso, resultado, traza y fecha**. Cada uno responde una pregunta:

| Campo | Pregunta | Ejemplo |
|---|---|---|
| `actor` | ¿Quién? La identidad verificada (humana, de agente o de servicio, del capítulo 19) | `human:lucia.paredes` |
| `action` | ¿Qué intentó hacer? | `approve_production` |
| `resource` | ¿Sobre qué? | `mission:M-0002 release:r-0002` |
| `result` | ¿Qué pasó? Permitido, denegado o con error | `allowed` |
| `trace_id` | ¿Dónde encuentro todo el contexto? | `4bf92f3577b34da6a3ce929d0e0e4736` |
| `at` | ¿Cuándo? Con zona horaria | `2027-02-08T10:42:07-05:00` |

```
{
  "actor": "human:lucia.paredes",
  "action": "approve_production",
  "resource": {"mission": "M-0002", "release": "r-0002",
               "artifact": "sha256:8c15d9e4a720"},
  "result": "allowed",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "at": "2027-02-08T10:42:07-05:00"
}
```

Mira el `artifact`: el evento no dice solo «aprobó M-0002», dice **qué huella aprobó**. Si después alguien cambia el artefacto, la aprobación ya no corresponde a lo que se publicó. Es la «aprobación atada a la huella» del capítulo 19.

Dos detalles distinguen un buen registro de auditoría de una traza decorada:

- **Se registran también las negativas.** El evento más valioso suele ser el de lo que **no** se permitió: `static-web-developer` pidió leer un secreto y la política dijo `denied`. Un registro que solo guarda éxitos no sirve para investigar un intento.
- **El actor sale de la credencial, no de lo que el agente declara.** El diseño de la fábrica lo exige: la identidad se deriva de la credencial de servicio verificada. Un agente no puede escribir «actor: Lucía» en su propio evento.

Cómo se hace un libro de auditoría que no se pueda alterar (encadenado con huellas, solo se agrega, retención) es tema del curso Cómo construir un arnés: [el capítulo de registros y auditoría](https://aaramirez.github.io/arneses/11-registros-y-auditoria.html). La fábrica lo usa tal cual y agrega un vínculo: el `trace_id`. Así se pasa del evento («Lucía aprobó») a la traza (todo lo que la misión hizo hasta ese momento), y de la traza a las llamadas de la puerta.

*Diagrama: **Una señal, tres destinos.** A la izquierda, las piezas de la fábrica que emiten señales: el plano de control, el worker de Temporal, el runtime del agente y la puerta de modelos. Todas mandan sus tramos al colector de OpenTelemetry (centro). A la derecha, tres destinos con propósitos distintos: el almacén de trazas para investigar tiempos, Langfuse para llamadas a modelos y costos, y el registro de auditoría, que **no pasa por el muestreo** y se escribe en la base de la fábrica en la misma transacción que el cambio. El `trace_id` es el hilo que une los tres.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/20-observabilidad-y-finops.html#20-diagrama-2))

Observa un detalle de la figura: el evento de auditoría se escribe **en la misma transacción** que el cambio que describe. Si el cambio se guarda y el evento falla, o al revés, hay una mentira en alguno de los dos registros. Es el mismo patrón de *outbox* («bandeja de salida»: el evento se anota en la misma transacción que el cambio y otro proceso lo reparte después) del plano de control del capítulo 6.

## Presupuestos por misión, límites de tokens y tiempo

Medir el gasto después no alcanza: una misión con un bucle puede gastar en una hora lo que debía costar en una semana. La fábrica pone **límites que cortan antes**. El diseño fija tres, y se declaran al crear la misión:

- **Presupuesto en dólares** (`budgetUsd`): el máximo que la misión puede gastar en modelos. Para `sitio-clinica` es de **5 USD**, el mismo tope que el agente desarrollador.
- **Límite de tiempo**: el desarrollador tiene **900 segundos** por tarea.
- **Máximo de reintentos**: el desarrollador tiene **3 intentos** por tarea.

Cada límite se hace cumplir en un lugar distinto, y eso importa:

| Límite | Quién lo cumple | Qué pasa al pasarse |
|---|---|---|
| Dólares | La puerta de modelos: cada misión tiene su propia llave con un presupuesto, y la puerta rechaza la llamada que lo excedería | La llamada falla con un error de presupuesto; el flujo de trabajo lo trata como «presupuesto agotado» |
| Tokens por llamada | La puerta: tope de tokens de salida y de contexto por alias | La llamada se acorta o se rechaza antes de gastar |
| Tiempo | El flujo de trabajo (Temporal): un plazo por actividad | La actividad se cancela y el intento cuenta |
| Reintentos | El flujo de trabajo: política de reintento de la tarea | Al tercer intento fallido la tarea falla y la misión pide ayuda |

El curso Cómo construir un arnés explica los presupuestos dentro del bucle de un agente ([el capítulo del bucle](https://aaramirez.github.io/arneses/02-el-bucle.html)). El ángulo de la fábrica es que el presupuesto **es de la misión**, no del agente: lo gastan juntos el analista, el diseñador, el desarrollador y el revisor. Por eso el límite vive en la puerta, que ve todas las llamadas, y no en cada agente, que solo ve las suyas. LiteLLM, como ejemplo, permite crear llaves virtuales con un presupuesto máximo (`max_budget`): [documentación de llaves virtuales](https://docs.litellm.ai/docs/proxy/virtual_keys). La fábrica crea una llave por misión, la guarda en su gestor de secretos y la revoca al terminar; el agente nunca la ve.

Un diseño sano da avisos antes del corte. Con un presupuesto de 5 USD:

- Al **80 %** (4 USD) se registra una alerta y se anota en la misión.
- Al **100 %** la puerta rechaza nuevas llamadas.
- Lo que pasa después es una **política**, no un accidente: o la misión se cancela, o pasa a `awaiting_approval` para que una persona decida si amplía el presupuesto. Quien amplía es una persona con permiso. Un agente nunca amplía su propio presupuesto, igual que nunca se autoaprueba (capítulo 19).

La parte más delicada es qué pasa con el trabajo hecho. Si la misión se corta a mitad, la fábrica debe dejar el producto como estaba: **no se publica nada a medias**. El código escrito vive en una rama del sandbox, así que no toca `main`; no hay pull request fusionado ni release nuevo. Lo que sí queda es el registro: el gasto hasta el corte, las trazas y el evento de auditoría `mission_cancelled` con la causa. Los artefactos parciales se conservan como evidencia o se descartan según la política de retención, pero nunca se despliegan.

*Diagrama: **Qué pasa cuando se agota el presupuesto.** Con un tope de 2 USD, el gasto acumulado de M-0001 sube etapa por etapa: 0,12 tras el analista, 0,42 tras el diseñador, 1,52 tras el primer intento del desarrollador y 1,77 tras la primera vuelta de QA. El aviso del 80 % (1,60) salta en esa primera vuelta de QA; al 100 % la puerta rechaza la siguiente llamada, la primera del segundo intento del desarrollador, que costaría 0,44 y llevaría el gasto a 2,21. Dos salidas posibles según la política: cancelar la misión (`cancelled`) o pedir a una persona que amplíe el presupuesto (`awaiting_approval`). En ambos casos, lo que no está fusionado ni desplegado se descarta y el producto sigue en su último release.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/20-observabilidad-y-finops.html#20-diagrama-3))

Prueba qué pasa con distintos presupuestos y políticas.

> **Laboratorio interactivo: Agota el presupuesto a mitad de misión y mira qué se cancela y qué no se publica**
>
> Mueve el presupuesto de M-0001 entre 0,50 y 5,00 USD y elige la política al llegar al tope. Mira en qué etapa se corta la misión, cuánto se gastó para nada y si el sitio llegó a publicarse. Activa el aviso al 80 %. La misión cuesta 2,72 USD: con 2,75 alcanza para completarla (el deslizador avanza de 0,05 en 0,05) y con 2,70 la última etapa queda sin hacer. Con menos, mira cuál es la primera etapa que se corta.
>
> Simulación de M-0001 con las llamadas del capítulo (costos simulados: 2,72 USD en total). Con el tope inicial de 2,00 USD, el aviso del 80 % salta en la primera vuelta de QA y la puerta rechaza la primera llamada del segundo intento. Sin tope que lo corte, la misión llega a succeeded con el release r-0001.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/20-observabilidad-y-finops.html#20-lab-2

## Costo por misión exitosa y dónde se va el dinero

Con las trazas y los costos por llamada, la pregunta de las finanzas (el terreno de FinOps) se puede responder. Pero hay que elegir bien la cifra. El costo **promedio por misión** engaña: las misiones que fallan también gastan. La métrica honesta es el **costo por misión exitosa** (*cost per successful mission*):

`costo por misión exitosa = gasto de todas las misiones (exitosas, fallidas y canceladas) ÷ número de misiones exitosas`

Un ejemplo con las cinco misiones del primer hito de `sitio-clinica` y una sexta de prueba. Todas las cifras son **simuladas**:

| Misión | Tipo | Resultado | Costo (USD) |
|---|---|---|---|
| M-0001 | `create` | `succeeded`, con dos intentos del desarrollador: QA rechazó la primera vuelta por el enlace `/horario` | 2,72 |
| M-0002 | `update` | `succeeded` | 0,61 |
| M-0003 | `fix` | `succeeded` | 0,34 |
| M-0004 | `dependency-update` | `succeeded` | 0,12 |
| M-0005 | `rollback` | `succeeded` (cambia un puntero, sin modelo) | 0,00 |
| M-0099 | `update` (de prueba, con tope de 1 USD) | `cancelled` por presupuesto | 1,02 |

Las cinco misiones exitosas cuestan 3,79 USD, un promedio de **0,76 USD**. Con la misión de prueba cancelada, el gasto es de 4,81 USD, y el costo por misión exitosa sube a **0,96 USD**. La diferencia, 0,20 USD por misión exitosa, es lo que cuesta intentar y fallar. Si la fábrica reporta 0,76 y la factura del proveedor dice otra cosa, la cifra que faltaba era la de las misiones que no terminaron.

¿Y dónde se va el dinero? Con las trazas es una consulta, no una corazonada. En M-0001:

| Agente | Modelo | Costo (USD) | Parte |
|---|---|---|---|
| `static-web-developer`, intento 1 | `coding-default` | 1,10 | 40,4 % |
| `static-web-developer`, intento 2 (repite, tras el rechazo de QA) | `coding-default` | 0,70 | 25,7 % |
| `designer` | `general-default` | 0,30 | 11,0 % |
| `qa-reviewer`, vuelta 1 (rechaza `/horario`) | `general-default` | 0,25 | 9,2 % |
| `qa-reviewer`, vuelta 2 (aprueba; repite) | `general-default` | 0,25 | 9,2 % |
| `product-analyst` | `general-default` | 0,12 | 4,4 % |

Las partes suman 99,9 % por el redondeo. Dos lecciones. Primera: casi todo el dinero está en una sola pieza, el desarrollador: 1,80 USD de los 2,72, el 66 % (1,10 del primer intento y 0,70 del segundo). Optimizar al analista o al diseñador no mueve la aguja. Segunda: **0,95 USD de los 2,72, el 35 %, se fueron en repetir trabajo**: el segundo intento del desarrollador (0,70), que corrigió el enlace `/horario` marcado por el gate de enlaces internos, y la segunda vuelta de QA (0,25), que comprobó la corrección. La primera vuelta de QA no es repetición: fue la que encontró el error. Lo que más abarata una misión es que el primer intento pase los gates y la revisión, y eso depende de las skills y de las plantillas, no del precio por token. Un cambio de skill que evite una repetición ahorra más que cambiar de modelo.

Otras palancas, de la más a la menos efectiva:

1. **Evitar el reintento**: mejores skills, plantillas controladas, un gate rápido que falle antes de gastar un intento entero (aquí, correr el gate de enlaces internos dentro del sandbox del desarrollador habría atrapado `/horario` antes de la primera vuelta de QA).
2. **Contexto más corto**: el desarrollador envía en cada llamada lo que lee del repositorio; leer menos baja los tokens de entrada, que son la mayor parte.
3. **El alias correcto por tarea**: tareas de redacción o revisión en `general-default`, código en `coding-default` (el ángulo de la fábrica del capítulo 5).
4. **Reutilizar trabajo**: el almacenamiento en caché de *prompts* que ofrecen algunos proveedores abarata las partes que se repiten.

*Diagrama: **Dónde se va el dinero en M-0001 (2,72 USD).** Una barra horizontal por agente y por intento o vuelta, con el costo y su parte del total. El primer intento del desarrollador es la barra más larga: 1,10 USD. En rojo ladrillo, el trabajo repetido: el segundo intento (0,70) y la segunda vuelta de QA (0,25), 0,95 USD en total. A la derecha, la regla del costo por misión exitosa: se divide el gasto de **todas** las misiones, incluidas las canceladas, entre las que tuvieron éxito. Ejemplo con las cinco misiones del hito más la de prueba: de 0,76 a 0,96 USD.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/20-observabilidad-y-finops.html#20-diagrama-4))

> **Un caso real.** Un operador de plataformas de desarrollo con agentes revisó su factura de modelos al cierre del mes y vio que el costo por misión había subido un 40 % sin que cambiaran modelos ni precios. La traza mostró la causa: una skill actualizada pedía leer el repositorio completo antes de editar, y el contexto de cada llamada se triplicó. No hubo ninguna falla. Solo una skill nueva que nadie había medido contra un conjunto fijo de tareas, y que el capítulo 21 enseña a evaluar. Desde entonces, un cambio de skill no pasa sin comparar el costo por misión exitosa antes y después.

## Copias de seguridad y pruebas de restauración de la base de datos, Git y los artefactos

La fábrica guarda todo lo que importa en **tres lugares**, y los tres se respaldan:

| Qué | Dónde vive | Qué contiene | Cómo se copia (ejemplo) |
|---|---|---|---|
| Estado de la fábrica | PostgreSQL | Productos, misiones, tareas, aprobaciones, eventos de auditoría | `pg_dump` (la herramienta de PostgreSQL que saca una copia lógica) o respaldo continuo con archivo del registro de transacciones |
| Código de los productos | Git (Gitea) | Repositorios y ramas | `git clone --mirror` o `git bundle` |
| Releases | Almacén de artefactos | Cada `releases/sitio-clinica/r-0001/…` con su huella `sha256:` | Copia de la carpeta y verificación de cada huella |

Hay un cuarto estado, el de Temporal (los flujos de trabajo en curso), que vive en su propia base. El diseño de la fábrica lo trata aparte: si se pierde, las misiones en curso se pueden volver a lanzar con su clave de idempotencia (`sitio-clinica-servicios-001`) sin duplicar el pull request ni el release.

Una copia de seguridad que nunca se ha restaurado es una esperanza, no una copia. De ahí la regla del diseño: **copias y pruebas de restauración**. Una prueba de restauración, en la fábrica, es un procedimiento que se corre en un entorno aparte y termina con una verificación objetiva:

1. Restaurar el volcado de PostgreSQL en una base nueva y contar: ¿están las misiones `M-0001` a `M-0005` y todos sus eventos de auditoría?
2. Restaurar el repositorio desde el espejo y comparar el commit de `r-0003` con el del release.
3. Para cada release, recalcular la huella del artefacto y compararla con la que dice la base: `sha256:3f9a7c21e0b4…` tiene que coincidir.
4. Pedirle a la fábrica restaurada algo que solo se puede si todo está en su sitio: `factory missions get M-0001` y un rollback de prueba a `r-0003` sobre el staging.

Las cifras que resumen la salud de las copias son dos: el **punto de recuperación** (*recovery point objective*, RPO), cuánto trabajo se puede perder (si la copia es diaria, hasta un día) y el **tiempo de recuperación** (*recovery time objective*, RTO), cuánto tarda volver a operar. Se miden en la prueba, no se declaran.

*Diagrama: **El ciclo de una copia que sirve.** Tres almacenes (PostgreSQL, Git y artefactos) se copian a un destino fuera de la máquina. Una vez por periodo, la prueba de restauración levanta una copia en un entorno aparte y corre las cuatro verificaciones: conteo de misiones y auditoría, commit contra release, huellas de artefactos y un rollback de prueba. Si algo falla, se abre una misión de mantenimiento con la evidencia. La prueba mide el RPO y el RTO reales.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/20-observabilidad-y-finops.html#20-diagrama-5))

El tema general de las copias de seguridad y la recuperación ante desastres está en DevOps; en la fábrica lo específico es **qué** se respalda y **cómo se prueba** que se puede restaurar. La documentación de las herramientas del ejemplo: `pg_dump` en [la documentación de pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) y `git bundle` en [la de git bundle](https://git-scm.com/docs/git-bundle).

**Cada misión trazada, auditada y con su costo.**

### Pruébate

- **¿Por qué todos los tramos de una misión comparten un `trace_id`?**
  Respuesta: Porque así se pueden juntar, en cualquier sistema, las piezas dispersas de la misma misión: el flujo de trabajo, el worker, el agente y la puerta de modelos. Con ese número se reconstruye el árbol de tramos.
- **¿Qué diferencia hay entre una traza y un evento de auditoría?**
  Respuesta: La traza se muestrea, se recorta y se borra a las semanas; sirve para entender tiempos y causas. El evento de auditoría no se muestrea ni se altera y responde quién hizo qué sobre qué recurso, con qué resultado y cuándo.
- **¿Por qué el actor de un evento de auditoría sale de la credencial verificada y no del agente?**
  Respuesta: Porque si lo escribiera el agente podría declarar a otra identidad. La identidad se deriva de la credencial de servicio, que el agente no controla.
- **Una misión tiene un presupuesto de 5 USD. ¿Dónde se hace cumplir y por qué ahí?**
  Respuesta: En la puerta de modelos, con una llave por misión. Ve todas las llamadas de todos los agentes de la misión, mientras que cada agente solo ve las suyas.
- **Una misión se cancela por presupuesto a la mitad. ¿Qué queda publicado?**
  Respuesta: Nada nuevo. El código vive en una rama aislada, no hay pull request fusionado ni release, y el producto sigue en su último release. Queda el registro del gasto, las trazas y el evento de cancelación.
- **Cinco misiones exitosas cuestan 3,79 USD y una sexta, cancelada, 1,02 USD. ¿Cuál es el costo por misión exitosa?**
  Respuesta: 4,81 ÷ 5 = 0,96 USD. El promedio de las exitosas (0,76) subestima el costo real porque ignora lo gastado en la que falló.
- **¿Qué hace que una copia de seguridad sea confiable?**
  Respuesta: Que se haya restaurado en un entorno aparte y verificado con comprobaciones objetivas: conteos, huellas y una operación de prueba, midiendo cuánto tardó y cuánto trabajo se habría perdido.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el muestreo de trazas (*sampling*) y por qué una traza completa de cada petición puede ser inviable?
   Pista: busca «OpenTelemetry sampling head-based tail-based».
2. ¿Qué diferencia hay entre poner un colector de OpenTelemetry en cada máquina y tener uno central para todas las piezas?
   Pista: busca «OpenTelemetry Collector deployment agent gateway».
3. ¿Qué es un token y por qué los modelos cobran distinto los de entrada y los de salida?
   Pista: busca «tokenización BPE».
4. ¿En qué se diferencia una copia lógica (`pg_dump`) de una física con archivo del registro de transacciones, y cuál permite volver a un instante exacto?
   Pista: busca «PostgreSQL continuous archiving PITR».
5. ¿Cómo se etiquetan los costos (*tags*) para repartirlos entre equipos y productos?
   Pista: busca «FinOps Foundation cost allocation tags».

### Para saber más

- [OpenTelemetry: Python](https://opentelemetry.io/docs/languages/python/) · documentación, en inglés
- [Langfuse: modelo de datos](https://langfuse.com/docs/observability/data-model) · documentación, en inglés
- [Langfuse: uso y costos de modelos](https://langfuse.com/docs/model-usage-and-cost) · documentación, en inglés
- [LiteLLM: llaves virtuales y presupuestos](https://docs.litellm.ai/docs/proxy/virtual_keys) · documentación, en inglés
- [PostgreSQL: pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) · documentación, en inglés
- [Git: git bundle](https://git-scm.com/docs/git-bundle) · documentación, en inglés
