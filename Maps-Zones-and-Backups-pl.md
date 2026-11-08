🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt) · [🇨🇳 简体中文](Maps-Zones-and-Backups-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Maps-Zones-and-Backups-hr) · [🇸🇮 Slovenščina](Maps-Zones-and-Backups-sl) · [🇳🇴 Norsk bokmål](Maps-Zones-and-Backups-nb) · [🇲🇾 Bahasa Melayu](Maps-Zones-and-Backups-ms) · [🇮🇳 தமிழ்](Maps-Zones-and-Backups-ta)

# Mapy, strefy i kopie zapasowe

Twoja mapa — strefy, kanały, strefy zakazane, stacja i baza RTK — jest zapisana w kosiarce i na Twoim
koncie Lymow. Toolkit odczytuje ją na żywo, rysuje dokładnie i daje Ci narzędzia do tworzenia kopii zapasowych
i przywracania, których nie ma oficjalna aplikacja.

> **Edycja map działa także przez chmurę** *(v2.11.0)*. Z **[zakładki Pilot](Remote-Tab-pl)** możesz zmieniać nazwy stref,
> usuwać je, scalać i dzielić, a **✏️ Edytuj mapę** tworzy nową strefę, strefę zakazaną lub kanał albo przerysowuje granicę,
> prowadząc kosiarkę z obrazem na żywo — bez Bluetooth. Wokół mapy Toolkit dodaje nadawanie nazw, kopie zapasowe,
> przywracanie, kopiowanie między kosiarkami i koszenie na kilku mapach.

## Wybieranie i koszenie stref ✅

Stuknij strefy na mapie, aby je zaznaczyć, a potem użyj pływającego przycisku **Koś wybrane strefy**.

**Nie ma sztucznych ograniczeń.** Toolkit pozwala zaznaczyć i skosić **dowolną** strefę — także
strefy z więcej niż jednej mapy oraz strefy świeżo scalone w oficjalnej aplikacji, które nie mają jeszcze
nazwy. Strefy nigdy nie są wyszarzane jako „nieosiągalne”. Strefę można kosić zawsze, gdy **kosiarka**
ma ją włączoną — to ta sama zasada, której używa oficjalna aplikacja. Jeśli kosiarka naprawdę nie może dojechać
w jakieś miejsce, to *ona* zgłasza „Strefa nieosiągalna” — o tym decyduje oprogramowanie Lymow,
a nie Toolkit.

**Twój wybór przetrwa zamknięcie aplikacji.** Od v1.46.2, jeśli wybierzesz strefy, uruchomisz koszenie, a potem
zamkniesz Toolkit, po ponownym otwarciu zaznaczone strefy wracają **wraz z numerami kolejności koszenia**, przez
cały czas trwania koszenia. Przywracane są tylko strefy istniejące na aktualnie wczytanej mapie, a
koszenie uruchomione z oficjalnej aplikacji jest przywracane z listy stref samej kosiarki. Gdy koszenie się zakończy,
nic nie jest przywracane — zakończone zadanie nigdy nie odtwarza swojego zaznaczenia.

## Zmiana nazwy strefy ✅ — bez Bluetooth

Zaznacz **jedną** strefę i naciśnij **Zmień nazwę strefy**. Nazwa jest wysyłana do kosiarki przez chmurę — tym
samym kanałem, którego używa oficjalna aplikacja — a Toolkit następnie **ponownie odczytuje mapę** i sprawdza,
czy nowa nazwa faktycznie została zastosowana, zanim powie Ci, że się udało.

To szczególnie przydatne przy świeżo scalonej strefie, która nie ma jeszcze nazwy — później łatwo ją
wybierzesz. Zmiana nazwy pojawia się też w oficjalnej aplikacji.

## 🧩 Użyj wielu map — koszenie na więcej niż jednej mapie 🧰

Kosiarka przechowuje **jedną aktywną mapę naraz**, dlatego oficjalna aplikacja w ogóle nie potrafi kosić
na kilku mapach. Toolkit to obchodzi:

1. Włącz **Użyj wielu map** i nałóż strefy innej zapisanej mapy na bieżącą.
2. Stuknij strefy na **obu** mapach w kolejności, w jakiej mają być skoszone.
3. Uruchom koszenie — działa jako **jedno zadanie**.

W tle Toolkit grupuje strefy według map i ustala ich kolejność: dokowanie (bezpieczny punkt
wspólny dla wszystkich map), przełączenie aktywnej mapy, skoszenie tej grupy i dalej do następnej.

> **Wymaganie:** obie mapy muszą używać **tej samej stacji**. Mogą używać **różnych baz RTK**
> *(v2.7)*: każda zapisana mapa pamięta bazę, z którą została utworzona, a gdy przejazd przełącza się na mapę
> utworzoną z inną bazą, Toolkit wiąże kosiarkę z tą bazą, czeka, aż kosiarka to potwierdzi,
> a potem czeka na łącze RTK przed koszeniem. Jeśli kosiarka odmówi powiązania, przejazd się zatrzymuje i
> podaje przyczynę. Dużą posesję z kilkoma bazami można skosić w jednym przejeździe.

Ponieważ całością steruje Toolkit, musi on działać przez cały przejazd. Jest
przycisk **Przerwij wiele map**, jeśli trzeba go zatrzymać w połowie.

## 💾 Kopie zapasowe map ✅

W **[Ustawieniach](Settings-Tab-pl)** → Mapy:

| Działanie | Co robi |
|---|---|
| **Zrób kopię połączonej kosiarki** | Zapisuje kopię bieżącej mapy kosiarki |
| **Zmień nazwę** | Nadaj jej coś znaczącego — „Wiosna, przed scaleniem” |
| **Przywróć → *kosiarka*** | Wysyła zapisaną mapę do kosiarki wybranej w Ustawieniach — i wiąże bazę RTK, z którą mapa została utworzona, jeśli różni się od obecnie powiązanej |
| **Usuń** | Usuwa punkt przywracania |
| **Pokaż kopie z** | Wyświetla punkty przywracania innej kosiarki. Przywrócenie jednego z nich na tę kosiarkę to sposób, by **kopiować mapę między kosiarkami** korzystającymi z tej samej bazy RTK |

### Kiedy robić kopię zapasową

- **Zanim zmapujesz teren od nowa, scalisz lub podzielisz strefy** w oficjalnej aplikacji. Błędy mapowania trudno
  cofnąć, a kopia zapasowa zajmuje kilka sekund. (Edycje mapy z zakładki Pilot same najpierw robią kopię zapasową mapy.)
- **Przed aktualizacją oprogramowania kosiarki.**
- **Przed odinstalowaniem Toolkita**, jeśli chcesz zachować kopie (zobacz
  **[Odinstalowywanie](Uninstalling-pl)**).
- Co jakiś czas, tak po prostu. Twoja mapa to realne godziny obchodzenia granicy.

### Przywracanie

Przywracanie zastępuje bieżącą mapę kosiarki. Kosiarka powinna być przy tym **bezczynna i w stacji**.
Po przywróceniu pozwól Toolkitowi ponownie odczytać mapę — zobaczysz, jak strefy rysują się na nowo — zanim
uruchomisz koszenie.

Każda kopia zapasowa na liście pokazuje **bazę RTK**, z którą została utworzona, i czy to ta baza, z którą
kosiarka jest teraz powiązana *(v2.7)*. Przywrócenie mapy utworzonej z inną bazą automatycznie wiąże tę bazę —
tym samym poleceniem, które wysyła aplikacja Lymow, gdy parujesz bazę; Toolkit czeka, aż
kosiarka to potwierdzi, i informuje Cię o wyniku. Jeśli kosiarka odmówi, zostaje przy obecnej
bazie.

> ⚠️ **Kopiowanie mapy do innej kosiarki działa tylko wtedy, gdy obie kosiarki używają tej samej bazy RTK**, ponieważ
> współrzędne mapy są liczone względem rzeczywistego położenia tej bazy. Skopiuj mapę do kosiarki
> z inną bazą, a strefy znajdą się w złym miejscu w terenie.

## Gdzie są przechowywane dane mapy i dlaczego są wrażliwe

Twoja mapa to **granica GPS Twojej posesji**. Toolkit przechowuje ją na Twoim własnym komputerze:

| Platforma | Lokalizacja |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | w folderze instalacji |
| Docker | folder `./data` obok `docker-compose.yml` |
| Home Assistant | trwały folder danych dodatku |

> 🔒 **Nigdy nie wklejaj surowych danych mapy ani GPS do publicznego zgłoszenia, posta na forum ani komentarza na Facebooku.**
> To lokalizacja Twojego domu. Zobacz
> **[Zgłaszanie błędów i bezpieczeństwo](Reporting-Bugs-and-Security-pl)**.

## Dopasowanie zdjęcia satelitarnego 🧰

Zdjęcia satelitarne są zwykle przesunięte o kilka stóp (około metra), przez co strefy wyglądają źle,
nawet gdy są idealne. Na mapie kliknij **🔓 Odblokuj zdjęcia**, przeciągnij **zdjęcie**, aż
pasuje do Twoich rzeczywistych stref, a potem znów je zablokuj.

**Twoje strefy nigdy się nie przesuwają — przesuwa się tylko obraz tła.** Dopasowanie jest zapamiętywane dla
lokalizacji i dostawcy zdjęć, wspólne dla każdej kosiarki w tym miejscu; przy dwóch lub więcej stacjach bazowych RTK każda stacja ma własne
(**Ustawienia → Wiele RTK → Dopasuj zdjęcia**).


### 🗺️ Nazwy ulic na mapie satelitarnej *(v1.46)*

Gdy włączone są jednocześnie **Satelita** i **Mapa ulic**, dostajesz widok hybrydowy: drogi i nazwy miejscowości
narysowane na zdjęciu lotniczym, dzięki czemu widzisz trawnik i nadal wiesz, która droga jest która. Gdy
satelita jest wyłączony, Mapa ulic jest tłem jak dotychczas. Gdy oba są wyłączone, dostajesz zwykłe tło, które
działa w pełni offline.

Etykiet nigdy nie przesuwa **🔓 dopasowanie zdjęć** — ono przesuwa *zdjęcie*, aby pasowało do Twoich
stref, a etykiety są już we właściwym miejscu.


## Bezpieczeństwo przy wielu kosiarkach 🔒

Mapa każdej kosiarki jest ściśle odizolowana. **Żadna zmiana mapy ani żadne koszenie nie może zostać wysłane, dopóki
nie dotrze własna mapa na żywo tej kosiarki** — więc polecenie nigdy nie zadziała na mapie innej kosiarki, co mogłoby
sprawić, że robot straci swoją pozycję.

Od v1.46.2 obszar mapy nie jest już w tym czasie pusty. Twoja **ostatnio zapisana mapa tej
kosiarki** jest rysowana od razu z podpisem *„Pokazuje mapę z Twojego konta Lymow (odczyt … temu) — zmiany są zablokowane, dopóki
kosiarka nie prześle własnej.”* i zostaje zastąpiona w chwili, gdy dotrze mapa na żywo. Do tego czasu każde działanie na mapie pozostaje zablokowane, dokładnie jak
wcześniej — możesz patrzeć, ale nie możesz niczego zmienić ani uruchomić koszenia na mapie, której kosiarka nie potwierdziła.

Jeśli ten przesył zostanie przerwany, Toolkit teraz **sam prosi ponownie**, zamiast w nieskończoność wyświetlać
„Wczytywanie bieżącej mapy tej kosiarki…”. Ten stan zdarzał się najczęściej zaraz po
aktualizacji i trzeba było otworzyć oficjalną aplikację, aby go przerwać.
