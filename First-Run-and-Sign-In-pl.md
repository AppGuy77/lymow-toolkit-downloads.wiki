🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt) · [🇨🇳 简体中文](First-Run-and-Sign-In-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](First-Run-and-Sign-In-hr) · [🇸🇮 Slovenščina](First-Run-and-Sign-In-sl) · [🇳🇴 Norsk bokmål](First-Run-and-Sign-In-nb) · [🇲🇾 Bahasa Melayu](First-Run-and-Sign-In-ms) · [🇮🇳 தமிழ்](First-Run-and-Sign-In-ta)

# Pierwsze uruchomienie i logowanie

Są **dwa osobne logowania** i mylenie ich to najczęstsze źródło nieporozumień przy pierwszym uruchomieniu:

1. **Hasło do panelu** — wymyślasz je przy pierwszym uruchomieniu. Chroni własną stronę internetową Toolkita,
   bo jest ona dostępna z Twojej sieci.
2. **Twoje konto Lymow** — ten sam e-mail i hasło (albo konto Google lub Apple), których używasz w
   oficjalnej aplikacji Lymow. To dzięki niemu Toolkit widzi Twoją kosiarkę i nią steruje.

## Krok 1 — Otwórz panel

| Gdzie go zainstalowano | Adres |
|---|---|
| Windows | `http://localhost:8787` (albo skrót na pulpicie) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787` albo link wypisany przez `install.sh` |
| Docker | `http://localhost:8787` |
| Home Assistant | **Otwórz interfejs użytkownika** (Open Web UI) na stronie dodatku |

Z telefonu lub innego komputera użyj `http://<that-computer's-IP>:8787` (adres IP tamtego komputera).

*(v2.9)* Jeśli port 8787 jest już zajęty przez inny program, Toolkit bierze następny wolny port (8788, 8789, potem 8792–8799) i
od tej pory go zachowuje; skróty, ikona w zasobniku, kod QR dla telefonu i **Ustawienia → Dostęp z telefonu i powiadomienia** pokazują właściwy
link.

## Krok 2 — Ustaw hasło do panelu

Przy pierwszym uruchomieniu Toolkit prosi o utworzenie hasła. Wybierz **mocne** — to jedyna
rzecz, która stoi między Twoją kosiarką a każdym, kto może dotrzeć pod ten adres, i to ono
chroni też link spoza domu, jeśli włączysz go później.

Potem ta przeglądarka pamięta logowanie; nie musisz ciągle wpisywać hasła.

**Jak jest przechowywane.** Twoje hasło nigdy nie jest zapisywane jako tekst. Przechodzi przez 600 000 rund
PBKDF2-HMAC-SHA256 z losową solą i zachowywany jest tylko wynik — na Twoim własnym komputerze, w pliku,
którego instalator nigdy nie dostarcza. Po aktualizacji ze starszej wersji dotychczasowe hasło nadal działa;
przy następnym logowaniu zostaje automatycznie zabezpieczone na nowo.

**Blokada po błędnym haśle.** Pięć nieudanych prób blokuje to urządzenie na 15 minut, a ekran
logowania odlicza, ile prób Ci zostało. Blokada działa **na urządzenie**, celowo: jeśli ktoś zacznie
zgadywać hasło przez Twój link spoza domu, to on zostanie zablokowany, a Ty nadal zalogujesz się normalnie
z domu. Blokada przetrwa restart Toolkita, więc nie da się jej skasować wyłączeniem i włączeniem.

**Nie pamiętasz?** Użyj *Nie pamiętasz hasła?* na ekranie logowania — zobacz [Rozwiązywanie problemów](Troubleshooting-pl).
Kasuje to hasło do panelu i wylogowuje Toolkit z Twojego konta Lymow, więc obca osoba nie
dostanie się do Twojej kosiarki samym nowym hasłem.

## Krok 3 — Zaloguj się kontem Lymow

Wybierz **region** i zaloguj się. Region musi być tym, w którym utworzono Twoje
konto Lymow:

- **USA Wschód (Ohio) — Ameryki**
- **Europa (Irlandia)**
- **Azja i Pacyfik (Sydney)**
- **Azja i Pacyfik (Hongkong)**
- **Azja i Pacyfik (Singapur)**

> **Kosiarka się nie pokazuje?** W dziewięciu przypadkach na dziesięć to zły region. Użyj **Wyloguj** →
> **Wyloguj z tego urządzenia** w nagłówku i zaloguj się ponownie, wybierając inny.

### E-mail i hasło

Działa wszędzie bez dodatkowych kroków. Najprostsza opcja, zwłaszcza na serwerze bez monitora.

### Zaloguj się przez Google

Obsługiwane w Windows, macOS, Linux, Docker i dodatku Home Assistant. To, jak logowanie się kończy,
zależy od tego, gdzie siedzisz:

- **Przy komputerze, na którym działa Toolkit** — otwiera się okno logowania, wybierasz konto Google
  i logowanie kończy się samo. Okno może **zamknąć się samo** w chwili, gdy Google
  odda sterowanie; to normalne. Wróć do karty Toolkita — logowanie jest gotowe.
- **Gdy oglądasz z telefonu lub innego komputera** — przeglądarka logowania działa **na komputerze
  z Toolkitem** i jest przesyłana strumieniowo do panelu. Spodziewaj się dwóch rzeczy:
  - **Menedżer haseł w telefonie nie wypełni pól automatycznie**, bo przeglądarka nie działa na Twoim
    telefonie. Miej pod ręką hasło Google, żeby wpisać je raz.
  - Wszystko inne kończy się samo — nic nie trzeba kopiować ani wklejać.

### Zaloguj się przez Apple *(v2.5)*

Dla kont aplikacji Lymow, które są kontami Apple. Działa wszędzie tam, gdzie logowanie przez Google — Windows,
macOS, Linux, Docker i dodatek Home Assistant — i kończy się tak samo:

- **Przy komputerze, na którym działa Toolkit** — strona logowania Apple otwiera się w Twojej własnej przeglądarce. Wpisz
  e-mail i hasło konta Apple, a potem 6-cyfrowy kod, który Apple pokaże na Twoim iPhonie, iPadzie lub
  Macu. Dostępna jest tu też opcja Apple **Zaloguj się przez iPhone'a**.
- **Gdy oglądasz z telefonu lub innego komputera** — strona logowania działa **na komputerze
  z Toolkitem** i jest przesyłana strumieniowo do panelu. Zaloguj się e-mailem i hasłem konta Apple
  oraz 6-cyfrowym kodem; **opcja Zaloguj się przez iPhone'a nie jest tam dostępna**, bo wymaga, żeby
  przeglądarka działała na urządzeniu obok Twojego iPhone'a, a ta nie działa. Menedżer haseł w telefonie
  też nie wypełni pól — miej hasło pod ręką, żeby wpisać je raz.

### Nie wylogowuj mnie *(v1.49)*

Twoje logowanie do Lymow ma ważność ustaloną przez chmurę Lymow — około miesiąca — i nic w
Toolkicie nie może jej przedłużyć. Gdy wygaśnie, Toolkit pokazuje **„Twój token wygasł, zaloguj się
ponownie.”** i znowu ten ekran, z już wypełnionym adresem e-mail i regionem. Twoja kosiarka,
jej mapa, strefy i wszystkie ustawienia pozostają nietknięte, a zapisany link spoza domu nadal
działa, więc możesz zalogować się z dowolnego miejsca.

Żeby to się w ogóle nie zdarzało, zaznacz **Nie wylogowuj mnie** przed zalogowaniem. Toolkit będzie
wtedy od tej pory sam logował się ponownie. Do tego zapisuje Twoje hasło Lymow na tym komputerze, więc najpierw prosi
o potwierdzenie i mówi, co je tam chroni:

- **Windows i macOS** przekazują je do wbudowanej ochrony systemu operacyjnego.
- **Wszystko inne, w tym każde Raspberry Pi**, wiąże je ze sprzętem tego komputera — skopiowana
  karta SD, skopiowany folder czy kopia zapasowa niczego nie otworzą na innym komputerze.

Domyślnie jest wyłączone. Odznacz to przy następnym logowaniu albo użyj **Wyloguj** → **Wyloguj z tego urządzenia**, żeby usunąć zapisane
hasło. **Konta Google i Apple nie mogą z tego korzystać** — nie ma hasła do zapisania, więc Google i
Apple pytają ponownie mniej więcej raz w miesiącu.

Wszystko, co może odczytać osoba z pełnym dostępem do tego komputera, może ona odczytać, gdy program działa; dotyczy
to każdej aplikacji, która sama się loguje, także oficjalnej aplikacji Lymow. To zabezpieczenie sprawia, że kopia
Twoich plików jest bezużyteczna gdzie indziej.

Szczegóły dla poszczególnych platform są w każdym przewodniku instalacji: **[Windows](Install-Windows-pl)** ·
**[macOS](Install-macOS-pl)** · **[Linux](Install-Linux-pl)** · **[Docker](Install-Docker-pl)** ·
**[Home Assistant](Install-Home-Assistant-pl)**.

## Krok 4 — Wybierz kosiarkę

Jeśli na Twoim koncie jest tylko **jedna** kosiarka, Toolkit łączy się z nią automatycznie. Gdy jest ich więcej,
wybierz ją w nagłówku — a następnym razem Toolkit otworzy się na **ostatnio używanej kosiarce**.

> **Bezpieczeństwo przy wielu kosiarkach:** gdy przełączasz kosiarki, Toolkit pokazuje *„Wczytywanie bieżącej mapy
> tej kosiarki…”*, dopóki nie dotrze własna mapa na żywo tej kosiarki. To celowe — dzięki temu
> nie da się wysłać polecenia na podstawie mapy niewłaściwej kosiarki, przez co robot mógłby stracić
> orientację w swojej pozycji.

## Krok 5 — Daj mu się rozgrzać

**Kalendarz** i mapa **Świeżość** odczytują Twoją *prawdziwą* historię koszenia z chmury Lymow, strona
po stronie, plus szczegóły każdego koszenia. Toolkit zaczyna przygotowywać oba w chwili, gdy
się połączysz, więc zwykle są gotowe, zanim je otworzysz — ale przy pierwszym otwarciu albo przy
wolnym połączeniu spodziewaj się krótkiego wskaźnika ładowania. Potem dane są w pamięci podręcznej, a pozostawienie
Toolkita włączonego utrzymuje je na bieżąco.

## Krok 6 — Przygotuj go do codziennego użytku

Rozsądna pierwsza konfiguracja:

1. **[Ustawienia](Settings-Tab-pl)** → ustaw jednostki (imperialne/metryczne), potem **Strefa czasowa** (osobna
   sekcja) — ustaw strefę, w której jest **kosiarka**. Od niej zależy każda godzina, którą Toolkit pokazuje, i
   każda, według której działa: dzienniki, kalendarz koszenia, harmonogramy, nocne światła i automatyczne aktualizacje.
2. **[Ustawienia](Settings-Tab-pl)** → włącz te **[zabezpieczenia](Safety-Guards-and-Auto-Recovery-pl)**,
   które chcesz. Dla tej funkcji większość ludzi instaluje Toolkit.
3. **[Przegląd](Overview-Tab-pl)** → otwórz **Ustawienia koszenia** i sprawdź swoje
   **[ustawienia koszenia](Cutting-Settings-Explained-pl)**.
4. **[Kalendarz](Calendar-and-Scheduling-pl)** → ustaw harmonogram.
5. **[Dostęp zdalny i Twój telefon](Remote-Access-and-Phone-pl)** → zeskanuj kod QR i dodaj Toolkit do
   ekranu głównego.

## Jedyna zasada do zapamiętania

**Toolkit działa tylko wtedy, gdy jest uruchomiony.** Harmonogramy, automatyczne wstrzymanie przez zabezpieczenia i odzyskiwanie
po błędach, mapy cieplne i zapisywanie historii odbywają się na *Twoim komputerze*, a nie w kosiarce.
Karta przeglądarki **nie** musi być otwarta — ale program musi działać. W
Windows i Linux instalatory ustawiają go jako stale działającą usługę w tle; w macOS
zostawiasz uruchomione `./lymow`; w Dockerze i Home Assistant zajmuje się tym kontener.

## Coś nie działa?

**[Rozwiązywanie problemów](Troubleshooting-pl)** opisuje brak dostępu do strony, zły region, brak kosiarki
na liście oraz komunikat „inna aplikacja używa tego konta”.


## Uwierzytelnianie dwuskładnikowe przy pierwszym uruchomieniu

Ekran **Utwórz hasło aplikacji** ma przełącznik **Włącz uwierzytelnianie dwuskładnikowe** (v1.51.0). Włącz go, a konfiguracja kodu QR dla Twojej aplikacji uwierzytelniającej uruchomi się zaraz po ustawieniu hasła — pełny przewodnik, razem z kodami odzyskiwania, znajdziesz w **[Uwierzytelnianie dwuskładnikowe](Two-Factor-Authentication-pl)**.
