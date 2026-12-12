---
titulo: "La Web App Factory: aplicaciones full-stack"
curso: "Fábricas de software"
posicion: "Capítulo 23 de 26"
url: https://aaramirez.github.io/fabricas-de-software/23-web-app-factory.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La Web App Factory: aplicaciones full-stack

*Un sitio estático se reemplaza entero y se olvida. Una aplicación con base de datos guarda lo que hacen las personas, y eso no se puede regenerar. Este capítulo agrega a la fábrica la línea de aplicaciones web: contratos de la interfaz primero, migraciones revisadas, vistas previas por cambio, banderas y un rollback que sabe de datos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/23-web-app-factory.html.

Hasta el capítulo 22, todo lo que la fábrica de Código Ejemplo publicó se podía borrar y reconstruir a partir del repositorio: un sitio es un conjunto de archivos. Joaquín Ferrer, el administrador de Clínica Ejemplo, ahora pide algo distinto: que los pacientes reserven y cancelen sus citas en línea. Una aplicación así tiene memoria. Cuando un paciente cancela, esa cancelación queda en una base de datos, y si la fábrica publica una versión nueva o restaura una vieja, **la cancelación tiene que seguir ahí**. Todo este capítulo gira alrededor de esa diferencia: el código se puede reemplazar; los datos, no.

Ese producto es `citas-clinica`, de la fábrica `web-app`. Su primera misión grande es **M-0101**, «Cancelar con deshacer», que incluye una migración de base de datos. La recorremos de punta a punta.

## El perfil tecnológico: frontend, backend, base de datos y autenticación

Con `static-web`, el producto era una carpeta que se construye y se copia a un servidor. Con `web-app` el producto tiene cuatro piezas que se despliegan juntas y se pueden romper por separado:

- **Frontend** (*frontend*, la parte que corre en el navegador del paciente).
- **Backend** (*backend*, el servicio que aplica las reglas y habla con la base de datos). Se comunica con el frontend por una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones): la lista de preguntas y órdenes que el servicio entiende. El backend en general es tema del curso Backend y APIs: [su temario](https://aaramirez.github.io/backend/temario.html).
- **Base de datos** (*database*), donde viven las citas.
- **Autenticación** (*authentication*): quién es cada persona y qué puede hacer.

> **Imagínalo así.** Un sitio estático es un folleto impreso: si hay un error, se imprime otro y se reparte. Una aplicación es una ventanilla con un empleado y un archivador. Si el empleado se equivoca, lo cambias; pero el archivador tiene las fichas de los pacientes, y a nadie se le ocurre «reimprimirlo».

La fábrica fija todo eso en un **perfil tecnológico** (*technology profile*) que va en la ficha del producto, la misma ficha del capítulo 2 con más campos. Los nombres de las tecnologías son candidatas del mercado, no obligaciones:

```
id: citas-clinica
factory: web-app
owner: lucia.paredes
repository: git.codigo.ejemplo.com/fabrica/citas-clinica
profile:
  frontend: react-vite        # ejemplo: React con Vite
  backend: fastify            # ejemplo: Fastify sobre Node.js
  database: sqlite            # ejemplo del curso; en producción real se usaría PostgreSQL
  auth: oidc                  # OIDC (OpenID Connect, inicio de sesión estándar) contra el servicio de identidad
environments: [development, staging, production]
```

Una nota sobre la base de datos: este curso usa **SQLite** porque corre sin instalar nada. En una producción real sería PostgreSQL, y entonces **desarrollo, pruebas y vista previa deben usar el mismo motor**: una migración escrita para SQLite (`AUTOINCREMENT`, fechas en `TEXT`) no corre tal cual en PostgreSQL, y una prueba hecha en otro motor no demuestra nada sobre el real. En PostgreSQL el dinero se guarda en `NUMERIC`, no en `REAL`, para no arrastrar errores de redondeo; aquí `REAL` basta porque es un ejemplo.

La regla del diseño original es clara: **no se abre una línea full-stack antes de que la fábrica de sitios pase todos sus gates** (los de los capítulos 14 y 21). Una línea nueva hereda de la plataforma el registro de productos, la puerta a los modelos, los sandboxes y la orquestación; lo que agrega son agentes, skills, gates y plantillas, como se vio en el capítulo 22.

*Diagrama: **La línea de producción `web-app` para la misión M-0101.** De izquierda a derecha, los agentes y lo que entrega cada uno: el analista de producto escribe la especificación; el arquitecto web fija el contrato de la API y el modelo de datos; el ingeniero de datos escribe la migración; el desarrollador de backend y el de frontend trabajan en paralelo desde el contrato; el revisor de calidad prueba todo. Las puertas con borde rojo son personas: Lucía aprueba el alcance y el contrato, y Damián revisa la migración si es destructiva. Abajo, lo que la línea agrega a la de sitios estáticos.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/23-web-app-factory.html#23-diagrama-1))

## Agentes de arquitectura, backend y datos

La línea reutiliza `product-analyst`, `qa-reviewer` y `maintenance-analyst` del capítulo 12 y agrega cuatro agentes, todos en versión `0.1.0`, con los mismos límites de siempre (3 intentos, 900 segundos) y un presupuesto por misión más holgado:

| Agente | Qué entrega | Permisos |
|---|---|---|
| `web-architect` | El contrato de la API y el modelo de datos | lectura, escritura en `docs/` y en `contrato/` |
| `data-engineer` | Migraciones y datos de prueba sintéticos | escritura en `migrations/`, ejecutar pruebas |
| `backend-developer` | El servicio, hasta que pasa el contrato | escritura en una rama aislada, ejecutar pruebas |
| `frontend-developer` | La interfaz, contra un servidor simulado del contrato | escritura en una rama aislada, ejecutar pruebas |

Los skills nuevos también van en `@0.1.0`: `db-migrations`, `fastify-service` y `auth-roles`. Reutiliza `api-contract` (que la línea de contenido introdujo en el capítulo 22) y los que ya existían (`git-workflow`, `testing`, `accessibility`). Cada skill trae casos de evaluación, igual que los de la línea estática. Nadie de esta lista puede aplicar una migración en producción ni leer un secreto de la aplicación: eso lo hacen servicios deterministas, como se verá más abajo.

La misión se pide así (el cuerpo de `POST /v1/products/citas-clinica/missions`):

```
{
  "type": "update",
  "objective": "Cancelar con deshacer: el paciente cancela una cita y puede deshacerlo durante 10 minutos",
  "acceptance": [
    "Cancelar sin cargo hasta 24 h antes; después, la mitad del servicio",
    "Deshacer dentro de 10 minutos restaura la cita",
    "Ninguna cita existente se pierde al migrar"
  ],
  "environment": "staging",
  "budgetUsd": 8,
  "idempotencyKey": "citas-clinica-update-001"
}
```

El presupuesto de 8 USD es **simulado**, mayor que los 5 USD de una misión de sitio porque intervienen más agentes. Lucía Paredes, dueña de producto de la clínica, aprueba el alcance antes de que nadie escriba código, como en el workflow Create del capítulo 13.

## Contratos de API primero y pruebas de contrato

El error más caro de una línea full-stack es que el frontend y el backend se construyan «a ojo» y se encuentren al final. Para evitarlo, la fábrica pone el **contrato de la API** (*API contract*) como primer entregable técnico: la lista de rutas, de cuerpos, de respuestas y de errores, escrita **antes** del código. El formato estándar del mercado es **OpenAPI** (*OpenAPI Specification*, especificación abierta de APIs; el curso Backend y APIs lo explica en https://aaramirez.github.io/backend/15-openapi.html); en la práctica de este capítulo el contrato es un archivo de **JSON Schema** (*esquema JSON*, un formato para describir qué forma tiene un documento JSON) para no instalar nada más.

Con el contrato aprobado pasan tres cosas:

1. El `backend-developer` y el `frontend-developer` trabajan **a la vez**, cada uno contra el mismo documento. El de frontend usa un servidor simulado que responde lo que promete el contrato.
2. Las **pruebas de contrato** (*contract tests*) comparan cada respuesta real del servicio con el contrato: no solo «dio 200», también que lleven los campos, los tipos y los valores permitidos. Existen herramientas como Pact para contratos dirigidos por el consumidor; aquí basta con la idea.
3. El contrato es la **huella que Lucía aprueba**. Si más tarde el agente cambia una ruta, el digest ya no coincide y hace falta otra aprobación (el mismo mecanismo del capítulo 19).

*Diagrama: **El contrato en el centro.** El documento del contrato (con su digest aprobado) alimenta tres cosas a la vez: el servidor, que debe cumplirlo; el cliente, que lo usa como servidor simulado mientras tanto, y la puerta de pruebas de contrato, que compara cada respuesta con él. Si el servidor responde algo que el contrato no promete, la puerta se detiene antes del pull request.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/23-web-app-factory.html#23-diagrama-2))

Las reglas de la clínica viajan dentro del contrato como códigos de error con nombre: `anticipacion-insuficiente` (reservar con menos de 2 horas), `ya-tiene-cita-ese-dia` (una cita por paciente por día) y `plazo-de-deshacer-vencido`. Un código con nombre es lo que le permite al frontend mostrar un mensaje útil, y a la prueba, verificar que la regla se cumple.

## Migraciones de base de datos y datos de prueba

Una **migración** (*migration*) es un archivo versionado que cambia la forma de la base de datos: crear una tabla, agregar una columna. Vive en el repositorio del producto, en `migrations/`, numerada: `001_citas.sql`, `002_cancelar_con_deshacer.sql`. Cada base de datos recuerda cuáles ya aplicó. Los detalles de las migraciones y de los **ORM** (*Object-Relational Mapper*, mapeador objeto-relacional: la capa que traduce tablas a objetos del código) están en Backend y APIs: [su capítulo de persistencia](https://aaramirez.github.io/backend/09-persistencia.html).

La migración de M-0101 es chica: dos columnas nuevas y un relleno para las filas viejas.

```
ALTER TABLE citas ADD COLUMN cancelada_en TEXT;
ALTER TABLE citas ADD COLUMN cargo_usd REAL NOT NULL DEFAULT 0;
UPDATE citas SET cancelada_en = creada_en WHERE estado = 'cancelada';
```

Aquí está el ángulo de la fábrica: **la migración es el artefacto más peligroso de la misión**, y por eso tiene su propio carril.

- **La escribe `data-engineer` y la prueba otro.** `qa-reviewer` la ejecuta sobre una copia con datos de prueba y compara las filas antes y después: ninguna cita desaparece.
- **Se clasifica.** Agregar una columna con valor por defecto es *aditiva*: sigue la aprobación normal del release. Borrar o renombrar una columna, o cambiar un tipo, es *destructiva*: la política la detiene en `awaiting_approval` hasta que una persona la apruebe (aquí, Damián Sepúlveda).
- **Corre primero en staging y siempre con copia.** El *release engine* (motor de releases) toma una copia de seguridad antes de aplicarla en cualquier entorno con datos que importan.
- **Se aplica por un servicio, no por el agente.** El agente propone el archivo; un *worker* (proceso trabajador) de confianza lo ejecuta con credenciales que el agente nunca ve.

Los **datos de prueba** (*test data*) son sintéticos y salen de un generador versionado: pacientes `P-0042`, `P-0107`, citas inventadas. La fábrica no copia datos de producción a staging ni a un entorno de vista previa. Es la misma frontera de privacidad que cualquier equipo debería respetar: las pruebas no necesitan personas reales.

> **En la práctica.** Un generador de datos de prueba tiene que ser **repetible**: con la misma semilla, las mismas filas. Así una prueba que falla hoy falla igual mañana, y el agente puede reproducir el problema. Un buen conjunto incluye los casos feos a propósito: un paciente con dos citas el mismo día en una base vieja, una cita cancelada hace 9 minutos y otra hace 11, una cita justo a las 24 horas.

## Autenticación, roles y secretos de la aplicación

Una aplicación con datos de pacientes necesita saber **quién** llama (autenticación) y **qué** puede hacer (autorización). El diseño de la fábrica separa dos cosas que suelen mezclarse:

- **Las identidades de la fábrica** (la persona que aprueba, el agente, el servicio) son las del capítulo 19.
- **Las identidades de la aplicación** (el paciente que cancela su cita) son parte del producto: las genera la línea `web-app` con el skill `auth-roles`, conectadas a un servicio de identidad por OpenID Connect (como **Keycloak**, un servicio de identidad de código abierto, que el capítulo 19 usa para la fábrica). La autenticación en sí está en [su capítulo de autenticación](https://aaramirez.github.io/backend/11-autenticacion.html).

Los roles de `citas-clinica` son tres: `paciente` (ve y cancela solo sus citas), `recepcion` (ve y modifica las de todos) y `admin` (configura servicios y horarios). La prueba que la fábrica exige para cada ruta es la que casi todos olvidan: **un paciente no puede cancelar la cita de otro**. Si `P-0042` intenta cancelar la cita de `P-0107`, la respuesta debe ser un 404 o un 403, nunca un 200. Es una prueba negativa, y entra en el conjunto fijo de la fábrica (capítulo 21).

Los **secretos de la aplicación** (la cadena de conexión a la base de datos, la clave de firma de sesiones) no están en el repositorio ni en el prompt de ningún agente. El agente escribe `process.env.DATABASE_URL`; el valor lo inyecta el servicio de despliegue desde el almacén de secretos al arrancar, distinto en cada entorno. Una prueba de la puerta de seguridad busca cadenas con forma de secreto en el diff y rechaza el cambio si encuentra una.

## Entornos de vista previa por pull request

Un **entorno de vista previa** (*preview environment*) es una copia temporal de la aplicación entera, con su propia base de datos de prueba, que existe solo mientras vive un pull request. Para Lucía es lo más útil de toda la línea: en vez de leer un diff, abre una dirección y prueba la cancelación con sus manos.

El ciclo, para el pull request #17 de `citas-clinica`:

1. Al abrirse el PR, el worker construye el artefacto y levanta el servicio en un puerto local, por ejemplo `127.0.0.1:8117` (8100 más el número del PR).
2. Crea una base de datos nueva, aplica **todas** las migraciones desde cero (eso prueba que `001` y `002` funcionan juntas) y carga los datos de prueba.
3. Publica la dirección en el PR. Lucía la abre, prueba, y su aprobación queda atada al digest del artefacto que vio.
4. Al cerrarse el PR, el entorno y su base se destruyen. Un límite de vida (24 horas) evita que se acumulen los olvidados.

*Diagrama: **El ciclo de vida de una vista previa.** Cuatro momentos sobre una línea de tiempo: se abre el PR y se construye el artefacto; se crea una base nueva con migraciones desde cero y datos sintéticos; Lucía prueba la dirección y aprueba el digest que vio; se cierra el PR y todo se destruye. Debajo, las reglas que lo hacen seguro: ningún dato real entra, ningún secreto de producción llega y la vida máxima es de 24 horas.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/23-web-app-factory.html#23-diagrama-3))

Cuidado con dos cosas. Una vista previa **no es staging**: no comparte base con él y no se promueve a nada. Y consume recursos: el límite de entornos simultáneos y de vida es una política de **FinOps** (*Financial Operations*, gestión del costo de la nube), no un detalle (capítulo 20).

## Banderas de funcionalidad con Unleash y despliegues graduales

Una **bandera de funcionalidad** (*feature flag*) es un interruptor en el código: la función nueva está desplegada, pero solo se enciende para quien la bandera decida. Separa dos cosas que antes iban juntas: **desplegar** (poner el código en producción) y **lanzar** (que los usuarios lo vean). Cómo funcionan las banderas y los canarios en general lo cuenta DevOps, en [su capítulo de entrega continua](https://aaramirez.github.io/devops/06-entrega-continua.html). Aquí importa lo que agrega la fábrica.

**Unleash** es un servicio de banderas de código abierto, uno de los ejemplos del mercado (otro camino es usar OpenFeature, el estándar abierto para la API de banderas, con el servicio que se prefiera). Sus *estrategias de activación* (*activation strategies*) incluyen el despliegue gradual por porcentaje, con una regla de **permanencia** (*stickiness*): el mismo paciente ve siempre lo mismo mientras el porcentaje no cambie, para que la pantalla no «parpadee» entre una visita y otra.

En la fábrica, la bandera es parte de la misión:

- La crea `backend-developer` junto con el código: `cancelar-con-deshacer`, con un **responsable** (Lucía) y una **fecha de vencimiento**, 30 de abril de 2027. Una bandera que no se retira se vuelve deuda técnica; el agente de mantenimiento (capítulo 18) abre una misión de limpieza cuando vence.
- **Cambiar la bandera en producción es una acción de producción.** Pasar de 10 % a 50 % lo hace el release engine con la aprobación que dice el plan, no el agente de desarrollo. Llevarla a 0 %, el apagado de emergencia, sí puede dispararse solo cuando el monitor lo pide.
- El plan de la misión dice los escalones (10 %, 50 %, 100 %) y qué se mira en cada uno: la tasa de errores de las rutas de cancelación, medida por el monitor del capítulo 18.

El segundo laboratorio de este capítulo muestra cómo cambia el daño de un defecto según el porcentaje y si hay un apagado automático.

## Rollback con datos: cuando restaurar el código no basta

El capítulo 15 mostró el rollback de un sitio: cambiar un puntero a un release anterior. Con una base de datos, ese gesto no alcanza por una razón simple: **el release anterior no sabe de lo que pasó en la base desde entonces**.

Tomemos M-0101. El release `r-0002` aplica la migración `002`, que agrega dos columnas. Pasan veinte minutos y los pacientes hacen cancelaciones que guardan `cancelada_en` y `cargo_usd`. Aparece un defecto y la fábrica quiere volver a `r-0001`. ¿Qué pasa?

- Si la migración fue **aditiva** (el caso de M-0101), el código viejo simplemente ignora las columnas nuevas. Volver a `r-0001` por puntero funciona, no se pierde nada, y el registro del cargo queda en la base para cuando se vuelva a avanzar.
- Si la migración hubiera sido **destructiva** (por ejemplo, borrar la columna `estado` y deducir la cancelación de `cancelada_en`), el código viejo se rompe: busca una columna que ya no existe. Y restaurar la copia de seguridad hace correr el código viejo, pero **borra todas las citas hechas desde la copia**.

De ahí sale la disciplina que la fábrica impone, llamada **expandir y contraer** (*expand and contract*, también «cambio en paralelo», *parallel change*):

1. **Expandir:** el release `r-0002` agrega lo nuevo **sin quitar nada**. Código viejo y nuevo conviven con la misma base.
2. **Migrar los datos** y dejar que el código nuevo se use.
3. **Contraer:** solo en un release posterior (`r-0003`, cuando `r-0002` lleva días estable), una migración retira lo viejo. Esa sí es destructiva y pide aprobación.

Cada release registra, en su ficha, si se puede volver atrás con solo cambiar el código:

```
release: r-0002
product: citas-clinica
artifact: sha256:5b21c8d4e7a0
migration: 002_cancelar_con_deshacer
migrationKind: additive
rollbackByPointer: true
backup: pre-r-0002 (2027-03-08T08:55:00-05:00)
```

*Diagrama: **Expandir y contraer en tres releases.** Tres columnas, `r-0001`, `r-0002` y `r-0003`, con lo que cada una hace en la base: `r-0001` tiene la columna `estado`; `r-0002` agrega `cancelada_en` y `cargo_usd` sin quitar nada (en verde: se puede volver a `r-0001` cambiando el puntero); `r-0003`, días después, retira lo viejo (en rojo: ya no hay vuelta por puntero y se pide aprobación). Una flecha marca el rollback seguro; otra, el rollback con copia, que pierde las citas hechas desde la copia.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/23-web-app-factory.html#23-diagrama-4))

La decisión de **restaurar datos** es siempre humana y de último recurso, porque cuesta información: el primer laboratorio muestra cuánto. Antes de restaurar, la fábrica prefiere un **arreglo hacia adelante** (*fix forward*): un release nuevo con la corrección, que conserva todo lo escrito.

*Diagrama: **Tres formas de recuperarse y qué cuesta cada una.** Tres columnas: volver por puntero (instantáneo, sin pérdida, solo si la migración fue aditiva), restaurar la copia (rápido, pero se pierden las citas hechas desde la copia, y exige una persona) y corregir hacia adelante (el más lento, sin pérdida, sirve en los dos casos). Debajo de cada una, quién debe autorizarla.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/23-web-app-factory.html#23-diagrama-5))

> **Laboratorio interactivo: La línea full-stack: una misión con migración de base de datos; elige rollback de código o de datos y mira el resultado**
>
> Elige el tipo de migración de M-0101, los minutos que pasaron desde que se aplicó y la acción de recuperación. Mira si el código vuelve a funcionar, cuántas citas se pierden y qué dice la política.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/23-web-app-factory.html#23-lab-1

> **Laboratorio interactivo: Enciende una bandera para el 10 %, 50 % y 100 % de los usuarios y mira los errores**
>
> La bandera `cancelar-con-deshacer` tiene un defecto que falla en una parte de las cancelaciones. Elige el escalón y mira, hora por hora, cuántas sesiones de la app resultan afectadas con y sin apagado automático.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/23-web-app-factory.html#23-lab-2

### Práctica (en la terminal): Una API con Fastify y SQLite, su migración y una prueba de contrato

Vas a construir `citas-clinica` en pequeño: la API de citas, dos migraciones y diez pruebas que comparan cada respuesta con el contrato. Solo usa la red para instalar Fastify, y no pide claves. Necesitas Node 22.13 o más nuevo (en esta práctica, la 24) porque usa `node:sqlite`, que viene incluido, y npm. Trabaja en `fabrica-practicas/cap23/` dentro de tu carpeta personal.

Crea la carpeta, entra a ella e instala Fastify:

```
mkdir -p fabrica-practicas/cap23/migraciones
cd fabrica-practicas/cap23
npm init -y
npm pkg set type=module
npm install fastify
```

Crea `migraciones/001_citas.sql`:

```
CREATE TABLE citas (
  id        INTEGER PRIMARY KEY AUTOINCREMENT,
  paciente  TEXT NOT NULL,
  servicio  TEXT NOT NULL,
  inicio    TEXT NOT NULL,
  dia       TEXT NOT NULL,
  estado    TEXT NOT NULL DEFAULT 'activa' CHECK (estado IN ('activa', 'cancelada')),
  creada_en TEXT NOT NULL
);
CREATE UNIQUE INDEX una_cita_por_dia ON citas (paciente, dia) WHERE estado = 'activa';
```

Crea `migraciones/002_cancelar_con_deshacer.sql`:

```
ALTER TABLE citas ADD COLUMN cancelada_en TEXT;
ALTER TABLE citas ADD COLUMN cargo_usd REAL NOT NULL DEFAULT 0;
UPDATE citas SET cancelada_en = creada_en WHERE estado = 'cancelada';
```

Crea `migrar.mjs`, que aplica en orden las migraciones que faltan:

```
// migrar.mjs: aplica en orden las migraciones que faltan y anota cuáles se aplicaron
import { DatabaseSync } from 'node:sqlite';
import { readdirSync, readFileSync } from 'node:fs';
import { pathToFileURL } from 'node:url';

const CARPETA = new URL('./migraciones/', import.meta.url);

export function migrar(db, hasta = Infinity) {
  db.exec('CREATE TABLE IF NOT EXISTS migraciones (version INTEGER PRIMARY KEY, nombre TEXT NOT NULL)');
  const hechas = new Set(db.prepare('SELECT version FROM migraciones').all().map((f) => f.version));
  const aplicadas = [];
  for (const archivo of readdirSync(CARPETA).filter((f) => f.endsWith('.sql')).sort()) {
    const version = parseInt(archivo, 10);
    if (version > hasta || hechas.has(version)) continue;
    db.exec('BEGIN');
    try {
      db.exec(readFileSync(new URL(archivo, CARPETA), 'utf8'));
      db.prepare('INSERT INTO migraciones (version, nombre) VALUES (?, ?)').run(version, archivo);
      db.exec('COMMIT');
    } catch (e) {
      db.exec('ROLLBACK');
      throw e;
    }
    aplicadas.push(archivo);
  }
  return aplicadas;
}

// Uso: node migrar.mjs [hasta]
if (import.meta.url === pathToFileURL(process.argv[1]).href) {
  const db = new DatabaseSync('citas.db');
  const hasta = process.argv[2] ? Number(process.argv[2]) : Infinity;
  console.log('aplicadas:', migrar(db, hasta).join(', ') || '(ninguna)');
  console.log('columnas:', db.prepare('PRAGMA table_info(citas)').all().map((c) => c.name).join(', '));
  console.log('filas:');
  for (const f of db.prepare('SELECT * FROM citas ORDER BY id').all()) console.log(' ', JSON.stringify(f));
}
```

Crea `contrato.mjs`, el contrato que se escribe antes que el servidor:

```
// contrato.mjs: el contrato de la API de citas, escrito antes que el código
export const SERVICIOS = {
  'consulta-general': { minutos: 30, precio: 25 },
  control: { minutos: 15, precio: 15 },
  vacunacion: { minutos: 15, precio: 10 },
};

const cita = {
  type: 'object',
  required: ['id', 'paciente', 'servicio', 'inicio', 'estado', 'cancelada_en', 'cargo_usd'],
  properties: {
    id: { type: 'integer' },
    paciente: { type: 'string' },
    servicio: { type: 'string', enum: Object.keys(SERVICIOS) },
    inicio: { type: 'string' },
    estado: { type: 'string', enum: ['activa', 'cancelada'] },
    cancelada_en: { type: ['string', 'null'] },
    cargo_usd: { type: 'number' },
  },
};
const error = {
  type: 'object',
  required: ['error'],
  properties: {
    error: {
      type: 'object',
      required: ['codigo', 'mensaje'],
      properties: { codigo: { type: 'string' }, mensaje: { type: 'string' } },
    },
  },
};

export const contrato = {
  'POST /citas': {
    cuerpo: {
      type: 'object',
      required: ['paciente', 'servicio', 'inicio'],
      additionalProperties: false,
      properties: {
        paciente: { type: 'string', pattern: '^P-[0-9]+$' },
        servicio: { type: 'string', enum: Object.keys(SERVICIOS) },
        inicio: { type: 'string', pattern: '^\\d{4}-\\d{2}-\\d{2}T\\d{2}:\\d{2}:00-05:00$' },
      },
    },
    respuestas: { 201: cita, 400: error, 409: error, 422: error },
  },
  'GET /citas/:id': { respuestas: { 200: cita, 404: error } },
  'POST /citas/:id/cancelaciones': { respuestas: { 200: cita, 404: error, 409: error } },
  'DELETE /citas/:id/cancelaciones/actual': { respuestas: { 200: cita, 404: error, 409: error } },
};
```

Crea `servidor.mjs`, que cumple el contrato y aplica las reglas de la clínica:

```
// servidor.mjs: la API de citas de Clínica Ejemplo (Fastify + SQLite)
import Fastify from 'fastify';
import { DatabaseSync } from 'node:sqlite';
import { pathToFileURL } from 'node:url';
import { contrato, SERVICIOS } from './contrato.mjs';

const HORA = 3_600_000;
const PLAZO_DESHACER = 10 * 60_000; // 10 minutos

export function crearServidor(db, { ahora = () => new Date() } = {}) {
  const app = Fastify();
  const falla = (reply, estado, codigo, mensaje) => reply.code(estado).send({ error: { codigo, mensaje } });
  const buscar = (id) => db.prepare('SELECT * FROM citas WHERE id = ?').get(id);
  const otraActiva = (c) =>
    db.prepare("SELECT id FROM citas WHERE paciente = ? AND dia = ? AND estado = 'activa' AND id != ?").get(c.paciente, c.dia, c.id ?? 0);

  app.setErrorHandler((err, _req, reply) =>
    err.validation ? falla(reply, 400, 'solicitud-invalida', err.message) : falla(reply, 500, 'error-interno', 'Algo salió mal'));

  const ruta = (clave) => {
    const c = contrato[clave];
    return { schema: { ...(c.cuerpo ? { body: c.cuerpo } : {}), response: c.respuestas } };
  };

  app.post('/citas', ruta('POST /citas'), (req, reply) => {
    const { paciente, servicio, inicio } = req.body;
    if (new Date(inicio) - ahora() < 2 * HORA) return falla(reply, 422, 'anticipacion-insuficiente', 'Se reserva con al menos 2 horas de anticipación');
    const dia = inicio.slice(0, 10);
    if (otraActiva({ paciente, dia })) return falla(reply, 409, 'ya-tiene-cita-ese-dia', 'El paciente ya tiene una cita ese día');
    const r = db.prepare('INSERT INTO citas (paciente, servicio, inicio, dia, creada_en) VALUES (?, ?, ?, ?, ?)')
      .run(paciente, servicio, inicio, dia, ahora().toISOString());
    return reply.code(201).send(buscar(Number(r.lastInsertRowid)));
  });

  app.get('/citas/:id', ruta('GET /citas/:id'), (req, reply) => {
    const c = buscar(Number(req.params.id));
    return c ? c : falla(reply, 404, 'cita-no-encontrada', 'No existe esa cita');
  });

  app.post('/citas/:id/cancelaciones', ruta('POST /citas/:id/cancelaciones'), (req, reply) => {
    const c = buscar(Number(req.params.id));
    if (!c) return falla(reply, 404, 'cita-no-encontrada', 'No existe esa cita');
    if (c.estado !== 'activa') return falla(reply, 409, 'cita-no-activa', 'La cita ya está cancelada');
    const horas = (new Date(c.inicio) - ahora()) / HORA;
    if (horas <= 0) return falla(reply, 409, 'cita-pasada', 'La cita ya pasó');
    const cargo = horas >= 24 ? 0 : SERVICIOS[c.servicio].precio / 2; // sin cargo hasta 24 h antes; después, la mitad
    db.prepare("UPDATE citas SET estado = 'cancelada', cancelada_en = ?, cargo_usd = ? WHERE id = ?").run(ahora().toISOString(), cargo, c.id);
    return buscar(c.id);
  });

  app.delete('/citas/:id/cancelaciones/actual', ruta('DELETE /citas/:id/cancelaciones/actual'), (req, reply) => {
    const c = buscar(Number(req.params.id));
    if (!c) return falla(reply, 404, 'cita-no-encontrada', 'No existe esa cita');
    if (c.estado !== 'cancelada') return falla(reply, 409, 'sin-cancelacion', 'La cita no está cancelada');
    if (ahora() - new Date(c.cancelada_en) > PLAZO_DESHACER) return falla(reply, 409, 'plazo-de-deshacer-vencido', 'Solo se deshace dentro de los 10 minutos');
    if (otraActiva(c)) return falla(reply, 409, 'ya-tiene-cita-ese-dia', 'El paciente ya reservó otra cita ese día');
    db.prepare("UPDATE citas SET estado = 'activa', cancelada_en = NULL, cargo_usd = 0 WHERE id = ?").run(c.id);
    return buscar(c.id);
  });

  return app;
}

// Uso: node servidor.mjs   (escucha en 127.0.0.1:8091)
if (import.meta.url === pathToFileURL(process.argv[1]).href) {
  const app = crearServidor(new DatabaseSync('citas.db'));
  await app.listen({ host: '127.0.0.1', port: 8091 });
  console.log('citas-clinica escucha en http://127.0.0.1:8091');
}
```

Crea `contrato.test.mjs`, las pruebas de contrato. Cada llamada comprueba que el estado esté declarado en el contrato y que el cuerpo lo cumpla:

```
// contrato.test.mjs: cada respuesta se compara con el contrato y se prueban las reglas de la clínica
import test from 'node:test';
import assert from 'node:assert/strict';
import { DatabaseSync } from 'node:sqlite';
import { migrar } from './migrar.mjs';
import { crearServidor } from './servidor.mjs';
import { contrato } from './contrato.mjs';

const reloj = { ahora: new Date('2027-03-08T09:00:00-05:00') }; // lunes, hora de Quito

function nuevoServidor() {
  const db = new DatabaseSync(':memory:');
  migrar(db);
  reloj.ahora = new Date('2027-03-08T09:00:00-05:00');
  return crearServidor(db, { ahora: () => reloj.ahora });
}

// Devuelve los problemas de un valor frente a un esquema (tipo, enum y campos obligatorios)
function problemas(esquema, valor, donde = 'respuesta') {
  const tipos = [].concat(esquema.type);
  const real = valor === null ? 'null' : Number.isInteger(valor) ? 'integer' : typeof valor;
  if (!tipos.includes(real) && !(real === 'integer' && tipos.includes('number'))) return [`${donde}: se esperaba ${tipos}, llegó ${real}`];
  if (esquema.enum && !esquema.enum.includes(valor)) return [`${donde}: «${valor}» no está en ${esquema.enum}`];
  if (real !== 'object') return [];
  const lista = (esquema.required ?? []).filter((k) => !(k in valor)).map((k) => `${donde}.${k}: falta`);
  for (const [k, sub] of Object.entries(esquema.properties ?? {})) if (k in valor) lista.push(...problemas(sub, valor[k], `${donde}.${k}`));
  return lista;
}

async function llamar(app, clave, url, payload) {
  const [metodo] = clave.split(' ');
  const r = await app.inject({ method: metodo, url, payload });
  const esquema = contrato[clave].respuestas[r.statusCode];
  assert.ok(esquema, `${clave} respondió ${r.statusCode}, que el contrato no declara`);
  assert.deepEqual(problemas(esquema, r.json()), [], `${clave} no cumple el contrato`);
  return { estado: r.statusCode, cuerpo: r.json() };
}

const reservar = (app, inicio, paciente = 'P-0042', servicio = 'consulta-general') =>
  llamar(app, 'POST /citas', '/citas', { paciente, servicio, inicio });

test('reserva con 3 horas de anticipación', async () => {
  const r = await reservar(nuevoServidor(), '2027-03-08T12:00:00-05:00');
  assert.equal(r.estado, 201);
  assert.equal(r.cuerpo.estado, 'activa');
});

test('rechaza con 1 hora de anticipación', async () => {
  const r = await reservar(nuevoServidor(), '2027-03-08T10:00:00-05:00');
  assert.equal(r.estado, 422);
  assert.equal(r.cuerpo.error.codigo, 'anticipacion-insuficiente');
});

test('una cita por paciente por día', async () => {
  const app = nuevoServidor();
  await reservar(app, '2027-03-09T10:00:00-05:00');
  const r = await reservar(app, '2027-03-09T15:00:00-05:00');
  assert.equal(r.estado, 409);
  assert.equal(r.cuerpo.error.codigo, 'ya-tiene-cita-ese-dia');
});

test('un cuerpo inválido da 400 con el sobre de error', async () => {
  const r = await reservar(nuevoServidor(), '2027-03-09T10:00:00-05:00', 'P-0042', 'cirugia');
  assert.equal(r.estado, 400);
  assert.equal(r.cuerpo.error.codigo, 'solicitud-invalida');
});

test('cancelar con más de 24 horas no cobra', async () => {
  const app = nuevoServidor();
  const { cuerpo } = await reservar(app, '2027-03-10T10:00:00-05:00');
  const r = await llamar(app, 'POST /citas/:id/cancelaciones', `/citas/${cuerpo.id}/cancelaciones`);
  assert.equal(r.estado, 200);
  assert.equal(r.cuerpo.estado, 'cancelada');
  assert.equal(r.cuerpo.cargo_usd, 0);
});

test('cancelar con menos de 24 horas cobra la mitad del servicio', async () => {
  const app = nuevoServidor();
  const { cuerpo } = await reservar(app, '2027-03-08T20:00:00-05:00');
  const r = await llamar(app, 'POST /citas/:id/cancelaciones', `/citas/${cuerpo.id}/cancelaciones`);
  assert.equal(r.cuerpo.cargo_usd, 12.5);
});

test('deshacer dentro de 10 minutos restaura la cita y quita el cargo', async () => {
  const app = nuevoServidor();
  const { cuerpo } = await reservar(app, '2027-03-08T20:00:00-05:00');
  await llamar(app, 'POST /citas/:id/cancelaciones', `/citas/${cuerpo.id}/cancelaciones`);
  reloj.ahora = new Date('2027-03-08T09:08:00-05:00');
  const r = await llamar(app, 'DELETE /citas/:id/cancelaciones/actual', `/citas/${cuerpo.id}/cancelaciones/actual`);
  assert.equal(r.estado, 200);
  assert.equal(r.cuerpo.estado, 'activa');
  assert.equal(r.cuerpo.cancelada_en, null);
  assert.equal(r.cuerpo.cargo_usd, 0);
});

test('deshacer después de 10 minutos ya no se puede', async () => {
  const app = nuevoServidor();
  const { cuerpo } = await reservar(app, '2027-03-09T10:00:00-05:00');
  await llamar(app, 'POST /citas/:id/cancelaciones', `/citas/${cuerpo.id}/cancelaciones`);
  reloj.ahora = new Date('2027-03-08T09:11:00-05:00');
  const r = await llamar(app, 'DELETE /citas/:id/cancelaciones/actual', `/citas/${cuerpo.id}/cancelaciones/actual`);
  assert.equal(r.estado, 409);
  assert.equal(r.cuerpo.error.codigo, 'plazo-de-deshacer-vencido');
});

test('no se deshace si el paciente ya reservó otra cita ese día', async () => {
  const app = nuevoServidor();
  const { cuerpo } = await reservar(app, '2027-03-09T10:00:00-05:00');
  await llamar(app, 'POST /citas/:id/cancelaciones', `/citas/${cuerpo.id}/cancelaciones`);
  await reservar(app, '2027-03-09T15:00:00-05:00');
  const r = await llamar(app, 'DELETE /citas/:id/cancelaciones/actual', `/citas/${cuerpo.id}/cancelaciones/actual`);
  assert.equal(r.estado, 409);
  assert.equal(r.cuerpo.error.codigo, 'ya-tiene-cita-ese-dia');
});

test('una cita que no existe da 404', async () => {
  const r = await llamar(nuevoServidor(), 'GET /citas/:id', '/citas/999');
  assert.equal(r.estado, 404);
});
```

Corre las pruebas:

```
node --test
```

Ahora mira la migración sobre una base con datos viejos. Crea `sembrar.mjs`, que guarda dos citas de la versión anterior:

```
// sembrar.mjs: dos citas de la versión anterior de la base (antes de la migración 002)
import { DatabaseSync } from 'node:sqlite';
const db = new DatabaseSync('citas.db');
const f = db.prepare('INSERT INTO citas (paciente, servicio, inicio, dia, estado, creada_en) VALUES (?, ?, ?, ?, ?, ?)');
f.run('P-0042', 'consulta-general', '2027-03-09T10:00:00-05:00', '2027-03-09', 'activa', '2027-03-05T15:20:00Z');
f.run('P-0107', 'vacunacion', '2027-03-09T11:00:00-05:00', '2027-03-09', 'cancelada', '2027-03-05T16:45:00Z');
console.log('sembradas 2 citas');
```

Aplica solo la primera migración, siembra las filas y aplica la segunda:

```
node migrar.mjs 1
node sembrar.mjs
node migrar.mjs
```

1. En las pruebas, mira que cada respuesta pasó por `llamar`, que verifica el estado y el cuerpo contra el contrato.
2. En `servidor.mjs`, cambia `precio / 2` por `precio / 3` y vuelve a correr `node --test`: la prueba del cobro debe fallar. Devuélvelo.
3. En `contrato.mjs`, quita `'cancelada'` de la lista `enum` de `estado` y corre las pruebas: ¿cuáles fallan y qué dice el mensaje? Devuélvelo.
4. En la salida de la tercera orden, mira la fila de `P-0107`: la migración rellenó `cancelada_en` con la fecha de creación. Corre `node migrar.mjs` otra vez y comprueba que ahora dice `(ninguna)`.
5. Opcional: arranca `node servidor.mjs` y abre `http://127.0.0.1:8091/citas/1` en el navegador. Detén el servidor con Ctrl+C.

**Qué observar:** la prueba de contrato no pregunta «¿funcionó?», pregunta «¿respondió lo que prometió?»: un campo que falta, un tipo equivocado o un valor fuera de la lista rompen la prueba aunque el estado sea correcto. La migración es repetible (la segunda vez no hace nada) y las filas viejas sobreviven con valores razonables en las columnas nuevas. Si Node avisa que `SQLite` es experimental, es normal en algunas versiones.

> **Un caso real.** Un patrón que se repite en equipos de producto: una versión nueva rompe algo, alguien decide «volver al respaldo de esta mañana» y el servicio vuelve a funcionar, pero las reservas, los pagos o los registros de las últimas horas desaparecen. Nadie lo había calculado porque el plan de reversión decía «restaurar la versión anterior». Los equipos que lo evitan hacen dos cosas: diseñan cada cambio de base para que la versión anterior siga funcionando, y escriben en la ficha del release si hay vuelta por puntero o no.

Con esto la línea full-stack tiene lo que le faltaba a la de sitios: contrato antes del código, migraciones con su propio carril, un lugar donde probar cada cambio y una recuperación que respeta los datos. Falta ver cómo la fábrica llega a un teléfono, que agrega una puerta más: la tienda de aplicaciones.

**Contratos primero y entornos de vista previa por cambio.**

### Pruébate

- **¿Por qué la fábrica pide el contrato de la API antes de escribir el servicio?**
  Respuesta: Porque el backend y el frontend pueden trabajar a la vez contra el mismo documento, y porque las pruebas de contrato comparan cada respuesta real con lo que el contrato promete. El digest del contrato también es lo que aprueba la persona.
- **¿Qué diferencia hay entre una migración aditiva y una destructiva, y qué hace la política con cada una?**
  Respuesta: La aditiva agrega sin quitar (una columna con valor por defecto) y sigue el flujo normal. La destructiva borra, renombra o cambia un tipo, y se detiene hasta que una persona la apruebe.
- **¿Por qué un rollback por puntero funciona con la migración de M-0101 pero no con una que borre la columna `estado`?**
  Respuesta: Porque el código viejo ignora las columnas nuevas, pero se rompe si le quitan una que usa. Con una migración destructiva hay que restaurar datos (y se pierde lo escrito después de la copia) o corregir hacia adelante.
- **¿Para qué sirve la bandera `cancelar-con-deshacer` si el código ya está desplegado?**
  Respuesta: Para separar desplegar de lanzar: el código está en producción, pero solo lo ven el porcentaje de pacientes que la bandera decide, y se puede apagar sin un despliegue.
- **¿Por qué una vista previa nunca usa datos reales ni secretos de producción?**
  Respuesta: Porque es un entorno temporal y barato de crear, con controles más flojos que producción. Se llena con datos sintéticos y con secretos propios para que nada sensible quede ahí.
- **¿Qué prueba negativa exige la fábrica para cada ruta con datos de pacientes?**
  Respuesta: Que un paciente no pueda ver ni cancelar la cita de otro: debe responder 403 o 404, nunca 200.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los contratos dirigidos por el consumidor (*consumer-driven contracts*) y en qué se diferencian de escribir el contrato primero en OpenAPI?
   Pista: busca «consumer-driven contract testing Pact».
2. ¿Qué es OpenID Connect y cómo se relaciona con OAuth 2.0?
   Pista: busca «OpenID Connect vs OAuth 2.0».
3. ¿Qué problema de dependencia de un proveedor resuelve OpenFeature y qué es un *provider*?
   Pista: busca «OpenFeature provider».
4. ¿Qué es un *connection pool* y por qué una vista previa por pull request puede agotar las conexiones de una base compartida?
5. ¿Cómo funcionan las copias de seguridad continuas de PostgreSQL con archivado de WAL y qué es la recuperación a un punto en el tiempo?
   Pista: busca «PostgreSQL point-in-time recovery».

### Para saber más

- [Parallel Change (expandir y contraer)](https://martinfowler.com/bliki/ParallelChange.html) · lectura, en inglés
- [Evolutionary Database Design](https://martinfowler.com/articles/evodb.html) · artículo, en inglés
- [Documentación de Fastify](https://fastify.dev/docs/latest/) · documentación, en inglés
- [Módulo node:sqlite](https://nodejs.org/api/sqlite.html) · documentación, en inglés
- [Documentación de Unleash](https://docs.getunleash.io/) · documentación, en inglés
- [Documentación de Pact](https://docs.pact.io/) · documentación, en inglés
