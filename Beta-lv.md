🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — slēgta

**v2 Beta ir beigusies.** v2.7.0 ir oficiālais Lymow Toolkit visiem, publicēts oficiālajā repozitorijā:
https://github.com/AppGuy77/lymow-toolkit-downloads — ar savu wiki
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. v2.7.0 ir pēdējais būvējums beta kanālā, kas
tiek slēgts divas nedēļas pēc tā izlaišanas; pēc tā šeit nekas jauns vairs netiek publicēts.

## Kas jādara

- **Windows, Linux, macOS:** nekas. Tiklīdz jūsu Toolkit ir saņēmis v2.7.0 atjauninājumu, tas pats seko
  oficiālajiem laidieniem. Ja joprojām izmantojat vecāku betu, instalējiet v2.7.0 no
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — tas instalējas pāri betai un saglabā jūsu
  pierakstīšanos, iestatījumus, kartes un vēsturi.
- **Home Assistant papildinājums:** papildinājums dzīvo tajā repozitorijā, no kura tas instalēts, tāpēc pats pāriet nevar.
  Pievienojiet lietotņu veikalā oficiālo repozitoriju `https://github.com/AppGuy77/lymow-toolkit-downloads`, instalējiet
  no tā **Lymow Toolkit**, vienreiz pierakstieties tajā, pēc tam apturiet un atinstalējiet beta papildinājumu. Vienlaikus darbiniet tikai
  vienu no abiem — abi izmanto resursdatora tīklu portā 8787. Skatiet [Instalēšana — Home Assistant](Install-Home-Assistant-lv).
- **Docker:** norādiet savā compose failā `ghcr.io/appguy77/lymow-toolkit:latest` (iepriekš
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`), pēc tam `docker compose pull && docker compose up -d`. Jūsu `./data` mape
  paliek neskarta. Skatiet [Atjaunināšana](Updating-lv).

Kamēr papildinājums vai konteiners nedarbojas no oficiālā repozitorija vai attēla, Toolkit zem galvenes rāda rindu
**Pāriet uz oficiālo repozitoriju** ar saiti; pēc tam tā pazūd pati.

## Kā ziņot par problēmu

Kļūdas: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — vai
[Facebook grupā](https://www.facebook.com/share/g/1Jc7YfPStf/). Drošības problēmas: skatiet
[Kļūdu un drošības problēmu ziņošana](Reporting-Bugs-and-Security-lv).
