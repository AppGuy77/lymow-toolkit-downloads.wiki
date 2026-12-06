🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt) · [🇨🇳 简体中文](Fleet-Mode-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Fleet-Mode-hr) · [🇸🇮 Slovenščina](Fleet-Mode-sl) · [🇳🇴 Norsk bokmål](Fleet-Mode-nb) · [🇲🇾 Bahasa Melayu](Fleet-Mode-ms) · [🇮🇳 தமிழ்](Fleet-Mode-ta)

# Tryb floty

Tryb floty obsługuje **dwie lub więcej kosiarek jak jedną**. To z jego powodu powstała wersja v2. Wszystko tutaj wymaga przełącznika 🚜 w
nagłówku, który pojawia się tylko wtedy, gdy Twoje konto Lymow ma więcej niż jedną kosiarkę.

## Przełącznik

🚜 w nagłówku. **Wł.:** każda kosiarka w wybranej lokalizacji jest pokazana na jednej mapie, a przyciski koszenia działają na
całą flotę. **Wył.:** Toolkit dla jednej kosiarki, dokładnie taki jak wcześniej, z wyborem kosiarki w nagłówku. Wybór jest
zapamiętywany na serwerze, więc przetrwa restarty, inne przeglądarki i aktualizacje.

## Lokalizacje

**Ustawienia → Lokalizacje.** Utwórz nazwane miejsca („Dom”, „Wynajem”) i przypisz każdą kosiarkę do jednego z nich. Wybór kosiarki
w nagłówku staje się w Trybie floty **wyborem lokalizacji**: mapa, kamery, listy wyboru floty i każdy wybór kosiarki
pokazują tylko kosiarki tej lokalizacji. „Wszystkie lokalizacje” pokazuje każdą kosiarkę. Kosiarka nieprzypisana do żadnej lokalizacji
jest widoczna tylko w „Wszystkie lokalizacje”.

**Ustawienia → Strefa czasowa → Strefy czasowe lokalizacji:** każda lokalizacja może mieć własną strefę. Według niej działają zaplanowane koszenia, światło
nocne i harmonogramy oficjalnej aplikacji kosiarek w tym miejscu. Zostaw lokalizację na „Strefa czasowa Toolkita”,
aby używać strefy ustawionej powyżej; bez żadnych lokalizacji ta jedna strefa obejmuje każdą kosiarkę.

## Mapa floty

Strefy wszystkich kosiarek na jednej mapie, obrys każdej kosiarki w jej **własnym kolorze**, a do tego jej pozycja na żywo podczas koszenia albo
jej stacja, gdy stoi bezczynnie. Po otwarciu mapa przybliża się tak, by objąć całą lokalizację. Włączone nakładki — skoszony obszar,
świeżość, mapa cieplna precyzji, mapa cieplna łącza — są rysowane dla każdej kosiarki. Skoszony obszar i świeżość pochodzą z
własnej historii w chmurze każdej kosiarki, więc każda instalacja pokazuje ten sam obraz.

**Kolory kosiarek:** kropka obok nazwy kosiarki w zestawieniu to wybór koloru. Kolor, którego używa już inna kosiarka,
jest odrzucany. Kolor jest zapisywany na serwerze i używany na mapie, w legendzie, w kalendarzu i w siatce
kamer.

**Pigułka stanu** nad mapą liczy flotę: „1 Koszenie · 1 Ładowanie · 0 Wstrzymana”, a do tego Czeka, Powrót do stacji,
Usterka albo Pilot, gdy któraś kosiarka jest w tym stanie.

## Sterowanie koszeniem w Trybie floty

Pływający pasek zostaje. Zmienia się to, dokąd trafia polecenie:

- **Rozpocznij koszenie:** przycisk Rozpocznij koszenie jest zawsze na pasku, nawet gdy inna kosiarka kosi albo jest wstrzymana, więc
  możesz wysyłać kosiarki po jednej. Wybierz strefy na mapie floty — dowolnej kosiarki — a każda strefa trafi do
  kosiarki, do której należy. Nic nie wybrano = to Ty wybierasz, które kosiarki koszą wszystkie swoje strefy. W obu przypadkach lista
  oferuje tylko kosiarki, które mogą wystartować w tej chwili — taka, która już kosi, jedzie do stacji albo trzyma
  nieukończone koszenie do wznowienia, nie jest wymieniona.
- **Kto co kosi** *(v2.15.0)*: gdy wybrane strefy leżą na mapie więcej niż jednej kosiarki, Rozpocznij koszenie otwiera **Rozpocznij koszenie — kto
  co kosi**: jeden wiersz na każdą część trawnika z kosiarką, która ją kosi (jej własna kosiarka, gdy jest wolna; zajętej kosiarki nie
  można wybrać) oraz **Potem**, opcjonalny **drugi przejazd** innej kosiarki po tym samym terenie — na przykład najpierw Lymow One,
  potem Lymow One Plus. Drugi przejazd rusza w chwili, gdy pierwsza kosiarka zgłosi ukończenie tej strefy; czeka,
  gdy ta kosiarka jest zajęta albo ma godziny Nie przeszkadzać, i zostaje porzucony, z wpisem w dzienniku zdarzeń, jeśli pierwsze
  koszenie skończy się przed ukończeniem strefy albo po upływie doby.
- **Wstrzymaj, Wznów, Do stacji, Anuluj zadanie, Skasuj usterkę:** otwiera się lista wymieniająca **tylko kosiarki, których dana akcja
  dotyczy w tej chwili** — koszące przy Wstrzymaj, wstrzymane przy Wznów, z usterką przy Skasuj usterkę. Stuknij, aby wybrać,
  i potwierdź. Wstrzymana kosiarka zawsze dostaje przycisk **Wznów**, na każdej stronie, nawet gdy inna kosiarka kosi.
- Kosiarce, która ładuje się z **nieukończonym koszeniem**, oferowane jest **Wznów**, nigdy Rozpocznij koszenie (Rozpocznij
  wyrzuciłoby resztę koszenia). Do stacji jest ukryte, gdy kosiarka wraca do stacji, ładuje się albo jest naładowana.
- **Wiele przejazdów** w Trybie floty: wybierz strefy, ustaw przejazdy, Start — każda kosiarka wykonuje własne koszenie w wielu przejazdach
  w swoich strefach.

Każde polecenie wysłane przez flotę jest zapisywane w dzienniku zdarzeń tej kosiarki: „🧹 Wysłano skasowanie usterki — przez Wybór floty”.

## Karty dla poszczególnych kosiarek

W Trybie floty karty **Pilot**, **Dane zaawansowane** i **Ustawienia** dostają u góry wybór **Kosiarka** z listą
kosiarek w wybranej lokalizacji. Wybierz kosiarkę, a wszystko na karcie wczyta się na nowo dla niej: Pilot ponownie nawiązuje
jej połączenie i łączy kamerę, Dane zaawansowane wczytują na nowo każdy dziennik i panel, Ustawienia wczytują na nowo sekcje dla poszczególnych kosiarek (Ostrzeżenia i
błędy, Doładuj i wznów, Opcje koszenia, Mapy). Zmiana lokalizacji w nagłówku odświeża listy wyboru i przełącza każdą kartę
na kosiarkę z tej lokalizacji.

## Kalendarz

Kalendarz wymienia strefy wszystkich kosiarek. Wybierz strefy dowolnej kosiarki — każda kosiarka kosi swoje — albo zaplanuj „wszystkie
strefy” dla każdej kosiarki w lokalizacji. Harmonogram jest przechowywany osobno dla każdej kosiarki (po jednej kopii, powiązanych ze sobą), więc
Włącz / wyłącz, ▶ Teraz, Pomiń i Usuń działają na kopii każdej kosiarki. Wybory z wielu map też są grupowane według kosiarek.

## Kamery

- **Wybór kamery:** kamera na mapie ma listę rozwijaną kosiarek — skieruj ją na dowolną kosiarkę.
- **Siatka kamer:** 📷 na mapie w Trybie floty otwiera naraz kamery wszystkich kosiarek. Stuknij obraz, aby zobaczyć tylko
  tę kamerę na pełnym ekranie (pozostałe strumienie się zatrzymują); ⊞ Siatka przywraca siatkę i uruchamia je ponownie. Każdy kafelek ma
  własne łącze **Auto / WiFi / 4G** (jedno ustawienie na kosiarkę, wspólne z kartą Pilot i kamerą w Przeglądzie, zapisane na serwerze), czerwony **✕** do odrzucenia strumienia, przełącznik **Zostaw wł.** (ta
  kamera pozostaje na żywo, gdy strona jest w tle; pozostałe się zatrzymują i ruszają ponownie po powrocie), przycisk
  światła, pigułkę telemetrii i własne przyciski zadań kosiarki.
- **Poza domem** (link zewnętrzny, Nabu Casa) każdy kafelek od razu korzysta z przekaźnika Toolkita, zamiast próbować
  bezpośredniego połączenia, które nie przejdzie przez tunel (v2.1.8) — obraz pojawia się w kilka sekund, a nie po pół minuty.
- **Telefony:** siatka ma jedną kolumnę w pionie i dwie w poziomie; przesuń palcem, aby zobaczyć resztę. Pełny ekran działa
  **tylko w poziomie**: stuknij ⛶ w pionie, a obraz zostanie pokazany bokiem, dopóki nie obrócisz telefonu; obróć go z powrotem
  do pionu, a pełny ekran się zakończy.
- Strumienie 4G korzystają z własnego pakietu danych kosiarki. Po stronie Toolkita nie ma limitu — każdy kafelek decyduje sam.

## Zapisywanie i wysyłanie ustawień koszenia

W Trybie floty **Zapisz** bez zaznaczenia trafia do **wszystkich stref każdej kosiarki na mapie**; przy zaznaczonych strefach
pyta: **Wybrane strefy** czy **Wszystkie strefy**, a ustawienia każdej strefy trafiają do kosiarki, do której ona należy *(v2.10.3)*.
**Ustawienia → Wyślij do innych kosiarek** wysyła ustawienia koszenia widoczne w Przeglądzie do wszystkich stref wybranych kosiarek
(na początku zaznaczona jest każda kosiarka) jednym przyciskiem, **Wyślij do wszystkich stref**. Zapis w każdej kosiarce jest odczytywany z powrotem i
potwierdzany w jej dzienniku zdarzeń. **Rozpocznij koszenie** bez zaznaczenia nadal najpierw pyta, które kosiarki, więc możesz skosić wszystkie strefy
tylko jednej z nich.

## Ostrzeżenia i błędy (dla każdej kosiarki)

**Auto-wznawianie po zatrzymaniu** działa teraz samodzielnie. Usterka zatrzymuje kosiarkę, Toolkit odczekuje ustawione przez Ciebie opóźnienie, kasuje
usterkę i wysyła Wznów, maksymalnie **Próby** razy. Na liście usterek możesz **wyłączyć daną
usterkę** (kosiarka czeka wtedy na Ciebie) albo nadać jej własną liczbę prób. **Włącz automatyczną pauzę bezpieczeństwa** decyduje tylko
o tym, czy Toolkit sam zatrzymuje kosiarkę, gdy w trakcie koszenia pojawi się usterka lub opór. Każda usterka jest zapisywana w dzienniku
z nazwy, niezależnie od ustawień przełączników, razem z tym, co Toolkit z nią zrobił.
