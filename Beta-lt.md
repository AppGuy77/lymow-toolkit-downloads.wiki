🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — uždaryta

**v2 Beta baigėsi.** v2.7.0 yra oficialus Lymow Toolkit visiems, paskelbtas oficialioje saugykloje:
https://github.com/AppGuy77/lymow-toolkit-downloads — su sava wiki adresu
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. v2.7.0 yra paskutinė beta kanalo laida; kanalas
uždaromas praėjus dviem savaitėms po jos išleidimo, ir po to čia niekas naujo nebeskelbiama.

## Ką daryti

- **Windows, Linux, macOS:** nieko. Kai jūsų Toolkit įsidiegė v2.7.0 atnaujinimą, toliau jis pats seka oficialias
  laidas. Jei vis dar naudojate senesnę beta, įdiekite v2.7.0 iš
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — ji įdiegiama ant beta ir išsaugo jūsų
  prisijungimą, nustatymus, žemėlapius ir istoriją.
- **Home Assistant priedas:** priedas gyvena toje saugykloje, iš kurios buvo įdiegtas, todėl pats persikelti negali.
  Priedų parduotuvėje pridėkite oficialią saugyklą `https://github.com/AppGuy77/lymow-toolkit-downloads`, įdiekite iš jos
  **Lymow Toolkit**, vieną kartą jame prisijunkite, tada sustabdykite ir pašalinkite beta priedą. Vienu metu paleiskite tik
  vieną iš dviejų — abu naudoja pagrindinio kompiuterio tinklą 8787 prievade. Žr. [Diegimas — Home Assistant](Install-Home-Assistant-lt).
- **Docker:** compose faile nurodykite `ghcr.io/appguy77/lymow-toolkit:latest` (buvo
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`), tada `docker compose pull && docker compose up -d`. Jūsų `./data` lieka
  nepaliestas. Žr. [Atnaujinimas](Updating-lt).

Kol priedas ar konteineris neveikia iš oficialios saugyklos ar atvaizdo, Toolkit po antrašte rodo eilutę
**Pereiti į oficialią saugyklą** su nuoroda; vėliau ji dingsta pati.

## Kaip pranešti apie problemą

Klaidos: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — arba
[Facebook grupėje](https://www.facebook.com/share/g/1Jc7YfPStf/). Saugumo problemos: žr.
[Pranešimai apie klaidas ir saugumą](Reporting-Bugs-and-Security-lt).
