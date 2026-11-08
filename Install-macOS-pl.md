🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt) · [🇨🇳 简体中文](Install-macOS-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Install-macOS-hr) · [🇸🇮 Slovenščina](Install-macOS-sl) · [🇳🇴 Norsk bokmål](Install-macOS-nb) · [🇲🇾 Bahasa Melayu](Install-macOS-ms) · [🇮🇳 தமிழ்](Install-macOS-ta)

# Instalacja na macOS

Działa na komputerach Mac z **Apple Silicon** (seria M / seria A) i z procesorem **Intel**.

## 1. Pobierz i rozpakuj

Z **[najnowszego wydania](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
pobierz **`lymow-mac-vX.Y.Z.tar.gz`** i rozpakuj go (dwuklikiem albo poleceniem `tar xzf`). Otrzymasz
folder `lymow-mac`.

## 2. Zainstaluj

Otwórz **Terminal**, przejdź poleceniem `cd` do tego folderu i uruchom:

```bash
sudo bash install.sh
```

### Dlaczego to wymaga `sudo`

Nikt nie powinien przyznawać uprawnień administratora bez powodu, więc oto dokładnie ten powód.

macOS ma funkcję prywatności o nazwie **Dostęp do sieci lokalnej**, która nie pozwala aplikacjom komunikować się z innymi
urządzeniami w Twojej własnej sieci, dopóki ich nie zatwierdzisz. Kamera na żywo Twojej kosiarki to właśnie taki przypadek:
bezpośrednie połączenie z tego Maca do kosiarki w Twojej sieci Wi-Fi.

macOS w ogóle *pyta* o to zatwierdzenie tylko przy niektórych rodzajach połączeń, a kamera do nich nie należy.
Gdy Toolkit jest zainstalowany jako zwykła aplikacja w tle, jego połączenie z kosiarką jest
odrzucane przez system, zanim opuści Maca — zgłaszane jako **„No route to host”** — a w Ustawieniach systemowych
nie ma nic do włączenia. Kamera nie działa wtedy nigdy, w sieci, która działa bez zarzutu.

Usługi w tle zainstalowane z `sudo` nie podlegają temu ograniczeniu. To jedyny powód.

`sudo` służy **wyłącznie** do zainstalowania Toolkita i jego usługi w tle (w `/Library/LaunchDaemons`) oraz
aplikacji na biurku. Ręczne uruchomienie Toolkita z Terminala również wymaga `sudo` *(v2.10.4)*. Nic nie jest nigdzie wysyłane, żadne inne oprogramowanie nie jest instalowane w całym systemie, a
`sudo bash uninstall.sh` usuwa to wszystko.

### Może się przenieść — i to celowo

Jeśli rozpakujesz go w **Pobranych rzeczach**, na **Biurku** albo w **Dokumentach** — lub, od v2.10.4, gdziekolwiek indziej w folderze
domowym — instalator kopiuje się do `/usr/local/lymow-toolkit` i kontynuuje stamtąd; Twoje logowanie, ustawienia i
mapy są przenoszone razem z nim. macOS nie pozwala usługom w tle
czytać tych folderów — nawet jako root — więc Toolkit zainstalowany w jednym z nich nigdy by się nie uruchomił. Instalator
informuje, kiedy się przenosi. Potem prawdziwa instalacja znajduje się tam, a rozpakowaną kopię można
usunąć.

Instalator pobiera też mały program pomocniczy kamery **go2rtc** (potrzebny do kamery na żywo przez Wi-Fi) oraz obsługiwaną wersję
**Pythona**, jeśli Twój Mac jej nie ma. Nic więcej nie jest instalowane w całym systemie.

## 3. Otwórz go

Toolkit **już działa** — uruchamia się przy starcie systemu i sam się restartuje, jeśli się zatrzyma, tak samo
jak wersje dla Windows i Linux.

Kliknij dwukrotnie **Lymow Toolkit** na biurku. Otwiera on **http://127.0.0.1:8787** i najpierw uruchamia
usługę, jeśli jest zatrzymana. Następnie postępuj według strony
**[Pierwsze uruchomienie i logowanie](First-Run-and-Sign-In-pl)**.

Na **iPhonie/iPadzie** w tej samej sieci Wi-Fi użyj linku `http://<your-Mac's-IP>:8787`, który
wypisał `install.sh`, a potem użyj kodu QR w aplikacji → **Dodaj do ekranu głównego**, aby mieć ją jako przycisk
aplikacji. (Adres IP znajdziesz w menu Apple → Ustawienia systemowe → Wi-Fi → Szczegóły.) Jeśli macOS zapyta o zezwolenie na
połączenia przychodzące, kliknij **Zezwól**.

## Zatrzymywanie

Użyj przycisku **Wyłącz** w Toolkicie, obok Wyloguj. Najpierw prosi o potwierdzenie, bo gdy
Toolkit jest wyłączony, nic nie pilnuje kosiarki — żadnych alertów, żadnego auto-wznawiania, żadnej automatycznej pauzy bezpieczeństwa.

Uruchom go ponownie z aplikacji **Lymow Toolkit** na biurku. Ponowne uruchomienie Maca również go uruchamia;
wyłączenie go przyciskiem nie wyłącza go na stałe.

## Logowanie przez Google lub Apple

Logowanie e-mailem i hasłem po prostu działa. **„Zaloguj się przez Google”** i **„Zaloguj się przez Apple”** potrzebują
przeglądarki, która odbierze odpowiedź logowania, a `install.sh` konfiguruje to za Ciebie:

- Tworzy małą aplikację pomocniczą — **„Lymow Sign-In.app”**, budowaną bezpośrednio na Twoim Macu podczas
  instalacji — która odbiera odpowiedź. Za pierwszym razem przeglądarka poprosi o pozwolenie na otwarcie
  **„Lymow Sign-In”**: zezwól i zaznacz **Zawsze zezwalaj**, aby więcej nie pytała.
  `install.sh` wypisuje `[2b] macOS — Google/Apple sign-in handler registered`.
- Otwieranie pulpitu **z telefonu albo innego komputera** też działa: Toolkit
  zauważa, że nie korzystasz z samego Maca, i pokazuje przeglądarkę logowania bezpośrednio w
  pulpicie.

Więcej szczegółów: **[Pierwsze uruchomienie i logowanie](First-Run-and-Sign-In-pl)**.

## Opcjonalnie: klikalna ikona aplikacji

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Otwórz plik `.dmg` i przeciągnij aplikację do folderu Aplikacje.

## Ciągłe działanie

Od **v1.44.0** Toolkit działa na macOS jako usługa w tle, tak samo jak na Windows i Linux. Uruchamia się
przy starcie systemu, sam się restartuje, jeśli się zatrzyma, i nie potrzebuje otwartego okna Terminala. To ważne,
bo **zaplanowane koszenia i zabezpieczenia działają tylko wtedy, gdy Toolkit jest uruchomiony**.

Przed v1.44.0 działał tylko, dopóki okno Terminala było otwarte, i nie wracał po
ponownym uruchomieniu komputera, więc monitorowanie przestawało działać bez ostrzeżenia. Jeśli masz starszą wersję, aktualizacja to naprawia.

Mac musi pozostać wybudzony, żeby dalej pilnować kosiarki. Jeśli Twój przechodzi w uśpienie, rozważ uruchamianie Toolkita na
zawsze włączonym urządzeniu: Raspberry Pi, serwerze NAS albo w Home Assistant. Zobacz
**[Instalacja z Dockerem](Install-Docker-pl)** i
**[Instalacja aplikacji HA (dodatku)](Install-Home-Assistant-pl)**.

Pamiętaj, że Toolkit nie musi już być w tej samej sieci co kosiarka — wszystko oprócz
bezpłatnej ścieżki kamery przez Wi-Fi działa przez chmurę. Na stronie **[Zakładka Pilot](Remote-Tab-pl)** sprawdzisz, co to
oznacza dla zużycia danych przez kamerę.

## Wymagania

Tylko macOS i połączenie z internetem. Toolkit potrzebuje **Pythona 3.10 lub nowszego** i programu pomocniczego kamery **go2rtc**;
`install.sh` znajdzie je, jeśli je masz, i pobierze, jeśli ich nie masz — nic nie jest instalowane
w całym systemie i nikt nigdy nie każe Ci niczego samodzielnie pobierać.

(Apple dostarcza Pythona 3.9, który jest za stary. Instalator to wykrywa i pobiera obsługiwaną wersję
do własnego folderu, zamiast ruszać Twój system.)

Link do dostępu spoza domu potrzebuje małego programu pomocniczego, pobieranego w ten sam sposób — w tle,
z zapisem tego, co zrobiono, w `vendor/cloudflared/install.log`. Jeśli to pobieranie się nie zakończy,
Toolkit sam go zainstaluje przy następnym uruchomieniu (v1.46.3 i nowsze), więc dostęp spoza domu nigdy
nie wymaga ponownej instalacji. Zobacz **[Dostęp zdalny i Twój telefon](Remote-Access-and-Phone-pl)**.

Wolisz kontener? Pobierz zamiast tego wersję **[Docker](Install-Docker-pl)**.

## Aktualizowanie

Od v1.44.0 Toolkit informuje, gdy jest dostępna nowa wersja, i może ją za Ciebie zainstalować —
karta **Aktualizacje** albo ⚠️ w nagłówku. Aby zaktualizować ręcznie, pobierz nowsze
wydanie `lymow-mac` i ponownie uruchom `sudo bash install.sh`; zachowuje ono Twoje logowanie i kopie zapasowe.
Zobacz **[Aktualizowanie](Updating-pl)**.

## Odinstalowywanie

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Uruchom skrypt z prawdziwego folderu instalacji — `/usr/local/lymow-toolkit`, jeśli instalator się tam
przeniósł. Usuwa on usługę w tle i aplikację na biurku, a także pliki.

Zobacz **[Odinstalowywanie](Uninstalling-pl)**.
