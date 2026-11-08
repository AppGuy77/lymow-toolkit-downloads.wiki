🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt) · [🇨🇳 简体中文](Install-Docker-zh) · [🇵🇱 Polski](Install-Docker-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Install-Docker-sl) · [🇳🇴 Norsk bokmål](Install-Docker-nb) · [🇲🇾 Bahasa Melayu](Install-Docker-ms) · [🇮🇳 தமிழ்](Install-Docker-ta)

# Instalacija s Dockerom

Pokreće Toolkit u spremniku na Linuxu, NAS-u (Synology/QNAP), Raspberry Piju, macOS-u ili
Windowsu. Slika se izrađuje **izvorno za vaš procesor** — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7) i Apple Silicon.

Koristite Home Assistant OS? Umjesto toga koristite **[aplikaciju za Home Assistant (dodatak)](Install-Home-Assistant-hr)**.

Nemate računalo koje stalno radi? **[Pokretanje Toolkita na mreži (Northflank)](Install-Northflank-hr)** — besplatno, s gotovim predloškom.

## Jedino što morate pogoditi: koja compose datoteka

Postoje **dvije** compose datoteke, a odabir pogrešne daleko je najčešći problem s
Dockerom.

| Vaš sustav | Naredba |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Zašto:** zadana datoteka `docker-compose.yml` koristi `network_mode: host`, što je pouzdana
postavka na Linuxu/NAS-u/Piju — Dockerova mostovna mreža (bridge) ondje često ne prosljeđuje objavljeni port
ostatku vaše lokalne mreže, pa dobivate klasičan simptom „radi na `localhost`, s telefona odbijeno“.
Na Docker Desktopu (Mac/Windows) način host radi samo na localhostu, pa se ondje koristi
`docker-compose.desktop.yml`, koja nadzornu ploču objavljuje na prvom slobodnom portu od 8787-8789, a sliku WiFi
kamere za druga računala na vašoj mreži na 18788-18799, UDP + TCP *(v2.9)*.

Savjet kako ne biste svaki put morali upisivati `-f`:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Instalirajte Docker

- **Linux:** Docker Engine + dodatak Compose — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (pozadinski sustav WSL 2) — https://docs.docker.com/desktop/install/windows-install/

> **Dopuštenja na Linuxu:** ako vaš korisnik nije root i nije u grupi `docker`, ispred svake
> naredbe `docker` dodajte `sudo`. Da biste to izbjegli: `sudo usermod -aG docker $USER`, zatim se odjavite
> i ponovno prijavite.

## 2. Preuzimanje i raspakiranje

S **[najnovijeg izdanja](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
preuzmite **`lymow-docker-vX.Y.Z.tar.gz`**, raspakirajte ga i uđite u mapu naredbom `cd`.

## 3. Pokretanje

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

Prvo pokretanje izrađuje sliku, što traje nekoliko minuta (na Piju dulje). Nakon toga
pokreće se odmah.

## 4. Otvaranje

**http://localhost:8787** na glavnom računalu ili **http://\<host-IP\>:8787** s telefona ili drugog
računala na istoj mreži. Zatim slijedite **[Prvo pokretanje i prijava](First-Run-and-Sign-In-hr)**.

**Prijava putem Googlea** ovdje radi bez dodatnog postavljanja: spremnik sadrži Chromium, pa se
preglednik za prijavu otvara izravno u nadzornoj ploči i sam dovršava prijavu — bez kopiranja i lijepljenja.

## Vaši podaci

Sve što vam je važno — prijava, sigurnosne kopije karata, postavke, povijest — nalazi se u mapi **`./data`**
pokraj `docker-compose.yml` (u spremniku je montirana na `/app/data`). Preživljava
`docker compose down`, `up` i ponovne izrade slike.

## Svakodnevne naredbe

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Na Macu/Windowsu svakoj dodajte `-f docker-compose.desktop.yml`.)

## Spremnik radi, ali se stranica ne učitava

Prođite ovo redom. `0B / 0B` pod NET I/O u `docker stats` normalno je i
**ne** znači da ne radi.

1. **Može li ga glavno računalo dosegnuti?**
   ```bash
   curl -v http://localhost:8787
   ```
   Radi lokalno, ali ne s drugih uređaja → vatrozid ili pogrešna IP adresa (koraci 3–4).
   Ne radi ni lokalno → korak 2.
2. **Je li se pokrenuo bez pogrešaka i na što se vezao?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Vatrozid** —
   - Linux: `sudo ufw status verbose`; ako 8787 nije dopušten,
     `sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload`
     (nadzorna ploča: 8787 ili sljedeći slobodni port; 18788-18799, UDP + TCP, prenosi sliku WiFi kamere preglednicima na
     drugim računalima vaše mreže)
   - Windows: dopustite dolazni TCP 8787-8789 i 8792-8799 te UDP + TCP 18788-18799 (prihvatite Dockerove upite ili u
     PowerShellu s administratorskim pravima:
     `New-NetFirewallRule -DisplayName "Lymow Toolkit" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787-8789,8792-8799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 18788-18799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 18788-18799`)
   - macOS: odobrite upit ili Postavke sustava → Mreža → Vatrozid.
4. **Ispravna IP adresa?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows) ili Postavke sustava →
   Wi-Fi → Detalji (macOS). Zatim u pregledniku otvorite `http://<that-IP>:8787`.
5. **Port je već zauzet?** *(v2.9)* Na Docker Desktopu compose datoteka objavljuje 8787-8789, a Docker uzima prvi
   slobodni; Toolkit prikazuje poveznicu do koje je stigao vaš preglednik. Za drugi port promijenite lijeve brojeve, npr.
   `- "8888:8787"`, a zatim koristite `http://localhost:8888`.

## Automatska ažuriranja

Toolkit prikazuje ⚠️ kad izađe nova inačica, ali spremnik ne može sam sebe zamijeniti — za to
bi trebao Docker socket, a to je root na glavnom računalu. Ažurirajte ga ovako:

```bash
docker compose pull
docker compose up -d
docker image prune -f      # removes the old versions' images nothing uses any more
```

Compose datoteke ograničavaju zapisnik spremnika na 3 × 10 MB *(v2.8.3)*, pa nikad ne raste bez ograničenja.

Ako želite da se to događa samo od sebe, uz njega pokrenite [Watchtower](https://containrrr.dev/watchtower/):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Ništa od ovoga ne dira vašu mapu `./data` — prijavu, postavke, sigurnosne kopije karata.

## Deinstalacija / čisti početak

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
To ne dira vašu mapu `./data`.

Da biste izbrisali i spremljenu prijavu, karte i postavke — **nepovratno**, a `docker compose
down` to namjerno *ne* radi:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
A da biste očistili i predmemorirane slojeve izrade: `docker builder prune`.

## Trgovine aplikacija za NAS: Unraid, UGREEN, Synology, QNAP

Od **v1.45.0** slika se objavljuje i na Docker Hubu, pa se pojavljuje kad je **pretražujete**,
umjesto da morate lijepiti putanju registra.

- **Unraid** — kartica **Apps**, potražite **lymow**, zatim Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — u aplikaciji Docker potražite **lymow** u registru ili preuzmite
  `appguy77/lymow-toolkit` po imenu.
- **Docker Desktop / naredbeni redak**:

```bash
docker pull appguy77/lymow-toolkit
```

Ako želite, prikvačite inačicu: `appguy77/lymow-toolkit:1.45.1`.

**Postavite mrežni način na `host`** na bilo kojem od njih, isto kao u zadanoj compose datoteci — mostovi na NAS-u
vrlo često ne prosljeđuju objavljeni port ostatku vaše lokalne mreže, pa Toolkit tada
izgleda „pokrenut, ali nedostupan“. Pogledajte napomenu na vrhu ove stranice.

`ghcr.io/appguy77/lymow-toolkit` i dalje radi i njega koriste compose datoteka i dodatak za Home Assistant
— oba registra nose identičnu sliku, s istim sažecima (digests). Docker Hub postoji samo
zato što sučelja NAS uređaja mogu pretraživati samo njega.

## Napredno: jedna slika za sve procesore

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
Većini ovo ne treba — obični `docker compose up -d` već izrađuje sliku za vaš procesor.
