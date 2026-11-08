🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt) · [🇨🇳 简体中文](Cutting-Settings-Explained-zh) · [🇵🇱 Polski](Cutting-Settings-Explained-pl) · [🇭🇷 Hrvatski](Cutting-Settings-Explained-hr) · [🇸🇮 Slovenščina](Cutting-Settings-Explained-sl) · [🇳🇴 Norsk bokmål](Cutting-Settings-Explained-nb) · [🇲🇾 Bahasa Melayu](Cutting-Settings-Explained-ms) · [🇮🇳 தமிழ்](Cutting-Settings-Explained-ta)

# Schnitteinstellungen erklärt

Öffne die **Mäheinstellungen** über die Karte auf dem **[Übersicht-Tab](Overview-Tab-de)**. Alles sind
Schieberegler (praktisch am Handy), mit einer **Live-Vorschau des Schnittwinkels**, die beim Ziehen die
Mähstreifen auf deine Zonen zeichnet.

Ein **Speichern**-Knopf speichert, was du geändert hast, und deine Entscheidungen werden **gemerkt** —
sie springen nicht auf alte Werte zurück und überleben einen frischen Browser.

**Tabellenansicht** *(v2.13)*: der Schalter **Formular / Tabelle** oben zeigt jede Zone als Zeile und jede Einstellung als
Spalte, mit einer Zeile **Alle Zonen** ganz oben. Ändere die gewünschten Zellen und drücke Speichern — jede geänderte Zelle geht an
ihre Zone, eine Änderung in der Zeile „Alle Zonen“ an jede Zone. Der eigene Wert einer Zone ist grün markiert, eine ungespeicherte
Zelle orange. Tippe auf den Namen einer Spalte (auf dem Handy auf den Namen einer Einstellung), um die Zonen danach zu sortieren, oder ziehe
eine Zone an ihrem **⇅**-Griff (eine Anzeigereihenfolge; sie ändert nicht die Reihenfolge, in der der Mäher mäht). Fahre mit der Maus
über den Namen einer Zone oder tippe darauf, um ihre Mähbahnen zu sehen; sie folgen dem Winkel, während du ihn eingibst *(v2.14.5)*.

> **Nichts hier ändert einen Mähvorgang, der bereits läuft.** *(v1.47.1)* Der Mäher speichert diese
> Einstellungen und verwendet sie ab dem **nächsten** Mähvorgang — so funktioniert die Maschine, das ist keine
> Einschränkung des Toolkits. Um eine andere Einstellung auf dem Gras auszuprobieren, das du gerade mähst: Mähvorgang stoppen, speichern und
> neu starten. Frühere Versionen hatten eine Schaltfläche **Auf Mäher anwenden**, die etwas anderes suggerierte; sie wurde
> entfernt, zusammen mit der Aufteilung in „Live“- und „Karten“-Einstellungen.

---

## 🔑 Die eine Regel, die entscheidet, wohin eine Einstellung geht

> **Nichts ausgewählt → die Einstellungen sind GLOBAL, für alle Zonen.**
> **Zonen auf der Karte ausgewählt → nur die Werte, die vom globalen Wert ABWEICHEN, werden zu den individuellen
> Einstellungen dieser Zonen.** Alles andere folgt weiter den globalen Einstellungen.

Das ist dieselbe Regel, die auch die offizielle App verwendet. Sie gilt für Höhe, Geschwindigkeit, Winkel, Muster, Kreuzschnitt,
Bahnabstand, Rand- und Hinderniseinstellungen.

**Mehrere Zonen ausgewählt — jede behält ihre eigenen** *(v2.8.5)*: Jede Einstellung zeigt **Benutzerdefiniert** (die
eigene Einstellung der Zone, auf dem Mäher gespeichert), **Global** (die Zone folgt der globalen Einstellung) oder
**Gemischt** (die ausgewählten Zonen unterscheiden sich — jede behält ihren eigenen Wert, bis du diese Einstellung änderst).
**↺ Global verwenden** setzt eine Einstellung der ausgewählten Zonen auf den globalen Wert zurück; vorher wirst du gefragt.

**Speichern fragt nur eins** *(v2.10.3)*: bei ausgewählten Zonen — **Ausgewählte Zonen** (nur diese Zonen bekommen die Einstellungen) oder
**Alle Zonen** (jede Zone bekommt die Einstellungen, die du geändert hast, auch eine Zone, die für eine davon einen eigenen Wert hatte; ihre
anderen eigenen Einstellungen bleiben). Ohne Auswahl geht Speichern ohne Nachfrage an alle Zonen. Nur die Einstellungen, die du geändert hast,
werden geschrieben, und die Antwort des Mähers wird zurückgelesen.

**Was du änderst, bleibt so, wie du es eingestellt hast** *(v2.12.1)*: Das Panel aktualisiert sich oft — ein neuer Bericht
vom Mäher, eine neue Auswahl — und übermalt dabei nie ein Steuerelement, das du gerade bearbeitest; die anderen
Steuerelemente folgen weiter dem Mäher. Nur Speichern oder ein Neuladen der Seite lässt deine Änderung los. Ein Speichern
für **Alle Zonen** wird Zone für Zone mit dem Mäher bestätigt, und das Panel zeigt den neuen Wert sofort an.

**Mähen mit nicht gespeicherten Änderungen** *(v2.10.3)* fragt **Mit Änderungen mähen** (nur dieser Mähvorgang — deine gespeicherten Einstellungen
kommen danach zurück), **Wie gespeichert mähen** (deine Änderungen bleiben ungespeichert), **In ausgewählten Zonen speichern & mähen** (nur bei ausgewählten
Zonen) oder **In allen Zonen speichern & mähen**, und die letzte Zeile nennt die Zonen, die gemäht werden. Ein Speichern ändert nie, welche
Zonen gemäht werden: Alle Zonen werden nur gemäht, wenn keine ausgewählt ist. Ohne ungespeicherte Änderungen fragt Mähen einfach
**Mähen starten?**, und jede Zone mäht mit ihren gespeicherten Einstellungen.

**Die Zoneneinstellungen auf dem Mäher sind maßgeblich** *(v2.8.5)*. Das Toolkit und die offizielle App lesen und
schreiben dieselbe globale Konfiguration und dieselben Zonen-Konfigurationen auf dem Mäher. Eine Änderung in der
offiziellen App erscheint von selbst im Toolkit, sobald der Mäher das nächste Mal seine Karte sendet — eine Warnung wegen
abweichender Werte gibt es nicht mehr. Eine Änderung, die auf einen beschäftigten Mäher wartet, wird aufbewahrt, bis der
Mäher sie übernimmt. Die **Messerdrehzahl** wird für jede Zone auf dem Mäher gespeichert und während eines Mähvorgangs
nicht geändert.

Zonen mit unterschiedlichen Einstellungen **mähen zusammen in einem Durchlauf** — jede Zone trägt ihre eigenen Einstellungen
auf dem Mäher, der Durchlauf muss also nicht aufgeteilt werden.

Individuelle Zoneneinstellungen werden ✅ **auf dem Mäher gespeichert**: Bahnabstand, Muster, Kreuzschnittwinkel,
Mähreihenfolge, Randrunden und -richtung, Sperrzonen-Runden, Hinderniserkennung, Randverfolgung, Auswurf
nach außen, Schnitthöhe, Mähgeschwindigkeit und Messerdrehzahl werden alle in der Zone gespeichert, die du ausgewählt hast. Zonen, die du
nicht individuell eingestellt hast, folgen deinen globalen Einstellungen und ändern sich mit ihnen. **Kartenkonfiguration scannen (Bahnabstand usw.)**
(Erweiterte Daten → Firmware-Feldscan) listet für jede Zone auf, was sie selbst speichert und womit sie mähen wird.

---

## Die Schnitteinstellungen ✅

Das sind echte Mähereinstellungen, die offizielle Lymow-App sieht sie also auch. Alle gelten ab
deinem nächsten Mähvorgang.

| Einstellung | Hinweise |
|---|---|
| **Schnitthöhe** | Die Höhe des Mähwerks. |
| **Mähgeschwindigkeit** | Wie schnell er beim Mähen fährt. |
| **Bahnabstand** | **25 / 30 / 35 cm** — die Werte, die der Mäher akzeptiert. |
| **Messerdrehzahl** | **Eco · Standard · Power · Turbo**, als vier Schaltflächen mit deiner Einstellung hervorgehoben *(v1.47.1)* — siehe unten. |

**Verbindungswege** stehen unten im Panel unter einer eigenen Überschrift: **Mähwerkshöhe auf Verbindungswegen**,
**Hinderniserkennung auf Verbindungswegen** (Standard **Smart**) und **Omniräder auf Verbindungswegen anheben**. Diese konfigurieren
die Verbindungswege selbst, gelten also für die ganze Maschine — egal, ob du Zonen ausgewählt hast
oder nicht. Sie werden vom Toolkit gespeichert und **bei jedem Mähstart erneut angewendet**, damit sie nicht
unbemerkt auf die Standardwerte des Mähers zurückfallen.

### Die Messerdrehzahl ist eine Stufe, keine Drehzahl in rpm

Der Mäher akzeptiert **vier Messerstufen** — **Eco**, **Standard**, **Power** und **Turbo**. Seit
v1.47.1 sind das vier Schaltflächen quer über das Panel, mit der eingestellten Stufe hervorgehoben, sodass du
deine Messerdrehzahl siehst, ohne etwas öffnen zu müssen.

Das Toolkit zeigt absichtlich nur die Namen. Frühere Versionen boten eine rpm-Zahl (3000–6000) an,
die der Mäher auf sein Maximum begrenzte — das Messer lief also **immer auf Turbo**,
egal was du eingestellt hattest. Das ist behoben; hattest du in einer alten Version eine rpm-Zahl gesetzt, wird sie auf
die passende Stufe übernommen.

(Die **gemessene** Drehzahl, mit der das Messer tatsächlich dreht, ist ein separater, echter Messwert — du findest sie in
der Diagnose unter **[Erweiterte Daten](Advanced-Data-Tab-de)**.)

### Messerdrehzahl pro Zone ✅

Du kannst eine Messerstufe **pro Zone** setzen; sie wird zusammen mit den anderen Einstellungen dieser Zone auf dem Mäher
gespeichert, bereit für den nächsten Mähvorgang dieser Zone.

---

## Die Karteneinstellungen ✅ *(werden in die Karte gespeichert, wenn keine Zonen ausgewählt sind)*

Diese werden in die Karte selbst geschrieben, genauso sorgfältig, wie es die offizielle App macht:

> **Der Mäher muss im Ruhezustand sein**, und **nur was du geändert hast, wird geschrieben** (Lesen–Zusammenführen–Schreiben) — damit
> das Speichern einer Einstellung nicht versehentlich die anderen zurücksetzt.

| Einstellung | Optionen |
|---|---|
| **Schnittwinkel** | **Optimiert** oder ein fester Winkel 0–180° — auch bei eingeschaltetem Kreuzschnitt (v2.12.0) |
| **Kreuzschnittwinkel** | Der Kreuzungswinkel, den das Schachbrett verwendet, relativ zum ersten Durchgang |
| **Kreuzschnitt-Farbe** | Die Farbe, in der die Karte den kreuzenden Durchgang malt (v1.47) |
| **Farbdeckkraft** | Wie durchsichtig diese Farbe ist (20–100 %), damit du die beiden Durchgänge vergleichen kannst (v1.47) |
| **Bahnabstand** | **25 / 30 / 35 cm** (die Werte, die der Mäher akzeptiert) |
| **Mähreihenfolge** | **Innenfläche zuerst**, **Rand zuerst** oder **Nur Innenfläche** |
| **Randrunden** | Wie viele Randrunden |
| **Randrichtung** | **Im Uhrzeigersinn**, **Gegen den Uhrzeigersinn** oder **Zufällig** |
| **Sperrzonen-Randrunden** | Runden um Sperrzonen |
| **Hindernisvermeidung** | **Keine**, **Nur Berührung**, **Smart** oder **Smart (Unkraut beim Fahren umfahren)** |
| **Hinderniserkennung am Rand** | **Keine**, **Nur Berührung** oder **Smart** |
| **Präzise Randverfolgung** | Ein/Aus |
| **Auswurf nach außen deaktivieren** | Ein/Aus |

**Jede einzelne davon wird nach dem Schreiben auf dem Mäher bestätigt** — auch Einstellungen, die auf
„Aus“ oder null stehen. Das ist wichtig: Genau die gingen früher auf dem Weg zum Mäher stillschweigend
verloren, sodass „Rand zuerst“ (oder das Ausschalten von etwas) scheinbar gespeichert wurde, aber nie
wirklich ankam. Bestätigt sich ein Schreibvorgang nicht, sagt dir das Toolkit das, statt Erfolg zu behaupten.

---

## 🎨 Mähmuster ✅

| Muster | Was es macht |
|---|---|
| **Zickzack** | Das normale Hin und Her. |
| **Schachbrett (Kreuzschnitt)** | Kreuzschnitt / kariert — zwei sich kreuzende Durchgänge im Kreuzungswinkel deiner Wahl. |
| **Adaptives Zickzack** | Zickzack, das sich an die Zonenform anpasst. |

Das Schachbrettmuster wird mit genau der Kombination von Einstellungen gesendet, die der Mäher braucht, um
beide kreuzenden Durchgänge korrekt zu fahren — an einer echten Maschine überprüft. Falls das Schachbrett bei dir früher nie
zu funktionieren schien: Das ist der Grund.

### Sehen, was der kreuzende Durchgang abgedeckt hat *(v1.47)*

Ein Kreuzschnitt mäht dieselbe Zone **zweimal, in zwei Richtungen**. Früher wurden beide im selben
Grün gemalt, sodass man nicht erkennen konnte, ob der zweite Durchgang einen Streifen ausgelassen hatte.

Der kreuzende Durchgang wird jetzt in **einer eigenen Farbe** gemalt — standardmäßig Orange — über dem ersten.
Wo er noch nicht war, ist darunter weiterhin gemäht zu sehen, sodass eine Lücke auffällt, solange es sich
noch lohnt, etwas dagegen zu tun.

Sowohl die Farbe als auch die **Farbdeckkraft** (wie durchsichtig sie ist) stehen direkt neben dem Kontrollkästchen **Kreuzschnitt**, hier und
im Mehrfach-Durchgang-Panel. Es ist eine einzige Einstellung: Änderst du sie an einer Stelle, folgt die andere. Dreh
die **Farbdeckkraft** herunter, um den ersten Durchgang durch den zweiten hindurch zu sehen und beide zu vergleichen.

Beide Farben bleiben nach dem Mähen auf der Karte — nach einem abgeschlossenen Mähvorgang, einem abgebrochenen und einer Rückkehr
zur Ladestation. Ein neuer Mähvorgang löscht die Farbe **nur für die Zonen, die dieser Mähvorgang tatsächlich mäht**;
alles andere bleibt, wie du es hinterlassen hast. Die Schaltfläche 🗑️ löscht weiterhin alles für diesen Mäher.

> **Behoben in v1.47.1:** In v1.47.0 konnte diese Farbe bei einem Mähvorgang erscheinen, der **kein** Kreuzschnitt war —
> die Karte malte grün, während der Mäher mähte, und färbte dann hinter der Maschine einen Teil orange um. Sie
> behandelte eine gewöhnliche Durchgangsgrenze (von der Innenfläche zu den Randrunden oder der Wechsel zur nächsten
> Zone) als Beginn eines kreuzenden Durchgangs. Die Kreuzschnitt-Farbe wird jetzt nur noch dort verwendet, wo die Zone
> tatsächlich auf Kreuzschnitt eingestellt ist. Hast du davon noch Orange auf der Karte, verschwindet es beim Update von selbst — deine
> Abdeckung ist nicht betroffen.

---

## ⧉ Mehrfach-Durchgang (Aufholen) 🧰

Für hohes oder verwildertes Gras — dieselben Zonen mehrmals in einem Durchlauf mähen und das Gras
schrittweise kürzen, statt es zu skalpieren. Alle Details auf der Seite **[Übersicht-Tab](Overview-Tab-de)**.

**Jeder Durchgang hat seine eigenen drei Einstellungen:**

| Pro Durchgang | |
|---|---|
| **Schnitthöhe** | wie tief dieser Durchgang geht |
| **Mähgeschwindigkeit** | langsamer schneidet in dichtem Gras besser und schont den Messermotor |
| **Messerdrehzahl** | Eco / Standard / Power / Turbo für diesen Durchgang |
| **Bahnabstand** | wie weit auseinander dieser Durchgang seine Bahnen legt (25/30/35 cm) — anfangs breiter, um das Gröbste wegzuräumen, zum Schluss enger |

Ein Durchlauf mit zwei Durchgängen kann also den ersten Durchgang auf Turbo und 4 Zoll (ca. 10 cm) kriechen und dann schneller und leiser
auf 2 Zoll (ca. 5 cm) abschließen. Deine normalen Einstellungen werden am Ende des Durchlaufs automatisch wiederhergestellt.

**Zonen, die größer sind als eine Akkuladung, funktionieren.** Ist der Akku mitten im Durchgang leer, fährt der Mäher zur Ladestation,
lädt und beendet diesen Durchgang von selbst (sein Verhalten „Aufladen & Fortsetzen“) — der Durchlauf bleibt bestehen,
und der nächste Durchgang wird erst gesendet, wenn der aktuelle wirklich zu Ende ist. Die Übersicht zeigt
„Mehrfach-Durchgang · Durchgang 1/2 pausiert“, solange er wartet. Ist „Aufladen & Fortsetzen“ am Mäher ausgeschaltet,
wartet der Durchlauf an der Ladestation, bis du den unfertigen Durchgang selbst fortsetzt.

**„Nicht stören“-Zeiten funktionieren ebenfalls** *(v2.13)*. Beginnen sie mitten im Lauf, parkt der Mäher dafür mit
unvollendetem Mähvorgang; das Toolkit lässt diese Aufgabe in Ruhe, hält den nächsten Durchgang zurück, bis die Zeiten enden, und
schickt den Mäher, wenn er ein paar Minuten nach ihrem Ende nicht von selbst weitergemacht hat, wieder los, um fertig zu mähen.
Das Ereignisprotokoll sagt, wann die Zeiten begonnen haben.

### Einen Durchgang als Kreuzschnitt

Stell das **direkt im Mehrfach-Durchgang-Panel** ein, unter Rand (Kante) — setze den Haken bei **Kreuzschnitt-Durchgang
(kariert) hinzufügen** und wähle:

- **Nur letzter Durchgang** — die übliche Wahl. Die regulären Durchgänge kürzen das Gras; der letzte Durchgang ist ein
  Kreuzschnitt auf deiner endgültigen Höhe.
- **Nur erster Durchgang**
- **Jeder Durchgang**

Der Kreuzungswinkel wird ebenfalls direkt dort eingestellt. Seit v2.12.0 behält ein Kreuzschnitt-Durchgang den Streifenwinkel, den du
gewählt hast (Optimiert oder dein eigener) — der Kreuzungswinkel ist relativ zu diesem ersten Durchgang, so wie es die offizielle App
3.0.10 macht. Dein normales Muster wird wiederhergestellt, wenn der Lauf beendet ist.

**Schnittwinkel** lässt die Nicht-Kreuz-Durchgänge einen festen Winkel verwenden, auch während du
kreuzschneidest, und **Jeden Durchgang in einem anderen Winkel mähen** fächert die Durchgänge *ausgehend von* deinem Winkel auf (nicht
von 0°). Dieses Kästchen ist nur dann nicht verfügbar, wenn es nichts gibt, wovon aus gedreht werden könnte — ein optimierter Winkel ohne
Kreuzschnitt-Durchgang.

## 🔄 Schnittwinkel-Versatz anpassen — nie zweimal dieselben Streifen legen 🧰

Neben **Mehrfach-Durchgang** im Tab „Karte“ findest du **Schnittwinkel-Versatz anpassen**. Schalte es ein,
und der Mäher **verschiebt seinen Schnittwinkel nach jedem abgeschlossenen Mähvorgang ein wenig**, sodass er nie
zweimal hintereinander in dieselbe Richtung mäht — das Ergebnis gleicht sich aus, und Spurrillen sind unwahrscheinlicher.

Es funktioniert **pro Zone, genau wie jede andere Schnitteinstellung**: **Wähle Zonen** auf der Karte, um es
nur für diese Zonen zu setzen, oder **wähle nichts aus**, um den **Standard für jede andere Zone** zu setzen. Eine Zone,
die du individuell eingestellt hast, gewinnt immer über den Standard.

- **Jeden Mähvorgang drehen um** — um wie viele Grad jeder Mähvorgang verschoben wird (**1–179°**). Der Winkel springt bei 180° um.
- Eine auf **Optimiert** gesetzte Zone dreht ausgehend von der Richtung, die der Mäher wählen würde, sodass sich sogar Zonen mit
  automatischem Winkel verändern.
- **Schachbrett**- und **Adaptives Zickzack**-Zonen bleiben unberührt — diese Muster wählen ihre eigene
  Richtung.
- **Drehung zurücksetzen** setzt jede betroffene Zone auf ihren ursprünglichen Winkel zurück; die Drehung läuft dann von dort weiter.

Es läuft **anstelle** eines Mehrfach-Durchgang-Aufholens, nicht zusätzlich dazu. Der **[Zeitplaner](Calendar-and-Scheduling-de)**
hat für wiederkehrende Mähvorgänge dieselbe Idee: **Schnittwinkel pro Durchlauf drehen** lässt dich jetzt die Drehung
pro Durchlauf wählen (1–179°) statt fester 30°.

## Praktische Rezepte

**„Mein Gras ist mir über den Kopf gewachsen.“**
Mehrfach-Durchgang, 3 Durchgänge, Höhen stufenweise nach unten (z. B. hoch → mittel → deine normale Höhe), Haken bei
*Jeden Durchgang in einem anderen Winkel mähen*, Rand = *Nur letzter Durchgang*.

**„Ich will Streifen, die kein Muster in den Rasen fahren.“**
Schalte im Tab „Karte“ **Schnittwinkel-Versatz anpassen** ein und wähle, um wie viele Grad jeder Mähvorgang verschoben werden soll;
oder verwende für geplante Mähvorgänge im **[Zeitplaner](Calendar-and-Scheduling-de)** **Schnittwinkel pro Durchlauf drehen**
mit der gewünschten Drehung.

**"Eine Zone ist grob und eine ein Schmuckstück."**
Wähle die grobe Zone aus → stelle eine höhere Schnitthöhe, Power-Messerdrehzahl und weiteren Abstand ein → Speichern → **Ausgewählte Zonen**.
Wähle die andere Zone aus → stelle deine normalen Einstellungen ein → Speichern → **Ausgewählte Zonen**. Beide Zonen werden in einem Durchgang gemäht, jede mit
ihren eigenen Einstellungen.

**„Er skalpiert in Randnähe.“**
Probiere **Präzise Randverfolgung** aus und weniger Randrunden, und prüfe die Schnitthöhe gezielt in dieser
Zone.

**„Das Schachbrettmuster ist nicht zu sehen.“**
**Mähmuster** = **Schachbrett (Kreuzschnitt)**, und setze einen **Kreuzschnittwinkel**, der sich deutlich vom Haupt-Schnittwinkel
unterscheidet (45–90° Abstand sieht am besten aus).


## In den Vorschauen erscheint ein Muster, das du nie ausgewählt hast?

Der Mäher behält seine Einstellungen, bis etwas sie überschreibt — ein Kreuzschnitt, den du vor langer Zeit
(im Toolkit oder in der offiziellen App) eingerichtet hast, kann also noch immer auf dem Mäher GESPEICHERT sein, obwohl nichts
im Toolkit ihn auswählt. Seit v1.51.1 zeigen die Vorschauen und das Musterfeld diesen gespeicherten
Zustand ehrlich an. Zum Zurücksetzen: alle Zonen abwählen, die Schnittparameter öffnen, **Zickzack** wählen,
**Speichern** — der Mäher wird neu beschrieben und jede Vorschau ist dauerhaft sauber.
