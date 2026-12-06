🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt) · [🇨🇳 简体中文](Fleet-Mode-zh) · [🇵🇱 Polski](Fleet-Mode-pl) · [🇭🇷 Hrvatski](Fleet-Mode-hr) · [🇸🇮 Slovenščina](Fleet-Mode-sl) · [🇳🇴 Norsk bokmål](Fleet-Mode-nb) · [🇲🇾 Bahasa Melayu](Fleet-Mode-ms) · [🇮🇳 தமிழ்](Fleet-Mode-ta)

# Flottenmodus

Der Flottenmodus betreibt **zwei oder mehr Mäher als eine Einheit**. Er ist der Grund, warum es v2 gibt. Alles hier braucht den 🚜-Schalter in der Kopfzeile, der nur erscheint, wenn dein Lymow-Konto mehr als einen Mäher hat.

## Der Schalter

🚜 in der Kopfzeile. **Ein:** jeder Mäher am gewählten Standort wird auf einer Karte gezeigt und die Mähsteuerung wirkt auf die Flotte. **Aus:** das Ein-Mäher-Toolkit genau wie bisher, mit der Mäherauswahl in der Kopfzeile. Die Wahl wird auf dem Server gemerkt und übersteht Neustarts, andere Browser und Updates.

## Standorte

**Einstellungen → Standorte.** Lege benannte Standorte an ("Zuhause", "Ferienhaus") und ordne jeden Mäher einem zu. Die Mäherauswahl in der Kopfzeile wird im Flottenmodus zur **Standortauswahl**: Karte, Kameras, Flottenauswahlen und jeder Mäher-Selektor zeigen nur die Mäher dieses Standorts. "Alle Standorte" zeigt jeden Mäher. Ein nicht zugeordneter Mäher erscheint nur unter "Alle Standorte".

**Einstellungen → Zeitzone → Zeitzonen der Standorte:** jeder Standort kann seine eigene Zone haben. Geplante Mähvorgänge, das Nachtlicht und die Zeitpläne der offiziellen App der Mäher an diesem Standort laufen danach. Lass einen Standort auf "Zeitzone des Toolkits", um die Zone darüber zu nutzen; ganz ohne Standorte gilt diese eine Zone für jeden Mäher.

## Die Flottenkarte

Die Zonen jedes Mähers auf einer Karte, der Umriss jedes Mähers in seiner **eigenen Farbe**, dazu seine Live-Position beim Mähen oder seine Station im Ruhezustand. Die Karte zoomt beim Öffnen auf den Standort. Die eingeschalteten Overlays — gemähte Fläche, Frische, Präzisions-Heatmap, Link-Heatmap — werden für jeden Mäher gezeichnet. Gemähte Fläche und Frische stammen aus dem eigenen Cloud-Verlauf jedes Mähers, jede Installation zeigt also dasselbe Bild.

**Mäherfarben:** der Punkt neben dem Namen eines Mähers in der Übersicht ist eine Farbauswahl. Eine Farbe, die ein anderer Mäher schon nutzt, wird abgelehnt. Die Farbe wird auf dem Server gespeichert und auf der Karte, in der Legende, im Kalender und im Kameraraster verwendet.

**Die Status-Pille** über der Karte zählt die Flotte: "1 Mähen · 1 Laden · 0 Pausiert", plus Wartend, Andocken, Fehler oder Fernsteuerung, wenn ein Mäher in diesem Zustand ist.

## Mähsteuerung im Flottenmodus

Die Schwebeleiste bleibt. Was sich ändert, ist, wohin ein Befehl geht:

- **Mähen starten:** die Schaltfläche „Mähen starten“ ist immer in der Leiste, auch während ein anderer Mäher unterwegs ist oder pausiert, sodass du die Mäher einzeln losschicken kannst. Wähle Zonen auf der Flottenkarte — von jedem beliebigen Mäher — und jede Zone geht an den Mäher, dem sie gehört. Nichts gewählt = du wählst, welche Mäher alle ihre Zonen mähen. So oder so bietet die Auswahl nur Mäher an, die gerade starten können — einer, der bereits mäht, unterwegs zur Ladestation ist oder eine unfertige Mahd zum Fortsetzen hat, wird nicht aufgeführt.
- **Wer mäht was** *(v2.15.0)*: Liegen die gewählten Zonen auf der Karte mehrerer Mäher, öffnet Mähen starten **Mähen starten — wer
  mäht was**: eine Zeile pro Teil des Rasens mit dem Mäher, der ihn mäht (sein eigener Mäher, wenn er frei ist; ein beschäftigter Mäher kann nicht
  gewählt werden) und **Danach**, einem optionalen **zweiten Durchgang** durch einen anderen Mäher über dieselbe Fläche — zum Beispiel zuerst ein Lymow One,
  dann ein Lymow One Plus. Der zweite Durchgang startet, sobald der erste Mäher diese Zone als fertig meldet; er wartet,
  solange dieser Mäher beschäftigt ist oder in seinen „Nicht stören“-Zeiten ist, und wird mit einer Zeile im Ereignisprotokoll verworfen, wenn der erste
  Mähvorgang vor dem Ende der Zone aufhört oder nach einem Tag.
- **Pause, Fortsetzen, Andocken, Aufgabe abbrechen, Fehler löschen:** eine Auswahl öffnet sich mit **nur den Mähern, für die die Aktion gerade gilt** — mähende Mäher für Pause, pausierte für Fortsetzen, gestörte für Fehler löschen. Antippen zum Wählen, bestätigen. Ein pausierter Mäher bekommt immer eine **Fortsetzen**-Schaltfläche, auf jeder Seite, auch während ein anderer Mäher mäht.
- Ein ladender Mäher mit einem **unvollendeten Mähvorgang** bekommt **Fortsetzen** angeboten, nie Mähen starten (Starten würde den Rest des Schnitts verwerfen). Andocken ist ausgeblendet, solange ein Mäher andockt, lädt oder geladen ist.
- **Mehrfach-Durchgang** im Flottenmodus: Zonen wählen, Durchgänge einstellen, Start — jeder Mäher fährt seinen eigenen Mehrfach-Durchgang mit seinen Zonen.

Jeder Befehl, den die Flotte sendet, wird im Ereignisprotokoll dieses Mähers festgehalten: "🧹 „Fehler löschen“ gesendet — von der Flottenauswahl".

## Tabs pro Mäher

Im Flottenmodus bekommen **Fernsteuerung**, **Erweiterte Daten** und **Einstellungen** oben eine **Mäher**-Auswahl mit den Mähern am gewählten Standort. Wähle einen Mäher und alles auf dem Tab lädt für ihn neu: Fernsteuerung verbindet Socket und Kamera neu, Erweiterte Daten lädt jedes Protokoll und Panel neu, Einstellungen lädt seine Abschnitte pro Mäher neu (Warnungen & Fehler, Aufladen & Fortsetzen, Mähoptionen, Karten). Ein Standortwechsel in der Kopfzeile füllt die Auswahlen neu und setzt jeden Tab auf einen Mäher dieses Standorts.

## Der Kalender

Der Kalender listet die Zonen jedes Mähers. Wähle Zonen von jedem beliebigen Mäher — jeder Mäher fährt seine eigenen — oder plane "alle Zonen" für jeden Mäher am Standort. Der Zeitplan wird pro Mäher gespeichert (je eine Kopie, miteinander verknüpft), Aktivieren / deaktivieren, ▶ Jetzt, Überspringen und Löschen wirken also auf die Kopie jedes Mähers. Mehrkarten-Auswahlen werden ebenfalls pro Mäher gruppiert.

## Kameras

- **Kameraauswahl:** die Kartenkamera hat ein Mäher-Auswahlfeld — richte sie auf jeden Mäher.
- **Kameraraster:** 📷 auf der Karte öffnet im Flottenmodus die Kameras aller Mäher auf einmal. Ein Bild antippen, um nur diese Kamera im Vollbild zu sehen (die anderen Feeds stoppen); ⊞ Raster bringt das Raster zurück und startet sie neu. Jede Kachel hat ihre eigene **Auto / WLAN / 4G**-Verbindung (eine Einstellung pro Mäher, dieselbe wie in der Fernsteuerung und der Übersichtskamera, auf dem Server gespeichert), ein rotes **✕** zum Entfernen eines Feeds, einen **Anlassen**-Schalter (diese Kamera bleibt live, wenn die Seite im Hintergrund ist; die anderen stoppen und starten bei deiner Rückkehr neu), die Lichttaste, die Telemetrie-Pille und die Aufgabentasten des Mähers.
- **Von unterwegs** (Link für unterwegs, Nabu Casa) nimmt jede Kachel sofort das Toolkit-Relais, statt es mit einer
  direkten Verbindung zu versuchen, die den Tunnel nicht überwinden kann (v2.1.8) — die Bilder kommen in Sekunden, nicht nach einer halben Minute.
- **Telefone:** das Raster ist hochkant eine Spalte und quer zwei; wische für den Rest. Vollbild gibt es **nur quer**: ⛶ hochkant antippen und das Bild wird seitlich gezeigt, bis du das Telefon drehst; zurück nach hochkant drehen und das Vollbild endet.
- 4G-Feeds nutzen den Datentarif des Mähers. Es gibt keine Grenze auf Toolkit-Seite — jede Kachel entscheidet für sich.

## Schnitteinstellungen speichern und senden

Im Flottenmodus geht **Speichern** ohne Auswahl an **alle Zonen jedes Mähers auf der Karte**; bei ausgewählten Zonen
fragt die App **Ausgewählte Zonen** oder **Alle Zonen**, und die Einstellungen jeder Zone gehen an den Mäher, dem sie gehört *(v2.10.3)*.
**Einstellungen → An andere Mäher senden** sendet die in der Übersicht angezeigten Schnitteinstellungen mit einem Knopf, **An alle Zonen senden**,
an alle Zonen der Mäher, die du auswählst (zu Beginn ist jeder Mäher ausgewählt). Der Schreibvorgang jedes Mähers wird zurückgelesen und
in seinem Ereignisprotokoll bestätigt. **Mähen starten** ohne Auswahl fragt weiterhin zuerst, welche Mäher, damit du alle Zonen
nur eines Mähers mähen kannst.

## Warnungen & Fehler (pro Mäher)

**Auto-Wiederaufnahme nach einem Stopp** arbeitet jetzt unabhängig. Ein Fehler stoppt den Mäher, das Toolkit wartet deine Verzögerung ab, löscht den Fehler und sendet Fortsetzen, bis zu **Versuche** Mal. In der Fehlerliste **schaltest du einen Fehler aus** (der Mäher wartet dann auf dich) oder gibst ihm eine eigene Versuchszahl. **Sicherheits-Autopause aktivieren** bestimmt nur, ob das Toolkit den Mäher selbst stoppt, wenn mitten im Mähen ein Fehler oder Widerstand auftritt. Jeder Fehler wird mit Namen protokolliert, egal wie die Schalter stehen, samt dem, was das Toolkit unternommen hat.
