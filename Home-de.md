🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt) · [🇨🇳 简体中文](Home-zh) · [🇵🇱 Polski](Home-pl) · [🇭🇷 Hrvatski](Home-hr) · [🇸🇮 Slovenščina](Home-sl) · [🇳🇴 Norsk bokmål](Home-nb) · [🇲🇾 Bahasa Melayu](Home-ms) · [🇮🇳 தமிழ்](Home-ta)

# Lymow Toolkit Wiki

Ein kostenloses Begleit-Dashboard für den **Lymow One** Mähroboter. Du lässt es auf deinem eigenen
Computer laufen, meldest dich mit **deinem eigenen Lymow-Konto** an, und es steuert deinen echten Mäher — und
kann obendrein eine Menge, was die offizielle App nicht kann: einen echten Zeitplaner, einen Kalender mit der
Mähhistorie, eine Zonenfrische-Karte pro Zone, RTK- und Funkverbindungs-Heatmaps sowie Schutzfunktionen,
die den Mäher von selbst pausieren und wieder in Gang bringen.

> **Unabhängiges Community-Projekt — nicht mit Lymow verbunden, nicht von Lymow unterstützt oder freigegeben.**
> „Lymow“ und „Lymow One“ werden nur verwendet, um zu beschreiben, womit es funktioniert.

**[⬇️ Neueste Version herunterladen](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**

---

## ⚠️ Bevor du loslegst

Diese Software steuert eine **echte Maschine mit rotierenden Messern** und wird **ohne jede
Gewährleistung** bereitgestellt. Bitte lies **[Sicherheit und Haftungsausschluss](Safety-and-Disclaimer-de)** — es ist kurz.

---

## In 5 Minuten startklar

1. **Installieren** — wähle unten deine Plattform.
2. **Das Dashboard öffnen** im Browser, normalerweise unter `http://localhost:8787` (oder
   `http://<IP-dieses-Computers>:8787` vom Handy aus).
3. **Ein Dashboard-Passwort festlegen**, dann **mit deinem Lymow-Konto anmelden** — dieselbe E-Mail-Adresse und
   dasselbe Passwort (oder Google-Konto) wie in der offiziellen Lymow-App.
4. **Laufen lassen.** Zeitplanung, Schutzfunktionen und die Aufzeichnung der Historie laufen alle *auf deinem
   Computer*. Der Browser-Tab muss **nicht** offen bleiben — aber das Programm muss laufen. Jeder Installer
   kann es als dauerhaften Hintergrunddienst einrichten.

Ausführliche Anleitung: **[Erster Start und Anmeldung](First-Run-and-Sign-In-de)**

---

## Installationsanleitungen

| Plattform | Anleitung | Was du herunterlädst |
|---|---|---|
| 🪟 **Windows 10/11** | **[Installation unter Windows](Install-Windows-de)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel oder Apple Silicon) | **[Installation unter macOS](Install-macOS-de)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Installation unter Linux](Install-Linux-de)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (jedes OS, NAS, Pi) | **[Installation mit Docker](Install-Docker-de)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[HA-App (Add-on) installieren](Install-Home-Assistant-de)** | App-Store-Repository |
| 🌐 **Online** (kein Computer, der durchläuft) | **[Toolkit online betreiben (Northflank)](Install-Northflank-de)** | Northflank-Vorlage |

Außerdem: **[Aktualisieren](Updating-de)** · **[Deinstallieren](Uninstalling-de)**

---

## Flottenmodus (v2)

Zwei oder mehr Mäher als eine Einheit: **[Flottenmodus](Fleet-Mode-de)** — Standorte, die Flottenkarte, Flottensteuerung, Tabs pro Mäher, der Flottenkalender, das Kameraraster und das Senden von Einstellungen.

## Bedienung — die sechs Tabs

Das Dashboard hat sechs Tabs. Jeder hat hier seine eigene Seite:

| Tab | Was du dort findest |
|---|---|
| 📊 **[Übersicht](Overview-Tab-de)** | Live-Status, die Karte, Overlays und die Bedienelemente Mähen / Pausieren / Ladestation |
| 📷 **[Fernsteuerung](Remote-Tab-de)** | Live-Kamera, selbst fahren, Messer drehen, Licht, Kameraverbindung über WiFi / 4G, Karte bearbeiten |
| 🗓️ **[Kalender und Zeitplanung](Calendar-and-Scheduling-de)** | Kalender mit Mähhistorie, Zonenfrische und der Zeitplaner |
| 📜 **[Erweiterte Daten](Advanced-Data-Tab-de)** | Ereignisprotokoll, Diagnose, RTK-Logs, Exporte |
| ⚙️ **[Einstellungen](Settings-Tab-de)** | Schutzfunktionen, Kartensicherungen, Konto, Nachtlicht, **Zeitzone**, Einheiten, Fernzugriff |
| ⬆️ **[Updates](Updating-de)** | Nach Updates suchen, automatische Updates, Rollback |

## Tiefer einsteigen

- **[Schnitteinstellungen erklärt](Cutting-Settings-Explained-de)** — Höhe, Geschwindigkeit, Muster, Mähreihenfolge,
  Bahnabstand und die eine Regel, die entscheidet, ob eine Einstellung pro Zone oder global gilt.
- **[Karten, Zonen und Sicherungen](Maps-Zones-and-Backups-de)** — Zonen umbenennen, über zwei Karten mähen,
  sichern und wiederherstellen, eine Karte auf einen zweiten Mäher kopieren.
- **[RTK- und Verbindungs-Heatmaps](RTK-and-Link-Heat-Maps-de)** — Funklöcher finden, den Standort der RTK-Basisstation
  wählen und zufällige Aussetzer automatisch erwischen.
- **[Schutzfunktionen und Auto-Wiederaufnahme](Safety-Guards-and-Auto-Recovery-de)** — was den Mäher pausiert,
  was Fehler für dich löscht und was es ganz bewusst nicht tut.
- **[Fernzugriff und dein Handy](Remote-Access-and-Phone-de)** — der dauerhafte Link, der QR-Code und wie du
  das Dashboard wie eine App auf den Startbildschirm legst.

## 📖 Eingebautes Glossar

Jeder Begriff der App ist **direkt in der App** erklärt — tippe auf **📖** neben der Versionsnummer. Das Glossar ist
nach Tabs gruppiert, durchsuchbar, schreibt jede Abkürzung aus, erklärt, was die Optionen jeder Einstellung bewirken,
und deckt alle 152 Fehler- und Warncodes des Mähers ab. Es öffnet sich auf dem Tab, den du gerade ansiehst.

## Wenn etwas nicht stimmt

- **[Push-Benachrichtigungen](Push-Notifications-de)** — Benachrichtigungen auf dem Sperrbildschirm ohne App und ohne Home Assistant, über den eigenen Browser des Handys
- **[Fehlerbehebung](Troubleshooting-de)** — fang hier an.
- **[FAQ](FAQ-de)** — die häufigsten Fragen.
- **[Fehler und Sicherheitsprobleme melden](Reporting-Bugs-and-Security-de)** — wie du meldest und
  was du niemals öffentlich einfügen solltest.
- **[Versionshistorie](Release-History)** — was sich geändert hat, Neuestes zuerst.

---

## ☕ Spenden

Wenn dir das Toolkit nützt, kannst du seine Entwicklung unter
**<https://ko-fi.com/lymow_toolkit>** unterstützen.

Es ist kostenlos und bleibt es auch — Spenden sind willkommen, aber nie erwartet.

## Community

👉 **Facebook-Gruppe:** https://www.facebook.com/share/g/1Jc7YfPStf/

Fragen, Feature-Ideen und „Ist euch das auch schon passiert?“ gehören alle dorthin. Fehlermeldungen sind
besser als [Issues](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose) aufgehoben.

## Danke

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — die Home-Assistant-Integration
für den Lymow One, die diesem Projekt den Start erleichtert hat.
Riesigen Dank an dieses Projekt und seine Autoren.
