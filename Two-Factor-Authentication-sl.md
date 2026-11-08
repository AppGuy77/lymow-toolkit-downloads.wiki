🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt) · [🇨🇳 简体中文](Two-Factor-Authentication-zh) · [🇵🇱 Polski](Two-Factor-Authentication-pl) · [🇭🇷 Hrvatski](Two-Factor-Authentication-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Two-Factor-Authentication-nb) · [🇲🇾 Bahasa Melayu](Two-Factor-Authentication-ms) · [🇮🇳 தமிழ்](Two-Factor-Authentication-ta)

# Dvostopenjsko preverjanje

Dvostopenjsko preverjanje (2FA) je druga ključavnica na **lastnem zaslonu za prijavo v Toolkit**: za odklep nadzorne plošče potrebujete geslo aplikacije **in 6-mestno kodo** iz aplikacije za preverjanje pristnosti na telefonu. Kdor izve vaše geslo, brez vašega telefona še vedno ne more vstopiti.

Je **neobvezno in privzeto izklopljeno** ter ščiti samo Toolkit — **prijava v vaš račun Lymow ostane nespremenjena.**

**Deluje katera koli standardna aplikacija za preverjanje pristnosti:** Google Authenticator, Authy, 1Password, Bitwarden, Microsoft Authenticator ali vgrajena v iPhonu (Nastavitve → Gesla).

---

## 1. primer — Toolkit že uporabljate

1. Odprite **Nastavitve → Varnost**.
2. Pritisnite **Omogoči dvostopenjsko preverjanje**.
3. **Skenirajte kodo QR** z aplikacijo za preverjanje pristnosti — ali pa *nastavitveni ključ* v aplikacijo vtipkajte ročno.
4. **Vnesite 6-mestno kodo**, ki jo zdaj prikazuje aplikacija. Dvostopenjsko preverjanje se vklopi šele po tem dokazu, zato se z vklopom nikoli ne morete zakleniti.
5. **Shranite svojih 8 obnovitvenih kod.** Prikazane so samo enkrat — shranite jih v upravitelja gesel ali na kakšno drugo enako varno mesto.

Od takrat naprej prijava zahteva: geslo → 6-mestna koda.

## 2. primer — povsem nova namestitev

Na zaslonu **Ustvarite geslo aplikacije** boste videli stikalo **Omogoči dvostopenjsko preverjanje**. Vklopite ga, nastavite geslo in ista nastavitev s kodo QR (zgornji koraki 3–5) se izvede kar tam — še preden sploh vidite nadzorno ploščo. Če stikalo pustite izklopljeno, ga lahko vedno vklopite pozneje po 1. primeru.

---

## Vsak dan

- **Zapomni si to napravo za 30 dni** — to možnost obkljukajte ob prijavi na svojem računalniku ali telefonu in ta brskalnik bo mesec dni preskočil kodo. Nikoli je ne obkljukajte na skupni ali javni napravi.
- **Ste izgubili telefon?** Namesto 6-mestne kode vtipkajte eno od svojih **obnovitvenih kod**. Vsaka deluje natanko enkrat. V Nastavitve → Varnost lahko ustvarite nov nabor 8 kod (s tem stari nabor preneha veljati).
- **Ste zapomnjeno napravo izgubili ali prodali?** Nastavitve → Varnost → **Pozabi zapomnjene naprave** hkrati odjavi vse zapomnjene brskalnike — vsak bo ob naslednji prijavi vprašan za kodo.
- **Izklop** zahteva trenutno kodo (ali obnovitveno kodo), zato ga ne more izklopiti nekdo, ki pristopi k odklenjeni nadzorni plošči.

## Dobro je vedeti

- **Uporabnikov Home Assistanta znotraj HA nikoli ne vpraša za kodo** — Home Assistant vas je prijavil že, preden se je plošča odprla. Neposredni naslov (`:8787`) ohrani geslo + kodo.
- **Ste se povsem zaklenili?** Obstoječa ponastavitev **Ste pozabili geslo?** še vedno deluje in skupaj z geslom počisti tudi dvostopenjsko preverjanje. Kot vedno ponastavitev tudi odjavi Toolkit iz vašega računa Lymow — zato sama ponastavitev nikomur nikoli ne omogoči dostopa do kosilnice.
- Kode so standardne 6-mestne / 30-sekundne (TOTP). Napačne kode štejejo v isto zaklepanje proti ugibanju gesel kot napačna gesla.
