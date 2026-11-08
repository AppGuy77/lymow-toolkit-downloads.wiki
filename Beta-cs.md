🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — ukončena

**Beta v2 skončila.** v2.7.0 je oficiální Lymow Toolkit pro všechny, vydaný v oficiálním repozitáři:
https://github.com/AppGuy77/lymow-toolkit-downloads — s vlastní wiki na
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. v2.7.0 je poslední sestavení na beta kanálu, který
se uzavírá dva týdny po jeho vydání; nic nového se tu už nevydává.

## Co udělat

- **Windows, Linux, macOS:** nic. Jakmile váš Toolkit převzal aktualizaci v2.7.0, sleduje oficiální
  vydání sám. Pokud jste ještě na starší betě, nainstalujte v2.7.0 z
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — instaluje se přes betu a zachová vaše
  přihlášení, nastavení, mapy i historii.
- **Doplněk Home Assistant:** doplněk žije v repozitáři, ze kterého byl nainstalován, takže se sám přesunout nemůže.
  Přidejte v obchodě s doplňky oficiální repozitář `https://github.com/AppGuy77/lymow-toolkit-downloads`, nainstalujte
  z něj **Lymow Toolkit**, jednou se v něm přihlaste a pak beta doplněk zastavte a odinstalujte. Provozujte vždy jen jeden
  z těch dvou — oba používají hostitelskou síť na portu 8787. Viz [Instalace — Home Assistant](Install-Home-Assistant-cs).
- **Docker:** nasměrujte svůj soubor compose na `ghcr.io/appguy77/lymow-toolkit:latest` (dříve
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`) a pak `docker compose pull && docker compose up -d`. Váš adresář `./data`
  zůstává nedotčen. Viz [Aktualizace](Updating-cs).

Dokud doplněk nebo kontejner neběží z oficiálního repozitáře nebo image, Toolkit ukazuje pod záhlavím řádek
**Přejít na oficiální repozitář** s odkazem; poté sám zmizí.

## Nahlášení problému

Chyby: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — nebo
[skupina na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/). Bezpečnostní problémy: viz
[Hlášení chyb a bezpečnostních problémů](Reporting-Bugs-and-Security-cs).
