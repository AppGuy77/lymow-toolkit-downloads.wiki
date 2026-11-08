🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Notificaciones push 🔔

Notificaciones en la pantalla de bloqueo de tu móvil — **Corte iniciado**, **Zona completada: Jardín delantero**, **Volviendo a la estación a cargar — trabajo pendiente**,
**Error: …** — **sin app que instalar y sin Home Assistant**. Pasan por el propio navegador de tu
móvil, que es gratis. *(v2.7.0)*

El Toolkit envía cada mensaje al servicio push integrado en tu móvil (gestionado por Google en Android,
Apple en iPhone, Mozilla en Firefox), cifrado de forma que solo tu móvil puede leerlo. No hay ninguna
cuenta con nadie ni ningún servicio de terceros nuestro en medio.

## Activarlas — desde el móvil

Abre **Ajustes → Acceso desde el móvil y notificaciones** *en el móvil* y baja hasta **Notificaciones push**. La página comprueba cuatro cosas y muestra un ✅ o
un ❌ con qué hacer en cada caso:

1. **Dirección segura (https).** Los navegadores solo permiten push en una página https, así que abre el Toolkit desde
   su **enlace remoto** (la dirección `mower-xxxx.lymowtk.cc` — consulta **[Acceso remoto y tu móvil](Remote-Access-and-Phone-es)**),
   no desde la dirección de casa `http://192.168…`. Una VPN no cambia esto: te sigue dejando en http.
2. **Abierto desde el icono de la pantalla de inicio.** Los móviles tienen que ejecutar el Toolkit desde su icono.
   - **Android:** toca **Instalar en este móvil** — un toque, y el móvil pide instalarlo.
   - **iPhone:** Apple no tiene botón de instalar. Toca **Muéstrame cómo añadir el icono** para ver los dos toques
     (Compartir ⬆️ → **Añadir a pantalla de inicio**) y luego abre el Toolkit desde el icono nuevo. El interruptor
     se desbloquea por sí solo.
3. **Este navegador admite push.** El iPhone necesita iOS 16.4 o más reciente.
4. **No dentro de Home Assistant.** Desde el complemento, abre en su lugar el enlace remoto.

La página muestra solo lo que encaja con el dispositivo en el que estás: un móvil ve su propia tarjeta de activación y la
lista de móviles; un ordenador ve el **QR para configurar un móvil**, la dirección y su propia tarjeta
**Este ordenador**.

Cuando las cuatro están en ✅, toca **Activar para este móvil**. El móvil pregunta una vez si el Toolkit puede
mostrar notificaciones; responde Permitir. Ese móvil aparece ahora bajo **Móviles que reciben notificaciones**, y
el canal se activa.

## Qué recibes, y dónde elegirlo

Los **mismos mensajes cortos** que el canal de Home Assistant, de la misma lista: **Qué
notificaciones → Elegir…** abre cada mensaje con su propio interruptor y un botón **Probar**. **Enviar
prueba** en la página envía una prueba a cada móvil de la lista e informa de lo que respondió cada uno.

**La lista** *(v2.8.5)*: **Corte iniciado** (con las zonas que está cortando), **Zona completada** (con el nombre de la zona),
**un solo mensaje por cada viaje a la estación** cuando se conoce su resultado — *Volviendo a la estación a cargar — trabajo pendiente* (una
pausa para recargar; «no se reanudará solo» cuando no vaya a volver a salir por sí mismo), *— trabajo completado*, *— trabajo cancelado* o
*— trabajo finalizado al N %* —, **Reanudando el trabajo**, errores y avisos, acción manual necesaria y **Carga completa**.
**Trabajo completado** solo cuando el trabajo está realmente completo (el propio progreso del robot llegó al final); si no, **Trabajo
finalizado al N % — sin terminar**. Los mensajes propios de Lymow sobre los mismos eventos no se repiten. **En pausa**, **Parado en el
jardín**, **Error borrado**, **Toolkit actualizado** y **Multipasada** (cada pasada) se desactivaron una sola vez con la v2.8.5 — puedes volver a
activar cualquiera de ellos en **Qué notificaciones**.

## Mensajes propios de Lymow *(v2.8.1)*

Los mensajes que recibe la aplicación oficial de Lymow — **corte iniciado**, **lluvia**, **fallos de carga** y demás — también
llegan aquí, por el canal que esté activado, con el nombre del robot como título y con las propias palabras de Lymow. Cada evento es
**una sola** notificación: cuando Lymow envía un mensaje sobre algo, el mensaje propio del Toolkit sobre ese mismo evento ya no
se envía. No hay un interruptor aparte: las notificaciones están activadas o desactivadas.

Para ello, el Toolkit mantiene el **Nivel de notificaciones** de tu robot en **Todo** (Ajustes → Acceso desde el móvil y
notificaciones → **Notificaciones propias de Lymow**). Es el mismo ajuste que en la aplicación oficial, así que ambas muestran siempre
el mismo valor, y está bloqueado ahí porque el Toolkit también usa estos mensajes para despertarse y actuar (consulta
**[Datos avanzados](Advanced-Data-Tab-es)** → Tráfico con la nube). Lo que llega a tu móvil se sigue eligiendo en **Qué
notificaciones**.

## Las reglas

- **Un solo canal a la vez.** Activar esto desactiva las **notificaciones al móvil de Home Assistant**,
  y activar aquellas desactiva esto. La página dice cuál está activo.
- **Cada móvil de la lista recibe todos los mensajes** hasta que pulses **Eliminar** en él. La idea son dos o tres
  móviles por casa.
- **Un móvil que borra los datos de su navegador o elimina el icono** sale de la lista por sí solo la
  primera vez que un mensaje no puede llegarle, y la lista dice por qué. Vuelve a activarlo desde ese móvil.
- **También los ordenadores.** El Chrome, Edge o Firefox de un PC puede recibirlas sin paso de instalación: pulsa
  **Activar para este ordenador** en ese ordenador. Desde la **v2.8.1** no hay un interruptor aparte para los
  navegadores de ordenador. Un navegador que bloquea el push (Brave, por ejemplo) lo dice e indica qué cambiar, en lugar de
  fallar en silencio.
- **Dirección para los móviles.** El enlace remoto, o **Mi propia dirección https** si tienes tu propio https
  delante del Toolkit (un proxy inverso con un certificado real). Una dirección http normal se rechaza —
  el móvil también la rechazaría.

## Solución de problemas

- **El botón sigue en gris.** Lee la línea ❌ que hay encima: nombra la única cosa que hay que arreglar.
- **«Las notificaciones están bloqueadas para este sitio en los ajustes del navegador: permítelas y vuelve a intentarlo».** Respondiste No permitir una vez. Permítelas en los
  ajustes del navegador del móvil para la dirección del Toolkit y vuelve.
- **Un móvil ha dejado de recibir mensajes.** Mira su fila: un mensaje que no se pudo entregar muestra
  ahí el motivo. Si el servicio push rechazó la suscripción del móvil (Apple dice
  *VapidPkHashMismatch*), el móvil la renueva por sí solo la próxima vez que abras el Toolkit desde su
  icono *(v2.8.1)*. Si la fila ha desaparecido, el móvil perdió su suscripción — vuelve a activarlo desde
  ese móvil.
- **El iPhone no muestra nada.** Asegúrate de haber abierto el Toolkit desde el icono de la pantalla de inicio, y de que el
  icono se añadió desde el enlace remoto https (un icono añadido desde la dirección http de casa no puede recibir
  push).
