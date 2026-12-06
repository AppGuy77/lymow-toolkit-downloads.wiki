🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt) · [🇨🇳 简体中文](Advanced-Data-Tab-zh) · [🇵🇱 Polski](Advanced-Data-Tab-pl) · [🇭🇷 Hrvatski](Advanced-Data-Tab-hr) · [🇸🇮 Slovenščina](Advanced-Data-Tab-sl) · [🇳🇴 Norsk bokmål](Advanced-Data-Tab-nb) · [🇲🇾 Bahasa Melayu](Advanced-Data-Tab-ms) · [🇮🇳 தமிழ்](Advanced-Data-Tab-ta)

# 📜 Pestaña Datos avanzados

Todo lo avanzado en un solo sitio, en secciones plegables. Nada de esto es necesario para
cortar el césped en el día a día — pero aquí es donde miras cuando algo ha ido mal, y es lo que hace
un buen informe de error.

## Historial de cortes y totales acumulados 🧰

Tus cortes completados y los totales acumulados: área cortada, tiempo empleado, cortes completados.

**Descárgalo.** La sección Historial de cortes tiene un **Intervalo de exportación** — Hoy, Esta semana, Últimos 30 días, Todo, o un desde/hasta personalizado — con **📋 Copiar · ⬇ CSV · ⬇ TXT**. El archivo se organiza en tres partes: tus **totales acumulados**, **cada corte** del intervalo (fecha, zonas, área, %, tiempo y batería usada) y un **desglose por zona**. Los ajustes por zona son tus ajustes de mapa **actuales**, porque el robot guarda qué zonas cortó cada pasada y su área/tiempo/%, pero no los ajustes que usó en ese momento. Una exportación grande de **Todo** lee todo el historial en la nube, así que puede tardar un momento — los botones muestran un indicador de carga y permanecen desactivados hasta que el archivo esté listo, así que basta con un toque.

## Diagnóstico en directo 🧰

- **Estado del motor y las cuchillas** — problemas de tracción y cuchillas de los que informa el robot, en lenguaje claro:
  sobrecalentamiento, atasco/resistencia, sobrecorriente, atascado, elevación/inclinación. La temperatura del motor y el consumo de corriente
  también están aquí; una corriente alta significa que el motor está luchando contra algo.
- **Equipo del Toolkit** — espacio libre en la unidad donde están los datos del Toolkit, en vivo. Se pone en rojo
  por debajo de 2 GB: en Home Assistant es el punto en el que dejan de ofrecerse actualizaciones de complementos
  y la base de datos puede fallar. Este panel se abre aunque la página Almacenamiento de Home Assistant no lo haga.
  También indica cuando la unidad está en **solo lectura** (Linux lo hace tras un error de disco: la unidad puede
  estar fallando): entonces no se puede guardar nada, y las órdenes al robot siguen saliendo pero avisan de que no se guardó ninguna copia de seguridad.
- **RTK / GPS** — calidad de la posición (Sin posición / Flotante / RTK fijo) como veredicto del Toolkit a partir del indicador de posicionamiento del robot y de la lectura reciente del propio receptor RTK (una nota dice cuál decidió cuando discrepan), precisión horizontal en metros, satélites seguidos por banda, relación señal/ruido y antigüedad de los datos de corrección de la base (menos es más reciente y mejor).
- **Red / móvil** — en qué enlace está el robot, nombre y señal del Wi-Fi, señal LTE, estado
  de la SIM.
- **Todo (todos los campos decodificados)** — cada valor que envía el robot, en bruto. Útil cuando alguien te pide que compruebes
  algo concreto.

Pasa el ratón por el **?** junto a cualquier valor para ver una explicación en lenguaje claro de lo que significa.

## 🔋 Batería y carga *(v1.46, rehecho en la v1.49)*

Una batería hace tres cosas distintas, y hasta la v1.49 este registro solo podía ver una de ellas. Sabía
si el robot estaba cargando, así que **todo lo demás se registraba como parado en la estación** — incluidos
los cortes terminados. Una sesión que usó el 63% de la batería en dos horas aparecía como *«En la estación, sin
cargar — 99% → 36%»*, y arrastraba consigo la cifra de consumo en reposo.

Cortar, recargar y estar parado en la estación son ahora tres cosas separadas.

**Cortando** — un viaje fuera de la estación, desde que sale hasta que vuelve, incluido el regreso
y cualquier conducción por control remoto. Muestra lo que costó ese viaje: batería usada por hora, y **cuánto césped
dio de sí**, en tus propias unidades. Ese último número es el que hay que vigilar a lo largo de una temporada — que el césped cortado por cada porcentaje
de batería vaya cayendo es cómo se manifiestan las cuchillas desafiladas, la hierba densa o una batería envejecida antes de que te
sorprendan.

**Recarga** — una carga completa, desde el porcentaje con el que el robot se acopló hasta el 100%, en una sola línea. Un
Lymow acoplado no carga hasta el 100% y se detiene: baja unos puntos, vuelve a completarse y
repite, a menudo decenas de veces al día. Una recarga real se reparte entre muchos de esos ciclos, así que se
vuelven a unir — huecos incluidos, porque ese tiempo forma parte de lo que tardó. Un pequeño relleno de una batería
ya llena no se cuenta como recarga.

**En la estación** — el consumo lento mientras está aparcado, medido solo a partir del tiempo realmente pasado aparcado.

Debajo de eso, el historial completo de conexiones y desconexiones se conserva exactamente como antes, porque eso es lo que
hace legible un fallo de carga: cualquier error que el robot reportó en ese momento se muestra en su fila,
lo que convierte *«otra vez el error 51»* en *«error 51 después de llevar cuarenta minutos cargando»*.

Se abre con un resumen en lenguaje claro del último día, por ejemplo:

> Cortar usó alrededor del 27% de la batería por hora en 2 sesiones. Recargar tardó unas 1,2 horas en
> reponer el 63%. Aparcado en la estación pierde alrededor del 3% por hora. Se reportó un error dos veces mientras cargaba:
> Carga no detectada.

Las filas registradas **antes de la v1.49** se dejan como están y no cuentan para ninguna de las dos cifras — no pueden
decir cuál de las dos eran, y adivinarlo volvería a meter el corte en el número de la estación. Desactivar y volver a activar
**Registrar la carga** empieza un registro limpio.

Una fila por **cambio** de estado de carga, nunca una por lectura, así que un robot aparcado una semana no
llena el archivo. La grabación está activada por defecto: lee datos que el robot ya está enviando, así que no añade
consumo de nube. Hay un interruptor para dejar de añadir filas y un 🗑 para borrar el historial.

## ☁️ Tráfico con la nube 🧰 *(v2.8.1)*

Cuánto se comunica el Toolkit con este robot a través de la nube de Lymow:

- **Mensajes enviados en la última hora.**
- **Modo** — lo que está haciendo ahora mismo, en una línea:
  - **Dormido** — desconectado, no se envía nada, como la aplicación oficial cuando está cerrada; el próximo mensaje de Lymow lo despierta.
  - **Parado** — nada que registrar, no se envía nada; dormido en menos de un minuto.
  - **Cargando** — la batería se lee cada 5 minutos para tu notificación *Carga completa*.
  - **Cortando** — un mensaje cada 30 segundos (el robot informa de su posición y su estado por su cuenta); con un mapa
    de calor activado, cada lectura RTK que hace la placa del robot; con solo una protección activada, una cada 15 segundos.
  - **Esta página está abierta** — el estado cada 3 segundos, y el pintado del área cortada cada 3 segundos mientras corta.
  - **No responde** — el robot no contesta (apagado, sin señal): un mensaje por minuto, dormido a los
    5 minutos salvo que alguien esté mirando.
- **Última respuesta del robot** y **Conexión** — conectado, o dormido, y por qué se mantiene conectado («hay una
  programación del Toolkit a punto de empezar», «una protección está esperando para reanudar el corte», …).

Cuando el robot está parado sin nada que registrar, el Toolkit se desconecta un minuto después y vuelve a conectarse en
cuanto Lymow indica que el robot ha arrancado, ha reanudado o se ha detenido por un error, cuando abres la página o envías una orden,
antes de una programación del Toolkit y para la cámara. **Mantenerse siempre conectado** (Ajustes → Conectividad)
lo mantiene conectado, como antes. Para Home Assistant, dormido no significa «sin conexión»: conserva los últimos valores.

## Registro de eventos 🧰

**Conservar (días)** *(v2.9.2)*: el Registro de eventos, el Historial de telemetría, Batería y carga y el registro RTK tienen cada uno una
casilla **Conservar** junto a su interruptor. Cada uno conserva sus últimos 1–365 días (30 si no lo cambias); las entradas más antiguas se
eliminan cada hora.

Un historial con fecha de todo lo que importó. En el Modo flota, **Mostrar** elige **El robot de esta pestaña** o **Todos los robots** — los eventos
de todos los robots en una sola lista por hora, con cada línea empezando por el nombre del robot *(v2.15.0)*; un registro descargado lleva el nombre
del robot cuyos eventos contiene.

- Cada **cambio en lo que está haciendo el robot** — iniciado, reanudado, en pausa, volviendo a la estación, en la estación,
  cargando, carga completa, esperando, control remoto, actualizando — y **quién lo causó**: la parte del
  Toolkit que envió la orden (qué botón, regla o protección), o **no ordenado por el Toolkit** cuando
  lo hicieron la aplicación oficial, otro Toolkit en la misma cuenta o el propio robot. Un inicio hecho por la
  programación propia del robot se identifica como tal cuando el robot lo informa. *(v2.8.0)*
- Las líneas de inicio, reanudación y fin **nombran las zonas** — «2 de 5 zonas», «las 5 zonas» o «zonas aún no
  informadas», seguido de una línea que las nombra en cuanto el robot lo hace — y unos marcadores de color permiten encontrarlas fácilmente:
  🟢 iniciado, 🟡 en pausa, 🟣 reanudado.
- Cada **pausa de seguridad, reanudación automática y reintento** — con la ubicación y las lecturas que
  lo desencadenaron.
- Cada **error y aviso que reporta el robot, traducido a lenguaje claro** — «Sobrecorriente
  en cuchillas», «Robot atascado», «Señal RTK débil», etc.
- **Eventos de conexión** — caídas del enlace, reconexiones y conflictos de cuenta («Otra aplicación está
  usando la conexión de esta cuenta de Lymow»).
- **Cambios de base RTK**, con los 4 últimos caracteres de cada número de serie y quién la cambió.
- *(v2.8.1)* **📤 Enviado al robot** — cada orden que envía el Toolkit, indicando qué la envió, para que «sin orden del
  Toolkit» se pueda comprobar con la lista. Ahora cada cambio en lo que está haciendo el robot se registra en el momento en que
  ocurre (no solo los que detectaba una comprobación periódica), manejar el robot desde la pestaña Control remoto se
  atribuye al Toolkit, un corte iniciado por la programación propia del robot se identifica siempre como tal, y un inicio que el
  robot anuncia un momento después recibe una línea de seguimiento.
- *(v2.8.1)* Líneas de **mensajes propios de Lymow** (📲 «El corte ha comenzado…»), de **Avisos y errores guardados** y de **Cancelar
  cortes que no inició el Toolkit: activado/desactivado**, y líneas de **😴 Desconectado de la nube hasta que haga falta / ⏰ Reconectado a la nube** con el motivo.

Cada línea lleva su **fecha** además de la hora.

**Se guarda en disco**, así que sobrevive a un reinicio, a una actualización o simplemente a cerrar el navegador — el
registro que lees por la mañana aún tiene lo de anoche.

**Registrar eventos** activa o desactiva los códigos de error y aviso del robot; **todo lo demás se registra
siempre** — inicios, paradas, acoplamientos, las órdenes propias del Toolkit y las acciones de seguridad. La v2.8.0 lo activó
una vez para todos.
Los códigos transitorios que oscilan durante el arranque (como «Location service init timeout») se registran
con moderación para que no inunden la lista.

**📋 Copiar** captura lo que hay en pantalla; **⬇️ Descargar (.txt)** guarda todo el registro grabado como archivo de texto —
es lo más útil que puedes adjuntar a un [informe de error](Reporting-Bugs-and-Security-es).

## Registros RTK 🧰

Para rastrear problemas de la radio LoRa o de la navegación GPS.

- Una lectura en directo de **bits por segundo** y **precisión** en la cabecera.
- Una **grabadora** opcional que registra juntos los datos GPS y LoRa, **una fila por latido**. Sigue
  grabando **sin ningún navegador abierto**.
- Desde la **v1.48.2**, mientras la grabación está activada el Toolkit pregunta al robot **más o menos cada 2 segundos**
  en lugar de los 30 habituales cuando nadie está mirando — tan rápido como el robot responda. Eso importa:
  antes, el registro mostraba con qué frecuencia preguntaba *el Toolkit* y no con qué frecuencia informaba *tu robot*,
  así que un robot que informaba rápido parecía idéntico a uno que informaba despacio. **Usa bastantes más
  datos mientras está activada — desactívala cuando termines de capturar.**
- Ordénalo, filtra por GNSS o LoRa, **📋 cópialo** o **expórtalo a CSV o TXT** — la descarga corresponde
  a la pestaña en la que estés.
- Cada fila empieza con **Robot** — qué máquina la produjo, para que los registros de varias máquinas sigan
  siendo identificables — seguido de **Estado**: qué estaba haciendo ese robot en ese momento (Cortando, En pausa,
  Acoplando, Cargando, Control remoto, etc.). El estado es el contexto que necesita el resto de la fila. Una
  posición débil mientras el robot está en la estación bajo el alero es normal; los mismos números durante
  **Cortando** son el fallo que estás persiguiendo. Ambas columnas están también en las descargas CSV y TXT, con
  el estado escrito en palabras.
- Después la hora de la muestra y las lecturas: la calidad de la posición como indicador propio del robot (**Cal. pos.**) y como veredicto del Toolkit (**Posición**: el indicador elevado por una lectura reciente del receptor RTK, el valor que juzga la protección de precisión) lado a lado, precisión, antigüedad de las correcciones, caudal LoRa por canal, estado de la base y tasa de error, **satélites totales y por banda (L1/L2/L5)**, **relación señal/ruido por banda**, **interferencias de radio (CW)** y **ganancia del receptor (PAG)** por canal, y posición.
- Los registros que grabaste **antes de la v1.41.1** también muestran ambas columnas — el estado siempre se
  grababa, solo que no se mostraba. No hace falta volver a grabar nada.

> ¿No sabes qué significa una columna? El **📖 glosario** (junto a la versión en la cabecera) define cada
> una de ellas, desarrolla todas las abreviaturas y explica los 113 códigos de error y aviso del robot.

Si tu robot pierde el enlace RTK de forma aleatoria y se desvía, activa la grabadora y déjala correr —
luego exporta el intervalo alrededor del incidente. Mira también el **registro de caídas** automático en
**[Mapas de calor de RTK y del enlace](RTK-and-Link-Heat-Maps-es)**, que captura las caídas por sí solo sin
que tengas que estar mirando.

## Historial de telemetría y escáneres de campos 🧰

Un historial continuo de los datos del robot, más herramientas de investigación que escanean los datos en directo en busca de campos nuevos o
desconocidos — así es como el toolkit sigue creciendo a medida que cambia el firmware del robot.
**📋 Copiar** captura la salida completa del escaneo.

Son herramientas de observación de solo lectura. Es seguro ejecutarlas y no cambian nada en
el robot.

## Qué enviar con un informe de error

1. Tu **versión** (se muestra en la cabecera).
2. El **Registro de eventos** — **⬇️ Descargar (.txt)** — abarcando el momento en que falló.
3. Qué esperabas frente a qué ocurrió, y la hora a la que ocurrió.
4. Si tiene que ver con RTK/enlace: una **exportación del registro RTK**.

> ⚠️ **Antes de pegar nada en un sitio público:** estas exportaciones pueden contener tus **coordenadas GPS**,
> que son la ubicación de tu propiedad. No pegues datos brutos del mapa o de posición en una incidencia
> pública. Consulta **[Informar de errores y problemas de seguridad](Reporting-Bugs-and-Security-es)**.
