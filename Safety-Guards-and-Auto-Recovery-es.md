🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt)

# Protecciones de seguridad y recuperación automática

🧰 **Exclusivo del Toolkit.** Esto se ejecuta en segundo plano, vigila tanto el **estado** del robot como sus
**códigos de error y de aviso**, e interviene automáticamente: pausa el corte cuando las condiciones
empeoran, y borra fallos y reanuda cuando son las falsas alarmas de siempre.

Configúralo todo en **[Ajustes](Settings-Tab-es)**. Cada opción tiene una ayuda **?** al pasar el ratón que la explica
en lenguaje sencillo, y cada parte se puede activar o desactivar por separado.

> ### ⚠️ Lee esto antes de fiarte de nada de ello
> - **Solo funciona mientras el Toolkit está en marcha.** Por eso importa el servicio en segundo plano
>   siempre activo. Toolkit apagado = sin protecciones.
> - **No sustituye a la supervisión.** Nada de esto hace que sea seguro dejar el robot
>   cerca de personas, mascotas o manos. Consulta **[Seguridad y descargo de responsabilidad](Safety-and-Disclaimer-es)**.
> - **El propio firmware del robot sigue teniendo la última palabra.** Se negará a moverse mientras persista un
>   peligro real —como estar levantado o inclinado—, pida lo que pida el Toolkit. Y eso
>   es exactamente como debe ser.

---

## Cada sistema de seguridad tiene su propio interruptor

*(v1.55)* Hay tres sistemas independientes, y apagar uno nunca desactiva otro:

| Sistema | Dónde | Qué hace |
|---|---|---|
| **Pausa automática de seguridad** | Ajustes → Avisos y errores | Detiene el cortacésped cuando aparece un fallo o resistencia mientras aún se mueve |
| **Borrar fallos y reanudar automáticamente** | Ajustes → Avisos y errores | Borra el error, espera, reanuda, confirma, hasta **Intentos** veces |
| **Protección de precisión RTK** y **protección de enlace RTK** | Pestaña Mapa | Pausan cuando el fix o el enlace de radio se degrada, reanudan cuando se recupera |

Un ajuste que necesita otro interruptor aparece **en gris hasta que ese interruptor está activado, en la misma pantalla**, y el Toolkit se niega a activarlo si no. Antes de la v1.55, el interruptor principal de Avisos y errores desactivaba en silencio todos los demás cuando estaba apagado.

## Cada fallo se reinicia salvo que lo excluyas

*(v1.55)* En **Ajustes → Avisos y errores**, un interruptor (**Borrar fallos y reanudar automáticamente**), un número de **Intentos** (de 1 a 100 – no existe «para siempre») y una **Espera antes de reiniciar** cubren todos los fallos. La lista de fallos muestra **todos los códigos que el cortacésped puede comunicar**, agrupados por la parte de la máquina de la que proceden – **Cuchilla y corte, Tracción y ruedas, Atasco / patinaje / obstáculos, Base / carga / batería, Navegación y ruta, RTK y posicionamiento, Sensores y cámara, Interno, Otros** – y cada uno se reinicia salvo que lo desactives ahí. Una fila puede tener su propio número de intentos en lugar del global, así que un golpe de parachoques puede reintentar una docena de veces mientras una cámara muerta tiene uno.

**Un fallo que está DESACTIVADO no se ignora.** El robot sigue deteniéndose, tú sigues recibiendo el aviso, y
sigue quedando en el Registro de eventos. El Toolkit simplemente no lo reinicia por ti, que es exactamente como se
comporta el robot sin el Toolkit instalado.

### Activados por defecto

*(v1.55)* **Todo**, salvo una parada que no comunica ningún código de fallo («Detenido, sin código de fallo» bajo Interno), que empieza excluida porque no hay nada que consultar. Si habías configurado fallos individuales antes de la v1.55, tus números de intentos se conservaron como sustituciones por fila.

### Fallos que siempre requieren tu intervención

**Levantado, elevación bloqueada, pendiente insegura, inclinación excesiva, fuera de límites y dos avisos de seguridad de cuchillas.** Mientras uno de estos esté activo el Toolkit no envía **nada en absoluto** al cortacésped – no borra el error, no lo reinicia y ni siquiera lo pausa. El firmware se detuvo por una razón, y un cortacésped levantado que se reinicia son cuchillas girando donde hay manos. Están listados bajo **Crítico para la seguridad**, bloqueados, para que veas exactamente qué fallos son tuyos.

### Cómo funciona un reinicio

El Toolkit **borra el error**, espera tu cuenta atrás de **Espera antes de reiniciar**, envía **Reanudar**, y
repite hasta el número propio de ese fallo antes de rendirse y avisarte. Los avisos nombran el fallo real,
p. ej. *«Señal de cámara perdida (#32)»*.

Un reinicio no puede hacer desaparecer un fallo real. Si la causa sigue ahí, el robot simplemente se detiene de nuevo,
y para eso está el contador de reintentos.

**La reanudación se confirma, no se da por hecha** (v1.45.0). Enviar la orden y notificar el éxito no es
lo mismo que el robot moviéndose: antes de la v1.45.0 el Toolkit hacía lo primero, y tras un
plato de corte subido solo uno de cada cuatro robots volvía a ponerse en marcha de verdad. Ahora vigila el
propio estado del robot y **sigue reenviando hasta que el robot está trabajando de verdad**, y luego registra el
resultado en el registro de eventos: **`resume_confirmed`** con el número de intentos que costó, o
**`resume_not_confirmed`** con el estado en el que el robot está atascado. Si tu robot no se reinicia,
esa segunda entrada es lo que hay que buscar, y conviene incluirla si lo informas.

### Qué cambió de sitio en la v1.46

Estos tenían sus propias casillas y ahora son el ajuste en la fila de su propio fallo. Tus elecciones existentes
se conservaron.

| Antes | Ahora |
|---|---|
| Incluir los avisos de cuchillas en la supervisión | Las filas W#11 / W#12 / W#13 / W#32 bajo **Cuchillas y corte** |
| Borrado automático del atasco del parachoques (E44) + Intentos máximos de borrado de E44 | La fila **Parachoques bloqueado (#44)** bajo Obstáculos y parachoques |
| Intentos máximos de reinicio (un único tope para todo) | El número propio de cada fallo |
| Con batería baja (#31), volver a la estación | La fila **Batería baja (#31)** — vuelve a cargar, así que no tiene contador de reintentos |

**Motor sobrecalentado (#2)** y **Sobretemperatura en cuchillas (W#11)** se reintentaban como cualquier otro antes
de la v1.46 y ahora esperan a que intervengas salvo que los actives.

### Recuperación de fallos de RTK

*(v1.55)* Los propios **errores** de RTK y posicionamiento del firmware son filas bajo **RTK y posicionamiento** en la lista de fallos, reiniciados salvo exclusión como todo lo demás. Lo especial de ellos no cambia: un mal fix es una condición, no un evento, así que el Toolkit espera a que el fix vuelva y **se mantenga** antes de cada intento, y un intento retenido no cuesta nada. Es algo distinto de las protecciones de precisión y enlace de abajo – esas vigilan la calidad medida y pausan hasta que **se recupera**, sin contar nada.

## 🛟 Subir el plato para desatascarse

Un robot empantanado en hierba densa suele notificar un **atasco de cuchillas**; uno encallado en el terreno
notifica **atascado** o un **deslizamiento de rueda**. En ambos casos, subir el plato de corte suele bastar
para dejar que salga conduciendo.

Con esto activado, la recuperación pasa a ser: **borrar el error → subir el plato a su posición más alta → reanudar**.
Luego vuelve a tu altura normal una vez que el robot lleva cortando **de forma limpia** el tiempo que
fijes; cualquier fallo nuevo reinicia ese reloj, así que el plato nunca se baja de nuevo justo sobre la zona
que lo atascó.

| Ajuste | |
|---|---|
| **Subir el plato para desatascarse** | Activado/desactivado — **desactivado por defecto**, ya que cambia la altura de corte de tu césped |
| **Intentos de subir el plato** | 1–5, por defecto **2** |
| **Volver a la altura normal tras** | Segundos de corte limpio, por defecto **90** |

- Se usa **solo** para fallos de atasco / atascado / deslizamiento. Un fallo de parachoques, batería, GPS o cámara nunca sube el
  plato: un plato más alto no arregla ninguno de esos.
- **Con tope a propósito.** Una vez agotados tus intentos, el Toolkit se detiene, deja el robot en pausa y
  te avisa. Una cuchilla genuinamente bloqueada, o un robot realmente atascado incluso a la altura máxima, no
  debe reintentarse eternamente.
- La altura **siempre se restablece**, incluso si el corte termina, cancelas o el Toolkit se reinicia
  a mitad del rescate. Nunca se deja subido.
- Cada subida y vuelta queda en el **Registro de eventos** con las alturas y el número de intento.

## Resistencia de las cuchillas: atasco, atascado, sobrecorriente, sobretemperatura

Detecta una cuchilla que se esfuerza o se ha parado **incluso cuando el robot sigue notificando que está «Cortando»**.
Pausa el robot y se recupera con los mismos ajustes de arriba.

Este es el que salva a un motor de cuchillas de achicharrarse en hierba mojada y espesa.

## Atasco del parachoques (error 44 / «E44»)

La **falsa alarma** más común en estas máquinas. Cuando está activado, el Toolkit **lo borra y
reanuda**, reintentando cada pocos segundos; tú fijas cuántos intentos, o ilimitados.

Desde la v1.45.0 espera primero la **Espera antes de reiniciar (segundos)**, como cualquier otro fallo. Antes
se borraba al instante, pusieras lo que pusieras ahí, lo que hacía que el ajuste pareciera estropeado.

## Atascado / resistencia («Liberándose»)

Pausa el robot cuando está luchando por liberarse, en lugar de dejarlo forcejear sin parar.

*(v1.56.4)* **«Escaping» es la maniobra propia del robot**, así que el Toolkit ya no lo pausa en el instante en que empieza. Cuando el robot choca con algo y retrocede para liberarse, dispone de **30 segundos** para salir por su cuenta antes de que la regla de resistencia lo pause, igual que hace la aplicación oficial. Un robot que sigue atascado después de eso, o que informa de un código real de atasco o bloqueo, se pausa de inmediato como antes. Esto es lo que había detrás de «pausas aleatorias que no sé explicar», sobre todo donde la señal RTK es débil y el robot se desvía y patina más: interrumpir esa maniobra en cuanto empieza podía dejar el robot parado sin ningún error a la vista y sin notificación de la aplicación Lymow. El registro de eventos anota cada maniobra —«liberándose» y luego el robot soltándose o la pausa— y nombra, en cada pausa que envía el Toolkit, qué pausó el robot (una pausa sin motivo del Toolkit se nombra como la aplicación oficial, Home Assistant o un segundo Toolkit en la misma cuenta). Salir del control remoto ya no pausa un corte que nunca estuvo bajo control remoto.

## 🛰 Protección de precisión RTK

Pausa el corte cuando la **calidad de la posición se degrada** —mala visión del cielo, posición a la deriva— y reanuda
cuando se recupera, para que no esté cortando mientras no está seguro de dónde está.

Tú eliges los disparadores:

- un deslizador de **precisión «peor que»**
- **pausar con posición Flotante**
- **pausa por Sin posición** (ninguna posición por satélite, o Punto simple simple con precisión de metros). Se juzga con dos lecturas: el indicador de posicionamiento del cortacésped y el estado del propio receptor RTK, que la protección consulta cada pocos segundos; una lectura reciente Fijo o Flotante del receptor cuenta como posición, porque el indicador solo muestra Punto simple durante 5 a 30 segundos tras cada salida de la base mientras el receptor sigue en Fijo con precisión centimétrica (v1.56.3)

*(v1.55)* **Pausar en Float funciona con los números reales de calidad de fix del cortacésped.** Las versiones anteriores leían un fix Float como «RTK fixed» (el cortacésped comunica 0 = sin señal, 1 = punto simple, 2 = RTK Float, 3 = RTK Fixed), así que la regla Float nunca podía dispararse y cada pantalla mostraba un fix Float en verde. Un fix Float ahora se muestra como Float, en naranja, en todas partes. La protección también informa de lo que hizo: una pausa que el cortacésped ignora se registra como `rtk_pause_unconfirmed`, y un Float o Sin fix dentro del radio de tolerancia de la base como `rtk_guard_blocked` con el motivo. Mientras una protección esté armada, el cortacésped se vigila cada 5 segundos.

Los umbrales se pueden fijar **por zona o pasillo** —estricto junto a una carretera, laxo en campo abierto—
con un **radio de gracia alrededor de la estación** donde se omite la comprobación (la posición suele ser mala
justo en la estación, y sin la gracia el robot nunca podría salir). Consulta
**[Mapas de calor de RTK y del enlace](RTK-and-Link-Heat-Maps-es)**.

Cada pausa y reanudación se **registra con la ubicación y la precisión** del momento.

## 📡 Protección del enlace RTK

Una protección **aparte e independiente** que pausa el corte en cuanto se cae el **enlace de radio entre la
base RTK y el robot**.

Este es el modo de fallo en el que un robot deja de recibir correcciones y **se sale de los límites**,
y es un problema distinto de una mala posición por satélite, y por eso es una protección distinta.

- **Pausa en el sitio**, espera y **reanuda automáticamente** en cuanto el enlace vuelve de forma estable.
- Deliberadamente **no se acopla automáticamente**, porque acoplarse también necesita el enlace.
- Opcional: *pausar también cuando el enlace solo está débil*, no solo cuando se cae del todo.
- **Por zona y por pasillo:** los puntos muertos de LoRa siguen el terreno, y en muchos de ellos el robot
  sigue su trayectoria bien con su cámara, así que cada zona o pasillo puede ajustarse a **pausar con normalidad**, **solo con
  caída total** (ignorar un enlace débil ahí) o **nunca pausar aquí**. Gana el más estricto donde se
  solapan, y un ajuste por zona solo puede ser más laxo que el global.
- **Omitir cerca de la estación:** una estación en un garaje o cobertizo es un punto muerto permanente; puedes decirle a la
  protección que deje en paz al robot dentro de una distancia fijada de ella, para que no se quede varado en el
  único sitio del que tiene que poder salir conduciendo.

Ambas se configuran en el **⚙️ del 📡 Mapa de calor del enlace** del mapa; consulta
**[Mapas de calor de RTK y del enlace](RTK-and-Link-Heat-Maps-es)**.

Ejecútala junto a la protección de precisión, sola o ninguna: cooperan, así que nunca
se pelean entre sí sobre cuándo reanudar. Cada pausa y reanudación se registra con la ubicación y
los valores del enlace.

## Batería baja (#31) → volver a la estación

Un error de batería baja envía el robot a **cargar y luego reanudar automáticamente**, en lugar de dejarlo tirado
en algún punto del jardín.

---

## 🏠 El «volver a la estación en caso de error» del propio robot

Tu robot tiene su **propio** ajuste que lo envía a casa en cuanto sufre cualquier error. Es el mismo
ajuste que en la aplicación oficial de Lymow, y el Toolkit ahora lo muestra y lo configura (**Ajustes → Seguridad**)
para que los dos nunca puedan discrepar.

**Prevalece sobre la reanudación automática, y siempre gana.** El robot actúa a los pocos segundos de un error, mientras que
la reanudación automática espera a propósito (15 segundos por defecto) antes de borrar y reanudar. Así que, con esto
activado, el resultado habitual es un robot que encuentras **cargando en la estación con un corte sin terminar** en lugar de
uno que se puso de nuevo en marcha por su cuenta.

- Déjalo **activado** si prefieres que un robot en apuros se estacione a salvo en casa.
- Desactívalo si quieres que la reanudación automática lo ponga de nuevo en marcha donde se detuvo.

Como las dos cosas no pueden funcionar a la vez, **activar «Activar la pausa automática de seguridad» desactiva esto en el
robot** —lo envía de verdad— y muestra el interruptor bloqueado en desactivado con el motivo. Antes de la v1.45.0 el
Toolkit decía haberlo hecho pero nunca enviaba nada, así que el robot seguía yéndose solo a casa mientras
la pantalla decía lo contrario.

En cualquier caso, el Toolkit registra el traspaso en el registro de eventos.

**Si luego vuelve a sacar al robot es decisión tuya, no del Toolkit.** Desde la v1.46.2, un
corte sin terminar solo se reanuda tras cargar cuando **Activar recarga automática y reanudación** está activado
(**Ajustes → Recarga automática**, guardado en el robot), y sale al nivel de **«Reanudar tras cargar hasta»**
que **tú** fijes. Con ese ajuste desactivado, el corte se queda aparcado hasta que lo reanudes tú mismo.

**Acoplarse es una instrucción.** Si envías el robot a casa con el botón Estación, se queda en casa incluso
con la recarga automática y reanudación activadas. Solo **Reanudar**, o iniciar un corte nuevo, lo vuelve a sacar.
Antes de la v1.46.2, el Toolkit podía volver a sacarlo por su cuenta una vez cargado, incluso
cuando lo habías acoplado a propósito para sacarlo de la lluvia.

## 📡 Señal RTK débil (#15)

La señal RTK débil es una **condición, no un evento puntual**. Borrar el fallo mientras la señal sigue
débil simplemente lo vuelve a levantar, así que desde la v1.46.2 la recuperación **espera a que la posición vuelva y se
mantenga** antes de borrar. Los intentos retenidos durante la espera **no cuentan para tu límite de reintentos**, así que un
robot que pierde su posición bajo un árbol unos minutos no se descarta tras tres intentos.

Su interruptor y su contador de reintentos están con los demás controles de RTK, en **Mapa de calor de precisión** en el Mapa, no
en la lista de Avisos y errores.

## Qué se registra

Cada pausa de seguridad, reanudación automática y reintento va al **Registro de eventos** en
**[Datos avanzados](Advanced-Data-Tab-es)**, con una marca de tiempo, la ubicación y las lecturas que
lo dispararon. Las acciones de seguridad se registran **siempre**, aunque hayas desactivado el flujo general
de errores/avisos.

**El registro se guarda en disco.** Sobrevive a reinicios, actualizaciones y al cierre del navegador, así que «¿qué
hizo el Toolkit a las 3 de la madrugada?» es una pregunta que de verdad puedes responder a la mañana siguiente.

**📋 Copiar** en ese registro es lo que hay que adjuntar a un informe de error.

## Configuración inicial sugerida

| Protección | Sugerido |
|---|---|
| Borrar fallos y reanudar automáticamente | **Activado**, **Intentos** en torno a 5; excluye cualquier fallo que prefieras revisar tú primero |
| Resistencia de las cuchillas | **Activado** |
| Protección de precisión RTK | **Activada**, laxa de forma global, estricta en zonas cerca de carreteras o desniveles |
| Protección del enlace RTK | **Activada** si alguna vez has tenido que el robot se desconecte a mitad del corte; luego exime los puntos muertos concretos que has confirmado en el Mapa de calor del enlace |
| Batería baja → estación | **Activado** |
| Subir el plato para desatascarse | **Activado** si cortas hierba alta o terreno irregular — 2 intentos, vuelta a los 90 s |

Empieza conservador y luego mira el **Registro de eventos** al cabo de una semana. Si una protección pausa
constantemente, la protección no es el problema: te está diciendo algo real sobre ese punto.

---

## ⚠️ Ayuda a mejorar esto

La recuperación de fallos necesita **comentarios del mundo real**: hay más códigos de error ahí fuera de los que
un solo césped producirá jamás. Si tu robot lanza un código y el Toolkit lo maneja bien, o
lo maneja mal, dilo por favor:

- **Qué código** era (el Registro de eventos lo nombra)
- **Qué pasó** — ¿se recuperó, entró en bucle o se rindió?
- **Qué esperabas**

Publícalo en el [grupo de Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/) o abre una
[incidencia](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). Así es como
realmente mejora la lógica de recuperación.
