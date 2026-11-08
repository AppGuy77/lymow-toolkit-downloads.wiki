🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt) · [🇨🇳 简体中文](Reporting-Bugs-and-Security-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Reporting-Bugs-and-Security-hr) · [🇸🇮 Slovenščina](Reporting-Bugs-and-Security-sl) · [🇳🇴 Norsk bokmål](Reporting-Bugs-and-Security-nb) · [🇲🇾 Bahasa Melayu](Reporting-Bugs-and-Security-ms) · [🇮🇳 தமிழ்](Reporting-Bugs-and-Security-ta)

# Zgłaszanie błędów i bezpieczeństwo

## 🐞 Błąd albo pomysł na nową funkcję?

**[Otwórz zgłoszenie](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose)** —
formularz przeprowadzi Cię przez wszystkie kroki.

### Dzięki czemu zgłoszenie naprawdę da się naprawić

1. **Twoja wersja** — widoczna w nagłówku pulpitu.
2. **Twoja platforma** — Windows `.msi`, macOS, Linux, Docker lub dodatek Home Assistant.
3. **Czego się spodziewano** kontra **co się stało** i mniej więcej kiedy.
4. **Dziennik zdarzeń.** Przejdź do **[Dane zaawansowane](Advanced-Data-Tab-pl)** → Dziennik zdarzeń → **⬇️ Pobierz (.txt)**,
   tak by plik obejmował czas, w którym coś poszło nie tak. To zdecydowanie najbardziej przydatna rzecz, jaką możesz dołączyć.
5. Przy problemach z RTK, łączem lub typu „kosiarka przeszła w tryb offline”: **eksport dziennika RTK** (CSV lub TXT) oraz
   **dziennik spadków** z ⚙️ Mapy cieplnej łącza — zobacz
   **[Mapy cieplne RTK i łącza](RTK-and-Link-Heat-Maps-pl)**.

### ⚠️ Zanim wkleisz cokolwiek publicznie

> **Nigdy nie dołączaj:**
> - **adresu e-mail ani hasła do Twojego konta Lymow**
> - **surowych danych mapy ani GPS** — Twoja mapa to **granica Twojej posesji**, a współrzędne
>   zdradzają dokładnie, gdzie mieszkasz
> - zrzutów ekranu pokazujących Twój adres, ulicę lub rozpoznawalne otoczenie
>
> Formularz zgłoszenia ma pole wyboru dotyczące prywatności, które o tym przypomina. Rozmyj lub przytnij zrzuty ekranu mapy i
> opisuj miejsca względnie („daleki róg za szopą”), a nie współrzędnymi.

Jeśli opiekun projektu będzie potrzebował danych z dokładnymi współrzędnymi, żeby coś zdiagnozować, poprosi o nie
prywatnie.

---

## 🔒 Luka w zabezpieczeniach?

**Zgłoś ją prywatnie. Nigdy w publicznym zgłoszeniu.**

👉 **[Zgłoś lukę](https://github.com/AppGuy77/lymow-toolkit-downloads/security/advisories/new)**

To otwiera **prywatne zgłoszenie bezpieczeństwa (security advisory)**, widoczne tylko dla opiekuna projektu. Pełne zasady opisuje
**[Polityka bezpieczeństwa](https://github.com/AppGuy77/lymow-toolkit-downloads/blob/main/SECURITY.md)**
repozytorium, która obejmuje:

- **Wspierane wersje** — najnowsze wydanie
- **Potwierdzenie odbioru w ciągu 7 dni** jako cel
- **Skoordynowane ujawnianie** — czas na poprawkę, zanim szczegóły zostaną upublicznione
- **Bezpieczną przystań (safe harbor)** dla badań prowadzonych w dobrej wierze
- **Zakres** — co się liczy, a co nie
- **Wskazówki dla operatorów** — jak bezpiecznie uruchamiać Toolkit

**Nie publikuj działających exploitów.** To oprogramowanie steruje maszyną z nożami
w ogrodach ludzi; publiczny exploit naraża prawdziwych użytkowników, zanim poprawka zdąży do nich dotrzeć.

---

## 💬 Masz tylko pytanie?

**[Grupa na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/)** to właściwe miejsce —
około 5400 właścicieli Lymow, a ktoś zwykle już trafił na Twój problem. Najpierw sprawdź
**[Rozwiązywanie problemów](Troubleshooting-pl)** i **[FAQ](FAQ-pl)** — opisują większość przypadków.

---

## 🙏 Szczególnie mile widziane opinie

**Odzyskiwanie po błędach potrzebuje danych z prawdziwego świata.** W praktyce występuje znacznie więcej kodów błędów, niż
jest w stanie wygenerować jakikolwiek pojedynczy trawnik. Jeśli Twoja kosiarka zgłosi kod, a Toolkit go obsłuży — dobrze lub źle —
napisz:

- **jaki to kod** (Dziennik zdarzeń nazywa go zwykłym językiem)
- **co zrobił Toolkit** — odzyskał pracę, zapętlił się, poddał się?
- **czego się spodziewano**

Właśnie takie opinie sprawiają, że **[zabezpieczenia](Safety-Guards-and-Auto-Recovery-pl)** stają się lepsze dla
wszystkich.

---

## W czym ten projekt nie może pomóc

- **Usterki sprzętowe, gwarancja i naprawy** → skontaktuj się z Lymow. To niezależny projekt społeczności,
  który nie ma z nimi żadnych powiązań.
- **Problemy z mapowaniem w oficjalnej aplikacji Lymow** → skontaktuj się z Lymow. Edycje map wykonane w **[zakładce Pilot](Remote-Tab-pl)** Toolkita
  (zmiana nazw, usuwanie, scalanie i dzielenie stref oraz ✏️ Edytuj mapę, v2.11.0) należą do samego
  Toolkita — problemy z nimi zgłaszaj tutaj.
- **Błędy firmware'u** → Toolkit przekazuje to, co mówi kosiarka; nie może zmienić działania
  firmware'u.
