🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — stängd

**v2-betan är över.** v2.7.0 är den officiella Lymow Toolkit för alla, publicerad på det officiella arkivet:
https://github.com/AppGuy77/lymow-toolkit-downloads — med en egen wiki på
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. v2.7.0 är det sista bygget på betakanalen, som
stängs två veckor efter att den släpptes; inget nytt publiceras här efter det.

## Vad du ska göra

- **Windows, Linux, macOS:** ingenting. När ditt Toolkit har tagit uppdateringen till v2.7.0 följer det de officiella
  utgåvorna av sig självt. Om du fortfarande kör en äldre beta installerar du v2.7.0 från
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — den installeras ovanpå betan och behåller din
  inloggning, dina inställningar, kartor och din historik.
- **Home Assistant-tillägg:** ett tillägg bor i det arkiv det installerades från, så det kan inte flytta av sig självt.
  Lägg till det officiella arkivet `https://github.com/AppGuy77/lymow-toolkit-downloads` i tilläggsbutiken, installera
  **Lymow Toolkit** därifrån, logga in en gång i det, och stoppa och avinstallera sedan betatillägget. Kör bara ett av de två
  åt gången — båda använder värdnätverket på port 8787. Se [Installation — Home Assistant](Install-Home-Assistant-sv).
- **Docker:** peka din compose-fil på `ghcr.io/appguy77/lymow-toolkit:latest` (tidigare
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`) och kör sedan `docker compose pull && docker compose up -d`. Din `./data`
  rörs inte. Se [Uppdatera](Updating-sv).

Tills tillägget eller containern körs från det officiella arkivet eller den officiella avbilden visar Toolkit en rad
**Gå över till det officiella arkivet** under sitt sidhuvud, med länken; den försvinner av sig själv efteråt.

## Så rapporterar du ett problem

Buggar: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — eller
[Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/). Säkerhetsproblem: se
[Rapportera buggar och säkerhetsproblem](Reporting-Bugs-and-Security-sv).
