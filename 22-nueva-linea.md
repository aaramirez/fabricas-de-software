---
titulo: "Agregar una línea: sitios con CMS, formularios y APIs"
curso: "Fábricas de software"
posicion: "Capítulo 22 de 26"
url: https://aaramirez.github.io/fabricas-de-software/22-nueva-linea.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Agregar una línea: sitios con CMS, formularios y APIs

*La plataforma ya fabrica sitios estáticos. Joaquín Ferrer quiere ahora editar los precios él mismo y recibir mensajes desde la web, con un formulario que le habla a una API (un servicio al que un programa le manda datos y del que recibe una respuesta). Este capítulo muestra cómo crece una fábrica con un dominio nuevo sin tocar la plataforma: una línea nueva con sus agentes, skills, puertas de calidad y plantillas, la migración de un producto a ella y la regla que impide subir demasiado pronto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/22-nueva-linea.html.

## La escalera de casos de uso: estático, contenido, interactivo, full-stack, empresarial y distribuido

Hasta aquí, la fábrica de Código Ejemplo hace una sola cosa bien: sitios estáticos. `sitio-clinica` está publicado y tiene cinco misiones a cuestas. Un jueves, Joaquín Ferrer escribe a Lucía Paredes: «¿Podemos cambiar nosotros los precios de los servicios sin pedírselo a ustedes cada vez? Y la gente nos pregunta cosas: queremos un formulario de contacto». Dos pedidos, y cada uno trae un problema que la línea de sitios estáticos no tiene.

> **Imagínalo así.** Una fábrica de muebles que hace sillas no se convierte en fábrica de cocinas comprando una sierra más grande. Usa el mismo edificio, la misma electricidad, el mismo almacén y la misma puerta de calidad, pero agrega una **línea**: puestos de trabajo, herramientas, plantillas y controles que solo existen para cocinas. Y no empieza con la cocina más difícil: primero la repisa, luego el mueble con puertas, después la cocina completa.

En la fábrica, esa idea se llama **escalera de casos de uso** (*use-case ladder*). Es una forma de ordenar productos de menor a mayor **superficie de riesgo**: cuánto puede salir mal y cuánto cuesta deshacerlo. El diseño original la plantea en seis peldaños:

| Peldaño | Producto | Qué agrega | Qué puede salir mal |
|---|---|---|---|
| 1. Estático | Sitio corporativo, página personal | HTML, CSS, contenido, diseño, publicación | Un enlace roto, una página fea |
| 2. Contenido | Sitio con un CMS | Una persona edita el contenido sin tocar código | Contenido inválido, permisos de edición demasiado amplios |
| 3. Interactivo | Sitio con formularios y una API pequeña | Validaciones, envío de datos, un servicio mínimo | Datos personales mal tratados, abuso del formulario |
| 4. Full-stack | Aplicación web | Backend, base de datos, autenticación | Datos perdidos o filtrados, migraciones que no se deshacen |
| 5. Empresarial | Sistema con roles y flujos | Roles, integraciones, reglas de negocio | Permisos mal repartidos, integraciones frágiles |
| 6. Distribuido | Servicios que se hablan por eventos | Microservicios, asincronía | Fallas en cadena, estados inconsistentes |

Cada peldaño suma una **clase de riesgo nueva** que los de abajo no tienen. Lo importante para la plataforma es esto: **subir un peldaño no cambia la plataforma**. El modelo de dominio (producto, misión, flujo de trabajo, tarea, release), el plano de control, las puertas de herramientas y de modelos, los sandboxes, la orquestación y los releases son los mismos. Lo que cambia es la **línea**: los agentes, las skills, las puertas de calidad (*gates*) y las plantillas de ese dominio.

*Diagrama: **La escalera y las líneas de producción.** Seis peldaños de abajo hacia arriba. Los peldaños 1 a 3 son sitios hechos con Astro y los atiende la familia `static-web` y `content-web` (la línea de este capítulo); el peldaño 4, `web-app`, es el tema del capítulo 23. Los peldaños 5 y 6 se nombran, pero este curso no los construye. Al costado, la línea de aplicaciones móviles (`mobile`, capítulo 24) no es un peldaño más: es otra dimensión, la plataforma de destino. Bajo toda la escalera, una franja única: la plataforma, que no cambia.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/22-nueva-linea.html#22-diagrama-1))

Los tres productos de Código Ejemplo ya están repartidos en la escalera: `sitio-clinica` y `pagina-rocio` están en el peldaño 1; `citas-clinica` (capítulo 23) estará en el 4. Lo que hace este capítulo es **construir el puente**: los peldaños 2 y 3, para llevar `sitio-clinica` hacia formularios y una API pequeña. Y prepara la línea `web-app` del capítulo 23.

Mira el costo de cada peldaño en piezas. Sube un producto por la escalera y observa qué agentes, skills y puertas de calidad se agregan en cada uno.

> **Laboratorio interactivo: Sube un producto por la escalera y mira qué agentes, skills y gates se agregan en cada peldaño**
>
> Elige el peldaño de destino y mira lo que la línea necesita: agentes, skills, gates y plantillas, con lo nuevo de cada peldaño resaltado. Cuenta cuántas piezas de la plataforma tocas: siempre cero. Después intenta subir al peldaño 4 sin marcar las diez pruebas de aceptación de la versión 0.1 y mira qué responde la fábrica.
>
> Las piezas de los peldaños 1 a 3 son las de este capítulo. Los agentes y skills del peldaño 4 son los de la línea web-app del capítulo 23 (api-contract ya viene del peldaño 3); sus puertas y su plantilla se muestran de forma ilustrativa. Los peldaños 5 y 6 no se construyen en este curso.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/22-nueva-linea.html#22-lab-1

## Sitios con CMS: el contenido lo edita una persona, el código lo mantiene la fábrica

Un **CMS** (*content management system*, sistema de gestión de contenidos) es una herramienta con pantallas para que una persona sin conocimientos técnicos cambie el contenido de un sitio: textos, precios, imágenes. Detrás hay un **esquema de contenido** (*content schema*): una definición de qué campos tiene cada tipo de contenido. Los servicios de `sitio-clinica`, por ejemplo, tienen nombre, duración en minutos y precio en USD.

La separación importa: **el contenido lo edita una persona; el código lo mantiene la fábrica**. Joaquín cambia el precio del Control; no toca plantillas ni estilos. Y la fábrica cambia una plantilla o actualiza Astro sin tocar los textos de Joaquín.

Hay dos familias de CMS, y la elección es una **decisión de la fábrica**, no de gusto:

| Familia | Dónde vive el contenido | Ejemplos del mercado | Para la fábrica |
|---|---|---|---|
| Basado en Git (*Git-based*) | Archivos (Markdown, JSON, YAML) dentro del repositorio del producto | Keystatic, Decap CMS, TinaCMS | El contenido viaja con el código: cada release lo incluye y volver a `r-0003` vuelve también a los textos de `r-0003` |
| Con API (*headless*) | Una base de datos del servicio del CMS, que el sitio consulta al construirse o en cada visita | Sanity, Strapi, Contentful | El contenido está fuera del repositorio: restaurar un release no restaura sus textos, y hay que respaldar y versionar otro sistema |

Para una fábrica con releases inmutables y rollback por puntero, la primera familia encaja mucho mejor. Un release es **código más contenido, fijados juntos por una huella**. Con un CMS de API, el release `r-0003` y el contenido de hoy pueden no corresponder, y «restaurar» deja una mezcla. Esa pregunta, restaurar datos que no están en Git, es el centro del capítulo 23.

Los ejemplos citados: Keystatic ([Keystatic](https://keystatic.com/docs/installation-astro)) y Decap CMS ([Decap CMS](https://decapcms.org/docs/intro/)) funcionan sobre repositorios Git, y la guía de Astro lista varios más ([la guía de Astro](https://docs.astro.build/en/guides/cms/)). Son ejemplos del mercado: las versiones y la forma de integrarlos cambian, y se verifican en su documentación antes de usarlos.

El esquema de contenido también se puede **verificar en el *build*** (la construcción del sitio). Astro, por ejemplo, tiene colecciones de contenido (*content collections*) con un esquema escrito en Zod (una biblioteca de JavaScript para describir y validar la forma de los datos): si un archivo de `content/servicios/` no cumple, el *build* falla con un mensaje claro ([colecciones de contenido](https://docs.astro.build/en/guides/content-collections/)). Eso se vuelve una **puerta de calidad** de la línea.

Veamos qué pasa cuando Joaquín edita el precio del Control, de 15 a 16 USD:

1. El CMS guarda el cambio como un commit en una **rama** del repositorio (por ejemplo `contenido/control-precio`), con su nombre como autor.
2. El repositorio avisa a la fábrica (un evento, como los del capítulo 18) y se abre una misión de tipo `update`.
3. Esta misión **no llama a ningún modelo**: el cambio ya está escrito. La fábrica corre las puertas que aplican: esquema de contenido, *build*, enlaces, accesibilidad.
4. Si pasan, la vista previa va a staging y se pide la aprobación de quien corresponde. Producción sigue pidiendo aprobación de Lucía.
5. Se publica un release nuevo. Si el precio estaba mal, se restaura el anterior.

Fíjate en el paso 3: un cambio de contenido cuesta **0,00 USD en modelos** (capítulo 20). El CMS no hace a la fábrica más cara; la hace más barata, porque saca a los agentes de los cambios que una persona puede hacer sola.

*Diagrama: **Un cambio de contenido, de la persona al release.** De izquierda a derecha: Joaquín edita el precio en el panel del CMS; el CMS crea un commit en una rama del repositorio; el repositorio avisa a la fábrica; la fábrica corre las puertas deterministas (esquema, *build*, enlaces, accesibilidad); si pasan, la vista previa sube a staging y se pide la aprobación; después se publica el release inmutable. Una franja inferior marca lo que **no ocurre**: no hay llamada a un modelo ni un agente que reescriba código. Si una puerta falla, el cambio vuelve a Joaquín con el mensaje del error.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/22-nueva-linea.html#22-diagrama-2))

Un riesgo nuevo de esta línea son los **permisos del editor**. Joaquín puede escribir en `content/`, y solo allí. Si el CMS le diera permiso para tocar `src/` o `astro.config.mjs`, una persona sin formación técnica podría romper el sitio sin querer, y un correo robado podría servir para cambiar código. El permiso es parte de la política (capítulo 19): el editor tiene una identidad humana con alcance a una carpeta, y una puerta de calidad comprueba que **ningún commit del CMS toque archivos fuera de `content/`**.

## Formularios, validaciones y una API pequeña

El segundo pedido de Joaquín es un formulario de contacto. Un formulario parece poca cosa, pero en el peldaño 3 aparece algo que la línea estática no conocía: **datos que viajan del visitante al sitio**. Son datos personales (un nombre, un correo) y, en una clínica, un mensaje que puede contar un problema de salud. Esa es una clase de riesgo nueva.

### Validar en dos lugares

Un formulario valida en dos sitios, y cada uno cumple un papel distinto:

- **En el navegador** (*client-side*): para ayudar. Si falta el correo, el visitante lo ve al instante. Es comodidad; **no es seguridad**, porque quien quiera puede saltarse la página y enviar lo que quiera directamente al servicio.
- **En el servidor** (*server-side*): para proteger. Antes de usar un dato, el servicio lo revisa otra vez, con la misma regla. Lo que no cumple se rechaza.

La regla se escribe **una vez** y se usa en los dos lados, para que no se contradigan. Y la respuesta de error sigue la convención de las API de los cursos: un código con nombre y los detalles por campo. Cada respuesta lleva además un código de estado HTTP: 201 («creado»), 400 («la solicitud viene mal formada»), 413 («el cuerpo es demasiado grande») o 422 («los datos no cumplen las reglas»).

*Diagrama: **El formulario de contacto y su API pequeña.** A la izquierda, el navegador del visitante con el formulario (nombre, correo, mensaje) y su validación local, que muestra los errores campo por campo. En el centro, la API pequeña `contacto-api` con su propia validación y un límite de frecuencia. A la derecha, el destino del mensaje: el correo de la clínica, sin base de datos propia. Una flecha verde marca el camino correcto (201); una roja, el rechazo (422 con el detalle por campo). Una franja con los datos personales indica qué se guarda: nada en una base de datos, solo se reenvía (en la práctica, el servicio los deja en memoria solo para poder probarlo).* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/22-nueva-linea.html#22-diagrama-3))

### Una API pequeña

Para recibir el mensaje, el sitio necesita **algo que corra en un servidor**. Un sitio estático publicado en una carpeta no puede recibir datos. Hay dos caminos: un *endpoint* (una dirección del servicio que atiende un tipo de solicitud) dentro del mismo proyecto (Astro lo permite con renderizado bajo demanda y un adaptador, [guía de Astro](https://docs.astro.build/en/guides/on-demand-rendering/)) o un servicio aparte, pequeño, que el sitio llama. Para la fábrica, el segundo es más claro: la línea de sitios sigue entregando solo archivos estáticos y el servicio es un componente separado, con su propio release.

Esta es la forma de una API pequeña, en Node sin dependencias, que valida y responde con la convención del curso:

```
const errores = validarContacto(datos);
if (Object.keys(errores).length > 0) {
  return responder(422, { error: { codigo: "datos-invalidos",
                                   mensaje: "Revisa los campos",
                                   detalles: errores } });
}
recibidos.push({ nombre: datos.nombre.trim(), correo: datos.correo, mensaje: datos.mensaje.trim() });
responder(201, { data: { id: recibidos.length } });
```

En este fragmento, `recibidos` es una lista en memoria, solo para poder probar la práctica; en la fábrica, el servicio reenvía el mensaje al correo de la clínica y no lo conserva.

Cuatro prácticas hacen que una API pequeña sea segura de verdad:

1. **Límites de tamaño**: el servicio rechaza un cuerpo de más de 10 KB, o un atacante lo llena de basura.
2. **Límite de frecuencia** (*rate limiting*): no más de unas pocas solicitudes por minuto desde la misma dirección. Evita que alguien use el formulario para inundar el correo de la clínica.
3. **Un campo trampa** (*honeypot*): un campo oculto que una persona nunca llena y un programa automático sí; si viene lleno, se descarta.
4. **Minimizar los datos**: solo se piden y se guardan los que hacen falta. El formulario de la clínica **no pide diagnósticos ni síntomas**, y su texto dice que no se usa para consultas médicas urgentes. El tratamiento de datos personales en general (consentimiento, plazos, quién ve qué) es del curso [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/).

Los formularios también tienen reglas de **accesibilidad**: cada campo con su etiqueta (`label`) asociada, los errores anunciados a quien usa un lector de pantalla (por ejemplo con `role="alert"`) y el foco en el primer campo con error. Las bases de HTML y de accesibilidad están en el curso [Páginas web](https://aaramirez.github.io/paginas-web/). Una guía pública de referencia para formularios accesibles: [guía de formularios del W3C](https://www.w3.org/WAI/tutorials/forms/).

Ahora, en la práctica, tú construyes la primera parte: un formulario con validación en un sitio Astro, que una prueba automática de navegador verifica.

### Práctica (en la terminal): Agrega un formulario con validación a un sitio Astro y pruébalo con Playwright

Vas a crear un sitio Astro mínimo, agregarle la página `contacto` con un formulario que valida en el navegador y escribir una prueba con **Playwright** (*browser automation*, automatización de navegador) que llena el formulario como lo haría una persona. Necesitas Node 22.23 o más nuevo, Python 3.10 o más nuevo y Google Chrome instalado. No usa claves ni la red, salvo para instalar paquetes. Crea el sitio e instala sus dependencias:

```
mkdir -p fabrica-practicas/cap22
cd fabrica-practicas/cap22
npm create astro@latest sitio-clinica -- --template minimal --no-install --no-git --yes
cd sitio-clinica
npm install
```

Crea el archivo `src/pages/contacto.astro` con este contenido:

```
---
// contacto.astro: formulario de contacto con validación en el navegador
---
<html lang="es">
  <head>
    <meta charset="utf-8" />
    <title>Contacto · Clínica Ejemplo</title>
  </head>
  <body>
    <h1>Contacto</h1>
    <form id="contacto" novalidate>
      <label>Nombre <input name="nombre" required minlength="2" /></label>
      <p class="error" data-error="nombre" role="alert"></p>
      <label>Correo <input name="correo" type="email" required /></label>
      <p class="error" data-error="correo" role="alert"></p>
      <label>Mensaje <textarea name="mensaje" required minlength="10"></textarea></label>
      <p class="error" data-error="mensaje" role="alert"></p>
      <button type="submit">Enviar</button>
    </form>
    <p id="gracias" hidden>Gracias, te respondemos pronto.</p>
    <script>
      const form = document.querySelector<HTMLFormElement>("#contacto")!;
      form.addEventListener("submit", (e) => {
        e.preventDefault();
        let valido = true;
        for (const campo of form.querySelectorAll<HTMLInputElement>("input, textarea")) {
          const aviso = form.querySelector(`[data-error="${campo.name}"]`)!;
          aviso.textContent = campo.validity.valid ? "" : `Revisa el campo ${campo.name}.`;
          if (!campo.validity.valid) valido = false;
        }
        if (valido) {
          form.hidden = true;
          document.querySelector<HTMLElement>("#gracias")!.hidden = false;
        }
      });
    </script>
  </body>
</html>
```

Construye el sitio y sírvelo (déjalo corriendo en esta terminal):

```
npm run build
npm run preview
```

En **otra terminal**, en `fabrica-practicas/cap22`, prepara Playwright para Python:

```
# Windows
python -m venv .venv
.venv\Scripts\python -m pip install playwright

# macOS y Linux
python3 -m venv .venv
.venv/bin/python -m pip install playwright
```

Crea `prueba_contacto.py`:

```
# prueba_contacto.py: prueba el formulario con Playwright usando el Chrome instalado
from playwright.sync_api import sync_playwright, expect

with sync_playwright() as p:
    navegador = p.chromium.launch(channel="chrome")
    pagina = navegador.new_page()
    pagina.goto("http://localhost:4321/contacto")

    pagina.get_by_role("button", name="Enviar").click()
    expect(pagina.locator('[data-error="correo"]')).to_have_text("Revisa el campo correo.")
    print("OK: un formulario vacío muestra errores")

    pagina.get_by_label("Nombre").fill("Joaquín Ferrer")
    pagina.get_by_label("Correo").fill("joaquin@clinica.ejemplo.com")
    pagina.get_by_label("Mensaje").fill("¿Atienden los sábados?")
    pagina.get_by_role("button", name="Enviar").click()
    expect(pagina.locator("#gracias")).to_be_visible()
    print("OK: un formulario válido muestra el agradecimiento")
    navegador.close()
```

Córrela:

```
# Windows
.venv\Scripts\python prueba_contacto.py

# macOS y Linux
.venv/bin/python prueba_contacto.py
```

Si no tienes Chrome, instala el navegador que trae Playwright (unos 150 MB) y cambia `channel="chrome"` por nada: `p.chromium.launch()`.

```
# Windows
.venv\Scripts\python -m playwright install chromium

# macOS y Linux
.venv/bin/python -m playwright install chromium
```

1. Mira los dos mensajes `OK`. La prueba nunca abrió una ventana: Playwright maneja el navegador sin interfaz.
2. Rompe el formulario a propósito: en `contacto.astro`, cambia el texto `Revisa el campo ${campo.name}.` por otro, vuelve a construir (`npm run build`) y corre la prueba otra vez. Mira el mensaje del fallo.
3. Quita el atributo `type="email"` del correo, reconstruye, cambia en `prueba_contacto.py` el correo del script (`joaquin@clinica.ejemplo.com`) por `sin-arroba` y vuelve a correrlo. ¿Qué pasa con la validación? Eso es una regla que el navegador cumplía por ti.
4. Cierra el servidor de vista previa con `Ctrl+C` en su terminal.

**Qué observar:** la prueba comprueba el comportamiento que ve una persona (el mensaje de error, el agradecimiento) y no el código. Por eso sirve como **puerta de calidad**: si un agente cambia el formulario y la prueba falla, el cambio no pasa. Hace falta un servidor corriendo para probar la página: la fábrica lo hace en el sandbox, contra la vista previa del cambio.

Falta la mitad de la historia: la validación en el servidor. Esta segunda práctica es pequeña, pero muestra lo que el navegador no puede garantizar.

### Práctica (en la terminal): Una API pequeña que valida en el servidor

Vas a levantar una API con solo Node, sin dependencias, y a mandarle datos buenos y malos, saltándote el formulario. Necesitas Node 22.23 o más nuevo. Crea la carpeta de trabajo:

```
mkdir -p fabrica-practicas/cap22-api
cd fabrica-practicas/cap22-api
```

Crea `validar.mjs`, con la regla escrita una sola vez:

```
// validar.mjs: la regla de validación, escrita una sola vez
export function validarContacto(datos) {
  const errores = {};
  if (typeof datos.nombre !== "string" || datos.nombre.trim().length < 2) errores.nombre = "mínimo 2 caracteres";
  if (typeof datos.correo !== "string" || !/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(datos.correo)) errores.correo = "correo inválido";
  if (typeof datos.mensaje !== "string" || datos.mensaje.trim().length < 10) errores.mensaje = "mínimo 10 caracteres";
  return errores;
}
```

Crea `api.mjs`:

```
// api.mjs: una API pequeña que valida el formulario de contacto en el servidor
import { createServer } from "node:http";
import { validarContacto } from "./validar.mjs";

const recibidos = [];

const servidor = createServer(async (req, res) => {
  const responder = (codigo, cuerpo) => {
    res.writeHead(codigo, { "Content-Type": "application/json; charset=utf-8" });
    res.end(JSON.stringify(cuerpo));
  };
  if (req.method !== "POST" || req.url !== "/api/contacto") {
    return responder(404, { error: { codigo: "no-encontrado", mensaje: "Ruta desconocida" } });
  }
  let texto = "";
  for await (const trozo of req) {
    texto += trozo;
    if (texto.length > 10_000) return responder(413, { error: { codigo: "demasiado-grande", mensaje: "Cuerpo mayor que 10 KB" } });
  }
  let datos;
  try { datos = JSON.parse(texto); }
  catch { return responder(400, { error: { codigo: "json-invalido", mensaje: "El cuerpo no es JSON" } }); }

  const errores = validarContacto(datos);
  if (Object.keys(errores).length > 0) {
    return responder(422, { error: { codigo: "datos-invalidos", mensaje: "Revisa los campos", detalles: errores } });
  }
  recibidos.push({ nombre: datos.nombre.trim(), correo: datos.correo, mensaje: datos.mensaje.trim() });
  responder(201, { data: { id: recibidos.length } });
});

servidor.listen(8090, "127.0.0.1", () => console.log("API en http://127.0.0.1:8090"));
```

Crea `probar_api.mjs`:

```
// probar_api.mjs: manda cuatro solicitudes y muestra qué responde la API
const url = "http://127.0.0.1:8090/api/contacto";
const casos = [
  ["válida", { nombre: "Joaquín Ferrer", correo: "joaquin@clinica.ejemplo.com", mensaje: "¿Atienden los sábados?" }],
  ["inválida", { nombre: "J", correo: "sin-arroba", mensaje: "hola" }],
  ["sin campos", {}],
];
for (const [nombre, cuerpo] of casos) {
  const r = await fetch(url, { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify(cuerpo) });
  console.log(nombre, r.status, JSON.stringify(await r.json()));
}
const mal = await fetch(url, { method: "POST", body: "no es json" });
console.log("no JSON", mal.status, JSON.stringify(await mal.json()));
```

Arranca la API en una terminal y déjala corriendo:

```
node api.mjs
```

En otra terminal, en la misma carpeta, manda las solicitudes:

```
node probar_api.mjs
```

1. Mira los cuatro códigos de estado: 201 para la válida, 422 para las dos inválidas y 400 para lo que no es JSON.
2. Lee el `detalles` de la respuesta 422: dice qué campo falló y por qué, como lo haría un mensaje para la persona.
3. Cambia en `validar.mjs` el mínimo del mensaje de 10 a 30 (el mensaje de la solicitud válida tiene 22 caracteres), reinicia la API (`Ctrl+C` y otra vez `node api.mjs`) y repite la prueba. ¿Qué código recibe ahora la solicitud «válida»?
4. Cierra la API con `Ctrl+C`.

**Qué observar:** la API no confía en nadie: valida todo lo que llega, aunque el formulario ya lo haya validado. El mismo archivo `validar.mjs` podría usarlo también la página, y así la regla existe una sola vez. Los datos se guardan solo en memoria y desaparecen al cerrar la API; esa API no tiene base de datos, y no la tendrá hasta el peldaño 4.

## Nuevos agentes, skills, gates y plantillas para el dominio

Una línea nueva se define con cuatro tipos de piezas. Las cuatro ya existen como **registros** de la plataforma (capítulo 7): no hay que inventar mecanismos, solo llenar los registros.

- **Agentes** (`AgentDefinition`): quién hace qué en este dominio. La línea `content-web` agrega al `content-modeler`, que diseña el esquema de contenido, y el `interactive-developer`, que escribe formularios y endpoints. Los seis agentes que ya había (`product-analyst`, `repository-analyst`, `designer`, `static-web-developer`, `qa-reviewer`, `maintenance-analyst`) se **reutilizan**: no se copian, se referencian por nombre y versión.
- **Skills**: el conocimiento de procedimiento. Se agregan `content-modeling`, `cms-config`, `forms-validation` y `api-contract`. Las seis existentes (`static-web`, `accessibility`, `git-workflow`, `seo`, `repo-analysis`, `testing`) se siguen usando. Todas empiezan en `@0.1.0`, y su huella (`digest`) se fija al iniciar cada misión.
- **Puertas de calidad** (*gates*): los controles que no son del agente. La línea agrega el esquema de contenido, que los commits del CMS solo toquen `content/`, la validación en servidor, la prueba de navegador del formulario con Playwright y la revisión de datos personales.
- **Plantillas** (*templates*): puntos de partida controlados. `astro-corporativo`, la de la línea anterior, se reutiliza; las nuevas son `astro-contenido` (con colecciones de contenido y la configuración del CMS) y `formulario-contacto` (con etiquetas, errores accesibles y el campo trampa).

Todo eso se declara en un **manifiesto** de la línea, que vive en el repositorio de la fábrica, en `factories/content-web/`. Esta es una forma ilustrativa del manifiesto:

```
# factories/content-web/factory.yaml (ilustrativo)
id: content-web
version: 0.1.0
workflows: [create, onboard, update, fix, dependency-update, rollback]
agents:
  reuse: [product-analyst@0.1.0, repository-analyst@0.1.0, designer@0.1.0,
          static-web-developer@0.1.0, qa-reviewer@0.1.0, maintenance-analyst@0.1.0]
  new:   [content-modeler@0.1.0, interactive-developer@0.1.0]
skills:
  reuse: [static-web@0.1.0, accessibility@0.1.0, git-workflow@0.1.0, seo@0.1.0,
          repo-analysis@0.1.0, testing@0.1.0]
  new:   [content-modeling@0.1.0, cms-config@0.1.0, forms-validation@0.1.0, api-contract@0.1.0]
gates:
  reuse: [build, navigation, internal-links, no-secrets, dependency-audit,
          diff-review, accessibility, staging-smoke]
  new:   [content-schema, cms-edits-only-content, server-validation,
          form-browser-test, personal-data-review]
templates:
  reuse: [astro-corporativo@0.1.0]
  new:   [astro-contenido, formulario-contacto]
limits: { developer: { attempts: 3, seconds: 900, budgetUsd: 5 } }
```

Mira dos cosas. Primero, que **los flujos de trabajo no se reescriben**: `create`, `update`, `fix` y los demás son los de la plataforma, parametrizados por la línea. El flujo `update` pide «las puertas de la línea»; qué puertas son lo dice el manifiesto. Segundo, que los **límites** (3 intentos, 900 segundos, 5 USD) se heredan y se pueden ajustar sin tocar el código de la plataforma.

La comprobación de que la plataforma no cambió es simple, y conviene automatizarla: después de agregar la línea, `git diff --stat main -- apps packages migrations` debe estar **vacío**. Si agregar una línea obliga a editar el plano de control, el diseño de la plataforma tiene un defecto: algo que era de la línea quedó dentro de la plataforma. Es el criterio que la fábrica usa para saber si sus capas están bien separadas.

*Diagrama: **Qué es de la plataforma y qué es de la línea.** Dos franjas. Abajo, la plataforma: plano de control, registros, puertas de modelos y de herramientas, sandboxes, orquestación, releases y auditoría; ninguna pieza cambia al agregar una línea. Arriba, las dos líneas lado a lado: `static-web` (6 agentes, 6 skills, 8 puertas, 1 plantilla) y `content-web` (los mismos más lo nuevo, resaltado). Las flechas entre ambas franjas pasan por los registros: la línea se **declara**, no se programa dentro de la plataforma.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/22-nueva-linea.html#22-diagrama-4))

La disciplina de agregar de a poco también aplica dentro de una línea. Los agentes nuevos nacen con permisos mínimos: el `content-modeler` solo escribe en `content/` y en el esquema; el `interactive-developer` no puede tocar el repositorio de otro producto ni leer secretos. La política de OPA (*Open Policy Agent*, el motor de políticas del capítulo 19) recibe las reglas nuevas, y **las aprueba una persona**, Damián Sepúlveda, el responsable de seguridad de Código Ejemplo. Un agente nunca cambia una política, y menos las de su propia línea.

## Migrar un producto de una fábrica a otra

`sitio-clinica` nació en la línea `static-web`. Para que Joaquín edite los precios, hay que moverlo a `content-web`. El diseño lo prevé: un producto cambia de fábrica mediante una **migración explícita**, y su stack se conserva salvo que la misión lo diga. Es una misión de tipo `migrate`, la **M-0050**, y es la más delicada de este capítulo porque cambia lo que gobierna al producto sin cambiar lo que ve el visitante.

El criterio de éxito de una migración es simple de enunciar y duro de cumplir: **el sitio publicado tiene que ser idéntico antes y después**. Si el visitante nota algo, la migración falló, aunque el nuevo sitio se vea mejor. Los pasos:

1. **Línea de base**: el producto pasa por las puertas de la línea vieja y se guardan sus resultados y el HTML generado de cada página.
2. **Rama aislada** en el sandbox (capítulo 10): la migración nunca escribe en `main`.
3. **Extraer el contenido**: los datos de los servicios que estaban dentro de las páginas (Consulta general 30 min y 25 USD, Control 15 min y 15 USD, Vacunación 15 min y 10 USD) pasan a archivos en `content/servicios/`, con su esquema.
4. **Agregar la configuración del CMS** y los permisos del editor.
5. **Comparar**: se construye el sitio con la línea nueva y se compara, página por página, con el HTML de la línea de base. Una diferencia que no sea un cambio previsto (por ejemplo, un comentario) detiene la migración.
6. **Aprobación**: Lucía Paredes aprueba el paso a producción, con la huella del artefacto. Es un release nuevo (`r-0005`) como cualquier otro.
7. **Cambiar el registro**: en el registro de productos, el `factory_id` de `sitio-clinica` pasa de `static-web` a `content-web`. Desde ese momento, las misiones nuevas usan la línea nueva.

El orden del último paso es deliberado: **el cambio de fábrica es lo último**. Si algo falla antes, el producto sigue en su línea de origen, sin efectos. Y si falla después, un rollback restaura el release `r-0003` o el anterior por puntero y el registro vuelve a decir `static-web`.

*Diagrama: **La migración M-0050 de `sitio-clinica` a `content-web`.** Siete pasos en una línea: línea de base, rama aislada, extraer el contenido, configurar el CMS, comparar el HTML antes y después, aprobar y publicar el release r-0005, y cambiar el registro. Dos salidas rojas: si la comparación encuentra diferencias, vuelve al paso 3 con el reporte; si el despliegue falla, rollback por puntero. El paso final está resaltado: la fábrica del producto cambia solo cuando todo lo anterior salió bien.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/22-nueva-linea.html#22-diagrama-5))

Cuando se migra, las **versiones se fijan**: la misión usa la versión de la línea nueva y de sus skills tal como estaban al iniciarla, y esas versiones quedan anotadas en la misión. Si la línea cambia mientras la migración corre, la migración no se entera, y eso es lo que se quiere.

Después de la migración, la fábrica atiende el segundo pedido de Joaquín con una misión normal: la **M-0051**, de tipo `update`, «Agrega el formulario de contacto con validación». Esa misión sí llama a modelos: la hace el `interactive-developer`, con la plantilla `formulario-contacto`, la prueba de Playwright como puerta y la revisión de datos personales por parte de `qa-reviewer`. El resultado es el release `r-0006`.

## No pasar a full-stack antes de cumplir los gates de la versión 0.1

La escalera tienta. Con `content-web` funcionando, el siguiente peldaño, el 4, es el más atractivo: una aplicación con base de datos, cuentas de usuario y reglas de negocio, como `citas-clinica`. Pero el diseño pone un freno claro: **no ampliar a full-stack antes de pasar los gates de la versión 0.1**.

La razón es de riesgo. Una página estática que sale mal se restaura cambiando un puntero. Una aplicación con base de datos tiene **estado**: filas que ya cambiaron, usuarios que ya se registraron. Restaurar el código no restaura los datos, y una migración mal hecha puede perderlos. Todos los defectos de la base de la fábrica (un rollback que no restaura, una aprobación que se salta, un presupuesto que no corta) se vuelven más caros cuando hay datos reales detrás.

> **Imagínalo así.** Un edificio de dos pisos puede tener una grieta pequeña en el cimiento y nadie la nota. Si le construyes cuatro pisos encima, esa grieta es la que decide si el edificio se sostiene. Antes de subir, el inspector revisa los cimientos con una lista fija. En la fábrica, esa lista son las diez pruebas de aceptación del capítulo 21.

La regla de la fábrica, para pasar del peldaño 3 al 4, exige tres condiciones, medidas y no declaradas:

1. **Las diez pruebas de aceptación pasan juntas** en una instalación limpia (capítulo 21), incluidas las negativas: herramienta denegada, secreto protegido, despliegue sin aprobación, presupuesto agotado.
2. **El conjunto fijo de doce tareas no empeora**: la configuración activa completa al menos 11 de las 12 tareas, sin ninguna violación de política, y la tasa de fallas de cambio no sube respecto a la referencia. Los números son un ejemplo; cada equipo fija los suyos, **antes** de medir.
3. **Hay una restauración probada**: un rollback de release y una restauración de las copias de seguridad (capítulo 20) se han hecho y verificado en el último mes.

Si una condición falla, el peldaño 4 está **cerrado**. No se trata de burocracia: la fábrica protege su propia credibilidad. Y lo que se cierra es solo el ascenso; mientras tanto, la línea `content-web` sigue atendiendo productos reales y generando los datos que la evaluación necesita.

Hay una versión más fina de la misma regla para los propios agentes de plataforma, que el capítulo de la Meta Factory retoma: los agentes pueden **proponer** cambios a la fábrica, pero nunca elevan sus propios privilegios. Subir de peldaño es un cambio de privilegios de la fábrica entera, y por eso es una decisión humana, con evidencia.

**Una línea nueva es una fábrica nueva sobre la misma plataforma.**

### Pruébate

- **¿Qué cambia en la plataforma cuando se agrega la línea `content-web`?**
  Respuesta: Nada. Se agregan agentes, skills, puertas de calidad y plantillas en `factories/content-web/` y en los registros. Si hay que editar el plano de control, hay un defecto de diseño.
- **¿Por qué un CMS basado en Git encaja mejor con releases inmutables que uno con API?**
  Respuesta: Porque el contenido viaja en el repositorio: un release fija código y contenido juntos, y restaurarlo restaura ambos. Con un CMS de API, el contenido está fuera del repositorio y el rollback deja una mezcla.
- **Joaquín cambia un precio en el CMS. ¿Cuánto cuesta en modelos y por qué?**
  Respuesta: 0,00 USD. El cambio ya está escrito, así que no interviene ningún agente: la fábrica solo corre las puertas deterministas y publica.
- **¿Por qué se valida en el navegador y también en el servidor?**
  Respuesta: El navegador ayuda a la persona con errores inmediatos, pero no es seguridad: se puede saltar. El servidor protege, porque revisa todo lo que llega con la misma regla.
- **¿Por qué `contacto-api` no guarda los mensajes en una base de datos?**
  Respuesta: Porque guardar datos personales agrega obligaciones y un estado que restaurar. Minimizar es más seguro: se reenvía el mensaje y no se conserva más de lo necesario. La base de datos llega en el peldaño 4.
- **¿Por qué en una migración entre líneas el cambio de `factory_id` es el último paso?**
  Respuesta: Si algo falla antes, el producto sigue en su línea de origen sin efectos. Y si falla después, un rollback restaura el release y el registro vuelve a decir `static-web`.
- **¿Cuál es el criterio de éxito de la migración M-0050?**
  Respuesta: Que el sitio publicado sea idéntico antes y después, comparado página por página. Si el visitante nota algo, falló.
- **¿Qué tres condiciones exige la fábrica para pasar a full-stack?**
  Respuesta: Las diez pruebas de aceptación pasando juntas, el conjunto fijo de tareas sin empeorar y una restauración (rollback y copias de seguridad) probada en el último mes.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un adaptador (*adapter*) de Astro y qué cambia entre generar un sitio estático y renderizar bajo demanda?
   Pista: busca «Astro on-demand rendering adapter».
2. ¿Qué algoritmos implementan el límite de frecuencia, como el cubo de fichas (*token bucket*) y la ventana deslizante, y en qué se diferencian?
   Pista: busca «token bucket sliding window rate limiting».
3. ¿Qué es CORS y por qué el navegador bloquea que una página llame a una API de otro origen sin permiso?
   Pista: busca «CORS MDN».
4. ¿Qué es un esquema de Zod y en qué se parece a un JSON Schema?
   Pista: busca «Zod schema validation TypeScript».
5. ¿Qué límites tiene un campo trampa frente a bots más sofisticados?
   Pista: busca «honeypot field form spam».

### Para saber más

- [Astro: CMS para tu sitio](https://docs.astro.build/en/guides/cms/) · guía, en inglés
- [Astro: colecciones de contenido](https://docs.astro.build/en/guides/content-collections/) · guía, en inglés
- [Keystatic con Astro](https://keystatic.com/docs/installation-astro) · documentación, en inglés
- [Decap CMS: introducción](https://decapcms.org/docs/intro/) · documentación, en inglés
- [Validación de formularios (MDN)](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Form_validation) · guía, en inglés
- [Formularios accesibles (W3C WAI)](https://www.w3.org/WAI/tutorials/forms/) · tutorial, en inglés
- [Playwright para Python](https://playwright.dev/python/docs/intro) · documentación, en inglés
