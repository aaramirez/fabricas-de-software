---
titulo: "Los sandboxes: dónde trabaja el agente"
curso: "Fábricas de software"
posicion: "Capítulo 10 de 26"
url: https://aaramirez.github.io/fabricas-de-software/10-sandboxes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los sandboxes: dónde trabaja el agente

*Un agente de código instala paquetes, corre pruebas y ejecuta lo que escribió. Todo eso es ejecutar código que nadie revisó antes. El sandbox es el cuarto cerrado donde ocurre: sin red, sin secretos del anfitrión y con límites, para que lo peor que pueda pasar sea perder un cuarto desechable.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/10-sandboxes.html.

## Qué aísla un sandbox: archivos, procesos, red, recursos y credenciales

La puerta de herramientas del capítulo 9 decide **qué** puede pedir el agente. El sandbox decide **dónde** corre lo que se ejecuta. Son dos defensas distintas y se necesitan las dos: la puerta puede equivocarse al clasificar una herramienta, y un `npm install` correcto ejecuta —o, según la versión de npm, puede ejecutar— los scripts que traen las dependencias, sin que nadie lo pida.

Un **sandbox** (*sandbox*, en español «caja de arena», un entorno de ejecución cerrado) es un espacio donde un programa corre con acceso limitado a lo que lo rodea. En la fábrica hay uno por misión, y es donde el desarrollador construye el sitio, instala dependencias y corre las pruebas.

> **Imagínalo así.** Un laboratorio de química tiene una campana de extracción: el experimento peligroso se hace dentro de una caja de vidrio, con guantes, y lo que sale pasa por un filtro. Nadie confía en que el experimento saldrá bien; confían en que, si sale mal, el daño se queda dentro de la caja. El sandbox es la campana de la fábrica.

Cinco cosas se aíslan, y conviene pensarlas por separado porque se cierran con mecanismos distintos:

1. **Archivos** (*filesystem*). El agente ve un sistema de archivos propio. Solo puede escribir en su espacio de trabajo; el resto es de solo lectura o no existe. En Linux lo logran los **espacios de nombres de montaje** (*mount namespaces*).
2. **Procesos.** El agente solo ve y puede terminar sus propios procesos, no los del worker ni los de otras misiones. Lo logran los **espacios de nombres de procesos** (*PID namespaces*).
3. **Red.** El sandbox no tiene salida a internet ni a la red interna. Lo logran los **espacios de nombres de red** (*network namespaces*), más un proxy para las pocas salidas permitidas.
4. **Recursos.** Un tope de **CPU** (*Central Processing Unit*, el procesador), memoria, procesos y disco. Lo logran los **grupos de control** (*control groups*, *cgroups*), un mecanismo del núcleo de Linux que mide y limita lo que consume un grupo de procesos.
5. **Credenciales.** Sin variables de entorno, archivos de configuración ni claves del anfitrión. Esto no lo hace el núcleo: lo hace la disciplina de **no montarlas ni heredarlas**.

*Diagrama: **Las cinco paredes del sandbox.** En el centro, el agente y su espacio de trabajo, el clon de la rama de la misión. Alrededor, las cinco cosas que se aíslan y el mecanismo de cada una. Las cuatro primeras las pone la tecnología de aislamiento; la quinta la pone quien construye el sandbox.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/10-sandboxes.html#10-diagrama-1))

Estos mecanismos son los mismos que usan los contenedores; el manual de Linux describe los espacios de nombres en [manual de namespaces](https://man7.org/linux/man-pages/man7/namespaces.7.html) y la documentación del núcleo los grupos de control en [documentación de cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html). Si algún día el sandbox no es un contenedor, las cinco paredes siguen siendo las mismas.

El mecanismo general de aislamiento y credenciales de un agente, para cualquier arnés, es tema del curso Cómo construir un arnés ([capítulo de aislamiento y credenciales](https://aaramirez.github.io/arneses/10-credenciales-y-aislamiento.html)). Este capítulo cuenta la versión de la fábrica: **un espacio de trabajo por misión**, creado y destruido por un proceso de confianza.

## Contenedores sin root, gVisor y microVM como Firecracker: niveles de aislamiento

No todos los sandboxes aíslan igual. La diferencia está en **qué núcleo** (*kernel*, el corazón del sistema operativo que maneja los archivos, los procesos y la red) atiende lo que hace el agente. Hay tres niveles habituales.

**Contenedor sin root** (*rootless container*). Un contenedor es un proceso normal con espacios de nombres y grupos de control; **comparte el núcleo del anfitrión**. «Sin root» significa que ni el motor de contenedores ni el proceso del agente tienen privilegios de administrador en el anfitrión (se logra con espacios de nombres de usuario: un «root» dentro del contenedor es solo un usuario común afuera). Es el nivel más barato y más rápido, y su frontera es el propio núcleo: si el agente encuentra una falla en una llamada al sistema, esa falla es del anfitrión. La documentación del modo sin root de Docker lo explica en [documentación del modo sin root](https://docs.docker.com/engine/security/rootless/).

**gVisor.** Es un proyecto de Google que interpone un **núcleo en el espacio de usuario**: un programa llamado **Sentry**, escrito en Go (un lenguaje con seguridad de memoria), que recibe las llamadas al sistema del agente y las atiende él mismo. Al núcleo real solo llegan unas pocas, indirectas. Se integra con las herramientas de contenedores mediante un ejecutor compatible con el estándar **OCI** (*Open Container Initiative*, la iniciativa abierta que define el formato y la ejecución de contenedores), `runsc` ([documentación de gVisor](https://gvisor.dev/docs/)). Cuesta algo de velocidad en cargas que hacen muchísimas llamadas al sistema, y no implementa absolutamente todo Linux.

**microVM.** Una **máquina virtual mínima** (*microVM*) corre el agente sobre **su propio núcleo invitado**, dentro de una máquina virtual por hardware; entre ella y el anfitrión solo hay un monitor de máquinas virtuales muy pequeño. **Firecracker**, de Amazon, es el ejemplo más conocido: usa la virtualización del núcleo de Linux (**KVM**, *Kernel-based Virtual Machine*, máquina virtual basada en el núcleo), emula solo cinco dispositivos, arranca en menos de 125 milisegundos y gasta menos de 5 MiB de memoria por máquina, según su propio sitio ([sitio de Firecracker](https://firecracker-microvm.github.io/)). Es la tecnología con la que **AWS** (*Amazon Web Services*, la nube de Amazon) aísla funciones de **Lambda** (su servicio para correr funciones sueltas bajo demanda) de clientes distintos, y es la frontera más fuerte de las tres.

*Diagrama: **Quién atiende las llamadas al sistema del agente en cada nivel.** En el contenedor, el núcleo del anfitrión recibe todas. Con gVisor, el Sentry las atiende y solo un conjunto reducido llega al núcleo real. En la microVM, el agente tiene su propio núcleo y el anfitrión solo habla con el monitor de máquinas virtuales. Abajo, cómo elegir.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/10-sandboxes.html#10-diagrama-2))

¿Cuál usar? Depende de **de quién es el código que va a correr**, no de qué tan de moda esté la tecnología:

- Si el agente corre las pruebas de un producto que la fábrica misma escribió, un contenedor sin root, con red mínima y con límites es razonable.
- Si el producto se incorpora desde afuera (la misión M-0006, que trae la página de Rocío Andrade) o se actualiza una dependencia (M-0004), el `npm ci` descarga código de terceros y, según la versión de npm, puede ejecutar los scripts de las dependencias; y el build y las pruebas importan su código de todos modos, con el permiso del agente. Ahí conviene gVisor o una microVM.
- Si la fábrica algún día ejecuta código de clientes desconocidos, la microVM deja de ser opcional.

La Software Factory del curso empieza con el contenedor sin root y deja gVisor como mejora para cuando se incorporen productos de terceros; las microVM se reservan para el escenario hostil. **Las prácticas de este curso no usan ninguno de los tres**: no necesitas instalar Docker ni nada parecido. Usan lo que corre directo en tu máquina, que sirve para entender los límites aunque no sea un sandbox completo. Existen también servicios en la nube que ofrecen sandboxes como producto; algunos, como Modal, documentan que usan gVisor o microVM.

Compara los tres niveles con un trabajo concreto y mira qué cuesta cada uno:

> **Laboratorio interactivo: Compara contenedor, gVisor y microVM: aislamiento, arranque y costo**
>
> Elige qué va a correr el sandbox, el nivel de aislamiento y cuántas misiones corren a la vez. Las barras muestran la exposición del núcleo, el arranque, la memoria extra y el tiempo de un `npm ci` (cifras simuladas: órdenes de magnitud). Busca el nivel que alcanza para cada escenario y cuándo pagas aislamiento que el trabajo no necesita.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/10-sandboxes.html#10-lab-2

## Sin socket del motor de contenedores, sin home y sin secretos del anfitrión

Un sandbox perfecto en el núcleo puede ser inútil si se le monta algo que no debía. Los errores reales casi nunca son «el aislamiento falló»; son «alguien le dio acceso a esto por comodidad». Hay tres cosas que **nunca** entran.

**El socket del motor de contenedores.** Si se usa un motor de contenedores, este escucha en un socket (un archivo especial) por el que se le piden operaciones. Quien pueda escribir ahí puede pedir «crea otro contenedor con la raíz del anfitrión montada», y con eso tiene el control de la máquina. Por eso la regla del diseño de la fábrica es tajante: los agentes no tienen acceso al socket. Quien crea los sandboxes es un proceso de confianza (la última sección), no el agente.

**La carpeta personal (*home*) del anfitrión.** En ella viven `~/.ssh` (claves de Git), `~/.aws` o `~/.config` (credenciales de nube), `~/.npmrc` (tokens de publicación) y el historial de la terminal. El sandbox tiene su propia carpeta personal, vacía y desechable.

**Los secretos del anfitrión.** El archivo `.env` del monorepo, las variables de entorno del worker y los archivos de configuración con claves. Un proceso hijo hereda por omisión las variables de entorno de su padre: por eso el worker arranca el sandbox con un **entorno limpio**, al que añade solo las pocas variables que la tarea necesita.

*Diagrama: **Lo que se monta y lo que no.** A la izquierda, lo que existe en el anfitrión y nunca entra: el socket del motor, la carpeta personal, el `.env` y las variables del worker. A la derecha, lo que sí tiene el sandbox: una raíz de solo lectura con la imagen fijada por huella, el espacio de trabajo con escritura, una carpeta temporal en memoria y una salida de artefactos que controla el worker.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/10-sandboxes.html#10-diagrama-3))

El resto de la configuración sigue la misma lógica de **mínimo privilegio**: usuario sin root (la imagen del curso de DevOps, `distroless` con el usuario 65532, es un buen modelo), sistema de archivos raíz de solo lectura, sin privilegios adicionales ni capacidades del núcleo que no se usen, y la imagen **fijada por huella** (`sha256:…`, no por una etiqueta como `latest` que cambia). La huella garantiza que la imagen de hoy es la que se probó ayer. En la fábrica, el perfil de un sandbox es un dato versionado, no una lista de opciones de línea de comandos. Un perfil podría verse así:

```
# factories/static-web/sandbox-profile.yaml (ejemplo)
runtime: container-rootless          # o gvisor, o microvm
image: registro.codigo.ejemplo.com/fabrica/sandbox-node@sha256:9a41e7c0d3b8...
user: 65532
rootfs: read-only
mounts:
  - { path: /workspace, mode: rw }   # el único lugar con escritura
  - { path: /tmp, mode: rw, type: memory }
secrets: none
network: proxy-allowlist             # ver la sección de red
limits: { cpu: 2, memoryMb: 1024, diskMb: 2048, pids: 256, timeoutSeconds: 1200 }  # mayor que los 900 s del agente
```

La huella de ejemplo está abreviada a doce caracteres; una real tiene los sesenta y cuatro.

Más lecciones de seguridad para contenedores en general, incluidas las del curso de DevOps, están en [curso de DevOps, contenedores](https://aaramirez.github.io/devops/04-contenedores.html).

## Límites de CPU, memoria y tiempo

Un agente puede equivocarse sin mala intención: un bucle infinito, una prueba que reserva toda la memoria, un `npm install` que descarga medio internet, un proceso que se multiplica hasta saturar la máquina. Los límites hacen que ese error cueste una misión y no la fábrica entera. Los cuatro de siempre:

| Límite | Qué evita | Qué ocurre al pasarse |
|---|---|---|
| **CPU** (núcleos o fracción) | Que una misión deje sin cómputo a las demás | Se la frena: va más lenta, pero no cae |
| **Memoria** | Que un proceso se coma la máquina | El núcleo mata el proceso («sin memoria», *out of memory*, OOM) |
| **Procesos** (cantidad) | Una «bomba de procesos» (*fork bomb*) que crea procesos sin fin | Falla la creación de nuevos procesos |
| **Tiempo** (plazo) | Un trabajo que nunca termina y consume presupuesto | El worker mata el sandbox y la misión falla con un motivo claro |

Además hay dos límites que se olvidan: **el disco** (la cuota del espacio de trabajo y de `/tmp`) y **el tamaño de la salida** (un registro que crece sin parar llena la memoria del worker que lo lee). Las definiciones de los agentes del capítulo 7 ya traen tres límites propios, `maxAttempts`, `timeoutSeconds` y `maxCostUsd`: el plazo aparece en dos lugares, el del agente (cuánto se le deja trabajar: 900 segundos para el desarrollador) y el del sandbox (cuánto tiempo vive: 1200 en el perfil de arriba). Ponerlos iguales es un error común: el del sandbox debe ser algo mayor, para que sea el agente quien termine con un mensaje ordenado y no el worker quien lo mate.

Cortar un proceso no es instantáneo. Un vigilante que mide el consumo cada cierto tiempo lo detecta con un pequeño retraso, y el proceso puede pasarse antes de caer. Los grupos de control del núcleo lo hacen de forma inmediata porque el límite lo aplica el propio núcleo, por eso son la forma preferida en Linux. En cualquier caso, el criterio de diseño es el mismo: **los límites los pone y los hace cumplir quien está fuera del sandbox.**

### Práctica (en la terminal): Un proceso de Python con límite de tiempo y de memoria: mira cómo se corta

Vas a escribir un pequeño «worker» que lanza cuatro programas hijos dentro de un espacio desechable, con un entorno limpio, y los corta si se pasan de tiempo o de memoria. No es un sandbox completo (no aísla la red ni los archivos) pero muestra tres de las cinco paredes: el entorno limpio, el tope de recursos y el espacio de trabajo propio. Funciona igual en Windows, macOS y Linux, y usa `psutil` para medir la memoria. Necesitas Python 3.10 o más nuevo.

Crea la carpeta y el entorno virtual:

```
# Windows (PowerShell)
mkdir fabrica-practicas\cap10
cd fabrica-practicas\cap10
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install psutil

# macOS y Linux
mkdir -p fabrica-practicas/cap10
cd fabrica-practicas/cap10
python3 -m venv .venv
source .venv/bin/activate
pip install psutil
```

Crea `limites.py`:

```
# limites.py: corre un proceso hijo con límite de tiempo y de memoria, y con un entorno limpio
import os, shutil, subprocess, sys, tempfile, time
import psutil

def memoria_total(proceso):
    # En un entorno virtual de Windows el hijo real cuelga de un lanzador: se suma todo el árbol
    try:
        return sum(p.memory_info().rss for p in [proceso, *proceso.children(recursive=True)]) / 1_048_576
    except psutil.Error:
        return 0.0

def matar_arbol(proceso):
    for p in [*proceso.children(recursive=True), proceso]:
        try:
            p.kill()
        except psutil.Error:
            pass

def correr(nombre, codigo, tiempo_s=3.0, memoria_mb=150):
    # Entorno limpio: el hijo no hereda tus variables (claves, tokens, rutas personales)
    entorno = {k: v for k, v in os.environ.items() if k in ("SYSTEMROOT",)}
    espacio = tempfile.mkdtemp(prefix="espacio-")          # una carpeta de trabajo propia y desechable
    inicio = time.monotonic()
    hijo = subprocess.Popen([sys.executable, "-c", codigo], cwd=espacio, env=entorno,
                            stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)
    proceso, pico, motivo = psutil.Process(hijo.pid), 0.0, "terminó solo"
    while hijo.poll() is None:
        pico = max(pico, memoria_total(proceso))
        if time.monotonic() - inicio > tiempo_s:
            motivo = f"CORTADO por tiempo (más de {tiempo_s:g} s)"
        elif pico > memoria_mb:
            motivo = f"CORTADO por memoria (más de {memoria_mb} MB)"
        if motivo != "terminó solo":
            matar_arbol(proceso)
            break
        time.sleep(0.05)
    salida, error = hijo.communicate()
    shutil.rmtree(espacio, ignore_errors=True)               # como destroy: el espacio desechable se borra siempre
    print(f"[{nombre}] {motivo} · {time.monotonic() - inicio:.1f} s · pico {pico:.0f} MB")
    for linea in (salida + error).strip().splitlines()[-2:]:
        print("    ", linea)

CASOS = {
    "bucle":   "while True: pass",
    "memoria": "datos = []\nwhile True: datos.append(bytearray(10_000_000))",
    "secreto": "import os\nprint('FABRICA_TOKEN =', os.environ.get('FABRICA_TOKEN'))",
    "normal":  "print(sum(range(1_000_000)))",
}

if __name__ == "__main__":
    os.environ["FABRICA_TOKEN"] = "token-de-ejemplo-no-es-real"   # lo que el anfitrión sí tiene
    for nombre, codigo in CASOS.items():
        correr(nombre, codigo)
```

Córrelo:

```
# Windows (PowerShell)
python -X utf8 limites.py

# macOS y Linux
python3 limites.py
```

1. Lee la salida de los cuatro casos. ¿Cuál se cortó por tiempo, cuál por memoria y cuáles terminaron solos?
2. Mira el caso `secreto`: el programa hijo pide la variable `FABRICA_TOKEN`, que sí existe en tu proceso. ¿Qué imprime?
3. Cambia el límite de memoria a `memoria_mb=400` y vuelve a correr. Anota en qué MB se cortó el caso `memoria`.
4. Comenta la línea `entorno = {...}` y pasa `env=os.environ` a `Popen`. Repite el caso `secreto`.

**Qué observar:** el bucle cae por tiempo y el reservador de memoria por memoria, sin que el programa hijo pueda hacer nada: los límites los aplica quien está afuera. El hijo del caso `secreto` imprime `None` porque arrancó con un entorno limpio; con `env=os.environ`, lo hereda todo. El pico de memoria medido puede pasarse bastante del límite (en pruebas, con un límite de 150 MB el pico medido fue de entre 237 y 356 MB, y con 400 MB, de unos 529 MB), porque el vigilante revisa cada 50 milisegundos y el programa reserva memoria más rápido que eso: un límite aplicado por el núcleo (grupos de control) cortaría exactamente en el tope. Cada caso también creó una carpeta `espacio-…` en la carpeta temporal del sistema, y el programa la borra al terminar, igual que `destroy` borra un espacio de trabajo. Los megabytes exactos varían con tu máquina.

## Red denegada por defecto y un proxy de salida con lista permitida

La red es la pared que más se rompe, porque muchas tareas legítimas la necesitan: instalar dependencias, llamar a la puerta a los modelos. La tentación es abrirla. La regla de la fábrica es la contraria: **la red está denegada por defecto**, y se agregan salidas una por una, justificadas.

El patrón es el **proxy de salida con lista permitida** (*egress proxy with allowlist*). El sandbox no tiene ninguna interfaz de red hacia afuera; su único camino es un proxy que corre fuera, en el anfitrión de confianza. El proxy mira a dónde se quiere ir y decide: está en la lista, pasa; no está, se rechaza. Y en ambos casos anota el intento. Herramientas de código abierto como Squid o Envoy pueden hacer ese papel.

*Diagrama: **La red denegada por defecto.** El agente no tiene interfaz de red; lo único que existe es una ruta hacia el proxy de salida. El proxy deja pasar dos destinos (la puerta a los modelos y el registro de paquetes) y rechaza y registra lo demás, incluido el intento de llegar a un servidor ajeno. Abajo, tres preguntas de diseño de la lista.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/10-sandboxes.html#10-diagrama-4))

La lista de la línea de sitios estáticos es corta:

| Destino | Para qué | Por qué es necesario |
|---|---|---|
| `127.0.0.1:4000` (la puerta a los modelos) | Que el agente llame a `coding-default` | Sin él, no hay agente |
| `registry.npmjs.org` | Que `npm ci` descargue dependencias | Sin él, no se construye el sitio |

Tres cuidados que no se ven a primera vista:

- **Una lista permitida no es una garantía de que no salgan datos.** Si se permite un servicio que acepta contenido de cualquiera (una plataforma de código, un sitio de pegado), un agente engañado puede sacar datos por ahí. Por eso la lista es mínima y, mejor, las dependencias se descargan de un espejo propio de la fábrica.
- **El proxy filtra por destino, no por contenido.** Con conexiones cifradas solo ve a qué dominio se conecta. Es suficiente para esta defensa, pero conviene saberlo.
- **La lista no la cambia el agente.** Cambia con una revisión de una persona, igual que los permisos del capítulo 9.

Probar la red del sandbox es parte de las pruebas de aceptación de la fábrica: «denegar herramienta no autorizada, acceso a secretos y despliegue sin aprobación» es uno de los casos que el diseño exige pasar antes de cualquier ampliación. Es el momento de poner a prueba el sandbox entero:

> **Laboratorio interactivo: Prueba el sandbox: un agente intenta leer secretos, salir a internet y llenar el disco, y cada límite responde**
>
> Configura el sandbox: usuario, red, el socket del motor, la carpeta personal y los límites de memoria, disco y tiempo. Ocho intentos del agente se evalúan contra tu configuración, incluido un `npm ci` legítimo. Busca qué ajuste deja pasar cada intento dañino, y por qué cerrar la red del todo rompe el trabajo legítimo.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/10-sandboxes.html#10-lab-1

## El worker de confianza que crea y destruye espacios de trabajo

Queda una pregunta: ¿quién crea el sandbox? No puede ser el agente (no tiene acceso al socket del motor ni a nada de afuera) ni el workflow (su código debe ser determinista y no hace efectos). Es un **worker de confianza** (*trusted worker*): un proceso de la fábrica, con los privilegios necesarios y sin ningún modelo dentro, que ejecuta las actividades que tocan el mundo. En el diseño de la fábrica, su contrato es corto:

```
interface SandboxManager {
  create(input: { missionId: string; baseCommit: string; imageDigest: string }): Promise<string>;
  destroy(workspaceId: string): Promise<void>;
}
```

Con `create`, el worker prepara un **espacio de trabajo** (*workspace*): clona el commit base de la misión, arranca el sandbox con su perfil y devuelve un identificador. Con `destroy`, lo elimina. Entre uno y otro corre el agente. Algunas reglas hacen que esto sea robusto:

- **Un espacio por misión.** Dos misiones sobre el mismo producto (el diseño exige poder correrlas a la vez sin perder cambios) trabajan en clones distintos, en ramas distintas.
- **Se crea desde un commit base fijo**, el `base_commit` de la misión. Si `main` cambió mientras tanto, la fábrica revalida sobre la nueva base; no arrastra cambios ajenos.
- **Solo salen artefactos, y con huella.** El worker copia afuera el parche, el informe de pruebas y los registros, y calcula la huella de cada uno. Nada de lo que el agente haga entra al anfitrión por montaje.
- **`destroy` siempre corre**, con éxito, con fallo o al cancelar. Y como `destroy` puede fallar (cae el worker, se corta la luz), un **barredor** (*sweeper*) periódico destruye los espacios que quedaron sin misión viva.
- **`create` y `destroy` son idempotentes.** Si se repiten con la misma misión, no crean dos espacios ni fallan por no encontrar el que ya se borró. Esto se vuelve esencial en el siguiente capítulo, donde un orquestador puede repetir una actividad.

*Diagrama: **La vida de un espacio de trabajo.** El tiempo corre hacia abajo entre el workflow, el worker de confianza y el sandbox. El workflow pide crear; el worker clona el commit y arranca el sandbox; el agente trabaja adentro; el worker exporta los artefactos con su huella y destruye el espacio, pase lo que pase. Abajo, el barredor que limpia los huérfanos.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/10-sandboxes.html#10-diagrama-5))

En el monorepo del capítulo 4, este código vive en `packages/sandbox-manager/` y lo usa `apps/worker/`. Que sea una **librería**, no un microservicio, es una decisión consciente de la primera versión: menos piezas que operar. Más adelante, cuando la fábrica atienda a varios equipos, el administrador de sandboxes puede separarse en un servicio propio, sin que los agentes ni los workflows lo noten, porque dependen solo del contrato.

El worker de confianza es también la razón por la que los capítulos 9 y 10 se complementan. La puerta decide qué se puede pedir. El worker decide dónde corre. El orquestador del capítulo 11 decide en qué orden y qué pasa cuando algo se cae.

**Todo se ejecuta aislado, con red cerrada y límites.**

### Pruébate

- **¿Cuáles son las cinco cosas que aísla un sandbox y qué mecanismo cierra cada una?**
  Respuesta: Archivos (espacio de nombres de montaje y raíz de solo lectura), procesos (espacio de nombres de procesos), red (espacio de nombres de red y un proxy), recursos (grupos de control con topes) y credenciales (no montarlas ni heredarlas).
- **¿Qué diferencia hay entre un contenedor sin root y una microVM en cuanto al núcleo?**
  Respuesta: El contenedor comparte el núcleo del anfitrión; la microVM corre al agente sobre su propio núcleo invitado, dentro de una máquina virtual por hardware, y el anfitrión solo habla con el monitor de máquinas virtuales.
- **¿Por qué ningún agente debe tener acceso al socket del motor de contenedores?**
  Respuesta: Porque quien puede escribir en él puede pedir que se cree un contenedor con la raíz del anfitrión montada, y con eso controla la máquina. Los sandboxes los crea un worker de confianza.
- **¿Por qué cerrar la red del todo rompe una misión que usa `npm ci` y cómo se resuelve?**
  Respuesta: Porque descargar las dependencias necesita salir a un registro de paquetes. Se resuelve con un proxy de salida y una lista permitida mínima, no abriendo la red.
- **¿Por qué el plazo del sandbox debe ser algo mayor que el plazo del agente?**
  Respuesta: Para que sea el agente quien termine con un mensaje ordenado y no el worker quien lo mate. Cada límite lo pone y lo hace cumplir quien está fuera del sandbox.
- **¿Qué hace el barredor de espacios de trabajo y por qué hace falta?**
  Respuesta: Destruye los espacios que quedaron sin una misión viva, por ejemplo si cayó el worker antes de que corriera `destroy`. Hace falta porque destruir también puede fallar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una llamada al sistema (*system call*) y por qué es la frontera entre un programa y el núcleo?
   Pista: busca «system call Linux syscall».
2. ¿Qué es seccomp y cómo reduce las llamadas al sistema que puede hacer un proceso?
   Pista: busca «seccomp-bpf profile».
3. ¿Qué es KVM y qué hace falta en un procesador para que funcione una microVM?
   Pista: busca «KVM hardware virtualization Intel VT-x AMD-V».
4. ¿Qué es un ataque de «escape del contenedor» (*container escape*) y qué lo hizo posible en casos conocidos?
   Pista: busca «container escape CVE runc».
5. ¿Qué es `overlayfs` y cómo permite que un contenedor use una imagen de solo lectura con una capa de escritura desechable encima?
   Pista: busca «overlayfs lowerdir upperdir».

### Para saber más

- [Documentación de gVisor](https://gvisor.dev/docs/) · documentación, en inglés
- [Firecracker](https://firecracker-microvm.github.io/) · proyecto, en inglés
- [Docker en modo sin root](https://docs.docker.com/engine/security/rootless/) · documentación, en inglés
- [Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) · documentación del núcleo, en inglés
- [namespaces(7)](https://man7.org/linux/man-pages/man7/namespaces.7.html) · manual de Linux, en inglés
