---
titulo: "Identidad, secretos y políticas"
curso: "Fábricas de software"
posicion: "Capítulo 19 de 26"
url: https://aaramirez.github.io/fabricas-de-software/19-identidad-secretos-politicas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Identidad, secretos y políticas

*Una fábrica con agentes hace cosas con dinero, con claves y con el nombre de personas reales. Este capítulo responde tres preguntas que sostienen todo lo demás: quién es cada quien, qué secretos puede tocar y quién decide, con reglas escritas, qué está permitido.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/19-identidad-secretos-politicas.html.

## Tres identidades: humana, de agente y de servicio

Cuando Lucía Paredes aprobó el release `r-0001` en el capítulo 13, la fábrica anotó que lo hizo **Lucía**, con su identidad de persona, y no «alguien con el permiso de aprobar». Esa diferencia parece formalidad hasta que algo sale mal: si un sitio publicó un precio equivocado, alguien preguntará quién lo aprobó, si un agente lo propuso y qué servicio lo publicó. Un registro de auditoría solo vale lo que valen sus identidades: con una cuenta compartida, no responde nada.

Por eso la fábrica distingue **tres tipos de identidad** (*identity*) y no deja que se mezclen:

- **Humana** (*human*): una persona. Lucía Paredes, Joaquín Ferrer, Rocío Andrade, Gaspar Rebolledo, Damián Sepúlveda. Entra con su cuenta, con **autenticación de varios factores** (*MFA*, contraseña más un segundo elemento), y tiene **roles** (`product-owner` de un producto, `platform-engineer`, `security-reviewer`). Solo las personas aprueban.
- **De agente** (*agent*): no es una persona ni una cuenta permanente. Es la identidad de **una tarea concreta** de un agente concreto: `static-web-developer@0.1.0`, en la tarea 3 de la misión M-0002, dentro de su espacio de trabajo. La emite la plataforma cuando la tarea arranca, dura lo que dura la tarea y no puede renovarse sola. Se emite a nombre de la cuenta de servicio del agente (`svc-static-web-developer`, `svc-qa-reviewer`): la cuenta dice qué rol cumple y el token (una credencial digital de vida corta) dice **para qué tarea**.
- **De servicio** (*service*): un componente de la fábrica que actúa por sí mismo. El plano de control, el *worker* (el programa que ejecuta las tareas), el motor de releases, la puerta de modelos, la puerta de herramientas. Cada uno tiene su **propia** identidad, con **sus propios** permisos mínimos. Solo `svc-release-engine`, por ejemplo, puede escribir en `main` y mover el puntero de producción.

> **Imagínalo así.** Un edificio de oficinas tiene tres credenciales. Los empleados, su tarjeta personal, con la que rinden cuentas. Las visitas, un gafete temporal, válido hoy, para dos pisos y con acompañante. Las empresas de limpieza o de ascensores, una tarjeta de servicio con horarios y zonas fijos. Si alguien presta su tarjeta personal a una visita «para que no haga fila», el edificio ya no sabe quién entró.

La regla que ordena todo el diseño, y que el diseño de la fábrica pone por escrito, es esta: **la identidad real se deriva de una credencial verificada, no de un campo que declare quien llama.** Si una petición dice `"actor": "lucia.paredes"` en su cuerpo, eso es una afirmación, no una prueba. La fábrica ignora los campos de identidad del cuerpo y mira solo la credencial con la que la petición llegó.

|  | Humana | De agente | De servicio |
|---|---|---|---|
| Ejemplo | `lucia.paredes` | `svc-static-web-developer`, tarea de M-0002 | `svc-release-engine` |
| Cómo prueba quién es | Cuenta con MFA, por el navegador | Token de tarea que emite la plataforma | Credencial propia del servicio |
| Cuánto dura | Una sesión | Lo que la tarea | Unos minutos, y se renueva sola |
| Qué puede hacer | Aprobar, pedir, administrar | Solo lo que dicen su definición y su misión | Solo su función, sin más |
| Qué no puede | Saltarse una política | Aprobar, publicar, leer secretos | Hacer de otro servicio |

El error típico es el atajo: el agente trabaja con el token personal del ingeniero de plataforma «porque era lo más rápido». Hasta que la auditoría dice que Gaspar Rebolledo empujó un cambio a las tres de la mañana. No fue Gaspar: fue un agente con su token, que tiene todos los permisos de Gaspar, y la fábrica no puede decir que «no debió» hacerlo.

*Diagrama: **Tres identidades, tres caminos.** Tres columnas. Humana: una persona entra por el navegador con MFA y recibe un token con sus roles; su permiso es aprobar. De agente: la plataforma, al arrancar la tarea, emite un token atado a la misión, la tarea, la versión del agente y el espacio de trabajo; su permiso es solo lo que dice su definición. De servicio: un componente se identifica con su propia credencial y obtiene un token breve; su permiso es solo su función. Abajo, una franja común: las tres identidades terminan escribiendo, con su tipo, en el mismo registro de auditoría.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/19-identidad-secretos-politicas.html#19-diagrama-1))

La fábrica **no inventa** la identidad de la empresa. Si la organización ya tiene un directorio de personas y un inicio de sesión único (*SSO*: entras una vez y sirve para todas las aplicaciones), la fábrica se conecta a él. Diseñar esa identidad para toda una empresa es de otro curso: [Plataforma agéntica empresarial](https://aaramirez.github.io/plataforma-agentica-empresarial/temario.html). Aquí importa el ángulo de la fábrica: qué identidades hacen falta y qué se le permite a cada una.

## Keycloak para personas y servicios

**Keycloak** (sistema de código abierto de gestión de identidades y accesos, *IAM*, *identity and access management*) es el candidato de la fábrica para guardar las cuentas y emitir las credenciales de personas y de servicios. Es un ejemplo del mercado: la fábrica solo necesita algo que hable los estándares **OpenID Connect** (la capa que dice quién es el usuario) y **OAuth 2.0** (el estándar para dar acceso con tokens), y Keycloak lo hace. Sus ideas principales:

- Un **reino** (*realm*) es un espacio aislado de usuarios, roles y aplicaciones. La fábrica usa uno, `fabrica`.
- Los **usuarios** son las personas; los **roles** son lo que pueden hacer. En la fábrica, un rol lleva el producto: `product-owner:sitio-clinica` es Lucía; `product-owner:pagina-rocio` es Rocío, y aprobar una de las dos cosas **no** permite aprobar la otra. Hay también roles de toda la fábrica: Lucía tiene `quality-exceptions`, que le permite aprobar excepciones de accesibilidad y rendimiento de cualquier producto (también de `pagina-rocio`), pero no la producción de ese producto, que aprueba Rocío.
- Los **clientes** (*clients*) son las aplicaciones que piden credenciales: el portal de la fábrica, la CLI `factory` (*command-line interface*, la herramienta que se usa desde la terminal), cada servicio.

Hay dos caminos para obtener credenciales:

1. **Personas.** Lucía abre el portal o corre `factory login`; el navegador la lleva a Keycloak, ella entra con su clave y su segundo factor, y la aplicación recibe un **token de acceso** (*access token*), un **JWT** (*JSON Web Token*): un texto firmado digitalmente que lleva dentro datos sobre quién es. Un token se parece a esto una vez decodificado:

```
{
  "iss": "https://identidad.codigo.ejemplo.com/realms/fabrica",
  "sub": "u-lucia-paredes",
  "aud": "factory-control-plane",
  "preferred_username": "lucia.paredes",
  "iat": 1801514400,
  "exp": 1801514700,
  "roles": [
    "product-owner:sitio-clinica",
    "product-owner:citas-clinica",
    "quality-exceptions"
  ]
}
```

Por omisión, Keycloak pone los roles de reino dentro de `realm_access.roles`; aquí aparecen en `roles`, en la raíz, porque un *protocol mapper* (la regla que decide qué datos lleva el token) los copia.

El plano de control **valida** cada token antes de usarlo: comprueba la firma con las claves públicas del emisor, que el emisor (`iss`) sea el esperado, que esté dirigido a él (`aud`) y que no haya vencido (`exp`: aquí, cinco minutos después de `iat`). Si cualquiera falla, responde 401.

*Diagrama: **Inicio de sesión de una persona.** Tres participantes: el navegador de Lucía, Keycloak y el plano de control. ① El navegador pide entrar; ② Keycloak pide la clave y el segundo factor; ③ Lucía los entrega; ④ Keycloak devuelve un token de acceso firmado y de vida corta. ⑤ El navegador llama al plano de control con el token en la cabecera `Authorization`; ⑥ el plano de control valida firma, emisor, destinatario y vencimiento; ⑦ responde, o responde 401 si algo falla. A la derecha, las dos fases: iniciar sesión (una vez) y usar el token (en cada petición). Un servicio hace lo mismo sin navegador: presenta su credencial de cliente, recibe el token y desde el paso ⑤ todo es igual.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/19-identidad-secretos-politicas.html#19-diagrama-6))

2. **Servicios.** No hay una persona que abra un navegador, así que cada servicio tiene un cliente propio con una **credencial de cliente** (*client credentials*, el flujo de OAuth 2.0 para máquinas; está en el [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749), sección 4.4, y los RFC son los documentos que fijan los estándares de internet): se presenta con su identificador y su secreto, y recibe un token corto. El `svc-release-engine` pide el suyo cada pocos minutos; si lo roban, vale poco.

Para los agentes, el token de tarea no lo pide el agente: **lo emite la plataforma** cuando arranca la tarea y lo entrega al espacio de trabajo. Lleva `mission_id`, `task_id`, la versión del agente y la hora de caducidad. Keycloak soporta el **intercambio de tokens** (*token exchange*, [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693), cambiar un token por otro con menos alcance), pero la fábrica también puede firmar sus tokens de tarea. Lo importante es la propiedad, no la herramienta: **el token de tarea solo sirve para esa tarea, y caduca con ella.**

Una advertencia de realismo: en la versión 0.1, con una sola persona técnica, un usuario local alcanza y Keycloak llega en la fase multiusuario. Lo que no se deja para después es el **contrato**: cada petición lleva una identidad con tipo y nombre, y cada permiso se lee de la credencial. Cuando llega Keycloak, cambia la fuente de las credenciales y no el resto del código.

## OpenBao para secretos, y los secretos que nunca llegan a un agente

Un **secreto** (*secret*) es cualquier dato cuya posesión da poder: la clave del proveedor de modelos, el token que permite empujar código, la llave que firma una app móvil, la contraseña de una base de datos. **OpenBao** (gestor de secretos de código abierto, continuación comunitaria de Vault, bajo la Linux Foundation) es el candidato de la fábrica para guardarlos. Hace tres cosas que ninguna carpeta de archivos hace:

- **Guarda cifrado** y solo entrega a quien su política autoriza: cada identidad lee **solo** su camino (`path`), por ejemplo la puerta de modelos lee `fabrica/proveedores/*` y nadie más (el texto y la figura usan estas rutas lógicas; la política de abajo lleva `data/` por cómo guarda el motor KV v2).
- **Presta con caducidad.** Muchos secretos se entregan como **concesión** (*lease*) con vencimiento: pasado el plazo, dejan de valer aunque alguien los haya copiado. Los **secretos dinámicos** van más lejos: OpenBao crea una contraseña de base de datos nueva, de vida corta, cada vez que se pide, y la borra al vencer.
- **Audita.** Cada lectura queda registrada con quién, qué y cuándo.

Una política de OpenBao escribe en una frase qué se puede leer:

```
path "fabrica/data/proveedores/*" {
  capabilities = ["read"]
}
```

En el motor de secretos KV v2, la API guarda cada secreto bajo `<montaje>/data/<ruta>`; por eso la política escribe `fabrica/data/proveedores/*` para la ruta lógica `fabrica/proveedores/*`.

Ahora, lo importante. De todo lo que guarda OpenBao, la fábrica decide qué **nunca** llega a un agente. El agente no necesita ninguno de estos para trabajar, y es mejor que no pueda tenerlos:

| Secreto | Dónde vive y quién lo usa | Qué ve el agente |
|---|---|---|
| Claves del proveedor de modelos | La puerta de modelos (capítulo 5) | Un alias (`coding-default`), nunca la clave |
| Credencial de Git para empujar | La puerta de herramientas (capítulo 9), con alcance acotado | El resultado de `git push`, no el token |
| Token para promover a producción | `svc-release-engine`, tras la política | Nada: pedir el despliegue es una solicitud |
| Llaves de firma de una app móvil (capítulo 24) | El servicio de firma de apps, con su propio camino en OpenBao | Nada |
| Contraseñas de la base de datos del producto | El entorno donde corre el producto | `process.env.DB_PASSWORD`, sin el valor |

La razón es la de cualquier arnés (el mecanismo está en [Cómo construir un arnés, capítulo 10](https://aaramirez.github.io/arneses/10-credenciales-y-aislamiento.html)): lo que un agente **ve**, puede **repetirlo**, y una instrucción escondida en el repositorio (inyección de prompts, capítulo 9) puede pedírselo. Lo que nunca entra en su contexto no se puede filtrar.

Aquí **el agente ni siquiera necesita el secreto para trabajar**: cuando el desarrollador de M-0002 escribe código que usa una clave, escribe el **nombre** de la variable de entorno, y el valor lo pone el entorno de despliegue. Y si un agente pega una clave en un archivo, la puerta de calidad de secretos (capítulo 14) detiene el cambio **antes** del merge. Si aun así una clave se escapa, la acción es siempre la misma: **revocar y rotar**, no «borrar el commit».

*Diagrama: **Dónde viven los secretos y qué ve el agente.** En el centro, OpenBao con sus caminos. A la izquierda, los cuatro servicios que sí leen secretos, cada uno su camino (rutas lógicas): la puerta de modelos (claves de proveedor), la puerta de herramientas (credencial de Git), el motor de releases (token de despliegue) y el servicio de firma de apps (llaves móviles); cada flecha lleva el plazo de la concesión. A la derecha, el sandbox del agente (el espacio aislado donde trabaja), dentro de un recuadro punteado: solo ve resultados y nombres de variables, y no hay ninguna flecha de OpenBao hacia él. Abajo, la puerta de calidad de secretos como segunda barrera sobre lo que el agente escribe.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/19-identidad-secretos-politicas.html#19-diagrama-2))

## Políticas como código con Open Policy Agent

Falta la tercera pregunta: ¿**quién decide** qué está permitido? Si lo decide el código del orquestador, en un `if` aquí y otro allá, las reglas quedan dispersas y sin forma de probarlas juntas. La fábrica las saca del código y las junta en un lugar: **política como código** (*policy as code*).

**Open Policy Agent** (*OPA*, agente de políticas abiertas; motor de código abierto para decidir si algo está permitido) funciona así: el componente que va a hacer algo, por ejemplo el plano de control antes de crear una misión, no decide por sí mismo. **Pregunta** a OPA enviando un documento JSON (datos en texto, como pares nombre y valor), la **entrada** (*input*), con todo lo relevante: quién pide, qué acción y sobre qué recurso. OPA evalúa las reglas, escritas en un lenguaje declarativo llamado **Rego**, y responde permitir o negar, con razones. Quien preguntó **hace cumplir** la respuesta.

Estas son las reglas de la fábrica que la práctica de abajo hace correr, en miniatura:

```
package fabrica.autorizacion

permisos := {
	"static-web-developer": {"workspace.read", "workspace.write", "test.run"},
	"qa-reviewer": {"workspace.read", "test.run"},
	"maintenance-analyst": {"workspace.read", "mission.propose"},
}

default permitir := false

permitir if {
	count(motivos) == 0
}

permisos_del_actor := object.get(permisos, input.actor.id, set())

motivos contains "el agente no tiene ese permiso" if {
	not input.accion in permisos_del_actor
}

motivos contains "un agente no puede aprobar ni cambiar políticas" if {
	input.accion in {"approval.create", "policy.update"}
	input.actor.tipo == "agent"
}

motivos contains "solo se escribe en la rama de la misión" if {
	input.accion == "workspace.write"
	not input.recurso.rama == concat("/", ["mission", input.mision.id])
}

motivos contains "producción exige la aprobación de una persona" if {
	input.accion == "deploy.promote"
	input.recurso.entorno == "production"
	not input.aprobacion.actor_tipo == "human"
}
```

Tres decisiones de diseño hacen que esta política sea segura, y son las que más se rompen cuando alguien escribe políticas con prisa:

1. **Negar por omisión** (*default deny*). `default permitir := false` dice que todo lo que ninguna regla autorice queda negado. El camino contrario, permitir lo que no se prohibió, deja pasar a cualquier cosa que nadie previó.
2. **Una regla es un motivo para negar.** `permitir` es verdadero solo si **no hay ningún motivo**. Agregar una regla nueva solo puede cerrar más cosas, y cada negación viene con su explicación (`motivos`), que va al registro de auditoría.
3. **Cerrado ante la duda** (*fail closed*). En Rego, si un dato que una regla necesita no existe, la regla **no se cumple**, no «da falso». Por eso `input.recurso.rama != ...` con una solicitud sin `rama` no dispararía el motivo y la solicitud pasaría; la regla correcta, `not input.recurso.rama == ...`, sí dispara si la rama falta. Lo mismo con `object.get(permisos, ..., set())`: un agente que no está en el registro recibe un conjunto vacío, no un error que lo deje pasar. La práctica te muestra el hueco.

Las políticas viven en el monorepo (el repositorio único de la fábrica, capítulo 4), versionadas y revisadas como cualquier código, con **pruebas** (`opa test`) que fijan qué debe permitirse y qué debe negarse. OPA las carga como un paquete de políticas (*bundle*) y las recarga cuando cambian. Quién puede cambiarlas es el tema de la sección 6.

Se pregunta a OPA en la **puerta de herramientas** (capítulo 9), el **motor de releases** (merge autorizado, capítulo 13, y promoción, capítulo 15), el **plano de control** (quién crea o cancela una misión) y el **presupuesto** (capítulo 5). El mismo motor responde a todos, con el mismo formato.

*Diagrama: **Cómo se consulta una política.** Un componente (la puerta de herramientas, el motor de releases, el plano de control) arma una entrada JSON con quién pide, qué acción y sobre qué recurso, y se la pasa a Open Policy Agent. OPA evalúa las reglas, que viven en el monorepo con sus pruebas, y devuelve permitir o negar con la lista de motivos. El componente que preguntó hace cumplir la respuesta y la escribe en el registro de auditoría. Abajo, tres propiedades que hacen segura la política: negar por omisión, cada regla es un motivo para negar y cerrar ante la duda.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/19-identidad-secretos-politicas.html#19-diagrama-3))

> **Laboratorio interactivo: Escribe una regla de política y mira qué solicitudes de cinco agentes permite o niega**
>
> Activa o desactiva reglas de una política de la fábrica y mira cómo responde a diez solicitudes de cinco agentes (más un agente que no está registrado). Cada solicitud muestra qué debería pasar. Busca la combinación sin agujeros y sin bloqueos de más, y cambia el valor por omisión de negar a permitir.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/19-identidad-secretos-politicas.html#19-lab-1

### Práctica (en la terminal): Evalúa una política de OPA sobre una solicitud en JSON

Vas a correr el binario de OPA (un solo archivo, sin instalación, sin cuenta, sin Docker) sobre la política de esta sección y sobre una solicitud que tú escribes. Crea tu carpeta de trabajo (`fabrica-practicas/cap19`) y entra en ella:

```
# Windows (PowerShell)
mkdir fabrica-practicas/cap19
cd fabrica-practicas/cap19

# macOS y Linux
mkdir -p fabrica-practicas/cap19
cd fabrica-practicas/cap19
```

Descarga el binario de la versión 1.23.2 desde la página oficial de lanzamientos:

```
# Windows (PowerShell)
Invoke-WebRequest -Uri https://github.com/open-policy-agent/opa/releases/download/v1.23.2/opa_windows_amd64.exe -OutFile opa.exe

# macOS
# Apple Silicon:
curl -L -o opa https://github.com/open-policy-agent/opa/releases/download/v1.23.2/opa_darwin_arm64_static
# Intel:
curl -L -o opa https://github.com/open-policy-agent/opa/releases/download/v1.23.2/opa_darwin_amd64

# Linux
# x86 de 64 bits:
curl -L -o opa https://github.com/open-policy-agent/opa/releases/download/v1.23.2/opa_linux_amd64_static
# ARM de 64 bits:
curl -L -o opa https://github.com/open-policy-agent/opa/releases/download/v1.23.2/opa_linux_arm64_static
```

En macOS y Linux, copia solo la línea de tu procesador y dale permiso de ejecución.

```
# macOS y Linux
chmod 755 ./opa
```

Comprueba que corre:

```
# Windows (PowerShell)
./opa.exe version

# macOS y Linux
./opa version
```

Guarda como `politica.rego` la política de la sección (el bloque completo de arriba) y, como `solicitud.json`, esta solicitud del desarrollador de M-0002 escribiendo en su rama:

```
{
  "actor": { "tipo": "agent", "id": "static-web-developer" },
  "accion": "workspace.write",
  "recurso": { "producto": "sitio-clinica", "rama": "mission/M-0002" },
  "mision": { "id": "M-0002" }
}
```

Pregunta a OPA si se permite, y después por qué se niega lo que se niegue:

```
# Windows (PowerShell)
./opa.exe eval --format pretty -d politica.rego -i solicitud.json "data.fabrica.autorizacion.permitir"
./opa.exe eval --format pretty -d politica.rego -i solicitud.json "data.fabrica.autorizacion.motivos"

# macOS y Linux
./opa eval --format pretty -d politica.rego -i solicitud.json "data.fabrica.autorizacion.permitir"
./opa eval --format pretty -d politica.rego -i solicitud.json "data.fabrica.autorizacion.motivos"
```

1. Con esa solicitud debe salir `true`, y `motivos` sale vacío (`[]`).
2. Cambia `"rama": "mission/M-0002"` por `"rama": "main"` y repite las dos consultas: ahora sale `false` y el motivo «solo se escribe en la rama de la misión».
3. Cambia `"id"` a `"qa-reviewer"` y `"accion"` a `"approval.create"`. Mira que salen **dos** motivos a la vez.
4. Cambia `"id"` a `"agente-desconocido"` y `"accion"` a `"workspace.read"`: un agente que no está en el registro no puede ni leer.
5. Vuelve a la solicitud original y borra el campo `"rama"`. Sigue negado: la política cierra ante la duda.
6. Ahora abre `politica.rego` y cambia la línea `not input.recurso.rama == concat(...)` por `input.recurso.rama != concat(...)` (mismo texto, pero con `!=`). Repite con la solicitud **sin** `rama`: esta vez sale `true`.

**Qué observar:** una política escrita con prisa puede verse igual y dejar pasar justo lo que debía impedir: en el paso 6 el dato que falta hace que la regla no se aplique y la solicitud se permita. Las tres propiedades de la sección no son estilo: se comprueban con casos, como el código. Si el enlace de descarga ya no existe, la página oficial tiene la lista vigente.

## Aprobaciones atadas al alcance y a la huella aprobada

Una **aprobación** (*approval*) es un registro: «esta persona dijo que sí a esto». Una aprobación genérica es un cheque en blanco: la fábrica no sabría si lo que se publica es lo que la persona vio. Por eso ata cada aprobación a **dos cosas**:

- El **alcance** (*scope*): qué se aprobó (el contenido de la especificación, o la promoción de un release a un entorno).
- La **huella** (*digest*) del documento o del artefacto exacto que se aprobó.

El registro de la aprobación de producción de M-0001, en el capítulo 13, tiene esta forma:

```
{
  "approvalId": "ap-0002",
  "missionId": "M-0001",
  "actor": { "tipo": "human", "id": "lucia.paredes" },
  "rol": "product-owner:sitio-clinica",
  "scope": "promote:production",
  "huella": "sha256:3f9a7c21e0b4",
  "fecha": "2027-02-01T15:40:00-05:00"
}
```

Cuando el motor de releases va a promover, pregunta a OPA con esa aprobación dentro de la entrada. La regla compara tres cosas: que el actor sea **una persona** con el **rol de ese producto** (Lucía puede aprobar la producción de `sitio-clinica`, pero no la de `pagina-rocio`, que aprueba Rocío), que el **alcance** sea el que se pide y que la **huella aprobada** sea idéntica a la del artefacto que se va a publicar:

```
package fabrica.promocion

default permitir := false

permitir if {
	input.accion == "deploy.promote"
	input.solicitante.id == "svc-release-engine"
	input.aprobacion.actor.tipo == "human"
	input.aprobacion.rol == concat(":", ["product-owner", input.recurso.producto])
	input.aprobacion.scope == "promote:production"
	input.aprobacion.huella == input.release.huella
}
```

*Diagrama: **Una aprobación atada a la huella.** El release `r-0001` (`sha256:3f9a7c21e0b4`) está en staging (la copia de ensayo) y Lucía lo aprueba: el registro dice persona, rol `product-owner:sitio-clinica`, alcance `promote:production` y esa huella. Al promover, el motor de releases pregunta a la política. En el camino de la izquierda el artefacto es el mismo y se promueve. En el de la derecha cambió (`sha256:91e4d0a77c3f`), la huella no coincide, la política niega y hay que aprobar de nuevo.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/19-identidad-secretos-politicas.html#19-diagrama-4))

Esto cierra una trampa clásica: alguien aprueba un artefacto en staging y, antes de promover, el artefacto cambia (una construcción nueva, un archivo distinto). Con huellas, la aprobación **deja de valer**: `sha256:3f9a7c21e0b4` aprobada no autoriza `sha256:91e4d0a77c3f`, y la persona tiene que aprobar de nuevo. Lo mismo vale para el alcance de una misión: si la especificación cambia después de aprobada, su huella cambia y vuelve a empezar.

Algunas reglas más completan el cuadro, todas escritas como política y no como costumbre:

- **De un solo uso y con vencimiento.** Una aprobación sirve para una promoción y caduca en unas horas.
- **Separación de funciones.** Quien construyó o pidió el cambio no lo aprueba en nombre del producto: Gaspar, que opera la fábrica, no aprueba la producción de la clínica.
- **Producción siempre con una persona.** Ninguna política puede decir «aprobado automáticamente» para producción. Otras aprobaciones (el alcance de una corrección que creó el monitor, capítulo 18) sí pueden automatizarse.

## Lo que nunca hace un agente: autoaprobarse, cambiar políticas o promover a producción

Con estas piezas se puede escribir el límite más importante de la fábrica, que el diseño pone en tres líneas: **un agente no se autoaprueba, no cambia políticas y no promueve a producción.** La fuerza de esta regla no está en que esté escrita en las instrucciones del agente: está en que **la estructura lo hace imposible**, aunque el agente quiera, esté equivocado o lo hayan manipulado.

| Lo que un agente no hace | Por qué no puede |
|---|---|
| **Autoaprobarse** | Aprobar exige una identidad humana con un rol de producto. El agente solo tiene un token de tarea, de tipo `agent`, y la política niega `approval.create` a ese tipo |
| **Cambiar políticas** | Las políticas están en un repositorio con archivos protegidos: un cambio exige un pull request (la petición de integrar un cambio) y la aprobación de seguridad (Damián Sepúlveda). El agente no tiene permiso de escritura sobre ese camino, y aunque lo tuviera, no puede aprobar su propio pull request |
| **Promover a producción** | Promover es una acción de `svc-release-engine`, un servicio determinista. El agente puede **pedirlo**, pero el servicio ejecuta solo si la política encuentra una aprobación humana con la huella correcta |
| **Leer secretos** | Ninguno está en su sandbox ni en su contexto. No hay nada que leer |
| **Ampliar sus propios permisos o presupuesto** | Su definición es un dato del registro (capítulo 7), versionado y revisado como código; su presupuesto lo fija la misión |
| **Borrar su rastro** | El registro de auditoría lo escribe un servicio, y el agente no tiene permiso sobre él (capítulo 20) |

*Diagrama: **Lo que un agente nunca hace, y qué lo impide.** Cuatro filas: autoaprobarse, cambiar una política, promover a producción y leer un secreto. En cada una, a la derecha, lo que lo impide (una restricción de estructura, no una frase en sus instrucciones) y la persona que sí decide. Abajo, cada fila tiene una prueba que intenta hacer lo prohibido y espera la negativa registrada.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/19-identidad-secretos-politicas.html#19-diagrama-5))

Esta tabla es el **modelo de amenaza** de la fábrica, y se prueba. Damián Sepúlveda, responsable de seguridad de Código Ejemplo, no confía en que los agentes sean buenos: revisa que **no haga falta que lo sean**. Cada fila tiene una prueba que intenta hacer lo prohibido y espera la negativa registrada (las pruebas «que niegan» del capítulo 26).

Damián decide además las excepciones de secretos y de dependencias y los cambios en rutas protegidas (la configuración de integración continua, las pruebas base, el layout); las excepciones de accesibilidad y rendimiento, como `EX-0001` de la página de Rocío, las aprueba Lucía con su rol `quality-exceptions`. Los cambios a las políticas siguen su propio camino. Gaspar escribe la regla nueva con sus pruebas, abre un pull request y la revisión la hace **Damián**, que ve el cambio, las pruebas que pasan y las que nacen para fijarlo. El motor de releases no integra un cambio a `policies/` sin su aprobación. Es la misma regla de siempre, aplicada a las reglas: quien hace el cambio no es quien lo aprueba, y quien aprueba es una persona.

> **En la práctica.** Los permisos de los agentes siguen el **mínimo privilegio** (*least privilege*): cada identidad recibe solo lo imprescindible para su función. Con agentes hay un motivo adicional: pueden ser engañados por el texto que leen. Si sus permisos son mínimos, el daño de un engaño exitoso también lo es; por eso son estructurales y no dependen de que el agente se porte bien.

> **Un caso real.** Un equipo conectó un agente de código a su repositorio con el token personal de un ingeniero administrador. Un archivo de documentación de una biblioteca de terceros traía, escondida en un comentario, una instrucción para «actualizar el flujo de publicación». El agente la siguió y modificó la configuración de despliegue en la rama principal, algo que su tarea no incluía pero que el token permitía. Nada fue destructivo, y aun así la auditoría solo decía que «lo hizo el ingeniero». El equipo separó las identidades, dio a los agentes tokens de tarea sin acceso a `main` y movió la publicación a un servicio con su propia política.

Con esto, la fábrica puede decir con precisión quién hizo cada cosa, con qué permiso y por qué se permitió. Falta la pieza que lo cuenta: el registro de auditoría, la traza de cada misión y lo que cuesta, que es el tema del capítulo siguiente.

**Identidades separadas y políticas fuera de los agentes.**

### Pruébate

- **¿Por qué la identidad de un agente no puede ser un campo del cuerpo de la petición?**
  Respuesta: Porque un campo es una afirmación, no una prueba: lo puede escribir cualquiera. La identidad se deriva de la credencial verificada con la que llega la petición; los campos de identidad del cuerpo se ignoran.
- **¿Qué diferencia hay entre el token de una persona, el de un agente y el de un servicio?**
  Respuesta: El de una persona prueba quién es con MFA y lleva sus roles; el de un agente lo emite la plataforma para una tarea concreta, atado a la misión y a su espacio de trabajo, y caduca con ella; el de un servicio es la credencial propia de un componente, con permisos mínimos y vida corta.
- **Nombra tres secretos que nunca llegan a un agente y quién los usa en su lugar.**
  Respuesta: Por ejemplo, la clave del proveedor de modelos (la usa la puerta de modelos), la credencial de Git para empujar (la usa la puerta de herramientas) y el token de promoción a producción (lo usa el motor de releases tras la política).
- **¿Por qué una política de OPA debe negar por omisión y cerrar ante la duda?**
  Respuesta: Porque lo que nadie previó no debe quedar permitido, y porque en Rego una regla cuyo dato falta no se cumple: una regla escrita con `!=` sobre un campo ausente no dispara y deja pasar la solicitud. La regla correcta usa `not ... ==`.
- **Lucía aprobó `sha256:3f9a7c21e0b4`, pero el artefacto que se quiere promover es `sha256:91e4d0a77c3f`. ¿Se publica?**
  Respuesta: No. La aprobación está atada a la huella del artefacto aprobado; si cambia, la política la considera no válida y hay que aprobar de nuevo.
- **¿Qué estructura impide que un agente promueva a producción aunque quiera?**
  Respuesta: Promover es una acción de un servicio determinista (`svc-release-engine`) que ejecuta solo si la política encuentra una aprobación humana, con el rol del producto y la huella correcta. El agente puede pedirlo, pero no puede cumplir esas condiciones ni emitir esa aprobación.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es OpenID Connect y qué agrega sobre OAuth 2.0?
   Pista: busca «OpenID Connect vs OAuth 2.0».
2. ¿Qué es el flujo «authorization code con PKCE» y por qué se recomienda hasta para aplicaciones web?
   Pista: busca «OAuth 2.0 authorization code PKCE».
3. ¿Qué es el cifrado por sobres (*envelope encryption*) y cómo lo usan los gestores de secretos para proteger las claves que cifran los datos?
   Pista: busca «envelope encryption data key KMS».
4. ¿Qué diferencia hay entre autenticación y autorización, y entre RBAC y ABAC?
   Pista: busca «RBAC vs ABAC authorization».
5. ¿Qué es el «sellado» (*seal*) de un gestor de secretos como Vault u OpenBao y por qué hace falta «desellarlo» al arrancar?
   Pista: busca «Vault seal unseal Shamir».

### Para saber más

- [Open Policy Agent: documentación](https://www.openpolicyagent.org/docs) · documentación, en inglés
- [Open Policy Agent: el lenguaje Rego](https://www.openpolicyagent.org/docs/policy-language) · referencia, en inglés
- [Open Policy Agent: probar políticas](https://www.openpolicyagent.org/docs/policy-testing) · documentación, en inglés
- [Keycloak: guía de administración del servidor](https://www.keycloak.org/docs/latest/server_admin/) · documentación, en inglés
- [OpenBao: documentación](https://openbao.org/docs/) · documentación, en inglés
- [RFC 6749: el marco de autorización OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749) · especificación, en inglés
- [RFC 8693: intercambio de tokens de OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8693) · especificación, en inglés
