🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt) · [🇨🇳 简体中文](Install-Windows-zh) · [🇵🇱 Polski](Install-Windows-pl) · [🇭🇷 Hrvatski](Install-Windows-hr) · [🇸🇮 Slovenščina](Install-Windows-sl) · [🇳🇴 Norsk bokmål](Install-Windows-nb) · [🇲🇾 Bahasa Melayu](Install-Windows-ms) · [🇮🇳 தமிழ்](Install-Windows-ta)

# Installation unter Windows

Windows 10 oder 11, 64-Bit. Das ist die einfachste Installation — eine Datei, und sie richtet sich selbst
als dauerhaften Hintergrunddienst ein.

## 1. Herunterladen

Hol dir aus der **[neuesten Version](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
diese Datei:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi`

Die `.msi` ist der Windows-Installer — der einzige, der veröffentlicht wird. Windows Defender lässt sie in Ruhe.
Der ältere `.exe`-Installer wird nicht mehr veröffentlicht; eine bestehende `.exe`-Installation wechselt von selbst
auf die `.msi` (siehe **Aktualisieren** unten).

## 2. Installieren

Doppelklicke die `.msi` und folge den Anweisungen. Sie braucht Administratorrechte, weil sie einen
Windows-Dienst installiert.

Das passiert dabei tatsächlich:

| Was | Wo |
|---|---|
| Programmdateien | `C:\Program Files\Lymow Toolkit` |
| Deine Daten (Anmeldung, Karten, Sicherungen, Einstellungen) | `C:\ProgramData\Lymow` |
| Dienstprotokoll | `C:\ProgramData\Lymow\logs\service.log` |
| Windows-Dienst | **`LymowToolkit`** — startet automatisch beim Hochfahren |
| Firewall | Eingehende Regeln für **TCP 8787-8789 und 8792-8799** (das Dashboard: 8787 oder der nächste freie Port) und **UDP + TCP 18788-18799** (das WLAN-Kamerabild für Browser auf anderen PCs in deinem Netzwerk), damit Handys und andere PCs in deinem WLAN es erreichen *(v2.9)* |
| Verknüpfungen | Desktop: **Lymow Toolkit** (öffnet das Dashboard). Startmenü: **Lymow Toolkit** und **Lymow Toolkit — Read Me**. Autostart-Ordner: **Lymow Tray**, damit das Tray startet, wenn du dich bei Windows anmeldest |

Es bringt sein eigenes Python, `go2rtc` (die Live-Kamera) und `cloudflared` mit — du musst nichts weiter installieren.

## 3. Öffnen

Doppelklicke die Verknüpfung **Lymow Toolkit** oder öffne im Browser:

```
http://localhost:8787
```

Dann folge **[Erster Start und Anmeldung](First-Run-and-Sign-In-de)**.

Von deinem **Handy oder einem anderen PC** im selben WLAN verwendest du stattdessen die LAN-Adresse des
Computers — führe `ipconfig` in PowerShell aus und nimm die **IPv4-Adresse**, z. B. `http://192.168.1.50:8787`.
Siehe **[Fernzugriff und dein Handy](Remote-Access-and-Phone-de)**.

## Das Tray-Symbol

**Lymow Tray** ist ein kleiner Manager im Infobereich der Taskleiste — er startet, wenn du dich bei Windows anmeldest, und lässt dich
den Dienst starten, stoppen und neu starten sowie das Dashboard öffnen, ohne die Dienste-Konsole anzufassen.
Er ist nur eine Bedienoberfläche: **das Toolkit läuft weiter, egal ob das Tray offen ist oder nicht**, denn
die eigentliche Arbeit erledigt der Dienst `LymowToolkit`.

## Am Laufen halten

Geplante Mähvorgänge, die Schutzfunktionen und die Aufzeichnung der Historie laufen alle auf diesem Computer.
Der Dienst kümmert sich automatisch darum — er startet beim Hochfahren und läuft weiter, **ohne offenes
Fenster und ohne offenen Browser-Tab**. Fahr den Computer nur nicht gerade dann herunter, wenn ein Mähvorgang
geplant ist, und versetze ihn nicht in den Ruhezustand. (Ein schlafender Rechner löst keinen Zeitplan aus.)

## Den Dienst von Hand verwalten

Falls es je nötig ist, in einer PowerShell **mit Administratorrechten**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Die Protokolle liegen in `C:\ProgramData\Lymow\logs\service.log`.

## Aktualisieren

Lade die neuere `.msi` herunter und führe sie aus — einfach drüberinstallieren, jede Version über jede
andere. Deine Anmeldung, Karten und Einstellungen in `C:\ProgramData\Lymow` bleiben erhalten. Siehe
**[Aktualisieren](Updating-de)**.

> **Kommst du von einem alten `.exe`-Build?** Führe einfach die `.msi` aus (oder drücke **Jetzt aktualisieren**, das lädt sie herunter). Sie
> übernimmt denselben Dienst `LymowToolkit` und denselben Installationsordner und entfernt den alten `.exe`-Eintrag aus
> „Apps und Features“; deine Daten bleiben erhalten. Vorher deinstallieren ist nicht nötig.

## Deinstallieren

Einstellungen → Apps → **Lymow Toolkit** → Deinstallieren. Siehe **[Deinstallieren](Uninstalling-de)** —
dort steht auch, wie du deine gespeicherten Daten löschst, die der Deinstaller absichtlich nicht anrührt.

## Probleme?

- **Seite lädt nicht / „Diese Seite ist nicht erreichbar“** → der Dienst läuft womöglich nicht. Prüfe
  `Get-Service LymowToolkit` und sieh in **[Fehlerbehebung](Troubleshooting-de)** nach.
- **Funktioniert auf diesem PC, aber nicht vom Handy** → Firewall oder falsche IP-Adresse.
  **[Fehlerbehebung](Troubleshooting-de)** geht beides durch.
