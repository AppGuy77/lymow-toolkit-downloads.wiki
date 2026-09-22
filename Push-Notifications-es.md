🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt)

# Notificaciones push 🔔

Notificaciones en la pantalla de bloqueo de tu móvil — **Trabajo iniciado**, **Jardín delantero terminada**, **En la base, cargando**,
**Error: …** — **sin app que instalar y sin Home Assistant**. Pasan por el propio navegador de tu
móvil, que es gratis. *(v2.7.0)*

El Toolkit envía cada mensaje al servicio push integrado en tu móvil (gestionado por Google en Android,
Apple en iPhone, Mozilla en Firefox), cifrado de forma que solo tu móvil puede leerlo. No hay ninguna
cuenta con nadie ni ningún servicio de terceros nuestro en medio.

## Activarlas — desde el móvil

Abre **Ajustes → Acceso desde el móvil y notificaciones** *en el móvil* y baja hasta **Notificaciones push**. La página comprueba cuatro cosas y muestra un ✅ o
un ❌ con qué hacer en cada caso:

1. **Una dirección segura (https).** Los navegadores solo permiten push en una página https, así que abre el Toolkit desde
   su **enlace remoto** (la dirección `mower-xxxx.lymowtk.cc` — consulta **[Acceso remoto y tu móvil](Remote-Access-and-Phone-es)**),
   no desde la dirección de casa `http://192.168…`. Una VPN no cambia esto: te sigue dejando en http.
2. **Instalado en la pantalla de inicio.** Los móviles tienen que ejecutar el Toolkit desde su icono.
   - **Android:** toca **Instalar en este móvil** — un toque, y el móvil pide instalarlo.
   - **iPhone:** Apple no tiene botón de instalar. Toca **Muéstrame cómo añadir el icono** para ver los dos toques
     (Compartir ⬆️ → **Añadir a pantalla de inicio**) y luego abre el Toolkit desde el icono nuevo. El interruptor
     se desbloquea por sí solo.
3. **Un navegador compatible con push.** El iPhone necesita iOS 16.4 o más reciente.
4. **No dentro de Home Assistant.** Desde el complemento, abre en su lugar el enlace remoto.

La página muestra solo lo que encaja con el dispositivo en el que estás: un móvil ve su propia tarjeta de activación y la
lista de móviles; un ordenador ve el **QR para configurar un móvil**, la dirección, el interruptor de escritorio y —
solo mientras los navegadores de ordenador estén permitidos — su propia tarjeta **Este ordenador**.

Cuando las cuatro están en ✅, toca **Activar para este móvil**. El móvil pregunta una vez si el Toolkit puede
mostrar notificaciones; responde Permitir. Ese móvil aparece ahora bajo **Móviles que reciben notificaciones**, y
el canal se activa.

## Qué recibes, y dónde elegirlo

Los **mismos 31 mensajes cortos** que el canal de Home Assistant, de la misma lista: **Qué
notificaciones → Elegir…** abre cada mensaje con su propio interruptor y un botón **Probar**. **Enviar
prueba** en la página envía una prueba a cada móvil de la lista e informa de lo que respondió cada uno.

## Las reglas

- **Un solo canal a la vez.** Activar esto desactiva las **notificaciones al móvil de Home Assistant**,
  y activar aquellas desactiva esto. La página dice cuál está activo.
- **Cada móvil de la lista recibe todos los mensajes** hasta que pulses **Eliminar** en él. La idea son dos o tres
  móviles por casa.
- **Un móvil que borra los datos de su navegador o elimina el icono** sale de la lista por sí solo la
  primera vez que un mensaje no puede llegarle, y la lista dice por qué. Vuelve a activarlo desde ese móvil.
- **Permitir navegadores de ordenador** deja que el Chrome, Edge o Firefox de un PC las reciba también, sin paso de instalación. Desactivado por defecto; los PC que ya estén en la lista se saltan mientras está desactivado. Desde la **v2.7.1**, el interruptor surte efecto en cuanto lo activas — actívalo y luego pulsa **Activar para este ordenador** — y un navegador que bloquea el push (Brave, por ejemplo) lo dice e indica qué cambiar, en lugar de fallar en silencio.
- **Dirección para los móviles.** El enlace remoto, o **Mi propia dirección https** si tienes tu propio https
  delante del Toolkit (un proxy inverso con un certificado real). Una dirección http normal se rechaza —
  el móvil también la rechazaría.

## Solución de problemas

- **El botón sigue en gris.** Lee la línea ❌ que hay encima: nombra la única cosa que hay que arreglar.
- **«Las notificaciones están bloqueadas para este sitio».** Respondiste No permitir una vez. Permítelas en los
  ajustes del navegador del móvil para la dirección del Toolkit y vuelve.
- **Un móvil ha dejado de recibir mensajes.** Mira su fila: un mensaje que no se pudo entregar muestra
  ahí el motivo. Si la fila ha desaparecido, el móvil perdió su suscripción — vuelve a activarlo desde
  ese móvil.
- **El iPhone no muestra nada.** Asegúrate de haber abierto el Toolkit desde el icono de la pantalla de inicio, y de que el
  icono se añadió desde el enlace remoto https (un icono añadido desde la dirección http de casa no puede recibir
  push).
