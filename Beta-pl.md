🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — zamknięta

**Wersja v2 Beta dobiegła końca.** v2.7.0 to oficjalny Lymow Toolkit dla wszystkich, opublikowany w oficjalnym repozytorium:
https://github.com/AppGuy77/lymow-toolkit-downloads — z własną wiki pod adresem
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. v2.7.0 to ostatnia kompilacja w kanale beta, który
zostaje zamknięty dwa tygodnie po jej wydaniu; po niej nic nowego nie jest tu publikowane.

## Co zrobić

- **Windows, Linux, macOS:** nic. Gdy Twój Toolkit pobierze aktualizację v2.7.0, sam będzie podążać za oficjalnymi
  wydaniami. Jeśli wciąż masz starszą betę, zainstaluj v2.7.0 z
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — instaluje się na becie i zachowuje
  logowanie, ustawienia, mapy i historię.
- **Dodatek Home Assistant:** dodatek należy do repozytorium, z którego został zainstalowany, więc nie może sam się przenieść.
  Dodaj oficjalne repozytorium `https://github.com/AppGuy77/lymow-toolkit-downloads` w sklepie z aplikacjami, zainstaluj z niego
  **Lymow Toolkit**, zaloguj się w nim raz, a potem zatrzymaj i odinstaluj dodatek beta. Uruchamiaj naraz tylko jeden z nich
  — oba korzystają z sieci hosta na porcie 8787. Zobacz [Instalacja — Home Assistant](Install-Home-Assistant-pl).
- **Docker:** wskaż w pliku compose obraz `ghcr.io/appguy77/lymow-toolkit:latest` (wcześniej
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`), a potem uruchom `docker compose pull && docker compose up -d`. Twój folder `./data`
  pozostaje nietknięty. Zobacz [Aktualizowanie](Updating-pl).

Dopóki dodatek lub kontener nie działa z oficjalnego repozytorium lub obrazu, Toolkit pokazuje pod nagłówkiem
wiersz **Przejdź do oficjalnego repozytorium** z linkiem; potem znika sam.

## Zgłaszanie problemu

Błędy: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — albo
[grupa na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/). Problemy z bezpieczeństwem: zobacz
[Zgłaszanie błędów i bezpieczeństwo](Reporting-Bugs-and-Security-pl).
