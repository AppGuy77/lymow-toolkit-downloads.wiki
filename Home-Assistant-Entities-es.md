🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt) · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · [🇵🇱 Polski](Home-Assistant-Entities-pl) · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Tu robot en Home Assistant

Aquí hay dos cosas distintas que comparten el nombre «Home Assistant», y conviene saber cuál
quieres:

| | Qué es |
|---|---|
| **[La aplicación (complemento)](Install-Home-Assistant-es)** | Todo el panel del Toolkit, ejecutándose en tu máquina de Home Assistant. |
| **Esta página** | Publica tu robot **dentro** de Home Assistant como un dispositivo con entidades sobre las que puedes automatizar. |

Funcionan juntas, y puedes usar cualquiera de las dos por separado. Esta página trata de la segunda.

---

> **¿Sin Home Assistant?** Las mismas notificaciones llegan a tu móvil sin app y sin Home Assistant:
> **[Notificaciones push](Push-Notifications-es)**. Un solo canal a la vez — activar uno desactiva el otro.

## Qué obtienes

Un dispositivo con unas **70 entidades**: batería, estado y errores, posición RTK, precisión, satélites
y antigüedad de las correcciones, WiFi o 4G con intensidad de señal, altura de corte, velocidad de cuchillas y de desplazamiento, área,
tiempo y progreso de la sesión, totales acumulados, inventario de mapas, firmware y números de serie.

**RTK fix** es el veredicto del Toolkit, no el indicador en bruto: el indicador de posicionamiento del robot, elevado por la lectura reciente del propio receptor RTK cuando dice Fijo o Flotante, el mismo valor que juzga la protección de precisión (v2.2.2). El indicador en bruto sigue ahí como **Position quality**.

Las dos más útiles son **Zona actual** y **Pasillo actual**. El robot no informa de ninguna de las dos — el
Toolkit las deduce de su posición sobre tu mapa. Donde las zonas se solapan, Zona actual es la zona que se está cortando — la zona que el corte en curso seleccionó y aún no ha terminado — no cualquier polígono que casualmente contenga al robot. Que **En el pasillo de la estación** se active es un
disparador limpio para la puerta del garaje, mucho mejor que adivinarlo solo por el estado.

Activar **Permitir que Home Assistant controle el robot** añade la entidad del robot (iniciar, pausar, volver a la estación), Estación (conservar la tarea), Estación y cancelar tarea, Cancelar tarea, Borrar error, Autocomprobación y un interruptor de Luces, para que tus automatizaciones y los botones de las notificaciones puedan actuar sobre el robot. Al activarlo, te pregunta si el robot debe mantenerse conectado a la nube o solo responder a las órdenes *(v2.8.6)* — consulta **Mantenerse siempre conectado** en **[Ajustes](Settings-Tab-es)**. La conducción remota no es una entidad de Home Assistant: es la propia vista de control remoto del Toolkit en el panel. **El restablecimiento de fábrica nunca se expone.**

> Desde la v1.50.2 no hay una entidad de cámara ni un interruptor de Cámara separados — la cámara en directo vive en la
> tarjeta de control remoto del panel (la propia pestaña Control remoto del Toolkit, incrustada más abajo). Si tenías la antigua
> entidad de cámara, al actualizar se elimina por ti.

---

## Nombres de entidades

Las entidades del robot llevan el nombre del robot: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`,
`lawn_mower.johnny_5_mower` (los espacios se convierten en guiones bajos). Las entidades nuevas reciben estos nombres por sí solas. Las entidades
que ya tenías conservan sus nombres antiguos (como `sensor.device_3ee0c0ecf1e4_battery`) hasta que las renombres en
**Ajustes → Home Assistant → Nombres de entidades**:

| | |
|---|---|
| **Vista previa** | Muestra el nombre antiguo y el nuevo de cada entidad, las automatizaciones, scripts, escenas y paneles que se actualizarían, y todo lo que haya que cambiar a mano. No cambia nada. |
| **Renombrar ahora** | Guarda una copia de seguridad, renombra las entidades (su historial se traslada con ellas) y actualiza las automatizaciones, scripts, escenas y paneles que las usan. Los elementos guardados en archivos YAML aparecen en una lista con el cambio exacto que hay que hacer a mano. |
| **Descargar** | Guarda esos elementos **tal como están ahora** o **con los id por nombre de robot**, con una lista debajo de cada nombre antiguo y nuevo para buscar y reemplazar. |
| **Restaurar / Actualizar** | Vuelve a poner en Home Assistant un archivo descargado (o editado), tras hacer una copia de seguridad de lo que sustituye. |

Al desactivar **Activar Home Assistant y automatizaciones** se guarda primero la misma copia de seguridad; al activarlo, las
entidades reciben el nombre del robot y se actualiza lo que las usa.

## Activarlo

**Ajustes → Home Assistant** tiene dos recuadros, cada uno con su propio interruptor. **Notificaciones al móvil** está arriba y
no necesita nada más. **Home Assistant y automatizaciones** está debajo: un solo interruptor, **Activar Home Assistant y automatizaciones**.

Home Assistant se comunica con dispositivos como este por MQTT, así que necesita un broker: el complemento **Mosquitto broker**.

- **En el complemento de Home Assistant:** si Mosquitto aún no está instalado, un botón **Instalar Mosquitto** aparece encima del
  interruptor y abre la página del complemento en una ventana nueva; el interruptor sigue en gris hasta que Mosquitto esté en marcha, y entonces
  se activa por sí solo sin recargar. Una vez activado, el complemento toma el acceso al broker del Supervisor de Home Assistant y
  añade por sí solo la integración MQTT, el área Lawn y el panel. Sin dirección, sin contraseña, sin token de acceso.
  Si más adelante Mosquitto se detiene, la configuración te indica que lo inicies (o lo instales) en Ajustes → Complementos → Mosquitto broker:
  Home Assistant no permite que un complemento inicie otros complementos *(v2.8.1)*.
- **En Windows, Docker, Linux o macOS:** abre **Dirección de Home Assistant y token de acceso (necesarios fuera del complemento)** encima del interruptor e introdúcelos
  primero (el token sale de tu perfil de Home Assistant → Seguridad → Tokens de acceso de larga duración). El interruptor
  lo configura entonces todo, instalando y arrancando Mosquitto a través de ese token cuando tu Home Assistant tiene complementos.

**Antes de activarse** el Toolkit busca cualquier cosa que pueda entrar en conflicto y te pide confirmación: la integración
Lymow-HA (ella y el Toolkit comparten la única conexión a la nube de Lymow y se echan mutuamente), automatizaciones que
ya hacen referencia a Lymow, una integración MQTT apuntando a otro broker — y una instalación anterior del Toolkit, cuyos dispositivos de
robot, paneles y área Lawn se reutilizan tal cual y cuyos accesos antiguos al broker se eliminan.

**Se repara solo.** En cada arranque, en cuanto un robot está en línea, el Toolkit comprueba que Home Assistant responde, que el
broker acepta el acceso guardado y que las entidades del robot están presentes, y vuelve a ejecutar la configuración por sí solo si
algo falla. Lo único que no puede arreglar es un token que Home Assistant rechaza: el panel lo dice y pide uno
nuevo. Nunca tienes que borrar datos y empezar de cero.

## El panel que construye

Un panel por robot, con el nombre del robot: una línea de un vistazo con batería, estado y errores, y debajo la
propia **vista de control remoto** del Toolkit — la cámara en directo y el joystick — incrustada desde el Toolkit. Nada más: la conducción
remota no se hace a través de entidades de Home Assistant, y no hay botones de conducción ni tarjetas «Dónde está» ni
«Controles». Todas las entidades siguen en la página del dispositivo del robot y en Resumen para tus automatizaciones.

En Windows, Docker, Linux y macOS el panel está en la barra lateral de Home Assistant con el icono del robot. En el complemento
la entrada de la barra lateral es el propio Toolkit, así que al panel se llega desde Resumen o por su dirección.

## Notificaciones al móvil

**Ajustes → Home Assistant → Notificaciones al móvil** — su propio recuadro con su propio interruptor (v1.60.2). **No**
necesita Activar Home Assistant y automatizaciones, ni un broker ni ninguna configuración: los envíos pasan por el propio Home Assistant, a
todos los móviles que tengan la app Home Assistant Companion. En el complemento no hay nada que configurar; en Windows,
Docker o Linux usa la dirección de Home Assistant y el token de acceso del recuadro Home Assistant y automatizaciones de abajo.

Los mensajes son cortos a propósito — el móvil muestra el nombre del robot como título, y el cuerpo dice qué está haciendo:

| Corte | Base y carga | Problemas | Acciones del Toolkit |
|---|---|---|---|
| Corte iniciado: Delantero, Jardín trasero | Volviendo a la estación a cargar — trabajo pendiente | Error: Motor de cuchillas bloqueado | La programación Días laborables falló: … |
| Reanudando el trabajo: Jardín trasero | Volviendo a la estación a cargar — trabajo completado | PARADA DE EMERGENCIA | La programación Días laborables se ha omitido: … |
| Zona completada: Jardín trasero | Carga completa | Error borrado | Toolkit actualizado a 1.60.2 |
| Trabajo completado: 3 zonas, 412 m², 58 min (41 %) | Parado en el jardín | Atascado en Jardín trasero | La actualización del Toolkit ha fallado |
| Trabajo cancelado / Trabajo finalizado al 41 % — sin terminar | | Levantado | Te necesita: la reanudación automática se rindió |
| En pausa en Jardín trasero / En pausa: RTK bajo | | Sin conexión / De nuevo en línea | PAUSA NO CONFIRMADA, sigue Cortando |
| | | Bloqueo de geovalla | Protección Precisión RTK fallida |
| | | Fallo de carga | Parada de seguridad: … |
| | | Mensaje del robot n.º 15 | Pasada 1 de 2 terminada / Multipasada detenida: … |
| | | | Vuelve a iniciar sesión en Lymow |
| | | | Corte cancelado: no lo inició el Toolkit |

Causa y efecto son un solo envío: cuando el Toolkit pausa el robot por la precisión RTK o por perder el enlace con la base, la línea
En pausa lleva el motivo y el propio En pausa del robot un momento después no se repite; una reanudación hecha por el Toolkit va
en la línea Reanudando el trabajo («Reanudando el trabajo: Jardín trasero, RTK recuperado»). **Reanudando el trabajo** nombra la primera zona del trabajo que el
robot no ha terminado — hacia donde se dirige, incluso cuando sale de la estación. **Cada viaje a la estación es un solo
envío** *(v2.8.5)*, enviado en cuanto se conoce su resultado: «Volviendo a la estación a cargar — trabajo pendiente» (o «trabajo pendiente,
no se reanudará solo» con Recargar y reanudar desactivado, más «(lluvia)» si vuelve por lluvia), «— trabajo completado», «— trabajo
cancelado» o «— trabajo finalizado al 41 %». Una pausa de recarga es ese envío y después «Reanudando el trabajo»; Carga completa no se envía
en ese caso. La vuelta a casa por un error la cuenta el propio envío del error. Volviendo a la estación, En la estación, Lluvia y la vuelta por batería baja siguen
disparando el evento de Home Assistant, pero no se envían al móvil. «Error» espera diez segundos al nombre del fallo.

**Cada notificación tiene su propio interruptor.** **Elegir notificaciones…** abre la lista completa de los 31 mensajes — una fila
por mensaje, cada una con su interruptor, el texto exacto que mostrará el móvil y un botón **Probar** que envía ese único
mensaje a tus móviles ahora mismo. Activar todas / Desactivar todas por grupo, Predeterminados y un cuadro de búsqueda; el contador junto al botón indica
cuántas están activadas. Es una sola lista para toda la cuenta, guardada en el Toolkit, así que todos los navegadores ven lo mismo. Un mensaje
solo se envía cuando Notificaciones push a la app de Home Assistant está activado, su grupo está activado y su propio interruptor está activado; la entidad de evento sigue disparándose
con cada evento. Los mensajes y sus botones llegan en el idioma configurado en Ajustes. Los botones **Pausar, Reanudar, Estación, Detener y a la estación, Cancelar
tarea y Borrar error** van en la notificación y usan el mismo camino de órdenes que los botones del panel, así que
necesitan **Permitir que Home Assistant controle el robot**. Cada evento dispara además una **entidad de evento** de Home Assistant por
robot, para tus propias automatizaciones y avisos por altavoz.

Las notificaciones no dependen del registro de eventos: se envían aunque «Registrar eventos» esté desactivado.

---

## Desactivarlo

Desactiva **Activar Home Assistant y automatizaciones**. La publicación se detiene y una lista te deja elegir qué eliminar: los
dispositivos de robot y sus entidades, y los paneles y el área Lawn (ambos marcados por defecto). La integración MQTT,
su acceso y el broker Mosquitto solo se ofrecen cuando nada más en Home Assistant usa MQTT, y vienen desmarcados
por defecto — el puente Zigbee o los sensores de otra persona nunca se van con el Toolkit. En el complemento, el propio Mosquitto
se elimina desde Ajustes → Complementos: Home Assistant no permite que un complemento elimine otros complementos, así que la lista
lo indica *(v2.8.1)*. Tus ajustes y tu token se conservan, así que
volver a activarlo es un solo clic. Desactivado se queda desactivado, también en el complemento.

## ¿Problemas?

**«Home Assistant already has an MQTT integration…»** — Home Assistant solo permite una integración
MQTT, y ninguna de las entidades de tu robot llegó por la que tiene, así que apunta a un
bróker distinto. Elimínala en **Ajustes → Dispositivos y servicios → MQTT**, luego desactiva **Activar Home Assistant y automatizaciones** y vuelve a activarlo, con las eliminaciones sin marcar.
Si acabas de activar la publicación, espera unos segundos y reintenta primero.

**No aparece nada en Home Assistant** — comprueba que **Activar Home Assistant y automatizaciones** está activado y que el panel
dice **Activado.** con un número de entidades. La dirección del bróker, el usuario y la contraseña son los sospechosos habituales.

**Faltan los botones y los interruptores** — **Permitir que Home Assistant controle el robot** está desactivado.
Con él desactivado no se publican en absoluto, así que no hay nada que encontrar en Home Assistant.

**«Home Assistant rejected the token»** — los tokens pueden revocarse y no sobreviven a algunas restauraciones.
Crea uno nuevo y pégalo de nuevo.

**«This Toolkit is not publishing: broker did not acknowledge the connection.»** — normalmente el usuario del bróker se ha
borrado en Home Assistant. Desactiva **Activar Home Assistant y automatizaciones** y vuelve a activarlo, con las eliminaciones sin marcar: detecta que el usuario ya no
funciona, crea uno nuevo y se vuelve a conectar. Un bróker tuyo nunca se toca.

Más en **[Solución de problemas](Troubleshooting-es)**.
