🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — lezárult

**A v2 Béta véget ért.** A v2.7.0 a hivatalos Lymow Toolkit mindenki számára, a hivatalos tárolóban közzétéve:
https://github.com/AppGuy77/lymow-toolkit-downloads — saját wikivel:
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. A v2.7.0 az utolsó build a béta csatornán, amely a
kiadása után két héttel bezárul; utána itt semmi új nem jelenik meg.

## Mi a teendő

- **Windows, Linux, macOS:** semmi. Amint a Toolkit felvette a v2.7.0 frissítést, magától a hivatalos
  kiadásokat követi. Ha még egy régebbi bétán van, telepítse a v2.7.0-t innen:
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — a béta fölé települ, és megtartja a
  bejelentkezést, a beállításokat, a térképeket és az előzményeket.
- **Home Assistant-bővítmény:** egy bővítmény abban a tárolóban él, amelyből telepítették, ezért magától nem tud átköltözni.
  Adja hozzá a hivatalos `https://github.com/AppGuy77/lymow-toolkit-downloads` tárolót az alkalmazásboltban, telepítse
  belőle a **Lymow Toolkit** bővítményt, jelentkezzen be benne egyszer, majd állítsa le és távolítsa el a béta bővítményt. Egyszerre
  csak az egyik fusson — mindkettő a gazdahálózatot használja a 8787-es porton. Lásd [Telepítés — Home Assistant](Install-Home-Assistant-hu).
- **Docker:** irányítsa a compose fájlját a `ghcr.io/appguy77/lymow-toolkit:latest` image-re (korábban
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`), majd `docker compose pull && docker compose up -d`. A `./data` mappája
  érintetlen marad. Lásd [Frissítés](Updating-hu).

Amíg a bővítmény vagy a konténer nem a hivatalos tárolóból vagy image-ből fut, a Toolkit egy
**Áttérés a hivatalos tárolóra** sort mutat a fejléce alatt a hivatkozással; utána magától eltűnik.

## Probléma jelentése

Hibák: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — vagy a
[Facebook-csoport](https://www.facebook.com/share/g/1Jc7YfPStf/). Biztonsági problémák: lásd
[Hibák és biztonság jelentése](Reporting-Bugs-and-Security-hu).
