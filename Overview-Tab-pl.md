🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt) · [🇨🇳 简体中文](Overview-Tab-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Overview-Tab-hr) · [🇸🇮 Slovenščina](Overview-Tab-sl) · [🇳🇴 Norsk bokmål](Overview-Tab-nb) · [🇲🇾 Bahasa Melayu](Overview-Tab-ms) · [🇮🇳 தமிழ்](Overview-Tab-ta)

# 📊 Karta Przegląd

Twój główny ekran: stan na żywo, mapa i przyciski, które naprawdę poruszają kosiarką.

> **Dwa oznaczenia używane w całej tej wiki**
> ✅ **Również w oficjalnej aplikacji** — zmienia prawdziwe ustawienie na kosiarce lub na Twoim koncie, więc
> oficjalna aplikacja Lymow też je widzi.
> 🧰 **Tylko w Toolkit** — oficjalna aplikacja tego nie potrafi. Działa to na Twojej prawdziwej kosiarce, ale
> tylko wtedy, gdy Toolkit jest uruchomiony.

## Układanie strony 🧩 🧰 *(v2.9)*

**🔒 Układ**, na prawym końcu rzędu kart, odblokowuje Przegląd (a na swojej karcie również Pilot), aby można go było ułożyć. Każde wczytanie strony zaczyna się w stanie zablokowanym, więc nic nie przesunie się przypadkiem, a opuszczenie strony ponownie ją blokuje.

- Przeciągnij sekcję za uchwyt **⠿**. Znacznik pokazuje, gdzie wyląduje:
  - **niebieska linia w poprzek wiersza** — *Nowy wiersz*: sekcja dostaje tam własny wiersz;
  - **pomarańczowa linia na sekcji** — *Ta sama kolumna*: sekcja ustawia się w kolumnie tamtej sekcji, nad nią lub pod nią;
  - **pomarańczowy obrys** z linią po jednej stronie — *Obok*: nowa kolumna obok, po tej stronie (do trzech kolumn w wierszu).
- Przeciągnij **krawędź między dwiema kolumnami**, aby ustawić ich szerokości, a **dolną krawędź** sekcji, aby ustawić jej wysokość (dwuklik na tej krawędzi cofa zmianę).
- **Elementy paska stanu** *(v2.9.2)*: po odblokowaniu pasek stanu mapy pokazuje każdy element jako etykietę — stuknij, aby go pokazać (✓) lub ukryć (+): GPS / RTK, Bateria, WiFi, 4G, Stan, Postęp koszenia, Pozycja, Ostatnie ukończone koszenie. Pilot ma własny wybór dla swoich widoków kamery; telefon i komputer mają każdy swój.
- Układ jest zapisany w Toolkit, więc każda przeglądarka pokazuje tę samą stronę. Telefon pokazuje jedną kolumnę w tej samej kolejności; obrócony poziomo wykorzystuje swoją szerokość.
- **Resetuj układ** (widoczne po odblokowaniu) przywraca stronę do pierwotnego wyglądu.

**Na telefonie** *(v2.9.2)*, pionowo i poziomo, nagłówek i karty są w menu **☰** w prawym górnym rogu — wybór kosiarki i jej połączenie, karty, 🔒 Układ, przyciski pomocy i konta oraz link tej sieci — dzięki temu strona zaczyna się od samej góry.

## Pasek stanu 🧰

Zwarty pasek u góry, wyświetlany też na kamerze pełnoekranowej i na mapie:

- **Pinezka precyzji RTK** — zielona = Fix (precyzja centymetrowa), pomarańczowa = Float (przybliżona), czerwona = brak fix — z bieżącą wartością, np. ±0,02 m. Kolor to werdykt Toolkit na podstawie dwóch odczytów: flagi pozycjonowania kosiarki i świeżego stanu samego odbiornika RTK; gdy się różnią, podpowiedź pinezki mówi, który z nich zdecydował.
- Wskaźnik i procent **baterii**.
- Słowo **stanu** — Koszenie, Wstrzymana, Powrót do stacji, Ładowanie, Błąd i tak dalej.
- Ikony **WiFi** i **4G** — którego łącza kosiarka faktycznie używa.

- **Postęp %** bieżącego koszenia.
- **📡 przepływność łącza** — bity na sekundę na żywo w radiowym łączu RTK.

## Pulpit 🧰

Kafelki **nad mapą** pokazują to samo w pełnej postaci: **Bateria**, **Stan**, **GPS / RTK**, **WiFi / 4G** (najpierw wiersz WiFi, pod nim 4G), **Pozycja**, **Postęp koszenia** i **Ostatnie ukończone koszenie**. Obok nagłówka Pulpit są trzy przyciski: okrągłe 💡 **światło** — to samo co na kamerze (podświetlone = wł., ciemne = wył., przerywane = kosiarka jeszcze nie zgłosiła stanu światła); stuknij je, aby przełączyć światło, a na **[karcie Pilot](Remote-Tab-pl)** zobaczysz, jak Toolkit potwierdza to z kosiarką — 📷 **kamera**, która otwiera okienko kamery na żywo tej kosiarki (także w Trybie floty: tylko tej kosiarki, nigdy siatki), oraz 🎯 **wyśrodkuj**, które przenosi mapę do tej kosiarki. W Trybie floty każdy wiersz ma własne trzy.

- **▾ / ▸ rozwija lub zwija** pulpit. Rozwinięty pokazuje wszystkie kafelki; zwinięty pokazuje tylko zachowane kafelki, jako jeden zwarty pasek z licznikiem — albo sam wiersz tytułu, gdy żaden nie jest zachowany.
- **Stuknij kafelek, aby go zachować.** Gdy pulpit jest rozwinięty, stuknięcie zachowuje kafelek do widoku zwiniętego i nadaje mu zielony obrys; stuknij ponownie, aby go usunąć. Żadnych pól wyboru. Na początek zachowane są Bateria, Stan i GPS / RTK; jeśli usuniesz wszystkie, nic nie wróci samo.
- **Co jest zapamiętywane i gdzie.** Otwarty czy zamknięty to wybór widoku, więc jest zapamiętywany na tym urządzeniu — otwarty na komputerze, zwinięty na telefonie, dopóki nie zdecydujesz inaczej. Zachowane kafelki są zapisywane dla danej kosiarki na serwerze, więc każda przeglądarka i telefon pokazują ten sam pasek.
- **W Trybie floty** pulpit jest drzewem: jeden wiersz na kosiarkę, każdy z własnym ▾ / ▸, kolorem obrysu, 💡 światłem i kafelkami. Przycisk Pulpit zwija całe drzewo do jednego wiersza (ile kosiarek); przycisk wiersza zwija tę kosiarkę do jej zachowanych kafelków.
- **Kafelki wypełniają szerokość** *(v2.9)*, a kafelek, który ma więcej do pokazania, dostaje więcej miejsca.
- **Minimalny** *(v2.9)*, przełącznik w nagłówku pulpitu, pokazuje tylko tytuł i wartość każdego kafelka, w jednym wierszu, gdy się mieszczą; szczegóły kafelka są w jego podpowiedzi. Telefony zaczynają w trybie Minimalny, a telefon i komputer mają każdy swój wybór.

Jeśli połączenie z chmurą Lymow szwankuje, nagłówek mówi o tym uczciwie — „ponowne łączenie…” albo „inna aplikacja korzysta z tego konta”, gdy coś innego zajęło jedyne połączenie, na które pozwala Twoje konto (zobacz **[Rozwiązywanie problemów](Troubleshooting-pl)**).

## Mapa 🧰

Twoje prawdziwe strefy RTK, narysowane na zdjęciach satelitarnych lub mapie ulic.

- **Satelita** i **Mapa ulic** przełączają się niezależnie. Wyłącz **obie**, aby całkowicie ukryć tło i pokazać tylko strefy — w pełni offline i znacznie czytelniej przy wolnym połączeniu. Ten sam wybór dotyczy minimapy w widokach kamery.
- **🔓 Odblokuj zdjęcia** / **🔒 Zablokuj zdjęcia** — zdjęcia satelitarne są zwykle przesunięte o kilka stóp (ok. 1 m). Odblokuj, **przeciągnij zdjęcie**, aż pokryje się z Twoimi prawdziwymi strefami, a potem zablokuj je ponownie. **Twoje strefy nigdy się nie przesuwają — przesuwa się tylko obraz tła**. Dopasowanie to **jedno ustawienie na lokalizację i dostawcę zdjęć**: każda kosiarka na tym podwórku, każda przeglądarka, minimapy kamery i link na telefon używają tego samego (kosiarka nieprzypisana do lokalizacji dzieli jedno dopasowanie dla całego konta). Przy **dwóch lub więcej stacjach bazowych RTK** każda stacja bazowa ma własne dopasowanie *(v2.8.0)* — zobacz **[Wiele stacji bazowych RTK](RTK-and-Link-Heat-Maps-pl)**; etykieta obok kłódki mówi wtedy, dla której stacji bazowej jest dopasowane.
- Kosiarka, stacja dokująca i stacja bazowa RTK są rysowane w **rzeczywistym rozmiarze** (kosiarka ma 22 cale, ok. 56 cm, szerokości) i zachowują właściwy rozmiar podczas powiększania. Kosiarka płynnie przesuwa się między aktualizacjami GPS zamiast skakać.
- **Ikona 📷 kamery** (w prawym górnym rogu) otwiera widok na żywo bez opuszczania mapy. Kamera nie służy już tylko do oglądania: **Rozpocznij koszenie / Wstrzymaj / Wznów**, **Do stacji** (które przy usterce zmienia się w **⚠ Skasuj usterkę**) i **Anuluj zadanie** są bezpośrednio na obrazie, więc możesz zareagować na to, co widzisz — skasować usterkę, odesłać do stacji, anulować — bez zamykania kamery. Baner informuje, czy kosiarka zatrzymała się z powodu usterki. Przełącznik **Zostaw kamerę włączoną** (w okienku i w jego trybie pełnoekranowym) utrzymuje widok na żywo, gdy klikniesz w inne okno lub je zminimalizujesz, zamiast zatrzymywać go dla oszczędności danych — dotyczy tylko tej kamery, nigdy zdalnego sterowania, a na 4G nadal zużywa dane komórkowe, gdy okno jest ukryte.
- **🎯 Wyśrodkuj na kosiarce** (tuż pod ikoną kamery) przenosi mapę do kosiarki i ją przybliża — gdy mapa jest przesunięta, by objąć całą posesję, albo gdy jest przybliżona na strefę i nie widać maszyny. W Trybie floty, z kilkoma kosiarkami na jednej mapie, otwiera listę wyboru, aby wskazać, na której kosiarce wyśrodkować; kosiarka, która nie zgłosiła jeszcze pozycji na żywo, jest widoczna, ale wyszarzona. Przesuwa tylko mapę: kosiarka nie jest ruszana, a nakładki i dopasowanie zdjęć zostają bez zmian. Tylko **przybliża**, więc stuknięcie, gdy widok jest już blisko, wyśrodkowuje bez oddalania, i potem nie śledzi dalej kosiarki.

### Ustawienia mapy można zwinąć

Każdy element sterowania mapą znajduje się w jednym kontenerze **Ustawienia mapy** nad mapą — tło i zdjęcia (Satelita, Mapa ulic, dostawca, blokada zdjęć, dodatkowe mapy, odświeżanie) oraz nakładki (Skoszono, Mapa cieplna precyzji, Mapa cieplna łącza, Świeżość, Nanieś błędy na mapę). Zwija się do wiersza tytułu za pomocą ▸ obok nazwy. Zwinięcie ukrywa elementy sterowania, a nie to, co jest narysowane: włączona nakładka zostaje na mapie. *(v2.9.2)* Otwarty czy zamknięty jest zapisywany wspólnie dla wszystkich telefonów albo wszystkich komputerów, więc wszystkie Twoje telefony pokazują to samo; na telefonie na początek zamknięty. W trybie pełnoekranowym mapa wypełnia ekran, a te przełączniki są pod paskiem stanu.

### Nakładki mapy

### Wybór kosiarki

Lista rozwijana u góry wybiera, którą kosiarką steruje Toolkit — każda karta za nią podąża. Słowo po nazwie to osiągalność tej kosiarki. Od **v1.48.2** jest sprawdzana na nowo podczas korzystania z Toolkit, a gdy masz połączenie, pochodzi z danych faktycznie napływających z tej kosiarki; wcześniej była odczytywana raz przy uruchomieniu i nigdy więcej, więc kosiarka uśpiona w tamtej chwili mogła pokazywać **(offline)** przez cały czas działania Toolkit, mimo że jej dane na żywo były na ekranie. Jeśli stanu nie da się potwierdzić, wyświetlana jest sama nazwa zamiast słowa, za którym nie można ręczyć.

Rząd przełączników decyduje, co jest rysowane na wierzchu. Każdy z nich pamięta, czy był włączony.

| Nakładka | Co pokazuje |
|---|---|
| **Skoszono** | Obszar faktycznie skoszony, tak jak zgłasza go sama kosiarka — łącznie z pominiętymi płatami |
| **🛰 Mapa cieplna precyzji** | Jak dobry jest fix GPS/RTK na całej posesji |
| **📡 Mapa cieplna łącza** | Jak zdrowe jest radiowe łącze stacja bazowa RTK ↔ kosiarka w każdym miejscu |
| **Świeżość** | Każda strefa w kolorze zależnym od tego, ile czasu minęło od jej ostatniego pełnego koszenia |
| **📍 Nanieś błędy na mapę** | Stawia znacznik tam, gdzie kosiarka trafiła na wybrany kod usterki — w całej flocie |

**Mapa cieplna precyzji** i **Mapa cieplna łącza** mają własną stronę: **[Mapy cieplne RTK i łącza](RTK-and-Link-Heat-Maps-pl)**. **Świeżość** jest opisana w **[Kalendarz i planowanie](Calendar-and-Scheduling-pl)**.

### Nakładka Skoszono w szczegółach

To ta nakładka pokazuje **pominięte pasy i zakładki**.

- Maluje **teren, który kosiarka zgłasza jako skoszony** — nie przypuszczenie i nie cienki ślad próbkowanych punktów. Korzysta z własnego raportu kosiarki o skoszonym obszarze, tego samego, który rysuje aplikacja Lymow, a to obejmuje **nieskoszone płaty pozostawione w strefie**, które prześwitują, więc dokładnie widać, co zostało pominięte.
- **Nadąża na bieżąco, gdy koszenie wciąż trwa**, więc możesz patrzeć, jak trawnik się zapełnia, zamiast czekać na koniec koszenia.
- Tylko tam, gdzie kosiarka naprawdę kosi (wewnątrz Twoich stref), **na niebiesko** tam, gdzie przejeżdża przez kanał, i **nigdy** wewnątrz stref zakazanych ani na otwartym terenie.
- **Kolor pokazuje tylko to, co Twoja kosiarka zgłosiła jako skoszone.** Do v1.48.1 strefa była wypełniana w całości w chwili, gdy kosiarka zgłosiła jej ukończenie — co zakrywało teren, do którego kosiarka nigdy nie dotarła: wokół przeszkód, pominięte pasy, narożniki, w które nie mogła wjechać. Od **v1.48.2** takiego wypełnienia całej strefy już nie ma, więc ukończona strefa może pokazywać prawdziwe luki. To celowe: luka na mapie to luka na trawniku. Dotyczy to zarówno zwykłych koszeń, jak i koszeń na krzyż.
- Pokazuje **bieżącą sesję koszenia** i przetrwa wstrzymania oraz ładowania w trakcie koszenia.
- **Od v1.47 nowe koszenie czyści kolor tylko w strefach, które to koszenie faktycznie skosi** — niezależnie od tego, czy zostało uruchomione z Toolkit, z oficjalnej aplikacji, czy z harmonogramu. Skoś przód, a tył zostanie dokładnie taki, jaki był. Przed v1.47 każde koszenie czyściło całą mapę tej kosiarki.
- **Poprzeczny przejazd koszenia na krzyż jest malowany własnym kolorem** (domyślnie pomarańczowym), na wierzchu pierwszego przejazdu, więc pas, do którego jeszcze nie dotarł, nadal widać pod spodem jako skoszony i się wyróżnia. Kolor i jego przezroczystość ustawia się obok pola wyboru **Na krzyż** — zobacz [Ustawienia koszenia](Cutting-Settings-Explained-pl). Oba kolory zostają na mapie po koszeniu, także po anulowaniu i powrocie do stacji.
- **Próbka koloru** obok przełącznika to kwadracik na żywo pokazujący wybrany kolor; kliknij go, aby go zmienić. Twój wybór jest zapisywany dla wszystkich przeglądarek.
- **Przycisk 🗑️** ręcznie usuwa kolor. To usunięcie jest **trwałe** — kolor nie pojawi się później z powrotem i przetrwa ponowne uruchomienia — aż do następnego koszenia.
- **Wyłączenie** przełącznika **tylko ukrywa** kolor. Zapis trwa dalej w tle.
- Przechowywany **osobno dla każdej kosiarki** i przetrwa przesuwanie, powiększanie, ponowne połączenia, ponowne uruchomienia aplikacji i przełączanie kosiarek.

**Koszenia uruchomione z oficjalnej aplikacji Lymow.** Gdy koszenie zostanie uruchomione z oficjalnej aplikacji — albo przez ustawiony w niej harmonogram — kosiarka nigdy nie mówi Toolkit, które strefy obejmie to koszenie; zgłasza strefy dopiero, gdy je kończy. Koszeń uruchomionych z Toolkit to nie dotyczy. W praktyce: jeśli koszenie uruchomione z aplikacji zostanie anulowane w połowie, Toolkit nie wie, do której strefy należy ten częściowy kolor, więc jest on czyszczony przy starcie następnego koszenia, a nie zachowywany. Strefy, które zostaną ukończone, są zapisywane poprawnie w obu przypadkach.

### Nanieś błędy na mapę w szczegółach 🧰

Przełącznik **📍 Nanieś błędy na mapę** stawia kolorowy, klikalny **znacznik na mapie dokładnie w miejscu, w którym kosiarka trafiła na usterkę** — dzięki temu możesz pójść prosto do kłopotliwego miejsca na trawniku, zamiast zgadywać, gdzie wystąpił błąd.

- Otwórz jego **⚙️** i wybierz **kody błędów lub ostrzeżeń**, które Cię interesują (na przykład *E#44 — Zderzak zablokowany*). Lista to ten sam katalog usterek, który zgłasza kosiarka, więc nigdy się nie rozjedzie. Naciśnij **＋**, aby dodać kod, **✕**, aby go usunąć, a potem **Zapisz**.
- Kody i kolor znacznika są **globalne — dotyczą każdej kosiarki**. To Tryb floty: usterki każdej kosiarki pojawiają się na jednej wspólnej mapie, **na żywo**, a każda pinezka jest **podpisana kosiarką**, która ją zgłosiła (najedź na pinezkę lub ją stuknij, aby zobaczyć którą), więc nakładające się pinezki nigdy nie są niejednoznaczne.
- Każda usterka jest przypinana **tam, gdzie była kosiarka**, gdy wystąpiła — w tej samej pozycji co jej ikona na mapie *(v2.9)*. Gdy w tamtej chwili nie było pozycji, pinezka używa **ostatniej znanej pozycji** kosiarki i jest oznaczona jako **przybliżona** (przerywany obrys i `~` na etykiecie). Nigdy nie wymyśla pozycji.
- **Nanoszone jest każde wystąpienie** *(v2.9)*. Ten sam kod w tym samym miejscu łączy się w jedną pinezkę (**E16 ×3**, każdy raz w jej okienku); inne miejsce dostaje własną pinezkę.
- Usterki są nanoszone od chwili **włączenia nakładki**; starsze usterki nie są nanoszone wstecz. Pinezki **przetrwają przeładowania i ponowne uruchomienia**, także dla kosiarek, które nie są połączone.
- W Trybie floty z dwiema lub więcej stacjami bazowymi RTK pinezki przesuwają się razem ze strefami swojej kosiarki. Mapa bez pozycji GPS mówi, dlaczego nie może nanosić, a źródło usterek, które zawiedzie, też o tym informuje.
- Jeden **kolor znacznika** dla wszystkich usterek, ustawiany w ⚙️ jak inne kolory mapy i zapisywany dla wszystkich przeglądarek. Stuknij znacznik, aby zobaczyć kosiarkę, kod, czas i dokładną pozycję.

### Mapa pamięta, gdzie została zostawiona *(v1.47)*

Przesunięcie i powiększenie są zapamiętywane **osobno dla każdej kosiarki**, więc otwarcie Toolkit przywraca widok tam, gdzie był, zamiast przeskakiwać do całego podwórka. **Przycisk 🔄️**, bezpośrednio pod przyciskiem pełnego ekranu, ponownie ustawia widok na całe podwórko.

### Podgląd kąta koszenia ✔️

Gdy zaznaczysz kilka stref naraz, podglądy kąta koszenia i koszenia na krzyż rysują **własny kąt każdej strefy**, zamiast narzucać jeden wspólny kąt wszystkim — dzięki temu podgląd szachownicy dla wielu stref jest naprawdę dokładny.

### Wybieranie stref do koszenia ✅

Stuknij strefy na mapie, aby je zaznaczyć.

- **Żadnych sztucznych ograniczeń.** Toolkit pozwala zaznaczyć i skosić **dowolną** strefę — także strefy z więcej niż jednej mapy i strefy właśnie scalone w oficjalnej aplikacji, które nie mają jeszcze nazwy. Nie wyszarza ani nie blokuje stref jako „nieosiągalnych”. Strefę można kosić zawsze, gdy **kosiarka** ma ją włączoną — to ta sama zasada, której używa oficjalna aplikacja. Jeśli kosiarka naprawdę nie może gdzieś dojechać, to *ona* zgłasza „Strefa nieosiągalna” — ta decyzja należy do oprogramowania układowego Lymow, nie do Toolkit.
- **Zmiana nazwy strefy — bez Bluetooth.** Zaznacz jedną strefę i naciśnij **Zmień nazwę strefy**. Nowa nazwa trafia do kosiarki przez chmurę (tym samym kanałem, którego używa oficjalna aplikacja), a Toolkit **odczytuje mapę z powrotem**, aby potwierdzić, że zmiana weszła, zanim powie, że gotowe. Przydatne do nazwania świeżo scalonej strefy. Nowa nazwa jest widoczna także w oficjalnej aplikacji.

Więcej: **[Mapy, strefy i kopie zapasowe](Maps-Zones-and-Backups-pl)**.

## Pływający pasek sterowania 🧰 — to porusza prawdziwą kosiarką

Trzy duże przyciski przypięte do dołu ekranu, więc zostają na miejscu podczas przewijania:

- **Rozpocznij koszenie / Wstrzymaj / Wznów** — jeden przycisk, który podąża za stanem kosiarki. Jeśli koszenie **przerwało się w połowie** — kosiarka wróciła się naładować albo jej własny powrót przy błędzie odesłał ją do stacji — przycisk pokazuje **Wznów**, a nie Rozpocznij koszenie, bo zadanie nie jest ukończone. (Rozpocznij koszenie w tej sytuacji zaczęłoby zupełnie nowe koszenie i porzuciło resztę pracy.) Gdy kosiarka **jedzie do stacji**, jedyną opcją jest **Wstrzymaj**.
- **🏠 Do stacji** — odsyła ją do domu, oferując *Do stacji — doładuj i wznów* lub *Do stacji i anuluj — wróć do domu, porzuć zadanie*. Automatycznie zmienia się w **⚠ Skasuj usterkę**, gdy kosiarka ma błąd, więc możesz go skasować z tego samego miejsca.
- **Anuluj zadanie** — zatrzymuje koszenie tam, gdzie jest, bez powrotu do stacji. Pozostaje dostępne dla nieukończonego koszenia stojącego w stacji, więc możesz je porzucić zamiast wznawiać.

Nieukończone koszenie jest też pokazywane jako **Koszenie w oczekiwaniu** z informacją, jak daleko doszło, zamiast wyniku poprzedniego koszenia.

**Alerty na tej stronie dotyczą tylko błędów** — błędów i ostrzeżeń z kosiarki oraz prób Toolkit, by je skasować i wznowić pracę. Rutynowe zdarzenia (start koszenia, powrót do stacji, zapisane ustawienia) trafiają do **[Dziennika zdarzeń](Advanced-Data-Tab-pl)** i Ci nie przerywają.

Każda ważna czynność (Start, Anuluj, Do stacji) najpierw prosi o szybkie potwierdzenie, a potwierdzenia pojawiają się na **środku ekranu**, więc nic ich nie zasłoni.

## Ustawienia kosiarki — obok mapy ✂️

Cztery ustawienia, z którymi odbywa się każde koszenie, mają własną kolumnę **po prawej stronie mapy** na szerokim ekranie (pod nią na telefonie): **Wysokość koszenia**, **Prędkość noży** (Eco / Standard / Power / Turbo jako cztery przyciski), **Prędkość koszenia** i **Odstęp ścieżek**. **Zapisz** pyta: **Wybrane strefy** czy **Wszystkie strefy**, gdy są zaznaczone strefy; bez zaznaczenia zapisuje do wszystkich stref *(v2.10.3)*. Zanim powie, że wartości weszły, odczytuje je z powrotem z kosiarki. Gdy wyświetlany jest widok **Tabela** w Ustawieniach koszenia *(v2.14.5)*, ta kolumna jest ukryta — jej cztery ustawienia to pierwsze kolumny tabeli — a mapa i tabela zajmują całą szerokość; podczas koszenia zostaje tylko **Tylko to koszenie**. Kolumna wraca po przełączeniu na Formularz lub zamknięciu panelu.

### Tylko to koszenie *(v2.13.1)* ✅

Gdy trwa koszenie, na górze Ustawień kosiarki jest panel **Tylko to koszenie**: **Wysokość koszenia**, **Prędkość noży** i **Prędkość koszenia** dla trwającego koszenia — każdej strefy w nim — bez zmieniania zapisanych ustawień stref. To odpowiednik ustawień „zadanie w toku” z oficjalnej aplikacji. Naciśnij **Zastosuj do tego koszenia**: jeśli kosiarka kosi, Toolkit **wstrzymuje ją, wprowadza zmianę i wznawia**; jeśli jest już wstrzymana, zmiana zostaje zastosowana, a kosiarka **pozostaje wstrzymana**, aż ją wznowisz, kiedy zechcesz. Panel mówi, czy kosiarka **przyjęła, czy odrzuciła** zmianę — decyduje kosiarka, Toolkit nigdy nie mówi po prostu „wysłano”. Jeśli kosiarka zatrzymała się z powodu usterki, najpierw trzeba skasować usterkę.

## Ustawienia koszenia ✂️

Pole **Koszenie i planowanie** — pod mapą na szerokim ekranie, po Ustawieniach kosiarki na telefonie — zawiera przycisk **Parametry koszenia**, **Zaplanuj koszenie**, **Wiele przejazdów (nadrabianie)** i **Dostosuj przesunięcie kąta koszenia**. Parametry koszenia otwierają wszystko inne o tym, *jak* kosiarka kosi, w czterech grupach, które rozwija się i zwija za pomocą ▸ obok ich nazw — **Wzór koszenia** (wzór, kąt, kolejność koszenia, podgląd pasów na żywo), **Przeszkody**, **Obwód** (okrążenia krawędzi i kierunek) oraz **Ustawienia kanału**. Każda grupa pamięta na tym urządzeniu, czy była otwarta. Jeden przycisk **Zapisz** zachowuje zmiany, a kosiarka używa ich od następnego koszenia.

**Formularz czy Tabela** *(v2.13)*: przełącznik na górze Ustawień koszenia. **Formularz** to panel opisany powyżej. **Tabela** pokazuje każdą strefę jako wiersz, a każde ustawienie koszenia jako kolumnę, z wierszem **Wszystkie strefy** na górze, dzięki czemu możesz porównywać strefy i zmieniać kilka naraz — naciśnij Zapisz, a każda zmieniona komórka trafi do swojej strefy, a zmiana w wierszu Wszystkie strefy do każdej strefy. Własna wartość strefy jest oznaczona na zielono, niezapisana komórka na pomarańczowo (licznik obok przełącznika mówi, ile ich jest), a kąt koszenia na krzyż jest widoczny tylko w wierszu Szachownica. Stuknij nazwę kolumny (na telefonie nazwę ustawienia), aby **posortować** strefy według niej, i stuknij ponownie, aby odwrócić kolejność *(v2.14.5)*; albo przeciągnij strefę za uchwyt **⇅** tam, gdzie chcesz. Kolejność jest zapamiętywana dla każdej przeglądarki i telefonu i nie zmienia kolejności, w jakiej kosi kosiarka. Najedź na nazwę strefy lub ją stuknij, aby zobaczyć **jej linie koszenia** pod kątem pokazanym w tabeli; gdy zmieniasz jej Kąt pasów, Wzór lub Kąt koszenia na krzyż, rysunek stoi obok pola i podąża za tym, co wpisujesz — na telefonie nad klawiaturą *(v2.14.5)*. Na telefonie siatka obraca się na bok, z przypiętymi nazwami ustawień; w Trybie floty każda kosiarka dostaje własną tabelę. Wybór jest zapamiętywany.

Jest jedna zasada, która decyduje, czy ustawienie zapisuje się do konkretnych stref, czy do wszystkiego — warto ją zrozumieć, zanim cokolwiek zmienisz:

👉 **[Ustawienia koszenia — wyjaśnienie](Cutting-Settings-Explained-pl)**

## Koszenie w wielu przejazdach (nadrabianie) ⧉ 🧰

Na wysoką lub zarośniętą trawę: skoś zaznaczone strefy **kilka razy w jednym przebiegu**, każdy przejazd na **własnej wysokości koszenia**, aby obniżać trawę stopniowo, zamiast ją zdzierać do gołej ziemi.

- Włącz **⧉ Wiele przejazdów (nadrabianie)** pod elementami sterowania mapą.
- Przeciągnij **Liczba przejazdów** (1–9) — pojawi się tyle pasków wysokości koszenia, po jednym na przejazd.
- Opcjonalnie zaznacz **Koś każdy przejazd pod innym kątem**, aby uzyskać czystsze wykończenie w kratkę.
- **Obwód (krawędź)** decyduje, kiedy koszona jest krawędź: **Każdy przejazd (zalecane)** (domyślnie), **Tylko pierwszy przejazd** lub **Tylko ostatni przejazd**.
- Każdy przejazd może mieć też własny **odstęp ścieżek**, **prędkość koszenia**, **prędkość noży** i **wzór** — nie tylko wysokość. Każdy przejazd jest ustawiany na kosiarce i potwierdzany, zanim zacznie kosić, a jeśli przejazdu nie da się ustawić, przebieg **zatrzymuje się i mówi, które ustawienie zawiodło**, zamiast kosić z ustawieniami poprzedniego przejazdu.
- Naciśnij **Rozpocznij koszenie**. Przebieg działa **na Twoim komputerze** — możesz zamknąć stronę. Karta postępu pokazuje **Przejazd X/N** i ogólny procent.
- **Między przejazdami kosiarka nie wraca do stacji.** Zwykle kosiarka wraca do stacji, gdy tylko koszenie się kończy; między przejazdami taka jazda nic nie kosi, więc Toolkit zaczyna następny przejazd tam, gdzie kosiarka stoi. Jeśli bateria jest naprawdę słaba, kosiarka może jak zwykle pojechać się naładować.
- Zapisane wysokość i kąt koszenia są **automatycznie przywracane**, gdy przebieg się skończy lub zostanie anulowany.
- **Godziny Nie przeszkadzać** *(v2.13)*: jeśli zaczną się w trakcie przebiegu, własne zadanie kosiarki zostaje nietknięte (kosiarka parkuje na te godziny), następny przejazd czeka, aż się skończą, a jeśli kosiarka kilka minut po ich końcu nie ruszy sama, Toolkit wysyła ją z powrotem, aby dokończyła. Dziennik zdarzeń podaje, kiedy zaczęły się te godziny.

## Użyj wielu map 🧩 🧰

Nałóż strefy innej zapisanej mapy na bieżącą, stuknij strefy na **obu** mapach w wybranej kolejności i skoś je wszystkie w jednym przebiegu. Obie mapy muszą używać tej samej stacji dokującej i stacji bazowej RTK, aby się pokrywały. Oficjalna aplikacja w ogóle nie potrafi kosić na kilku mapach. Zobacz **[Mapy, strefy i kopie zapasowe](Maps-Zones-and-Backups-pl)**.

## Bezpieczeństwo przy wielu kosiarkach 🔒 🧰

Jeśli masz więcej niż jedną kosiarkę, mapa każdej z nich jest trzymana osobno. Po przełączeniu kosiarki widać **„Wczytywanie bieżącej mapy tej kosiarki…”**, dopóki nie dotrze jej własna mapa na żywo, więc polecenie nigdy nie zostanie wysłane na podstawie mapy innej kosiarki — co mogłoby sprawić, że robot zgubi swoją pozycję.

## Ukończenie, historia i powiadomienia 🧰

- **Dokładne ukończenie.** Gdy koszenie się kończy, Toolkit odczytuje **własny raport kosiarki z końca zadania** — dzięki temu dostajesz dokładny procent ukończenia oraz stan **Ukończono** lub **Anulowano**, a nie szacunek. Każde zakończone koszenie (procent, powierzchnia, czas pracy) jest zapisywane w Twojej historii.
- **Powiadomienia** w chwili, gdy kosiarka zaczyna kosić, wstrzymuje się, wznawia pracę, wraca do stacji lub zaczyna się ładować — oraz własne alerty kosiarki, takie jak wykryty deszcz → powrót do stacji, problemy z ładowaniem i dostępne nowe oprogramowanie układowe.

## Diagnostyka na żywo 🧰

Pod mapą: **stan silników i noży** (przegrzanie, zablokowanie/opór, przetężenie, utknięcie, uniesienie/przechylenie) prostym językiem, a do tego odczyty **RTK/GPS** oraz **sieci/komórkowe**. Pełny zestaw jest na karcie **[Dane zaawansowane](Advanced-Data-Tab-pl)**.
