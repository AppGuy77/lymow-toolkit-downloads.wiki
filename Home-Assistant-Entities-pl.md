🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt) · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Twoja kosiarka w Home Assistant

Dwie różne rzeczy noszą tu nazwę „Home Assistant” i warto wiedzieć, której z nich potrzebujesz:

| | Co to jest |
|---|---|
| **[Aplikacja (dodatek)](Install-Home-Assistant-pl)** | Cały pulpit Toolkita, działający na Twoim urządzeniu z Home Assistant. |
| **Ta strona** | Publikuje Twoją kosiarkę **do** Home Assistant jako urządzenie z encjami, na których możesz budować automatyzacje. |

Działają razem, a każdą z nich możesz uruchomić osobno. Ta strona dotyczy tej drugiej.

---

> **Nie masz Home Assistant?** Te same powiadomienia docierają na Twój telefon bez aplikacji i bez Home Assistant:
> **[Powiadomienia push](Push-Notifications-pl)**. Jeden kanał naraz — włączenie jednego wyłącza drugi.

## Co otrzymujesz

Urządzenie z około **70 encjami**: bateria, stan i błędy, fix RTK, precyzja, satelity i wiek korekt, WiFi lub 4G z siłą sygnału, wysokość koszenia, prędkość noży i jazdy, powierzchnia, czas i postęp sesji, sumy z całego okresu użytkowania, spis map, oprogramowanie układowe i numery seryjne.

**RTK fix** to werdykt Toolkita, a nie surowa flaga: flaga pozycjonowania kosiarki, podniesiona przez świeży odczyt samego odbiornika RTK, gdy ten zgłasza Fixed lub Float — ta sama wartość, na podstawie której ocenia zabezpieczenie precyzji (v2.2.2). Surowa flaga nadal jest dostępna jako **Position quality**.

Dwie najprzydatniejsze to **Current zone** (bieżąca strefa) i **Current channel** (bieżący kanał). Kosiarka nie zgłasza żadnej z nich — Toolkit wylicza je z jej pozycji względem Twojej mapy. Tam, gdzie strefy się nakładają, Current zone to strefa, która jest koszona — strefa wybrana przez trwające koszenie i jeszcze nieukończona — a nie dowolny wielokąt, w którym akurat znajduje się kosiarka. Włączenie się **In dock channel** (w kanale do stacji) to czysty wyzwalacz bramy garażowej, dużo lepszy niż zgadywanie na podstawie samego stanu.

Włączenie **Pozwól Home Assistant sterować kosiarką** dodaje encję kosiarki (start, pauza, do stacji), Do stacji (zachowaj zadanie), Do stacji i anuluj zadanie, Anuluj zadanie, Skasuj błąd, Autotest oraz przełącznik Światła, dzięki czemu Twoje automatyzacje i przyciski w powiadomieniach mogą sterować kosiarką. Przy włączaniu pojawia się pytanie, czy kosiarka ma być stale połączona z chmurą, czy tylko odpowiadać na polecenia *(v2.8.6)* — zobacz **Pozostań połączony cały czas** w **[Ustawieniach](Settings-Tab-pl)**. Zdalne sterowanie jazdą nie jest encją Home Assistant: to własny widok zdalny Toolkita na pulpicie. **Przywracanie ustawień fabrycznych nigdy nie jest udostępniane.**

> Od v1.50.2 nie ma osobnej encji kamery ani przełącznika kamery — kamera na żywo znajduje się w
> karcie zdalnego sterowania na pulpicie (własna zakładka Pilot Toolkita, osadzona poniżej). Jeśli była u Ciebie stara
> encja kamery, aktualizacja usunie ją za Ciebie.

---

## Nazwy encji

Encje kosiarki są nazwane od kosiarki: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`, `lawn_mower.johnny_5_mower` (spacje zamieniają się w podkreślenia). Nowe encje same dostają takie nazwy. Encje, które już istniały, zachowują stare nazwy (np. `sensor.device_3ee0c0ecf1e4_battery`), dopóki nie zmienisz ich nazw w **Ustawienia → Home Assistant → Nazwy encji**:

| | |
|---|---|
| **Podgląd** | Pokazuje starą i nową nazwę każdej encji, automatyzacje, skrypty, sceny i pulpity, które zostałyby zaktualizowane, oraz wszystko, co trzeba zmienić ręcznie. Niczego nie zmienia. |
| **Zmień nazwę teraz** | Zapisuje kopię zapasową, zmienia nazwy encji (ich historia przechodzi razem z nimi) i aktualizuje automatyzacje, skrypty, sceny i pulpity, które ich używają. Elementy przechowywane w plikach YAML są wypisane wraz z dokładną zmianą do wprowadzenia ręcznie. |
| **Pobierz** | Zapisuje te elementy **w obecnej postaci** albo **z identyfikatorami od nazwy kosiarki**, z listą wszystkich starych i nowych nazw poniżej, do wyszukiwania i zamiany. |
| **Przywróć / Aktualizuj** | Wgrywa pobrany (lub edytowany) plik z powrotem do Home Assistant, po wykonaniu kopii zapasowej tego, co zastępuje. |

Wyłączenie **Włącz Home Assistant i automatyzacje** najpierw zapisuje tę samą kopię zapasową; włączenie nadaje encjom nazwy od kosiarki i aktualizuje to, co ich używa.

## Włączanie

**Ustawienia → Home Assistant** ma dwa kontenery, każdy z własnym przełącznikiem. **Powiadomienia na telefon** są na górze i nie potrzebują niczego więcej. **Home Assistant i automatyzacje** jest pod nimi: jeden przełącznik, **Włącz Home Assistant i automatyzacje**.

Home Assistant komunikuje się z takimi urządzeniami przez MQTT, więc potrzebuje brokera: dodatku **Mosquitto broker**.

- **W dodatku Home Assistant:** jeśli Mosquitto nie jest jeszcze zainstalowany, nad przełącznikiem jest przycisk **Zainstaluj Mosquitto**, który otwiera stronę dodatku w nowym oknie; przełącznik pozostaje wyszarzony, dopóki Mosquitto nie działa, a potem sam się uaktywnia, bez odświeżania. Gdy jest włączony, dodatek pobiera dane logowania brokera z Supervisora Home Assistant i sam dodaje integrację MQTT, obszar Lawn i pulpit. Bez adresu, bez hasła, bez tokenu dostępu. Jeśli Mosquitto później się zatrzyma, konfiguracja poprosi o uruchomienie (lub zainstalowanie) go w Ustawienia → Dodatki → Mosquitto broker — Home Assistant nie pozwala dodatkowi uruchamiać innych dodatków *(v2.8.1)*.
- **Na Windows, Docker, Linux lub macOS:** otwórz **Adres Home Assistant i token dostępu (wymagane poza dodatkiem)** nad przełącznikiem i najpierw je wpisz (token pochodzi z Twojego profilu Home Assistant → Bezpieczeństwo → Tokeny dostępu długoterminowego). Przełącznik konfiguruje wtedy wszystko, instalując i uruchamiając Mosquitto za pomocą tego tokenu, jeśli Twój Home Assistant obsługuje dodatki.

**Przed włączeniem** Toolkit szuka wszystkiego, co mogłoby kolidować, i prosi o potwierdzenie: integracji Lymow-HA (ona i Toolkit dzielą jedno połączenie z chmurą Lymow i nawzajem się wyrzucają), automatyzacji, które już odwołują się do Lymow, integracji MQTT skierowanej na inny broker — oraz poprzedniej instalacji Toolkita, której urządzenia kosiarek, pulpity i obszar Lawn są ponownie używane na miejscu, a stare dane logowania do brokera usuwane.

**Naprawia się sam.** Przy każdym uruchomieniu, gdy tylko kosiarka jest na żywo, Toolkit sprawdza, czy Home Assistant odpowiada, czy broker akceptuje zapisane dane logowania i czy encje kosiarki są obecne — a jeśli coś jest nie tak, sam ponownie uruchamia konfigurację. Jedyne, czego nie potrafi naprawić, to token odrzucony przez Home Assistant: panel to zgłasza i prosi o nowy. Nigdy nie musisz czyścić danych i zaczynać od nowa.

## Pulpit, który tworzy

Jeden pulpit na kosiarkę, nazwany od kosiarki: wiersz podglądu z baterią, stanem i błędami, a pod nim własny **widok zdalny** Toolkita — kamera na żywo i joystick — osadzony z Toolkita. Nic poza tym: zdalna jazda nie odbywa się przez encje Home Assistant, nie ma przycisków jazdy ani kart „Where it is” i „Controls”. Każda encja nadal jest na stronie urządzenia kosiarki i w Przeglądzie, do Twoich automatyzacji.

Na Windows, Docker, Linux i macOS pulpit jest na pasku bocznym Home Assistant z ikoną robota. W dodatku pozycją na pasku bocznym jest sam Toolkit, więc do pulpitu dochodzi się z Przeglądu albo przez jego adres.

## Powiadomienia na telefon

**Ustawienia → Home Assistant → Powiadomienia na telefon** — własny kontener z własnym przełącznikiem (v1.60.2). **Nie** potrzebuje Włącz Home Assistant i automatyzacje, brokera ani żadnej konfiguracji: powiadomienia push idą przez sam Home Assistant, na każdy telefon z aplikacją Home Assistant Companion. W dodatku nie trzeba niczego konfigurować; na Windows, Docker lub Linux używany jest adres Home Assistant i token dostępu z kontenera Home Assistant i automatyzacje poniżej.

Komunikaty są celowo krótkie — telefon pokazuje nazwę kosiarki jako tytuł, a treść mówi, co kosiarka robi:

| Koszenie | Powrót do stacji i ładowanie | Problemy | Działania Toolkita |
|---|---|---|---|
| Koszenie rozpoczęte: Front, Back Lawn | Powrót do stacji na ładowanie — pozostało z zadania | Błąd: Silnik noży zablokowany | Harmonogram Dni robocze nie powiódł się: … |
| Wznawianie zadania: Back Lawn | Powrót do stacji na ładowanie — zadanie ukończone | ZATRZYMANIE AWARYJNE | Harmonogram Dni robocze pominięty: … |
| Strefa ukończona: Back Lawn | W pełni naładowana | Błąd skasowany | Toolkit zaktualizowany do 1.60.2 |
| Zadanie ukończone: 3 strefy, 412 m², 58 min (41%) | Zatrzymana na posesji | Utknęła w Back Lawn | Aktualizacja Toolkita nie powiodła się |
| Zadanie anulowane / Zadanie zakończone przy 41% — nieukończone | | Podniesiona | Wymaga uwagi: auto-wznawianie poddało się |
| Wstrzymana w Back Lawn / Wstrzymana: słabe RTK | | Offline / Znów online | PAUZA NIEPOTWIERDZONA, nadal Koszenie |
| | | Blokada geo-ogrodzenia | Zabezpieczenie Precyzja RTK zadziałało |
| | | Usterka ładowania | Stop bezpieczeństwa: … |
| | | Komunikat kosiarki #15 | Przejazd 1 z 2 ukończony / Wiele przejazdów zatrzymane: … |
| | | | Zaloguj się do Lymow ponownie |
| | | | Koszenie anulowane: nie uruchomione przez Toolkit |

Przyczyna i skutek to jedno powiadomienie: gdy Toolkit wstrzymuje kosiarkę z powodu precyzji RTK lub utraty łącza z bazą, wiersz „Wstrzymana” zawiera powód, a własne „Wstrzymana” kosiarki chwilę później nie jest powtarzane; wznowienie wykonane przez Toolkit jest zawarte w wierszu „Wznawianie zadania” („Wznawianie zadania: Back Lawn, RTK wróciło”). **Wznawianie zadania** podaje pierwszą strefę zadania, której kosiarka nie ukończyła — tam, dokąd zmierza, nawet gdy wyrusza ze stacji. **Każdy przejazd do stacji to jedno
powiadomienie** *(v2.8.5)*, wysyłane, gdy znany jest jego wynik: „Powrót do stacji na ładowanie — pozostało z zadania” (albo „zadanie pozostało,
nie wznowi się samo”, gdy Doładuj i wznów jest wyłączone, plus „(deszcz)” przy powrocie z powodu deszczu), „— zadanie ukończone”, „— zadanie
anulowane” albo „— zadanie zakończone przy 41%”. Przerwa na doładowanie to to powiadomienie, a potem „Wznawianie zadania”; „W pełni naładowana” nie jest przy tym wysyłane. O powrocie do stacji z powodu błędu informuje własne powiadomienie tego błędu. Powrót do stacji, W stacji, Deszcz i powrót do stacji przy niskiej baterii nadal wywołują zdarzenie Home Assistant, ale nie są wysyłane na telefon. „Błąd” czeka dziesięć sekund na nazwę usterki.

**Każde powiadomienie ma własny przełącznik.** **Wybierz powiadomienia…** otwiera pełną listę 31 komunikatów — jeden wiersz na komunikat, każdy z przełącznikiem wł./wył., dokładnym tekstem, który pokaże telefon, i przyciskiem **Test**, który od razu wysyła ten jeden komunikat na Twoje telefony. Wszystko wł. / Wszystko wył. dla każdej grupy, Domyślne i pole wyszukiwania; licznik obok przycisku pokazuje, ile jest włączonych. To jedna lista dla całego konta, zapisana w Toolkicie, więc każda przeglądarka widzi to samo. Komunikat jest wysyłany tylko wtedy, gdy Powiadomienia push do aplikacji Home Assistant są włączone, jego grupa jest włączona i jego własny przełącznik jest włączony; encja zdarzenia i tak reaguje na każde zdarzenie. Komunikaty i ich przyciski przychodzą w języku ustawionym w Ustawieniach. Przyciski **Wstrzymaj, Wznów, Do stacji, Zatrzymaj i wróć do stacji, Anuluj zadanie i Skasuj błąd** są dołączone do powiadomienia i korzystają z tej samej ścieżki poleceń co przyciski pulpitu, więc wymagają **Pozwól Home Assistant sterować kosiarką**. Każde zdarzenie uruchamia też w Home Assistant **encję zdarzenia** dla każdej kosiarki, do Twoich własnych automatyzacji i komunikatów głosowych.

Powiadomienia nie zależą od dziennika zdarzeń: są wysyłane nawet wtedy, gdy przełącznik Zapisuj zdarzenia jest wyłączony.

---

## Wyłączanie

Wyłącz **Włącz Home Assistant i automatyzacje**. Publikowanie się zatrzymuje, a lista pozwala wybrać, co usunąć: urządzenia kosiarek i ich encje oraz pulpity i obszar Lawn (oba domyślnie zaznaczone). Integracja MQTT, jej dane logowania i broker Mosquitto są proponowane tylko wtedy, gdy nic innego w Home Assistant nie używa MQTT, i domyślnie są odznaczone — czyjś mostek Zigbee czy czujniki nigdy nie znikają razem z Toolkitem. W dodatku sam Mosquitto usuwa się w Ustawienia → Dodatki: Home Assistant nie pozwala dodatkowi usuwać innych dodatków, więc lista to zaznacza *(v2.8.1)*. Twoje ustawienia i token zostają zachowane, więc ponowne włączenie to jedno kliknięcie. Wyłączone pozostaje wyłączone, także w dodatku.

## Problemy?

**„Home Assistant ma już integrację MQTT…”** — Home Assistant pozwala tylko na jedną integrację MQTT, a żadna z encji Twojej kosiarki nie dotarła przez tę, którą ma, więc wskazuje ona na inny broker. Usuń ją w **Ustawienia → Urządzenia oraz usługi → MQTT**, a potem wyłącz i ponownie włącz **Włącz Home Assistant i automatyzacje**, z odznaczonymi opcjami usuwania. Jeśli dopiero co włączono przesyłanie danych, najpierw odczekaj kilka sekund i spróbuj ponownie.

**Nic nie pojawia się w Home Assistant** — sprawdź, czy **Włącz Home Assistant i automatyzacje** jest włączone i czy panel pokazuje **Wł.** z liczbą encji. Zwykle winne są adres brokera, nazwa użytkownika i hasło.

**Brakuje przycisków i przełączników** — **Pozwól Home Assistant sterować kosiarką** jest wyłączone. Gdy jest wyłączone, nie są one w ogóle publikowane, więc w Home Assistant nie ma czego szukać.

**„Home Assistant odrzucił token”** — tokeny mogą zostać unieważnione i nie przetrwają niektórych przywróceń. Utwórz nowy i wklej go ponownie.

**„Ten Toolkit nie publikuje: broker nie potwierdził połączenia.”** — zwykle oznacza to, że dane logowania brokera zostały usunięte w Home Assistant. Wyłącz i ponownie włącz **Włącz Home Assistant i automatyzacje**, z odznaczonymi opcjami usuwania: wykryje, że dane logowania już nie działają, utworzy nowe i połączy się ponownie. Twój własny broker nigdy nie jest ruszany.

Więcej w **[Rozwiązywaniu problemów](Troubleshooting-pl)**.
