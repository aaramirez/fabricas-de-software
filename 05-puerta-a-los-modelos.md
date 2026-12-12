---
titulo: "La puerta a los modelos (model gateway)"
curso: "Fábricas de software"
posicion: "Capítulo 05 de 26"
url: https://aaramirez.github.io/fabricas-de-software/05-puerta-a-los-modelos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La puerta a los modelos (model gateway)

*En una fábrica trabajan varios agentes a la vez, cada uno con su tarea y su presupuesto. Ninguno habla con un proveedor de modelos: todos piden un alias a una sola puerta, que guarda las claves, cuenta el gasto, reintenta y cambia de proveedor cuando uno falla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/05-puerta-a-los-modelos.html.

## Por qué ningún agente llama a un proveedor directo

Gaspar Rebolledo, el ingeniero de plataforma de Código Ejemplo, tiene la fábrica casi lista para su primera misión: construir el sitio de la clínica. Antes de lanzarla se hace una pregunta práctica. Hay cuatro agentes que van a usar modelos de lenguaje, y cada uno puede llegar a hacer decenas de llamadas por misión. ¿Con qué clave llama cada uno? ¿Quién se entera de cuánto gastó? ¿Qué pasa si el proveedor se cae un martes a media misión?

> **Imagínalo así.** Piensa en una empresa que compra por una sola ventanilla de compras. Los departamentos no tienen tarjeta de crédito propia: piden «papel» o «tóner» a compras, y compras decide a qué tienda ir, paga con la tarjeta de la empresa, anota cada gasto en el centro de costo del departamento y, si la tienda habitual no tiene stock, compra en otra. Si un departamento se pasa de su cupo, compras dice que no. La puerta a los modelos es esa ventanilla.

La **puerta a los modelos** (*model gateway*, también llamada *LLM gateway*) es un servicio que se pone entre los agentes y los proveedores de modelos. Los agentes le hablan a la puerta con un formato único; la puerta le habla a cada proveedor en el suyo. Si ningún agente llama a un proveedor directo, se consiguen cinco cosas que de otro modo habría que repetir en cada agente:

- **Las claves de los proveedores viven en un solo lugar.** Un agente que se equivoca, o que recibe una instrucción maliciosa escondida en un repositorio, no tiene una clave de proveedor que filtrar.
- **El gasto se mide igual para todos.** Cada llamada deja el costo y los **tokens** (*tokens*, las piezas de texto en que un modelo divide lo que lee y lo que escribe, y por las que cobra), con la misión a la que pertenece.
- **El modelo se puede cambiar sin tocar a los agentes.** Los agentes piden un *alias* y la puerta decide qué modelo real lo atiende.
- **La falla de un proveedor no tumba la misión.** La puerta reintenta y, si hace falta, pasa a un respaldo.
- **Los límites son del servidor, no de la buena voluntad del agente.** Un tope de gasto en la puerta se cumple aunque el agente no sepa que existe.

*Diagrama: **La puerta a los modelos en la fábrica.** A la izquierda, los agentes de la línea de sitios estáticos, cada uno con el alias que su definición declara. En el centro, la puerta (el ejemplo es LiteLLM, un proxy de código abierto) con sus cuatro tareas: resolver el alias, revisar la clave virtual y el presupuesto, reintentar y pasar al respaldo, y registrar el costo. A la derecha, los proveedores: dos remotos y un servidor local opcional (vLLM, un motor para servir modelos abiertos en una máquina propia, que se explica más abajo). Un **alias** es un nombre estable que representa un tipo de tarea, y la **clave virtual** es la credencial propia de cada misión: ambos se explican en las secciones siguientes. La línea punteada baja a la base de datos (PostgreSQL, un sistema de bases de datos de código abierto), donde queda el gasto de cada llamada.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/05-puerta-a-los-modelos.html#05-diagrama-1))

El mecanismo general de una puerta a los modelos (la interfaz de proveedor, los adaptadores, el conteo de tokens, la caché de prompts) está en el curso Cómo construir un arnés: [la puerta a los modelos](https://aaramirez.github.io/arneses/04-puerta-a-los-modelos.html). Aquí interesa el ángulo de la fábrica: una puerta **compartida por muchos agentes y por muchas misiones**, con alias por tipo de tarea y presupuesto por misión. Cómo se llama a un modelo desde una aplicación está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

> **En la práctica.** La puerta no es una pieza exótica: es un patrón común en las plataformas de IA de las empresas. Hay proyectos de código abierto, como [LiteLLM](https://docs.litellm.ai/docs/simple_proxy), y servicios administrados que cumplen el mismo papel. En este curso se usa LiteLLM como ejemplo del mercado porque corre en un solo proceso en tu máquina y habla el mismo formato que casi todos los proveedores. Ningún proveedor de modelos es «el» de la fábrica: se nombran solo como ejemplos.

## LiteLLM como proxy: alias como coding-default y general-default

**LiteLLM** es una biblioteca de Python y un servidor proxy que expone una interfaz compatible con la de OpenAI (`/v1/chat/completions`) y traduce cada llamada al formato del proveedor que corresponda. Un **proxy** (*proxy*) es un servidor que recibe una petición en nombre de otro. Al momento de escribir este curso la versión es la 1.113.3, con licencia MIT (*MIT License*, una licencia de código abierto muy permisiva), y exige Python 3.10 o más nuevo.

La pieza central es el **alias** (*model alias*, también *model group*): un nombre estable que los agentes usan en lugar del nombre real del modelo. La fábrica de Código Ejemplo define dos:

| Alias | Para qué tareas | Quién lo usa |
|---|---|---|
| `coding-default` | Escribir, modificar y entender código: construir páginas, arreglar enlaces, actualizar dependencias, analizar un repositorio | `static-web-developer`, `repository-analyst` |
| `general-default` | Razonar sobre texto y estructura: especificar, diseñar, revisar, diagnosticar | `product-analyst`, `designer`, `qa-reviewer`, `maintenance-analyst` |

¿Por qué por *tipo de tarea* y no por agente? Porque la pregunta que se contesta cada vez que sale un modelo nuevo es «¿rinde mejor en código?» o «¿rinde mejor revisando?», no «¿rinde mejor para el `designer`?». Con dos alias hay dos decisiones que tomar, no seis. Y hay una razón de calidad: el `qa-reviewer` usa `general-default` y el desarrollador usa `coding-default`, de modo que, si se quiere, quien revisa no es el mismo modelo que escribió el código y no comparte sus puntos ciegos. Esa independencia se vuelve a ver en el capítulo 14.

Así se declaran en el archivo de configuración de la puerta. Es **YAML** (*YAML Ain't Markup Language*, «YAML no es un lenguaje de marcado»), un formato de texto con sangrías que se lee fácil. Los nombres de los modelos reales son ejemplos:

```
model_list:
  - model_name: coding-default            # el alias que ven los agentes
    litellm_params:
      model: proveedor-a/modelo-de-codigo  # el modelo real
      api_key: os.environ/PROVEEDOR_A_KEY  # la clave sale del entorno, no del archivo
  - model_name: general-default
    litellm_params:
      model: proveedor-b/modelo-general
      api_key: os.environ/PROVEEDOR_B_KEY
```

La clave no está escrita en el archivo: `os.environ/…` le dice a LiteLLM que la lea de una variable de entorno. El archivo, entonces, se puede guardar en Git (carpeta `infrastructure/litellm/` del monorepo) sin secretos, y los cambios de alias se revisan como cualquier otro cambio de código.

Un agente de la fábrica llama a la puerta como llamaría a OpenAI, pero con su dirección y su clave virtual:

```
POST http://127.0.0.1:4000/v1/chat/completions
Authorization: Bearer <clave virtual de la misión M-0001>
{"model": "coding-default", "messages": [{"role": "user", "content": "…"}]}
```

La puerta responde con el mismo formato y agrega cabeceras **HTTP** (*HyperText Transfer Protocol*, protocolo de transferencia de hipertexto, el idioma de la web) con información de la llamada: qué grupo de modelos contestó, cuántos reintentos y respaldos hubo y cuánto se ha gastado con esa clave. Esas cabeceras te van a servir en la práctica de abajo.

### Práctica (en la terminal): Instala LiteLLM, define un alias y llama a un modelo por la puerta

Vas a levantar la puerta en tu máquina con dos alias y un respaldo. Para que nadie quede fuera, esta práctica **no necesita ninguna clave**: los modelos son respuestas simuladas (`mock_response`) y el proveedor primario es una dirección que no existe, a propósito, para que veas el respaldo. Necesitas Python 3.10 o más nuevo (con 3.12 se probó). Usa dos terminales: una para la puerta y otra para las llamadas. La instalación descarga muchas dependencias y tarda unos minutos.

En la terminal 1, crea la carpeta de trabajo y el entorno virtual:

```
# Windows (PowerShell)
mkdir fabrica-practicas\cap05
cd fabrica-practicas\cap05
python -m venv .venv
.venv\Scripts\python -m pip install "litellm[proxy]"

# macOS y Linux
mkdir -p fabrica-practicas/cap05
cd fabrica-practicas/cap05
python3 -m venv .venv
.venv/bin/python -m pip install "litellm[proxy]"
```

Crea el archivo `config.yaml` con este contenido:

```
model_list:
  - model_name: coding-default
    litellm_params:
      model: openai/modelo-que-no-existe
      api_base: http://127.0.0.1:9/v1
      api_key: "no-hace-falta"
  - model_name: coding-respaldo
    litellm_params:
      model: openai/modelo-de-respaldo
      mock_response: "Respuesta simulada del respaldo."
  - model_name: general-default
    litellm_params:
      model: openai/modelo-general
      mock_response: "Respuesta simulada del modelo general."

litellm_settings:
  num_retries: 1
  fallbacks: [{"coding-default": ["coding-respaldo"]}]

general_settings:
  master_key: sk-fabrica-local-ejemplo
```

Crea también `pedido.json`, el cuerpo de la llamada de un agente:

```
{"model": "coding-default", "messages": [{"role": "user", "content": "Escribe un saludo para el sitio de la clínica."}]}
```

Arranca la puerta. En Windows hay que forzar UTF-8 antes, porque el arranque imprime caracteres que la consola no entiende:

```
# Windows (PowerShell)
$env:PYTHONUTF8 = "1"
.venv\Scripts\litellm --config config.yaml --host 127.0.0.1 --port 4000

# macOS y Linux
.venv/bin/litellm --config config.yaml --host 127.0.0.1 --port 4000
```

El arranque puede tardar casi un minuto. Cuando veas «Application startup complete», abre la terminal 2, entra a la misma carpeta y llama a la puerta con el alias `coding-default`. La opción `-i` muestra las cabeceras de la respuesta:

```
# Windows (PowerShell)
curl.exe -s -i http://127.0.0.1:4000/v1/chat/completions -H "Authorization: Bearer sk-fabrica-local-ejemplo" -H "Content-Type: application/json" -d "@pedido.json"

# macOS y Linux
curl -s -i http://127.0.0.1:4000/v1/chat/completions -H "Authorization: Bearer sk-fabrica-local-ejemplo" -H "Content-Type: application/json" -d @pedido.json
```

1. Busca en las cabeceras `x-litellm-model-group`, `x-litellm-attempted-retries` y `x-litellm-attempted-fallbacks`. ¿Qué alias contestó realmente? ¿Cuántos reintentos y cuántos respaldos hubo? Verás también `x-litellm-key-spend`, el gasto acumulado de la clave: sin una base de datos conectada no hay un total que mostrar, y por eso el capítulo lo deja para la sección de presupuestos. (La primera llamada tarda unos segundos porque la puerta calienta; las siguientes son rápidas).
2. Lee el campo `model` del cuerpo. Cuando contestó el respaldo, es el modelo que respondió, no el alias que pediste. Solo vale en este caso: si el alias no cae al respaldo, `model` trae el alias tal cual, como verás en el paso siguiente.
3. Cambia `coding-default` por `general-default` en `pedido.json` y repite. Ahora no hay respaldo, y `model` trae el alias `general-default`.
4. Pregúntale a la puerta qué alias ofrece: llama a `http://127.0.0.1:4000/v1/models` con el mismo encabezado `Authorization`.
5. Para usar un modelo real, reemplaza el `model` y el `api_key: os.environ/…` del alias por los de un proveedor tuyo, quita `mock_response` y `api_base`, y exporta la clave en una variable de entorno. El resto de la práctica no cambia.
6. Cuando termines, vuelve a la terminal 1 y detén la puerta con Ctrl+C.

**Qué observar:** el agente (tu `curl`) pidió `coding-default` y nunca supo que el proveedor primario estaba caído: la puerta cambió de proveedor y devolvió una respuesta con el nombre del modelo que contestó. Eso es lo que hace posible que un agente siga trabajando cuando un proveedor falla. La clave `sk-fabrica-local-ejemplo` es de ejemplo y solo vale en tu máquina.

## Respaldo entre modelos, reintentos y límites de tasa

Un modelo en un servicio remoto falla de formas distintas, y cada una pide una respuesta distinta:

- **Error de red o tiempo agotado** (*timeout*): la llamada no llegó o no volvió. Se reintenta la misma llamada.
- **Límite de tasa** (*rate limit*, código HTTP 429): el proveedor dice «estás pidiendo demasiado rápido». Los proveedores limitan las peticiones por minuto (*RPM*, *requests per minute*) y los tokens por minuto (*TPM*, *tokens per minute*). Se espera un poco y se reintenta, o se pasa a otro proveedor.
- **Servicio no disponible** (500, 502, 503): el proveedor tiene un problema. Se reintenta una o dos veces y, si sigue, se pasa al respaldo.
- **Error del cliente** (400, 401, 403): la petición está mal hecha o la clave no sirve. Reintentar no ayuda: se informa.

En LiteLLM hay tres ajustes que cubren casi todo. `num_retries` es cuántas veces se repite una llamada que falló con un error que vale la pena reintentar. `fallbacks` es la lista de aliases a los que se pasa cuando el grupo de modelos se agotó: `[{"coding-default": ["coding-respaldo"]}]` dice «si `coding-default` falla después de los reintentos, usa `coding-respaldo`». Y el **enfriamiento** (*cooldown*) saca temporalmente del reparto a un despliegue que viene fallando, para no seguir golpeándolo. Si en un grupo hay varios despliegues del mismo alias (por ejemplo, dos cuentas del mismo proveedor), la puerta reparte la carga entre ellos y puede respetar los RPM y TPM de cada uno.

Un patrón general de los clientes de red es que las esperas entre reintentos no sean fijas: se alargan en cada intento (por ejemplo 1 segundo, luego 2, luego 4, como ilustración del patrón) y llevan un poco de azar, para que cien llamadas que fallaron a la vez no vuelvan todas en el mismo instante. Cada biblioteca lo configura a su manera; en LiteLLM, las esperas y los ajustes de reintento se revisan en la documentación de fiabilidad que está al final del capítulo.

*Diagrama: **Una llamada con reintento y respaldo.** De arriba hacia abajo corre el tiempo. El agente pide `coding-default` con la clave virtual de su misión (①). La puerta resuelve el alias y llama al proveedor A (②, ③). Este responde 429 (④); la puerta espera y reintenta (⑤, ⑥); recibe un 503 (⑦) y, agotado el único reintento, usa el respaldo (⑧, ⑨). El proveedor B responde (⑩) y la puerta devuelve la respuesta con el costo (⑪). Para el agente es una sola llamada que tardó más.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/05-puerta-a-los-modelos.html#05-diagrama-2))

Dos cuidados que importan en una fábrica y no tanto en una demostración:

1. **El respaldo cambia el costo y la calidad.** Un respaldo que cuesta el doble o que rinde peor no es gratis. La puerta registra qué modelo contestó, y la fábrica puede decidir, con una política, qué hacer: seguir con el respaldo, o detener la misión si la tarea exige el modelo principal.
2. **Un reintento puede cobrar dos veces.** Si la llamada se cortó después de que el proveedor ya había generado la respuesta, el reintento paga otra vez. Por eso los reintentos tienen un máximo bajo y la misión tiene un presupuesto, que es el tema de la sección siguiente.

Prueba el comportamiento con los controles del laboratorio. Verás por qué un solo reintento y un respaldo hacen mucha diferencia, y cuándo ninguno de los dos alcanza.

> **Laboratorio interactivo: Simula la puerta: cae el proveedor principal y mira el respaldo, la latencia y el costo**
>
> Elige cómo está el proveedor A (sano, con límite de tasa o caído), cuántos reintentos permite la puerta y si hay respaldo. Mira los intentos de una llamada, el tiempo total y el costo, y cuántas de cien llamadas terminan bien. Después apaga el respaldo con el proveedor caído, y busca cuántos reintentos hacen falta cuando el proveedor solo está limitado.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/05-puerta-a-los-modelos.html#05-lab-1

## Claves virtuales y presupuestos por equipo, por fábrica y por misión

Las claves reales de los proveedores se quedan en la puerta. A los agentes, y a las personas, les da **claves virtuales** (*virtual keys*): credenciales que solo valen en la puerta y que llevan sus propias reglas. Una clave virtual de LiteLLM puede traer, entre otras cosas, la lista de alias que permite, un presupuesto máximo (`max_budget`), un periodo de renovación del presupuesto (`budget_duration`), una duración (`duration`) y metadatos (`metadata`). Las crea una llamada a `/key/generate` con la clave maestra, y requieren que la puerta tenga una base de datos **PostgreSQL** (el sistema de bases de datos de código abierto que ya viste en el diagrama de la puerta) conectada, la que el capítulo 6 incorpora a la fábrica (por eso la práctica de este capítulo no las usa).

Las claves se agrupan en una jerarquía que sigue la de la organización:

- La **plataforma** tiene un tope mensual de gasto en modelos: es el que revisa Gaspar con finanzas.
- Cada **fábrica** (la de sitios estáticos, más adelante la de aplicaciones web) tiene el suyo. Una fábrica que se desboca no se come el presupuesto de las otras.
- El **equipo de plataforma** tiene una clave para sus pruebas: así lo que gasta Gaspar probando no se mezcla con lo que gastan las misiones.
- Cada **misión** recibe su propia clave, creada al empezar y válida solo hasta que termine. Su presupuesto sale de la solicitud de la misión (`budgetUsd`); el desarrollador de la línea de sitios tiene un límite de 5 USD por misión.

*Diagrama: **Las claves virtuales y sus topes.** Arriba, el tope mensual de la plataforma; de él cuelgan la fábrica `static-web` y la clave del equipo de plataforma. De la fábrica cuelga una clave por misión (`M-0001`, `M-0002`, `M-0003`), cada una con su tope de 5 USD, los alias permitidos y un vencimiento. Al llegar a cualquiera de los topes, la puerta rechaza la llamada: el más bajo es el que manda.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/05-puerta-a-los-modelos.html#05-diagrama-3))

La clave por misión resuelve tres problemas a la vez. Primero, **el costo de una misión se mide solo**: todo lo que gastó la clave `M-0001` es lo que costó `M-0001`, sin repartir facturas a mano. Segundo, **un agente descontrolado se detiene solo**: si una instrucción mal entendida lo lleva a un bucle de llamadas, el tope de la clave lo corta en 5 USD, no en la factura del mes. Tercero, **una clave filtrada vale poco**: solo sirve para dos alias, tiene un tope y vence al terminar la misión.

¿Qué hace la fábrica cuando la puerta rechaza una llamada porque se acabó el presupuesto? No lo decide la puerta: lo decide el workflow, con una política. La opción de v0.1 es la más prudente. La tarea falla con el motivo «presupuesto agotado», la misión pasa a `awaiting_approval` y se le pregunta a una persona si amplía el tope o si cancela. Si cancela, no se publica nada: lo que el agente alcanzó a escribir queda en una rama aislada, sin release.

> **Un caso real.** En equipos que empiezan a usar agentes de código, es frecuente descubrir el costo en la factura del mes, cuando una sola tarea que se quedó en un bucle de reintentos ya consumió una parte grande del presupuesto. Con una clave por tarea y un tope bajo, el mismo error cuesta lo que dice el tope y deja un registro: qué agente, qué misión y en qué llamada se cortó.

En el laboratorio de abajo, la misión M-0001 llama a la puerta unas veinte veces: el analista, el diseñador, el desarrollador (cuyas llamadas se encarecen porque cada una lleva más historia que la anterior) y el revisor. Con los valores iniciales la misión cuesta 2,72 USD de los 5 que tiene. Mueve el tope y mira en qué llamada se corta. Los costos son **simulados**.

> **Laboratorio interactivo: Fija un presupuesto por misión y mira en qué llamada se corta**
>
> Mueve el presupuesto de la misión M-0001 y el costo base de las llamadas del desarrollador. La gráfica suma el gasto llamada tras llamada; la línea punteada es el tope. Mira qué agente se queda sin presupuesto, qué pasa con la misión y cuánto de lo gastado no sirvió de nada. Cambia el modo de la puerta de «cortar» a «avisar» y compara.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/05-puerta-a-los-modelos.html#05-lab-2

## Inferencia local con vLLM: cuándo vale la pena y cuándo se difiere

Hasta aquí, todos los modelos están en la nube de un proveedor. Hay otra posibilidad: correr un modelo de pesos abiertos en una máquina propia. **vLLM** es un motor de inferencia (*inference engine*) de código abierto para servir modelos de lenguaje con eficiencia; expone, como la puerta, una interfaz compatible con la de OpenAI. La versión actual al escribir este curso es la 0.35.0, con licencia Apache 2.0 (*Apache License 2.0*, otra licencia de código abierto permisiva). Para la puerta, un servidor vLLM es un proveedor más: se agrega a la lista con su `api_base`, y un alias puede apuntarle.

La pregunta que importa no es si se puede, sino **si conviene ahora**. La inferencia local tiene ventajas reales: los datos no salen de la empresa, no hay cuota de un proveedor, el costo por token baja cuando el uso es alto y constante, y se puede ajustar el modelo. También tiene costos que no se ven en la demostración: una o más **GPU** (*Graphics Processing Unit*, unidad de procesamiento gráfico: las tarjetas que aceleran los modelos), que se pagan se usen o no; alguien que actualice y vigile el servidor; y un hecho incómodo, que los modelos abiertos que caben en una GPU modesta suelen rendir menos que los modelos más grandes de los proveedores, y esa brecha se mide con las tareas de la fábrica, no se supone.

Un cálculo de equilibrio ayuda a ver la escala. Supón (cifras **simuladas**) una GPU alquilada a 1.500 USD al mes y una API que cobra 3 USD por millón de tokens: el servidor propio empata con la API a 500 millones de tokens por mes, y eso sin contar el trabajo de operarlo. Una fábrica que arranca con una misión a la vez está muy lejos de ese volumen.

*Diagrama: **Cuándo vale la pena vLLM.** Cuatro preguntas, en orden: si hay datos que no pueden salir de la empresa, si el volumen es alto y constante, si hay GPU y quien la opere, y si un modelo abierto pasa el conjunto fijo de tareas de la fábrica. Con cuatro «sí», una tarea se atiende en local. Con cualquier «no», se sigue con la API de un proveedor por la puerta. Es el caso de la primera versión de la fábrica, y por eso el diseño difiere la inferencia local.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/05-puerta-a-los-modelos.html#05-diagrama-4))

Para Código Ejemplo, la respuesta de hoy es «diferir». Los datos de la clínica que entran al sitio son los de su página pública, el volumen es el de unas pocas misiones al día y no hay GPU. Pero el diseño no se cierra la puerta: como la puerta ya existe, el día que una tarea cumpla las cuatro condiciones (por ejemplo, el análisis de repositorios de un cliente que exige que el código no salga de su red), se agrega un alias y se prueba, sin cambiar un solo agente.

## Cambiar de modelo sin tocar a los agentes

Cada pocos meses sale un modelo mejor, más barato o ambas cosas, y de vez en cuando se retira uno que la fábrica usaba. Una fábrica que depende de un nombre de modelo escrito en cada agente tendría que editar y volver a revisar seis archivos. Con la puerta, el cambio es una línea en un archivo.

Pero que sea fácil no significa que sea gratis de verificar. El procedimiento es:

1. **Editar el alias** en una rama: `coding-default` apunta al modelo nuevo.
2. **Correr el conjunto fijo de tareas** de la fábrica (capítulo 21), las mismas de siempre, con el modelo nuevo.
3. **Comparar** puntajes, costo y tiempo contra los de la versión actual.
4. **Publicar el cambio o volver atrás.** Las misiones que ya están corriendo no cambian: su versión de la configuración se fijó al empezar, como se fijan las versiones de agentes y skills (capítulo 7).

*Diagrama: **Cambiar de modelo sin tocar a los agentes.** Arriba a la izquierda, los agentes no cambian: siguen pidiendo `coding-default` y `general-default`. En el centro, la puerta con su tabla de alias, que vive en Git. A la derecha, la versión 1 (modelo X del proveedor A) y la propuesta de la versión 2 (modelo Y de otro proveedor). Abajo, los cuatro pasos del cambio: editar, correr el conjunto fijo, comparar y publicar o volver.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/05-puerta-a-los-modelos.html#05-diagrama-5))

Hay una trampa que el alias no resuelve por sí solo. Dos modelos pueden aceptar el mismo formato de pedido y comportarse distinto: uno es más obediente con las instrucciones largas, otro llama herramientas con más frecuencia, otro gasta más tokens en la misma tarea. Por eso el paso 2 no es opcional, y por eso el alias nunca se cambia «porque el otro está de oferta». También hay que cuidar lo que se envía como instrucciones: algunas funciones (como la caché de prompts o el modo de razonamiento extendido) son propias de un proveedor, y la puerta las traduce solo en parte.

**Una sola puerta a los modelos, con alias y presupuesto.**

### Pruébate

- **¿Por qué un agente de la fábrica no tiene la clave real de un proveedor?**
  Respuesta: Porque las claves viven solo en la puerta. Un agente que se equivoca, o que recibe una instrucción maliciosa, no tiene qué filtrar; solo tiene una clave virtual con tope y vencimiento.
- **¿Para qué sirve un alias como `coding-default`?**
  Respuesta: Para que los agentes pidan un tipo de tarea y no un modelo concreto. La puerta decide qué modelo real lo atiende, y cambiarlo es editar una línea de configuración, sin tocar a los agentes.
- **¿Por qué el `qa-reviewer` usa `general-default` y no `coding-default`?**
  Respuesta: Para que quien revisa pueda ser un modelo distinto del que escribió el código y no comparta sus puntos ciegos.
- **Una llamada recibe un 429 y después un 503. ¿Qué hace la puerta con `num_retries: 1` y un respaldo configurado?**
  Respuesta: Reintenta una vez; si el fallo sigue, pasa al alias de respaldo y devuelve su respuesta con el nombre del modelo que contestó.
- **¿Qué resuelve una clave virtual por misión que una clave por equipo no resuelve?**
  Respuesta: El costo de cada misión se mide solo, un bucle descontrolado se corta en el tope de esa misión y una clave filtrada solo sirve para esa misión y hasta que termine.
- **¿Qué hace la fábrica cuando la puerta rechaza una llamada por presupuesto agotado?**
  Respuesta: La tarea falla con ese motivo y el workflow, por política, deja la misión a la espera de una persona que amplíe el tope o cancele. Nada se publica.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un *token* y por qué dos modelos cuentan distinto el mismo texto?
   Pista: busca «byte-pair encoding» y «tokenizer».
2. ¿Qué significa que una interfaz sea «compatible con OpenAI» y qué partes suelen no serlo entre proveedores?
   Pista: mira la documentación de compatibilidad de un proveedor y busca qué parámetros ignora.
3. ¿Qué es la caché de prompts (*prompt caching*) y cuándo abarata una llamada?
   Pista: busca «prompt caching» y «cached input tokens» en la documentación de un proveedor.
4. ¿Qué hace el *batching continuo* (*continuous batching*) de vLLM y por qué importa para el costo por token?
   Pista: busca «PagedAttention» y «continuous batching».
5. ¿Qué es la cuantización (*quantization*) de un modelo y qué se pierde al hacerla?
   Pista: busca «LLM quantization 4-bit».

### Para saber más

- [LiteLLM: configuración del proxy](https://docs.litellm.ai/docs/proxy/configs) · documentación, en inglés
- [LiteLLM: claves virtuales y presupuestos](https://docs.litellm.ai/docs/proxy/virtual_keys) · documentación, en inglés
- [LiteLLM: respaldo y reintentos](https://docs.litellm.ai/docs/proxy/reliability) · documentación, en inglés
- [vLLM: servidor compatible con OpenAI](https://docs.vllm.ai/en/latest/) · documentación, en inglés
- [Cómo construir un arnés: la puerta a los modelos](https://aaramirez.github.io/arneses/04-puerta-a-los-modelos.html) · curso hermano, el mecanismo general
