---
titulo: "Update y Fix: cambiar sin romper"
curso: "Fábricas de software"
posicion: "Capítulo 17 de 26"
url: https://aaramirez.github.io/fabricas-de-software/17-cambiar-sin-romper.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Update y Fix: cambiar sin romper

*Crear un producto es un día de fiesta; mantenerlo es el trabajo de todos los demás días. Este capítulo sigue el workflow de actualización y de corrección: cómo se pide un cambio de forma que se pueda comprobar, cómo se hace sin tocar lo que ya funciona y qué pasa cuando dos misiones quieren cambiar el mismo producto a la vez.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/17-cambiar-sin-romper.html.

## Reproducir el problema o especificar el cambio

El sitio de la clínica ya está publicado: `sitio-clinica` está `active`, con su release `r-0001` (la versión publicada y guardada) en producción. Una semana después, Joaquín Ferrer, el administrador de Clínica Ejemplo, escribe lo que casi todos los clientes escriben: «ahora agrega la sección de Vacunación, con su horario». Es el momento de la misión **M-0002**, de tipo `update`.

Con un producto vivo cambia la manera de empezar. En el workflow Create (capítulo 13), el punto de partida es una página en blanco y lo que se pide es lo que se construye. Ahora existe algo que **ya funciona y ya se publicó**, y el riesgo principal ya no es que falte algo, sino que algo se rompa. Por eso el workflow de actualización y corrección (el diseño lo llama **Update/Fix**) tiene un orden estricto:

1. **Recuperar contexto y commit actual.** La misión lee la memoria del producto y verifica que siga vigente (capítulo 16).
2. **Reproducir el problema** (si es una corrección) o **especificar el cambio** (si es una actualización).
3. **Crear una rama exclusiva** para la misión.
4. **Modificar.**
5. **Probar regresiones y revisar el diff** (la lista de diferencias entre dos versiones del código).
6. **Pull request** (la petición de integrar la rama), **merge** (integrar una rama en otra) autorizado y release. Y, si `main` cambió mientras tanto, revalidar sobre la nueva base.

*Diagrama: **El workflow Update/Fix.** Ocho cajas en dos filas. Arriba: recuperar el contexto, especificar o reproducir (una actualización como M-0002 entra por «especificar el cambio»; una corrección como M-0003, por «reproducir el problema»), crear la rama exclusiva y modificar. Abajo: pruebas y revisión del diff, la pregunta «¿`main` cambió?», el pull request con merge autorizado y el release. Si la respuesta es sí, la flecha naranja vuelve a probar sobre la base nueva. Las cajas de borde grueso son comprobaciones que no decide un agente de desarrollo.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/17-cambiar-sin-romper.html#17-diagrama-1))

Para una **actualización**, lo que cambia respecto de Create es que la especificación incluye algo que antes no hacía falta: lo que **no** debe cambiar. El analista de producto escribe los criterios de aceptación del cambio y, además, una lista de invariantes. Esta es la especificación de M-0002, resumida:

```
{
  "missionId": "M-0002",
  "type": "update",
  "objective": "Agregar la sección de Vacunación con su horario",
  "baseCommit": "a41c9e7",
  "acceptance": [
    "AC-1: /servicios/vacunacion/ existe y muestra 15 min y 10 USD",
    "AC-2: el horario (martes y jueves, 14:00 a 16:00) aparece en esa página y en /horarios/",
    "AC-3: /servicios/ y el menú enlazan a la sección nueva",
    "AC-4: sin enlaces internos rotos",
    "AC-5: la página de Control pasa a /servicios/control-de-salud/ con el mismo contenido"
  ],
  "invariants": [
    "Inicio, Contacto y la página de Consulta general no cambian",
    "Los precios y duraciones existentes no cambian"
  ],
  "budgetUsd": 5,
  "idempotencyKey": "sitio-clinica-servicios-001"
}
```

Dos campos son nuevos para ti: `baseCommit` (`a41c9e7`) fija la foto del código sobre la que se trabaja (es el commit del release `r-0001`) y `invariants` es la lista de lo que debe seguir igual. Lucía Paredes, la dueña de producto, aprueba el alcance atado a la huella de este documento, igual que en M-0001. El horario de vacunación es un dato que Joaquín trae en su pedido; la fábrica no lo inventa.

> **Imagínalo así.** Piensa en la obra en una casa donde la familia sigue viviendo. Un buen albañil no empieza a picar: marca con cinta qué pared se toca, tapa los muebles y avisa qué cosas no se pueden mover (el medidor, la llave del agua). Una actualización con `invariants` es esa cinta. Sin ella, el cambio «arreglar la cocina» termina incluyendo el baño.

Para una **corrección** (*fix*), el primer paso es distinto: **reproducir el problema**. Antes de tocar nada, la fábrica escribe una prueba que falle por la razón correcta. Un ejemplo que verás completo en el capítulo 18, porque allí nace de una alerta del monitor, es la misión M-0003. M-0002 movió la página de Control a `/servicios/control-de-salud`, pero una tarjeta del sitio siguió enlazando `/servicios/control`, y esa dirección da 404 (el volante impreso de la clínica, con su código QR, apunta ahí). La prueba que reproduce el problema, escrita con Playwright (una herramienta que maneja un navegador para probar páginas), es esta:

```
import { test, expect } from '@playwright/test';

test('el enlace a Control responde 200', async ({ request }) => {
  const respuesta = await request.get('http://127.0.0.1:8081/servicios/control');
  expect(respuesta.status()).toBe(200);
});
```

La prueba **falla** hoy, con un 404. Eso es lo que se quiere: una prueba que ya pasa no reproduce nada. Y debe fallar **por la razón correcta**: si falla porque el servidor de staging (la copia de ensayo, antes de producción) está apagado, no demuestra el defecto, solo un mal arranque. Por eso el agente guarda la salida de la falla como evidencia («esperaba 200, recibió 404 en /servicios/control») y el revisor la compara con el reporte original. Cuando el cambio llega, la misma prueba pasa a verde y **se queda en el repositorio para siempre**: si alguien rompe ese enlace otra vez, saltará sola. Esa es la idea de una **prueba de regresión** (*regression test*), que vuelve en la sección 3.

Si el agente no logra reproducir el problema en un número razonable de intentos, la misión no sigue «a ciegas»: pasa a `awaiting_approval` con la pregunta «no logro reproducirlo, ¿puedes darme más datos?». Arreglar algo que no se pudo reproducir es la receta para una corrección que parece funcionar y no hace nada.

## Una rama exclusiva por misión

Con la especificación aprobada (la misión corre con la definición `update@0.1.0`; el workflow se llama `mission-M-0002`), el *worker* de confianza (el programa que ejecuta las tareas) prepara el espacio de trabajo (capítulo 10): un sandbox (espacio aislado) con el repositorio en el commit `a41c9e7` y una **rama exclusiva** de la misión, `mission/M-0002`. Una rama (*branch*) es una línea de historia propia dentro del mismo repositorio, que sale de un commit y avanza sin tocar a las demás.

```
git switch -c mission/M-0002 a41c9e7
```

La regla es de una línea: **una misión, una rama, un pull request.** Y su corolario: **nadie escribe en `main` salvo el servicio de releases**, que la protege. En Gitea (el servidor de Git de la fábrica), el repositorio configura `main` como rama protegida: solo el servicio puede integrar, y solo con un pull request que pasó sus comprobaciones.

¿Por qué tanto cuidado? Por tres razones que se ven en cuanto algo sale mal:

- **Descartar es gratis.** Si el desarrollador se equivoca o el presupuesto se acaba, se borra la rama y `main` no se entera. En un trabajo directo sobre `main`, un intento fallido deja basura publicada.
- **El diff queda limpio.** Todo lo que difiere entre la rama y `main` es, exactamente, lo que la misión cambió. Esa es la evidencia que lee el revisor y la que verá Lucía en el pull request.
- **Se puede trabajar en paralelo.** Dos misiones tienen dos ramas y no se pisan mientras trabajan. Cada una vive en su sandbox, con su presupuesto y sus intentos.

*Diagrama: **Una rama por misión.** Una línea horizontal es `main`, con tres commits: el de `r-0001` (`a41c9e7`) y dos posteriores. De `a41c9e7` salen dos ramas, `mission/M-0002` y `mission/M-0007` (las dos ámbar, la segunda con trazo discontinuo), cada una con su commit y su sandbox. Las ramas no se ven entre sí. A la derecha, la puerta de integración: solo el servicio de releases, con su identidad de servicio, puede mover `main`, y lo hace con un pull request por misión.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/17-cambiar-sin-romper.html#17-diagrama-2))

La rama exclusiva es del **agente**, no de varias personas. Esto importa para una decisión técnica: como solo la misión escribe en esa rama, la fábrica puede **reescribir** su historia (con `git rebase`, que repite los commits de la misión encima de la punta actual de `main`, como verás en la sección 4) sin sorprender a nadie. La regla de Git, en cambio, es no reescribir ramas que otros ya bajaron a su computador. Aquí nadie más la usa, y por eso es seguro.

El desarrollador (`static-web-developer`) trabaja dentro de su rama con los permisos del capítulo 7: puede escribir en el espacio de trabajo y correr pruebas, no puede promover ni aprobar. Para M-0002 hace cinco cosas: mueve `controles.astro` a `control-de-salud.astro`, crea `src/pages/servicios/vacunacion.astro`, agrega la tarjeta en `src/pages/servicios/index.astro`, agrega el horario en `src/pages/horarios.astro` y deja una prueba nueva, `tests/vacunacion.spec.ts`.

## Pruebas de regresión y revisión del diff

Una **regresión** (*regression*) es un defecto en algo que antes funcionaba, causado por un cambio en otra parte. Es el error típico de mantener software: arreglas la cocina y se descompone el baño. Las **pruebas de regresión** son la red contra eso, y el principio es acumulativo: **cada defecto corregido y cada función agregada deja una prueba**. Con el tiempo, la suite (el conjunto de todas las pruebas del producto) crece hasta ser la memoria ejecutable de todo lo que el producto debe seguir haciendo.

Para el revisor de QA, una misión de actualización tiene tres capas de comprobación:

1. **La suite completa del producto**, no solo las pruebas de lo que cambió. El enlace roto de M-0001 (capítulo 13) es un ejemplo: nadie lo tocó, y la prueba de enlaces lo habría detectado.
2. **Los criterios de aceptación del cambio** (AC-1 a AC-5) y las **invariantes**. Para las invariantes, una técnica muy útil es la **comparación visual** (*visual regression*): se toma una captura de cada página que no debía cambiar, antes y después, y la prueba falla si difieren. Playwright lo hace con `toHaveScreenshot`.
3. **La revisión del diff contra el alcance.** Aquí el revisor, que no es quien escribió el código, compara lo que cambió con lo que la especificación anunció.

La tercera capa atrapa lo que ninguna prueba automática ve: **los cambios que nadie pidió**. Un desarrollador (humano o agente) bien intencionado ve un archivo mal formateado y lo «arregla de paso». Esa mejora no pedida cambia el diff, amplía lo que Lucía tiene que revisar y, si algo sale mal, nadie sabe si fue el cambio pedido o el extra. La política de la fábrica es simple: la lista de archivos permitidos sale de la especificación, y un archivo fuera de la lista es un hallazgo.

```
Diff de mission/M-0002 contra main
 src/pages/horarios.astro              |  4 ++++
 src/pages/servicios/index.astro       |  9 +++++++++
 src/pages/servicios/vacunacion.astro  | 38 ++++++++++++++++++++++++++++++++++++++
 src/pages/servicios/{controles => control-de-salud}.astro | 0
 tests/vacunacion.spec.ts              | 21 +++++++++++++++++++++
 5 files changed, 72 insertions(+)
```

Cuatro archivos con inserciones y uno movido, todos esperados: el informe de QA es `pass`. Si apareciera `src/components/Menu.astro` con veinte líneas reformateadas, sería un hallazgo («cambio fuera de alcance») aunque todas las pruebas pasaran.

Una nota sobre los números. En la simulación del curso, M-0002 cuesta 0,61 USD: analista 0,05, desarrollador 0,45 y revisión de QA 0,11. Son cifras **simuladas**, para que los laboratorios tengan con qué comparar.

Tras la aprobación de Lucía, la misión sale como el release **`r-0002`**: commit `5d8a162`, huella `sha256:8c15d9e4a720`. Es el release que, sin que nadie lo note todavía, trae un enlace roto a `/servicios/control` (la tarjeta de Servicios sigue apuntando a la dirección vieja de Control): lo corregirá M-0003, en el capítulo 18.

> **En la práctica.** Esta idea, «la suite crece con cada cambio», tiene un nombre cuando se aplica a código que nadie entiende bien: **pruebas de caracterización** (*characterization tests*). No dicen cómo *debería* comportarse el código, sino cómo *se comporta hoy*, y se escriben antes de tocarlo. Las verás otra vez en la última sección del capítulo. El libro clásico del tema es *Working Effectively with Legacy Code*, de Michael Feathers.

## Si main cambió: revalidar sobre la nueva base

Mientras M-0002 trabaja en su rama, el mundo no se detiene. Puede que otra misión termine y entre a `main`, o que un cambio de emergencia se integre. Cuando M-0002 llega a su pull request, su base (`a41c9e7`) ya no es la punta de `main`. Y aquí está el error más peligroso de los sistemas de este tipo:

> «Mis pruebas pasaron, así que puedo integrar.»

Sí pasaron, **sobre la base vieja**. Ese verde demuestra que *tu cambio funciona con el código de la semana pasada*. No dice nada sobre cómo se comporta mezclado con el código de hoy. Dos cambios pueden ser correctos por separado y romperse juntos, aunque Git no se queje.

> **Imagínalo así.** Dos cocineros preparan, cada uno en su cocina, una versión de la misma receta de familia: uno le cambia la sal y el otro la cocción. Cada uno prueba su plato y le gusta. Si alguien junta las dos hojas de la receta sin cocinar el resultado, puede salir un plato incomible, y ninguno de los dos probó *esa* mezcla.

Por eso la regla del merge autorizado, que viste en el capítulo 13 como una condición más, es **revalidar sobre la base nueva** (*revalidation*):

1. El servicio compara la base de la rama con la punta actual de `main`. Si son iguales, sigue. Si no, **bloquea el merge**. (Gitea ofrece esto como una opción de las ramas protegidas, «bloquear el merge si el pull request está desactualizado».)
2. Un espacio de trabajo nuevo trae la rama **actualizada** con `main`: con `git rebase main` o con `git merge main`.
3. Si hay un **conflicto de texto** (*merge conflict*), Git se detiene. Se resuelve (sección 5).
4. Se corre **otra vez todo**: build (construir el sitio), suite completa, puertas y revisión de QA sobre el resultado combinado.
5. Solo entonces vuelve a evaluarse el merge. La aprobación del alcance sigue vigente (la huella de la especificación no cambió); la de producción hay que pedirla de nuevo sobre el release nuevo, porque el artefacto es otro.

El costo es real: más tokens (el texto que el modelo cobra), más minutos. Pero compra la única garantía que importa: **lo que se publica es lo que se probó**. Y su variante más sutil es el **conflicto semántico** (*semantic conflict*): los dos cambios no tocan las mismas líneas, Git los une sin protestar, y aun así el resultado está roto. Por ejemplo, una misión renombra una clase de estilos y otra, sin saberlo, acaba de crear una página nueva que usa la clase con el nombre viejo. No hay conflicto de texto; la página nueva queda sin estilo. Solo la revalidación lo atrapa, porque corre las pruebas sobre el resultado final.

*Diagrama: **Revalidar sobre la base nueva.** Columna izquierda: la rama de M-0007 sale de `a41c9e7` y su suite pasa (verde sobre la base vieja). Columna del medio: mientras tanto M-0002 entra a `main`, que avanza a un commit nuevo. Columna derecha: el servicio bloquea el merge de M-0007 («rama desactualizada»), la actualiza con `main`, aparece un conflicto en `horarios.astro` que se resuelve, y la suite corre de nuevo sobre la mezcla. Solo con ese segundo verde se integra. Abajo, el caso de un conflicto semántico: sin conflicto de texto, la revalidación falla en la prueba de la página nueva.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/17-cambiar-sin-romper.html#17-diagrama-3))

## Dos misiones sobre el mismo producto sin perder cambios

Para estudiar el problema completo, supón que mientras M-0002 espera la aprobación de Lucía, Joaquín pide otra cosa: **M-0007**, de tipo `update`: «Muestra la hora de almuerzo en Horarios y en el pie de página». Es un pedido sencillo y lo resuelve otro agente en otra rama, `mission/M-0007`. Ambas misiones tocan **el mismo archivo**: `src/pages/horarios.astro` (una agrega la fila de vacunación, la otra la de almuerzo), justo en el mismo lugar de la tabla.

(Una aclaración sobre el curso: M-0007 no pertenece a las cinco misiones del primer hito. La usamos como variante de estudio. En el hito real, el release que sigue a `r-0002` es `r-0003`, el de la misión M-0003. Por eso, en esta simulación, los releases de la variante se llaman `r-A` y `r-B`, para no chocar con los reales.)

La fábrica no se desentiende de que haya dos misiones: tiene tres defensas, y cada una cubre un hueco.

- **Ramas exclusivas.** Mientras trabajan, no se ven. Ninguna puede pisar a la otra.
- **Integración serializada.** El servicio de releases procesa **de a una** las integraciones y promociones por producto y entorno (capítulo 15). La primera que llega con todo en verde entra; la segunda espera su turno. Es una cola con un solo puesto de atención.
- **Revalidación de la segunda.** Cuando entra la segunda, `main` ya no es la base que usó. Se actualiza, se resuelven los conflictos y se vuelven a correr las pruebas.

¿Qué pasa si falta alguna? Sin ramas ni cola, cada misión descarga una copia de `main`, hace su cambio, construye el sitio completo y lo publica. La segunda en publicar **sobrescribe** a la primera: la sección de Vacunación desaparece de Horarios sin que nadie lo note, ningún conflicto avisó y las dos misiones quedaron «exitosas». Es el problema clásico de la **actualización perdida** (*lost update*): dos escrituras sobre la misma versión y gana la última.

*Diagrama: **Dos misiones, tres defensas.** Arriba, sin defensas: las dos misiones copian `main`, la segunda publica encima y la fila de vacunación de Horarios se pierde sin aviso (marcado en rojo). Abajo, con defensas: cada misión en su rama (las dos ámbar, la de M-0007 con trazo discontinuo); la cola serializada deja entrar primero a M-0002 (`r-A`); M-0007 espera, se actualiza, resuelve el conflicto de `horarios.astro` y se revalida; entra como el release siguiente con las dos filas. Los costos de la espera (tokens y minutos) están anotados bajo la segunda misión.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/17-cambiar-sin-romper.html#17-diagrama-4))

Queda la pregunta incómoda: ¿**quién resuelve el conflicto de texto** en `horarios.astro`? Si los dos cambios son aditivos e independientes (una fila nueva y otra fila nueva), el agente desarrollador puede resolverlo y el revisor de QA mira **la resolución** como parte del diff. Pero si los dos cambios son contradictorios (una misión sube el precio de Control a 18 USD y la otra a 20), no hay resolución técnica correcta: son dos decisiones del negocio en choque. En ese caso la misión pasa a `awaiting_approval` y se le pregunta a la persona que decide, Lucía. Elegir cuál precio vale no es un trabajo para un agente.

El orden de entrada es una política, y esta es la del curso: **entra primero la que llega antes con todas sus aprobaciones**. Cambiarlo no es neutral: la segunda paga la revalidación (en esta simulación, 0,40 USD y unos 3 minutos) más lo que cueste el conflicto. Pruébalo.

> **Laboratorio interactivo: Dos misiones concurrentes: elige el orden de merge y mira conflictos, revalidaciones y resultado**
>
> Elige quién entra primero, si cada misión trabaja en su rama y si la segunda se revalida sobre la base nueva. Mira el historial de `main`, los pasos que ocurren, el estado final del sitio y qué se perdió, si algo. Prueba el conflicto semántico y la variante sin ramas.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/17-cambiar-sin-romper.html#17-lab-1

### Práctica (en la terminal): Provoca un conflicto entre dos ramas con Git, resuélvelo y vuelve a correr las pruebas

Vas a recrear en pequeño el caso de M-0002 y M-0007: dos ramas que cambian el mismo archivo. Necesitas Git y Python 3.8 o más nuevo. No hace falta instalar nada. Crea tu carpeta de trabajo (`fabrica-practicas/cap17`) y entra en ella:

```
# Windows (PowerShell)
mkdir fabrica-practicas/cap17
cd fabrica-practicas/cap17

# macOS y Linux
mkdir -p fabrica-practicas/cap17
cd fabrica-practicas/cap17
```

Guarda dentro este script como `preparar.py`:

```
# preparar.py: crea el repositorio de práctica «clinica-mini» con dos misiones en ramas distintas
import subprocess
import sys
from pathlib import Path

sys.stdout.reconfigure(encoding="utf-8")
repo = Path("clinica-mini")
repo.mkdir()

def git(*args):
    subprocess.run(["git", "-c", "user.name=Fabrica", "-c", "user.email=fabrica@codigo.ejemplo.com",
                    "-C", str(repo), *args], check=True, capture_output=True)

def escribir(nombre, texto):
    ruta = repo / nombre
    ruta.parent.mkdir(exist_ok=True)
    ruta.write_text(texto, encoding="utf-8", newline="\n")

VERIFICAR = '''# verificar.py: cada misión deja en requisitos/ una línea que horarios.txt debe conservar
import sys
from pathlib import Path

sys.stdout.reconfigure(encoding="utf-8")
horarios = Path("horarios.txt").read_text(encoding="utf-8")
fallas = 0
for archivo in sorted(Path("requisitos").glob("*.txt")):
    for linea in archivo.read_text(encoding="utf-8").splitlines():
        ok = linea in horarios
        fallas += not ok
        print(("ok     " if ok else "FALTA  ") + archivo.stem + ": " + linea)
sys.exit(1 if fallas else 0)
'''

git("init", "-b", "main")
escribir("horarios.txt", "Horarios de atención\nLunes a viernes, 08:00 a 17:00\n")
escribir("requisitos/base.txt", "Lunes a viernes, 08:00 a 17:00\n")
escribir("verificar.py", VERIFICAR)
git("add", "."); git("commit", "-m", "Sitio base: horarios de atención (release r-0001)")

for mision, linea in [("M-0002", "Vacunación: martes y jueves, 14:00 a 16:00"),
                      ("M-0007", "Almuerzo: 12:00 a 13:00, sin atención")]:
    git("switch", "-c", f"mission/{mision}", "main")
    with open(repo / "horarios.txt", "a", encoding="utf-8", newline="\n") as f:
        f.write(linea + "\n")
    escribir(f"requisitos/{mision}.txt", linea + "\n")
    git("add", "."); git("commit", "-m", f"{mision}: agrega «{linea.split(':')[0]}» a los horarios")
git("switch", "main")
print("Listo: carpeta clinica-mini con main y las ramas mission/M-0002 y mission/M-0007.")
```

Primero crea el repositorio y entra en él:

```
# Windows
python preparar.py

# macOS y Linux
python3 preparar.py
```

```
cd clinica-mini
git log --oneline --all --graph
```

Integra la primera misión. Como `main` no cambió desde que se creó su rama, Git solo avanza el puntero (*fast-forward*):

```
git merge mission/M-0002
```

```
# Windows
python verificar.py

# macOS y Linux
python3 verificar.py
```

Ahora intenta integrar la segunda. Aquí `main` ya avanzó, y las dos ramas agregaron una línea en el mismo lugar:

```
git merge mission/M-0007
git status
```

1. Git dice `CONFLICT (content)` y deja el merge a medias. Abre `horarios.txt` y mira las marcas `<<<<<<<`, `=======` y `>>>>>>>`: arriba está lo de `main` (Vacunación) y abajo lo de la rama (Almuerzo).
2. Resuelve a mano: borra las tres líneas de marcas y deja **las dos** líneas nuevas, una debajo de la otra.
3. Guarda el resultado y termina el merge. Si Git abre un editor para el mensaje, guarda y cierra:

```
git add horarios.txt
git commit --no-edit
```

4. Corre `verificar.py` otra vez: ahora hay tres líneas `ok`.
5. Repite todo desde cero, pero esta vez resuelve el conflicto **dejando solo la línea de Almuerzo** y vuelve a correr `verificar.py`. Para empezar de nuevo, sal de la carpeta, bórrala y vuelve a crearla:

```
# Windows (PowerShell)
cd ..
Remove-Item -Recurse -Force clinica-mini
python preparar.py
cd clinica-mini

# macOS y Linux
cd ..
rm -rf clinica-mini
python3 preparar.py
cd clinica-mini
```

6. Variante para el servicio de releases: borra y recrea `clinica-mini` con los mismos comandos del paso 5, integra M-0002 y, en vez de `git merge mission/M-0007`, cambia de rama y rebasa:

```
git merge mission/M-0002
git switch mission/M-0007
git rebase main
```

Resuelve el conflicto igual (las dos líneas), guarda `horarios.txt` y continúa. Si Git abre un editor, guarda y cierra:

```
git add horarios.txt
git rebase --continue
git switch main
git merge mission/M-0007
git log --oneline --graph --all
```

Compara el historial con el que dejó el merge.

**Qué observar:** Git detecta el choque de texto y se detiene: no hay actualización perdida silenciosa. Pero la **resolución es una decisión**, y la prueba es lo único que dice si fue buena: en el paso 5, Git queda contento y `verificar.py` marca `FALTA` en Vacunación. Con `merge` el historial conserva las dos ramas y un commit de unión; con `rebase` queda en línea recta, lo que la fábrica prefiere para ramas que solo usa una misión.

## Refactorizar con la conducta fijada por pruebas

Hay un tercer tipo de cambio, que no agrega nada ni corrige nada: **reordena por dentro** para que el producto sea más fácil de mantener. Se llama **refactorización** (*refactoring*): cambiar la estructura del código sin cambiar lo que hace. Y viene a cuento porque, después de M-0002 y M-0007, `horarios.astro` tiene tres filas casi iguales copiadas a mano. Un día alguien pedirá extraer un componente, `FilaHorario`.

La definición contiene su propio criterio de éxito: **si el comportamiento cambia, no fue una refactorización**. Por eso es el cambio que más depende de las pruebas. Sin ellas, «no cambié nada» es una promesa, y los agentes, como las personas, prometen más de lo que comprueban.

La técnica tiene un orden fijo:

1. **Fijar la conducta actual** antes de tocar el código. Si el producto ya tiene pruebas que cubren esa zona, se usan. Si no, se escriben **pruebas de caracterización**: registran lo que el código hace hoy, sea o no lo ideal. Para un sitio estático, lo más barato es guardar el HTML que produce cada página (o su huella) con el código actual.
2. **Cambiar la estructura** en pasos pequeños, corriendo las pruebas después de cada uno.
3. **Comprobar** que la salida es idéntica. Si cambia algo, o se explica y se aprueba como parte del alcance, o se revierte.

En una fábrica, esto se convierte en un tipo de misión con criterios de aceptación propios: «la salida construida de las siete páginas es idéntica, byte por byte, salvo los nombres de archivo con huella» y «la suite completa pasa sin cambios en las pruebas». Y una regla de seguridad: **una misión no mezcla refactorización con cambio de conducta**. Si el desarrollador descubre un defecto mientras reordena, lo anota para una misión aparte. Mezclarlos hace imposible saber, si algo se rompe, cuál de los dos lo causó.

> **Un caso real.** Un equipo pidió «ordenar un poco» el código de un sitio de reservas antes de agregarle una función nueva. El agente reorganizó los archivos y, de paso, corrigió lo que le pareció un error: una conversión de fechas que redondeaba hacia abajo. Todas las pruebas pasaron, porque ninguna cubría esa conversión. Dos semanas después, las reservas del último día del mes empezaron a caer en el mes siguiente. Revertir fue fácil; encontrar el cambio escondido en medio de 900 líneas movidas, no. Ahora cada refactorización lleva su prueba de «salida idéntica» y una regla: lo que se descubre, se anota; no se arregla de paso.

Con esto, el producto cambia sin quedarse inmóvil y sin que cada cambio sea una apuesta. Cada misión parte de un commit conocido, trabaja aislada, se prueba contra todo lo que ya se sabe del producto y entra una a la vez. El capítulo siguiente cuenta cómo la fábrica detecta por sí misma que algo debe cambiar.

**Cambios aislados, revalidados sobre la base actual.**

### Pruébate

- **¿Por qué una corrección empieza con una prueba que falla?**
  Respuesta: Porque una prueba que ya pasa no reproduce el defecto. Debe fallar por la razón correcta, con evidencia, y después de la corrección pasa y se queda como prueba de regresión para siempre.
- **¿Qué agrega una actualización a su especificación que Create no necesitaba?**
  Respuesta: La lista de invariantes: lo que no debe cambiar. Con ella, el revisor puede detectar cambios fuera de alcance y regresiones en lo que ya funcionaba.
- **¿Qué ganan las ramas exclusivas por misión y quién puede escribir en `main`?**
  Respuesta: El diff queda limpio, descartar un intento es gratis y dos misiones pueden trabajar en paralelo sin pisarse. En `main` solo escribe el servicio de releases, con un pull request que pasó sus comprobaciones.
- **Las pruebas de M-0007 pasaron sobre `a41c9e7`, pero `main` avanzó. ¿Se puede integrar?**
  Respuesta: No. El verde vale sobre la base vieja. El servicio bloquea el merge, actualiza la rama, resuelve conflictos y vuelve a correr todo sobre el resultado combinado.
- **¿Qué es un conflicto semántico y por qué Git no lo detecta?**
  Respuesta: Dos cambios que no tocan las mismas líneas, pero que juntos rompen algo (una clase renombrada y una página nueva que la usa con el nombre viejo). Git solo compara texto; lo atrapan las pruebas de la revalidación.
- **Dos misiones suben el precio de Control a valores distintos. ¿Quién resuelve el conflicto?**
  Respuesta: Una persona, la dueña de producto. Son dos decisiones del negocio en choque, sin resolución técnica correcta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace `git cherry-pick` y cuándo conviene traer un solo commit de otra rama en lugar de integrarla entera?
   Pista: busca «git cherry-pick».
2. ¿Cómo prueba GitHub Merge Queue cada pull request contra el resultado de los que van delante, y en qué se parece y en qué se diferencia de la cola serializada de la fábrica?
   Pista: busca «GitHub merge queue merge_group».
3. ¿Qué hace `git rerere` y por qué puede ahorrar trabajo en conflictos repetidos?
   Pista: busca «git rerere».
4. ¿Qué provoca los falsos positivos en la comparación visual de capturas (fuentes, animaciones, bordes suavizados) y cómo se reducen?
   Pista: busca «playwright toHaveScreenshot flaky maxDiffPixels».
5. ¿Qué es el desarrollo basado en el tronco (*trunk-based development*) y cómo se compara con trabajar con ramas largas por función?
   Pista: busca «trunk based development short lived branches».

### Para saber más

- [Git: git merge y los conflictos](https://git-scm.com/docs/git-merge) · documentación, en inglés
- [Git: git rebase](https://git-scm.com/docs/git-rebase) · documentación, en inglés
- [Gitea: ramas protegidas](https://docs.gitea.com/usage/access-control/protected-branches) · documentación, en inglés
- [Playwright: comparaciones de capturas](https://playwright.dev/docs/test-snapshots) · documentación, en inglés
- [Refactoring, de Martin Fowler](https://martinfowler.com/books/refactoring.html) · libro, en inglés
