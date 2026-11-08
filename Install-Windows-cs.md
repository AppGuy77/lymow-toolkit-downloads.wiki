🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt) · [🇨🇳 简体中文](Install-Windows-zh) · [🇵🇱 Polski](Install-Windows-pl) · [🇭🇷 Hrvatski](Install-Windows-hr) · [🇸🇮 Slovenščina](Install-Windows-sl) · [🇳🇴 Norsk bokmål](Install-Windows-nb) · [🇲🇾 Bahasa Melayu](Install-Windows-ms) · [🇮🇳 தமிழ்](Install-Windows-ta)

# Instalace na Windows

Windows 10 nebo 11, 64bitové. Jde o nejjednodušší instalaci — jeden soubor, který se sám nastaví jako
trvale běžící služba na pozadí.

## 1. Stažení

Z **[nejnovější verze](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
si stáhněte:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi`

Soubor `.msi` je instalátor pro Windows — jediný, který se vydává. Windows Defender ho nechává na pokoji.
Starší instalátor `.exe` se už nevydává; stávající instalace `.exe` přejde na `.msi` sama
(viz **Aktualizace** níže).

## 2. Instalace

Poklepejte na soubor `.msi` a postupujte podle pokynů. Vyžaduje oprávnění správce, protože
instaluje službu Windows.

Co ve skutečnosti udělá:

| Co | Kde |
|---|---|
| Programové soubory | `C:\Program Files\Lymow Toolkit` |
| Vaše data (přihlášení, mapy, zálohy, nastavení) | `C:\ProgramData\Lymow` |
| Protokol služby | `C:\ProgramData\Lymow\logs\service.log` |
| Služba Windows | **`LymowToolkit`** — spouští se automaticky při startu systému |
| Firewall | Příchozí pravidla pro **TCP 8787-8789 a 8792-8799** (dashboard: 8787, nebo další volný port) a **UDP + TCP 18788-18799** (obraz WiFi kamery pro prohlížeče na dalších počítačích ve vaší síti), aby se k němu dostaly telefony a další počítače ve vaší Wi-Fi *(v2.9)* |
| Zástupci | Plocha: **Lymow Toolkit** (otevře dashboard). Nabídka Start: **Lymow Toolkit** a **Lymow Toolkit — Read Me**. Složka Po spuštění: **Lymow Tray**, takže se ikona v oznamovací oblasti spustí, když se přihlásíte do Windows |

Obsahuje vlastní Python, `go2rtc` (živá kamera) a `cloudflared` — nic dalšího neinstalujete.

## 3. Otevření

Poklepejte na zástupce **Lymow Toolkit** nebo v prohlížeči otevřete:

```
http://localhost:8787
```

Pak pokračujte podle **[Prvního spuštění a přihlášení](First-Run-and-Sign-In-cs)**.

Z **telefonu nebo jiného počítače** ve stejné Wi-Fi použijte místo toho adresu počítače v místní síti —
spusťte v PowerShellu `ipconfig` a použijte hodnotu **IPv4 Address**, např. `http://192.168.1.50:8787`.
Viz **[Vzdálený přístup a váš telefon](Remote-Access-and-Phone-cs)**.

## Ikona v oznamovací oblasti

**Lymow Tray** je malý správce v oznamovací oblasti — spouští se, když se přihlásíte do Windows, a umožňuje službu spustit,
zastavit a restartovat a otevřít dashboard, aniž byste sahali na konzoli Služby.
Je to jen ovládací panel: **Toolkit běží bez ohledu na to, zda je Lymow Tray otevřený**,
protože skutečnou práci dělá služba `LymowToolkit`.

## Nechte ho běžet

Plánovaná sekání, bezpečnostní pojistky i záznam historie běží z tohoto počítače.
Služba se o to stará automaticky — spouští se při startu systému a běží dál **bez otevřeného
okna i bez otevřené karty prohlížeče**. Jen počítač nevypínejte v době, na kterou máte naplánované
sekání, a neuspávejte ho. (Uspaný počítač plán nespustí.)

## Ruční správa služby

Pokud to někdy budete potřebovat, v PowerShellu **spuštěném jako správce**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Protokoly najdete v `C:\ProgramData\Lymow\logs\service.log`.

## Aktualizace

Stáhněte novější `.msi` a spusťte ho — instalujte rovnou přes stávající verzi, libovolnou verzi přes
libovolnou jinou. Vaše přihlášení, mapy a nastavení v `C:\ProgramData\Lymow` zůstanou zachovány. Viz
**[Aktualizace](Updating-cs)**.

> **Přecházíte ze staré verze `.exe`?** Stačí spustit `.msi` (nebo stisknout **Aktualizovat nyní**, které ho stáhne). Ten
> převezme stejnou službu `LymowToolkit` i instalační složku a odstraní starou položku `.exe` z
> Přidat nebo odebrat programy; vaše data zůstanou zachována. Nejprve nic odinstalovávat nemusíte.

## Odinstalace

Nastavení → Aplikace → **Lymow Toolkit** → Odinstalovat. Viz **[Odinstalace](Uninstalling-cs)** —
včetně toho, jak smazat uložená data, která odinstalátor záměrně ponechává.

## Potíže?

- **Stránka se nenačte / „can't reach this site“** → služba možná neběží. Zkontrolujte
  `Get-Service LymowToolkit` a podívejte se do **[Řešení potíží](Troubleshooting-cs)**.
- **Funguje na tomto počítači, ale ne z telefonu** → firewall nebo špatná IP adresa.
  **[Řešení potíží](Troubleshooting-cs)** provede obojím.
