🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Tab „Einstellungen“

Alles, was du konfigurierst. Jedes Bedienelement hier hat daneben ein **?** zum Darüberfahren, das in
einfachen Worten genau erklärt, was es tut — wenn sich ein Wert ändern lässt, gibt es eine Hilfe dazu.

> **Einstellungen gelten sofort, während du sie vornimmst**, die Kartenvorschau aktualisiert sich also beim Ziehen. Das heißt,
> du musst keine Speichern-Schaltfläche suchen — aber es heißt auch, dass ein Fenster nur zum Nachsehen zu öffnen schon
> etwas ändern würde. Jedes Einstellungsfenster hat deshalb eine Schaltfläche **Abbrechen**, die alles genau so zurücksetzt,
> wie du es vorgefunden hast, einschließlich Kartenfarben und Overlay-Schaltern. **Fertig** behält, was du geändert hast.

Ab **v1.44.0** sind die Einstellungen in **Abschnitte auf der linken Seite** aufgeteilt statt in eine lange Scroll-Liste —
klicke auf einen Abschnitt, um direkt dorthin zu springen. Auf dem Handy werden die Abschnitte zu einer Reihe von Chips
oben. Das Toolkit merkt sich, in welchem du zuletzt warst.

## 🚜 Einstellungen auf andere Mäher kopieren 🧰

Kopiert die Toolkit-Einstellungen dieses Mähers auf **einen anderen Mäher oder alle auf einmal** — wenn du mehrere
Maschinen auf derselben Karte betreibst, richtest du eine ein und kopierst sie, statt die Arbeit zu wiederholen.

Hake an, was übernommen wird:

| | |
|---|---|
| **Zonen- & Schnitteinstellungen** | Präzisionsgrenzen pro Zone, Verbindungsschutz-Modi und Schnitteinstellungen (Höhe, Mähgeschwindigkeit, Messer, Muster, Bahnabstand, Rand), plus deine globalen Schnitteinstellungen |
| **Sicherheit, Schutz, Heatmap-Bänder & Zonenfrische** | das ganze Panel „Warnungen & Fehler“ (einschließlich des Abbrechens nicht vom Toolkit gestarteter Mähvorgänge), plus die Schwellenwerte der Heatmap-Bänder und die Tages-Schwellenwerte der Zonenfrische — ausgegraut, solange **Gleiche Einstellungen für alle Mäher** an ist, weil dann ohnehin jeder Mäher dieselben hat |
| **Fahreinstellungen für Verbindungswege** | Hindernismodus, Mähwerkhöhe im Verbindungsweg, Radanheben |
| **Luftbild-Ausrichtung** | der Bildversatz, den du zurechtgezogen hast |

**Prüfen, was kopiert wird** zeigt den Plan, bevor du es auslöst. An keinen Mäher wird etwas gesendet — ein Mäher,
der nicht verbunden ist, übernimmt die Einstellungen bei der nächsten Verbindung. Ladestation, Fernzugriffs-Link,
Anmeldung, Mähverlauf und Abdeckung werden nie kopiert, ebenso wenig aufgezeichnete Heatmaps oder die Mähspur-Färbung:
Das ist, was jede Maschine tatsächlich gemessen hat.

Zoneneinstellungen werden nach Zone zugeordnet, die Mäher müssen also auf derselben Karte sein.

## 🩹 Warnungen & Fehler 🧰

Das große Thema, und der Grund, warum viele das Toolkit installieren. Es beobachtet im Hintergrund den Status
*und* die Fehlercodes des Mähers und greift automatisch ein — löscht Fehler, pausiert bei schlechtem GPS, setzt fort,
wenn sich die Lage bessert. Es ändert nie, was der Mäher *erkennt*; es entscheidet, was als Nächstes passiert.

*(v1.46)* **Jeder Fehler hat seinen eigenen Schalter und seine eigene Anzahl an Neustartversuchen**, gruppiert nach dem
Teil der Maschine, von dem er kommt. Öffne eine Kategorie, um zu sehen, was jeder Fehler bedeutet, und wähle, was das
Toolkit dagegen tut. Ein **ausgeschalteter** Fehler wird nicht ignoriert — der Mäher hält weiterhin an, und du wirst
weiterhin benachrichtigt; er wird nur nicht für dich neu gestartet.

**Manche Fehler brauchen immer dich** — angehoben, gekippt, gefährliches Absacken, außerhalb der Grenzen. Solange einer
davon aktiv ist, sendet das Toolkit dem Mäher überhaupt nichts.

Es funktioniert nur, solange das Toolkit läuft — deshalb ist der dauerhaft laufende Dienst so wichtig.

Hier findest du auch **🛟 Mähwerk anheben zum Befreien** — bei einer Messerblockade, einem festgefahrenen Mäher oder
durchdrehenden Rädern hebt es das Mähwerk an, setzt fort und kehrt nach einem sauberen Lauf zu deiner Höhe zurück, mit
einer Obergrenze für die Versuche.

**🏠 Mäher kehrt bei einem Fehler zur Ladestation zurück** ist ebenfalls hier. Das ist eine Einstellung **auf dem Mäher
selbst** — dieselbe, die auch die offizielle Lymow-App hat — und wird hier angezeigt und gesetzt, damit beide Apps immer
übereinstimmen. In der Praxis übersteuert sie die Auto-Wiederaufnahme: Der Mäher macht sich innerhalb von Sekunden nach
einem Fehler auf den Heimweg, lange bevor die Wartezeit der Auto-Wiederaufnahme abgelaufen ist. Schalte sie aus, wenn du
lieber möchtest, dass das Toolkit einen angehaltenen Mäher an Ort und Stelle wieder in Gang bringt.

**🚫 Nicht vom Toolkit gestartete Mähvorgänge abbrechen** *(v2.8.1, standardmäßig aus)* beendet einen neuen
Mähvorgang, der von Hand in der offiziellen App, mit der Taste des Mähers oder von einem anderen Toolkit gestartet
wurde — innerhalb von Sekunden —, und **Nach dem Abbrechen** schickt den Mäher zur Ladestation oder lässt ihn dort
stehen, wo er angehalten hat. Ein Mähvorgang, den dieses Toolkit gestartet hat, das Fortsetzen nach dem Laden und
ein Mähvorgang, den ein in der offiziellen App erstellter Zeitplan gestartet hat, werden nie abgebrochen.

**⚙️ Gleiche Einstellungen für alle Mäher** *(v2.8.1)* steht oben in diesem Bereich, wenn dein Konto mehr als
einen Mäher hat. **Ein:** ein gemeinsamer Satz „Warnungen & Fehler“ für jeden Mäher — Fehlerbehandlung,
Auto-Wiederaufnahme, Befreien durch Anheben des Mähwerks, das Abbrechen nicht vom Toolkit gestarteter Mähvorgänge,
„Bei Fehler zur Ladestation“ des Mähers, RTK- und Verbindungsschutz und die Heatmaps (Tab „Karte“ ⚙️), RTK-Mess- und
Ladeprotokoll, „Ereignisse aufzeichnen“ und die Tage der Zonenfrische — auch für einen später hinzugefügten Mäher.
Beim Einschalten wird zuerst nachgefragt, und jeder Mäher übernimmt die Einstellungen des gerade angezeigten Mähers.
**Aus:** Jeder Mäher hat seine eigenen; die Mäher erscheinen als Liste — tippe die an, die du änderst, und
**Speichern** überträgt das Angezeigte auf jeden von ihnen (der Bereich weist darauf hin, wenn die gewählten Mäher
unterschiedlich eingestellt sind). Jedes Speichern nennt die Mäher, für die es galt, und das Ereignisprotokoll jedes
Mähers vermerkt es. Das sind die Einstellungen dieses Toolkits: Eine andere Installation (das Add-on für Home
Assistant, ein anderer Computer) behält ihre eigenen.

👉 Alle Details, jede Option und was es ganz bewusst nicht tut:
**[Schutzfunktionen und Auto-Wiederaufnahme](Safety-Guards-and-Auto-Recovery-de)**

## 💾 Karten — sichern und wiederherstellen ✅

Sichere deine aktuelle Karte, **benenne** deine Sicherungen, **stelle** eine gespeicherte Karte **wieder her** und **kopiere eine Karte zwischen zwei Mähern**, die dieselbe RTK-Basisstation teilen. Sicherungen sind Cloud-Wiederherstellungspunkte, du kannst sie also auf denselben Mäher oder einen anderen dir gehörenden Mäher zurückspielen.

👉 **[Karten, Zonen und Sicherungen](Maps-Zones-and-Backups-de)**

## 💾 Einstellungen — sichern & wiederherstellen 🧰 *(v2.14.0)*

Zieh mit dem Toolkit auf einen anderen Computer oder eine andere Plattform um (Windows, Mac, Linux, Docker oder das
Home Assistant-Add-on), ohne es neu einzurichten.

- **Einstellungen herunterladen** speichert eine Datei mit jeder Einstellung, die du vorgenommen hast — Voreinstellungen,
  Warnungen & Fehler, Zeitpläne, Schnitteinstellungen pro Zone, der Schnittwinkel-Versatz, Kanal-Einstellungen, Standorte,
  RTK-Basisnamen, die Satellitenbild-Ausrichtung und deine Home Assistant-Auswahl — sowie das, was die Karte zeigt: die
  Färbung der gemähten Flächen, den Zonenfrische-Verlauf und die RTK- und Verbindungs-Heatmaps. Deine Anmeldung,
  Passwörter und Tokens sind nie darin enthalten.
- Melde dich auf dem neuen Toolkit **mit derselben Methode wie zuvor an** (E-Mail, Google oder Apple — deine Adresse für
  unterwegs folgt deinem Konto), dann **Aus Datei wiederherstellen**. Das Toolkit zeigt, was die Datei ändern wird und ob
  ihre Mäher zu diesem Konto gehören, bewahrt eine Kopie deiner aktuellen Einstellungen auf, schreibt die Einstellungen
  der Datei und prüft danach jeden Wert.
- **Einstellungen von vor der Wiederherstellung** lädt diese Kopie herunter, sodass sich eine Wiederherstellung rückgängig
  machen lässt, indem du sie wiederherstellst.
- Die Wiederherstellung wartet, solange ein Mäher mäht oder ein Mehrfach-Durchgang oder Multi-Karten-Lauf im Gange ist.
- Fahre zuerst das alte Toolkit herunter: Zwei Toolkits auf einem Konto streiten sich um die Adresse für unterwegs.

## 🛰 Multiple RTK 🧰 *(v2.7.1)*

Für einen Garten mit **mehr als einer RTK-Basisstation**. Benenne jede Basis und ordne jede gespeicherte Karte der
Basis zu, auf der sie vermessen wurde, sodass das Wiederherstellen einer Karte die richtige Basis bindet, bevor der Mäher mäht, und seine
Position und die Heatmaps zusammenpassen — immer nur, während der Mäher auf seiner Ladestation steht *(v2.8.0)*. Jede Basis bekommt außerdem
ihre eigene Ausrichtung des Satellitenbilds: Drücke bei jeder Basis einmal pro Luftbild-Anbieter auf **Luftbild ausrichten**
*(v2.8.0)*. Ein Garten mit nur einer Basis braucht das nie.

👉 **[RTK- und Verbindungs-Heatmaps](RTK-and-Link-Heat-Maps-de)**

## 📷 Kamera — Signalpegel 🧰

Verliert die Live-Kamera ihr Bild, verbindet sie sich von selbst neu, und Auto wechselt selbstständig zwischen WLAN und 4G. Die Pegel, die beides steuern, legen Sie hier fest, **je Mäher**, und sie werden auf dem Toolkit selbst gespeichert, sodass jeder Browser und jedes Gerät, an dem Sie sich anmelden, dieselben Pegel nutzt und ein Update sie behält. Die Standardwerte sind genau das, was das Toolkit vor diesen Reglern tat.

- **Nur WiFi — neu verbinden, wenn das WiFi-Signal mindestens** (Standard -70 dBm). Senken Sie ihn Richtung -95 dBm, wenn Ihr Mäher in einem Teil des Gartens mit schwachem Signal arbeitet und die Kamera dort nie von selbst zurückkam.
- **Vor jedem 4G-Versuch auf ein 4G-Mindestsignal warten** (standardmäßig aus: ein verlorenes 4G-Bild wird alle 5 Sekunden erneut versucht). Schalten Sie es ein, damit jeder Versuch auf den 4G-Pegel des dann erscheinenden Reglers wartet.
- **Auto — WiFi für 4G verlassen bei**: **Verlorene Bilder** (Standard, 5 pro Sekunde gegenüber der normalen Rate des Bildes) oder **WiFi-Signal (dBm)**. Jede Wahl zeigt ihren eigenen Regler. Ein Bild unter 3 Bildern pro Sekunde ist immer ein Grund zu wechseln.
- **Auto — zurück zu WiFi, wenn das WiFi-Signal mindestens** (Standard -70 dBm). Er bleibt immer mindestens 5 dBm über dem Verlassen-Pegel, damit Auto nicht hin und her springen kann; das Toolkit sagt es, wenn es einen der beiden verschiebt, um den Abstand zu halten.

Eine Live-Zeile über den Reglern zeigt das aktuelle WLAN- und 4G-Signal des Mähers und, während ein Auto-WLAN-Bild läuft, dessen Bildrate und verlorene Bilder, sodass Sie einen Pegel mit der echten Zahl vor Augen wählen. **Standardwerte wiederherstellen** setzt einen Mäher auf das Verhalten vor 2.1.5 zurück. dBm ist die Signalstärke: näher an 0 ist stärker, -65 dBm stark, -95 dBm sehr schwach.

## 🌍 Konto ✅

Melde dich aus **jeder Region** an — USA, Europa, Sydney, Hongkong, Singapur — und in der Kopfzeile gibt es eine Schaltfläche
**Abmelden**: **Auf diesem Gerät abmelden**, um Region oder Konto zu wechseln, oder **Auf allen Geräten abmelden**
*(v2.8.0)*, um jede Sitzung deines Lymow-Kontos auf einmal zu beenden — die offizielle App auf jedem Handy, jedes
Toolkit und jedes Home-Assistant-Add-on. Alle melden sich danach mit deinem Passwort neu an. Wenn dein Mäher nicht in der Liste erscheint, liegt es
fast immer an der Region. Siehe **[Erster Start und Anmeldung](First-Run-and-Sign-In-de)**.

## 💡 Beleuchtung 🧰

Der Abschnitt **Beleuchtung** (vor v2.7.2 *Nachtlichter* genannt) steuert zwei getrennte Lichter am
Mäher: den **Scheinwerfer**, mit dem er nachts fährt, und die roten/grünen **Anzeige-LEDs** an seinem Gehäuse.

### 🌙 Nachts mit Licht fahren

Das ist der eigene **Scheinwerfermodus** des Mähers (dieselbe Einstellung wie in der Lymow-App), von hier aus gesetzt.
Das Toolkit schreibt das Fenster **auf den Mäher**, prüft, dass der Mäher es übernommen hat, und der Mäher führt es
dann selbst aus — ob das Toolkit offen ist oder nicht. *(v2.7)*

Wähle einen **Modus**:

- **Feste Zeiten** — das Von und Bis, das du festlegst.
- **Sonnenuntergang bis Sonnenaufgang** — täglich aus der eigenen Position des Mähers berechnet (sein Kartenursprung oder
  letzter GPS-Fix), denn der Mäher hat keinen Tageslichtsensor. **Puffer** fügt auf beiden Seiten Minuten Dunkelheit
  hinzu: Das Fenster öffnet so viele Minuten vor Sonnenuntergang und schließt so viele Minuten nach
  Sonnenaufgang (20–30 decken Abend- und Morgendämmerung ab). Das Panel zeigt den heute berechneten Sonnenuntergang, Sonnenaufgang und das Fenster.

In beiden Fällen gehen die Lichter **nur an, während der Mäher innerhalb des Fensters tatsächlich mäht oder fährt** —
nie während er wartet, lädt oder auf der Ladestation steht. **Die Rückfahrt zur Ladestation zählt als
Fahren**: Der Mäher schaltet sein Licht für die ganze Heimfahrt ein, denn genau dann muss er den QR-Code der
Ladestation sehen, und das Licht geht aus, sobald er angekommen ist.

Der Mäher hält sein Fenster in der UTC-Uhr; das Toolkit rechnet am Tag des Schreibens aus deiner Toolkit-**Zeitzone**
(nächster Abschnitt) um und schreibt neu, wenn die Sommerzeit es verschiebt. Die Zeile
**Auf dem Mäher gespeichert** unter dem Zeitplan zeigt, was der Mäher tatsächlich hält, in deiner Zeit, und
sagt, wenn ein Schreiben nicht bestätigt wurde. Das Ausschalten des Zeitplans löscht nur ein Fenster, das das Toolkit
geschrieben hat; ein Fenster, das du in der Lymow-App gesetzt hast, bleibt unangetastet.

Hake **Anzeige-LEDs einbeziehen** an, damit die Gehäuse-LEDs (unten) während derselben Nachtlicht-Stunden
angehen, solange der Mäher arbeitet — das Toolkit erledigt das, es muss also laufen.

Ein **manueller** Tipp auf den Scheinwerfer schaltet ihn sofort, auf der Kamera oder in der **[Übersicht](Overview-Tab-de)**.

### 💡 Anzeige-LEDs *(v2.7.3)*

Die roten und grünen **Status-LEDs am Gehäuse** des Mähers — das, was die Lymow-App **Vehicle LED**
nennt. Der Schalter schaltet sie **ein oder aus** und zeigt immer den Zustand, den der Mäher selbst
meldet, sodass eine Änderung hier auch in der offiziellen App erscheint. Aus lässt sie dunkel; ein
lässt sie leuchten. Nutze **Anzeige-LEDs einbeziehen** unter *Nachts mit Licht fahren* (oben), wenn du
sie nur während deiner Nachtlicht-Stunden an haben möchtest. Im **Flottenmodus** wählst du den Mäher
über den Selektor des Abschnitts — die LEDs jedes Mähers gehören ihm allein.

## 🕐 Zeitzone 🧰

**Stelle das früh ein — es wirkt sich auf viel mehr aus, als es den Anschein hat.** Eine Zeitzone bestimmt jede Zeit,
die das Toolkit dir *anzeigt*, und jede Zeit, zu der es *handelt*:

- Zeitstempel in Protokoll und Ereignisprotokoll
- den **[Mähkalender](Calendar-and-Scheduling-de)** — einschließlich, auf welchem Tag jeder Mähvorgang landet
- die Zeiten, zu denen deine **Zeitpläne** starten
- das Von/Bis-Fenster des Nachtlichts oben
- die Zeit, zu der automatische **[Updates](Updating-de)** installiert werden

Stelle sie auf die Zeitzone ein, in der dein **Mäher** steht. Das ist nicht immer die Zeitzone des Handys oder Computers,
auf dem du das Toolkit gerade ansiehst, und auch nicht die des Rechners, auf dem es läuft —
ein NAS oder ein Server steht sehr oft auf UTC.

### Mäheruhren *(v2.14.9)* ✅

Unter der Zeitzonenauswahl listet **Mäheruhren** jeden verbundenen Mäher mit seiner Firmware und der Zeitzone auf, die er für
seine eigenen Zeitpläne, das Nachtlicht und die Zeiten für Aufladen & Fortsetzen führt. Es ist **eine Einstellung, die er mit der offiziellen Lymow-App teilt**:
Wähle hier eine Zeitzone (oder gib dem Standort des Mähers eine eigene Zeitzone) und das Toolkit schreibt sie auf den Mäher, sodass die App sie
anzeigt; stellst du eine Zeitzone in der App ein, hat der Mäher sie, und das Toolkit zeigt und verwendet sie. **Jetzt setzen** schreibt die hier gewählte Zeitzone
sofort. Mäher-Firmware **ab v2.1.51.2** speichert die Zeitzone unter ihrem Namen und passt sich von selbst an die Sommerzeit an;
ältere Firmware speichert einen festen Abstand zu UTC, den das Toolkit bei jedem Wechsel der Sommerzeit korrigiert. Zeitpläne aus
der offiziellen App erscheinen im [Kalender](Calendar-and-Scheduling-de) zu der Zeit, zu der der Mäher sie tatsächlich ausführt.

**An Sommerzeit anpassen** — lass das **eingeschaltet**, dann wandert die Uhr mit den Jahreszeiten, so wie es deine
Region tut, und 20:00 Uhr bleibt 20:00 Uhr im Sommer wie im Winter. Schalte es **aus**, und das Toolkit hält das ganze
Jahr über einen festen Versatz zu UTC: New York bleibt auch im Juli auf UTC−05:00. Das Panel zeigt den Versatz, auf
dem es gerade steht, und warnt dich, wenn ein fester Versatz eine Stunde von den Uhren deiner Region abgedriftet ist.

## 🔋 Aufladen & Fortsetzen ✅

Zwei Schalter, beides echte Mäher-Einstellungen — die offizielle App sieht also auch jede Änderung. Der Mäher hält sich
an die Nicht-stören-Zeiten, egal ob Auto-Aufladen & Fortsetzen an oder aus ist (die offizielle App macht es genauso),
jeder Schalter ist also unabhängig *(v2.12.1)*.

- **Auto-Aufladen & Fortsetzen** (Schalter) — der Schalter „Aufladen & Fortsetzen“ der offiziellen App. Ein: Der Mäher
  fährt bei deinem Rückkehr-Wert zum Laden an die Ladestation und fährt wieder hinaus, um den Mähvorgang zu beenden,
  sobald er deinen Fortsetzen-Wert erreicht — innerhalb der Nicht-stören-Zeiten. Aus: Er mäht, bis der Akku schwach ist,
  und bleibt an der Ladestation; auch das Toolkit schickt ihn dann nicht wieder hinaus.
- **Nicht stören** (Schalter) — das „Nicht stören“ der offiziellen App. Ein: Mähvorgänge dürfen nur zwischen **Startzeit**
  und **Endzeit** starten (in deiner Ortszeit; die App zeigt dieselben Stunden andersherum an) — außerhalb davon wird kein
  Mähvorgang gestartet, weder vom Toolkit, seinen Zeitplänen noch von der offiziellen App, und nach dem Aufladen fährt
  der Mäher nur innerhalb davon wieder hinaus. Das Zeitfenster kann über Mitternacht gehen (06:00 bis 23:00 lässt
  23:00–06:00 ruhig). Aus: Mähvorgänge dürfen zu jeder Stunde starten — das Toolkit schreibt dieselbe Startzeit und
  Endzeit auf den Mäher, die auch die offizielle App bei ausgeschaltetem „Nicht stören“ schreibt.
- **Zur Ladestation bei** / **Fortsetzen nach Laden auf** — 5–95 % in Schritten von 5 %; der Fortsetzen-Wert liegt immer über dem Rückkehr-Wert.
- **Zeitfenster** *(v2.12.0)* — **Feste Zeiten** = die Startzeit und Endzeit, wie du sie einstellst. **Sonne & Tau (automatisch)** = das
  Toolkit berechnet die Zeiten jeden Tag aus der Position des Mähers und schreibt sie auf den Mäher, sodass sie auch bei
  geschlossenem Toolkit gelten. **Mähen starten**: eine feste Anzahl **Minuten nach Sonnenaufgang** oder **Wenn der Tau abgetrocknet ist**
  laut Wettervorhersage. **Mähen stoppen**: **Bei Sonnenuntergang** (abzüglich **Minuten vor Sonnenuntergang**) oder **Wenn Tau einsetzt**
  laut Vorhersage — was an einem trockenen Abend deutlich nach Einbruch der Dunkelheit sein kann. Eine Vorhersage-Wahl fragt dich zuerst,
  ob du die **Gegend** deines Mähers (seine Position auf etwa 11 km gerundet, nie der genaue Ort) mit dem kostenlosen Wetterdienst
  Open-Meteo teilen möchtest; die Vorhersage wird erst nach deiner Zustimmung abgerufen, alle 3 Stunden und jeden Tag, und
  **Teilen beenden** beendet es. Ist die Vorhersage an einem Tag nicht zu bekommen, gelten Sonnenaufgang + deine Minuten und
  Sonnenuntergang, und die Statuszeile sagt das. Die Statuszeile zeigt die heutigen Zeiten, Sonnenauf- und -untergang, wann der Tau
  abtrocknet und einsetzt, und ob der Mäher sie bestätigt hat.

Das Panel zeigt, was der Mäher selbst meldet. **Speichern** wartet, bis der Mäher seine aktuelle Einstellung gemeldet hat,
sendet die ganze Einstellung und sagt dann, ob der Mäher sie bestätigt hat. Das Toolkit hält sich an dieselben Zeiten, wenn
es den Mäher nach einem Ladevorgang wieder hinausschickt. Sehen die Zeiten in der Lymow-App je ausgegraut aus, stelle sie noch einmal ein.

## 🌐 Sprache 🧰

**Toolkit anzeigen auf** einer von 17 Sprachen: Englisch (US), Englisch (UK), Niederländisch, Deutsch, Französisch,
Spanisch, Dänisch, Finnisch, Schwedisch, Tschechisch, Slowakisch, Ungarisch, Estnisch, Lettisch, Litauisch, Italienisch
und Portugiesisch. Jeder Tab, jede Hilfe, jede Meldung und die Wiki-Links folgen ihr, und Datum und Uhrzeit werden so
geschrieben, wie deine Sprache sie schreibt.

Die Auswahl wird **auf dem Server gespeichert** und gilt damit für die ganze Installation — jeder Browser, jedes Handy
und jedes Home-Assistant-Panel, das das Toolkit öffnet, zeigt dieselbe Sprache. Du kannst sie auch auf dem
Anmeldebildschirm wählen, bevor du dich angemeldet hast. Eine Änderung lädt die Seite neu.

Die Übersetzungen werden von Besitzern in der Community geprüft. Wenn eine Formulierung falsch klingt, verwende
**Bessere Formulierung vorschlagen** im Sprach-Panel — es öffnet einen vorausgefüllten Bericht mit dem betreffenden Text.

## 📏 Einheiten ✅

**Imperial oder Metrisch** für alles, was angezeigt wird — Präzision in Yards oder Metern, Fläche, Schnitthöhe
und so weiter.

## ⚙️ Mähoptionen ✅

Echte Mäher-Einstellungen, jede zeigt, **worauf dein Mäher gerade eingestellt ist**, damit du sie mit der
offiziellen App vergleichen kannst.

| Einstellung | Was sie tut |
|---|---|
| **Bei Regen mähen** | Ob der Mäher bei Regen mäht. Ist es aus und wird Regen erkannt, kehrt der Mäher zur Ladestation zurück und du bekommst eine Benachrichtigung — und ein Zeitplan, der während Regen startet, beginnt keinen Mähvorgang. |
| **Lade-Handbremse** | Eine Parkbremse für die Ladestation: **Ein** blockiert die Räder des Mähers, während er lädt, damit er nicht von den Ladekontakten rollen oder geschoben werden kann. **Aus** lässt sie frei. *(Hieß vor v1.48.1 „Ladesperre“.)* |
| **Weg zur Ladestation** | Die Route nach Hause. **Direkter Weg** fährt geradewegs über den Rasen zurück; **Am Rand entlang** folgt stattdessen der Zonengrenze — länger, bleibt aber am Rand. *(Neu in v1.48.1.)* |
| **Unkraut & Schösslinge beim Fahren ignorieren** | Der Schalter der offiziellen App *(v2.12.0)*: Bei der Hindernisvermeidung Smart lässt **Ein** den Mäher durch Unkraut und dünne Schösslinge hindurchfahren, statt sie zu umfahren; **Aus** behandelt sie als Hindernisse. Auf dem Mäher gespeichert; wird nur angezeigt, solange die Hindernisvermeidung auf Smart steht. |

Alle drei sind **auf dem Mäher** gespeichert, gelten also auch für geplante Mähvorgänge und für Mähvorgänge, die aus
der offiziellen App gestartet werden. Wenn du eine änderst, liest das Toolkit sie vom Mäher zurück und meldet sie erst
als gespeichert, wenn der Mäher es bestätigt.

> **Behoben in v1.48.1:** Jede dieser Einstellungen, deren Wert eine „Null“ ist — **Bei Regen mähen → Aus**, die
> **Lade-Handbremse** und **Am Rand entlang** — ging auf dem Weg zum Mäher verloren, der dann behielt, was
> er ohnehin schon hatte. Sie auszuwählen sah so aus, als würde es funktionieren, änderte aber nichts. Jetzt werden sie
> korrekt übernommen.

Die Dropdowns zeigen nicht mehr „Auswählen…“ — jedes beginnt mit der echten Einstellung deines Mähers. Bis der Mäher
eine gemeldet hat, wartet das Bedienelement, statt einen Wert zu zeigen, den er nicht bestätigt hat.

## 📱 Handy-Zugriff & Benachrichtigungen 🧰

Ein kostenloser, sicherer Link, um das Toolkit von überall zu erreichen — **kein Konto anlegen, keine Router-Einrichtung,
keine Portweiterleitung** — plus ein **QR-Code**, um es wie eine App auf den Startbildschirm deines Handys zu legen.

Die Adresse ist **dauerhaft**: Sie bleibt nach einem Neustart des Mähers oder des Toolkits gleich, und es wird
**geprüft, dass sie wirklich verbindet, bevor der QR-Code angezeigt wird** — du scannst also nie einen toten Link.

👉 **[Fernzugriff und dein Handy](Remote-Access-and-Phone-de)** — einschließlich dessen, was das für die Sicherheit
bedeutet, und wie du ihn abschaltest.

**Push-Benachrichtigungen** liegen im selben Abschnitt: Benachrichtigungen auf dem Sperrbildschirm ohne App und ohne Home
Assistant, über den eigenen Browser des Handys, kostenlos. Schalte sie vom Handy aus ein: Öffne das Toolkit über seinen
https-Fernzugriffs-Link, lege es auf den Startbildschirm (ein Tipp auf Android; zwei Tipps auf dem iPhone, auf der Seite gezeigt)
und drücke **Für dieses Handy einschalten**. Dieselben Nachrichten und dieselbe Liste **Welche Benachrichtigungen** wie beim
Home-Assistant-Kanal; nur ein Kanal gleichzeitig. Ganze Seite: **[Push-Benachrichtigungen](Push-Notifications-de)**.

**Lymows eigene Benachrichtigungen** *(v2.8.1)*: Die Meldungen, die die offizielle App bekommt („Mähvorgang
gestartet“, Regen, Ladefehler), kommen über denselben Kanal, eine pro Ereignis. Die dort angezeigte
**Benachrichtigungsstufe** ist die Einstellung der offiziellen App für jeden einzelnen Mäher; das Toolkit hält sie
auf **Alle**, und sie ist gesperrt, weil das Toolkit durch diese Meldungen auch aufwacht und auf sie reagiert. Was
auf deinem Handy ankommt, wählst du weiterhin unter **Welche Benachrichtigungen**.

**Immer verbunden bleiben** *(v2.8.1, unter Verbindung)*: ein Schalter, standardmäßig aus. Steht der Mäher seit
einer Minute und gibt es nichts zu erfassen, trennt das Toolkit die Verbindung zur Lymow-Cloud, so wie die offizielle
App, wenn sie geschlossen ist, und verbindet sich sofort wieder, sobald Lymow meldet, dass der Mäher gestartet ist,
den Mähvorgang fortgesetzt hat oder wegen eines Fehlers angehalten hat, wenn du die Seite öffnest, einen Befehl
sendest, vor einem Toolkit-Zeitplan und für die Kamera. Ein = rund um die Uhr verbunden bleiben, wie bisher. Siehe
**[Erweiterte Daten](Advanced-Data-Tab-de)** → Cloud-Verkehr.

**Netzwerkpriorität** *(v2.8.6, unter Verbindung)*: die eigene Einstellung des Mähers, dieselbe wie in der offiziellen App
unter Einstellungen → Netzwerk → Netzwerkpriorität, für jeden Mäher. **WiFi bevorzugt**: Der Mäher nutzt WiFi, wenn es
verfügbar ist, und wechselt von selbst auf 4G, wenn WiFi ausfällt. **4G bevorzugt**: Er nutzt immer Mobilfunkdaten, wenn
4G verfügbar ist — dabei können Mobilfunkkosten anfallen. Das Toolkit fragt vor dem Umschalten nach und meldet, wenn der
Mäher es bestätigt hat.


## 🌱 Schwellenwerte der Zonenfrische 🧰

Nach wie vielen Tagen eine Zone orange wird, und nach wie vielen rot. Beschrieben in
**[Kalender und Zeitplanung](Calendar-and-Scheduling-de)**.

## 🛰 RTK-Präzision und Verbindungsgrenzen 🧰

Wie präzise der GPS-Fix sein muss, bevor das Toolkit den Mäher pausiert, und was bei einer abgerissenen Funkverbindung
passiert — beides **pro Zone oder Verbindungsweg** einstellbar, nicht nur global, plus jeweils ein Abstand „nahe der
Ladestation überspringen“. Diese Bedienelemente findest du in den Einstellungen der **Präzisions-Heatmap (🛰)** und der
**Verbindungs-Heatmap (📡)** auf der Karte, wo du die Zonen sehen und auswählen kannst.

👉 **[RTK- und Verbindungs-Heatmaps](RTK-and-Link-Heat-Maps-de)**

## 🔑 Dashboard-Passwort

Das Passwort, das die Webseite selbst schützt — getrennt von deinem Lymow-Konto. Es hält jeden anderen in deinem
Netzwerk (oder im Internet, falls du den Fernzugriffs-Link aktiviert hast) davon ab, deinen Mäher zu fahren. Wähle
ein starkes.

## 🔔 Updates ✅

Neu in **v1.44.0**. Sagt dir, wenn eine neue Version erschienen ist, und kann sie unter Windows, macOS und Linux
für dich installieren.

| Bedienelement | Was es tut |
|---|---|
| **Nach Updates suchen** | Jetzt sofort nachsehen, statt auf die nächste geplante Prüfung zu warten |
| **Wie oft** | Stündlich, täglich, wöchentlich, monatlich — oder nie |
| **Updates automatisch installieren** | Standardmäßig aus. Installiert zu der Zeit, die du unten festlegst |
| **Installieren um** | Tageszeit für automatische Installationen — wähle eine, zu der der Mäher normalerweise auf der Ladestation steht |
| **Rollback-Version** | Zu einer früheren Version zurückkehren (nur v1.44.0 und neuer) |

Es installiert **nie, während ein Mäher arbeitet** — wenn **irgendein** Mäher im Konto mäht, pausiert, andockt
oder zurückkehrt, wartet das Update, bis alle auf der Ladestation oder im Ruhezustand sind, statt den Tag auszulassen
(seit v2.8.1 gilt das für jeden Mäher, nicht nur für den gerade angezeigten).

**v2.8.1 schaltet automatische Updates einmalig für jede Installation ein** (zu der hier eingestellten Zeit, wenn
alle Mäher im Ruhezustand sind), mit einem Hinweis; schaltest du sie hier aus, bleiben sie aus. Unter Linux und
macOS installiert ein Update die Pakete der neuen Version, bevor es irgendeine Datei austauscht.

**Installieren um** richtet sich nach deinem Abschnitt **Zeitzone** oben, nicht nach der Uhr des Rechners, auf dem es
läuft — ein NAS oder Server steht sehr oft auf UTC. Behoben in v1.45.0.

Unter **Docker** und **Home Assistant** kann das Toolkit sich nicht selbst ersetzen, deshalb sind seine eigenen
Bedienelemente für die automatische Installation dort ausgeblendet: Docker aktualisiert mit `docker compose pull`
(der Tab „Updates“ hat eine Schritt-für-Schritt-Anleitung **Automatische Updates einschalten** mit Watchtower,
v2.8.1), und unter Home Assistant schaltet das Toolkit die eigenen Schalter **Automatisch aktualisieren** und
**Watchdog** von Home Assistant für das Add-on ein (v2.8.1) und zeigt beide Schalter hier an.

Es werden nur echte Releases angeboten; Testbuilds werden nie angekündigt. Die Prüfung fragt die öffentliche
Release-Seite auf GitHub, welche Version die neueste ist — nichts über dich oder deinen Mäher wird gesendet, und du
kannst sie komplett abschalten.

Docker und Home Assistant zeigen den Hinweis, werden aber auf ihre eigene Weise aktualisiert — siehe
**[Aktualisieren](Updating-de)**.

## Eine Einstellung nicht gefunden?

Manches ist dort, wo du es benutzt, und nicht in den Einstellungen:

| Du suchst | Hier ist es |
|---|---|
| Schnitthöhe, Geschwindigkeit, Muster, Winkel, Bahnabstand, Mähreihenfolge | **Mäheinstellungen** auf der Karte — **[Schnitteinstellungen](Cutting-Settings-Explained-de)** |
| Messerdrehzahl pro Zone, RTK-Grenzen pro Zone | Overlay-Einstellungen der Karte — **[RTK-Heatmaps](RTK-and-Link-Heat-Maps-de)** |
| Farbe der Mähspur und Löschen | Die Overlay-Zeile auf der Karte — **[Übersicht](Overview-Tab-de)** |
| Kamera-Wahl WiFi/4G | **[Tab „Fernsteuerung“](Remote-Tab-de)** |
| Kamera-Signalpegel — Neuverbindungspegel, 4G-Minimum, wann Auto geht und zurückkommt | Abschnitt **Kamera** oben |
| Zeitpläne | **[Kalender](Calendar-and-Scheduling-de)** |
