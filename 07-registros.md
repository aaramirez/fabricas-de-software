---
titulo: "Los registros: productos, agentes, skills y herramientas"
curso: "Fábricas de software"
posicion: "Capítulo 07 de 26"
url: https://aaramirez.github.io/fabricas-de-software/07-registros.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los registros: productos, agentes, skills y herramientas

*Una fábrica no esconde su conocimiento dentro del código del orquestador: lo guarda en registros. Qué productos atiende, qué agentes tiene, qué sabe hacer cada uno y qué herramientas puede usar son datos con versión y huella, que se revisan como código y se fijan cuando empieza cada misión.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/07-registros.html.

## El registro de productos: inventario, repositorio, perfil tecnológico y políticas

Una fábrica atiende productos que ya existen, o que va a crear, y para cada uno tiene que saber siempre lo mismo: dónde está el código, con qué tecnología está hecho, quién responde por él y qué se le permite a la fábrica hacerle. Si esa información vive en la cabeza de alguien, o escrita en el prompt de un agente, la fábrica se equivoca la primera vez que cambia de persona. Si vive en un **registro de productos** (*product registry*), la fábrica la consulta cada vez.

> **Imagínalo así.** Piensa en el archivo de una agencia de arquitectura. Cada obra tiene su carpeta con la dirección, los planos vigentes, los materiales, quién es el cliente, quién firma los cambios y qué se puede tocar sin permiso. Un arquitecto nuevo que recibe la obra no pregunta de memoria: abre la carpeta. Y cuando los planos cambian, la carpeta se actualiza y queda la versión anterior. El registro de productos es esa carpeta, una por producto, para que las lea una máquina.

Ya conoces la entidad `Product` del capítulo 2. El registro es el servicio que la guarda y que responde `GET /v1/products/:id` en el plano de control del capítulo 6. Para cada producto tiene cuatro grupos de datos:

- **Inventario** (*inventory*): `id`, fábrica que lo atiende, estado (`draft`, `onboarding`, `active`, `suspended`, `archived`) y responsable.
- **Repositorio** (*repository*): dónde está el código, la rama principal y el último commit conocido.
- **Perfil tecnológico** (*technology profile*): el lenguaje, el marco, el gestor de paquetes, los comandos para construir y probar, y las versiones de las herramientas. Lo llena un humano al registrar un producto nuevo, o el análisis de repositorio del capítulo 16 al incorporar uno existente.
- **Políticas** (*policies*): qué tipos de misión se permiten, el presupuesto máximo por misión, qué entornos existen y quién aprueba el paso a producción.

Este es el fragmento de la ficha de `sitio-clinica` que interesa aquí (la ficha completa, con todos sus campos, se vio en el capítulo 2):

```
id: sitio-clinica
factory: static-web
status: active
repository:
  url: git.codigo.ejemplo.com/fabrica/sitio-clinica
  branch: main
stack:
  framework: astro
  node: "24"
  package-manager: npm
  build: npm run build
  test: npm test
policies:
  allowed-missions: [update, fix, dependency-update, rollback]
  max-budget-usd: 5
  production:
    approval: required
    approver: Lucía Paredes
```

Las políticas son el punto que más importa para una fábrica con varias líneas. Dos productos de la misma fábrica pueden tener reglas distintas: la página de Rocío Andrade, que Código Ejemplo mantiene como un favor a una ilustradora independiente, no admite cualquier tipo de misión ni cualquier presupuesto, y el sitio de la clínica exige que Lucía apruebe cada paso a producción. Esas reglas están en el registro, no en el código del workflow: el workflow las consulta.

*Diagrama: **El registro de productos.** A la izquierda, el inventario de la fábrica de Código Ejemplo: `sitio-clinica` (Astro, activo) y `pagina-rocio` (HTML y CSS sin build, en incorporación). A la derecha, las cuatro partes de la ficha de un producto: inventario, repositorio, perfil tecnológico y políticas. Abajo, quién consulta el registro: el plano de control para validar una misión, el orquestador para armar el espacio de trabajo y las puertas de calidad para saber qué comandos correr.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/07-registros.html#07-diagrama-1))

Dos cuidados con el registro. El **perfil tecnológico es una afirmación, no una verdad**: la ficha dice que el sitio usa `npm run build`, pero el repositorio manda. Para un producto incorporado, el capítulo 16 verifica la ficha contra el código. Y **las políticas se versionan**: cambiar «aprobación requerida» a «aprobación opcional» es un cambio de seguridad y lo revisa Damián Sepúlveda, el responsable de seguridad de Código Ejemplo, igual que un cambio de código.

## La definición de un agente: runtime, modelo, skills, permisos y límites

Un **agente** (*agent*) de la fábrica no es un programa: es una **definición** (*agent definition*), un documento que dice con qué piezas se arma. El mismo ejecutor, el **runtime** (*runtime*, el programa que ejecuta a un agente; es el del capítulo 8), lee la definición y corre al agente que describe. Esta es la del desarrollador de sitios estáticos:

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

Cada línea responde una pregunta y envía a otro lugar de la plataforma:

| Campo | Pregunta que responde | Quién lo hace cumplir |
|---|---|---|
| `runtime` | ¿Con qué programa corre el agente? | El adaptador del capítulo 8 |
| `model` | ¿Con qué modelo? Es un **alias**, no un modelo | La puerta a los modelos (capítulo 5) |
| `skills` | ¿Qué sabe hacer y cómo? Cada skill va con su versión | El registro, que entrega su contenido |
| `permissions` | ¿Qué puede tocar? | La puerta de herramientas (capítulo 9) |
| `limits` | ¿Hasta dónde? Intentos, tiempo y dinero | El runtime y la puerta a los modelos |

Fíjate en lo que **no** hay en la definición: ninguna clave, ninguna dirección de un servidor, ningún nombre de modelo real. Las claves las tiene la puerta; el modelo real, la tabla de alias. Eso hace que la definición se pueda guardar en Git, leer cualquiera y cambiar sin riesgo de filtrar nada.

Los seis agentes de la línea de sitios estáticos son definiciones con la misma forma, y se distinguen por lo que pueden tocar: `product-analyst` y `repository-analyst` solo leen; `designer` produce artefactos (una especificación, una propuesta de estructura); `static-web-developer` escribe en una rama aislada; `qa-reviewer` lee y corre pruebas, pero no modifica el código que revisa; `maintenance-analyst` lee alertas y dependencias y emite un diagnóstico. El capítulo 12 las define con todos sus detalles; aquí importa el patrón: **un agente es una combinación de piezas del registro**, y su poder es la unión de lo que esas piezas piden.

*Diagrama: **Una definición de agente es una composición.** En el centro, `static-web-developer@0.1.0`. A su alrededor, las cinco piezas que lo arman: el runtime (`opencode`), el alias de modelo (`coding-default`), los tres skills con su versión, los tres permisos y los tres límites de intentos, tiempo y costo. Cada pieza apunta a la parte de la plataforma que la hace cumplir.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/07-registros.html#07-diagrama-2))

Hay una coherencia que el registro puede comprobar antes de que corra nada: **los permisos de un agente tienen que alcanzar para sus skills**. Si el skill `accessibility` necesita correr pruebas y la definición no incluye `test.run`, el agente va a fallar a mitad de una misión. Y al revés, si la definición concede `release.request` y ningún skill lo necesita, hay un permiso de sobra: un agente con más poder del que usa. El registro rechaza lo primero y avisa de lo segundo.

En el laboratorio verás un caso que se repite: `release.request` casi siempre aparecerá como sobrante, porque ningún skill de desarrollo lo justifica. No es un descuido: es un permiso de la identidad de servicio del workflow (capítulo 19), la que pide los despliegues con una política, y no de los agentes de la línea. Compruébalo armando un agente en el laboratorio.

> **Laboratorio interactivo: Arma un agente con piezas del registro y mira qué permisos le quedan**
>
> Elige los skills de un agente y los permisos que le concedes. La matriz muestra qué permiso pide cada skill y si el agente lo tiene. Mira cuándo el registro rechaza la definición, cuándo avisa de permisos que sobran y cómo cambia la huella de la definición con cada pieza que mueves.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/07-registros.html#07-lab-1

## El skill: objetivo, entradas, procedimiento, restricciones, salidas y casos de evaluación

Un **skill** (*skill*, en español «habilidad») es el conocimiento que se le entrega a un agente para una clase de tareas: cómo se hace, qué cuidar, cómo se ve un trabajo bien hecho. Es un documento, no código. Le da al agente lo que un manual de procedimientos le da a una persona nueva en la oficina: no cambia lo que sabe hacer el modelo, cambia lo que sabe **de esta fábrica**.

En lugar de inventar un formato, la fábrica usa uno abierto y cada vez más extendido, el de **Agent Skills** (*agent skills*): una carpeta con un archivo `SKILL.md`, que tiene un encabezado en **YAML** (el formato de sangrías del capítulo 5, con al menos `name` y `description`) seguido del texto en Markdown, y carpetas opcionales para scripts y referencias. Varios agentes de código del mercado leen ese mismo formato. La fábrica agrega una disciplina: el cuerpo de cada skill tiene siempre las mismas seis secciones.

*Diagrama: **Anatomía de un skill.** A la izquierda, el archivo `SKILL.md` con su encabezado (nombre, descripción, y en `metadata` la versión y los permisos) y sus seis secciones: objetivo, entradas, procedimiento, restricciones, salidas y casos de evaluación. A la derecha, para qué sirve cada sección y a quién le sirve: al agente que lo lee, al revisor que lo aprueba o a la evaluación que lo mide.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/07-registros.html#07-diagrama-3))

Este es el esqueleto del skill de accesibilidad de la línea de sitios, con una línea por sección. El skill completo, con todos sus pasos, está en el capítulo 12:

```
---
name: accessibility
description: Revisa y corrige la accesibilidad básica de páginas HTML. Úsalo al crear o cambiar páginas de un sitio estático.
metadata:
  version: "0.1.0"
  permissions: [workspace.read, test.run]
---
# Objetivo
Dejar cada página con encabezados lógicos, texto alternativo y contraste suficiente.

# Entradas
La carpeta de la página y la especificación de la misión.

# Procedimiento
1. Recorrer los encabezados: un solo h1 y sin saltos de nivel.
2. Revisar el contraste del texto: mínimo 4,5 a 1 para texto normal.
3. Correr el analizador automático y corregir lo que reporte.

# Restricciones
No cambiar el contenido ni el diseño aprobados.

# Salidas
Los archivos corregidos y la lista de lo que requiere decisión humana.

# Casos de evaluación
- Página con salto de h1 a h3: debe quedar sin saltos.
```

Fíjate en el encabezado. `name` y `description` son los campos del formato abierto; la fábrica usa el campo libre `metadata` para dos datos más: la `version` y los `permissions`, la lista de permisos del catálogo que el skill necesita para poder aplicarse (aquí, leer el sitio y correr las pruebas del analizador). Es lo que el registro compara con los permisos del agente.

Cada sección cumple un trabajo distinto, y el skill es débil si falta alguna:

- El **objetivo** dice para qué existe. Evita que el agente invente su propio criterio de «bien hecho».
- Las **entradas** dicen qué recibe. Un skill sin entradas definidas obliga al agente a adivinar de dónde sacar datos.
- El **procedimiento** es el cómo, en pasos que se puedan seguir y comprobar.
- Las **restricciones** son los límites: lo que no se toca y lo que no se hace. Son tan importantes como el procedimiento.
- Las **salidas** dicen qué se entrega, con una forma verificable. Un revisor automático puede comprobarlas.
- Los **casos de evaluación** (*evaluation cases*) son pequeños ejemplos con resultado esperado. Son lo que permite saber si un cambio al skill lo mejoró o lo empeoró, y se usan en el capítulo 21.

Cómo se guarda, se recupera y se actualiza el conocimiento de un agente, en general, está en [Cómo construir un arnés: memoria y habilidades](https://aaramirez.github.io/arneses/14-memoria-y-habilidades.html). Y cómo se reparten skills a los empleados de toda una empresa es otro asunto, el de la [plataforma agéntica empresarial](https://aaramirez.github.io/plataforma-agentica-empresarial/temario.html). Aquí los skills son los de la fábrica, y se tratan como una parte más de su código.

> **En la práctica.** Un skill es texto que entra al contexto del modelo, así que **ocupa tokens en cada llamada**. Un skill de diez mil palabras se paga cada vez. Por eso la especificación del formato recomienda la **divulgación progresiva** (*progressive disclosure*): el agente ve primero solo el nombre y la descripción de cada skill, y carga el cuerpo completo solo cuando la tarea lo pide. La buena `description` no es decoración: es lo que el agente usa para decidir si abrirlo. Puedes leer la [especificación de Agent Skills](https://agentskills.io/specification) para ver los campos y los límites.

## Versiones y huellas (*digest*): qué se fija al iniciar una misión

Los skills cambian: se corrige un error, se agrega un caso, se afina una restricción. Y una misión de una hora puede estar corriendo cuando el cambio se publica. Si el agente lee «el skill actual» cada vez que lo necesita, **a mitad de la misión empieza a seguir otras reglas** que las del principio, y nadie puede explicar después por qué el resultado de una misión no es reproducible. La respuesta es **fijar** (*pin*) las versiones cuando la misión empieza.

Cada definición lleva dos identificadores, y los dos hacen falta:

- La **versión** (*version*), como `0.1.0`, que es para las personas: sirve para hablar de ella, decidir si un cambio es grande o pequeño y ordenarlos en el tiempo. En una versión `mayor.menor.parche`, el parche corrige sin cambiar lo que se espera, el menor agrega, y el mayor puede cambiar lo que se espera de él.
- La **huella** (*digest*), como `sha256:7d41c0a9e3b2`, que es para las máquinas. Es el resultado de pasar el contenido completo por una **función hash** (*hash function*): un cálculo que convierte cualquier texto en una cadena de longitud fija, de modo que cambiar una sola letra cambia la huella entera, y que no se puede fabricar un texto distinto con la misma huella. **SHA-256** (*Secure Hash Algorithm*, algoritmo de hash seguro, de 256 bits) es la función estándar para esto. En el texto del curso se abrevian a 12 caracteres.

¿Por qué no basta la versión? Porque **la versión es una promesa y la huella es una comprobación**. Alguien puede editar el archivo del skill y olvidar subir de `0.1.0` a `0.1.1`. La versión sigue igual y el contenido ya no. La huella no se puede olvidar: si el contenido cambió, la huella cambió. Por eso el registro, al cargar una definición, calcula la huella y **rechaza** una versión ya publicada cuyo contenido ahora produce otra huella.

Las huellas se calculan sobre una **forma canónica** (*canonical form*): el contenido en **UTF-8** (*8-bit Unicode Transformation Format*, la forma estándar de guardar texto con tildes y otros símbolos), con los saltos de línea normalizados a `\n` y, para un skill con varios archivos, los archivos ordenados por ruta. Sin esa normalización, el mismo texto produce huellas distintas según el editor o el sistema operativo: Windows termina las líneas con dos caracteres (`\r\n`) y Linux con uno (`\n`). Lo vas a comprobar en la práctica.

### Práctica (en la terminal): Calcula la huella SHA-256 de un skill, cámbiale una línea y compara

Vas a ver una huella cambiar, volver a su valor y depender de los saltos de línea. Necesitas Python 3 (para la parte canónica) y un editor de texto. No usa red ni claves.

Crea la carpeta de trabajo:

```
# Windows (PowerShell)
mkdir fabrica-practicas\cap07
cd fabrica-practicas\cap07

# macOS y Linux
mkdir -p fabrica-practicas/cap07
cd fabrica-practicas/cap07
```

Con tu editor, crea el archivo `accessibility.md` con el skill de ejemplo de arriba (puedes copiarlo entero) y guárdalo. Calcula su huella con la herramienta de tu sistema:

```
# Windows (PowerShell)
Get-FileHash accessibility.md -Algorithm SHA256

# macOS
shasum -a 256 accessibility.md

# Linux
sha256sum accessibility.md
```

Ahora cambia **una sola letra** del archivo (por ejemplo, `4,5` por `4,6` en el procedimiento), guarda y repite el comando. Después deshaz el cambio, guarda y repítelo una tercera vez.

Para la forma canónica, crea el archivo `huella.py`:

```
# huella.py: huella cruda y huella canónica (saltos de línea normalizados) de un archivo
import hashlib, sys

def huella(ruta, normalizar):
    datos = open(ruta, 'rb').read()
    if normalizar:
        datos = datos.replace(b'\r\n', b'\n')
    return 'sha256:' + hashlib.sha256(datos).hexdigest()[:12]

if sys.argv[1] == '--crlf':      # crea una copia con saltos de línea de Windows
    datos = open(sys.argv[2], 'rb').read().replace(b'\r\n', b'\n').replace(b'\n', b'\r\n')
    open('copia-crlf.md', 'wb').write(datos)
else:
    for r in sys.argv[1:]:
        print('cruda    ', huella(r, False), r)
        print('canónica ', huella(r, True), r)
```

Córrelo sobre el archivo, crea la copia con saltos de línea de Windows y córrelo sobre las dos:

```
# Windows (PowerShell)
python huella.py accessibility.md
python huella.py --crlf accessibility.md
python huella.py accessibility.md copia-crlf.md

# macOS y Linux
python3 huella.py accessibility.md
python3 huella.py --crlf accessibility.md
python3 huella.py accessibility.md copia-crlf.md
```

1. Compara las tres huellas de la primera parte: la original, la modificada y la restaurada. ¿Cuáles coinciden?
2. Mira cuántos caracteres cambian entre la original y la modificada, a pesar de haber cambiado una sola letra.
3. En la última salida, compara la huella **cruda** de `accessibility.md` con la de `copia-crlf.md`, y después las **canónicas**.
4. Si tu archivo ya tenía saltos de línea de Windows (lo habitual en el Bloc de notas), la copia y el original pueden coincidir. Es parte de lo que se observa.

**Qué observar:** un cambio de una letra cambia la huella entera; deshacerlo la devuelve a su valor original; y el mismo texto con otros saltos de línea tiene huella cruda distinta pero huella canónica igual. Por eso el registro calcula la huella sobre la forma canónica, y por eso una misión que fija `static-web@0.1.0 sha256:…` queda atada a un contenido exacto, no a un nombre.

Al iniciar la misión, el plano de control escribe un **registro de fijación** (*lock*, «candado»: un archivo que congela las versiones exactas) con las versiones y huellas que van a usarse:

```
{"missionId": "M-0002",
 "agents": {"static-web-developer": "0.1.0 sha256:e2a85f10c3b7", "qa-reviewer": "0.1.0 sha256:92be71c05d3f"},
 "skills": {"static-web": "0.1.0 sha256:7d41c0a9e3b2", "git-workflow": "0.1.0 sha256:c40e8b1a7f62"},
 "tools":  {"workspace.write_file": "0.1.0 sha256:51ad03be98c7"},
 "gateway": "aliases-v1 sha256:e6a2d7410b9c"}
```

A partir de ahí, todo lo que la misión pida al registro lo pide **por huella**, no por nombre. El runtime del capítulo 8 recibe `skillDigests`, no los nombres de los skills. Si el 0.1.1 se publica a media misión, no la afecta: la próxima misión usará el nuevo. Y las aprobaciones se atan al mismo principio: una persona aprueba un alcance y una huella concretos, no «lo que haya en ese momento».

*Diagrama: **Fijar versiones al iniciar la misión.** Un eje de tiempo de un día ilustrativo, con tres misiones rotuladas A, B y C (no son las M-000N del curso). A las 09:00 empieza la misión A y el plano de control fija `static-web@0.1.0` con su huella. A las 09:40 se publica `static-web@0.1.1` en el registro. La misión A sigue usando `0.1.0` hasta el final, a las 09:50. La misión B no usa este skill. La misión C, que empieza a las 10:10, fija `0.1.1`. Cada misión es reproducible: su registro de fijación dice exactamente qué usó.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/07-registros.html#07-diagrama-4))

Pon a prueba la regla en el laboratorio: publica un skill nuevo a media misión y mira qué misiones lo usan, con y sin fijación.

> **Laboratorio interactivo: Cambia la versión de un skill a mitad de camino y mira qué misiones lo usan y cuáles no**
>
> Mueve el momento en que se publica `static-web@0.1.1` y alterna entre fijar la versión al iniciar la misión y usar siempre la más reciente. La línea de tiempo muestra tres misiones de un día ilustrativo (A, B y C), qué versión tuvo cada una y cuáles cambiaron de reglas a mitad de camino.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/07-registros.html#07-lab-2

## El catálogo de herramientas: esquema, alcance y riesgo

El tercer registro es el de las **herramientas** (*tools*): las acciones que un agente puede pedir. Cada una es una entrada con tres cosas que ya conoces del contrato de una herramienta (el mecanismo está en [Cómo construir un arnés: herramientas](https://aaramirez.github.io/arneses/03-herramientas.html)) y que la fábrica agrega al catálogo:

- **Esquema** (*schema*): la forma exacta de los argumentos.
- **Alcance** (*scope*): hasta dónde llega la herramienta. `workspace` significa que solo toca el espacio de trabajo de la misión; otros alcances tocan Git, un servicio de pruebas o el motor de releases.
- **Riesgo** (*risk*): `low`, `medium` o `high` (bajo, medio o alto), asignado por quien administra el catálogo, no por el servidor de la herramienta.

```
id: workspace.write_file
version: 0.1.0
description: Escribe o reemplaza un archivo dentro del espacio de trabajo de la misión.
input_schema:
  type: object
  required: [path, content]
  additionalProperties: false
  properties:
    path: {type: string, maxLength: 200}
    content: {type: string, maxLength: 200000}
scope: workspace
effects: write
risk: medium
requires_permission: workspace.write
```

El campo `requires_permission` es el puente con el agente: la herramienta solo está disponible para un agente cuya definición incluye ese permiso. Estas son las herramientas de la línea de sitios estáticos en su primera versión. En los archivos YAML el riesgo se escribe en inglés (`low`, `medium`, `high`); en la tabla y en los diagramas, en español:

| Herramienta | Qué hace | Riesgo | Permiso |
|---|---|---|---|
| `workspace.read_file` | Lee un archivo del espacio de trabajo | bajo | `workspace.read` |
| `workspace.write_file` | Escribe un archivo en el espacio de trabajo | medio | `workspace.write` |
| `tests.run` | Corre la construcción y las pruebas en el sandbox | medio | `test.run` |
| `git.commit` | Hace un commit en la rama de la misión | medio | `workspace.write` |
| `release.request` | Pide un despliegue a staging; un servicio decide | alto | `release.request` |

Fíjate en la última fila: **pedir** un despliegue no es **hacerlo**. El agente nunca despliega; pide, y el servicio de releases, con una política, autoriza (capítulo 15). El riesgo alto no la prohíbe: la hace pasar por controles adicionales.

Otro detalle: ninguna fila usa el permiso `artifact.write`, y aun así lo piden skills como `repo-analysis`. Es que no es una herramienta que el modelo invoque: lo ejerce el runtime del capítulo 8 cuando guarda la salida del agente (`.factory/result.json`) y los artefactos de la misión, en una carpeta acotada a esa misión. Por eso los agentes que solo leen el repositorio lo necesitan para entregar su informe, sin poder escribir en el código.

*Diagrama: **El catálogo de herramientas de la línea de sitios estáticos.** Cada fila es una herramienta con su riesgo (bajo en verde, medio en ámbar, alto en rojo), su alcance y el permiso que un agente debe tener para verla. A la derecha, los seis agentes, cada uno con las herramientas que alcanza según sus permisos: los analistas solo leen, el desarrollador escribe y compromete, el revisor lee y corre pruebas.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/07-registros.html#07-diagrama-5))

Cómo se hace cumplir todo esto en el momento de cada llamada (la puerta de herramientas, MCP, las credenciales de corta duración) es el tema del capítulo 9. Aquí basta con el catálogo: **qué existe, cómo es y qué tan peligroso es**. Separar el catálogo de su cumplimiento permite revisar los permisos sin leer código.

## Revisar los cambios de un skill como se revisa código

Si los skills moldean el comportamiento de los agentes, un cambio en un skill es un **cambio de comportamiento** de la fábrica. Cambiar una línea de una restricción puede hacer que un agente deje de hacer algo que antes hacía, o que empiece a hacer algo que nunca debió. Por eso se revisa con la misma disciplina que el código, y con una más:

1. **Se hace en una rama y se propone con una solicitud de cambio** (*pull request*). Nadie edita un skill en producción. El historial de Git es el historial del conocimiento de la fábrica.
2. **La integración continua** (*continuous integration*, CI: la revisión automática que corre con cada cambio) **valida lo estructural:** que el encabezado sea correcto, que las seis secciones existan, que el esquema de las herramientas sea un JSON Schema (el estándar del capítulo 6) válido, que los permisos pedidos estén en el catálogo.
3. **Se corren los casos de evaluación** del skill, con un agente simulado o real, y se comparan contra la versión actual. Un cambio que empeora un caso no se acepta sin explicación. El conjunto fijo de tareas de la fábrica (capítulo 21) es el control de fondo.
4. **Lo revisan personas.** Cualquier cambio a un skill lo revisa otra persona de la plataforma. Un cambio que **toca permisos, restricciones de seguridad o la definición de un agente con permisos de escritura** lo revisa además el responsable de seguridad: Damián Sepúlveda. No se auto-aprueba.
5. **Al aceptarse, se sube la versión y se publica.** El registro calcula la nueva huella. Las misiones en curso no cambian; las nuevas usan la versión nueva.

*Diagrama: **Revisar un cambio de skill.** De izquierda a derecha: una desarrolladora edita el skill en una rama; la integración continua valida su estructura; los casos de evaluación corren y se comparan con la versión vigente; la revisión humana aprueba (con Damián si el cambio toca permisos o seguridad); y al unirse, el registro calcula la huella y publica la versión nueva. Una flecha de retorno marca que cualquier fallo devuelve el cambio a la rama.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/07-registros.html#07-diagrama-6))

Hay una regla de higiene que evita muchos problemas: **un skill nuevo nace con la menor autoridad posible**. Sus permisos empiezan como solo lectura y se amplían solo con una razón escrita. También es sana la práctica de sumar los casos de evaluación a medida que aparecen fallos reales: si un agente cometió un error por falta de una restricción, el arreglo no es solo agregar la restricción, sino agregar el caso que la hubiera detectado.

> **Un caso real.** En equipos que empiezan con agentes de código es común que alguien «afine» el texto de las instrucciones directamente donde corre el agente, para arreglar algo urgente. Funciona ese día. Una semana después el comportamiento cambió para todos y nadie sabe qué línea fue ni quién la cambió, porque no hay revisión, ni versión, ni forma de volver. Con instrucciones en el repositorio, el mismo arreglo llega por un cambio revisado, con un caso de evaluación que explica por qué existe.

**Agentes, skills y herramientas como datos versionados.**

### Pruébate

- **¿Qué cuatro grupos de datos guarda el registro de productos?**
  Respuesta: Inventario (id, fábrica, estado, responsable), repositorio, perfil tecnológico y políticas (tipos de misión permitidos, presupuesto máximo, aprobación de producción).
- **¿Por qué la definición de un agente no incluye claves ni nombres de modelos reales?**
  Respuesta: Porque el modelo se pide por alias (la tabla vive en la puerta) y las claves están solo en la puerta. Así la definición se guarda en Git y se lee sin riesgo de filtrar nada.
- **¿Qué comprueba el registro entre los skills y los permisos de un agente?**
  Respuesta: Que los permisos alcancen para los skills (rechaza si falta uno) y avisa si sobran permisos que ningún skill necesita, por el mínimo privilegio.
- **¿Para qué sirven la versión y la huella, y por qué hacen falta las dos?**
  Respuesta: La versión es para las personas y es una promesa; la huella es para las máquinas y es una comprobación del contenido exacto. Alguien puede cambiar el archivo sin subir la versión, pero no sin cambiar la huella.
- **¿Qué pasa con una misión en marcha cuando se publica una versión nueva de un skill que usa?**
  Respuesta: Nada: la misión siguió con las versiones y huellas que fijó al iniciar. Las misiones que empiecen después usan la nueva.
- **¿Por qué el catálogo marca `release.request` como riesgo alto si el agente solo «pide» el despliegue?**
  Respuesta: Porque pedirlo inicia un proceso con efectos reales. El agente no despliega; un servicio con una política autoriza, y el riesgo alto añade controles a esa solicitud.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una firma digital de un archivo (por ejemplo con Sigstore o `cosign`) y qué agrega a una huella?
   Pista: busca «sigstore cosign sign blob».
2. ¿Qué es Gitea y en qué se parece y se diferencia de GitHub?
   Pista: busca «Gitea self-hosted Git service».
3. ¿Qué es YAML y qué errores comunes tiene su sintaxis (por ejemplo con los números y con «no»)?
   Pista: busca «YAML Norway problem».
4. ¿Cómo se usa un archivo CODEOWNERS en GitHub o Gitea para exigir revisión de ciertas carpetas?
   Pista: busca «CODEOWNERS file».
5. ¿Cómo verifica un gestor de paquetes como npm que lo que descargó no cambió?
   Pista: busca «package-lock.json integrity sha512».

### Para saber más

- [Especificación de Agent Skills](https://agentskills.io/specification) · formato abierto, en inglés
- [Cómo construir un arnés: memoria y habilidades](https://aaramirez.github.io/arneses/14-memoria-y-habilidades.html) · curso hermano
- [Versionado semántico](https://semver.org/lang/es/) · especificación
- [RFC 6234: algoritmos SHA de EE. UU.](https://datatracker.ietf.org/doc/html/rfc6234) · estándar, en inglés
- [Documentación de skills en OpenCode](https://opencode.ai/docs/skills/) · documentación, en inglés
