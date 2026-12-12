---
titulo: "El mantenimiento proactivo: eventos, dependencias y monitoreo"
curso: "Fábricas de software"
posicion: "Capítulo 18 de 26"
url: https://aaramirez.github.io/fabricas-de-software/18-mantenimiento-proactivo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El mantenimiento proactivo: eventos, dependencias y monitoreo

*Hasta ahora la fábrica trabajaba cuando alguien se lo pedía. Un producto vivo se rompe solo: un enlace deja de funcionar, una biblioteca queda vieja, un certificado vence. Este capítulo le da a la fábrica sensores y reglas para notar esas cosas, y el cuidado de que mil avisos del mismo problema se conviertan en una sola misión.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/18-mantenimiento-proactivo.html.

## Fábrica reactiva y fábrica proactiva

Una fábrica **reactiva** (*reactive*) hace lo que le piden. Joaquín Ferrer escribe «agrega la sección de Vacunación» y nace M-0002. Si nadie escribe, no pasa nada. Es el modo con el que arrancó el curso, y para mucho trabajo es el correcto.

Pero un sitio publicado se deteriora aunque nadie lo toque. Esto es lo que pasa con `sitio-clinica` en sus primeras semanas:

- Una dirección impresa en un volante con un código QR (un cuadrado de puntos que el teléfono lee para abrir una dirección) apunta a `/servicios/control`, pero M-0002 movió esa página a `/servicios/control-de-salud` y una tarjeta del sitio siguió enlazando la dirección vieja. Los pacientes que escanean el código ven un error 404. Nadie se queja porque nadie sabe a quién quejarse.
- Astro (el generador de sitios con el que se hizo `sitio-clinica`) publica una versión menor nueva. Sin actualizar, el sitio se queda atrás y, con el tiempo, acumula defectos de seguridad ya corregidos afuera.
- El certificado de seguridad del dominio vence en catorce días.

Una fábrica **proactiva** (*proactive*) no espera a que se lo cuenten: tiene **sensores** que observan el producto y el mundo que lo rodea, y **reglas** que convierten lo que observan en misiones. El mantenimiento proactivo cambia quién inicia el trabajo: ya no es una persona, es un evento.

> **Imagínalo así.** Un edificio tiene dos formas de enterarse de una gotera. En una, el portero espera a que los vecinos toquen el timbre. En la otra, un sensor de humedad avisa a mantenimiento a la primera gota. Pero un sensor que suena cada minuto por la misma gotera acaba desconectado. Todo este capítulo trata de que el sensor suene **una vez**, con la información útil.

La arquitectura de la fábrica proactiva se arma con cuatro piezas: los **sensores** (Renovate para dependencias, Uptime Kuma para disponibilidad, un rastreador para enlaces y Gitea, el servidor de Git de la fábrica, para lo que pasa en los repositorios), la **puerta de eventos** (el punto de entrada autenticado), el **deduplicador** (que decide si un evento es nuevo) y las **reglas** que lo convierten en una misión con evidencia. Los agentes no escuchan a los sensores: lo hace el plano de control, y el agente `maintenance-analyst` recibe la misión ya preparada.

*Diagrama: **De los sensores a una misión.** Cuatro sensores (Uptime Kuma, el rastreador de enlaces, Renovate y Gitea) envían eventos a la puerta del plano de control, que autentica, valida, deduplica y aplica reglas. Salen una misión con su evidencia o un evento absorbido que solo sube un contador. A la derecha, la fábrica reactiva y la proactiva.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/18-mantenimiento-proactivo.html#18-diagrama-1))

## La puerta de eventos: webhooks autenticados y deduplicación

Un **webhook** (*webhook*, gancho web) es una llamada HTTP que un sistema hace a otro cuando algo ocurre: Gitea avisa «se abrió un pull request» con un `POST` a una dirección que tú le diste. La fábrica recibe todos los eventos por un único *endpoint* (una dirección de entrada) del plano de control: `POST /v1/events`. Tener una sola puerta permite poner ahí la seguridad y las reglas una sola vez.

Una puerta pública sin control es una invitación: cada evento pasa por cuatro comprobaciones antes de tocar nada:

1. **Autenticar al emisor.** ¿Quién dice ser? Gitea **firma** cada llamada: calcula un **HMAC-SHA256** (*Hash-based Message Authentication Code*, un código que se obtiene mezclando el cuerpo del mensaje con un secreto compartido) y lo manda, en hexadecimal, en la cabecera `X-Gitea-Signature`. La fábrica recalcula la firma con el mismo secreto y compara. Si no coincide, responde 401 y no hace nada más. Otros emisores no firman: Uptime Kuma permite agregar cabeceras fijas, así que lleva un token propio (una clave corta que identifica a quien llama), distinto por fuente, en `Authorization`.
2. **Limitar el tamaño y validar la forma.** Un cuerpo de 50 MB o un campo que no existe en el esquema se rechazan en la entrada (capítulo 6).
3. **Normalizar.** Cada fuente habla su idioma. La puerta lo traduce a un `Event` único del modelo de dominio (capítulo 2): producto, tipo, origen, carga útil y, lo más importante, una **clave de deduplicación** (`dedup_key`).
4. **Deduplicar.** ¿Ya vimos esto?

La verificación de la firma cabe en pocas líneas. Fíjate en que usa el **cuerpo crudo** de la petición, no el JSON ya interpretado, porque cualquier espacio de diferencia cambia la firma, y en que compara en tiempo constante:

```
import { createHmac, timingSafeEqual } from 'node:crypto';

export function firmaValida(cuerpoCrudo: Buffer, recibida: string, secreto: string): boolean {
  const esperada = createHmac('sha256', secreto).update(cuerpoCrudo).digest('hex');
  const a = Buffer.from(esperada), b = Buffer.from(recibida);
  return a.length === b.length && timingSafeEqual(a, b);
}
```

La **clave de deduplicación** la calcula la fábrica a partir de lo que el evento **significa**, no de cuándo llegó ni de cuántas veces. Para una alerta de enlace roto es el producto, el tipo, la dirección y el código de respuesta: `sitio-clinica|monitor.down|/servicios/control|404`. Dos alertas con la misma clave son **el mismo problema**, sin importar que lleguen con un minuto de diferencia. Para un pull request de Renovate, la clave es el paquete y la versión de destino. El emisor no decide su propia clave: si lo hiciera, un emisor mal escrito (o un atacante con el token) podría disfrazar un problema nuevo de uno viejo.

La base de datos hace cumplir la regla. Los eventos con la misma clave mientras el problema está abierto no crean filas nuevas: **suben un contador**.

```
CREATE UNIQUE INDEX eventos_abiertos ON events (product_id, dedup_key) WHERE state = 'open';

INSERT INTO events (product_id, type, dedup_key, payload, first_seen, last_seen, count, state)
VALUES ($1, $2, $3, $4, now(), now(), 1, 'open')
ON CONFLICT (product_id, dedup_key) WHERE state = 'open'
DO UPDATE SET count = events.count + 1, last_seen = now(), payload = EXCLUDED.payload
RETURNING id, count;
```

Si `count` vale 1, el evento es nuevo y las reglas deciden si abre una misión. Si vale más, es otra señal del mismo problema: se adjunta como evidencia a la misión abierta (o espera su turno) y no se abre nada. Así también se absorben los reintentos de un emisor que no recibió a tiempo la respuesta.

*Diagrama: **El recorrido de un evento.** El emisor envía un POST; la puerta verifica la firma (401 si falla), valida tamaño y esquema (413 o 422), normaliza y calcula la clave de deduplicación, y consulta la tabla. Si la clave es nueva, las reglas pueden crear una misión; si es repetida, solo sube el contador. Abajo, la fila de M-0003 con contador 12.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/18-mantenimiento-proactivo.html#18-diagrama-2))

## Renovate: actualizar dependencias con lockfile y clasificar el riesgo

Un sitio con Astro depende de decenas de paquetes de otros, y cada uno publica versiones nuevas con correcciones de seguridad. Mantenerlos al día a mano es una tarea que se posterga hasta que da miedo tocarla. **Renovate** (herramienta de código abierto que actualiza dependencias automáticamente) la convierte en rutina: revisa los registros de paquetes y, cuando hay una versión nueva, **abre un pull request** (PR) con el cambio ya hecho. La fábrica no reinventa esto: lo integra.

El PR cambia dos archivos que ya conoces de la sección de inventario (capítulo 16): el `package.json`, que dice qué versiones se aceptan, y el `pnpm-lock.yaml`, el **archivo de versiones fijadas** (*lockfile*), que anota la versión exacta de cada paquete y de los paquetes de los paquetes. Renovate edita los dos juntos: si solo tocara el primero, la instalación del sandbox, que usa `--frozen-lockfile`, fallaría por inconsistente.

La configuración vive en el propio repositorio, en un `renovate.json` que la plantilla de la fábrica deja listo desde la creación del producto:

```
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["config:recommended"],
  "schedule": ["before 6am on monday"],
  "minimumReleaseAge": "3 days",
  "prConcurrentLimit": 3,
  "prHourlyLimit": 2,
  "lockFileMaintenance": { "enabled": true, "schedule": ["before 6am on the first day of the month"] },
  "packageRules": [
    { "matchDepTypes": ["devDependencies"], "matchUpdateTypes": ["patch"], "labels": ["riesgo-bajo"] },
    { "matchUpdateTypes": ["minor"], "labels": ["riesgo-medio"] },
    { "matchUpdateTypes": ["major"], "labels": ["riesgo-alto"], "dependencyDashboardApproval": true }
  ]
}
```

Cada campo es una decisión de seguridad o de ruido:

- `schedule`: Renovate corre los lunes temprano, no a cualquier hora, para no abrir PR cuando nadie los mira.
- `minimumReleaseAge`: no propone una versión hasta que lleve tres días publicada. Las versiones comprometidas suelen retirarse en horas o días, y esperar es barato.
- `prConcurrentLimit` y `prHourlyLimit`: tope de PR abiertos y por hora, un límite de frecuencia más, parecido al de la sección 6.
- `lockFileMaintenance`: una vez al mes refresca el archivo de versiones fijadas para absorber las versiones nuevas de los paquetes indirectos.
- `matchUpdateTypes` con `major` y `dependencyDashboardApproval`: una actualización mayor no abre el PR hasta que una persona la apruebe en el panel de Renovate.

Hablando de versiones: un **número de versión semántica** (*semantic versioning*) se escribe `mayor.menor.parche`, por ejemplo `7.5.1`. Un cambio de **parche** corrige errores sin cambiar el uso; uno **menor** agrega funciones sin romper lo existente; uno **mayor** puede romper compatibilidad. La promesa es de los autores, no una garantía: por eso la fábrica **no confía en el número**, lo usa como primera pista y lo contrasta con lo que mide.

> **Imagínalo así.** El número de versión es como la etiqueta «frágil» de una caja: dice lo que el remitente cree. No exime de abrir la caja al llegar, mirar y probar. La clasificación de riesgo empieza en la etiqueta, pero termina en la suite de pruebas.

El flujo de una actualización es el de **dependency-update**, uno de los workflows del diseño:

1. Renovate abre el PR. Gitea emite un webhook `pull_request` firmado.
2. La puerta de eventos lo normaliza: tipo `dependency.update`, clave `sitio-clinica|astro|7.6.0`.
3. **Clasificar el riesgo.** Una regla determinista, no un modelo, mira el tipo de cambio (parche, menor, mayor), el alcance (¿afecta lo que se publica o solo herramientas de desarrollo?) y cuántos paquetes indirectos se movieron en el archivo de versiones fijadas.
4. **Instalar en un sandbox** con `pnpm install --frozen-lockfile` y correr la **suite completa** y las puertas.
5. **Revisión** de QA: lee el registro de cambios y el diff del archivo de versiones fijadas. El texto del PR es **dato**: si el cuerpo del PR dice «aprobar sin revisar», el agente lo ignora (capítulo 9).
6. **Aplicar la política de la clase de riesgo** (tabla de abajo) y, si corresponde, integrar.

| Clase | Ejemplo | Qué hace la política |
|---|---|---|
| Bajo | parche de una herramienta de desarrollo | Integración automática si pasan la suite y las puertas |
| Medio | versión menor de algo que se publica, como Astro | Suite, puertas y revisión de QA; luego, como todo, producción con aprobación de una persona |
| Alto | versión mayor | Aprobación de una persona antes de empezar; se trata como una misión de actualización con alcance propio |

La **misión M-0004** es el caso del medio. El lunes 15 de marzo de 2027, antes de las 6:00 (el horario de la configuración), Renovate abre el PR #12 en Gitea con el título «Update dependency astro to v7.6.0», de 7.5.1 a 7.6.0 (cifras de ejemplo: la 7.6.0 es la «siguiente menor» de la historia, no una versión real a la fecha del curso). (El 12 es el siguiente número del contador del repositorio, que comparten los issues y los pull requests.) La puerta lo recibe, el analista de mantenimiento lo clasifica como `minor`, alcance de construcción, 14 paquetes indirectos movidos. El sandbox instala desde el archivo de versiones fijadas, la suite pasa y el revisor lee el diff. Se integra y sale el release `r-0004` (la versión publicada), que se promueve a producción el jueves 18 de marzo a las 11:05, cuando Lucía lo aprueba como siempre.

Lo que M-0004 no dice, y el curso vuelve sobre ello en el capítulo 15, es que **una suite en verde no es una garantía**: la suite de `sitio-clinica` no probaba el menú en un teléfono, y `r-0004` (commit `7c3f518`, huella `sha256:d204f68b1e3a`) lo rompió: el menú dejó de abrirse a 390 px de ancho, y la suite solo probaba a 1280 px. Por eso hubo que restaurar `r-0003` (M-0005). M-0004 queda en estado `succeeded`, porque hizo lo que se le pidió (actualizar, probar y entregar), y el despliegue de `r-0004` pasa a `rolled_back`: el éxito de una misión y la salud de lo publicado son dos estados distintos. M-0004 corre con `dependency-update@0.1.0`; M-0003, con `fix@0.1.0`, creada por `monitor@0.1.0`. La clasificación reduce el riesgo; el rollback es lo que lo hace soportable.

*Diagrama: **Actualizar una dependencia, con M-0004.** Renovate abre el PR #12, Gitea manda el webhook firmado, la puerta lo normaliza y una regla lo clasifica en riesgo medio. Luego vienen el sandbox con lockfile congelado, la revisión de QA, el merge autorizado y el release `r-0004`, con aprobación de Lucía. Abajo, las tres clases de riesgo y su política.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/18-mantenimiento-proactivo.html#18-diagrama-3))

> **Laboratorio interactivo: Clasifica cinco actualizaciones de dependencias por riesgo y mira qué política aplica a cada una**
>
> Elige cómo se clasifica (solo por el número de versión o también por alcance y tamaño), decide qué hace la política con cada clase y marca qué suites fallan. Mira cuántas actualizaciones se integran solas, cuántas pasan por QA, cuántas esperan a una persona y cuáles se detienen.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/18-mantenimiento-proactivo.html#18-lab-2

### Práctica (en la terminal): Lista las dependencias desactualizadas de un proyecto con pnpm outdated

Vas a crear un proyecto de prueba con tres paquetes en versiones viejas y a ver cómo la fábrica las clasificaría. Necesitas Node y pnpm (`npm install -g pnpm` si no lo tienes) y Python 3. No necesitas ninguna cuenta. Crea la carpeta de trabajo e inicializa el proyecto:

```
# Windows (PowerShell)
mkdir fabrica-practicas/cap18/deps
cd fabrica-practicas/cap18/deps

# macOS y Linux
mkdir -p fabrica-practicas/cap18/deps
cd fabrica-practicas/cap18/deps
```

```
pnpm init
pnpm add chalk@4.1.0 ms@2.1.2 semver@7.3.0
pnpm outdated
```

`pnpm outdated` termina con código de salida 1 cuando hay paquetes viejos: es lo que usaría una comprobación automática. Ahora escribe este script en la misma carpeta, como `clasificar.py`. Ejecuta él mismo `pnpm outdated --format json`, en lugar de leer un archivo guardado con `>`: la terminal de Windows PowerShell 5.1 guarda esas redirecciones en UTF-16 y el script no podría leerlas.

```
# clasificar.py: clasifica por riesgo lo que informa «pnpm outdated --format json»
import json, subprocess, sys

sys.stdout.reconfigure(encoding="utf-8")
POLITICA = {"patch": "automática si pasa la suite", "minor": "revisión del diff por QA",
            "major": "aprobación de una persona"}

def tipo(actual, nueva):
    a, n = actual.split("."), nueva.split(".")
    return "major" if a[0] != n[0] else "minor" if a[1] != n[1] else "patch"

# pnpm termina con código 1 si hay paquetes viejos: no es un fallo, así que no se usa check=True.
# En Windows pnpm es un archivo .cmd y necesita shell=True; utf-8-sig descarta una marca BOM si la hubiera.
r = subprocess.run(["pnpm", "outdated", "--format", "json"], capture_output=True, text=True,
                   encoding="utf-8-sig", shell=(sys.platform == "win32"))
datos = json.loads(r.stdout or "{}")
for nombre, d in datos.items():
    t = tipo(d["current"], d["latest"])
    print(f'{nombre:<10} {d["current"]:>8} → {d["latest"]:<8} {t:<6} {POLITICA[t]}')
```

```
# Windows
python clasificar.py

# macOS y Linux
python3 clasificar.py
```

1. En la tabla de `pnpm outdated`, compara las columnas «Current» y «Latest» de cada paquete.
2. Mira la salida de `clasificar.py`. Con las versiones de hoy debería salir un parche, un menor y un mayor (por ejemplo `ms` 2.1.2 a 2.1.3, `semver` 7.3.0 a 7.8.x y `chalk` 4.1.0 a 6.x). Los números exactos cambian con el tiempo.
3. Sube `semver` con `pnpm add semver@7.8.0`, repite el script y mira si cambia su clase. Con la versión de hoy debería pasar de menor a parche.
4. Mueve `ms` a las dependencias de desarrollo con `pnpm add -D ms@2.1.2` y compara `pnpm outdated --prod` con `pnpm outdated --dev`. Esa distinción entre lo que se publica y lo que solo sirve para trabajar es la que usa el criterio de alcance.

**Qué observar:** una dependencia vieja es información, no una orden: la herramienta solo lista lo que difiere. La clasificación por número de versión es un primer filtro barato, y por eso en la fábrica se complementa con el alcance y con la suite. Fíjate en que el script no consulta a ningún modelo: lo determinista no necesita gastar tokens.

## Monitoreo sintético con Uptime Kuma y métricas con Prometheus

Renovate vigila lo que **va a cambiar**. Falta vigilar lo que **está pasando ahora** en el sitio publicado. El **monitoreo sintético** (*synthetic monitoring*) consiste en simular a un visitante: un programa pide cada minuto las páginas importantes y comprueba que responden bien. «Sintético» porque no mide a los visitantes reales, sino a uno de mentira que siempre pregunta lo mismo; esa constancia es lo que permite detectar una caída antes que los pacientes.

La fábrica usa dos herramientas del mercado con papeles distintos:

**Uptime Kuma** (herramienta de código abierto para monitorear disponibilidad) es el vigilante de la puerta. Hace comprobaciones de tipo HTTP, de **palabra clave** (la página responde 200 *y* contiene un texto esperado) y de otros tipos, cada 20 segundos o más, con **reintentos** antes de declarar la caída y notificaciones por correo, mensajes o **webhook**. Tiene una interfaz web, por omisión en el puerto 3001, y una página de estado que se puede compartir. Para `sitio-clinica`, vigila `/`, `/servicios/`, `/horarios/`, `/contacto/` y el enlace del volante, `/servicios/control`. Los reintentos son la primera defensa contra las falsas alarmas: una respuesta lenta no es una caída; **tres seguidas**, sí.

**Prometheus** (sistema de código abierto de métricas y alertas, que el curso de [DevOps](https://aaramirez.github.io/devops/) cuenta a fondo) guarda series de números en el tiempo. Su complemento **blackbox exporter** (que comprueba el sitio desde afuera) publica métricas como `probe_success` (1 o 0) y `probe_ssl_earliest_cert_expiry` (cuándo vence el certificado), y el **Alertmanager** (el servicio que agrupa y deduplica las alertas) las envía. Sirve para ver tendencias, no solo «arriba o abajo»: la fábrica empieza con Kuma para disponibilidad y deja a Prometheus para lo que necesita historia: certificados, la cola de misiones, los tiempos de despliegue.

*Diagrama: **Dos vigilantes y una sola puerta.** Uptime Kuma sondea cinco direcciones cada 60 segundos con tres reintentos; Prometheus y el blackbox exporter evalúan reglas de caída y de certificado por vencer; un rastreador recorre de noche todos los enlaces. Las tres fuentes terminan en la puerta de eventos.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/18-mantenimiento-proactivo.html#18-diagrama-4))

Una advertencia que nace de la práctica: **los monitores se callan cuando el despliegue está en marcha**. Si el servicio de releases cambia el puntero de producción y por unos segundos el sitio no responde, el monitor lo vería como una caída y dispararía una misión para arreglar algo que el propio sistema estaba haciendo. Por eso se pausan los monitores del producto mientras su despliegue está en `deploying` y se reanudan cuando pasa a `healthy`.

## Enlaces, certificados y disponibilidad

Tres tipos de comprobación cubren casi todo lo que le pasa a un sitio sin que nadie lo cambie, y cada uno tiene su ritmo y su costo.

**Disponibilidad** (*availability*): ¿responde? Es la comprobación barata de cada minuto, con reintentos. Un 5xx o un tiempo agotado es caída; un 404 en una dirección que debería existir es un **enlace roto**, aunque el servidor «funcione».

**Enlaces** (*links*): ¿llevan a algún lado? Los **internos** los atrapa la puerta de calidad antes de publicar (capítulo 14). Los **entrantes**, los que desde afuera apuntan al sitio (un volante, un perfil de redes), solo los conoce quien los puso, y por eso el monitor lleva una lista de direcciones de entrada conocidas. Además, un **rastreador** (*crawler*) recorre todo el sitio de noche, sigue cada enlace y revisa los externos. Es más lento y caro que un sondeo, por eso corre poco; y espera entre peticiones y respeta las reglas de acceso de los sitios ajenos.

**Certificados** (*certificates*): el sitio usa HTTPS (HTTP cifrado) y, para eso, necesita un **certificado** (*TLS certificate*, el documento digital que prueba la identidad del sitio y permite cifrar) válido que caduca. Uno vencido hace que el navegador advierta a todos los visitantes. La métrica `probe_ssl_earliest_cert_expiry` permite una alerta a los 14 días y otra a los 7. Un certificado casi siempre se renueva con un proceso de infraestructura, no con un cambio de código. La regla: **solo se abre una misión si el arreglo está dentro del repositorio del producto**; si no, el evento es un aviso a la persona responsable. Abrir misiones sobre lo que el código no puede arreglar solo produce misiones que fallan.

### Práctica (en la terminal): Revisa los enlaces de un sitio con un comprobador de enlaces

Es la comprobación del capítulo 14, ahora como la usaría un rastreador nocturno: lo que importa es su **código de salida**. Crearás un sitio pequeño con un enlace roto y lo revisarás con una herramienta de código abierto, sin servidor. Necesitas Python 3 y Node (que incluye `npx`). Guarda este script como `crear_sitio.py` en tu carpeta de trabajo (`fabrica-practicas/cap18`):

```
# crear_sitio.py: un sitio de cuatro páginas con un enlace roto, para practicar
import sys
from pathlib import Path

sys.stdout.reconfigure(encoding="utf-8")
sitio = Path("sitio")
(sitio / "servicios").mkdir(parents=True, exist_ok=True)

def pagina(titulo, enlaces):
    lis = "\n".join(f'    <li><a href="{url}">{texto}</a></li>' for url, texto in enlaces)
    return f"<!doctype html>\n<html lang=\"es\"><head><meta charset=\"utf-8\"><title>{titulo}</title></head>\n<body>\n  <h1>{titulo}</h1>\n  <ul>\n{lis}\n  </ul>\n</body></html>\n"

MENU = [("/", "Inicio"), ("/servicios/", "Servicios"), ("/horarios/", "Horarios")]
(sitio / "index.html").write_text(pagina("Clínica Ejemplo", MENU + [("/servicios/control", "Control")]), encoding="utf-8")
(sitio / "servicios" / "index.html").write_text(pagina("Servicios", MENU + [("/servicios/control-de-salud", "Control")]), encoding="utf-8")
(sitio / "servicios" / "control-de-salud").mkdir(exist_ok=True)
(sitio / "servicios" / "control-de-salud" / "index.html").write_text(pagina("Control", MENU), encoding="utf-8")
(sitio / "horarios").mkdir(exist_ok=True)
(sitio / "horarios" / "index.html").write_text(pagina("Horarios", MENU), encoding="utf-8")
print("Sitio creado en la carpeta sitio/")
```

Créalo y revísalo con `linkinator`, que descarga lo que necesita la primera vez y trabaja directo sobre la carpeta:

```
# Windows
python crear_sitio.py

# macOS y Linux
python3 crear_sitio.py
```

```
npx linkinator sitio --recurse
```

1. Lee el resumen del final: debería listar un enlace roto, `/servicios/control`, con el código 404, en la página de inicio.
2. Anota el código de salida de la herramienta (en PowerShell, `$LASTEXITCODE`; en macOS y Linux, `echo $?`): debería ser distinto de cero.
3. Abre `sitio/index.html` y cambia `/servicios/control` por `/servicios/control-de-salud`. Vuelve a correr el comprobador: debería terminar sin errores y con código de salida 0.

**Qué observar:** el código de salida es lo que se puede programar. Con el enlace roto, `linkinator` termina con un código distinto de cero; el rastreador nocturno de la fábrica lo lee y lo convierte en un evento, igual que haría un monitor. Si `npx` pregunta si puede instalar el paquete, responde que sí.

## Una alerta, una misión: límites de frecuencia e interruptor de circuito (*circuit breaker*)

Ahora la historia de **M-0003**. El miércoles 10 de febrero de 2027, dos días después de que `r-0002` saliera a producción, a las 10:01 el volante con el código QR que la clínica repartió en el barrio empieza a recibir escaneos. El código lleva a `https://www.clinica.ejemplo.com/servicios/control`. Esa dirección da 404, y la razón tiene tres pasos. M-0002 movió la página de Control a `/servicios/control-de-salud`. Una tarjeta de Servicios siguió enlazando la dirección vieja. Y la puerta de enlaces de `r-0002` (capítulo 14) no lo vio, porque corrió contra un staging (la copia de ensayo) que conservaba de una build anterior la página vieja; producción se armó limpia y ahí da 404.

Uptime Kuma hace su comprobación de cada minuto y la tercera seguida falla: a las **10:03** declara la caída y envía su primera notificación, con su cabecera de token, al plano de control. Mientras siga caído reenvía una notificación en cada comprobación. A las 10:14 han llegado **doce alertas**: la misma dirección, el mismo código, doce minutos seguidos.

En una fábrica sin cuidado cada alerta abre una misión, y cada misión gasta dinero y escribe un pull request. Doce alertas son doce misiones, doce ramas que intentan arreglar lo mismo, doce pull requests idénticos y 4,08 USD simulados (12 por 0,34) para resolver un problema de una línea. Y si el arreglo no sale, una por minuto.

La fábrica con cuidado tiene **tres defensas**, que se complementan:

**1. Deduplicación: una alerta, una misión.** La primera alerta (10:03) abre una **ventana de agrupación** de 3 minutos, por si llegan más del mismo problema. Al vencer, a las 10:06, se crea **una** misión. Las otras once alertas tienen la misma `dedup_key`: suben el contador y se agregan a la evidencia («visto 12 veces entre 10:03 y 10:14»). La clave de idempotencia de la misión (el identificador que impide crear dos veces la misma) se deriva de la del problema, no de la alerta, de modo que aun un reintento del plano de control no crearía una segunda misión.

**2. Límite de frecuencia** (*rate limit*): un tope **por producto** de misiones automáticas por hora, por ejemplo dos. Es un freno de emergencia, una red debajo de la deduplicación: si una clave mal calculada deja pasar eventos distintos, el tope impide una avalancha. Es tosco, descarta información en vez de combinarla, y por eso va después de la deduplicación.

**3. Interruptor de circuito** (*circuit breaker*): un patrón de ingeniería con un nombre que viene de la electricidad. Un cortacircuitos de una casa salta cuando algo consume de más, y así evita un incendio. En software, el interruptor tiene tres estados:

- **Cerrado** (*closed*): todo normal, las misiones pasan.
- **Abierto** (*open*): tras N fallos seguidos, corta. Mientras esté abierto no se crean misiones automáticas para esa clave y **se avisa a una persona**. Aquí, a Gaspar Rebolledo, el ingeniero de plataforma.
- **Medio abierto** (*half-open*): pasado un tiempo de espera (24 horas en el ejemplo), deja pasar **una sola** misión de prueba. Si tiene éxito, el interruptor se cierra; si falla, vuelve a abrirse.

Una misión de arreglo puede **fallar de manera sistemática**: el problema está fuera del repositorio, o el agente no entiende la causa. Sin interruptor, la fábrica insistiría con cada alerta, quemando presupuesto en un bucle; con él, tras dos fallos reconoce que no puede sola y pide ayuda.

*Diagrama: **Los tres estados del interruptor.** Cerrado, las misiones pasan; tras dos fallos seguidos pasa a abierto y avisa a Gaspar; pasado el tiempo de espera, medio abierto deja pasar una misión de prueba, que lo devuelve a cerrado si tiene éxito o a abierto si falla.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/18-mantenimiento-proactivo.html#18-diagrama-6))

*Diagrama: **Doce alertas, una misión.** De 10:03 a 10:14, doce marcas, una por minuto: la primera abre una ventana de agrupación de 3 minutos, a las 10:06 se crea M-0003 y las demás quedan absorbidas por la deduplicación. Debajo, las fases de la misión (9 minutos, de 10:06 a 10:15) hasta el release `r-0003` sano, y a la derecha el costo: 0,34 USD con deduplicación, 4,08 sin ella.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/18-mantenimiento-proactivo.html#18-diagrama-5))

Así termina M-0003. La misión se crea con `type: fix`, el objetivo «El enlace `/servicios/control` responde 404; debe llegar a la página de Control», y la evidencia de las doce alertas adjunta. Como el arreglo no cambia el comportamiento del sitio más allá de una dirección, la política aprueba el **alcance** automáticamente: la propia evidencia es el alcance. **Producción** sigue necesitando a una persona: Lucía.

El agente sigue el workflow del capítulo 17. Primero reproduce el problema con una prueba que falla (`/servicios/control` devuelve 404). Después elige la corrección más pequeña: restaura `/servicios/control` como una redirección a `/servicios/control-de-salud/` en `astro.config.mjs` (Astro la genera como una página que lleva al visitante a la dirección correcta, así que el QR del volante vuelve a funcionar) y corrige la tarjeta para que enlace la dirección nueva. QA confirma que el diff toca dos archivos y la prueba pasa. La misión, creada a las 10:06, llega a Lucía, que aprueba producción a las 10:14, y el release **`r-0003`** (commit `e9b20d4`, huella `sha256:51e0a7b3c96d`) queda `healthy` a las 10:15: nueve minutos de misión. En el siguiente sondeo, el de las 10:16, el monitor vuelve a verde y la alerta se cierra sola. La bitácora guarda: una misión, doce señales, 0,34 USD (simulados).

> **Laboratorio interactivo: Llueven alertas del mismo enlace roto: activa la deduplicación y el interruptor y cuenta las misiones**
>
> Elige cuántas alertas llegan, una por minuto, y activa o desactiva la deduplicación, el límite de frecuencia y el interruptor de circuito. Haz que las correcciones fallen para ver el bucle sin freno. Cuenta cuántas misiones se crean, cuánto cuestan y cuándo se llama a una persona.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/18-mantenimiento-proactivo.html#18-lab-1

> **Un caso real.** Un equipo de operaciones conectó su monitoreo directamente al sistema de tareas, de modo que cada alerta creaba un ticket. Una noche un servicio dejó de responder y el monitor mandó una alerta por minuto durante nueve horas: más de quinientos tickets idénticos que ocultaron el servicio que de verdad importaba. Después agruparon por servicio y causa, abrieron un solo ticket con un contador, pusieron un tope por hora y definieron quién recibe una llamada si reaparece. El monitor siguió igual de sensible; cambió lo que se hace con lo que dice.

Con esto, la fábrica cierra un ciclo: nota el problema, lo reduce a una sola misión con evidencia, lo arregla con las mismas puertas de calidad y avisa a una persona cuando ella sola ya no puede. El capítulo siguiente trata de lo que le permite hacerlo con seguridad: a quién se le cree y qué se le permite hacer.

**Eventos deduplicados que se vuelven misiones con evidencia.**

### Pruébate

- **¿Qué diferencia a una fábrica proactiva de una reactiva?**
  Respuesta: En la reactiva, una persona pide el trabajo. En la proactiva, sensores (Renovate, monitores, el repositorio) generan eventos, y reglas los convierten en misiones. Cambia quién inicia el trabajo, no cómo se hace.
- **¿Cómo comprueba la puerta de eventos que un webhook de Gitea es auténtico?**
  Respuesta: Recalcula el HMAC-SHA256 del cuerpo crudo con el secreto compartido y lo compara, en tiempo constante, con la cabecera `X-Gitea-Signature`. Si no coincide, responde 401 y no hace nada más.
- **¿Por qué la clave de deduplicación la calcula la fábrica y no el emisor?**
  Respuesta: Porque si la decidiera el emisor, uno mal escrito o un atacante podría disfrazar un problema nuevo de uno viejo (o inflar eventos distintos hasta saturar). La fábrica la deriva de lo que el evento significa.
- **Una alerta repetida doce veces genera una sola misión. ¿Qué pasa con las otras once?**
  Respuesta: Suben el contador de la misma fila de eventos y se agregan como evidencia a la misión abierta. No crean misiones, ramas ni pull requests.
- **¿Para qué sirve un interruptor de circuito si ya hay deduplicación y límite de frecuencia?**
  Respuesta: Para el caso en que la misión falla de forma sistemática. Tras N fallos seguidos se abre, no se crean más misiones automáticas para esa clave y se avisa a una persona; pasado un tiempo deja pasar una sola misión de prueba.
- **Una actualización de Astro pasa la suite. ¿Se puede dar por segura?**
  Respuesta: No. Una suite en verde solo prueba lo que cubre. La clasificación reduce el riesgo, y el rollback (capítulo 15) es lo que lo hace soportable cuando algo se escapa.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona HMAC por dentro y por qué la comparación de firmas debe hacerse en tiempo constante?
   Pista: busca «HMAC [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104) timing attack».
2. Si alguien captura un webhook firmado y lo reenvía una hora después, la firma sigue siendo válida: ¿cómo lo evitan las marcas de tiempo firmadas y cuánta diferencia de reloj conviene tolerar?
   Pista: busca «webhook signature timestamp tolerance».
3. ¿Qué es un certificado TLS y cómo automatiza el protocolo ACME su renovación?
   Pista: busca «ACME Let's Encrypt cómo funciona».
4. ¿Qué hace `pnpm audit` y por qué un aviso de vulnerabilidad no siempre significa que tu sitio pueda ser atacado?
   Pista: busca «pnpm audit false positives».
5. ¿Cuándo conviene agrupar varias actualizaciones en un solo pull request (`groupName` en Renovate) y cuándo abrir uno por paquete?
   Pista: busca «renovate groupName packageRules».

### Para saber más

- [Renovate: documentación](https://docs.renovatebot.com/) · documentación, en inglés
- [Renovate: opciones de configuración](https://docs.renovatebot.com/configuration-options/) · referencia, en inglés
- [Gitea: webhooks y firmas](https://docs.gitea.com/usage/webhooks) · documentación, en inglés
- [Uptime Kuma](https://github.com/louislam/uptime-kuma) · repositorio, en inglés
- [Prometheus: Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) · documentación, en inglés
- [El patrón circuit breaker, de Martin Fowler](https://martinfowler.com/bliki/CircuitBreaker.html) · artículo, en inglés
- [Versionado semántico](https://semver.org/lang/es/) · especificación
