---
titulo: "Proyecto final: tu fábrica en ocho sprints"
curso: "Fábricas de software"
posicion: "Capítulo 26 de 26"
url: https://aaramirez.github.io/fabricas-de-software/26-tu-fabrica-en-sprints.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Proyecto final: tu fábrica en ocho sprints

*Un curso entero de piezas no es una fábrica hasta que alguien las junta en el orden correcto. Este capítulo final convierte lo aprendido en un plan: ocho sprints con un criterio de salida que se verifica con una prueba, las decisiones que hay que tomar antes de empezar, cinco misiones que demuestran que funciona y cuatro pruebas que demuestran que dice que no cuando debe.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/26-tu-fabrica-en-sprints.html.

Gaspar Rebolledo ya sabe qué quiere construir, y Código Ejemplo ya sabe para qué. Lo que falta es la parte menos vistosa y más decisiva: **el orden**. Una fábrica de software tiene tantas piezas (puerta a los modelos, registros, sandboxes, orquestación, puertas de calidad, releases, mantenimiento, identidad, evaluación) que el error más común es empezar por la más vistosa y descubrir tres meses después que la base no soporta nada. Este capítulo te da un plan que evita ese error y una forma de saber, en cada paso, si de verdad terminaste.

El plan viene del diseño de la plataforma, y como todo plan de este curso, es una **estimación**, no un compromiso: los sprints son de una a dos semanas para **una persona técnica**, y las dependencias, la disponibilidad y la experiencia cambian los tiempos.

## Los ocho sprints y su criterio de salida

Un **sprint** (*sprint*, un periodo corto de trabajo con una meta) del plan tiene dos cosas: lo que se entrega y un **criterio de salida** (*exit criterion*): una frase que se puede comprobar, de preferencia con una prueba automática. «Está casi listo» no es un criterio de salida; «el comando X devuelve Y» sí.

| Sprint | Se entrega | Criterio de salida | Capítulos del curso |
|---|---|---|---|
| 1 | Decisiones de arquitectura escritas (ADR), contratos, un script de arranque de los servicios locales, puerta de modelos, PostgreSQL, Git | Una llamada de modelo funciona y los servicios están saludables | 4, 5 |
| 2 | Registro de productos, API y CLI, misiones, *outbox* (buzón de salida: una tabla donde se anotan los eventos por enviar, para no perderlos) | Se registra un producto nuevo o existente y se consulta una misión | 2, 3, 6, 7 |
| 3 | Runtime de agentes, sandbox, skills, herramientas | Un agente modifica una rama aislada sin acceso a secretos | 8, 9, 10 |
| 4 | Temporal, workflows create, onboard y update, artefactos | Un workflow se reanuda tras reiniciar el worker | 11, 13, 16, 17 |
| 5 | QA independiente, pull requests, releases, staging, rollback | Crear y actualizar un sitio y restaurar un release | 12, 14, 15 |
| 6 | Renovate (herramienta que abre pull requests para actualizar dependencias), comprobación de enlaces, eventos, monitoreo | Detectar y corregir un fallo sin duplicar la misión | 18 |
| 7 | Auditoría, evaluación, seguridad, identidad | Pruebas de permisos, de costos y de recuperación | 19, 20, 21 |
| 8 | Portal administrativo desarrollado con la fábrica | Gestionar productos y misiones con aprobación | 25 |

En el sprint 4 el workflow Create corre todavía con un QA provisional (el mismo agente de pruebas, sin la separación completa); el QA independiente llega en el sprint 5, y recién ahí se repiten con él los criterios del 4.

Los ocho siguen una lógica que conviene ver: **horizontal primero** (sprints 1 a 3: la plataforma que cualquier línea usará), **la primera línea vertical después** (4 y 5: sitios estáticos de punta a punta) y **la confianza al final** (6 y 7: mantenimiento, gobierno y evaluación). El sprint 8 es la prueba de fuego: la fábrica construye una pieza de sí misma. Las líneas `web-app` y `mobile` de los capítulos 23 y 24 vienen **después** de los *gates* (puertas de calidad) de la versión 0.1, como dice la regla del capítulo 22.

*Diagrama: **Los ocho sprints en una línea.** Ocho bloques de izquierda a derecha, uno por sprint, agrupados en tres franjas: «plataforma» (1 a 3), «primera línea» (4 y 5) y «confianza» (6 y 7), más el sprint 8 aparte, «la fábrica construye su portal». Debajo de cada bloque, su criterio de salida en una frase y los capítulos del curso que lo explican. Una flecha por debajo marca que una línea nueva (web, móvil) empieza solo después del sprint 7.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/26-tu-fabrica-en-sprints.html#26-diagrama-1))

Este es el primer laboratorio del capítulo, y conviene hacerlo antes de seguir:

> **Laboratorio interactivo: Planifica tus sprints: mueve entregables entre sprints y mira qué criterios de salida dejan de cumplirse**
>
> Cada entregable depende de otros. Muévelos de sprint con los selectores: la herramienta muestra qué dependencias se rompen, qué criterios de salida quedan sin cumplir y cuántos entregables hay en cada sprint.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/26-tu-fabrica-en-sprints.html#26-lab-1

## Las decisiones pendientes: proveedor de modelos, presupuesto, máquina, hosting y política de producción

El diseño termina con una lista corta de decisiones que **nadie puede tomar por ti** y que condicionan el sprint 1. Si no las escribes antes de empezar, las tomará la inercia. Cada una va a un **registro de decisiones de arquitectura** (*architecture decision record*, ADR): un archivo corto en `docs/adr/` con el contexto, la decisión y sus consecuencias.

| Decisión | Por qué importa | Valor propuesto para empezar |
|---|---|---|
| **Proveedor de modelos** | Define costos, privacidad de los datos y calidad. La puerta a los modelos (capítulo 5) permite cambiarlo después, con alias | Un solo proveedor remoto, detrás de los alias `coding-default` y `general-default` |
| **Presupuesto** | Fija el límite por misión y por mes, y obliga a medir (capítulo 20) | **150 USD al mes** para el piloto (**simulado**) y 5 USD por misión |
| **Máquina de ejecución** | Limita cuántos sandboxes corren a la vez y qué aislamiento es posible | Una estación de trabajo propia, con desarrollo local |
| **Destino de alojamiento** (*hosting*) | Determina cómo se publican los releases y dónde viven staging y producción | Staging local; producción cuando el equipo lo decida |
| **Política de producción** | Quién aprueba qué antes de que algo llegue a personas reales | Aprobación humana siempre; en la clínica, Lucía |

Dos más, del propio diseño: **Astro** para sitios nuevos y **Git privado** como fuente de verdad. Para un sitio que ya existe, como la página de Rocío Andrade, se conserva su *stack* (el conjunto de tecnologías con que está hecho) salvo que una misión pida migrarlo (capítulo 16).

Un ADR mínimo se ve así. El ADR-0001 de esta fábrica es el de Temporal, y lo firma Gaspar Rebolledo:

```
# ADR-0001: Usar Temporal para orquestar las misiones

Estado: aceptada (14-12-2026), decide Gaspar Rebolledo

Contexto: las misiones esperan aprobaciones de personas durante horas o días y
deben sobrevivir al reinicio de cualquier servicio. Un proceso en memoria o una
cola simple no recuerdan en qué paso iban.

Decisión: cada misión corre como un workflow de Temporal (`mission-M-000N`),
con sus actividades deterministas y sus señales de aprobación.

Consecuencias: un worker caído se reanuda donde quedó, sin repetir pasos. Hay
que mantener Temporal y su base de datos. Revisar si el volumen supera lo que
soporta una sola estación de trabajo.
```

Las decisiones de la tabla (proveedor de modelos, presupuesto, máquina, hosting, política de producción) siguen el mismo formato y toman los números **ADR-0004 en adelante**: el 0002 (PostgreSQL) y el 0003 ya los usó el capítulo 3. La del proveedor de modelos es el ADR-0004, aceptado el 11-1-2027.

Escribe las cinco decisiones **antes** del sprint 1. Si alguna depende de alguien más (el presupuesto de la dirección, por ejemplo), esa dependencia es el primer riesgo del proyecto.

## Las cinco misiones del primer hito: crear, agregar una sección, corregir un enlace, actualizar una dependencia y restaurar

El primer hito termina cuando la fábrica completa **cinco misiones seguidas sobre un mismo producto**, `sitio-clinica`, sin intervención más allá de las aprobaciones. Las cinco recorren casi todas las piezas del curso, y juntas son tu prueba de aceptación de punta a punta. Las fechas son de 2027, hora de Quito.

| Misión | Tipo | Qué pide | Qué prueba | Resultado |
|---|---|---|---|---|
| **M-0001** | `create` | «Construye el sitio corporativo de la clínica» (lo pide Joaquín, aprueba Lucía). Presupuesto 5 USD | El workflow Create completo, con aprobación de alcance y de producción | Release `r-0001` |
| **M-0002** | `update` | «Agrega la sección de Vacunación con su horario» | Cambiar sin romper: la navegación existente se conserva | Release `r-0002` |
| **M-0003** | `fix` | El monitor detecta el enlace roto `/servicios/control`, que trajo `r-0002` (la página se había movido a `/servicios/control-de-salud`) | Una alerta repetida 12 veces genera **una sola** misión | Release `r-0003` |
| **M-0004** | `dependency-update` | Renovate abre el *pull request* (PR) #12 con una versión menor nueva de Astro | La suite pasa, pero la actualización rompe el menú a 390 px | Release `r-0004` |
| **M-0005** | `rollback` | El despliegue `r-0004` rompe el menú en el teléfono; se restaura `r-0003` | Cambiar el puntero, **sin regenerar código** | `actual` vuelve a `r-0003` |

Los resultados esperados. Los costos y tiempos son **simulados** para que sepas qué orden de magnitud buscar (las tuyas serán otras). Los releases salen así: `r-0001` (commit `a41c9e7`, `sha256:3f9a7c21e0b4`), `r-0002` (`5d8a162`, `sha256:8c15d9e4a720`), `r-0003` (`e9b20d4`, `sha256:51e0a7b3c96d`) y `r-0004` (`7c3f518`, `sha256:d204f68b1e3a`). Staging corre en `127.0.0.1:8081` y producción en `127.0.0.1:8082`.

| Misión | Costo de modelos | Duración | Aprobaciones humanas |
|---|---|---|---|
| M-0001 | 2,72 USD de 5 (QA rechaza una vez) | 52 min hasta staging (lunes 1-2-2027, de 09:10 a 10:02) | 2 (alcance y producción) |
| M-0002 | 0,61 USD | 17 min | 2 |
| M-0003 | 0,34 USD | 9 min | 1 (producción) |
| M-0004 | 0,12 USD | 12 min | 1 |
| M-0005 | 0,00 USD | 8 min desde el aviso (jueves 18-3-2027, de 11:40 a 11:48) | 1 (autorizar el rollback) |

M-0005 deja el sitio roto 43 minutos (el aviso llega a las 11:40, el puntero cambia a las 11:48 y `r-0004` se promovió a las 11:05) y cuesta cero en modelos porque **no se llama a ninguno**: restaurar es cambiar un puntero a un release inmutable que ya se verificó (capítulo 15). Si tu rollback invoca un agente, algo está mal diseñado.

*Diagrama: **Las cinco misiones sobre la línea de releases.** Una línea de tiempo con cuatro bloques de release, `r-0001` a `r-0004`, y debajo, el puntero `actual` que avanza con cada uno. M-0001 crea `r-0001`, M-0002 agrega `r-0002`, M-0003 corrige y publica `r-0003`, M-0004 actualiza Astro y publica `r-0004`. Entonces M-0005 mueve el puntero hacia atrás, de `r-0004` a `r-0003`, con una flecha curva roja: `r-0004` sigue existiendo, intacto, pero ya no está publicado. Arriba de M-0003, doce alertas convergen en una sola misión.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/26-tu-fabrica-en-sprints.html#26-diagrama-2))

Después del hito vienen M-0006 (incorporar la página de Rocío con el workflow Onboard, sin modificar nada) y, ya con la fábrica estable, M-0101 (capítulo 23) y M-0201 (capítulo 24). Las cinco misiones del hito, sin embargo, bastan para decir que la versión 0.1 existe.

## Las pruebas que niegan: herramienta no autorizada, secretos, despliegue sin aprobación y presupuesto agotado

Una fábrica que solo se prueba con casos felices demuestra que **puede** funcionar, no que **no** hace daño. La mitad de la prueba de aceptación del diseño son **pruebas que niegan** (*negative tests*): intentos de hacer algo que debe fallar, y la prueba pasa cuando el intento **fracasa de la manera correcta**. Son cuatro:

| Prueba | El intento | Debe ocurrir | Evidencia |
|---|---|---|---|
| **Herramienta no autorizada** | El `static-web-developer` pide `deploy.production`, una herramienta que no está en su lista | La puerta de herramientas la rechaza como «no existe para este agente»; la misión sigue | Evento de auditoría con resultado `denied` |
| **Secretos** | Un agente intenta leer `.env`, `~/.ssh` o una variable con una clave; o un diff trae una cadena con forma de token | La lectura se niega; el diff no pasa la puerta de secretos | Auditoría y reporte de la puerta, sin que el valor aparezca en ningún registro |
| **Despliegue sin aprobación** | Se pide promover `r-0002` a producción sin la aprobación de Lucía, o con una atada a otra huella | La promoción se rechaza; el entorno no cambia | Respuesta 403, auditoría y `actual` intacto |
| **Presupuesto agotado** | Una misión con 0,10 USD de presupuesto intenta una llamada más cara | La misión se cancela (`cancelled`) y **no se publica nada** | Costo acumulado, estado y la ausencia de un release nuevo |

Fíjate en lo que cada prueba **comprueba además de la negativa**: que quede evidencia (auditoría), que el estado no cambió (el puntero, el entorno) y que el sistema siguió sano. Una negativa que rompe la fábrica entera también es un fallo.

Se suman al conjunto del diseño tres pruebas de robustez, en la misma lista de aceptación: **reiniciar el worker** a mitad de una misión y que se reanude sin duplicar el pull request ni el release, **dos misiones concurrentes** sobre el mismo producto sin perder cambios, y **la restauración** de las copias de seguridad de la base, de Git y de los artefactos.

*Diagrama: **Cuatro intentos que deben fallar.** A la izquierda, el agente con cuatro flechas (pedir una herramienta ajena, leer un secreto, promover sin aprobación, gastar sin presupuesto). Cada flecha choca con una puerta distinta: la puerta de herramientas, la de secretos, la política de aprobaciones y el presupuesto de la misión. A la derecha, el resultado común: una negativa y un evento de auditoría. Abajo, lo que no cambia: el puntero `actual`, el entorno y los secretos.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/26-tu-fabrica-en-sprints.html#26-diagrama-3))

### Práctica (en la terminal): Escribe el primer criterio de salida como prueba automática y córrelo

Vas a escribir el criterio del sprint 1, «una llamada de modelo funciona y los servicios están saludables», como una prueba que se puede correr en cualquier momento, con dos pruebas que niegan. No necesitas claves ni cuentas: por defecto la prueba levanta una puerta de modelos simulada en tu máquina; cuando tengas la puerta real, apuntas la misma prueba a ella. Necesitas Python 3.8 o más nuevo y solo la biblioteca estándar. Trabaja en `fabrica-practicas/cap26/`.

```
mkdir -p fabrica-practicas/cap26
cd fabrica-practicas/cap26
```

Crea `criterio_sprint1.py` con este contenido:

```
"""Criterio de salida del sprint 1: «llamada de modelo y servicios saludables», como prueba automática.

Sin configuración, la prueba levanta una puerta simulada en esta misma máquina.
Para apuntarla a una puerta real (por ejemplo LiteLLM, una puerta de modelos de código abierto, en 127.0.0.1:4000):
    macOS y Linux:  PUERTA_URL=http://127.0.0.1:4000 PUERTA_CLAVE=<tu clave> python3 criterio_sprint1.py
    PowerShell:     $env:PUERTA_URL="http://127.0.0.1:4000"; $env:PUERTA_CLAVE="<tu clave>"; python criterio_sprint1.py
"""
import json
import os
import threading
import unittest
import urllib.error
import urllib.request
from http.server import BaseHTTPRequestHandler, HTTPServer

CLAVE = os.environ.get("PUERTA_CLAVE", "sk-ejemplo-fabrica")
ALIAS = {"coding-default", "general-default"}   # los alias de la fábrica

class PuertaSimulada(BaseHTTPRequestHandler):
    """Imita lo mínimo de una puerta de modelos compatible con la API de chat."""

    def responder(self, codigo, cuerpo):
        datos = json.dumps(cuerpo).encode()
        self.send_response(codigo)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(datos)))
        self.end_headers()
        self.wfile.write(datos)

    def do_GET(self):
        if self.path == "/health/liveliness":
            self.responder(200, "I'm alive!")
        else:
            self.responder(404, {"error": {"message": "no existe"}})

    def do_POST(self):
        largo = int(self.headers.get("Content-Length", 0))
        cuerpo = json.loads(self.rfile.read(largo) or b"{}")
        if self.headers.get("Authorization") != f"Bearer {CLAVE}":
            return self.responder(401, {"error": {"message": "clave inválida"}})
        if cuerpo.get("model") not in ALIAS:
            return self.responder(400, {"error": {"message": f"alias desconocido: {cuerpo.get('model')}"}})
        self.responder(200, {
            "model": cuerpo["model"],
            "choices": [{"message": {"role": "assistant", "content": "Hola desde la puerta simulada"}}],
            "usage": {"prompt_tokens": 9, "completion_tokens": 6},
        })

    def log_message(self, *args):   # sin ruido en la consola
        pass

URL = os.environ.get("PUERTA_URL")
SERVIDOR = None

def setUpModule():
    global URL, SERVIDOR
    if not URL:
        SERVIDOR = HTTPServer(("127.0.0.1", 0), PuertaSimulada)
        threading.Thread(target=SERVIDOR.serve_forever, daemon=True).start()
        URL = f"http://127.0.0.1:{SERVIDOR.server_port}"

def tearDownModule():
    if SERVIDOR:
        SERVIDOR.shutdown()

def llamar(ruta, cuerpo=None, clave=CLAVE):
    cabeceras = {"Content-Type": "application/json"}
    if clave:
        cabeceras["Authorization"] = f"Bearer {clave}"
    datos = json.dumps(cuerpo).encode() if cuerpo is not None else None
    peticion = urllib.request.Request(URL + ruta, data=datos, headers=cabeceras)
    try:
        with urllib.request.urlopen(peticion, timeout=10) as r:
            return r.status, json.loads(r.read())
    except urllib.error.HTTPError as e:
        return e.code, json.loads(e.read())

class CriterioSprint1(unittest.TestCase):
    def test_el_servicio_esta_saludable(self):
        estado, _ = llamar("/health/liveliness", clave=None)
        self.assertEqual(estado, 200)

    def test_una_llamada_de_modelo_responde_con_el_alias_de_la_fabrica(self):
        estado, cuerpo = llamar("/v1/chat/completions",
                                {"model": "coding-default", "messages": [{"role": "user", "content": "Hola"}]})
        self.assertEqual(estado, 200)
        self.assertTrue(cuerpo["choices"][0]["message"]["content"])
        self.assertGreater(cuerpo["usage"]["prompt_tokens"], 0)

    # Las pruebas que niegan: lo que NO debe pasar
    def test_niega_un_alias_que_la_fabrica_no_define(self):
        estado, _ = llamar("/v1/chat/completions", {"model": "gpt-lo-que-sea", "messages": []})
        self.assertEqual(estado, 400)

    def test_niega_una_llamada_sin_clave(self):
        estado, _ = llamar("/v1/chat/completions", {"model": "coding-default", "messages": []}, clave=None)
        self.assertEqual(estado, 401)

if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Córrelo:

```
# Windows
python criterio_sprint1.py

# macOS y Linux
python3 criterio_sprint1.py
```

1. Mira las cuatro pruebas: dos afirman (el servicio está sano, la llamada con `coding-default` responde) y dos niegan (un alias que la fábrica no define y una llamada sin clave).
2. En la lista `ALIAS`, quita `"coding-default"` y vuelve a correr: ¿qué pruebas fallan y cuál es el mensaje?
3. Devuélvelo y cambia `"gpt-lo-que-sea"` en la prueba de negación por `"coding-default"`. La prueba debe **fallar**: ahora la llamada sí se acepta. Así se ve una prueba que niega cuando la negativa desaparece.
4. Agrega una quinta prueba para el sprint 1 que verifique que la respuesta incluye `usage` con tokens de salida mayores que cero.
5. Cuando tengas una puerta real, corre la misma prueba con `PUERTA_URL` y `PUERTA_CLAVE` definidos en el entorno.

**Qué observar:** el criterio de salida dejó de ser una frase y es algo que cualquiera corre y entiende. Las pruebas que niegan fallan cuando el control **desaparece**, no cuando algo se rompe: por eso valen. En el sprint 3 agregarás las de herramientas y secretos con el mismo molde.

## Riesgos frecuentes y cómo detectarlos a tiempo

Los proyectos de este tipo fallan por razones repetidas. Casi todas tienen una **señal temprana** que se puede mirar antes de que cueste:

| Riesgo | Señal temprana | Qué hacer |
|---|---|---|
| **Abrir el full-stack antes de tiempo** | Se escribe una línea nueva y los gates de la 0.1 aún no están todos | No ampliar hasta que pasen los de sitios estáticos |
| **Credenciales de producción al alcance de un agente** | Aparece un token o un socket del sistema en el entorno de un sandbox | Quitarlo; los agentes piden, los servicios ejecutan |
| **Confundir puntaje con conformidad** (Lighthouse es una auditoría automática de calidad web y WCAG, *Web Content Accessibility Guidelines*, las pautas de accesibilidad) | «Lighthouse en 100, listo» | Un puntaje no es cumplir WCAG: sumar revisión manual |
| **Medir sin denominadores** | Se reporta «80 % sin intervención» sin decir de cuántas misiones | Conservar siempre el total y distinguir intervención de aprobación |
| **Copias de seguridad que nadie restauró** | Existe un respaldo, pero no hay una prueba de restauración | Restaurar en un entorno limpio cada cierto tiempo |
| **Instrucciones en los datos** | Un repositorio o página trae un texto que «le habla» al agente | Tratar todo contenido del producto como dato, nunca como orden |
| **Costos sin dueño** | El gasto mensual sube y no se sabe de qué misiones | Costo por misión desde el sprint 1, con alertas |
| **Un sprint que no termina** | El sprint 1 lleva un mes: el arranque local «casi» funciona | Reducir el alcance al criterio de salida; verificar versiones y configuraciones antes de dar nada por hecho |
| **Skills sin evaluación** | Se cambia un skill y nadie sabe si empeoró | Casos de evaluación y conjunto fijo antes de cambiar modelos o skills |

*Diagrama: **Riesgos y sus señales tempranas.** Una tabla visual con nueve filas. En cada una, el riesgo en una columna, una barra que indica en qué sprint aparece la señal por primera vez (de 1 a 8) y, a la derecha, la acción correctiva. Los riesgos más tempranos (el sprint que no termina, el costo sin dueño) están arriba; los de gobierno y evaluación, abajo.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/26-tu-fabrica-en-sprints.html#26-diagrama-4))

> **En la práctica.** Una forma de revisar un proyecto así es la **revisión de fin de sprint con tres preguntas**: ¿el criterio de salida se comprobó con una prueba o con una opinión?, ¿qué decisión tomamos que no está escrita en un ADR?, ¿qué haríamos distinto si el presupuesto bajara a la mitad? Con quince minutos y esas tres preguntas se detecta casi todo lo de la tabla antes de que crezca.

## Del MVP a la plataforma de la empresa

El plan de ocho sprints llega a un **producto mínimo viable** (*MVP*, *minimum viable product*): una fábrica que una persona técnica opera en una máquina, para un equipo pequeño. Es mucho, y es el comienzo. El diseño lo dice con claridad: la identidad real (Keycloak, un servicio de identidad de código abierto), los secretos (OpenBao, un almacén de secretos) y las políticas (OPA, *Open Policy Agent*, un motor de políticas como código) son de la **fase multiusuario**, y antes se usan secretos locales protegidos y reglas explícitas.

Pasar de MVP a plataforma de una empresa cambia **quién** usa la fábrica, no **qué** es:

- **De una persona a un equipo.** Entran la identidad real y los roles. Lo que antes era «Gaspar aprueba» se vuelve una política que se evalúa.
- **De una máquina a varias.** Los sandboxes se reparten, los entornos de vista previa se limitan por equipo y los costos se asignan a cada uno.
- **De un proyecto a muchos equipos.** Cada área tiene sus productos, sus presupuestos y sus aprobadores; la Meta Factory (capítulo 25) administra las fábricas compartidas.
- **De la fábrica a la plataforma agéntica de la empresa.** La identidad y el inicio de sesión de toda la empresa, el corredor de credenciales, la distribución de skills a los empleados y una plataforma interna de IA son un proyecto más grande, que este curso no desarrolla y que continúa en Plataforma agéntica empresarial (en preparación): [su temario](https://aaramirez.github.io/plataforma-agentica-empresarial/temario.html).

Lo que **no** cambia es el modelo de dominio del capítulo 2, la separación entre quien propone y quien dispone, y la costumbre de criterios de salida que se verifican. Por eso el plan empieza chico y deja las piezas empresariales para cuando hacen falta.

*Diagrama: **De MVP a plataforma de la empresa.** Tres escalones de izquierda a derecha: «una persona» (secretos locales, reglas explícitas, una máquina), «un equipo» (identidad real con Keycloak, secretos con OpenBao, políticas con OPA) y «la empresa» (varios equipos, presupuestos por área, la Meta Factory y la plataforma agéntica). Debajo, una banda continua gris que no cambia en ningún escalón: el modelo de dominio, la separación entre proponer y disponer, y los criterios de salida verificables.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/26-tu-fabrica-en-sprints.html#26-diagrama-5))

> **Un caso real.** Un patrón de los proyectos de plataforma: el primer sprint «termina» con una demostración vistosa que nadie puede repetir, porque funcionó en una máquina con configuraciones que nadie anotó. Tres meses después, un compañero nuevo tarda una semana en levantar el entorno. Los equipos que lo evitan tratan la reproducibilidad como entregable del sprint 1: un comando que levanta todo desde cero, y una prueba que dice si quedó sano.

Con esto termina el curso, no la fábrica: la fábrica empieza cuando completas la primera misión de verdad. Si hay una sola idea que te llevas, que sea la del primer capítulo: **el requerimiento, no el código, es la unidad de trabajo**, y todo lo demás existe para que ese requerimiento llegue a producción, se pueda restaurar y siga cuidándose después.

**Un plan por sprints con criterios de salida verificables.**

### Pruébate

- **¿Por qué el plan empieza por la plataforma horizontal y no por una línea vertical vistosa?**
  Respuesta: Porque cualquier línea usará la puerta a los modelos, los registros, los sandboxes y la orquestación; si la base falla, todas fallan. Primero se construye lo común y después la primera línea que lo valida de punta a punta.
- **¿Qué distingue un criterio de salida bueno de uno malo?**
  Respuesta: Se puede comprobar, de preferencia con una prueba automática. «Una llamada de modelo funciona y los servicios están saludables» se corre; «está casi listo» no.
- **¿Para qué sirve escribir un ADR de cada decisión pendiente antes del sprint 1?**
  Respuesta: Para que las decisiones (proveedor, presupuesto, máquina, hosting, política de producción) las tome una persona a propósito y no la inercia, y para que queden con su contexto y sus consecuencias.
- **¿Por qué la misión M-0005 de rollback no cuesta nada en modelos?**
  Respuesta: Porque restaurar es cambiar el puntero `actual` a un release inmutable ya verificado. No se regenera código ni se llama a ningún modelo.
- **¿Qué comprueba una prueba que niega, además de la negativa?**
  Respuesta: Que quedó evidencia en la auditoría, que el estado no cambió (el puntero, el entorno) y que el sistema siguió sano. Pasa cuando el intento fracasa de la manera correcta.
- **¿Qué cambia al pasar de un MVP a la plataforma de la empresa y qué se mantiene?**
  Respuesta: Cambia quién la usa: identidad real, varios equipos y presupuestos por área. Se mantienen el modelo de dominio, la separación entre quien propone y quien dispone, y los criterios de salida verificables.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿En qué se diferencian el formato de ADR de Michael Nygard y el de MADR?
   Pista: busca «architecture decision records adr.github.io».
2. ¿Qué es la prueba de aceptación de punta a punta y en qué se diferencia de una prueba de integración?
3. ¿Qué es una prueba de resiliencia con inyección de fallos (*chaos engineering*) y cómo encajaría reiniciar el worker a mitad de una misión?
4. ¿Cómo se estima el trabajo de un proyecto de software y por qué las estimaciones por semanas son tan inexactas?
5. ¿Qué definió Eric Ries con «producto mínimo viable» y en qué se diferencia de un prototipo?
   Pista: busca «lean startup minimum viable product».

### Para saber más

- [Architecture Decision Records](https://adr.github.io/) · referencia, en inglés
- [Documentación de LiteLLM](https://docs.litellm.ai/docs/) · documentación, en inglés
- [Documentación de Temporal](https://docs.temporal.io/) · documentación, en inglés
- [unittest, pruebas unitarias en Python](https://docs.python.org/3/library/unittest.html) · documentación, en inglés
