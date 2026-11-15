🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt) · [🇨🇳 简体中文](FAQ-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](FAQ-hr) · [🇸🇮 Slovenščina](FAQ-sl) · [🇳🇴 Norsk bokmål](FAQ-nb) · [🇲🇾 Bahasa Melayu](FAQ-ms) · [🇮🇳 தமிழ்](FAQ-ta)

# FAQ — najczęstsze pytania

## Podstawy

**Co to jest?**
Darmowy panel towarzyszący dla Lymow One. Uruchamiasz go na własnym komputerze; loguje się
Twoim kontem Lymow i steruje Twoją prawdziwą kosiarką — a do tego dodaje harmonogram, kalendarz
historii koszenia, mapę świeżości, mapy cieplne RTK i łącza radiowego oraz automatyczne zabezpieczenia.

**Czy robi go Lymow?**
Nie. To niezależny projekt społeczności — **niepowiązany z Lymow, niepopierany ani niewspierany przez
Lymow**. Nie pytaj o niego wsparcia Lymow.

**Czy coś kosztuje?**
Nie. Jest darmowy i open source (GNU AGPL v3).

**Czy zastępuje oficjalną aplikację?**
Nie — uzupełnia ją. Niektóre rzeczy, na przykład aktualizacje oprogramowania układowego, nadal robi się w oficjalnej aplikacji. Edycja
map działa w obu: od v2.11.0 **[zakładka Pilot](Remote-Tab-pl)** w Toolkicie zmienia nazwy stref, usuwa je, scala i dzieli,
a za pomocą **✏️ Edytuj mapę** tworzy strefy, strefy zakazane i kanały, prowadząc kosiarkę.

**Czy unieważni moją gwarancję?**
Rozmawia z Twoją kosiarką tak samo jak oficjalna aplikacja, używając Twojego własnego konta. Ale to Ty
odpowiadasz za przestrzeganie warunków gwarancji i lokalnych przepisów. Zobacz
**[Bezpieczeństwo i zastrzeżenia](Safety-and-Disclaimer-pl)**.

---

### Czy mogę używać Toolkita w moim języku?

Tak. Ustawienia → **Język** oferuje 24 języki, a ekran logowania ma ten sam wybór.
Wybór jest zapisywany na serwerze, więc każde urządzenie, które otwiera Toolkit, go stosuje. Strony wiki,
które istnieją w Twoim języku, są dostępne z przycisku 📚 w Twoim języku; strony jeszcze nieprzetłumaczone
otwierają się po angielsku. Zobacz [Ustawienia](Settings-Tab-pl#-język-).

## Uruchamianie

**Czy mój komputer musi być cały czas włączony?**
**Tak, dla wszystkiego, co automatyczne.** Harmonogramy, zabezpieczenia, mapy cieplne i zapisywanie
historii działają z Twojego komputera. **Karta przeglądarki nie musi być otwarta** — ale
program musi działać.

**Na jakim komputerze najlepiej go uruchomić?**
Na czymś, co działa stale i cicho: Raspberry Pi, NAS albo Home Assistant. Zwykły komputer stacjonarny też
się sprawdzi, jeśli nie usypiasz go.

**Czy musi być w tej samej sieci co kosiarka?**
**Nie** — wszystko idzie przez chmurę. **Jedynym** wyjątkiem jest darmowa ścieżka kamery przez Wi-Fi.
Zainstaluj go gdzie indziej, a kamera zawsze będzie używać **4G/danych komórkowych**. Zobacz
**[Zakładka Pilot](Remote-Tab-pl)**.

**Czy mogę uruchomić go na dwóch komputerach naraz?**
Raczej nie — chmura Lymow pozwala na **jedno połączenie na konto**, więc dwie instancje (albo jedna
instancja plus oficjalna aplikacja) będą się nawzajem na zmianę wyrzucać z sieci. Wybierz jedną.

**Czy działa z wieloma kosiarkami?**
Tak. Wybierz kosiarkę w nagłówku. Mapa każdej kosiarki jest ściśle odizolowana, więc polecenie
nigdy nie trafi do niewłaściwej.

**Które regiony są obsługiwane?**
USA Wschód (Ohio) — Ameryki, Europa (Irlandia), Azja i Pacyfik (Sydney), Azja i Pacyfik (Hongkong) i Azja i Pacyfik (Singapur) — wybierz ten, do którego należy Twoje konto Lymow.

---

## Bezpieczeństwo i sterowanie

**Czy może kosić, gdy mnie nie ma?**
Tak — po to są harmonogramy. Ale przeczytaj
**[Bezpieczeństwo i zastrzeżenia](Safety-and-Disclaimer-pl)**: robot z pracującymi nożami bez nadzoru to
Twoja decyzja i Twoja odpowiedzialność.

**Co się stanie, jeśli internet zniknie w trakcie koszenia?**
Kosiarka kosi dalej — jest autonomiczna. Zatrzymuje się *nadzór* Toolkita: zabezpieczenia
nie mogą jej wstrzymać, a Ty jej nie widzisz. Gdy połączenie wróci, Toolkit połączy się ponownie i
uzupełni historię.

**Czy noże będą się kręcić, jeśli kamera zerwie się podczas zdalnego sterowania?**
Nie. Ręczne włączenie noży w zakładce Pilot jest dozwolone tylko **wtedy, gdy dociera obraz z kamery na żywo**,
a pilnuje tego sam Toolkit. Stracisz obraz — noże się zatrzymają. Zwykłe
autonomiczne koszenie nie jest tym objęte.

**Czy może zatrzymać kosiarkę, jeśli GPS zacznie szwankować?**
Tak — do tego służy **Zabezpieczenie precyzji** RTK, z osobnym **Zabezpieczeniem łącza** na wypadek, gdy radiowe
połączenie ze stacją bazową zostanie zerwane. Zobacz
**[Zabezpieczenia](Safety-Guards-and-Auto-Recovery-pl)**.

---

## Funkcje

**Dlaczego prędkość noży jest pokazana jako Eco/Standard/Power/Turbo, a nie w obr./min?**
Bo tylko to kosiarka naprawdę przyjmuje — cztery poziomy. Wcześniejsze wersje oferowały liczbę obrotów,
którą kosiarka obcinała do maksimum, czyli noże pracowały **cały czas na Turbo**.
Pokazywanie nazw jest uczciwe. *Zmierzone* obroty znajdziesz w diagnostyce
**[Danych zaawansowanych](Advanced-Data-Tab-pl)**.

**Czy mogę zmienić prędkość koszenia w trakcie koszenia?**
Tak, od v2.13: gdy trwa koszenie, **Ustawienia kosiarki** pokazują panel **Tylko to koszenie** — wysokość koszenia,
prędkość koszenia i prędkość noży dla bieżącego koszenia, bez zmieniania zapisanych ustawień stref. Zastosuj, gdy
kosiarka kosi, a ona się wstrzyma, wprowadzi zmianę i wznowi pracę; panel mówi, czy kosiarka ją przyjęła.

**Dlaczego jest napisane „precyzja”, a nie „dokładność”?**
Bo to różne rzeczy, a liczba, którą zgłasza kosiarka, to ta pierwsza. **Precyzja**
to to, jak ściśle kosiarka uważa, że zna swoją pozycję — wartość ±0,02 m. **Dokładność** to to, jak
blisko ta pozycja faktycznie jest miejsca, w którym maszyna naprawdę się znajduje. Pozycja może być niezwykle precyzyjna i
zupełnie błędna: pewny fix przesunięty o trzy stopy (ok. 0,9 m) jest precyzyjny i niedokładny. Toolkit widzi
wyłącznie własną ocenę precyzji kosiarki, więc tak ją nazywa.

**Czy mogę ustawić zabezpieczenia inaczej w różnych częściach ogrodu?**
Tak — oba, dla każdej strefy i każdego kanału. Limity precyzji mogą być luźniejsze na otwartej przestrzeni i
ostrzejsze przy drodze; zabezpieczeniu łącza można kazać ignorować słabe łącze albo w ogóle nie wstrzymywać
w potwierdzonym martwym punkcie LoRa, gdzie kosiarka dobrze nawiguje dzięki kamerze. Tam, gdzie strefy się nakładają,
wygrywa najostrzejsze ustawienie. Zobacz **[Mapy cieplne RTK i łącza](RTK-and-Link-Heat-Maps-pl)**.

**Moja stacja stoi w garażu i kosiarka nie chce wyjechać. Co ustawić?**
Od v2.14.11 zabezpieczenie precyzji samo zostawia ją w spokoju na kanale do stacji i podczas wyjazdu ze stacji
aż do pierwszego dobrego fixu. Jeśli nadal się zatrzymuje, zwiększ **Pomiń przy stacji** — dostępne zarówno dla zabezpieczenia precyzji,
jak i zabezpieczenia łącza, do 15 m. W tym promieniu zabezpieczenia milczą, i słusznie: własne dokowanie i
odjazd Lymow korzystają z kamery, a nie z pozycji satelitarnej.

**Okno ustawień otwarte tylko do podglądu, a teraz ustawienia się zmieniły.**
Użyj **Anuluj** zamiast Gotowe — każde okno ustawień je ma i przywraca wszystko dokładnie tak,
jak było, łącznie z kolorami mapy i przełącznikami nakładek. (Te okna stosują zmiany na bieżąco, żeby
podgląd mapy aktualizował się podczas przeciągania — dlatego istnieje Anuluj.)

**Dlaczego strefa zostaje czerwona w Świeżości, choć została skoszona?**
Świeżość zalicza tylko strefy, których skoszenie zgłosiło **ukończone** koszenie. Nigdy
nie zgaduje. Przerwane koszenie się nie liczy.

**Dlaczego zdjęcie satelitarne jest przesunięte względem moich stref?**
Zdjęcia satelitarne są zwykle przesunięte o kilka stóp (około metra). Użyj **🔓 Odblokuj zdjęcia**, żeby przeciągnąć
*zdjęcie* na miejsce — **Twoje strefy nigdy się nie przesuwają**. Dopasowanie to jedno ustawienie na lokalizację i dostawcę
zdjęć, wspólne dla każdej kosiarki w tym miejscu, każdej przeglądarki i minimap kamery. Przy dwóch lub więcej stacjach
bazowych RTK każda stacja ma własne: **Ustawienia → Wiele RTK → Dopasuj zdjęcia** *(v2.8.0)*.

**Czy mogę w jednym przejeździe kosić strefy z dwóch różnych map?**
Tak — **Użyj wielu map**. Obie mapy muszą mieć tę samą stację i tę samą stację bazową RTK. Oficjalna aplikacja
tego w ogóle nie potrafi.

**Czy mogę zmienić nazwę strefy bez Bluetooth?**
Tak, przez chmurę, a Toolkit odczytuje mapę z powrotem, żeby potwierdzić, że zmiana weszła. Nowa nazwa
pojawia się też w oficjalnej aplikacji. Od v2.11.0 **[zakładka Pilot](Remote-Tab-pl)** także usuwa, scala i dzieli
strefy, a **✏️ Edytuj mapę** tworzy nowe strefy, strefy zakazane i kanały oraz przerysowuje granice, prowadząc
kosiarkę z obrazem na żywo — wszystko bez Bluetooth.

**Czy obsługuje koszenie tylko obwodu albo tylko środka?**
Kolejność koszenia oferuje **Najpierw środek**, **Najpierw obwód** i **Tylko środek**. Zobacz
**[Ustawienia koszenia](Cutting-Settings-Explained-pl)**.

**Czy mogę wyeksportować swoje dane?**
Tak — dzienniki RTK eksportują się do CSV/TXT, Dziennik zdarzeń ma **📋 Kopiuj** i **⬇️ Pobierz (.txt)**, a **Ustawienia → Kopia
zapasowa i przywracanie → Pobierz ustawienia** zapisuje w jednym pliku każde ustawienie oraz skoszone malowanie, zapis świeżości i mapy cieplne. Kopie
zapasowe map to punkty przywracania przechowywane na Twoim koncie Lymow (**Ustawienia → Mapy**).

---

### Dlaczego moja kamera Wi-Fi zawsze przełącza się na 4G?

Prawie zawsze winne są **ustawienia multicastu w routerze**. Obraz przez Wi-Fi idzie prosto z Twojego
telefonu/komputera do kosiarki, a oba urządzenia znajdują się nawzajem przez multicast — więc jeśli router go blokuje,
nigdy się nie spotkają i kamera przełącza się na 4G (który zamiast tego idzie przez chmurę).

Włącz **oba** te ustawienia: **routing multicast** (zwykle LAN → IPTV) i **IGMP Snooping**
(zwykle Sieć bezprzewodowa → Profesjonalne). Wyłączenie IGMP Snooping psuje kamerę Wi-Fi.

Poznasz, że to ta przyczyna, gdy **kamera Wi-Fi w oficjalnej aplikacji Lymow też nie działa** —
potrzebuje tego samego. Szczegóły i sprawdzony przykład: **[Rozwiązywanie problemów](Troubleshooting-pl)**.

Od v2.1.8 Toolkit najpierw próbuje własnego przekaźnika („WiFi przez Toolkit”: Toolkit pobiera obraz z kamery
przez Twoją sieć domową i przekazuje go Tobie), więc router blokujący multicast zwykle i tak daje
obraz przez WiFi — 4G to tylko ostateczność.

## Prywatność i bezpieczeństwo

**Dokąd trafiają moje dane logowania?**
Do chmury Lymow, tak samo jak w oficjalnej aplikacji. Są przechowywane na **Twoim** komputerze. Nikt
inny ich nie dostaje.

**Czy moje dane są gdzieś wysyłane?**
Żadnej analityki zewnętrznej, żadnej telemetrii do projektu. Twoja mapa, historia i ustawienia zostają
w folderze danych Toolkita na Twoim komputerze.

**Czy link zdalny jest bezpieczny?**
Udostępnia Twój panel w internecie, chroniony Twoim hasłem do panelu. Użyj mocnego,
unikalnego hasła albo ogranicz się do dostępu przez LAN/VPN. Jest domyślnie włączony; wyłącz **Dostęp z zewnątrz** (na pasku u góry
pulpitu), a link zostanie zamknięty, a nie tylko ukryty. Zobacz
**[Dostęp zdalny](Remote-Access-and-Phone-pl)**.

**Dlaczego Windows Defender oznaczał plik .exe?**
Fałszywy alarm dla niepodpisanego instalatora. Plik `.exe` nie jest już publikowany — **`.msi`** to instalator dla Windows,
a Defender go nie rusza. Szczegóły w **[Instalacja na Windows](Install-Windows-pl)**.

---

## Aktualizacje i pomoc

**Jak zaktualizować?**
Pobierz ponownie z [najnowszego wydania](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)
i zainstaluj na istniejącą wersję. Twoje dane zostają. Zobacz **[Aktualizowanie](Updating-pl)**.

**Skąd wiem, co się zmieniło?**
**[Historia wydań](Release-History)** — napisana prostym językiem.

**Gdzie szukać pomocy?**
[Grupa na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/) na pytania,
[zgłoszenia](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose) na błędy oraz
[prywatne zgłoszenie](https://github.com/AppGuy77/lymow-toolkit-downloads/security/advisories/new)
w sprawie problemów z bezpieczeństwem. Zobacz **[Zgłaszanie błędów](Reporting-Bugs-and-Security-pl)**.

**Czy mogę pomóc w rozwoju albo poprosić o funkcję?**
Tak — otwórz
[prośbę o funkcję](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose).
Szczególnie cenne są opinie z prawdziwego użytkowania dotyczące **odzyskiwania po usterkach**: który kod błędu i co
się stało.
