🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt) · [🇨🇳 简体中文](Uninstalling-zh) · [🇵🇱 Polski](Uninstalling-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Uninstalling-sl) · [🇳🇴 Norsk bokmål](Uninstalling-nb) · [🇲🇾 Bahasa Melayu](Uninstalling-ms) · [🇮🇳 தமிழ்](Uninstalling-ta)

# Deinstalacija

Svaka platforma odvaja **uklanjanje programa** od **brisanja vaših podataka** (prijava, sigurnosne kopije
karata, postavke, povijest). Uklanjanje programa namjerno ne dira vaše podatke, pa ponovna
instalacija nastavlja ondje gdje ste stali. Brisanje podataka zaseban je, namjeran korak — i
**nepovratan** je.

> **Deinstalacija Toolkita ne dira vašu kosilicu.** Vaše karte, zone i vlastite postavke
> kosilice nalaze se na kosilici i na vašem Lymow računu. Rasporedi koje ste izradili *u Toolkitu*
> prestaju se pokretati jer se izvode s vašeg računala — ali na rasporede izrađene u službenoj
> aplikaciji Lymow to ne utječe.

## Windows

1. Postavke → **Aplikacije** → **Lymow Toolkit** → **Deinstaliraj**.

Time se zaustavlja i uklanja usluga `LymowToolkit`, programske datoteke, prečaci i
pravilo vatrozida.

2. Da biste izbrisali i svoje podatke — **nepovratno**:

```
C:\ProgramData\Lymow
```

Izbrišite tu mapu. Program za deinstalaciju namjerno je čuva.

## macOS

Od verzije **v1.44.0** macOS instalira pozadinsku uslugu i aplikaciju na radnoj površini, pa deinstalacija zahtijeva
`sudo` — i mora se pokrenuti iz **stvarne instalacijske mape**, a to je `/usr/local/lymow-toolkit` ako
se instalacijski program tijekom instalacije sam premjestio onamo.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Zatim izbrišite i samu instalacijsku mapu.

Ako preskočite `uninstall.sh`, pozadinska usluga ostaje: postavljena je da se sama ponovno pokreće, pa
bi se pri svakom pokretanju računala nastavila pokretati iz mape koju ste izbrisali.

Na **starijim verzijama** (prije v1.44.0) usluge nije bilo — `bash uninstall.sh` bez `sudo`
bio je dovoljan, a zatim ste samo izbrisali mapu `lymow-mac`.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Zatim uklonite mapu `lymow-ubuntu` ako je želite potpuno ukloniti.

## Docker

Zaustavite i uklonite spremnik zajedno sa slikama koje je izgradio:

```bash
docker compose down --rmi all
```

Vaša mapa **`./data`** time ostaje netaknuta. Da biste izbrisali i spremljenu prijavu, karte i
postavke — **nepovratno**, a `docker compose down` to namjerno *ne* radi umjesto vas:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

Za potpuno čist početak očistite i predmemorirane slojeve izgradnje:

```bash
docker builder prune
```

## Home Assistant

Na stranici aplikacije Lymow Toolkit kliknite **Deinstaliraj**. Time se uklanjaju aplikacija i njezini podaci zajedno.

Da biste prestali pratiti i repozitorij: **Postavke → Aplikacije → Instaliraj aplikaciju → ⋮ → Repozitoriji** →
uklonite `https://github.com/AppGuy77/lymow-toolkit-downloads`.

*(Home Assistant 2026.2 preimenovao je **Dodatke** u **Aplikacije**. Na starijoj verziji taj izbornik je
**Postavke → Dodaci → Trgovina dodataka → ⋮ → Repozitoriji**.)*

## Najprije sigurnosna kopija

Ako postoji ikakva šansa da se vratite, ono što vrijedi sačuvati su vaše **sigurnosne kopije karata**. U
**[Postavke](Settings-Tab-hr)** → Karte upotrijebite **Napravi sigurnosnu kopiju povezane kosilice** da biste spremili točku vraćanja u oblaku
za svaku kartu prije nego što bilo što izbrišete — ostaju na vašem računu i mogu se kasnije vratiti,
čak i na novu instalaciju. Pogledajte **[Karte, zone i sigurnosne kopije](Maps-Zones-and-Backups-hr)**.
