🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt) · [🇨🇳 简体中文](Install-Windows-zh) · [🇵🇱 Polski](Install-Windows-pl) · [🇭🇷 Hrvatski](Install-Windows-hr) · [🇸🇮 Slovenščina](Install-Windows-sl) · [🇳🇴 Norsk bokmål](Install-Windows-nb) · [🇲🇾 Bahasa Melayu](Install-Windows-ms) · [🇮🇳 தமிழ்](Install-Windows-ta)

# Instalēšana Windows

Windows 10 vai 11, 64 bitu. Šī ir vienkāršākā instalēšana — viens fails, un tas pats iestatās kā
pastāvīgi ieslēgts fona pakalpojums.

## 1. Lejupielādējiet

No **[jaunākā laidiena](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
paņemiet:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi`

`.msi` ir Windows instalētājs — vienīgais, kas tiek publicēts. Windows Defender to netraucē.
Vecākais `.exe` instalētājs vairs netiek izdots; esoša `.exe` instalācija pati pāriet uz `.msi`
(skatiet **Atjaunināšana** zemāk).

## 2. Instalējiet

Veiciet dubultklikšķi uz `.msi` un sekojiet norādēm. Tam vajadzīgas administratora tiesības, jo tas
instalē Windows pakalpojumu.

Lūk, ko tas patiesībā dara:

| Kas | Kur |
|---|---|
| Programmas faili | `C:\Program Files\Lymow Toolkit` |
| Jūsu dati (pieteikšanās, kartes, rezerves kopijas, iestatījumi) | `C:\ProgramData\Lymow` |
| Pakalpojuma žurnāls | `C:\ProgramData\Lymow\logs\service.log` |
| Windows pakalpojums | **`LymowToolkit`** — startē automātiski līdz ar sistēmu |
| Ugunsmūris | Ienākošās kārtulas **TCP 8787-8789 un 8792-8799** (informācijas panelis: 8787 vai nākamais brīvais ports) un **UDP + TCP 18788-18799** (WiFi kameras attēls pārlūkiem citos jūsu tīkla datoros), lai tālruņi un citi datori jūsu Wi-Fi tīklā to varētu sasniegt *(v2.9)* |
| Saīsnes | Darbvirsma: **Lymow Toolkit** (atver informācijas paneli). Izvēlne Sākt: **Lymow Toolkit** un **Lymow Toolkit — Read Me**. Mape Startup: **Lymow Tray**, lai tekne startētu, kad pierakstāties Windows |

Tas ietver savu Python, `go2rtc` (tiešraides kamera) un `cloudflared` — jums nekas cits nav jāinstalē.

## 3. Atveriet

Veiciet dubultklikšķi uz saīsnes **Lymow Toolkit** vai pārlūkprogrammā atveriet:

```
http://localhost:8787
```

Pēc tam sekojiet **[Pirmā palaišana un pierakstīšanās](First-Run-and-Sign-In-lv)**.

No **tālruņa vai cita datora** tajā pašā Wi-Fi tīklā lietojiet datora lokālā tīkla adresi —
palaidiet `ipconfig` programmā PowerShell un izmantojiet **IPv4 Address**, piemēram, `http://192.168.1.50:8787`.
Skatiet **[Attālā piekļuve un jūsu tālrunis](Remote-Access-and-Phone-lv)**.

## Ikona sistēmas teknē

**Lymow Tray** ir mazs sistēmas teknes pārvaldnieks — tas startē, kad pierakstāties Windows, un ļauj startēt,
apturēt un restartēt pakalpojumu, kā arī atvērt informācijas paneli, neaiztiekot pakalpojumu konsoli.
Tas ir tikai vadības panelis: **Toolkit turpina darboties neatkarīgi no tā, vai teknes ikona ir atvērta**,
jo īsto darbu veic pakalpojums `LymowToolkit`.

## Uzturiet to darbībā

Plānotās pļaušanas, drošības aizsargi un vēstures ierakstīšana notiek no šī datora. Pakalpojums
to kārto automātiski — tas startē līdz ar sistēmu un turpina darboties **bez atvērta loga
un bez atvērtas pārlūkprogrammas cilnes**. Tikai neizslēdziet datoru laikā, kad esat ieplānojis
pļaušanu, un neieslēdziet miega režīmu. (Dators miega režīmā grafiku neizpildīs.)

## Pakalpojuma pārvaldība manuāli

Ja kādreiz nepieciešams, **paaugstinātā** (administratora) PowerShell:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Žurnāli atrodas `C:\ProgramData\Lymow\logs\service.log`.

## Atjaunināšana

Lejupielādējiet jaunāko `.msi` un palaidiet to — instalējiet tieši pa virsu, jebkuru versiju pār jebkuru
citu. Jūsu pieteikšanās dati, kartes un iestatījumi mapē `C:\ProgramData\Lymow` tiek saglabāti. Skatiet
**[Atjaunināšana](Updating-lv)**.

> **Nākat no vecas `.exe` versijas?** Vienkārši palaidiet `.msi` (vai nospiediet **Atjaunināt tagad**, kas to lejupielādē). Tas
> pārņem to pašu pakalpojumu `LymowToolkit` un instalācijas mapi un noņem veco `.exe` ierakstu no
> Pievienot/noņemt programmas; jūsu dati tiek saglabāti. Vispirms atinstalēt nav nepieciešams.

## Atinstalēšana

Iestatījumi → Programmas → **Lymow Toolkit** → Atinstalēt. Skatiet **[Atinstalēšana](Uninstalling-lv)** —
tostarp kā dzēst saglabātos datus, kurus atinstalētājs apzināti neaiztiek.

## Problēmas?

- **Lapa neielādējas / „can't reach this site”** → pakalpojums, iespējams, nedarbojas. Pārbaudiet ar
  `Get-Service LymowToolkit` un skatiet **[Problēmu novēršana](Troubleshooting-lv)**.
- **Strādā šajā datorā, bet ne no tālruņa** → ugunsmūris vai nepareiza IP adrese.
  **[Problēmu novēršana](Troubleshooting-lv)** izskaidro abus gadījumus.
