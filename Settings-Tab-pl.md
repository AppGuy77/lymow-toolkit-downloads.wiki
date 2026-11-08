🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt) · [🇨🇳 简体中文](Settings-Tab-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Settings-Tab-hr) · [🇸🇮 Slovenščina](Settings-Tab-sl) · [🇳🇴 Norsk bokmål](Settings-Tab-nb) · [🇲🇾 Bahasa Melayu](Settings-Tab-ms) · [🇮🇳 தமிழ்](Settings-Tab-ta)

# ⚙️ Zakładka Ustawienia

Wszystko, co konfigurujesz. Przy każdej kontrolce jest dymek **?**, który prostym językiem
wyjaśnia, co dokładnie robi — jeśli wartość da się zmienić, ma pomoc.

> **Ustawienia działają od razu, gdy je zmieniasz**, więc podgląd mapy aktualizuje się podczas przeciągania. Dzięki temu
> nie musisz szukać przycisku Zapisz — ale to też znaczy, że samo otwarcie okna, żeby się rozejrzeć, mogłoby
> coś zmienić. Dlatego każde okno ustawień ma przycisk **Anuluj**, który przywraca wszystko dokładnie
> do stanu sprzed otwarcia, łącznie z kolorami mapy i przełącznikami nakładek. **Gotowe** zachowuje Twoje zmiany.

Od **v1.44.0** Ustawienia są podzielone na **sekcje po lewej stronie** zamiast jednej długiej strony —
kliknij sekcję, aby od razu do niej przejść. Na telefonie sekcje zmieniają się w rząd przycisków-chipów u
góry. Toolkit pamięta ostatnio otwartą sekcję.

## 🚜 Kopiuj ustawienia do innych kosiarek 🧰

Kopiuje ustawienia Toolkita tej kosiarki do **jednej innej kosiarki albo do wszystkich naraz** — gdy kilka
maszyn pracuje na tej samej mapie: konfigurujesz jedną i kopiujesz ustawienia, zamiast powtarzać całą pracę.

Zaznacz, co ma zostać przeniesione:

| | |
|---|---|
| **Ustawienia stref i koszenia** | limity precyzji dla stref, tryby zabezpieczenia łącza i ustawienia koszenia (wysokość, prędkość koszenia, noże, wzór, rozstaw, obwód), a także Twoje globalne ustawienia koszenia |
| **Bezpieczeństwo, zabezpieczenia, pasy map cieplnych i świeżość** | cały panel Ostrzeżenia i błędy (łącznie z anulowaniem koszeń, których Toolkit nie uruchomił), a także progi pasów map cieplnych i progi dni świeżości — wyszarzone, gdy włączone jest **Te same ustawienia dla wszystkich kosiarek**, bo wtedy każda kosiarka i tak ma te same |
| **Ustawienia przejazdu kanałem** | tryb przeszkód, wysokość tarczy w kanale, podnoszenie kół |
| **Dopasowanie zdjęć satelitarnych** | przesunięcie zdjęć ustawione przez przeciągnięcie na miejsce |

**Sprawdź, co zostanie skopiowane** pokazuje plan, zanim go zatwierdzisz. Do żadnej kosiarki nic nie jest wysyłane — kosiarka,
która nie jest połączona, pobierze ustawienia przy następnym połączeniu. Stacja, link zdalny, logowanie,
historia koszenia i pokrycie nigdy nie są kopiowane, podobnie jak zapisane mapy cieplne i zamalowane obszary koszenia: to
wartości, które każda maszyna faktycznie zmierzyła.

Ustawienia stref są dopasowywane według stref, więc kosiarki muszą być na tej samej mapie.

## 🩹 Ostrzeżenia i błędy 🧰

Najważniejsza sekcja i powód, dla którego wiele osób instaluje Toolkit. W tle obserwuje stan kosiarki
*oraz* jej kody błędów i sama reaguje — kasuje usterki, wstrzymuje koszenie
przy słabym GPS, wznawia je, gdy sytuacja wraca do normy. Nigdy nie zmienia tego, co kosiarka *wykrywa*; decyduje,
co dzieje się dalej.

*(v1.46)* **Każda usterka ma własny przełącznik i własną liczbę prób ponownego uruchomienia**, pogrupowane według
części maszyny, z której pochodzi. Otwórz kategorię, aby zobaczyć, co oznacza każda usterka, i wybrać, co
Toolkit ma z nią zrobić. Usterka **wyłączona** nie jest ignorowana — kosiarka nadal się zatrzymuje, a Ty
nadal dostajesz alert; po prostu nikt nie uruchamia jej za Ciebie ponownie.

**Niektóre usterki zawsze wymagają Ciebie** — podniesienie, przechylenie, niebezpieczny spadek, wyjazd poza granice. Toolkit nie wysyła
kosiarce absolutnie nic, dopóki taka usterka jest aktywna.

Działa to tylko wtedy, gdy Toolkit jest uruchomiony — dlatego tak ważna jest stale działająca usługa.

Tutaj znajduje się też **🛟 Podnieś tarczę, aby się uwolnić** — przy zablokowanych nożach, utknięciu kosiarki lub poślizgu
kół podnosi tarczę, wznawia koszenie i po udanym przejeździe wraca do Twojej wysokości, z limitem prób.

Tutaj jest też **🏠 Kosiarka wraca do stacji przy błędzie**. To ustawienie **samej kosiarki** —
to samo, które ma oficjalna aplikacja Lymow — pokazywane i ustawiane tutaj, żeby obie aplikacje zawsze się zgadzały. W praktyce
ma pierwszeństwo przed auto-wznawianiem: kosiarka rusza do stacji w ciągu kilku sekund od błędu, na długo przed upływem
czasu oczekiwania auto-wznawiania. Wyłącz je, jeśli wolisz, żeby Toolkit uruchamiał zatrzymaną kosiarkę ponownie tam, gdzie stoi.

**🚫 Anuluj koszenia, których Toolkit nie uruchomił** *(v2.8.1, domyślnie wyłączone)* w ciągu kilku sekund kończy nowe koszenie uruchomione ręcznie
z oficjalnej aplikacji, przyciskiem na kosiarce albo przez inny Toolkit, a **Po anulowaniu**
wysyła kosiarkę do stacji albo zostawia ją tam, gdzie się zatrzymała. Koszenie uruchomione przez ten Toolkit, wznowienie po ładowaniu
oraz koszenie uruchomione przez harmonogram utworzony w oficjalnej aplikacji nigdy nie są anulowane.

**⚙️ Te same ustawienia dla wszystkich kosiarek** *(v2.8.1)* znajduje się na górze tego panelu, gdy Twoje konto ma więcej niż jedną
kosiarkę. **Wł.:** jeden zestaw Ostrzeżeń i błędów dla każdej kosiarki — obsługa usterek, auto-wznawianie, ratunek przez podniesienie tarczy, anulowanie
koszeń, których Toolkit nie uruchomił, własny powrót kosiarki do stacji przy błędzie, zabezpieczenia RTK i łącza oraz mapy cieplne
(zakładka Mapa ⚙️), dzienniki próbek RTK i ładowania, Zapisuj zdarzenia oraz dni świeżości — łącznie z kosiarką dodaną później.
Włączenie najpierw prosi o potwierdzenie, a każda kosiarka przejmuje ustawienia kosiarki widocznej na ekranie. **Wył.:** każda kosiarka
ma własne; kosiarki są pokazane jako lista — stuknij te, które zmieniasz, a **Zapisz** zastosuje to, co widać, do
każdej z nich (panel informuje, gdy wybrane kosiarki mają różne ustawienia). Każdy zapis podaje kosiarki, których
dotyczył, a dziennik zdarzeń każdej kosiarki go odnotowuje. To ustawienia tego Toolkita: inna instalacja (dodatek Home
Assistant, inny komputer) ma własne.

👉 Wszystkie szczegóły, każda opcja i to, czego celowo nie robi:
**[Zabezpieczenia i automatyczne odzyskiwanie](Safety-Guards-and-Auto-Recovery-pl)**

## 💾 Mapy — kopia zapasowa i przywracanie ✅

Zrób kopię zapasową bieżącej mapy, **nazwij** kopie, **przywróć** zapisaną mapę i **kopiuj mapę
między dwiema kosiarkami**, które korzystają z tej samej bazy RTK (pokaż kopie drugiej kosiarki i przywróć jedną z nich). Kopie zapasowe to punkty przywracania w chmurze, więc możesz
przywrócić je na tej samej kosiarce albo na innej, którą masz.

👉 **[Mapy, strefy i kopie zapasowe](Maps-Zones-and-Backups-pl)**

## 💾 Ustawienia — kopia zapasowa i przywracanie 🧰 *(v2.14.0)*

Przenieś Toolkit na inny komputer lub platformę (Windows, Mac, Linux, Docker albo dodatek Home Assistant) bez
ponownej konfiguracji.

- **Pobierz ustawienia** zapisuje jeden plik ze wszystkimi Twoimi ustawieniami — preferencjami, Ostrzeżeniami i błędami, harmonogramami,
  ustawieniami koszenia dla stref, przesunięciem kąta koszenia, ustawieniami kanałów, lokalizacjami, nazwami baz RTK, dopasowaniem
  zdjęć satelitarnych i wyborami dla Home Assistant — a także tym, co pokazuje mapa: zamalowanymi obszarami koszenia, zapisem świeżości oraz
  mapami cieplnymi RTK i łącza. Twojego logowania, haseł i tokenów nigdy w nim nie ma.
- W nowym Toolkicie **zaloguj się tą samą metodą co wcześniej** (e-mail, Google lub Apple — Twój adres zewnętrzny idzie za
  Twoim kontem), a potem użyj **Przywróć z pliku**. Toolkit pokazuje, co plik zmieni i czy jego kosiarki są na
  tym koncie, zachowuje kopię Twoich bieżących ustawień, zapisuje ustawienia z pliku i potem sprawdza każdą wartość.
- **Ustawienia sprzed przywracania** pobiera tę kopię, więc przywracanie można cofnąć, przywracając ją.
- Przywracanie czeka, gdy kosiarka kosi albo trwa koszenie w wielu przejazdach lub na wielu mapach.
- Najpierw wyłącz stary Toolkit: dwa Toolkity na jednym koncie rywalizują o adres zewnętrzny.

## 🛰 Wiele RTK 🧰 *(v2.7.1)*

Dla ogrodu z **więcej niż jedną stacją bazową RTK**. Nazwij każdą bazę i przypisz każdą zapisaną mapę do
bazy, przy której została zmierzona, aby przywrócenie mapy powiązało właściwą bazę, zanim kosiarka zacznie kosić, a jej
pozycja i mapy cieplne się zgadzały — zawsze tylko wtedy, gdy kosiarka stoi w stacji *(v2.8.0)*. Każda baza ma też
własne dopasowanie zdjęć satelitarnych: naciśnij **Dopasuj zdjęcia** dla każdej bazy raz na każdego dostawcę zdjęć
*(v2.8.0)*. Ogród z jedną bazą nigdy tego nie potrzebuje.

👉 **[Mapy cieplne RTK i łącza](RTK-and-Link-Heat-Maps-pl)**

## 📷 Kamera — poziomy sygnału 🧰

Gdy kamera na żywo traci obraz, sama łączy się ponownie, a tryb Auto sam przełącza się między WiFi a 4G.
Poziomy, które sterują jednym i drugim, ustawiasz tutaj, **dla każdej kosiarki osobno**, a są zapisywane w samym
Toolkicie, więc każda przeglądarka i każde urządzenie, z którego się logujesz, używa tych samych poziomów, a aktualizacja
ich nie zmienia. Wartości domyślne to dokładnie to, co Toolkit robił, zanim pojawiły się te ustawienia.

- **Tylko WiFi — połącz ponownie, gdy sygnał WiFi wynosi co najmniej** (domyślnie -70 dBm). Obniż go w stronę
  -95 dBm, jeśli Twoja kosiarka pracuje przy słabym sygnale w części ogrodu, a kamera nigdy nie wracała tam
  sama.
- **Czekaj na minimalny sygnał 4G przed każdą ponowną próbą 4G** (domyślnie wyłączone: utracony obraz przez 4G jest ponawiany
  co 5 sekund). Włącz, aby każda ponowna próba czekała na poziom 4G ustawiony na suwaku, który się wtedy pojawi.
- **Auto — przełącz z WiFi na 4G przy**: **Pominięte klatki** (domyślnie 5 na sekundę względem normalnej
  liczby klatek danego obrazu) albo **Sygnał WiFi (dBm)**. Każdy wybór ma własny suwak. Obraz poniżej 3 klatek na
  sekundę zawsze jest powodem do przełączenia.
- **Auto — wróć do WiFi, gdy sygnał WiFi wynosi co najmniej** (domyślnie -70 dBm). Zawsze jest co
  najmniej 5 dBm powyżej poziomu przełączenia, więc Auto nie może przeskakiwać tam i z powrotem; Toolkit informuje, gdy
  przesuwa jeden z poziomów, aby zachować ten odstęp.

Linia na żywo nad suwakami pokazuje bieżący sygnał WiFi i 4G kosiarki, a gdy działa obraz Auto przez WiFi,
też jego liczbę klatek i pominięte klatki, więc wybierasz poziom, mając przed sobą prawdziwą
wartość. **Przywróć domyślne** przywraca jednej kosiarce zachowanie sprzed wersji 2.1.5. dBm to siła sygnału: im bliżej
0, tym silniejszy; -65 dBm to silny, -95 dBm bardzo słaby.

## 🌍 Konto ✅

Zaloguj się z **dowolnego regionu** — **USA Wschód (Ohio) — Ameryki**, **Europa (Irlandia)**, **Azja i Pacyfik (Sydney)**, **Azja i Pacyfik (Hongkong)**, **Azja i Pacyfik (Singapur)** — a w nagłówku jest przycisk **Wyloguj**:
**Wyloguj z tego urządzenia**, aby zmienić region lub konto, albo **Wyloguj ze wszystkich urządzeń**
*(v2.8.0)*, aby od razu zakończyć każdą sesję na Twoim koncie Lymow — oficjalną aplikację na każdym telefonie, każdy
Toolkit i każdy dodatek Home Assistant. Wszędzie trzeba potem zalogować się ponownie Twoim hasłem. Jeśli Twojej kosiarki nie ma na liście,
prawie zawsze przyczyną jest region. Zobacz **[Pierwsze uruchomienie i logowanie](First-Run-and-Sign-In-pl)**.

## 💡 Światła 🧰

Sekcja **Światła** (przed v2.7.2 nazywała się *Światła nocne*) steruje dwoma osobnymi światłami
kosiarki: **reflektorem**, z którym jeździ nocą, oraz czerwonymi/zielonymi **diodami LED** na korpusie.

### 🌙 Jedź nocą ze światłami

To własny **Tryb reflektora** kosiarki (to samo ustawienie co w aplikacji Lymow), ustawiany stąd.
Toolkit zapisuje okno czasowe **w kosiarce**, sprawdza, czy kosiarka je przyjęła, a potem kosiarka
sama je realizuje — niezależnie od tego, czy Toolkit jest otwarty. *(v2.7)*

Wybierz **Tryb**:

- **Stałe godziny** — ustawione przez Ciebie Od i Do.
- **Od zachodu do wschodu** — obliczane codziennie na podstawie pozycji samej kosiarki (początku jej mapy lub
  ostatniego pomiaru GPS), bo kosiarka nie ma czujnika światła dziennego. **Margines** dodaje minuty ciemności z
  każdej strony: okno otwiera się tyle minut przed zachodem słońca i zamyka tyle minut po
  wschodzie (20–30 obejmuje zmierzch i świt). Panel pokazuje dzisiejszy obliczony zachód, wschód i okno.

W obu przypadkach światła włączają się **tylko wtedy, gdy kosiarka faktycznie kosi lub jedzie** w
oknie czasowym — nigdy, gdy czeka, ładuje się albo stoi w stacji. **Jazda z powrotem do stacji liczy się jako
jazda**: kosiarka świeci przez całą drogę do domu, bo właśnie wtedy musi widzieć
kod QR stacji, a światło gaśnie, gdy dojedzie.

Kosiarka przechowuje okno według zegara UTC; Toolkit przelicza je z **strefy czasowej** Toolkita
(następna sekcja) w dniu zapisu i zapisuje ponownie, gdy zmienia je czas letni. Linia
**Zapisane na kosiarce** pod harmonogramem pokazuje, co kosiarka faktycznie przechowuje, w Twoim czasie, i
informuje, gdy zapis nie został potwierdzony. Wyłączenie harmonogramu usuwa tylko okno zapisane przez
Toolkit; okno ustawione w aplikacji Lymow pozostaje nietknięte.

Zaznacz **Uwzględnij diody LED**, aby diody na korpusie (poniżej) świeciły w tych samych godzinach świateł nocnych,
gdy kosiarka pracuje — robi to Toolkit, więc musi być uruchomiony.

**Ręczne** stuknięcie reflektora przełącza go od razu, w widoku kamery albo w **[Przeglądzie](Overview-Tab-pl)**.

### 💡 Diody LED *(v2.7.3)*

Czerwone i zielone **diody stanu na korpusie** kosiarki — w aplikacji Lymow nazywane **Vehicle LED**. Przełącznik
je **włącza lub wyłącza** i zawsze pokazuje stan zgłaszany przez samą kosiarkę, więc zmiana
tutaj jest widoczna również w oficjalnej aplikacji. Wył. — pozostają ciemne; Wł. — świecą. Użyj **Uwzględnij diody
LED** w *Jedź nocą ze światłami* (powyżej), jeśli chcesz, żeby świeciły tylko w godzinach świateł nocnych. W
**Trybie floty** wybierz kosiarkę w selektorze sekcji — diody LED każdej kosiarki są jej własne.

## 🕐 Strefa czasowa 🧰

**Ustaw ją na początku — ma wpływ na znacznie więcej, niż się wydaje.** Jedna strefa decyduje o każdej godzinie,
którą Toolkit Ci *pokazuje*, i o każdej godzinie, w której *działa*:

- znaczniki czasu w dzienniku i zdarzeniach
- **[kalendarz koszenia](Calendar-and-Scheduling-pl)** — łącznie z tym, na który dzień przypada każde koszenie
- godziny uruchamiania Twoich **harmonogramów**
- okno Od/Do świateł nocnych opisane powyżej
- godzinę instalacji automatycznych **[aktualizacji](Updating-pl)**

Ustaw strefę, w której jest Twoja **kosiarka**. To nie zawsze strefa telefonu czy komputera,
na którym akurat oglądasz Toolkit, i nie jest to strefa maszyny, na której działa —
NAS lub serwer bardzo często ma ustawione UTC.

### Zegary kosiarek *(v2.14.9)* ✅

Pod wyborem strefy **Zegary kosiarek** wyświetla każdą połączoną kosiarkę z jej oprogramowaniem i strefą czasową, której używa dla
własnych harmonogramów, świateł nocnych i godzin Doładuj i wznów. To **jedno ustawienie wspólne z oficjalną aplikacją Lymow**:
wybierz strefę tutaj (albo nadaj Lokalizacji kosiarki własną strefę), a Toolkit zapisze ją w kosiarce, więc aplikacja ją
pokaże; ustaw strefę w aplikacji, a kosiarka ją przyjmie, więc Toolkit ją pokaże i będzie jej używał. **Ustaw teraz** od razu zapisuje
wybraną tu strefę. Oprogramowanie kosiarki **v2.1.51.2 i nowsze** przechowuje strefę po nazwie i samo uwzględnia czas letni;
starsze oprogramowanie przechowuje stałe przesunięcie względem UTC, które Toolkit koryguje przy każdej zmianie czasu. Harmonogramy utworzone
w oficjalnej aplikacji są pokazywane w [Kalendarzu](Calendar-and-Scheduling-pl) o godzinie, o której kosiarka faktycznie je wykonuje.

**Uwzględnij czas letni** — zostaw to **włączone**, a zegar zmienia się z porami roku tak,
jak w Twoim regionie, więc 20:00 pozostaje 20:00 latem i zimą. **Wyłącz**, a
Toolkit trzyma jedno stałe przesunięcie względem UTC przez cały rok: Nowy Jork zostaje na UTC−05:00 nawet w lipcu.
Panel pokazuje bieżące przesunięcie i ostrzega, gdy stałe przesunięcie rozjechało się o godzinę
z zegarami w Twoim regionie.

## 🔋 Doładuj i wznów ✅

Dwa przełączniki, oba to prawdziwe ustawienia kosiarki — oficjalna aplikacja też widzi każdą zmianę. Kosiarka stosuje godziny Nie przeszkadzać
niezależnie od tego, czy Automatyczne Doładuj i wznów jest włączone czy wyłączone (oficjalna aplikacja robi to samo), więc każdy przełącznik jest niezależny
*(v2.12.1)*.

- **Automatyczne Doładuj i wznów** (przełącznik) — przełącznik Doładuj i wznów z oficjalnej aplikacji. Wł.: kosiarka wraca do stacji na ładowanie przy
  Twoim poziomie powrotu i wyjeżdża dokończyć koszenie, gdy osiągnie Twój poziom wznowienia, w godzinach Nie przeszkadzać.
  Wył.: kosi, aż bateria będzie niska, i zostaje w stacji, a Toolkit też nigdy nie wysyła jej z powrotem.
- **Nie przeszkadzać** (przełącznik) — Nie przeszkadzać z oficjalnej aplikacji. Wł.: koszenia mogą zaczynać się tylko między **Godziną rozpoczęcia** a
  **Godziną zakończenia** (w Twoim czasie lokalnym; aplikacja pokazuje te same godziny odwrotnie) — poza nimi nie rusza żadne koszenie,
  ani z Toolkita, ani z jego harmonogramów, ani z oficjalnej aplikacji, a kosiarka wyjeżdża po ładowaniu tylko w tych godzinach.
  Godziny mogą przechodzić przez północ (06:00 do 23:00 zostawia ciszę w godzinach 23:00–06:00). Wył.: koszenia mogą zaczynać się o każdej porze — Toolkit
  zapisuje w kosiarce te same Godzinę rozpoczęcia i Godzinę zakończenia, które oficjalna aplikacja zapisuje przy wyłączonym Nie przeszkadzać.
- **Powrót do stacji przy** / **Wznów po naładowaniu do** — 5–95% w krokach co 5%; wznowienie jest zawsze powyżej powrotu.
- **Godziny** *(v2.12.0)* — **Stałe godziny** = Godzina rozpoczęcia i Godzina zakończenia tak, jak je ustawisz. **Słońce i rosa (automatycznie)** =
  Toolkit codziennie wylicza godziny na podstawie pozycji kosiarki i zapisuje je w kosiarce, więc obowiązują także przy
  zamkniętym Toolkicie. **Rozpocznij koszenie**: ustalona liczba **Minuty po wschodzie słońca** albo **Gdy rosa wyschła (prognoza pogody)**.
  **Zatrzymaj koszenie**: **O zachodzie słońca** (minus **Minuty przed zachodem słońca**) albo **Gdy pojawia się rosa (prognoza pogody)**
  — co w suchy wieczór może być długo po zmroku. Wybór prognozy najpierw prosi o zgodę na udostępnianie
  **obszaru** kosiarki (jej pozycji zaokrąglonej do ok. 11 km, nigdy dokładnego miejsca) bezpłatnemu serwisowi pogodowemu
  Open-Meteo; prognoza jest pobierana dopiero po wyrażeniu zgody, co 3 godziny i codziennie, a **Przestań udostępniać** to kończy. Jeśli
  danego dnia prognozy nie da się pobrać, godziny wyznacza wschód słońca + Twoje minuty oraz zachód słońca, a linia stanu to zaznacza.
  Linia stanu pokazuje dzisiejsze godziny, wschód i zachód słońca, kiedy rosa wysycha i kiedy się pojawia oraz czy kosiarka
  je potwierdziła.

Panel pokazuje to, co zgłasza sama kosiarka. **Zapisz** czeka, aż kosiarka zgłosi swoje bieżące ustawienie,
wysyła całe ustawienie, a potem informuje, czy kosiarka je potwierdziła. Toolkit trzyma się tych samych godzin, gdy
wysyła kosiarkę z powrotem po ładowaniu. Jeśli godziny w aplikacji Lymow kiedyś wyglądają na wyszarzone, ustaw je jeszcze raz.

## 🌐 Język 🧰

**Pokaż Toolkit w języku** — do wyboru jeden z 24 języków: angielski (USA), angielski (Wielka Brytania), niderlandzki, niemiecki, francuski,
hiszpański, duński, fiński, szwedzki, czeski, słowacki, węgierski, estoński, łotewski, litewski, włoski,
portugalski, chiński uproszczony, polski, chorwacki, słoweński, norweski, malajski i tamilski. Każda zakładka, dymek pomocy, komunikat i linki do wiki idą za tym wyborem, a daty i godziny są
zapisywane tak, jak zapisuje się je w Twoim języku.

Wybór jest **zapisywany na serwerze**, więc obowiązuje w całej instalacji — każda
przeglądarka, telefon i panel Home Assistant, który otwiera Toolkit, pokazuje ten sam język. Możesz
też wybrać go na ekranie logowania, zanim się zalogujesz. Zmiana przeładowuje stronę.

Tłumaczenia sprawdzają właściciele kosiarek ze społeczności. Jeśli jakieś sformułowanie brzmi źle, użyj **Zaproponuj
lepsze sformułowanie** w panelu Język — otwiera wstępnie wypełnione zgłoszenie z danym tekstem.

## 📏 Jednostki ✅

**Imperialne lub metryczne** dla wszystkiego, co jest wyświetlane — precyzja w jardach lub metrach, powierzchnia, wysokość
koszenia i tak dalej.

## ⚙️ Opcje koszenia ✅

Prawdziwe ustawienia kosiarki; każde pokazuje, **na co Twoja kosiarka jest obecnie ustawiona**, więc możesz
porównać je z oficjalną aplikacją.

| Ustawienie | Co robi |
|---|---|
| **Koszenie w deszczu** | Czy kosiarka kosi w deszczu. Gdy jest wyłączone i wykryty zostanie deszcz, kosiarka wraca do stacji, a Ty dostajesz powiadomienie — a harmonogram, który uruchomi się podczas deszczu, nie rozpocznie koszenia. |
| **Hamulec podczas ładowania** | Hamulec postojowy w stacji: **Wł.** blokuje koła kosiarki podczas ładowania, żeby nie mogła się stoczyć ani zostać zepchnięta ze styków ładowania. **Wył.** zostawia je wolne. *(Przed v1.48.1 nazywało się „Blokada ładowania”.)* |
| **Trasa powrotu do stacji** | Droga do domu. **Trasa bezpośrednia** jedzie prosto z powrotem przez trawnik; **Wzdłuż obwodu** jedzie zamiast tego wzdłuż krawędzi strefy — dłużej, ale trzyma się granicy. *(Nowość w v1.48.1.)* |
| **Ignoruj chwasty i sadzonki podczas przejazdu** | Przełącznik z oficjalnej aplikacji *(v2.12.0)*: przy Omijaniu przeszkód ustawionym na Inteligentny **Wł.** pozwala kosiarce przejeżdżać po chwastach i sadzonkach, gdy jedzie z wyłączonymi nożami (do innej strefy albo z powrotem do stacji), zamiast je omijać; **Wył.** je omija. Zapisywane w kosiarce; dostępne tylko, gdy Omijanie przeszkód jest ustawione na Inteligentny, a do zmiany kosiarka musi być bezczynna. |

Wszystkie cztery są zapisywane **w kosiarce**, więc działają także przy koszeniach z harmonogramu i koszeniach uruchomionych z
oficjalnej aplikacji. Gdy zmienisz jedno z nich, Toolkit odczytuje je z powrotem z kosiarki i zgłasza
zapis dopiero wtedy, gdy kosiarka go potwierdzi.

> **Naprawione w v1.48.1:** każde z tych ustawień, którego wartość to „zero” — **Koszenie w deszczu → Wył.**,
> **Hamulec podczas ładowania** i **Wzdłuż obwodu** — było gubione w drodze do kosiarki, która
> zostawała wtedy przy tym, co już miała. Wybranie ich pozornie działało, a niczego nie zmieniało. Teraz są
> stosowane prawidłowo.

Listy rozwijane nie pokazują już „Wybierz…” — każda startuje od prawdziwego ustawienia Twojej kosiarki. Dopóki kosiarka
nie zgłosi ustawienia, kontrolka czeka, zamiast pokazywać wartość, której kosiarka nie potwierdziła.

## 📱 Dostęp z telefonu i powiadomienia 🧰

Bezpłatny, bezpieczny link do Toolkita z dowolnego miejsca — **bez zakładania konta, bez konfiguracji
routera, bez przekierowania portów** — oraz **kod QR**, aby dodać go do ekranu głównego telefonu jak
aplikację.

Adres jest **stały**: pozostaje taki sam po ponownym uruchomieniu kosiarki lub Toolkita, a
zanim pojawi się kod QR, jest **sprawdzane, czy faktycznie działa**, więc nigdy nie zeskanujesz martwego linku.

👉 **[Dostęp zdalny i Twój telefon](Remote-Access-and-Phone-pl)** — w tym co to oznacza dla
bezpieczeństwa i jak to wyłączyć.

**Powiadomienia push** są w tej samej sekcji: powiadomienia na ekranie blokady bez aplikacji i bez Home
Assistant, przez przeglądarkę samego telefonu, bezpłatnie. Włącz je z telefonu: otwórz Toolkit z jego
linku zewnętrznego https, dodaj go do ekranu głównego (jedno stuknięcie na Androidzie; dwa stuknięcia na iPhonie, pokazane na stronie)
i naciśnij **Włącz dla tego telefonu**. Te same wiadomości i ta sama lista **Które powiadomienia** co w kanale
Home Assistant; działa jeden kanał naraz. Pełna strona: **[Powiadomienia push](Push-Notifications-pl)**.

**Własne powiadomienia Lymow** *(v2.8.1)*: wiadomości, które dostaje oficjalna aplikacja (rozpoczęcie koszenia, deszcz, usterki
ładowania), przychodzą tym samym kanałem, po jednej na zdarzenie. Pokazany tam **Poziom powiadomień** to własne ustawienie oficjalnej
aplikacji dla każdej kosiarki; Toolkit trzyma je na **Wszystko** i jest ono zablokowane, bo Toolkit też się wybudza
i reaguje na te wiadomości. To, co trafia na Twój telefon, nadal wybierasz w **Które powiadomienia**.

**Pozostań połączony cały czas** *(v2.8.1, w sekcji Łączność)*: przełącznik, domyślnie wyłączony. Gdy kosiarka
stoi od minuty i nie ma nic do zapisania, Toolkit rozłącza się z chmurą Lymow tak jak oficjalna aplikacja,
gdy jest zamknięta, i łączy się ponownie w chwili, gdy Lymow zgłosi, że kosiarka zaczęła, wznowiła lub zatrzymała się z
powodu błędu, gdy otworzysz stronę, wyślesz polecenie, przed harmonogramem Toolkita oraz dla kamery. Wł. = połączenie
przez całą dobę, jak wcześniej. Zobacz **[Dane zaawansowane](Advanced-Data-Tab-pl)** → Ruch w chmurze.

**Priorytet sieci** *(v2.8.6, w sekcji Łączność)*: własne ustawienie kosiarki, takie samo jak w oficjalnej aplikacji w
Ustawienia → Sieć → Priorytet sieci, dla każdej kosiarki. **Preferuj WiFi**: kosiarka używa WiFi, gdy jest dostępne,
i sama przełącza się na 4G, jeśli WiFi zniknie. **Preferuj 4G**: zawsze używa komórkowej transmisji danych, gdy 4G jest dostępne —
mogą obowiązywać opłaty za transmisję danych. Toolkit pyta przed przełączeniem i informuje, gdy kosiarka to potwierdzi.


## 🌱 Progi świeżości 🧰

Po ilu dniach strefa robi się pomarańczowa, a po ilu czerwona. Opisane w
**[Kalendarz i harmonogramy](Calendar-and-Scheduling-pl)**.

## 🛰 Precyzja RTK i limity łącza 🧰

Jak dokładny musi być pomiar GPS, zanim Toolkit wstrzyma kosiarkę, i co robi zerwane łącze
radiowe — oba ustawiane **dla każdej strefy lub kanału**, nie tylko globalnie, plus odległość „pomiń w pobliżu stacji”
dla każdego z nich. Te ustawienia są w ustawieniach mapy **Mapa cieplna precyzji (🛰)** i **Mapa cieplna łącza (📡)**,
gdzie widać strefy i można je wybrać.

👉 **[Mapy cieplne RTK i łącza](RTK-and-Link-Heat-Maps-pl)**

## 🔑 Hasło pulpitu — nie w Ustawieniach

Hasło chroniące samą stronę internetową — niezależne od Twojego konta Lymow. To ono
nie pozwala nikomu innemu w Twojej sieci (ani w internecie, jeśli włączono link zdalny)
sterować Twoją kosiarką. Wybierz silne hasło.

W Ustawieniach nie ma opcji hasła. Ustawiasz je na pierwszym ekranie Toolkita (**Utwórz hasło aplikacji**, co najmniej 4 znaki). Aby je zmienić, użyj **Nie pamiętasz hasła?** na ekranie odblokowania: kasuje to
hasło, żeby można było ustawić nowe, a dla bezpieczeństwa wylogowuje też Toolkit z Twojego konta Lymow,
więc potem logujesz się do Lymow ponownie — dopóki tego nie zrobisz, koszenia z harmonogramu i zabezpieczenia stoją. Twoje
mapy, kopie zapasowe i ustawienia zostają zachowane. Zobacz **[Pierwsze uruchomienie i logowanie](First-Run-and-Sign-In-pl)**.

Druga blokada tego samego ekranu, **Uwierzytelnianie dwuskładnikowe**, jest w sekcji **Bezpieczeństwo** —
zobacz **[Uwierzytelnianie dwuskładnikowe](Two-Factor-Authentication-pl)**.

## 🔔 Aktualizacje — osobna karta

Aktualizacje nie są sekcją Ustawień: od **v2.7.1** to osobna karta **Aktualizacje**, za Ustawieniami. Sprawdzanie
aktualizacji, automatyczne instalacje, godzina instalacji i **Cofnij wersję** — wszystko jest tam; zobacz **[Aktualizowanie](Updating-pl)**.

## Nie możesz znaleźć ustawienia?

Niektóre rzeczy są tam, gdzie się ich używa, a nie w Ustawieniach:

| Szukasz | Jest tutaj |
|---|---|
| Wysokość koszenia, prędkość, wzór, kąt, rozstaw, kolejność koszenia | **Ustawienia koszenia** na mapie — **[Objaśnienie ustawień koszenia](Cutting-Settings-Explained-pl)** |
| Prędkość noży dla strefy, limity RTK dla strefy | Ustawienia nakładek mapy — **[Mapy cieplne RTK](RTK-and-Link-Heat-Maps-pl)** |
| Kolor zamalowanego koszenia i czyszczenie | Rząd nakładek na mapie — **[Przegląd](Overview-Tab-pl)** |
| Wybór WiFi/4G dla kamery | **[Zakładka Pilot](Remote-Tab-pl)** |
| Poziomy sygnału kamery — poziom ponownego połączenia, minimum 4G, kiedy Auto przełącza i wraca | Sekcja **Kamera** powyżej |
| Harmonogramy | **[Kalendarz](Calendar-and-Scheduling-pl)** |
