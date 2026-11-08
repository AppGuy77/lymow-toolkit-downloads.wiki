🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt) · [🇨🇳 简体中文](RTK-and-Link-Heat-Maps-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](RTK-and-Link-Heat-Maps-hr) · [🇸🇮 Slovenščina](RTK-and-Link-Heat-Maps-sl) · [🇳🇴 Norsk bokmål](RTK-and-Link-Heat-Maps-nb) · [🇲🇾 Bahasa Melayu](RTK-and-Link-Heat-Maps-ms) · [🇮🇳 தமிழ்](RTK-and-Link-Heat-Maps-ta)

# Mapy cieplne RTK i łącza

Dwie niezależne nakładki cieplne na mapie, każda z własnymi ustawieniami ⚙️. Możesz pokazać jedną, obie albo żadnej. Są 🧰 dostępne tylko w Toolkicie, powstają z **każdego Twojego koszenia** i **nie zwiększają ruchu w chmurze** — te dane i tak już płyną.

Odpowiadają na dwa różne pytania, a wiedza, która jest która, oszczędza mnóstwo zgadywania.

## 🛰 Wiele stacji bazowych RTK *(v2.7.1)* 🧰

Jeśli używasz **więcej niż jednej stacji bazowej RTK** — drugiej dla odległej części posesji albo bazy, którą przenosisz między miejscami — każda zapisana mapa została zmierzona względem **jednej konkretnej bazy**. Kosiarka nie zapisuje której, więc przywrócenie mapy mogło zostawić kosiarkę powiązaną z niewłaściwą bazą: kosiłaby wtedy **przesunięta o odległość między obiema bazami**, zgłaszała błąd niezgodności bazy i rysowała mapy cieplne w złym miejscu.

**Ustawienia → Wiele RTK** rozwiązuje ten problem:

- Wyświetla listę Twoich **baz**. Ta, którą zgłasza kosiarka, już tam jest — nadaj jej **nazwę**, którą rozpoznasz (pola numerów seryjnych są na tyle szerokie, że da się je odczytać). Pozostałe dodaj po numerze seryjnym i nazwie.
- Pozwala **przypisać każdą zapisaną mapę do bazy**. Każda mapa, której **kopię zapasową robisz w Toolkicie**, dostaje znacznik bazy, na której powstała, więc uzupełnia się sama; starsze mapy ustawiasz raz ręcznie.
- Przy **przywracaniu** i przy **każdym przełączeniu w przebiegu wielu map** Toolkit **wiąże bazę mapy, zanim kosiarka zacznie kosić**, dzięki czemu jej pozycja i obie mapy cieplne się zgadzają.
- Baza jest przełączana tylko, **gdy kosiarka stoi w stacji** *(v2.8.0)*: przywracanie poza stacją zostaje odrzucone z komunikatem, a przebieg wielu map najpierw odsyła kosiarkę do domu — przełączenie bazy na trawniku mogłoby umieścić ją poza jej mapą.
- **Zdjęcia satelitarne dla każdej bazy** *(v2.8.0)*. Każda baza umieszcza Twoje mapy na zdjęciu satelitarnym nieco inaczej, więc każda baza ma **własne dopasowanie zdjęć dla każdego dostawcy zdjęć**. Każdy wiersz bazy mówi, czy jest dopasowana dla dostawcy widocznego na ekranie, a **Dopasuj zdjęcia** robi kopię zapasową bieżącej mapy kosiarki, wczytuje jedną z map tej bazy (kosiarka w stacji) i otwiera mapę odblokowaną z banerem: przeciągnij zdjęcie na miejsce i naciśnij **🔒 Zablokuj zdjęcia**. Potem proponuje następną bazę albo przywrócenie Twojej zwykłej mapy. Przełączenie bazy samo przełącza dopasowanie — także w Trybie floty, gdzie zdjęcia podążają za bazą wybranej kosiarki, a obrysy wszystkich pozostałych kosiarek są odpowiednio przesuwane. Baza, której nie dopasowano, używa dopasowania lokalizacji; dopasowanie sprzed v2.8.0 zostaje zachowane dla bazy, na której była wtedy kosiarka.
- Ta strona pokazuje **pełny numer seryjny** każdej bazy; dziennik zdarzeń pokazuje tylko jego ostatnie 4 znaki.
- Mapa **bez przypisanej bazy** zachowuje bazę, na której kosiarka jest teraz — na posesji z jedną bazą nic się nie zmienia i ta strona w ogóle nie jest Ci potrzebna.

Chodzi tu tylko o to, *której* bazy kosiarka słucha. To, gdzie ta baza jest *osiągalna*, pokazuje **Mapa cieplna łącza** poniżej.

## Najpierw: dwie rzeczy, które mogą pójść źle

Twoja kosiarka ustala swoją pozycję za pomocą **RTK GPS**: odbiera sygnały satelitarne *oraz* strumień korekt z Twojej **stacji bazowej RTK**, przesyłany przez **łącze radiowe LoRa**. Oba muszą działać.

| Nakładka | Na jakie pytanie odpowiada | Typowa przyczyna złego obszaru |
|---|---|---|
| 🛰 **Mapa cieplna precyzji** | *Czy kosiarka widzi tu niebo wystarczająco dobrze?* | Drzewa, budynki, ogrodzenia, sygnał odbijający się od ścian |
| 📡 **Mapa cieplna łącza** | *Czy kosiarka wciąż słyszy tu stację bazową?* | Odległość, ukształtowanie terenu, ściana lub skarpa między bazą a kosiarką |

**Kosiarka, która wyjeżdża poza granice, ma zwykle problem z łączem, a nie z precyzją.** Gdy łącze radiowe się zrywa, korekty przestają docierać i pozycja dryfuje.

## 🛰 Mapa cieplna precyzji

Kolorowa siatka pokazująca, jak dobry jest **fix pozycji satelitarnej (RTK)** na całej Twojej posesji — ostry / pogorszony / słaby.

Użyj jej, aby:

- **Wybrać miejsce dla bazy RTK.** Przestaw ją, skoś, porównaj. To najszybszy sposób, by znaleźć naprawdę lepsze miejsce zamiast zgadywać.
- **Znaleźć problematyczne zakątki** — tę jedną rabatę pod drzewami, gdzie kosiarka zawsze zaczyna się gubić.
- **Zdecydować, gdzie poluzować, a gdzie zaostrzyć limity** (poniżej).

## 📡 Mapa cieplna łącza

Jak zdrowe jest **łącze radiowe baza ↔ kosiarka** w każdym miejscu. To ona znajduje **strefy bez łączności** i rzeczywiste **granice zasięgu i terenu** Twojej instalacji.

Jeśli odległy róg jest tu stale czerwony, żadne strojenie GPS nie pomoże — kosiarka po prostu nie słyszy tam swojej bazy. Ustaw bazę wyżej lub bardziej centralnie albo pogódź się z tym, że ten róg wymaga innego podejścia.

## Jak je odczytywać

**Przechowuj przez (dni)** *(v2.9.2, Mapa ⚙️)*: Mapa cieplna łącza i Mapa cieplna precyzji przechowują dane z ostatnich 1–365 dni (30, jeśli tego nie zmienisz); starsze odczyty są usuwane co godzinę.

- Obie przypisują **większą wagę niedawnym przejazdom**, więc **trwała** martwa strefa wyraźnie się wyróżnia, a jednorazowy wyskok blednie. To celowe — dzięki temu jedno złe popołudnie nie plami mapy na zawsze.
- **Najedź kursorem w dowolne miejsce**, aby odczytać dokładne wartości dla tego punktu.
- **Wybierz własne kolory** dla każdego pasma z palety — bez wpisywania kodów hex.
- Rysują tylko tam, **gdzie kosiarka faktycznie jechała**. Puste obszary oznaczają brak danych, a nie dobre dane.

## 📡 Automatyczny dziennik zerwań 🧰

Jeśli Twoja kosiarka **losowo traci łącze RTK i przechodzi w tryb offline** — a potem wraca po kilku minutach, czasem po wyjechaniu poza granice — ta funkcja to wyłapie.

Toolkit **sam zapisuje każde zerwanie i odzyskanie łącza**, wraz z:

- **znacznikiem czasu**
- **miejscem**, w którym to się stało
- **wartościami łącza** w tym momencie

Dzięki temu rzadkie, losowe zerwanie zostaje zarejestrowane **bez siedzenia przed ekranem diagnostyki i czekania na nie**. Odczytasz je w oknie **Mapa cieplna łącza ⚙️**.

To najprzydatniejsza rzecz, jaką możesz dołączyć do zgłoszenia problemu „moja kosiarka ciągle przechodzi w tryb offline”.

## 🛰 Limity precyzji RTK dla poszczególnych stref 🧰

Możesz ustawić, **jak precyzyjny musi być fix GPS, zanim Toolkit wstrzyma kosiarkę** — i ustawić to **osobno dla każdej strefy lub kanału**.

Dlaczego to ważne: jeden globalny próg zmusza do niemożliwego wyboru, jeśli Twoja posesja jest zróżnicowana. Wystarczająco ostry dla pasa przy drodze oznacza, że kosiarka ciągle staje na otwartym polu; wystarczająco luźny dla pola oznacza brak realnej ochrony tam, gdzie ma ona znaczenie.

Dlatego:

- **Luźniej** na szerokich, otwartych obszarach, gdzie chwilowy dryf jest nieszkodliwy.
- **Ostrzej** w pobliżu drogi, uskoku, stawu albo rabaty kwiatowej.
- Tam, gdzie strefy **nakładają się**, obowiązuje **najostrzejszy** limit.
- Istnieje **promień wokół stacji, w którym sprawdzanie jest pomijane**, bo tuż przy stacji fix jest zwykle słaby — bez tej strefy tolerancji zabezpieczenie nigdy nie pozwoliłoby kosiarce wyjechać.

**Jak go ustawić:** **najpierw** zaznacz strefy lub kanały na mapie, potem otwórz ⚙️, ustaw wartość i naciśnij **Zapisz limit dla wybranych**. Zapisane wpisy pokazują znaczek 📍, gdy najedziesz na nie kursorem na mapie. **Usuń nadpisanie z wybranych** przywraca im limit globalny. Gdy nic nie jest zaznaczone, ustawiana wartość *jest* limitem globalnym.

### Ustawianie wartości

Limit i promień wokół stacji ustawiasz **przyciskami ▼ ▲ z polem, w które można wpisać wartość**, a nie suwakiem. Przytrzymaj przycisk, aby zmieniać szybko; krok jest tym drobniejszy, im mniejsza liczba, więc w 0,05 m trafisz równie łatwo jak w 87 m — czego suwak obejmujący cały zakres nigdy by nie umożliwił, zwłaszcza kciukiem.

**Limit sięga 100 m; promień wokół stacji sięga 15 m.** Limit 100 m brzmi absurdalnie jak na trawnik i dla trawnika takie jest. Istnieje dla stacji w garażu, stodole albo schowanych za domem, gdzie kosiarka może zgłaszać *dziesiątki metrów* niepewności, dopóki nie wyjedzie na otwartą przestrzeń. Ustawienie tak wysokiego limitu oznacza w praktyce „nie pilnuj tutaj” — co jest dokładnie tym, czego chcesz w miejscu, w którym kosiarka i tak nawiguje za pomocą kamery.

> **Jeśli gdzieś jest ustawiony luźny limit, a kosiarka i tak się wstrzymuje**, upewnij się, że masz v1.39 lub
> nowszą. Wcześniej bardzo słaby odczyt sprawiał, że Toolkit brał pod uwagę większość posesji naraz,
> a potem stosował najostrzejszy limit, jaki gdziekolwiek znalazł — więc luźny limit ustawiony dla tego konkretnego
> miejsca nigdy nie mógł zadziałać. Teraz wygrywa limit dla miejsca, w którym kosiarka faktycznie się znajduje.

## 📡 Wstrzymywanie przez łącze (LoRa) dla poszczególnych stref 🧰

Ta sama idea, zastosowana do **łącza radiowego** — i dla większości osób ta jest przydatniejsza.

Martwe punkty LoRa wynikają z **ukształtowania terenu**, a nie z Twojego trawnika. Za szopą, w dole skarpy, za kamiennym murem: łącze zrywa się tam za każdym razem, a w wielu takich miejscach kosiarka nadal doskonale śledzi trasę dzięki kamerze. Zatrzymywanie koszenia w takim miejscu to nie bezpieczeństwo, tylko przerwa. Ale dwie strefy dalej, przy drodze, zerwane łącze naprawdę jest powodem do zatrzymania.

Dlatego każda strefa i każdy kanał zachowuje Twoje globalne zachowanie, chyba że nadasz mu jedno z dwóch nadpisań:

| Zachowanie | Co się tam dzieje |
|---|---|
| *Bez nadpisania* (domyślnie) | Używa Twojego globalnego ustawienia zabezpieczenia łącza. **Usuń nadpisanie z wybranych** przywraca tu dane miejsce |
| **Tylko przy całkowitym zerwaniu (ignoruj słabe)** | Prawdziwe zerwanie nadal wstrzymuje; samo *słabe* łącze jest **tutaj** ignorowane |
| **Nigdy nie wstrzymuj tutaj** | Zabezpieczenie łącza jest w tym miejscu całkowicie wyłączone |

- Zaznacz strefy/kanały na mapie, otwórz okno 📡 **Mapa cieplna łącza ⚙️**, wybierz **Zachowanie dla wybranych** i naciśnij **Zapisz zachowanie dla wybranych**. Zapisane miejsca pokazują znaczek 📡 po najechaniu kursorem.
- Tam, gdzie kosiarka mogłaby być w kilku miejscach naraz, obowiązuje **najostrzejszy** wybór — wyjątek nigdy nie unieważnia ostrzejszego sąsiada.
- Ustawienie dla strefy może być tylko *luźniejsze* niż globalne, nigdy ostrzejsze.
- **Pomiń przy stacji** działa także tutaj, z tego samego powodu co przy zabezpieczeniu precyzji: stacja w budynku to stały martwy punkt, a wstrzymanie tam unieruchamia kosiarkę w jedynym miejscu, z którego musi umieć wyjechać.

> **Zacznij wąsko.** Wyłącz z ochrony konkretny martwy punkt potwierdzony na Mapie cieplnej łącza — a nie
> całą połowę posesji. Zabezpieczenie istnieje, bo kosiarka, która traci korekty, może wyjechać
> poza granice, a każdy wyjątek to miejsce, w którym nic jej przed tym nie chroni.

Zabezpieczenia, które na tej podstawie działają — wstrzymując i wznawiając koszenie — opisuje strona **[Zabezpieczenia i automatyczne odzyskiwanie](Safety-Guards-and-Auto-Recovery-pl)**.

## Praktyczny sposób pracy

1. **Koś normalnie przez tydzień lub dwa.** Pozwól obu mapom cieplnym się wypełnić.
2. **Najpierw spójrz na Mapę cieplną łącza.** Każdy stale zły obszar to problem z ustawieniem bazy albo z terenem — napraw to, zanim zaczniesz stroić cokolwiek innego.
3. **Potem spójrz na Mapę cieplną precyzji.** Trwale słabe obszary pod drzewami lub przy domu to fizyka; zaplanuj wszystko z ich uwzględnieniem.
4. **Ustaw limity precyzji dla poszczególnych stref** — ostre tam, gdzie błąd jest kosztowny, luźne tam, gdzie nie jest.
5. **Wyłącz z ochrony potwierdzone martwe punkty LoRa** — te, które Mapa cieplna łącza za każdym razem pokazuje na czerwono i gdzie wiesz, że kosiarka radzi sobie dobrze. Najpierw użyj *Tylko przy całkowitym zerwaniu (ignoruj słabe)*; po *Nigdy nie wstrzymuj tutaj* sięgaj tylko tam, gdzie nawet całkowite zerwanie nie sprawia kłopotów.
6. **Włącz zabezpieczenia** w oknie ⚙️ każdej mapy cieplnej, aby kosiarka faktycznie się wstrzymywała, zamiast kosić na ślepo. Każde zabezpieczenie działa samodzielnie — nic w Ustawieniach nie musi być do tego włączone, a okno pokazuje na żywo, co zabezpieczenie widzi i co by zrobiło.
7. **Sprawdź dziennik zerwań** po każdym incydencie typu „znowu przeszła w tryb offline”.

## Powiązane

- Wartości na żywo i rejestrator RTK: **[Dane zaawansowane](Advanced-Data-Tab-pl)**
- Co wstrzymuje i wznawia koszenie: **[Zabezpieczenia](Safety-Guards-and-Auto-Recovery-pl)**


## 🛰 Obszary Float i Brak fix *(v1.46)*

Dwa dodatkowe kolory obok trzech kolorów precyzji, włączane razem przełącznikiem **Pokaż obszary Float / Brak fix**. Odpowiadają na inne pytanie niż kolory precyzji: nie *jak dokładny był fix*, lecz *czy w ogóle był użyteczny fix*.

- **Fix Float** — kosiarka uzyskała tam tylko częściowy fix, około 40 cm zamiast centymetrów. Zwykle przez drzewa, ścianę lub dach ograniczające jej widok nieba.
- **Brak fix** — brak rozwiązania RTK: albo nic z satelitów, albo tylko zwykły GPS z dokładnością do metrów — równie bezużyteczny przy koszeniu przy granicy.

**Przed v1.46 miejsca bez fix nigdy nie były zapisywane.** Nie mają odczytu precyzji do zapisania, więc mapa po prostu je pomijała — co oznaczało, że brakowało właśnie tego, co najbardziej warto zobaczyć. Teraz są zapisywane i **nie** wpływają na średnią ani najgorszą wartość precyzji pokazywaną w ustawieniach mapy cieplnej, bo nigdy nie mierzyły precyzji.

Oba kolory są rysowane **na wierzchu** kolorów precyzji, więc obszar bez fix nigdy nie jest pod nimi ukryty. Działają też samodzielnie: wyłącz mapę cieplną precyzji, zostaw te kolory włączone, a widoczne będą tylko obszary Float i Brak fix.
