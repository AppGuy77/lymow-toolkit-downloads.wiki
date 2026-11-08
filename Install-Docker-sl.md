🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt) · [🇨🇳 简体中文](Install-Docker-zh) · [🇵🇱 Polski](Install-Docker-pl) · [🇭🇷 Hrvatski](Install-Docker-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Install-Docker-nb) · [🇲🇾 Bahasa Melayu](Install-Docker-ms) · [🇮🇳 தமிழ்](Install-Docker-ta)

# Namestitev z Dockerjem

Toolkit poganja v vsebniku na Linuxu, NAS-u (Synology/QNAP), Raspberry Pi, macOS ali
Windows. Slika se zgradi **izvorno za vaš procesor** — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7) in Apple Silicon.

Uporabljate Home Assistant OS? Namesto tega uporabite **[dodatek Home Assistant](Install-Home-Assistant-sl)**.

Nimate računalnika, ki je ves čas prižgan? **[Toolkit na spletu (Northflank)](Install-Northflank-sl)** — brezplačno, s pripravljeno predlogo.

## Edina stvar, ki jo morate narediti prav: katera datoteka compose

Obstajata **dve** datoteki compose in izbira napačne je daleč najpogostejša težava z
Dockerjem.

| Vaš sistem | Ukaz |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Zakaj:** privzeta `docker-compose.yml` uporablja `network_mode: host`, kar je zanesljiva
nastavitev na Linuxu/NAS-u/Pi — Dockerjevo omrežje bridge tam objavljenih vrat pogosto ne posreduje
preostanku vašega lokalnega omrežja, kar povzroči klasičen simptom »deluje na `localhost`, s telefona
zavrnjeno«. Na Docker Desktop (Mac/Windows) način host deluje samo na localhost, zato ta sistema uporabljata
`docker-compose.desktop.yml`, ki nadzorno ploščo objavi na prvih prostih vratih od 8787-8789, sliko kamere
prek WiFi za druge računalnike v vašem omrežju pa na 18788-18799, UDP + TCP *(v2.9)*.

Nasvet, da vam ni treba vsakič tipkati `-f`:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Namestite Docker

- **Linux:** Docker Engine + vtičnik Compose — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (zaledje WSL 2) — https://docs.docker.com/desktop/install/windows-install/

> **Dovoljenja na Linuxu:** če vaš uporabnik ni root in ni v skupini `docker`, pred vsak
> ukaz `docker` dodajte `sudo`. Da se temu izognete: `sudo usermod -aG docker $USER`, nato se odjavite
> in znova prijavite.

## 2. Prenesite in razpakirajte

Iz **[najnovejše izdaje](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
prenesite **`lymow-docker-vX.Y.Z.tar.gz`**, ga razpakirajte in se s `cd` premaknite v mapo.

## 3. Zaženite ga

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

Prvi zagon zgradi sliko, kar traja nekaj minut (na Pi dlje). Nato se
zažene takoj.

## 4. Odprite ga

**http://localhost:8787** na gostitelju ali **http://\<IP-gostitelja\>:8787** s telefona ali drugega
računalnika v istem omrežju. Nato sledite navodilom **[Prvi zagon in prijava](First-Run-and-Sign-In-sl)**.

**Prijava z Googlom** tukaj deluje brez dodatnih nastavitev: vsebnik vključuje Chromium, zato se
brskalnik za prijavo odpre kar v nadzorni plošči in se zaključi sam — brez kopiranja/lepljenja.

## Vaši podatki

Vse, kar vam je pomembno — prijava, varnostne kopije zemljevidov, nastavitve, zgodovina — je v mapi
**`./data`** poleg `docker-compose.yml` (v vsebnik priklopljena kot `/app/data`). Preživi
`docker compose down`, `up` in ponovne gradnje slike.

## Vsakdanji ukazi

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Na Macu/Windows vsakemu dodajte `-f docker-compose.desktop.yml`.)

## Vsebnik teče, a se stran ne naloži

Preverite po vrsti. `0B / 0B` pod NET I/O v `docker stats` je normalno in **ne**
pomeni, da ne deluje.

1. **Ali ga gostitelj doseže?**
   ```bash
   curl -v http://localhost:8787
   ```
   Deluje lokalno, z drugih naprav pa ne → požarni zid ali napačen IP (koraka 3–4).
   Ne deluje niti lokalno → korak 2.
2. **Ali se je zagnal brez napak in na kaj se je vezal?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Požarni zid** —
   - Linux: `sudo ufw status verbose`; če 8787 ni dovoljen,
     `sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload`
     (nadzorna plošča: 8787 ali naslednja prosta vrata; 18788-18799, UDP + TCP, prenaša sliko kamere prek WiFi do brskalnikov na
     drugih računalnikih v vašem omrežju)
   - Windows: dovolite dohodni TCP 8787-8789 in 8792-8799 ter UDP + TCP 18788-18799 (sprejmite Dockerjeve pozive ali v
     povišanem PowerShellu:
     `New-NetFirewallRule -DisplayName "Lymow Toolkit" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787-8789,8792-8799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 18788-18799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 18788-18799`)
   - macOS: odobrite poziv ali System Settings → Network → Firewall (Sistemske nastavitve → Omrežje → Požarni zid).
4. **Pravi IP?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows) ali System Settings →
   Wi-Fi → Details (macOS). Nato v brskalniku odprite `http://<that-IP>:8787`.
5. **So vrata že zasedena?** *(v2.9)* Na Docker Desktop datoteka compose objavi 8787-8789 in Docker vzame prva
   prosta; Toolkit prikaže povezavo, prek katere ga je dosegel vaš brskalnik. Za druga vrata spremenite leve številke, npr.
   `- "8888:8787"`, nato uporabite `http://localhost:8888`.

## Samodejne posodobitve

Toolkit prikaže ⚠️, ko izide nova različica, vendar vsebnik ne more zamenjati samega sebe — za to bi
potreboval vtičnico Docker, ki na gostitelju pomeni root. Posodobite ga z:

```bash
docker compose pull
docker compose up -d
docker image prune -f      # removes the old versions' images nothing uses any more
```

Datoteki compose omejita dnevnik vsebnika na 3 × 10 MB *(v2.8.3)*, zato nikoli ne raste brez omejitve.

Če želite, da se to zgodi samodejno, poleg njega zaženite [Watchtower](https://containrrr.dev/watchtower/):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Vaša mapa `./data` — prijava, nastavitve, varnostne kopije zemljevidov — pri tem ostane nedotaknjena.

## Odstranitev / čist začetek

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
Vaša mapa `./data` pri tem ostane nedotaknjena.

Če želite izbrisati tudi shranjeno prijavo, zemljevide in nastavitve — **nepovratno**, in `docker compose
down` tega namenoma *ne* naredi:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
Za brisanje predpomnjenih plasti gradnje pa še: `docker builder prune`.

## Trgovine z aplikacijami za NAS: Unraid, UGREEN, Synology, QNAP

Od **v1.45.0** je slika objavljena tudi na Docker Hub, zato se prikaže, ko jo **poiščete**,
in vam ni treba lepiti poti registra.

- **Unraid** — zavihek **Apps**, poiščite **lymow**, nato Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — v aplikaciji Docker poiščite **lymow** v registru ali prenesite
  `appguy77/lymow-toolkit` po imenu.
- **Docker Desktop / ukazna vrstica**:

```bash
docker pull appguy77/lymow-toolkit
```

Če želite, določite različico: `appguy77/lymow-toolkit:1.45.1`.

**Omrežni način nastavite na `host`** pri vseh teh, enako kot v privzeti datoteki compose — omrežja bridge
na NAS-u zelo pogosto ne posredujejo objavljenih vrat preostanku vašega lokalnega omrežja in Toolkit je potem
videti »zagnan, a nedosegljiv«. Glejte opombo na vrhu te strani.

`ghcr.io/appguy77/lymow-toolkit` še vedno deluje in ga uporabljata datoteka compose ter dodatek Home Assistant
— oba registra vsebujeta enako sliko z enakimi povzetki (digest). Docker Hub obstaja samo
zato, ker vmesniki NAS lahko iščejo le po njem.

## Napredno: ena slika za vse procesorje

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
Večina tega ne potrebuje — navaden `docker compose up -d` že zgradi sliko za vaš procesor.
