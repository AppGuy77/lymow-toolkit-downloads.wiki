🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt) · [🇨🇳 简体中文](Install-Home-Assistant-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Install-Home-Assistant-hr) · [🇸🇮 Slovenščina](Install-Home-Assistant-sl) · [🇳🇴 Norsk bokmål](Install-Home-Assistant-nb) · [🇲🇾 Bahasa Melayu](Install-Home-Assistant-ms) · [🇮🇳 தமிழ்](Install-Home-Assistant-ta)

# Instalacja aplikacji Home Assistant (dodatku)

Pełny pulpit Toolkita działający jako aplikacja Home Assistant. To świetne miejsce dla niego:
Home Assistant działa bez przerwy, więc harmonogramy, zabezpieczenia i zapisywanie historii
pracują przez całą dobę.

> **Potrzebujesz Home Assistant OS lub Supervised.** Aplikacje (dodatki) nie istnieją w **HA Container**
> ani w **HA Core** — tam użyj zamiast tego pakietu **[Docker](Install-Docker-pl)**. To ta sama
> aplikacja.

> ### 📛 „Dodatki” nazywają się teraz „Aplikacje”
> Home Assistant **2026.2** (luty 2026) zmienił wszędzie w interfejsie nazwę **Dodatki** na **Aplikacje**.
> Nic w ich działaniu się nie zmieniło — tylko etykiety. Ta strona używa nowych
> nazw, a stare podaje w nawiasach. Jeśli Twój Home Assistant jest starszy niż 2026.2, szukaj
> **Dodatki** i **Sklep z dodatkami** wszędzie tam, gdzie poniżej widzisz **Aplikacje** i **Sklep z aplikacjami**.


> **Przechodzisz z dodatku v2 Beta?** Repozytorium beta jest zamykane. Dodaj poniższe oficjalne repozytorium, zainstaluj
> z niego **Lymow Toolkit**, a potem zatrzymaj i odinstaluj dodatek beta. To osobny dodatek z własnymi danymi, więc
> zaloguj się raz w oficjalnym — uruchamiaj tylko jeden z nich naraz (oba używają sieci hosta).

## 1. Dodaj repozytorium

1. W Home Assistant przejdź do **Ustawienia → Aplikacje**, a potem wybierz **Zainstaluj aplikację**.
   *(Przed 2026.2: **Ustawienia → Dodatki → Sklep z dodatkami**.)*
2. Otwórz menu **⋮** (prawy górny róg) → **Repozytoria**.
3. Wklej ten adres URL i kliknij **Dodaj**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-downloads
   ```

**Skrót:** [**otwórz sklep z aplikacjami w swoim Home Assistant**](https://my.home-assistant.io/redirect/supervisor_store/)
— ten link sam ustala adres Twojej instancji, więc nie musisz niczego wpisywać. Działa też
dalej, gdy Home Assistant poprzestawia elementy interfejsu, co dokładnie wydarzyło się w
2026.2. Potem kontynuuj od kroku 2 powyżej.

## 2. Instalacja

Znajdź **Lymow Toolkit** na liście w sklepie — odśwież stronę, jeśli nie pojawi się od razu —
i kliknij **Zainstaluj**.

Aplikacja jest **pobierana jako gotowa wersja dla Twojego urządzenia** (od v2.1.7 nie jest już budowana na
miejscu), więc pierwsza instalacja trwa minutę lub dwie przy dobrym łączu. Home Assistant usuwa
obraz poprzedniej wersji przy każdej aktualizacji. Obsługiwane architektury: `amd64`, `aarch64`, `armv7`.

## 3. Uruchom i otwórz

Kliknij **Uruchom**, potem **Otwórz interfejs WWW** i zaloguj się kontem Lymow.

**„Zaloguj się przez Google”** i **„Zaloguj się przez Apple”** działają tu bez dodatkowej konfiguracji — otwierają
przeglądarkę uruchomioną na urządzeniu bezpośrednio w pulpicie (aplikacja zawiera do tego Chromium), logujesz się tam do Google
lub Apple, a reszta kończy się sama. Bez kopiowania i wklejania. W przypadku Apple użyj adresu e-mail i hasła do konta Apple
oraz 6-cyfrowego kodu. Następnie zobacz **[Pierwsze uruchomienie i logowanie](First-Run-and-Sign-In-pl)**.

> **Na słabszym systemie Home Assistant** (starsze Raspberry Pi, mała maszyna wirtualna) logowanie przez Google lub Apple
> może być **powolne lub kłopotliwe** — uruchamia prawdziwą przeglądarkę na urządzeniu, a mało pamięci lub wolny dysk
> mogą sprawić, że będzie ledwo działać. Komputer, Mac lub szybsza maszyna radzą sobie z tym bez trudu. Jeśli logowanie przez Google
> nie chce się pojawić na małym urządzeniu, **zaloguj się adresem e-mail i hasłem** — to nie wymaga
> tej przeglądarki.

> **Pierwsza konfiguracja po aktualizacji do v1.50.0** (wydania, które dodało panel na pasku bocznym): jeśli
> panel lub encje kosiarki wyglądają źle zaraz po aktualizacji, otwórz **Ustawienia → Home
> Assistant → Home Assistant i automatyzacje**, wyłącz **Włącz Home Assistant i automatyzacje** z zaznaczonymi opcjami **urządzenia kosiarek i ich encje** oraz **pulpity i obszar Lawn**, a potem włącz go ponownie — i **powtórz to
> kilka razy**, aż wszystko pojawi się poprawnie. To jednorazowe dostosowanie po zmianie ingress,
> a nie usterka Twojej kosiarki.

## Warto wiedzieć

- **Dwa sposoby dostępu, oba działają.** Od **v1.50.0** Toolkit pojawia się na pasku bocznym Home Assistant
  (ingress): kliknij go, a otworzy się wewnątrz HA z użyciem Twojego logowania do Home Assistant — bez portu, bez drugiego
  hasła, i działa przez zdalny dostęp Nabu Casa. Adres bezpośredni poniżej działa dokładnie
  tak jak wcześniej i nadal jest potrzebny do jednej rzeczy: linku QR dla telefonu (telefon, który go skanuje,
  nie jest wewnątrz Home Assistant). Stara osobna encja kamery została wycofana od v1.50.2 — kamera na żywo
  jest w panelu Toolkita, a aktualizacja sama usuwa starą encję.

- **Port 8787.** Aplikacja działa we własnej sieci hosta Home Assistant, więc każde urządzenie w Twojej
  sieci LAN może połączyć się bezpośrednio z `http://<home-assistant-ip>:8787` — dzięki temu dostęp z telefonu
  działa od razu. Jeśli inna aplikacja już używa portu 8787, Toolkit bierze następny wolny port i go zachowuje, a jego
  linki pokazują rzeczywisty port *(v2.9)*. Panel Home Assistant dostaje własny port od Supervisora. Obraz z kamery przez WiFi
  dla przeglądarki na zwykłej stronie `http://` przechodzi przez tę samą sieć na portach **18788-18799** (UDP + TCP);
  w Home Assistant OS nie trzeba niczego otwierać.
- **Zostaw ją uruchomioną.** *Uruchom przy starcie* jest domyślnie włączone. Zaplanowane koszenia i automatyczne
  odzyskiwanie po usterkach działają z aplikacji, więc gdy jest zatrzymana, nie zachodzą.
- **Twoje dane są zachowywane.** Logowanie, ustawienia i kopie zapasowe map są przechowywane w trwałym
  folderze danych aplikacji i przetrwają każdą aktualizację i przebudowę.
- **Chcesz też encje?** Ta aplikacja to pulpit Toolkita. Toolkit może *także* opublikować Twoją
  kosiarkę w Home Assistant jako urządzenie z około 70 encjami i przyciskami oraz zbudować
  dla niej pulpit — zobacz **[Twoja kosiarka w Home Assistant](Home-Assistant-Entities-pl)**. To
  działa niezależnie od tego, czy Toolkit działa jako ta aplikacja, czy na innym komputerze.
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** to inna droga do
  encji; wszystkie one mogą działać jednocześnie, z jednym zastrzeżeniem poniżej.

> ### ⚠️ Jedno połączenie na konto Lymow
> Chmura Lymow pozwala na **jedno połączenie na konto**. Jeśli oficjalna aplikacja na telefon, druga
> instalacja Toolkita (np. na NAS-ie *i* ta aplikacja) lub inna integracja jest zalogowana w tym
> samym czasie, na zmianę wyrzucają się nawzajem z sieci. Toolkit to wykrywa i mówi o tym
> wprost w nagłówku („inna aplikacja korzysta z tego konta”), zamiast walczyć o
> połączenie — ale rozwiązaniem jest uruchomienie **jednego** Toolkita i zamykanie oficjalnej aplikacji, gdy
> z niej nie korzystasz. Zobacz **[Rozwiązywanie problemów](Troubleshooting-pl)**.

## Automatyczne aktualizacje

Home Assistant pokazuje przycisk **Aktualizuj** na stronie dodatku, gdy jest dostępna nowa wersja, a
Toolkit pokazuje ⚠️ we własnym nagłówku.

Aby aktualizować bez naciskania czegokolwiek, włącz **Automatyczna aktualizacja** na stronie dodatku. **Watchdog**
obok niej uruchamia dodatek ponownie, jeśli kiedykolwiek się zatrzyma — warto go mieć włączonego, gdy kosiarka jest monitorowana.
**v2.8.1 włącza oba jednorazowo** za Ciebie (Home Assistant potwierdza zmianę), a karta
Aktualizacje w Toolkicie pokazuje oba przełączniki, więc możesz je z powrotem wyłączyć.

Aktualizacje dodatków należą do Supervisora, który już wie, jak przeprowadzać je bezpiecznie, więc Toolkit
nie próbuje tu aktualizować się sam.

## Aktualizacja

Gdy zostanie wydana nowa wersja Toolkita, Home Assistant pokazuje przycisk **Aktualizuj** na
stronie aplikacji. Kliknij go — Twoje logowanie, ustawienia i kopie zapasowe zostaną zachowane.

## Odinstalowywanie

Strona aplikacji → **Odinstaluj**. To usuwa aplikację i jej dane. Aby przestać też śledzić
repozytorium: **⋮ → Repozytoria** → usuń adres URL.

## Problemy?

- **Toolkita nie ma w sklepie** → odśwież stronę, a potem przeładuj przeglądarkę. Sprawdź,
  czy adres URL repozytorium został dodany dokładnie tak jak powyżej.
- **Instalacja lub aktualizacja kończy się błędem podczas pobierania** → zwykle przyczyną jest wolne lub przerwane połączenie.
  Spróbuj ponownie i sprawdź dziennik aplikacji, aby zobaczyć rzeczywisty błąd.
- **„Sprawdź aktualizacje” nic nie pokazuje, a strony Pamięć lub Dzienniki w samym Home Assistant się nie otwierają**
  → dysk Home Assistant jest prawdopodobnie pełny: Home Assistant odmawia aktualizacji dodatków, gdy jest mniej niż 2 GB wolnego miejsca.
  Otwórz Toolkit i zajrzyj do **Dane zaawansowane → Komputer Toolkita**, gdzie widać wolne miejsce na
  tym dysku. Wersje przed v2.1.7 zostawiały jeden obraz po każdej aktualizacji; usuń je jednorazowo z
  konsoli Home Assistant (`login`, a potem `docker image prune -a -f`), a następnie uruchom ponownie Home Assistant.
- **Interfejs WWW się nie otwiera** → upewnij się, że aplikacja jest **Uruchomiona**, a potem sprawdź jej kartę **Dziennik**.

Więcej w **[Rozwiązywanie problemów](Troubleshooting-pl)**.
