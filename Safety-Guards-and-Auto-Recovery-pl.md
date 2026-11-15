🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt) · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Safety-Guards-and-Auto-Recovery-hr) · [🇸🇮 Slovenščina](Safety-Guards-and-Auto-Recovery-sl) · [🇳🇴 Norsk bokmål](Safety-Guards-and-Auto-Recovery-nb) · [🇲🇾 Bahasa Melayu](Safety-Guards-and-Auto-Recovery-ms) · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Zabezpieczenia i automatyczne odzyskiwanie

🧰 **Tylko w Toolkicie.** Działa w tle, obserwuje zarówno **stan** kosiarki, jak i jej
**kody błędów i ostrzeżeń**, i wkracza automatycznie — wstrzymuje koszenie, gdy warunki się
pogarszają, a kasuje usterki i wznawia pracę, gdy to codzienne fałszywe alarmy.

Wszystko konfigurujesz w **[Ustawieniach](Settings-Tab-pl)**. Każda opcja ma podpowiedź **?** objaśniającą ją
prostym językiem, a każdą część można włączyć lub wyłączyć niezależnie. Przy więcej niż jednej kosiarce
opcja **Te same ustawienia dla wszystkich kosiarek** na górze sekcji Ostrzeżenia i błędy *(v2.8.1)* daje wszystkim kosiarkom jeden zestaw
tych ustawień; gdy jest wyłączona, wybierasz z listy kosiarki, które zmieniasz, a każdy zapis je wymienia.

> ### ⚠️ Przeczytaj to, zanim zaczniesz na tym polegać
> - **Działa tylko wtedy, gdy Toolkit jest uruchomiony.** Dlatego tak ważna jest stale działająca usługa
>   w tle. Toolkit wyłączony = brak zabezpieczeń.
> - **Nie zastępuje nadzoru.** Nic tutaj nie sprawia, że kosiarkę można bezpiecznie zostawić
>   w pobliżu ludzi, zwierząt czy rąk. Zobacz **[Bezpieczeństwo i zastrzeżenia](Safety-and-Disclaimer-pl)**.
> - **Ostatnie słowo wciąż należy do firmware'u kosiarki.** Odmówi ruchu, dopóki utrzymuje się
>   prawdziwe zagrożenie — np. podniesienie lub przechylenie — bez względu na to, o co prosi Toolkit. Tak
>   właśnie powinno być.

---

## Każda usterka ma własne ustawienie restartu

*(v1.46)* W **Ustawienia → Ostrzeżenia i błędy** błędy i ostrzeżenia, które kosiarka może zgłosić, są
pogrupowane według części maszyny, z której pochodzą — **Noże i koszenie, Napęd i koła, Utknięcie, poślizg i
przeszkody, Powrót do stacji, ładowanie i bateria, Nawigacja i ścieżka, RTK i pozycjonowanie, Czujniki i kamera, Zatrzymania wewnętrzne i
nieznane**, **Inne usterki** (każdy pozostały kod, który kosiarka może zgłosić) oraz zablokowana grupa **Krytyczne dla bezpieczeństwa
(nigdy nie restartowane)**.
Otwórz kategorię, aby zobaczyć, co oznacza każda usterka, i wybierz dwie rzeczy: czy Toolkit restartuje
przy niej koszenie i **ile razy**.

Dzięki temu uderzenie zderzaka może być ponawiane kilkanaście razy, a martwa kamera nie jest ponawiana wcale. Przed
v1.46 jeden przełącznik i jedno pole „maks. liczba prób restartu” obejmowały wszystkie usterki naraz.

**Wyłączona usterka nie jest ignorowana.** Kosiarka nadal się zatrzymuje, nadal dostajesz alert i usterka
nadal trafia do Dziennika zdarzeń. Toolkit po prostu nie restartuje jej za Ciebie — dokładnie tak
zachowuje się kosiarka bez zainstalowanego Toolkita.

### Domyślnie włączone

Większość usterek jest domyślnie restartowana — **wyłącz** te, którym wolisz przyjrzeć się osobiście. Te zaczynają jako
**wyłączone**: **Zatrzymana, bez zgłoszonego kodu usterki**, **Kod, którego Toolkit nie rozpoznaje** *(v2.8.0)*, **Przeciążenie prądowe noży (E#78)**,
**Inicjalizacja wielokrotnie nie powiodła się (E#85)**, **Noże zakleszczone w gęstej trawie (E#89)**,
**Przegrzanie noży (E#90)** oraz kody, które Toolkit po raz pierwszy nazwał w v2.8.6 — usterki baterii, aktualizacji, WiFi,
Bluetooth, mapy, kanału i czujników w **Inne usterki** — które nadal zachowują się jak nierozpoznany
kod (więc są restartowane tylko wtedy, gdy włączono **Kod, którego Toolkit nie rozpoznaje**). Każdy wiersz
pokazuje, czy jest włączony.

**Kod, którego Toolkit nie rozpoznaje** obejmuje każdy kod usterki, dla którego nie ma nazwy. Nikt nie wie, czy
restart przy takim kodzie jest bezpieczny — dwa z nich okazały się oznaczać „poza mapą” i raz po raz wjeżdżały kosiarką
w bramę garażu — więc pozostaje nieruszony, dopóki nie włączysz tego wiersza.

### Usterki, które zawsze wymagają Ciebie

**Podniesienie, zablokowane podnoszenie, niebezpieczny spadek, nadmierne przechylenie, poza granicami, poza mapą (#86, #87) oraz utrata
pozycji kosiarki przez planer trasy (#88)** *(trzy ostatnie od v2.8.0)*. Dopóki któraś z nich jest aktywna,
Toolkit **nie wysyła kosiarce absolutnie nic** — nie skasuje błędu i nie zrestartuje jej.
Firmware zatrzymał się z jakiegoś powodu, a restart podniesionej kosiarki oznacza noże kręcące się tam, gdzie są
ręce. Nie ma ich w kategoriach, bo nie ma tu czego konfigurować.

### Jak działa restart

Toolkit **kasuje błąd**, odczekuje Twoje odliczanie **Odczekaj przed restartem**, wysyła **Wznów** i
powtarza to aż do limitu danej usterki, zanim się podda i wyśle Ci alert. Alerty podają rzeczywistą usterkę —
np. *„Utracono sygnał kamery (#32)”*.

Restart nie usunie na siłę prawdziwej usterki. Jeśli przyczyna wciąż istnieje, kosiarka po prostu znów się zatrzyma —
właśnie do tego służy liczba prób.

**Jeden incydent, jedno liczenie** *(v2.8.0)*. Ta sama usterka powracająca w ciągu 10 minut od ostatniego restartu
kontynuuje liczenie tamtego restartu zamiast zaczynać nowe, a licznik zaczyna od nowa dopiero po 30
sekundach prawdziwego koszenia. Wcześniej zerowało go każde wznowienie, po którym kosiarka jechała 3 sekundy, więc kosiarka mogła być wysyłana
raz po raz na tę samą przeszkodę.

**Wznowienie jest potwierdzane, a nie zakładane** (v1.45.0). Wysłanie polecenia i zgłoszenie sukcesu to
nie to samo, co ruszenie kosiarki — przed v1.45.0 Toolkit robił to pierwsze, a po
podniesieniu tarczy tnącej tylko mniej więcej jedna kosiarka na cztery faktycznie ruszała ponownie. Teraz obserwuje
własny stan kosiarki i **wysyła polecenie ponownie, dopóki kosiarka naprawdę nie pracuje**, a potem zapisuje
wynik w dzienniku zdarzeń: **`resume_confirmed`** z liczbą potrzebnych prób albo
**`resume_not_confirmed`** ze stanem, w którym kosiarka utknęła. Jeśli Twoja kosiarka nie rusza ponownie,
szukaj właśnie tego drugiego wpisu — i warto go dołączyć, jeśli to zgłaszasz.

### Co zmieniło miejsce w v1.46

Te opcje miały własne pola, a teraz są ustawieniem w wierszu własnej usterki. Twoje dotychczasowe wybory
zostały przeniesione.

| Było | Teraz |
|---|---|
| Uwzględniaj ostrzeżenia noży w monitorowaniu | Wiersze W#11 / W#12 / W#13 / W#32 w **Noże i koszenie** |
| Automatyczne kasowanie zablokowanego zderzaka (E44) + Maks. liczba prób kasowania E44 | Wiersz **Zderzak zablokowany (E#44)** w Przeszkody i zderzak |
| Maks. liczba prób restartu (jeden limit dla wszystkiego) | Własny limit każdej usterki |
| Przy niskiej baterii (#31) wróć do stacji | Wiersz **Niski poziom baterii (E#31)** — kosiarka wraca się naładować, więc nie ma liczby prób |

**Przegrzanie silnika (E#2)** i **Przegrzanie noży (W#11)** czekały na Ciebie od v1.46; od v1.55.0 są
domyślnie restartowane jak inne nazwane usterki — wyłącz ich wiersze, jeśli wolisz sprawdzać je samodzielnie.

### Odzyskiwanie po usterkach RTK

Własne **błędy** RTK i pozycjonowania z firmware'u są teraz zwykłymi wierszami na liście usterek, w **RTK i
pozycjonowanie**, i są odzyskiwane, chyba że je wykluczysz — na karcie Mapa nie ma już osobnego przełącznika
*(v1.55.0)*.
To, co je wyróżnia, się nie zmieniło: zły fix to **stan, a nie zdarzenie**, więc skasowanie go, gdy
fix wciąż jest zły, tylko wywołuje go ponownie. Dlatego Toolkit czeka, aż fix wróci i **utrzyma
się**, przed każdą próbą, a wstrzymana próba nic nie kosztuje. To coś innego niż opisane niżej zabezpieczenia precyzji
i łącza — one obserwują zmierzoną jakość i czekają, aż **wróci do normy**, bez żadnego liczenia.

## 🛟 Podnieś tarczę, aby się uwolnić

Kosiarka ugrzęzła w gęstej trawie zwykle zgłasza **zablokowanie noży**; taka, która osiadła na nierównym terenie,
zgłasza **utknięcie** albo **poślizg koła**. W obu przypadkach podniesienie tarczy tnącej zwykle wystarcza,
żeby mogła wyjechać.

Gdy to jest włączone, odzyskiwanie wygląda tak: **skasuj błąd → podnieś tarczę na najwyższe ustawienie → wznów**.
Potem tarcza wraca do Twojej normalnej wysokości, gdy kosiarka kosi **bez problemów** przez ustawiony przez Ciebie
czas — każda nowa usterka zeruje ten zegar, więc tarcza nigdy nie zostaje opuszczona od razu z powrotem w miejscu,
które ją zablokowało.

| Ustawienie | |
|---|---|
| **Podnieś tarczę, aby się uwolnić** | Wł./wył. — **domyślnie wyłączone**, bo zmienia wysokość koszenia na Twoim trawniku |
| **Próby podniesienia tarczy** | 1–5, domyślnie **2** |
| **Powrót do normalnej wysokości po** | Sekundy koszenia bez problemów, domyślnie **90** |

- Używane **tylko** przy usterkach zablokowania / utknięcia / poślizgu. Usterka zderzaka, baterii, GPS czy kamery nigdy nie podnosi
  tarczy — wyższa tarcza nie rozwiązuje żadnej z nich.
- **Celowo ograniczone.** Gdy wykorzystasz swoje próby, Toolkit przestaje, zostawia kosiarkę wstrzymaną i
  wysyła Ci alert. Noże, które są naprawdę zablokowane, albo kosiarka, która naprawdę utknęła nawet na maksymalnej wysokości, nie mogą
  być ponawiane w nieskończoność.
- Wysokość jest **zawsze przywracana** — także gdy koszenie się kończy, anulujesz je albo Toolkit restartuje się
  w trakcie ratunku. Tarcza nigdy nie zostaje podniesiona.
- Każde podniesienie i powrót trafia do **Dziennika zdarzeń** z wysokościami i numerem próby.

## Opór noży — zablokowanie, utknięcie, przeciążenie prądowe, przegrzanie

Wykrywa noże, które pracują z trudem lub stanęły, **nawet gdy kosiarka wciąż zgłasza „Koszenie”**.
Wstrzymuje kosiarkę i odzyskuje ją według tych samych ustawień co powyżej.

To właśnie ono chroni silnik noży przed spaleniem się w mokrej, gęstej trawie.

## Zderzak zablokowany (E#44)

Najczęstszy **fałszywy alarm** w tych maszynach. Jego wiersz to **Zderzak zablokowany (E#44)** w **Utknięcie,
poślizg i przeszkody → Przeszkody i zderzak**, domyślnie włączony: Toolkit **kasuje go i wznawia pracę**, maksymalnie tyle razy,
ile wynosi liczba prób w tym wierszu (1–100; puste pole oznacza globalne **Próby**).

Od v1.45.0 najpierw odczekuje **Odczekaj przed restartem (sekundy)**, jak przy każdej innej usterce. Wcześniej
kasował go natychmiast, bez względu na to, co tam ustawiono, przez co ustawienie wyglądało na zepsute.

## Utknięcie / opór („Wydostaje się”)

„Utknęła — wydostaje się” to **własny manewr** kosiarki: na coś wjechała, więc cofa się, skręca
i próbuje ponownie — zwykle uwalnia się w ciągu kilku sekund. **Zatrzymaj kosiarkę, gdy natrafi na opór** daje jej
najpierw **30 sekund** na samodzielne uwolnienie się, tak jak oficjalna aplikacja, i wstrzymuje ją dopiero, jeśli
po tym czasie nadal tkwi w miejscu. Każda wersja przed v2.2.3 wstrzymywała ją w chwili pojawienia się tego stanu.
Kod zablokowania noży (zakleszczone ostrze) jest nadal obsługiwany od razu. To, czy kosiarka zostanie potem zrestartowana, określa
wiersz „Kosiarka utknęła — próbuje się uwolnić” w Utknięcie, poślizg i przeszkody.

Dziennik zdarzeń zapisuje moment rozpoczęcia: **Kosiarka napotkała opór — pozwalam jej się uwolnić**. Jeśli
widzisz to kilka razy dziennie w jednym miejscu, jest tam przeszkoda albo krawędź, o którą kosiarka ciągle zahacza.

## 🛰 Zabezpieczenie precyzji RTK — Pauza przy utracie RTK

Wstrzymuje koszenie, gdy **RTK zostanie utracone** — brak fixu albo tylko zwykły GPS — i wznawia je, gdy wróci, żeby kosiarka nie kosiła,
gdy nie jest pewna, gdzie jest.

*(v2.14.9)* Jego przełącznik, **Pauza przy utracie RTK** (Mapa → Precyzja RTK), to **ten sam przełącznik co Pauza przy utracie RTK w
oficjalnej aplikacji Lymow**, przechowywany przez kosiarkę: włącz go lub wyłącz w jednym miejscu, a drugie to pokaże. Gdy jest włączony, kosiarka także
sama się zatrzymuje, jeśli RTK pozostaje utracone (najpierw jedzie na kamerze przez maksymalnie 30 minut), a Toolkit wstrzymuje koszenie,
gdy tylko RTK zostanie utracone, i wznawia je, gdy RTK znów jest dobre. Wiersz pod przełącznikiem podaje, co zgłasza kosiarka.

Zabezpieczenie działa samodzielnie: nic w Ustawieniach nie musi być do niego włączone. Możesz dodać wyzwalacze *(v2.14.11)*:

- **Wstrzymuj też przy słabej precyzji** — domyślnie wyłączone — z limitem **Wstrzymaj, gdy precyzja gorsza niż**: wstrzymuje koszenie, gdy
  kosiarka wciąż ma RTK, ale jej szacowana precyzja jest gorsza niż limit (kosiarka z RTK Fixed może pod drzewami zgłaszać
  ±0,40 m). Pozostało włączone, jeśli limit był zmieniony przed v2.14.11. Limit zapisany dla strefy lub
  kanału obowiązuje tam w każdym przypadku.
- **Wstrzymuj też przy Fix Float** (odczyt Float kosiarki, około 40 cm)
- **Wstrzymuj też przy Brak fix** (w ogóle brak fixu satelitarnego albo tylko zwykły GPS z dokładnością do metrów). Oceniane na podstawie
  dwóch odczytów: flagi pozycjonowania kosiarki i własnego stanu odbiornika RTK, o który zabezpieczenie pyta
  co kilka sekund — świeży odczyt Fix lub Float z odbiornika liczy się jako fix, ponieważ
  sama flaga pokazuje tylko GPS przez 5 do 30 sekund po każdym wyjeździe ze stacji, podczas gdy odbiornik
  utrzymuje Fix z centymetrową precyzją (v2.2.2)

Obie dodatkowe reguły są wyszarzone, dopóki samo zabezpieczenie nie jest włączone — opcji nigdy nie da się przełączyć bez
przełącznika, którego potrzebuje, a stuknięcie wyszarzonej opcji podaje nazwę tego przełącznika. Okno pokazuje na żywo, co
zabezpieczenie widzi i co by zrobiło, każda pauza jest potwierdzana własnym stanem Wstrzymana kosiarki, a pauza, którą
zabezpieczenie powstrzymało (w strefie pomijania przy stacji, podczas powrotu do stacji) albo której nie mogło potwierdzić, jest zapisywana w dzienniku zdarzeń.

Progi można ustawić **dla każdej strefy lub kanału** — rygorystycznie przy drodze, łagodnie na otwartym polu. Zobacz
**[Mapy cieplne RTK i łącza](RTK-and-Link-Heat-Maps-pl)**.

**Stacje w szopie lub garażu** *(v2.14.11)*: fix jest zwykle słaby tuż przy stacji, więc zabezpieczenie nigdy nie wstrzymuje koszenia na
**kanale do stacji** na mapie ani podczas wyjazdu ze stacji aż do pierwszego dobrego fixu w danym koszeniu — bez żadnego ustawienia.
**Pomiń przy stacji** dodaje Twoją własną odległość (do 15 m). Limit zapisany dla kanału do stacji
nadal tam obowiązuje.

Każda pauza i wznowienie są **zapisywane z lokalizacją i precyzją** z danej chwili.

**Ty zawsze masz pierwszeństwo** *(v2.8.1)*: gdy naciśniesz **Anuluj**, **Wstrzymaj** lub **Do stacji**, kiedy zabezpieczenie RTK lub łącza
utrzymuje własną pauzę, zabezpieczenie odpuszcza — nie wznowi kosiarki później, gdy sygnał wróci.
Dziennik zdarzeń to odnotowuje („Automatyczne wznowienie zabezpieczenia porzucone”).

**Twoje Wznów też ma pierwszeństwo** *(v2.14.11)*: wznów kosiarkę — z oficjalnej aplikacji, z innego Toolkita albo z tego — gdy
zabezpieczenie RTK lub łącza utrzymuje pauzę albo by ją wstrzymało, a to zabezpieczenie **się zawiesza**, zamiast znów ją wstrzymać. Znów
czuwa, gdy jego sygnał jest dobry przez kilka sekund albo kosiarka wróci do stacji. Dziennik zdarzeń podaje „Zabezpieczenie
zawieszone” i „Zabezpieczenie znów czuwa”.

**Co widzisz na ekranie** *(v2.14.11)*: pauza, którą wysłało zabezpieczenie i którą kosiarka przyjęła, nigdy nie jest pokazywana jako „Nie udało się
wysłać polecenia”, nawet gdy chmura długo ją potwierdza (na przykład przy otwartej oficjalnej aplikacji na tym samym koncie)
— odpowiedzią jest własny stan Wstrzymana kosiarki. Powtarzający się alert pojawia się raz, z licznikiem (×3). Każda zmiana
ustawień zabezpieczenia trafia do dziennika zdarzeń ze starą i nową wartością.

## 📡 Zabezpieczenie łącza RTK

**Osobne, niezależne** zabezpieczenie, które wstrzymuje koszenie w chwili, gdy **zrywa się łącze radiowe między
bazą RTK a kosiarką**.

To ten rodzaj awarii, w którym kosiarka przestaje otrzymywać poprawki i **wyjeżdża poza granice**,
i jest to inny problem niż słaby fix satelitarny — dlatego jest to inne zabezpieczenie.

- **Wstrzymuje kosiarkę w miejscu**, czeka i **automatycznie wznawia**, gdy łącze stabilnie wróci.
- Celowo **nie odsyła automatycznie do stacji**, bo powrót do stacji też wymaga łącza.
- Opcjonalnie: *wstrzymuj też, gdy łącze jest tylko słabe*, a nie tylko całkowicie zerwane.
- **Dla każdej strefy i każdego kanału:** martwe punkty LoRa zależą od terenu, a w wielu z nich kosiarka
  dobrze trzyma kurs na kamerze — więc każda strefa lub kanał może zachować Twoje globalne ustawienie (bez nadpisania, domyślnie) albo
  zostać ustawiona na **Tylko przy całkowitym zerwaniu (ignoruj słabe)** albo **Nigdy nie wstrzymuj tutaj**. Tam, gdzie się
  nakładają, obowiązuje najostrzejsze, a ustawienie dla strefy może być tylko łagodniejsze niż globalne.
- **Pomiń przy stacji:** stacja w garażu lub stodole to stały martwy punkt; możesz kazać
  zabezpieczeniu zostawić kosiarkę w spokoju w ustalonej odległości od niej (do 15 m), żeby nie utykała
  w jedynym miejscu, z którego musi umieć wyjechać.

Oba ustawia się w 📡 **Mapa cieplna łącza ⚙️** na mapie — zobacz
**[Mapy cieplne RTK i łącza](RTK-and-Link-Heat-Maps-pl)**.

Używaj go razem z zabezpieczeniem precyzji, któregokolwiek z nich osobno albo żadnego — współpracują, więc nigdy
nie spierają się o to, kiedy wznowić. Każda pauza i wznowienie są zapisywane z lokalizacją i
wartościami łącza.

## Niski poziom baterii (#31) → powrót do stacji

Błąd niskiej baterii wysyła kosiarkę, by się **naładowała, a potem automatycznie wznowiła pracę**, zamiast zostawiać ją
gdzieś na podwórku.

---

## 🏠 Własny „powrót do stacji przy błędzie” kosiarki

Twoja kosiarka ma **własne** ustawienie, które odsyła ją do domu w chwili wystąpienia jakiegokolwiek błędu. To to samo
ustawienie co w oficjalnej aplikacji Lymow, a Toolkit teraz je pokazuje i ustawia (**Ustawienia → Ostrzeżenia i błędy**),
więc oba nigdy nie mogą się różnić.

**Ma pierwszeństwo przed auto-wznawianiem i zawsze wygrywa.** Kosiarka reaguje w ciągu kilku sekund od błędu, podczas gdy
auto-wznawianie celowo czeka (domyślnie 15 sekund) przed skasowaniem błędu i wznowieniem. Dlatego gdy to jest
włączone, zwykle znajdziesz kosiarkę **ładującą się w stacji z niedokończonym koszeniem**, a nie
taką, która sama ruszyła dalej.

- Zostaw to **włączone**, jeśli wolisz, żeby kosiarka w kłopotach sama bezpiecznie zaparkowała w domu.
- **Wyłącz** to, jeśli chcesz, żeby auto-wznawianie uruchamiało ją ponownie tam, gdzie się zatrzymała.

Ponieważ oba nie mogą działać jednocześnie, **włączenie opcji Włącz automatyczną pauzę bezpieczeństwa wyłącza to w
kosiarce** — naprawdę to wysyła i pokazuje przełącznik zablokowany w pozycji wyłączonej wraz z powodem. Przed v1.45.0
Toolkit twierdził, że to zrobił, ale nigdy niczego nie wysyłał, więc kosiarka nadal sama wracała do domu, podczas gdy
ekran mówił co innego.

Tak czy inaczej Toolkit zapisuje to przekazanie w dzienniku zdarzeń.

**To, czy potem wyśle kosiarkę z powrotem, jest Twoją decyzją, a nie Toolkita.** Od v1.46.2
niedokończone koszenie jest wznawiane po naładowaniu tylko wtedy, gdy włączone jest **Doładuj i wznów**
(**Ustawienia → Doładuj i wznów**, przechowywane w kosiarce) — kosiarka wyjeżdża przy **Twoim** poziomie „Wznów po
naładowaniu do”, a przy włączonym **Nie przeszkadzać** tylko między Godziną rozpoczęcia a Godziną zakończenia kosiarki, tak jak sama kosiarka.
Gdy to ustawienie jest wyłączone, koszenie pozostaje zaparkowane, dopóki nie wznowisz go samodzielnie.

**Odesłanie do stacji to polecenie.** Jeśli wyślesz kosiarkę do domu przyciskiem Do stacji, zostaje w domu nawet
przy włączonym Doładuj i wznów — od v2.7.4 także po restarcie lub aktualizacji Toolkita, a kod usterki
w stacji nigdy nie jest „skasowany i wznowiony” tak, by z niej wyjechała. Tylko **Wznów** albo rozpoczęcie nowego koszenia wysyła ją
ponownie. Gdy inny Toolkit lub aplikacja nadal korzysta z tego samego konta Lymow, Toolkit niczego nie restartuje
sam, dopóki to się nie skończy (informuje o tym baner). Przed v1.46.2 Toolkit mógł sam wysłać ją z powrotem, gdy się naładowała — także
wtedy, gdy celowo odesłano ją do stacji, żeby schować ją przed deszczem.

## 📡 Słaby sygnał RTK (E#15)

Słaby sygnał RTK to **stan, a nie jednorazowe zdarzenie**. Skasowanie usterki, gdy sygnał wciąż jest
słaby, po prostu wywołuje ją ponownie, więc od v1.46.2 odzyskiwanie **czeka, aż fix wróci i się
utrzyma**, zanim skasuje usterkę. Próby wstrzymane w trakcie oczekiwania **nie liczą się do Twojego limitu prób**, więc
kosiarka, która na kilka minut traci fix pod drzewem, nie zostaje spisana na straty po trzech próbach.

Od v1.55.0 jej przełącznik i liczba prób to zwykły wiersz, **Słaby sygnał RTK (E#15)**, w **RTK i
pozycjonowanie** w **Ustawienia → Ostrzeżenia i błędy**.

## 🚫 Anuluj koszenia, których Toolkit nie rozpoczął *(v2.8.1)*

Domyślnie wyłączone, w sekcji Ostrzeżenia i błędy. Gdy jest włączone, **nowe** koszenie uruchomione ręcznie z oficjalnej aplikacji,
własnym przyciskiem kosiarki albo przez inny Toolkit na tym koncie zostaje zakończone w ciągu kilku sekund, a **Po anulowaniu**
decyduje, co robi kosiarka: **Wyślij ją do stacji** (zadanie zostaje porzucone, więc Doładuj i wznów nie może wysłać jej
z powrotem) albo **Zostaw ją tam, gdzie się zatrzymała**. Toolkit dowiaduje się o starcie z własnego komunikatu Lymow „Koszenie rozpoczęte”,
nawet gdy jest rozłączony, żeby oszczędzać ruch w chmurze.

Koszenie **nigdy** nie jest anulowane, gdy:
- uruchomił je ten Toolkit (przyciski, jego własne harmonogramy, Flota, wiele map, Home Assistant przez ten Toolkit);
- kosiarka kontynuuje pracę po ładowaniu (Doładuj i wznów) albo po pauzie;
- uruchomił je **harmonogram utworzony w oficjalnej aplikacji** — Toolkit odczytuje te harmonogramy z kosiarki, a także
  nasłuchuje komunikatu Lymow „Zaplanowane koszenie rozpoczęte”, ponownie odczytuje listę harmonogramów, zanim cokolwiek anuluje,
  i w ogóle niczego nie anuluje, jeśli nie może jej odczytać.

Dziennik zdarzeń podaje, co się stało („🚫 Koszenie anulowane — Toolkit go nie rozpoczął”, a potem, czy kosiarka
to potwierdziła), a lista powiadomień ma własny wiersz **Koszenie anulowane**. Zostaw to wyłączone, jeśli uruchamiasz koszenia ręcznie
z oficjalnej aplikacji albo dzielisz konto z drugim Toolkitem lub dodatkiem Home Assistant.

**Auto-odzyskiwanie nigdy nie restartuje kosiarki w stacji** *(v2.8.1)*: usterka zgłoszona przez kosiarkę w stacji zostaje
dla Ciebie, nawet przy pełnej baterii. *(v2.8.6)* **Nie wykryto ładowania (#51)** liczy się jako bycie w stacji — dziennik zdarzeń radzi
sprawdzić styki ładowania — a usterka w drodze do stacji jest wznawiana w drodze do stacji, nigdy z powrotem do koszenia;
usterka w trakcie koszenia nadal wznawia koszenie.

## Co jest zapisywane

Każda pauza bezpieczeństwa, automatyczne wznowienie i ponowna próba trafiają do **Dziennika zdarzeń** w
**[Danych zaawansowanych](Advanced-Data-Tab-pl)**, z datą i godziną, lokalizacją i odczytami, które je
wywołały — a każdy start, pauza i wznowienie podaje, kto je spowodował. Wyłączenie **Zapisuj zdarzenia** ukrywa tylko
kody błędów i ostrzeżeń kosiarki; wszystko inne jest **zawsze** zapisywane.

**Dziennik jest przechowywany na dysku.** Przetrwa restarty, aktualizacje i zamknięcie przeglądarki — więc na pytanie „co
Toolkit robił o 3 w nocy?” naprawdę możesz odpowiedzieć następnego ranka.

**⬇️ Pobierz (.txt)** w tym dzienniku to plik, który warto dołączyć do zgłoszenia błędu.

## Sugerowana konfiguracja na start

| Zabezpieczenie | Sugestia |
|---|---|
| Wiersz **Zderzak zablokowany (E#44)** | **Wł.** (domyślnie) — to prawie zawsze fałszywy alarm |
| Restarty po usterkach | Teraz wszystko jest domyślnie restartowane — **wyłącz** usterki, którym wolisz przyjrzeć się osobiście, a globalną liczbę **Próby** trzymaj na umiarkowanym poziomie (kilka, nie kilkadziesiąt) |
| Opór noży (**Zatrzymaj kosiarkę, gdy w trakcie koszenia pojawi się usterka** / **…gdy natrafi na opór**) | **Wł.** |
| Zabezpieczenie precyzji RTK | **Wł.**, łagodnie globalnie, rygorystycznie w strefach przy drogach lub uskokach |
| Zabezpieczenie łącza RTK | **Wł.**, jeśli kosiarka kiedykolwiek przeszła w tryb offline w trakcie koszenia — a potem wyłącz konkretne martwe punkty potwierdzone na mapie cieplnej łącza |
| Wiersz **Niski poziom baterii (E#31)** — powrót do stacji | **Wł.** |
| Podnieś tarczę, aby się uwolnić | **Wł.**, jeśli kosisz wysoką trawę lub nierówny teren — 2 próby, powrót po 90 s |

Zacznij ostrożnie, a po tygodniu zajrzyj do **Dziennika zdarzeń**. Jeśli jakieś zabezpieczenie
ciągle wstrzymuje kosiarkę, problemem nie jest zabezpieczenie — mówi Ci coś prawdziwego o tym miejscu.

---

## ⚠️ Pomóż to ulepszyć

Odzyskiwanie po usterkach potrzebuje **opinii z prawdziwego świata** — kodów błędów jest więcej, niż
jakikolwiek pojedynczy trawnik kiedykolwiek wywoła. Jeśli Twoja kosiarka zgłosi kod, a Toolkit poradzi sobie z nim dobrze
albo źle, daj znać:

- **Jaki to był kod** (podaje go Dziennik zdarzeń)
- **Co się stało** — czy kosiarka wróciła do pracy, wpadła w pętlę, czy Toolkit się poddał?
- **Co według Ciebie powinno się stać**

Napisz o tym w [grupie na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/) albo otwórz
[zgłoszenie](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). To naprawdę
dzięki temu logika odzyskiwania staje się lepsza.
