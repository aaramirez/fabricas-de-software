---
titulo: "El monorepo y el entorno local"
curso: "Fábricas de software"
posicion: "Capítulo 04 de 26"
url: https://aaramirez.github.io/fabricas-de-software/04-monorepo-y-entorno.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El monorepo y el entorno local

*Una fábrica empieza como una carpeta: un repositorio con una estructura clara, un puñado de servicios que corren en tu máquina y una prueba que dice si todo respira. Este capítulo arma ese esqueleto, que es el primer sprint de la plataforma.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/04-monorepo-y-entorno.html.

## Un monorepo TypeScript con pnpm: apps, packages, factories, infrastructure y tests

Los capítulos 2 y 3 dibujaron la fábrica: qué entidades maneja y en qué capas se reparte. Ahora hay que escribirla, y lo primero que se decide es **dónde vive el código**. Gaspar, el ingeniero de plataforma de Código Ejemplo, elige un **monorepo** (*monorepo*): un solo repositorio de Git que contiene todos los proyectos de la fábrica, en lugar de uno por pieza. La carpeta se llama `software-factory/`.

Las razones son prácticas. La API (la puerta por la que otros programas le piden cosas a la fábrica), el worker (el proceso que ejecuta tareas largas en segundo plano) y la CLI (la línea de comandos: un programa que se maneja escribiendo órdenes) comparten los mismos tipos de datos (la misión, el producto, los estados del capítulo 2); si cada una viviera en su repositorio, cada cambio en un tipo obligaría a publicar versiones y actualizar tres dependencias. En un monorepo, un solo cambio y un solo pull request (una propuesta de cambio que se revisa y se une al código principal) actualizan todo a la vez, y las pruebas corren sobre el conjunto. Para un equipo pequeño, es la forma más barata de mantener consistente un sistema con muchas piezas.

El lenguaje es **TypeScript** (*TypeScript*, JavaScript con tipos que se comprueban antes de ejecutar). Con un solo lenguaje, los contratos entre la CLI, la API y el worker son tipos que el compilador verifica. El gestor de paquetes es **pnpm** (*performant npm*), que organiza el monorepo en **espacios de trabajo** (*workspaces*): carpetas con su propio `package.json` que se declaran en un archivo `pnpm-workspace.yaml` y se pueden depender unas de otras. pnpm guarda un solo **archivo de bloqueo** (*lockfile*), `pnpm-lock.yaml`, con las versiones exactas de todo.

Esta es la estructura, tomada del diseño de la plataforma:

```
software-factory/
  apps/
    control-plane/        la API HTTP de la fábrica
    cli/                  la línea de comandos factory
    worker/               el worker del orquestador
  packages/
    contracts/            tipos y esquemas compartidos
    domain/               entidades y estados del modelo de dominio
    registry/             registros de productos, agentes y skills
    runtime-opencode/     adaptador del agente de código
    tool-gateway/         la puerta de herramientas
    sandbox-manager/      creación y destrucción de espacios de trabajo
    release-engine/       publicación y restauración
    observability/        trazas, costos y auditoría
  factories/
    static-web/           agents/ skills/ workflows/ quality-gates/ templates/
  infrastructure/
    local/  litellm/  web/
  migrations/             cambios de la base de datos
  tests/
    unit/  integration/  e2e/
  docs/adr/               decisiones de arquitectura
```

Cada carpeta de primer nivel responde a una pregunta. **`apps/`**: ¿qué programas se ejecutan? **`packages/`**: ¿qué módulos reusables usan esos programas? **`factories/`**: ¿qué sabe cada línea de producción? **`infrastructure/`**: ¿cómo se prepara el entorno? **`migrations/`**: ¿cómo evoluciona la base de datos? **`tests/`**: ¿cómo se comprueba que funciona? Y **`docs/adr/`**: ¿por qué se decidió así?

Fíjate en que **`factories/` no es código que se importa**: son datos (YAML y Markdown) que el registro del capítulo 7 carga. Agregar una fábrica nueva (`web-app`, `mobile`) es agregar una carpeta ahí, sin tocar `apps/` ni `packages/`. Es la frase del capítulo 1, «una fábrica es configuración sobre la plataforma», hecha estructura de carpetas.

> **Imagínalo así.** Un monorepo es como una cocina de restaurante bien organizada. Todo está en una sola cocina (un repositorio), pero con zonas claras: la estación de cortes, la de cocción, la de postres (los `packages`), los platos que salen al comedor (las `apps`) y el libro de recetas de cada tipo de cocina (las `factories`). Si cada estación estuviera en un local distinto, cada pedido exigiría mensajeros y cada cambio de receta, avisar a todos. Juntas y ordenadas, el cambio llega a toda la cocina a la vez.

*Diagrama: **El árbol del monorepo, coloreado por la capa que implementa cada carpeta.** A la izquierda, la raíz `software-factory/`; a la derecha, sus carpetas de primer nivel con el color de la capa del capítulo 3: interfaz (verde azulado), plano de control (azul), orquestación (violeta), ejecución de agentes (rosa), entrega de software (verde) y transversales (ladrillo). Las carpetas grises son datos y apoyo: migraciones, pruebas y documentación.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/04-monorepo-y-entorno.html#04-diagrama-1))

El laboratorio abre el árbol completo. Elige cada carpeta: dice qué contiene, qué capa implementa, en qué capítulo se construye y si es un proceso, una biblioteca o datos.

> **Laboratorio interactivo: Explora el árbol del monorepo: cada carpeta, qué contiene y qué capa implementa**
>
> Haz clic en una carpeta del árbol. Cambia el criterio de color para ver el mismo árbol por capa de la arquitectura o por tipo (proceso, biblioteca, datos). Después pulsa «Agregar la fábrica web-app» y mira qué carpetas cambian y cuáles quedan igual.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/04-monorepo-y-entorno.html#04-lab-1

### Práctica (en la terminal): Crea el monorepo con pnpm, sus espacios de trabajo y un primer paquete compartido

Vas a armar un monorepo mínimo con una aplicación (`cli`) que usa un paquete compartido (`contracts`). Necesitas Node.js 24 o más nuevo, pnpm 11 y Git. Si no tienes pnpm, instálalo con `npm install -g pnpm@11`. La práctica se probó con Node 24 y pnpm 11. Si `fabrica-practicas` ya existe de otro capítulo, el primer `mkdir` avisará del error: ignóralo y sigue con `cd`.

```
mkdir fabrica-practicas
cd fabrica-practicas
mkdir cap04
cd cap04
mkdir software-factory
cd software-factory
git init
pnpm init
```

Crea el archivo `pnpm-workspace.yaml` en la raíz, con las carpetas que forman el monorepo:

```
packages:
  - "apps/*"
  - "packages/*"
```

Crea también un `.gitignore` con dos líneas, `node_modules/` y `.env`, y las carpetas de los dos proyectos:

```
mkdir apps
mkdir apps/cli
mkdir apps/cli/src
mkdir packages
mkdir packages/contracts
mkdir packages/contracts/src
```

Ahora el paquete compartido. Crea `packages/contracts/package.json`:

```
{
  "name": "@fabrica/contracts",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "exports": "./src/index.ts"
}
```

Y `packages/contracts/src/index.ts`, con los estados del capítulo 2. El tipo `Mision` es una versión simplificada de la misión real: aquí `tipo` admite solo tres de los seis valores que vimos allá:

```
export type EstadoMision =
  | "queued"
  | "running"
  | "awaiting_approval"
  | "succeeded"
  | "failed"
  | "cancelled";

export interface Mision {
  id: string;
  producto: string;
  tipo: "create" | "update" | "fix";
  estado: EstadoMision;
}

export function nuevaMision(id: string, producto: string): Mision {
  return { id, producto, tipo: "create", estado: "queued" };
}
```

Después la aplicación. Crea `apps/cli/package.json`:

```
{
  "name": "@fabrica/cli",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": { "start": "node src/main.ts" }
}
```

Y `apps/cli/src/main.ts`:

```
import { nuevaMision } from "@fabrica/contracts";

const mision = nuevaMision("M-0001", "sitio-clinica");
console.log(`${mision.id} (${mision.producto}): ${mision.estado}`);
```

Conecta la aplicación con el paquete y ejecútala:

```
pnpm add @fabrica/contracts --filter @fabrica/cli --workspace
pnpm --filter @fabrica/cli start
pnpm -r ls --depth -1
```

1. La ejecución debe imprimir `M-0001 (sitio-clinica): queued`.
2. Abre `apps/cli/package.json` y mira en qué quedó la dependencia: `"@fabrica/contracts": "workspace:*"`.
3. En `packages/contracts/src/index.ts` cambia `"queued"` por `"en_cola"` en `nuevaMision` y vuelve a ejecutar, sin reinstalar nada. Después devuélvelo.
4. Fíjate en que Node ejecutó el cambio aunque `"en_cola"` no es un `EstadoMision` válido: Node solo borra los tipos, no los comprueba. Quien los verifica es el compilador de TypeScript, un paso que la fábrica automatiza en las puertas de calidad.

**Qué observar:** el paquete se enlaza (no se copia): `apps/cli/node_modules/@fabrica/contracts` es un acceso directo a `packages/contracts`, así que un cambio en el paquete llega a la aplicación al instante. Es la ventaja del monorepo: un contrato, un cambio, todos los usuarios al día. `pnpm -r ls` lista los tres proyectos del espacio de trabajo: la raíz, la CLI y `contracts`.

## Procesos separados (API y worker) y módulos como librerías, no microservicios

Una decisión de estructura que se toma temprano y cuesta cambiar: **¿qué se ejecuta como proceso y qué como biblioteca?** La fábrica tiene tres programas, las carpetas de `apps/`:

- **`control-plane`** (el plano de control): un servidor HTTP que atiende pedidos. Debe contestar rápido y estar siempre disponible; por eso devuelve `202` (el código HTTP que significa «recibido, lo haré después») y no espera el trabajo.
- **`worker`**: el proceso que ejecuta las tareas del orquestador. Trabaja largo rato (una tarea de un agente puede durar quince minutos), gasta CPU y a veces falla.
- **`cli`**: un programa de corta vida que traduce una orden a una llamada a la API.

La API y el worker son **procesos distintos** por una razón que se entiende al imaginarlos juntos: si el mismo proceso atendiera pedidos y ejecutara tareas largas, una tarea pesada haría lenta la respuesta a Joaquín, y una caída del worker tumbaría la API. Separados, cada uno se reinicia, se escala y se vigila por su lado.

Todo lo demás, el dominio, los registros, la puerta de herramientas, el gestor de sandboxes, el motor de releases, son **bibliotecas** (*libraries*): paquetes que los procesos importan como cualquier dependencia. No son servicios que se llaman por red. La regla de dependencias es simple y se vigila: las `apps` dependen de `packages`; los `packages` pueden depender de `contracts` y `domain`, y **nunca de una `app`**; y las `apps` no dependen entre sí.

*Diagrama: **Tres procesos y muchas bibliotecas.** Arriba, los tres procesos (`cli`, `control-plane` y `worker`) como cajas con su propio ciclo de vida. Debajo, los paquetes que importan: el plano de control usa `contracts`, `domain` y `registry`; el worker usa además `runtime-opencode`, `tool-gateway`, `sandbox-manager` y `release-engine`. Todos los paquetes descansan sobre `contracts` y `domain`. Las flechas van siempre hacia abajo: ningún paquete importa una aplicación, y la `cli` solo habla con la API por HTTP.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/04-monorepo-y-entorno.html#04-diagrama-2))

Esta estructura se llama a veces un **monolito modular** (*modular monolith*): un sistema que se despliega en pocos procesos pero está dividido por dentro en módulos con fronteras claras. ¿Por qué no microservicios, un servicio por componente? Porque un servicio separado cuesta: hay que definir un contrato de red, versionarlo, desplegarlo, vigilarlo y manejar fallos de comunicación que un llamado a una función no tiene. Con un equipo de una persona y una plataforma que aún cambia cada semana, ese costo no compra nada. Una frontera entre módulos se mueve con un refactor (reorganizar el código por dentro sin cambiar lo que hace); una frontera entre servicios, con una migración.

Eso no quiere decir que los módulos nunca se separen. Cuando uno necesite **escalar por su cuenta**, **aislar sus fallos** o ser **desplegado por otro equipo**, se extrae. Como ya vive detrás de una interfaz clara, la extracción es una mudanza, no una reescritura. Es la idea de empezar con un monolito y dividirlo cuando haga falta, que Martin Fowler llama *monolith first*.

## Servicios locales: base de datos, puerta a modelos, orquestador, Git y servidor web

La fábrica no vive sola: necesita servicios alrededor. Para trabajar en tu máquina, Gaspar levanta seis (el plano de control y cinco servicios de apoyo), cada uno en un puerto local (la dirección `127.0.0.1` significa «esta misma computadora»):

| Servicio | Para qué | Dirección local | Cómo corre en este curso |
|---|---|---|---|
| Plano de control | La API de la fábrica | `127.0.0.1:8080` | El proceso de `apps/control-plane` |
| PostgreSQL | Estado de negocio | `127.0.0.1:5432` | El servicio nativo del sistema |
| LiteLLM | Puerta a los modelos | `127.0.0.1:4000` | Un proceso de Python, instalado con `pip` (el instalador de paquetes de Python) |
| Temporal | Orquestador | `127.0.0.1:7233`; interfaz web en el puerto `8233` | El binario `temporal server start-dev` |
| Gitea | Git y pull requests | `127.0.0.1:3000` | Un binario de un solo archivo |
| Servidor web | *Staging* (el entorno de pruebas, `127.0.0.1:8081`) y producción local (`127.0.0.1:8082`) | `127.0.0.1:8081` y `:8082` | Un servidor de archivos estáticos sobre la carpeta `releases/` |

Una nota que importa. Muchos equipos empaquetan estos servicios en contenedores y los levantan con un archivo de composición. Es una opción válida (el curso de [DevOps](https://aaramirez.github.io/devops/) explica los contenedores), pero **este curso no usa Docker**: cada servicio corre como un proceso normal de tu sistema. Las ideas son las mismas: puertos locales, datos en carpetas, versiones fijadas y comprobaciones de salud. Lo único que cambia es que, en vez de una imagen, tienes un binario o un paquete de `pip`.

Dos servicios tienen un modo de desarrollo especialmente cómodo. **Temporal** se levanta con un solo comando, `temporal server start-dev`, que arranca el servidor con una base de datos en memoria y su interfaz web: ideal para trabajar, aunque lo que guarda se pierde al apagarlo. **LiteLLM**, que reparte las llamadas a modelos, se configura con un archivo YAML donde se declaran los alias (`coding-default`, `general-default`: nombres fijos que ocultan qué modelo hay detrás) y a qué modelo real apunta cada uno; el capítulo 5 lo arma.

*Diagrama: **Los servicios locales y sus puertos.** En el centro, el plano de control (`:8080`). A su izquierda, PostgreSQL (`:5432`), que lee y escribe. Arriba, Temporal (`:7233`, con su interfaz en `:8233`), al que el plano de control y el worker se conectan. A la derecha, la puerta a los modelos (LiteLLM, `:4000`), que el worker usa para llamar a modelos externos. Abajo, Gitea (`:3000`) y el servidor web (`:8081` para staging y `:8082` para producción local), que sirve la carpeta `releases/`. Todo en `127.0.0.1`: nada se expone fuera de tu máquina.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/04-monorepo-y-entorno.html#04-diagrama-3))

Un principio de seguridad sencillo: **todos escuchan solo en `127.0.0.1`**, no en todas las interfaces de red. Así ningún otro equipo de tu red puede conectarse a la base de datos ni a la puerta de modelos mientras desarrollas.

### Práctica (en la terminal): Levanta un servidor de desarrollo de Temporal con su binario de un solo archivo y abre su interfaz

Vas a descargar la CLI de Temporal, arrancar su servidor de desarrollo y ver una misión de ejemplo esperando a un worker. Se probó con Temporal CLI 1.10 (servidor 1.32). Usa dos terminales: una para el servidor y otra para los comandos. Si el puerto 7233 o el 8233 ya está ocupado, arranca con `server start-dev --port 17233 --ui-port 18233`, agrega `--address 127.0.0.1:17233` a los demás comandos y abre `http://localhost:18233`.

En la primera terminal, descarga la CLI y arranca el servidor según tu sistema:

```
# Windows (PowerShell)
Invoke-WebRequest -Uri "https://temporal.download/cli/archive/latest?platform=windows&arch=amd64" -OutFile temporal.zip
Expand-Archive temporal.zip -DestinationPath temporal-cli
.\temporal-cli\temporal.exe server start-dev

# macOS
brew install temporal
temporal server start-dev

# Linux
curl -L -o temporal.tar.gz "https://temporal.download/cli/archive/latest?platform=linux&arch=amd64"
mkdir temporal-cli
tar -xzf temporal.tar.gz -C temporal-cli
./temporal-cli/temporal server start-dev
```

Déjala abierta: es el servidor. En la segunda terminal, en la misma carpeta, inicia un workflow de prueba, con el nombre de la misión M-0001, y míralo:

```
# Windows (PowerShell)
.\temporal-cli\temporal.exe workflow start --type MisionDemo --task-queue fabrica-misiones --workflow-id mission-M-0001
.\temporal-cli\temporal.exe workflow list
.\temporal-cli\temporal.exe workflow describe --workflow-id mission-M-0001

# macOS
temporal workflow start --type MisionDemo --task-queue fabrica-misiones --workflow-id mission-M-0001
temporal workflow list
temporal workflow describe --workflow-id mission-M-0001

# Linux
./temporal-cli/temporal workflow start --type MisionDemo --task-queue fabrica-misiones --workflow-id mission-M-0001
./temporal-cli/temporal workflow list
./temporal-cli/temporal workflow describe --workflow-id mission-M-0001
```

1. Abre [http://localhost:8233](http://localhost:8233) en el navegador. Verás la interfaz web de Temporal con el *namespace* `default` (un espacio separado donde Temporal agrupa sus workflows).
2. Entra a la lista de workflows y abre `mission-M-0001`. Mira su estado y su historia de eventos.
3. En la segunda terminal, repite el mismo comando `workflow start` y luego corre `workflow list`. No hay error: el servidor te devuelve la misma ejecución (fíjate en que el `RunId` es idéntico al de la primera vez) y la lista sigue mostrando una sola.
4. Para terminar, detén el servidor con `Ctrl+C` en la primera terminal. Si ya no lo necesitas, borra la carpeta `temporal-cli` y el archivo descargado.

**Qué observar:** el workflow está `Running` y no avanza: no hay ningún worker escuchando la cola `fabrica-misiones`, así que nadie ejecuta sus tareas. La historia tiene apenas dos eventos (la ejecución iniciada y una tarea programada) y queda guardada: cuando llegue un worker, retomará desde ahí. Fíjate también en que repetir el comando no creó una segunda `mission-M-0001`: devolvió la misma ejecución, y `workflow list` siguió mostrando una sola. Es la regla «una misión, un workflow» que el capítulo 11 aprovecha: con un identificador determinista, repetir un pedido es inofensivo. Como el servidor de desarrollo guarda en memoria, al detenerlo la historia desaparece.

## Versiones fijadas, comprobaciones de salud y un .env.example sin secretos

Tres hábitos convierten el entorno local en algo que otra persona (o un agente) puede levantar sin adivinar.

**Versiones fijadas** (*pinned versions*). «Funciona en mi máquina» suele significar «tengo otra versión que tú». Se fija todo lo que se puede:

- **Node.js y pnpm** en el propio repositorio: el campo `packageManager` o `devEngines` de `package.json` dice qué pnpm usar, y un archivo `.node-version` dice qué Node.
- **Las dependencias de JavaScript** con el `pnpm-lock.yaml`, que se versiona. En automatización (la integración continua: un servicio que corre pruebas y construcciones solo, cada vez que alguien sube un cambio) se instala con `pnpm install --frozen-lockfile`, que falla si el lockfile no coincide con los `package.json`.
- **Las dependencias de Python** de LiteLLM en un `requirements.txt` con versiones exactas (`litellm==1.113.3`), dentro de un entorno virtual.
- **Los binarios** (Temporal, Gitea, PostgreSQL) en un archivo `infrastructure/local/versiones.md` con el número de versión y de dónde se descargó cada uno.

Fijar no es lo mismo que usar la última. Al escribir este capítulo (diciembre de 2026) existen versiones más nuevas que las que usa el curso, y está bien: el curso fija las que probó.

| Pieza | Versión que usa el curso | Más reciente al 12-12-2026 |
|---|---|---|
| Node.js | 24 | 26 (LTS: soporte de largo plazo) |
| pnpm | 11 | 12 |
| TypeScript | 7.0 | 7.0 (7.1 en pruebas) |
| Temporal CLI / servidor | 1.10 / 1.32 | 1.10 / 1.32 |
| LiteLLM | 1.113 | 1.113 |
| PostgreSQL | 18 | 18.7 (la 19 salió el 19-11-2026) |

La columna de la derecha se verificó en los sitios oficiales (nodejs.org, npm, PyPI, postgresql.org y las versiones publicadas de cada proyecto); cada una cambia con frecuencia, y antes de usarla hay que volver a mirarla.

**Comprobaciones de salud** (*health checks*). Todo servicio debe poder responder «¿estás bien?» sin hacer nada pesado. Se suelen hacer dos preguntas: la de **vida** (¿el proceso está en pie?) y la de **lista** (¿puede recibir trabajo, con su base de datos conectada?). El curso de [DevOps](https://aaramirez.github.io/devops/) explica la diferencia con detalle. Estos servicios las ofrecen así:

| Servicio | Cómo se pregunta |
|---|---|
| Plano de control | `GET /salud/vida` y `GET /salud/lista` (el que escribimos nosotros) |
| LiteLLM | `GET /health/liveliness` y `GET /health/readiness` |
| Gitea | `GET /api/healthz` |
| PostgreSQL | el comando `pg_isready` |
| Temporal | la interfaz en `:8233` responde, y `temporal operator namespace list` contesta |

**El archivo `.env.example`.** La configuración que cambia entre máquinas (direcciones, puertos, claves) no va en el código sino en **variables de entorno** (valores con nombre que el sistema operativo le entrega a cada programa cuando arranca; el curso de [DevOps](https://aaramirez.github.io/devops/) explica el principio completo). Un archivo `.env` las reúne para el desarrollo local. Dos reglas lo protegen. El `.env` real, con las claves de verdad, **nunca se versiona**: está en `.gitignore`. Y en su lugar se versiona un `.env.example`, una copia con los **nombres** de las variables y valores de ejemplo **obviamente falsos**, para que cualquiera sepa qué completar:

```
# .env.example: copia este archivo a .env y reemplaza los valores
CONTROL_PLANE_PORT=8080
DATABASE_URL=postgres://fabrica:cambiame@127.0.0.1:5432/fabrica
LITELLM_BASE_URL=http://127.0.0.1:4000
LITELLM_MASTER_KEY=sk-reemplazame
TEMPORAL_ADDRESS=127.0.0.1:7233
TEMPORAL_TASK_QUEUE=fabrica-misiones
GITEA_URL=http://127.0.0.1:3000
STAGING_URL=http://127.0.0.1:8081
```

La clave de proveedor de modelos real (de OpenAI, Anthropic o el que uses) no aparece ni en el ejemplo: vive en el `.env` de LiteLLM, que solo conoce la puerta a los modelos. Ningún otro proceso la necesita, y por eso el agente jamás la ve.

*Diagrama: **De qué está hecho un entorno reproducible.** En el centro, el repositorio versionado con todo lo que fija el entorno: `.node-version`, `pnpm-lock.yaml`, `requirements.txt`, `versiones.md` y `.env.example`. A la derecha, el `.env` real (ladrillo), que solo existe en tu máquina y está en `.gitignore`. Abajo, los procesos que arrancan leyendo ambos: las versiones del repositorio y los valores del `.env`. A la izquierda, un colaborador nuevo que clona el repositorio, copia `.env.example` a `.env` y completa sus claves.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/04-monorepo-y-entorno.html#04-diagrama-4))

## La prueba de humo: servicios saludables y una llamada a un modelo

El primer sprint de una plataforma termina con una pregunta: **¿está viva?** La **prueba de humo** (*smoke test*) responde en segundos. Su nombre viene de la electrónica: se enciende un aparato nuevo y se mira si sale humo. No prueba que todo funcione bien, solo que lo básico respira. El criterio de salida del primer sprint es exactamente esta prueba: **servicios saludables y una llamada a un modelo**.

Hace dos cosas. Primero pregunta a cada servicio por su salud, en paralelo, con un plazo corto. Segundo hace una **llamada real a un modelo** por la puerta, con el alias `coding-default`, y comprueba que vuelva una respuesta con contenido. Esa segunda comprobación vale más de lo que parece: confirma de una vez que la puerta está arriba, que el alias existe, que la clave del proveedor es válida y que hay salida a internet. Si pasa, la cadena completa de la que dependerán todos los agentes funciona.

```
// tests/integration/humo.ts: ¿respiran los servicios y contesta un modelo?
interface Servicio {
  nombre: string;
  url: string;
}

const servicios: Servicio[] = [
  { nombre: "plano de control", url: "http://127.0.0.1:8080/salud/lista" },
  { nombre: "puerta a modelos", url: "http://127.0.0.1:4000/health/liveliness" },
  { nombre: "temporal (interfaz)", url: "http://127.0.0.1:8233" },
  { nombre: "gitea", url: "http://127.0.0.1:3000/api/healthz" },
  { nombre: "staging", url: "http://127.0.0.1:8081" },
];

// fetch lanza «fetch failed»; el motivo real (ECONNREFUSED, por ejemplo) va en e.cause.code
function motivo(e: unknown): string {
  if (e instanceof Error) {
    const causa = e.cause as { code?: string } | undefined;
    return causa?.code ?? e.message;
  }
  return String(e);
}

async function revisar(s: Servicio): Promise<boolean> {
  const t0 = performance.now();
  try {
    const r = await fetch(s.url, { signal: AbortSignal.timeout(3000) });
    const ms = Math.round(performance.now() - t0);
    console.log(`${r.ok ? "OK   " : "FALLA"} ${s.nombre} (${r.status}, ${ms} ms)`);
    return r.ok;
  } catch (e) {
    console.log(`FALLA ${s.nombre} (${motivo(e)})`);
    return false;
  }
}

async function llamarAlModelo(): Promise<boolean> {
  const clave = process.env.LITELLM_MASTER_KEY ?? "";
  const t0 = performance.now();
  try {
    const r = await fetch("http://127.0.0.1:4000/v1/chat/completions", {
      method: "POST",
      headers: { "content-type": "application/json", authorization: `Bearer ${clave}` },
      body: JSON.stringify({
        model: "coding-default",
        messages: [{ role: "user", content: "Responde solo con la palabra: listo" }],
        max_tokens: 10,
      }),
      signal: AbortSignal.timeout(30000),
    });
    const datos = (await r.json()) as { choices?: { message?: { content?: string } }[] };
    const texto = datos.choices?.[0]?.message?.content?.trim() ?? "";
    const ms = Math.round(performance.now() - t0);
    console.log(`${r.ok && texto ? "OK   " : "FALLA"} llamada al modelo coding-default (${r.status}, ${ms} ms): «${texto}»`);
    return r.ok && texto.length > 0;
  } catch (e) {
    console.log(`FALLA llamada al modelo (${motivo(e)})`);
    return false;
  }
}

const resultados = await Promise.all(servicios.map(revisar));
const modelo = await llamarAlModelo();
const todo = resultados.every(Boolean) && modelo;
console.log(todo ? "\nPrueba de humo: APROBADA" : "\nPrueba de humo: FALLÓ");
process.exitCode = todo ? 0 : 1;
```

Con Node 24 (que ejecuta TypeScript sin compilarlo, mientras el código use solo sintaxis de tipos) se corre con `node --env-file=.env tests/integration/humo.ts`. Cada línea empieza con `OK` o `FALLA` y el programa termina con código 0 o 1, de modo que la integración continua puede usarla sin cambios. Con todo en marcha, la salida se ve así (los tiempos son de ejemplo):

```
OK    plano de control (200, 14 ms)
OK    puerta a modelos (200, 9 ms)
OK    temporal (interfaz) (200, 22 ms)
OK    gitea (200, 18 ms)
OK    staging (200, 6 ms)
OK    llamada al modelo coding-default (200, 1240 ms): «listo»

Prueba de humo: APROBADA
```

Si Gitea estuviera apagado, su línea sería `FALLA gitea (ECONNREFUSED)`: la función `motivo` va a buscar el código a `e.cause.code`, porque el mensaje del propio error solo dice `fetch failed`. El resumen final diría `Prueba de humo: FALLÓ` y el programa terminaría con código 1.

*Diagrama: **La prueba de humo, paso a paso.** El guion `humo.ts` lanza en paralelo cinco comprobaciones de salud (plano de control, puerta a modelos, Temporal, Gitea y staging) y, cuando terminan, una llamada al alias `coding-default` por la puerta. Un semáforo final reúne los seis resultados: si todos son verdes, el guion termina con código 0 (primer sprint cumplido); si alguno falla, imprime cuál y termina con código 1. A la derecha, el mensaje que cada fallo suele indicar.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/04-monorepo-y-entorno.html#04-diagrama-5))

La prueba no reemplaza a las pruebas de verdad. Tiene un solo trabajo: que cada vez que alguien levante el entorno, pueda decir en diez segundos «está sano» o «esto falta». Es lo primero que corre en una máquina nueva, después de una actualización de versiones y, más adelante, antes de cada prueba de aceptación de punta a punta.

> **En la práctica.** Un equipo recién formado pierde media mañana por persona levantando el entorno: una variable que falta, un puerto ocupado por otro programa, una versión de Node distinta. Quien tiene una prueba de humo la corre, ve en rojo «gitea (ECONNREFUSED)», que es el aviso del sistema operativo de que nadie escucha en ese puerto, y sabe a dónde mirar. Y como es un programa, puede correrse en la integración continua para detectar que un cambio de configuración rompió el entorno antes de que lo descubra una persona.

**La pieza de la fábrica:** Un monorepo con prueba de humo desde el día uno.

### Pruébate

- **¿Qué ventaja tiene un monorepo para una fábrica cuyas piezas comparten tipos de datos?**
  Respuesta: Un cambio en un tipo (por ejemplo, un estado de misión) se hace una vez, en un solo pull request, y llega a la API, al worker y a la CLI a la vez, con las pruebas corriendo sobre el conjunto. En repositorios separados habría que publicar versiones y actualizar cada dependencia.
- **¿Por qué la API y el worker son procesos separados, pero la puerta de herramientas y el gestor de sandboxes son bibliotecas?**
  Respuesta: La API debe responder rápido y estar siempre disponible, mientras que el worker hace trabajo largo y pesado; juntos, uno afectaría al otro. Las demás piezas se importan como módulos: así se evita el costo de contratos de red, despliegues y fallos de comunicación que no se necesitan todavía.
- **¿Cuándo conviene extraer un módulo a un servicio propio?**
  Respuesta: Cuando necesita escalar por su cuenta, aislar sus fallos o ser desplegado por otro equipo. Como ya está detrás de una interfaz clara, la extracción es una mudanza y no una reescritura.
- **¿Por qué todos los servicios locales escuchan solo en `127.0.0.1`?**
  Respuesta: Para que nadie más en tu red pueda conectarse a la base de datos ni a la puerta de modelos mientras desarrollas.
- **¿Qué diferencia hay entre fijar una versión y usar la última, y qué se versiona de la configuración?**
  Respuesta: Fijar es declarar la versión exacta que se probó (lockfile, `.node-version`, `requirements.txt`); usar la última cambia sin avisar. Se versiona `.env.example`, con nombres y valores falsos; el `.env` real, con claves, está en `.gitignore`.
- **¿Qué comprueba la llamada al modelo dentro de la prueba de humo?**
  Respuesta: Que la puerta a los modelos está arriba, que el alias existe, que la clave del proveedor es válida y que hay salida a internet. Si responde con contenido, la cadena de la que dependerán los agentes funciona.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una variable de entorno y cómo la lee un programa mientras corre?
   Pista: busca «environment variables explained».
2. ¿Qué ventajas y qué riesgos tiene distribuir un servicio como un binario de un solo archivo, como Gitea o la CLI de Temporal, en lugar de un contenedor?
   Pista: busca «single binary deployment vs containers».
3. ¿Para qué sirve un *namespace* en Temporal y cómo se usan para separar equipos o entornos?
   Pista: busca «Temporal namespace».
4. ¿Qué sintaxis de TypeScript (como `enum`) necesita transformarse para ejecutarse y por qué no basta con borrar los tipos?
   Pista: busca «TypeScript erasableSyntaxOnly enum».
5. ¿Qué es un puerto TCP y qué hace un programa cuando «escucha» en uno?
   Pista: busca «what is a TCP port listening».

### Para saber más

- [pnpm: espacios de trabajo](https://pnpm.io/workspaces) · documentación, en inglés
- [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) · artículo de Martin Fowler, en inglés
- [Instalar la CLI de Temporal](https://docs.temporal.io/cli/setup-cli) · documentación, en inglés
- [Node.js: ejecutar TypeScript de forma nativa](https://nodejs.org/api/typescript.html) · documentación, en inglés
- [DevOps: variables de entorno, salud de los servicios e integración continua](https://aaramirez.github.io/devops/) · curso hermano
- [Monorepo tools](https://monorepo.tools) · sitio comparativo, en inglés
