🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt) · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · [🇵🇱 Polski](Safety-Guards-and-Auto-Recovery-pl) · [🇭🇷 Hrvatski](Safety-Guards-and-Auto-Recovery-hr) · [🇸🇮 Slovenščina](Safety-Guards-and-Auto-Recovery-sl) · [🇳🇴 Norsk bokmål](Safety-Guards-and-Auto-Recovery-nb) · [🇲🇾 Bahasa Melayu](Safety-Guards-and-Auto-Recovery-ms) · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Schutzfunktionen und Auto-Wiederaufnahme

🧰 **Nur im Toolkit.** Das läuft im Hintergrund, beobachtet sowohl den **Status** des Mähers als auch seine
**Fehler- und Warncodes** und greift automatisch ein — pausiert den Mähvorgang, wenn die Bedingungen schlecht
werden, und löscht Fehler und setzt fort, wenn es sich um die alltäglichen Fehlalarme handelt.

Alles davon stellst du in den **[Einstellungen](Settings-Tab-de)** ein. Jede Option hat einen **?**-Hover, der sie
in verständlichem Deutsch erklärt, und jeder Teil lässt sich unabhängig ein- oder ausschalten. Bei mehr als einem Mäher
gibt **Gleiche Einstellungen für alle Mäher** oben in „Warnungen & Fehler“ *(v2.8.1)* jedem Mäher denselben Satz
dieser Einstellungen; ist es aus, wählst du die Mäher, die du änderst, aus einer Liste aus, und jedes Speichern nennt sie.

> ### ⚠️ Lies das, bevor du dich auf irgendetwas davon verlässt
> - **Es funktioniert nur, solange das Toolkit läuft.** Deshalb ist der dauerhafte
>   Hintergrunddienst so wichtig. Toolkit aus = keine Schutzfunktionen.
> - **Es ersetzt keine Aufsicht.** Nichts hier macht den Mäher sicher genug, um ihn in der Nähe
>   von Menschen, Haustieren oder Händen allein zu lassen. Siehe **[Sicherheit und Haftungsausschluss](Safety-and-Disclaimer-de)**.
> - **Die Firmware des Mähers hat weiterhin das letzte Wort.** Sie weigert sich zu fahren, solange eine echte
>   Gefahr — etwa Anheben oder Kippen — anhält, egal, was das Toolkit anfordert. Und genau so
>   soll es sein.

---

## Jeder Fehler hat seine eigene Neustart-Einstellung

*(v1.46)* Unter **Einstellungen → Warnungen & Fehler** sind die Fehler und Warnungen, die der Mäher melden kann,
nach dem Teil der Maschine gruppiert, aus dem sie kommen — **Messer & Schnitt, Antrieb & Räder, Festgefahren, Rutschen &
Hindernisse, Andocken, Laden & Akku, Navigation & Route, RTK & Positionierung, Sensoren & Kamera, Interne &
unbekannte Stopps**, **Sonstige Fehler** (jeder übrige Code, den der Mäher melden kann) sowie eine gesperrte Gruppe **Sicherheitskritisch (nie neu gestartet)**.
Öffne eine Kategorie, um zu sehen, was jeder Fehler bedeutet, und lege zwei Dinge fest: ob das Toolkit den
Mähvorgang dafür neu startet, und **wie oft**.

Das heißt: Ein Stoß an die Stoßstange darf ein Dutzend Mal wiederholt werden, während eine ausgefallene Kamera
gar nicht wiederholt wird. Vor v1.46 galten ein einziger Schalter und ein einziges Feld „Max. Neustartversuche“
für alle Fehler auf einmal.

**Ein ausgeschalteter Fehler wird nicht ignoriert.** Der Mäher hält trotzdem an, du wirst trotzdem benachrichtigt,
und er landet trotzdem im Ereignisprotokoll. Das Toolkit startet ihn nur nicht für dich neu — genau so verhält sich
der Mäher auch ohne installiertes Toolkit.

### Standardmäßig ein

Die meisten Fehler werden standardmäßig neu gestartet — schalte die **aus**, die du dir lieber selbst ansehen willst. Anfangs
**aus** sind: **Gestoppt, kein Fehlercode gemeldet**, **Ein Code, den das Toolkit nicht kennt** *(v2.8.0)*, **Messer-Überstrom (E#78)**,
**Initialisierung wiederholt fehlgeschlagen (E#85)**, **Messer in dichtem Gras festgefahren (E#89)**,
**Messer-Übertemperatur (E#90)** sowie die Codes, die das Toolkit in v2.8.6 erstmals benannt hat — Akku-, Update-, WiFi-,
Bluetooth-, Karten-, Verbindungsweg- und Sensorfehler unter **Sonstige Fehler** —, die sich weiter wie ein unbekannter
Code verhalten (sie werden also nur neu gestartet, wenn du **Ein Code, den das Toolkit nicht kennt** eingeschaltet hattest). Jede Zeile
zeigt, ob sie an ist.

**Ein Code, den das Toolkit nicht kennt** deckt jeden Fehlercode ab, für den es keinen Namen hat. Niemand kann sagen, ob
ein Neustart bei so einem Code sicher ist — zwei davon bedeuteten, wie sich herausstellte, „außerhalb der Karte“ und ließen einen Mäher immer wieder gegen ein
Garagentor fahren —, deshalb bleibt er unangetastet, außer du schaltest die Zeile ein.

### Fehler, bei denen immer du gefragt bist

**Angehoben, Heben blockiert, gefährlicher Absturz, zu starke Neigung, außerhalb der Grenze, außerhalb der Karte (#86, #87) und die
Routenplanung verliert die Position des Mähers (#88)** *(die letzten drei seit v2.8.0)*. Solange einer davon aktiv ist,
sendet das Toolkit dem Mäher **gar nichts** — es löscht den Fehler nicht und startet ihn nicht neu.
Die Firmware hat aus gutem Grund gestoppt, und ein angehobener Mäher, der neu startet, heißt drehende Messer, wo
Hände sind. Sie stehen nicht in den Kategorien, weil es nichts einzustellen gibt.

### So läuft ein Neustart ab

Das Toolkit **löscht den Fehler**, wartet deinen Countdown **Wartezeit vor Neustart** ab, sendet **Fortsetzen** und
wiederholt das bis zur Anzahl dieses Fehlers, bevor es aufgibt und dich benachrichtigt. Die Benachrichtigungen nennen
den tatsächlichen Fehler — z. B. *„Kamerasignal verloren (#32)“*.

Ein Neustart kann einen echten Fehler nicht wegzaubern. Besteht die Ursache weiter, bleibt der Mäher einfach wieder
stehen — genau dafür ist die Anzahl der Wiederholungen da.

**Ein Vorfall, eine Zählung** *(v2.8.0)*. Kommt derselbe Fehler innerhalb von 10 Minuten nach seinem letzten Neustart zurück,
setzt er die Zählung dieses Neustarts fort, statt eine neue zu beginnen, und die Zählung beginnt erst nach 30
Sekunden echten Mähens von vorn. Vorher hat jedes Fortsetzen, das 3 Sekunden lang fuhr, sie zurückgesetzt, sodass ein Mäher immer wieder
in dasselbe Hindernis geschickt werden konnte.

**Das Fortsetzen wird bestätigt, nicht angenommen** (v1.45.0). Den Befehl zu senden und Erfolg zu melden ist
nicht dasselbe wie ein fahrender Mäher — vor v1.45.0 tat das Toolkit Ersteres, und nach einem angehobenen Mähwerk
kam tatsächlich nur etwa jeder vierte Mäher wieder in Gang. Jetzt beobachtet es den eigenen Status des Mähers und
**sendet so lange erneut, bis der Mäher wirklich arbeitet**, und hält dann das Ergebnis im Ereignisprotokoll fest:
**`resume_confirmed`** mit der Anzahl der nötigen Versuche, oder **`resume_not_confirmed`** mit dem Zustand, in
dem der Mäher hängt. Startet dein Mäher nicht neu, ist dieser zweite Eintrag das, wonach du suchen solltest — und
es lohnt sich, ihn beizulegen, wenn du es meldest.

### Was in v1.46 umgezogen ist

Diese hatten eigene Felder und sind jetzt die Einstellung in der Zeile ihres eigenen Fehlers. Deine bisherigen
Einstellungen wurden übernommen.

| Vorher | Jetzt |
|---|---|
| Messerwarnungen in die Überwachung einbeziehen | Die Zeilen W#11 / W#12 / W#13 / W#32 unter **Messer & Schnitt** |
| Stoßstangen-Klemmer (E44) automatisch löschen + Max. E44-Löschversuche | Die Zeile **Stoßstange klemmt (E#44)** unter Hindernisse & Stoßstange |
| Max. Neustartversuche (eine Obergrenze für alles) | Die eigene Anzahl jedes Fehlers |
| Bei niedrigem Akku (#31) zur Ladestation | Die Zeile **Akku schwach (E#31)** — er kehrt zum Laden zurück, deshalb hat sie keine Wiederholungsanzahl |

**Motor überhitzt (E#2)** und **Messer-Übertemperatur (W#11)** haben ab v1.46 auf dich gewartet; seit v1.55.0 werden sie
standardmäßig wie die anderen benannten Fehler neu gestartet — schalte ihre Zeilen aus, wenn du sie lieber selbst prüfen willst.

### Wiederaufnahme nach RTK-Fehlern

Die eigenen RTK- und Positionierungs-**Fehler** der Firmware sind jetzt gewöhnliche Zeilen in der Fehlerliste unter **RTK & Positionierung**, die neu gestartet werden, sofern du sie nicht ausschließt — es gibt keinen separaten Schalter mehr auf der Karten-Registerkarte *(v1.55.0)*. Was an ihnen besonders ist, bleibt unverändert: ein schlechter Fix ist ein **Zustand, kein Ereignis**, also löst ein Löschen bei noch schlechtem Fix ihn nur erneut aus. Das Toolkit wartet daher, bis der Fix zurück ist und **zurück bleibt**, bevor es einen Versuch macht, und ein zurückgehaltener Versuch kostet nichts. Das ist etwas anderes als die Präzisions- und Link-Wächter unten — die beobachten die gemessene Qualität und warten, bis sie sich **erholt**, ohne zu zählen.

## 🛟 Mähwerk anheben zum Befreien

Ein Mäher, der in hohem Gras stecken bleibt, meldet meist ein **blockiertes Messer**; einer, der im Gelände
aufsitzt, meldet **festgefahren** oder **Radschlupf**. In beiden Fällen reicht es normalerweise, das Mähwerk
anzuheben, damit er herausfahren kann.

Ist das eingeschaltet, läuft die Wiederaufnahme so: **Fehler löschen → Mähwerk auf die höchste Stufe anheben →
fortsetzen**. Danach kehrt es zu deiner normalen Höhe zurück, sobald der Mäher für die von dir eingestellte Zeit
**sauber** gemäht hat — jeder neue Fehler setzt diese Uhr zurück, sodass das Mähwerk nie direkt wieder in die
Stelle abgesenkt wird, die es blockiert hat.

| Einstellung | |
|---|---|
| **Mähwerk anheben zum Befreien** | Ein/Aus — **standardmäßig aus**, weil es die Schnitthöhe auf deinem Rasen verändert |
| **Mähwerk-Anhebeversuche** | 1–5, Standard **2** |
| **Zurück zur normalen Höhe nach** | Sekunden sauberen Mähens, Standard **90** |

- Wird **nur** bei Blockade-/Festgefahren-/Rutsch-Fehlern verwendet. Ein Stoßstangen-, Akku-, GPS- oder
  Kamerafehler hebt das Mähwerk nie an — ein höheres Mähwerk behebt keinen davon.
- **Bewusst begrenzt.** Sind deine Versuche aufgebraucht, hört das Toolkit auf, lässt den Mäher pausiert und
  benachrichtigt dich. Ein wirklich blockiertes Messer oder ein Mäher, der selbst bei maximaler Höhe festsitzt,
  darf nicht endlos wiederholt werden.
- Die Höhe wird **immer zurückgesetzt** — auch wenn der Mähvorgang endet, du abbrichst oder das Toolkit mitten in
  der Rettung neu startet. Sie bleibt nie angehoben.
- Jedes Anheben und jede Rückkehr landet im **Ereignisprotokoll**, mit den Höhen und der Versuchsnummer.

## Messerwiderstand — blockiert, festgefahren, Überstrom, Übertemperatur

Erkennt ein kämpfendes oder stehendes Messer, **selbst wenn der Mäher noch „Mäht“ meldet**.
Es pausiert den Mäher und nimmt mit denselben Einstellungen wie oben wieder auf.

Das ist die Funktion, die einen Messermotor davor bewahrt, sich in nassem, dichtem Gras selbst zu grillen.

## Stoßstange klemmt (E#44)

Der häufigste **Fehlalarm** bei diesen Maschinen. Seine Zeile ist **Stoßstange klemmt (E#44)** unter **Festgefahren,
Rutschen & Hindernisse → Hindernisse & Stoßstange**, standardmäßig an: Das Toolkit **löscht ihn und setzt fort**, bis zur
Versuchsanzahl dieser Zeile (1–100; leer nutzt die globale Einstellung **Versuche**).

Seit v1.45.0 wartet es zuerst die **Wartezeit vor Neustart (Sekunden)** ab, wie bei jedem anderen Fehler. Früher
löschte es sofort, egal, was du dort eingestellt hattest — dadurch wirkte die Einstellung kaputt.

## Festgefahren / Widerstand („Befreit sich“)

„Festgefahren – befreit sich“ ist das **eigene Manöver** des Mähers: Er ist auf etwas gestoßen, setzt zurück, dreht und versucht es erneut — meist ist er innerhalb von Sekunden frei. **Mäher anhalten, wenn er auf Widerstand stößt** gibt ihm zuerst **30 Sekunden**, um sich selbst freizuarbeiten, so wie die offizielle App, und pausiert nur, wenn er danach noch feststeckt. Jede Version vor v2.2.3 hat ihn in dem Moment pausiert, in dem dieser Zustand auftrat. Ein Messer-Blockier-Code (ein verklemmtes Messer) wird weiterhin sofort behandelt. Ob er danach neu gestartet wird, entscheidet die Zeile „Mäher festgefahren – versucht sich zu befreien“ unter Festgefahren, Rutschen & Hindernisse.

Das Ereignisprotokoll hält den Moment fest, in dem es beginnt: **Mäher auf Widerstand gestoßen — er darf sich selbst befreien**. Wenn du das mehrmals am Tag an einer Stelle siehst, hat diese Stelle ein Hindernis oder eine Kante, an der der Mäher immer wieder hängen bleibt.

## 🛰 RTK-Präzisionsschutz — Pause bei RTK-Verlust

Pausiert den Mähvorgang, wenn **RTK verloren geht** — kein Fix oder nur reines GPS — und setzt fort, wenn es sich erholt, damit er nicht mäht,
während er nicht sicher weiß, wo er ist.

*(v2.14.9)* Sein Schalter, **Pause bei RTK-Verlust** (Karte → RTK-Präzision), ist **derselbe Schalter wie „Pause bei RTK-Verlust“ in der
offiziellen Lymow-App**, gespeichert auf dem Mäher: Schalte ihn hier oder dort ein oder aus, und die andere Seite zeigt es. Ist er an, hält der Mäher außerdem
von selbst an, wenn RTK verloren bleibt (er fährt zuerst bis zu 30 Minuten auf seiner Kamera weiter), und das Toolkit pausiert den Mähvorgang,
sobald RTK verloren geht, und setzt ihn fort, wenn RTK wieder gut ist. Die Zeile unter dem Schalter sagt, was der Mäher meldet.

Der Schutz arbeitet für sich: nichts in den Einstellungen muss dafür an sein. Du kannst Auslöser hinzufügen *(v2.14.11)*:

- **Auch bei schlechter Präzision pausieren** — standardmäßig aus — mit seinem Grenzwert **Pausieren, wenn Präzision schlechter als**: pausiert, solange
  der Mäher noch RTK hat, seine Präzisionsschätzung aber schlechter als der Grenzwert ist (ein Mäher mit RTK Fixed kann unter Bäumen
  ±0,40 m melden). Die Option blieb bei dir eingeschaltet, wenn du den Grenzwert vor v2.14.11 geändert hattest. Ein Grenzwert, der für eine Zone oder einen
  Verbindungsweg gespeichert ist, gilt dort in jedem Fall.
- **Auch bei Float-Fix pausieren** (die Float-Messung des Mähers, etwa 40 cm)
- **Auch bei „kein Fix“ pausieren** (gar kein Satellitenfix oder nur reines GPS mit Metergenauigkeit). Beurteilt aus zwei Messwerten: dem Positionierungs-Flag des Mähers und dem eigenen Status des RTK-Empfängers, den die Überwachung alle paar Sekunden abfragt — eine aktuelle Fixed- oder Float-Meldung des Empfängers zählt als Fix, denn das Flag allein zeigt nach jeder Abfahrt von der Ladestation 5 bis 30 Sekunden lang Nur GPS, während der Empfänger mit Zentimetergenauigkeit auf Fixed bleibt (v2.2.2)

Die beiden Zusatzregeln sind ausgegraut, bis der Schutz selbst an ist — eine Option lässt sich nie ohne den Schalter
schalten, den sie braucht, und ein Tippen auf eine ausgegraute Option nennt diesen Schalter. Das Fenster zeigt live,
was der Schutz sieht und tun würde, jede Pause wird über den Pausiert-Zustand des Mähers selbst bestätigt, und eine
Pause, die der Schutz zurückgehalten hat (im Andock-Sperrradius, beim Andocken) oder nicht bestätigen konnte, landet
im Ereignisprotokoll.

Grenzwerte lassen sich **pro Zone oder Verbindungsweg** setzen — streng neben einer Straße, locker auf freier Fläche. Siehe
**[RTK- und Verbindungs-Heatmaps](RTK-and-Link-Heat-Maps-de)**.

**Ladestationen in einem Schuppen oder einer Garage** *(v2.14.11)*: Direkt an der Ladestation ist der Fix normalerweise schlecht, deshalb pausiert der Schutz nie auf
dem **Andockweg** der Karte und auch nicht auf der Fahrt aus der Ladestation bis zum ersten guten Fix des Mähvorgangs — ohne dass du etwas einstellen musst.
**Nahe der Ladestation überspringen** fügt einen eigenen Abstand hinzu (bis 15 m). Ein Grenzwert, den du auf dem Andockweg gespeichert hast,
gilt dort weiterhin.

Jede Pause und jede Fortsetzung wird **mit Position und Präzision** zu diesem Zeitpunkt protokolliert.

**Du hast immer Vorrang** *(v2.8.1)*: Drückst du **Abbrechen**, **Pausieren** oder **Ladestation**, während der RTK-Präzisions- oder
-Verbindungsschutz seine eigene Pause hält, lässt der Schutz los — er setzt den Mäher später nicht fort, wenn das Signal zurückkommt. Das
Ereignisprotokoll vermerkt das („Schutz setzt nicht mehr automatisch fort“).

**Auch dein Fortsetzen hat Vorrang** *(v2.14.11)*: Setzt du den Mäher fort — aus der offiziellen App, einem anderen Toolkit oder diesem —, während
der RTK- oder Verbindungsschutz eine Pause hält oder gleich pausieren würde, **setzt dieser Schutz aus**, statt ihn erneut zu pausieren. Er überwacht
wieder, sobald sein Signal ein paar Sekunden lang gut war oder der Mäher wieder auf seiner Ladestation steht. Das Ereignisprotokoll zeigt „Schutz
setzt aus“ und „Schutz überwacht wieder“.

**Was du auf dem Bildschirm siehst** *(v2.14.11)*: Eine Pause, die der Schutz gesendet und der Mäher übernommen hat, wird nie als „Ein Befehl konnte
nicht gesendet werden“ angezeigt, auch wenn die Cloud sie nur langsam bestätigt (zum Beispiel, wenn die offizielle App mit demselben Konto geöffnet ist)
— der eigene Pausiert-Zustand des Mähers ist die Antwort. Eine Meldung, die sich wiederholt, erscheint einmal, mit einer Anzahl (×3). Jede Änderung an den
Einstellungen eines Schutzes steht mit altem und neuem Wert im Ereignisprotokoll.

## 📡 RTK-Verbindungsschutz

Ein **separater, unabhängiger** Schutz, der den Mähvorgang in dem Moment pausiert, in dem die **Funkverbindung
zwischen RTK-Basisstation und Mäher abbricht**.

Das ist der Ausfall, bei dem ein Mäher keine Korrekturdaten mehr empfängt und **über die Grenze driftet** — ein
anderes Problem als ein schlechter Satelliten-Fix, und deshalb ein eigener Schutz.

- Er **pausiert an Ort und Stelle**, wartet und **setzt automatisch fort**, sobald die Verbindung stabil zurück ist.
- Er **dockt bewusst nicht automatisch an**, weil auch das Andocken die Verbindung braucht.
- Optional: *auch pausieren, wenn die Verbindung nur schwach ist*, nicht erst bei komplettem Abbruch.
- **Pro Zone und pro Verbindungsweg:** LoRa-Funklöcher folgen dem Gelände, und in vielen davon findet der Mäher
  mit seiner Kamera problemlos den Weg — deshalb kann jede Zone und jeder Verbindungsweg deine globale Einstellung behalten (keine Überschreibung, der Standard) oder auf
  **Nur bei komplettem Abbruch (schwach ignorieren)** oder **Hier nie pausieren** gestellt werden.
  Wo sie sich überlappen, gewinnt die strengste Einstellung, und eine Zoneneinstellung kann immer nur lockerer
  sein als deine globale.
- **Nahe der Ladestation überspringen:** Eine Ladestation in einer Garage oder Scheune ist ein dauerhaftes
  Funkloch; du kannst dem Schutz sagen, dass er den Mäher innerhalb eines bestimmten Abstands davon (bis zu 15 m) in Ruhe lässt,
  damit er nicht ausgerechnet an der einen Stelle strandet, aus der er herausfahren können muss.

Beides stellst du in der 📡 **Verbindungs-Heatmap ⚙️** der Karte ein — siehe
**[RTK- und Verbindungs-Heatmaps](RTK-and-Link-Heat-Maps-de)**.

Nutze ihn zusammen mit dem Präzisionsschutz, jeden allein oder keinen von beiden — sie arbeiten zusammen und
streiten sich nie darüber, wann fortgesetzt wird. Jede Pause und jede Fortsetzung wird mit Position und
Verbindungswerten protokolliert.

## Akku schwach (#31) → zur Ladestation

Bei einem Fehler wegen niedrigem Akku fährt der Mäher **laden und setzt danach automatisch fort**, statt irgendwo
im Garten zu stranden.

---

## 🏠 Das mähereigene „Bei Fehler zur Ladestation“

Dein Mäher hat eine **eigene** Einstellung, die ihn bei jedem Fehler sofort nach Hause schickt. Es ist dieselbe
Einstellung wie in der offiziellen Lymow-App, und das Toolkit zeigt und setzt sie jetzt (**Einstellungen →
Warnungen & Fehler**), damit die beiden sich nie widersprechen können.

**Sie übersteuert die Auto-Wiederaufnahme, und sie gewinnt immer.** Der Mäher reagiert innerhalb von Sekunden auf
einen Fehler, während die Auto-Wiederaufnahme absichtlich wartet (standardmäßig 15 Sekunden), bevor sie löscht
und fortsetzt. Mit dieser Einstellung ist das übliche Ergebnis also ein Mäher, der **mit unvollendetem Mähvorgang
ladend auf der Ladestation** steht, statt einer, der von selbst wieder in Gang gekommen ist.

- Lass sie **ein**, wenn dir lieber ist, dass ein Mäher in Schwierigkeiten sicher zu Hause parkt.
- Schalte sie **aus**, wenn die Auto-Wiederaufnahme ihn dort wieder in Gang bringen soll, wo er stehen geblieben ist.

Weil beides nicht gleichzeitig funktionieren kann, **schaltet das Aktivieren von Sicherheits-Autopause
aktivieren diese Einstellung auf dem Mäher aus** — sendet das wirklich und zeigt den Schalter gesperrt-aus mit
dem Grund. Vor v1.45.0 behauptete das Toolkit, das getan zu haben, sendete aber nie etwas, sodass der Mäher
weiter von selbst nach Hause fuhr, während der Bildschirm etwas anderes sagte.

So oder so hält das Toolkit die Übergabe im Ereignisprotokoll fest.

**Ob er danach wieder losgeschickt wird, ist deine Entscheidung, nicht die des Toolkits.** Ab v1.46.2 wird ein
unvollendeter Mähvorgang nach dem Laden nur fortgesetzt, wenn **Aufladen & Fortsetzen** eingeschaltet ist
(**Einstellungen → Aufladen & Fortsetzen**, auf dem Mäher gespeichert) — er fährt bei **deinem** Wert „Fortsetzen nach
Laden auf“ los, und bei eingeschaltetem **Nicht stören** nur zwischen Startzeit und Endzeit des Mähers, so wie der Mäher selbst.
Ist diese Einstellung aus, bleibt der Mähvorgang geparkt, bis du ihn selbst fortsetzt.

**Andocken ist eine Anweisung.** Wenn du den Mäher mit der Schaltfläche Ladestation nach Hause schickst, bleibt er
zu Hause — auch mit eingeschaltetem Aufladen & Fortsetzen, ab v2.7.4 auch nachdem das Toolkit neu gestartet oder aktualisiert wurde, und bei einem
Fehlercode an der Ladestation wird er nie per „Fehler löschen und fortsetzen“ von dort losgeschickt. Nur **Fortsetzen** oder das Starten eines
neuen Mähvorgangs schickt ihn wieder hinaus. Solange ein anderes Toolkit oder eine App dasselbe Lymow-Konto weiter nutzt, startet das Toolkit
von sich aus nichts neu, bis das endet (ein Banner zeigt das an). Vor v1.46.2 konnte das Toolkit ihn nach dem Laden von selbst wieder
hinausschicken — auch wenn du ihn absichtlich angedockt hattest, um ihn aus dem Regen zu holen.

## 📡 Schwaches RTK-Signal (E#15)

Ein schwaches RTK-Signal ist ein **Zustand, kein einmaliges Ereignis**. Den Fehler zu löschen, solange das Signal
noch schwach ist, löst ihn einfach wieder aus, deshalb **wartet** die Wiederaufnahme ab v1.46.2, **bis der Fix
zurückkommt und bleibt**, bevor sie löscht. Versuche, die während des Wartens zurückgehalten werden, **zählen nicht
gegen dein Wiederholungslimit** — ein Mäher, der unter einem Baum für ein paar Minuten seinen Fix verliert, wird
also nicht nach drei Versuchen abgeschrieben.

Seit v1.55.0 sind sein Schalter und seine Wiederholungsanzahl eine gewöhnliche Zeile, **Schwaches RTK-Signal (E#15)**, unter **RTK &
Positionierung** in **Einstellungen → Warnungen & Fehler**.

## 🚫 Nicht vom Toolkit gestartete Mähvorgänge abbrechen *(v2.8.1)*

Standardmäßig aus, unter „Warnungen & Fehler“. Ist es an, wird ein **neuer** Mähvorgang, der von Hand in der offiziellen App, mit
der eigenen Taste des Mähers oder von einem anderen Toolkit mit demselben Konto gestartet wurde, innerhalb von Sekunden beendet, und
**Nach dem Abbrechen** legt fest, was der Mäher tut: **Zur Ladestation schicken** (der Auftrag wird aufgegeben, sodass Aufladen &
Fortsetzen ihn nicht wieder hinausschicken kann) oder **Stehen lassen, wo er anhielt**. Das Toolkit erfährt vom Start über Lymows
eigene Nachricht „Mähvorgang gestartet“, sogar während es die Verbindung getrennt hat, um Cloud-Verkehr zu sparen.

Er wird **nie** abgebrochen, wenn:
- dieses Toolkit ihn gestartet hat (Schaltflächen, seine eigenen Zeitpläne, Flottenmodus, Multi-Karte, Home Assistant über dieses Toolkit);
- der Mäher nach dem Laden (Aufladen & Fortsetzen) oder nach einer Pause weitermacht;
- ein **in der offiziellen App erstellter Zeitplan** ihn gestartet hat — das Toolkit liest diese Zeitpläne vom Mäher, achtet außerdem
  auf Lymows Nachricht „Geplanter Mähvorgang gestartet“, liest die Zeitplanliste erneut, bevor es etwas abbricht,
  und bricht gar nicht ab, wenn es sie nicht lesen kann.

Das Ereignisprotokoll hält fest, was passiert ist („🚫 Mähvorgang abgebrochen — nicht vom Toolkit gestartet“, danach, ob der Mäher
es bestätigt hat), und die Benachrichtigungsliste hat eine eigene Zeile **Mähvorgang abgebrochen**. Lass es aus, wenn du Mähvorgänge
von Hand in der offiziellen App startest oder das Konto mit einem zweiten Toolkit oder dem Add-on für Home Assistant teilst.

**Die Auto-Wiederaufnahme startet einen Mäher an seiner Ladestation nie neu** *(v2.8.1)*: Einen Fehler, den der Mäher im angedockten
Zustand meldet, überlässt sie dir, selbst bei vollem Akku. *(v2.8.6)* **Kein Ladevorgang erkannt (#51)** zählt als „an der
Ladestation“ — das Ereignisprotokoll rät, die Ladekontakte zu prüfen —, und ein Fehler auf dem Heimweg wird mit der
Heimfahrt fortgesetzt, nie mit einer Rückkehr zum Mähen; bei einem Fehler mitten im Mähvorgang wird das Mähen weiterhin
fortgesetzt.

## Was protokolliert wird

Jede Sicherheitspause, jede Auto-Wiederaufnahme und jeder Wiederholungsversuch landet im **Ereignisprotokoll** unter
**[Erweiterte Daten](Advanced-Data-Tab-de)**, mit Datum und Uhrzeit, der Position und den Messwerten, die ihn
ausgelöst haben — und jeder Start, jede Pause und jedes Fortsetzen sagt, wer es ausgelöst hat. Ist **Ereignisse aufzeichnen** aus, werden nur die
Fehler- und Warncodes des Mähers ausgeblendet; alles andere wird **immer** protokolliert.

**Das Protokoll liegt auf der Festplatte.** Es überlebt Neustarts, Updates und das Schließen des Browsers — „Was hat
das Toolkit um 3 Uhr nachts gemacht?“ ist also eine Frage, die du am nächsten Morgen tatsächlich beantworten kannst.

**⬇️ Herunterladen (.txt)** in diesem Protokoll ist das, was du einem Fehlerbericht beilegen solltest.

## Empfohlene Startkonfiguration

| Schutz | Empfehlung |
|---|---|
| Zeile **Stoßstange klemmt (E#44)** | **An** (Standard) — es ist fast immer ein Fehlalarm |
| Fehler-Neustarts | Alles wird jetzt standardmäßig neu gestartet — schalte die Fehler **aus**, die du lieber selbst ansiehst, und halte die globalen **Versuche** moderat (eine Handvoll, nicht Dutzende) |
| Messerwiderstand (**Mäher anhalten, wenn während des Mähens ein Fehler auftritt** / **…wenn er auf Widerstand stößt**) | **An** |
| RTK-Präzisionsschutz | **Ein**, global locker, streng in Zonen nahe Straßen oder Abhängen |
| RTK-Verbindungsschutz | **Ein**, wenn dein Mäher jemals mitten im Mähen offline gegangen ist — dann die konkreten Funklöcher ausnehmen, die du auf der Verbindungs-Heatmap bestätigt hast |
| Zeile **Akku schwach (E#31)** — zur Ladestation | **An** |
| Mähwerk anheben zum Befreien | **Ein**, wenn du hohes oder unebenes Gelände mähst — 2 Versuche, Rückkehr nach 90 s |

Fang vorsichtig an und sieh dir nach einer Woche das **Ereignisprotokoll** an. Wenn ein Schutz ständig pausiert,
ist nicht der Schutz das Problem — er sagt dir etwas Echtes über diese Stelle.

---

## ⚠️ Hilf mit, das besser zu machen

Die Fehler-Wiederaufnahme braucht **Rückmeldungen aus der Praxis** — es gibt mehr Fehlercodes, als ein einzelner
Rasen jemals hervorbringen wird. Wenn dein Mäher einen Code meldet und das Toolkit gut damit umgeht — oder
schlecht —, sag es bitte:

- **Welcher Code** es war (das Ereignisprotokoll nennt ihn)
- **Was passiert ist** — hat er sich erholt, ist er in eine Schleife geraten oder hat er aufgegeben?
- **Was du erwartet hast**

Poste es in der [Facebook-Gruppe](https://www.facebook.com/share/g/1Jc7YfPStf/) oder eröffne ein
[Issue](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). Genau so wird die
Wiederaufnahme-Logik besser.
