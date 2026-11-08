🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — päättynyt

**v2 Beta on ohi.** v2.7.0 on virallinen Lymow Toolkit kaikille, julkaistuna virallisessa tietovarastossa:
https://github.com/AppGuy77/lymow-toolkit-downloads — ja sillä on oma wiki osoitteessa
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. v2.7.0 on betakanavan viimeinen versio, ja kanava
sulkeutuu kaksi viikkoa sen julkaisun jälkeen; sen jälkeen täällä ei julkaista enää mitään uutta.

## Mitä tehdä

- **Windows, Linux, macOS:** ei mitään. Kun Toolkitisi on ottanut v2.7.0-päivityksen, se seuraa
  virallisia julkaisuja itsestään. Jos olet yhä vanhemmassa betassa, asenna v2.7.0 osoitteesta
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — se asentuu betan päälle ja säilyttää
  kirjautumisesi, asetuksesi, karttasi ja historiasi.
- **Home Assistant -lisäosa:** lisäosa elää siinä tietovarastossa, josta se asennettiin, joten se ei voi siirtyä itsestään.
  Lisää virallinen tietovarasto `https://github.com/AppGuy77/lymow-toolkit-downloads` sovelluskauppaan, asenna
  **Lymow Toolkit** sieltä, kirjaudu siihen kerran sisään ja pysäytä ja poista sitten beta-lisäosa. Aja vain toista niistä
  kerrallaan — molemmat käyttävät isäntäverkkoa portissa 8787. Katso [Asennus — Home Assistant](Install-Home-Assistant-fi).
- **Docker:** osoita compose-tiedostosi kuvaan `ghcr.io/appguy77/lymow-toolkit:latest` (aiemmin
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`) ja aja sitten `docker compose pull && docker compose up -d`. `./data`-kansioosi
  ei kosketa. Katso [Päivittäminen](Updating-fi).

Kunnes lisäosa tai kontti pyörii virallisesta tietovarastosta tai kuvasta, Toolkit näyttää otsikkonsa alla rivin
**Siirry viralliseen tietovarastoon** linkkeineen; se katoaa itsestään sen jälkeen.

## Ongelmasta ilmoittaminen

Virheet: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — tai
[Facebook-ryhmä](https://www.facebook.com/share/g/1Jc7YfPStf/). Tietoturvaongelmat: katso
[Virheiden ja tietoturvaongelmien ilmoittaminen](Reporting-Bugs-and-Security-fi).
