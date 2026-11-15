🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt) · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · [🇵🇱 Polski](Safety-Guards-and-Auto-Recovery-pl) · [🇭🇷 Hrvatski](Safety-Guards-and-Auto-Recovery-hr) · [🇸🇮 Slovenščina](Safety-Guards-and-Auto-Recovery-sl) · [🇳🇴 Norsk bokmål](Safety-Guards-and-Auto-Recovery-nb) · [🇲🇾 Bahasa Melayu](Safety-Guards-and-Auto-Recovery-ms) · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Protecciones de seguridad y recuperación automática

🧰 **Exclusivo del Toolkit.** Esto se ejecuta en segundo plano, vigila tanto el **estado** del robot como sus
**códigos de error y de aviso**, e interviene automáticamente: pausa el corte cuando las condiciones
empeoran, y borra fallos y reanuda cuando son las falsas alarmas de siempre.

Configúralo todo en **[Ajustes](Settings-Tab-es)**. Cada opción tiene una ayuda **?** al pasar el ratón que la explica
en lenguaje sencillo, y cada parte se puede activar o desactivar por separado. Con más de un robot,
**Mismos ajustes para todos los robots**, en la parte superior de Avisos y errores *(v2.8.1)*, da a todos los robots un único juego
de estos ajustes; si lo desactivas, eliges de una lista los robots que vas a cambiar, y cada guardado los nombra.

> ### ⚠️ Lee esto antes de fiarte de nada de ello
> - **Solo funciona mientras el Toolkit está en marcha.** Por eso importa el servicio en segundo plano
>   siempre activo. Toolkit apagado = sin protecciones.
> - **No sustituye a la supervisión.** Nada de esto hace que sea seguro dejar el robot
>   cerca de personas, mascotas o manos. Consulta **[Seguridad y descargo de responsabilidad](Safety-and-Disclaimer-es)**.
> - **El propio firmware del robot sigue teniendo la última palabra.** Se negará a moverse mientras persista un
>   peligro real —como estar levantado o inclinado—, pida lo que pida el Toolkit. Y eso
>   es exactamente como debe ser.

---

## Cada fallo tiene su propio ajuste de reinicio

*(v1.46)* En **Ajustes → Avisos y errores**, los errores y avisos que el robot puede notificar se
agrupan por la parte de la máquina de la que proceden: **Cuchillas y corte, Tracción y ruedas, Atascos, deslizamientos y
obstáculos, Acoplamiento, carga y batería, Navegación y ruta, RTK y posicionamiento, Sensores y cámara, Paradas internas y
desconocidas**, **Otros errores** (todos los demás códigos que el robot puede notificar) y un grupo bloqueado **Crítico para la seguridad
(nunca se reinicia)**.
Abre una categoría para ver qué significa cada fallo y elegir dos cosas: si el Toolkit reinicia el
corte por él, y **cuántas veces**.

Eso significa que un golpe de parachoques puede reintentarse una docena de veces mientras que una cámara muerta no reintenta en absoluto. Antes de
la v1.46, un único interruptor y una única casilla de «intentos máximos de reinicio» abarcaban todos los fallos a la vez.

**Un fallo que está DESACTIVADO no se ignora.** El robot sigue deteniéndose, tú sigues recibiendo el aviso, y
sigue quedando en el Registro de eventos. El Toolkit simplemente no lo reinicia por ti, que es exactamente como se
comporta el robot sin el Toolkit instalado.

### Activados por defecto

La mayoría de los errores se reinician por defecto — **desactiva** los que prefieras revisar tú mismo. Estos empiezan
**desactivados**: **Detenido, sin código de error notificado**, **Un código que el Toolkit no reconoce** *(v2.8.0)*, **Sobrecorriente en cuchillas
(E#78)**, **Fallo de inicialización repetido (E#85)**, **Cuchillas atascadas en hierba espesa (E#89)**,
**Sobretemperatura en cuchillas (E#90)**, y los códigos que el Toolkit nombró por primera vez en la v2.8.6 — errores de batería, actualización, WiFi,
Bluetooth, mapa, pasillo y sensores en **Otros errores** —, que siguen comportándose como un código no reconocido
(así que solo se reinician si habías activado **Un código que el Toolkit no reconoce**). Cada fila
muestra si está activada.

**Un código que el Toolkit no reconoce** abarca cualquier código de fallo para el que no tiene nombre. Nadie puede decir si
reiniciar con un código así es seguro — dos de ellos resultaron significar «fuera del mapa» y llevaron un robot contra la puerta de un
garaje una y otra vez — así que no se toca salvo que actives la fila.

### Fallos que siempre requieren tu intervención

**Levantado, elevación bloqueada, desnivel peligroso, inclinación excesiva, fuera de límites, fuera del mapa (#86, #87) y el
planificador de rutas que pierde la posición del robot (#88)** *(los tres últimos desde la v2.8.0)*. Mientras uno de estos está activo,
el Toolkit no envía **nada en absoluto** al robot: no borrará el error ni lo reiniciará.
El firmware se detuvo por un motivo, y que un robot levantado se reinicie significa cuchillas girando donde hay
manos. No aparecen en las categorías, porque no hay nada que configurar.

### Cómo funciona un reinicio

El Toolkit **borra el error**, espera tu cuenta atrás de **Espera antes de reiniciar**, envía **Reanudar**, y
repite hasta el número propio de ese fallo antes de rendirse y avisarte. Los avisos nombran el fallo real,
p. ej. *«Señal de cámara perdida (#32)»*.

Un reinicio no puede hacer desaparecer un fallo real. Si la causa sigue ahí, el robot simplemente se detiene de nuevo,
y para eso está el contador de reintentos.

**Un incidente, un recuento** *(v2.8.0)*. El mismo fallo que vuelve en los 10 minutos siguientes a su último reinicio
continúa el recuento de ese reinicio en lugar de empezar uno nuevo, y el recuento solo vuelve a empezar tras 30
segundos de corte real. Antes, cualquier reanudación que avanzara 3 segundos lo ponía a cero, así que un robot podía volver a ser enviado
contra el mismo obstáculo una y otra vez.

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
| Borrado automático del atasco del parachoques (E44) + Intentos máximos de borrado de E44 | La fila **Parachoques bloqueado (E#44)** bajo Obstáculos y parachoques |
| Intentos máximos de reinicio (un único tope para todo) | El número propio de cada fallo |
| Con batería baja (#31), volver a la estación | La fila **Batería baja (E#31)** — vuelve a cargar, así que no tiene contador de reintentos |

**Motor sobrecalentado (E#2)** y **Sobretemperatura en cuchillas (W#11)** esperaban a que intervinieras desde la v1.46; desde la v1.55.0
se reinician por defecto como los demás errores con nombre — desactiva sus filas si prefieres revisarlos tú mismo.

### Recuperación de fallos de RTK

Los **errores** de RTK y posicionamiento del propio firmware son ahora filas normales en la lista de errores, bajo **RTK y posicionamiento**, reiniciados salvo que los excluyas — ya no hay un interruptor separado en la pestaña Mapa *(v1.55.0)*. Lo que tienen de especial no cambia: un fix malo es una **condición, no un evento**, así que borrar uno mientras el fix sigue mal solo lo vuelve a generar. Por eso el Toolkit espera a que el fix vuelva y **se mantenga** antes de cada intento, y un intento retenido no cuesta nada. Es algo distinto de las protecciones de precisión y de enlace de abajo — esas vigilan la calidad medida y esperan a que se **recupere**, sin contar.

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

## Parachoques bloqueado (E#44)

La **falsa alarma** más común en estas máquinas. Su fila es **Parachoques bloqueado (E#44)** en **Atascos,
deslizamientos y obstáculos → Obstáculos y parachoques**, activada por defecto: el Toolkit **lo borra y reanuda**, hasta el
número de intentos de esa fila (1–100; en blanco usa el valor global de **Intentos**).

Desde la v1.45.0 espera primero la **Espera antes de reiniciar (segundos)**, como cualquier otro fallo. Antes
se borraba al instante, pusieras lo que pusieras ahí, lo que hacía que el ajuste pareciera estropeado.

## Atascado / resistencia («Liberándose»)

«Atascado: liberándose» es la **maniobra propia** del robot: ha chocado con algo, retrocede, gira y vuelve a intentarlo — normalmente libre en segundos. **Detener el robot cuando encuentre resistencia** le da primero **30 segundos** para liberarse por sí mismo, como hace la app oficial, y solo lo pausa si sigue atascado después. Todas las versiones anteriores a v2.2.3 lo pausaban en el instante en que aparecía ese estado. Un código de bloqueo de cuchilla (cuchilla atascada) se sigue tratando de inmediato. Si después se reinicia lo decide la fila «Robot atascado: intentando liberarse» en Atascos, deslizamientos y obstáculos.

El registro de eventos anota el momento en que empieza: **El robot encontró resistencia — se le deja liberarse**. Si lo ves varias veces al día en un mismo punto, ese punto tiene un obstáculo o un borde con el que el robot se engancha una y otra vez.

## 🛰 Protección de precisión RTK — Pausa al perder RTK

Pausa el corte cuando **se pierde el RTK** —sin posición, o solo GPS simple— y lo reanuda cuando se recupera, para que no esté cortando
mientras no está seguro de dónde está.

*(v2.14.9)* Su interruptor, **Pausa al perder RTK** (Mapa → Precisión RTK), es el **mismo interruptor que Pausa al perder RTK en la
aplicación oficial de Lymow**, guardado en el robot: actívalo o desactívalo en cualquiera de los dos y el otro lo muestra. Con él activado, el robot también
se detiene por sí mismo si el RTK sigue perdido (primero avanza con su cámara durante hasta 30 minutos), y el Toolkit pausa el corte
en cuanto se pierde el RTK y lo reanuda cuando el RTK vuelve a ser bueno. La línea bajo el interruptor dice lo que informa el robot.

La protección funciona por sí sola: no hace falta que nada esté activado en Ajustes. Puedes añadir disparadores *(v2.14.11)*:

- **Pausar también con precisión baja** — desactivado por defecto — con su límite **Pausar si la precisión es peor que**: pausa mientras
  el robot aún tiene RTK pero su estimación de precisión es peor que el límite (un robot con RTK fijo puede indicar
  ±0,40 m bajo los árboles). Se te quedó activado si habías cambiado el límite antes de la v2.14.11. Un límite guardado en una zona o
  pasillo se aplica allí en cualquier caso.
- **Pausar también con posición flotante** (la lectura Float del robot, unos 40 cm)
- **Pausar también sin posición** (ninguna posición por satélite, o solo GPS simple con precisión de metros). Se juzga con dos lecturas: el indicador de posicionamiento del robot y el estado del propio receptor RTK, que la protección consulta cada pocos segundos; una lectura reciente Fijo o Flotante del receptor cuenta como posición, porque el indicador solo muestra Solo GPS durante 5 a 30 segundos tras cada salida de la estación mientras el receptor sigue en Fijo con precisión centimétrica (v2.2.2)

Las dos reglas adicionales están en gris hasta que la propia protección esté activada — una opción nunca se puede
activar sin el interruptor que necesita, y un toque en una opción en gris nombra ese interruptor. La ventana muestra
en directo lo que la protección ve y haría, cada pausa se confirma con el estado En pausa del propio robot, y una pausa
que la protección retuvo (dentro del radio de exclusión de la estación, durante el acoplamiento) o no pudo confirmar se
escribe en el registro de eventos.

Los umbrales se pueden fijar **por zona o pasillo** —estricto junto a una carretera, laxo en campo abierto—. Consulta
**[Mapas de calor de RTK y del enlace](RTK-and-Link-Heat-Maps-es)**.

**Estaciones en un cobertizo o garaje** *(v2.14.11)*: la posición suele ser mala justo en la estación, así que la protección nunca pausa en
el **pasillo de acoplamiento** del mapa, ni en la salida de la estación hasta la primera buena posición del corte — sin necesidad de ningún
ajuste. **Omitir cerca de la estación** añade una distancia propia (hasta 15 m). Un límite que hayas guardado en el pasillo de acoplamiento
se sigue aplicando allí.

Cada pausa y reanudación se **registra con la ubicación y la precisión** del momento.

**Tú siempre tienes la última palabra** *(v2.8.1)*: si pulsas **Cancelar**, **Pausar** o **Estación** mientras la protección de RTK o de enlace
mantiene su propia pausa, la protección la suelta: no reanudará el robot más tarde cuando vuelva la señal. El
registro de eventos lo indica («Reanudación automática de la protección descartada»).

**Tu Reanudar también gana** *(v2.14.11)*: reanuda el robot — desde la app oficial, otro Toolkit o este — mientras
la protección de RTK o de enlace lo retiene o lo pausaría, y esa protección **queda en reposo** en lugar de volver a pausarlo. Vuelve a vigilar
en cuanto su señal lleva unos segundos siendo buena, o el robot vuelve a estar en su estación. El registro de eventos dice
«Protección en reposo» y «Protección vigilando de nuevo».

**Lo que ves en pantalla** *(v2.14.11)*: una pausa que envió la protección y que el robot aceptó nunca se muestra como
«No se pudo enviar un comando», aunque la nube tarde en confirmarla (por ejemplo, con la app oficial abierta en la misma cuenta)
— el propio estado En pausa del robot es la respuesta. Una alerta que se repite se muestra una sola vez, con un contador (×3). Cada cambio en los
ajustes de una protección queda en el registro de eventos con su valor anterior y el nuevo.

## 📡 Protección del enlace RTK

Una protección **aparte e independiente** que pausa el corte en cuanto se cae el **enlace de radio entre la
base RTK y el robot**.

Este es el modo de fallo en el que un robot deja de recibir correcciones y **se sale de los límites**,
y es un problema distinto de una mala posición por satélite, y por eso es una protección distinta.

- **Pausa en el sitio**, espera y **reanuda automáticamente** en cuanto el enlace vuelve de forma estable.
- Deliberadamente **no se acopla automáticamente**, porque acoplarse también necesita el enlace.
- Opcional: *pausar también cuando el enlace solo está débil*, no solo cuando se cae del todo.
- **Por zona y por pasillo:** los puntos muertos de LoRa siguen el terreno, y en muchos de ellos el robot
  sigue su trayectoria bien con su cámara, así que cada zona o pasillo puede mantener tu ajuste global (sin sobrescritura, por defecto) o
  ajustarse a **Solo con caída total (ignorar débil)** o **Nunca pausar aquí**. Gana el más estricto donde se
  solapan, y un ajuste por zona solo puede ser más laxo que el global.
- **Omitir cerca de la estación:** una estación en un garaje o cobertizo es un punto muerto permanente; puedes decirle a la
  protección que deje en paz al robot dentro de una distancia fijada de ella (hasta 15 m), para que no se quede varado en el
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
ajuste que en la aplicación oficial de Lymow, y el Toolkit ahora lo muestra y lo configura (**Ajustes → Avisos y errores**)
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
corte sin terminar solo se reanuda tras cargar cuando **Recargar y reanudar** está activado
(**Ajustes → Recargar y reanudar**, guardado en el robot): sale al nivel de **«Reanudar tras cargar hasta»**
que **tú** fijes y, con **No molestar** activado, solo entre la Hora de inicio y la Hora de finalización del robot, igual que el propio robot.
Con ese ajuste desactivado, el corte se queda aparcado hasta que lo reanudes tú mismo.

**Acoplarse es una instrucción.** Si envías el robot a casa con el botón Estación, se queda en casa incluso
con Recargar y reanudar activado; desde la v2.7.4, también después de que el Toolkit se reinicie o se actualice, y un código
de fallo en la estación nunca se «borra y reanuda» para sacarlo de ella. Solo **Reanudar**, o iniciar un corte nuevo, lo vuelve a sacar.
Cuando otro Toolkit u otra aplicación sigue usando la misma cuenta de Lymow, el Toolkit no reinicia nada por su
cuenta hasta que eso termine (un banner lo indica). Antes de la v1.46.2, el Toolkit podía volver a sacarlo por su cuenta una vez cargado, incluso
cuando lo habías acoplado a propósito para sacarlo de la lluvia.

## 📡 Señal RTK débil (E#15)

La señal RTK débil es una **condición, no un evento puntual**. Borrar el fallo mientras la señal sigue
débil simplemente lo vuelve a levantar, así que desde la v1.46.2 la recuperación **espera a que la posición vuelva y se
mantenga** antes de borrar. Los intentos retenidos durante la espera **no cuentan para tu límite de reintentos**, así que un
robot que pierde su posición bajo un árbol unos minutos no se descarta tras tres intentos.

Desde la v1.55.0, su interruptor y su contador de reintentos son una fila normal, **Señal RTK débil (E#15)**, bajo **RTK y
posicionamiento** en **Ajustes → Avisos y errores**.

## 🚫 Cancelar cortes que no inició el Toolkit *(v2.8.1)*

Desactivado por defecto, en Avisos y errores. Cuando está activado, un corte **nuevo** iniciado a mano desde la aplicación oficial, con
el propio botón del robot o por otro Toolkit de la cuenta se termina en cuestión de segundos, y **Tras cancelar**
decide qué hace el robot: **Enviarlo a la estación** (el trabajo se abandona, así que Recargar y reanudar no puede volver a
sacarlo) o **Dejarlo donde se detuvo**. El Toolkit se entera del inicio por el propio mensaje «Corte iniciado» de Lymow,
incluso mientras está desconectado para ahorrar tráfico con la nube.

**Nunca** se cancela cuando:
- lo inició este Toolkit (botones, sus propias programaciones, Modo flota, multimapa, Home Assistant a través de este Toolkit);
- el robot continúa tras una carga (Recargar y reanudar) o después de una pausa;
- lo inició una **programación hecha en la aplicación oficial** — el Toolkit lee esas programaciones del robot y además
  está atento al mensaje «Corte programado iniciado» de Lymow, vuelve a leer la lista de programaciones antes de cancelar nada,
  y no cancela en absoluto si no puede leerla.

El registro de eventos indica lo que ha pasado («🚫 Corte cancelado — no lo inició el Toolkit», y después si el robot
lo confirmó), y la lista de notificaciones tiene su propia fila **Corte cancelado**. Déjalo desactivado si inicias cortes a mano
desde la aplicación oficial o compartes la cuenta con un segundo Toolkit o con el complemento de Home Assistant.

**La recuperación automática nunca vuelve a poner en marcha un robot que está en su estación** *(v2.8.1)*: un fallo que el robot
notifica estando en la estación queda en tus manos, incluso con la batería llena. *(v2.8.6)* **Carga no detectada (#51)** cuenta
como estar en la estación — el registro de eventos indica que revises los contactos de carga — y un fallo de camino a casa se
reanuda de camino a casa, nunca volviendo a salir a cortar; un fallo en mitad de un corte sigue reanudando el corte.

## Qué se registra

Cada pausa de seguridad, reanudación automática y reintento va al **Registro de eventos** en
**[Datos avanzados](Advanced-Data-Tab-es)**, con su fecha y hora, la ubicación y las lecturas que
lo dispararon — y cada inicio, pausa y reanudación indica quién lo causó. Desactivar **Registrar eventos** oculta solo los
códigos de error y aviso del robot; todo lo demás se registra **siempre**.

**El registro se guarda en disco.** Sobrevive a reinicios, actualizaciones y al cierre del navegador, así que «¿qué
hizo el Toolkit a las 3 de la madrugada?» es una pregunta que de verdad puedes responder a la mañana siguiente.

**⬇️ Descargar (.txt)** en ese registro es lo que hay que adjuntar a un informe de error.

## Configuración inicial sugerida

| Protección | Sugerido |
|---|---|
| Fila **Parachoques bloqueado (E#44)** | **Activado** (por defecto) — casi siempre es una falsa alarma |
| Reinicios de fallo | Ahora todo se reinicia por defecto — apaga los fallos que prefieras revisar tú mismo, y mantén los **Intentos** globales modestos (un puñado, no docenas) |
| Resistencia de las cuchillas (**Detener el robot cuando aparezca un error a mitad de corte** / **…cuando encuentre resistencia**) | **Activado** |
| Protección de precisión RTK | **Activada**, laxa de forma global, estricta en zonas cerca de carreteras o desniveles |
| Protección del enlace RTK | **Activada** si alguna vez has tenido que el robot se desconecte a mitad del corte; luego exime los puntos muertos concretos que has confirmado en el Mapa de calor del enlace |
| Fila **Batería baja (E#31)** — volver a la estación | **Activado** |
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
