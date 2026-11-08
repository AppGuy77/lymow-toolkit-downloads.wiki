🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt) · [🇨🇳 简体中文](Install-Docker-zh) · [🇵🇱 Polski](Install-Docker-pl) · [🇭🇷 Hrvatski](Install-Docker-hr) · [🇸🇮 Slovenščina](Install-Docker-sl) · [🇳🇴 Norsk bokmål](Install-Docker-nb) · [🇲🇾 Bahasa Melayu](Install-Docker-ms) · [🇮🇳 தமிழ்](Install-Docker-ta)

# Installation mit Docker

Lässt das Toolkit in einem Container laufen — auf Linux, einem NAS (Synology/QNAP), einem Raspberry Pi, macOS
oder Windows. Das Image wird **nativ für deine CPU** gebaut — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7) und Apple Silicon.

Du nutzt Home Assistant OS? Nimm stattdessen das **[Home-Assistant-Add-on](Install-Home-Assistant-de)**.

Kein Computer, der durchläuft? **[Toolkit online betreiben (Northflank)](Install-Northflank-de)** — kostenlos, mit einer fertigen Vorlage.

## Das eine, was stimmen muss: die richtige Compose-Datei

Es gibt **zwei** Compose-Dateien, und die falsche zu erwischen ist das mit Abstand häufigste Docker-Problem.

| Dein System | Befehl |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Warum:** Die Standard-`docker-compose.yml` verwendet `network_mode: host`, die zuverlässige Einstellung auf
Linux/NAS/Pi — Dockers Bridge-Netzwerk leitet dort einen veröffentlichten Port oft nicht an den Rest deines
LANs weiter, was das klassische Symptom „funktioniert auf `localhost`, vom Handy abgewiesen“ ergibt. Auf
Docker Desktop (Mac/Windows) ist der Host-Modus nur über localhost erreichbar, deshalb verwenden diese
`docker-compose.desktop.yml`, die das Dashboard auf dem ersten freien Port von 8787-8789 veröffentlicht und das
WLAN-Kamerabild für andere PCs in deinem Netzwerk auf 18788-18799, UDP + TCP *(v2.9)*.

Tipp, damit du nicht jedes Mal `-f` tippen musst:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Docker installieren

- **Linux:** Docker Engine + das Compose-Plugin — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (WSL-2-Backend) — https://docs.docker.com/desktop/install/windows-install/

> **Linux-Berechtigungen:** Wenn dein Benutzer weder root ist noch in der Gruppe `docker`, stelle jedem
> `docker`-Befehl ein `sudo` voran. Um das zu vermeiden: `sudo usermod -aG docker $USER`, dann abmelden
> und wieder anmelden.

## 2. Herunterladen und entpacken

Lade aus der **[neuesten Version](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
**`lymow-docker-vX.Y.Z.tar.gz`** herunter, entpacke sie und wechsle mit `cd` in den Ordner.

## 3. Starten

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

Der erste Lauf baut das Image, das dauert ein paar Minuten (auf einem Pi länger). Danach startet es sofort.

## 4. Öffnen

**http://localhost:8787** auf dem Host oder **http://\<Host-IP\>:8787** vom Handy oder einem anderen Computer
im selben Netzwerk. Dann folge **[Erster Start und Anmeldung](First-Run-and-Sign-In-de)**.

**Anmelden mit Google** funktioniert hier ohne weitere Einrichtung: Der Container bringt Chromium mit, sodass
sich der Anmelde-Browser direkt im Dashboard öffnet und von allein durchläuft — kein Kopieren/Einfügen.

## Deine Daten

Alles, was dir wichtig ist — Anmeldung, Kartensicherungen, Einstellungen, Historie — liegt im Ordner **`./data`**
neben der `docker-compose.yml` (im Container unter `/app/data` eingebunden). Er übersteht
`docker compose down`, `up` und das Neubauen des Images.

## Alltägliche Befehle

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Auf Mac/Windows jeweils `-f docker-compose.desktop.yml` anhängen.)

## Container läuft, aber die Seite lädt nicht

Geh diese Punkte der Reihe nach durch. `0B / 0B` unter NET I/O in `docker stats` ist normal und bedeutet
**nicht**, dass er nicht läuft.

1. **Erreicht der Host ihn?**
   ```bash
   curl -v http://localhost:8787
   ```
   Funktioniert lokal, aber nicht von anderen Geräten → Firewall oder falsche IP (Schritte 3–4).
   Schlägt auch lokal fehl → Schritt 2.
2. **Ist er sauber gestartet, und woran hat er sich gebunden?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Firewall** —
   - Linux: `sudo ufw status verbose`; falls 8787 nicht erlaubt ist,
     `sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload`
     (das Dashboard: 8787 oder der nächste freie Port; 18788-18799, UDP + TCP, überträgt das WLAN-Kamerabild an Browser auf
     anderen PCs in deinem Netzwerk)
   - Windows: eingehendes TCP 8787-8789 und 8792-8799 sowie UDP + TCP 18788-18799 erlauben (die Docker-Abfragen bestätigen oder in einer
     PowerShell mit Administratorrechten:
     `New-NetFirewallRule -DisplayName "Lymow Toolkit" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787-8789,8792-8799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 18788-18799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 18788-18799`)
   - macOS: die Abfrage bestätigen oder Systemeinstellungen → Netzwerk → Firewall.
4. **Richtige IP?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows) oder Systemeinstellungen →
   WLAN → Details (macOS). Dann `http://<diese-IP>:8787` im Browser öffnen.
5. **Port schon belegt?** *(v2.9)* Auf Docker Desktop veröffentlicht die Compose-Datei 8787-8789, und Docker nimmt den ersten
   freien davon; das Toolkit zeigt den Link, über den dein Browser es erreicht hat. Um einen anderen Port zu verwenden, änderst du die
   linken Zahlen, z. B. `- "8888:8787"`, und verwendest dann `http://localhost:8888`.

## Automatische Updates

Das Toolkit zeigt ein ⚠️, wenn eine neue Version da ist, aber ein Container kann sich nicht selbst ersetzen —
dafür bräuchte er den Docker-Socket, und der ist root auf dem Host. Aktualisiere ihn mit:

```bash
docker compose pull
docker compose up -d
docker image prune -f      # removes the old versions' images nothing uses any more
```

Die Compose-Dateien begrenzen das Log des Containers auf 3 × 10 MB *(v2.8.3)*, sodass es nie unbegrenzt wächst.

Damit das automatisch passiert, lass [Watchtower](https://containrrr.dev/watchtower/) nebenher laufen:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Dein Ordner `./data` — Anmeldung, Einstellungen, Kartensicherungen — bleibt von alledem unberührt.

## Deinstallieren / sauber neu anfangen

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
Dein `./data` bleibt davon unberührt.

Um auch deine gespeicherte Anmeldung, Karten und Einstellungen zu löschen — **unwiderruflich**, und `docker compose
down` tut das absichtlich *nicht*:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
Und um auch die zwischengespeicherten Build-Layer zu löschen: `docker builder prune`.

## NAS-App-Stores: Unraid, UGREEN, Synology, QNAP

Seit **v1.45.0** wird das Image auch auf Docker Hub veröffentlicht, sodass es bei der **Suche** auftaucht,
statt dass du einen Registry-Pfad einfügen musst.

- **Unraid** — Tab **Apps**, nach **lymow** suchen, dann Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — in der Docker-App in der Registry nach **lymow** suchen oder
  `appguy77/lymow-toolkit` per Name ziehen.
- **Docker Desktop / Befehlszeile**:

```bash
docker pull appguy77/lymow-toolkit
```

Wenn du lieber eine Version festlegst: `appguy77/lymow-toolkit:1.45.1`.

**Stelle den Netzwerkmodus auf `host`**, bei jedem dieser Systeme, genau wie in der Standard-Compose-Datei —
NAS-Bridges leiten einen veröffentlichten Port sehr oft nicht an den Rest deines LANs weiter, und das Toolkit
wirkt dann „gestartet, aber unerreichbar“. Siehe den Hinweis oben auf dieser Seite.

`ghcr.io/appguy77/lymow-toolkit` funktioniert weiterhin und ist das, was die Compose-Datei und das
Home-Assistant-Add-on verwenden — beide Registries tragen das identische Image mit denselben Digests. Docker
Hub gibt es nur, weil NAS-Oberflächen ausschließlich dort suchen können.

## Fortgeschritten: ein Image für alle CPUs

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
Die meisten brauchen das nicht — ein einfaches `docker compose up -d` baut bereits für deine CPU.
