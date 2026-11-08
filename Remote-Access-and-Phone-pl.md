🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt) · [🇨🇳 简体中文](Remote-Access-and-Phone-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Remote-Access-and-Phone-hr) · [🇸🇮 Slovenščina](Remote-Access-and-Phone-sl) · [🇳🇴 Norsk bokmål](Remote-Access-and-Phone-nb) · [🇲🇾 Bahasa Melayu](Remote-Access-and-Phone-ms) · [🇮🇳 தமிழ்](Remote-Access-and-Phone-ta)

# Dostęp zdalny i Twój telefon

Dwie różne rzeczy, często mylone:

1. **We własnej sieci Wi-Fi** — Toolkit jest dostępny pod `http://<computer-IP>:8787` (adres IP komputera). Działa od razu
   po instalacji, nic nie opuszcza Twojej sieci.
2. **Poza domem** — darmowy, bezpieczny link działający z dowolnego miejsca, **bez zakładania konta,
   bez konfiguracji routera i bez przekierowania portów**.

## W domowej sieci Wi-Fi

Znajdź adres komputera, na którym działa Toolkit:

| System | Jak |
|---|---|
| Windows | `ipconfig` w PowerShell → **Adres IPv4** |
| macOS | menu Apple → Ustawienia systemowe → Wi-Fi → Szczegóły |
| Linux | `hostname -I` lub `ip addr` |
| Home Assistant | adres IP Twojego komputera z Home Assistant |

Potem na telefonie (w tej samej sieci Wi-Fi): `http://<that-IP>:8787`.

Jeśli nie chce się połączyć, prawie zawsze winna jest **zapora** na komputerze-hoście — zobacz
**[Rozwiązywanie problemów](Troubleshooting-pl)**.

## Poza domem — stały link

W **[Ustawieniach](Settings-Tab-pl)** → Dostęp z telefonu i powiadomienia Toolkit daje Ci link, który
działa z dowolnego miejsca przez internet.

- **Stały.** Adres **pozostaje taki sam** po restarcie kosiarki lub Toolkita. (W
  starszych wersjach adres zmieniał się przy każdym ponownym uruchomieniu, przez co zapisane kody QR przestawały
  działać. To już naprawione.)
- **Sprawdzony, zanim się pokaże.** Toolkit sprawdza, czy link naprawdę się łączy, zanim
  wyświetli kod QR — więc nigdy nie zeskanujesz martwego linku.
- **Bez konta, bez zmian w routerze.** Twój komputer łączy się *na zewnątrz*; żaden port nie jest przekierowywany.
- **Nadal za Twoim hasłem do panelu.** Link nie wyłącza uwierzytelniania.

## Wyłączanie dostępu spoza domu

Niektórzy wolą, żeby Toolkit był dostępny **tylko** z ich własnej sieci — na przykład gdy
już używają VPN, żeby łączyć się z domem. Jest do tego przełącznik, tuż obok przycisku **QR** na
pasku u góry panelu, z etykietą **Dostęp z zewnątrz**. Domyślnie jest **włączony**.

**Co naprawdę robi „wyłączony”.** Nie tylko ukrywa link — **wyłącza tunel
spoza domu**. Adres `mower-xxxx.lymowtk.cc` przestaje działać dla wszystkich, łącznie z Tobą, i nic
Twojego nie jest dostępne z internetu. Kod QR dla telefonu podaje wtedy Twój adres domowy
(`http://your-ip:8787`) i nic więcej.

**VPN nadal działa.** Przy wyłączonym przełączniku nadal możesz dostać się do Toolkita przez VPN, bo VPN
włącza Twój telefon do sieci domowej — adres domowy po prostu działa, bez dodatkowej konfiguracji.

**Nie możesz tego wyłączyć, gdy jesteś poza domem.** Jeśli oglądasz panel *przez* link
zewnętrzny, przełącznik jest wyszarzony, żeby nie dało się przypadkiem odciąć własnego połączenia. Zrób to z
domu albo przez VPN.

**Ponowne włączenie działa z dowolnego miejsca** — link zewnętrzny wraca sam w ciągu kilku sekund.

**Co oznacza znak obok przełącznika.** ✅ link zewnętrzny działa. ⌛ **Uruchamianie** — trwa łączenie. Czerwony
❌ pojawia się z krótkim powodem: **Klucz odrzucony przez przekaźnik — rejestruję ponownie** naprawia się sam w ciągu około 30
sekund. **Adres używany przez inny Toolkit na tym koncie** oznacza, że drugi Toolkit zalogowany na to samo
konto Lymow — na przykład dodatek Home Assistant i komputer — odpowiedział pod Twoim adresem; tylko jeden może go
mieć naraz, a ten sprawdza ponownie co 30 sekund i przejmuje adres, gdy tamten zniknie. **Przejmuję
adres od starej kopii tego Toolkita** oznacza, że tunel pozostawiony przez poprzednią wersję na
tym komputerze wciąż trzymał adres, a nowa wersja go odzyskuje, co trwa kilka sekund. **Przekaźnik
odrzucił ten adres — rejestruję ponownie** oznacza, że nikogo nie ma pod tym adresem, a przekaźnik jeszcze nie
zna klucza tego Toolkita dla niego; rejestracja ponawia się sama. **Przekaźnik nieosiągalny** oznacza, że ten komputer nie może
w tej chwili połączyć się z serwerem przekaźnika. **Usługa nie działa** oznacza, że
dostęp z zewnątrz jest wyłączony albo jego pomocnik nie działa na tym komputerze.

**Jest zapamiętywane.** Ustawienie przetrwa restarty programu, komputera i aktualizacje. Jeśli je wyłączysz, zostaje
wyłączone, dopóki nie włączysz go z powrotem.

## Dodaj go do ekranu głównego telefonu

1. Otwórz Toolkit na telefonie — zeskanuj **kod QR** w Ustawieniach albo wpisz adres.
2. Użyj w przeglądarce opcji **Dodaj do ekranu głównego**:
   - **iPhone/iPad (Safari):** przycisk Udostępnij → *Do ekranu początkowego*
   - **Android (Chrome):** menu ⋮ → *Dodaj do ekranu głównego* / *Zainstaluj aplikację*
3. Teraz działa jak ikona aplikacji — na pełnym ekranie, bez elementów przeglądarki.

Zeskanuj kod QR raz i zapisz go. Będzie działać dalej.

## 🔒 Bezpieczeństwo — przeczytaj tę część

Link spoza domu sprawia, że Twój panel jest dostępny **z internetu**. Nadal
chroni go Twoje hasło do panelu, ale to hasło jest teraz jedynym, co stoi między
internetem a maszyną z nożami.

- **Użyj mocnego, unikalnego hasła do panelu.** Nie takiego, którego używasz gdzie indziej.
- **Tylko LAN albo VPN jest bezpieczniejsze.** Jeśli nigdy tak naprawdę nie potrzebujesz dostępu spoza domu, nie włączaj
  linku zdalnego. Jeśli dobrze czujesz się z VPN do sieci domowej, to
  najbezpieczniejsza opcja ze wszystkich.
- **Wyłącz go, gdy go nie potrzebujesz.** Użyj przełącznika **Dostęp z zewnątrz** obok przycisku QR
  (zobacz [wyżej](#wyłączanie-dostępu-spoza-domu)) — wyłączenie całkowicie zamyka tunel,
  a VPN nadal Cię wpuści.
- **Błędne hasła mają ograniczoną liczbę prób.** Pięć nieudanych logowań blokuje to urządzenie na 15
  minut. Blokada działa na urządzenie, więc ktoś zgadujący hasło przez Twój link zewnętrzny nie zablokuje *Ciebie*.
- **Każdy, kto ma link i Twoje hasło, może sterować Twoją kosiarką.** Traktuj to odpowiednio.

Nie ma wspólnego konta ani zewnętrznej usługi przechowującej Twoje dane logowania Lymow — link
jedynie tuneluje do *Twojego* Toolkita — ale zagrożenie jest realne, więc niech hasło będzie naprawdę dobre.

### Co zobaczy Twoja zapora

Dostęp z zewnątrz to **jedno wychodzące połączenie SSH** z komputera, na którym działa Toolkit, do
**`relay.lymowtk.cc`, port 2222** — odwrotny tunel, który pozostaje otwarty, dopóki przełącznik jest włączony. Nic
nie nasłuchuje połączeń przychodzących po Twojej stronie i żaden port nie jest otwierany w routerze. Produkty
zabezpieczające, takie jak Firewalla, mogą pokazywać je jako stałe połączenie klienta SSH; to właśnie Toolkit.
Nazwa, którą zapora wyświetla obok, to własny adres serwera przekaźnika.

Toolkit **weryfikuje tożsamość przekaźnika** przy każdym połączeniu. Przypina klucz hosta SSH przekaźnika —
publikowany przez brokera Toolkita i dostarczany także w samym Toolkicie — i odmawia połączenia, jeśli
klucz kiedykolwiek się różni, więc nic nie może stanąć między Twoim Toolkitem a przekaźnikiem. Odcisk palca przekaźnika,
jeśli chcesz sprawdzić go samodzielnie:

```
SHA256:PSTo1ssm3beH/0Q4asoFhqU9pafA2Na16D3YlzUsDTg  (ED25519)
ssh-keyscan -p 2222 -t ed25519 relay.lymowtk.cc | ssh-keygen -lf -
```

Niezgodność pojawia się jako ❌ **Niezgodność tożsamości przekaźnika — odmawiam połączenia** obok przełącznika Dostęp z zewnątrz.
Toolkit co minutę ponownie sprawdza opublikowany klucz i sam łączy się ponownie, gdy znów się zgadzają.

### Wyłączanie

Wyłącz link zdalny w **[Ustawieniach](Settings-Tab-pl)**. W Linux i macOS możesz też w ogóle pominąć
instalację pomocnika podczas instalacji:

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

Dostęp przez LAN działa w każdym przypadku.

## Czy to jest potrzebne do harmonogramów?

**Nie.** Harmonogramy uruchamiają się z komputera, na którym działa Toolkit, niezależnie od tego, czy widzisz
panel. Dostęp zdalny służy wyłącznie *Tobie* — żeby oglądać panel i naciskać przyciski z innego miejsca.

## Rozwiązywanie problemów

**Kod QR albo link się nie pojawia.**
Pojawia się po zalogowaniu na konto Lymow i dopiero wtedy, gdy Toolkit
sprawdzi, że link się łączy. Daj mu chwilę po uruchomieniu.

Jeśli ekran telefonu ciągle pokazuje tylko Twój **adres w domowej sieci WiFi** (`http://192.168.x.x:8787`),
przeczytaj, co jest napisane pod spodem — od **v1.46.3** mówi, czy pomocnik dostępu z zewnątrz
wciąż się pobiera, albo dlaczego dostęp z zewnątrz nie może się uruchomić.

Ten pomocnik jest dołączony w Windows, Dockerze i Home Assistant, a w **Linux i
macOS** jest pobierany. Jeśli to pobieranie nie zakończyło się podczas instalacji, dostęp z zewnątrz nigdy nie mógł się uruchomić —
w wersjach przed v1.46.3 bez żadnego komunikatu. **Zaktualizuj do v1.46.3 lub nowszej**: Toolkit
sam instaluje pomocnika przy uruchomieniu i za każdym razem, gdy z powrotem włączysz dostęp z zewnątrz. Nic nie trzeba
instalować ręcznie.

Żeby sprawdzić bezpośrednio, na komputerze z Toolkitem:

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` oznacza, że pomocnik jest w porządku, a problem leży gdzie indziej; `missing`, `broken` lub `failed` dotyczy
samego pomocnika. Instalator zapisuje też, co zrobił, w `vendor/cloudflared/install.log`
w folderze Toolkita.

**Działało, a teraz nie działa.**
Sprawdź, czy Toolkit nadal działa i czy komputer ma internet. Jeśli połączenie internetowe
zostało zerwane, link nawiąże się ponownie sam, gdy internet wróci.

**Wolę w ogóle z tego nie korzystać.**
Zobacz „Wyłączanie” wyżej — dostęp przez LAN nadal działa bez problemu.

Więcej w **[Rozwiązywaniu problemów](Troubleshooting-pl)**.
