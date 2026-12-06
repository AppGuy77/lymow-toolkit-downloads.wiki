🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt) · [🇨🇳 简体中文](Advanced-Data-Tab-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Advanced-Data-Tab-hr) · [🇸🇮 Slovenščina](Advanced-Data-Tab-sl) · [🇳🇴 Norsk bokmål](Advanced-Data-Tab-nb) · [🇲🇾 Bahasa Melayu](Advanced-Data-Tab-ms) · [🇮🇳 தமிழ்](Advanced-Data-Tab-ta)

# 📜 Karta Dane zaawansowane

Wszystko, co zaawansowane, w jednym miejscu, w zwijanych sekcjach. Nic tutaj nie jest potrzebne do
codziennego koszenia — ale to tu zaglądasz, gdy coś poszło nie tak, i to dzięki temu powstaje
dobre zgłoszenie błędu.

## Historia koszenia i sumy łączne 🧰

Twoje ukończone koszenia i bieżące sumy: skoszona powierzchnia, czas pracy, liczba ukończonych koszeń.

**Pobierz je.** Sekcja Historia koszenia ma **Zakres eksportu** — Dziś, Ten tydzień, Ostatnie 30 dni,
Wszystko albo własny zakres od–do — z przyciskami **📋 Kopiuj · ⬇ CSV · ⬇ TXT**. Plik składa się z trzech części:
Twoich **sum łącznych**, **każdego koszenia** w zakresie (data, strefy, powierzchnia, %, czas i zużyta bateria) oraz
**zestawienia według stref**. Ustawienia stref to Twoje **aktualne** ustawienia mapy, bo kosiarka
zapisuje, które strefy skosiło każde koszenie oraz jego powierzchnię/czas/%, ale nie ustawienia, których wtedy użyła. Duży
eksport **Wszystko** odczytuje całą historię z chmury, więc może chwilę potrwać — przyciski pokazują wskaźnik ładowania i
pozostają nieaktywne, dopóki plik nie będzie gotowy, więc wystarczy jedno stuknięcie.

## Diagnostyka na żywo 🧰

- **Stan silnika i noży** — problemy z napędem i nożami, które zgłasza kosiarka, opisane prostym językiem:
  przegrzanie, zablokowanie/opór, przeciążenie prądowe, utknięcie, uniesienie/przechył. Są tu też temperatura silnika i pobór prądu;
  wysoki prąd oznacza, że silnik z czymś walczy.
- **Komputer Toolkita** — wolne miejsce na dysku, na którym są dane Toolkita, na żywo. Robi się czerwone
  poniżej 2 GB: w Home Assistant to próg, przy którym przestają być oferowane aktualizacje dodatków, a
  baza danych może zawieść. Ten panel otwiera się nawet wtedy, gdy własna strona Pamięć w Home Assistant tego nie robi.
  Informuje też, gdy dysk jest **tylko do odczytu** (Linux tak robi po błędzie dysku — dysk może
  się psuć): wtedy nic nie da się zapisać, a polecenia dla kosiarki nadal są wysyłane, ale z informacją, że nie zachowano kopii zapasowej.
- **RTK / GPS** — jakość fixu (Brak fix / Float / RTK fix) jako werdykt Toolkita na podstawie flagi
  pozycjonowania kosiarki i świeżego odczytu samego odbiornika RTK (notatka mówi, co zdecydowało, gdy się
  różnią), precyzja pozioma w metrach,
  śledzone satelity w każdym paśmie, stosunek sygnału do szumu oraz wiek danych korekcyjnych ze
  stacji bazowej (niższy oznacza świeższe i lepsze).
- **Sieć / komórkowa** — z jakiego łącza korzysta kosiarka, nazwa i sygnał WiFi, sygnał LTE, stan
  karty SIM.
- **Wszystko (wszystkie zdekodowane pola)** — każda wartość, którą wysyła kosiarka, w surowej postaci. Przydaje się, gdy ktoś poprosi Cię o sprawdzenie
  czegoś konkretnego.

Najedź na **?** obok dowolnej wartości, aby zobaczyć proste wyjaśnienie, co oznacza.

## 🔋 Bateria i ładowanie *(v1.46, przebudowane w v1.49)*

Bateria robi trzy różne rzeczy, a do v1.49 ten dziennik widział tylko jedną z nich. Wiedział,
czy kosiarka się ładuje, więc **wszystko inne było zapisywane jako postój w stacji** — łącznie z
ukończonymi koszeniami. Przebieg, który w ciągu dwóch godzin zużył 63% baterii, wyglądał jak *„W stacji, nie
ładuje — 99% → 36%”* i ciągnął za sobą wskaźnik rozładowania na postoju.

Koszenie, doładowanie i postój w stacji to teraz trzy osobne rzeczy.

**Koszenie** — jeden wyjazd ze stacji, od wyjazdu do powrotu, łącznie z jazdą do domu
i ewentualnym zdalnym sterowaniem. Pokazuje, ile ten wyjazd kosztował: zużycie baterii na godzinę i **ile trawnika
za to skoszono**, w Twoich jednostkach. Tę ostatnią liczbę warto obserwować przez cały sezon — spadek powierzchni skoszonej na procent
baterii to sposób, w jaki tępe noże, gęsta trawa albo starzejący się akumulator dają o sobie znać, zanim Cię
zaskoczą.

**Doładowanie** — jedno uzupełnienie, od procentu, z jakim kosiarka wróciła do stacji, aż do pełna, w jednym wierszu.
Lymow w stacji nie ładuje się do pełna i nie przestaje: spada o kilka procent, sama się doładowuje i
powtarza to, często dziesiątki razy dziennie. Prawdziwe doładowanie rozkłada się na wiele takich cykli, więc są one
składane z powrotem w całość — razem z przerwami, bo ten czas też jest częścią tego, jak długo to trwało. Niewielkie dopełnienie
już pełnego akumulatora nie jest liczone jako doładowanie.

**W stacji** — powolne rozładowywanie na postoju, mierzone wyłącznie z czasu rzeczywiście spędzonego na postoju.

Pod nimi pełna historia podłączeń i odłączeń jest przechowywana dokładnie tak jak wcześniej, bo to ona
pozwala odczytać usterkę ładowania: każda usterka, którą kosiarka zgłosiła w danej chwili, jest widoczna w swoim wierszu,
co zamienia *„znowu błąd 51”* w *„błąd 51 po czterdziestu minutach ładowania”*.

Zaczyna się od prostego podsumowania ostatniej doby, na przykład:

> Koszenie zużywało około 27% baterii na godzinę w 2 przebiegach. Doładowanie trwało około 1,2 godziny i
> uzupełniło 63%. Na postoju w stacji traci około 3% na godzinę. Podczas ładowania dwukrotnie zgłoszono usterkę:
> Nie wykryto ładowania.

Wiersze zapisane **przed v1.49** pozostają bez zmian i nie są wliczane do żadnego ze wskaźników — nie
da się z nich odczytać, którym z dwóch rodzajów były, a zgadywanie wrzuciłoby koszenie z powrotem do liczby dla stacji. Wyłączenie
i ponowne włączenie **Zapisuj ładowanie** zaczyna czysty dziennik.

Jeden wiersz na każdą **zmianę** stanu ładowania, nigdy jeden na każdy odczyt, więc kosiarka stojąca przez tydzień nie
zapełni pliku. Zapis jest domyślnie włączony: odczytuje dane, które kosiarka i tak wysyła, więc nie zwiększa
ruchu w chmurze. Jest przełącznik, który zatrzymuje nowe wiersze, i 🗑 do wyczyszczenia historii.

## ☁️ Ruch w chmurze 🧰 *(v2.8.1)*

Ile Toolkit komunikuje się z tą kosiarką przez chmurę Lymow:

- **Komunikaty wysłane w ciągu ostatniej godziny.**
- **Tryb** — co dzieje się w tej chwili, w jednym wierszu:
  - **Uśpiony** — odłączony, nic nie wysyła, jak oficjalna aplikacja po zamknięciu; następny komunikat Lymow go budzi.
  - **Zatrzymana** — nic do odczytu, nic nie wysłano; zaśnie w ciągu minuty.
  - **Ładowanie** — bateria jest odczytywana co 5 minut na potrzeby powiadomienia *W pełni naładowana*.
  - **Koszenie** — jeden komunikat co 30 sekund (kosiarka sama zgłasza swoją pozycję i stan); przy włączonej mapie
    cieplnej każdy odczyt RTK, jaki robi płyta kosiarki; przy włączonym tylko zabezpieczeniu jeden co 15 sekund.
  - **Ta strona jest otwarta** — stan co 3 sekundy, a podczas koszenia także malowanie skoszonego obszaru co 3 sekundy.
  - **Nie odpowiada** — kosiarka nie odpowiada (wyłączona, brak sygnału): jeden komunikat na minutę, uśpienie po
    5 minutach, chyba że ktoś patrzy.
- **Ostatnia odpowiedź kosiarki** i **Połączenie** — połączono albo uśpiony, oraz dlaczego połączenie jest utrzymywane („zbliża się
  harmonogram Toolkita”, „zabezpieczenie czeka, aby wznowić koszenie”, …).

Gdy kosiarka jest zatrzymana i nie ma nic do odczytu, Toolkit rozłącza się minutę później i łączy ponownie w
chwili, gdy Lymow poda, że kosiarka zaczęła, wznowiła albo zatrzymała się na błędzie, gdy otworzysz stronę lub wyślesz polecenie,
przed harmonogramem Toolkita oraz na potrzeby kamery. **Pozostań połączony cały czas** (Ustawienia → Łączność)
utrzymuje połączenie, tak jak wcześniej. Uśpienie nie oznacza dla Home Assistant stanu „offline” — zachowuje on ostatnie wartości.

## Dziennik zdarzeń 🧰

**Przechowuj przez (dni)** *(v2.9.2)*: Dziennik zdarzeń, Historia telemetrii, Bateria i ładowanie oraz dziennik RTK mają
obok swojego przełącznika pole **Przechowuj przez**. Każdy z nich przechowuje ostatnie 1–365 dni (30, jeśli tego nie zmienisz); starsze wpisy są
usuwane co godzinę.

Historia z datami wszystkiego, co miało znaczenie. W Trybie floty **Pokaż** wybiera **Kosiarka tej karty** albo **Wszystkie kosiarki** — zdarzenia
każdej kosiarki na jednej liście według czasu, a każda linia zaczyna się od nazwy kosiarki *(v2.15.0)*; pobrany dziennik nosi nazwę
kosiarki, której zdarzenia zawiera.

- Każda **zmiana tego, co robi kosiarka** — start, wznowienie, pauza, powrót do stacji, zadokowanie,
  ładowanie, pełne naładowanie, oczekiwanie, zdalne sterowanie, aktualizacja — oraz **kto ją spowodował**: część
  Toolkita, która wysłała polecenie (który przycisk, reguła lub zabezpieczenie), albo **NIE zlecone przez Toolkit**, gdy
  zrobiła to oficjalna aplikacja, inny Toolkit na tym samym koncie lub sama kosiarka. Start z
  własnego harmonogramu kosiarki jest tak opisany, gdy kosiarka to zgłosi. *(v2.8.0)*
- Wiersze startu, wznowienia i zakończenia **podają nazwy stref** — „2 z 5 stref”, „wszystkie 5 stref” albo „strefy jeszcze
  niezgłoszone”, a potem wiersz z ich nazwami, gdy kosiarka je poda — a kolorowe znaczniki ułatwiają ich znalezienie:
  🟢 start, 🟡 pauza, 🟣 wznowienie.
- Każda **pauza bezpieczeństwa, automatyczne wznowienie i ponowna próba** — z miejscem i odczytami, które
  je wywołały.
- Każdy **błąd i ostrzeżenie zgłoszone przez kosiarkę, przełożone na prosty język** — „Przeciążenie prądowe
  noży”, „Kosiarka utknęła”, „Słaby sygnał RTK” i tak dalej.
- **Zdarzenia połączenia** — zerwania łącza, ponowne połączenia i rywalizacja o konto („Inna aplikacja
  korzysta z połączenia tego konta Lymow”).
- **Zmiany stacji bazowej RTK**, z ostatnimi 4 znakami każdego numeru seryjnego i informacją, kto ją przełączył.
- *(v2.8.1)* **📤 Wysłano do kosiarki** — każde polecenie wysłane przez Toolkit, wraz z tym, co je wysłało, więc wpis „NIE
  zlecone przez Toolkit” można sprawdzić z tą listą. Każda zmiana tego, co robi kosiarka, jest teraz
  zapisywana na bieżąco (nie tylko te, które wychwyciło regularne sprawdzanie), prowadzenie kosiarki z karty Pilot jest
  przypisywane Toolkitowi, koszenie uruchomione przez własny harmonogram kosiarki jest za każdym razem tak opisane, a start, który kosiarka
  ogłasza chwilę później, dostaje wiersz uzupełniający.
- *(v2.8.1)* Wiersze **Własne komunikaty Lymow** (📲 „Koszenie rozpoczęte…”), **Ostrzeżenia i błędy zapisane** i **Anuluj
  koszenia, których Toolkit nie uruchomił: wł./wył.**, a także wiersze **😴 Odłączono od chmury, dopóki nie będzie potrzebna / ⏰ Ponownie połączono z chmurą** z podaniem przyczyny.

Każdy wiersz ma swoją **datę**, a nie tylko godzinę.

**Jest przechowywany na dysku**, więc przetrwa restart, aktualizację czy po prostu zamknięcie przeglądarki —
dziennik, który czytasz rano, nadal zawiera ostatnią noc.

**Zapisuj zdarzenia** włącza lub wyłącza kody błędów i ostrzeżeń kosiarki; **wszystko inne jest zawsze
zapisywane** — starty, zatrzymania, powroty do stacji, własne polecenia Toolkita i działania zabezpieczeń. v2.8.0 włączyło to
jednorazowo dla wszystkich.
Przejściowe kody, które migają podczas uruchamiania (np. „Przekroczony czas inicjalizacji usługi lokalizacji”), są zapisywane
oszczędnie, żeby nie zalewały listy.

**📋 Kopiuj** pobiera to, co jest na ekranie; **⬇️ Pobierz (.txt)** zapisuje cały zarejestrowany dziennik jako plik tekstowy —
to najprzydatniejsza rzecz, jaką możesz dołączyć do [zgłoszenia błędu](Reporting-Bugs-and-Security-pl).

## Dzienniki RTK 🧰

Do tropienia problemów z radiem LoRa lub nawigacją GPS.

- Odczyt **bitów na sekundę** i **precyzji** na żywo w nagłówku.
- Opcjonalny **rejestrator**, który zapisuje dane GPS i LoRa razem, **jeden wiersz na każdy sygnał życia**. Zapisuje
  dalej **nawet bez otwartej przeglądarki**.
- Od **v1.48.2**, gdy zapis jest włączony, Toolkit pyta kosiarkę **mniej więcej co 2 sekundy**
  zamiast zwykłych 30, gdy nikt nie patrzy — tak szybko, jak kosiarka odpowiada. To ma znaczenie:
  wcześniej dziennik pokazywał, jak często pytał *Toolkit*, a nie jak często *Twoja kosiarka*
  raportowała, więc kosiarka raportująca szybko wyglądała tak samo jak ta raportująca wolno. **Gdy jest włączony, zużywa
  zauważalnie więcej danych — wyłącz go, gdy skończysz zapisywać.**
- Sortuj, filtruj według GNSS lub LoRa, **📋 kopiuj** albo **eksportuj do CSV lub TXT** — pobrany plik odpowiada
  karcie, na której jesteś.
- Każdy wiersz zaczyna się od kolumny **Kosiarka** — która maszyna go wytworzyła, żeby dzienniki z kilku maszyn dało się
  rozróżnić — a po niej **Stan**: co ta kosiarka robiła w tej chwili (Koszenie, Wstrzymana,
  Powrót do stacji, Ładowanie, Zdalne sterowanie i tak dalej). Stan to kontekst, którego potrzebuje reszta wiersza. Słaby
  fix, gdy kosiarka stoi w stacji pod okapem, jest normalny; te same liczby podczas
  **Koszenia** to usterka, której szukasz. Obie kolumny są też w pobieranych plikach CSV i TXT, ze
  stanem zapisanym słowami.
- Następnie czas próbki i odczyty: jakość fixu jako własna flaga kosiarki (**Jakość fix**) i
  werdykt Toolkita (**Fix** — flaga podniesiona przez świeży odczyt z odbiornika RTK, wartość, na podstawie której ocenia
  zabezpieczenie precyzji) obok siebie, precyzja, wiek korekcji, przepustowość LoRa
  na kanał, stan stacji bazowej i odsetek błędów, **łączna liczba satelitów i liczba w każdym paśmie (L1/L2/L5)**,
  **stosunek sygnału do szumu w każdym paśmie**, **zakłócenia radiowe (CW)** i **wzmocnienie odbiornika (PAG)** na kanał
  oraz pozycja.
- Dzienniki zapisane **przed v1.41.1** również pokazują obie kolumny — stan był zapisywany
  zawsze, po prostu nie był wyświetlany. Niczego nie trzeba nagrywać ponownie.

> Nie wiesz, co oznacza kolumna? **📖 Słownik** (obok wersji w nagłówku) definiuje każdą
> z nich, rozwija każdy skrót i wyjaśnia wszystkie 113 kodów błędów i ostrzeżeń kosiarki.

Jeśli Twoja kosiarka losowo traci łącze RTK i błądzi, włącz rejestrator i pozwól mu działać —
a potem wyeksportuj okno czasu wokół zdarzenia. Zobacz też automatyczny **dziennik spadków** w
**[Mapy cieplne RTK i łącza](RTK-and-Link-Heat-Maps-pl)**, który sam rejestruje spadki, bez
Twojego pilnowania.

## Historia telemetrii i skanery pól 🧰

Kroczącą historię danych kosiarki oraz narzędzia badawcze, które przeszukują dane na żywo w poszukiwaniu nowych lub
nieznanych pól — w ten sposób Toolkit rozwija się wraz ze zmianami oprogramowania kosiarki.
**📋 Kopiuj** pobiera pełny wynik skanowania.

To narzędzia tylko do obserwacji. Można je bezpiecznie uruchamiać i niczego nie zmieniają w
kosiarce.

## Co wysłać ze zgłoszeniem błędu

1. Twoją **wersję** (widoczną w nagłówku).
2. **Dziennik zdarzeń** — **⬇️ Pobierz (.txt)** — obejmujący czas, gdy coś poszło nie tak.
3. Co miało się stać, a co się stało, i kiedy to się stało.
4. Jeśli chodzi o RTK/łącze: **eksport dziennika RTK**.

> ⚠️ **Zanim wkleisz cokolwiek publicznie:** te eksporty mogą zawierać Twoje **współrzędne GPS**,
> czyli położenie Twojej posesji. Nie wklejaj surowych danych mapy ani pozycji do publicznego
> zgłoszenia. Zobacz **[Zgłaszanie błędów i bezpieczeństwo](Reporting-Bugs-and-Security-pl)**.
