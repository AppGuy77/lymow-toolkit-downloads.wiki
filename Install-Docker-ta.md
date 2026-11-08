🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt) · [🇨🇳 简体中文](Install-Docker-zh) · [🇵🇱 Polski](Install-Docker-pl) · [🇭🇷 Hrvatski](Install-Docker-hr) · [🇸🇮 Slovenščina](Install-Docker-sl) · [🇳🇴 Norsk bokmål](Install-Docker-nb) · [🇲🇾 Bahasa Melayu](Install-Docker-ms) · **🇮🇳 தமிழ்**

# Docker மூலம் நிறுவுதல்

Linux, NAS (Synology/QNAP), Raspberry Pi, macOS அல்லது Windows-இல் Toolkit-ஐ ஒரு கண்டெய்னரில் இயக்குகிறது.
இமேஜ் **உங்கள் CPU-க்கு நேரடியாகவே** உருவாக்கப்படுகிறது — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7), மற்றும் Apple Silicon.

Home Assistant OS பயன்படுத்துகிறீர்களா? அதற்குப் பதிலாக **[Home Assistant ஆட்-ஆன்](Install-Home-Assistant-ta)**-ஐப் பயன்படுத்துங்கள்.

எப்போதும் இயங்கும் கணினி இல்லையா? **[Toolkit-ஐ ஆன்லைனில் இயக்குதல் (Northflank)](Install-Northflank-ta)** — இலவசம், தயாரான டெம்ப்ளேட்டுடன்.

## சரியாகச் செய்ய வேண்டிய ஒரே விஷயம்: எந்த compose கோப்பு

**இரண்டு** compose கோப்புகள் உள்ளன, தவறானதைத் தேர்ந்தெடுப்பதுதான் Docker-இல் மிகப் பொதுவான
சிக்கல்.

| உங்கள் கணினி | கட்டளை |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**ஏன்:** இயல்புநிலை `docker-compose.yml` `network_mode: host`-ஐப் பயன்படுத்துகிறது, இது Linux/NAS/Pi-இல்
நம்பகமான அமைப்பு — அங்கே Docker-இன் bridge நெட்வொர்க் வெளியிடப்பட்ட போர்ட்டை உங்கள் LAN-இன் மற்ற பகுதிக்கு
பெரும்பாலும் அனுப்புவதில்லை, அதனால் "`localhost`-இல் வேலை செய்கிறது, என் ஃபோனிலிருந்து மறுக்கப்படுகிறது" என்ற வழக்கமான
அறிகுறி வருகிறது. Docker Desktop-இல் (Mac/Windows) host முறை localhost-க்கு மட்டுமே, எனவே அவை
`docker-compose.desktop.yml`-ஐப் பயன்படுத்துகின்றன; அது டாஷ்போர்டை 8787-8789-இல் முதல் காலியான போர்ட்டிலும், உங்கள் நெட்வொர்க்கின்
மற்ற PC-களுக்கான WiFi கேமரா படத்தை 18788-18799-இலும் (UDP + TCP) வெளியிடுகிறது *(v2.9)*.

ஒவ்வொரு முறையும் `-f` தட்டச்சு செய்வதைத் தவிர்க்க ஒரு குறிப்பு:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Docker-ஐ நிறுவுங்கள்

- **Linux:** Docker Engine + Compose செருகுநிரல் — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (WSL 2 பின்புலம்) — https://docs.docker.com/desktop/install/windows-install/

> **Linux அனுமதிகள்:** உங்கள் பயனர் root இல்லையென்றால், `docker` குழுவிலும் இல்லையென்றால், ஒவ்வொரு
> `docker` கட்டளைக்கும் முன்னால் `sudo` சேருங்கள். அதைத் தவிர்க்க: `sudo usermod -aG docker $USER`, பிறகு வெளியேறி
> மீண்டும் உள்நுழையுங்கள்.

## 2. பதிவிறக்கி, பிரித்தெடுங்கள்

**[சமீபத்திய வெளியீட்டிலிருந்து](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**,
**`lymow-docker-vX.Y.Z.tar.gz`**-ஐப் பதிவிறக்கி, பிரித்தெடுத்து, அந்தக் கோப்புறைக்குள் `cd` செய்யுங்கள்.

## 3. தொடங்குங்கள்

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

முதல் இயக்கம் இமேஜை உருவாக்கும், அதற்குச் சில நிமிடங்கள் ஆகும் (Pi-இல் இன்னும் அதிக நேரம்). அதன் பிறகு அது
உடனே தொடங்கும்.

## 4. திறங்கள்

ஹோஸ்ட் கணினியில் **http://localhost:8787**, அல்லது அதே நெட்வொர்க்கில் உள்ள ஃபோன் அல்லது வேறு கணினியிலிருந்து
**http://\<host-IP\>:8787**. பிறகு **[முதல் இயக்கமும் உள்நுழைவும்](First-Run-and-Sign-In-ta)** படிகளைப் பின்பற்றுங்கள்.

**Google மூலம் உள்நுழைதல்** இங்கே கூடுதல் அமைப்பு இல்லாமலே வேலை செய்கிறது: கண்டெய்னரில் Chromium உள்ளது, எனவே
உள்நுழைவு உலாவி டாஷ்போர்டுக்குள்ளேயே திறந்து தானாகவே முடிகிறது — நகலெடுத்து ஒட்ட எதுவும் இல்லை.

## உங்கள் தரவு

உங்களுக்கு முக்கியமான அனைத்தும் — உள்நுழைவு, வரைபடக் காப்புகள், அமைப்புகள், வரலாறு — `docker-compose.yml`-க்கு அருகிலுள்ள
**`./data`** கோப்புறையில் உள்ளன (கண்டெய்னருக்குள் `/app/data`-இல் இணைக்கப்பட்டுள்ளது). அது
`docker compose down`, `up`, இமேஜ் மறுஉருவாக்கம் ஆகியவற்றுக்குப் பிறகும் அப்படியே இருக்கும்.

## அன்றாடக் கட்டளைகள்

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Mac/Windows-இல் ஒவ்வொன்றிலும் `-f docker-compose.desktop.yml` சேருங்கள்.)

## கண்டெய்னர் இயங்குகிறது, ஆனால் பக்கம் ஏறவில்லை

இவற்றை வரிசையாகச் சரிபாருங்கள். `docker stats`-இல் NET I/O-வின் கீழ் `0B / 0B` இருப்பது இயல்பானது, அது நின்றுவிட்டது என்று
**பொருளல்ல**.

1. **ஹோஸ்ட் கணினியால் அதை அணுக முடிகிறதா?**
   ```bash
   curl -v http://localhost:8787
   ```
   உள்ளூரில் வேலை செய்கிறது, மற்ற சாதனங்களிலிருந்து இல்லை → ஃபயர்வால் அல்லது தவறான IP (படிகள் 3–4).
   உள்ளூரிலும் தோல்வி → படி 2.
2. **அது சரியாகத் தொடங்கியதா, எதனுடன் இணைந்தது (bind)?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **ஃபயர்வால்** —
   - Linux: `sudo ufw status verbose`; 8787 அனுமதிக்கப்படவில்லை என்றால்,
     `sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload`
     (டாஷ்போர்டு: 8787, அல்லது அடுத்த காலியான போர்ட்; 18788-18799, UDP + TCP, உங்கள் நெட்வொர்க்கின் மற்ற PC-களில் உள்ள
     உலாவிகளுக்கு WiFi கேமரா படத்தைக் கொண்டு செல்கிறது)
   - Windows: உள்வரும் TCP 8787-8789, 8792-8799 மற்றும் UDP + TCP 18788-18799-ஐ அனுமதியுங்கள் (Docker கேட்கும் அனுமதிகளை ஏற்றுக்கொள்ளுங்கள், அல்லது
     நிர்வாகி உரிமையுள்ள PowerShell-இல்:
     `New-NetFirewallRule -DisplayName "Lymow Toolkit" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787-8789,8792-8799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 18788-18799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 18788-18799`)
   - macOS: கேட்கும் அனுமதியை ஏற்றுக்கொள்ளுங்கள், அல்லது System Settings → Network → Firewall.
4. **சரியான IP-யா?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows), அல்லது System Settings →
   Wi-Fi → Details (macOS). பிறகு உலாவியில் `http://<that-IP>:8787`-க்குச் செல்லுங்கள்.
5. **போர்ட் ஏற்கெனவே பயன்பாட்டில் உள்ளதா?** *(v2.9)* Docker Desktop-இல் compose கோப்பு 8787-8789-ஐ வெளியிடுகிறது, Docker அவற்றில் முதல்
   காலியான போர்ட்டை எடுத்துக்கொள்கிறது; உங்கள் உலாவி அடைந்த இணைப்பை Toolkit காட்டுகிறது. வேறு போர்ட்டைப் பயன்படுத்த, இடப்பக்க எண்களை மாற்றுங்கள், எ.கா.
   `- "8888:8787"`, பிறகு `http://localhost:8888`-ஐப் பயன்படுத்துங்கள்.

## தானியங்கிப் புதுப்பிப்புகள்

புதிய பதிப்பு வெளியானதும் Toolkit ஒரு ⚠️ காட்டுகிறது, ஆனால் ஒரு கண்டெய்னர் தன்னைத்தானே மாற்றிக்கொள்ள முடியாது — அதற்கு
Docker socket தேவைப்படும், அது ஹோஸ்ட் கணினியில் root அணுகலுக்குச் சமம். இப்படிப் புதுப்பியுங்கள்:

```bash
docker compose pull
docker compose up -d
docker image prune -f      # removes the old versions' images nothing uses any more
```

compose கோப்புகள் கண்டெய்னரின் பதிவை 3 × 10 MB-க்குள் வரம்பிடுகின்றன *(v2.8.3)*, எனவே அது ஒருபோதும் வரம்பின்றி வளராது.

இது உங்களுக்காகத் தானாக நடக்க வேண்டுமென்றால், அதனுடன் [Watchtower](https://containrrr.dev/watchtower/)-ஐ இயக்குங்கள்:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

உங்கள் `./data` கோப்புறை — உள்நுழைவு, அமைப்புகள், வரைபடக் காப்புகள் — இவற்றில் எதனாலும் தொடப்படுவதில்லை.

## நிறுவல் நீக்குதல் / முழுமையாகப் புதிதாகத் தொடங்குதல்

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
உங்கள் `./data` அதனால் தொடப்படுவதில்லை.

சேமித்த உள்நுழைவு, வரைபடங்கள், அமைப்புகளையும் நீக்க — **திரும்பப் பெற முடியாது**, மேலும் `docker compose
down` வேண்டுமென்றே இதைச் *செய்வதில்லை*:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
தற்காலிகமாகச் சேமிக்கப்பட்ட build அடுக்குகளையும் அழிக்க: `docker builder prune`.

## NAS ஆப் ஸ்டோர்கள்: Unraid, UGREEN, Synology, QNAP

**v1.45.0** முதல் இமேஜ் Docker Hub-இலும் வெளியிடப்படுகிறது, எனவே registry பாதையை ஒட்ட வேண்டியதில்லாமல்
**தேடும்போதே** அது தோன்றும்.

- **Unraid** — **Apps** தாவல், **lymow** என்று தேடி, பிறகு Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — Docker ஆப்பில், registry-இல் **lymow** என்று தேடுங்கள், அல்லது
  `appguy77/lymow-toolkit`-ஐப் பெயரால் pull செய்யுங்கள்.
- **Docker Desktop / கட்டளை வரி**:

```bash
docker pull appguy77/lymow-toolkit
```

விரும்பினால் ஒரு பதிப்பை நிலையாக்குங்கள்: `appguy77/lymow-toolkit:1.45.1`.

இவை எதிலும் **நெட்வொர்க் முறையை `host` என அமையுங்கள்**, இயல்புநிலை compose கோப்பைப் போலவே — NAS
bridge-கள் வெளியிடப்பட்ட போர்ட்டை உங்கள் LAN-இன் மற்ற பகுதிக்கு மிகப் பெரும்பாலும் அனுப்புவதில்லை, அப்போது Toolkit
"தொடங்கியது, ஆனால் அணுக முடியவில்லை" என்று தோன்றும். இந்தப் பக்கத்தின் மேலே உள்ள குறிப்பைப் பாருங்கள்.

`ghcr.io/appguy77/lymow-toolkit` இன்னும் வேலை செய்கிறது, compose கோப்பும் Home Assistant
ஆட்-ஆனும் அதையே பயன்படுத்துகின்றன — இரண்டு registry-களிலும் ஒரே இமேஜ், அதே digest-கள். NAS இடைமுகங்கள் Docker Hub-ஐ
மட்டுமே தேட முடியும் என்பதற்காக மட்டுமே அது உள்ளது.

## மேம்பட்டது: எல்லா CPU-களுக்கும் ஒரே இமேஜ்

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
பெரும்பாலானோருக்கு இது தேவையில்லை — சாதாரண `docker compose up -d` ஏற்கெனவே உங்கள் CPU-க்காக உருவாக்குகிறது.
