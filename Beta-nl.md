🌐 [🇬🇧 English](Beta) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — gesloten

**De v2 Beta is voorbij.** v2.7.0 is de officiële Lymow Toolkit voor iedereen, gepubliceerd op de officiële repository:
https://github.com/AppGuy77/lymow-toolkit-downloads — met een eigen wiki op
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. v2.7.0 is de laatste build op het betakanaal, dat
twee weken na die release sluit; daarna wordt hier niets nieuws meer gepubliceerd.

## Wat je moet doen

- **Windows, Linux, macOS:** niets. Zodra je Toolkit de v2.7.0-update heeft gedaan, volgt hij vanzelf de officiële
  releases. Zit je nog op een oudere beta, installeer dan v2.7.0 van
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — hij installeert over de beta heen en houdt je
  login, instellingen, kaarten en geschiedenis.
- **Home Assistant-add-on:** een add-on hoort bij de repository waaruit hij is geïnstalleerd, dus hij kan niet vanzelf overstappen.
  Voeg de officiële repository `https://github.com/AppGuy77/lymow-toolkit-downloads` toe in de app store, installeer
  **Lymow Toolkit** daaruit, log er één keer in, en stop en verwijder daarna de beta-add-on. Laat maar één van de twee
  tegelijk draaien — beide gebruiken het hostnetwerk op poort 8787. Zie [Installatie — Home Assistant](Install-Home-Assistant-nl).
- **Docker:** laat je compose-bestand naar `ghcr.io/appguy77/lymow-toolkit:latest` wijzen (was
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`), en draai dan `docker compose pull && docker compose up -d`. Je `./data` blijft
  onaangeraakt. Zie [Bijwerken](Updating-nl).

Zolang de add-on of container niet vanuit de officiële repository of image draait, toont de Toolkit onder de kopregel een regel
**Ga over naar de officiële repository** met de link; daarna verdwijnt hij vanzelf.

## Een probleem melden

Bugs: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — of de
[Facebook-groep](https://www.facebook.com/share/g/1Jc7YfPStf/). Beveiligingsproblemen: zie
[Bugs en beveiligingsproblemen melden](Reporting-Bugs-and-Security-nl).
