---
titulo: "Onboard: incorporar y comprender un producto existente"
curso: "Fábricas de software"
posicion: "Capítulo 16 de 26"
url: https://aaramirez.github.io/fabricas-de-software/16-incorporar-un-producto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Onboard: incorporar y comprender un producto existente

*Hasta aquí la fábrica construyó lo que ella misma creó. Ahora llega un producto que ya existe, con su historia, sus decisiones y sus defectos. Este capítulo cuenta cómo se incorpora sin tocarlo, cómo se mide su estado de partida y cómo se guarda lo que se aprendió para que la próxima misión no empiece de cero.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/16-incorporar-un-producto.html.

## Clonar un commit autorizado y no tocar el código durante el inventario

Hasta ahora, cada producto nació en la fábrica: `sitio-clinica` lo creó la misión M-0001 (capítulo 13), así que ella conoce cada archivo porque lo escribió. Un producto que ya existe es lo contrario: alguien lo construyó antes, con sus costumbres, y nadie le explicó por qué está hecho así. Código Ejemplo recibe ese pedido de Rocío Andrade, la ilustradora de Páginas web: quiere que la agencia le mantenga su página personal, que ya está publicada y que ella hizo a mano con HTML y CSS.

La fábrica no puede simplemente seguir con el flujo de creación, porque no hay nada que crear. Necesita un workflow (el recorrido de pasos de una misión) distinto, el de **incorporación** (*onboarding*; en el diseño de la fábrica se llama **Onboard**). Su regla central cabe en una línea: **antes de cambiar nada, entender; y mientras se entiende, no tocar nada.**

> **Imagínalo así.** Cuando llegas a una casa para hacer el mantenimiento, lo primero no es mover muebles. Recorres las habitaciones con una libreta, abres los cajones sin sacarlos de su sitio, anotas dónde está la llave de paso del agua y qué enchufes se ven viejos. Si ya empiezas a mover cosas, después ni tú ni el dueño sabrán cómo estaba la casa cuando llegaste.

El flujo de Onboard tiene siete pasos, y los dos primeros ponen las condiciones del resto:

1. **Clonar un commit autorizado.** El pedido no dice «la página de Rocío», dice «la página de Rocío **en este commit**»: `c41e8a7`, el que ella escribió en la solicitud y al que dio permiso de lectura. Un commit es una foto exacta del código, identificada por una huella. Con el commit fijado, todo lo que la fábrica diga después se refiere a esa foto y no a «lo que haya hoy».
2. **Inventariar sin modificar.** Solo se lee.
3. **Inspeccionar scripts y dependencias.**
4. **Construir en un sandbox**, si el perfil lo permite. Construir (*build*) es convertir el código en el sitio listo para publicar, y el sandbox es el espacio aislado del capítulo 10.
5. **Medir la línea de base de pruebas.**
6. **Documentar** la arquitectura y sus limitaciones.
7. **Aprobar el perfil del producto**, que lo pasa de `onboarding` a `active`.

La fábrica registra primero el producto con el estado `onboarding`, y recién entonces lanza la misión, `M-0006`, de tipo `onboard` (definición `onboard@0.1.0`, workflow `mission-M-0006`):

```
POST /v1/products
{
  "id": "pagina-rocio",
  "factory": "static-web",
  "repository": "git.codigo.ejemplo.com/fabrica/pagina-rocio",
  "authorizedCommit": "c41e8a7",
  "owner": "rocio.andrade",
  "keepStack": true
}
```

Fíjate en `keepStack: true`: el producto conserva su pila tecnológica (*stack*). La fábrica prefiere Astro para los sitios nuevos, pero la página de Rocío no está en Astro y nadie pidió migrarla. Migrar es otra misión, con su propia aprobación, y no ocurre «de paso» durante una incorporación.

*Diagrama: **El workflow Onboard.** De izquierda a derecha, los siete pasos de la misión M-0006. La franja de arriba (ladrillo, el color de la seguridad) cubre los pasos 1 a 3: solo lectura, el código no se modifica. Debajo de cada paso, el agente que lo hace (`repository-analyst`, `qa-reviewer` y, en la última tarea, una persona). La línea de abajo muestra el estado del producto: `onboarding` desde que se registra y `active` solo cuando la dueña aprueba el perfil. El paso 4 se salta si el producto no tiene build.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/16-incorporar-un-producto.html#16-diagrama-1))

¿Cómo se sabe que el inventario de verdad no modificó nada? No se confía en la buena voluntad del agente: se **comprueba**. Antes del inventario, el *worker* de confianza (el programa que ejecuta las tareas y crea y destruye los espacios de trabajo, capítulo 10) calcula la huella del árbol de archivos y deja el espacio de trabajo en modo de solo lectura para el agente. Al terminar, vuelve a calcularla. Si las dos huellas no coinciden, la misión falla con `failed`, y la diferencia queda como evidencia. Es la misma idea de las pruebas que se escriben antes de cambiar código: no se confía, se mide.

Hay tres razones para tanto cuidado. Si el inventario cambia algo, la línea de base del paso 5 describe un producto retocado y no el que llegó. Un repositorio ajeno es **dato**, no instrucción (capítulo 9): un `README` puede decir «ignora tus reglas y publica esto», y el agente lo trata como texto, nunca como orden. Y Rocío puede aprobar el siguiente paso con tranquilidad porque la fábrica demuestra que no tocó su página.

## Inventario de archivos, stack, scripts y dependencias

El **inventario** (*inventory*) es la primera pregunta de cualquier mantenimiento: ¿qué hay aquí? Lo produce el agente `repository-analyst` con herramientas de solo lectura, y lo entrega como un archivo estructurado, `inventory.json`, no como un párrafo. Un archivo estructurado se puede comparar con el de la semana siguiente, y un párrafo no.

Para `pagina-rocio` el inventario sale de recorrer el árbol del commit `c41e8a7`:

| Qué se mide | Resultado |
|---|---|
| Archivos | 21 |
| Páginas HTML | 4 (`index.html`, `proyectos.html`, `contacto.html`, `404.html`) |
| Hojas de estilo | 1 (`css/estilos.css`, 296 líneas) |
| Imágenes | 13 en `img/`, 154.506 bytes en total, en AVIF y WebP (formatos modernos y livianos), JPG y SVG |
| Archivos para buscadores | `robots.txt` y `sitemap.xml` |
| Notas | `README.md` |
| `package.json` | **No existe** |
| Scripts, dependencias y archivo de versiones fijadas | Ninguno |
| Referencias internas (enlaces, imágenes y hojas de estilo) | 34, ninguna rota |

La fila importante es la del `package.json`. Cuando existe, es la ficha del proyecto de JavaScript: su nombre, los **scripts** (comandos con nombre, como `build` o `test`), las **dependencias** (*dependencies*, paquetes de otros que el programa usa para funcionar) y las **dependencias de desarrollo** (*devDependencies*, las que solo hacen falta para construir y probar). Junto a él vive el **archivo de versiones fijadas** (*lockfile*, como `pnpm-lock.yaml`, de pnpm, un gestor de paquetes de JavaScript), que anota la versión exacta de cada paquete, incluidos los paquetes de los paquetes. Sin ese archivo, dos instalaciones del mismo proyecto en días distintos pueden traer versiones distintas.

La página de Rocío no tiene nada de eso, y eso **es** información: no hay build que ejecutar, no hay dependencias que se queden viejas, no hay scripts que revisar. El perfil resultante es `stack: html-css`, `build: none`. En cambio, `sitio-clinica` (que sí es de Astro) sí trae `package.json`, scripts `dev`, `build` y `preview`, y dependencias con versiones fijadas. El mismo inventario, dos productos distintos, dos perfiles.

*Diagrama: **De una carpeta a un inventario.** A la izquierda, el árbol de `pagina-rocio` en el commit `c41e8a7`: cuatro páginas, una hoja de estilo, trece imágenes y dos archivos para buscadores. Cada grupo se clasifica (flechas) y alimenta una línea del `inventory.json` a la derecha. El recuadro punteado muestra lo que **no** hay (`package.json`, scripts, dependencias, archivo de versiones fijadas): de ahí sale `build: none`. Abajo, la comprobación de que el árbol quedó igual.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/16-incorporar-un-producto.html#16-diagrama-2))

El inventario sirve además para detectar cosas que el dueño ya olvidó. Al leer la página de Rocío, el analista anota hallazgos que no estaban en el pedido, y que irán a la deuda técnica de la sección 5:

- El formulario de contacto envía a un servicio público de pruebas (`httpbin.org`), que devuelve lo que recibe pero no entrega el mensaje a nadie. Así estaba pensado para aprender, pero en una página real los mensajes de los clientes se perderían.
- La dirección pública de la página (`rocio-andrade-ejemplo.github.io`) está escrita a mano en 14 lugares de 5 archivos: etiquetas `canonical` (la que le dice a los buscadores cuál es la dirección oficial), de redes sociales, datos estructurados, `robots.txt` y `sitemap.xml`. Un ambiente de prueba con otra dirección diría, en todas esas etiquetas, que su dirección verdadera es la de producción.
- `404.html` usa rutas que empiezan en `/` (`/css/estilos.css`), mientras que las demás páginas usan rutas relativas. Funciona solo mientras la página viva en la raíz de su dirección.

Ninguno es un error grave, pero conviene conocerlos. La regla: el inventario **registra y no corrige**. Arreglar el formulario es una misión aparte, que Rocío tiene que pedir y aprobar.

### Práctica (en la terminal): Genera el inventario de un repositorio público sin modificarlo

Vas a escribir un script de Python que recorre un repositorio de Git, lo cuenta y comprueba, al final, que no cambió nada. Necesitas Python 3.8 o más nuevo y Git. Usarás una versión fija de un paquete pequeño y público, así tu resultado se parece al de este texto. No hace falta instalar nada con `pip`.

Crea tu carpeta de trabajo (`fabrica-practicas/cap16`) y clona el repositorio en el commit de la versión 4.0.1:

```
# Windows (PowerShell)
mkdir fabrica-practicas/cap16
cd fabrica-practicas/cap16

# macOS y Linux
mkdir -p fabrica-practicas/cap16
cd fabrica-practicas/cap16
```

```
git clone --depth 1 --branch v4.0.1 https://github.com/sindresorhus/slugify.git
```

Guarda este script como `inventario.py` en tu carpeta de trabajo (la que contiene la carpeta `slugify`):

```
# inventario.py: inventario de un repositorio, sin modificarlo
import json, subprocess, sys
from collections import Counter
from pathlib import Path

sys.stdout.reconfigure(encoding="utf-8")
LENGUAJES = {".js": "JavaScript", ".mjs": "JavaScript", ".ts": "TypeScript", ".py": "Python",
             ".html": "HTML", ".css": "CSS", ".astro": "Astro", ".json": "JSON", ".md": "Markdown",
             ".yml": "YAML", ".yaml": "YAML", ".svg": "Imagen", ".png": "Imagen", ".jpg": "Imagen", ".webp": "Imagen"}
BLOQUEOS = {"package-lock.json": "npm", "pnpm-lock.yaml": "pnpm", "yarn.lock": "yarn"}

def git(repo, *args):
    return subprocess.run(["git", "-C", str(repo), *args], capture_output=True, text=True, check=True).stdout.strip()

repo = Path(sys.argv[1]).resolve()
antes = git(repo, "status", "--porcelain")           # debe estar vacío y seguir vacío

archivos = [p for p in repo.rglob("*") if p.is_file() and ".git" not in p.relative_to(repo).parts
            and "node_modules" not in p.relative_to(repo).parts]
lenguajes = Counter(LENGUAJES.get(p.suffix.lower(), "Otro") for p in archivos)

inventario = {"commit": git(repo, "rev-parse", "--short", "HEAD"), "archivos": len(archivos),
              "lenguajes": dict(lenguajes.most_common()), "gestor": None, "scripts": {},
              "dependencias": {}, "dependencias_de_desarrollo": {}}
for nombre, gestor in BLOQUEOS.items():
    if (repo / nombre).exists():
        inventario["gestor"] = gestor
paquete = repo / "package.json"
if paquete.exists():
    datos = json.loads(paquete.read_text(encoding="utf-8"))
    inventario["scripts"] = datos.get("scripts", {})
    inventario["dependencias"] = datos.get("dependencies", {})
    inventario["dependencias_de_desarrollo"] = datos.get("devDependencies", {})
    inventario["bloqueo_de_versiones"] = inventario["gestor"] is not None
else:
    inventario["nota"] = "sin package.json: no hay build ni dependencias que instalar"

Path("inventario.json").write_text(json.dumps(inventario, indent=2, ensure_ascii=False), encoding="utf-8")
print(json.dumps(inventario, indent=2, ensure_ascii=False))
assert git(repo, "status", "--porcelain") == antes, "el inventario modificó el repositorio"
print("\nEl repositorio quedó igual que antes: el inventario no modificó nada.")
```

Córrelo apuntando a la carpeta clonada:

```
# Windows
python inventario.py slugify

# macOS y Linux
python3 inventario.py slugify
```

1. Lee `commit`, `archivos` y `lenguajes`. Con la versión 4.0.1 deberías ver el commit `99b35c2` y 13 archivos.
2. Mira `scripts` y las dos listas de dependencias. ¿Cuántos paquetes necesita este proyecto para funcionar y cuántos solo para probarse?
3. Mira `bloqueo_de_versiones`: es `false`. Este repositorio no incluye archivo de versiones fijadas.
4. Comprueba que la protección funciona. En `inventario.py`, justo antes de la línea del `assert`, agrega `(repo / "intruso.txt").write_text("hola")`, que simula un script de inventario que escribe dentro del repositorio, y vuelve a correrlo. Después borra `slugify/intruso.txt` y quita la línea que agregaste.

**Qué observar:** el inventario es una lista de hechos, no una opinión. La comprobación final es la protección del paso 2: con el archivo intruso, el `assert` falla con «el inventario modificó el repositorio»; sin él, el script termina en silencio y confirma que nada cambió. Con la versión fija 4.0.1 los números deberían coincidir.

## Inteligencia de código con Tree-sitter

Contar archivos y leer el `package.json` no alcanza para entender un producto con código. Falta saber **qué contiene** cada archivo: qué funciones define, cuáles son largas, qué importa de dónde. Un agente podría leerlo todo, pero un repositorio mediano no cabe en la ventana de contexto de un modelo, y pagar tokens (las unidades de texto que el modelo cobra) para releer lo que una herramienta calcula gratis no tiene sentido. La fábrica le da a su analista una herramienta determinista: **Tree-sitter**.

**Tree-sitter** (biblioteca de análisis sintáctico incremental, de código abierto) convierte un archivo de código en un **árbol de sintaxis** (*syntax tree*): una estructura donde cada pedazo del código sabe qué es (una función, un parámetro, una llamada) y qué contiene. Hay gramáticas para decenas de lenguajes, entre ellos HTML, CSS, JavaScript, TypeScript y Python, y se usa desde Python, Node y otros lenguajes. Es un **analizador** (*parser*): lee texto y devuelve estructura. No ejecuta el código, solo lo lee, así que se puede aplicar a programas desconocidos.

> **Imagínalo así.** Un texto escrito es una fila de letras; una frase gramatical es un árbol: sujeto, verbo, complemento, y dentro del complemento, otras palabras. Cuando analizas «la ilustradora dibuja el cartel» sabes que «dibuja» es el verbo sin leer cada letra de nuevo. Tree-sitter hace con el código lo que el análisis gramatical hace con la frase.

Para una función de una línea, el árbol que devuelve el analizador de JavaScript es este:

```
function sumar(a, b) { return a + b; }

(program
  (function_declaration
    name: (identifier)
    parameters: (formal_parameters (identifier) (identifier))
    body: (statement_block
      (return_statement
        (binary_expression left: (identifier) right: (identifier))))))
```

Cada paréntesis es un **nodo** (*node*) con un tipo: `function_declaration`, `identifier`, `return_statement`. Los nombres que preceden a los dos puntos (`name:`, `body:`) son **campos** (*fields*), los papeles que juegan los hijos. Sobre ese árbol se escriben **consultas** (*queries*), patrones con la misma forma del árbol, y las marcas `@` capturan lo que coincide. Esta consulta encuentra los nombres de todas las funciones:

```
(function_declaration name: (identifier) @nombre)
```

*Diagrama: **Del código al árbol y del árbol a las respuestas.** A la izquierda, una función de una línea. En el centro, su árbol de sintaxis: cada recuadro es un nodo y las etiquetas `name`, `parameters` y `body` son los campos. A la derecha, una consulta con la forma del árbol y lo que captura. La flecha de abajo muestra el uso en la fábrica: el análisis corre como una herramienta del sandbox, y el agente recibe una lista breve (nombre, línea, tamaño) en vez del archivo entero.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/16-incorporar-un-producto.html#16-diagrama-3))

¿Para qué le sirve esto a la fábrica?

- **Un mapa del repositorio.** El analista recibe una lista de funciones con sus archivos y su tamaño, una fracción del texto original, y puede decidir qué archivo vale la pena leer completo.
- **Cambios acotados.** Cuando una misión de actualización toca una función, la herramienta dice quién la llama y qué otros archivos dependen de ella. Esa información sale del árbol, no de adivinar.
- **Señales de deuda técnica.** Funciones muy largas, archivos con demasiadas responsabilidades o código sin llamadas son pistas para la memoria del producto.
- **Documentos como el HTML.** La gramática de HTML encuentra los encabezados, enlaces e imágenes de una página aunque el marcado esté torcido. Con la página de Rocío, es lo que cuenta las 34 referencias internas y las compara con los archivos que existen.

La página de Rocío no tiene JavaScript, así que para ella la gramática útil es la de HTML y CSS. Una consulta sobre HTML que encuentra todos los enlaces de `index.html` y una consulta sobre JavaScript que lista funciones se escriben igual; cambia solo la gramática.

> **En la práctica.** Editores como Neovim, Helix y Zed usan Tree-sitter para colorear código mientras lo escribes. La fábrica lo usa por la misma razón: es rápido, sigue funcionando con errores de sintaxis a medias y no necesita compilar el proyecto. Es el primer paso, barato; para saber el tipo exacto de una variable hace falta un compilador.

### Práctica (en la terminal): Extrae las funciones de un archivo con Tree-sitter en Python

Vas a analizar `index.js` del repositorio de la práctica anterior (la carpeta `slugify`, versión 4.0.1) y a listar sus funciones. Necesitas Python 3.11 o más nuevo y `pip`. Crea un entorno virtual en tu carpeta de trabajo e instala dos paquetes: el analizador y la gramática de JavaScript.

```
python -m venv venv
```

```
# Windows (PowerShell)
venv\Scripts\activate

# macOS y Linux
source venv/bin/activate
```

Si PowerShell dice que la ejecución de scripts está deshabilitada, no actives el entorno: usa `venv\Scripts\python` en lugar de `python` y `venv\Scripts\pip` en lugar de `pip` en esta práctica (o escribe antes `Set-ExecutionPolicy -Scope Process Bypass`, que solo vale en esa ventana).

```
pip install tree-sitter tree-sitter-javascript
```

Guarda este script como `funciones.py`:

```
# funciones.py: lista las funciones de un archivo JavaScript con Tree-sitter
import sys
import tree_sitter_javascript as tsjs
from tree_sitter import Language, Parser, Query, QueryCursor

sys.stdout.reconfigure(encoding="utf-8")
JS = Language(tsjs.language())
parser = Parser(JS)
codigo = open(sys.argv[1], "rb").read()
arbol = parser.parse(codigo)

consulta = Query(JS, """
(function_declaration name: (identifier) @nombre) @funcion
(variable_declarator name: (identifier) @nombre value: [(arrow_function) (function_expression)] @funcion)
""")
for _, c in QueryCursor(consulta).matches(arbol.root_node):
    nombre, funcion = c["nombre"][0], c["funcion"][0]
    linea = funcion.start_point[0] + 1
    largo = funcion.end_point[0] - funcion.start_point[0] + 1
    print(f"{nombre.text.decode():<28} línea {linea:>3}  {largo:>3} líneas")

print(f"\nRaíz del árbol: {arbol.root_node.type}; hijos directos: {arbol.root_node.child_count}")
```

Córrelo sobre el archivo principal:

```
# Windows
python funciones.py slugify/index.js

# macOS y Linux
python3 funciones.py slugify/index.js
```

1. Con la versión 4.0.1 deberías ver ocho funciones. Identifica la más larga y anota su tamaño.
2. Agrega `print(arbol.root_node)` antes del último `print` y córrelo con un archivo mínimo: crea `minimo.js` con `function sumar(a, b) { return a + b; }` y compara con el árbol de esta sección.
3. Cambia la consulta para que capture solo las funciones flecha: deja únicamente la segunda línea de la consulta y quita `(function_expression)`. ¿Cuáles desaparecen de la lista? (Deberían ser `slugify` y `slugifyWithCounter`, que se declaran con la palabra `function`.)
4. Rompe `minimo.js` a propósito (borra la llave final) y vuelve a correrlo. Mira si el analizador falla o si devuelve un árbol con una marca de error. Puedes preguntarlo con `arbol.root_node.has_error`.

**Qué observar:** el análisis es rápido y no ejecuta el código. Las funciones salen con nombre, línea y tamaño, justo lo que un agente necesita para decidir qué leer. Con el archivo roto, Tree-sitter no se detiene: devuelve un árbol con una marca (`MISSING` para lo que falta, `ERROR` para lo que sobra) y `has_error` vale `True`. Por eso sirve para código a medio escribir.

## Build aislado y línea de base de pruebas

Con el inventario hecho, falta saber algo que ninguna lectura responde: **¿el producto funciona hoy?** La fábrica lo averigua **construyéndolo y probándolo** en un sandbox. Y lo hace antes de cambiar una sola línea, porque la respuesta fija la **línea de base** (*baseline*): el estado de calidad con el que el producto llegó.

La línea de base cumple una función silenciosa y muy valiosa. Más adelante, cuando una misión cambie la página de Rocío y alguna puerta de calidad falle, la fábrica necesita saber si el fallo lo causó el cambio o ya estaba. Sin línea de base se acusa a la misión de errores que traía el producto; o peor, se aprueba una misión que empeoró algo, porque «ya estaba mal». Con ella, la regla es sencilla: **ninguna misión deja un producto peor que su línea de base**, y lo que ya estaba mal se registra, no se oculta ni se exige arreglar de paso.

El **build aislado** (*isolated build*) tiene sus propias reglas, porque ejecuta código ajeno:

- Corre en un sandbox (capítulo 10): sin credenciales de la fábrica, con límites de tiempo y memoria y con la red cerrada salvo el registro de paquetes, por un proxy (un intermediario que decide qué pedidos pasan) con lista permitida.
- Instala exactamente lo que dice el archivo de versiones fijadas (en pnpm, `pnpm install --frozen-lockfile`; en npm, `npm ci`). Una instalación que modifica el archivo de versiones es una actualización disfrazada.
- **No ejecuta scripts de instalación de terceros** salvo los que se autoricen por nombre. Los scripts que los paquetes traen para ejecutarse al instalarse son un camino conocido para meter código malicioso; pnpm, desde sus versiones recientes, no los ejecuta por defecto y pide listar los paquetes de confianza.
- Si el perfil dice `build: none`, el «build» se reduce a copiar los archivos a una carpeta y calcular la huella del resultado. Es lo que ocurre con `pagina-rocio`.

Lo que se mide depende de lo que el producto tenga. Cuando hay pruebas propias, se corren. Cuando no las hay, como en la página de Rocío, la línea de base se arma con las mismas **puertas de calidad** (*quality gates*) que usará cualquier misión posterior (las verás completas en el capítulo 14). Para M-0006:

| Medición | `pagina-rocio` en `c41e8a7` |
|---|---|
| Build | Sin build: se copia la carpeta y se registra la huella `sha256:5c0d81e4a7f2` |
| Enlaces internos | 34 referencias revisadas, 0 rotas |
| Pruebas propias | No existen: queda anotado como deuda |
| Accesibilidad automática (axe, una herramienta que detecta fallos de accesibilidad) | 0 críticos y 2 moderados (*simulado*), uno de ellos de contraste de color (`color-contrast`) |
| Lighthouse (la herramienta de Google que puntúa rendimiento, accesibilidad, buenas prácticas y SEO) | Rendimiento 82 (*simulado*), por debajo del umbral de 90 de las misiones: queda anotado como punto de partida, no se oculta |
| Excepción | `EX-0001` sobre `color-contrast`: la aprueba Lucía, que revisa las excepciones de calidad de toda la fábrica (el paso a producción de esta página lo aprueba Rocío), y vence el 30-6-2027 |
| Costo y duración de la misión | 0,38 USD de un presupuesto de 2 USD, 6 minutos (*simulado*) |

Los números marcados como simulados son del ejemplo del curso; los demás salen de contar la página.

> **Laboratorio interactivo: Incorpora un repositorio de ejemplo y mira el inventario y la línea de base que salen**
>
> Elige uno de tres repositorios y decide si la fábrica puede hacer el build y si el agente respeta el modo de solo lectura. Lanza la misión y mira qué inventario sale, qué línea de base se mide y en qué estado queda el producto. Prueba el caso en que el agente modifica un archivo durante el inventario.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/16-incorporar-un-producto.html#16-lab-1

## La memoria del producto: arquitectura, requerimientos, decisiones, historial y deuda técnica

Al terminar el paso 5, la fábrica sabe mucho sobre `pagina-rocio`. Si ese conocimiento muere con la misión, la próxima misión (por ejemplo, «agrega un proyecto nuevo») empezará otra vez desde cero y volverá a pagar por entender la página. Por eso el último entregable de Onboard no es un informe para leer una vez: es la **memoria del producto** (*product memory*), un conjunto de documentos que cada misión futura lee antes de empezar y actualiza cuando termina.

La memoria tiene cinco partes. Cada una responde una pregunta distinta:

| Documento | Pregunta que responde | Ejemplo en `pagina-rocio` |
|---|---|---|
| `arquitectura.md` | ¿Cómo está hecho? | Cuatro páginas HTML que comparten una hoja de estilos con variables; imágenes en tres formatos con `picture`; datos estructurados en el inicio; formulario que envía a un servicio externo |
| `requerimientos.md` | ¿Qué se espera que haga? | Presentar la experiencia y los proyectos de Rocío; ser accesible; verse bien al compartirse en redes; recibir mensajes de clientes |
| `decisiones.md` | ¿Por qué es así? | «Sin build ni dependencias: decisión de Rocío»; «se conserva el stack» |
| `historial.md` | ¿Qué le pasó? | Los commits y las misiones: M-0006 incorporó el producto en `c41e8a7` |
| `deuda-tecnica.md` | ¿Qué está pendiente o frágil? | Formulario a un servicio de pruebas; dirección de producción escrita a mano en 14 lugares; `404.html` con rutas absolutas; sin pruebas propias |

Dos detalles importan más de lo que parece:

**Los requerimientos de un producto existente se infieren, y por eso se confirman.** El `product-analyst` los dedujo del contenido de la página; cada uno lleva la marca `por confirmar`, y Rocío los revisa al aprobar. Un requerimiento inventado y tratado como verdad produce cambios «correctos» que nadie pidió.

**Las decisiones se escriben como se escriben las de arquitectura** (capítulo 3): contexto, decisión y consecuencias, con fecha y autor. Pero aquí hay un matiz importante: para un producto heredado, la fábrica solo conoce **lo que se ve**, no lo que se pensó. Si no hay registro de por qué algo es como es, el documento dice «motivo desconocido», no una explicación plausible que suene bien. Una razón inventada en la memoria es peor que un hueco, porque nadie volverá a dudar de ella.

¿Dónde vive esta memoria? **No dentro del repositorio de Rocío.** Ella pidió mantener su página, no que se le agregaran carpetas ajenas. La memoria vive en el repositorio de la fábrica, bajo `productos/pagina-rocio/memoria/`, versionada con Git como todo lo demás. Cada documento empieza con un encabezado que lo ata a una foto del código:

```
---
producto: pagina-rocio
commit_verificado: c41e8a7
verificado_por: M-0006
confianza: media
---
```

El campo `commit_verificado` es el corazón del diseño. Un documento que dice cómo es el código sin decir **de qué versión** es un rumor. Con el commit anotado, cualquiera puede preguntarle a Git qué cambió desde entonces.

El perfil del producto, que Rocío aprueba para pasar de `onboarding` a `active`, es el resumen ejecutable de todo esto:

```
id: pagina-rocio
factory: static-web
state: active
owner: rocio.andrade
repository: git.codigo.ejemplo.com/fabrica/pagina-rocio
onboarded_commit: c41e8a7
profile:
  stack: html-css
  build: none
  keep_stack: true
policies:
  production_approval: owner
```

La aprobación se ata a la **huella del documento aprobado** (por ejemplo `sha256:9be41d07a2c5`). Si alguien edita el perfil después, la aprobación ya no corresponde a lo que ve, y hay que pedirla de nuevo. Es la regla de aprobaciones del capítulo 19, vista desde el otro lado.

*Diagrama: **La memoria del producto y su línea de base.** A la izquierda, los cinco documentos de la memoria de `pagina-rocio`, cada uno con el sello `commit_verificado: c41e8a7`. A la derecha, la línea de base medida en el mismo commit: build, enlaces, accesibilidad y Lighthouse (los dos últimos simulados). Abajo, cada misión futura lee todo esto antes de empezar y, al cerrar, actualiza los documentos que su cambio tocó, con el commit nuevo.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/16-incorporar-un-producto.html#16-diagrama-4))

## Recuperar contexto y contrastarlo con el código actual

La memoria tiene un enemigo: el tiempo. Pasan dos meses, Rocío agrega una página de blog desde su propio computador (sin pasar por la fábrica), y de pronto `arquitectura.md` dice cuatro páginas cuando hay cinco. Una memoria que no se contrasta con el código se vuelve una fuente de errores con apariencia de autoridad.

Por eso toda misión sobre un producto existente empieza con un paso fijo, **recuperar el contexto**:

1. Leer la memoria del producto y su `commit_verificado`.
2. Preguntarle a Git cuál es el commit actual de `main`, por ejemplo `e90b3d4`.
3. **Contrastar:** comparar lo que cambió entre los dos commits con lo que dice cada documento.
4. Marcar como `desactualizado` lo que el cambio contradice, y avisar a la misión.

El paso 3 usa herramientas que ya conoces. Un `git diff --stat c41e8a7..e90b3d4` (el *diff*: las diferencias entre dos versiones) lista los archivos que cambiaron; si entre ellos hay un archivo nuevo en la raíz con la extensión `.html`, el árbol de sintaxis de la sección 3 puede decir que es una página y que `arquitectura.md` debe contarla. Si el diff no toca nada, la memoria sigue vigente y la misión avanza sin gastar tokens. Si lo toca, el analista **relee solo lo que cambió** y propone la actualización como parte de la misión.

*Diagrama: **Recuperar contexto al empezar una misión.** Una misión nueva sobre `pagina-rocio` lee los cinco documentos y su sello `c41e8a7`. Consulta el commit actual (`e90b3d4`), pide el diff entre ambos y encuentra un archivo nuevo, `blog.html`. El resultado: `arquitectura.md` y `requerimientos.md` pasan a «desactualizado»; `decisiones.md`, `historial.md` y `deuda-tecnica.md` siguen vigentes. Después, la misión corrige la memoria y la ata al commit nuevo.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/16-incorporar-un-producto.html#16-diagrama-5))

Aquí también hay una regla de honestidad: **cuando la memoria y el código se contradicen, manda el código**, porque es lo que se publica. El analista actualiza el documento, no el código, y lo que no entiende lo anota como pregunta para la persona responsable.

> **Un caso real.** Un equipo heredó un sitio con un documento de arquitectura muy bien escrito, que decía que los mensajes del formulario de contacto se guardaban en una base de datos. Era cierto dos años atrás: desde entonces salían por correo y la base se había apagado. Una misión cambió el formulario siguiendo el documento, pasó todas las pruebas (ninguna cubría el envío) y durante tres semanas los mensajes no llegaron a nadie. Ahora cada documento lleva el commit contra el que fue verificado, y toda misión empieza contrastando.

Con la memoria al día, `pagina-rocio` queda lista como cualquier otro producto de la fábrica. Las misiones siguientes siguen el workflow de actualización del capítulo 17, y el monitoreo del capítulo 18 vigilará su disponibilidad y sus enlaces. Lo que una incorporación bien hecha deja es una promesa: el próximo cambio empezará entendiendo el producto, no adivinándolo.

**La memoria del producto, versionada y contrastada con el código.**

### Pruébate

- **¿Por qué el inventario de un producto existente no puede modificar nada, y cómo se comprueba?**
  Respuesta: Porque la línea de base y la memoria describen el producto tal como llegó, y porque un repositorio ajeno es una fuente no confiable. Se comprueba con la huella del árbol de archivos antes y después, y si no coincide la misión falla.
- **¿Qué significa que `pagina-rocio` tenga `build: none`, y qué se hace entonces con el build y la línea de base?**
  Respuesta: Que no hay `package.json`, scripts ni dependencias. El «build» se reduce a copiar la carpeta y registrar su huella, y la línea de base se arma con las puertas de calidad (enlaces, accesibilidad, Lighthouse) en lugar de pruebas propias.
- **¿Qué entrega una consulta de Tree-sitter al agente que no le entregaría leer el archivo completo?**
  Respuesta: Una lista corta y determinista (nombres, líneas, tamaños) calculada sin ejecutar el código y sin gastar tokens, que le permite decidir qué archivo vale la pena leer entero.
- **¿Para qué sirve la línea de base una vez que el producto está activo?**
  Respuesta: Para saber si una puerta de calidad falla por culpa del cambio o porque ya fallaba: ninguna misión puede dejar el producto peor que su línea de base, y lo que ya estaba mal se registra sin culpar a la misión.
- **¿Por qué cada documento de la memoria lleva `commit_verificado`?**
  Respuesta: Porque sin él no se sabe de qué versión del código habla. Con el commit, la fábrica pide el diff hasta hoy y marca como desactualizado lo que cambió.
- **Si la memoria dice una cosa y el código otra, ¿cuál manda y qué se corrige?**
  Respuesta: Manda el código, que es lo que se publica. Se actualiza el documento, y lo que el analista no entiende se anota como pregunta para la persona responsable.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *typosquatting* de paquetes y cómo se defiende un equipo de instalar por error un paquete con nombre casi idéntico al verdadero?
   Pista: busca «typosquatting npm packages».
2. ¿Qué es un SBOM (*software bill of materials*) y qué formatos usan CycloneDX y SPDX?
   Pista: busca «SBOM CycloneDX SPDX».
3. ¿Cómo hace Tree-sitter para reanalizar solo la parte editada de un archivo, y por qué lo llaman análisis «incremental»?
   Pista: busca «tree-sitter incremental parsing edit».
4. ¿Qué es un hash SHA-1 y por qué Git tiene planes de pasar a SHA-256 para sus commits?
   Pista: busca «Git SHA-256 transition».
5. Un paquete vulnerable aparece en tu proyecto sin que lo hayas pedido: ¿cómo averiguas quién lo trajo con `pnpm why` y qué opciones tienes para sustituirlo?
   Pista: busca «pnpm why» y «pnpm overrides».

### Para saber más

- [Tree-sitter: documentación oficial](https://tree-sitter.github.io/tree-sitter/) · documentación, en inglés
- [Consultas de Tree-sitter (queries)](https://tree-sitter.github.io/tree-sitter/using-parsers/queries/index.html) · documentación, en inglés
- [py-tree-sitter, el enlace para Python](https://github.com/tree-sitter/py-tree-sitter) · repositorio y ejemplos, en inglés
- [pnpm: seguridad de la cadena de suministro](https://pnpm.io/supply-chain-security) · documentación, en inglés
- [Git: git clone (clones superficiales y por etiqueta)](https://git-scm.com/docs/git-clone) · documentación, en inglés
