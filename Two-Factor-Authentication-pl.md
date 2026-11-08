🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt) · [🇨🇳 简体中文](Two-Factor-Authentication-zh) · **🇵🇱 Polski** · [🇭🇷 Hrvatski](Two-Factor-Authentication-hr) · [🇸🇮 Slovenščina](Two-Factor-Authentication-sl) · [🇳🇴 Norsk bokmål](Two-Factor-Authentication-nb) · [🇲🇾 Bahasa Melayu](Two-Factor-Authentication-ms) · [🇮🇳 தமிழ்](Two-Factor-Authentication-ta)

# Uwierzytelnianie dwuskładnikowe

Uwierzytelnianie dwuskładnikowe (2FA) to drugi zamek na **własnym ekranie logowania Toolkita**: odblokowanie pulpitu wymaga hasła aplikacji **oraz 6-cyfrowego kodu** z aplikacji uwierzytelniającej na Twoim telefonie. Osoba, która pozna Twoje hasło, nadal nie wejdzie bez Twojego telefonu.

Jest **opcjonalne i domyślnie wyłączone** i chroni tylko Toolkit — **logowanie do Twojego konta Lymow się nie zmienia.**

**Działa każda standardowa aplikacja uwierzytelniająca:** Google Authenticator, Authy, 1Password, Bitwarden, Microsoft Authenticator albo wbudowana w iPhone’a (Ustawienia → Hasła).

---

## Scenariusz 1 — Toolkit już u Ciebie działa

1. Otwórz **Ustawienia → Bezpieczeństwo**.
2. Naciśnij **Włącz uwierzytelnianie dwuskładnikowe**.
3. **Zeskanuj kod QR** aplikacją uwierzytelniającą — albo wpisz ręcznie w aplikacji *klucz konfiguracyjny*.
4. **Wpisz 6-cyfrowy kod**, który pokazuje teraz aplikacja. Uwierzytelnianie dwuskładnikowe włącza się dopiero po tym potwierdzeniu, więc jego włączenie nigdy nie zablokuje Ci dostępu.
5. **Zapisz swoje 8 kodów odzyskiwania.** Są pokazywane dokładnie raz — umieść je w menedżerze haseł albo w innym równie bezpiecznym miejscu.

Od tej pory logowanie prosi o: hasło → 6-cyfrowy kod.

## Scenariusz 2 — zupełnie nowa instalacja

Na ekranie **Utwórz hasło aplikacji** zobaczysz przełącznik **Włącz uwierzytelnianie dwuskładnikowe**. Włącz go, ustaw hasło, a ta sama konfiguracja z kodem QR (kroki 3–5 powyżej) przebiegnie od razu na miejscu — zanim w ogóle zobaczysz pulpit. Jeśli zostawisz przełącznik wyłączony, zawsze możesz włączyć tę funkcję później, jak w Scenariuszu 1.

---

## Na co dzień

- **Zapamiętaj to urządzenie na 30 dni** — zaznacz to przy logowaniu na własnym komputerze lub telefonie, a ta przeglądarka przez miesiąc pominie kod. Nigdy nie zaznaczaj tego na współdzielonym lub publicznym komputerze.
- **Zgubiony telefon?** Zamiast 6-cyfrowego kodu wpisz jeden ze swoich **kodów odzyskiwania**. Każdy działa dokładnie raz. Nowy zestaw 8 kodów wygenerujesz w Ustawienia → Bezpieczeństwo (to unieważnia stary zestaw).
- **Zapamiętane urządzenie zostało zgubione lub sprzedane?** Ustawienia → Bezpieczeństwo → **Zapomnij zapamiętane urządzenia** wylogowuje naraz każdą zapamiętaną przeglądarkę — każda zostanie poproszona o kod przy następnym logowaniu.
- **Wyłączenie** wymaga aktualnego kodu (albo kodu odzyskiwania), więc nie może tego zrobić ktoś, kto po prostu podejdzie do odblokowanego pulpitu.

## Dobrze wiedzieć

- **Użytkownicy Home Assistant nigdy nie są proszeni o kod wewnątrz HA** — Home Assistant zalogował Cię już, zanim otworzył się panel. Adres bezpośredni (`:8787`) nadal wymaga hasła i kodu.
- **Dostęp całkowicie zablokowany?** Dotychczasowe resetowanie przez **Nie pamiętasz hasła?** nadal działa i usuwa uwierzytelnianie dwuskładnikowe razem z hasłem. Jak zawsze, reset wylogowuje też Toolkit z Twojego konta Lymow — więc sam reset nigdy nie daje nikomu dostępu do kosiarki.
- Kody są standardowego typu: 6 cyfr / 30 sekund (TOTP). Błędne kody liczą się do tej samej blokady przed atakami siłowymi co błędne hasła.
