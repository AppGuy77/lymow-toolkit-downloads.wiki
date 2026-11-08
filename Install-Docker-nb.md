🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt) · [🇨🇳 简体中文](Install-Docker-zh) · [🇵🇱 Polski](Install-Docker-pl) · [🇭🇷 Hrvatski](Install-Docker-hr) · [🇸🇮 Slovenščina](Install-Docker-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Install-Docker-ms) · [🇮🇳 தமிழ்](Install-Docker-ta)

# Installer med Docker

Kjører Toolkit i en container på Linux, en NAS (Synology/QNAP), en Raspberry Pi, macOS eller
Windows. Imaget bygges **direkte for prosessoren din** — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7) og Apple Silicon.

Kjører du Home Assistant OS? Bruk **[Home Assistant-tillegget](Install-Home-Assistant-nb)** i stedet.

Ingen datamaskin som står på? **[Kjør Toolkit på nett (Northflank)](Install-Northflank-nb)** — gratis, med en ferdig mal.

## Det ene du må få riktig: hvilken compose-fil

Det finnes **to** compose-filer, og å velge feil er det aller vanligste Docker-problemet.

| Systemet ditt | Kommando |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Hvorfor:** standardfilen `docker-compose.yml` bruker `network_mode: host`, som er det pålitelige
oppsettet på Linux/NAS/Pi — Dockers bridge-nettverk der videresender ofte ikke en publisert port til
resten av LAN-et ditt, og da får du det klassiske symptomet «virker på `localhost`, avvises fra telefonen».
På Docker Desktop (Mac/Windows) virker host-modus bare på localhost, så der bruker man
`docker-compose.desktop.yml`, som publiserer dashbordet på den første ledige porten av 8787-8789, og
WiFi-kamerabildet for andre PC-er i nettverket ditt på 18788-18799, UDP + TCP *(v2.9)*.

Tips for å slippe å skrive `-f` hver gang:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Installer Docker

- **Linux:** Docker Engine + Compose-tillegget — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (WSL 2-backend) — https://docs.docker.com/desktop/install/windows-install/

> **Linux-tillatelser:** hvis brukeren din ikke er root og ikke er med i gruppen `docker`, må du sette
> `sudo` foran hver `docker`-kommando. For å slippe det: `sudo usermod -aG docker $USER`, og logg deretter ut
> og inn igjen.

## 2. Last ned og pakk ut

Fra **[den nyeste versjonen](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
laster du ned **`lymow-docker-vX.Y.Z.tar.gz`**, pakker den ut og går inn i mappen med `cd`.

## 3. Start det

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

Første gang bygges imaget, og det tar noen minutter (lenger på en Pi). Etter det
starter det med en gang.

## 4. Åpne det

**http://localhost:8787** på vertsmaskinen, eller **http://\<host-IP\>:8787** fra en telefon eller en annen
datamaskin på samme nettverk. Følg deretter **[Første oppstart og innlogging](First-Run-and-Sign-In-nb)**.

**Innlogging med Google** virker her uten ekstra oppsett: containeren har med Chromium, så
innloggingsnettleseren åpnes rett inne i dashbordet og blir ferdig av seg selv — ingen kopiering/innliming.

## Dataene dine

Alt du bryr deg om — innlogging, kartsikkerhetskopier, innstillinger, historikk — ligger i mappen **`./data`**
ved siden av `docker-compose.yml` (montert inn i containeren på `/app/data`). Den overlever
`docker compose down`, `up` og nybygging av imaget.

## Daglige kommandoer

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Legg til `-f docker-compose.desktop.yml` på hver av dem på Mac/Windows.)

## Containeren kjører, men siden laster ikke

Gå gjennom disse i rekkefølge. `0B / 0B` under NET I/O i `docker stats` er normalt og betyr
**ikke** at den er nede.

1. **Kan vertsmaskinen nå den?**
   ```bash
   curl -v http://localhost:8787
   ```
   Virker lokalt, men ikke fra andre enheter → brannmur eller feil IP (trinn 3–4).
   Feiler lokalt også → trinn 2.
2. **Startet den uten feil, og hva bandt den seg til?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Brannmur** —
   - Linux: `sudo ufw status verbose`; hvis 8787 ikke er tillatt,
     `sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload`
     (dashbordet: 8787, eller neste ledige port; 18788-18799, UDP + TCP, fører WiFi-kamerabildet til nettlesere på
     andre PC-er i nettverket ditt)
   - Windows: tillat innkommende TCP 8787-8789 og 8792-8799 og UDP + TCP 18788-18799 (godta spørsmålene fra Docker, eller i et
     PowerShell-vindu med administratorrettigheter:
     `New-NetFirewallRule -DisplayName "Lymow Toolkit" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787-8789,8792-8799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 18788-18799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 18788-18799`)
   - macOS: godkjenn spørsmålet, eller Systeminnstillinger → Nettverk → Brannmur.
4. **Riktig IP?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows), eller Systeminnstillinger →
   Wi-Fi → Detaljer (macOS). Gå deretter til `http://<that-IP>:8787`.
5. **Er porten allerede i bruk?** *(v2.9)* På Docker Desktop publiserer compose-filen 8787-8789, og Docker tar den første
   ledige; Toolkit viser lenken nettleseren din nådde. For å bruke en annen port endrer du tallene til venstre, f.eks.
   `- "8888:8787"`, og bruker deretter `http://localhost:8888`.

## Automatiske oppdateringer

Toolkit viser en ⚠️ når en ny versjon er ute, men en container kan ikke erstatte seg selv — det
ville krevd Docker-socketen, som er root på vertsmaskinen. Oppdater den med:

```bash
docker compose pull
docker compose up -d
docker image prune -f      # removes the old versions' images nothing uses any more
```

Compose-filene begrenser containerens logg til 3 × 10 MB *(v2.8.3)*, så den vokser aldri uten grense.

For å få det gjort for deg kan du kjøre [Watchtower](https://containrrr.dev/watchtower/) ved siden av:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Mappen `./data` — innlogging, innstillinger, kartsikkerhetskopier — røres ikke av noe av dette.

## Avinstaller / start helt på nytt

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
`./data` røres ikke av det.

For også å slette den lagrede innloggingen, kartene og innstillingene dine — **kan ikke angres**, og `docker compose
down` gjør det med vilje *ikke*:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
Og for å fjerne bufrede byggelag også: `docker builder prune`.

## Appbutikker på NAS: Unraid, UGREEN, Synology, QNAP

Fra **v1.45.0** publiseres imaget også på Docker Hub, så det dukker opp når du **søker**,
uten at du må lime inn en registersti.

- **Unraid** — fanen **Apps**, søk etter **lymow**, og deretter Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — i Docker-appen søker du etter **lymow** i registeret, eller henter
  `appguy77/lymow-toolkit` etter navn.
- **Docker Desktop / kommandolinje**:

```bash
docker pull appguy77/lymow-toolkit
```

Lås en versjon hvis du vil: `appguy77/lymow-toolkit:1.45.1`.

**Sett nettverksmodus til `host`** på alle disse, på samme måte som standard compose-fil — bridge-nettverk på NAS
videresender svært ofte ikke en publisert port til resten av LAN-et ditt, og da
ser Toolkit ut som «startet, men kan ikke nås». Se merknaden øverst på denne siden.

`ghcr.io/appguy77/lymow-toolkit` virker fortsatt og er det compose-filen og Home Assistant-tillegget
bruker — de to registrene har nøyaktig samme image, samme digester. Docker Hub finnes bare
fordi NAS-grensesnitt bare kan søke der.

## Avansert: ett image for alle prosessorer

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
De fleste trenger ikke dette — en vanlig `docker compose up -d` bygger allerede for prosessoren din.
