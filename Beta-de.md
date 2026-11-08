🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · **🇩🇪 Deutsch** · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — geschlossen

**Die v2-Beta ist vorbei.** v2.7.0 ist das offizielle Lymow Toolkit für alle, veröffentlicht auf dem offiziellen Repository:
https://github.com/AppGuy77/lymow-toolkit-downloads — mit eigenem Wiki unter
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. v2.7.0 ist der letzte Build auf dem Beta-Kanal, der
zwei Wochen nach seiner Veröffentlichung schließt; danach wird hier nichts Neues mehr veröffentlicht.

## Was zu tun ist

- **Windows, Linux, macOS:** nichts. Sobald dein Toolkit das Update auf v2.7.0 übernommen hat, folgt es von selbst den
  offiziellen Versionen. Bist du noch auf einer älteren Beta, installiere v2.7.0 von
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — es installiert sich über die Beta und behält deine
  Anmeldung, Einstellungen, Karten und Historie.
- **Home-Assistant-Add-on:** Ein Add-on lebt in dem Repository, aus dem es installiert wurde, es kann also nicht von selbst umziehen.
  Füge das offizielle Repository `https://github.com/AppGuy77/lymow-toolkit-downloads` im App Store hinzu, installiere
  **Lymow Toolkit** daraus, melde dich darin einmal an, dann stoppe und deinstalliere das Beta-Add-on. Lass immer nur eines der beiden
  laufen — beide nutzen das Host-Netzwerk auf Port 8787. Siehe [Installation — Home Assistant](Install-Home-Assistant-de).
- **Docker:** Trage in deiner Compose-Datei `ghcr.io/appguy77/lymow-toolkit:latest` ein (vorher
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`), dann `docker compose pull && docker compose up -d`. Dein `./data` bleibt
  unberührt. Siehe [Aktualisieren](Updating-de).

Solange das Add-on oder der Container nicht aus dem offiziellen Repository oder Image läuft, zeigt das Toolkit unter seiner Kopfzeile eine
Zeile **Zum offiziellen Repository wechseln** mit dem Link; danach verschwindet sie von selbst.

## Ein Problem melden

Fehler: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — oder die
[Facebook-Gruppe](https://www.facebook.com/share/g/1Jc7YfPStf/). Sicherheitsprobleme: siehe
[Fehler und Sicherheit melden](Reporting-Bugs-and-Security-de).
