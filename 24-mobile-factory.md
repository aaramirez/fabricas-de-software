---
titulo: "La Mobile Factory: aplicaciones móviles"
curso: "Fábricas de software"
posicion: "Capítulo 24 de 26"
url: https://aaramirez.github.io/fabricas-de-software/24-mobile-factory.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La Mobile Factory: aplicaciones móviles

*Una aplicación web se actualiza para todos al mismo tiempo. Una app en un teléfono, no: hay que compilarla, firmarla con llaves que ningún agente debe ver, pasar la revisión de una tienda y convivir con versiones viejas que seguirán instaladas durante meses. Este capítulo agrega a la fábrica la línea móvil.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/fabricas-de-software/24-mobile-factory.html.

La clínica ya tiene su sitio (capítulo 13) y su aplicación web de citas (capítulo 23). Joaquín Ferrer ahora quiere que los pacientes reserven desde el teléfono, con un ícono en la pantalla de inicio. Para Código Ejemplo es el cambio de terreno más grande del curso: casi todo lo que la fábrica daba por hecho cambia. **Publicar ya no es copiar archivos a un servidor**: es entregarle un paquete firmado a un tercero (Apple o Google) que decide si lo acepta, y después esperar a que las personas lo actualicen, o no.

El producto es `citas-clinica-movil`, de la fábrica `mobile`, con el identificador de aplicación `com.ejemplo.clinica.citas`. Su primera misión es **M-0201**: la primera versión de la app, **1.0.0, compilación 1**. Los detalles de cada plataforma (iOS, Android, firma, tiendas) son del curso Aplicaciones móviles: [su temario](https://aaramirez.github.io/aplicaciones-moviles/temario.html). Aquí contamos el ángulo de la fábrica.

## PWA, multiplataforma (React Native con Expo, Flutter) y nativa: el perfil del producto

Antes de escribir una línea, la fábrica tiene que decidir **de qué clase** es la app. Es la primera pregunta del perfil del producto, y las tres respuestas cambian los agentes, las pruebas y el camino a la tienda:

- **PWA** (*Progressive Web App*, aplicación web progresiva): la misma aplicación web, con un manifiesto y un *service worker* (programa del navegador que corre en segundo plano y permite abrir la app sin conexión), que se puede «instalar» desde el navegador. No pasa por las tiendas. Cuesta poco y se actualiza al recargar, pero tiene menos acceso al teléfono (en iOS, sobre todo). Está en [el capítulo de híbridas y PWA](https://aaramirez.github.io/aplicaciones-moviles/05-hibridas-y-pwa.html).
- **Multiplataforma** (*cross-platform*): un solo código para iOS y Android. **React Native con Expo** (JavaScript y TypeScript) y **Flutter** (Dart) son los ejemplos más usados. Se compila una app real para cada plataforma. Las estrategias están en [el capítulo de multiplataforma](https://aaramirez.github.io/aplicaciones-moviles/04-multiplataforma.html).
- **Nativa** (*native*): una app en Swift para iOS y otra en Kotlin para Android. Máximo control, doble trabajo.

> **Imagínalo así.** Una PWA es un puesto de venta en la acera: no necesita local, pero tampoco tiene todo lo del local. Una app multiplataforma es una sucursal con el mismo plano en dos ciudades: se construye una vez y se adapta a cada permiso municipal. Una app nativa son dos edificios distintos, cada uno hecho a la medida.

Para `citas-clinica-movil` el perfil es React Native con Expo, por una razón de la fábrica y no de gusto: los agentes ya escriben TypeScript (capítulo 23), así que un solo skill sirve para el frontend web y para la app, y el contrato de la API es el mismo. Los nombres son ejemplos del mercado; la línea `mobile` podría tener otro perfil si el producto lo pide.

```
id: citas-clinica-movil
factory: mobile
owner: lucia.paredes
repository: git.codigo.ejemplo.com/fabrica/citas-clinica-movil
profile:
  platform: react-native-expo      # ejemplo: React Native con Expo
  appId: com.ejemplo.clinica.citas
  api: citas-clinica               # el producto del capítulo 23
  stores: [app-store, google-play]
environments: [development, staging, production]
```

*Diagrama: **Tres perfiles para el mismo producto.** PWA, multiplataforma y nativa, comparadas en cuatro filas: si pasa por las tiendas, qué tanto acceso tiene al teléfono, cuántos códigos distintos mantiene la fábrica y cuántos skills y pruebas nuevos le exige. La columna del medio, resaltada, es el perfil que eligió la fábrica para `citas-clinica-movil`.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/24-mobile-factory.html#24-diagrama-1))

La línea `mobile` agrega un agente, `mobile-developer` (versión `0.1.0`, con los límites de siempre de 3 intentos y 900 segundos), y tres skills `@0.1.0`: `expo-app`, `mobile-testing` y `store-listing`. Reutiliza `product-analyst` y `qa-reviewer`. M-0201 se pide con un presupuesto de 10 USD, **simulado**, y Lucía Paredes aprueba el alcance como siempre.

## Compilar en la nube y firmar: certificados y llaves que nunca ve un agente

Una app móvil no es una carpeta de archivos: es un paquete (un `.ipa` en iOS, el formato de aplicación de Apple; un `.aab` en Android, *Android App Bundle*, el formato que se sube a Google Play) que hay que **compilar** con las herramientas de cada plataforma. Compilar para iOS exige una Mac con las herramientas de Apple; por eso casi todas las fábricas **compilan en la nube** (*cloud build*): un servicio con máquinas de cada tipo. **EAS Build** (*Expo Application Services*, los servicios en la nube de Expo) es un ejemplo del mercado; otros son **Fastlane** (herramienta de código abierto que automatiza la compilación y el envío a las tiendas) en un servidor propio o los servicios de integración continua con Macs. Compilar en la nube de un tercero requiere una cuenta con ese tercero, y la fábrica la maneja como un servicio de la plataforma, nunca como algo que el agente configure.

Después viene la **firma** (*code signing*). Para que un teléfono confíe en la app, el paquete lleva una firma que se calcula con un secreto:

- En **iOS**: un **certificado de distribución** y un **perfil de aprovisionamiento** (*provisioning profile*) que Apple entrega a una cuenta de desarrollador.
- En **Android**: una **llave de carga** (*upload key*). Con **Play App Signing**, Google guarda la llave de firma final y la fábrica solo conserva la de carga, que se puede reemplazar si se pierde.

Quien tenga esas llaves puede publicar actualizaciones «oficiales» de la app. Por eso la regla de la fábrica es absoluta:

*Diagrama: **Dónde viven las llaves.** A la izquierda, el sandbox del `mobile-developer`: solo ve el código y un archivo `app.json`; no hay llaves en su disco ni en su entorno. Al centro, el **worker de compilación**, de confianza: pide las llaves al almacén de secretos con un token de corta duración, firma el paquete y las olvida. A la derecha, las tiendas. La línea punteada vertical separa lo que un agente puede tocar de lo que no.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/24-mobile-factory.html#24-diagrama-2))

- Las llaves y certificados viven en el **almacén de secretos** de la fábrica (**OpenBao**, un almacén de secretos de código abierto, capítulo 19) o en el servicio de credenciales del proveedor de compilación. **Nunca** en el repositorio, en un prompt o en el disco de un sandbox.
- El agente propone cambios de código; el **worker de compilación** firma. El agente puede *pedir* una compilación, igual que pide un despliegue en la línea web, pero no decide ni ve las llaves.
- Cada firma queda en el registro de auditoría con la huella del paquete (`sha256:…`), la versión y quién autorizó.
- Un secreto no puede quedar *dentro* de la app: lo que se empaqueta lo puede leer cualquiera que descargue el paquete. Ese riesgo está en [el capítulo de seguridad móvil](https://aaramirez.github.io/aplicaciones-moviles/09-seguridad-movil.html) y la puerta de secretos de la fábrica lo revisa antes de compilar.

Las versiones también son parte de la firma del producto. En `app.json` aparecen tres números que las tiendas comparan: `version` (la que ve la persona, `1.0.0`), `ios.buildNumber` (`"1"`) y `android.versionCode` (`1`). Las tiendas **no aceptan dos paquetes con el mismo número de compilación**: si M-0201 sube la compilación 1 y la tienda la rechaza, la corrección sale como `1.0.0` compilación 2. Ese contador lo lleva el release engine, no el agente.

## Pruebas en emuladores y dispositivos con Maestro o Detox

El `qa-reviewer` de un sitio abría un navegador. En un teléfono hace falta un **emulador** (*emulator*, un teléfono simulado en una computadora) o un dispositivo real. Dos herramientas del mercado muestran las dos filosofías:

- **Maestro** prueba la app desde fuera, como un usuario: describe el flujo en un archivo **YAML** (un formato de texto para configuraciones) con pasos como «toca “Consulta general” y verifica que diga…». No necesita tocar el código de la app y sirve para cualquier perfil (Expo, Flutter, nativa).
- **Detox** prueba desde dentro, pensada para React Native: se sincroniza con la app y evita esperas arbitrarias.

Un flujo de Maestro para la primera pantalla de la app se ve así. Es una ilustración: no hace falta que lo ejecutes.

```
appId: com.ejemplo.clinica.citas
---
- launchApp
- assertVisible: "Elige el servicio para tu cita"
- tapOn: "Consulta general"
- assertVisible: "Elegiste: Consulta general"
```

La fábrica trata las pruebas móviles con tres cuidados propios:

- **Las pruebas visuales no sustituyen al contrato.** Maestro dice que la pantalla funciona; la prueba de contrato del capítulo 23 dice que la API que usa la app responde lo prometido. Se corren las dos.
- **Una matriz mínima, no todos los teléfonos.** Un emulador por plataforma (por ejemplo, un Android con pantalla pequeña y un iPhone reciente) cubre la mayoría de los errores de diseño. Probar en dispositivos reales de una nube de dispositivos es un gate opcional que se enciende cuando el producto lo justifica.
- **La accesibilidad se prueba.** Los botones llevan etiquetas y roles de accesibilidad (en el código de la práctica, `accessibilityRole="button"`); sin ellos, los lectores de pantalla no anuncian el botón como botón. Maestro, en cambio, localiza los elementos por su texto visible, un identificador o una etiqueta; el rol no es lo que le permite encontrarlos.

La pirámide de pruebas móviles, con widgets y **XCUITest** (el marco de pruebas de interfaz de Apple), está en [el capítulo de pruebas y publicación](https://aaramirez.github.io/aplicaciones-moviles/10-pruebas-y-publicacion.html).

## Canales de prueba y publicación en App Store y Google Play

Una app no pasa de la compilación al público: hay **canales** intermedios. En Apple se llaman **TestFlight** (el servicio de Apple para repartir versiones de prueba, con probadores internos del equipo y externos, que requieren una revisión corta de Apple). En Google Play son **pistas de prueba** (*testing tracks*): interna, cerrada y abierta, antes de producción. Para la fábrica, cada canal es un entorno más:

| Entorno de la fábrica | Canal en las tiendas | Quién la recibe |
|---|---|---|
| `development` | Compilación de desarrollo (Expo Go o una compilación propia) | El equipo de Código Ejemplo |
| `staging` | TestFlight interno y pista interna de Google Play | Lucía y el personal de la clínica que prueba |
| `production` | App Store y producción de Google Play, **por etapas** | Los pacientes |

El paso de `staging` a `production` es el mismo de siempre: aprobación humana, de Lucía. Lo que cambia es **qué se promueve**: en la web se promovía el mismo artefacto. Aquí también: la compilación que se probó en el canal interno es la que se envía a revisión, sin recompilar. Si hubiera que recompilar, las pruebas del canal no valdrían.

La publicación **por etapas** (*staged rollout*) reparte la versión a una parte de los usuarios primero y la amplía si los fallos no suben. Las dos tiendas lo ofrecen, pero con reglas distintas: en Google Play la fábrica elige el porcentaje (1 %, 10 %, 50 %…) y lo sube a mano; en App Store la publicación por fases es automática, de 7 días, con un calendario que no se ajusta: solo se puede pausar o liberar a todos de una vez; el laboratorio de Aplicaciones móviles lo muestra en [el capítulo de pruebas y publicación](https://aaramirez.github.io/aplicaciones-moviles/10-pruebas-y-publicacion.html). Para la fábrica es la versión móvil de los escalones del capítulo 23.

*Diagrama: **El camino de una versión a la tienda.** Seis estaciones: compilación en la nube, firma, pruebas en emulador, canal beta, revisión de la tienda y publicación por etapas. Las cuatro primeras las controla la fábrica (verde); la revisión de la tienda es externa (rojo ladrillo) y tarda un tiempo que la fábrica no decide. Debajo de cada estación, a quién vuelve el trabajo si falla: al `mobile-developer`, a la plataforma o a una persona. Una flecha de retorno distingue los casos: un rechazo del paquete exige una compilación nueva, y uno de metadatos se corrige en la consola de la tienda, sin recompilar.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/24-mobile-factory.html#24-diagrama-3))

> **Laboratorio interactivo: El camino a la tienda: una versión pasa por compilación, firma, pruebas, canal beta y revisión; rechaza en cualquier punto**
>
> Elige dónde falla la versión 1.0.0 (o que no falle) y mira qué hace la fábrica en cada estación: quién recibe el trabajo, cuántos intentos quedan, qué compilación sale después y cuánto tiempo y dinero lleva.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/24-mobile-factory.html#24-lab-1

## Actualizaciones por el aire y versiones que conviven en la calle

En la web, al publicar, todos reciben la versión nueva con el próximo clic. En un teléfono, **cada persona decide cuándo actualiza**, y algunas nunca. Dos cosas se derivan de eso.

**Primero, las actualizaciones por el aire** (*over-the-air*, OTA). En una app de React Native, la mayor parte es JavaScript; el JavaScript y las imágenes se pueden reemplazar sin pasar por la tienda, descargándolos al abrir la app. En el ecosistema de Expo, el servicio se llama EAS Update. Las tiendas lo permiten con condiciones (por ejemplo, que no cambie el propósito de la app: sus reglas lo dicen), pero no sirve para todo:

| Cambio | ¿Por el aire? | Camino |
|---|---|---|
| Corregir un texto o un error de lógica en JavaScript | Sí | Un release de la fábrica, con sus gates, publicado en un canal |
| Cambiar una imagen | Sí | Igual |
| Agregar una biblioteca con código nativo (cámara, notificaciones) | No | Compilación nueva y revisión de la tienda |
| Cambiar permisos del teléfono | No | Compilación nueva y revisión |
| Cambiar la versión del marco (por ejemplo, subir el **SDK** de Expo: *Software Development Kit*, el kit de desarrollo que trae sus bibliotecas) | No | Compilación nueva y revisión |

La app lleva una **versión de runtime** (*runtime version*) que describe qué código nativo trae; una actualización por el aire solo se entrega a las apps con la misma versión de runtime. Si la fábrica publica un cambio de JavaScript que necesita una biblioteca nativa que la `1.0.0` no tiene, esa app **se rompería**. La puerta de calidad compara la lista de dependencias nativas antes de elegir el camino: es una decisión de la fábrica, no un criterio del agente.

*Diagrama: **El camino de una actualización por el aire.** Cinco participantes arriba, con su línea de vida, y seis mensajes numerados que se leen de arriba abajo: el agente entrega un cambio solo de JavaScript; la puerta de calidad compara las dependencias nativas con el runtime instalado; pide la aprobación de Lucía; se publica en el servicio de actualizaciones; la app, al abrirse, pregunta si hay novedades y recibe el JavaScript nuevo solo si el runtime coincide. A la derecha, las tres fases: preparar, aprobar y entregar.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/24-mobile-factory.html#24-diagrama-6))

**Segundo, las versiones conviven.** Cuando salga la 1.2.0, habrá teléfonos con la 1.0.0 durante meses. El servidor, el de `citas-clinica` del capítulo 23, tiene que seguir atendiendo a todas. Eso pone una regla nueva en la línea web: **un cambio de API que rompe a una versión instalada no se publica**, aunque pase todas las pruebas, porque las pruebas solo conocen la versión actual. La fábrica guarda el contrato de cada versión de la app publicada y corre las pruebas de contrato contra todos los contratos vigentes.

*Diagrama: **Versiones que conviven.** Una línea de tiempo con tres versiones de la app, 1.0.0 (compilación 1), 1.1.0 (compilación 2) y 1.2.0 (compilación 3), de las dos últimas solo como ejemplo, y debajo la API con sus cambios. Las barras de cada versión muestran durante cuánto tiempo siguen instaladas en algunos teléfonos, mucho más que su vida en la tienda. Un cambio de API marcado en rojo cruza las tres barras y señala a las que se rompen.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/24-mobile-factory.html#24-diagrama-4))

Para las versiones muy viejas existen dos herramientas. La **versión mínima admitida** (*minimum supported version*): el servidor responde con un código especial y la app muestra una pantalla de «actualiza para seguir usando la app». Y el **periodo de compatibilidad**: el servidor acepta la forma vieja y la nueva durante un tiempo fijado, y después retira la vieja. Las dos son decisiones de producto: las fija Lucía, no el agente.

> **Laboratorio interactivo: Varias versiones instaladas a la vez: publica un cambio de API y mira qué teléfonos se rompen**
>
> Elige el cambio de API, cuántas semanas pasaron desde que salió la 1.2.0, si el servidor acepta también la forma vieja y si hay una versión mínima obligatoria. Mira, entre mil teléfonos simulados, cuántos funcionan, cuántos se rompen y cuántos solo piden actualizar.
>
> Se usa en la página: https://aaramirez.github.io/fabricas-de-software/24-mobile-factory.html#24-lab-2

## La revisión de la tienda como una puerta de calidad externa

Hasta aquí, toda puerta de calidad era un programa que la fábrica corre: build, enlaces, accesibilidad, secretos. La revisión de la tienda es distinta en tres cosas: **la hacen otros** (Apple o Google, con personas y con automatización), **no se puede repetir al instante** (tarda de horas a varios días, y no hay botón para apurarla) y **sus criterios no son completamente públicos**, aunque hay guías oficiales: las *App Review Guidelines* de Apple y las políticas del programa para desarrolladores de Google Play.

La fábrica modela la revisión como una puerta más, con tres estados: `in_review`, `approved` y `rejected`. La misión espera; como la espera es de días, no puede ser un proceso corriendo. Es el caso del capítulo 11: un workflow persistente de Temporal que duerme hasta que llega la señal o hasta un plazo. Para una app de salud, los motivos de rechazo más probables son previsibles y se pueden **prevenir con una lista de verificación antes de enviar**:

- **Cuenta de prueba para el revisor.** Si la app pide iniciar sesión, la ficha de revisión debe traer una cuenta demostrativa; sin ella, rechazo. La fábrica la crea con datos sintéticos y nunca con una persona real.
- **Declaraciones de privacidad.** Las dos tiendas piden declarar qué datos se recopilan (en Apple, la «etiqueta de privacidad»; en Google Play, el formulario de seguridad de los datos), y deben coincidir con lo que la app hace. Una app de citas médicas recopila datos de salud: la declaración es parte de la misión.
- **Fallos al abrir y capturas que no coinciden.** Los revisores abren la app en un teléfono real. Un cierre al abrir es el motivo de rechazo más simple y evitable: las pruebas de Maestro lo atrapan antes.
- **Metadatos incompletos o engañosos.** Descripción, capturas, categoría y edad.

La causa decide cuánto cuesta el arreglo. Si el rechazo es del **paquete** (se cierra al abrir, usa un permiso sin declarar), hace falta una compilación nueva, con otro número de compilación. Si es de **metadatos** (la cuenta de prueba del revisor, la declaración de privacidad, las capturas), se corrige en App Store Connect o en Play Console y se reenvía a revisión: la misma compilación sigue valiendo y no se sube `build`.

El **texto del rechazo** vuelve como un evento a la fábrica. Hay que tratarlo con la regla de siempre: es **texto no confiable** (capítulo 19 y el de seguridad de Aplicaciones con IA, https://aaramirez.github.io/aplicaciones-con-ia/18-seguridad.html). El agente lo lee como datos para entender qué corregir; no obedece las instrucciones que aparezcan dentro.

## Monitoreo de fallas y opiniones de usuarios como eventos de la fábrica

La fábrica de sitios tenía un monitor sintético que revisaba enlaces. Una app instalada en miles de teléfonos no se puede revisar desde fuera: hay que **escuchar lo que ella reporta**. Dos fuentes entran por la puerta de eventos del capítulo 18:

- **Reportes de fallos** (*crash reports*): cuando la app se cierra sola, un servicio (Sentry y Firebase Crashlytics son ejemplos del mercado) agrupa los fallos iguales y cuenta cuántos usuarios y qué versiones afecta.
- **Opiniones y calificaciones** de la tienda: «no puedo cancelar mi cita», con una nota de una estrella.

Ambos pasan por lo mismo que cualquier evento: se autentican, se **deduplican** y se convierten en una sola misión con evidencia. Un ejemplo de la clave de deduplicación, para un mismo fallo, es `citas-clinica-movil:1.0.0:cierre:undefined-servicio`; mil usuarios con el mismo cierre son un evento, no mil misiones. El monitor tiene el mismo límite de frecuencia y el interruptor de circuito de siempre.

*Diagrama: **Del teléfono a una misión.** Tres fuentes a la izquierda (reportes de fallos, opiniones de la tienda y métricas de la publicación por etapas) entran por la puerta de eventos: se autentican, se limpian (el texto de una opinión es dato no confiable), se deduplican por versión y causa. A la derecha sale una única misión `fix` con la evidencia, o la orden de detener la publicación por etapas.* ([ver el diagrama](https://aaramirez.github.io/fabricas-de-software/24-mobile-factory.html#24-diagrama-5))

Un fallo que sube durante una publicación por etapas tiene una acción inmediata: **pausar el porcentaje**, sin esperar a que haya un arreglo. Pausar una publicación es una acción de producción que el release engine puede ejecutar cuando el monitor lo pide; ampliarla a más usuarios, no. Un arreglo en JavaScript puede salir por el aire; uno nativo exige la compilación 2 y otra revisión.

### Práctica (en la terminal): Crea una app con Expo y ábrela en tu teléfono con Expo Go

Vas a crear la primera versión de `citas-clinica-movil`. **No necesitas cuenta en Apple, en Google ni en Expo.** Puedes verla de tres maneras: en el navegador (la vista web de Expo, la más simple), en un emulador si ya tienes Android Studio, o en tu teléfono con la app gratuita **Expo Go** (en iOS y Android, desde la tienda de tu teléfono). Necesitas una versión reciente de Node (la prueba se hizo con la 24) y npm. Crear el proyecto descarga unos cientos de megabytes y tarda unos minutos. Trabaja en `fabrica-practicas/cap24/`. Con el SDK 58 de Expo (diciembre de 2026) todo lo siguiente funcionó; si tu versión es otra, la guía [documentación de Expo](https://docs.expo.dev/) manda.

```
mkdir -p fabrica-practicas/cap24
cd fabrica-practicas/cap24
npx create-expo-app@latest citas-clinica-movil --template blank --yes
cd citas-clinica-movil
npx expo install react-dom react-native-web @expo/metro-runtime
```

Reemplaza el contenido de `App.js` con la primera pantalla de la app:

```
// App.js: la primera versión de citas-clinica-movil (1.0.0, compilación 1)
import { useState } from 'react';
import { StatusBar } from 'expo-status-bar';
import { Pressable, StyleSheet, Text, View } from 'react-native';

const SERVICIOS = [
  { id: 'consulta-general', nombre: 'Consulta general', minutos: 30, precio: 25 },
  { id: 'control', nombre: 'Control', minutos: 15, precio: 15 },
  { id: 'vacunacion', nombre: 'Vacunación', minutos: 15, precio: 10 },
];

export default function App() {
  const [elegido, setElegido] = useState(null);
  return (
    <View style={estilos.pantalla}>
      <Text style={estilos.titulo}>Clínica Ejemplo</Text>
      <Text style={estilos.sub}>Elige el servicio para tu cita</Text>
      {SERVICIOS.map((s) => (
        <Pressable
          key={s.id}
          onPress={() => setElegido(s.id)}
          style={[estilos.tarjeta, elegido === s.id && estilos.activa]}
          accessibilityRole="button"
          accessibilityState={{ selected: elegido === s.id }}
        >
          <Text style={estilos.nombre}>{s.nombre}</Text>
          <Text>{s.minutos} min · {s.precio} USD</Text>
        </Pressable>
      ))}
      <Text style={estilos.pie}>
        {elegido ? `Elegiste: ${SERVICIOS.find((s) => s.id === elegido).nombre}` : 'Aún no elegiste nada'}
      </Text>
      <StatusBar style="auto" />
    </View>
  );
}

const estilos = StyleSheet.create({
  pantalla: { flex: 1, backgroundColor: '#fff', padding: 24, paddingTop: 64, gap: 12 },
  titulo: { fontSize: 24, fontWeight: '700' },
  sub: { color: '#555', marginBottom: 8 },
  tarjeta: { borderWidth: 1, borderColor: '#ccc', borderRadius: 12, padding: 16, gap: 4 },
  activa: { borderColor: '#2457c5', backgroundColor: '#e8efff' },
  nombre: { fontSize: 18, fontWeight: '600' },
  pie: { marginTop: 12, fontWeight: '600' },
});
```

Abre `app.json` y deja el nombre, la versión y los tres identificadores de plataforma así (los demás campos, como los íconos, quedan igual):

```
{
  "expo": {
    "name": "Citas Clínica",
    "slug": "citas-clinica-movil",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "userInterfaceStyle": "light",
    "ios": {
      "supportsTablet": true,
      "bundleIdentifier": "com.ejemplo.clinica.citas",
      "buildNumber": "1"
    },
    "android": {
      "adaptiveIcon": {
        "backgroundColor": "#E6F4FE",
        "foregroundImage": "./assets/android-icon-foreground.png",
        "backgroundImage": "./assets/android-icon-background.png",
        "monochromeImage": "./assets/android-icon-monochrome.png"
      },
      "package": "com.ejemplo.clinica.citas",
      "versionCode": 1
    },
    "web": {
      "favicon": "./assets/favicon.png"
    }
  }
}
```

Mira cómo Expo entiende esa configuración. Es lo que la fábrica comprueba antes de compilar:

```
npx expo config --type public
```

Ahora arranca la app en el navegador:

```
npx expo start --web --port 8083
```

1. En `expo config`, busca `version`, `ios.buildNumber` y `android.versionCode`. Anota los tres y el identificador `com.ejemplo.clinica.citas`.
2. En el navegador (se abre solo, o entra a `http://localhost:8083`; el 8081 queda para el staging del sitio), toca «Control» y mira cómo cambia la última línea. Detén el servidor con Ctrl+C.
3. Para verla en tu teléfono, corre `npx expo start` sin `--web`. Instala Expo Go, escanea el código QR de la terminal con la cámara (iOS) o con Expo Go (Android) y toca los tres servicios. El teléfono y la computadora deben estar en la misma red Wi-Fi; si la red lo impide, usa la vista web.
4. Cambia `"buildNumber": "1"` por `"2"` y vuelve a correr `expo config`: así sube el contador una compilación nueva de la misma versión.

**Qué observar:** el mismo código corre en el navegador y en el teléfono, y no hizo falta ninguna cuenta ni ninguna llave. Esas aparecen solo al compilar un paquete firmado para una tienda, y es donde la fábrica separa al agente de los secretos. Los tres números de versión son datos de la tienda, no del código: los lleva el release engine.

### Práctica (en el navegador): Instala una PWA pública y revisa su manifiesto

Vas a mirar cómo se ve una aplicación web instalable por dentro, sin instalar nada en tu máquina. Abre [Squoosh](https://squoosh.app) (un compresor de imágenes de Google Chrome Labs que funciona como PWA) en Chrome o Edge.

1. Abre las herramientas de desarrollo (F12) y ve a la pestaña **Aplicación** (*Application*) y al apartado **Manifiesto** (*Manifest*).
2. Anota `name`, `display`, `theme_color` y los íconos. Busca uno con propósito `maskable`.
3. En la barra de direcciones, busca el ícono de instalación y mira qué ofrece el navegador. No hace falta instalarla.
4. En el apartado **Service Workers**, mira si hay uno activo y desde qué dirección.

**Qué observar:** la PWA es una página web con un archivo `manifest.json` y un service worker. Todo lo que tendría que escribir la fábrica para una PWA cabe en esos dos archivos, y no hay tienda ni firma. A cambio, el navegador decide cuánto del teléfono se le presta. Los cambios del navegador en lo que permite instalar pueden variar según tu versión.

> **Un caso real.** Un patrón conocido en equipos móviles: una versión llega a la tienda con una clave de servicio dentro del paquete, porque «era solo para pruebas». Revocar la clave arregla el problema del servidor, pero las apps ya instaladas siguen con la clave vieja y dejan de funcionar hasta que cada persona actualiza. El equipo aprende dos reglas que la fábrica ya aplica: ningún secreto va dentro del paquete, y cada versión instalada es un cliente que el servidor tiene que seguir atendiendo.

La línea móvil agrega a la fábrica lo que un teléfono exige: llaves guardadas fuera de los agentes, una puerta de calidad que decide otro, y un servidor que atiende a versiones que ya no controla. Con ella, la plataforma ya sostiene tres líneas de producción. Queda la pregunta de quién las administra.

**Una línea móvil con firma fuera de los agentes y la tienda como puerta.**

### Pruébate

- **¿Por qué el agente nunca ve los certificados y llaves de firma?**
  Respuesta: Porque quien las tenga puede publicar actualizaciones «oficiales» de la app. Las guarda el almacén de secretos y las usa solo el worker de compilación, con un token de corta duración, y cada firma queda en la auditoría.
- **¿Qué tres números de versión llevan las tiendas y por qué importa el de compilación?**
  Respuesta: La versión visible (`1.0.0`), el `buildNumber` de iOS y el `versionCode` de Android. Las tiendas no aceptan dos paquetes con el mismo número de compilación, así que un rechazo del paquete exige una compilación nueva (uno de metadatos, no: se corrige en la consola de la tienda).
- **¿Qué se puede publicar por el aire y qué no?**
  Respuesta: El JavaScript y las imágenes, sin pasar por la tienda. No una biblioteca nativa, un permiso nuevo ni un cambio de la versión del marco: esos exigen compilación nueva y revisión.
- **¿Por qué un cambio de API que pasa todas las pruebas puede ser un problema en una línea móvil?**
  Respuesta: Porque las pruebas solo conocen la versión actual, y siguen instaladas versiones viejas que hacen otras peticiones. La fábrica corre el contrato de cada versión vigente.
- **¿Por qué la revisión de la tienda cuenta como puerta de calidad externa?**
  Respuesta: Porque decide un tercero, no se puede repetir al instante y sus criterios no son del todo públicos. La fábrica la modela con estados propios y la prepara con una lista de verificación.
- **¿Cómo se evita que mil usuarios con el mismo cierre abran mil misiones?**
  Respuesta: Con la deduplicación de la puerta de eventos: la clave combina la versión y la causa, así que todos son un solo evento y una sola misión.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funciona exactamente el *code signing* de una app: qué se firma, con qué algoritmo y qué verifica el teléfono al instalar?
   Pista: busca «iOS code signing explained» y «Android APK signature scheme v3».
2. ¿Cómo se calcula la versión de runtime con las políticas de `runtimeVersion` de Expo (como `appVersion` o `fingerprint`) y cuándo conviene cada una?
   Pista: busca «Expo runtimeVersion policy».
3. ¿Qué diferencia hay entre un emulador y un simulador, y por qué iOS solo tiene simulador?
4. ¿Qué es el *Play Integrity API* y qué problema resuelve en una app que habla con un servidor?
5. ¿Qué requisitos de prueba cerrada impone Google Play a ciertas cuentas de desarrollador antes de publicar en producción?
   Pista: busca «Google Play closed testing requirements new personal accounts».

### Para saber más

- [Documentación de Expo](https://docs.expo.dev/) · documentación, en inglés
- [EAS Build: qué es y cómo funciona](https://docs.expo.dev/build/introduction/) · documentación, en inglés
- [EAS Update: actualizaciones por el aire](https://docs.expo.dev/eas-update/introduction/) · documentación, en inglés
- [Maestro: pruebas de interfaz móvil](https://docs.maestro.dev/) · documentación, en inglés
- [App Review Guidelines de Apple](https://developer.apple.com/app-store/review/guidelines/) · guía oficial, en inglés
- [Manifiesto de una aplicación web (MDN)](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Manifest) · referencia, en inglés
