🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt) · [🇨🇳 简体中文](Two-Factor-Authentication-zh) · [🇵🇱 Polski](Two-Factor-Authentication-pl) · [🇭🇷 Hrvatski](Two-Factor-Authentication-hr) · [🇸🇮 Slovenščina](Two-Factor-Authentication-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Two-Factor-Authentication-ms) · [🇮🇳 தமிழ்](Two-Factor-Authentication-ta)

# Tofaktorautentisering

Tofaktor (2FA) er en ekstra lås på **Toolkits egen innloggingsskjerm**: for å låse opp dashbordet trenger du app-passordet ditt **pluss en 6-sifret kode** fra en autentiseringsapp på telefonen. Noen som får vite passordet ditt, kommer likevel ikke inn uten telefonen din.

Det er **valgfritt og av som standard**, og det beskytter bare Toolkit — **innloggingen til Lymow-kontoen din er uendret.**

**Alle vanlige autentiseringsapper fungerer:** Google Authenticator, Authy, 1Password, Bitwarden, Microsoft Authenticator eller iPhonens innebygde (Innstillinger → Passord).

---

## Scenario 1 — du bruker allerede Toolkit

1. Åpne **Innstillinger → Sikkerhet**.
2. Trykk **Aktiver tofaktorautentisering**.
3. **Skann QR-koden** med autentiseringsappen din — eller skriv inn *oppsettsnøkkelen* i appen for hånd.
4. **Skriv inn den 6-sifrede koden** appen nå viser. Tofaktor slås først på etter dette beviset, så du kan aldri aktivere det og låse deg selv ute.
5. **Lagre de 8 gjenopprettingskodene dine.** De vises nøyaktig én gang — legg dem i en passordbehandler eller et annet like trygt sted.

Fra da av spør innloggingen om: passord → 6-sifret kode.

## Scenario 2 — en helt ny installasjon

På skjermen **Opprett et app-passord** ser du en bryter for **Aktiver tofaktorautentisering**. Slå den på, velg passordet ditt, og det samme QR-oppsettet (trinn 3–5 ovenfor) kjører der og da — før du i det hele tatt ser dashbordet. Lar du bryteren være av, kan du alltid aktivere det senere via scenario 1.

---

## Fra dag til dag

- **Husk denne enheten i 30 dager** — kryss av for det ved innlogging på din egen datamaskin eller telefon, så hopper den nettleseren over koden i en måned. Kryss aldri av for det på en delt eller offentlig maskin.
- **Mistet telefonen?** Skriv inn en av **gjenopprettingskodene** dine i stedet for den 6-sifrede koden. Hver av dem fungerer nøyaktig én gang. Du kan lage et nytt sett på 8 under Innstillinger → Sikkerhet (det gamle settet slutter da å gjelde).
- **Er en husket enhet mistet eller solgt?** Innstillinger → Sikkerhet → **Glem huskede enheter** logger ut alle huskede nettlesere på én gang — hver av dem blir bedt om en kode ved neste innlogging.
- **Å slå det av** krever en gyldig kode (eller en gjenopprettingskode), så det kan ikke slås av av noen som bare går bort til et ulåst dashbord.

## Greit å vite

- **Home Assistant-brukere blir aldri bedt om en kode inne i HA** — Home Assistant har allerede logget deg inn før panelet åpnet seg. Den direkte adressen (`:8787`) beholder passord + kode.
- **Helt utestengt?** Den eksisterende tilbakestillingen via **Glemt passordet?** fungerer fortsatt, og den fjerner tofaktor sammen med passordet. Som alltid logger en tilbakestilling også Toolkit ut av Lymow-kontoen din — så en tilbakestilling alene gir aldri noen tilgang til klipperen.
- Kodene er av den vanlige typen med 6 sifre / 30 sekunder (TOTP). Feil koder teller mot den samme sperren mot passordgjetting som feil passord.
