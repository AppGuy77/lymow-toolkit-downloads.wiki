🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · **🇪🇸 Español** · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt) · [🇨🇳 简体中文](Install-Docker-zh) · [🇵🇱 Polski](Install-Docker-pl) · [🇭🇷 Hrvatski](Install-Docker-hr) · [🇸🇮 Slovenščina](Install-Docker-sl) · [🇳🇴 Norsk bokmål](Install-Docker-nb) · [🇲🇾 Bahasa Melayu](Install-Docker-ms) · [🇮🇳 தமிழ்](Install-Docker-ta)

# Instalar con Docker

Ejecuta el toolkit en un contenedor en Linux, un NAS (Synology/QNAP), una Raspberry Pi, macOS o
Windows. La imagen se construye **de forma nativa para tu CPU** — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7) y Apple Silicon.

¿Usas Home Assistant OS? Usa el **[complemento de Home Assistant](Install-Home-Assistant-es)** en su lugar.

¿No tienes un ordenador que se quede encendido? **[Ejecuta el Toolkit en línea (Northflank)](Install-Northflank-es)** — gratis, con una plantilla lista para usar.

## Lo único que hay que acertar: qué archivo compose

Hay **dos** archivos compose, y elegir el equivocado es, con diferencia, el problema más común con
Docker.

| Tu sistema | Comando |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Por qué:** el `docker-compose.yml` predeterminado usa `network_mode: host`, que es la configuración
fiable en Linux/NAS/Pi — la red bridge de Docker en esos sistemas a menudo no reenvía un puerto publicado al
resto de tu LAN, y te da el clásico síntoma «funciona en `localhost`, rechazado desde mi móvil».
En Docker Desktop (Mac/Windows) el modo host solo es localhost, así que ahí se usa
`docker-compose.desktop.yml`, que publica el panel en el primer puerto libre del 8787-8789 y la imagen de
la cámara por WiFi para otros PC de tu red en el 18788-18799, UDP + TCP *(v2.9)*.

Consejo para no tener que escribir `-f` cada vez:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Instalar Docker

- **Linux:** Docker Engine + el complemento Compose — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (backend WSL 2) — https://docs.docker.com/desktop/install/windows-install/

> **Permisos en Linux:** si tu usuario no es root y no está en el grupo `docker`, antepón a cada
> comando `docker` el prefijo `sudo`. Para evitarlo: `sudo usermod -aG docker $USER`, luego cierra sesión
> y vuelve a entrar.

## 2. Descargar y descomprimir

De la **[última versión](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**,
descarga **`lymow-docker-vX.Y.Z.tar.gz`**, descomprímelo y entra con `cd` en la carpeta.

## 3. Iniciarlo

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

La primera ejecución construye la imagen, lo que tarda unos minutos (más en una Pi). Después
arranca al instante.

## 4. Abrirlo

**http://localhost:8787** en el host, o **http://\<IP-del-host\>:8787** desde un móvil u otro
ordenador en la misma red. Luego sigue **[Primer arranque e inicio de sesión](First-Run-and-Sign-In-es)**.

**Iniciar sesión con Google** funciona aquí sin ninguna configuración adicional: el contenedor incluye Chromium, así que
el navegador de inicio de sesión se abre dentro del propio panel y termina por sí solo — sin copiar ni pegar.

## Tus datos

Todo lo que te importa — inicio de sesión, copias de seguridad del mapa, ajustes, historial — vive en la carpeta **`./data`**
junto a `docker-compose.yml` (montada en el contenedor en `/app/data`). Sobrevive a
`docker compose down`, `up` y a las reconstrucciones de la imagen.

## Comandos del día a día

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Añade `-f docker-compose.desktop.yml` a cada uno en Mac/Windows).

## El contenedor está arriba pero la página no carga

Repásalos en orden. `0B / 0B` bajo NET I/O en `docker stats` es normal y **no**
significa que esté caído.

1. **¿Puede el host acceder a él?**
   ```bash
   curl -v http://localhost:8787
   ```
   Funciona en local pero no desde otros dispositivos → cortafuegos o IP incorrecta (pasos 3–4).
   Falla también en local → paso 2.
2. **¿Arrancó limpiamente, y a qué se enlazó?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Cortafuegos** —
   - Linux: `sudo ufw status verbose`; si el 8787 no está permitido,
     `sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload`
     (el panel: el 8787, o el siguiente puerto libre; el 18788-18799, UDP + TCP, lleva la imagen de la cámara por WiFi a los
     navegadores de otros PC de tu red)
   - Windows: permite el TCP 8787-8789 y 8792-8799 y el UDP + TCP 18788-18799 entrantes (acepta los avisos de Docker, o en un
     PowerShell con permisos elevados:
     `New-NetFirewallRule -DisplayName "Lymow Toolkit" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787-8789,8792-8799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 18788-18799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 18788-18799`)
   - macOS: aprueba el aviso, o Ajustes del Sistema → Red → Firewall.
4. **¿IP correcta?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows) o Ajustes del Sistema →
   Wi-Fi → Detalles (macOS). Luego abre `http://<esa-IP>:8787`.
5. **¿Puerto ya en uso?** *(v2.9)* En Docker Desktop el archivo compose publica el 8787-8789, y Docker toma el primero
   libre; el Toolkit muestra el enlace por el que llegó tu navegador. Para usar otro puerto, cambia los números de la izquierda, p. ej.
   `- "8888:8787"`, y luego usa `http://localhost:8888`.

## Actualizaciones automáticas

El Toolkit muestra un ⚠️ cuando hay una versión nueva, pero un contenedor no puede sustituirse a sí mismo — eso
necesitaría el socket de Docker, que es root en el host. Actualízalo con:

```bash
docker compose pull
docker compose up -d
docker image prune -f      # removes the old versions' images nothing uses any more
```

Los archivos compose limitan el registro del contenedor a 3 × 10 MB *(v2.8.3)*, así que nunca crece sin límite.

Para que eso se haga por ti, ejecuta [Watchtower](https://containrrr.dev/watchtower/) junto a él:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Tu carpeta `./data` — inicio de sesión, ajustes, copias de seguridad del mapa — no se toca en ningún caso.

## Desinstalar / empezar de cero

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
Eso no toca tu `./data`.

Para borrar también tu inicio de sesión guardado, los mapas y los ajustes — **irreversible**, y `docker compose
down` deliberadamente *no* lo hace:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
Y para limpiar también las capas de construcción en caché: `docker builder prune`.

## Tiendas de aplicaciones de NAS: Unraid, UGREEN, Synology, QNAP

Desde la **v1.45.0** la imagen también se publica en Docker Hub, así que aparece cuando **buscas**
en lugar de tener que pegar una ruta de registro.

- **Unraid** — pestaña **Apps**, busca **lymow** y luego Install. (Community Applications).
- **UGREEN / Synology / QNAP** — en la aplicación de Docker, busca **lymow** en el registro, o descarga
  `appguy77/lymow-toolkit` por nombre.
- **Docker Desktop / línea de comandos**:

```bash
docker pull appguy77/lymow-toolkit
```

Fija una versión si lo prefieres: `appguy77/lymow-toolkit:1.45.1`.

**Pon el modo de red en `host`** en cualquiera de ellos, igual que el archivo compose predeterminado — los bridges de los NAS
muy a menudo no reenvían un puerto publicado al resto de tu LAN, y el Toolkit entonces
parece «iniciado pero inaccesible». Consulta la nota al principio de esta página.

`ghcr.io/appguy77/lymow-toolkit` sigue funcionando y es lo que usan el archivo compose y el complemento de Home
Assistant — los dos registros llevan la imagen idéntica, mismos digests. Docker Hub existe únicamente
porque las interfaces de los NAS solo pueden buscar ahí.

## Avanzado: una imagen para todas las CPU

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
La mayoría de la gente no necesita esto — un simple `docker compose up -d` ya construye para tu CPU.
