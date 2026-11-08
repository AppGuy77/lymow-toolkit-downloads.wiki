🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · [🇨🇳 简体中文](Updating-zh) · [🇵🇱 Polski](Updating-pl) · [🇭🇷 Hrvatski](Updating-hr) · [🇸🇮 Slovenščina](Updating-sl) · [🇳🇴 Norsk bokmål](Updating-nb) · [🇲🇾 Bahasa Melayu](Updating-ms) · [🇮🇳 தமிழ்](Updating-ta)

# Aktualisieren

Ab **v1.44.0** sagt dir das Toolkit, wenn eine neue Version da ist, und unter Windows, macOS und Linux kann es
sie für dich installieren. Docker und Home Assistant zeigen den Hinweis an und werden so aktualisiert wie immer.

**Deine Daten bleiben immer erhalten.** Anmeldung, Kartensicherungen, Einstellungen, Historie, Heatmaps und die
Einfärbung der gemähten Fläche überstehen jedes Update auf jeder Plattform. Du musst dich nie neu anmelden oder
deine Zeitpläne neu anlegen.

Was sich in jeder Version geändert hat, steht in der **[Versionshistorie](Release-History)**.

## Kommst du von der v2-Beta

v2.7.0 ist der letzte Build auf dem Beta-Kanal, der zwei Wochen nach seiner Veröffentlichung schließt. Eine Windows-, Linux- oder macOS-
Installation, die das Update auf v2.7.0 übernommen hat, folgt von da an von selbst den offiziellen Versionen — nichts zu tun. Das Home-
Assistant-Add-on und Docker können nicht von selbst wechseln: Eine Zeile „Zum offiziellen Repository wechseln“ unter der
Kopfzeile bleibt, bis die Installation aus dem offiziellen Repository oder Image läuft. Siehe [Beta](Beta-de) für die zwei Schritte.
Deine Daten bleiben in jedem Fall erhalten.

## Der Update-Hinweis

Ein blinkendes **⚠️** erscheint in der Kopfzeile nach **☕ Spenden**, wenn eine neue Version verfügbar ist.
Klick drauf, um zu sehen, was sich geändert hat, dann auf **Jetzt aktualisieren** (Windows, macOS, Linux).

Er erscheint auch, wenn der Mäher offline ist oder gar kein Mäher verbunden ist *(v2.8.4)*: Das Toolkit sieht nach,
wenn die Seite geöffnet wird, wenn sie sich neu verbindet und wenn du zu ihr zurückkehrst (höchstens einmal pro Stunde) —
zusätzlich zu dem Zeitplan, den du im Tab „Updates“ wählst. Dass er erscheint, installiert noch nichts — das entscheidest
du, oder die automatischen Updates tun es, wenn du sie eingeschaltet hast.

Du siehst, wie es anhält, installiert und zurückkommt — die Seite lädt sich selbst neu, wenn es fertig ist. Das
dauert etwa eine Minute.

**Es aktualisiert nie, während ein Mäher arbeitet.** Wenn **irgendein** Mäher im Konto mäht, pausiert,
andockt oder zurückkehrt, wartet das Update, bis alle angedockt oder im Ruhezustand sind — seit v2.8.1 gilt das für
jeden Mäher, nicht nur für den gerade angezeigten. Ein automatisches Update, das während eines Mähvorgangs gelaufen
wäre, wird verschoben, nicht übersprungen. Unter Linux und macOS installiert das Update die Pakete der neuen Version,
bevor es irgendeine Datei austauscht (v2.8.1); schlägt das fehl, bricht es mit Angabe des Grundes ab, und die alte
Version läuft weiter.

## Der Tab „Updates“

Ab **v2.7.1** ist Updates ein **eigener Tab**, neben Übersicht, Fernsteuerung und Einstellungen, statt eines Abschnitts innerhalb der Einstellungen — so ist es leicht zu finden. Alles Folgende befindet sich auf diesem Tab.

| Einstellung | Was sie tut |
|---|---|
| **Nach Updates suchen** (Auswahlliste) | Wie oft nachgesehen wird: alle 4 oder 12 Stunden, täglich, wöchentlich, monatlich — oder nie |
| **Nach Updates suchen** (Schaltfläche) | Jetzt sofort nachsehen, statt auf die nächste geplante Prüfung zu warten |
| **Updates automatisch installieren** | Installiert zu einer Uhrzeit deiner Wahl. **v2.8.1 schaltet es einmalig für jede Installation ein**, mit einem Hinweis — schaltest du es hier aus, bleibt es aus |
| **Installieren um** | Die Tageszeit für automatische Installationen — wähle eine, zu der der Mäher normalerweise angedockt ist |
| **Rollback-Version** | Zu einer früheren Version zurückkehren |

**„Installieren um“ verwendet deine [Toolkit-Zeitzone](Settings-Tab-de), nicht die Uhr des Rechners, auf dem es
läuft.** Vor v1.45.0 wurde die Uhr des Hosts verwendet, sodass „3:00 Uhr“ auf einem NAS oder Server mit UTC
etwas ganz anderes bedeutete. Stelle zuerst die Zeitzone ein.

Es werden nur echte Veröffentlichungen angeboten. Testbuilds (`-inc`-Versionen) werden nie angezeigt.

## Zurück zu einer früheren Version

**Updates → Rollback-Version** installiert eine frühere Version.

**Nur auf v1.44.0 und neuer kann zurückgerollt werden.** Frühere Versionen haben keinen Updater, ein Rückschritt
dorthin ließe dich also ohne jede Möglichkeit, wieder zu aktualisieren — außer durch erneutes Herunterladen von
Hand. Die Auswahl bietet sie nicht an.

Die Liste ist leer, bis es eine Version gibt, zu der du zurückkehren kannst — das ist bei einer frischen
Installation normal, und die Seite sagt das auch, statt die Option zu verstecken.

Rückwärts ist riskanter als vorwärts: Eine neuere Version kann ältere Einstellungen lesen, aber eine ältere
Version hat nie etwas Neueres gesehen. Geh nur zurück, wenn eine neue Version dir tatsächlich ein Problem
bereitet hat.

## Windows

Nutze **Jetzt aktualisieren** oder lade die neuere **`.msi`** herunter und führe sie aus. Sie installiert einfach
drüber — jede Version über jede andere — und räumt hinter sich auf. Der Dienst startet von selbst neu, und dein
Tray-Symbol kommt zurück.

Kommst du von einer alten **`.exe`**-Installation? Nutze **Jetzt aktualisieren** oder führe die `.msi` aus — sie übernimmt denselben Dienst und
Installationsordner und entfernt den alten `.exe`-Eintrag aus „Apps und Features“. Vorher deinstallieren ist nicht nötig.

**Speicherplatz.** Bis v1.46.1 behielt jeder Rechner, der je aktualisiert hatte, den zuletzt verwendeten
Installer — rund **143 MB**, samt Installationsprotokoll — und nichts hat ihn je entfernt. Ab v1.46.2 werden
beide gelöscht, sobald das Update angekommen ist, und was auf deinem Rechner bereits liegen geblieben ist, wird
beim nächsten Start aufgeräumt. Ein fehlgeschlagenes Update behält Installer und Protokoll eine Woche lang, damit
der Fehler noch untersucht werden kann. Die unter **Apps und Features** angezeigte Größe stimmt jetzt ebenfalls;
früher lag sie deutlich über dem, was tatsächlich installiert ist.

## macOS

Nutze **Jetzt aktualisieren**. Um stattdessen von Hand zu aktualisieren, lade die neuere `lymow-mac`-Version
herunter und führe aus:

```bash
sudo bash install.sh
```

Ab v1.44.0 ist `sudo` erforderlich — warum, steht unter **[Installation unter macOS](Install-macOS-de)**.

## Linux / Ubuntu / Raspberry Pi

Nutze **Jetzt aktualisieren** oder lade die neuere `lymow-ubuntu`-Version herunter, entpacke sie und führe erneut aus:

```bash
sudo bash install.sh
```

Es ist idempotent — es übernimmt deine Anmeldung und Sicherungen, aktualisiert die App und startet den Dienst neu.

## Docker

Das Toolkit zeigt den Hinweis an, aber ein Container kann sich nicht selbst ersetzen — dafür bräuchte er Zugriff
auf den Docker-Socket, und der ist root auf dem Host. **Für automatische Updates** bietet der Tab „Updates“
**Automatische Updates einschalten** mit nummerierten Schritten und Schaltflächen zum Kopieren *(v2.8.1)*: einen
Compose-Block für den gepflegten Watchtower-Fork (`nickfedor/watchtower`), der nur den Container `lymow-toolkit`
um 3:00 Uhr in deiner Zeitzone aktualisiert. Ansonsten aktualisiere ihn auf dem normalen Weg:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

`docker image prune -f` entfernt die Images alter Versionen, die nichts mehr verwendet — viele Docker-Installationen behalten sonst jede
alte Version. Das eigene Log des Containers ist durch die Compose-Dateien auf 3 × 10 MB begrenzt *(v2.8.3)*.

### Update von einer Version älter als v1.44.0 — einmalig nötig

Ältere Installationen **bauen das Image auf deinem eigenen Rechner**, statt ein fertiges zu ziehen, sodass
`docker compose pull` bei ihnen nichts bewirkt und jedes Update von Grund auf neu baut.

Ersetze deine `docker-compose.yml` durch die aus dem neuen `lymow-docker`-Download, oder ändere die build-Zeile
selbst:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

Dann `docker compose pull && docker compose up -d`. Von da an sind Updates ein Download.
Dein `./data` — Anmeldung, Einstellungen, Kartensicherungen — bleibt unberührt.

**Für automatische Updates** lass [Watchtower](https://hub.docker.com/r/nickfedor/watchtower) (der gepflegte Fork, den der Tab „Updates“ verwendet) nebenher laufen:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

Dein Ordner `./data` bleibt von alledem unberührt.

## Home Assistant

Home Assistant zeigt auf der Add-on-Seite eine Schaltfläche **Update**, wenn eine neue Version da ist. Klick
drauf — das ist der ganze Vorgang.

**Für automatische Updates** schalte auf derselben Add-on-Seite **Automatisch aktualisieren** ein. **Watchdog**
daneben startet das Add-on neu, falls es je stehen bleibt — für einen überwachten Mäher lohnt es sich, das
einzuschalten. **v2.8.1 schaltet beide für das Add-on einmalig ein** (Home Assistant bestätigt es), und der Tab
„Updates“ des Toolkits zeigt beide Schalter.

Add-on-Updates sind Sache des Supervisors, der bereits weiß, wie er sie sicher durchführt, deshalb versucht das
Toolkit nicht, es selbst zu tun.

## Woher weiß ich, welche Version ich habe?

Sie steht in der Kopfzeile des Dashboards. Steht dort je **0.0.0**, ist bei der Installation etwas schiefgegangen —
erwähne das in einer [Fehlermeldung](Reporting-Bugs-and-Security-de).

## Soll ich aktualisieren?

Grundsätzlich ja — die meisten Versionen beheben Fehler, auf die Nutzer in der Praxis gestoßen sind, und das
[Änderungsprotokoll](Release-History) ist in verständlichem Klartext geschrieben, sodass du siehst, ob dich eine
Korrektur betrifft. Nur die neueste Version wird bei Fehlermeldungen und Sicherheitskorrekturen unterstützt.
