🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt) · [🇨🇳 简体中文](Install-Windows-zh) · [🇵🇱 Polski](Install-Windows-pl) · [🇭🇷 Hrvatski](Install-Windows-hr) · [🇸🇮 Slovenščina](Install-Windows-sl) · [🇳🇴 Norsk bokmål](Install-Windows-nb) · [🇲🇾 Bahasa Melayu](Install-Windows-ms) · [🇮🇳 தமிழ்](Install-Windows-ta)

# Installer på Windows

Windows 10 eller 11, 64-bit. Dette er den nemmeste installation — én fil, og den sætter sig selv op som en baggrundstjeneste, der altid kører.

## 1. Hent

Fra den **[nyeste version](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)** henter du:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi`

`.msi`-filen er installationsprogrammet til Windows — det eneste, der udgives. Windows Defender lader den være i fred. Det ældre `.exe`-installationsprogram udgives ikke længere; en eksisterende `.exe`-installation skifter af sig selv til `.msi` (se **Opdatering** nedenfor).

## 2. Installer

Dobbeltklik på `.msi`-filen, og følg anvisningerne. Den kræver administratorrettigheder, fordi den installerer en Windows-tjeneste.

Her er, hvad den faktisk gør:

| Hvad | Hvor |
|---|---|
| Programfiler | `C:\Program Files\Lymow Toolkit` |
| Dine data (login, kort, sikkerhedskopier, indstillinger) | `C:\ProgramData\Lymow` |
| Tjenestelog | `C:\ProgramData\Lymow\logs\service.log` |
| Windows-tjeneste | **`LymowToolkit`** — starter automatisk ved opstart |
| Firewall | Indgående regler for **TCP 8787-8789 og 8792-8799** (dashboardet: 8787 eller den næste ledige port) og **UDP + TCP 18788-18799** (WiFi-kamerabilledet til browsere på andre pc'er i dit netværk), så telefoner og andre pc'er på dit Wi-Fi kan nå den *(v2.9)* |
| Genveje | Skrivebord: **Lymow Toolkit** (åbner dashboardet). Startmenu: **Lymow Toolkit** og **Lymow Toolkit — Read Me**. Mappen Start: **Lymow Tray**, så Lymow Tray starter, når du logger på Windows |

Den medbringer sin egen Python, `go2rtc` (livekameraet) og `cloudflared` — du skal ikke installere andet.

## 3. Åbn det

Dobbeltklik på genvejen **Lymow Toolkit**, eller gå til:

```
http://localhost:8787
```

Følg derefter **[Første start og login](First-Run-and-Sign-In-da)**.

Fra din **telefon eller en anden pc** på samme Wi-Fi bruger du computerens LAN-adresse i stedet — kør `ipconfig` i PowerShell, og brug **IPv4 Address**, f.eks. `http://192.168.1.50:8787`. Se **[Fjernadgang og din telefon](Remote-Access-and-Phone-da)**.

## Ikonet i proceslinjen

**Lymow Tray** er et lille program i systembakken — det starter, når du logger på Windows, og lader dig starte, stoppe og genstarte tjenesten samt åbne dashboardet uden at røre konsollen Tjenester. Det er bare et kontrolpanel: **Toolkittet kører videre, uanset om Lymow Tray er åbent eller ej**, for det egentlige arbejde udføres af tjenesten `LymowToolkit`.

## Lad det køre

Planlagte klipninger, sikkerhedsvagterne og opsamling af historik kører alt sammen fra denne computer. Tjenesten klarer det automatisk — den starter ved opstart og bliver ved med at køre **uden et åbent vindue og uden en åben browserfane**. Du skal bare ikke slukke computeren på et tidspunkt, hvor du har planlagt en klipning, og ikke sætte den i dvale. (En maskine i dvale udløser ingen tidsplan.)

## Styr tjenesten manuelt

Hvis du får brug for det, i en PowerShell **kørt som administrator**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Logfilerne ligger i `C:\ProgramData\Lymow\logs\service.log`.

## Opdatering

Hent den nyere `.msi` og kør den — installer direkte oven på den gamle, en hvilken som helst version over en hvilken som helst anden. Dit login, dine kort og dine indstillinger i `C:\ProgramData\Lymow` bevares. Se **[Opdatering](Updating-da)**.

> **Kommer du fra en gammel `.exe`-version?** Kør bare `.msi`-filen (eller tryk på **Opdater nu**, som henter den). Den
> overtager den samme `LymowToolkit`-tjeneste og installationsmappe og fjerner den gamle `.exe`-post fra
> Tilføj/fjern programmer; dine data bevares. Du behøver ikke afinstallere først.

## Afinstallation

Indstillinger → Apps → **Lymow Toolkit** → Afinstaller. Se **[Afinstallation](Uninstalling-da)** — inklusive hvordan du sletter dine gemte data, som afinstallationsprogrammet med vilje lader være.

## Problemer?

- **Siden indlæses ikke / „kan ikke få forbindelse til webstedet“** → tjenesten kører muligvis ikke. Tjek `Get-Service LymowToolkit`, og se **[Fejlfinding](Troubleshooting-da)**.
- **Virker på denne pc, men ikke fra din telefon** → firewall eller forkert IP-adresse. **[Fejlfinding](Troubleshooting-da)** gennemgår begge dele.
