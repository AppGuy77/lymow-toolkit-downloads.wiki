🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — zatvorena

**v2 Beta je završena.** v2.7.0 je službeni Lymow Toolkit za sve, objavljen u službenom repozitoriju:
https://github.com/AppGuy77/lymow-toolkit-downloads — s vlastitim wikijem na
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. v2.7.0 je posljednja verzija na beta kanalu, koji se
zatvara dva tjedna nakon njezina izdavanja; nakon nje ovdje se više ništa novo ne objavljuje.

## Što učiniti

- **Windows, Linux, macOS:** ništa. Kad vaš Toolkit primi ažuriranje v2.7.0, sam prati službena
  izdanja. Ako ste još na starijoj beta verziji, instalirajte v2.7.0 s
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — instalira se preko beta verzije i zadržava vašu
  prijavu, postavke, karte i povijest.
- **Home Assistant dodatak:** dodatak ostaje u repozitoriju iz kojeg je instaliran, pa se ne može sam premjestiti.
  Dodajte službeni repozitorij `https://github.com/AppGuy77/lymow-toolkit-downloads` u trgovini aplikacija, iz njega instalirajte
  **Lymow Toolkit**, jednom se prijavite u njemu, a zatim zaustavite i deinstalirajte beta dodatak. Istodobno pokrećite samo jedan
  od njih — oba koriste mrežu domaćina na portu 8787. Pogledajte [Instalacija — Home Assistant](Install-Home-Assistant-hr).
- **Docker:** usmjerite svoju compose datoteku na `ghcr.io/appguy77/lymow-toolkit:latest` (prije
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`), zatim pokrenite `docker compose pull && docker compose up -d`. Vaša mapa `./data` ostaje
  netaknuta. Pogledajte [Ažuriranje](Updating-hr).

Dok se dodatak ili spremnik ne pokreće iz službenog repozitorija ili slike, Toolkit ispod zaglavlja prikazuje redak
**Prijeđite na službeni repozitorij** s poveznicom; nakon toga sam nestaje.

## Prijava problema

Pogreške: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — ili
[Facebook grupa](https://www.facebook.com/share/g/1Jc7YfPStf/). Sigurnosni problemi: pogledajte
[Prijava pogrešaka i sigurnost](Reporting-Bugs-and-Security-hr).
