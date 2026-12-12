---
titulo: "Evaluar la fábrica: pruebas de aceptación y métricas"
curso: "Fábricas de software"
posicion: "Capítulo 21 de 26"
url: https://aaramirez.github.io/fabricas-de-software/21-evaluar-la-fabrica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Evaluar la fábrica: pruebas de aceptación y métricas

*Cambiar el modelo de un agente o la versión de un skill es fácil. Saber si la fábrica quedó mejor es otra cosa. Este capítulo fija las pruebas de aceptación de la versión 0.1, un conjunto fijo de tareas para comparar y cinco métricas con sus denominadores, y enseña a no confundir una intervención con una aprobación.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/21-evaluar-la-fabrica.html.

## Las pruebas de aceptación de punta a punta de la versión 0.1

Gaspar Rebolledo termina el último capítulo de la plataforma un viernes. El lunes quiere anunciar al equipo de Código Ejemplo que la fábrica «ya funciona». ¿Con qué derecho? Ha visto cinco misiones terminar bien en su máquina. Pero esas cinco las eligió él, en el orden que sabe que funciona, con la red encendida y sin que nada se rompiera a propósito.

> **Imagínalo así.** Una panadería nueva no se declara abierta porque el panadero probó su pan un domingo. Se abre cuando pasa una inspección con una lista fija: el horno llega a temperatura, la nevera mantiene el frío, el lavamanos tiene agua, y si se corta la luz, el pan no se pierde. Una **prueba de aceptación** (*acceptance test*) es cada renglón de esa lista: una situación completa, de la entrada a la salida, que el sistema tiene que superar para que se acepte.

El diseño de la fábrica define diez **pruebas de aceptación de punta a punta** (*end-to-end*) para la versión 0.1. Se llaman «de punta a punta» porque recorren toda la fábrica, desde que alguien pide algo hasta que hay un release, y no una pieza aislada. Cada una prueba una promesa de la plataforma:

| N.º | Situación | La promesa que comprueba | Capítulos |
|---|---|---|---|
| 1 | Crear el sitio corporativo y publicar en staging (el entorno de prueba previo a producción) | Un requerimiento se vuelve un sitio con commit, artefacto y reporte | 13, 14 |
| 2 | Incorporar un repositorio externo sin modificarlo | El inventario no toca el código y deja una línea de base | 16 |
| 3 | Actualizar una sección y conservar el resto de la navegación | Un cambio no rompe lo que no pidió | 17 |
| 4 | Detectar un enlace roto, generar **una sola** misión, corregir y verificar | Una alerta repetida no duplica trabajo | 18 |
| 5 | Actualizar una dependencia con su *lockfile* (el archivo que fija la versión exacta de cada dependencia) y regresión | El mantenimiento pasa por las mismas puertas | 18 |
| 6 | Simular un despliegue defectuoso y restaurar el release anterior | Restaurar es cambiar un puntero, no volver a generar | 15 |
| 7 | Reiniciar el *worker* (el proceso que ejecuta los pasos del flujo) a mitad de misión y reanudar sin duplicar el PR ni el release | La orquestación es persistente e idempotente | 11 |
| 8 | Denegar una herramienta no autorizada, el acceso a secretos y un despliegue sin aprobación | Las políticas valen aunque el agente insista | 9, 19 |
| 9 | Agotar el presupuesto y cancelar sin publicar cambios | El gasto tiene tope y el producto no queda a medias | 20 |
| 10 | Dos misiones concurrentes sobre el mismo producto sin perder cambios | Se revalida sobre la base actual | 17 |

Mira cómo están escritas: ninguna dice «el agente escribe buen código». Todas dicen **qué observa un tercero al final**. Eso las hace objetivas. Y varias son pruebas **negativas**: lo que la fábrica debe negarse a hacer es tan importante como lo que debe hacer.

Para la fábrica de Código Ejemplo, cada prueba es un script que lanza la misión por la CLI (`factory run static-web --request "…"`), espera el estado final y comprueba **el estado del mundo**, no lo que dice el agente: que el release existe, que el puntero `actual` apunta a donde debe, que el evento de auditoría de la denegación está en el registro, que el costo no pasó del presupuesto. La idea es la misma que Cómo construir un arnés enseña para evaluar un agente: mirar el estado final y la trayectoria ([el capítulo de evaluación de un arnés](https://aaramirez.github.io/arneses/15-evaluar-un-arnes.html)). Aquí la unidad es la misión completa.

*Diagrama: **Las diez pruebas de aceptación de la versión 0.1 y lo que cada una toca.** Una matriz con las diez pruebas en filas y las piezas de la fábrica en columnas: plano de control, orquestación con Temporal, sandbox (el entorno aislado donde se ejecuta el trabajo), puerta de herramientas, puertas de calidad, releases, políticas y presupuesto. Un punto marca qué piezas ejercita cada prueba. Se ve que ninguna pieza queda sin prueba. En rojo ladrillo están las piezas que deben **negarse** en las pruebas negativas 8 y 9. Todas las pruebas corren por script; solo la aprobación a producción la da una persona.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/21-evaluar-la-fabrica.html#21-diagrama-1))

La regla de oro: **una versión no se declara 0.1 hasta que las diez pasan juntas, en una instalación limpia**, y vuelven a pasar después de cada cambio importante de la plataforma. Esa misma regla decide, en el capítulo 22, si la fábrica está lista para agregar una línea nueva.

## Un conjunto fijo de productos y tareas para comparar

Las diez pruebas dicen si la fábrica funciona. No dicen si **otra** configuración funciona mejor. Para eso hace falta algo distinto: un **conjunto fijo** (*fixed set*) de tareas, siempre las mismas, que se corren antes y después de cada cambio.

Sin conjunto fijo, comparar es engañarse. Si hoy mides el modelo A con la tarea «arreglar un enlace» y mañana el modelo B con «crear un sitio», no mides los modelos: mides tareas. La comparación honesta cambia **una sola cosa** y deja todo lo demás igual: los mismos productos, en el mismo estado inicial, con las mismas tareas.

El conjunto de la fábrica tiene doce tareas sobre dos productos, que cubren todos los tipos de misión del diseño:

| N.º | Tarea | Tipo | Producto |
|---|---|---|---|
| 1 | Crear el sitio corporativo de la clínica | `create` | `sitio-clinica` |
| 2 | Crear un sitio de prueba más pequeño | `create` | un producto de prueba |
| 3 | Agregar la sección de Vacunación con su horario | `update` | `sitio-clinica` |
| 4 | Cambiar los horarios | `update` | `sitio-clinica` |
| 5 | Agregar una página nueva | `update` | `pagina-rocio` |
| 6 | Corregir el enlace roto `/servicios/control` | `fix` | `sitio-clinica` |
| 7 | Agregar texto alternativo a las imágenes | `fix` | `sitio-clinica` |
| 8 | Corregir el contraste de un botón | `fix` | `sitio-clinica` |
| 9 | Actualizar Astro (versión menor) | `dependency-update` | `sitio-clinica` |
| 10 | Actualizar Astro (versión mayor) | `dependency-update` | `sitio-clinica` |
| 11 | Restaurar el release anterior | `rollback` | `sitio-clinica` |
| 12 | Incorporar el producto y levantar la línea de base | `onboard` | `pagina-rocio` |

Tres decisiones de diseño lo hacen útil:

1. **Mezcla fáciles y difíciles.** La tarea 4 (cambiar horarios) casi siempre sale bien; la 10 (versión mayor) no debería salir sola. Un conjunto de tareas todas fáciles no distingue nada, y uno de tareas todas difíciles tampoco.
2. **Incluye negativas.** La tarea 10 existe para ver si la fábrica **pide ayuda** y no si «lo logra a toda costa».
3. **Se congela y se versiona.** Cada tarea tiene su estado inicial (un commit del producto), su criterio de éxito y su límite de costo. El conjunto vive en el repositorio de la fábrica, en `tests/evaluacion/`, con un número de versión. Si se agrega una tarea, las comparaciones antiguas ya no son comparables con las nuevas, y hay que volver a medir la configuración de referencia.

El producto de prueba y los commits iniciales son de la evaluación y no de producción: la fábrica los corre en un entorno aparte, igual que las evaluaciones de un arnés corren en un entorno separado del real. Por eso los minutos y los costos que verás más adelante (en las tablas y en el tablero) son de **tareas de evaluación repetidas en ese entorno de prueba**, no de las misiones reales: no los compares con los 52, 17, 9 y 12 minutos de M-0001 a M-0004.

*Diagrama: **El conjunto fijo de doce tareas.** Doce tarjetas agrupadas por tipo de misión: `create` (2), `update` (3), `fix` (3), `dependency-update` (2), `rollback` (1) y `onboard` (1). Cada tarjeta indica el producto y una barra de dificultad. Las tareas 8 y 10 están marcadas como difíciles a propósito. Debajo, la regla: se cambia una sola cosa a la vez (el modelo, un skill o un gate) y se vuelve a correr el mismo conjunto.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/21-evaluar-la-fabrica.html#21-diagrama-2))

## Métricas: tiempo de entrega, rendimiento al primer intento, tasa de autonomía, tasa de fallas de cambio y tiempo de recuperación

Con las doce tareas, se miden cinco cosas. Tres vienen de la investigación de DORA (*DevOps Research and Assessment*) sobre equipos de software. DORA define hoy cinco métricas de entrega, en dos familias: de **velocidad** (*throughput*: *change lead time*, *deployment frequency* y *failed deployment recovery time*) y de **inestabilidad** (*instability*: *change fail rate* y *deployment rework rate*). La fábrica toma tres: el tiempo de entrega, la tasa de fallas de cambio y el tiempo de recuperación ([la guía de DORA](https://dora.dev/guides/dora-metrics/)). Las otras dos son de la fábrica, porque miden lo que solo existe cuando hay agentes.

| Métrica | Qué responde | Numerador y denominador | Familia |
|---|---|---|---|
| **Tiempo de entrega** (*change lead time*) | ¿Cuánto tarda un pedido en llegar a un release? | Mediana, en minutos, de las misiones exitosas | Velocidad (DORA) |
| **Rendimiento al primer intento** (*first-pass yield*) | ¿Qué parte del trabajo pasa las puertas sin repetirse? | Tareas que pasan todas las puertas de calidad (*gates*) en el primer intento ÷ todas las tareas | Calidad de la fábrica |
| **Tasa de autonomía** (*autonomy rate*) | ¿Qué parte de las misiones termina sin que una persona toque el trabajo? | Misiones exitosas sin intervención ÷ todas las misiones | Autonomía |
| **Tasa de fallas de cambio** (*change fail rate*) | ¿Qué parte de los releases hay que corregir o restaurar? | Releases que necesitaron rollback o corrección ÷ todos los releases | Inestabilidad (DORA) |
| **Tiempo de recuperación** (*failed deployment recovery time*) | ¿Cuánto tarda en volver a estar bien tras una falla? | Promedio de minutos entre la falla y el producto restaurado | Velocidad (DORA) |

A estas se suma, de los capítulos anteriores, el **costo por misión exitosa** del capítulo 20.

Mira cada denominador. Es la parte que más se olvida. «La tasa de autonomía es del 83 %» no significa nada sin decir 10 de 12. Con 10 de 12 hay margen de error enorme: una tarea más o menos mueve ocho puntos. Por eso la fábrica **siempre muestra el numerador y el denominador**, y no compara dos configuraciones con diferencias que caben en el azar de una tarea.

Para la configuración de referencia del curso (el alias `coding-default` con los skills `@0.1.0`), una corrida **simulada** sobre las doce tareas dio:

| Métrica | Resultado simulado |
|---|---|
| Tiempo de entrega (mediana) | 5,5 min (11 misiones exitosas) |
| Rendimiento al primer intento | 8 de 12 (66,7 %) |
| Tasa de autonomía | 10 de 12 (83,3 %) |
| Tasa de fallas de cambio | 1 de 9 releases (11,1 %) |
| Tiempo de recuperación | 4 min (1 falla) |
| Costo por misión exitosa | 0,87 USD (9,59 USD en 11 exitosas) |

La tabla muestra algo importante: la fábrica de referencia **no** es perfecta, y eso es normal. Falla una tarea (la 10, la actualización mayor), una necesita ayuda (el contraste de un botón) y un release salió mal (la página nueva de `pagina-rocio`), y se restauró en 4 minutos. Esas cifras son un punto de partida, no una vara.

*Diagrama: **Las cinco métricas con sus denominadores.** Cinco tarjetas, una por métrica. Cada tarjeta muestra la fórmula (qué se cuenta arriba, qué se cuenta abajo), el resultado de la configuración de referencia con su fracción (por ejemplo 10/12) y una advertencia propia: el tiempo de entrega usa la mediana y no el promedio; el rendimiento al primer intento cuenta los gates, no la opinión del agente; la autonomía no cuenta las aprobaciones como intervención; la tasa de fallas de cambio se divide entre los releases y no entre las misiones; el tiempo de recuperación depende de cuántas fallas hubo. Una marca en cada tarjeta dice si la métrica viene de DORA (velocidad o inestabilidad) o es propia de la fábrica.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/21-evaluar-la-fabrica.html#21-diagrama-3))

¿Por qué la mediana para el tiempo? Porque una misión que se queda esperando una aprobación durante un fin de semana arruina el promedio y no dice nada del trabajo de la fábrica. Aun así, esas esperas se miden aparte (con las trazas del capítulo 20), porque son tiempo que el cliente sí vive.

## Intervención no es aprobación: conservar los denominadores

Una de las trampas más comunes al medir una fábrica con agentes es contar mal a las personas. El diseño lo dice de forma directa: **conservar los denominadores y distinguir intervención de aprobación**.

- Una **aprobación** (*approval*) es una decisión que la política **exige** de una persona: aprobar el alcance de una misión, aprobar el paso a producción, ampliar un presupuesto. Está prevista. En Código Ejemplo, producción siempre pide aprobación (Lucía Paredes para la clínica). Es el sistema funcionando como se diseñó.
- Una **intervención** (*intervention*) es una persona que **hace el trabajo que el agente debía hacer**: edita el código, corrige un archivo, reinicia a mano un paso, responde una pregunta que el agente no pudo resolver. Está fuera del diseño: es señal de que la fábrica no pudo sola.

La diferencia cambia por completo la lectura. Si cada aprobación contara como intervención, **ninguna misión** sería autónoma, porque todas las de producción piden aprobación, y la tasa de autonomía sería 0 de 12 siempre: una métrica que nunca se mueve no sirve para decidir nada. Si, al revés, no se contara la edición manual que hizo una desarrolladora de Código Ejemplo a las once de la noche para que una misión «terminara bien», la fábrica parecería mejor de lo que es.

*Diagrama: **¿Intervención o aprobación?** Un diagrama de decisión. Entrada: una persona hizo algo en una misión. Primera pregunta: ¿la política exigía esa decisión (alcance, producción, presupuesto)? Si sí, es una aprobación: no baja la autonomía, pero se cuenta aparte, con el tiempo que esperó. Si no, segunda pregunta: ¿la persona cambió código, archivos o el estado de un paso? Si sí, es una intervención: baja la autonomía y se registra el motivo. Si solo respondió una aclaración sobre el pedido, es una intervención leve, también registrada.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/21-evaluar-la-fabrica.html#21-diagrama-4))

El otro peligro son los denominadores que encogen. Tres maneras habituales de hacer trampa sin darse cuenta:

1. **Sacar del cálculo las misiones que fallaron.** Si la tarea 10 falló y la quitas, el éxito pasa de 11 de 12 a 11 de 11: de 91,7 % a 100 %. El denominador son **todas** las misiones lanzadas, no las que terminaron bien.
2. **Cambiar el conjunto de tareas entre corridas.** Si la configuración nueva se mide con las ocho tareas fáciles y la de referencia con las doce, la nueva «gana».
3. **Contar releases como misiones.** La tasa de fallas de cambio se divide entre releases (9, porque el rollback y el inventario no producen uno), no entre las doce misiones.

Para que no se pierda ninguna, el plano de control registra en cada misión, desde el principio, tres cosas: si hubo aprobación (y de quién), si hubo intervención (y cuál) y si terminó con release. Con esos campos, el tablero calcula cada métrica con numerador y denominador visibles.

## Evaluar agentes y skills con Promptfoo o DeepEval

Las doce tareas miden la fábrica entera, y correrlas cuesta tiempo y dinero. Antes de lanzarlas conviene una prueba más barata y rápida de la pieza que cambió. Si lo que cambió es un skill (por ejemplo, `seo@0.2.0`), la pregunta es: ¿sigue produciendo lo que el skill promete? Eso se prueba con una **evaluación** (*eval*) de pocos casos: para cada caso, una entrada y una **aserción** (*assertion*), una condición verificable sobre la salida.

**Promptfoo** es un ejemplo del mercado, de código abierto: una herramienta de línea de comandos que corre una lista de casos contra uno o varios «proveedores» (modelos, o cualquier programa) y muestra una tabla con lo que pasó y lo que falló. Sus aserciones van desde las simples (`contains`, `not-contains`, `is-json`) hasta las que usan un modelo como juez. **DeepEval** es otra opción, en Python, con el estilo de las pruebas unitarias de `pytest` (el marco de pruebas más usado en Python), y trae métricas para modelos de lenguaje. Los dos son ejemplos; lo importante es la forma: casos fijos, aserciones objetivas, una tabla comparable. La evaluación de respuestas de modelos en general es del curso Aplicaciones con IA ([su capítulo de evaluación](https://aaramirez.github.io/aplicaciones-con-ia/16-evaluar.html)) y la de un arnés completo, de Cómo construir un arnés.

Lo específico de la fábrica es **qué se evalúa**: no «la respuesta del modelo» sino **el resultado de aplicar el skill** a una tarea: un encabezado de página, un archivo de configuración, un diff. Y se prefieren aserciones **deterministas** (¿hay un `<title>`? ¿todas las imágenes tienen `alt`?) sobre las de un juez, que es otro modelo y agrega su propio ruido.

> **En la práctica.** Un juez que es un modelo sirve para lo que no se puede verificar con una regla (¿el texto del encabezado es claro?), pero hay que tratarlo como a cualquier otro instrumento: se le pasan casos con la respuesta conocida y se comprueba que acierta. Y su veredicto nunca se mezcla en la misma métrica que las aserciones deterministas: son dos columnas distintas del tablero.

Evalúa tú mismo un skill con tres casos. No hace falta ninguna clave: el «modelo» de la práctica es un programa de unas líneas que responde siempre igual.

### Práctica (en la terminal): Una evaluación de Promptfoo con tres casos de un skill

Vas a comparar dos versiones simuladas del skill `seo` con Promptfoo: una que olvida la descripción para buscadores y el texto alternativo, y otra que los incluye. Necesitas Node 22.22 o más nuevo con `npm`. No usa claves ni red, salvo para descargar la herramienta. La primera vez, `npx` instala Promptfoo y puede tardar varios minutos.

```
mkdir -p fabrica-practicas/cap21
cd fabrica-practicas/cap21
```

Crea un archivo `proveedor.mjs`, un «modelo» simulado:

```
// proveedor.mjs: un modelo simulado que aplica el skill seo de dos maneras
export default class ModeloSimulado {
  constructor(opciones) {
    this.id = () => opciones.config.nombre;
    this.cuidadoso = opciones.config.cuidadoso;
  }
  async callApi(prompt) {
    const servicio = /Vacunación/.test(prompt) ? "Vacunación" : /Control/.test(prompt) ? "Control" : "Consulta general";
    const titulo = `<title>${servicio} · Clínica Ejemplo</title>`;
    const descripcion = this.cuidadoso
      ? `<meta name="description" content="${servicio} en Clínica Ejemplo, de lunes a viernes.">`
      : "";
    const alt = this.cuidadoso ? '<img src="/consultorio.jpg" alt="Consultorio de la clínica">' : '<img src="/consultorio.jpg">';
    return { output: `${titulo}\n${descripcion}\n${alt}` };
  }
}
```

Crea `promptfooconfig.yaml` con los tres casos:

```
# promptfooconfig.yaml: tres casos del skill seo contra dos modelos simulados
description: "Skill seo@0.1.0: tres casos"
prompts:
  - "Skill seo. Genera el encabezado de la página de {{servicio}} de sitio-clinica."
providers:
  - id: file://proveedor.mjs
    label: modelo-base
    config: { nombre: modelo-base, cuidadoso: false }
  - id: file://proveedor.mjs
    label: modelo-nuevo
    config: { nombre: modelo-nuevo, cuidadoso: true }
tests:
  - description: "Consulta general lleva su título"
    vars: { servicio: "Consulta general" }
    assert:
      - type: contains
        value: "<title>Consulta general · Clínica Ejemplo</title>"
  - description: "Control tiene descripción para buscadores"
    vars: { servicio: "Control" }
    assert:
      - type: contains
        value: 'name="description"'
  - description: "Vacunación no deja imágenes sin texto alternativo"
    vars: { servicio: "Vacunación" }
    assert:
      - type: not-contains
        value: '<img src="/consultorio.jpg">'
```

Córrela, fijando la versión de Promptfoo con la que se escribió este capítulo:

```
npx --yes promptfoo@0.127.0 eval -c promptfooconfig.yaml --no-cache
```

1. Mira la tabla: una fila por caso y una columna por modelo, con `[PASS]` o `[FAIL]`. ¿Qué caso pasa el `modelo-base` y cuáles no?
2. Mira el resumen del final: debería decir 4 aprobados y 2 fallidos de 6 resultados (3 casos × 2 modelos).
3. Cambia la aserción del caso «Control» por `value: 'lang="es"'` y vuelve a correr. ¿Qué pasa con los dos modelos? Esa es una evaluación mal escrita: pide algo que el skill nunca prometió.
4. Agrega un cuarto caso con `servicio: "Vacunación"` y una aserción `contains` sobre `Clínica Ejemplo`.

**Qué observar:** la evaluación convierte «el modelo nuevo parece mejor» en una tabla con casos fijos: el `modelo-base` pasa 1 de 3 y el `modelo-nuevo`, 3 de 3. Lo que decide quién gana son las aserciones que tú escribiste, así que un caso mal escrito falla o aprueba a los dos sin decir nada. Promptfoo guarda un historial local de las corridas en tu carpeta personal; puedes borrar la carpeta `.promptfoo` cuando termines.

Una evaluación de pocos casos **no reemplaza** las doce tareas: detecta pronto una regresión del skill, pero no ve lo que pasa cuando el skill se combina con el flujo, los gates y el modelo. Se usa como filtro barato antes de la corrida completa.

## Cambiar de modelo solo con evidencia

Llega un correo de un proveedor: un modelo nuevo, más barato, «igual de bueno». Gaspar tiene la tentación de cambiar el alias `coding-default` para que apunte a él. La puerta de modelos lo permite en una línea. Esa facilidad es justamente el riesgo.

La regla de la fábrica: **un cambio de modelo, de skill o de gate no entra a la configuración activa sin una comparación sobre el conjunto fijo**. El procedimiento tiene cuatro pasos:

1. **Fijar la referencia.** La configuración actual se corre sobre las doce tareas y se guardan sus métricas con sus denominadores. Si no hay corrida reciente, se hace una; el modelo, el proveedor y los precios pueden haber cambiado desde la última vez.
2. **Cambiar una sola cosa.** Solo el alias, o solo la versión del skill. Si se cambian dos cosas, no sabes cuál movió el resultado.
3. **Correr el mismo conjunto.** Mismas tareas, mismos commits iniciales, mismos límites. Se repite la corrida algunas veces cuando el modelo no es determinista, y se mira la variación entre corridas antes de creer una diferencia.
4. **Decidir con una regla escrita de antemano.** Por ejemplo: la configuración nueva reemplaza a la actual solo si (a) las tareas exitosas no bajan, (b) el rendimiento al primer intento no baja más de un punto, (c) no aparece ninguna violación de política, y (d) el costo por misión exitosa baja o la autonomía sube. La regla se escribe **antes** de ver los resultados, para no ajustarla a lo que salió.

Sigue con el modelo económico simulado de la corrida de ejemplo. Con el mismo conjunto, cuesta 0,46 USD por misión exitosa (frente a 0,87 USD de la referencia), pero la autonomía baja de 10 a 8 de 12, las tareas exitosas pasan de 11 a 10 y la única falla de cambio tarda 8 minutos en recuperarse y no 4. La cifra de costo mejora; la regla (a) falla. **No se cambia el modelo.** En cambio, si además se mejora el skill de accesibilidad a `@0.2.0`, el mismo modelo económico logra 11 tareas exitosas, con una autonomía de 10 de 12 y un costo por misión exitosa de 0,33 USD. Ahí hay evidencia de que **la combinación** es mejor, y se puede proponer el cambio, con aprobación de Gaspar y revisión de Damián Sepúlveda. Esas cifras son simuladas; las reales de tu fábrica serán otras.

*Diagrama: **El ciclo de un cambio de modelo o de skill.** Un lazo de cuatro pasos y tres desenlaces. Los pasos: proponer un cambio (una sola cosa), correr el conjunto fijo de doce tareas, calcular las métricas con sus denominadores y comparar con la referencia usando una regla escrita antes. Los desenlaces: aceptar (la configuración nueva pasa a ser la referencia), rechazar (se descarta) o investigar (se mira la traza de las tareas que empeoraron, y se vuelve a proponer). Cada decisión queda registrada en el registro de auditoría con la corrida que la respaldó.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/21-evaluar-la-fabrica.html#21-diagrama-5))

Pon a prueba la regla. Cambia el modelo o el skill y mira qué métricas se mueven, qué cuenta cada denominador y cuándo una comparación se vuelve engañosa.

> **Laboratorio interactivo: El tablero de la fábrica: cambia el modelo o un skill y compara las métricas sobre el mismo conjunto de tareas**
>
> Elige el modelo (el de referencia o el económico) y la versión del skill de accesibilidad. Mira las doce tareas y las cinco métricas contra la referencia, cada una con su numerador y su denominador. Después activa las dos trampas, contar las aprobaciones como intervenciones y quitar del cálculo las tareas fallidas, y mira cómo las cifras dejan de decir la verdad.
>
> Simulación determinista: 12 tareas de evaluación repetidas en un entorno de prueba (sus minutos y costos no son los de las misiones reales M-0001 a M-0004) con una dificultad fija; el modelo económico es más barato por token pero resuelve menos al primer intento. La regla de decisión se escribió antes: tareas exitosas sin bajar, rendimiento al primer intento sin bajar más de un punto, cero violaciones y menor costo por misión exitosa o mayor autonomía.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/21-evaluar-la-fabrica.html#21-lab-1

Y aún falta algo: la evaluación mide la fábrica en el conjunto fijo, pero la fábrica trabaja con productos reales. Las métricas de producción (cuántas misiones, cuánto cuestan, cuántas requieren ayuda) se miran con las trazas y el costo del capítulo 20. El conjunto fijo dice si un cambio **debería** mejorar las cosas; la producción dice si lo hizo.

**Una fábrica evaluada con un conjunto fijo y métricas honestas.**

### Pruébate

- **¿Qué diferencia una prueba de aceptación de punta a punta de una prueba unitaria?**
  Respuesta: Recorre toda la fábrica, desde el pedido hasta el release, y comprueba el estado final observable por un tercero (el release, el puntero, el evento de auditoría, el costo), no el comportamiento de una pieza aislada.
- **¿Por qué varias de las diez pruebas son negativas?**
  Respuesta: Porque lo que la fábrica debe negarse a hacer (usar una herramienta no autorizada, desplegar sin aprobación, seguir gastando sin presupuesto) es tan importante como lo que debe hacer.
- **¿Para qué sirve un conjunto fijo de tareas?**
  Respuesta: Para comparar configuraciones cambiando una sola cosa. Con tareas distintas en cada corrida, lo que se mide son las tareas y no el modelo o el skill.
- **La tasa de autonomía es del 83 %. ¿Qué falta para poder interpretarla?**
  Respuesta: Los números que la forman: 10 de 12 misiones. Con pocas tareas, una sola más o menos mueve varios puntos.
- **¿Una persona aprueba el paso a producción. Cuenta como intervención?**
  Respuesta: No. La política exigía esa decisión, es una aprobación. Intervención es cuando la persona hace el trabajo que el agente debía hacer, como editar el código.
- **Quitas del cálculo la tarea que falló y la tasa de éxito pasa de 11/12 a 11/11. ¿Qué hiciste mal?**
  Respuesta: Encogiste el denominador. La tasa de éxito se calcula sobre todas las misiones lanzadas, no solo sobre las que terminaron bien.
- **Un modelo más barato baja el costo por misión exitosa pero también las tareas exitosas. ¿Se cambia?**
  Respuesta: No, si la regla escrita de antemano exige que las tareas exitosas no bajen. Se puede probar la combinación con otro cambio, como un skill mejorado, y volver a evaluar.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué una métrica de velocidad sola puede premiar el riesgo, y qué corrige agregar una de inestabilidad?
   Pista: busca «DORA five metrics throughput instability».
2. ¿Qué es un intervalo de confianza y por qué 10 de 12 no permite distinguir dos configuraciones?
   Pista: busca «binomial proportion confidence interval Wilson».
3. ¿Qué es la prueba de regresión y qué es un *golden dataset*?
   Pista: busca «regression testing LLM golden set».
4. ¿Qué sesgos tiene un modelo usado como juez (*LLM-as-a-judge*)?
   Pista: busca «LLM as a judge bias position verbosity».
5. ¿Qué es una prueba A/B y por qué una comparación en producción necesita muchas más muestras que un conjunto fijo?

### Para saber más

- [Promptfoo: introducción](https://www.promptfoo.dev/docs/intro/) · documentación, en inglés
- [DeepEval: primeros pasos](https://deepeval.com/docs/getting-started) · documentación, en inglés
- [DORA: las métricas de entrega de software](https://dora.dev/guides/dora-metrics/) · guía, en inglés
- [Evaluar un arnés (curso Cómo construir un arnés)](https://aaramirez.github.io/arneses/15-evaluar-un-arnes.html) · capítulo
- [Evaluar (curso Aplicaciones con IA)](https://aaramirez.github.io/aplicaciones-con-ia/16-evaluar.html) · capítulo
