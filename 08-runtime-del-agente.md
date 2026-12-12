---
titulo: "El runtime del agente y su adaptador"
curso: "Fábricas de software"
posicion: "Capítulo 08 de 26"
url: https://aaramirez.github.io/fabricas-de-software/08-runtime-del-agente.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El runtime del agente y su adaptador

*La fábrica no depende de un agente de código en particular: le pone delante un contrato propio y un adaptador que traduce. Así el agente que escribe el sitio es una pieza reemplazable, con plazo, intentos y salida que la fábrica puede verificar en lugar de creer.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/08-runtime-del-agente.html.

## El contrato AgentRuntime: misión, tarea, espacio de trabajo, skills, objetivo y plazo

Hasta aquí la fábrica tiene un plano de control que acepta misiones, un registro que define agentes, y una puerta que les da modelos. Falta la pieza que **corre al agente**: toma una definición del registro, la pone a trabajar sobre un espacio de trabajo y devuelve un resultado. Esa pieza se llama **runtime del agente** (*agent runtime*).

Hay una decisión de diseño que condiciona todo lo demás. Existen muchos agentes de código ya hechos (OpenCode, Claude Code, Codex CLI y otros), con su propio bucle, sus propias herramientas y su propia forma de pedir permisos. La fábrica podría aprender a usar uno directamente. Pero entonces, cada vez que ese agente cambie su salida, o que aparezca uno mejor, habría que tocar la fábrica entera. En lugar de eso, la fábrica define **su propio contrato**, y cada agente de código se conecta a ese contrato con un **adaptador** (*adapter*, una pieza que traduce entre dos formas distintas de hablar).

> **Imagínalo así.** Piensa en una enchufe de pared y sus adaptadores de viaje. La pared tiene una forma fija y no te importa de qué país es el cargador: el adaptador se ocupa. El contrato del runtime es la pared; cada agente de código del mercado, un cargador con su forma; el adaptador, la pieza que los une. Si mañana cambias de cargador, la pared sigue igual.

El contrato, en **TypeScript** (un lenguaje que le agrega tipos a JavaScript para detectar errores antes de ejecutar), es corto. Es el del diseño de la fábrica:

```
interface AgentRuntime {
  run(input: {
    missionId: string;
    agentVersion: string;
    taskId: string;
    workspaceId: string;
    skillDigests: string[];
    objective: string;
    deadlineMs: number;
  }): Promise<{ artifactIds: string[]; status: 'ok' | 'failed' }>;
}
```

Cada campo de entrada es una decisión:

- **`missionId` y `taskId`** identifican a quién pertenece este trabajo. Sirven para el registro, para el costo (la puerta cobra a la clave de la misión) y para la auditoría.
- **`agentVersion`** es la versión de la definición que se fijó al iniciar la misión (capítulo 7). El runtime no busca «el agente actual»: recibe una versión concreta.
- **`workspaceId`** es el espacio de trabajo, pero **un identificador, no una ruta ni un acceso**. El runtime no sabe dónde está en disco ni cómo se creó: el capítulo 10 explica cómo un **sandbox** (*sandbox*, un espacio aislado donde el agente corre sin poder tocar el resto) lo crea, lo aísla y lo destruye. El agente trabaja dentro de él y no puede salirse.
- **`skillDigests`** son las huellas de los skills, no sus nombres. El runtime pide al registro exactamente ese contenido.
- **`objective`** es lo que la tarea debe lograr, en lenguaje claro: lo que el flujo le pasa a cada agente.
- **`deadlineMs`** es el plazo en milisegundos. Es obligatorio: ningún agente corre sin un límite de tiempo.

Y lo que sale es deliberadamente poco: **una lista de artefactos y un estado**. No hay un campo «lo que el agente dijo»; hay `artifactIds`, los identificadores de lo que produjo (un parche, un informe), y `ok` o `failed`. Lo demás, cómo llegó, qué herramientas usó, cuánto gastó, se **registra** pero no es parte del resultado.

Fíjate también en lo que **no** está en la entrada: no hay credenciales, ni claves de modelos, ni acceso a Git, ni acceso a producción. El runtime las obtiene de la manera que el diseño prescribe: la puerta a los modelos le da una clave virtual de la misión (capítulo 5), y la puerta de herramientas le presta credenciales de corta duración solo para lo que su definición permite (capítulo 9). Un agente al que el contrato no le da secretos no puede filtrarlos.

*Diagrama: **El contrato AgentRuntime.** A la izquierda, lo que entra: misión, versión del agente, tarea, espacio de trabajo, huellas de los skills, objetivo y plazo. En el centro, el runtime con su adaptador. A la derecha, lo que sale: artefactos y un estado de éxito o fallo. Debajo, lo que **no** cruza el contrato: claves, credenciales de Git, acceso a producción. Esas las gestionan la puerta a los modelos y la puerta de herramientas.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/08-runtime-del-agente.html#08-diagrama-1))

El mecanismo general de un agente (el bucle, las herramientas, el contexto) está en [Cómo construir un arnés](https://aaramirez.github.io/arneses/02-el-bucle.html). El runtime de este capítulo es lo que queda **entre la fábrica y un arnés ya hecho**: no lo reconstruye, lo envuelve.

## Un adaptador para OpenCode u otro agente de código

**OpenCode** es un agente de código de código abierto que corre en la terminal. Su versión al escribir este curso es la 1.19.6 y se instala con `npm install opencode-ai`. Tiene una interfaz interactiva, pero lo que interesa a la fábrica es su modo no interactivo: `opencode run "…"` ejecuta una tarea y termina. Las opciones que usa un adaptador son pocas:

| Opción | Para qué |
|---|---|
| `--format json` | Emite eventos en JSON, uno por línea, en lugar de texto formateado |
| `--model proveedor/modelo` | Qué modelo usar; aquí es un alias de la puerta |
| `--dir <carpeta>` | La carpeta de trabajo |
| `--agent <nombre>` | Qué agente definido en su configuración |

Otros agentes de código del mercado, como Claude Code o Codex CLI, ofrecen un modo no interactivo parecido, con otras opciones y otro formato de salida. Esa es la razón de ser del adaptador: **cada uno habla distinto, y la fábrica habla un solo idioma**.

Un adaptador de OpenCode hace seis cosas, y las seis son suyas, no del agente:

1. **Prepara el espacio de trabajo.** Coloca los skills del registro (por huella) en el lugar donde el agente los lee, y escribe su configuración para que el modelo sea el alias de la puerta, con la dirección de la puerta y la clave virtual de la misión. OpenCode acepta proveedores compatibles con OpenAI en su archivo `opencode.json`; el de la fábrica apunta a `127.0.0.1:4000`.
2. **Arma la orden.** `opencode run` con el objetivo de la tarea y las opciones anteriores, dentro del espacio de trabajo.
3. **Cierra la entrada estándar** (*standard input*, el canal por el que un programa recibe lo que alguien escribe). Un agente de código que ve una entrada abierta puede quedarse esperando a que alguien escriba. El adaptador la cierra, y el agente no tiene a quién preguntar.
4. **Lo ejecuta con un plazo** y lo detiene si se pasa (dos secciones más abajo).
5. **Lee los eventos** que el agente emite y los traduce: texto, uso de **tokens** (las piezas de texto que cobra el modelo, del capítulo 5), motivo de término.
6. **Mide el resultado en lugar de creerle al agente.** Después de que termina, el adaptador **mira** qué cambió en el espacio de trabajo: qué archivos se agregaron, modificaron o borraron, y calcula la huella de cada uno. Ese es el artefacto. Lo que el agente *dice* que hizo es un dato más, pero no es la evidencia.

> **En la práctica.** El diseño de la fábrica incluye una advertencia: **no asumir que todas las herramientas de OpenCode respetan automáticamente la puerta de herramientas**. Un agente de código del mercado trae sus propias herramientas (leer, escribir, ejecutar comandos) y las usa directamente. Por eso la fábrica no confía en que el agente se autolimite: lo **encierra** en un sandbox (capítulo 10) y le quita herramientas con su configuración. El adaptador y el sandbox son los que ponen el límite, no el agente.

*Diagrama: **El adaptador entre la fábrica y el agente de código.** A la izquierda, el orquestador llama a `AgentRuntime.run` con los siete campos del contrato. En el centro, el adaptador: prepara el espacio de trabajo y la configuración, arma la orden, cierra la entrada, controla el plazo, lee los eventos y mide los cambios. A la derecha, el agente de código (OpenCode u otro) corriendo dentro del sandbox, que habla con la puerta a los modelos. De regreso, el adaptador devuelve artefactos y estado.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/08-runtime-del-agente.html#08-diagrama-2))

Cómo se enfoca un adaptador no cambia por agente: lo que varía es la orden y la forma de leer los eventos. Un adaptador para otro agente de código tiene la misma estructura, con otra orden y otro traductor de eventos.

## Salida estructurada: artefactos y estado, no texto suelto

Un agente de código escribe texto: dice qué hizo, qué encontró, qué falta. Un humano lo lee y entiende. Pero una fábrica no puede depender de leer texto: la siguiente pieza (el revisor de calidad, el workflow, la puerta de lanzamiento) necesita **datos con forma fija**. «Creo que terminé» no es un estado, y «agregué la sección» no es un artefacto.

Por eso el adaptador convierte todo lo que el agente hizo en una **salida estructurada** (*structured output*). Así se ve la de una tarea que termina bien en el primer intento (la de la práctica es una versión reducida, con otros campos de detalle, y lo dice más abajo):

```
{
  "status": "ok",
  "attempts": 1,
  "artifacts": [
    {"path": "index.html", "change": "modified", "digest": "sha256:cd93df82cb5b"}
  ],
  "usage": {"input": 5200, "output": 310},
  "costUsd": 0.021,
  "summary": "Corregí el enlace de Control: ahora apunta a /servicios/control-de-salud."
}
```

Mira de dónde sale cada dato, porque es lo que hace confiable la salida:

- **`status`** lo decide el adaptador, con reglas: terminó con código de salida 0, dentro del plazo, y emitió un evento final válido. Si falta cualquiera de las tres, es `failed`, con el motivo: `timeout`, `exit-code-1`, `invalid-output`.
- **`artifacts`** los calcula el adaptador comparando el espacio de trabajo antes y después. Es una medición. No depende de que el agente haya sido honesto ni de que haya recordado todo lo que tocó.
- **`usage` y `costUsd`** salen de los eventos de uso del agente, y se cruzan con lo que cobró la puerta a los modelos para esa clave: si no coinciden, algo anda mal.
- **`summary`** es el texto del agente, **redactado** (más abajo) y recortado. Es una ayuda para el humano, no una prueba.

Una variante útil es pedirle al agente que, además, escriba un archivo de resultado en una ruta convenida (por ejemplo `.factory/result.json`) y validarlo con un esquema. Si el archivo no está o no cumple el esquema, el resultado es `invalid-output`. Los dos métodos se complementan: la medición del adaptador no puede ser engañada, y el archivo del agente aporta lo que el adaptador no ve, como una lista de decisiones que requieren una persona.

*Diagrama: **Texto suelto contra salida estructurada.** A la izquierda, lo que escribe el agente: un párrafo que dice que terminó y que arregló el enlace, difícil de usar por un programa. A la derecha, lo que devuelve el adaptador: `status`, intentos, la lista de artefactos medidos con su huella, el uso y el costo. Una flecha marca de dónde sale cada campo: del código de salida y los eventos, de la comparación del espacio de trabajo antes y después, o de los eventos de uso.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/08-runtime-del-agente.html#08-diagrama-3))

Haz la prueba tú mismo. La práctica de este capítulo ejecuta un agente sobre una carpeta de prueba, mide los cambios y guarda la salida en JSON. Está pensada para que funcione **sin ninguna clave**: usa un agente simulado que emite los mismos eventos que OpenCode. Al final, una variante usa OpenCode de verdad, apuntado a la puerta del capítulo 5.

### Práctica (en la terminal): Ejecuta un agente de código en modo no interactivo sobre una carpeta de prueba y guarda su salida en JSON

Vas a escribir un adaptador mínimo en **Node.js** (*Node.js*, el entorno que ejecuta JavaScript fuera del navegador) y a probarlo con un agente simulado: primero con tres fallas (se cuelga, se rompe, responde basura) y después con un éxito. Necesitas Node.js 20 o más nuevo. No usa red ni claves. Crea la carpeta de trabajo:

```
# Windows (PowerShell)
mkdir fabrica-practicas\cap08\carpeta-de-prueba
cd fabrica-practicas\cap08

# macOS y Linux
mkdir -p fabrica-practicas/cap08/carpeta-de-prueba
cd fabrica-practicas/cap08
```

Crea `carpeta-de-prueba/index.html` con una página que tiene un enlace roto (apunta a `/servicios/control`, y la página se llama `control-de-salud`):

```
<!doctype html>
<html lang="es">
<head><meta charset="utf-8"><title>Clínica Ejemplo</title></head>
<body>
  <h1>Clínica Ejemplo</h1>
  <p>Nuestros servicios: <a href="/servicios/consulta-general">Consulta general</a>, <a href="/servicios/control">Control</a>.</p>
</body>
</html>
```

Crea `agente-simulado.mjs`, un agente de juguete que arregla el enlace y emite eventos como los de OpenCode. Con la variable `AGENTE_MODO` puedes hacer que se cuelgue, se rompa o responda texto suelto:

```
// agente-simulado.mjs: un "agente de código" de juguete que imita los eventos JSON de un agente real
import { readFileSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';

const dir = process.argv[process.argv.indexOf('--dir') + 1] ?? '.';
const modo = process.env.AGENTE_MODO ?? 'ok';          // ok | lento | roto | basura
const evento = (tipo, extra) => console.log(JSON.stringify({ type: tipo, timestamp: Date.now(), ...extra }));

if (modo === 'basura') { console.log('Hola, ya terminé. Todo salió bien.'); process.exit(0); }
if (modo === 'roto') { console.error('error: no pude leer la configuración'); process.exit(1); }
if (modo === 'lento') await new Promise((r) => setTimeout(r, 60_000));

evento('step_start', {});
console.log('Authorization: Bearer sk-ejemplo-1234567890abcdef');   // un descuido a propósito
const ruta = join(dir, 'index.html');
const html = readFileSync(ruta, 'utf8');
writeFileSync(ruta, html.replace('/servicios/control"', '/servicios/control-de-salud"'));
evento('text', { part: { text: 'Corregí el enlace de Control: ahora apunta a /servicios/control-de-salud.' } });
evento('step_finish', { part: { reason: 'stop', tokens: { input: 5200, output: 310 }, cost: 0.021 } });
```

Crea `adaptador.mjs`, el adaptador. Ejecuta el comando que le pases después de `--`, con plazo e intentos, y escribe `salida.json`. Es una **versión reducida** del adaptador que describe el capítulo, para que quepa en una página: detiene al agente solo con la muerte forzada (sin la señal amable ni el tiempo de gracia), reintenta cualquier fallo hasta el máximo de intentos (no distingue «una sola vez» para `exit-code-N`, como en la tabla de intentos de abajo) y guarda todos los intentos en una lista `attempts`, cada uno con su `reason`, y `attemptsUsed` aparte. Por eso su `salida.json` no es idéntico al JSON de arriba, que muestra la forma de un resultado final de un solo intento:

```
// adaptador.mjs: ejecuta un agente de código con plazo, intentos y salida estructurada
import { spawn, execSync } from 'node:child_process';
import { createHash } from 'node:crypto';
import { readdirSync, readFileSync, writeFileSync, statSync } from 'node:fs';
import { join, relative } from 'node:path';

const sep = process.argv.indexOf('--');
const op = (n, d) => { const i = process.argv.indexOf(n); return i > 0 && i < sep ? process.argv[i + 1] : d; };
const dir = op('--dir', '.');
const plazoMs = Number(op('--plazo', '20')) * 1000;
const maxIntentos = Number(op('--intentos', '2'));
const comando = process.argv.slice(sep + 1);

const redactar = (t) => t
  .replace(/Bearer\s+[A-Za-z0-9._-]+/g, 'Bearer [REDACTADO]')
  .replace(/sk-[A-Za-z0-9_-]{8,}/g, '[REDACTADO]');

function huellas(base) {                       // ruta relativa -> sha256 de cada archivo del espacio de trabajo
  const r = {};
  const ver = (d) => { for (const n of readdirSync(d)) {
    const p = join(d, n);
    if (statSync(p).isDirectory()) { if (n !== '.git' && n !== 'node_modules') ver(p); }
    else r[relative(base, p).split('\\').join('/')] = createHash('sha256').update(readFileSync(p)).digest('hex');
  } };
  ver(base);
  return r;
}

function matar(hijo) {                         // detiene al agente y a sus procesos hijos
  if (process.platform === 'win32') { try { execSync(`taskkill /pid ${hijo.pid} /T /F`, { stdio: 'ignore' }); } catch {} }
  else hijo.kill('SIGKILL');
}

function intento() {
  return new Promise((resolver) => {
    const inicio = Date.now();
    const win = process.platform === 'win32';
    const hijo = win
      ? spawn(comando.map((a) => (/\s/.test(a) ? JSON.stringify(a) : a)).join(' '), { shell: true, stdio: ['ignore', 'pipe', 'pipe'] })
      : spawn(comando[0], comando.slice(1), { stdio: ['ignore', 'pipe', 'pipe'] });
    let salida = '', errores = '', venció = false;
    const reloj = setTimeout(() => { venció = true; matar(hijo); }, plazoMs);
    hijo.stdout.on('data', (d) => (salida += d));
    hijo.stderr.on('data', (d) => (errores += d));
    hijo.on('close', (codigo) => { clearTimeout(reloj); resolver({ codigo, salida, errores, venció, ms: Date.now() - inicio }); });
  });
}

const antes = huellas(dir);
const intentos = [];
for (let n = 1; n <= maxIntentos; n++) {
  const r = await intento();
  const eventos = r.salida.split('\n').map((l) => { try { return JSON.parse(l); } catch { return null; } }).filter((e) => e && e.type);
  const fin = eventos.find((e) => e.type === 'step_finish');
  const texto = eventos.filter((e) => e.type === 'text').map((e) => e.part.text).join(' ');
  let status = 'ok', reason = null;
  if (r.venció) { status = 'failed'; reason = 'timeout'; }
  else if (r.codigo !== 0) { status = 'failed'; reason = `exit-code-${r.codigo}`; }
  else if (!fin) { status = 'failed'; reason = 'invalid-output'; }
  intentos.push({ n, status, reason, ms: r.ms, usage: fin?.part?.tokens ?? null, costUsd: fin?.part?.cost ?? 0,
    summary: redactar(texto).slice(0, 300), outputRedacted: redactar(r.salida + r.errores).slice(-600) });
  if (status === 'ok') break;
}

const despues = huellas(dir);
const artefactos = Object.keys({ ...antes, ...despues }).filter((p) => antes[p] !== despues[p]).map((p) => ({
  path: p, change: !antes[p] ? 'added' : !despues[p] ? 'deleted' : 'modified',
  digest: despues[p] ? 'sha256:' + despues[p].slice(0, 12) : null }));
const ultimo = intentos.at(-1);
const resultado = { status: ultimo.status, reason: ultimo.reason, attempts: intentos,
  attemptsUsed: intentos.length, maxAttempts: maxIntentos, deadlineMs: plazoMs, artifacts: artefactos,
  costUsd: intentos.reduce((s, i) => s + i.costUsd, 0) };
writeFileSync('salida.json', JSON.stringify(resultado, null, 2));
console.log(JSON.stringify(resultado, null, 2));
process.exit(resultado.status === 'ok' ? 0 : 1);
```

Primero las tres fallas, con un plazo de 3 segundos y dos intentos. Ninguna modifica la carpeta:

```
# Windows (PowerShell)
$env:AGENTE_MODO = "lento"
node adaptador.mjs --dir carpeta-de-prueba --plazo 3 --intentos 2 -- node agente-simulado.mjs --dir carpeta-de-prueba
$env:AGENTE_MODO = "roto"
node adaptador.mjs --dir carpeta-de-prueba --plazo 3 --intentos 2 -- node agente-simulado.mjs --dir carpeta-de-prueba
$env:AGENTE_MODO = "basura"
node adaptador.mjs --dir carpeta-de-prueba --plazo 3 --intentos 2 -- node agente-simulado.mjs --dir carpeta-de-prueba

# macOS y Linux
AGENTE_MODO=lento node adaptador.mjs --dir carpeta-de-prueba --plazo 3 --intentos 2 -- node agente-simulado.mjs --dir carpeta-de-prueba
AGENTE_MODO=roto node adaptador.mjs --dir carpeta-de-prueba --plazo 3 --intentos 2 -- node agente-simulado.mjs --dir carpeta-de-prueba
AGENTE_MODO=basura node adaptador.mjs --dir carpeta-de-prueba --plazo 3 --intentos 2 -- node agente-simulado.mjs --dir carpeta-de-prueba
```

Después el caso feliz, con el modo normal:

```
# Windows (PowerShell)
Remove-Item Env:AGENTE_MODO
node adaptador.mjs --dir carpeta-de-prueba --plazo 20 --intentos 2 -- node agente-simulado.mjs --dir carpeta-de-prueba

# macOS y Linux
node adaptador.mjs --dir carpeta-de-prueba --plazo 20 --intentos 2 -- node agente-simulado.mjs --dir carpeta-de-prueba
```

1. En las tres fallas, mira `status`, `reason` y `attemptsUsed`. ¿Qué motivo salió con cada una? ¿Cuánto tardó cada intento del modo `lento`, comparado con el plazo?
2. En el caso feliz, abre `salida.json` y busca `artifacts`: el adaptador **midió** que `index.html` cambió, con su huella. Abre `carpeta-de-prueba/index.html` y comprueba el enlace.
3. Busca la línea `Authorization: Bearer …` en `outputRedacted`. ¿Qué quedó en su lugar?
4. Cambia `--intentos 2` por `--intentos 1` en el modo `roto` y compara `attemptsUsed`.

**Variante con OpenCode** (opcional, sin clave real). En otra terminal, levanta la puerta del capítulo 5 con su `config.yaml`. En esta carpeta, instala el agente:

```
npm install opencode-ai
```

Crea `carpeta-de-prueba/opencode.json`, que apunta a la puerta. El proveedor `puerta` usa el paquete compatible con OpenAI, la dirección de la puerta, la clave maestra de ejemplo del capítulo 5 y declara en `models` el modelo `general-default`; sin esa declaración OpenCode no sabe qué modelos ofrece el proveedor:

```
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "puerta": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Puerta de la fábrica",
      "options": {
        "baseURL": "http://127.0.0.1:4000/v1",
        "apiKey": "sk-fabrica-local-ejemplo"
      },
      "models": {
        "general-default": { "name": "general-default" }
      }
    }
  }
}
```

Comprueba que OpenCode ve el modelo (debe imprimir `puerta/general-default`) y ejecuta el mismo adaptador, que no cambia: solo la orden que va después de los dos guiones. El plazo es más largo porque el primer arranque de OpenCode tarda:

```
npx opencode models puerta
node adaptador.mjs --dir carpeta-de-prueba --plazo 120 --intentos 1 -- npx opencode run "Di hola" --format json --model puerta/general-default --dir carpeta-de-prueba
```

**Qué observar:** el adaptador, no el agente, decidió el estado y midió el resultado. Un agente que se cuelga, se rompe o responde sin los eventos esperados termina en `failed` con un motivo legible por un programa, y el adaptador se detuvo solo a los 3 segundos. Una clave que el agente imprimió por descuido no llegó al registro. Y la misma estructura sirvió para un agente simulado y, con otra orden, para OpenCode.

## Cancelación, plazos y máximo de intentos

Un agente de código puede equivocarse de formas lentas: entrar en un bucle de pruebas que no pasan, quedarse esperando una entrada que nunca llega, leer un archivo enorme una y otra vez. Ninguna de esas fallas devuelve un error: simplemente **no terminan**. Las tres protecciones son plazo, cancelación e intentos.

**El plazo** (*deadline*) es el `deadlineMs` del contrato. El adaptador arranca un reloj; si se vence, detiene al agente. Y «detiene» tiene sus matices: primero se pide que termine con una señal amable (`SIGTERM`, *signal terminate*, «señal de terminar», que en Linux y macOS permite un cierre ordenado), se espera unos segundos de gracia y, si sigue vivo, se lo mata (`SIGKILL`, *signal kill*, que lo corta sin darle oportunidad de despedirse). Hay que matar a todo el **árbol de procesos**, no solo al principal: un agente de código lanza pruebas, un servidor de desarrollo y herramientas, y matar al padre deja huérfanos a los hijos, que siguen gastando. En Windows se hace con `taskkill /T`, como en la práctica (que, para ser corta, usa solo la muerte forzada y no la señal amable). El plazo de 900 segundos del desarrollador es de la definición del agente (capítulo 7), y el workflow puede pasarle uno menor.

Con OpenCode hay una trampa que conviene conocer. Según su documentación oficial, por defecto descubre o inicia **un servidor en segundo plano compartido** por cuenta de usuario, y es ese servidor el que es dueño de las sesiones, los permisos y la ejecución de las herramientas; `opencode run` es solo un cliente suyo. Si el adaptador mata el proceso de `opencode run` y su árbol, detiene al cliente, pero no necesariamente lo que el servidor ya lanzó, y dos misiones en la misma máquina compartirían servidor. La recomendación es que el adaptador levante un servidor **privado** por tarea (`opencode serve --port <puerto>`, dentro del sandbox), ejecute `opencode run --attach http://127.0.0.1:<puerto>` y, al vencer el plazo, mate ese servidor, que se lleva consigo lo que lanzó. Las opciones `--attach` y `--dir` de `run` y el comando `serve` están en la versión 1.19.6; la documentación describe además `--standalone` para el servidor privado, y conviene confirmar con `opencode run --help` lo que ofrece tu versión.

**La cancelación** (*cancellation*) es lo mismo pero pedido desde afuera: alguien dijo `factory cancel M-0001`, o el presupuesto se agotó. El orquestador, que es quien conoce el estado de la misión (capítulo 11), avisa a la actividad que corre el runtime, y el runtime ejecuta la misma secuencia de detención. Una cancelación no es un fallo: la tarea queda en un estado propio, y lo que el agente alcanzó a escribir se conserva en su rama aislada, sin publicarse.

**Los intentos** (*attempts*) son cuántas veces se vuelve a intentar una tarea que falló. El desarrollador tiene un máximo de 3. No todo fallo merece reintento, y distinguir cuáles sí es parte del adaptador:

| Motivo | ¿Se reintenta? | Por qué |
|---|---|---|
| `timeout` | Sí | Puede ser lentitud pasajera del proveedor |
| `invalid-output` | Sí | El modelo a veces no sigue el formato; otro intento suele acertar |
| `exit-code-N` (el agente se rompió) | Sí, una vez | Puede ser una falla transitoria; si repite, es de fondo |
| Presupuesto agotado | **No** | Reintentar solo gasta más; decide una persona |
| Permiso denegado por política | **No** | La política dirá lo mismo la próxima vez |
| Cancelada | **No** | Alguien pidió detenerse |

Cada intento es una oportunidad **que cuesta**: los intentos comparten el presupuesto de la misión (los 5 USD), no tienen uno cada uno. Y cada intento empieza desde un estado limpio: el espacio de trabajo se restaura al commit base antes de volver a intentar, para que el segundo intento no herede basura del primero.

*Diagrama: **Plazo, cancelación e intentos.** Un eje de tiempo con dos intentos de 900 segundos como máximo, en un caso ilustrativo con los mismos importes que el desarrollador de M-0001 (en M-0001 el primer intento sí terminó, y fue QA quien lo devolvió). El primero se pasa del plazo y se detiene (señal amable, gracia, fuerza) tras gastar 1,10 USD. El segundo termina bien y gasta 0,70 USD. Arriba, una cancelación pedida en cualquier momento corta el intento en curso y no abre otro. Abajo, el presupuesto de 5 USD se comparte entre los intentos: 1,10 y 0,70 suman 1,80 USD.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/08-runtime-del-agente.html#08-diagrama-4))

Cambia el plazo y los intentos en el laboratorio y mira cómo termina la tarea. Fíjate en la diferencia entre un plazo demasiado corto, que mata a un agente que iba bien, y uno demasiado largo, que deja que un agente colgado gaste.

> **Laboratorio interactivo: Un agente corre una tarea: cambia el plazo y el máximo de intentos y mira cómo termina**
>
> Elige cómo se comporta el agente (rápido, lento, con fallas intermitentes, colgado o con salida inválida), y mueve el plazo y el máximo de intentos. La línea de tiempo muestra cada intento, su resultado y el costo acumulado frente al tope de 5 USD. Prueba la cancelación en un momento a tu elección.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/08-runtime-del-agente.html#08-lab-1

## Qué se registra: salida redactada, tiempos y consumo, nunca el razonamiento privado

Todo lo que corre en la fábrica deja registro: lo necesitan la auditoría, el costo y la depuración. El runtime guarda, por cada tarea:

- **Salida redactada** (*redacted output*): lo que el agente imprimió, con los secretos sustituidos. Un agente de código lee archivos de configuración, imprime variables de entorno y copia fragmentos de código con claves. El adaptador aplica filtros antes de guardar: patrones de claves conocidos (`sk-…`, `Bearer …`), el valor de cada secreto que la fábrica sabe que existe, y cabeceras de autorización. La práctica lo muestra con una línea `Authorization: Bearer …` que salió del agente y no llegó al registro.
- **Tiempos**: cuándo empezó, cuánto duró cada intento, cuánto esperó.
- **Consumo**: tokens de entrada y salida, y costo (que la puerta también registra, de forma independiente).
- **Identidad y versiones**: qué misión, qué tarea, qué versión del agente y qué huellas de skills.
- **Resultado**: estado, motivo de fallo, artefactos con su huella.
- **Las llamadas a herramientas** (cuáles, con qué argumentos resumidos, qué resultado), que registra la puerta de herramientas (capítulo 9), no el runtime.

Y hay algo que **no se guarda**: el **razonamiento privado** (*private reasoning*) del modelo. Muchos modelos actuales producen, antes de responder, un texto interno de razonamiento («pensando…»). El adaptador lo descarta antes de guardar. Las razones son tres. Primero, puede contener datos del repositorio o del cliente que el agente leyó y que no tienen por qué terminar en una base de datos de auditoría. Segundo, no es una explicación fiable: describe cómo el modelo llegó a algo, y no siempre coincide con lo que de verdad hizo; la evidencia de lo que hizo son las acciones (herramientas, cambios, resultados), que sí se registran. Tercero, es mucho texto, que cuesta almacenarlo y nadie lee. Lo que se audita son **hechos**: qué se pidió, qué se hizo, qué cambió, cuánto costó.

*Diagrama: **Qué se registra y qué no.** Dos columnas. A la izquierda, lo que se guarda: salida redactada, tiempos, consumo en tokens y dólares, identidad y huellas, resultado con artefactos y llamadas a herramientas. A la derecha, lo que no se guarda: razonamiento privado del modelo, claves y secretos sin redactar, el contenido completo de archivos leídos. En medio, el filtro de redacción que cada línea de salida atraviesa antes de guardarse.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/08-runtime-del-agente.html#08-diagrama-5))

La redacción tiene un límite que conviene conocer: **filtra lo que reconoce**. Un patrón de claves funciona con los formatos conocidos y falla con un secreto de un formato nuevo. Por eso es una segunda línea de defensa, no la primera: la primera es que el agente **no tenga** los secretos (capítulos 9 y 19). La redacción cubre lo que se coló.

> **Un caso real.** Un tropiezo típico al auditar agentes: se guarda «todo» por si acaso, incluida la conversación completa con el modelo. Meses después, una revisión de seguridad encuentra tokens y datos personales en una tabla que nadie protegía, porque se pensó como registro técnico. Lo sano es decidir antes qué se guarda y por qué, redactar al entrar y dar al registro el mismo control de acceso que a cualquier dato sensible.

## Agentes reemplazables: cambiar de runtime sin cambiar la fábrica

La prueba de que el contrato está bien hecho es poder **cambiar el agente de código sin tocar el resto de la fábrica**. En la definición del agente (capítulo 7), eso es una línea:

```
runtime: opencode      # mañana: runtime: otro-agente
```

El orquestador llama a `AgentRuntime.run` sin saber qué hay detrás. El registro de runtimes (otro dato versionado) asocia cada nombre a un adaptador. Si un agente mejor aparece, se escribe su adaptador, se registra y una definición lo usa: los workflows, las puertas de calidad, el plano de control y los otros agentes no cambian.

Para que dos adaptadores sean realmente intercambiables, se prueban con **las mismas pruebas de contrato** (*contract tests*): una batería de casos que cualquier adaptador debe pasar. Los de la fábrica son cinco:

1. **Éxito:** el agente cambia un archivo y termina; el adaptador devuelve `ok` con ese artefacto.
2. **Salida inválida:** el agente responde texto suelto; el adaptador devuelve `failed` con `invalid-output`.
3. **Plazo:** el agente se cuelga; el adaptador lo detiene a tiempo y devuelve `timeout`, sin procesos huérfanos.
4. **Cancelación:** se pide detener en medio de la tarea; el adaptador la detiene y devuelve el estado de cancelada.
5. **Rotura:** el agente termina con error; el adaptador devuelve `failed` con el código.

La práctica de este capítulo es, en pequeño, esa batería: tres de los cinco casos son los modos del agente simulado. Y el **agente simulado** tiene otra función: es la pieza que permite probar la fábrica entera (workflows, aprobaciones, releases) sin gastar un dólar en modelos ni depender de un proveedor. Un runtime `simulado` en el registro, con respuestas fijas, se usa en la integración continua de la plataforma.

*Diagrama: **Cambiar de agente sin cambiar la fábrica.** Arriba, la fábrica (orquestador, workflows, puertas de calidad), que habla solo con `AgentRuntime`. En medio, el registro de runtimes. Abajo, tres adaptadores intercambiables: OpenCode, otro agente de código y un agente simulado para pruebas. Todos pasan la misma batería de pruebas de contrato. Un cambio de runtime es un cambio de una línea en la definición del agente.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/08-runtime-del-agente.html#08-diagrama-6))

Hay un riesgo en la intercambiabilidad que vale la pena nombrar. Dos agentes que pasan las mismas pruebas de contrato **no rinden igual**: uno resuelve más tareas, otro gasta más, otro es más obediente con las restricciones. El contrato garantiza que se pueden **conectar**, no que valgan lo mismo. Por eso cambiar de runtime pasa por el conjunto fijo de tareas del capítulo 21, igual que cambiar de modelo en el capítulo 5.

**Un contrato de runtime que hace reemplazables a los agentes.**

### Pruébate

- **¿Por qué el contrato `AgentRuntime` recibe un `workspaceId` y no una ruta de carpeta?**
  Respuesta: Porque el runtime no debe saber dónde está el espacio de trabajo ni cómo se creó: lo gestiona el sandbox, que lo aísla y lo destruye. El agente trabaja dentro de él sin poder salirse.
- **¿Qué sale del contrato y qué deliberadamente no?**
  Respuesta: Sale una lista de artefactos y un estado (`ok` o `failed`). No sale «lo que el agente dijo» como resultado: el texto se registra, pero no es la evidencia.
- **¿Por qué el adaptador mide los cambios del espacio de trabajo en lugar de creerle al agente?**
  Respuesta: Porque la medición no depende de la honestidad ni de la memoria del agente. Un agente puede olvidar un archivo que tocó o afirmar algo que no hizo.
- **¿Qué motivos de fallo se reintentan y cuáles no?**
  Respuesta: Se reintentan los transitorios (plazo vencido, salida inválida, una rotura). No se reintentan presupuesto agotado, permiso denegado por política ni cancelación.
- **¿Por qué hay que matar el árbol de procesos y no solo el proceso principal?**
  Respuesta: Porque un agente de código lanza hijos (pruebas, servidores) y matar solo al padre los deja huérfanos, gastando.
- **¿Por qué no se guarda el razonamiento privado del modelo?**
  Respuesta: Puede contener datos que no deben llegar al registro de auditoría, no es una explicación fiable de lo que se hizo y es voluminoso. Se auditan los hechos: acciones, cambios, costo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué significa el código de salida (*exit code*) de un programa y por qué 0 es éxito y cualquier otro número es un error?
   Pista: busca «exit status» y «echo $?» o «$LASTEXITCODE».
2. ¿Qué es un *pipe* (tubería) entre procesos y qué pasa si el programa que lee no consume lo que el otro escribe?
   Pista: busca «pipe buffer full deadlock».
3. ¿Cómo funciona la cancelación cooperativa con `AbortController` en JavaScript?
   Pista: busca «AbortSignal timeout».
4. ¿Qué es un contenedor de procesos de Windows (*job object*) y cómo ayuda a matar a todo un árbol de procesos?
   Pista: busca «Windows job object kill on close».
5. ¿Qué es NDJSON (o JSON Lines) y en qué se diferencia de un único documento JSON?
   Pista: busca «JSON Lines format».

### Para saber más

- [OpenCode: documentación](https://opencode.ai/docs) · documentación, en inglés
- [OpenCode: proveedores](https://opencode.ai/docs/providers/) · documentación, en inglés
- [Cómo construir un arnés: el bucle del agente](https://aaramirez.github.io/arneses/02-el-bucle.html) · curso hermano
- [Node.js: child_process](https://nodejs.org/api/child_process.html) · documentación, en inglés
- [JSON Lines](https://jsonlines.org/) · especificación, en inglés
