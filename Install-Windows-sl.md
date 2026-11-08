🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt) · [🇨🇳 简体中文](Install-Windows-zh) · [🇵🇱 Polski](Install-Windows-pl) · [🇭🇷 Hrvatski](Install-Windows-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Install-Windows-nb) · [🇲🇾 Bahasa Melayu](Install-Windows-ms) · [🇮🇳 தமிழ்](Install-Windows-ta)

# Namestitev na Windows

Windows 10 ali 11, 64-bitni. To je najlažja namestitev — ena datoteka, ki se sama nastavi kot
storitev, ki ves čas teče v ozadju.

## 1. Prenos

Iz **[najnovejše izdaje](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
prenesite:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi`

`.msi` je namestitveni program za Windows — edini, ki je objavljen. Windows Defender ga pusti pri miru.
Starejši namestitveni program `.exe` ne izhaja več; obstoječa namestitev `.exe` sama preide na `.msi`
(glejte **Posodabljanje** spodaj).

## 2. Namestitev

Dvokliknite `.msi` in sledite navodilom. Potrebuje skrbniške pravice, ker
namesti storitev Windows.

Kaj dejansko naredi:

| Kaj | Kje |
|---|---|
| Programske datoteke | `C:\Program Files\Lymow Toolkit` |
| Vaši podatki (prijava, zemljevidi, varnostne kopije, nastavitve) | `C:\ProgramData\Lymow` |
| Dnevnik storitve | `C:\ProgramData\Lymow\logs\service.log` |
| Storitev Windows | **`LymowToolkit`** — samodejno se zažene ob zagonu sistema |
| Požarni zid | Dohodna pravila za **TCP 8787-8789 in 8792-8799** (nadzorna plošča: 8787 ali naslednja prosta vrata) in **UDP + TCP 18788-18799** (slika kamere prek WiFi za brskalnike na drugih računalnikih v vašem omrežju), da ga telefoni in drugi računalniki v vašem Wi-Fi lahko dosežejo *(v2.9)* |
| Bližnjice | Namizje: **Lymow Toolkit** (odpre nadzorno ploščo). Meni Start: **Lymow Toolkit** in **Lymow Toolkit — Read Me**. Mapa Zagon: **Lymow Tray**, tako da se Tray zažene, ko se prijavite v Windows |

Vključuje svoj Python, `go2rtc` (kamera v živo) in `cloudflared` — ničesar drugega vam ni treba nameščati.

## 3. Odprite ga

Dvokliknite bližnjico **Lymow Toolkit** ali v brskalniku odprite:

```
http://localhost:8787
```

Nato sledite navodilom **[Prvi zagon in prijava](First-Run-and-Sign-In-sl)**.

S **telefona ali drugega računalnika** v istem Wi-Fi namesto tega uporabite naslov računalnika v lokalnem omrežju —
v PowerShellu zaženite `ipconfig` in uporabite **IPv4 Address**, npr. `http://192.168.1.50:8787`.
Glejte **[Oddaljeni dostop in vaš telefon](Remote-Access-and-Phone-sl)**.

## Ikona v sistemski vrstici

**Lymow Tray** je majhen upravitelj v sistemski vrstici — zažene se, ko se prijavite v Windows, in vam omogoča zagon,
ustavitev in ponovni zagon storitve ter odpiranje nadzorne plošče, ne da bi se dotaknili konzole Storitve.
Je le upravljalna plošča: **Toolkit deluje ne glede na to, ali je Tray odprt**,
saj dejansko delo opravlja storitev `LymowToolkit`.

## Naj deluje

Načrtovane košnje, varovala in beleženje zgodovine tečejo s tega računalnika. Za to
samodejno poskrbi storitev — zažene se ob zagonu sistema in teče **brez odprtega okna in brez
odprtega zavihka brskalnika**. Le računalnika ne izklopite takrat, ko imate načrtovano
košnjo, in ga ne pošiljajte v stanje spanja. (Računalnik, ki spi, urnika ne sproži.)

## Ročno upravljanje storitve

Če bi bilo kdaj treba, v **povišanem** PowerShellu:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Dnevniki so v `C:\ProgramData\Lymow\logs\service.log`.

## Posodabljanje

Prenesite novejši `.msi` in ga zaženite — namestite ga kar čez obstoječo, katero koli različico čez katero koli
drugo. Vaša prijava, zemljevidi in nastavitve v `C:\ProgramData\Lymow` ostanejo. Glejte
**[Posodabljanje](Updating-sl)**.

> **Prehajate s stare različice `.exe`?** Preprosto zaženite `.msi` (ali pritisnite **Posodobi zdaj**, ki ga prenese). Ta
> prevzame isto storitev `LymowToolkit` in namestitveno mapo ter odstrani stari vnos `.exe` iz
> Dodaj/odstrani programe; vaši podatki se ohranijo. Predhodna odstranitev ni potrebna.

## Odstranjevanje

Nastavitve → Aplikacije → **Lymow Toolkit** → Odstrani. Glejte **[Odstranjevanje](Uninstalling-sl)** —
tudi o tem, kako izbrišete shranjene podatke, ki jih program za odstranitev namenoma pusti pri miru.

## Težave?

- **Stran se ne naloži / »te strani ni mogoče doseči«** → storitev morda ne teče. Preverite
  `Get-Service LymowToolkit` in si oglejte **[Odpravljanje težav](Troubleshooting-sl)**.
- **Deluje na tem računalniku, s telefona pa ne** → požarni zid ali napačen naslov IP.
  **[Odpravljanje težav](Troubleshooting-sl)** opiše oboje.
