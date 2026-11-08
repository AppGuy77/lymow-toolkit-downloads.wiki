🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt) · [🇨🇳 简体中文](Calendar-and-Scheduling-zh) · [🇵🇱 Polski](Calendar-and-Scheduling-pl) · [🇭🇷 Hrvatski](Calendar-and-Scheduling-hr) · [🇸🇮 Slovenščina](Calendar-and-Scheduling-sl) · [🇳🇴 Norsk bokmål](Calendar-and-Scheduling-nb) · [🇲🇾 Bahasa Melayu](Calendar-and-Scheduling-ms) · [🇮🇳 தமிழ்](Calendar-and-Scheduling-ta)

# 🗓️ Calendario y programación

La pestaña que la aplicación oficial no tiene: un calendario real del historial de cortes, un mapa de frescura que te dice
qué toca, y un programador con reglas que el propio robot no puede hacer.

> ### 🖥️ Las programaciones se lanzan desde *tu ordenador*
> Estas reglas avanzadas — secuencias en el mismo día, días pares/impares, ajustes por tarea, multimapa,
> rotación del ángulo — no existen en el robot, así que el toolkit lanza cada corte a su hora
> desde la máquina en la que está instalado. **La página web no tiene que estar abierta**, pero el
> programa sí tiene que estar en ejecución. Si el toolkit está apagado (o el ordenador dormido) a la
> hora programada, ese corte no arrancará. En Windows y Linux los instaladores lo configuran como un
> servicio en segundo plano siempre activo; Docker y Home Assistant lo resuelven manteniendo el contenedor en ejecución.

## Calendario del historial de cortes 🧰

Un calendario **Día / Semana / Mes** de tus **cortes completados**, extraído del historial de cortes
real de tu cuenta de Lymow — los mismos datos que usa la aplicación oficial.

Cada día muestra qué zonas se cortaron. Toca uno para ver:

- **% completado**, **área**, **duración** y **batería usada**
- una **miniatura del recorrido exacto que hizo el robot**, con el **ángulo de corte** real de cada zona dibujado
  encima

**Todo se registra por zona.** Cada zona de un corte recibe su propio color de frescura verde/naranja/rojo
— días desde que *esa* zona se cortó por última vez, a fecha de hoy — y el color general del elemento sigue
al de su **zona más atrasada**. Así, una zona vuelta a cortar ayer puede verse verde dentro del corte de la semana pasada.

Los cortes se etiquetan como **Completado** o **Interrumpido**, y **solo los cortes realmente completados cuentan**
para la frescura y el historial.

## 🌱 Capa de frescura

En el mapa, el interruptor **Frescura** colorea cada zona según **cuánto tiempo hace que se cortó por completo
por última vez**:

- 🟢 **verde** — cortada hace poco
- 🟠 **naranja** — ya le va tocando
- 🔴 **rojo** — atrasada, o nunca cortada

Los umbrales en días los fijas tú. Es la forma más rápida de ver qué toca cortar a continuación. Pasa el ratón por una zona
para ver la fecha de 🗓 **«Último corte»**.

Activa **Avanzado** para incluir **todos los robots de tu cuenta**, de modo que una zona compartida cuente
con el robot que la cortó por última vez, sea cual sea.

> **Nunca adivina.** La frescura solo acredita las zonas que un corte **completado** informó
> realmente haber cortado. Un corte que no informó de ninguna lista de zonas no colorea *nada* — el toolkit no
> va a suponer que «probablemente lo hizo todo». Por eso una zona puede seguir en rojo hasta que un corte
> la cubra de verdad.

Tu elección de activado/desactivado se recuerda y se vuelve a comprobar cada vez que conectas o cambias de robot.

> ### ⏳ Por qué la primera carga tarda un momento
> El Calendario y la Frescura no están simulados — leen tu **historial de cortes real de la nube de
> Lymow**, página a página, más el detalle de cada corte. El toolkit lo hace tan rápido
> como puede (una conexión reutilizada, caché, carga en paralelo) y **precalienta ambos en cuanto
> conectas**, así que normalmente están listos antes de que los abras. Un corte recién terminado aparece
> de inmediato. Pero en una primera apertura, o con una conexión a internet lenta, espera un breve indicador de carga. Dejar el
> toolkit en ejecución lo mantiene precalentado.

## 📅 El programador

Empieza desde **Programar un corte** en la pestaña Resumen o en la de Calendario.

**Cuándo empieza** *(v2.9.2)*: un corte programado espera a que la batería alcance el nivel de reanudación de **Recargar y reanudar**
(**80%** cuando Recargar y reanudar automático está desactivado) y, con **No molestar** activado, solo empieza dentro de su horario **Hora de inicio – Hora de finalización**,
tanto si Recargar y reanudar automático está activado como si no *(v2.12)*. Con No molestar desactivado puede empezar a cualquier hora.
Si ese horario se acaba por hoy, el corte se **omite** y se te avisa (registro de eventos y notificación en el móvil). Un
inicio al que el robot no responde se vuelve a intentar.

**Orden de las zonas** *(v2.9.2)*: **Elegir zonas…** muestra tus zonas en el **Orden de corte** en que las marcas; arrastra una para moverla.
Las zonas de otros mapas guardados se cortan mapa a mapa, en el orden en que aparece cada mapa por primera vez.

### Reglas de repetición

- **Una vez (una fecha)**, **Semanal (días)** o **Días pares** / **Días impares**.
- **Varios cortes el mismo día**, que se ejecutan **uno detrás de otro** — el siguiente empieza cuando
  termina el anterior. (La duración de un corte no se puede saber de antemano, así que encadenarlos es la
  única forma de hacerlo bien.)

### Ajustes por tarea

Cada tarea programada puede llevar su propia altura de corte, velocidad de corte, velocidad de las cuchillas, patrón, separación,
vueltas y dirección del perímetro, ajustes de obstáculos y pasillos, ángulo de corte y ajustes
de damero — o simplemente usar tus ajustes guardados. Consulta
**[Ajustes de corte explicados](Cutting-Settings-Explained-es)**.

> ⚠️ **Revisa la velocidad de las cuchillas en las programaciones creadas antes de la v1.45.2.** La lista de velocidades de las cuchillas de aquí usaba una
> numeración antigua, así que elegir **Potencia** en realidad programaba **Eco**, y **Turbo** programaba
> **Estándar**. Eso está corregido — pero una programación guardada con la lista antigua no se puede distinguir de una
> correcta, así que se lee como Eco o Estándar hasta que abras la tarea y vuelvas a elegir la velocidad.

### Detalles que se agradecen

- **Girar el ángulo de corte en cada ejecución** en la cantidad que elijas (1–179°, antes eran 30° fijos), para que no
  marque exactamente las mismas franjas cada vez — mejor para el césped y menos desgaste visible.
- **Programar en varios mapas** en una sola tarea.
- **Omitir** una única ejecución, o **Eliminar** toda una serie.
- Un corte programado en marcha se puede **detener de forma segura** — primero vuelve a la estación cuando eso es
  lo correcto.

### También conoce tus programaciones de la aplicación oficial

El toolkit **lee las programaciones que hiciste en la aplicación oficial de Lymow**, las muestra en el
calendario, **te avisa cuando una se solapa con un corte del toolkit** y puede **eliminar** una programación
de la aplicación oficial por ti. Eso evita el clásico problema de dos programadores peleándose por el mismo
robot.

*(v2.9.2)* Se ejecutan en el propio robot, así que las reglas del Toolkit (carga, horario) no se les aplican — el calendario lo
indica. Abre una y pulsa **✎ Editar en el Toolkit**: al guardarla, pasa a ser una programación del Toolkit y se elimina de la
app de Lymow. El Toolkit comprueba con el robot que se ha eliminado, para que nunca se ejecute dos veces; si el robot no lo confirma,
tu copia en el Toolkit se queda desactivada y se te avisa. Cada zona se corta con sus propios ajustes de corte guardados.

*(v2.8.1)* Al abrir el calendario se vuelven a leer del robot, y una línea bajo el calendario indica cuándo se
leyeron por última vez (**📱 Programaciones de la aplicación oficial: leídas del robot hace 2 min**). **Cancelar cortes que no inició
el Toolkit** (Avisos y errores) nunca cancela un corte que haya iniciado una de estas programaciones — consulta
**[Protecciones de seguridad](Safety-Guards-and-Auto-Recovery-es)**.

## 🔁 Cortar de nuevo

En cualquier corte del calendario, **Cortar de nuevo** o bien vuelve a ejecutar esas mismas zonas **ahora mismo**, o bien
abre el programador **ya relleno** con las zonas y los ajustes de ese corte.

## Solución de problemas con las programaciones

**Un corte programado no se ejecutó.** Por orden de probabilidad:

1. **El toolkit no estaba en ejecución** a esa hora — ordenador apagado, dormido, servicio detenido o
   contenedor caído. Es, con diferencia, la causa más común.
2. **Zona horaria.** Las programaciones se lanzan a su hora **local**, fijada en **Ajustes → Zona horaria** — con
   sección propia desde la v1.45.0, y lo primero que conviene revisar. Esa zona también decide **en qué día** se archiva cada
   corte en este calendario; antes de la v1.45.0 usaba la zona del navegador, así que un
   corte a última hora de la tarde podía aparecer en el día equivocado.
3. **El robot no pudo arrancar** — acoplado con un error, batería baja o «Cortar con lluvia» desactivado
   mientras llovía. Revisa el **Registro de eventos** en **[Datos avanzados](Advanced-Data-Tab-es)**.
4. **Una tarea anterior del mismo día no había terminado** — las tareas encadenadas esperan a la anterior.
5. **Conflicto de conexión** — si la aplicación oficial o una segunda instalación del toolkit estaba ocupando
   la única conexión permitida de tu cuenta. Consulta **[Solución de problemas](Troubleshooting-es)**.

El **Registro de eventos** anota lo que pasó, en lenguaje claro, y es el sitio adecuado donde mirar
primero.
