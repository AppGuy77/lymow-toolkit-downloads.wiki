🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt) · [🇨🇳 简体中文](Install-Windows-zh) · [🇵🇱 Polski](Install-Windows-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Install-Windows-sl) · [🇳🇴 Norsk bokmål](Install-Windows-nb) · [🇲🇾 Bahasa Melayu](Install-Windows-ms) · [🇮🇳 தமிழ்](Install-Windows-ta)

# Instalacija na Windows

Windows 10 ili 11, 64-bitni. Ovo je najjednostavnija instalacija — jedna datoteka, a sama se postavlja kao
pozadinska usluga koja stalno radi.

## 1. Preuzimanje

S **[najnovijeg izdanja](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
preuzmite:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi`

`.msi` je instalacijski program za Windows — jedini koji se objavljuje. Windows Defender ga ne dira.
Stariji instalacijski program `.exe` više se ne izdaje; postojeća `.exe` instalacija sama prelazi na `.msi`
(pogledajte **Ažuriranje** u nastavku).

## 2. Instalacija

Dvaput kliknite `.msi` i slijedite upute. Potrebna su administratorska prava jer
instalira Windows uslugu.

Evo što stvarno radi:

| Što | Gdje |
|---|---|
| Programske datoteke | `C:\Program Files\Lymow Toolkit` |
| Vaši podaci (prijava, karte, sigurnosne kopije, postavke) | `C:\ProgramData\Lymow` |
| Zapisnik usluge | `C:\ProgramData\Lymow\logs\service.log` |
| Windows usluga | **`LymowToolkit`** — pokreće se automatski pri pokretanju sustava |
| Vatrozid | Dolazna pravila za **TCP 8787-8789 i 8792-8799** (nadzorna ploča: 8787 ili sljedeći slobodni port) i **UDP + TCP 18788-18799** (slika WiFi kamere za preglednike na drugim računalima vaše mreže), kako bi ga telefoni i druga računala na vašoj Wi-Fi mreži mogli dosegnuti *(v2.9)* |
| Prečaci | Radna površina: **Lymow Toolkit** (otvara nadzornu ploču). Izbornik Start: **Lymow Toolkit** i **Lymow Toolkit — Read Me**. Mapa Pokretanje: **Lymow Tray**, pa se ikona u traci pokreće kad se prijavite u Windows |

Sadrži vlastiti Python, `go2rtc` (kamera uživo) i `cloudflared` — ništa drugo ne morate instalirati.

## 3. Otvaranje

Dvaput kliknite prečac **Lymow Toolkit** ili u pregledniku otvorite:

```
http://localhost:8787
```

Zatim slijedite **[Prvo pokretanje i prijava](First-Run-and-Sign-In-hr)**.

S **telefona ili drugog računala** na istoj Wi-Fi mreži umjesto toga koristite LAN adresu računala —
pokrenite `ipconfig` u PowerShellu i koristite **IPv4 Address** (na hrvatskom Windowsu „IPv4 adresa“), npr. `http://192.168.1.50:8787`.
Pogledajte **[Udaljeni pristup i vaš telefon](Remote-Access-and-Phone-hr)**.

## Ikona u traci sustava

**Lymow Tray** mali je upravitelj u traci sustava — pokreće se kad se prijavite u Windows i omogućuje pokretanje,
zaustavljanje i ponovno pokretanje usluge te otvaranje nadzorne ploče, bez otvaranja konzole Usluge.
To je samo upravljačka ploča: **Toolkit radi bez obzira na to je li ikona u traci otvorena**,
jer stvarni posao obavlja usluga `LymowToolkit`.

## Održavanje u radu

Zakazane košnje, sigurnosne zaštite i bilježenje povijesti rade s ovog računala. Usluga se
o tome brine automatski — pokreće se pri pokretanju sustava i radi **bez otvorenog prozora
i bez otvorene kartice preglednika**. Samo ne isključujte računalo u vrijeme za koje ste zakazali
košnju i ne stavljajte ga u stanje mirovanja. (Računalo u stanju mirovanja neće pokrenuti raspored.)

## Ručno upravljanje uslugom

Ako ikad zatreba, u PowerShellu **s administratorskim pravima**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Zapisnici se nalaze u `C:\ProgramData\Lymow\logs\service.log`.

## Ažuriranje

Preuzmite noviji `.msi` i pokrenite ga — instalira se izravno preko postojeće instalacije, bilo koja inačica preko bilo koje
druge. Vaša prijava, karte i postavke u `C:\ProgramData\Lymow` ostaju sačuvane. Pogledajte
**[Ažuriranje](Updating-hr)**.

> **Prelazite sa stare `.exe` inačice?** Samo pokrenite `.msi` (ili pritisnite **Ažuriraj sada**, što ga preuzima). On
> preuzima istu uslugu `LymowToolkit` i instalacijsku mapu te uklanja stari `.exe` unos iz
> Dodaj/ukloni programe; vaši se podaci čuvaju. Nije potrebno najprije deinstalirati.

## Deinstalacija

Postavke → Aplikacije → **Lymow Toolkit** → Deinstaliraj. Pogledajte **[Deinstalacija](Uninstalling-hr)** —
uključujući kako izbrisati spremljene podatke, koje program za deinstalaciju namjerno ne dira.

## Problemi?

- **Stranica se ne učitava / „Ne može se pristupiti ovoj web-lokaciji“** → usluga možda ne radi. Provjerite
  `Get-Service LymowToolkit` i pogledajte **[Rješavanje problema](Troubleshooting-hr)**.
- **Radi na ovom računalu, ali ne s telefona** → vatrozid ili pogrešna IP adresa.
  **[Rješavanje problema](Troubleshooting-hr)** objašnjava oboje korak po korak.
