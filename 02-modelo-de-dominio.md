---
titulo: "El modelo de dominio: plataforma, fábrica, producto y misión"
curso: "Fábricas de software"
posicion: "Capítulo 02 de 26"
url: https://aaramirez.github.io/fabricas-de-software/02-modelo-de-dominio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El modelo de dominio: plataforma, fábrica, producto y misión

*Antes de escribir una línea de la fábrica hay que ponerse de acuerdo en las palabras: qué es un producto, qué es una misión, qué es un release y en qué estados puede estar cada cosa. Ese vocabulario, escrito como datos, es el modelo de dominio.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/02-modelo-de-dominio.html.

## El producto como entidad central: permanente, mientras las misiones son temporales

Un **modelo de dominio** (*domain model*) es la lista de las cosas de las que trata un sistema, con sus datos y sus relaciones. No es todavía una base de datos ni una API (la puerta por la que un programa le pide cosas a otro): es el vocabulario común. Si Gaspar, Lucía y los agentes de la fábrica llaman «proyecto» a tres cosas distintas, nada de lo que se construya después va a encajar.

La decisión más importante del modelo es qué entidad va al centro. Una fábrica pensada alrededor del **código** pondría en el centro el repositorio: cada pedido sería un cambio en un repositorio. Una fábrica pensada alrededor del **proyecto** pondría el pedido y lo daría por terminado cuando se entrega. La fábrica de este curso pone en el centro el **producto** (*product*): la cosa que existe en el mundo, que tiene usuarios, que se publica en entornos y que **sigue viva después de cada entrega**.

> **Imagínalo así.** Una casa y sus obras. La casa existe años: tiene dueño, dirección, planos, instalaciones y un historial. Las obras son temporales: «pintar la fachada», «cambiar la caldera», «arreglar la gotera». Cada obra tiene un presupuesto y un final, y deja huella en la casa, pero la casa no desaparece cuando termina la obra. Si el sistema solo conociera obras, cada una empezaría de cero, sin saber qué se hizo antes. Si conoce la casa, cada obra parte de su estado actual.

En Código Ejemplo, `sitio-clinica` es la casa: el sitio corporativo de Clínica Ejemplo. Las misiones son las obras: M-0001 lo construye, M-0002 le agrega la sección de Vacunación, M-0003 arregla un enlace roto. El producto permanece; las misiones pasan, y cada una deja un **release**, una versión publicada, en la historia del producto.

*Diagrama: **Un producto, muchas misiones.** La línea gruesa de arriba es `sitio-clinica`: dura de principio a fin. Debajo, cada misión es un tramo corto con su inicio y su final, y deja un release en la línea de abajo, que va de `r-0001` a `r-0004`. M-0005, la restauración, no genera un release nuevo: mueve el puntero de vuelta a `r-0003`. El producto nunca se «termina»; solo cambian sus versiones.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/02-modelo-de-dominio.html#02-diagrama-1))

Esta decisión tiene consecuencias prácticas. Como el producto es permanente, **la memoria vive en él**: su repositorio, su perfil tecnológico, sus políticas, su historial de releases. Una misión nueva no tiene que preguntarle a nadie qué *framework* (el armazón de programación sobre el que está hecho) usa el sitio ni quién aprueba producción: lo lee del producto. Y como las misiones son temporales, se pueden contar, medir, cancelar y auditar una por una sin tocar al producto.

## Factory, Product, Environment y Mission

Las cuatro entidades de más arriba. Cada una con los campos mínimos que necesita y con quién es dueño de quién.

| Entidad | Qué es | Campos mínimos | Ejemplo |
|---|---|---|---|
| **Factory** (fábrica) | Una línea de producción registrada en la plataforma | `id`, `nombre`, `versión`, `capacidades`, `workflows permitidos` | `static-web` 0.1.0 |
| **Product** (producto) | Lo que se mantiene vivo | `id`, `factory_id`, `owner`, `repositorio`, `rama`, `estado`, `perfil tecnológico`, `políticas` | `sitio-clinica` |
| **Environment** (entorno) | Un destino donde corre una versión del producto | `id`, `product_id`, `tipo`, `destino`, `release actual` | `staging` (el entorno de pruebas) de `sitio-clinica` |
| **Mission** (misión) | Un pedido de trabajo sobre un producto | `id`, `product_id`, `tipo`, `objetivo`, `criterios`, `base_commit`, `presupuesto`, `estado`, `idempotency_key` | M-0002 |

Un detalle de la tabla: `base_commit` es el *commit*, un punto guardado del historial de Git, desde el que parte la misión. Las relaciones se leen con facilidad: **una fábrica tiene muchos productos; un producto tiene muchos entornos, muchas misiones y muchos releases**. Un producto pertenece a una sola fábrica. Si algún día `pagina-rocio` necesita pasar de `static-web` a una fábrica con CMS (un panel para que el cliente edite sus contenidos), será una **migración explícita**, una misión en sí misma, y no un cambio de un campo en una tabla.

Una **misión** tiene un `tipo` que decide qué flujo de trabajo corre: `create` (producto nuevo), `onboard` (incorporar uno existente sin tocarlo), `update` (agregar o cambiar algo), `fix` (corregir un defecto), `dependency-update` (actualizar una dependencia) y `rollback` (restaurar una versión anterior). Así se ve el pedido de M-0002, la sección de Vacunación, tal como llega a la API de la fábrica:

```
{
  "type": "update",
  "objective": "Agrega la sección de Vacunación con su horario",
  "acceptance": [
    "La página /servicios/vacunacion existe y aparece en el menú",
    "Muestra la duración de 15 minutos y el precio de 10 USD",
    "Los enlaces internos siguen sin romperse"
  ],
  "environment": "staging",
  "budgetUsd": 5,
  "idempotencyKey": "sitio-clinica-servicios-001"
}
```

Tres campos merecen atención. `acceptance` son los **criterios de aceptación** (*acceptance criteria*): cosas que se pueden comprobar. Una misión sin criterios comprobables no se puede dar por terminada ni calificar de forma independiente. `budgetUsd` es el tope de gasto en modelos para esta misión: cuando se agota, la ejecución se detiene. Y `idempotencyKey` es la clave que impide crear dos veces la misma misión si el pedido se repite por un error de red; el capítulo 6 la usa a fondo.

*Diagrama: **El modelo de dominio de un vistazo.** Las entidades de la fábrica agrupadas en cinco zonas de color: catálogo (fábrica y definiciones versionadas), producto (producto, entornos y misiones), ejecución (workflows y tareas), resultado (artefactos, releases y despliegues) y gobierno (eventos, aprobaciones y auditoría). Cada línea es una relación de uno a muchos, de la entidad de arriba hacia la de abajo. El laboratorio siguiente permite recorrerlo entidad por entidad.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/02-modelo-de-dominio.html#02-diagrama-2))

Esta es la vista completa. Haz clic en cada entidad: el laboratorio muestra sus campos, de quién depende, qué otras entidades dependen de ella y un ejemplo del curso.

> **Laboratorio interactivo: El diagrama entidad-relación interactivo: haz clic en una entidad y mira sus campos y relaciones**
>
> Cada recuadro es una entidad del modelo. Al elegir una, se iluminan las relaciones que entran y salen, y a la derecha aparecen sus campos y un ejemplo con `sitio-clinica`. Usa el filtro para ver una sola zona.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/02-modelo-de-dominio.html#02-lab-1

## WorkflowDefinition, WorkflowRun y TaskRun

Una misión no es solo un registro: se **ejecuta**. Para describir esa ejecución el modelo usa tres entidades encadenadas, que conviene no confundir.

**WorkflowDefinition** (definición de flujo de trabajo) es la receta: una lista de pasos con sus condiciones, escrita una vez y versionada. Por ejemplo, `create@0.1.0` dice que primero se escribe la especificación, luego se pide aprobar el alcance, luego se diseña, se construye, se revisa y así hasta publicar. Es un dato, no una ejecución.

**WorkflowRun** (ejecución de un flujo) es una vez que la receta se corrió para una misión concreta. Guarda qué versión de la definición se usó y el identificador que le dio el orquestador (el motor que lleva la misión paso a paso y recuerda dónde va) a esa ejecución (`temporal_id`). Una misión puede tener más de una ejecución si, por ejemplo, la primera falló por un error de infraestructura y hubo que reintentarla desde cero.

**TaskRun** (ejecución de una tarea) es un paso dentro de una ejecución: «el agente `static-web-developer` construye el sitio». Guarda el agente y su versión, las entradas, las salidas, el número de intento y el estado. Si el desarrollador entrega, la revisión independiente lo rechaza y vuelve a intentarlo, hay dos TaskRun para el mismo paso.

> **Imagínalo así.** Una receta de cocina, una tarde cocinando y cada paso de esa tarde. La receta es la definición: está escrita en un libro y no cambia mientras cocinas. La ejecución es la tarde en que la hiciste, con la fecha, los ingredientes que usaste y el resultado. Cada tarea es un paso concreto («batir los huevos»): si se te cae el bol, lo repites y quedan dos intentos de la misma tarea.

*Diagrama: **De la misión a las tareas.** Un árbol de izquierda a derecha para M-0001. La misión (ámbar) tiene una ejecución del flujo `create@0.1.0` (azul), y esta tiene una tarea por paso (rosa): el analista de producto, el diseñador, el desarrollador y el revisor. El desarrollador y el revisor aparecen dos veces: la primera vuelta del revisor rechaza un enlace roto (en ladrillo), el desarrollador lo corrige en su intento 2 y la segunda vuelta aprueba. Abajo a la izquierda, la definición `create@0.1.0` (violeta) sigue intacta y sirve a todas las misiones futuras.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/02-modelo-de-dominio.html#02-diagrama-3))

La separación importa por una razón práctica. Se puede **cambiar la receta sin perder la historia**: mañana existirá `create@0.2.0`, pero M-0001 conserva el registro de que corrió con la 0.1.0. Y se puede **reanudar** una ejecución sin reescribirla, porque cada tarea queda anotada. El capítulo 11 muestra cómo el orquestador usa esto para sobrevivir a una caída.

## AgentDefinition, Skill y Tool: definiciones versionadas y fijadas al iniciar una misión

Las otras tres definiciones son el conocimiento de la fábrica, guardado como datos:

- **AgentDefinition** (definición de agente): quién trabaja. Un `id`, una `versión`, el programa que lo ejecuta (`runtime`), el alias del modelo, sus skills, sus permisos y sus límites. Es la ficha YAML (un formato de texto para escribir datos con sangrías, fácil de leer para personas) que viste en el capítulo 1.
- **Skill** (habilidad): cómo se hace una tarea. Un documento versionado con su procedimiento, sus restricciones y sus casos de evaluación, que lleva una **huella** (*digest*, el resultado de una función que resume el contenido en un código corto: si el contenido cambia, cambia la huella). Por ejemplo `static-web@0.1.0`.
- **Tool** (herramienta): qué puede tocar el agente. Un nombre, un esquema de entrada, un alcance y un nivel de riesgo, como `repo.commit` o `tests.run`.

Estas tres tienen algo en común: **son datos versionados, no código escondido**. Eso permite revisarlas como se revisa un programa, compararlas y volver a una versión anterior. Y tienen una regla que no admite excepciones: **se fijan al iniciar la misión**. Cuando M-0002 arranca, la fábrica anota qué versión exacta de cada agente, skill y herramienta usará, con su huella. Si a mitad de la misión alguien publica `static-web@0.1.1`, M-0002 sigue con la 0.1.0.

*Diagrama: **Las definiciones se fijan al iniciar la misión.** Una línea de tiempo con tres momentos. A las 10:00 arranca M-0002 y anota las versiones y huellas que usará. A las 10:20 alguien publica `static-web@0.1.1` en el registro. A las 10:30 una misión nueva, M-0003, arranca y sí usa la 0.1.1, mientras que M-0002 sigue con la 0.1.0. Las dos misiones son reproducibles: cada una sabe exactamente con qué trabajó.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/02-modelo-de-dominio.html#02-diagrama-4))

¿Por qué tanta insistencia? Sin fijarlas, una misión que dura una hora podría mezclar dos versiones de un skill: la primera mitad con las reglas viejas y la segunda con las nuevas. El resultado sería imposible de reproducir y de explicar. Con las versiones fijadas, ante cualquier duda («¿por qué hizo esto?») se puede abrir el registro y ver con qué estaba trabajando exactamente. El detalle de los registros está en el capítulo 7; aquí basta la idea de **qué entidades son y por qué se fijan**.

## Artifact, Release, Deployment, Event, Approval y AuditEvent

Las últimas seis entidades describen lo que la fábrica **produce y deja registrado**.

- **Artifact** (artefacto): un archivo o conjunto de archivos que sale de una tarea: la especificación `spec.json`, el informe de calidad, el sitio construido. Se identifica por su **huella**, no por su nombre: `sha256:3f9a7c21e0b4` (abreviada a 12 caracteres). Dos archivos con la misma huella son el mismo archivo.
- **Release** (versión publicable): un artefacto de producto aprobado, con el commit del que salió. Es **inmutable**: `r-0001` nunca cambia. Cuando se corrige algo se crea `r-0002`.
- **Deployment** (despliegue): una release puesta en un entorno. Guarda el entorno, la release y cuál era la release anterior, para poder volver.
- **Event** (evento): algo que ocurrió y que puede disparar trabajo: una alerta del monitor, un pull request (la propuesta de unir un cambio al código principal) de un bot, un mensaje del cliente. Lleva una `dedup_key`, una clave de deduplicación: si la misma alerta llega doce veces, se reconoce como una sola.
- **Approval** (aprobación): la decisión de una persona sobre algo concreto. Guarda quién, de qué alcance y, sobre todo, **la huella de lo que aprobó**. «Aprobado» sin esa huella no vale: Lucía aprueba *esta* especificación, y si cambia después, la aprobación ya no corresponde.
- **AuditEvent** (evento de auditoría): una fila del libro de actas de la fábrica: quién (persona, agente o servicio), qué hizo, sobre qué recurso, con qué resultado, con qué `trace_id`, cuándo. Solo se agrega, nunca se edita.

La ficha de un release publicado es breve:

```
id: r-0001
producto: sitio-clinica
mision: M-0001
commit: a41c9e7
artefacto: sha256:3f9a7c21e0b4
```

Esa huella une las piezas: el artefacto que se probó en staging es **el mismo** que se promueve a producción, porque tiene la misma huella. Nadie vuelve a construirlo «igual» a última hora.

> **En la práctica.** Los equipos que mezclan generar y publicar suelen descubrirlo con un incidente. Alguien reconstruye el sitio para producción «con los mismos archivos» y la nueva construcción baja una dependencia distinta; lo que se probó en staging no es lo que está en producción. Fijar las huellas elimina esa discusión: lo aprobado, lo probado y lo publicado se comparan con un solo texto de 64 caracteres.

## Estados del producto, de la misión y del despliegue: no confundir generar con publicar

Tres entidades llevan un estado, y cada uno cuenta una historia distinta. Se escriben en inglés, como en el diseño, para que coincidan con el código.

**Producto:** `draft` (registrado, sin nada construido), `onboarding` (se está incorporando un producto existente), `active` (en servicio, acepta misiones), `suspended` (en pausa: no acepta misiones nuevas, pero sigue publicado) y `archived` (retirado).

**Misión:** `queued` (en cola), `running` (corriendo), `awaiting_approval` (detenida esperando a una persona), `succeeded`, `failed` y `cancelled`.

**Despliegue:** `pending` (pedido), `deploying` (en curso), `healthy` (publicado y con las comprobaciones en verde), `failed` (no se pudo publicar) y `rolled_back` (se restauró la versión anterior).

*Diagrama: **Las tres máquinas de estados.** Arriba, el producto: de `draft` a `active` por una creación, o de `onboarding` a `active` al aprobar el perfil; de `active` a `suspended` y de vuelta; y de ahí a `archived`. En medio, la misión: de `queued` a `running`, con una pausa en `awaiting_approval`, y tres finales posibles (verde, rojo y gris). Abajo, el despliegue: de `pending` a `deploying` y a `healthy` o `failed`, y de `healthy` a `rolled_back`. Las tres máquinas son independientes.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/02-modelo-de-dominio.html#02-diagrama-5))

Lo más importante de esta sección está en el título: **generar no es publicar**. Una misión llega a `succeeded` cuando la fábrica terminó **su** trabajo: construyó, probó y entregó un resultado. Eso no dice nada sobre si esa versión está sirviendo tráfico real ni si funciona.

Mira el caso de M-0004 y M-0005. La actualización de dependencias de M-0004 pasa toda la suite de pruebas y termina `succeeded`, con el release `r-0004`. El despliegue de `r-0004` llega a `healthy`: el sitio responde. Pero esa versión rompe el menú en el teléfono, algo que las pruebas no cubrían. M-0005 restaura `r-0003`: el despliegue de `r-0004` pasa a `rolled_back` y el puntero vuelve atrás. **M-0004 sigue siendo `succeeded`**: la fábrica generó lo que se le pidió, y el hecho de que se haya restaurado no cambia esa historia. Lo que cambió es el estado del despliegue. Si un solo campo dijera «éxito» para las dos cosas, el panel mostraría una misión verde junto a un sitio roto.

Las máquinas de estados tienen otra virtud: **no todas las transiciones están permitidas**. Una misión `cancelled` no puede volver a `running`; un producto `archived` no puede recibir misiones. El plano de control (la API de la fábrica, que guarda el estado de negocio; el capítulo 3 lo ubica en su capa) verifica cada cambio contra la tabla de transiciones, y una orden inválida se rechaza en lugar de dejar el sistema en un estado imposible. Prueba las máquinas en el laboratorio: dispara los eventos y mira cuáles se aceptan y cuáles no.

> **Laboratorio interactivo: La máquina de estados de una misión: dispara eventos y mira qué transiciones se permiten**
>
> Elige una máquina (misión, despliegue o producto) y dispara sus eventos. Los permitidos mueven el estado; los que no corresponden se rechazan con la razón. Prueba llevar una misión a `succeeded` y observa qué le pasa al despliegue.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/02-modelo-de-dominio.html#02-lab-2

## La ficha de un producto en YAML

Todo lo anterior se junta en un archivo. La **ficha del producto** (*product record*) es un YAML que describe un producto de forma que una persona lo lea, un agente lo entienda y la fábrica lo valide. Es el dato más importante del registro de productos. Esta es la de `sitio-clinica`:

```
id: sitio-clinica
nombre: Sitio corporativo de Clínica Ejemplo
fabrica: static-web
estado: draft
duena: lucia.paredes
repositorio: git.codigo.ejemplo.com/fabrica/sitio-clinica
rama: main
perfil:
  lenguaje: typescript
  framework: astro
  gestor: pnpm
entornos: [development, staging, production]
politicas:
  produccion: aprobacion-humana
  aprobador: lucia.paredes
  presupuesto_mision_usd: 5
```

Cada bloque responde una pregunta. **Quién es**: `id`, `nombre`, `fabrica` y `estado`. **De quién es**: `duena`, la persona responsable (Lucía Paredes, dueña de producto de la clínica). **Dónde vive el código**: `repositorio` y `rama`. **Con qué está hecho**: `perfil`, que le dice a las misiones qué herramientas usar sin tener que adivinarlas. **Dónde corre**: `entornos`. Y **qué reglas lo gobiernan**: `politicas`, donde se fija que producción siempre pide aprobación humana y quién la da.

*Diagrama: **La ficha de `sitio-clinica` anotada.** A la izquierda, el YAML; a la derecha, seis llaves de color que agrupan sus campos por la pregunta que responden: quién es, de quién es, dónde está el código, con qué está hecho, dónde corre y qué reglas lo gobiernan. Debajo, la fábrica valida la ficha contra un esquema antes de aceptarla: un campo con un valor fuera de lo permitido hace que el registro la rechace.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/02-modelo-de-dominio.html#02-diagrama-6))

Fíjate en dos detalles. El `estado` es `draft`: el producto se registra antes de que exista nada. Es la misión M-0001 la que lo lleva a `active` cuando termina y se publica. Y `pagina-rocio`, que entra por `onboard`, tendría `estado: onboarding` y un perfil distinto (HTML y CSS sin herramientas de compilación): la fábrica **conserva el *stack* del producto** (el conjunto de tecnologías con que está hecho) salvo que una misión pida migrarlo.

Una ficha es útil solo si se puede **validar**. Un `estado: publicado` (que no existe) o un entorno mal escrito no deberían entrar al registro. Para eso se usa un **esquema** (*schema*), un documento que describe qué forma debe tener un dato. La práctica lo hace con JSON Schema, el mismo estándar que usan las herramientas de los agentes.

### Práctica (en la terminal): Valida la ficha de un producto contra su esquema y rompe un campo a propósito

Vas a usar Python con un entorno virtual para validar `sitio-clinica.yaml` con un esquema JSON. Trabaja en `fabrica-practicas/cap02/` dentro de tu carpeta personal. Necesitas Python 3.10 o más nuevo. Si `fabrica-practicas` ya existe de otro capítulo, el primer `mkdir` avisará del error: ignóralo y sigue con `cd`.

```
mkdir fabrica-practicas
cd fabrica-practicas
mkdir cap02
cd cap02
python -m venv .venv
```

Activa el entorno según tu sistema y instala las dos bibliotecas:

```
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# macOS y Linux
source .venv/bin/activate
```

En Windows, si PowerShell responde que la ejecución de scripts está deshabilitada, corre `Set-ExecutionPolicy -Scope Process Bypass` (solo vale para esa ventana) y repite la activación. Otra salida es no activar nada y escribir `.venv\Scripts\python.exe -m pip install pyyaml jsonschema` y, después, `.venv\Scripts\python.exe validar.py sitio-clinica.yaml`.

```
pip install pyyaml jsonschema
```

Crea tres archivos en esa carpeta con tu editor. Primero `sitio-clinica.yaml`, con la ficha de esta sección. Segundo `esquema-producto.json`:

```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": ["id", "nombre", "fabrica", "estado", "repositorio", "entornos", "politicas"],
  "additionalProperties": false,
  "properties": {
    "id": { "type": "string", "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$" },
    "nombre": { "type": "string", "minLength": 3 },
    "fabrica": { "enum": ["static-web", "web-app", "mobile"] },
    "estado": { "enum": ["draft", "onboarding", "active", "suspended", "archived"] },
    "duena": { "type": "string" },
    "repositorio": { "type": "string" },
    "rama": { "type": "string" },
    "perfil": { "type": "object" },
    "entornos": {
      "type": "array",
      "items": { "enum": ["development", "staging", "production"] },
      "minItems": 1,
      "uniqueItems": true
    },
    "politicas": {
      "type": "object",
      "required": ["produccion"],
      "properties": {
        "produccion": { "enum": ["aprobacion-humana"] },
        "aprobador": { "type": "string" },
        "presupuesto_mision_usd": { "type": "number", "exclusiveMinimum": 0, "maximum": 50 }
      }
    }
  }
}
```

Y tercero, `validar.py`:

```
import json
import sys

import yaml
from jsonschema import Draft202012Validator

ficha = yaml.safe_load(open(sys.argv[1], encoding="utf-8"))
esquema = json.load(open("esquema-producto.json", encoding="utf-8"))

errores = sorted(Draft202012Validator(esquema).iter_errors(ficha), key=lambda e: list(e.path))
if not errores:
    print(f"OK: {ficha['id']} es una ficha válida")
for e in errores:
    donde = "/".join(str(p) for p in e.path) or "(raíz)"
    print(f"ERROR en {donde}: {e.message}")
sys.exit(1 if errores else 0)
```

```
python validar.py sitio-clinica.yaml
```

1. Debe imprimir `OK: sitio-clinica es una ficha válida`.
2. Cambia `estado: draft` por `estado: publicado` y vuelve a correrlo. Anota el mensaje.
3. Devuelve el estado y escribe `produccion`, con la grafía en español en lugar de `production`, en la lista de entornos. Corre otra vez.
4. Cambia `presupuesto_mision_usd: 5` por `500` y corre de nuevo.
5. Agrega un campo inventado, como `color: azul`, en el primer nivel.

**Qué observar:** cada error dice **dónde** está el problema y **qué se esperaba**. El esquema impide estados que no existen, entornos mal escritos, topes de gasto desmedidos y campos de más. Es la misma idea con que la fábrica rechazará una ficha mala antes de que una misión la use.

**La pieza de la fábrica:** El producto es permanente; las misiones son temporales; el conocimiento es versionado.

### Pruébate

- **¿Por qué el producto, y no el repositorio ni el proyecto, es la entidad central?**
  Respuesta: Porque el producto es lo que existe, tiene usuarios y sigue vivo después de cada entrega. Guarda la memoria (repositorio, perfil, políticas, historial) y cada misión nueva parte de su estado actual. Un proyecto se da por terminado; un producto no.
- **¿Qué diferencia hay entre WorkflowDefinition, WorkflowRun y TaskRun?**
  Respuesta: La definición es la receta versionada. La ejecución (run) es una vez que esa receta se corrió para una misión, con la versión que usó. La tarea es un paso concreto de esa ejecución, con su agente, su intento y su estado.
- **Una dependencia se actualiza, las pruebas pasan, la misión termina `succeeded` y al día siguiente se descubre un fallo. ¿Qué estado cambia al restaurar la versión anterior?**
  Respuesta: El del despliegue, que pasa a `rolled_back`. La misión sigue `succeeded` porque la fábrica sí entregó lo que se le pidió: generar y publicar son éxitos distintos.
- **¿Por qué las definiciones de agentes, skills y herramientas se fijan al iniciar la misión?**
  Respuesta: Para que una misión larga no mezcle versiones y para que sea reproducible: ante cualquier duda se abre el registro y se ve con qué trabajó exactamente. Una publicación nueva afecta solo a las misiones que arrancan después.
- **¿Qué guarda una aprobación para que tenga valor?**
  Respuesta: Quién aprobó, el alcance y la huella de lo aprobado. Sin la huella, «aprobado» no dice qué se aprobó y no sirve si el contenido cambia después.
- **¿Qué hace el plano de control con una transición no permitida, por ejemplo de `cancelled` a `running`?**
  Respuesta: La rechaza. Las máquinas de estados evitan que el sistema llegue a un estado imposible, como una misión cancelada que sigue corriendo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el diseño guiado por el dominio (*domain-driven design*) y qué es un «lenguaje ubicuo»?
   Pista: busca «Eric Evans domain-driven design ubiquitous language».
2. ¿Qué es una colisión en una función hash y por qué SHA-256 se considera seguro frente a ellas, mientras que MD5 ya no?
   Pista: busca «hash collision MD5 SHA-256».
3. ¿Qué es el patrón «saga» y cómo ayuda a deshacer los pasos ya hechos cuando un proceso largo falla a mitad?
   Pista: busca «saga pattern compensating transaction».
4. ¿Qué diferencia hay entre YAML y JSON y por qué los archivos de configuración suelen escribirse en YAML?
   Pista: busca «YAML vs JSON configuration».
5. ¿Qué es el versionado semántico (los tres números de `0.1.0`) y qué promete cada uno?
   Pista: busca «semantic versioning».

### Para saber más

- [JSON Schema: Understanding JSON Schema](https://json-schema.org/understanding-json-schema) · guía, en inglés
- [Documentación de PyYAML](https://pyyaml.org/wiki/PyYAMLDocumentation) · documentación, en inglés
- [Documentación de jsonschema para Python](https://python-jsonschema.readthedocs.io/en/stable/) · documentación, en inglés
- [DevOps: Git, el sistema de versiones](https://aaramirez.github.io/devops/02-git.html) · curso hermano
