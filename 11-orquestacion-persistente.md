---
titulo: "La orquestación persistente con Temporal"
curso: "Fábricas de software"
posicion: "Capítulo 11 de 26"
url: https://aaramirez.github.io/fabricas-de-software/11-orquestacion-persistente.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La orquestación persistente con Temporal

*Una misión dura minutos, a veces días: clona, construye, abre un PR (la solicitud de integrar una rama) y espera que una persona la apruebe. En ese tiempo se reinicia un servidor, falla una llamada y alguien tarda un fin de semana en contestar. El orquestador persistente es lo que hace que la misión siga donde estaba, sin repetir lo que ya hizo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/11-orquestacion-persistente.html.

## Workflow y actividad: código determinista y efectos externos

Una misión no es una llamada a una función: es una **secuencia larga de pasos con efectos** (preparar una rama, llamar a un agente, abrir un PR, publicar un release), con esperas en medio, y que debe terminar bien aunque se caiga una máquina. Si esa secuencia fuera un programa común, un reinicio del proceso a mitad de camino la perdería. Si fuera una tabla de estados en la base de datos con un temporizador, cada paso necesitaría código para saber por dónde iba, qué falló y qué reintentar. La **ejecución duradera** (*durable execution*) resuelve esto de otra manera: el programa se escribe como código normal y la plataforma guarda su progreso para reanudarlo en otra máquina.

**Temporal** es la plataforma de ejecución duradera de código abierto que el diseño de la fábrica elige para esto, con su **SDK** (*Software Development Kit*, la biblioteca para programarlo) de TypeScript (https://docs.temporal.io/develop/typescript). Es un ejemplo del mercado, no el único: Restate, Inngest, DBOS, AWS Step Functions o Azure Durable Functions resuelven el mismo problema con otros compromisos. A diciembre de 2026, la práctica de este capítulo usa la **CLI** (*Command Line Interface*, la herramienta de línea de comandos) de Temporal 1.10, con el servidor 1.32, y el SDK de TypeScript 1.28.

> **Imagínalo así.** Piensa en el cuaderno de bitácora de un barco. Cada decisión y cada hecho se anota en orden: «zarpamos», «cambiamos de rumbo», «recibimos el aviso». Si el capitán se enferma y lo reemplaza otro, el nuevo lee la bitácora y sabe exactamente dónde está el barco, sin que nadie le cuente nada de memoria. Temporal es esa bitácora, y el worker es quien lee y escribe en ella.

Temporal separa el trabajo en dos mundos con reglas distintas:

- Un **workflow** (*workflow*, «flujo de trabajo») es la función que decide **el orden**: «prepara la rama, después abre el PR, después espera la aprobación, después publica». Su código debe ser **determinista**: dado el mismo historial, toma siempre las mismas decisiones. Por eso no lee el reloj, no usa números al azar, no hace llamadas de red ni toca archivos. El SDK de TypeScript lo ejecuta en un entorno aislado, donde incluso `Date` y `Math.random` están sustituidos por versiones deterministas.
- Una **actividad** (*activity*) es la función que hace **un efecto**: clonar, escribir un archivo, llamar a un agente, abrir un PR. Es código normal, sin restricciones, y puede fallar, tardar y repetirse. Cada una lleva su plazo y su política de reintentos.

El **worker** (*worker*) es el proceso de la fábrica que ejecuta ambos: pide trabajo a una **cola de tareas** (*task queue*), que en el curso se llama `fabrica-misiones`, y devuelve los resultados al servicio de Temporal. El servicio es quien guarda el progreso.

*Diagrama: **Dónde vive cada estado.** El plano de control guarda el estado de negocio (productos, misiones, aprobaciones) en PostgreSQL. Un despachador inicia el workflow en Temporal, que guarda el estado de ejecución (la historia de eventos y las colas). El worker sondea la cola y ejecuta dos mundos: el código del workflow, determinista y sin efectos, y las actividades, que sí los tienen. Abajo, el reparto de responsabilidades.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/11-orquestacion-persistente.html#11-diagrama-1))

Esa división de estado es la regla del diseño: **el plano de control conserva el estado de negocio y Temporal el de ejecución**. Si el plano de control quiere saber «¿qué misiones hay y quién aprobó?», pregunta a su base de datos. Si quiere saber «¿en qué paso va la misión M-0001?», pregunta a Temporal. Git sigue siendo la fuente de verdad del código, y los artefactos se identifican por su huella. Las operaciones externas viven en actividades, nunca en el workflow.

Este es el workflow de la misión que recorrerá la práctica, con cuatro pasos. Aún no lo corras: la práctica viene en la siguiente sección.

```
// flujos.ts: el workflow. Código determinista: nada de reloj, azar ni red aquí; todo eso va en actividades.
import { proxyActivities, defineSignal, defineQuery, setHandler, condition } from "@temporalio/workflow";
import type * as actividades from "./actividades.js";

const { prepararRama, abrirPR, publicarRelease } = proxyActivities<typeof actividades>({
  startToCloseTimeout: "40 seconds",
  retry: { initialInterval: "1 second", maximumAttempts: 3 },
});

export const aprobar = defineSignal<[string]>("aprobar");
export const estadoConsulta = defineQuery<string>("estado");

export async function mision(misionId: string): Promise<string> {
  let estado = "running";
  let aprobadoPor: string | undefined;
  setHandler(estadoConsulta, () => estado);
  setHandler(aprobar, (quien) => { aprobadoPor = quien; });

  const rama = await prepararRama(misionId);
  const pr = await abrirPR(rama, `sitio-clinica-create-${misionId.slice(3)}`);

  estado = "awaiting_approval";
  await condition(() => aprobadoPor !== undefined);

  estado = "running";
  const release = await publicarRelease(misionId);
  estado = "succeeded";
  return `${misionId}: ${release}, PR ${pr}, aprobó ${aprobadoPor}`;
}
```

Fíjate en que parece una función ordinaria: cada `await` sobre una actividad es un paso con efectos que se ejecuta en el worker, y `condition` es una espera que puede durar días. Lo que no se ve es la magia: si el proceso muere en el segundo `await`, el workflow no empieza de cero.

## Historia de eventos y reanudación tras reiniciar el worker

¿Cómo se reanuda un programa que murió a mitad de camino? Temporal no guarda la memoria del proceso: guarda la **historia de eventos** (*event history*), una lista ordenada de todo lo que le pasó al workflow: «empezó», «se programó la actividad `prepararRama`», «la actividad terminó con este resultado», «llegó la señal». Cada evento se escribe antes de que el workflow avance.

Cuando un worker nuevo recibe el trabajo, **reproduce** (*replay*) el código del workflow contra esa historia. Al llegar a `await prepararRama(...)`, el SDK no ejecuta la actividad otra vez: mira en la historia, ve que ya terminó con ese resultado y se lo da al código. Así, el worker llega exactamente al punto donde estaba la misión y continúa con lo que falta. Por eso el código del workflow debe ser determinista: la reproducción tiene que tomar las mismas decisiones que la ejecución original.

*Diagrama: **La caída de un worker y la reanudación.** El tiempo corre hacia abajo entre tres carriles. El worker A empieza `prepararRama` y muere. Temporal no recibe respuesta y, al vencer el plazo, da por perdido el intento. Cuando el worker B arranca, pide la historia, reproduce el workflow sin repetir lo ya hecho y ejecuta de nuevo la actividad que se perdió. Los eventos con borde punteado son internos: mientras queden reintentos no se escriben en la historia, donde solo aparecen la actividad programada, el inicio del intento que cuenta y su resultado.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/11-orquestacion-persistente.html#11-diagrama-2))

Dos consecuencias que conviene entender bien:

- **Lo que ya terminó no se repite; lo que estaba a medias, sí.** La actividad que se estaba ejecutando cuando murió el worker se reintenta desde el principio. Por eso las actividades deben ser seguras de repetir (la siguiente sección).
- **La historia crece.** Una misión larga con muchos pasos acumula eventos, y Temporal fija límites (a diciembre de 2026, el workflow se termina al pasar de 51.200 eventos y avisa desde los 10.240). Una misión normal queda muy por debajo; para procesos que no terminan nunca existe **Continue-As-New** (*continuar como nuevo*), que cierra la ejecución y empieza otra con el estado esencial.

Para probarlo de verdad necesitas el servidor de desarrollo de Temporal: un binario de un solo archivo, sin Docker y sin cuenta.

### Práctica (en la terminal): Un workflow de TypeScript con dos actividades en el servidor de desarrollo de Temporal: detén el worker y vuelve a arrancarlo

Vas a correr una versión pequeña de la misión M-0001: preparar una rama (25 segundos), abrir un PR, esperar una aprobación y publicar. Mientras `prepararRama` trabaja, vas a detener el worker de golpe, a volver a arrancarlo y a mirar cómo la misión sigue sola. Necesitas Node 22 o más nuevo y tres terminales abiertas. No hace falta cuenta ni Docker, y nada sale de tu máquina: las actividades solo escriben archivos en una carpeta `salida/`.

**Terminal 1: el servidor.** Instala la CLI de Temporal (un binario) y arranca el servidor de desarrollo:

```
# Windows (PowerShell)
Invoke-WebRequest -Uri "https://temporal.download/cli/archive/latest?platform=windows&arch=amd64" -OutFile temporal.zip
Expand-Archive temporal.zip -DestinationPath temporal-cli
$env:Path += ";$PWD\temporal-cli"
temporal server start-dev

# macOS
brew install temporal
temporal server start-dev

# Linux
curl -sSf https://temporal.download/cli.sh | sh
export PATH="$PATH:$HOME/.temporalio/bin"
temporal server start-dev
```

Déjala corriendo. Tarda unos segundos; cuando termine, abre la interfaz en http://localhost:8233.

**Terminal 2: el proyecto y el worker.** Crea la carpeta de trabajo y las dependencias (la instalación tarda un minuto o dos):

```
# Windows (PowerShell)
mkdir fabrica-practicas\cap11\src
cd fabrica-practicas\cap11

# macOS y Linux
mkdir -p fabrica-practicas/cap11/src
cd fabrica-practicas/cap11
```

```
npm init -y
npm pkg set type=module
npm install @temporalio/client @temporalio/worker @temporalio/workflow @temporalio/activity tsx
```

Si `npm` avisa de paquetes con scripts de instalación sin aprobar, la práctica funciona igual. Crea en `src/` el archivo `flujos.ts` con el workflow de la sección anterior, y estos tres:

```
// src/actividades.ts: los efectos externos de la misión. Aquí sí se puede escribir, esperar y fallar.
import { Context } from "@temporalio/activity";
import { existsSync, mkdirSync, readFileSync, writeFileSync, appendFileSync } from "node:fs";

mkdirSync("salida", { recursive: true });
const bitacora = (texto: string) =>
  appendFileSync("salida/bitacora.log", `${new Date().toISOString().slice(11, 19)} ${texto}\n`);
const dormir = (ms: number) => new Promise((r) => setTimeout(r, ms));

export async function prepararRama(misionId: string): Promise<string> {
  bitacora(`prepararRama ${misionId}: empieza`);
  await dormir(25_000); // simula clonar el repositorio: tiempo para detener el worker
  bitacora(`prepararRama ${misionId}: termina`);
  return `mission/${misionId}`;
}

// Idempotente: la clave decide el nombre del archivo. Si el PR de esa clave ya existe, lo devuelve y no crea otro.
export async function abrirPR(rama: string, claveIdempotencia: string): Promise<string> {
  const intento = Context.current().info.attempt;
  const idempotente = process.env.SIN_IDEMPOTENCIA !== "1"; // solo para el experimento de la práctica
  const archivo = `salida/pr-${claveIdempotencia}${idempotente ? "" : `-intento${intento}`}.json`;
  bitacora(`abrirPR intento ${intento} (${claveIdempotencia})`);
  if (idempotente && existsSync(archivo)) {
    bitacora("abrirPR: el PR ya existía, se devuelve el mismo");
    return JSON.parse(readFileSync(archivo, "utf8")).url;
  }
  const url = `http://127.0.0.1:3000/fabrica/sitio-clinica/pulls/${Date.now() % 1000}`;
  writeFileSync(archivo, JSON.stringify({ rama, url }));
  bitacora(`abrirPR: PR creado ${url}`);
  // El PR ya existe, pero la respuesta se pierde: el workflow solo ve un fallo y reintenta.
  if (intento === 1) throw new Error("se perdió la respuesta del servidor de Git");
  return url;
}

export async function publicarRelease(misionId: string): Promise<string> {
  bitacora(`publicarRelease ${misionId}`);
  return "r-0001";
}
```

```
// src/worker.ts: el proceso que ejecuta workflows y actividades. Se puede detener y volver a arrancar.
import { Worker, NativeConnection } from "@temporalio/worker";
import { fileURLToPath } from "node:url";
import * as actividades from "./actividades.js";

const conexion = await NativeConnection.connect({ address: "127.0.0.1:7233" });
const worker = await Worker.create({
  connection: conexion,
  taskQueue: "fabrica-misiones",
  workflowsPath: fileURLToPath(new URL("./flujos.ts", import.meta.url)),
  activities: actividades,
});
console.log("worker escuchando la cola fabrica-misiones");
await worker.run();
```

```
// src/cliente.ts: lanza la misión (o la consulta, o la aprueba) con un ID determinista: una misión, un workflow.
import { Client, Connection } from "@temporalio/client";
import { mision, aprobar, estadoConsulta } from "./flujos.js";

const [orden = "iniciar", misionId = "M-0001"] = process.argv.slice(2);
const cliente = new Client({ connection: await Connection.connect({ address: "127.0.0.1:7233" }) });
const id = `mission-${misionId}`;

if (orden === "iniciar") {
  const h = await cliente.workflow.start(mision, { taskQueue: "fabrica-misiones", workflowId: id, args: [misionId] });
  console.log("iniciada", h.workflowId, "run", h.firstExecutionRunId);
} else if (orden === "estado") {
  console.log(await cliente.workflow.getHandle(id).query(estadoConsulta));
} else if (orden === "aprobar") {
  await cliente.workflow.getHandle(id).signal(aprobar, "lucia.paredes");
  console.log("señal enviada");
} else if (orden === "resultado") {
  console.log(await cliente.workflow.getHandle(id).result());
}
```

Arranca el worker. La primera vez tarda unos 20 segundos en empaquetar el workflow; espera a que escriba «worker escuchando la cola fabrica-misiones»:

```
npx tsx src/worker.ts
```

**Terminal 3: la misión.** Desde la misma carpeta `fabrica-practicas/cap11`, lanza la misión M-0001 y mira la bitácora:

```
npx tsx src/cliente.ts iniciar M-0001
```

```
# Windows (PowerShell)
Get-Content salida\bitacora.log -Wait

# macOS y Linux
tail -f salida/bitacora.log
```

1. En cuanto la bitácora diga `prepararRama M-0001: empieza`, **cierra de golpe la ventana de la terminal 2** (la del worker). No uses Ctrl+C: queremos simular una caída, no un cierre ordenado.
2. Abre una terminal nueva en la misma carpeta y vuelve a arrancar el worker con el mismo comando. Mira la bitácora y la interfaz de Temporal (http://localhost:8233, el workflow `mission-M-0001`).
3. **Un ID, una misión.** Cuando la misión llegue a esperar la aprobación (aún sin aprobar), relanza el mismo comando y busca, en la pila de error que imprime, el nombre `WorkflowExecutionAlreadyStartedError`:

```
npx tsx src/cliente.ts iniciar M-0001
```

4. Consulta el estado, aprueba la misión y mira el resultado:

```
npx tsx src/cliente.ts estado M-0001
npx tsx src/cliente.ts aprobar M-0001
npx tsx src/cliente.ts resultado M-0001
```

5. Mira la historia completa con la CLI (en Windows, en una terminal donde hayas agregado `temporal-cli` al `Path`):

```
temporal workflow show --workflow-id mission-M-0001
```

6. **Idempotencia.** Detén el worker, borra la carpeta `salida` y arráncalo otra vez sin la protección de idempotencia. Lanza una misión nueva y cuenta los archivos `pr-*` de `salida`:

```
# Windows (PowerShell)
$env:SIN_IDEMPOTENCIA = "1"
npx tsx src/worker.ts

# macOS y Linux
SIN_IDEMPOTENCIA=1 npx tsx src/worker.ts
```

```
npx tsx src/cliente.ts iniciar M-0002
```

**Qué observar:** la bitácora muestra `prepararRama` empezando **dos veces** (la segunda con el worker nuevo, unos 40 segundos después de la primera: el plazo de la actividad) y terminando una sola. La misión no se relanzó: el segundo worker retomó la misma. En la historia de `temporal workflow show` no hay un segundo evento de inicio del workflow, solo la actividad programada una vez, iniciada y completada. El estado queda en `awaiting_approval` hasta que llega la señal, y relanzar `iniciar M-0001` en ese tiempo no crea una segunda misión: Temporal rechaza el duplicado. En `abrirPR`, el intento 1 crea el PR y falla a propósito; con la clave de idempotencia, el intento 2 devuelve el mismo PR (un solo archivo `pr-*`); sin ella (paso 6) quedan **dos** PRs para la misma misión. Los tiempos varían unos segundos según tu máquina. El servidor de desarrollo guarda todo en memoria: al cerrarlo se pierde la historia, a menos que lo arranques con `--db-filename`.

Ahora mira el mismo recorrido con la historia desplegada y cambia cuándo muere el worker, qué plazo tiene cada actividad y si el efecto es idempotente:

> **Laboratorio interactivo: Mata el worker a mitad de una misión y mira la historia reanudar sin duplicar el PR**
>
> Elige en qué momento muere el worker, cuánto tarda en volver y el plazo de las actividades, y marca o desmarca la idempotencia de `abrirPR`. La tabla muestra la historia de eventos con los tiempos. Busca el caso en que se crean dos PRs, el plazo que hace fallar a la actividad aunque nada se caiga, y el que hace lenta la recuperación.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/11-orquestacion-persistente.html#11-lab-1

## Reintentos, plazos y efectos idempotentes

Una actividad se ejecuta en el mundo real, y el mundo real falla: el servidor de Git no responde, el modelo tarda, la red parpadea. Temporal ofrece dos herramientas para manejarlo, y se diseñan juntas.

**Los plazos** (*timeouts*) limitan cuánto puede tardar la actividad. Los tres más importantes:

- **`StartToClose`**: cuánto puede durar **un intento**, desde que un worker lo recoge hasta que responde. Es el que detecta que un worker murió: si pasa el plazo sin respuesta, el intento se da por perdido y se reintenta. Hay que fijar este o el tercero.
- **`ScheduleToStart`**: cuánto puede esperar en la cola antes de que un worker la tome. Sirve para detectar que no hay workers.
- **`ScheduleToClose`**: el total, de todos los intentos y las esperas, desde que se programó.

Una actividad larga puede además enviar **latidos** (*heartbeats*): avisos periódicos de que sigue viva. Si deja de latir, Temporal la da por perdida sin esperar el plazo completo, y por esa vía la actividad se entera de que la cancelaron. Para un agente que trabaja 15 minutos, los latidos son preferibles a un `StartToClose` enorme.

**Los reintentos** (*retries*) los gobierna una política: el intervalo inicial, el coeficiente de crecimiento, el intervalo máximo y el número máximo de intentos. Por omisión, una actividad se reintenta **sin límite**, con 1 segundo de espera inicial que se duplica en cada intento hasta un tope de 100 segundos, según la documentación. En la fábrica se limita (el desarrollador tiene 3 intentos, el mismo límite que su definición de agente) y se distinguen dos clases de fallo: los **transitorios** (red, servidor ocupado), que se reintentan, y los **no reintentables** (un argumento inválido, un presupuesto agotado), que no tiene sentido repetir y se marcan así con un error de aplicación no reintentable.

*Diagrama: **Reintentos, plazos e idempotencia.** Arriba, una actividad que falla dos veces y tiene éxito en el tercer intento, con las esperas crecientes entre intentos. En el medio, los plazos sobre una misma línea de tiempo y el latido. Abajo, el caso central: el primer intento crea el PR y se pierde la respuesta; el reintento, con la misma clave, encuentra el PR y devuelve el mismo, en vez de abrir otro.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/11-orquestacion-persistente.html#11-diagrama-3))

Los reintentos traen un problema de fondo: **el intento fallido pudo haber hecho su efecto**. Un PR se abrió, pero el worker murió antes de avisar; un mensaje se envió, pero la respuesta se perdió. Reintentar sin más duplica el efecto. La solución es hacer la actividad **idempotente** (*idempotent*): ejecutarla dos veces tiene el mismo resultado que ejecutarla una. La técnica general es la **clave de idempotencia** (*idempotency key*): un identificador estable del «qué» que se quiere lograr, que acompaña al pedido, de modo que el sistema que lo recibe reconoce el repetido y devuelve el resultado anterior.

En la fábrica la clave sale de datos que no cambian entre intentos: el identificador de la misión y el del paso. Para `abrirPR` es `sitio-clinica-create-001` (en la práctica todas las misiones usan `create`; la de M-0002 en el resto del curso es `sitio-clinica-servicios-001`) o, en general, el ID del workflow más el de la actividad. El plano de control ya usa la misma idea para crear misiones (la clave de ejemplo `sitio-clinica-servicios-001` del capítulo 6). Cada actividad con efecto externo debe hacerse idempotente de alguna de estas maneras:

- **Buscar antes de crear** (como en la práctica): consultar si ya existe el PR de esa rama.
- **Una clave que el sistema destino respeta**: muchas **API** (*Application Programming Interface*, la interfaz con que un programa le pide cosas a otro) aceptan una cabecera de idempotencia.
- **Un efecto naturalmente repetible**: «poner el puntero `actual` en `r-0003`» da el mismo resultado las veces que se haga.

El laboratorio anterior ya lo mostró: con la idempotencia desmarcada, el reintento del PR deja dos.

## ID determinista: una misión, un workflow

Hay una segunda fuente de duplicados, anterior a las actividades: que **la misma misión** se inicie dos veces. El plano de control crea la misión y su evento de inicio en una sola transacción (el patrón *outbox* del capítulo 6), y un **despachador** lee esa bandeja y arranca el workflow en Temporal. El despachador es un proceso que también puede caerse y repetir su trabajo: puede intentar iniciar la misma misión dos veces.

La defensa es el **identificador de workflow** (*workflow ID*). Temporal garantiza que a la vez hay como mucho **una ejecución en marcha** con un ID dado en un espacio de nombres. Si el ID se deriva de la misión (`mission-M-0001`), un segundo intento de iniciar la misma misión falla con un error de «ya iniciado», y el despachador lo toma como éxito: la misión ya está corriendo.

En la práctica lo pruebas en el paso 3: el cliente inicia con `workflowId: "mission-M-0001"`, y si lanzas `iniciar M-0001` otra vez mientras la misión corre, el segundo intento se rechaza con `WorkflowExecutionAlreadyStartedError` (repetir `temporal workflow start` desde la CLI con el mismo ID, en cambio, devuelve la misma ejecución sin error, como viste en el capítulo 4). Dos reglas lo completan:

- **Política de reutilización del ID** (*reuse policy*): decide si, **una vez terminada** la misión, se puede iniciar otro workflow con el mismo ID. Por omisión se permite; para una misión que no debe repetirse (publicar `r-0001`), conviene rechazar el duplicado.
- **Política de conflicto del ID** (*conflict policy*): decide qué pasa si el ID está **en uso por una ejecución viva**: fallar (el valor por omisión), usar la existente o terminar la vieja.

El mismo truco sirve para **serializar**. El diseño pide serializar las promociones por entorno (dos misiones sobre el mismo producto no deben publicar a la vez). Un workflow de promoción con ID `promocion-sitio-clinica-production` es una cola de uno: solo una ejecución a la vez, y las demás esperan o fallan según la política.

Otra forma de duplicar es que el **cliente** repita el pedido (el reintento de un `POST` (la petición HTTP que crea algo) que devolvió un tiempo de espera). Para eso el plano de control exige la clave de idempotencia al crear la misión: la misma clave devuelve la misma misión, que apunta al mismo workflow. Son dos capas, y se necesitan las dos: la clave evita misiones duplicadas; el ID evita workflows duplicados para una misma misión.

## Señales y consultas: la aprobación humana que espera

El workflow de la fábrica tiene que **esperar a una persona**: Lucía Paredes debe aprobar el alcance antes de construir y el paso a producción antes de publicar. Esa persona puede tardar una hora o un fin de semana. En el código es una línea: `await condition(() => aprobadoPor !== undefined)`.

¿Cómo llega la aprobación al workflow? Con una **señal** (*signal*): un mensaje que un cliente envía a un workflow en marcha, que Temporal escribe en su historia y que el workflow recibe con un manejador. En el ejemplo, `aprobar("lucia.paredes")` activa el manejador, que guarda quién aprobó, y la condición se cumple. Lo opuesto es la **consulta** (*query*): una pregunta de solo lectura al workflow, que responde con su estado actual sin cambiarlo y sin escribir en la historia. El portal la usa para mostrar `awaiting_approval`. Existe también la **actualización** (*update*), que combina las dos cosas: cambia el estado, puede validar la entrada y devuelve un resultado a quien la envió.

*Diagrama: **Una aprobación que espera.** El workflow de la misión M-0001 espera con `condition`. Desde el portal o la CLI llega la señal `aprobar`, que queda en la historia, y el workflow continúa. En paralelo, cualquier cliente puede consultar el estado sin alterar nada. Abajo, tres reglas: aprobar algo concreto, esperar es casi gratis y la señal que llega antes de tiempo.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/11-orquestacion-persistente.html#11-diagrama-4))

Tres detalles que separan un diseño correcto de uno frágil:

- **Esperar no cuesta casi nada.** No hay un hilo dormido ni un proceso vivo: el workflow en espera es una entrada en la historia. Puede esperar semanas y sobrevivir a que se reinicie todo.
- **La aprobación debe ser de algo concreto.** El diseño guarda una `Approval` con el actor, el alcance y la **huella** de lo aprobado. Una señal que solo dijera «sí» podría aplicarse a un alcance que cambió después. La señal lleva el identificador de la aprobación, y la actividad que publica verifica en el plano de control que corresponde a la huella actual.
- **El plazo importa.** Una espera sin límite es una misión fantasma. `condition` acepta un tiempo máximo y devuelve si se cumplió o venció, así el workflow puede decidir: recordar, escalar o cancelar y compensar.

```
// esperar la aprobación, con plazo de 72 horas
const aprobada = await condition(() => aprobadoPor !== undefined, "72 hours");
if (!aprobada) {
  estado = "cancelled";
  await cerrarPR(pr);   // compensación: la sección siguiente
  return `${misionId}: cancelada por falta de aprobación`;
}
```

Hay un caso de borde clásico: la señal que llega **antes** de que la misión exista. Enviar una señal a un workflow que no ha iniciado falla, y la aprobación se pierde en silencio si nadie revisa el error. Si eso es posible en tu diseño, usa **`signalWithStart`**: un solo pedido que inicia el workflow si hace falta y le entrega la señal. Pruébalo con los tiempos de la aprobación:

> **Laboratorio interactivo: Una aprobación que espera: envía la señal tarde, temprano o nunca**
>
> Elige cuándo llega la señal «aprobar», el plazo de la aprobación y qué hace el workflow al vencer. Activa o no `signalWithStart` y simula la caída del worker. La línea de tiempo muestra la espera y los eventos. Busca el caso en que la aprobación se pierde sin que nadie lo note, y qué ocurre con una señal que llega después de la cancelación.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/11-orquestacion-persistente.html#11-lab-2

## Cancelación ordenada y compensaciones

A veces una misión debe detenerse a la mitad: la persona se arrepintió, se agotó el presupuesto, el requerimiento cambió. Una cancelación brusca deja basura afuera: una rama sin dueño, un PR abierto, un sandbox encendido. La cancelación de una misión es un proceso **ordenado**.

Temporal distingue dos formas de detener un workflow. La **cancelación** (*cancellation*) es una petición cortés: el workflow recibe una excepción de cancelación en el punto donde estaba esperando y puede **limpiar** antes de terminar. La **terminación** (*termination*) lo mata sin avisar, sin permitirle limpiar; se reserva para workflows atascados. La fábrica usa la primera, desde `POST /v1/missions/:id/cancel`, que **pide** cancelar y no garantiza que ya esté cancelado cuando responde.

La limpieza se llama **compensación** (*compensation*): una acción que deshace el efecto de un paso ya cumplido. Cada paso con efecto tiene la suya, y se ejecutan en **orden inverso** al de los pasos: lo último que se hizo es lo primero que se deshace. Es el patrón conocido como **saga**.

*Diagrama: **Cancelar con compensaciones.** Arriba, los cuatro pasos de una misión y lo que cada uno deja afuera. Si el cliente cancela con el PR abierto, el workflow ejecuta las compensaciones en orden inverso: cerrar el PR, borrar la rama y destruir el sandbox, dentro de un alcance que no se puede cancelar. Abajo, las reglas de una compensación y la excepción: lo ya publicado se restaura con una misión de rollback.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/11-orquestacion-persistente.html#11-diagrama-5))

```
import { CancellationScope, isCancellation } from "@temporalio/workflow";

try {
  const pr = await abrirPR(rama, clave);
  await condition(() => aprobadoPor !== undefined);
  await publicarRelease(misionId);
} catch (err) {
  if (isCancellation(err)) {
    // La cancelación ya llegó: la limpieza corre en un alcance que no se puede cancelar.
    await CancellationScope.nonCancellable(async () => {
      await cerrarPR(clave);
      await borrarRama(rama);
      await destruirSandbox(misionId);
    });
  }
  throw err;
}
```

Cuatro reglas para que las compensaciones funcionen:

1. **Son actividades**, con su plazo, sus reintentos y su idempotencia. Cerrar un PR ya cerrado no debe fallar.
2. **Corren aunque el workflow esté cancelado**, por eso el alcance no cancelable: sin él, la propia cancelación detendría la limpieza.
3. **Una actividad en curso solo se entera de la cancelación si manda latidos.** Una actividad larga que no late termina su intento antes de enterarse.
4. **Lo publicado no se compensa con código.** Si el release ya llegó a producción, «deshacer» es otra misión (M-0005, el rollback) que cambia el puntero con su propia aprobación. Cancelar la primera no revierte el efecto.

El caso de la fábrica «agotar el presupuesto y cancelar sin publicar cambios» sigue exactamente este camino: la misión se cancela, se compensan los efectos y no se publica nada.

## Versionar workflows sin romper los que están en marcha

Las misiones duran días. Si cambias el código del workflow en esa ventana (por ejemplo, para agregar un paso de revisión de accesibilidad), las misiones que ya empezaron tienen una historia que **no coincide** con el código nuevo. Al reproducirla, el workflow nuevo encuentra que, en el punto donde la historia dice «siguió con esperar la aprobación», el código dice «ahora revisa la accesibilidad». Temporal lo detecta y falla con un **error de no determinismo** (*nondeterminism error*). Es el costo de la reproducción: el código nuevo debe poder explicar la historia vieja.

> **Imagínalo así.** Piensa en una receta que ya se está cocinando en varias cocinas a la vez. Si cambias la receta a mitad del día, los cocineros que van por el paso 5 no pueden empezar a seguir la versión nueva sin más: les faltaría un ingrediente del paso 3 que la nueva pide. Hace falta una nota que diga «a quien ya pasó el paso 3, no se le aplica».

Hay dos estrategias, que se pueden combinar:

**Parchear el código con `patched()`.** La función `patched("identificador")` devuelve `true` para las ejecuciones **nuevas** (que registran una marca en la historia) y para las que ya tienen la marca, y `false` para las que empezaron antes y no la tienen. El código nuevo se protege así, y las dos ramas conviven. El proceso tiene tres pasos: **parchear** (agregar el cambio detrás de `patched`), **esperar** (que terminen todas las misiones del código viejo, lo que se ve con una consulta de visibilidad en Temporal) y **retirar** (marcar el parche con `deprecatePatch` y, después, quitar la rama vieja).

```
await abrirPR(rama, clave);
if (patched("revision-accesibilidad")) {
  await revisarAccesibilidad(rama);   // paso nuevo: solo para misiones nuevas
}
await esperarAprobacion();
```

*Diagrama: **Dos versiones conviven.** Tras el despliegue, la misión M-0007 (empezó antes) sigue el camino viejo al reproducirse, porque su historia no tiene la marca, y la M-0008 (empieza después) registra la marca y ejecuta el paso nuevo. Abajo, los tres pasos del cambio: parchear, esperar y retirar.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/11-orquestacion-persistente.html#11-diagrama-6))

**Versionar los workers.** En lugar de ramas dentro del código, se despliegan **versiones de workers** (*Worker Versioning*): cada versión del código corre en workers etiquetados, y las misiones en marcha quedan **ancladas** (*pinned*) a la versión con la que empezaron, mientras las nuevas usan la última. No hace falta `patched` para los cambios incompatibles; el costo es operar dos versiones a la vez. Es el camino para cambios grandes, y `patched` para ajustes pequeños ([documentación de versionado](https://docs.temporal.io/develop/typescript/workflows/versioning)).

Y una red de seguridad antes de desplegar: el SDK permite **reproducir historias reales contra el código nuevo** (`Worker.runReplayHistory`) en una prueba. Si alguna historia exportada de una misión vieja rompe, el cambio no pasa. En la fábrica esa prueba pertenece al conjunto de pruebas del monorepo.

El orquestador es la última pieza de la plataforma. Con la puerta a los modelos (capítulo 5), el plano de control (6), los registros (7), el runtime del agente (8), la puerta de herramientas (9), los sandboxes (10) y este capítulo, la fábrica puede ejecutar una misión de punta a punta sin perderla por el camino. Lo que falta es una **línea de producción** que use todo esto: la Static Web Factory del siguiente capítulo.

**Workflows reanudables con efectos idempotentes.**

### Pruébate

- **¿Qué va en el workflow y qué va en una actividad?**
  Respuesta: En el workflow va la decisión del orden de los pasos, con código determinista (sin reloj, azar, red ni archivos). En las actividades van los efectos: clonar, escribir, llamar al agente, abrir el PR.
- **¿Cómo sabe un worker nuevo por dónde iba la misión si el anterior murió?**
  Respuesta: Pide a Temporal la historia de eventos y reproduce el código del workflow contra ella. Lo que ya terminó se toma de la historia sin ejecutarlo otra vez, y continúa con lo que falta.
- **La actividad `abrirPR` creó el PR y el worker murió antes de avisar. ¿Qué pasa y cómo se evita el duplicado?**
  Respuesta: Temporal reintenta la actividad al vencer el plazo. Si no es idempotente, abre otro PR. Se evita con una clave de idempotencia estable (misión y paso) que lleve a buscar el PR existente o a que el destino reconozca el repetido.
- **¿Por qué el ID del workflow se deriva de la misión (`mission-M-0001`)?**
  Respuesta: Porque Temporal admite una sola ejecución viva por ID: si el despachador intenta iniciar la misma misión dos veces, el segundo intento falla con «ya iniciado» y no hay dos workflows para una misión.
- **¿Para qué sirve `signalWithStart`?**
  Respuesta: Para enviar una señal a un workflow que quizá no exista todavía: inicia el workflow si hace falta y le entrega la señal en el mismo pedido, así una aprobación temprana no se pierde.
- **¿Qué diferencia hay entre cancelar y terminar un workflow, y por qué la fábrica cancela?**
  Respuesta: La cancelación es una petición que el workflow puede atender limpiando (compensaciones en orden inverso); la terminación lo mata sin dejarlo limpiar. La fábrica cancela para no dejar ramas, PRs ni sandboxes huérfanos.
- **¿Qué hace `patched()` y cuándo se retira el parche?**
  Respuesta: Protege un cambio de código: da `true` a las ejecuciones nuevas y a las que ya tienen la marca, y `false` a las que empezaron antes. Se retira, con `deprecatePatch` y luego quitando la rama vieja, cuando ya no quedan ejecuciones viejas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la ejecución duradera (*durable execution*) y en qué se diferencia de una cola de mensajes con reintentos?
   Pista: busca «durable execution vs message queue».
2. ¿Qué es una transacción distribuida con confirmación en dos fases (*two-phase commit*, 2PC) y por qué una saga la evita?
   Pista: busca «two-phase commit vs saga pattern».
3. ¿Qué es un espacio de nombres (*namespace*) en Temporal y para qué se separa en varios?
   Pista: busca «Temporal namespace isolation».
4. ¿Qué es *event sourcing* y qué ventajas y costos trae frente a guardar solo el estado actual?
   Pista: busca «event sourcing pattern».
5. ¿Cómo funciona el *backoff* exponencial con *jitter* y por qué ayuda cuando muchos clientes reintentan a la vez?
   Pista: busca «exponential backoff jitter».

### Para saber más

- [Temporal: workflows](https://docs.temporal.io/workflows) · documentación, en inglés
- [Temporal: historia de eventos](https://docs.temporal.io/encyclopedia/event-history) · documentación, en inglés
- [Temporal: SDK de TypeScript](https://docs.temporal.io/develop/typescript) · documentación, en inglés
- [Temporal: versionado en TypeScript](https://docs.temporal.io/develop/typescript/workflows/versioning) · documentación, en inglés
- [Temporal: CLI](https://docs.temporal.io/cli) · documentación, en inglés
- [Temporal: identificador de workflow](https://docs.temporal.io/workflow-execution/workflowid-runid) · documentación, en inglés
