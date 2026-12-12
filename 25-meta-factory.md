---
titulo: "La Meta Factory y la fábrica que se construye a sí misma"
curso: "Fábricas de software"
posicion: "Capítulo 25 de 26"
url: https://aaramirez.github.io/fabricas-de-software/25-meta-factory.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La Meta Factory y la fábrica que se construye a sí misma

*Con tres líneas de producción funcionando, aparece una pregunta nueva: quién crea, vigila y mejora las propias fábricas. La respuesta es una fábrica de fábricas, un portal que muestra todo y una regla que no se negocia: la fábrica puede proponer cambios a sí misma, pero nunca aprobarlos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/25-meta-factory.html.

Código Ejemplo empezó con un comando, `factory run static-web`, y hoy tiene tres líneas de producción: `static-web`, `web-app` y `mobile`. Cada una tiene sus agentes, sus skills, sus puertas de calidad y sus plantillas. Gaspar Rebolledo, el ingeniero de plataforma, se da cuenta de que el trabajo cambió de naturaleza: ya no solo construye productos con la fábrica; **mantiene la fábrica misma**. Hay que subir la versión de un skill, evaluar un modelo nuevo, retirar un agente que ya no se usa, agregar una cuarta línea. Ese trabajo se parece mucho al de cualquier producto: tiene un repositorio, pruebas, versiones y aprobaciones. Y eso sugiere una idea: **usar la propia fábrica para hacerlo**.

La idea es poderosa y peligrosa a la vez, y por eso este capítulo se ocupa tanto de los controles como de la capacidad.

## La Meta Factory: crear y administrar fábricas especializadas

La **Meta Factory** (*meta factory*, fábrica de fábricas) es la línea de producción cuyos productos son **las definiciones de otras fábricas**: su `factory.yaml` (un archivo en **YAML**, formato de texto para configuraciones), sus agentes, sus skills, sus workflows, sus puertas de calidad y sus plantillas. Es el mismo modelo de dominio del capítulo 2: una fábrica es configuración sobre la plataforma, y la configuración es código en un repositorio.

> **Imagínalo así.** Una fábrica de automóviles tiene una línea de montaje, y otra fábrica distinta, la de herramientas y moldes, que hace las piezas con las que se arma esa línea. Nadie confunde las dos: la de moldes no ensambla autos, y cuando cambia un molde, el cambio se prueba antes de que llegue a la línea. La Meta Factory es la fábrica de moldes.

Lo que hace la Meta Factory, concretamente:

- **Crea una fábrica nueva** a partir de una plantilla: una carpeta `factories/<nombre>/` con su `factory.yaml`, agentes, skills, workflows y gates. Como en el capítulo 22, no toca la plataforma.
- **Administra las existentes**: sube versiones de agentes y skills, retira los obsoletos, ajusta los límites y presupuestos de cada línea.
- **Las evalúa** antes de activarlas: una fábrica nueva o modificada corre el conjunto fijo de tareas del capítulo 21 y solo pasa a producción si no empeora.

Una definición de fábrica es un producto como cualquier otro, con su ciclo de estados: `draft` mientras se escribe, `active` cuando pasó la evaluación y una persona la aprobó, `suspended` si sus métricas se degradan.

```
# factories/mobile/factory.yaml (ilustrativo)
id: mobile
version: 0.1.0
workflows: [create, update, fix, rollback]
agents:
  reuse: [product-analyst@0.1.0, qa-reviewer@0.1.0, maintenance-analyst@0.1.0]
  new:   [mobile-developer@0.1.0]
skills:
  reuse: [git-workflow@0.1.0, testing@0.1.0, accessibility@0.1.0]
  new:   [expo-app@0.1.0, mobile-testing@0.1.0, store-listing@0.1.0]
gates:
  new:   [mobile-build, secrets-in-package, api-contract, mobile-e2e, store-review]
limits: { maxAttempts: 3, timeoutSeconds: 900, maxCostUsd: 10 }
```

Los agentes de la Meta Factory son distintos de los de las líneas, y también son `0.1.0` al principio. Hacen trabajo de administración, no de producto: `model-evaluator` prueba un modelo nuevo contra el conjunto fijo, `skill-auditor` detecta skills que nadie usa o que fallan sus propios casos de evaluación, `cost-analyst` busca dónde se va el dinero (capítulo 20) y `workflow-reviewer` propone mejoras a los workflows a partir de las misiones que fallaron. Ninguno despliega nada: producen **propuestas** con evidencia.

*Diagrama: **La Meta Factory sobre las líneas de producción.** Abajo, la plataforma compartida (modelo de dominio, puerta a los modelos, sandboxes, orquestación, registros). Encima, las tres líneas que ya existen: `static-web`, `web-app` y `mobile`, y una cuarta, punteada, todavía por crear. Arriba, la Meta Factory: crea y administra las definiciones de las líneas (flechas hacia abajo) pero no produce productos ni toca la plataforma. A la derecha, las personas que aprueban: Gaspar, dueño de la plataforma, y Damián, que revisa seguridad.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/25-meta-factory.html#25-diagrama-1))

## El portal: Product Studio, Mission Control, Agent Studio, Skills Hub y Governance Center

Hasta ahora todo se hizo con la **CLI** (*Command-Line Interface*, interfaz de línea de comandos) `factory` y con la API. Para que lo use más gente, hace falta un **portal** (*portal*): una aplicación web que muestra y maneja lo mismo. El diseño propone cinco pantallas:

| Pantalla | Qué muestra | Quién la usa | De qué registro lee |
|---|---|---|---|
| **Product Studio** | Los productos, su estado, sus releases y sus entornos; permite pedir una misión | Lucía, Joaquín | Registro de productos |
| **Mission Control** | Las misiones en curso: estado, tareas, costo acumulado, evidencias; aquí se aprueba | Lucía, Gaspar | Misiones, workflows, aprobaciones |
| **Agent Studio** | Los agentes y sus versiones, permisos y límites | Gaspar | Registro de agentes |
| **Skills Hub** | Los skills versionados con sus casos de evaluación | Gaspar y el equipo de diseño | Registro de skills |
| **Governance Center** | Las políticas, el registro de auditoría, los costos y las excepciones aprobadas | Damián | Políticas, auditoría, FinOps (*Financial Operations*, gestión de costos) |

Lucía y Joaquín usan Product Studio y Mission Control **como clientes de la fábrica**: piden misiones y, en el caso de Lucía, aprueban lo de la clínica. Gaspar y Damián son quienes administran la plataforma.

Se pueden agregar más con el tiempo: un centro de evaluación, un centro de costos, un editor de workflows. Lo importante es la regla de construcción:

**El portal es solo un cliente de la API del plano de control.** No tiene su propia base de datos de misiones, ni un atajo a Temporal, ni acceso directo a los repositorios. Cada botón llama a la misma API que la CLI, con una identidad y una autorización, y deja un evento de auditoría. Si el portal se cae, la fábrica sigue trabajando; si el portal tiene un defecto, no puede hacer nada que la API no permita.

*Diagrama: **Las cinco pantallas del portal sobre la misma API.** Arriba, Product Studio, Mission Control, Agent Studio, Skills Hub y Governance Center. Todas apuntan a una sola caja: la API del plano de control, con identidad y autorización. Debajo de ella, los registros y servicios que ya existen. A un costado, la CLI `factory`, también cliente de la misma API: el portal no hace nada que ella no pueda hacer.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/25-meta-factory.html#25-diagrama-2))

## El portal como misión de la propia fábrica

El portal es un producto de software: una aplicación web que lee una API y muestra pantallas. Es decir, **exactamente lo que la línea `web-app` del capítulo 23 sabe construir**. La conversación de diseño de la plataforma lo plantea así: primero se construye el motor de producción, y cuando funciona, se le pide a esa misma fábrica que construya su propio portal. Es el último sprint del plan (capítulo 26).

La primera misión se pide así:

```
factory run web-app --request "Construye Mission Control: la lista de misiones con su estado y su costo"
factory missions get M-0301
```

El producto es `portal-fabrica` y la misión **M-0301**, «Construye Mission Control: la lista de misiones con su estado y su costo». Su dueño es Gaspar Rebolledo y el aprobador de producción, también una persona. Pasa por las mismas puertas de cualquier aplicación: contrato de API primero (la API del plano de control ya tiene su especificación), vista previa por pull request, pruebas de contrato, secretos y despliegue con aprobación.

Aquí aparece una trampa lógica que hay que resolver **antes** de empezar: **¿puede el portal aprobar misiones?** Mission Control tiene un botón «Aprobar». Si la misión que construye ese botón la aprueba el mismo botón, el control quedó en manos de lo que se controla. Las reglas que lo impiden:

- **La aprobación exige una identidad humana.** La API de aprobaciones solo acepta un token de una persona autenticada con **segundo factor** (*two-factor authentication*, un segundo paso de verificación, como un código del teléfono) en el servicio de identidad. En el producto mínimo viable del capítulo 26, ese segundo factor puede ser la identidad local de la persona; el servicio de identidad completo llega con la fase multiusuario. La identidad de **servicio** del portal tiene permiso para leer y para pedir misiones, y la política le **niega** `approvals.create`.
- **La aprobación se ata al digest.** La persona aprueba el alcance y la huella concretos que ve; si el agente cambia algo después, la aprobación ya no vale (capítulo 19).
- **Quien construye no aprueba.** La persona que aprueba el despliegue de `portal-fabrica` a producción no puede ser la autora del cambio.
- **El portal no es la única vía.** La CLI y la API siguen existiendo, con las mismas reglas. Si el portal falla, se aprueba desde la línea de comandos.

*Diagrama: **La fábrica construye su portal.** De izquierda a derecha, la misión M-0301 recorre el workflow Create de `web-app`: especificación, aprobación de alcance, contrato de la API, construcción, QA, vista previa, aprobación de producción y despliegue. Una franja inferior muestra el único camino para aprobar: una persona, con segundo factor, llama a la API de aprobaciones. El portal, que es el producto que se construye, aparece con una flecha tachada hacia esa API: su identidad de servicio no puede aprobar.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/25-meta-factory.html#25-diagrama-3))

## Agentes que administran la plataforma con permisos acotados y revisión externa

Los agentes de la Meta Factory tocan el código de la plataforma (el repositorio `software-factory/`), que es la parte más delicada de todo el sistema. Por eso tienen los permisos más pequeños del curso:

| Permiso | `model-evaluator` | `skill-auditor` | `cost-analyst` | `workflow-reviewer` |
|---|---|---|---|---|
| Leer métricas, costos y registros | sí | sí | sí | sí |
| Correr el conjunto fijo de evaluación | sí | sí | no | sí |
| Escribir en una **rama propia** del repositorio de la fábrica | sí | sí | sí | sí |
| Abrir un pull request | sí | sí | sí | sí |
| **Hacer *merge*** (fusionar el cambio a la rama principal) | **no** | **no** | **no** | **no** |
| Cambiar una política o un permiso sin aprobación | no | no | no | no |
| Cambiar identidades o credenciales | no | no | no | no |
| Desplegar a producción | no | no | no | no |

En la tabla, «no» quiere decir que el agente no lo hace por su cuenta. Una política solo cambia con un pull request que él propone y que aprueba Damián; identidades, tokens y credenciales ni siquiera se proponen, porque las cambia solo una persona.

La tabla se resume así: **un agente de administración escribe propuestas, no cambios**. El control lo ejerce una **revisión externa**: alguien o algo fuera del agente que no pueda ser influido por él. Tres mecanismos concretos:

1. **Protección de ramas** (*branch protection*) en **Gitea** (servidor de Git de código abierto que se aloja uno mismo): `main` del repositorio de la fábrica exige pruebas verdes y al menos una aprobación de una persona distinta de la autora. Ningún token de agente tiene permiso de merge.
2. **Dueños de rutas** (*code owners*): ciertas rutas exigen la aprobación de Damián Sepúlveda, el responsable de seguridad, además de la de Gaspar. Son las que definen privilegios: `packages/policy/`, las políticas de **OPA** (*Open Policy Agent*, motor de políticas como código), los permisos y límites de los agentes (`factories/*/agents/*.yaml`) y `infrastructure/`.
3. **Políticas como código** (capítulo 19): una regla de OPA niega que el autor de una propuesta aparezca como su aprobador, aunque tenga el permiso.

Un ejemplo concreto es **M-0302**: el `cost-analyst` observa que el `static-web-developer` agota su límite de 5 USD en el 8 % de las misiones (cifra **simulada**) y propone subirlo a 8 USD. Parece inocente, pero cambia el techo de gasto de un agente, así que toca una ruta protegida: pasa las pruebas, la evaluación y la revisión de Gaspar, y **además** necesita la aprobación de Damián. El agente puede explicar por qué ayuda; no puede aprobarse a sí mismo.

## L5: proponer cambios a sí misma, nunca aprobarlos

En el capítulo 1 viste los niveles de autonomía, de L0 (asistida) a L5 (adaptativa), y la razón de apuntar a L3. **L5** es el nivel en que la fábrica **mejora sus propios procesos**: ve que cierto skill falla seguido y propone reescribirlo, descubre que un modelo nuevo resuelve el conjunto fijo más barato y propone cambiar el alias, nota que un workflow espera de más y propone otro orden.

L5 es útil, y es el nivel donde un diseño mal pensado se vuelve peligroso, por un motivo simple: **un sistema que puede cambiar sus propias reglas puede quitarse sus propios límites**, sea por un error, por una instrucción maliciosa escondida en un texto que leyó o porque «ayudar» le parezca bien. El diseño de la plataforma lo resuelve con una sola línea: **la fábrica puede proponer cambios a su propio código, nunca elevar unilateralmente sus privilegios.**

Esa línea se vuelve cuatro invariantes que se prueban:

1. **Proponer, no aprobar.** Toda propuesta de la fábrica sobre sí misma es un pull request que aprueba una persona.
2. **Los límites viven fuera del que limitan.** Las políticas, las identidades y los permisos están en rutas protegidas y en servicios que el agente no puede modificar.
3. **Más privilegio, más revisión.** Cuanto más afecta un cambio a lo que la fábrica *puede hacer* (y no a *cómo lo hace*), más personas lo aprueban.
4. **Todo queda registrado.** Cada propuesta y cada aprobación son eventos de auditoría con actor, digest y traza.

*Diagrama: **El bucle de L5, con los controles afuera.** Un círculo de cuatro pasos: la fábrica observa sus métricas, propone un cambio como pull request, las puertas externas lo verifican (pruebas, evaluación del conjunto fijo, política) y una persona lo aprueba; solo entonces se fusiona y la fábrica cambia. Una pared vertical roja separa lo que la fábrica controla (observar y proponer) de lo que no controla (verificar, aprobar y fusionar). La flecha de «aprobar sola» aparece tachada.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/25-meta-factory.html#25-diagrama-4))

Lo que un cambio **toca** decide qué se exige, y ese es el contenido del laboratorio:

> **Laboratorio interactivo: La fábrica propone un cambio a su propio código: mira qué puertas y qué personas debe pasar según lo que toque**
>
> Elige qué toca la propuesta (un texto de un skill, el límite de un agente, una política, una credencial, el propio código de la plataforma…) y quién la propone. Mira las puertas que se exigen, quién debe aprobar y qué pasa si el agente intenta aprobarla él mismo.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/25-meta-factory.html#25-lab-1

> **En la práctica.** Un buen termómetro de L5 sano es la **tasa de propuestas rechazadas**. Si las personas aprueban todo sin leer, los controles son decoración. Si rechazan casi todo, los agentes proponen mal. Una fábrica que mide cuántas propuestas se aceptan, cuántas se piden de nuevo y cuánto tarda la revisión humana puede decidir con datos si dar más o menos libertad, que es la pregunta de fondo del capítulo 1.

## Portales de ingeniería del mercado como Backstage

Construir el portal propio no es obligatorio. El mercado tiene **portales de desarrollo internos** (*internal developer portals*), y el más conocido de código abierto es **Backstage**, creado por Spotify y hoy un proyecto de la Cloud Native Computing Foundation. Sus piezas centrales:

- **Catálogo de software** (*software catalog*): un inventario de componentes, APIs, sistemas, equipos y dueños, descritos por archivos `catalog-info.yaml` que viven en cada repositorio.
- **Plantillas de software** (*software templates*): crean un proyecto nuevo con una estructura estándar.
- **TechDocs**: documentación técnica que se publica junto al código.
- **Plugins** (*plugins*, complementos): un portal que se extiende con piezas de la comunidad o propias.

La coincidencia con la fábrica es evidente, y la pregunta de diseño es **construir, adoptar o combinar**:

| Pieza de la fábrica | Equivalente en Backstage |
|---|---|
| Registro de productos | Catálogo: un `Component` por producto, con dueño y ciclo de vida |
| Fábrica | `System` (el sistema al que pertenece un conjunto de componentes) |
| Plantillas de la fábrica | Plantillas de software |
| Skills Hub | Un plugin propio |
| Mission Control | Un plugin propio (Backstage no sabe de misiones) |

*Diagrama: **Una correspondencia posible entre el registro de la fábrica y el catálogo de Backstage.** Dos columnas: a la izquierda, las entidades de la fábrica (`Product`, `Factory`, plantillas, `AgentDefinition`, `Mission`); a la derecha, lo que serían en Backstage (`Component`, `System`, `Template`, una entidad propia, un plugin). Las tres primeras filas tienen equivalente directo y las dos últimas necesitan piezas propias, marcadas con borde punteado.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/25-meta-factory.html#25-diagrama-5))

Un camino razonable es **combinar**: el registro de la fábrica sigue siendo la fuente de verdad de los productos y sus misiones, y publica sus productos como entidades del catálogo, para que el resto de la empresa los encuentre donde ya busca. Mission Control y Governance Center, que son específicos de la fábrica, se construyen como pantallas propias o como plugins. Un portal más grande es una decisión de la empresa, y es parte del capítulo 26.

### Práctica (en el navegador): Recorre la demostración pública de Backstage y ubica su catálogo de software

Vas a recorrer, sin instalar ni registrarte, la demostración pública de Backstage. Abre [la demostración](https://demo.backstage.io). Si te pide ingresar como invitado, entra como invitado.

1. En el menú de la izquierda, abre el **Catálogo** (*Catalog*). Filtra por tipo **Componente** (*Component*) y cuenta cuántos hay.
2. Abre uno. Anota su **dueño** (*owner*), su **ciclo de vida** (*lifecycle*, por ejemplo `production` o `experimental`) y a qué **sistema** (*system*) pertenece.
3. En la misma ficha, busca las pestañas de dependencias y de documentación. ¿Qué relaciones muestra con otras entidades?
4. Busca la sección de **Crear** (*Create*) y mira qué plantillas de software ofrece.
5. Compara: ¿qué campos de la ficha de un componente corresponden a los de la ficha de `citas-clinica` del capítulo 23?

**Qué observar:** el catálogo es, sobre todo, un registro con dueños, ciclos de vida y relaciones, lo mismo que el registro de productos de la fábrica. Lo que no tiene es la idea de misión, de aprobación ni de presupuesto: eso es lo que la fábrica agrega. La demostración puede cambiar de contenido.

> **Un caso real.** Un patrón conocido en empresas que adoptan un portal interno: empiezan con un catálogo de «lo que tenemos» y descubren que la mitad del inventario no tiene dueño. El portal no arregla eso por sí solo, pero lo vuelve visible. En una fábrica de software pasa algo parecido: el registro de productos obliga a escribir quién es el dueño de cada uno, y el primer beneficio es saber a quién llamar cuando una alerta repite doce veces el mismo enlace roto.

Con la Meta Factory, el portal y el límite de L5, la plataforma completa una idea: se mejora a sí misma sin dejar de ser gobernable. Falta lo práctico: ponerlo todo en un plan que una persona pueda ejecutar.

**La fábrica propone; los controles externos disponen.**

### Pruébate

- **¿Qué produce la Meta Factory?**
  Respuesta: Las definiciones de otras fábricas (agentes, skills, workflows, gates y plantillas), no productos de cliente. Las crea, las administra y las evalúa antes de activarlas.
- **¿Por qué el portal es «solo un cliente de la API»?**
  Respuesta: Para que no tenga atajos ni poderes propios: todo lo que hace pasa por la misma API que la CLI, con identidad, autorización y auditoría. Si se cae o falla, la fábrica sigue funcionando.
- **¿Cómo se evita que el portal apruebe las misiones que lo construyen?**
  Respuesta: La aprobación exige un token de una persona con segundo factor y la política le niega `approvals.create` a la identidad de servicio del portal. Además quien construye no aprueba, y la CLI sigue siendo otra vía.
- **¿Por qué un agente de administración no puede hacer merge ni cambiar políticas?**
  Respuesta: Porque un sistema que cambia sus propias reglas puede quitarse sus límites. Los controles viven fuera del agente: protección de ramas, dueños de rutas y políticas que ni siquiera el autor puede saltar.
- **¿Qué significa que L5 «proponga, no apruebe»?**
  Respuesta: Que la fábrica puede abrir un pull request con una mejora a sí misma, pero la aprueba una persona, y cuanto más toque lo que la fábrica puede hacer, más personas deben aprobarlo.
- **¿En qué se parece y en qué se diferencia el registro de la fábrica del catálogo de Backstage?**
  Respuesta: Los dos guardan componentes con dueño, ciclo de vida y relaciones. La fábrica además modela misiones, aprobaciones, presupuestos y releases, que Backstage no trae.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cuál es la sintaxis del archivo CODEOWNERS y en qué se diferencia el soporte de GitHub y el de Gitea?
   Pista: busca «CODEOWNERS file syntax» y la documentación de cada plataforma.
2. ¿Qué es la separación de funciones (*segregation of duties*) y cómo se aplica a un proceso de aprobación de cambios?
   Pista: busca «segregation of duties change management».
3. ¿Qué es la ingeniería de plataforma (*platform engineering*) y en qué se diferencia de DevOps?
4. ¿Cómo se verifica que un cambio a una política de OPA no deja pasar lo que antes se negaba?
   Pista: busca «OPA policy testing».
5. ¿Qué es la Cloud Native Computing Foundation y qué significa que un proyecto esté en etapa «incubating» o «graduated»?

### Para saber más

- [Qué es Backstage](https://backstage.io/docs/overview/what-is-backstage) · documentación, en inglés
- [Demostración pública de Backstage](https://demo.backstage.io) · demostración, en inglés
- [Documentación de Open Policy Agent](https://www.openpolicyagent.org/docs/latest/) · documentación, en inglés
- [Protección de ramas en Gitea](https://docs.gitea.com/usage/access-control/protected-branches) · documentación, en inglés
