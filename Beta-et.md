🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — suletud

**v2 Beeta on läbi.** v2.7.0 on ametlik Lymow Toolkit kõigile, avaldatud ametlikus hoidlas:
https://github.com/AppGuy77/lymow-toolkit-downloads — oma wikiga aadressil
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. v2.7.0 on beetakanali viimane ehitus; kanal
suletakse kaks nädalat pärast selle väljalaset ja pärast seda ei avaldata siin enam midagi uut.

## Mida teha

- **Windows, Linux, macOS:** mitte midagi. Kui sinu Toolkit on v2.7.0 uuenduse vastu võtnud, järgib ta edaspidi
  ametlikke väljalaskeid ise. Kui oled veel vanemal beetal, paigalda v2.7.0 aadressilt
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — see paigaldatakse beeta peale ning sinu
  sisselogimine, seaded, kaardid ja ajalugu säilivad.
- **Home Assistanti lisandmoodul:** lisandmoodul elab hoidlas, kust see paigaldati, seega ei saa ta ise kolida.
  Lisa rakenduste poes ametlik hoidla `https://github.com/AppGuy77/lymow-toolkit-downloads`, paigalda sealt
  **Lymow Toolkit**, logi selle sees korra sisse ning seejärel peata ja eemalda beeta-lisandmoodul. Käivita korraga
  ainult üks kahest — mõlemad kasutavad hosti võrku pordil 8787. Vaata [Paigaldamine — Home Assistant](Install-Home-Assistant-et).
- **Docker:** suuna oma compose-fail tõmmisele `ghcr.io/appguy77/lymow-toolkit:latest` (oli
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`), seejärel `docker compose pull && docker compose up -d`. Sinu `./data`
  jääb puutumata. Vaata [Uuendamine](Updating-et).

Kuni lisandmoodul või konteiner ei tööta ametlikust hoidlast või tõmmisest, näitab Toolkit oma päise all rida
**Koli ametlikku hoidlasse** koos lingiga; pärast kolimist kaob see iseenesest.

## Probleemist teatamine

Vead: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — või
[Facebooki grupp](https://www.facebook.com/share/g/1Jc7YfPStf/). Turvaprobleemid: vaata
[Vigadest ja turvalisusest teatamine](Reporting-Bugs-and-Security-et).
