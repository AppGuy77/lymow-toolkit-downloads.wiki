🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Powiadomienia push 🔔

Powiadomienia na ekranie blokady telefonu — **Koszenie rozpoczęte**, **Strefa ukończona: Trawnik przed domem**, **Powrót do stacji na ładowanie — pozostało z zadania**,
**Błąd: …** — **bez instalowania aplikacji i bez Home Assistant**. Przechodzą przez własną przeglądarkę telefonu, co jest bezpłatne. *(v2.7.0)*

Toolkit wysyła każdą wiadomość do usługi push wbudowanej w Twój telefon (prowadzonej przez Google na Androidzie,
Apple na iPhonie i Mozillę w Firefoksie), zaszyfrowaną tak, że tylko Twój telefon może ją odczytać. Nie ma
konta u nikogo ani żadnej naszej usługi zewnętrznej pośrodku.

## Włączanie — z telefonu

Otwórz **Ustawienia → Dostęp z telefonu i powiadomienia** *na telefonie* i przewiń do **Powiadomienia push**. Strona sprawdza cztery rzeczy i dla każdej pokazuje ✅ albo
❌ z informacją, co zrobić:

1. **Bezpieczny adres (https).** Przeglądarki pozwalają na push tylko na stronie https, więc otwieraj Toolkit przez
   jego **link zewnętrzny** (adres `mower-xxxx.lymowtk.cc` — zobacz **[Dostęp zdalny i Twój telefon](Remote-Access-and-Phone-pl)**),
   a nie przez domowy adres `http://192.168…`. VPN tego nie zmienia: nadal trafiasz na http.
2. **Otwarty z ikony na ekranie głównym.** Telefony muszą uruchamiać Toolkit z jego ikony.
   - **Android:** stuknij **Zainstaluj na tym telefonie** — jedno stuknięcie, telefon zapyta o instalację.
   - **iPhone:** Apple nie ma przycisku instalacji. Stuknij **Pokaż, jak dodać ikonę**, aby zobaczyć te dwa stuknięcia
     (Udostępnij ⬆️ → **Dodaj do ekranu głównego**), a potem otwórz Toolkit z nowej ikony. Przełącznik
     odblokuje się sam.
3. **Ta przeglądarka obsługuje push.** iPhone potrzebuje iOS 16.4 lub nowszego.
4. **Nie wewnątrz Home Assistant.** Z dodatku otwórz zamiast tego link zewnętrzny.

Strona pokazuje tylko to, co pasuje do urządzenia, na którym jesteś: telefon widzi własną kartę włączania i
listę telefonów; komputer widzi **kod QR do skonfigurowania telefonu**, adres i własną kartę **Ten komputer**.

Gdy wszystkie cztery są ✅, stuknij **Włącz dla tego telefonu**. Telefon raz zapyta, czy Toolkit może
pokazywać powiadomienia; odpowiedz Zezwól. Ten telefon pojawi się wtedy w **Telefony otrzymujące powiadomienia**, a
kanał się włączy.

## Co dostajesz i gdzie to wybrać

Te **same krótkie wiadomości** co kanał Home Assistant, z tej samej listy: **Które
powiadomienia → Wybierz…** otwiera każdą wiadomość z własnym przełącznikiem wł./wył. i przyciskiem **Test**. **Wyślij
test** na stronie wysyła jeden test do każdego telefonu z listy i pokazuje, co każdy z nich odpowiedział.

**Zestaw** *(v2.8.5)*: **Koszenie rozpoczęte** (ze strefami, które kosi), **Strefa ukończona** (z nazwą strefy),
**jedna wiadomość na każdy powrót do stacji**, gdy znany jest jego wynik — *Powrót do stacji na ładowanie — pozostało z zadania* (przerwa
na doładowanie; „nie wznowi się samo”, gdy kosiarka sama nie wyjedzie z powrotem), *— zadanie ukończone*, *— zadanie anulowane* albo
*— zadanie zakończone przy N%* — **Wznawianie zadania**, błędy i ostrzeżenia, wymagana ręczna interwencja oraz **W pełni naładowana**.
**Zadanie ukończone** tylko wtedy, gdy zadanie jest naprawdę ukończone (postęp zgłaszany przez samą kosiarkę dobiegł końca); w przeciwnym razie **Zadanie
zakończone przy N% — nieukończone**. Własne wiadomości Lymow o tych samych zdarzeniach nie są powtarzane. **Wstrzymana**, **Zatrzymana na
posesji**, **Błąd skasowany**, **Toolkit zaktualizowany** i **Wiele przejazdów** zostały jednorazowo wyłączone w v2.8.5 — każde z nich możesz włączyć
z powrotem w **Które powiadomienia**.

## Własne wiadomości Lymow *(v2.8.1)*

Wiadomości, które dostaje oficjalna aplikacja Lymow — **rozpoczęcie koszenia**, **deszcz**, **usterki ładowania** i pozostałe — też
trafiają tutaj, na kanał, który jest włączony, zatytułowane nazwą kosiarki i słowami samego Lymow. Każde zdarzenie to
**jedno** powiadomienie: gdy Lymow wysyła wiadomość o czymś, własna wiadomość Toolkita o tym samym zdarzeniu
nie jest już wysyłana. Nie ma osobnego przełącznika — powiadomienia są włączone albo wyłączone.

W tym celu Toolkit utrzymuje **Poziom powiadomień** Twojej kosiarki na **Wszystko** (Ustawienia → Dostęp z telefonu i
powiadomienia → **Własne powiadomienia Lymow**). To to samo ustawienie co w oficjalnej aplikacji, więc obie zawsze pokazują
tę samą wartość, i jest tam zablokowane, ponieważ Toolkit używa też tych wiadomości, żeby się wybudzić i zadziałać (zobacz
**[Dane zaawansowane](Advanced-Data-Tab-pl)** → Ruch w chmurze). To, co trafia na Twój telefon, nadal wybierasz w **Które
powiadomienia**.

## Zasady

- **Jeden kanał naraz.** Włączenie tego kanału wyłącza **powiadomienia na telefon z Home Assistant**,
  a włączenie tamtych wyłącza ten kanał. Strona pokazuje, który jest aktywny.
- **Każdy telefon z listy dostaje każdą wiadomość**, dopóki nie naciśniesz przy nim **Usuń**. Chodzi o dwa
  lub trzy telefony w jednym domu.
- **Telefon, który wyczyści dane przeglądarki albo usunie ikonę**, sam znika z listy
  przy pierwszej wiadomości, której nie da się do niego dostarczyć, a lista podaje powód. Włącz go ponownie z tego telefonu.
- **Komputery też.** Chrome, Edge albo Firefox na komputerze mogą je odbierać bez instalacji: naciśnij
  **Włącz dla tego komputera** na tym komputerze. Od **v2.8.1** nie ma osobnego przełącznika dla
  przeglądarek na komputerze. Przeglądarka blokująca push (na przykład Brave) mówi o tym i podaje, co zmienić, zamiast
  zawodzić po cichu.
- **Adres dla telefonów.** Link zewnętrzny albo **Mój własny adres https**, jeśli przed Toolkitem działa Twój własny https
  (reverse proxy z prawdziwym certyfikatem). Zwykły adres http jest odrzucany —
  telefon i tak by go odrzucił.

## Rozwiązywanie problemów

- **Przycisk pozostaje szary.** Przeczytaj wiersz ❌ nad nim: wskazuje jedną rzecz do naprawienia.
- **„Powiadomienia dla tej witryny są zablokowane w ustawieniach przeglądarki — zezwól na nie i spróbuj ponownie”.** Kiedyś wybrano Nie zezwalaj. Zezwól na nie w
  ustawieniach przeglądarki telefonu dla adresu Toolkita, a potem wróć.
- **Telefon przestał dostawać wiadomości.** Spójrz na jego wiersz: wiadomość, której nie udało się dostarczyć, pokazuje tam
  powód. Jeśli usługa push odrzuciła subskrypcję telefonu (Apple podaje
  *VapidPkHashMismatch*), telefon sam ją odnowi przy następnym otwarciu Toolkita z jego
  ikony *(v2.8.1)*. Jeśli wiersza nie ma, telefon porzucił swoją subskrypcję — włącz go ponownie z tego
  telefonu.
- **iPhone niczego nie pokazuje.** Upewnij się, że Toolkit jest otwierany z ikony na ekranie głównym i że
  ikona została dodana z linku zewnętrznego https (ikona dodana z domowego adresu http nie może odbierać
  push).
