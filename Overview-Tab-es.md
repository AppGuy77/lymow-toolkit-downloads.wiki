🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt) · [🇨🇳 简体中文](Overview-Tab-zh) · [🇵🇱 Polski](Overview-Tab-pl) · [🇭🇷 Hrvatski](Overview-Tab-hr) · [🇸🇮 Slovenščina](Overview-Tab-sl) · [🇳🇴 Norsk bokmål](Overview-Tab-nb) · [🇲🇾 Bahasa Melayu](Overview-Tab-ms) · [🇮🇳 தமிழ்](Overview-Tab-ta)

# 📊 Pestaña Resumen

Tu pantalla principal: estado en directo, el mapa y los controles que de verdad mueven el robot.

> **Dos etiquetas que se usan en toda esta wiki**
> ✅ **También en la aplicación oficial** — cambia un ajuste real en el robot o en tu cuenta, así que
> la aplicación oficial de Lymow también lo ve.
> 🧰 **Solo en el Toolkit** — la aplicación oficial no puede hacerlo. Sigue actuando sobre tu robot real, pero
> solo mientras el Toolkit está en marcha.

## Organiza la página 🧩 🧰 *(v2.9)*

**🔒 Diseño**, en el extremo derecho de la fila de pestañas, desbloquea el Resumen (y, en su propia pestaña, el Control remoto) para
que puedas organizarlo. Cada carga de la página empieza bloqueada, para que nada se mueva por error, y al salir de la página se
vuelve a bloquear.

- Arrastra una sección por su asa **⠿**. El marcador indica dónde quedará:
  - una **línea azul a lo ancho de la fila** — *Nueva fila*: obtiene una fila propia en ese lugar;
  - una **línea naranja sobre una sección** — *Misma columna*: se apila en la columna de esa sección, encima o debajo de ella;
  - un **contorno naranja** con una línea en un lado — *Al lado*: una nueva columna junto a ella, en ese lado (hasta tres
    columnas por fila).
- Arrastra el **borde entre dos columnas** para fijar sus anchos, y el **borde inferior** de una sección para fijar su altura
  (haz doble clic en ese borde para deshacerlo).
- **Los elementos de la barra de estado** *(v2.9.2)*: con el diseño desbloqueado, la barra de estado del mapa muestra cada elemento como una
  etiqueta — tócala para mostrarlo (✓) u ocultarlo (+): GPS / RTK, Batería, WiFi, 4G, Estado, Progreso del corte, Posición, Último corte terminado.
  El Control remoto guarda su propia elección para sus vistas de cámara; un móvil y un ordenador guardan cada uno la suya.
- El diseño se guarda en el Toolkit, así que todos los navegadores muestran la misma página. Un móvil muestra una sola columna,
  en el mismo orden; en horizontal aprovecha todo su ancho.
- **Restablecer diseño** (visible mientras está desbloqueado) devuelve la página a como venía de serie.

**En un móvil** *(v2.9.2)*, en vertical u horizontal, la cabecera y las pestañas están en el menú **☰** de la esquina superior
derecha — el selector de robot y su conexión, las pestañas, 🔒 Diseño, los botones de ayuda y de cuenta, y el enlace de
esta red — así la página empieza arriba del todo.

## Barra de estado 🧰

Una barra compacta en la parte superior, que también se superpone a la cámara a pantalla completa y al mapa:

- **Marcador de precisión RTK** — verde = Fijo (precisión centimétrica), naranja = Flotante (aproximada), rojo = sin posición — con el valor en vivo, p. ej. ±0,02 m. El color es el veredicto del Toolkit a partir de dos lecturas, el indicador de posicionamiento del robot y el estado reciente del propio receptor RTK; cuando discrepan, el texto al pasar el ratón por el pin dice cuál decidió.
- Indicador de **batería** y porcentaje.
- La palabra de **estado** — Cortando, En pausa, Volviendo a la estación, Cargando, Error, etc.
- Iconos de **WiFi** y **4G** — qué enlace está usando realmente el robot.

- **% de progreso** del corte actual.
- **📡 tasa del enlace** — bits por segundo en directo en el enlace de radio RTK.

## Panel 🧰

Las tarjetas **sobre el mapa** muestran lo mismo al completo: **Batería**, **Estado**, **GPS / RTK**,
**WiFi / 4G** (primero la línea de WiFi y debajo la de 4G), **Posición**, **Progreso del corte** y **Último corte
terminado**. Junto al título Panel hay tres botones: el botón redondo de **luz** 💡 — el mismo que el de
la cámara (iluminado = encendida, oscuro = apagada, discontinuo = el robot aún no ha informado de su luz); tócalo para cambiar
la luz, y consulta la **[pestaña Control remoto](Remote-Tab-es)** para ver cómo el Toolkit lo confirma con el robot —, la
📷 **cámara**, que abre la ventana de cámara en directo de este robot (también en modo flota: solo este robot, nunca
la cuadrícula), y 🎯 **centrar**, que lleva el mapa hasta este robot. En modo flota cada fila tiene sus propios tres botones.

- **▾ / ▸ despliega o pliega** el panel. Desplegado muestra todas las tarjetas; plegado muestra solo las
  tarjetas que has conservado, como una tira compacta con un contador — o solo la línea del título cuando no conservas ninguna.
- **Toca una tarjeta para conservarla.** Con el panel desplegado, un toque conserva la tarjeta para la vista plegada y le pone un
  borde verde; vuelve a tocar para soltarla. Sin casillas. Batería, Estado y GPS / RTK vienen conservadas de
  serie; si las sueltas todas, ninguna vuelve por sí sola.
- **Qué se recuerda dónde.** Abierto o cerrado es una elección de visualización, así que se guarda en este dispositivo —
  abierto en un ordenador, plegado en un móvil hasta que decidas otra cosa. Las tarjetas conservadas se guardan para
  ese robot en el servidor, así que todos los navegadores y móviles muestran la misma tira.
- **En modo flota** el panel es un árbol: una fila por robot, cada una con su propio ▾ / ▸, color de
  borde, luz 💡 y tarjetas. El botón Panel pliega todo el árbol a una sola línea (cuántos
  robots); el botón de una fila pliega ese robot a sus tarjetas conservadas.
- **Las tarjetas llenan el ancho** *(v2.9)*, y una tarjeta con más que decir recibe más espacio.
- **Mínimo** *(v2.9)*, el interruptor de la cabecera del panel, muestra solo el título y el valor de cada tarjeta, en una línea cuando caben; los detalles
  de una tarjeta están en su texto emergente. Los móviles empiezan en Mínimo, y el móvil y el ordenador conservan cada uno su propia elección.

Si la conexión con la nube de Lymow no va bien, la cabecera lo dice con claridad —
«reconectando…», o «otra aplicación está usando esta cuenta» cuando otra cosa ha ocupado la
única conexión que tu cuenta tiene permitida (consulta **[Solución de problemas](Troubleshooting-es)**).

## El mapa 🧰

Tus zonas RTK reales, dibujadas sobre imágenes de satélite o de callejero.

- **Satélite** y **Mapa de calles** se activan por separado. Desactiva **los dos** para ocultar el
  fondo por completo y ver solo tus zonas — totalmente sin conexión, y mucho más limpio con una
  conexión lenta. La misma elección se aplica al minimapa de las vistas de cámara.
- **🔓 Desbloquear imágenes** / **🔒 Bloquear imágenes** — las fotos de satélite suelen estar desplazadas un metro o dos. Desbloquea,
  **arrastra la foto** hasta que encaje con tus zonas reales y vuelve a bloquearla. **Tus zonas
  nunca se mueven — solo la imagen de fondo**. La alineación es **un solo ajuste por ubicación y
  proveedor de imágenes**: todos los robots de ese jardín, todos los navegadores, los minimapas de la cámara y el enlace del teléfono usan
  la misma (un robot sin ubicación asignada comparte una alineación para toda la cuenta). Con
  **dos o más bases RTK**, cada base tiene su propia alineación *(v2.8.0)* — consulta
  **[Múltiples bases RTK](RTK-and-Link-Heat-Maps-es)**; la etiqueta junto al candado indica entonces para qué base está
  alineada.
- El robot, la estación y la base RTK se dibujan a **tamaño real** (el robot mide 56 cm
  de ancho) y conservan su tamaño correcto al hacer zoom. El robot se desliza suavemente entre actualizaciones de GPS
  en lugar de dar saltos.
- **📷 Icono de cámara** (arriba a la derecha) abre la vista en directo sin salir del mapa. La cámara ya no es solo de visualización: **Iniciar corte / Pausar / Reanudar**, **Estación** (que se convierte en **⚠ Borrar error** cuando hay un error) y **Cancelar tarea** están justo sobre la imagen, así que puedes actuar sobre lo que ves — borrar un error, enviar a la estación, cancelar — sin cerrar la cámara. Un banner te avisa si el robot se ha detenido por un error. Un interruptor **Mantener la cámara encendida** (en la ventana emergente y en su pantalla completa) mantiene la vista en directo funcionando cuando haces clic en otra ventana o la minimizas, en lugar de detenerse para ahorrar datos — solo afecta a esta cámara, nunca al control remoto, y en 4G sigue usando datos móviles mientras la ventana está oculta.
- **🎯 Centrar en el robot** (justo debajo del icono de cámara) lleva el mapa hasta el robot y hace zoom
  sobre él — para cuando te has desplazado mirando toda la finca, o estás ampliando una zona
  y no encuentras la máquina. En el modo flota, con varios robots en el mismo mapa, abre un selector para que elijas en qué robot centrar; un robot que aún no ha informado de una posición en vivo se muestra, pero en gris. Solo mueve el mapa: el robot no se toca, y tus capas y la
  alineación de imágenes se quedan como estaban. Solo **acerca** el zoom, así que tocarlo cuando ya estás
  cerca vuelve a centrar sin alejarte de golpe, y después no sigue al robot.

### Los ajustes del mapa se pliegan

Todos los controles del mapa están en un único recuadro **Ajustes del mapa** sobre el mapa — el fondo y las
imágenes (Satélite, Mapa de calles, proveedor, bloqueo de imágenes, mapas adicionales, recargar) y las capas
(Cortado, Mapa de calor de precisión, Mapa de calor del enlace, Frescura, Marcar en error). Se pliega a su línea de título con el ▸
que hay junto a su nombre. Plegarlo oculta los controles, no la pintura: una capa que activaste sigue en el
mapa. *(v2.9.2)* Abierto o cerrado se guarda para todos los móviles o para todos los ordenadores, así que todos tus móviles muestran lo mismo;
de serie, cerrado en un móvil. En pantalla completa el mapa ocupa toda la pantalla y estos interruptores quedan debajo de la barra de estado.

### Capas del mapa

### El selector de robot

El desplegable de arriba elige qué robot está controlando el Toolkit — todas las pestañas lo siguen. La
palabra que va tras el nombre es la disponibilidad de ese robot. Desde la **v1.48.2** se vuelve a comprobar mientras usas el
Toolkit, y mientras estás conectado sale de los datos que realmente llegan de ese robot; antes
se leía una vez al arrancar y nunca más, así que un robot que estuviera dormido en ese momento podía
mostrar **(sin conexión)** todo el tiempo que el Toolkit estuviera abierto, con sus datos en directo en pantalla. Si el estado
no se puede confirmar, se muestra solo el nombre en lugar de una palabra que no se puede garantizar.

Una fila de interruptores controla lo que se pinta encima. Cada uno recuerda si lo dejaste activado.

| Capa | Qué muestra |
|---|---|
| **Cortado** | El área realmente cortada, tal como la informa el propio robot — incluidos los parches que se ha saltado |
| **🛰 Mapa de calor de precisión** | Cómo de buena es la posición GPS/RTK en cada punto de tu finca |
| **📡 Mapa de calor del enlace** | Cómo de sano está el enlace de radio entre la base RTK y el robot en cada punto |
| **Frescura** | Cada zona coloreada según el tiempo transcurrido desde su último corte completo |
| **📍 Marcar en error** | Coloca un marcador allí donde un robot encontró un código de fallo que elegiste — en toda la flota |

El **Mapa de calor de precisión** y el **Mapa de calor del enlace** tienen su propia página:
**[Mapas de calor de RTK y del enlace](RTK-and-Link-Heat-Maps-es)**. La **Frescura** se explica en
**[Calendario y programación](Calendar-and-Scheduling-es)**.

### La capa Cortado en detalle

Es la que te muestra **franjas sin cortar y solapamientos**.

- Pinta **el terreno que el robot informa haber cortado** — no una suposición, ni un rastro fino de
  puntos muestreados. Usa el propio registro del área cortada del robot, lo mismo que dibuja la aplicación de
  Lymow, y eso incluye los **parches sin cortar que quedan dentro de una zona**, que se ven a través
  para que sepas exactamente qué se ha saltado.
- **Se mantiene al día mientras el corte sigue en marcha**, así que puedes ver cómo se va llenando el césped en lugar de
  esperar a que termine el corte.
- Solo donde el robot corta de verdad (dentro de tus zonas), en **azul** donde atraviesa un
  pasillo, y **nunca** dentro de las zonas prohibidas ni por terreno abierto.
- **La pintura muestra únicamente lo que tu robot ha informado haber cortado.** Hasta la v1.48.1 una zona se rellenaba
  entera en cuanto el robot decía que la había terminado — lo que cubría terreno al que el robot nunca llegó:
  alrededor de obstáculos, franjas que se saltó, esquinas en las que no pudo entrar. Desde la **v1.48.2** ese
  relleno de zona completa ha desaparecido, así que una zona terminada puede mostrar huecos reales. Es a propósito: un hueco en el
  mapa es un hueco en el césped. Se aplica por igual a los cortes normales y a los cortes cruzados.
- Muestra la **sesión de corte actual**, y sobrevive a pausas y a recargas a mitad del corte.
- **Desde la v1.47 un corte nuevo borra la pintura solo de las zonas que ese corte va a cortar realmente** —
  tanto si viene del Toolkit, de la aplicación oficial o de una programación. Corta el jardín delantero y el de atrás
  se queda exactamente como lo dejaste. Antes de la v1.47, cualquier corte borraba todo el mapa de ese robot.
- **La pasada cruzada de un corte cruzado se pinta con su propio color** (naranja por defecto), encima de la
  primera pasada, de modo que una franja a la que aún no ha llegado sigue apareciendo como cortada debajo y destaca.
  El color y su transparencia se ajustan junto a la casilla **Corte cruzado** — consulta
  [Ajustes de corte](Cutting-Settings-Explained-es). Ambos colores permanecen en el mapa tras el corte,
  incluso después de cancelar y volver a la estación.
- La **muestra de color** junto al interruptor es el cuadradito en directo con el color de pintura que has elegido;
  haz clic para cambiarlo. Tu elección se guarda para todos los navegadores.
- El **botón 🗑️** borra la pintura a mano. Ese borrado es **permanente** — no
  reaparecerá más tarde, y sobrevive a los reinicios — hasta que vuelvas a cortar.
- Desactivar el interruptor **solo oculta** la pintura. La grabación continúa en segundo plano.
- Se guarda **por robot**, y sobrevive a desplazamientos, zoom, reconexiones, reinicios de la aplicación y cambios de
  robot.

**Cortes iniciados desde la aplicación oficial de Lymow.** Cuando un corte se inicia desde la aplicación oficial — o por una
programación configurada en ella — el robot nunca le dice al Toolkit qué zonas cubrirá ese corte; solo
informa de las zonas a medida que las termina. Los cortes iniciados desde el Toolkit no se ven afectados. En la práctica: si un
corte iniciado desde la aplicación se cancela a medias, el Toolkit no puede saber a qué zona pertenece esa pintura parcial,
así que se borra cuando empieza el siguiente corte en lugar de conservarse. Las zonas que se terminan se registran
correctamente en cualquier caso.

### Marcar en error en detalle 🧰

El interruptor **📍 Marcar en error** coloca un **marcador de color, tocable, en el mapa en el punto exacto donde un robot encontró un fallo** — así puedes ir directamente al punto problemático de tu césped en lugar de adivinar dónde se produjo un error.

- Abre su **⚙️** y elige los **códigos de error o de aviso** que te interesen (por ejemplo *E#44 — Parachoques bloqueado*). La lista es el mismo catálogo de errores que informa el robot, por lo que nunca se desvía. Pulsa **＋** para añadir un código, **✕** para quitar uno y, a continuación, **Guardar**.
- Los códigos y el color del marcador son **globales: se aplican a todos los robots**. Esto es el Modo flota: los fallos de cada robot aparecen **en directo** en el único mapa compartido, y cada marcador está **etiquetado con el robot** que lo generó (pasa el cursor por encima de un marcador, o tócalo, para ver cuál es), de modo que los marcadores superpuestos nunca resultan ambiguos.
- Cada fallo se marca **donde estaba el robot** cuando ocurrió — la misma posición que su icono en el mapa *(v2.9)*. Cuando
  ese momento no traía ninguna posición, el marcador usa la **última posición conocida** del robot y se señala como **aproximado**
  (un contorno discontinuo y una `~` en la etiqueta). Nunca inventa una posición.
- **Se marca cada aparición** *(v2.9)*. El mismo código en el mismo punto se agrupa en un solo marcador (**E16 ×3**, con cada vez en
  su ventana emergente); otro punto recibe su propio marcador.
- Los fallos se marcan desde el momento en que **activas la capa**; no hay marcado retroactivo de fallos anteriores. Los marcadores
  **se mantienen tras recargas y reinicios**, también para los robots que no están conectados.
- En el modo flota con dos o más bases RTK, los marcadores se mueven con las zonas de su robot. Un mapa sin posición GPS dice por
  qué no puede marcar, y si la fuente de fallos falla, lo indica.
- Un único **color de marcador** para todos los fallos, configurado en el ⚙️ como los demás colores del mapa, y guardado entre navegadores. Toca un marcador para ver el robot, el código, la hora y la posición exacta.

### El mapa recuerda dónde lo dejaste *(v1.47)*

Tu desplazamiento y zoom se guardan **por robot**, así que al abrir el Toolkit vuelves a donde estabas
en lugar de saltar a la vista de todo el jardín. El **botón 🔄️**, justo debajo del botón de pantalla
completa, restablece la vista a todo el jardín.

### Vista previa del ángulo de corte ✔️

Cuando seleccionas varias zonas a la vez, las vistas previas del ángulo de corte y del corte cruzado dibujan **el
ángulo propio de cada zona** en lugar de forzar un mismo ángulo para todas — así que una vista previa
en damero de varias zonas es realmente exacta.

### Seleccionar zonas para cortar ✅

Toca las zonas en el mapa para seleccionarlas.

- **Sin límites artificiales.** El Toolkit te deja seleccionar y cortar **cualquier** zona — incluidas zonas
  repartidas en más de un mapa, y zonas que acabas de fusionar en la aplicación oficial y que aún no tienen
  nombre. No atenúa ni bloquea zonas por «inaccesibles». Una zona se puede cortar siempre que
  el **robot** la tenga habilitada, que es la misma regla que usa la aplicación oficial. Si el robot
  de verdad no puede llegar a un sitio, *él* informa «Zona inaccesible» — esa decisión es del
  firmware de Lymow, no del Toolkit.
- **Renombrar una zona — sin Bluetooth.** Selecciona una zona y pulsa **Renombrar zona**. El nombre nuevo
  llega al robot por la nube (el mismo canal que usa la aplicación oficial), y el Toolkit
  **vuelve a leer el mapa** para confirmar que se ha aplicado antes de dar por hecho. Muy útil para nombrar una zona
  recién fusionada. El nuevo nombre también aparece en la aplicación oficial.

Más: **[Mapas, zonas y copias de seguridad](Maps-Zones-and-Backups-es)**.

## Barra de control flotante 🧰 — esto mueve el robot de verdad

Tres botones grandes fijados en la parte inferior de la pantalla, para que no se muevan mientras te desplazas:

- **Iniciar corte / Pausar / Reanudar** — un único botón que sigue el estado del robot. Si un corte **se interrumpió
  a medias** — volvió a cargar, o su propio retorno por error lo llevó a casa — aquí pone
  **Reanudar**, no Iniciar corte, porque la tarea no ha terminado. (Iniciar corte ahí empezaría un
  corte totalmente nuevo y tiraría el resto del corte pendiente.) Mientras el robot está **conduciendo hacia la estación**
  la única opción es **Pausar**.
- **🏠 Estación** — lo manda a casa, ofreciendo *Estación: recargar y reanudar* o *Volver y cancelar: ir a casa y abandonar*. Se
  convierte automáticamente en **⚠ Borrar error** cuando el robot tiene un error, para que puedas borrarlo
  desde el mismo sitio.
- **Cancelar tarea** — detiene el corte donde está, sin volver a la estación. Sigue disponible para un
  corte sin terminar que está en la estación, para que puedas descartarlo en vez de reanudarlo.

Un corte sin terminar también aparece como **Corte en espera** con lo que ha avanzado, en lugar del resultado
del corte anterior.

**Las alertas de esta página son solo para errores** — errores y avisos del robot, y los intentos del
Toolkit de borrarlos y reanudar. Los eventos rutinarios (corte iniciado, acoplado, ajustes escritos) van
al **[Registro de eventos](Advanced-Data-Tab-es)** sin interrumpirte.

Cada acción importante (Iniciar, Cancelar, Estación) pide antes una confirmación rápida, y las
confirmaciones aparecen en el **centro de la pantalla** para que nada pueda taparlas.

## Ajustes del robot — junto al mapa ✂️

Los cuatro ajustes con los que se corta cada vez están en su propia columna **a la derecha del mapa** en una
pantalla ancha (debajo en un móvil): **Altura de corte**, **Velocidad de las cuchillas** (Eco / Estándar / Potencia / Turbo
como cuatro botones), **Velocidad de corte** y **Separación entre pasadas**. **Guardar** pregunta **Zonas seleccionadas** o **Todas las zonas**
cuando hay zonas seleccionadas; sin nada seleccionado guarda en todas las zonas *(v2.10.3)*. Vuelve a leer los valores del
robot antes de decir que se han aplicado. Mientras se muestra la vista **Tabla** de Ajustes de corte *(v2.14.5)*, esta columna
se oculta — sus cuatro ajustes son las primeras columnas de la tabla — y el mapa y la tabla ocupan todo el ancho; durante
un corte solo queda **Solo este corte**. Vuelve cuando cambias a Formulario o cierras el panel.

### Solo este corte *(v2.13.1)* ✅

Mientras hay un corte en marcha, un panel **Solo este corte** aparece en la parte superior de Ajustes del robot: **Altura de corte**, **Velocidad de las cuchillas**
y **Velocidad de corte** para el corte que se está ejecutando — todas sus zonas — sin tocar los ajustes de zona que tienes guardados. Son
los ajustes de «tarea en curso» de la aplicación oficial. Pulsa **Aplicar a este corte**: si el robot está cortando, el Toolkit
**lo pausa, hace el cambio y lo reanuda**; si ya está en pausa, el cambio se aplica y **sigue en pausa** hasta que
lo reanudes cuando estés listo. El panel dice si el robot **aceptó o rechazó** el cambio — decide el robot,
el Toolkit nunca se limita a decir «enviado». Un robot detenido por un error debe borrarse primero.

## Ajustes de corte ✂️

El recuadro **Corte y programación** — bajo el mapa en una pantalla ancha, después de Ajustes del robot en un móvil —
contiene el botón **Parámetros de corte**, **Programar un corte**, **Multipasada (recuperación)** y **Ajustar el desplazamiento
del ángulo de corte**. Parámetros de corte abre todo lo demás sobre *cómo* corta, en cuatro grupos que se pliegan
o se despliegan con el ▸ junto a su nombre — **Patrón de corte** (patrón, ángulo,
orden de corte, vista previa en vivo de las franjas), **Obstáculos**, **Perímetro** (vueltas del borde y dirección) y
**Ajustes de pasillos**. Cada grupo recuerda si lo dejaste abierto o cerrado, en este dispositivo. Un
solo botón **Guardar** conserva lo que cambiaste, y el robot lo usa desde el siguiente corte.

**Formulario o Tabla** *(v2.13)*: el conmutador de la parte superior de Ajustes de corte. **Formulario** es el panel descrito arriba.
**Tabla** muestra cada zona como una fila y cada ajuste de corte como una columna, con una fila **Todas las zonas** arriba, para
que compares zonas y cambies varias a la vez — pulsa Guardar y cada celda cambiada va a su zona, y un cambio en
la fila Todas las zonas, a todas las zonas. El valor propio de una zona se marca en verde, una celda sin guardar en naranja (un contador junto al
conmutador dice cuántas), y el ángulo de corte cruzado solo aparece en una fila con Damero. Toca el nombre de una columna (en un móvil, el nombre de
un ajuste) para **ordenar** las zonas por él, y vuelve a tocarlo para invertir el orden *(v2.14.5)*; o arrastra una zona por su tirador **⇅** para
ponerla donde quieras. El orden se recuerda para todos los navegadores y móviles y no cambia el orden en que
corta el robot. Pasa el ratón o toca el nombre de una zona para ver **sus líneas de corte** con el ángulo que muestra la tabla; mientras cambias su Ángulo
de franja, Patrón o Ángulo de corte cruzado, la imagen se coloca junto a la casilla y sigue lo que escribes — en un móvil, encima del
teclado *(v2.14.5)*. En un móvil la cuadrícula se gira de lado con los nombres de los ajustes fijos; en Modo flota cada
robot tiene su propia tabla. La elección se recuerda.

Hay una regla que decide si un ajuste se guarda en zonas concretas o en todo, y
conviene entenderla antes de cambiar nada:

👉 **[Ajustes de corte explicados](Cutting-Settings-Explained-es)**

## Corte multipasada (recuperación) ⧉ 🧰

Para hierba alta o descuidada: corta las zonas seleccionadas **varias veces en una sola ejecución**, cada pasada a
**su propia altura de corte**, para bajar la hierba poco a poco en lugar de arrasarla.

- Activa **⧉ Multipasada (recuperación)** bajo los controles del mapa.
- Arrastra **Número de pasadas** (1–9) — aparecen tantas barras de altura de corte como pasadas, una por cada una.
- Si quieres, marca **Cortar cada pasada con un ángulo distinto** para un acabado cruzado más limpio.
- **Perímetro (borde)** controla cuándo se corta el borde: **Cada pasada (recomendado)** (por defecto),
  **Solo la primera pasada** o **Solo la última pasada**.
- Cada pasada puede llevar también su propia **separación entre pasadas**, **velocidad de corte**, **velocidad de las cuchillas** y
  **patrón** — no solo la altura. Cada pasada se configura en el robot y se confirma antes de que empiece a
  cortar, y si una pasada no se puede configurar, la ejecución **se detiene y te dice qué ajuste ha fallado**
  en lugar de cortarla con los ajustes de la pasada anterior.
- Pulsa **Iniciar corte**. Se ejecuta **en tu ordenador** — puedes cerrar la página. La tarjeta de progreso
  muestra **Pasada X/N** y el porcentaje total.
- **No vuelve a casa entre pasadas.** El robot normalmente regresa a la estación en cuanto termina un
  corte; entre pasadas ese viaje no corta nada, así que el Toolkit retoma la siguiente pasada desde donde
  está el robot. Si la batería está realmente baja, se le permite ir a cargar como de costumbre.
- Tu altura de corte y tu ángulo guardados se **restauran automáticamente** cuando la ejecución termina o se
  cancela.
- **Horario de No molestar** *(v2.13)*: si empieza a mitad de ejecución, la tarea propia del robot se deja en paz (el robot aparca
  durante ese horario), la siguiente pasada espera a que termine y, si el robot no ha continuado por su cuenta unos minutos
  después de terminar, el Toolkit lo envía de nuevo a acabar. El Registro de eventos dice cuándo empezó el horario.

## Usar varios mapas 🧩 🧰

Superpón las zonas de otro mapa guardado sobre el actual, toca zonas de **ambos** mapas en el
orden que quieras y córtalas todas en una sola ejecución. Los dos mapas deben usar la misma estación y la misma base RTK para
que coincidan. La aplicación oficial no puede cortar entre mapas en absoluto.
Consulta **[Mapas, zonas y copias de seguridad](Maps-Zones-and-Backups-es)**.

## Seguridad con varios robots 🔒 🧰

Si tienes más de un robot, el mapa de cada uno se mantiene aislado. Al cambiar de robot se muestra
**«Cargando el mapa actual de este robot…»** hasta que haya llegado el mapa en directo de ese robot, de modo que un
comando nunca se puede enviar contra el mapa de otro robot — algo que podría hacer que un robot perdiera su
posición.

## Finalización, historial y notificaciones 🧰

- **Finalización exacta.** Cuando termina un corte, el Toolkit lee el **propio informe de fin de tarea**
  del robot — así obtienes el porcentaje exacto de finalización y si **se completó** o se
  **canceló**, no una estimación. Cada corte terminado (porcentaje, área, duración) se guarda en
  tu historial.
- **Notificaciones** en el momento en que el robot empieza a cortar, se pausa, se reanuda, vuelve a la
  estación o empieza a cargar — además de las propias alertas del robot, como lluvia detectada → volviendo a la
  estación, problemas de carga y firmware nuevo disponible.

## Diagnóstico en directo 🧰

Debajo del mapa: **estado de motores y cuchillas** (sobrecalentamiento, atasco/resistencia, sobrecorriente, atascado,
elevación/inclinación) en lenguaje claro, además de lecturas de **RTK/GPS** y de **red/datos móviles**. El conjunto completo
está en **[Datos avanzados](Advanced-Data-Tab-es)**.
