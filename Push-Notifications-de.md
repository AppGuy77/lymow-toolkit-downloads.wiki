🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt)

# Push-Benachrichtigungen 🔔

Benachrichtigungen auf dem Sperrbildschirm deines Handys — **Auftrag gestartet**, **Vorgarten fertig**, **Angedockt, lädt**,
**Fehler: …** — **ohne App zum Installieren und ohne Home Assistant**. Sie laufen über den eigenen Browser deines
Handys, und das ist kostenlos. *(v2.7.0)*

Das Toolkit sendet jede Nachricht an den Push-Dienst, der in dein Handy eingebaut ist (betrieben von Google für Android,
Apple für das iPhone, Mozilla für Firefox), verschlüsselt, sodass nur dein Handy sie lesen kann. Es gibt kein
Konto bei irgendwem und keinen Drittanbieterdienst von uns dazwischen.

## Einschalten — vom Handy aus

Öffne **Einstellungen → Handy-Zugriff & Benachrichtigungen** *auf dem Handy* und scrolle zu **Push-Benachrichtigungen**. Die Seite prüft vier Dinge und zeigt zu jedem ein ✅ oder
ein ❌ mit dem, was zu tun ist:

1. **Eine sichere Adresse (https).** Browser erlauben Push nur auf einer https-Seite, öffne das Toolkit also über
   seinen **Fernzugriffs-Link** (die Adresse `mower-xxxx.lymowtk.cc` — siehe **[Fernzugriff und dein Handy](Remote-Access-and-Phone-de)**),
   nicht über die Heimadresse `http://192.168…`. Ein VPN ändert daran nichts: Du landest trotzdem auf http.
2. **Auf dem Startbildschirm installiert.** Handys müssen das Toolkit über sein Symbol starten.
   - **Android:** Tippe auf **Auf diesem Handy installieren** — ein Tipp, das Handy fragt nach der Installation.
   - **iPhone:** Apple hat keine Installieren-Schaltfläche. Tippe auf **Zeig mir, wie ich das Symbol hinzufüge** für die zwei Tipps
     (Teilen ⬆️ → **Zum Home-Bildschirm**), dann öffne das Toolkit über das neue Symbol. Der Schalter
     wird von selbst frei.
3. **Ein Browser, der Push unterstützt.** Das iPhone braucht iOS 16.4 oder neuer.
4. **Nicht innerhalb von Home Assistant.** Öffne aus dem Add-on stattdessen den Fernzugriffs-Link.

Die Seite zeigt nur, was zu dem Gerät passt, auf dem du bist: Ein Handy sieht seine eigene Einschalt-Karte und die
Liste der Handys; ein Computer sieht den **QR-Code zum Einrichten eines Handys**, die Adresse, den Desktop-Schalter und —
nur solange Desktop-Browser erlaubt sind — seine eigene Karte **Dieser Computer**.

Sind alle vier ✅, tippe auf **Für dieses Handy einschalten**. Das Handy fragt einmal, ob das Toolkit
Benachrichtigungen zeigen darf; antworte mit Erlauben. Dieses Handy erscheint jetzt unter **Handys, die Benachrichtigungen bekommen**, und
der Kanal schaltet sich ein.

## Was du bekommst, und wo du es auswählst

Die **gleichen 31 kurzen Nachrichten** wie beim Home-Assistant-Kanal, aus derselben Liste: **Welche
Benachrichtigungen → Auswählen…** öffnet jede Nachricht mit eigenem Ein/Aus-Schalter und einer Schaltfläche **Test**. **Test
senden** auf der Seite schickt einen Test an jedes Handy in der Liste und meldet, was jedes geantwortet hat.

## Die Regeln

- **Nur ein Kanal gleichzeitig.** Diesen einzuschalten schaltet die **Home-Assistant-Handy-Benachrichtigungen** aus,
  und diese einzuschalten schaltet diesen aus. Die Seite sagt, welcher aktiv ist.
- **Jedes Handy in der Liste bekommt jede Nachricht**, bis du bei ihm auf **Entfernen** drückst. Zwei oder drei
  Handys in einem Haushalt sind der Gedanke dahinter.
- **Ein Handy, das seine Browserdaten löscht oder das Symbol entfernt**, fällt beim ersten Mal, wenn eine Nachricht es
  nicht erreicht, von selbst aus der Liste, und die Liste sagt, warum. Schalte es von diesem Handy aus wieder ein.
- **Desktop-Browser erlauben** lässt auch Chrome, Edge oder Firefox auf einem PC sie empfangen, ohne Installationsschritt. Standardmäßig aus; PCs, die schon in der Liste stehen, werden übersprungen, solange es aus ist. Ab **v2.7.1** wirkt der Schalter, sobald du ihn einschaltest — schalte ihn ein, dann **Für diesen Computer einschalten** — und ein Browser, der Push blockiert (etwa Brave), sagt das mitsamt dem, was zu ändern ist, statt stillschweigend zu versagen.
- **Adresse für Handys.** Der Fernzugriffs-Link, oder **Meine eigene https-Adresse**, wenn du dein eigenes https vor
  dem Toolkit betreibst (ein Reverse-Proxy mit einem echten Zertifikat). Eine reine http-Adresse wird abgelehnt —
  das Handy würde sie ebenfalls ablehnen.

## Fehlerbehebung

- **Die Schaltfläche bleibt grau.** Lies die ❌-Zeile darüber: Sie nennt das eine, was zu beheben ist.
- **„Benachrichtigungen sind für diese Website blockiert“.** Du hast einmal mit Nicht erlauben geantwortet. Erlaube sie in den
  Browser-Einstellungen des Handys für die Adresse des Toolkits und komm dann zurück.
- **Ein Handy bekommt keine Nachrichten mehr.** Sieh dir seine Zeile an: Eine Nachricht, die nicht zugestellt werden konnte, zeigt
  dort den Grund. Ist die Zeile weg, hat das Handy sein Abonnement aufgegeben — schalte es von diesem
  Handy aus wieder ein.
- **Das iPhone zeigt nichts.** Stelle sicher, dass du das Toolkit über das Symbol auf dem Home-Bildschirm geöffnet hast und dass das
  Symbol über den https-Fernzugriffs-Link hinzugefügt wurde (ein Symbol, das über die http-Heimadresse hinzugefügt wurde, kann kein
  Push empfangen).
