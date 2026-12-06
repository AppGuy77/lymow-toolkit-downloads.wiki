🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt) · [🇨🇳 简体中文](Fleet-Mode-zh) · [🇵🇱 Polski](Fleet-Mode-pl) · [🇭🇷 Hrvatski](Fleet-Mode-hr) · [🇸🇮 Slovenščina](Fleet-Mode-sl) · [🇳🇴 Norsk bokmål](Fleet-Mode-nb) · [🇲🇾 Bahasa Melayu](Fleet-Mode-ms) · [🇮🇳 தமிழ்](Fleet-Mode-ta)

# Modo flota

El modo flota maneja **dos o más robots como uno solo**. Es la razón de ser de la v2. Todo lo de aquí necesita el interruptor 🚜 de la cabecera, que solo aparece cuando tu cuenta Lymow tiene más de un robot.

## El interruptor

🚜 en la cabecera. **Activado:** cada robot de la ubicación elegida se muestra en un solo mapa y los controles de corte actúan sobre la flota. **Desactivado:** el Toolkit de un solo robot tal como antes, con el selector de robot en la cabecera. La elección se recuerda en el servidor: sobrevive a reinicios, otros navegadores y actualizaciones.

## Ubicaciones

**Ajustes → Ubicaciones.** Crea sitios con nombre ("Casa", "Alquiler") y asigna cada robot a uno. En modo flota el selector de robot de la cabecera pasa a ser un **selector de ubicación**: el mapa, las cámaras, los selectores de flota y cada selector de robot muestran solo los robots de esa ubicación. "Todas las ubicaciones" muestra todos. Un robot sin asignar solo aparece en "Todas las ubicaciones".

**Ajustes → Zona horaria → Zonas horarias de las ubicaciones:** cada ubicación puede tener su propia zona. Los cortes programados, la luz nocturna y los horarios de la app oficial de los robots de ese sitio se rigen por ella. Deja una ubicación en "Zona horaria del Toolkit" para usar la zona de arriba; sin ubicaciones, esa única zona cubre a todos.

## El mapa de flota

Las zonas de cada robot en un solo mapa, el contorno de cada uno en su **propio color**, más su posición en directo mientras corta o su base cuando está parado. El mapa se ajusta a la ubicación al abrirse. Las capas que actives — área cortada, frescura, calor de precisión, calor de enlace — se dibujan para cada robot. Área cortada y frescura vienen del historial en la nube de cada uno, así que toda instalación muestra la misma imagen.

**Colores de robot:** el punto junto al nombre de un robot en el resumen es un selector de color. Un color que ya usa otro robot se rechaza. El color se guarda en el servidor y se usa en el mapa, la leyenda, el calendario y la cuadrícula de cámaras.

**La píldora de estado** sobre el mapa cuenta la flota: "1 Cortando · 1 Cargando · 0 En pausa", más En espera, Volviendo a la base, Fallo o Mando cuando algún robot está en ese estado.

## Controles de corte en modo flota

La barra flotante se queda. Lo que cambia es adónde va un comando:

- **Iniciar corte:** el botón Iniciar corte está siempre en la barra, incluso mientras otro robot está fuera cortando o en pausa, para que puedas sacar los robots de uno en uno. Elige zonas en el mapa de flota — de cualquier robot — y cada zona se envía al robot al que pertenece. Sin elegir nada = tú eliges qué robots cortan todas sus zonas. En ambos casos el selector solo ofrece los robots que pueden empezar ahora — uno que ya está cortando, yendo a la estación o con un corte sin terminar por reanudar no aparece en la lista.
- **Quién corta qué** *(v2.15.0)*: cuando las zonas elegidas están en el mapa de más de un robot, Iniciar corte abre **Iniciar corte — quién
  corta qué**: una fila por cada parte del césped con el robot que la corta (su propio robot si está libre; no se puede elegir
  un robot ocupado) y **Después**, una **segunda pasada** opcional con otro robot sobre el mismo terreno — por ejemplo, primero un Lymow One
  y después un Lymow One Plus. La segunda pasada empieza en cuanto el primer robot informa de que ha terminado esa zona; espera
  mientras ese robot esté ocupado o en su horario de No molestar, y se descarta, con una línea en el registro de eventos, si el primer
  corte termina sin completar la zona o pasado un día.
- **Pausa, Reanudar, Estación, Cancelar tarea, Borrar fallo:** se abre un selector con **solo los robots a los que la acción se aplica ahora** — los que cortan para Pausa, los pausados para Reanudar, los con fallo para Borrar fallo. Toca para elegir y confirma. Un robot en pausa siempre tiene un botón **Reanudar**, en cada página, incluso mientras otro corta.
- A un robot cargando con un **corte sin terminar** se le ofrece **Reanudar**, nunca Iniciar corte (Iniciar tiraría el resto del corte). Estación se oculta mientras un robot vuelve, carga o está cargado.
- **Multipasada** en modo flota: elige zonas, fija las pasadas, Iniciar — cada robot ejecuta su propia multipasada con sus zonas.

Cada comando que envía la flota queda en el registro de eventos de ese robot: "🧹 «Borrar error» enviado — por el selector de flota".

## Pestañas por robot

En el modo flota, **Control remoto**, **Datos avanzados** y **Ajustes** reciben arriba un selector de **Robot** con los robots de la ubicación elegida. Elige uno y toda la pestaña se recarga para él: Control remoto reconecta su socket y su cámara, Datos avanzados recarga cada registro y panel, Ajustes recarga sus secciones por robot (Avisos y errores, Recargar y reanudar, Opciones de corte, Mapas). Cambiar la ubicación en la cabecera vuelve a rellenar los selectores y pasa cada pestaña a un robot de esa ubicación.

## El calendario

El calendario lista las zonas de todos los robots. Elige zonas de cualquiera — cada uno hace las suyas — o programa "todas las zonas" para cada robot de la ubicación. La programación se guarda por robot (una copia cada uno, enlazadas), así que Activar / desactivar, ▶ Ahora, Omitir y Eliminar actúan sobre la copia de cada uno. Las selecciones multimapa también se agrupan por robot.

## Cámaras

- **Selector de cámara:** la cámara del mapa tiene un desplegable de robots — apúntala a cualquiera.
- **Cuadrícula de cámaras:** 📷 en el mapa en modo flota abre la cámara de cada robot a la vez. Toca una imagen para ver solo esa cámara a pantalla completa (las demás señales se detienen); ⊞ Cuadrícula la devuelve y las reinicia. Cada tarjeta tiene su propio enlace **Auto / WiFi / 4G** (un ajuste por robot, compartido con la pestaña Control remoto y la cámara de Resumen, guardado en el servidor), una **✕** roja para quitar una señal, un interruptor **Mantener** (esa cámara sigue en directo con la página en segundo plano; las demás se detienen y se reinician cuando vuelves), el botón de la luz, la píldora de telemetría y los botones de tarea del robot.
- **Fuera de casa** (el enlace para fuera de casa, Nabu Casa) cada tarjeta usa el relé del Toolkit de inmediato en vez de intentar un
  enlace directo que no puede cruzar el túnel (v2.1.8) — las imágenes llegan en segundos, no al cabo de medio minuto.
- **Teléfonos:** la cuadrícula es una columna en vertical y dos en horizontal; desliza para el resto. La pantalla completa es **solo horizontal**: toca ⛶ en vertical y la imagen se muestra de lado hasta que gires el teléfono; vuelve a vertical y la pantalla completa termina.
- Las señales 4G usan el plan de datos del robot. No hay límite por parte del Toolkit — cada tarjeta decide por sí misma.

## Guardar y enviar los ajustes de corte

En el modo flota, **Guardar** sin nada seleccionado se aplica a **todas las zonas de cada robot del mapa**; con zonas seleccionadas
pregunta **Zonas seleccionadas** o **Todas las zonas**, y los ajustes de cada zona van al robot al que pertenece *(v2.10.3)*.
**Ajustes → Enviar a otros robots** envía los ajustes de corte que se muestran en el Resumen a todas las zonas de los robots que elijas
(todos vienen seleccionados al principio) con un solo botón, **Enviar a todas las zonas**. La escritura en cada robot se lee de vuelta y se
confirma en su registro de eventos. **Iniciar corte** sin nada seleccionado sigue preguntando primero qué robots, para que puedas cortar todas las zonas de
solo uno.

## Avisos y errores (por robot)

**La reanudación automática tras una parada** ahora funciona por sí sola. Un error detiene el robot, el Toolkit espera tu retardo, borra el error y envía Reanudar, hasta **Intentos** veces. En la lista de errores **desactivas un error** (el robot entonces te espera) o le das su propio número de intentos. **Activar la pausa automática de seguridad** solo decide si el Toolkit detiene él mismo el robot cuando aparece un error o resistencia en pleno corte. Cada error se registra con su nombre digan lo que digan los interruptores, junto con lo que hizo el Toolkit.
