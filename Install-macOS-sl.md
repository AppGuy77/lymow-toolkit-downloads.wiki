🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt) · [🇨🇳 简体中文](Install-macOS-zh) · [🇵🇱 Polski](Install-macOS-pl) · [🇭🇷 Hrvatski](Install-macOS-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Install-macOS-nb) · [🇲🇾 Bahasa Melayu](Install-macOS-ms) · [🇮🇳 தமிழ்](Install-macOS-ta)

# Namestitev na macOS

Deluje na računalnikih Mac z **Apple Silicon** (serija M / serija A) in z **Intelom**.

## 1. Prenesite in razpakirajte

Iz **[najnovejše izdaje](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
prenesite **`lymow-mac-vX.Y.Z.tar.gz`** in ga razpakirajte (dvoklik ali `tar xzf`). Dobili boste
mapo `lymow-mac`.

## 2. Namestite

Odprite **Terminal**, se s `cd` premaknite v to mapo in zaženite:

```bash
sudo bash install.sh
```

### Zakaj je za to potreben `sudo`

Nihče ne bi smel brez razloga dajati skrbniških pravic, zato je tu natančen razlog.

macOS ima funkcijo zasebnosti z imenom **Dostop do lokalnega omrežja** (Local Network), ki aplikacijam prepreči komunikacijo z drugimi
napravami v vašem omrežju, razen če jih odobrite. Kamera v živo vaše kosilnice je natanko to:
neposredna povezava s tega Maca do kosilnice v vašem Wi-Fi omrežju.

macOS za to odobritev *vpraša* samo pri nekaterih vrstah povezav, kamera pa ni
med njimi. Če je Toolkit nameščen kot običajna aplikacija v ozadju, sistem njegovo povezavo do kosilnice
zavrne, še preden zapusti Mac — sporočeno kot **»No route to host«** — in v Sistemskih nastavitvah
ni ničesar, kar bi lahko vklopili. Kamera potem za vedno odpove v omrežju, ki
deluje povsem brezhibno.

Za storitve v ozadju, nameščene s `sudo`, ta omejitev ne velja. To je ves
razlog.

`sudo` se uporabi **samo** za namestitev Toolkita in njegove storitve v ozadju (v `/Library/LaunchDaemons`) ter
aplikacije na namizju. Tudi ročni zagon Toolkita iz Terminala potrebuje `sudo` *(v2.10.4)*. Nič se nikamor ne pošilja, nobena druga programska oprema se ne namesti za ves sistem in
`sudo bash uninstall.sh` vse to odstrani.

### Lahko se premakne sam, in to namenoma

Če ste ga razpakirali v **Prenosi** (Downloads), **Namizje** (Desktop) ali **Dokumenti** (Documents) — ali, od v2.10.4, kjer koli drugje v domači
mapi — se namestitveni program kopira v `/usr/local/lymow-toolkit` in nadaljuje od tam; vaša prijava, nastavitve in
zemljevidi gredo z njim. macOS storitvam v ozadju prepreči
branje teh map — celo kot root — zato se Toolkit, nameščen v eni od njih, ne bi mogel nikoli zagnati. Ko se premakne,
vam to pove. Nato prava namestitev živi tam, razpakirano kopijo pa lahko
izbrišete.

Namestitveni program prenese tudi majhen pomožni program za kamero **go2rtc** (potreben za kamero v živo prek Wi-Fi) in podprt
**Python**, če ga vaš Mac nima. Nič drugega se ne namesti za ves sistem.

## 3. Odprite ga

Toolkit **že teče** — zažene se ob zagonu sistema in se sam znova zažene, če se ustavi, enako
kot različici za Windows in Linux.

Dvokliknite **Lymow Toolkit** na namizju. Odpre **http://127.0.0.1:8787** in najprej zažene
storitev, če je ustavljena. Nato sledite
**[Prvi zagon in prijava](First-Run-and-Sign-In-sl)**.

Z **iPhona/iPada** v istem Wi-Fi omrežju uporabite povezavo `http://<your-Mac's-IP>:8787`, ki jo je
izpisal `install.sh`, nato pa s QR v aplikaciji → **Dodaj na začetni zaslon** shranite Toolkit kot gumb
aplikacije. (IP najdete pod meni Apple → Sistemske nastavitve → Wi-Fi → Podrobnosti.) Če macOS vpraša, ali naj dovoli
dohodne povezave, kliknite **Dovoli** (Allow).

## Ustavitev

Uporabite gumb **Zaustavi** v Toolkitu, poleg gumba Odjava. Najprej vpraša, ker medtem ko je
Toolkit izklopljen, kosilnice nič ne nadzoruje — ni opozoril, ni samodejnega nadaljevanja, ni samodejnega varnostnega premora.

Znova ga zaženite iz aplikacije **Lymow Toolkit** na namizju. Tudi ponovni zagon Maca ga znova
zažene; zaustavitev ga ne onemogoči.

## Prijava z Googlom ali Applom

Prijava z e-pošto in geslom preprosto deluje. **»Prijava z Googlom«** in **»Prijava z Applom«** potrebujeta
brskalnik, ki ujame odgovor prijave, in `install.sh` to nastavi namesto vas:

- Zgradi majhno pomožno aplikacijo — **»Lymow Sign-In.app«**, ustvarjeno kar na vašem Macu med
  namestitvijo — ki ujame odgovor. Prvič vas brskalnik vpraša za dovoljenje, da odpre
  **»Lymow Sign-In«**: dovolite in označite **Vedno dovoli** (Always allow), da nikoli več ne vpraša.
  `install.sh` izpiše `[2b] macOS — Google/Apple sign-in handler registered`.
- Tudi odpiranje nadzorne plošče **s telefona ali drugega računalnika** deluje: Toolkit
  opazi, da niste na samem Macu, in namesto tega prikaže brskalnik za prijavo kar v
  nadzorni plošči.

Več podrobnosti: **[Prvi zagon in prijava](First-Run-and-Sign-In-sl)**.

## Neobvezno: ikona aplikacije za klik

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Odprite `.dmg` in povlecite aplikacijo v mapo Aplikacije.

## Da ostane zagnan

Od **v1.44.0** macOS teče kot storitev v ozadju, enako kot Windows in Linux. Zažene se ob
zagonu sistema, se sam znova zažene, če se ustavi, in ne potrebuje odprtega okna Terminala. To je pomembno,
ker **načrtovane košnje in varnostna varovala delujejo samo, medtem ko Toolkit teče**.

Pred v1.44.0 je tekel samo, dokler je bilo okno Terminala odprto, in se po ponovnem zagonu nikoli ni vrnil,
zato se je nadzor ustavil brez opozorila. Če imate starejšo različico, posodobitev to
odpravi.

Mac mora ostati buden, da lahko nadzoruje. Če vaš preide v stanje spanja, razmislite o tem, da Toolkit zaženete na
vedno vklopljeni napravi: Raspberry Pi, NAS ali Home Assistant. Glejte
**[Namestitev z Dockerjem](Install-Docker-sl)** in
**[Namestitev aplikacije za HA (dodatek)](Install-Home-Assistant-sl)**.

Toolkitu ni več treba biti v istem omrežju kot kosilnica — vse razen
brezplačne poti kamere prek Wi-Fi teče prek oblaka. Glejte **[Zavihek Daljinsko](Remote-Tab-sl)**, kaj
to pomeni za porabo podatkov kamere.

## Zahteve

Samo macOS in internetna povezava. Toolkit potrebuje **Python 3.10 ali novejši** in pomožni program za kamero **go2rtc**;
`install.sh` ju najde, če ju imate, in ju prenese, če ju nimate — nič se ne namesti
za ves sistem in nikoli vas ne prosi, da kar koli poiščete sami.

(Apple priloži Python 3.9, ki je prestar. Namestitveni program to opazi in prenese podprto različico
v svojo mapo, namesto da bi posegal v vaš sistem.)

Povezava od zunaj potrebuje majhen pomožni program, ki se prenese na enak način — v ozadju,
z zapisom o tem, kaj je naredil, v `vendor/cloudflared/install.log`. Če se ta prenos ne konča,
ga Toolkit namesti sam ob naslednjem zagonu (v1.46.3 in novejše), zato dostopa od zunaj nikoli
ni treba znova nameščati. Glejte **[Oddaljeni dostop in telefon](Remote-Access-and-Phone-sl)**.

Imate raje vsebnik? Namesto tega uporabite prenos za **[Docker](Install-Docker-sl)**.

## Posodabljanje

Od v1.44.0 vam Toolkit sporoči, ko izide nova različica, in jo lahko namesti namesto vas —
zavihek **Posodobitve** ali ⚠️ v glavi. Če želite posodobiti ročno, prenesite novejšo
izdajo `lymow-mac` in znova zaženite `sudo bash install.sh`; ta ponovno uporabi vašo prijavo in varnostne kopije.
Glejte **[Posodabljanje](Updating-sl)**.

## Odstranjevanje

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Zaženite ga iz prave namestitvene mape — `/usr/local/lymow-toolkit`, če se je namestitveni program premaknil
tja. Poleg datotek odstrani tudi storitev v ozadju in aplikacijo na namizju.

Glejte **[Odstranjevanje](Uninstalling-sl)**.
