🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt) · [🇨🇳 简体中文](RTK-and-Link-Heat-Maps-zh) · [🇵🇱 Polski](RTK-and-Link-Heat-Maps-pl) · [🇭🇷 Hrvatski](RTK-and-Link-Heat-Maps-hr) · [🇸🇮 Slovenščina](RTK-and-Link-Heat-Maps-sl) · [🇳🇴 Norsk bokmål](RTK-and-Link-Heat-Maps-nb) · [🇲🇾 Bahasa Melayu](RTK-and-Link-Heat-Maps-ms) · [🇮🇳 தமிழ்](RTK-and-Link-Heat-Maps-ta)

# RTK- und Verbindungs-Heatmaps

Zwei unabhängige Heat-Overlays auf der Karte, jedes mit eigenen ⚙️ Einstellungen. Zeig eines, beide oder
keines. Sie sind 🧰 nur im Toolkit, sie entstehen aus **jedem Mähvorgang, den du machst**, und sie verursachen
**keinen zusätzlichen Cloud-Verkehr** — die Daten fließen ohnehin schon.

Sie beantworten zwei verschiedene Fragen, und zu wissen, welche welche ist, erspart eine Menge Raterei.

## 🛰 Mehrere RTK-Basisstationen *(v2.7.1)* 🧰

Wenn du **mehr als eine RTK-Basisstation** betreibst — eine zweite für einen entfernten Teil des Grundstücks oder eine
Basis, die du zwischen Standorten umsetzt —, wurde jede gespeicherte Karte gegen **eine bestimmte Basis** vermessen. Der
Mäher zeichnet nicht auf, welche, deshalb könnte das Wiederherstellen einer Karte den Mäher an die falsche Basis gebunden lassen:
Er würde dann **um den Abstand zwischen den beiden Basen versetzt** mähen, einen Fehler wegen nicht passender Basis auslösen und
die Heatmaps an der falschen Stelle einzeichnen.

**Einstellungen → Multiple RTK** behebt das:

- Es listet deine **Basen** auf. Die, die der Mäher meldet, ist bereits dabei — gib ihr einen **Namen**, den du
  wiedererkennst (die Seriennummern-Felder sind breit genug zum Lesen). Die übrigen fügst du per Seriennummer und Name hinzu.
- Es lässt dich **jede gespeicherte Karte einer Basis zuordnen**. Jede Karte, die du **aus dem Toolkit sicherst**, wird
  mit der Basis versehen, auf der sie erstellt wurde, sie füllt sich also von selbst aus; ältere Karten stellst du einmal von Hand ein.
- Bei einer **Wiederherstellung** und bei **jedem Wechsel in einem Lauf mit mehreren Karten** **bindet das Toolkit die Basis der
  Karte, bevor der Mäher mäht**, sodass seine Position und beide Heatmaps zusammenpassen.
- Die Basis wird nur gewechselt, **während der Mäher auf seiner Ladestation steht** *(v2.8.0)*: Eine Wiederherstellung abseits der Ladestation wird
  mit einer Meldung abgelehnt, und ein Lauf mit mehreren Karten schickt den Mäher zuerst nach Hause — ein Basiswechsel draußen auf dem Rasen
  könnte ihn außerhalb seiner Karte landen lassen.
- **Satellitenbild pro Basis** *(v2.8.0)*. Jede Basis legt deine Karten ein wenig anders auf das Satellitenfoto,
  deshalb bekommt jede Basis ihre **eigene Luftbild-Ausrichtung für jeden Luftbild-Anbieter**. Jede Basiszeile
  zeigt, ob sie für den Anbieter auf dem Bildschirm ausgerichtet ist, und **Luftbild ausrichten** sichert die aktuelle Karte des Mähers,
  lädt eine der Karten dieser Basis (Mäher auf seiner Ladestation) und öffnet die Karte entsperrt mit einem Banner: Zieh das
  Foto an die richtige Stelle und drücke **🔒 Luftbild sperren**. Danach bietet es die nächste Basis an oder lädt auf Wunsch deine übliche
  Karte zurück. Ein Basiswechsel wechselt die Ausrichtung von selbst — auch im Flottenmodus, wo das Luftbild der Basis des
  ausgewählten Mähers folgt und die Umrisse aller anderen Mäher passend verschoben werden. Eine Basis, die du nicht ausgerichtet hast,
  nutzt die Ausrichtung des Standorts; die, die du vor v2.8.0 hattest, bleibt für die Basis erhalten, auf der der Mäher war.
- Diese Seite zeigt die **vollständige Seriennummer** jeder Basis; das Ereignisprotokoll zeigt nur ihre letzten 4 Zeichen.
- Eine Karte mit **keiner zugewiesenen Basis** behält die Basis, auf der der Mäher gerade ist — für einen
  Garten mit nur einer Basis ändert sich nichts, dort brauchst du diese Seite überhaupt nie.

Hier geht es nur darum, *welcher* Basis der Mäher zuhört. Wo diese Basis *erreichbar* ist, zeigt die **Verbindungs-Heatmap** weiter unten.

## Zuerst: die zwei Dinge, die schiefgehen können

Dein Mäher bestimmt seine Position per **RTK-GPS**: Er empfängt Satellitensignale *und* einen Korrekturdatenstrom
von deiner **RTK-Basisstation**, gesendet über eine **LoRa-Funkverbindung**. Beides muss funktionieren.

| Overlay | Welche Frage es beantwortet | Typische Ursache für eine schlechte Stelle |
|---|---|---|
| 🛰 **Präzisions-Heatmap** | *Sieht der Mäher hier den Himmel gut genug?* | Bäume, Gebäude, Zäune, an Wänden reflektierte Signale |
| 📡 **Verbindungs-Heatmap** | *Hört der Mäher hier die Basisstation noch?* | Entfernung, Gelände, eine Wand oder ein Hang zwischen Basis und Mäher |

**Ein Mäher, der über die Grenze hinausfährt, hat meist ein Verbindungsproblem, kein Präzisionsproblem.** Reißt
die Funkverbindung ab, kommen keine Korrekturen mehr an und die Position driftet.

## 🛰 Präzisions-Heatmap

Ein farbiges Raster, das zeigt, wie gut der **Satelliten-Positionsfix (RTK)** über dein Grundstück hinweg ist —
scharf / eingeschränkt / schlecht.

Nutze es, um:

- **den Standort deiner RTK-Basis zu wählen.** Umstellen, mähen, vergleichen. So findest du am schnellsten
  einen wirklich besseren Platz, statt zu raten.
- **Problemecken zu finden** — dieses eine Beet unter den Bäumen, wo er immer nervös wird.
- **zu entscheiden, wo du Grenzwerte lockerst oder verschärfst** (siehe unten).

## 📡 Verbindungs-Heatmap

Wie gesund die **Funkverbindung Basis ↔ Mäher** an jeder Stelle ist. Das ist diejenige, die
**Funklöcher** und die echten **Reichweiten- und Geländegrenzen** deiner Installation findet.

Ist eine entfernte Ecke hier dauerhaft rot, hilft keine noch so gute GPS-Abstimmung — der Mäher hört dort seine
Basis nicht. Stell die Basis höher oder zentraler auf, oder akzeptiere, dass diese Ecke einen anderen Ansatz
braucht.

## So liest du sie

**Aufbewahren (Tage)** *(v2.9.2, Karte ⚙️)*: Die Verbindungs-Heatmap und die Präzisions-Heatmap behalten jeweils ihre letzten 1–365 Tage (30, sofern
du es nicht änderst); ältere Messwerte werden stündlich entfernt.

- Beide gewichten **neuere Durchgänge stärker**, sodass ein **dauerhaftes** Funkloch klar hervorsticht,
  während ein einmaliger Aussetzer verblasst. Das ist Absicht — so kann ein einzelner schlechter Nachmittag die
  Karte nicht für immer verfärben.
- **Fahre mit der Maus über eine beliebige Stelle**, um die genauen Werte dort abzulesen.
- **Wähle deine eigenen Farben** für jeden Bereich aus einer Palette — kein Eintippen von Hex-Codes.
- Sie färben nur dort, **wo der Mäher tatsächlich gefahren ist**. Leere Flächen bedeuten „noch keine Daten“,
  nicht „gute Daten“.

## 📡 Automatisches Abbruchprotokoll 🧰

Wenn dein Mäher **zufällig die RTK-Verbindung verliert und offline geht** — und Minuten später wiederkommt,
manchmal nachdem er über die Grenze gefahren ist — fängt das hier es für dich ein.

Das Toolkit zeichnet **jeden Abriss und jede Wiederherstellung von selbst** auf, mit:

- einem **Zeitstempel**
- dem **Ort**, an dem es passiert ist
- den **Verbindungswerten** zu dem Zeitpunkt

So wird ein seltener, zufälliger Aussetzer erfasst, **ohne dass du vor einem Diagnosebildschirm sitzen und
darauf warten musst**. Nachlesen kannst du es in den **Verbindungs-Heatmap ⚙️**.

Das ist das mit Abstand Nützlichste, was du anhängen kannst, wenn du ein Problem der Art „mein Mäher geht ständig
offline“ meldest.

## 🛰 RTK-Präzisionsgrenzwerte pro Zone 🧰

Du kannst festlegen, **wie präzise der GPS-Fix sein muss, bevor das Toolkit den Mäher pausiert** — und zwar
**getrennt für jede Zone und jeden Verbindungsweg**.

Warum das wichtig ist: Ein einziger globaler Schwellenwert erzwingt eine unmögliche Wahl, wenn dein Grundstück
gemischt ist. Streng genug für den Streifen an der Straße heißt, der Mäher bleibt auf der freien Fläche ständig
stehen; locker genug für die Fläche heißt, kein echter Schutz dort, wo es zählt.

Also:

- **Lockerer** auf weiten, offenen Flächen, wo ein Moment Drift harmlos ist.
- **Strenger** in der Nähe einer Straße, einer Abbruchkante, eines Teichs oder eines Blumenbeets.
- Wo sich Zonen **überlappen**, gilt der **strengste** Grenzwert.
- Es gibt einen **Radius um die Ladestation, in dem die Prüfung übersprungen wird**, weil der Fix direkt an der
  Ladestation normalerweise schlecht ist — ohne diese Toleranzzone würde der Schutz den Mäher gar nicht erst
  losfahren lassen.

**So legst du einen fest:** Wähle **zuerst** die Zonen oder Verbindungswege auf der Karte aus, öffne dann das ⚙️,
stelle den Wert ein und drücke **Grenzwert für Auswahl speichern**. Gespeicherte Einträge zeigen ein 📍-Abzeichen,
wenn du auf der Karte darüberfährst. **Überschreibung bei Auswahl löschen** setzt sie auf den globalen Grenzwert
zurück. Ist nichts ausgewählt, *ist* der Wert, den du einstellst, der globale Grenzwert.

### Die Zahlen einstellen

Der Grenzwert und der Ladestationsradius verwenden **▼ ▲ Tasten mit einem Feld, in das du tippen kannst**, keinen
Schieberegler. Halte eine Taste gedrückt, um schnell zu springen; die Schrittweite wird feiner, je kleiner die
Zahl, sodass 0,05 m genauso leicht zu treffen ist wie 87 m — was ein Schieberegler über den ganzen Bereich nie
könnte, schon gar nicht mit dem Daumen.

**Der Grenzwert geht bis 100 m; der Ladestations-Radius bis 15 m.** Ein Grenzwert von 100 m klingt für einen Rasen absurd, und für einen Rasen ist er das auch. Es gibt ihn für
Ladestationen in einer Garage, einer Scheune oder hinter dem Haus versteckt, wo der Mäher *zig Meter*
Unsicherheit melden kann, bis er ins Freie zurückgesetzt hat. Einen so hohen Grenzwert zu setzen heißt praktisch
„hier nicht schützen“ — was genau richtig ist an einer Stelle, an der der Mäher ohnehin per Kamera navigiert.

> **Wenn du irgendwo einen lockeren Grenzwert gesetzt hast und er trotzdem pausiert**, stelle sicher, dass du v1.39
> oder neuer verwendest. Davor ließ ein sehr schlechter Messwert das Toolkit den Großteil deines Grundstücks auf
> einmal betrachten und dann den strengsten irgendwo gefundenen Grenzwert anwenden — sodass der lockere Grenzwert,
> den du für genau diese Stelle gesetzt hast, nie greifen konnte. Jetzt gewinnt der Grenzwert des Orts, an dem der Mäher gerade wirklich ist.

## 📡 Verbindungs-Pausieren (LoRa) pro Zone 🧰

Dieselbe Idee, angewendet auf die **Funkverbindung** — und für die meisten ist das die nützlichere der beiden.

LoRa-Funklöcher folgen dem **Gelände**, nicht deinem Rasen. Hinter einem Schuppen, unten am Hang, hinter einer
Steinmauer: Dort reißt die Verbindung jedes einzelne Mal ab, und an vielen dieser Stellen navigiert der Mäher
per Kamera trotzdem einwandfrei weiter. Den Mähvorgang dort zu stoppen ist keine Sicherheit, sondern nur eine
Unterbrechung. Aber zwei Zonen weiter, neben einer Straße, ist eine abgerissene Verbindung tatsächlich ein Grund
anzuhalten.

Deshalb behält jede Zone und jeder Verbindungsweg dein globales Verhalten, sofern du ihm nicht eine von zwei Überschreibungen gibst:

| Verhalten | Was dort passiert |
|---|---|
| *Keine Überschreibung* (Standard) | Verwendet deine globale Verbindungsschutz-Einstellung. **Überschreibung bei Auswahl löschen** setzt eine Stelle hierauf zurück |
| **Nur bei komplettem Abbruch (schwach ignorieren)** | Ein echter Abriss pausiert weiterhin; eine bloß *schwache* Verbindung wird **hier** ignoriert |
| **Hier nie pausieren** | Der Verbindungsschutz ist für diese Stelle komplett aus |

- Wähle Zonen/Verbindungswege auf der Karte aus, öffne die 📡 **Verbindungs-Heatmap ⚙️**, wähle **Verhalten für ausgewählte** und
  drücke **Verhalten für Auswahl speichern**. Gespeicherte Stellen zeigen beim Darüberfahren ein 📡-Abzeichen.
- Wo der Mäher in mehr als einer gleichzeitig sein könnte, gilt die **strengste** Wahl — eine Ausnahme übersteuert
  nie einen strengeren Nachbarn.
- Eine Einstellung pro Zone kann immer nur *lockerer* sein als deine globale, nie strenger.
- **Nahe der Ladestation überspringen** funktioniert auch hier, aus demselben Grund wie beim Präzisionsschutz:
  Eine Ladestation in einem Gebäude ist ein dauerhaftes Funkloch, und dort zu pausieren setzt den Mäher an dem
  einen Ort fest, aus dem er herausfahren können muss.

> **Fang eng an.** Nimm die konkrete Stelle aus, die du auf der Verbindungs-Heatmap bestätigt hast — nicht eine
> ganze Grundstückshälfte. Den Schutz gibt es, weil ein Mäher ohne Korrekturen über die Grenze driften kann,
> und jede Ausnahme ist eine Stelle, an der das nicht abgefangen wird.

Die Schutzfunktionen, die auf all das reagieren — den Mähvorgang pausieren und fortsetzen — findest du auf der Seite
**[Schutzfunktionen und Auto-Wiederaufnahme](Safety-Guards-and-Auto-Recovery-de)**.

## Ein praktischer Ablauf

1. **Mähe ein bis zwei Wochen ganz normal.** Lass beide Heatmaps sich füllen.
2. **Sieh dir zuerst die Verbindungs-Heatmap an.** Jeder dauerhaft schlechte Bereich ist ein Problem der
   Basisplatzierung oder des Geländes — behebe das, bevor du irgendetwas anderes abstimmst.
3. **Dann die Präzisions-Heatmap.** Dauerhaft schlechte Stellen unter Bäumen oder neben dem Haus sind Physik;
   plane um sie herum.
4. **Setze Präzisionsgrenzwerte pro Zone** — streng, wo ein Fehler teuer ist, locker, wo nicht.
5. **Nimm die bestätigten LoRa-Funklöcher aus** — die, die die Verbindungs-Heatmap jedes Mal rot zeigt und wo du
   weißt, dass der Mäher problemlos weiterfährt. Verwende zuerst *Nur bei komplettem Abbruch (schwach ignorieren)*; greife zu *Hier nie
   pausieren* nur dort, wo selbst ein kompletter Abriss keine Probleme macht.
6. **Schalte die Schutzfunktionen ein** im ⚙️-Fenster der jeweiligen Heatmap, damit der Mäher wirklich pausiert, statt
   blind zu mähen. Jeder Schutz arbeitet für sich — nichts in den Einstellungen muss dafür an sein, und das
   Fenster zeigt live, was der Schutz sieht und tun würde.
7. **Sieh ins Abbruchprotokoll** nach jedem „er ist schon wieder offline gegangen“-Vorfall.

## Verwandte Themen

- Live-Werte und der RTK-Rekorder: **[Erweiterte Daten](Advanced-Data-Tab-de)**
- Was den Mähvorgang pausiert und fortsetzt: **[Schutzfunktionen](Safety-Guards-and-Auto-Recovery-de)**


## 🛰 Float- und Kein-Fix-Bereiche *(v1.46)*

Zwei zusätzliche Farben neben den drei Präzisionsfarben, gemeinsam eingeschaltet mit **Float-/Kein-Fix-Bereiche
anzeigen**. Sie beantworten eine andere Frage als die Präzisionsfarben: nicht *wie eng war der Fix*, sondern
*gab es überhaupt einen brauchbaren Fix*.

- **Float-Fix** — der Mäher hat dort nur einen teilweisen Fix geschafft, grob 40 cm statt Zentimeter.
  Meist Bäume, eine Wand oder ein Dach, die ihm die Sicht auf den Himmel nehmen.
- **Kein Fix** — keine RTK-Lösung: entweder gar nichts von den Satelliten oder nur einfaches GPS,
  auf Meter genau — für das Mähen bis zur Grenze genauso unbrauchbar.

**Kein-Fix-Stellen wurden vor v1.46 nie aufgezeichnet.** Sie haben keinen Präzisionswert, den man speichern
könnte, also ließ die Karte sie einfach weg — womit ausgerechnet das Sehenswerteste fehlte. Jetzt werden sie
aufgezeichnet, und sie beeinflussen die in den Heatmap-Einstellungen gezeigten Werte für durchschnittliche und
schlechteste Präzision **nicht**, weil sie nie eine Präzision gemessen haben.

Die zwei Farben liegen **über** den Präzisionsfarben, sodass eine Kein-Fix-Stelle nie darunter verschwindet. Sie
funktionieren auch allein: Schalte die Präzisions-Heatmap aus und lass diese an, dann werden nur die Float- und
Kein-Fix-Bereiche angezeigt.
