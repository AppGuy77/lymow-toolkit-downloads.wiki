🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt) · [🇨🇳 简体中文](Two-Factor-Authentication-zh) · [🇵🇱 Polski](Two-Factor-Authentication-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Two-Factor-Authentication-sl) · [🇳🇴 Norsk bokmål](Two-Factor-Authentication-nb) · [🇲🇾 Bahasa Melayu](Two-Factor-Authentication-ms) · [🇮🇳 தமிழ்](Two-Factor-Authentication-ta)

# Dvofaktorska autentifikacija

Dvofaktorska autentifikacija (2FA) druga je brava na **vlastitom zaslonu za prijavu Toolkita**: za otključavanje nadzorne ploče potrebna je vaša lozinka aplikacije **i 6-znamenkasti kod** iz aplikacije za autentifikaciju na vašem telefonu. Netko tko sazna vašu lozinku i dalje ne može ući bez vašeg telefona.

**Neobavezna je i zadano isključena**, a štiti samo Toolkit — **prijava u vaš Lymow račun ostaje nepromijenjena.**

**Radi svaka standardna aplikacija za autentifikaciju:** Google Authenticator, Authy, 1Password, Bitwarden, Microsoft Authenticator ili ugrađena na iPhoneu (Postavke → Lozinke).

---

## Scenarij 1 — već koristite Toolkit

1. Otvorite **Postavke → Sigurnost**.
2. Pritisnite **Omogući dvofaktorsku autentifikaciju**.
3. **Skenirajte QR kod** aplikacijom za autentifikaciju — ili ručno upišite *ključ za postavljanje* u aplikaciju.
4. **Unesite 6-znamenkasti kod** koji aplikacija sada prikazuje. Dvofaktorska autentifikacija uključuje se tek nakon ovog dokaza, pa se njezinim uključivanjem nikad ne možete zaključati.
5. **Spremite svojih 8 kodova za oporavak.** Prikazuju se točno jednom — stavite ih u upravitelj lozinki ili na neko jednako sigurno mjesto.

Od tada prijava traži: lozinka → 6-znamenkasti kod.

## Scenarij 2 — potpuno nova instalacija

Na zaslonu **Stvorite lozinku aplikacije** vidjet ćete prekidač **Omogući dvofaktorsku autentifikaciju**. Uključite ga, postavite lozinku i isto postavljanje QR-om (koraci 3–5 iznad) odvija se upravo ondje — prije nego što uopće vidite nadzornu ploču. Ako prekidač ostavite isključenim, uvijek je možete omogućiti kasnije putem Scenarija 1.

---

## Svakodnevno

- **Zapamti ovaj uređaj 30 dana** — označite to pri prijavi na vlastitom računalu ili telefonu i taj preglednik mjesec dana preskače kod. Nikad to ne označavajte na zajedničkom ili javnom računalu.
- **Izgubili ste telefon?** Umjesto 6-znamenkastog koda upišite jedan od svojih **kodova za oporavak**. Svaki radi točno jednom. Novi skup od 8 možete stvoriti u Postavke → Sigurnost (čime se stari skup poništava).
- **Zapamćeni uređaj izgubljen je ili prodan?** Postavke → Sigurnost → **Zaboravi zapamćene uređaje** odjavljuje sve zapamćene preglednike odjednom — svaki će pri sljedećoj prijavi morati unijeti kod.
- **Isključivanje** zahtijeva trenutačni kod (ili kod za oporavak), pa je ne može isključiti netko tko samo priđe otključanoj nadzornoj ploči.

## Dobro je znati

- **Korisnici Home Assistanta nikad ne moraju unositi kod unutar HA** — Home Assistant vas je već prijavio prije nego što se ploča otvorila. Izravna adresa (`:8787`) zadržava lozinku + kod.
- **Potpuno ste zaključani?** Postojeće poništavanje **Zaboravili ste lozinku?** i dalje radi i uz lozinku briše i dvofaktorsku autentifikaciju. Kao i uvijek, poništavanje također odjavljuje Toolkit iz vašeg Lymow računa — pa samo poništavanje nikad nikome ne omogućuje pristup kosilici.
- Kodovi su standardnog tipa od 6 znamenki / 30 sekundi (TOTP). Pogrešni kodovi broje se u isto zaključavanje protiv napada grubom silom kao i pogrešne lozinke.
