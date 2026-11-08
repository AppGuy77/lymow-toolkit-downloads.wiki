🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt) · [🇨🇳 简体中文](Install-Windows-zh) · [🇵🇱 Polski](Install-Windows-pl) · [🇭🇷 Hrvatski](Install-Windows-hr) · [🇸🇮 Slovenščina](Install-Windows-sl) · [🇳🇴 Norsk bokmål](Install-Windows-nb) · [🇲🇾 Bahasa Melayu](Install-Windows-ms) · [🇮🇳 தமிழ்](Install-Windows-ta)

# Installera på Windows

Windows 10 eller 11, 64-bitars. Det här är den enklaste installationen — en fil, och den ställer in sig själv som en bakgrundstjänst som alltid är på.

## 1. Ladda ner

Från den **[senaste versionen](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)** hämtar du:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi`

`.msi` är installationsprogrammet för Windows — det enda som publiceras. Windows Defender lämnar det i fred.
Det äldre `.exe`-installationsprogrammet ges inte längre ut; en befintlig `.exe`-installation går över till `.msi` av sig
själv (se **Uppdatera** nedan).

## 2. Installera

Dubbelklicka på `.msi`-filen och följ anvisningarna. Den behöver administratörsrättigheter, eftersom den installerar en Windows-tjänst.

Så här gör den i praktiken:

| Vad | Var |
|---|---|
| Programfiler | `C:\Program Files\Lymow Toolkit` |
| Dina data (inloggning, kartor, säkerhetskopior, inställningar) | `C:\ProgramData\Lymow` |
| Tjänstlogg | `C:\ProgramData\Lymow\logs\service.log` |
| Windows-tjänst | **`LymowToolkit`** — startar automatiskt vid uppstart |
| Brandvägg | Inkommande regler för **TCP 8787-8789 och 8792-8799** (instrumentpanelen: 8787, eller nästa lediga port) och **UDP + TCP 18788-18799** (WiFi-kamerabilden till webbläsare på andra datorer i ditt nätverk), så att telefoner och andra datorer på ditt Wi-Fi kan nå den *(v2.9)* |
| Genvägar | Skrivbord: **Lymow Toolkit** (öppnar instrumentpanelen). Start-menyn: **Lymow Toolkit** och **Lymow Toolkit — Read Me**. Mappen Autostart: **Lymow Tray**, så att Tray startar när du loggar in i Windows |

Det har med sig sin egen Python, `go2rtc` (livekameran) och `cloudflared` — du installerar inget annat.

## 3. Öppna det

Dubbelklicka på genvägen **Lymow Toolkit**, eller gå till:

```
http://localhost:8787
```

Följ sedan **[Första start och inloggning](First-Run-and-Sign-In-sv)**.

Från din **telefon eller en annan dator** på samma Wi-Fi använder du datorns adress i det lokala nätverket i stället — kör `ipconfig` i PowerShell och använd **IPv4 Address**, t.ex. `http://192.168.1.50:8787`. Se **[Fjärråtkomst och din telefon](Remote-Access-and-Phone-sv)**.

## Ikonen i meddelandefältet

**Lymow Tray** är en liten hanterare i meddelandefältet — den startar när du loggar in i Windows och låter dig starta, stoppa och starta om tjänsten samt öppna instrumentpanelen, utan att röra tjänstkonsolen. Den är bara en kontrollpanel: **Toolkit fortsätter köra oavsett om Tray är öppen eller inte**, eftersom det faktiska arbetet görs av tjänsten `LymowToolkit`.

## Håll det igång

Schemalagda klippningar, säkerhetsvakterna och historikinsamlingen körs alla från den här datorn. Tjänsten sköter det automatiskt — den startar vid uppstart och fortsätter köra **utan något öppet fönster och utan någon öppen webbläsarflik**. Stäng bara inte av datorn vid en tidpunkt då du har schemalagt en klippning, och försätt den inte i viloläge. (En dator i viloläge kör inte något schema.)

## Hantera tjänsten manuellt

Om du någon gång behöver det, i en PowerShell **med förhöjda rättigheter**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Loggarna finns i `C:\ProgramData\Lymow\logs\service.log`.

## Uppdatera

Ladda ner den nyare `.msi`-filen och kör den — installera rakt över den gamla, vilken version som helst över vilken annan som helst. Din inloggning, dina kartor och inställningar i `C:\ProgramData\Lymow` behålls. Se **[Uppdatera](Updating-sv)**.

> **Kommer du från en gammal `.exe`-version?** Kör bara `.msi` (eller tryck på **Uppdatera nu**, som laddar ner den). Den
> tar över samma `LymowToolkit`-tjänst och installationsmapp och tar bort den gamla `.exe`-posten från
> Lägg till/ta bort program; dina data behålls. Du behöver inte avinstallera först.

## Avinstallera

Inställningar → Appar → **Lymow Toolkit** → Avinstallera. Se **[Avinstallera](Uninstalling-sv)** — inklusive hur du tar bort dina sparade data, som avinstallationsprogrammet medvetet lämnar kvar.

## Problem?

- **Sidan laddas inte / ”det går inte att nå den här webbplatsen”** → tjänsten kanske inte körs. Kontrollera `Get-Service LymowToolkit`, och se **[Felsökning](Troubleshooting-sv)**.
- **Fungerar på den här datorn men inte från din telefon** → brandvägg eller fel IP-adress. **[Felsökning](Troubleshooting-sv)** går igenom båda.
