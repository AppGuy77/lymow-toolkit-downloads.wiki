🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt) · [🇨🇳 简体中文](Cutting-Settings-Explained-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Cutting-Settings-Explained-hr) · [🇸🇮 Slovenščina](Cutting-Settings-Explained-sl) · [🇳🇴 Norsk bokmål](Cutting-Settings-Explained-nb) · [🇲🇾 Bahasa Melayu](Cutting-Settings-Explained-ms) · [🇮🇳 தமிழ்](Cutting-Settings-Explained-ta)

# Objaśnienie ustawień koszenia

Otwórz **Ustawienia koszenia** z mapy na **[karcie Przegląd](Overview-Tab-pl)**. Wszystko to
suwaki (wygodne na telefonie), z **podglądem kąta koszenia na żywo**, który rysuje pasy koszenia na Twoich
strefach, gdy przeciągasz.

Jeden przycisk **Zapisz** zapisuje to, co zmienisz, a Twoje wybory są **zapamiętywane** —
nie wracają do starych wartości i przetrwają nawet nową przeglądarkę.

**Widok tabeli** *(v2.13)*: przełącznik **Formularz / Tabela** na górze pokazuje każdą strefę jako wiersz, a każde ustawienie jako
kolumnę, z wierszem **Wszystkie strefy** na samej górze. Zmień wybrane komórki i naciśnij Zapisz — każda zmieniona komórka trafia do swojej
strefy, a zmiana w wierszu Wszystkie strefy do każdej strefy. Własna wartość strefy jest oznaczona na zielono, niezapisana komórka na pomarańczowo. Stuknij
nazwę kolumny (na telefonie nazwę ustawienia), aby posortować według niej strefy, albo przeciągnij strefę za uchwyt **⇅** (to kolejność
wyświetlania; nie zmienia kolejności, w jakiej kosi kosiarka). Najedź na nazwę strefy lub ją stuknij, aby zobaczyć jej linie koszenia; podążają one
za kątem, gdy go wpisujesz *(v2.14.5)*.

> **Nic tutaj nie zmienia koszenia, które już trwa.** *(v1.47.1)* Kosiarka zapisuje te
> ustawienia i używa ich od **następnego** koszenia — tak działa maszyna, to nie jest ograniczenie
> Toolkita. Aby wypróbować inne ustawienie na trawie, którą kosisz teraz: zatrzymaj koszenie, zapisz i
> uruchom je ponownie. Wcześniejsze wersje miały przycisk **Zastosuj w kosiarce**, który sugerował coś innego; został
> usunięty, razem z podziałem na ustawienia „na żywo” i „mapy”.

---

## 🔑 Jedna zasada, która decyduje, dokąd trafia ustawienie

> **Nic nie zaznaczono → ustawienia są GLOBALNE, dla wszystkich stref.**
> **Zaznaczono strefy na mapie → tylko wartości RÓŻNIĄCE SIĘ od globalnych stają się
> własnymi ustawieniami tych stref.** Wszystko inne nadal podąża za ustawieniami globalnymi.

To ta sama zasada, której używa oficjalna aplikacja. Obejmuje wysokość, prędkość, kąt, wzór, koszenie na krzyż,
odstęp, obwód i ustawienia przeszkód.

**Zaznaczono kilka stref — każda zachowuje własne** *(v2.8.5)*: każde ustawienie pokazuje **Własne** (własne ustawienie strefy, zapisane w
kosiarce), **Globalne** (strefa podąża za globalnym) albo **Mieszane** (zaznaczone strefy się różnią — każda zachowuje własne, dopóki
nie zmienisz tego ustawienia). **↺ Użyj globalnych** przywraca jedno ustawienie zaznaczonych stref do wartości globalnej; najpierw pyta.

**Zapisz zadaje jedno pytanie** *(v2.10.3)*: przy zaznaczonych strefach — **Wybrane strefy** (ustawienia dostają tylko te strefy) albo
**Wszystkie strefy** (każda strefa dostaje zmienione ustawienia, także strefa, która miała własną wartość któregoś z nich; jej
pozostałe własne ustawienia zostają). Gdy nic nie zaznaczono, Zapisz trafia do wszystkich stref bez pytania. Zapisywane są tylko zmienione
ustawienia, a odpowiedź kosiarki jest odczytywana z powrotem.

**To, co zmienisz, zostaje tak, jak ustawisz** *(v2.12.1)*: panel często się odświeża — nowy raport z kosiarki, nowe
zaznaczenie — i nigdy nie nadpisuje kontrolki, którą właśnie edytujesz; pozostałe kontrolki nadal podążają za kosiarką. Tylko Zapisz
albo przeładowanie strony porzuca Twoją edycję. Zapis **Wszystkie strefy** jest potwierdzany z kosiarką strefa po strefie, a panel
od razu pokazuje nową wartość.

**Koszenie z niezapisanymi zmianami** *(v2.10.3)* pyta: **Koś ze zmianami** (tylko to koszenie — Twoje zapisane ustawienia
wracają po nim), **Koś jak zapisano** (Twoje zmiany pozostają niezapisane), **Zapisz do wybranych stref i koś** (tylko przy zaznaczonych
strefach) albo **Zapisz do wszystkich stref i koś**, a ostatni wiersz podaje strefy, które zostaną skoszone. Zapis nigdy nie zmienia tego, które
strefy są koszone: wszystkie strefy są koszone tylko wtedy, gdy żadna nie jest zaznaczona. Gdy nie ma niezapisanych zmian, Koś pyta po prostu
**Rozpocząć koszenie?**, a każda strefa jest koszona ze swoimi zapisanymi ustawieniami.

**Ustawienia stref w kosiarce są źródłem prawdy** *(v2.8.5)*. Toolkit i oficjalna aplikacja odczytują i zapisują tę samą
konfigurację globalną i konfiguracje stref w kosiarce. Zmiana wprowadzona w oficjalnej aplikacji sama pojawia się w Toolkicie
przy następnym wysłaniu mapy przez kosiarkę — nie ma już ostrzeżenia o „niezgodności”. Zmiana czekająca na zajętą kosiarkę jest przechowywana,
dopóki kosiarka jej nie przyjmie. **Prędkość noży** jest zapisywana w kosiarce dla każdej strefy i nie zmienia się w trakcie koszenia.

Strefy z różnymi ustawieniami **są koszone razem w jednym przebiegu** — każda strefa ma w kosiarce swoje własne ustawienia,
więc przebiegu nie trzeba dzielić.

Ustawienia stref są ✅ **zapisywane w kosiarce**: odstęp ścieżek, wzór, kąt koszenia na krzyż, kolejność
koszenia, okrążenia i kierunek obwodu, okrążenia stref zakazanych, wykrywanie przeszkód, jazda wzdłuż krawędzi, rozładowanie
zewnętrzne, wysokość koszenia, prędkość koszenia i prędkość noży — wszystko to zapisuje się w zaznaczonej strefie. Strefy, których
nie dostosowano, podążają za Twoimi ustawieniami globalnymi i zmieniają się razem z nimi. **Skanuj konfigurację mapy (odstęp ścieżek itd.)**
(Dane zaawansowane → Skan pól oprogramowania) pokazuje dla każdej strefy, co przechowuje jako własne i z czym będzie koszona.

---

## Ustawienia koszenia ✅

To prawdziwe ustawienia kosiarki, więc oficjalna aplikacja Lymow też je widzi. Wszystkie są używane od
Twojego następnego koszenia.

| Ustawienie | Uwagi |
|---|---|
| **Wysokość koszenia** | Wysokość tarczy tnącej. |
| **Prędkość koszenia** | Jak szybko jedzie podczas koszenia. |
| **Odstęp ścieżek** | **25 / 30 / 35 cm** — wartości, które kosiarka przyjmuje. |
| **Prędkość noży** | **Eco · Standard · Power · Turbo**, pokazane jako cztery przyciski z podświetlonym Twoim ustawieniem *(v1.47.1)* — patrz niżej. |

**Przejazd kanałami** jest na dole panelu pod własnym nagłówkiem: **Wysokość tarczy w kanale**,
**Wykrywanie przeszkód w kanale** (domyślnie **Inteligentny**) i **Podnieś koła omni w kanałach**. Konfigurują one
same kanały, więc dotyczą całej maszyny — działają niezależnie od tego, czy masz zaznaczone
strefy. Toolkit je zapisuje i **stosuje ponownie przy każdym starcie koszenia**, więc nie mogą
po cichu wrócić do domyślnych ustawień kosiarki.

### Prędkość noży to poziom, a nie obroty (RPM)

Kosiarka przyjmuje **cztery poziomy noży** — **Eco**, **Standard**, **Power** i **Turbo**. Od
v1.47.1 są to cztery przyciski w poprzek panelu, z podświetlonym tym, który jest ustawiony, więc
widzisz prędkość noży bez otwierania czegokolwiek.

Toolkit celowo pokazuje tylko nazwy. Wcześniejsze wersje oferowały liczbę obrotów (3000–6000),
którą kosiarka ograniczała do swojego maksimum — co oznaczało, że noże pracowały na **Turbo przez cały czas**,
niezależnie od ustawienia. To zostało naprawione; jeśli w starej wersji ustawiono RPM, zostaje on zamieniony na
odpowiedni poziom.

(**Zmierzone** obroty, z jakimi faktycznie kręcą się noże, to osobny, prawdziwy odczyt — znajdziesz go w diagnostyce
**[Dane zaawansowane](Advanced-Data-Tab-pl)**.)

### Prędkość noży dla każdej strefy ✅

Możesz ustawić poziom noży **dla każdej strefy** — jest on zapisywany w kosiarce razem z pozostałymi
ustawieniami tej strefy i gotowy na następne koszenie tej strefy.

---

## Ustawienia mapy ✅ *(zapisywane w mapie, gdy nie zaznaczono żadnych stref)*

Są one zapisywane w samej mapie, tak samo ostrożnie, jak robi to oficjalna aplikacja:

> **Kosiarka musi być bezczynna** i **zapisywane jest tylko to, co zmienisz** (odczyt-scalenie-zapis) — więc
> zapisanie jednego ustawienia nie może przypadkiem zresetować pozostałych.

| Ustawienie | Opcje |
|---|---|
| **Kąt koszenia** | **Zoptymalizowany** albo stały kąt 0–180° — także przy włączonym koszeniu na krzyż (v2.12.0) |
| **Kąt koszenia na krzyż** | Kąt krzyżowania używany przez Szachownicę, względem pierwszego przejazdu |
| **Kolor malowania koszenia na krzyż** | Kolor, którym mapa maluje przejazd krzyżujący (v1.47) |
| **Krycie malowania** | Jak bardzo przezroczysty jest ten kolor (20–100%), aby można było porównać oba przejazdy (v1.47) |
| **Odstęp ścieżek** | **25 / 30 / 35 cm** (wartości, które kosiarka przyjmuje) |
| **Kolejność koszenia** | **Najpierw środek**, **Najpierw obwód** albo **Tylko środek** |
| **Okrążenia obwodu** | Ile okrążeń wzdłuż krawędzi |
| **Kierunek obwodu** | **Zgodnie z zegarem**, **Przeciwnie do zegara** albo **Losowo** |
| **Okrążenia granic stref zakazanych** | Okrążenia wokół stref zakazanych |
| **Omijanie przeszkód** | **Brak**, **Tylko dotyk**, **Inteligentny** lub **Inteligentny (omijaj chwasty podczas przejazdu)** |
| **Wykrywanie przeszkód na obwodzie** | **Brak**, **Tylko dotyk** lub **Inteligentny** |
| **Dokładna jazda wzdłuż krawędzi** | Wł./wył. |
| **Wyłącz rozładowanie zewnętrzne** | Wł./wył. |

**Każde z nich jest potwierdzane w kosiarce po zapisaniu** — łącznie z ustawieniami ustawionymi na
„wyłączone” lub zero. To ma znaczenie: takie wartości były kiedyś po cichu gubione w drodze do
kosiarki, więc wybranie „Najpierw obwód” (albo wyłączenie czegoś) wyglądało na zapisane, ale nigdy
nie zostało zastosowane. Jeśli zapis nie zostanie potwierdzony, Toolkit Ci to powie, zamiast ogłaszać sukces.

---

## 🎨 Wzór koszenia ✅

| Wzór | Co robi |
|---|---|
| **Zygzak** | Standardowa jazda tam i z powrotem. |
| **Szachownica (na krzyż)** | Koszenie na krzyż / w szachownicę — dwa krzyżujące się przejazdy, pod wybranym kątem krzyżowania. |
| **Zygzak adaptacyjny** | Zygzak, który dopasowuje się do kształtu strefy. |

Wzór szachownicy jest wysyłany z dokładnie takim zestawem ustawień, jakiego kosiarka potrzebuje, aby
poprawnie wykonać oba krzyżujące się przejazdy — sprawdzone na prawdziwej maszynie. Jeśli wcześniej Szachownica nigdy
nie działała, to właśnie dlatego.

### Co pokrył przejazd krzyżujący *(v1.47)*

Koszenie na krzyż kosi tę samą strefę **dwa razy, w dwóch kierunkach**. Kiedyś oba były malowane tym samym
zielonym kolorem, więc nie dało się stwierdzić, czy drugi przejazd pominął jakiś pas.

Przejazd krzyżujący jest teraz malowany **własnym kolorem** — domyślnie pomarańczowym — na wierzchu pierwszego.
Tam, gdzie jeszcze nie dotarł, nadal widać skoszony obszar pod spodem, więc pominięcie rzuca się w oczy, póki
wciąż warto coś z tym zrobić.

Zarówno kolor, jak i **Krycie malowania** (jak bardzo jest przezroczysty) są tuż obok pola wyboru **Na krzyż**, tutaj i
w panelu wielu przejazdów. To jedno ustawienie: zmień je w jednym miejscu, a drugie podąży za nim. Zmniejsz
**Krycie malowania**, aby widzieć pierwszy przejazd przez drugi i je porównać.

Oba kolory zostają na mapie po koszeniu — po ukończonym koszeniu, anulowanym i po powrocie
do stacji. Rozpoczęcie nowego koszenia czyści malowanie **tylko w strefach, które to koszenie faktycznie skosi**;
wszystko inne zostaje tak, jak było. Przycisk 🗑️ nadal czyści wszystko dla tej kosiarki.

> **Naprawione w v1.47.1:** w v1.47.0 ten kolor mógł się pojawić na koszeniu, które **nie** było koszeniem na krzyż —
> mapa malowała na zielono w miarę koszenia, a potem przemalowywała część na pomarańczowo za maszyną. Traktowała
> zwykłą granicę przejazdu (przejście ze środka do okrążeń obwodu albo przejazd do następnej
> strefy) jako początek przejazdu krzyżującego. Kolor krzyżowania jest teraz używany tylko tam, gdzie strefa jest
> faktycznie ustawiona na koszenie na krzyż. Jeśli masz przez to pomarańczowe obszary, znikną same po aktualizacji — Twoje
> pokrycie nie jest naruszone.

---

## ⧉ Koszenie w wielu przejazdach (nadrabianie) 🧰

Na wysoką lub zarośniętą trawę — skoś te same strefy kilka razy w jednym przebiegu, obniżając trawę
stopniowo, zamiast wycinać ją do gołej ziemi. Wszystkie szczegóły na stronie **[Karta Przegląd](Overview-Tab-pl)**.

**Każdy przejazd ma własne trzy ustawienia:**

| Na przejazd | |
|---|---|
| **Wysokość koszenia** | jak nisko kosi ten przejazd |
| **Prędkość koszenia** | wolniej lepiej tnie gęstą trawę i jest łagodniejsze dla silnika noży |
| **Prędkość noży** | Eco / Standard / Power / Turbo dla tego przejazdu |
| **Odstęp ścieżek** | jak daleko od siebie ten przejazd kładzie linie (25/30/35 cm) — na początku szerzej, aby zebrać większość, ciaśniej na wykończenie |

Dwuprzejazdowy przebieg może więc powoli przejść pierwszy przejazd na Turbo i 4" (ok. 10 cm), a potem skończyć szybciej i ciszej
na 2" (ok. 5 cm). Twoje zwykłe ustawienia są automatycznie przywracane po zakończeniu przebiegu.

**Strefy większe niż jedno naładowanie też działają.** Jeśli bateria wyczerpie się w trakcie przejazdu, kosiarka wraca do stacji,
doładowuje się i sama kończy ten przejazd (jej funkcja Doładuj i wznów) — przebieg czeka,
a następny przejazd jest wysyłany dopiero wtedy, gdy bieżący przejazd naprawdę się kończy. Przegląd pokazuje
„Wiele przejazdów · Przejazd 1/2 w oczekiwaniu”, gdy czeka. Jeśli w kosiarce funkcja Doładuj i wznów jest wyłączona,
przebieg czeka w stacji, dopóki samodzielnie nie wznowisz nieukończonego przejazdu.

**Godziny Nie przeszkadzać też działają** *(v2.13)*. Jeśli zaczną się w trakcie przebiegu, kosiarka odstawia się na ten czas z
nieukończonym koszeniem; Toolkit zostawia to zadanie w spokoju, wstrzymuje następny przejazd do końca tych godzin, a jeśli kosiarka nie
ruszy dalej sama kilka minut po ich zakończeniu, wysyła ją ponownie, aby dokończyła. Dziennik zdarzeń podaje, kiedy te godziny
się zaczęły.

### Przejazd na krzyż

Ustawiasz go **w samym panelu wielu przejazdów**, pod Obwód (krawędź) — zaznacz **Dodaj przejazd na krzyż
(szachownica)** i wybierz:

- **Tylko ostatni przejazd** — zwykły wybór. Zwykłe przejazdy obniżają trawę; przejazd wykończeniowy jest
  koszony na krzyż na Twojej docelowej wysokości.
- **Tylko pierwszy przejazd**
- **Każdy przejazd**

Kąt krzyżowania też ustawiasz właśnie tam. Od v2.12.0 przejazd na krzyż zachowuje wybrany kąt pasów
(Zoptymalizowany albo Twój własny) — kąt krzyżowania jest względny wobec tego pierwszego przejazdu, tak jak robi to oficjalna aplikacja
3.0.10. Twój zwykły wzór jest przywracany po zakończeniu przebiegu.

**Kąt koszenia** pozwala przejazdom innym niż krzyżowe używać stałego kąta nawet podczas
koszenia na krzyż, a **Koś każdy przejazd pod innym kątem** rozkłada przejazdy wachlarzem *od* Twojego kąta (a nie
od 0°). To pole jest niedostępne tylko wtedy, gdy nie ma od czego obracać — przy kącie Zoptymalizowany bez
przejazdu na krzyż.

## 🔄 Dostosuj przesunięcie kąta koszenia — nigdy dwa razy tych samych pasów 🧰

Obok **Wiele przejazdów** w zakładce Mapa jest **Dostosuj przesunięcie kąta koszenia**. Włącz je, a kosiarka
**nieco przesuwa kąt koszenia po każdym ukończonym koszeniu**, więc nigdy nie kosi w tym samym kierunku
dwa razy z rzędu — wykończenie się wyrównuje, a koleiny są mniej prawdopodobne.

Działa **dla każdej strefy, dokładnie tak jak każde inne ustawienie koszenia**: **zaznacz strefy** na mapie, aby ustawić je
tylko dla tych stref, albo **nie zaznaczaj niczego**, aby ustawić **domyślną wartość dla wszystkich pozostałych stref**. Strefa, którą
dostosowano, zawsze ma pierwszeństwo przed wartością domyślną.

- **Obracaj co koszenie o** — o ile stopni przesuwać każde koszenie (**1–179°**). Kąt zawija się przy 180°.
- Strefa ustawiona na **Zoptymalizowany** obraca się od kierunku, który wybrałaby kosiarka, więc nawet strefy z automatycznym
  kątem się zmieniają.
- Strefy **Szachownica** i **Zygzak adaptacyjny** są pomijane — te wzory same wybierają swój
  kierunek.
- **Resetuj obrót** przywraca każdą objętą strefę do jej pierwotnego kąta; obrót potem trwa dalej od tego miejsca.

Działa **zamiast** nadrabiania w wielu przejazdach, a nie równolegle z nim. **[Harmonogram](Calendar-and-Scheduling-pl)**
ma ten sam pomysł dla powtarzających się koszeń: **Obracaj kąt koszenia przy każdym przebiegu** pozwala teraz wybrać obrót
na przebieg (1–179°) zamiast stałych 30°.

## Praktyczne przepisy

**„Trawa mi przerosła.”**
Wiele przejazdów, 3 przejazdy, wysokości schodzące w dół (np. wysoko → średnio → Twoja zwykła wysokość), zaznacz
*Koś każdy przejazd pod innym kątem*, Obwód = *Tylko ostatni przejazd*.

**„Chcę pasów, które nie wydepczą wzoru w trawniku.”**
Włącz **Dostosuj przesunięcie kąta koszenia** w zakładce Mapa i wybierz, o ile stopni przesuwać każde koszenie; albo dla
zaplanowanych koszeń użyj opcji **Obracaj kąt koszenia przy każdym przebiegu** w **[harmonogramie](Calendar-and-Scheduling-pl)**
z wybranym obrotem.

**„Jedna strefa jest zaniedbana, a druga to wizytówka.”**
Zaznacz zaniedbaną strefę → ustaw wyższą wysokość koszenia, noże Power, szerszy odstęp → Zapisz → **Wybrane strefy**.
Zaznacz drugą strefę → ustaw swoje zwykłe ustawienia → Zapisz → **Wybrane strefy**. Obie strefy są koszone w jednym przebiegu, każda ze
swoimi ustawieniami.

**„Przy krawędzi kosi do gołej ziemi.”**
Spróbuj wyłączyć **Dokładna jazda wzdłuż krawędzi** i zmniejszyć liczbę okrążeń obwodu, a także sprawdź wysokość koszenia w tej
konkretnej strefie.

**„Nie widać wzoru szachownicy.”**
**Wzór koszenia** = **Szachownica (na krzyż)** i ustaw **kąt koszenia na krzyż** wyraźnie różny od głównego kąta
koszenia (najlepiej wygląda różnica 45–90°).


## W podglądach widać wzór, którego nigdy nie wybrano?

Kosiarka zachowuje swoje ustawienia, dopóki coś ich nie nadpisze — więc koszenie na krzyż ustawione dawno
temu (w Toolkicie lub oficjalnej aplikacji) może nadal być ZAPISANE w kosiarce, mimo że nic
w Toolkicie go nie wybiera. Od v1.51.1 podglądy i pole wzoru uczciwie pokazują ten zapisany
stan. Aby to wyczyścić: odznacz wszystkie strefy, otwórz Parametry koszenia, wybierz **Zygzak**,
**Zapisz** — kosiarka zostanie nadpisana, a każdy podgląd będzie czysty, na stałe.
