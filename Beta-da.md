🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — lukket

**v2-betaen er slut.** v2.7.0 er det officielle Lymow Toolkit for alle, udgivet på det officielle repository:
https://github.com/AppGuy77/lymow-toolkit-downloads — med sin egen wiki på
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. v2.7.0 er det sidste build på betakanalen, som
lukker to uger efter udgivelsen; herefter udgives intet nyt her.

## Hvad du skal gøre

- **Windows, Linux, macOS:** ingenting. Når dit Toolkit har taget v2.7.0-opdateringen, følger det de officielle
  udgivelser af sig selv. Er du stadig på en ældre beta, så installer v2.7.0 fra
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — den installeres oven på betaen og bevarer dit
  login, dine indstillinger, kort og din historik.
- **Home Assistant-add-on:** et add-on hører til i det repository, det blev installeret fra, så det kan ikke flytte af sig selv.
  Tilføj det officielle repository `https://github.com/AppGuy77/lymow-toolkit-downloads` i app-butikken, installer
  **Lymow Toolkit** derfra, log ind én gang i det, og stop og afinstaller derefter beta-add-on'et. Kør kun ét af de to
  ad gangen — begge bruger værtsnetværket på port 8787. Se [Installation — Home Assistant](Install-Home-Assistant-da).
- **Docker:** peg din compose-fil på `ghcr.io/appguy77/lymow-toolkit:latest` (før
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`), og kør derefter `docker compose pull && docker compose up -d`. Din `./data`
  røres ikke. Se [Opdatering](Updating-da).

Indtil add-on'et eller containeren kører fra det officielle repository eller image, viser Toolkittet en linje
**Skift til det officielle repository** under sin overskrift med linket; den forsvinder af sig selv bagefter.

## Sådan rapporterer du et problem

Fejl: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — eller i
[Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/). Sikkerhedsproblemer: se
[Rapportér fejl og sikkerhed](Reporting-Bugs-and-Security-da).
