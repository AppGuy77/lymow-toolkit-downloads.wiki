🌐 [🇬🇧 English](Install-Windows) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt) · [🇨🇳 简体中文](Install-Windows-zh) · [🇵🇱 Polski](Install-Windows-pl) · [🇭🇷 Hrvatski](Install-Windows-hr) · [🇸🇮 Slovenščina](Install-Windows-sl) · [🇳🇴 Norsk bokmål](Install-Windows-nb) · [🇲🇾 Bahasa Melayu](Install-Windows-ms) · [🇮🇳 தமிழ்](Install-Windows-ta)

# Installeren op Windows

Windows 10 of 11, 64-bit. Dit is de makkelijkste installatie — één bestand, en het stelt zichzelf in als een
altijd-aan achtergrondservice.

## 1. Downloaden

Pak uit de **[nieuwste versie](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
dit bestand:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi`

De `.msi` is het installatieprogramma voor Windows — het enige dat wordt gepubliceerd. Windows Defender laat het met rust.
Het oudere `.exe`-installatieprogramma wordt niet meer uitgebracht; een bestaande `.exe`-installatie stapt vanzelf over op de `.msi`
(zie **Bijwerken** hieronder).

## 2. Installeren

Dubbelklik op de `.msi` en volg de stappen. Het heeft beheerdersrechten nodig, omdat het een
Windows-service installeert.

Dit is wat het precies doet:

| Wat | Waar |
|---|---|
| Programmabestanden | `C:\Program Files\Lymow Toolkit` |
| Je gegevens (login, kaarten, back-ups, instellingen) | `C:\ProgramData\Lymow` |
| Servicelog | `C:\ProgramData\Lymow\logs\service.log` |
| Windows-service | **`LymowToolkit`** — start automatisch bij het opstarten |
| Firewall | Inkomende regels voor **TCP 8787-8789 en 8792-8799** (het dashboard: 8787, of de volgende vrije poort) en **UDP + TCP 18788-18799** (het WiFi-camerabeeld voor browsers op andere pc's in je netwerk), zodat telefoons en andere pc's op je wifi erbij kunnen *(v2.9)* |
| Snelkoppelingen | Bureaublad: **Lymow Toolkit** (opent het dashboard). Startmenu: **Lymow Toolkit** en **Lymow Toolkit — Read Me**. Map Opstarten: **Lymow Tray**, zodat het systeemvakpictogram start wanneer je je aanmeldt bij Windows |

Het bevat zijn eigen Python, `go2rtc` (de livecamera) en `cloudflared` — je hoeft verder niets te installeren.

## 3. Openen

Dubbelklik op de snelkoppeling **Lymow Toolkit**, of ga in je browser naar:

```
http://localhost:8787
```

Volg daarna **[Eerste keer starten en inloggen](First-Run-and-Sign-In-nl)**.

Vanaf je **telefoon of een andere pc** op dezelfde wifi gebruik je in plaats daarvan het LAN-adres van de computer —
voer `ipconfig` uit in PowerShell en gebruik het **IPv4-adres**, bijvoorbeeld `http://192.168.1.50:8787`.
Zie **[Toegang op afstand en je telefoon](Remote-Access-and-Phone-nl)**.

## Het systeemvakpictogram

**Lymow Tray** is een klein beheerprogramma in het systeemvak — het start wanneer je je aanmeldt bij Windows en laat je de service
starten, stoppen en herstarten en het dashboard openen, zonder dat je de Services-console hoeft aan te raken.
Het is alleen een bedieningspaneel: **de Toolkit blijft draaien of het systeemvakpictogram nu open is of niet**,
omdat het echte werk door de service `LymowToolkit` wordt gedaan.

## Laat het draaien

Geplande maaibeurten, de veiligheidsbewakingen en het vastleggen van de geschiedenis draaien allemaal vanaf deze
computer. De service regelt dat automatisch — hij start bij het opstarten en blijft draaien **zonder open venster
en zonder open browsertabblad**. Zet de computer alleen niet uit op een moment waarop je een maaibeurt hebt
gepland, en zet hem niet in slaapstand. (Een computer die slaapt, voert geen planning uit.)

## De service handmatig beheren

Mocht het ooit nodig zijn, in een PowerShell **met beheerdersrechten**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

De logs staan in `C:\ProgramData\Lymow\logs\service.log`.

## Bijwerken

Download de nieuwere `.msi` en voer die uit — installeer gewoon over de oude heen, elke versie over elke
andere. Je login, kaarten en instellingen in `C:\ProgramData\Lymow` blijven bewaard. Zie
**[Bijwerken](Updating-nl)**.

> **Kom je van een oude `.exe`-build?** Voer gewoon de `.msi` uit (of druk op **Nu bijwerken**, dat hem downloadt). Hij
> neemt dezelfde service `LymowToolkit` en installatiemap over en verwijdert het oude `.exe`-item uit
> Apps en onderdelen; je gegevens blijven bewaard. Je hoeft niet eerst te verwijderen.

## Verwijderen

Instellingen → Apps → **Lymow Toolkit** → Verwijderen. Zie **[Verwijderen](Uninstalling-nl)** —
inclusief hoe je je opgeslagen gegevens wist, die het verwijderprogramma bewust laat staan.

## Problemen?

- **Pagina laadt niet / „kan deze site niet bereiken”** → mogelijk draait de service niet. Controleer
  `Get-Service LymowToolkit` en zie **[Problemen oplossen](Troubleshooting-nl)**.
- **Werkt op deze pc, maar niet vanaf je telefoon** → firewall of verkeerd IP-adres.
  **[Problemen oplossen](Troubleshooting-nl)** loopt beide met je door.
