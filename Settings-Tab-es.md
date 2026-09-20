🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Pestaña Ajustes

Todo lo que puedes configurar. Cada control de aquí tiene una ayuda **?** al pasar el ratón que explica, en
lenguaje sencillo, exactamente qué hace: si un valor se puede cambiar, tiene ayuda.

> **Los ajustes se aplican a medida que los haces**, así que la vista previa del mapa se actualiza mientras arrastras. Eso significa que
> no tienes que buscar un botón de Guardar, pero también significa que abrir una ventana solo para mirar cambiaría
> cosas. Por eso cada ventana de ajustes tiene un botón **Cancelar** que lo deja todo exactamente como estaba,
> incluidos los colores del mapa y los interruptores de las capas. **Hecho** conserva lo que has cambiado.

Desde la **v1.44.0**, Ajustes está dividido en **secciones a la izquierda** en lugar de un único desplazamiento largo:
haz clic en una sección para ir directamente a ella. En el móvil, las secciones se convierten en una fila de fichas en la
parte superior. El Toolkit recuerda en cuál estuviste por última vez.

## 🚜 Copiar ajustes a otros robots 🧰

Copia los ajustes del Toolkit de este robot a **otro robot o a todos a la vez**, para manejar
varias máquinas en el mismo mapa: así configuras una y la copias en lugar de repetir el trabajo.

Marca lo que se traslada:

| | |
|---|---|
| **Ajustes de zona y corte** | límites de precisión por zona, modos de protección de enlace y ajustes de corte (altura, velocidad de corte, cuchillas, patrón, separación, perímetro), además de tus ajustes de corte globales |
| **Seguridad, protecciones, bandas de calor y frescura** | todo el panel de Seguridad, más los umbrales de las bandas del mapa de calor y los umbrales de días de frescura |
| **Ajustes de tránsito por pasillos** | modo de obstáculos, altura del plato en pasillos, elevación de ruedas |
| **Alineación de la imagen de satélite** | el desplazamiento de la imagen que colocaste en su sitio |

**Ver qué se copiará** muestra el plan antes de confirmar. No se envía nada a ningún robot: un robot
que no esté conectado recogerá los ajustes la próxima vez que se conecte. La estación, el enlace remoto, el inicio de sesión,
el historial de cortes y la cobertura nunca se copian, y tampoco el calor registrado ni la pintura de lo cortado: eso es
lo que cada máquina midió realmente.

Los ajustes de zona se emparejan por zona, así que los robots tienen que estar en el mismo mapa.

## 🩹 Avisos y errores 🧰

El grande, y el motivo por el que mucha gente instala el Toolkit. Vigila el estado del robot
*y* sus códigos de error en segundo plano e interviene automáticamente: borra fallos, hace pausa
con mal GPS y reanuda cuando las cosas se recuperan. Nunca cambia lo que el robot *detecta*; decide
qué pasa a continuación.

*(v1.55)* Dos sistemas **independientes**, cada uno con su propio interruptor:

- **Pausa automática de seguridad** – detener el cortacésped cuando aparece un fallo o resistencia mientras aún se mueve. Su interruptor gobierna solo esas dos reglas.
- **Borrar fallos y reanudar automáticamente** – borra el error, espera, reanuda, confirma que el cortacésped trabaja y repite hasta **Intentos** veces. **Todos los fallos que el cortacésped puede comunicar se reinician salvo que los excluyas** en la lista de fallos, que los muestra todos agrupados por la parte de la máquina de la que proceden. Una fila puede tener su propio número de intentos en lugar del global. Un fallo **desactivado** no se ignora – el cortacésped sigue deteniéndose y se te sigue avisando; solo que no se reinicia por ti.

Apagar un sistema nunca desactiva el otro. Un ajuste que necesita otro interruptor aparece en gris hasta que ese interruptor está activado – siempre en la misma pantalla – y el Toolkit se niega a activarlo si no.

**Algunos fallos siempre te necesitan** – levantado, inclinado, pendiente insegura, fuera de límites. Están listados bajo **Crítico para la seguridad**, bloqueados: el Toolkit no envía nada al cortacésped mientras uno esté activo.

Solo funciona mientras el Toolkit está en marcha, que es por lo que importa el servicio siempre activo.

Aquí también vive **🛟 Subir el plato para desatascarse**: ante un atasco de cuchillas, un robot atascado o un
deslizamiento de rueda, sube el plato, reanuda y vuelve a tu altura tras una pasada limpia, con un tope de intentos.

**🏠 El robot vuelve a la estación en caso de error** también está aquí. Ese es un ajuste **del propio robot** —
el mismo que tiene la aplicación oficial de Lymow— mostrado y configurado aquí para que ambas aplicaciones estén siempre de acuerdo. En la práctica prevalece
sobre la reanudación automática: el robot pone rumbo a casa a los pocos segundos de un error, mucho antes de que se cumpla la espera de la reanudación automática.
Desactívalo si prefieres que el Toolkit ponga de nuevo en marcha, allí donde esté, un robot detenido.

👉 Todo el detalle, cada opción y lo que deliberadamente no hará:
**[Protecciones de seguridad y recuperación automática](Safety-Guards-and-Auto-Recovery-es)**

## 💾 Mapas: copia de seguridad y restauración ✅

Haz una copia de seguridad de tu mapa actual, **da nombre** a tus copias, **restaura** un mapa guardado y **copia un mapa
entre dos robots** que compartan la misma base RTK. **Descargar todos tus mapas a este PC** los guarda
en la carpeta de Descargas de tu navegador como un `.zip` (solo en navegadores de escritorio).

👉 **[Mapas, zonas y copias de seguridad](Maps-Zones-and-Backups-es)**

## 🌍 Cuenta ✅

Inicia sesión desde **cualquier región** — EE. UU., Europa, Sídney, Hong Kong— y hay un botón **Cerrar sesión**
en la cabecera para cambiar de región o de cuenta. Si tu robot no aparece en la lista, la
región es casi siempre el motivo. Consulta **[Primer arranque e inicio de sesión](First-Run-and-Sign-In-es)**.

## 📶 Cámara — niveles de señal 🧰

*(v1.56)* Cuándo reconecta la cámara en directo, y cuándo **Auto** cambia entre Wi-Fi y 4G, eran
hasta ahora cifras fijas dentro del Toolkit. Ahora las fijas tú, **por cortacésped**, y se guardan en
el propio Toolkit — así todos los navegadores y teléfonos desde los que inicies sesión usan los mismos
niveles, y una actualización los conserva. Los valores predeterminados son exactamente lo que hacía el
Toolkit antes de existir estos controles, así que nada cambia hasta que muevas un control.

| Control | Predeterminado | Qué hace |
|---|---|---|
| **Solo Wi-Fi — reconectar cuando la señal Wi-Fi sea al menos** | -70 dBm | Tras perder la imagen en el modo solo Wi-Fi, el Toolkit espera a que el cortacésped responda en tu red con esta señal o mejor, dos veces seguidas, y entonces reconecta por sí solo. Bájalo (hacia -95 dBm) si tu cortacésped trabaja con señal débil en una parte del jardín y la cámara nunca volvió allí. |
| **Esperar una señal 4G mínima antes de cada reintento 4G** | Apagado | Apagado: una imagen 4G perdida se reintenta cada 5 segundos sea cual sea la señal. Encendido: cada reintento espera primero a que la señal 4G del cortacésped alcance el control que aparece entonces (predeterminado -90 dBm). Un cortacésped que no informa de ningún valor 4G reintenta igualmente a tiempo. |
| **Auto — dejar la Wi-Fi por el 4G según** | Fotogramas perdidos, 5 por segundo | Qué hace que Auto abandone la imagen Wi-Fi. **Fotogramas perdidos** juzga la propia imagen: dos segundos seguidos perdiendo más que la cifra del control respecto a su frecuencia normal (la imagen va a unos 10 fotogramas por segundo, así que 5 es la mitad) cambian a 4G. **Señal Wi-Fi (dBm)** juzga la señal que informa el cortacésped: tres lecturas seguidas en o por debajo del control cambian, y una señal ya así de baja al abrir la cámara va directamente a 4G. Una imagen por debajo de 3 fotogramas por segundo siempre es motivo para cambiar. |
| **Auto — volver a la Wi-Fi cuando la señal Wi-Fi sea al menos** | -70 dBm | Mientras Auto está en 4G comprueba cada 8 segundos; dos comprobaciones seguidas con esta señal o mejor devuelven la imagen a la Wi-Fi y dejan de usar datos móviles. Siempre se mantiene al menos 5 dBm por encima del nivel de salida para que Auto no pueda ir y venir — mueve un control y el otro le sigue, y el Toolkit te lo dice. |

**Ahora mismo** muestra las lecturas Wi-Fi y 4G actuales del cortacésped (y, mientras corre una
imagen Wi-Fi en Auto, su frecuencia de fotogramas y los perdidos), para que fijes un nivel con la
cifra real delante. **Restaurar valores predeterminados** devuelve ese cortacésped a las cifras de
arriba.

dBm es la intensidad de señal y es negativa: **cuanto más cerca de 0, más fuerte** — -65 dBm es
fuerte, -95 dBm muy débil. La propia cámara en directo, y la elección Auto / Wi-Fi / 4G, están en la
**[pestaña Remoto](Remote-Tab-es)**.

## 🌙 Conducir de noche con luces 🧰

Este es el **Modo faros** propio del robot (el mismo ajuste que en la aplicación de Lymow), configurado desde aquí.
El Toolkit escribe la franja **en el robot**, comprueba que el robot la ha aceptado y después el robot
la ejecuta por sí solo, con el Toolkit abierto o no. *(v1.60)*

Elige un **Modo**:

- **Horas fijas** — las horas Desde y Hasta que establezcas.
- **Del anochecer al amanecer** — se calcula cada día a partir de la posición del propio robot (el origen de su mapa o
  su última posición GPS), porque el robot no tiene sensor de luz diurna. **Margen** añade minutos de oscuridad a
  cada lado: la franja se abre esos minutos antes del anochecer y se cierra esos minutos después del
  amanecer (20–30 cubre el crepúsculo y el alba). El panel muestra el anochecer, el amanecer y la franja calculados para hoy.

En ambos casos las luces se encienden **solo mientras el robot está realmente cortando o conduciendo** dentro de la
franja, nunca mientras espera, carga o está en la estación. **Volver conduciendo a la estación cuenta como
conducir**: el robot enciende su luz durante todo el viaje de vuelta, porque es entonces cuando necesita ver
el código QR de la estación, y la luz se apaga en cuanto llega.

El robot guarda su franja en hora UTC; el Toolkit la convierte desde la **zona horaria** de tu Toolkit
(sección siguiente) el día en que la escribe, y la reescribe cuando el horario de verano la cambia. La línea
**Guardada en el robot** bajo la programación muestra lo que el robot tiene realmente, en tu hora, e
indica cuándo una escritura no se confirmó. Desactivar la programación borra solo una franja que escribió el Toolkit;
una franja que configuraste en la aplicación de Lymow se deja como está.

Un toque **manual** de la luz la cambia ahora mismo, en la cámara o en el **[Resumen](Overview-Tab-es)**.

## 🕐 Zona horaria 🧰

**Ajústala pronto: afecta a mucho más de lo que parece.** Una sola zona rige cada hora
que el Toolkit te *muestra* y cada momento en que *actúa*:

- las marcas de tiempo de registros y eventos
- el **[calendario de cortes](Calendar-and-Scheduling-es)** — incluido el día en que cae cada corte
- las horas a las que se disparan tus **programaciones**
- la franja De/A de la luz nocturna de arriba
- la hora a la que se instalan las **[actualizaciones](Updating-es)** automáticas

Ajústala a la zona en la que está tu **robot**. Esa no siempre es la zona del teléfono o el ordenador
desde el que estás mirando el Toolkit, ni la de la máquina que lo ejecuta:
un NAS o un servidor están muy a menudo puestos en UTC.

**Ajustar al horario de verano** — déjalo **activado** y el reloj se mueve con las estaciones como lo hace
tu región, de modo que las 8:00 PM siguen siendo las 8:00 PM en verano y en invierno. Desactívalo y el
Toolkit mantiene un único desfase respecto a UTC todo el año: Nueva York se queda en UTC−05:00 incluso en julio. El
panel muestra el desfase en el que está ahora mismo y te avisa cuando un desfase fijo se ha desviado una hora
respecto a los relojes de tu región.

## 🔋 Recarga automática ✅

Acoplar con la batería baja y luego reanudar el corte cuando esté cargada. Es un ajuste real del robot, así que
la aplicación oficial también lo ve.

## 🌐 Idioma 🧰

**Muestra el Toolkit en** uno de 17 idiomas: inglés (EE. UU.), inglés (Reino Unido), neerlandés, alemán, francés,
español, danés, finés, sueco, checo, eslovaco, húngaro, estonio, letón, lituano, italiano
y portugués. Cada pestaña, ayuda emergente, mensaje y enlace de la wiki lo sigue, y las fechas y horas se
escriben tal como las escribe tu idioma.

La elección se **guarda en el servidor**, así que es la estándar para toda la instalación: cada
navegador, teléfono y panel de Home Assistant que abra el Toolkit muestra el mismo idioma. También puedes
elegirlo en la pantalla de inicio de sesión antes de haber iniciado sesión. Cambiarlo recarga la página.

Las traducciones las revisan propietarios de la comunidad. Si una frase suena mal, usa **Sugerir una
redacción mejor** en el panel de Idioma: abre un informe rellenado previamente con el texto en cuestión.

## 📏 Unidades ✅

**Imperial o Métrico** para todo lo que se muestra: precisión en yardas o metros, área, altura
de corte, etc.

## ⚙️ Opciones de corte ✅

Tres ajustes reales del robot, cada uno mostrando **a qué está configurado tu robot ahora mismo** para que puedas compararlos
con la aplicación oficial.

| Ajuste | Qué hace |
|---|---|
| **Cortar con lluvia** | Si el robot cortará bajo la lluvia. Cuando está desactivado y se detecta lluvia, el robot vuelve a la estación y recibes una notificación; y una programación que se dispare durante la lluvia no iniciará un corte. |
| **Freno de estacionamiento en carga** | Un freno de estacionamiento para la estación: **Activado** bloquea las ruedas del robot mientras carga para que no pueda rodar ni ser empujado fuera de los contactos de carga. **Desactivado** las deja libres. *(Se llamaba «Bloqueo de carga» antes de la v1.48.1.)* |
| **Ruta de vuelta a la estación** | La ruta de vuelta a casa. **Ruta directa** vuelve recto cruzando el césped; **Seguir perímetro** va por el borde de la zona en su lugar: más largo, pero se mantiene junto al límite. *(Nuevo en la v1.48.1.)* |

Los tres se guardan **en el robot**, así que se aplican también a los cortes programados y a los cortes iniciados desde la
aplicación oficial. Cuando cambias uno, el Toolkit lo vuelve a leer del robot y solo lo da por
guardado una vez que el robot lo confirma.

> **Corregido en la v1.48.1:** cualquiera de estos ajustes cuyo valor sea un «cero» —**Cortar con lluvia → Desactivado**, el
> **Freno de estacionamiento en carga** y **Seguir perímetro**— se estaba descartando de camino al robot, que
> entonces conservaba lo que ya tenía. Elegirlos parecía funcionar y no cambiaba nada. Ahora se aplican
> correctamente.

Los desplegables ya no muestran «Seleccionar…»: cada uno arranca en el ajuste real de tu robot. Hasta que el robot
no haya informado de uno, el control espera en lugar de mostrar un valor que no ha confirmado.

## 📱 Teléfono y acceso remoto 🧰

Un enlace seguro y gratuito para llegar al Toolkit desde cualquier sitio —**sin cuenta que crear, sin configurar el
router, sin redirección de puertos**— más un **código QR** para añadirlo a la pantalla de inicio de tu teléfono como
una aplicación.

La dirección es **permanente**: sigue siendo la misma después de que el robot o el Toolkit se reinicien, y
se **verifica que realmente conecta antes de mostrar el QR**, así que nunca escaneas un enlace muerto.

👉 **[Acceso remoto y tu teléfono](Remote-Access-and-Phone-es)** — incluido lo que significa para la
seguridad y cómo desactivarlo.

## 🌱 Umbrales de frescura 🧰

Cuántos días antes de que una zona se ponga naranja, y cuántos antes de que se ponga roja. Se trata en
**[Calendario y programación](Calendar-and-Scheduling-es)**.

## 🛰 Precisión RTK y límites de enlace 🧰

Cuánta precisión debe tener el fix GPS antes de que el Toolkit pause el cortacésped, y qué hace un enlace de radio caído – ambos ajustables **por zona o canal**, no solo globalmente, más una distancia «omitir cerca de la base» para cada uno. Estos controles están en los ajustes **Mapa de precisión (🛰)** y **Mapa de enlace (📡)** del mapa, donde puedes ver y seleccionar las zonas. *(v1.55)* Cada protección funciona con su propio interruptor – ya no necesita que el interruptor principal de Avisos y errores esté activado.

👉 **[Mapas de calor de RTK y del enlace](RTK-and-Link-Heat-Maps-es)**

## 🔑 Contraseña del panel

La contraseña que protege la propia página web, independiente de tu cuenta de Lymow. Es lo que
impide que cualquier otra persona de tu red (o de internet, si activaste el enlace remoto) conduzca
tu robot. Elige una contraseña fuerte.

## 🔔 Actualizaciones ✅

Nuevo en la **v1.44.0**. Te avisa cuando hay una versión nueva y, en Windows, macOS y Linux, puede
instalarla por ti.

| Control | Qué hace |
|---|---|
| **Buscar actualizaciones** | Mirar ahora mismo en lugar de esperar a la próxima comprobación programada |
| **Con qué frecuencia** | Horas, días, semanal, mensual, o nunca |
| **Instalar actualizaciones automáticamente** | Desactivado por defecto. Instala a la hora que fijes abajo |
| **Instalar a las** | Hora del día para las instalaciones automáticas: elige una en la que el robot esté normalmente acoplado |
| **Versión a la que volver** | Volver a una versión anterior (solo v1.44.0 y posteriores) |

**Nunca instala mientras el robot está trabajando**: si está cortando, en pausa, acoplando o
volviendo, la actualización espera hasta que esté acoplado o en reposo en lugar de saltarse el día.

**Instalar a las** se rige por tu sección **Zona horaria** de arriba, no por el
reloj de la máquina que lo aloja: un NAS o servidor están muy a menudo puestos en UTC. Corregido en la v1.45.0.

En **Docker** y **Home Assistant**, el Toolkit no puede reemplazarse a sí mismo, así que los controles de
instalación automática se ocultan ahí en lugar de mostrarse sin hacer nada: Docker se actualiza con
`docker compose pull`, y el complemento se actualiza desde su propia página en Home Assistant.

Solo se ofrecen versiones reales; las compilaciones de prueba nunca se anuncian. Comprobar le pregunta a la página pública
de versiones de GitHub cuál es la versión más reciente: no se envía nada sobre ti ni sobre tu robot, y puedes
desactivarlo por completo.

Docker y Home Assistant muestran el aviso pero se actualizan a su manera: consulta
**[Actualizar](Updating-es)**.

## ¿No encuentras un ajuste?

Algunas cosas están donde se usan, en lugar de en Ajustes:

| Lo que buscas | Está aquí |
|---|---|
| Altura de corte, velocidad, patrón, ángulo, separación, orden de corte | **Ajustes de corte** en el mapa — **[Ajustes de corte](Cutting-Settings-Explained-es)** |
| Velocidad de cuchillas por zona, límites RTK por zona | Ajustes de las capas del mapa — **[Mapas de calor de RTK](RTK-and-Link-Heat-Maps-es)** |
| Color de la pintura de lo cortado y borrado | La fila de capas del mapa — **[Resumen](Overview-Tab-es)** |
| Elección de Wi-Fi/4G de la cámara | **[Pestaña Control remoto](Remote-Tab-es)** |
| Programaciones | **[Calendario](Calendar-and-Scheduling-es)** |
