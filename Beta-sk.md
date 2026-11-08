🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — ukončená

**Beta v2 sa skončila.** v2.7.0 je oficiálny Lymow Toolkit pre všetkých, vydaný v oficiálnom repozitári:
https://github.com/AppGuy77/lymow-toolkit-downloads — s vlastnou wiki na
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. v2.7.0 je posledné zostavenie na beta kanáli, ktorý sa
uzavrie dva týždne po jeho vydaní; potom sa tu už nič nové nevydá.

## Čo robiť

- **Windows, Linux, macOS:** nič. Len čo váš Toolkit prijal aktualizáciu v2.7.0, ďalej sám sleduje oficiálne
  vydania. Ak ste ešte na staršej bete, nainštalujte v2.7.0 z
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — nainštaluje sa cez betu a zachová vaše
  prihlásenie, nastavenia, mapy aj históriu.
- **Doplnok Home Assistant:** doplnok žije v repozitári, z ktorého bol nainštalovaný, takže sa sám presunúť nemôže.
  Pridajte v obchode s doplnkami oficiálny repozitár `https://github.com/AppGuy77/lymow-toolkit-downloads`, nainštalujte
  z neho **Lymow Toolkit**, raz sa v ňom prihláste a potom beta doplnok zastavte a odinštalujte. Naraz nechajte bežať len jeden
  z nich — oba používajú hostiteľskú sieť na porte 8787. Pozrite [Inštalácia — Home Assistant](Install-Home-Assistant-sk).
- **Docker:** nasmerujte svoj súbor compose na `ghcr.io/appguy77/lymow-toolkit:latest` (predtým
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`) a potom `docker compose pull && docker compose up -d`. Váš `./data` zostáva
  nedotknutý. Pozrite [Aktualizácia](Updating-sk).

Kým doplnok alebo kontajner nebeží z oficiálneho repozitára alebo image, Toolkit zobrazuje pod hlavičkou riadok
**Prejsť na oficiálny repozitár** s odkazom; potom sám zmizne.

## Nahlásenie problému

Chyby: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — alebo
[skupina na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/). Bezpečnostné problémy: pozrite
[Hlásenie chýb a bezpečnosť](Reporting-Bugs-and-Security-sk).
