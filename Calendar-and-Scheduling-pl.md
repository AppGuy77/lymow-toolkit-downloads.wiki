🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt) · [🇨🇳 简体中文](Calendar-and-Scheduling-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Calendar-and-Scheduling-hr) · [🇸🇮 Slovenščina](Calendar-and-Scheduling-sl) · [🇳🇴 Norsk bokmål](Calendar-and-Scheduling-nb) · [🇲🇾 Bahasa Melayu](Calendar-and-Scheduling-ms) · [🇮🇳 தமிழ்](Calendar-and-Scheduling-ta)

# 🗓️ Kalendarz i harmonogramy

Karta, której nie ma oficjalna aplikacja: prawdziwy kalendarz historii koszenia, mapa świeżości, która pokazuje,
co czeka na skoszenie, i harmonogram z regułami, których sama kosiarka nie potrafi.

> ### 🖥️ Harmonogramy uruchamia *Twój komputer*
> Te zaawansowane reguły — kolejne koszenia tego samego dnia, dni parzyste/nieparzyste, ustawienia dla zadania, wiele map,
> obrót kąta — nie istnieją w kosiarce, więc Toolkit uruchamia każde koszenie o właściwej porze
> z komputera, na którym jest zainstalowany. **Strona internetowa nie musi być otwarta**, ale
> program musi działać. Jeśli Toolkit jest wyłączony (albo komputer jest uśpiony) o
> zaplanowanej porze, to koszenie się nie rozpocznie. Na Windows i Linux instalatory konfigurują go jako
> zawsze działającą usługę w tle; Docker i Home Assistant zapewniają to, uruchamiając kontener.

## Kalendarz historii koszenia 🧰

Kalendarz **Dzień / Tydzień / Miesiąc** Twoich **ukończonych koszeń**, pobierany z prawdziwej historii koszenia
Twojego konta Lymow — tych samych danych, z których korzysta oficjalna aplikacja.

Każdy dzień pokazuje, które strefy zostały skoszone. Stuknij koszenie, aby zobaczyć:

- **% ukończenia**, **powierzchnię**, **czas pracy** i **zużytą baterię**
- **miniaturę dokładnej trasy, którą przejechała kosiarka**, z naniesionym prawdziwym **kątem koszenia**
  każdej strefy

**Wszystko jest śledzone dla każdej strefy.** Każda strefa w koszeniu dostaje własny kolor świeżości: zielony/pomarańczowy/czerwony
— dni od ostatniego skoszenia *tej* strefy, licząc do dziś — a ogólny kolor pozycji odpowiada jej
**najbardziej zaległej strefie**. Dlatego strefa skoszona ponownie wczoraj może być zielona w koszeniu z zeszłego tygodnia.

Koszenia są oznaczane jako **Ukończono** albo **Przerwano**, a do świeżości i historii **liczą się tylko naprawdę
ukończone koszenia**.

## 🌱 Nakładka świeżości

Na mapie przełącznik **Świeżość** koloruje każdą strefę według tego, **ile czasu minęło od jej ostatniego pełnego
skoszenia**:

- 🟢 **zielony** — skoszona niedawno
- 🟠 **pomarańczowy** — zbliża się termin
- 🔴 **czerwony** — zaległa albo nigdy nieskoszona

To Ty ustawiasz progi w dniach. To najszybszy sposób, żeby zobaczyć, co trzeba skosić w następnej kolejności. Najedź na strefę,
aby zobaczyć datę 🗓 **„Ostatnio koszono”**.

Włącz **Zaawansowane**, aby uwzględnić **każdą kosiarkę na Twoim koncie** — wtedy wspólna strefa liczy się według
tej kosiarki, która skosiła ją ostatnio.

> **Nigdy nie zgaduje.** Świeżość zalicza tylko strefy, które **ukończone** koszenie faktycznie
> zgłosiło jako skoszone. Koszenie, które nie zgłosiło listy stref, *niczego* nie koloruje — Toolkit nie
> założy, że „pewnie zrobiło wszystko”. Dlatego strefa może pozostać czerwona, dopóki koszenie naprawdę
> jej nie obejmie.

Twój wybór wł./wył. jest zapamiętywany i sprawdzany ponownie przy każdym połączeniu lub zmianie kosiarki.

> ### ⏳ Dlaczego pierwsze wczytanie chwilę trwa
> Kalendarz i Świeżość nie są udawane — odczytują Twoją **prawdziwą historię koszenia z chmury
> Lymow**, strona po stronie, plus szczegóły każdego koszenia. Toolkit robi to tak szybko,
> jak potrafi (jedno ponownie używane połączenie, pamięć podręczna, równoległe wczytywanie) i **wstępnie wczytuje oba w chwili
> połączenia**, więc zwykle są gotowe, zanim je otworzysz. Właśnie zakończone koszenie pojawia się od
> razu. Ale przy pierwszym otwarciu albo wolnym łączu internetowym spodziewaj się krótkiego wskaźnika ładowania. Pozostawienie
> uruchomionego Toolkita utrzymuje je w gotowości.

## 📅 Harmonogram

Zacznij od **Zaplanuj koszenie** na karcie Przegląd albo Kalendarz.

**Kiedy się rozpoczyna** *(v2.9.2)*: zaplanowane koszenie czeka, aż bateria osiągnie poziom wznowienia z **Doładuj i wznów**
(**80%**, gdy Automatyczne Doładuj i wznów jest wyłączone), a przy włączonym **Nie przeszkadzać** startuje tylko w godzinach **Godzina rozpoczęcia – Godzina zakończenia**
— niezależnie od tego, czy Automatyczne Doładuj i wznów jest włączone, czy wyłączone *(v2.12)*. Przy wyłączonym Nie przeszkadzać może wystartować o dowolnej porze.
Jeśli na dany dzień te godziny się skończą, koszenie zostaje **pominięte** i dostajesz o tym informację (dziennik zdarzeń i powiadomienie na telefon).
Start, na który kosiarka nie zareaguje, jest ponawiany.

**Kolejność stref** *(v2.9.2)*: **Wybierz strefy…** ustala **Kolejność koszenia** według tego, w jakiej kolejności zaznaczasz strefy; przeciągnij strefę, aby ją przesunąć.
Strefy z innych zapisanych map są koszone mapa po mapie, w kolejności, w jakiej każda mapa pojawia się po raz pierwszy.

### Reguły powtarzania

- **Raz (data)**, **Co tydzień (dni)** albo **Dni parzyste** / **Dni nieparzyste**.
- **Kilka koszeń tego samego dnia**, które odbywają się **jedno po drugim** — następne zaczyna się, gdy
  poprzednie się zakończy. (Czasu trwania koszenia nie da się poznać z góry, więc łączenie w łańcuch to
  jedyny poprawny sposób.)

### Ustawienia dla zadania

Każde zaplanowane zadanie może mieć własną wysokość koszenia, prędkość koszenia, prędkość noży, wzór, odstęp ścieżek,
okrążenia obwodu i kierunek, ustawienia przeszkód i kanałów, kąt koszenia oraz ustawienia
szachownicy — albo po prostu korzystać z Twoich zapisanych ustawień. Zobacz
**[Objaśnienie ustawień koszenia](Cutting-Settings-Explained-pl)**.

> ⚠️ **Sprawdź prędkość noży w harmonogramach utworzonych przed v1.45.2.** Lista prędkości noży miała tu
> starszą numerację, więc wybranie **Power** w rzeczywistości planowało **Eco**, a **Turbo** planowało
> **Standard**. Zostało to naprawione — ale harmonogramu zapisanego ze starą listą nie da się odróżnić od
> poprawnego, więc pokazuje Eco albo Standard, dopóki nie otworzysz zadania i nie wybierzesz prędkości ponownie.

### Miłe dodatki

- **Obracaj kąt koszenia przy każdym przebiegu** o wybraną wartość (1–179°, wcześniej stałe 30°), żeby
  kosiarka nie kładła za każdym razem dokładnie tych samych pasów — lepiej dla trawnika i mniej widoczne zużycie.
- **Planowanie na wielu mapach** w jednym zadaniu.
- **Pomiń** pojedyncze wystąpienie albo **Usuń** całą serię.
- Trwające zaplanowane koszenie można **bezpiecznie zatrzymać** — gdy tak należy, kosiarka najpierw wraca
  do stacji.

### Zna też Twoje harmonogramy z oficjalnej aplikacji

Toolkit **odczytuje harmonogramy utworzone w oficjalnej aplikacji Lymow**, pokazuje je w
kalendarzu, **ostrzega, gdy któryś nakłada się na koszenie Toolkita**, i może **usunąć** harmonogram
oficjalnej aplikacji za Ciebie. To pozwala uniknąć klasycznego problemu dwóch harmonogramów walczących o tę samą
kosiarkę.

*(v2.9.2)* Działają one w samej kosiarce, więc reguły Toolkita (naładowanie, godziny) ich nie dotyczą — kalendarz o tym informuje.
Otwórz jeden z nich i naciśnij **✎ Edytuj w Toolkicie**: po zapisaniu staje się harmonogramem Toolkita i zostaje usunięty z
aplikacji Lymow. Toolkit sprawdza w kosiarce, czy został usunięty, więc nigdy nie uruchomi się dwa razy; jeśli kosiarka tego nie potwierdzi,
Twoja kopia w Toolkicie pozostaje wyłączona i dostajesz o tym informację. Każda strefa jest koszona z własnymi zapisanymi ustawieniami koszenia.

*(v2.8.1)* Otwarcie kalendarza ponownie odczytuje je z kosiarki, a wiersz pod kalendarzem mówi, kiedy
zostały ostatnio odczytane (**📱 Harmonogramy oficjalnej aplikacji: odczytano z kosiarki 2 min temu**). **Anuluj koszenia, których Toolkit nie
uruchomił** (Ostrzeżenia i błędy) nigdy nie anuluje koszenia uruchomionego przez któryś z tych harmonogramów — zobacz
**[Zabezpieczenia](Safety-Guards-and-Auto-Recovery-pl)**.

## 🔁 Koś ponownie

Przy każdym koszeniu w kalendarzu **Koś ponownie** albo uruchamia te same strefy jeszcze raz **od razu**, albo
otwiera harmonogram **wstępnie wypełniony** strefami i ustawieniami tego koszenia.

## Rozwiązywanie problemów z harmonogramami

**Zaplanowane koszenie się nie odbyło.** Od najbardziej prawdopodobnej przyczyny:

1. **Toolkit nie działał** o tej porze — komputer wyłączony, uśpiony, usługa zatrzymana albo
   kontener nie działał. To zdecydowanie najczęstsza przyczyna.
2. **Strefa czasowa.** Harmonogramy uruchamiają się o swojej **lokalnej** godzinie, ustawionej w **Ustawienia → Strefa czasowa** — to
   osobna sekcja od v1.45.0 i warto ją sprawdzić w pierwszej kolejności. Ta strefa decyduje też, **pod którym dniem** każde
   koszenie jest zapisane w tym kalendarzu; przed v1.45.0 używana była strefa przeglądarki, więc
   koszenie późnym wieczorem mogło pojawić się pod złym dniem.
3. **Kosiarka nie mogła wystartować** — stoi w stacji z usterką, ma niski poziom baterii albo „Koszenie w deszczu” jest wyłączone
   podczas deszczu. Sprawdź **Dziennik zdarzeń** w **[Danych zaawansowanych](Advanced-Data-Tab-pl)**.
4. **Poprzednie zadanie z tego samego dnia jeszcze się nie zakończyło** — zadania w łańcuchu czekają na poprzednie.
5. **Rywalizacja o połączenie** — oficjalna aplikacja albo druga instalacja Toolkita zajmowała
   jedyne dozwolone połączenie Twojego konta. Zobacz **[Rozwiązywanie problemów](Troubleshooting-pl)**.

**Dziennik zdarzeń** zapisuje prostym językiem, co się stało, i to tam warto zajrzeć
najpierw.
