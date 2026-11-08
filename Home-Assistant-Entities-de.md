🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt) · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · [🇵🇱 Polski](Home-Assistant-Entities-pl) · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Dein Mäher in Home Assistant

Zwei verschiedene Dinge tragen hier den Namen „Home Assistant“, und es lohnt sich zu wissen, welches du
möchtest:

| | Was es ist |
|---|---|
| **[Die App (Add-on)](Install-Home-Assistant-de)** | Das komplette Toolkit-Dashboard, laufend auf deinem Home-Assistant-Rechner. |
| **Diese Seite** | Veröffentlicht deinen Mäher **in** Home Assistant als Gerät mit Entitäten, auf denen du Automatisierungen aufbauen kannst. |

Sie arbeiten zusammen, und du kannst jedes von beiden auch allein betreiben. Auf dieser Seite geht es um das zweite.

---

> **Kein Home Assistant?** Dieselben Benachrichtigungen erreichen dein Handy ohne App und ohne Home Assistant:
> **[Push-Benachrichtigungen](Push-Notifications-de)**. Nur ein Kanal gleichzeitig — einen einzuschalten schaltet den anderen aus.

## Was du bekommst

Ein Gerät mit rund **70 Entitäten**: Akku, Status und Fehler, RTK-Fix, Präzision, Satelliten und
Korrekturalter, WiFi oder 4G mit Signalstärke, Schnitthöhe, Messer- und Fahrgeschwindigkeit, Fläche, Zeit und
Fortschritt der Sitzung, Gesamtwerte, Kartenbestand, Firmware- und Seriennummern.

**RTK fix** ist das Urteil des Toolkits, nicht das rohe Flag: das Positionierungs-Flag des Mähers, angehoben durch die aktuelle eigene Messung des RTK-Empfängers, wenn dieser Fixed oder Float meldet — derselbe Wert, den die Präzisionsüberwachung beurteilt (v2.2.2). Das rohe Flag gibt es weiterhin als **Position quality**.

Die zwei nützlichsten sind **Current zone** (aktuelle Zone) und **Current channel** (aktueller Verbindungsweg). Der Mäher meldet keines von beiden —
das Toolkit ermittelt sie aus seiner Position gegen deine Karte. Wo sich Zonen überlappen, ist Current zone die Zone, die gerade gemäht wird — die Zone, die der laufende Mähvorgang ausgewählt und noch nicht beendet hat — nicht irgendein Polygon, in dem der Mäher zufällig steht. Wenn **In dock channel** einschaltet, ist das ein
sauberer Auslöser für das Garagentor, weit besser als eine Vermutung allein aus dem Status.

Wenn du **Home Assistant darf den Mäher steuern** einschaltest, kommen die Mäher-Entität (Starten, Pausieren, Andocken), Ladestation (Aufgabe behalten), Andocken & abbrechen, Aufgabe abbrechen, Fehler löschen, Selbsttest und ein Beleuchtungsschalter hinzu, damit deine Automatisierungen und die Benachrichtigungstasten auf den Mäher wirken können. Beim Einschalten wirst du gefragt, ob der Mäher mit der Cloud verbunden bleiben oder nur auf Befehle reagieren soll *(v2.8.6)* — siehe **Immer verbunden bleiben** unter **[Einstellungen](Settings-Tab-de)**. Das Fahren per Fernsteuerung ist keine Entität in Home Assistant: Es ist die eigene Fernsteuerungsansicht des Toolkits auf dem Dashboard. **Ein Zurücksetzen auf Werkseinstellungen wird nie freigegeben.**

> Ab v1.50.2 gibt es keine separate Kamera-Entität und keinen Kamera-Schalter mehr — die Live-Kamera lebt in der
> Fernsteuerungskarte des Dashboards (der eigene Fernsteuerungs-Tab des Toolkits, unten eingebettet). Wenn du die alte
> Kamera-Entität hattest, entfernt das Update sie für dich.

---

## Entitätsnamen

Die Entitäten des Mähers sind nach dem Mäher benannt: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`,
`lawn_mower.johnny_5_mower` (Leerzeichen werden zu Unterstrichen). Neue Entitäten bekommen diese Namen von selbst. Entitäten,
die du schon hattest, behalten ihre alten Namen (wie `sensor.device_3ee0c0ecf1e4_battery`), bis du sie unter
**Einstellungen → Home Assistant → Entitätsnamen** umbenennst:

| | |
|---|---|
| **Vorschau** | Zeigt den alten und den neuen Namen jeder Entität, die Automatisierungen, Skripte, Szenen und Dashboards, die aktualisiert würden, und alles, was von Hand geändert werden muss. Ändert nichts. |
| **Jetzt umbenennen** | Speichert eine Sicherung, benennt die Entitäten um (ihr Verlauf zieht mit um) und aktualisiert die Automatisierungen, Skripte, Szenen und Dashboards, die sie verwenden. Einträge, die in YAML-Dateien stehen, werden mit der genauen Änderung aufgeführt, die du von Hand vornehmen musst. |
| **Herunterladen** | Speichert diese Einträge **so, wie sie jetzt sind** oder **mit den Mähernamen-IDs**, mit einer Liste aller alten und neuen Namen darunter zum Suchen und Ersetzen. |
| **Wiederherstellen / Aktualisieren** | Spielt eine heruntergeladene (oder bearbeitete) Datei zurück in Home Assistant, nachdem gesichert wurde, was sie ersetzt. |

Das Ausschalten von **Home Assistant & Automationen aktivieren** speichert zuerst dieselbe Sicherung; das Einschalten benennt die
Entitäten nach dem Mäher und aktualisiert, was sie verwendet.

## Einschalten

**Einstellungen → Home Assistant** hat zwei Container, jeder mit eigenem Schalter. **Handy-Benachrichtigungen** steht oben und
braucht sonst nichts. **Home Assistant & Automationen** steht darunter: ein Schalter, **Home Assistant & Automationen aktivieren**.

Home Assistant spricht mit Geräten wie diesem über MQTT, es braucht also einen Broker: das Add-on **Mosquitto broker**.

- **Auf dem Home-Assistant-Add-on:** Ist Mosquitto noch nicht installiert, sitzt über dem Schalter eine Schaltfläche **Mosquitto installieren**,
  die die Seite des Add-ons in einem neuen Fenster öffnet; der Schalter bleibt ausgegraut, bis Mosquitto läuft, und wird dann
  ohne Neuladen von selbst aktiv. Sobald er an ist, holt sich das Add-on den Broker-Login vom Supervisor von Home Assistant und
  fügt die MQTT-Integration, den Bereich „Lawn“ und das Dashboard von selbst hinzu. Keine Adresse, kein Passwort, kein Zugriffstoken.
  Stoppt Mosquitto später, sagt dir die Einrichtung, dass du es unter Einstellungen → Add-ons → Mosquitto broker starten (oder
  installieren) sollst — Home Assistant lässt ein Add-on keine anderen Add-ons starten *(v2.8.1)*.
- **Unter Windows, Docker, Linux oder macOS:** Öffne **Home-Assistant-Adresse & Zugriffstoken (außerhalb des Add-ons erforderlich)** über dem Schalter und trage
  beides zuerst ein (das Token kommt aus deinem Home-Assistant-Profil → Sicherheit → Langlebige Zugangstoken). Der Schalter
  richtet dann alles ein und installiert und startet Mosquitto über dieses Token, wenn dein Home Assistant Add-ons hat.

**Bevor er einschaltet**, sucht das Toolkit nach allem, was kollidieren könnte, und bittet dich um Bestätigung: die Lymow-HA-
Integration (sie und das Toolkit teilen sich die eine Lymow-Cloud-Verbindung und werfen sich gegenseitig raus), Automatisierungen, die
bereits auf Lymow verweisen, eine MQTT-Integration, die auf einen anderen Broker zeigt — und eine frühere Toolkit-Installation, deren Mäher-
Geräte, Dashboards und Bereich „Lawn“ an Ort und Stelle weiterverwendet und deren alte Broker-Logins entfernt werden.

**Es repariert sich selbst.** Bei jedem Start, sobald ein Mäher live ist, prüft das Toolkit, ob Home Assistant antwortet, ob der
Broker den gespeicherten Login annimmt und ob die Entitäten des Mähers vorhanden sind, und führt die Einrichtung von selbst erneut aus, wenn
irgendetwas nicht stimmt. Das Einzige, was es nicht heilen kann, ist ein Token, das Home Assistant ablehnt: Das Panel sagt es und bittet um ein
neues. Du musst nie Daten löschen und von vorn anfangen.

## Das Dashboard, das es baut

Ein Dashboard pro Mäher, benannt nach dem Mäher: eine Überblickszeile mit Akku, Status und Fehlern und darunter die
eigene **Fernsteuerungsansicht** des Toolkits — die Live-Kamera und der Joystick — eingebettet aus dem Toolkit. Sonst nichts: Das Fahren
per Fernsteuerung läuft nicht über Home-Assistant-Entitäten, und es gibt keine Fahrtasten, keine Karte „Wo er ist“ und keine
Karte „Steuerung“. Jede Entität steht weiterhin auf der Geräteseite des Mähers und in der Übersicht für deine Automatisierungen.

Unter Windows, Docker, Linux und macOS steht das Dashboard mit dem Roboter-Symbol in der Seitenleiste von Home Assistant. Auf dem Add-on
ist der Seitenleisten-Eintrag das Toolkit selbst, das Dashboard erreichst du also über die Übersicht oder über seine Adresse.

## Handy-Benachrichtigungen

**Einstellungen → Home Assistant → Handy-Benachrichtigungen** — ein eigener Container mit eigenem Schalter (v1.60.2). Er braucht
**weder** Home Assistant & Automationen aktivieren noch einen Broker oder irgendeine Einrichtung: Die Pushes laufen über Home Assistant selbst an
jedes Handy, auf dem die Home Assistant Companion-App ist. Auf dem Add-on ist überhaupt nichts einzurichten; unter Windows,
Docker oder Linux nutzt er die Home-Assistant-Adresse und das Zugriffstoken aus dem Container Home Assistant & Automationen darunter.

Die Nachrichten sind absichtlich kurz — das Handy zeigt den Namen des Mähers als Titel, der Text sagt, was er gerade tut:

| Mähen | Docken & Laden | Probleme | Toolkit-Aktionen |
|---|---|---|---|
| Mähvorgang gestartet: Vorne, Hinterer Rasen | Kehrt zum Laden zur Ladestation zurück — Auftrag noch offen | Fehler: Messermotor blockiert | Zeitplan Wochentage fehlgeschlagen: … |
| Auftrag wird fortgesetzt: Hinterer Rasen | Kehrt zum Laden zur Ladestation zurück — Auftrag abgeschlossen | NOT-AUS | Zeitplan Wochentage übersprungen: … |
| Zone abgeschlossen: Hinterer Rasen | Vollständig geladen | Fehler gelöscht | Toolkit auf 1.60.2 aktualisiert |
| Auftrag abgeschlossen: 3 Zonen, 412 m², 58 min (41 %) | Im Garten stehengeblieben | Festgefahren in Hinterer Rasen | Toolkit-Update fehlgeschlagen |
| Auftrag abgebrochen / Auftrag bei 41 % beendet — nicht abgeschlossen | | Angehoben | Braucht dich: Auto-Wiederaufnahme hat aufgegeben |
| Pausiert in Hinterer Rasen / Pausiert: RTK schwach | | Offline / Wieder online | PAUSE NICHT BESTÄTIGT, immer noch Mäht |
| | | Geofence-Sperre | Schutz RTK-Präzision fehlgeschlagen |
| | | Ladefehler | Sicherheitsstopp: … |
| | | Mähermeldung Nr. 15 | Durchgang 1 von 2 fertig / Mehrfach-Durchgang gestoppt: … |
| | | | Erneut bei Lymow anmelden |
| | | | Mähvorgang abgebrochen: nicht vom Toolkit gestartet |

Ursache und Wirkung sind ein Push: Pausiert das Toolkit den Mäher wegen der RTK-Präzision oder einer verlorenen Basisverbindung, trägt die
Zeile Pausiert den Grund, und das eigene Pausiert des Mähers einen Moment später wird nicht wiederholt; ein Fortsetzen, das das Toolkit veranlasst hat, fährt
in der Zeile Auftrag wird fortgesetzt mit („Auftrag wird fortgesetzt: Hinterer Rasen, RTK zurück“). **Auftrag wird fortgesetzt** nennt die erste Zone des Auftrags, die der
Mäher noch nicht beendet hat — wohin er unterwegs ist, auch wenn er von der Ladestation aus losfährt. **Jede Fahrt zur Ladestation ist ein
Push** *(v2.8.5)*, gesendet, sobald ihr Ausgang feststeht: „Kehrt zum Laden zur Ladestation zurück — Auftrag noch offen“ (oder „Auftrag noch offen,
wird nicht von selbst fortgesetzt“ bei ausgeschaltetem Aufladen & Fortsetzen, plus „(Regen)“ bei einer Rückkehr wegen Regen), „— Auftrag abgeschlossen“, „— Auftrag
abgebrochen“ oder „— Auftrag bei 41 % beendet“. Eine Nachladepause ist dieser Push und dann „Auftrag wird fortgesetzt“; Vollständig geladen wird dafür nicht gesendet.
Die Heimfahrt nach einem Fehler meldet der eigene Push des Fehlers. Docken, Angedockt, Regen und Docken bei niedrigem Akku lösen weiterhin
das Home-Assistant-Ereignis aus, werden aber nicht ans Handy gepusht. „Fehler“ wartet zehn Sekunden auf den Namen der Störung.

**Jede Benachrichtigung hat ihren eigenen Schalter.** **Benachrichtigungen wählen…** öffnet die vollständige Liste der 31 Nachrichten — eine Zeile
pro Nachricht, jeweils mit einem Ein/Aus-Schalter, dem genauen Text, den das Handy zeigen wird, und einer Schaltfläche **Test**, die genau diese eine
Nachricht sofort an deine Handys sendet. Alle ein / Alle aus pro Gruppe, Standardwerte und ein Suchfeld; die Zahl neben der Schaltfläche zeigt,
wie viele eingeschaltet sind. Es ist eine Liste für das ganze Konto, im Toolkit gespeichert, sodass jeder Browser dasselbe sieht. Eine Nachricht
wird nur gesendet, wenn Push-Benachrichtigungen an die Home Assistant App eingeschaltet sind, ihre Gruppe eingeschaltet ist und ihr eigener Schalter eingeschaltet ist; die Ereignis-Entität löst weiterhin
bei jedem Ereignis aus. Die Nachrichten und ihre Tasten kommen in der Sprache an, die in den Einstellungen gesetzt ist. Die Tasten **Pausieren, Fortsetzen, Ladestation, Stoppen & andocken, Aufgabe
abbrechen und Fehler löschen** sitzen auf der Benachrichtigung und nutzen denselben Befehlsweg wie die Tasten des Dashboards, brauchen also
**Home Assistant darf den Mäher steuern**. Jedes Ereignis löst außerdem pro Mäher eine Home-Assistant-**Ereignis-Entität** aus,
für deine eigenen Automatisierungen und Lautsprecher-Ansagen.

Benachrichtigungen hängen nicht vom Ereignisprotokoll ab: Sie werden auch gesendet, wenn „Ereignisse aufzeichnen“ aus ist.

---

## Ausschalten

Schalte **Home Assistant & Automationen aktivieren** aus. Das Veröffentlichen stoppt, und eine Liste lässt dich wählen, was entfernt wird: die
Mäher-Geräte und ihre Entitäten sowie die Dashboards und der Bereich „Lawn“ (beide standardmäßig angehakt). Die MQTT-Integration,
ihr Login und der Mosquitto-Broker werden nur angeboten, wenn sonst nichts in Home Assistant MQTT nutzt, und sind standardmäßig
nicht angehakt — die Zigbee-Bridge oder die Sensoren von jemand anderem gehen nie mit dem Toolkit. Auf dem Add-on entfernst du
Mosquitto selbst unter Einstellungen → Add-ons: Home Assistant lässt ein Add-on keine anderen Add-ons entfernen, deshalb sagt die Liste das
*(v2.8.1)*. Deine Einstellungen und dein Token bleiben erhalten, sodass
das Wiedereinschalten ein Klick ist. Aus bleibt aus, auch auf dem Add-on.

## Probleme?

**„Home Assistant already has an MQTT integration…“** — Home Assistant erlaubt nur eine MQTT-Integration, und
keine der Entitäten deines Mähers ist über die vorhandene angekommen, also zeigt sie auf einen anderen Broker.
Entferne sie unter **Einstellungen → Geräte & Dienste → MQTT**, schalte dann **Home Assistant & Automationen aktivieren** aus und wieder ein, ohne Haken bei den Entfernungen.
Wenn du die Veröffentlichung gerade erst eingeschaltet hast, warte zuerst ein paar Sekunden und versuche es noch einmal.

**In Home Assistant erscheint nichts** — prüfe, ob **Home Assistant & Automationen aktivieren** eingeschaltet ist und der
Bereich **An.** mit einer Anzahl von Entitäten anzeigt. Broker-Adresse, Benutzername und Passwort sind die üblichen Übeltäter.

**Die Schaltflächen und Schalter fehlen** — **Home Assistant darf den Mäher steuern** ist aus.
Ist es aus, werden sie gar nicht erst veröffentlicht, also gibt es in Home Assistant nichts zu finden.

**„Home Assistant rejected the token“** — Token können widerrufen werden und überstehen manche Wiederherstellungen
nicht. Erstelle ein neues und füge es erneut ein.

**„Dieses Toolkit veröffentlicht nicht: Broker hat die Verbindung nicht bestätigt.“** — meist wurde der Broker-Login in Home
Assistant gelöscht. Schalte **Home Assistant & Automationen aktivieren** aus und wieder ein, ohne Haken bei den Entfernungen: Es merkt, dass der Login nicht mehr
funktioniert, legt einen neuen an und verbindet sich wieder. Ein eigener Broker von dir wird nie angerührt.

Mehr unter **[Fehlerbehebung](Troubleshooting-de)**.
