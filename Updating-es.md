🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · [🇨🇳 简体中文](Updating-zh) · [🇵🇱 Polski](Updating-pl) · [🇭🇷 Hrvatski](Updating-hr) · [🇸🇮 Slovenščina](Updating-sl) · [🇳🇴 Norsk bokmål](Updating-nb) · [🇲🇾 Bahasa Melayu](Updating-ms) · [🇮🇳 தமிழ்](Updating-ta)

# Actualizar

Desde la **v1.44.0** el Toolkit te avisa cuando hay una versión nueva y, en Windows, macOS y
Linux, puede instalarla por ti. Docker y Home Assistant muestran el aviso y se actualizan
como siempre.

**Tus datos siempre se conservan.** El inicio de sesión, las copias de seguridad del mapa, los ajustes, el historial, los mapas de calor y la
pintura del área cortada sobreviven a todas las actualizaciones en todas las plataformas. Nunca tienes que volver a iniciar sesión ni
rehacer tus programaciones.

Consulta el **[Historial de versiones](Release-History)** para ver qué cambió en cada versión.

## Si vienes de la Beta v2

La v2.7.0 es la última versión del canal beta, que cierra dos semanas después de su publicación. Una instalación de Windows, Linux o macOS
que haya instalado la actualización v2.7.0 sigue por sí sola las versiones oficiales a partir de entonces — no hay nada que hacer. El complemento de Home
Assistant y Docker no pueden cambiar por sí solos: una línea «Pasar al repositorio oficial» bajo la
cabecera se queda hasta que la instalación se ejecute desde el repositorio o la imagen oficial. Consulta [Beta](Beta-es) para los dos pasos.
Tus datos se conservan en cualquier caso.

## El aviso de actualización

Un **⚠️** parpadeante aparece en la cabecera, después de **☕ Donar**, cuando hay una versión nueva disponible.
Haz clic en él para ver qué ha cambiado y luego en **Actualizar ahora** (Windows, macOS, Linux).

Aparece incluso cuando el robot está desconectado o no hay ningún robot conectado *(v2.8.4)*: el Toolkit lo comprueba al abrirse la página,
al volver a conectarse y cuando vuelves a ella (como mucho una vez por hora), además de la programación que elijas en la pestaña
Actualizaciones. Verlo no instala nada — decides tú, o lo hacen las actualizaciones automáticas si las activaste.

Verás que se detiene, se instala y vuelve — la página se recarga sola cuando termina. Tarda
alrededor de un minuto.

**Nunca se actualiza mientras un robot está trabajando.** Si **cualquier** robot de la cuenta está cortando, en pausa,
acoplando o volviendo, la actualización espera a que todos estén acoplados o en reposo — todos los robots desde la v2.8.1,
no solo el que está en pantalla. Una actualización automática que habría coincidido con un corte se aplaza, no se
omite. En Linux y macOS, la actualización instala los paquetes de la nueva versión antes de sustituir ningún archivo
(v2.8.1); si eso falla, se detiene indicando el motivo y la versión anterior sigue funcionando.

## La pestaña Actualizaciones

Desde la **v2.7.1**, Actualizaciones es **su propia pestaña**, junto a Resumen, Control remoto y Ajustes, en lugar de una sección dentro de Ajustes — así es fácil de encontrar. Todo lo que sigue está en esa pestaña.

| Ajuste | Qué hace |
|---|---|
| **Buscar actualizaciones** (desplegable) | Con qué frecuencia mirar: cada 4 o 12 horas, a diario, semanal, mensual — o nunca |
| **Buscar actualizaciones** (botón) | Comprueba ahora mismo, en lugar de esperar a la siguiente comprobación programada |
| **Instalar actualizaciones automáticamente** | Instala a la hora que elijas. **La v2.8.1 lo activa una vez en todas las instalaciones**, con un aviso — desactívalo aquí y se queda desactivado |
| **Instalar a las** | La hora del día para las instalaciones automáticas — elige una en la que el robot esté normalmente acoplado |
| **Versión a la que volver** | Volver a una versión anterior |

**«Instalar a las» usa tu [zona horaria del Toolkit](Settings-Tab-es), no el reloj de la máquina que lo
ejecuta.** Antes de la v1.45.0 usaba el reloj del host, así que «3:00 AM» en un NAS o servidor configurado en UTC significaba
otra cosa completamente distinta. Establece la zona primero.

Solo se ofrecen versiones reales. Las compilaciones de prueba (versiones `-inc`) nunca se anuncian.

## Volver a una versión anterior

**Actualizaciones → Versión a la que volver** instala una versión anterior.

**Solo se puede volver a la v1.44.0 o posteriores.** Las versiones anteriores no llevan actualizador, así que
volver a una de ellas te dejaría sin forma de actualizar de nuevo salvo descargando a mano.
El selector no las ofrecerá.

La lista está vacía hasta que tienes una versión a la que volver — es normal en una instalación nueva, y
la página lo dice en lugar de ocultar la opción.

Ir hacia atrás es más arriesgado que ir hacia delante: una versión más nueva puede leer ajustes antiguos, pero una
versión antigua nunca ha visto nada más nuevo. Vuelve atrás solo si una versión nueva te ha causado
realmente un problema.

## Windows

Usa **Actualizar ahora**, o descarga el **`.msi`** más reciente y ejecútalo. Se instala directamente
encima — cualquier versión sobre cualquier otra — y limpia tras de sí. El servicio se reinicia por sí solo,
y tu icono de la bandeja vuelve.

¿Vienes de una instalación antigua con **`.exe`**? Usa **Actualizar ahora** o ejecuta el `.msi`: se queda con el mismo servicio y
la misma carpeta de instalación y elimina la entrada antigua del `.exe` de Agregar o quitar programas. No hace falta desinstalar antes.

**Espacio en disco.** Hasta la v1.46.1, cada máquina que se hubiera actualizado alguna vez conservaba el último instalador que había usado —
unos **143 MB**, con el registro de instalación — y nada lo eliminaba nunca. Desde la v1.46.2 ambos se
borran una vez aplicada la actualización, y todo lo que ya hubiera quedado en tu máquina se limpia en
el siguiente arranque. Una actualización fallida conserva su instalador y su registro durante una semana para que el fallo se pueda
diagnosticar. El tamaño que se muestra en **Agregar o quitar programas** ahora también es correcto; antes se informaba
bastante por encima de lo que realmente está instalado.

## macOS

Usa **Actualizar ahora**. Para actualizar a mano, descarga la versión `lymow-mac` más reciente y ejecuta:

```bash
sudo bash install.sh
```

`sudo` es obligatorio desde la v1.44.0 — consulta **[Instalar en macOS](Install-macOS-es)** para saber por qué.

## Linux / Ubuntu / Raspberry Pi

Usa **Actualizar ahora**, o descarga la versión `lymow-ubuntu` más reciente, descomprímela y vuelve a ejecutar:

```bash
sudo bash install.sh
```

Es idempotente — reutiliza tu inicio de sesión y tus copias de seguridad, actualiza la aplicación y reinicia el servicio.

## Docker

El Toolkit muestra el aviso, pero un contenedor no puede sustituirse a sí mismo — eso necesitaría acceso al
socket de Docker, que es root en el host. **Para las actualizaciones automáticas**, la pestaña Actualizaciones tiene
**Activar las actualizaciones automáticas**, con pasos numerados y botones Copiar *(v2.8.1)*: un bloque de compose para el
fork mantenido de Watchtower (`nickfedor/watchtower`) que actualiza solo el contenedor `lymow-toolkit` a las 3:00 de la madrugada
en tu zona horaria. Si no, actualízalo de la forma habitual:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

`docker image prune -f` elimina las imágenes de las versiones anteriores que ya nada usa — de lo contrario, muchas instalaciones de Docker
conservan todas las versiones antiguas. El registro del propio contenedor está limitado a 3 × 10 MB por los archivos compose *(v2.8.3)*.

### Actualizar desde una versión anterior a la v1.44.0 — hazlo una sola vez

Las instalaciones antiguas **construyen la imagen en tu propia máquina** en lugar de descargar una ya construida, así que
`docker compose pull` no hace nada en ellas y cada actualización se reconstruye desde cero.

Sustituye tu `docker-compose.yml` por el que viene en la nueva descarga `lymow-docker`, o cambia tú mismo la
línea de build:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

Luego `docker compose pull && docker compose up -d`. A partir de entonces las actualizaciones son una descarga.
Tu `./data` — inicio de sesión, ajustes, copias de seguridad del mapa — no se toca.

**Para actualizar automáticamente**, ejecuta [Watchtower](https://hub.docker.com/r/nickfedor/watchtower) (la bifurcación mantenida que usa la pestaña Actualizaciones) junto a él:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

Tu carpeta `./data` no se toca en ningún caso.

## Home Assistant

Home Assistant muestra un botón **Actualizar** en la página del complemento cuando hay una versión nueva. Haz clic
en él — ese es todo el proceso.

**Para actualizar automáticamente**, activa **Actualización automática** en esa misma página del complemento. **Watchdog**,
justo al lado, reinicia el complemento si alguna vez se detiene — merece la pena tenerlo activado para un robot que se está vigilando.
**La v2.8.1 activa ambos una vez** para el complemento (Home Assistant lo confirma), y la pestaña Actualizaciones del Toolkit
muestra ambos interruptores.

Las actualizaciones de los complementos son cosa de Supervisor, que ya sabe hacerlas de forma segura, así que el Toolkit
no intenta hacerlo por su cuenta.

## ¿Cómo sé qué versión tengo?

Se muestra en la cabecera del panel. Si alguna vez pone **0.0.0**, algo ha ido mal en la
instalación — indícalo en un [informe de error](Reporting-Bugs-and-Security-es).

## ¿Debería actualizar?

Sí, en general — la mayoría de las versiones son correcciones de errores que la gente se ha encontrado en el uso real, y el
[registro de cambios](Release-History) está escrito en lenguaje llano para que puedas ver si una corrección te
afecta. Solo la versión más reciente recibe soporte para informes de errores y correcciones de seguridad.
