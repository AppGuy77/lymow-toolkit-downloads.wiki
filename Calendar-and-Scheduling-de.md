🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt) · [🇨🇳 简体中文](Calendar-and-Scheduling-zh) · [🇵🇱 Polski](Calendar-and-Scheduling-pl) · [🇭🇷 Hrvatski](Calendar-and-Scheduling-hr) · [🇸🇮 Slovenščina](Calendar-and-Scheduling-sl) · [🇳🇴 Norsk bokmål](Calendar-and-Scheduling-nb) · [🇲🇾 Bahasa Melayu](Calendar-and-Scheduling-ms) · [🇮🇳 தமிழ்](Calendar-and-Scheduling-ta)

# 🗓️ Kalender und Zeitplanung

Der Tab, den die offizielle App nicht hat: ein echter Kalender mit dem Mähverlauf, eine Frische-Karte, die dir
sagt, was fällig ist, und ein Zeitplaner mit Regeln, die der Mäher selbst nicht beherrscht.

> ### 🖥️ Zeitpläne starten von *deinem Computer* aus
> Diese erweiterten Regeln — mehrere Mähvorgänge am selben Tag nacheinander, gerade/ungerade Tage, Einstellungen pro Aufgabe, Multi-Karte,
> Drehen des Winkels — gibt es auf dem Mäher nicht, deshalb startet das Toolkit jeden Mähvorgang zur richtigen Zeit
> von dem Rechner aus, auf dem es installiert ist. **Die Webseite muss nicht offen sein**, aber das
> Programm muss laufen. Ist das Toolkit zur geplanten Zeit aus (oder der Computer im
> Ruhezustand), startet dieser Mähvorgang nicht. Unter Windows und Linux richten die Installer es als
> dauerhaften Hintergrunddienst ein; bei Docker und Home Assistant übernimmt das der laufende Container.

## Kalender mit Mähverlauf 🧰

Ein **Tag / Woche / Monat**-Kalender deiner **abgeschlossenen Mähvorgänge**, geholt aus dem echten Mähverlauf
deines Lymow-Kontos — dieselben Daten, die die offizielle App verwendet.

Jeder Tag zeigt, welche Zonen gemäht wurden. Tippe auf einen, um Folgendes zu sehen:

- **Fertigstellung in %**, **Fläche**, **Laufzeit** und **verbrauchter Akku**
- eine **Miniaturansicht des genauen Wegs, den der Mäher gefahren ist**, mit dem echten **Schnittwinkel** jeder
  Zone darauf eingezeichnet

**Alles wird pro Zone erfasst.** Jede Zone eines Mähvorgangs bekommt ihre eigene Frischefarbe grün/orange/rot —
Tage, seit *diese* Zone zuletzt gemäht wurde, Stand heute — und die Gesamtfarbe des Eintrags folgt seiner
**am meisten überfälligen Zone**. Eine gestern nachgemähte Zone kann also im Mähvorgang der letzten Woche grün
erscheinen.

Mähvorgänge sind als **Abgeschlossen** oder **Unterbrochen** markiert, und **nur wirklich abgeschlossene
Mähvorgänge zählen** für Frische und Verlauf.

## 🌱 Frische-Overlay

Auf der Karte färbt der Schalter **Zonenfrische** jede Zone danach, **wie lange sie zuletzt vollständig gemäht
wurde**:

- 🟢 **grün** — kürzlich gemäht
- 🟠 **orange** — wird bald fällig
- 🔴 **rot** — überfällig oder noch nie gemäht

Die Schwellenwerte in Tagen legst du fest. Es ist der schnellste Weg zu sehen, was als Nächstes gemäht werden
muss. Fahre mit der Maus über eine Zone für ein 🗓 **„Zuletzt gemäht“**-Datum.

Schalte **Erweitert** ein, um **jeden Mäher deines Kontos** einzubeziehen, damit eine gemeinsam genutzte Zone
zählt, egal welcher Mäher sie zuletzt gemäht hat.

> **Es rät nie.** Die Frische rechnet nur Zonen an, die ein **abgeschlossener** Mähvorgang tatsächlich
> als gemäht gemeldet hat. Ein Mähvorgang, der keine Zonenliste gemeldet hat, färbt *nichts* — das Toolkit
> nimmt nicht an, „er hat wahrscheinlich alles gemacht“. Deshalb kann eine Zone rot bleiben, bis ein Mähvorgang
> sie wirklich abdeckt.

Deine Ein/Aus-Wahl wird gemerkt und bei jedem Verbinden oder Mäherwechsel neu geprüft.

> ### ⏳ Warum das erste Laden einen Moment dauert
> Kalender und Zonenfrische sind nicht vorgetäuscht — sie lesen deinen **echten Mähverlauf aus der Lymow-
> Cloud**, Seite für Seite, plus die Details zu jedem einzelnen Mähvorgang. Das Toolkit macht das so schnell
> wie möglich (eine wiederverwendete Verbindung, Zwischenspeicher, paralleles Laden) und **wärmt beides in dem Moment vor, in dem du
> dich verbindest**, sodass sie meist fertig sind, bevor du sie öffnest. Ein gerade beendeter Mähvorgang erscheint sofort.
> Beim ersten Öffnen oder über eine langsame Internetverbindung ist aber mit einem kurzen Ladekreis zu rechnen. Lässt du das
> Toolkit laufen, bleibt es vorgewärmt.

## 📅 Der Zeitplaner

Starte über **Mähvorgang planen** im Tab Übersicht oder Kalender.

**Wann er startet** *(v2.9.2)*: Ein geplanter Mähvorgang wartet, bis der Akku den Fortsetzungs-Ladestand von **Aufladen & Fortsetzen** erreicht
(**80 %**, wenn Automatisches Aufladen & Fortsetzen aus ist), und startet bei eingeschaltetem **Nicht stören** nur innerhalb seiner Zeiten **Startzeit – Endzeit**
— egal, ob Automatisches Aufladen & Fortsetzen an oder aus ist *(v2.12)*. Ist „Nicht stören“ aus, kann er zu jeder Uhrzeit starten.
Sind diese Zeiten für den Tag abgelaufen, wird der Mähvorgang **übersprungen**, und du wirst benachrichtigt (Ereignisprotokoll und Handy-Benachrichtigung). Ein
Start, auf den der Mäher nicht reagiert, wird erneut versucht.

**Zonenreihenfolge** *(v2.9.2)*: **Zonen wählen…** listet deine Zonen in der **Mähreihenfolge**, in der du sie ankreuzt; zieh eine, um sie zu verschieben.
Zonen auf anderen gespeicherten Karten werden Karte für Karte gemäht, in der Reihenfolge, in der jede Karte zuerst vorkommt.

### Wiederholungsregeln

- **Einmalig (ein Datum)**, **Wöchentlich (Tage)** oder **Gerade Tage** / **Ungerade Tage**.
- **Mehrere Mähvorgänge am selben Tag**, die **nacheinander** laufen — der nächste startet, wenn der vorherige
  fertig ist. (Die Dauer eines Mähvorgangs ist vorab nicht bekannt, deshalb ist das Verketten die einzige
  Möglichkeit, das korrekt zu machen.)

### Einstellungen pro Aufgabe

Jede geplante Aufgabe kann ihre eigene Schnitthöhe, Mähgeschwindigkeit, Messerdrehzahl, ihr eigenes Muster, ihren
eigenen Bahnabstand, Randrunden und Richtung, Hindernis- und Verbindungsweg-Einstellungen, Schnittwinkel und
Schachbrett-Einstellungen mitbringen — oder einfach deine gespeicherten Einstellungen verwenden. Siehe
**[Schnitteinstellungen erklärt](Cutting-Settings-Explained-de)**.

> ⚠️ **Prüfe die Messerdrehzahl bei Zeitplänen, die vor v1.45.2 angelegt wurden.** Die Liste der Messerdrehzahlen hier verwendete eine
> ältere Nummerierung, sodass die Wahl von **Power** tatsächlich **Eco** plante und **Turbo**
> **Standard**. Das ist behoben — aber ein mit der alten Liste gespeicherter Zeitplan lässt sich nicht von einem
> korrekten unterscheiden, deshalb wird er als Eco oder Standard gelesen, bis du die Aufgabe öffnest und die Drehzahl neu wählst.

### Feine Extras

- **Schnittwinkel pro Durchlauf drehen**, um einen Betrag deiner Wahl (1–179°, vorher fest 30°),
  damit er nicht jedes Mal exakt dieselben Streifen legt — besser für den Rasen und weniger sichtbare Abnutzung.
- **Über mehrere Karten planen** in einer einzigen Aufgabe.
- Einen einzelnen Termin **überspringen** oder eine ganze Serie **löschen**.
- Ein laufender geplanter Mähvorgang kann **sicher gestoppt** werden — er dockt zuerst an, wenn das das Richtige
  ist.

### Es kennt auch deine Zeitpläne aus der offiziellen App

Das Toolkit **liest die Zeitpläne, die du in der offiziellen Lymow-App angelegt hast**, zeigt sie im Kalender,
**warnt dich, wenn einer sich mit einem Toolkit-Mähvorgang überschneidet**, und kann einen Zeitplan der
offiziellen App für dich **löschen**. Das vermeidet das klassische Problem, dass sich zwei Zeitplaner um denselben
Mäher streiten.

*(v2.9.2)* Sie laufen auf dem Mäher selbst, deshalb gelten die Regeln des Toolkits (Ladestand, Zeiten) für sie nicht — das steht auch im
Kalender. Öffne einen und drück **✎ Im Toolkit bearbeiten**: Beim Speichern wird er zu einem Toolkit-Zeitplan und aus der
Lymow-App entfernt. Das Toolkit prüft beim Mäher nach, dass er entfernt wurde, damit er nie doppelt läuft; bestätigt der Mäher das nicht,
bleibt deine Toolkit-Kopie ausgeschaltet, und du wirst benachrichtigt. Jede Zone mäht mit ihren eigenen gespeicherten Schnitteinstellungen.

*(v2.8.1)* Beim Öffnen des Kalenders werden sie erneut vom Mäher gelesen, und eine Zeile unter dem Kalender zeigt, wann sie
zuletzt gelesen wurden (**📱 Zeitpläne der offiziellen App: vor 2 min vom Mäher gelesen**). **Nicht vom Toolkit
gestartete Mähvorgänge abbrechen** (Warnungen & Fehler) bricht nie einen Mähvorgang ab, den einer dieser Zeitpläne gestartet hat — siehe
**[Schutzfunktionen](Safety-Guards-and-Auto-Recovery-de)**.

## 🔁 Erneut mähen

Bei jedem Mähvorgang im Kalender lässt **Noch einmal mähen** entweder dieselben Zonen **sofort** noch einmal mähen oder
öffnet den Zeitplaner **vorausgefüllt** mit den Zonen und Einstellungen dieses Mähvorgangs.

## Fehlerbehebung bei Zeitplänen

**Ein geplanter Mähvorgang ist nicht gelaufen.** Nach Wahrscheinlichkeit geordnet:

1. **Das Toolkit lief zu dieser Zeit nicht** — Computer aus, im Ruhezustand, Dienst gestoppt oder Container
   nicht aktiv. Das ist mit Abstand die häufigste Ursache.
2. **Zeitzone.** Zeitpläne starten zu ihrer **lokalen** Zeit, eingestellt unter **Einstellungen → Zeitzone** — seit
   v1.45.0 ein eigener Abschnitt und den ersten Blick wert. Diese Zone entscheidet auch, **unter welchem Tag** jeder
   Mähvorgang in diesem Kalender abgelegt wird; vor v1.45.0 wurde die Zone des Browsers verwendet, sodass ein
   Mähvorgang am späten Abend am falschen Tag erscheinen konnte.
3. **Der Mäher konnte nicht starten** — angedockt mit einem Fehler, niedriger Akku oder „Bei Regen mähen“ bei
   Regen ausgeschaltet. Sieh ins **Ereignisprotokoll** unter **[Erweiterte Daten](Advanced-Data-Tab-de)**.
4. **Eine vorherige Aufgabe desselben Tags war noch nicht fertig** — verkettete Aufgaben warten auf die davor.
5. **Verbindungskonflikt** — wenn die offizielle App oder eine zweite Toolkit-Installation die einzige erlaubte
   Verbindung deines Kontos belegt hat. Siehe **[Fehlerbehebung](Troubleshooting-de)**.

Das **Ereignisprotokoll** hält fest, was passiert ist, in verständlichem Deutsch, und ist der richtige Ort, um
zuerst nachzusehen.
