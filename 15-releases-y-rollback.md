---
titulo: "Releases, despliegue y rollback"
curso: "Fábricas de software"
posicion: "Capítulo 15 de 26"
url: https://aaramirez.github.io/fabricas-de-software/15-releases-y-rollback.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Releases, despliegue y rollback

*Publicar un sitio estático es dejar de apuntar a una carpeta y apuntar a otra. Si cada versión es una carpeta que nunca cambia y la versión activa es un puntero que se mueve de una sola vez, restaurar una versión anterior tarda segundos y no necesita ni un modelo ni una línea de código nueva.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/15-releases-y-rollback.html.

## Git y Gitea como fuente de verdad; Gitea Actions como CI

El capítulo 13 terminó con un sitio publicado y el 14 con una cadena de puertas que lo precedió. Este cierra el ciclo de la línea: cómo se guarda lo que se publicó, cómo se publica y cómo se deshace. Para eso hay que dejar claro **dónde vive cada cosa**, porque una fábrica tiene cuatro tipos de verdad y no deben mezclarse:

| Qué | Dónde vive | Quién la escribe |
|---|---|---|
| El código y la documentación versionada | **Git**, en el servidor **Gitea** | Los agentes en ramas `mission/*`; el motor de releases en `main` |
| El estado del negocio (productos, misiones, releases, despliegues) | Base de datos del plano de control | El plano de control |
| El estado de ejecución de una misión | Historia de eventos de **Temporal** (*Temporal*, el motor de orquestación persistente del capítulo 11) | La orquestación |
| Los artefactos construidos | Almacén de artefactos, por huella | El servicio de build |

**Git** es el sistema que guarda la historia de un proyecto como una cadena de *commits*; **Gitea** (*Gitea*) es un servidor de Git de código abierto y autoalojado, con *pull requests*, incidencias y un sistema de integración continua. En la fábrica, Git es la **fuente de verdad** (*source of truth*) del código: si hay una discrepancia entre lo que dice la base de datos del plano de control y lo que dice Git sobre un archivo del sitio, manda Git. Los repositorios viven en `git.codigo.ejemplo.com/fabrica/`, uno por producto.

La **integración continua** (*continuous integration*, CI) es el servicio que ejecuta las mismas comprobaciones sobre cada cambio, en una máquina neutral y siempre igual. **Gitea Actions** es la que trae Gitea: sus flujos se escriben en **YAML** (*YAML Ain't Markup Language*, un formato de texto para configuración) dentro del repositorio (en `.gitea/workflows/`), con una sintaxis pensada para ser compatible con la de GitHub Actions, y los ejecuta un programa aparte, el **Gitea Runner** (antes llamado `act_runner`; hoy se inicia con `gitea-runner daemon`), que se registra en el servidor. Así es la forma de un flujo de la fábrica:

```
name: ci
on:
  pull_request:
jobs:
  verificar:
    runs-on: fabrica-sandbox
    steps:
      # el runner trae el código del commit del PR
      - run: npm ci
      - run: npm run build
      - run: npm test
```

Una advertencia que el curso no quiere dejar pasar. Un runner de Gitea puede ejecutar los trabajos **directamente en la máquina** (etiqueta `host`) o dentro de contenedores. La documentación de Gitea dice sin rodeos que los trabajos del modo `host` corren con el usuario del runner y sin aislamiento, y que deben usarse solo con repositorios de confianza. El código de un agente **no es** un repositorio de confianza (acaba de escribirlo un modelo, y puede venir de un archivo que contenía una orden escondida). Por eso la fábrica corre los trabajos de CI del cambio en el sandbox del capítulo 10, con red cerrada y sin secretos, y no en la máquina del runner. Para el diseño de CI/CD en general (cachés, matrices, *pipelines* de varias etapas) está DevOps: https://aaramirez.github.io/devops/03-integracion-continua.html.

*Diagrama: **De Git al visitante.** De izquierda a derecha: el repositorio en Gitea, la CI que construye en un sandbox, el almacén de artefactos (identificados por huella), el motor de releases (que registra y mueve punteros) y el servidor NGINX que entrega las carpetas de `releases/`. Debajo, el plano de control guarda el estado de negocio (Release, Deployment) y recibe de Gitea el estado de cada commit. Las flechas azules llevan datos; las punteadas rojas llevan autorización.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/15-releases-y-rollback.html#15-diagrama-1))

El papel de la CI en la fábrica merece precisión: **entrega evidencia, no decide**. El flujo termina y publica en Gitea un estado por cada commit (verde o rojo, con un enlace al detalle). El plano de control lee ese estado por la API de Gitea, guarda los archivos de evidencia de las puertas del capítulo 14 y deja que el servicio de merge decida. El archivo `.gitea/workflows/ci.yaml` es una **ruta protegida** (capítulo 12): un cambio ahí no entra por el flujo normal, porque un agente que pudiera editarlo podría hacer que sus propios cambios «pasaran».

## El artefacto identificado por su huella

Cuando el build termina, lo que sale es una carpeta `dist/` con HTML, CSS, imágenes y archivos con nombre hash. La fábrica la convierte en un **artefacto** (*artifact*): un archivo único, el paquete de lo que se va a publicar, y le calcula su **huella** (*digest*), el resultado de una función **hash** criptográfica, aquí SHA-256. Una huella es una cadena de 64 caracteres hexadecimales que depende de *todos* los bytes del archivo: si cambia uno solo, cambia por completo. En el texto se abrevia a 12 caracteres (`sha256:3f9a7c21e0b4`).

> **Imagínalo así.** En una notaría, un documento se identifica por su contenido sellado, no por el nombre en la carpeta: dos hojas con el mismo título pero distinto texto son documentos distintos, y copiar la hoja no cambia su sello. La huella es el sello: identifica lo que el archivo *es*, no cómo se llama. El nombre `r-0001` es cómodo para las personas; la huella es lo que garantiza que dos personas hablan del mismo contenido.

Una huella solo sirve si el paquete es **determinista**: el mismo contenido tiene que producir siempre los mismos bytes. Un archivo `.tar` (*tape archive*, un formato que junta muchos archivos en uno solo) por defecto guarda la fecha de modificación de cada archivo, el usuario que lo creó y el orden en que el sistema listó los archivos, y las tres cosas cambian de una construcción a otra aunque el sitio sea idéntico. Para que no pase, el servicio de build empaqueta con **orden fijo** de entradas, **fechas fijas**, **propietario fijo** y, si comprime, sin guardar la hora en la cabecera. Dos construcciones del mismo commit con las mismas dependencias (por eso `npm ci`, que respeta el archivo de bloqueo) dan la misma huella. Si no la dieran, la fábrica lo trataría como una alerta: es la prueba de que algo del build no es reproducible.

Esto es lo que guarda el plano de control por cada release de `sitio-clinica` (la entidad `Release` del capítulo 2, más su huella):

| Release | Commit | Huella | Misión |
|---|---|---|---|
| `r-0001` | `a41c9e7` | `sha256:3f9a7c21e0b4` | M-0001 (create) |
| `r-0002` | `5d8a162` | `sha256:8c15d9e4a720` | M-0002 (update) |
| `r-0003` | `e9b20d4` | `sha256:51e0a7b3c96d` | M-0003 (fix) |
| `r-0004` | `7c3f518` | `sha256:d204f68b1e3a` | M-0004 (dependency-update) |

Tres usos de la huella sostienen todo lo que viene:

1. **Integridad.** Antes de publicar, el motor recalcula la huella de lo que va a desplegar y la compara con la guardada. Si un disco se corrompe o alguien editó un archivo a mano, no coincide y la publicación se detiene.
2. **Identidad entre entornos.** Staging y producción deben servir la *misma* huella. Si no coinciden, no son «lo mismo probado y publicado»: son dos cosas.
3. **Aprobación.** La aprobación de producción de Lucía (capítulo 13) está atada a la huella, no al nombre.

*Diagrama: **De la carpeta construida a la huella.** A la izquierda, la carpeta `dist/` con sus archivos. Un empaquetado con orden, fechas y propietario fijos produce un archivo `.tar`; la función SHA-256 lo convierte en la huella `3f9a7c21e0b4…`. A la derecha, el mismo paquete aparece dos veces, en staging y en producción, con la huella igual; abajo, un cambio de un byte produce una huella totalmente distinta (`b04e…`). Debajo de la figura, tres controles: integridad, identidad entre entornos y aprobación.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/15-releases-y-rollback.html#15-diagrama-2))

## Releases inmutables en NGINX y el puntero que cambia de forma atómica

Un **release** (*release*) es una versión publicable de un producto: un commit, su artefacto y un identificador (`r-0001`). La fábrica lo guarda como una **carpeta** en el servidor de publicación y **no la modifica nunca**. Si algo hay que corregir, no se edita `r-0003`: se construye `r-0004`. Esa inmutabilidad es lo que hace confiable todo lo demás: lo que `r-0003` fue ayer es lo que será dentro de un año, y volver a él es volver exactamente a eso.

```
releases/sitio-clinica/
  r-0001/        ← carpetas inmutables, una por release
  r-0002/
  r-0003/
  r-0004/
  staging   ─────►  r-0004     ← punteros: uno por entorno
  actual    ─────►  r-0003
```

Cada entorno tiene un **puntero** (*pointer*): un nombre fijo (`staging`, `actual`) que apunta a la carpeta del release que ese entorno sirve. El servidor web, **NGINX** (*NGINX*, un servidor web de código abierto que también puede actuar como **proxy**, el intermediario que recibe las peticiones y las reenvía a otro servidor), solo conoce el puntero:

```
server {
    listen 8081;                          # staging; producción es otro server
    root /srv/releases/sitio-clinica/staging;
    index index.html;
    location / { try_files $uri $uri/ =404; }
    location /_astro/ {                   # archivos con nombre hash: se pueden guardar para siempre
        add_header Cache-Control "public, max-age=31536000, immutable";
    }
    location ~ \.html$ { add_header Cache-Control "no-cache"; }
}
```

Fíjate en dos detalles. NGINX resuelve la ruta en cada visita, así que **cambiar a dónde apunta el puntero cambia lo que ve el visitante sin reiniciar nada**. Y las dos reglas de caché cuidan la restauración: los archivos de `_astro/` llevan el hash en el nombre y pueden guardarse un año, mientras que el HTML se revalida siempre; así, después de un rollback, el navegador de nadie se queda con el HTML de la versión mala.

En Linux y macOS, el puntero puede ser un **enlace simbólico** (*symbolic link*): un archivo que es una referencia a otra ruta. Cambiarlo de forma **atómica** (*atomic*), de modo que nadie vea un estado intermedio, tiene un truco. `ln -sfn` borra el enlace y lo crea de nuevo en dos pasos, y en medio hay un instante sin sitio. La forma correcta es crear el enlace nuevo con otro nombre y **renombrarlo encima** del anterior, porque el renombrado (`rename(2)`, una llamada del sistema operativo) es una sola operación indivisible:

```
# Linux
ln -s r-0003 actual.nuevo
mv -T actual.nuevo actual
```

En macOS el `mv` de BSD no tiene `-T`, pero la idea es la misma: crear el enlace con otro nombre y renombrarlo encima.

En Windows los enlaces simbólicos exigen permisos especiales (una alternativa son las uniones de directorio, *junctions*). Otra opción es un archivo de puntero (`actual.txt` con el nombre del release) que se reemplaza con la misma operación atómica del sistema, `os.replace` en Python; pero eso solo sirve si **un servidor propio lee el archivo**, como el de la práctica: NGINX no interpreta un archivo de texto como puntero y necesita un enlace simbólico o una unión de directorio. La práctica de este capítulo usa el archivo de puntero porque funciona igual en los tres sistemas.

*Diagrama: **El puntero antes y después de restaurar.** A la izquierda, el estado antes: cuatro carpetas de release y el puntero `actual` apuntando a `r-0004` (en rojo, el release defectuoso). A la derecha, después: las mismas cuatro carpetas, sin cambios, y `actual` apuntando a `r-0003`. Entre los dos paneles, el cambio ocurre en dos pasos: crear `actual.nuevo` y renombrarlo sobre `actual`. Los visitantes ven un instante con el release anterior y el siguiente instante con el nuevo; nunca un instante sin sitio.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/15-releases-y-rollback.html#15-diagrama-3))

## Promover el mismo artefacto de staging a producción

El **despliegue** (*deployment*) es el acto de poner un release en un entorno. La plataforma lo registra con la entidad `Deployment`: qué release, en qué entorno, en qué estado y cuál era el release anterior. Los estados son cinco: `pending` (pedido, todavía no empezó), `deploying` (copiando y verificando), `healthy` (sirviendo y con las pruebas de humo en verde), `failed` (algo falló; si fue justo después de cambiar el puntero, el motor ya devolvió el entorno al release anterior, y este despliegue se queda en `failed`) y `rolled_back` (una persona autorizó restaurar otro release, como en M-0005).

La **promoción** (*promotion*) es el despliegue en un entorno de lo que ya estuvo en el anterior. En `sitio-clinica`, promover es llevar a producción lo que se aprobó en staging. Su regla más importante es una que parece obvia y se viola con frecuencia: **no se vuelve a construir**. El motor no ejecuta otra vez `astro build` para producción ni vuelve a pedirle nada a un agente. Hace esto:

1. Verifica que el release esté `healthy` en staging, con la huella que Lucía aprobó.
2. Verifica que el entorno no esté bloqueado por otra promoción (última sección).
3. Copia el artefacto a `releases/sitio-clinica/` si no está ya (lo está: es la misma carpeta que staging usa) y comprueba su huella.
4. Cambia el puntero `actual` de forma atómica a esa carpeta. El despliegue pasa de `pending` a `deploying`.
5. Corre las pruebas de humo contra producción. Si pasan, el despliegue es `healthy`; si no, `failed` y se devuelve el puntero al release anterior (ver más abajo).
6. Guarda el `Deployment` con el campo **release anterior**: el que `actual` apuntaba antes. Ese campo es lo que hace trivial el rollback.

Dos razones de peso para no reconstruir. Una: el compilador de hoy no tiene por qué dar lo mismo que el de la semana pasada (una dependencia con un rango flexible, una versión de Node distinta) y puede cambiar algo en producción que nadie vio en staging. Otra: cada construcción nueva es una ocasión más de que algo falle sin que haya cambiado nada en el código. Promover el mismo artefacto convierte «lo que probamos» y «lo que publicamos» en una sola cosa, verificada por su huella.

*Diagrama: **Los estados de un despliegue.** Cinco cajas: `pending`, `deploying`, `healthy`, `failed` y `rolled_back`. `pending` pasa a `deploying` cuando el motor empieza; de `deploying` se sale a `healthy` si las pruebas de humo pasan o a `failed` si no. `failed` es un estado final: una nota junto a él recuerda que el retroceso automático devuelve el puntero al release anterior, pero el despliegue se queda en `failed`. Una flecha de `healthy` a `rolled_back` marca el único camino a ese estado: el rollback pedido por una misión, con autorización humana. Los estados finales no vuelven a `pending`: un nuevo despliegue es otro registro.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/15-releases-y-rollback.html#15-diagrama-4))

## Pruebas de humo después de publicar

Una **prueba de humo** (*smoke test*) es una comprobación muy corta, de segundos, que responde una sola pregunta: «¿el sitio, tal como quedó publicado, está en pie?». El nombre viene de la electrónica: encender un aparato nuevo y ver si sale humo. No pretende encontrar defectos sutiles; las puertas del capítulo 14 ya lo hicieron antes. Su trabajo es descubrir que la **publicación misma** falló, aunque todo lo anterior estuviera bien.

Las de `sitio-clinica` son cinco comprobaciones, agrupadas en tres puntos, contra la URL del entorno recién cambiado:

1. `/` responde 200 y su título contiene «Clínica Ejemplo».
2. `/servicios/`, `/horarios/` y `/contacto/` responden 200.
3. `/version.txt` contiene el commit del release esperado (`a41c9e7` para `r-0001`).

La tercera es la más importante y la menos obvia: demuestra **qué release se está sirviendo**. Sin ella, un puntero que apunta a la carpeta equivocada, o una caché que sigue entregando la versión vieja, pasaría las otras cuatro comprobaciones con la versión equivocada. Las pruebas reintentan unas pocas veces con una espera corta, porque un cambio de puntero puede tardar un instante en verse, y tienen un tiempo máximo total de unos segundos.

Si fallan **justo después de cambiar el puntero**, el motor devuelve el puntero al release anterior, el despliegue queda `failed` y el entorno vuelve a lo que era (`healthy` con el release de antes), y la misión avisa a una persona. Es una decisión de diseño de este curso: revertir un cambio que el propio motor acaba de hacer, hacia un release que estaba sano un instante antes, no necesita una autorización nueva porque restaura un estado que ya estaba aprobado. Distinto es el rollback de la sección siguiente, que decide una persona o una misión, no un reflejo.

Una prueba de humo tiene un límite que conviene decir en voz alta: **responde si el sitio está arriba, no si funciona bien**. En la próxima sección verás un release que pasa las cinco pruebas y tiene el menú roto en el teléfono. Por eso las pruebas de humo son la última red, no la única.

## Rollback: elegir un release verificado, autorizar y cambiar el puntero

El jueves 18 de marzo de 2027 a las 11:05 el motor promovió `r-0004` a producción: M-0004 era la actualización menor de Astro que abrió **Renovate** (*Renovate*, un bot de código abierto que propone solicitudes de integración para actualizar dependencias; el PR #12). Pasó la suite completa, las puertas del capítulo 14, la revisión de QA y las cinco pruebas de humo. A las 11:40, un paciente que usa la clínica desde el teléfono le avisa a Joaquín Ferrer que **el menú no abre**. La actualización cambió algo en el script del menú; a 1280 px de ancho todo funciona, y la suite probaba solo ese ancho. El sitio está arriba y no funciona.

Joaquín se lo cuenta a Gaspar Rebolledo, que lanza la misión **M-0005**, de tipo `rollback`. El workflow es corto y **determinista**: no llama a ningún agente generador de código.

1. **Elegir un release verificado.** Un release es *verificado* (*verified*) si estuvo `healthy` en producción y no fue retirado. La fábrica lista candidatos y propone el anterior inmediato, `r-0003`. Elegir uno más antiguo exige una razón escrita: `r-0002` tenía el enlace roto `/servicios/control`, que M-0003 corrigió, y `r-0001` no tiene la sección de Vacunación. Un rollback que arregla un problema y reintroduce dos más no ayuda. (¿Cómo se coló ese enlace en `r-0002` si hay una puerta de enlaces? La puerta corrió contra un staging que conservaba un `/servicios/control` viejo, de una build anterior; el artefacto de producción se armó limpio y ahí la página no existía. La lección: construir siempre desde cero, sin reutilizar carpetas de una build anterior.)
2. **Autorizar.** El rollback a producción es una acción sobre producción: necesita una persona. Lucía Paredes autoriza a las 11:47, con la huella del release de destino (`sha256:51e0a7b3c96d`) en la aprobación.
3. **Cambiar el puntero.** El motor comprueba la huella de `releases/sitio-clinica/r-0003/` y mueve `actual` de `r-0004` a `r-0003`, de forma atómica (11:48). **No se regenera nada: no hay agente, no hay modelo, no hay build.** El costo de la misión es cero dólares.
4. **Pruebas de humo.** Las mismas cinco, contra producción, con `/version.txt` esperando el commit de `r-0003`, `e9b20d4` (11:49).
5. **Registrar.** El despliegue de `r-0004` queda `rolled_back`; se crea un despliegue de `r-0003` en `healthy`, con `r-0004` como release anterior; `r-0004` se marca como retirado (no se puede volver a promover sin una aprobación nueva); la misión pasa a `succeeded`.

*Diagrama: **La misión M-0005 minuto a minuto.** Una línea de tiempo del 18-3-2027 con seis momentos: 11:05 se promueve `r-0004`; 11:40 el aviso del paciente; 11:42 se crea M-0005; 11:47 Lucía autoriza con la huella de `r-0003`; 11:48 el puntero pasa a `r-0003`; 11:49 las pruebas de humo pasan. Dos barras debajo: la exposición del problema (43 minutos, de las 11:05 a las 11:48) y el tiempo de recuperación desde que se detectó (8 minutos, de las 11:40 a las 11:48).* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/15-releases-y-rollback.html#15-diagrama-5))

Fíjate en las cifras de esa mañana: el defecto estuvo expuesto 43 minutos y la recuperación, desde que se supo, tomó 8. Esa segunda cifra, el **tiempo de recuperación** (*time to restore*, que DORA renombró «tiempo de recuperación de un despliegue fallido», *failed deployment recovery time*), es una de las métricas de la fábrica del capítulo 21. Lo que la hizo corta no fue la rapidez de nadie: fue el diseño. Sin releases inmutables ni puntero, habría que reconstruir una versión anterior (con el riesgo de que no salga igual) o pedirle a un agente que deshaga un cambio (con el riesgo de que deshaga otra cosa). Con ellos, restaurar es mover una referencia hacia algo que ya existe y ya se probó.

Después del rollback, la fábrica cierra el ciclo. El incidente deja una incidencia con la evidencia (la captura del menú, el diff de `r-0004`), que alimenta una misión de tipo `fix` para arreglar el menú *y* un cambio en las puertas: la prueba de navegación del capítulo 14 pasa a probar el menú también a 390 px. Un rollback apaga el incendio; la lección va a las puertas.

Un límite honesto: restaurar es fácil porque un sitio estático **no guarda datos**. En un producto con base de datos (`citas-clinica`, capítulo 23) volver a una versión anterior del código puede chocar con una migración ya aplicada, y entonces el rollback necesita su propio plan. Aquí no hay ese problema, y por eso la Static Web Factory es la primera línea.

> **Laboratorio interactivo: Publica tres releases, rompe el cuarto y restaura: mira el puntero y lo que ve el visitante**
>
> Publica los releases r-0001 a r-0004 con el botón. El cuarto trae el menú roto en el teléfono, pero las pruebas de humo pasan. Después autoriza y restaura: elige a qué release volver y mira qué pasa en el puntero, en las carpetas, en los despliegues y en lo que ven un visitante de escritorio y uno de teléfono. Prueba también volver a `r-0002` o a `r-0001`.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/15-releases-y-rollback.html#15-lab-1

### Práctica (en la terminal): Simula releases inmutables con carpetas y un puntero, y restaura uno

Vas a construir, con Python y solo carpetas, el mismo mecanismo de la fábrica: releases que no se modifican, un puntero que se reemplaza de forma atómica, una verificación de huella y un servidor que lee el puntero en cada visita. Funciona igual en Windows, macOS y Linux. No necesita instalar nada más que Python 3. En macOS y Linux escribe `python3` donde el texto dice `python`.

```
cd ~
mkdir fabrica-practicas
cd fabrica-practicas
mkdir cap15
cd cap15
```

Crea `liberar.py` con este contenido. Las dos últimas líneas del manejador (`If-Modified-Since` y `Cache-Control: no-store`) cuentan más abajo, en «Qué observar»:

```
# liberar.py: releases inmutables y un puntero que cambia de forma atómica
import hashlib, http.server, os, sys, time
from pathlib import Path

RAIZ = Path("releases") / "sitio-clinica"
PUNTERO = RAIZ / "actual.txt"
PUERTO = 8082

def huella(carpeta):
    h = hashlib.sha256()
    for ruta in sorted(p for p in carpeta.rglob("*") if p.is_file() and p.name != "HUELLA"):
        h.update(ruta.relative_to(carpeta).as_posix().encode() + b"\0" + ruta.read_bytes() + b"\0")
    return h.hexdigest()

def anotar(texto):
    with open(RAIZ / "historial.log", "a", encoding="utf-8") as f:
        f.write(time.strftime("%H:%M:%S ") + texto + "\n")
    print(texto)

def publicar(nombre, titulo):
    carpeta = RAIZ / nombre
    if carpeta.exists():
        sys.exit(f"{nombre} ya existe: un release es inmutable, publica uno nuevo")
    carpeta.mkdir(parents=True)
    (carpeta / "index.html").write_text(
        f"<!doctype html><meta charset=utf-8><title>Clínica Ejemplo</title>"
        f"<h1>Clínica Ejemplo</h1><p>{titulo}</p><p>Release {nombre}</p>\n", encoding="utf-8")
    (carpeta / "HUELLA").write_text(huella(carpeta), encoding="utf-8")
    anotar(f"publicado {nombre}  sha256:{huella(carpeta)[:12]}")

def mover_puntero(nombre, motivo):
    carpeta = RAIZ / nombre
    if not carpeta.exists():
        sys.exit(f"no existe {nombre}")
    if huella(carpeta) != (carpeta / "HUELLA").read_text(encoding="utf-8"):
        sys.exit(f"{nombre} no coincide con su huella: no se publica")
    anterior = PUNTERO.read_text(encoding="utf-8").strip() if PUNTERO.exists() else "(ninguno)"
    nuevo = RAIZ / "actual.nuevo"
    nuevo.write_text(nombre, encoding="utf-8")
    os.replace(nuevo, PUNTERO)          # un solo paso atómico: nunca hay un instante sin puntero
    anotar(f"{motivo}: actual {anterior} -> {nombre}")

def estado():
    actual = PUNTERO.read_text(encoding="utf-8").strip() if PUNTERO.exists() else "(ninguno)"
    print("actual =", actual)
    for c in sorted(p for p in RAIZ.iterdir() if p.is_dir()):
        print(" ", c.name, "sha256:" + (c / "HUELLA").read_text(encoding="utf-8")[:12], "<- actual" if c.name == actual else "")

class Manejador(http.server.SimpleHTTPRequestHandler):
    def do_GET(self):
        self.directory = str(RAIZ / PUNTERO.read_text(encoding="utf-8").strip())   # el puntero se lee en cada visita
        if "If-Modified-Since" in self.headers:
            del self.headers["If-Modified-Since"]    # sin respuestas 304: tras un rollback el archivo puede ser más viejo
        super().do_GET()

    def end_headers(self):
        self.send_header("Cache-Control", "no-store")   # que el navegador no guarde la página
        super().end_headers()

if __name__ == "__main__":
    orden = sys.argv[1] if len(sys.argv) > 1 else ""
    if orden == "publicar":
        publicar(sys.argv[2], sys.argv[3])
    elif orden == "promover":
        mover_puntero(sys.argv[2], "promoción")
    elif orden == "restaurar":
        mover_puntero(sys.argv[2], "rollback")
    elif orden == "estado":
        estado()
    elif orden == "servir":
        print(f"sirviendo el puntero actual en http://127.0.0.1:{PUERTO}  (Ctrl+C para detener)")
        http.server.ThreadingHTTPServer(("127.0.0.1", PUERTO), Manejador).serve_forever()
    else:
        sys.exit("uso: publicar <r-NNNN> <texto> | promover <r-NNNN> | restaurar <r-NNNN> | estado | servir")
```

Publica y promueve los cuatro releases, y deja el servidor corriendo (si el puerto 8082 está ocupado, cambia `PUERTO` en el archivo):

```
python liberar.py publicar r-0001 "Sitio inicial"
python liberar.py promover r-0001
python liberar.py publicar r-0002 "Agrega Vacunación"
python liberar.py promover r-0002
python liberar.py publicar r-0003 "Corrige el enlace"
python liberar.py promover r-0003
python liberar.py publicar r-0004 "Actualiza Astro"
python liberar.py promover r-0004
python liberar.py servir
```

Abre `http://127.0.0.1:8082/` en el navegador. En **otra** terminal, desde la misma carpeta, restaura y recarga la página:

```
python liberar.py restaurar r-0003
python liberar.py estado
```

1. Recarga el navegador después de `restaurar`: la página dice `Release r-0003`, sin reiniciar el servidor. Si quieres ver la cabecera, `curl -i http://127.0.0.1:8082/` muestra `Cache-Control: no-store`.
2. Intenta publicar otra vez `r-0001`: el programa se niega, un release es inmutable.
3. Edita `releases/sitio-clinica/r-0002/index.html` con un editor, guarda y ejecuta `python liberar.py restaurar r-0002`. Mira el mensaje.
4. Lee `releases/sitio-clinica/historial.log`: es el registro de lo ocurrido, con la hora de cada cambio de puntero.
5. Detén el servidor con Ctrl+C.

**Qué observar:** restaurar fue una sola línea y no creó, copió ni regeneró nada: movió una referencia hacia una carpeta que ya existía. La comprobación de la huella (paso 3) detiene la publicación de un release alterado, igual que lo haría el motor. Esta versión no prueba lo que prueba el motor real (el campo `release anterior`, las pruebas de humo, la autorización de una persona), pero conserva las dos propiedades que lo hacen posible: carpetas que no cambian y un puntero que se reemplaza de una vez.

Sobre las dos líneas que agregamos al servidor: la primera versión de este manejador, sin ellas, tenía un fallo que se ve justo en el rollback. El navegador, al recargar, pregunta «¿cambió desde la fecha que tengo?» (cabecera `If-Modified-Since`), y el servidor de Python compara con la fecha del archivo. El `index.html` de `r-0003` es **más viejo** que el de `r-0004`, así que respondía `304 Not Modified` y el navegador seguía mostrando `r-0004`, en contra de lo que acabas de aprender. Quitar esa cabecera y enviar `Cache-Control: no-store` obliga a leer el archivo de verdad. NGINX no tiene este problema con la configuración de arriba: su comportamiento por defecto (`if_modified_since exact`) solo responde 304 si la fecha coincide exactamente.

## Serializar las promociones por entorno

Falta un caso, el más traicionero. Dos misiones terminan casi al mismo tiempo sobre el mismo producto: una quiere promover `r-0005` y la otra `r-0006`, que se construyó a partir de `r-0005`. Si ambas leen que `actual` es `r-0004` y ambas escriben su puntero, gana la que escribe última, y **puede ganar la vieja**: la producción termina sirviendo `r-0005` encima de `r-0006` sin que nadie lo decidiera. Es una **condición de carrera** (*race condition*).

Dos reglas, que usan juntas, la eliminan:

- **Un solo promotor por entorno.** Las promociones y los rollbacks de un mismo producto y entorno se ejecutan **de una en una**, en cola. En la fábrica, el workflow de promoción tiene un identificador determinista por producto y entorno (`promocion-sitio-clinica-production`) y recibe las solicitudes como señales, que Temporal procesa en orden (capítulo 11). Quien llega segundo espera.
- **Compara y cambia** (*compare-and-swap*). Cada solicitud lleva el release que cree que está activo: «promueve `r-0006` **si** `actual` sigue siendo `r-0005`». Si en el momento de actuar `actual` ya es otro, la solicitud falla de forma explícita y la misión revalida sobre la base nueva (el tema del capítulo 17). Nunca se pisa en silencio.

*Diagrama: **Dos promociones a la vez, sin y con serialización.** Dos carriles de tiempo. En el de arriba, sin serialización: la misión A y la B leen `actual = r-0004`; B escribe `r-0006` y después A escribe `r-0005`; producción termina en `r-0005` y se pierde el cambio de B. En el de abajo, con serialización y compara-y-cambia: B entra primero, `actual` pasa a `r-0006`; A espera, comprueba que `actual` ya no es `r-0004` y falla con un mensaje en vez de pisar.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/15-releases-y-rollback.html#15-diagrama-6))

> **Un caso real.** Un operador de sitios con cientos de páginas desplegaba copiando archivos nuevos encima de los viejos. Un viernes, una copia se interrumpió a la mitad: durante once minutos el sitio sirvió páginas nuevas con estilos viejos. Para restaurar, tuvieron que reconstruir la versión anterior desde Git, y el resultado no coincidía con lo que había estado en producción porque una dependencia había cambiado de versión entre tanto. Pasaron a releases en carpetas separadas y un puntero. La primera vez que lo usaron para volver atrás, tardó lo que tarda un comando.

> **En la práctica.** Los equipos que adoptan este modelo suelen conservar los últimos diez o veinte releases y borrar los demás con una tarea periódica. La política importa más de lo que parece: borrar un release que es el destino de un rollback futuro, o cuyo `Deployment` aparece como «release anterior» de otro, deja un puntero colgando. La retención se calcula desde el registro de despliegues, no desde las fechas de las carpetas.

**Releases inmutables y rollback por puntero.** Cada versión es una carpeta que nunca cambia y se identifica por su huella; la versión activa es un puntero que se mueve de una vez; promover es mover el puntero de un entorno al mismo release que ya pasó por el anterior, y restaurar es moverlo hacia atrás con una autorización. La línea de sitios estáticos queda completa: se crea, se verifica, se publica y se restaura. En la parte siguiente la fábrica deja de esperar pedidos y empieza a cuidar lo que ya publicó.

### Pruébate

- **¿Por qué un release no se edita nunca después de publicado?**
  Respuesta: Porque su valor es que sea exactamente lo que fue: restaurarlo funciona solo si la carpeta es idéntica a la que se probó y se aprobó. Una corrección es un release nuevo.
- **¿Para qué sirve la huella de un artefacto además de darle nombre?**
  Respuesta: Para comprobar la integridad antes de publicar, para asegurar que staging y producción sirven lo mismo y para atar la aprobación a un contenido exacto.
- **¿Por qué no se usa `ln -sfn` para cambiar el puntero y se prefiere crear un enlace nuevo y renombrarlo?**
  Respuesta: Porque `ln -sfn` borra y vuelve a crear el enlace en dos pasos y hay un instante sin sitio; el renombrado es una operación atómica del sistema operativo.
- **¿Por qué la promoción no vuelve a construir el sitio?**
  Respuesta: Porque lo probado en staging y lo publicado deben ser el mismo artefacto, verificado por su huella; un segundo build podría producir algo distinto sin que nadie lo vea.
- **¿Qué demuestra `/version.txt` en las pruebas de humo y qué no pueden demostrar las pruebas de humo?**
  Respuesta: Demuestra qué release se está sirviendo realmente. Las pruebas de humo no demuestran que el sitio funcione bien: solo que está arriba y es el esperado.
- **En M-0005, ¿por qué el costo fue de cero dólares y no se regeneró código?**
  Respuesta: Porque el rollback es un workflow determinista que mueve el puntero a un release ya existente y verificado; no interviene ningún agente ni modelo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una función hash criptográfica, qué propiedades debe tener y por qué se recomienda SHA-256 y no MD5?
   Pista: busca «cryptographic hash function collision resistance».
2. ¿Qué es una llamada al sistema (*syscall*) como `rename(2)` y por qué se garantiza que es atómica dentro de un mismo sistema de archivos?
3. ¿Qué diferencia hay entre un enlace simbólico y un enlace duro, y por qué Windows restringe los simbólicos?
4. ¿Cómo funcionan las cabeceras `Cache-Control` y qué significan `no-cache`, `max-age` e `immutable`?
   Pista: busca «MDN Cache-Control».
5. ¿Qué hace la directiva `try_files` de NGINX y por qué la configuración del capítulo termina con `=404`?
   Pista: busca «nginx try_files».
6. ¿Qué diferencia hay entre despliegue azul-verde (*blue-green*) y el cambio de puntero de este capítulo?
   Pista: busca «blue green deployment».

### Para saber más

- [Gitea Actions: visión general](https://docs.gitea.com/usage/actions/overview) · documentación, en inglés
- [Gitea: el Gitea Runner (antes act_runner)](https://docs.gitea.com/usage/actions/act-runner) · documentación, en inglés
- [NGINX: la directiva root](https://nginx.org/en/docs/http/ngx_http_core_module.html) · documentación, en inglés
- [rename(2): página del manual de Linux](https://man7.org/linux/man-pages/man2/rename.2.html) · referencia, en inglés
- [os.replace en la biblioteca de Python](https://docs.python.org/3/library/os.html) · documentación, en inglés
- [Reproducible Builds: definición](https://reproducible-builds.org/docs/definition/) · documentación, en inglés
