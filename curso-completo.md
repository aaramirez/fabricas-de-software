# Fábricas de software

> La plataforma que convierte requerimientos en software probado, publicado y mantenido por agentes de IA: el modelo de dominio, la puerta a los modelos, los registros de agentes y skills, los sandboxes, la orquestación persistente, las puertas de calidad, los releases y el mantenimiento, y las líneas de producción que van de una página estática a una aplicación web y una aplicación móvil.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/fabricas-de-software/

---

# Tabla de contenido

*Los 26 capítulos con sus secciones, sus laboratorios, sus prácticas y la pieza de la fábrica que agrega cada uno. Está en revisión: todavía puede cambiar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/temario.html.

## Parte 1 · La idea de una fábrica

Qué es una fábrica de software, de qué está hecha y cómo viaja un requerimiento hasta producción.

### 01. De generar código a fabricar software

Por qué la unidad de trabajo pasa del código al requerimiento, y qué separa una fábrica de un asistente.

- Del asistente de programación a la fábrica: qué cambia cuando el pedido es un requerimiento
- Plataforma, fábrica y producto: tres niveles que no se mezclan
- Los departamentos virtuales: producto, arquitectura, diseño, ingeniería, calidad, seguridad, operaciones y finanzas
- Los niveles de autonomía, de L0 asistida a L5 adaptativa, y por qué se apunta a L3
- Construir horizontal la plataforma y vertical las líneas de producción
- La fábrica que se construye en el curso: de la página estática a la aplicación móvil

**Laboratorios**

- Mueve el nivel de autonomía de L0 a L5 y mira qué decide la persona y qué decide la fábrica en cada paso
- Un mismo pedido en un asistente y en una fábrica: lo que entrega cada uno

**Prácticas**

- Navegador: recorre el repositorio público de un agente de código abierto y ubica su bucle, sus herramientas y sus permisos

**La pieza de la fábrica:** El requerimiento, no el código, es la unidad de trabajo.

### 02. El modelo de dominio: plataforma, fábrica, producto y misión

Las entidades que todo lo demás usa, sus relaciones y los estados de su ciclo de vida.

- El producto como entidad central: permanente, mientras las misiones son temporales
- Factory, Product, Environment y Mission
- WorkflowDefinition, WorkflowRun y TaskRun
- AgentDefinition, Skill y Tool: definiciones versionadas y fijadas al iniciar una misión
- Artifact, Release, Deployment, Event, Approval y AuditEvent
- Estados del producto, de la misión y del despliegue: no confundir generar con publicar
- La ficha de un producto en YAML

**Laboratorios**

- El diagrama entidad-relación interactivo: haz clic en una entidad y mira sus campos y relaciones
- La máquina de estados de una misión: dispara eventos y mira qué transiciones se permiten

**Prácticas**

- Terminal: valida la ficha YAML de un producto contra su esquema con Python y rompe un campo a propósito

**La pieza de la fábrica:** El producto es permanente; las misiones son temporales; el conocimiento es versionado.

### 03. La arquitectura de referencia y el viaje de una misión

Las capas de la fábrica, qué guarda cada una y el recorrido de un pedido de punta a punta.

- Las capas: interfaz, plano de control, orquestación, ejecución de agentes, entrega de software y servicios transversales
- Los seis básicos: puerta a modelos, agentes, herramientas mediadas, sandboxes, orquestador y trazabilidad
- Estado de negocio en el plano de control, estado de ejecución en el orquestador y código en Git
- El viaje de una misión en diez pasos
- Construir o integrar: código abierto para lo genérico, código propio para lo que diferencia
- Decisiones de arquitectura escritas: los ADR
- Los tres principios: centrado en el producto, código abierto primero y listo para agentes

**Laboratorios**

- Lanza una misión y síguela capa por capa, con lo que cada componente lee y escribe
- Apaga un componente y mira qué parte del viaje se detiene y qué estado se conserva

**Prácticas**

- Terminal: escribe tu primer ADR en Markdown y versiónalo con Git

**La pieza de la fábrica:** Una arquitectura en capas con un dueño para cada estado.

## Parte 2 · Los cimientos de la plataforma

El monorepo, la puerta a los modelos, el plano de control y los registros: lo que existe antes del primer agente.

### 04. El monorepo y el entorno local

La estructura del repositorio, las herramientas y la prueba de humo del primer sprint.

- Un monorepo TypeScript con pnpm: apps, packages, factories, infrastructure y tests
- Procesos separados (API y worker) y módulos como librerías, no microservicios
- Servicios locales: base de datos, puerta a modelos, orquestador, Git y servidor web
- Versiones fijadas, comprobaciones de salud y un .env.example sin secretos
- La prueba de humo: servicios saludables y una llamada a un modelo

**Laboratorios**

- Explora el árbol del monorepo: cada carpeta, qué contiene y qué capa implementa

**Prácticas**

- Terminal: crea el monorepo con pnpm, sus espacios de trabajo y un primer paquete compartido
- Terminal: levanta un servidor de desarrollo de Temporal con su binario de un solo archivo y abre su interfaz

**La pieza de la fábrica:** Un monorepo con prueba de humo desde el día uno.

### 05. La puerta a los modelos (*model gateway*)

Todo pasa por una puerta: alias, proveedores, respaldo, presupuestos y registro de costos.

- Por qué ningún agente llama a un proveedor directo
- LiteLLM como proxy: alias como coding-default y general-default
- Respaldo entre modelos, reintentos y límites de tasa
- Claves virtuales y presupuestos por equipo, por fábrica y por misión
- Inferencia local con vLLM: cuándo vale la pena y cuándo se difiere
- Cambiar de modelo sin tocar a los agentes

**Laboratorios**

- Simula la puerta: cae el proveedor principal y mira el respaldo, la latencia y el costo
- Fija un presupuesto por misión y mira en qué llamada se corta

**Prácticas**

- Terminal: instala LiteLLM con pip, define un alias y llama a un modelo por la puerta

**La pieza de la fábrica:** Una sola puerta a los modelos, con alias y presupuesto.

### 06. El plano de control: la API de la fábrica

Productos y misiones por HTTP, idempotencia, la bandeja de salida y la línea de comandos.

- Los contratos HTTP: productos, misiones, aprobaciones, cancelación, fábricas, agentes, skills, eventos y releases
- Crear una misión devuelve 202: el trabajo sigue después de la respuesta
- Idempotencia: la misma clave no crea dos misiones
- El patrón *outbox*: misión y evento en una sola transacción
- PostgreSQL y sus migraciones
- Validar esquemas y límites de tamaño en la entrada
- La CLI: factory run static-web --request

**Laboratorios**

- Envía dos veces la misma misión con y sin clave de idempotencia y cuenta cuántas se crean
- El *outbox* en cámara lenta: cae el proceso entre la base de datos y el orquestador y mira qué se pierde en cada diseño

**Prácticas**

- Terminal: una API mínima con Fastify que crea misiones y responde 202, probada con curl

**La pieza de la fábrica:** Un plano de control idempotente con bandeja de salida.

### 07. Los registros: productos, agentes, skills y herramientas

Todo se registra, se versiona y se configura; nada se codifica dentro del orquestador.

- El registro de productos: inventario, repositorio, perfil tecnológico y políticas
- La definición de un agente: runtime, modelo, skills, permisos y límites
- El skill: objetivo, entradas, procedimiento, restricciones, salidas y casos de evaluación
- Versiones y huellas (*digest*): qué se fija al iniciar una misión
- El catálogo de herramientas: esquema, alcance y riesgo
- Revisar los cambios de un skill como se revisa código

**Laboratorios**

- Cambia la versión de un skill a mitad de camino y mira qué misiones lo usan y cuáles no
- Arma un agente con piezas del registro y mira qué permisos le quedan

**Prácticas**

- Terminal: calcula la huella SHA-256 de un skill, cámbiale una línea y compara

**La pieza de la fábrica:** Agentes, skills y herramientas como datos versionados.

## Parte 3 · Ejecutar agentes con seguridad

Cómo corre un agente, qué puede tocar, dónde corre y quién lo coordina cuando algo falla.

### 08. El runtime del agente y su adaptador

Un contrato propio delante de un agente de código del mercado, con salida estructurada y cancelación.

- El contrato AgentRuntime: misión, tarea, espacio de trabajo, skills, objetivo y plazo
- Un adaptador para OpenCode u otro agente de código
- Salida estructurada: artefactos y estado, no texto suelto
- Cancelación, plazos y máximo de intentos
- Qué se registra: salida redactada, tiempos y consumo, nunca el razonamiento privado
- Agentes reemplazables: cambiar de runtime sin cambiar la fábrica

**Laboratorios**

- Un agente corre una tarea: cambia el plazo y el máximo de intentos y mira cómo termina

**Prácticas**

- Terminal: ejecuta un agente de código en modo no interactivo sobre una carpeta de prueba y guarda su salida en JSON

**La pieza de la fábrica:** Un contrato de runtime que hace reemplazables a los agentes.

### 09. La puerta de herramientas (*tool gateway*) y MCP

Herramientas mediadas, permisos mínimos, credenciales de corta duración y defensa contra instrucciones inyectadas.

- Por qué el agente no toca Git, la terminal ni el despliegue directo
- MCP y adaptadores tipados
- Permisos por agente y riesgo por herramienta
- Credenciales de corta duración y mínimo privilegio
- El contenido del repositorio es dato, no instrucción: la inyección de instrucciones (*prompt injection*)
- Desplegar es un servicio determinista que el agente pide y una política autoriza

**Laboratorios**

- Un agente pide cinco herramientas: cambia sus permisos y mira cuáles pasan, cuáles piden aprobación y cuáles se bloquean
- Un README con una instrucción escondida: mira qué hace un agente sin puerta y uno con puerta

**Prácticas**

- Terminal: un servidor MCP mínimo en Python con una herramienta de solo lectura, probado con el inspector de MCP

**La pieza de la fábrica:** Herramientas mediadas, con permisos y credenciales que caducan.

### 10. Los sandboxes: dónde trabaja el agente

Aislamiento, límites y red denegada por defecto, para que nada corra suelto.

- Qué aísla un sandbox: archivos, procesos, red, recursos y credenciales
- Contenedores sin root, gVisor y microVM como Firecracker: niveles de aislamiento
- Sin socket del motor de contenedores, sin home y sin secretos del anfitrión
- Límites de CPU, memoria y tiempo
- Red denegada por defecto y un proxy de salida con lista permitida
- El worker de confianza que crea y destruye espacios de trabajo

**Laboratorios**

- Prueba el sandbox: un agente intenta leer secretos, salir a internet y llenar el disco, y cada límite responde
- Compara contenedor, gVisor y microVM: aislamiento, arranque y costo

**Prácticas**

- Terminal: ejecuta un proceso de Python con límite de tiempo y memoria y mira cómo se corta

**La pieza de la fábrica:** Todo se ejecuta aislado, con red cerrada y límites.

### 11. La orquestación persistente con Temporal

Workflows que sobreviven a caídas, actividades con efectos, reintentos y aprobaciones que esperan días.

- Workflow y actividad: código determinista y efectos externos
- Historia de eventos y reanudación tras reiniciar el worker
- Reintentos, plazos y efectos idempotentes
- ID determinista: una misión, un workflow
- Señales y consultas: la aprobación humana que espera
- Cancelación ordenada y compensaciones
- Versionar workflows sin romper los que están en marcha

**Laboratorios**

- Mata el worker a mitad de una misión y mira la historia reanudar sin duplicar el PR
- Una aprobación que espera: envía la señal tarde, temprano o nunca

**Prácticas**

- Terminal: un workflow de TypeScript con dos actividades en el servidor de desarrollo de Temporal; detén el worker y vuelve a arrancarlo

**La pieza de la fábrica:** Workflows reanudables con efectos idempotentes.

## Parte 4 · La primera línea: sitios estáticos

La Static Web Factory: la línea de producción que valida toda la plataforma.

### 12. La Static Web Factory: agentes, skills y plantillas

Una fábrica especializada que se registra sobre la plataforma sin cambiarla.

- factory.yaml: capacidades, workflows permitidos y criterios de calidad
- Los agentes: analista de producto, analista de repositorio, diseñador, desarrollador, QA y mantenimiento
- Los skills: Astro, HTML y CSS, diseño adaptable, accesibilidad, SEO, Git y documentación
- Plantillas y sistema de diseño de partida
- Las especificaciones como contrato: spec.json y criterios de aceptación

**Laboratorios**

- Arma la línea: elige agentes y skills y mira qué entregable produce cada eslabón

**Prácticas**

- Terminal: crea un sitio Astro, constrúyelo y sírvelo localmente

**La pieza de la fábrica:** Una fábrica es configuración sobre la plataforma.

### 13. El workflow Create: de la solicitud al sitio en staging

Especificación, aprobación del alcance, diseño, construcción, revisión, PR y staging.

- Registrar el producto y escribir la especificación
- Aprobar el alcance antes de construir
- Diseño y estructura del sitio
- Construir en una rama aislada dentro del sandbox
- QA independiente y vuelta al desarrollador cuando falla
- Pull request, merge autorizado y build reproducible
- Staging, aprobación de producción y promoción del mismo artefacto

**Laboratorios**

- El workflow Create completo: aprueba o rechaza en cada puerta y mira el camino que toma la misión
- QA rechaza dos veces: mira los intentos, el costo acumulado y el límite

**Prácticas**

- Terminal: genera una página con un agente en una rama nueva, revisa el diff con git y ábrela localmente

**La pieza de la fábrica:** Un workflow de creación con aprobaciones en los puntos de riesgo.

### 14. Las puertas de calidad (*quality gates*)

Lo que debe pasar todo cambio antes de publicarse, y quién lo verifica.

- Build, navegación y enlaces internos
- Accesibilidad automática con axe-core, y por qué no equivale a cumplir WCAG
- Lighthouse con umbrales configurables
- Secretos, dependencias y análisis estático con Trivy y Semgrep
- Revisión independiente del diff: quien construye no aprueba
- La línea de base para productos existentes y las excepciones aprobadas

**Laboratorios**

- Ajusta los umbrales de cada puerta y mira qué cambios pasan y cuáles se detienen
- Un sitio con cinco defectos sembrados: cuál puerta atrapa cada uno

**Prácticas**

- Terminal: prueba la navegación de un sitio con Playwright en Python
- Navegador: audita una página pública con Lighthouse en las herramientas de desarrollo

**La pieza de la fábrica:** Puertas de calidad independientes de quien construye.

### 15. Releases, despliegue y rollback

Artefactos por huella, releases inmutables, promoción atómica y restauración sin regenerar código.

- Git y Gitea como fuente de verdad; Gitea Actions como CI
- El artefacto identificado por su huella
- Releases inmutables en NGINX y el puntero que cambia de forma atómica
- Promover el mismo artefacto de staging a producción
- Pruebas de humo después de publicar
- Rollback: elegir un release verificado, autorizar y cambiar el puntero
- Serializar las promociones por entorno

**Laboratorios**

- Publica tres releases, rompe el cuarto y restaura: mira el puntero y lo que ve el visitante

**Prácticas**

- Terminal: simula releases inmutables con carpetas y un enlace simbólico (o un archivo de puntero en Windows) y restaura uno

**La pieza de la fábrica:** Releases inmutables y rollback por puntero.

## Parte 5 · Mantener productos vivos

La fábrica no termina su relación con el producto al desplegarlo.

### 16. Onboard: incorporar y comprender un producto existente

Inventario sin modificar, línea de base de pruebas y la memoria permanente del producto.

- Clonar un commit autorizado y no tocar el código durante el inventario
- Inventario de archivos, stack, scripts y dependencias
- Inteligencia de código con Tree-sitter
- Build aislado y línea de base de pruebas
- La memoria del producto: arquitectura, requerimientos, decisiones, historial y deuda técnica
- Recuperar contexto y contrastarlo con el código actual

**Laboratorios**

- Incorpora un repositorio de ejemplo y mira el inventario y la línea de base que salen

**Prácticas**

- Terminal: genera el inventario de un repositorio público (lenguajes, dependencias y scripts) con un script de Python
- Terminal: extrae las funciones de un archivo con Tree-sitter en Python

**La pieza de la fábrica:** La memoria del producto, versionada y contrastada con el código.

### 17. Update y Fix: cambiar sin romper

Reproducir, cambiar en una rama exclusiva, probar regresiones y convivir con misiones concurrentes.

- Reproducir el problema o especificar el cambio
- Una rama exclusiva por misión
- Pruebas de regresión y revisión del diff
- Si main cambió: revalidar sobre la nueva base
- Dos misiones sobre el mismo producto sin perder cambios
- Refactorizar con la conducta fijada por pruebas

**Laboratorios**

- Dos misiones concurrentes: elige el orden de merge y mira conflictos, revalidaciones y resultado

**Prácticas**

- Terminal: provoca un conflicto entre dos ramas con Git, resuélvelo y vuelve a correr las pruebas

**La pieza de la fábrica:** Cambios aislados, revalidados sobre la base actual.

### 18. El mantenimiento proactivo: eventos, dependencias y monitoreo

La fábrica detecta por sí misma enlaces rotos, dependencias viejas y caídas, y abre una sola misión.

- Fábrica reactiva y fábrica proactiva
- La puerta de eventos: webhooks autenticados y deduplicación
- Renovate: actualizar dependencias con lockfile y clasificar el riesgo
- Monitoreo sintético con Uptime Kuma y métricas con Prometheus
- Enlaces, certificados y disponibilidad
- Una alerta, una misión: límites de frecuencia e interruptor de circuito (*circuit breaker*)

**Laboratorios**

- Llueven alertas del mismo enlace roto: activa la deduplicación y el interruptor y cuenta las misiones
- Clasifica cinco actualizaciones de dependencias por riesgo y mira qué política aplica a cada una

**Prácticas**

- Terminal: revisa los enlaces de un sitio local con un comprobador de enlaces
- Terminal: lista las dependencias desactualizadas de un proyecto con pnpm outdated

**La pieza de la fábrica:** Eventos deduplicados que se vuelven misiones con evidencia.

## Parte 6 · Gobierno, costo y medición

Lo que hace confiable a la fábrica: identidad, políticas, auditoría, costos y evaluación.

### 19. Identidad, secretos y políticas

Personas, agentes y servicios con identidades separadas, secretos fuera de los agentes y reglas como código.

- Tres identidades: humana, de agente y de servicio
- Keycloak para personas y servicios
- OpenBao para secretos, y los secretos que nunca llegan a un agente
- Políticas como código con Open Policy Agent
- Aprobaciones atadas al alcance y a la huella aprobada
- Lo que nunca hace un agente: autoaprobarse, cambiar políticas o promover a producción

**Laboratorios**

- Escribe una regla de política y mira qué solicitudes de cinco agentes permite o niega

**Prácticas**

- Terminal: evalúa una política de OPA sobre una solicitud en JSON con su binario de un solo archivo

**La pieza de la fábrica:** Identidades separadas y políticas fuera de los agentes.

### 20. Observabilidad, auditoría y FinOps

Trazas de cada misión, registro de auditoría y cuánto cuesta cada cambio.

- Trazas con OpenTelemetry: de la misión a cada llamada
- Langfuse para las llamadas a modelos y sus costos
- El evento de auditoría: actor, acción, recurso, resultado y traza
- Presupuestos por misión, límites de tokens y tiempo
- Costo por misión exitosa y dónde se va el dinero
- Copias de seguridad y pruebas de restauración de la base de datos, Git y los artefactos

**Laboratorios**

- La traza de una misión: abre cada tramo y mira duración, modelo y costo
- Agota el presupuesto a mitad de misión y mira qué se cancela y qué no se publica

**Prácticas**

- Terminal: instrumenta un script de Python con OpenTelemetry y mira los tramos en la consola

**La pieza de la fábrica:** Cada misión trazada, auditada y con su costo.

### 21. Evaluar la fábrica: pruebas de aceptación y métricas

Cómo saber si la fábrica funciona y si un cambio de modelo o de skill la mejora.

- Las pruebas de aceptación de punta a punta de la versión 0.1
- Un conjunto fijo de productos y tareas para comparar
- Métricas: tiempo de entrega, rendimiento al primer intento, tasa de autonomía, tasa de fallas de cambio y tiempo de recuperación
- Intervención no es aprobación: conservar los denominadores
- Evaluar agentes y skills con Promptfoo o DeepEval
- Cambiar de modelo solo con evidencia

**Laboratorios**

- El tablero de la fábrica: cambia el modelo o un skill y compara las métricas sobre el mismo conjunto de tareas

**Prácticas**

- Terminal: una evaluación de Promptfoo con tres casos de un skill

**La pieza de la fábrica:** Una fábrica evaluada con un conjunto fijo y métricas honestas.

## Parte 7 · Nuevas líneas: de sitios a aplicaciones

La misma plataforma, nuevas fábricas: contenido, aplicaciones web, aplicaciones móviles y la fábrica que se construye a sí misma.

### 22. Agregar una línea: sitios con CMS, formularios y APIs

Cómo crece una fábrica con un dominio nuevo sin tocar la plataforma.

- La escalera de casos de uso: estático, contenido, interactivo, full-stack, empresarial y distribuido
- Sitios con CMS: el contenido lo edita una persona, el código lo mantiene la fábrica
- Formularios, validaciones y una API pequeña
- Nuevos agentes, skills, gates y plantillas para el dominio
- Migrar un producto de una fábrica a otra
- No pasar a full-stack antes de cumplir los gates de la versión 0.1

**Laboratorios**

- Sube un producto por la escalera y mira qué agentes, skills y gates se agregan en cada peldaño

**Prácticas**

- Terminal: agrega un formulario con validación a un sitio Astro y pruébalo con Playwright

**La pieza de la fábrica:** Una línea nueva es una fábrica nueva sobre la misma plataforma.

### 23. La Web App Factory: aplicaciones full-stack

Backend, base de datos, autenticación y entornos de vista previa en una línea de producción.

- El perfil tecnológico: frontend, backend, base de datos y autenticación
- Agentes de arquitectura, backend y datos
- Contratos de API primero y pruebas de contrato
- Migraciones de base de datos y datos de prueba
- Autenticación, roles y secretos de la aplicación
- Entornos de vista previa por pull request
- Banderas de funcionalidad con Unleash y despliegues graduales
- Rollback con datos: cuando restaurar el código no basta

**Laboratorios**

- La línea full-stack: una misión con migración de base de datos; elige rollback de código o de datos y mira el resultado
- Enciende una bandera para el 10 %, 50 % y 100 % de los usuarios y mira los errores

**Prácticas**

- Terminal: una API con Fastify y SQLite, su migración y una prueba de contrato

**La pieza de la fábrica:** Contratos primero y entornos de vista previa por cambio.

### 24. La Mobile Factory: aplicaciones móviles

Lo que cambia cuando el producto se instala en un teléfono: compilación, firma, pruebas en dispositivos y tiendas.

- PWA, multiplataforma (React Native con Expo, Flutter) y nativa: el perfil del producto
- Compilar en la nube y firmar: certificados y llaves que nunca ve un agente
- Pruebas en emuladores y dispositivos con Maestro o Detox
- Canales de prueba y publicación en App Store y Google Play
- Actualizaciones por el aire y versiones que conviven en la calle
- La revisión de la tienda como una puerta de calidad externa
- Monitoreo de fallas y opiniones de usuarios como eventos de la fábrica

**Laboratorios**

- El camino a la tienda: una versión pasa por compilación, firma, pruebas, canal beta y revisión; rechaza en cualquier punto
- Varias versiones instaladas a la vez: publica un cambio de API y mira qué teléfonos se rompen

**Prácticas**

- Terminal: crea una app con Expo y ábrela en tu teléfono con Expo Go
- Navegador: instala una PWA pública y revisa su manifiesto en las herramientas de desarrollo

**La pieza de la fábrica:** Una línea móvil con firma fuera de los agentes y la tienda como puerta.

### 25. La Meta Factory y la fábrica que se construye a sí misma

Administrar muchas fábricas y dejar que la fábrica construya su propio portal, sin elevar sus privilegios.

- La Meta Factory: crear y administrar fábricas especializadas
- El portal: Product Studio, Mission Control, Agent Studio, Skills Hub y Governance Center
- El portal como misión de la propia fábrica
- Agentes que administran la plataforma con permisos acotados y revisión externa
- L5: proponer cambios a sí misma, nunca aprobarlos
- Portales de ingeniería del mercado como Backstage

**Laboratorios**

- La fábrica propone un cambio a su propio código: mira qué puertas y qué personas debe pasar según lo que toque

**Prácticas**

- Navegador: recorre la demostración pública de Backstage y ubica su catálogo de software

**La pieza de la fábrica:** La fábrica propone; los controles externos disponen.

### 26. Proyecto final: tu fábrica en ocho sprints

El plan de implementación, las decisiones pendientes y las cinco misiones que prueban que funciona.

- Los ocho sprints y su criterio de salida
- Las decisiones pendientes: proveedor de modelos, presupuesto, máquina, hosting y política de producción
- Las cinco misiones del primer hito: crear, agregar una sección, corregir un enlace, actualizar una dependencia y restaurar
- Las pruebas que niegan: herramienta no autorizada, secretos, despliegue sin aprobación y presupuesto agotado
- Riesgos frecuentes y cómo detectarlos a tiempo
- Del MVP a la plataforma de la empresa

**Laboratorios**

- Planifica tus sprints: mueve entregables entre sprints y mira qué criterios de salida dejan de cumplirse

**Prácticas**

- Terminal: escribe el primer criterio de salida como prueba automática y córrelo

**La pieza de la fábrica:** Un plan por sprints con criterios de salida verificables.
