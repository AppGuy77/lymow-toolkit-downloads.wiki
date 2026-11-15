🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt) · [🇨🇳 简体中文](Troubleshooting-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Troubleshooting-hr) · [🇸🇮 Slovenščina](Troubleshooting-sl) · [🇳🇴 Norsk bokmål](Troubleshooting-nb) · [🇲🇾 Bahasa Melayu](Troubleshooting-ms) · [🇮🇳 தமிழ்](Troubleshooting-ta)

# Rozwiązywanie problemów

Zacznij tutaj. Większość problemów należy do jednej z tych grup.

---

## Mapa wygląda źle albo brakuje na niej mojej kosiarki

**Przed v1.49.1**, jeśli własna mapa kosiarki jeszcze nie dotarła, Toolkit mógł narysować **kopię zapasową
zapisaną wcześniej** — czasem sprzed miesięcy — bez żadnego oznaczenia, że to kopia. Już tak nie robi:
kopie zapasowe służą tylko do przywracania. Jeśli mapy nie da się pokazać, Toolkit mówi teraz dlaczego
(uśpienie, ponowne łączenie, inna aplikacja trzyma połączenie konta z chmurą albo wygasło logowanie),
a gdy pokazuje kopię z Twojego konta Lymow, podaje, jak stara jest ta kopia.

**Brakująca ikona kosiarki** na poza tym poprawnej mapie to osobna usterka, również naprawiona w v1.49.1:
kosiarka zaparkowana w punkcie początkowym swojej mapy zgłaszała pozycję w sposób, który mapa odrzucała. Jeśli ikony
nadal nie ma po aktualizacji, mapa powie teraz, że nie zgłoszono żadnej pozycji — niektóre
kosiarki zgłaszają ją tylko podczas koszenia.

## „Refresh Token has expired” / Toolkit wygląda na połączony, ale nic nie działa

Twoje logowanie do Lymow wygasło. Chmura Lymow daje każdemu logowaniu ważność około miesiąca i
nic tutaj nie może jej przedłużyć.

**Od v1.49** Toolkit to mówi i sam pokazuje ekran logowania z wypełnionym adresem e-mail i
regionem — zaloguj się i gotowe. Zaznacz przy okazji **Nie wylogowuj mnie**, a nie
zapyta ponownie ([jak to jest chronione](First-Run-and-Sign-In-pl)).

**W v1.48.2 i starszych** nie miał jak Ci tego powiedzieć: lista kosiarek się nie wczytywała, przyciski nic nie robiły,
a rozwiązaniem było **Wyloguj** (w prawym górnym rogu) i ponowne zalogowanie — jedyna czynność, która czyściła zapisane
logowanie.

**W v2.8.1** kosiarka, która przeszła w uśpienie (zatrzymana, nic do przechwycenia), mogła znów to ukryć:
nagłówek pokazywał **offline** lub **uśpiony** albo **nie udało się połączyć: CloudAuthExpired**, a ekran logowania
się nie pojawiał. **Od v2.8.2** ekran logowania pojawia się bez względu na to, jak Toolkit się o tym dowie — także przez
link zewnętrzny, gdzie logowanie przez Google i Apple otwiera się wewnątrz strony — a przy **Nie wylogowuj mnie**
Toolkit sam loguje Cię ponownie, nawet w trakcie pracy.

Nic w kosiarce się nie zmienia, a zapisany link do dostępu spoza domu nadal działa, więc możesz
zalogować się z dowolnego miejsca.

## 🌐 W ogóle nie mogę otworzyć panelu

**1. Czy on w ogóle działa?**

| Platforma | Sprawdzenie |
|---|---|
| Windows | `Get-Service LymowToolkit` w PowerShell — albo użyj ikony **Lymow Tray** |
| Linux | polecenie `sudo systemctl status lymow` |
| macOS | czy okno Terminala z `./lymow` jest nadal otwarte? |
| Docker | `docker compose ps` i `docker compose logs --tail 50` |
| Home Assistant | strona dodatku musi pokazywać **Uruchomiony** |

**2. Czy sam komputer-host może się z nim połączyć?**

```bash
curl -v http://localhost:8787
```

- **Działa lokalnie, nie działa z innych urządzeń** → zapora albo zły adres IP → sekcja poniżej.
- **Nie działa także lokalnie** → sprawdź logi:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / zakładka **Dziennik** dodatku
  - Szukaj `Uvicorn running on http://0.0.0.0:8787` — jeśli tej linii brakuje, program w ogóle
    nie wystartował, a błąd nad nią mówi dlaczego.

**3. Używasz Dockera i działa na `localhost`, ale z telefonu połączenie jest odrzucane?**
Prawie na pewno używasz złego pliku compose. Linux/NAS/Pi używają `docker-compose.yml`;
Docker Desktop na macOS/Windows używa `docker-compose.desktop.yml`. Zobacz
**[Instalacja z Dockerem](Install-Docker-pl)**.

---

## 📱 Działa na komputerze, ale nie z telefonu

1. **Dobry adres?** Użyj **adresu IP w sieci LAN** komputera, a nie `localhost`:
   `ipconfig` (Windows) · `hostname -I` (Linux) · Ustawienia systemowe → Wi-Fi → Szczegóły (macOS).
2. **Ta sama sieć Wi-Fi?** Telefony uwielbiają po cichu przełączać się na dane komórkowe albo na sieć dla gości,
   odizolowaną od reszty sieci LAN.
3. **Zapora** — zwykle to ona jest winna:
   - **Linux:** `sudo ufw status verbose`; jeśli port 8787 nie jest dozwolony:
     `sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload`
   - **Windows:** zaakceptuj monit Dockera/Windows albo w PowerShell uruchomionym jako administrator:
     `New-NetFirewallRule -DisplayName "Lymow Toolkit" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787-8789,8792-8799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 18788-18799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 18788-18799`
     (Instalator `.msi` dodaje te reguły za Ciebie — jeśli je usunięto, to polecenie je przywraca.
     Zakres 18788-18799 przenosi obraz z kamery WiFi do przeglądarek na innych komputerach w Twojej sieci.)
   - **macOS:** Ustawienia systemowe → Sieć → Zapora → zezwól na połączenia przychodzące.

---

## 🔑 Problemy z logowaniem

**Mojej kosiarki nie ma na liście.**
W dziewięciu przypadkach na dziesięć to **zły region**. Użyj **Wyloguj** → **Wyloguj z tego urządzenia** w nagłówku, a potem zaloguj się
ponownie, wybierając **USA Wschód (Ohio) — Ameryki**, **Europa (Irlandia)**, **Azja i Pacyfik (Sydney)**, **Azja i Pacyfik (Hongkong)** lub **Azja i Pacyfik (Singapur)** — ten, w którym założono Twoje konto
Lymow.

**Logowanie przez Google lub Apple się nie kończy.**
- Korzystasz z **telefonu lub innego komputera**? Przeglądarka logowania działa na **komputerze
  z Toolkitem**, więc menedżer haseł w telefonie nie może jej wypełnić — wpisz hasło jeden raz.
- **Apple z telefonu lub innego komputera:** użyj adresu e-mail i hasła konta Apple oraz
  6-cyfrowego kodu. Opcja Apple **Zaloguj się przez iPhone’a** jest dostępna tylko wtedy, gdy logujesz się bezpośrednio
  na komputerze z Toolkitem.
- To, że okno logowania **samo się zamyka**, jest normalne. Wróć do karty z Toolkitem; zwykle
  logowanie jest już zakończone.
- Na **serwerze Linux bez ekranu** logowanie używa lokalnego Chromium. Jeśli nie dało się go zainstalować,
  użyj zamiast tego **e-maila i hasła** — to nie wymaga niczego z powyższych.
- Zobacz **[Pierwsze uruchomienie i logowanie](First-Run-and-Sign-In-pl)**.

**Nie pamiętam hasła do panelu.**
Użyj **Nie pamiętasz hasła?** na ekranie blokady. Czyści to hasło, aby można było ustawić nowe, a dla
bezpieczeństwa wylogowuje też Toolkit z Twojego konta Lymow — tak by nikt nie mógł dostać się do kosiarki samym
nowym hasłem. Potem logujesz się ponownie do Lymow; mapy, kopie zapasowe i ustawienia zostają zachowane.

Dopóki nie zalogujesz się ponownie do Lymow, zaplanowane koszenia i zabezpieczenia są zatrzymane.

---

## 🔌 „Inna aplikacja używa tego konta” / ciągle się rozłącza

**Chmura Lymow pozwala na jedno połączenie na konto.** Jeśli oficjalna aplikacja na telefon, druga
instalacja Toolkita (np. na NAS-ie *i* jako dodatek Home Assistant) albo inna integracja jest zalogowana
w tym samym czasie, na zmianę wyrzucają się nawzajem do trybu offline.

Toolkit to wykrywa i radzi sobie z tym łagodnie — informuje o tym w nagłówku, odpuszcza
zamiast walczyć o połączenie i zapisuje każde zerwanie w **Dzienniku zdarzeń**. Polecenia
takie jak przełącznik światła przetrwają krótkie zerwanie, zamiast kończyć się błędem.

**Rozwiązanie:** uruchamiaj **jedną** instancję Toolkita i zamykaj oficjalną aplikację Lymow, gdy
akurat z niej nie korzystasz.

Nagłówek odróżnia też **„ponowne łączenie z kosiarką…”** od zdrowego, bezczynnego połączenia, więc widzisz
różnicę między prawdziwym problemem a zwykłą ciszą.

---

## 🎯 Strefa jest koszona złym wzorem lub ze złymi ustawieniami

Przed v1.50.3 rozpoczęcie koszenia mogło po cichu skasować część zapisanych w kosiarce ustawień strefy
(kosiarka zastępuje ustawienia strefy w całości, a Toolkit zapisywał tylko ich część) — strefa
z własnym kątem była wtedy koszona wzorem globalnym. v1.50.3 naprawia zapis, ale strefa,
która już została wyczyszczona, pozostaje taka, dopóki nie zostanie zapisana ponownie: **otwórz ustawienia tej strefy
i naciśnij raz Zapisz**. Dziennik zdarzeń pokaże wtedy „Ustawienia strefy wysłane” i „Ustawienia strefy potwierdzone na
kosiarce” ze wszystkim, czego strefa faktycznie użyje.

## 📷 Kamera się nie uruchamia

1. **Czy kosiarka jest wybudzona?** Uśpiona kosiarka w stacji nie może zasilić kamery. Wybudź ją i spróbuj
   z kosiarką **poza stacją**.
2. **Wi-Fi czy 4G.** Darmowa ścieżka kamery przez Wi-Fi działa tylko wtedy, gdy **Toolkit jest w tej samej
   sieci co kosiarka**. Przy instalacji gdzie indziej kamera zawsze używa **4G — danych komórkowych**.
   Linia stanu mówi, którego z nich używasz.

2b. **TWÓJ ROUTER MUSI PRZEPUSZCZAĆ MULTICAST.** To zdecydowanie najczęstsza przyczyna sytuacji „kamera Wi-Fi
   nigdy się nie łączy, zawsze przełącza się na 4G” — i wygląda to dokładnie jak zepsuta kamera, zarówno w
   Toolkicie, **jak i** w oficjalnej aplikacji Lymow. Kamera Wi-Fi to **bezpośrednie połączenie między Twoim
   telefonem/komputerem a kosiarką**, a oba urządzenia odnajdują się za pomocą **multicastu** (mDNS). Jeśli router
   blokuje lub przycina multicast między urządzeniami bezprzewodowymi, nigdy się nie spotkają, więc obraz nigdy
   się nie pojawi. Sprawdź w routerze te ustawienia (nazwy różnią się w zależności od producenta):

   | Ustawienie | Wartość |
   |---|---|
   | **Enable multicast routing** / Włącz routing multicast (LAN → IPTV) | **Enable** (Włącz) |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** (Włącz) |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable |

   Działający przykład (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable,
   IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **Wyłączenie IGMP Snooping psuje kamerę
   Wi-Fi** — musi być WŁĄCZONE, razem z routingiem multicast.

   Upewnij się też, że kosiarka i Twój telefon/komputer są w **tej samej sieci** — nie w sieci dla gości ani w sieci IoT,
   którą większość routerów celowo izoluje od wszystkiego innego.

   Gdy tak się dzieje, z kosiarką ani z Toolkitem nic nie jest nie tak: **4G nadal działa**, bo
   idzie przez chmurę, a nie przez Twoją własną sieć.

2c. **SŁABY sygnał Wi-Fi to inny problem.** Jeśli Toolkit pokazuje *„WiFi słabe (… dBm)”* z odczytem **-75 dBm** lub niższym, żadne ustawienie routera nie pomoże — własne
   Wi-Fi kosiarki jest za słabe, by przenieść strumień wideo z miejsca, w którym stoi. Przestaw kosiarkę bliżej, dodaj
   punkt dostępowy / wzmacniacz w pobliżu trawnika albo używaj 4G dla kamery. (Telemetria i polecenia są
   malutkie i działają przy słabym łączu jeszcze długo po tym, jak wideo przestanie.)
3. **Wymuszanie.** Ustawienie **Link kamery** (Auto / WiFi / 4G) pozwala wybrać. Jeśli Twoja
   kosiarka zawsze pracuje tylko na sieci komórkowej, ustaw **4G**. Wybór dotyczy jednej kosiarki i jest wspólny dla
   zakładki Pilot, kamery w Przeglądzie i siatki, na każdym urządzeniu, z którego się logujesz.
3b. **Odrzucony obraz mówi dlaczego.** Gdy Toolkit nie pokaże obrazu przez WiFi, linia stanu
   podaje przyczynę — na przykład to, że kosiarka nie zgłosiła jeszcze własnego adresu, a
   zapis w chmurze należy do innej kosiarki — i sam ponawia próbę, gdy kosiarka odpowie.
   Ogólna rada „ta sama sieć / multicast” pojawia się tylko wtedy, gdy nic w ogóle nie odpowiedziało.
3c. **„WiFi przez Toolkit” to przekaźnik** (v2.1.8). Poza domem, przez Home Assistant lub Nabu Casa albo gdy
   bezpośrednie połączenie się nie zestawiło, Toolkit pobiera obraz z kamery przez Twoją sieć domową i przekazuje go Tobie.
   Jeśli zostanie odrzucony, linia stanu pokazuje własny powód Toolkita —
   na przykład zapełniony dysk danych (Toolkit podaje wolne miejsce). iPhone pokazujący **„Stuknij, aby
   uruchomić obraz na żywo”** oznacza, że to sam telefon zablokował autoodtwarzanie (tryb niskiego zużycia energii): stuknij. Komputer z Windows,
   iPhone lub iPad na zwykłej stronie `http://` dekoduje obraz z przekaźnika własnym dekoderem Toolkita wewnątrz strony
   *(v2.9)*, przez to samo połączenie co strona — bez dodatkowego portu do otwarcia.
4. **Sam ponawia próbę raz** na 4G, a potem mówi wprost, że nie udało się uruchomić, zamiast
   kręcić się w nieskończoność. Obraz, który zerwie się w trakcie, pokazuje **„Łącze utracone · czekam…”**.
5. **Na macOS i Linuxie przed v1.44.0 kamera Wi-Fi w ogóle nie działała.** Brakowało potrzebnego
   jej komponentu (ffmpeg), więc po cichu przechodziła na **4G — dane komórkowe**, w każdej
   sesji. Aktualizacja to naprawia — a od v1.50.2 ffmpeg nie jest już w ogóle używany: kamera Wi-Fi działa na
   znacznie mniejszym programie pomocniczym (go2rtc), który instalator konfiguruje za Ciebie i informuje, jeśli nie może.
6. **Na macOS instaluj z `sudo`.** Bez tego Toolkit działa jako zwykła aplikacja w tle,
   a macOS blokuje takim aplikacjom dostęp do urządzeń w Twojej własnej sieci — kamera kończy się błędem
   **„No route to host”**, mimo że kosiarka jest osiągalna. Zobacz
   **[Instalacja na macOS](Install-macOS-pl)**.

Od v1.44.0 Toolkit mówi, *dlaczego* kamera zawiodła, zamiast zawsze obwiniać Wi-Fi — brakujący
komponent, nieosiągalna kosiarka i odrzucony strumień są teraz opisywane inaczej.

Zobacz **[Zakładka Pilot](Remote-Tab-pl)**.

---

## 🌍 Kod QR pokazuje tylko mój lokalny adres IP

Ekran telefonu pokazuje `http://192.168.x.x:8787`, a link do dostępu spoza domu nigdy się nie pojawia.

Link zewnętrzny potrzebuje małego programu pomocniczego. Jest dołączony w Windows, Dockerze i Home Assistant,
a pobierany podczas instalacji na **Linuxie lub macOS** — więc jeśli to pobieranie się nie skończyło, dostęp
z zewnątrz nigdy nie mógł wystartować. Przed **v1.46.3** nic o tym nie informowało, dlatego wyglądało to tak, jakby
link po prostu działał wolno.

**Zaktualizuj do v1.46.3 lub nowszej.** Toolkit sam instaluje program pomocniczy przy starcie i za każdym razem, gdy
ponownie włączasz dostęp z zewnątrz, sprawdza, czy działa, zanim go użyje, a ekran telefonu mówi teraz,
czy trwa pobieranie albo dlaczego nie może wystartować. Nie trzeba niczego instalować ręcznie.

Warto sprawdzić jeszcze dwie rzeczy: do utworzenia linku potrzebne jest
**zalogowanie do konta Lymow**, a przełącznik **Dostęp z zewnątrz** (obok przycisku QR) musi być włączony. Wszystkie szczegóły w
**[Dostęp zdalny i telefon](Remote-Access-and-Phone-pl)**.

---

## 🔁 Znacznik dostępu z zewnątrz miga między Uruchamianie a Usługa nie działa

Znacznik obok przełącznika **Dostęp z zewnątrz** co kilka sekund zmienia się między ⌛ Uruchamianie a ❌ Usługa nie działa,
a mimo to adres mower-xxxx nadal otwiera się na telefonie.

Przed **v2.7.0** przekaźnik przechowywał tylko jeden klucz na konto Lymow. Przy dwóch Toolkitach zalogowanych na to samo
konto — dodatku Home Assistant i komputerze albo nowym komputerze, gdy stary nadal działa — każdy wyrzucał
drugi z przekaźnika mniej więcej co 30 sekund, a Twój adres działał z tego, który akurat go trzymał w danej
chwili. Migający Toolkit był tym, który był odrzucany.

**Zaktualizuj do v2.7.0 lub nowszej.** Oba Toolkity pozostają teraz zarejestrowane, a znacznik mówi, co faktycznie
się dzieje: **Klucz odrzucony przez przekaźnik — rejestruję ponownie** naprawia się samo w ciągu około 30 sekund; **Adres
używany przez inny Toolkit na tym koncie** oznacza, że Twój adres trzyma drugi Toolkit (tylko jeden może naraz,
a ten sprawdza ponownie co 30 sekund); **Przekaźnik nieosiągalny** oznacza, że ten komputer nie może teraz połączyć się z
serwerem przekaźnika. Jeśli chcesz używać tylko jednego Toolkita, wyloguj — lub odinstaluj — ten, którego już
nie używasz. Wszystkie szczegóły w **[Dostęp zdalny i telefon](Remote-Access-and-Phone-pl)**.

---

## 🗓️ Zaplanowane koszenie się nie odbyło

Od najbardziej prawdopodobnej przyczyny:

1. **Toolkit nie działał** — komputer wyłączony, uśpiony, usługa zatrzymana, kontener nie działa.
   Harmonogramy uruchamia *Twój komputer*. To przyczyna numer jeden.
2. **Strefa czasowa** — **Ustawienia → Strefa czasowa** (osobna sekcja od v1.45.0); harmonogramy uruchamiają się
   o tej godzinie lokalnej, a nie według strefy czasowej przeglądarki czy komputera, na którym działa Toolkit.
3. **Kosiarka nie mogła ruszyć** — stoi w stacji z usterką, ma słabą baterię albo pada deszcz, a „Koszenie w deszczu”
   jest wyłączone.
4. **Powiązane zadanie tego samego dnia** wciąż czekało na zakończenie poprzedniego koszenia.
5. **Rywalizacja o połączenie** — zobacz sekcję powyżej.

**Dziennik zdarzeń** w **[Dane zaawansowane](Advanced-Data-Tab-pl)** mówi, która to była przyczyna.

---

## 🌱 Świeżość / Kalendarz wygląda źle lub działa wolno

**Przy pierwszym otwarciu trwa to chwilę.** Toolkit czyta Twoją **prawdziwą** historię koszenia z chmury
Lymow, strona po stronie. Rozgrzewa się od razu po połączeniu, a potem korzysta z pamięci podręcznej. Pozostawienie
Toolkita uruchomionego utrzymuje ją w gotowości.

**Skoszona strefa nadal jest czerwona.** Świeżość zalicza tylko strefy, które **zakończone** koszenie faktycznie
zgłosiło jako skoszone — nigdy nie zgaduje. Przerwane koszenie albo koszenie, które nie zgłosiło listy stref,
nie koloruje niczego. To celowe: zbyt optymistyczna zieleń jest gorsza niż nieaktualna czerwień.

**Wszystko jest zielone / wszystko jest czerwone.** Sprawdź progi dni w
**[Ustawienia](Settings-Tab-pl)** i spróbuj przełączyć **Zaawansowane** (uwzględnia każdą kosiarkę na
koncie). Jeśli nadal jest wyraźnie źle, warto to
[zgłosić](Reporting-Bugs-and-Security-pl).

---

## 🖌️ Zamalowanie skoszonego obszaru wygląda źle

- **Prawie nic nie jest zamalowane, choć postęp pokazuje 50-60%?** To był błąd, naprawiony w
  **v1.45.1** — [zaktualizuj](Updating-pl). Wcześniej Toolkit rysował raport kosiarki jako cienki
  ślad punktów zamiast obszarów, które opisuje, więc wypełniały się tylko wąskie pasy, a
  otwarty trawnik wyglądał na nietknięty.
- **Zamalowanie jest dużo cieńsze niż kiedyś?** To celowe, od **v1.45.2**. Wcześniej było
  rysowane mniej więcej cztery razy za szeroko — pas o szerokości około 1,7 m dla kosiarki, która kosi 16 cali (ok. 41 cm) — co
  zakrywało luki. Teraz jest rysowane z prawdziwą szerokością koszenia, więc pominięte pasy i zakładki widać
  uczciwie. Sam wypełniony skoszony obszar się nie zmienił; pochodzi wprost z kosiarki.
- **Wszędzie zielono oprócz kilku łat wewnątrz strefy?** Te łaty są prawidłowe — kosiarka
  zgłasza fragmenty, które musiała pominąć (przeszkody, teren, do którego nie mogła dotrzeć), a Toolkit pokazuje
  je, zamiast udawać, że strefa jest jednolita.
- **Ukończona strefa pokazuje teraz luki tam, gdzie wcześniej była cała zielona?** To celowe, od
  **v1.48.2**. Ukończenie strefy wypełniało kiedyś cały jej kształt, co zamalowywało teren, do którego
  kosiarka nigdy nie dotarła. Mapa pokazuje teraz tylko to, co kosiarka zgłosiła jako skoszone, więc
  ukończona strefa może wyglądać na łaciatą — a tam, gdzie tak wygląda, trawnik też jest łaciaty.
- Pokazuje **bieżącą sesję koszenia** i **czyści się automatycznie, gdy zaczyna się nowe koszenie** —
  z Toolkita, z oficjalnej aplikacji albo z harmonogramu.
- **Przycisk 🗑️** usuwa je na stałe do następnego koszenia; to usunięcie przetrwa ponowne uruchomienia.
- Wyłączenie przełącznika **Skoszono** tylko je **ukrywa** — zapis trwa dalej.
- Zamalowanie pojawia się tylko tam, gdzie kosiarka faktycznie kosi, więc kanały są niebieskie, a strefy zakazane
  pozostają puste. To poprawne zachowanie, a nie błąd.

---

## ⏸️ Kosiarka ciągle się wstrzymuje (albo nigdy się nie wstrzymuje)

**Wstrzymuje się stale w jednym miejscu.** To miejsce mówi Ci coś prawdziwego — sprawdź je na
**[Mapa cieplna łącza i Mapa cieplna precyzji](RTK-and-Link-Heat-Maps-pl)**. Jeśli kosiarka naprawdę dobrze się tam prowadzi
według jej kamery, ustaw tę strefę lub kanał na **Tylko przy całkowitym zerwaniu (ignoruj słabe)** albo **Nigdy nie wstrzymuj
tutaj** (zabezpieczenie łącza) albo daj jej luźniejszy limit precyzji. Ustaw to dla *tego miejsca*, a nie globalnie.

**Wstrzymuje się w chwili rozpoczęcia koszenia, nawet przy ustawionym „Pomiń przy stacji”.** Naprawione w v1.41. Dwie
osobne usterki: ustawienie nigdy nie było stosowane przy stacji, a wartość zabezpieczenia precyzji nigdy nie była
zapisywana, więc przy każdym ponownym połączeniu i restarcie wracała do 0. Zaktualizuj, a potem sprawdź, czy wartość nadal jest ustawiona
po restarcie.

**Nie chce opuścić stacji.** Jeśli stacja stoi w garażu, stodole albo tuż przy ścianie domu,
fix i łącze radiowe są tam słabe. Od v2.14.11 zabezpieczenie precyzji samo pomija kanał do stacji i
wyjazd ze stacji aż do pierwszego dobrego fixu; dla wszystkiego poza tym albo dla zabezpieczenia łącza zwiększ **Pomiń przy
stacji** — oba zabezpieczenia mają to ustawienie, do 15 m.

**Wznawiam ją, a ona od razu znów się wstrzymuje.** Przed v2.14.11 zabezpieczenie RTK wstrzymywało kosiarkę zaraz po wznowieniu,
gdy fix był wciąż zły — także po wznowieniu z oficjalnej aplikacji. Od v2.14.11 wznowienie zawiesza zabezpieczenie, dopóki sygnał
znów nie będzie dobry; zaktualizuj.

**Wstrzymała się kilka sekund po opuszczeniu stacji z „Tylko GPS” na ekranie, a oficjalna aplikacja pokazywała
Fix.** Przed v2.2.2 zabezpieczenie precyzji oceniało wyłącznie flagę pozycjonowania kosiarki, a ta flaga
pokazuje Tylko GPS przez 5 do 30 sekund po każdym wyjeździe, podczas gdy odbiornik RTK pozostaje w trybie Fix z
precyzją centymetrową. Od v2.2.2 werdykt opiera się na obu odczytach, więc zaktualizuj. Jeśli nadal
się to zdarza, otwórz logi RTK: wiersz z **Jakość fix** 1 i **RTK** 2 to właśnie ta chwilowa zmiana, potwierdzona przez
odbiornik; wiersz z **Fix** 0 lub 1 i **RTK** 0 to prawdziwa utrata fixu w tym miejscu.

**Mam ustawiony luźny limit, a i tak się wstrzymuje.** W wersjach przed v1.39 bardzo słaby odczyt sprawiał, że
Toolkit brał pod uwagę większość posesji naraz i stosował najostrzejszy limit, jaki gdziekolwiek znalazł, więc
luźny limit ustawiony dla dokładnie tego miejsca nigdy nie mógł zadziałać. Zaktualizuj. Sprawdź też, czy nic *nakładającego się*
na to miejsce nie ma ostrzejszego ustawienia — najostrzejsze zawsze wygrywa.

**Nigdy się nie wstrzymuje.** Upewnij się, że główny przełącznik zabezpieczenia jest włączony w oknie ⚙️ i że Toolkit
naprawdę działa — zabezpieczenia działają tylko wtedy, gdy on działa.

**Losowe pauzy, oba zabezpieczenia RTK wyłączone, nic z oficjalnej aplikacji, Wznów zawsze działa.** To była
reguła oporu. Kosiarka zgłasza „utknęła — wydostaje się” za każdym razem, gdy cofa się i skręca, by coś
ominąć, a każda wersja przed v2.2.3 wstrzymywała ją w chwili, gdy pojawił się ten stan — przerywając
manewr, który kosiarka dokończyłaby sama — a przy wyłączonym auto-wznawianiu stała potem Wstrzymana bez
kodu usterki (więc bez powiadomienia w aplikacji). Miejsca ze słabym RTK pogarszają sprawę: kosiarka częściej tam zbacza i się ślizga.
Od v2.2.3 reguła daje kosiarce najpierw **30 sekund** na samodzielne uwolnienie się, tak jak robi to oficjalna
aplikacja. Zaktualizuj, a potem otwórz dziennik zdarzeń: każdy wiersz **Koszenie wstrzymane** (🟡) mówi, **kto je wstrzymał**
— Toolkit (i która reguła, zabezpieczenie lub przycisk) albo „NIE zlecone przez Toolkit”, co oznacza, że
kosiarka wstrzymała się sama albo zrobiła to inna aplikacja. Od v2.8.0 każdy start (🟢) i wznowienie (🟣) mówią to samo. Ten wiersz to pierwsza rzecz do przeczytania przy każdej pauzie, której się
nie spodziewasz.

## 🎮 Zdalne sterowanie zakończyło moje koszenie

Naprawione w v1.41. Wyjście ze sterowania ręcznego anulowało kiedyś koszenie i porzucało jego postęp. Teraz
koszenie zostaje **wstrzymane**, więc naciskasz **Wznów** i kosiarka kontynuuje.

Od v2.2.3 ta pauza następuje tylko wtedy, gdy kosiarka rzeczywiście była zdalnie sterowana. Akcje Home Assistant
zatrzymania, powrotu do stacji i anulowania też na wszelki wypadek wyprowadzają kosiarkę z trybu zdalnego, a przed v2.2.3 ten
krok wstrzymywał kosiarkę, która po prostu kosiła. Dziennik zdarzeń pokazuje albo **Opuszczono zdalne sterowanie — koszenie wstrzymane (nie anulowane), naciśnij Wznów**,
albo **Opuszczono zdalne sterowanie — koszenie nie zostało wstrzymane**.

**Od v2.8.2** tylko opuszczenie **zakładki Pilot** wyprowadza kosiarkę ze zdalnego sterowania — przechodzenie między
pozostałymi zakładkami już tego nie robi, więc kosiarka, którą ktoś prowadzi z oficjalnej aplikacji, pozostaje nietknięta. Kosiarka, którą
Toolkit przełączył na zdalne sterowanie, a potem porzucił (strona zamknięta, telefon zablokowany, sieć zerwana),
jest z niego wyprowadzana po mniej więcej minucie: **Opuszczono zdalne sterowanie — nic nią nie sterowało ani nie oglądało jej kamery (strona, która ją kontrolowała, zniknęła)**,
a trwające koszenie jest wstrzymywane, nigdy anulowane.

## 🔒 „Update check failed — certificate verify failed”

Naprawione w **v1.48.2**. Jeśli masz wcześniejszą wersję, musisz raz zaktualizować ręcznie (pobierz
instalator z [najnowszego wydania](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest));
potem aktualizacje w aplikacji działają normalnie.

Toolkit mógł się logować, pokazywać kosiarkę i działać bez zarzutu, a mimo to nie potrafił sprawdzić ani zainstalować
aktualizacji z powodu błędu certyfikatu — a jego własny komunikat niepomocnie sugerował, że winny jest
antywirus lub serwer proxy. Zwykle nie był winny ani jeden, ani drugi. Różne części Toolkita sprawdzały certyfikaty internetowe
według różnych list, a część obsługująca aktualizacje używała listy, która w niektórych instalacjach jest pusta.
Każde połączenie używa teraz tej samej zweryfikowanej listy, **dodanej do tego, czemu Twój komputer już
ufa**, więc nic, co działało wcześniej, nie przestaje działać.

Jeśli Twoje miejsce pracy lub antywirus naprawdę przegląda bezpieczne połączenia, jego certyfikatu nie ma
na żadnej standardowej liście. Zapisz ten certyfikat do pliku i ustaw **`LYMOW_CA_BUNDLE`** na jego ścieżkę:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"`, a potem uruchom ponownie
  usługę Lymow.
- **Linux/macOS:** dodaj `LYMOW_CA_BUNDLE=/path/to/root.pem` do środowiska usługi i uruchom ją ponownie.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem` z plikiem wewnątrz zamontowanego katalogu `./data`.

Jeśli pliku nie da się odczytać, Toolkit o tym informuje, zamiast po cichu go ignorować.

---

## ⚙️ Ustawienie się nie utrzymuje

- **Ustawienia mapy wymagają bezczynnej kosiarki.** Kąt koszenia, odstęp ścieżek, kolejność koszenia, okrążenia obwodu i
  podobne są zapisywane w mapie, a kosiarka nie może wtedy kosić.
- **Sprawdź, gdzie zapisano.** Nic nie zaznaczono = **wszystkie strefy**. Zaznaczono strefy = Zapisz pyta:
  **Wybrane strefy** (tylko te strefy) czy **Wszystkie strefy** (każda strefa). Jeśli ustawienie wydaje się „wracać”,
  być może patrzysz na inną strefę niż ta, w której zapisano. Zobacz **[Ustawienia koszenia](Cutting-Settings-Explained-pl)**.
- **Ustawienia poszczególnych stref są przechowywane w kosiarce**, więc obowiązują niezależnie od tego, czy Toolkit
  działa. **Skanuj konfigurację mapy (odstęp ścieżek itd.)** (Dane zaawansowane → Skan pól oprogramowania) pokazuje dla każdej strefy, co przechowuje
  jako własne ustawienia i z czym będzie koszona.
- Każdy zapis mapy jest **odczytywany ponownie i potwierdzany**. Jeśli się nie zastosował, Toolkit Ci o tym mówi,
  zamiast ogłaszać sukces.

---

## 🪟 Windows Defender oznaczył instalator

Stary niepodpisany instalator **`.exe`** mógł wywołać fałszywy alarm (często `Trojan:Script/Wacatac.H!ml`), znaną
przypadłość uczenia maszynowego, dotyczącą niepodpisanych instalatorów w całej branży. Plik `.exe` nie jest już publikowany: pobierz
**`.msi`**, którego Defender nie rusza. Zobacz **[Instalacja na Windows](Install-Windows-pl)**.

---

## Wersja pokazuje 0.0.0

Coś poszło nie tak podczas instalacji lub budowania kontenera. Zainstaluj ponownie z
[najnowszego wydania](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest), a jeśli
problem nie zniknie, [zgłoś go](Reporting-Bugs-and-Security-pl).

---

## Nadal masz problem?

1. Zanotuj swoją **wersję** (nagłówek) i pobierz **Dziennik zdarzeń** — **⬇️ Pobierz (.txt)** — z
   **[Dane zaawansowane](Advanced-Data-Tab-pl)**.
2. Zapytaj w [grupie na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/) albo otwórz
   [zgłoszenie](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose).
3. **Nie wklejaj** danych logowania do konta ani surowych danych mapy/GPS nigdzie publicznie.
