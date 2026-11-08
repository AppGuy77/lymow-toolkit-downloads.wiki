🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt) · [🇨🇳 简体中文](Home-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Home-hr) · [🇸🇮 Slovenščina](Home-sl) · [🇳🇴 Norsk bokmål](Home-nb) · [🇲🇾 Bahasa Melayu](Home-ms) · [🇮🇳 தமிழ்](Home-ta)

# Wiki Lymow Toolkit

Darmowy pulpit towarzyszący dla robota koszącego **Lymow One**. Uruchamiasz go na własnym
komputerze, logujesz się **własnym kontem Lymow**, a on steruje Twoją prawdziwą kosiarką — i do tego
robi mnóstwo rzeczy, których oficjalna aplikacja nie potrafi: prawdziwy harmonogram, kalendarz historii koszenia,
mapę świeżości każdej strefy, mapy cieplne RTK i łącza radiowego oraz zabezpieczenia, które same wstrzymują
kosiarkę i przywracają ją do pracy.

> **Niezależny projekt społeczności — niepowiązany z Lymow, niepopierany ani niewspierany przez Lymow.**
> Nazwy „Lymow” i „Lymow One” są używane wyłącznie po to, by opisać, z czym ten program współpracuje.

**[⬇️ Pobierz najnowsze wydanie](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**

---

## ⚠️ Zanim zaczniesz

To oprogramowanie steruje **prawdziwą maszyną z obracającymi się nożami** i jest dostarczane **bez
żadnej gwarancji**. Przeczytaj **[Bezpieczeństwo i zastrzeżenia](Safety-and-Disclaimer-pl)** — to krótki tekst.

---

## Uruchom go w 5 minut

1. **Zainstaluj** — wybierz swoją platformę poniżej.
2. **Otwórz pulpit** w przeglądarce, zwykle `http://localhost:8787` (lub
   `http://<that-computer's-IP>:8787` z telefonu).
3. **Ustaw hasło pulpitu**, a potem **zaloguj się kontem Lymow** — tym samym e-mailem i
   hasłem (lub kontem Google), których używasz w oficjalnej aplikacji Lymow.
4. **Zostaw go uruchomionego.** Harmonogram, zabezpieczenia i zapis historii działają *z Twojego
   komputera*. Karta przeglądarki **nie** musi być otwarta — ale program musi
   działać. Każdy instalator może go ustawić jako stale działającą usługę w tle.

Pełny przewodnik: **[Pierwsze uruchomienie i logowanie](First-Run-and-Sign-In-pl)**

---

## Instrukcje instalacji

| Platforma | Instrukcja | Co pobierasz |
|---|---|---|
| 🪟 **Windows 10/11** | **[Instalacja na Windows](Install-Windows-pl)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel lub Apple Silicon) | **[Instalacja na macOS](Install-macOS-pl)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Instalacja na Linuksie](Install-Linux-pl)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (dowolny system, NAS, Pi) | **[Instalacja z Dockerem](Install-Docker-pl)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[Instalacja aplikacji Home Assistant (dodatku)](Install-Home-Assistant-pl)** | Repozytorium sklepu z aplikacjami |
| 🌐 **Online** (bez stale włączonego komputera) | **[Uruchom Toolkit online (Northflank)](Install-Northflank-pl)** | Szablon Northflank |

Również: **[Aktualizacja](Updating-pl)** · **[Odinstalowywanie](Uninstalling-pl)**

---

## Tryb floty (v2)

Dwie lub więcej kosiarek działających jak jedna: **[Tryb floty](Fleet-Mode-pl)** — lokalizacje, mapa floty, sterowanie flotą,
karty poszczególnych kosiarek, Kalendarz floty, siatka kamer i ustawienia wysyłane do wszystkich kosiarek naraz.

## Korzystanie — sześć kart

Pulpit ma sześć kart. Każda ma tutaj własną stronę:

| Karta | Co na niej jest |
|---|---|
| 📊 **[Przegląd](Overview-Tab-pl)** | Stan na żywo, mapa, nakładki i przyciski Koś / Wstrzymaj / Do stacji |
| 📷 **[Pilot](Remote-Tab-pl)** | Kamera na żywo, samodzielne prowadzenie, obroty noży, światło, łącze kamery WiFi / 4G, Edytuj mapę |
| 🗓️ **[Kalendarz i planowanie](Calendar-and-Scheduling-pl)** | Kalendarz historii koszenia, świeżość i harmonogram |
| 📜 **[Dane zaawansowane](Advanced-Data-Tab-pl)** | Dziennik zdarzeń, diagnostyka, dzienniki RTK, eksporty |
| ⚙️ **[Ustawienia](Settings-Tab-pl)** | Zabezpieczenia, kopie zapasowe map, konto, światła nocne, **strefa czasowa**, jednostki, dostęp zdalny |
| ⬆️ **[Aktualizacje](Updating-pl)** | Sprawdzanie aktualizacji, automatyczne aktualizacje, cofanie wersji |

## Więcej szczegółów

- **[Objaśnienie ustawień koszenia](Cutting-Settings-Explained-pl)** — wysokość, prędkość, wzór, kolejność
  koszenia, rozstaw i jedna zasada, która decyduje, czy ustawienie dotyczy pojedynczej strefy, czy jest globalne.
- **[Mapy, strefy i kopie zapasowe](Maps-Zones-and-Backups-pl)** — zmiana nazw stref, koszenie na dwóch mapach,
  kopia zapasowa i przywracanie, kopiowanie mapy na drugą kosiarkę.
- **[Mapy cieplne RTK i łącza](RTK-and-Link-Heat-Maps-pl)** — znajdź martwe punkty, wybierz miejsce na bazę RTK
  i automatycznie wychwytuj przypadkowe zaniki.
- **[Zabezpieczenia i automatyczne odzyskiwanie](Safety-Guards-and-Auto-Recovery-pl)** — co wstrzymuje
  kosiarkę, co samo kasuje błędy i czego celowo nie robi.
- **[Dostęp zdalny i Twój telefon](Remote-Access-and-Phone-pl)** — stały link, kod
  QR i jak dodać go do ekranu głównego jak aplikację.

## 📖 Wbudowany słownik

Każdy termin w aplikacji jest wyjaśniony **w samej aplikacji** — stuknij **📖** obok numeru wersji. Słownik jest pogrupowany według
kart, można go przeszukiwać, rozwija każdy skrót, wyjaśnia, co robią opcje każdego ustawienia, i obejmuje
wszystkie 152 kody błędów i ostrzeżeń kosiarki. Otwiera się na tej karcie, którą właśnie oglądasz.

## Gdy coś nie działa

- **[Powiadomienia push](Push-Notifications-pl)** — powiadomienia na ekranie blokady bez aplikacji i bez Home Assistant, przez własną przeglądarkę telefonu
- **[Rozwiązywanie problemów](Troubleshooting-pl)** — zacznij tutaj.
- **[FAQ](FAQ-pl)** — najczęściej zadawane pytania.
- **[Zgłaszanie błędów i bezpieczeństwo](Reporting-Bugs-and-Security-pl)** — jak zgłaszać problemy i
  czego nigdy nie wklejać publicznie.
- **[Historia wydań](Release-History)** — co się zmieniło, od najnowszych.

---

## ☕ Darowizny

Jeśli Toolkit Ci się przydaje, możesz wesprzeć jego rozwój na
**<https://ko-fi.com/lymow_toolkit>**.

Jest darmowy i zawsze taki będzie — darowizny są mile widziane, ale nikt ich nie oczekuje.

## Społeczność

👉 **Grupa na Facebooku:** https://www.facebook.com/share/g/1Jc7YfPStf/

Pytania, pomysły na nowe funkcje i „czy Tobie też się to zdarzyło?” — to wszystko pasuje właśnie tam. Błędy lepiej zgłaszać
jako [zgłoszenia (issues)](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose).

## Podziękowania

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — integracja Home Assistant
dla Lymow One, która pomogła wystartować temu projektowi. Ogromne podziękowania dla tego projektu i jego autorów.
