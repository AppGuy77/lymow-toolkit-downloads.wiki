🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt) · [🇨🇳 简体中文](First-Run-and-Sign-In-zh) · [🇵🇱 Polski](First-Run-and-Sign-In-pl) · [🇭🇷 Hrvatski](First-Run-and-Sign-In-hr) · [🇸🇮 Slovenščina](First-Run-and-Sign-In-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](First-Run-and-Sign-In-ms) · [🇮🇳 தமிழ்](First-Run-and-Sign-In-ta)

# Første oppstart og innlogging

Det finnes **to separate innlogginger**, og å blande dem sammen er den vanligste forvirringen ved første oppstart:

1. **Et dashbordpassord** — dette finner du på selv ved første oppstart. Det beskytter Toolkits egen
   nettside, fordi siden kan nås fra nettverket ditt.
2. **Lymow-kontoen din** — samme e-post og passord (eller Google- eller Apple-konto) som du bruker i den
   offisielle Lymow-appen. Det er dette som lar Toolkit se og styre klipperen din.

## Trinn 1 — Åpne dashbordet

| Hvor du installerte det | Adresse |
|---|---|
| Windows | `http://localhost:8787` (eller snarveien på skrivebordet) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787`, eller lenken `install.sh` skrev ut |
| Docker | `http://localhost:8787` |
| Home Assistant | **Open Web UI** (Åpne webgrensesnitt) på tilleggssiden |

Fra en telefon eller en annen datamaskin bruker du `http://<that-computer's-IP>:8787`.

*(v2.9)* Hvis et annet program allerede bruker 8787, tar Toolkit neste ledige port (8788, 8789, deretter 8792–8799) og
beholder den fra da av; snarveiene, systemstatusfeltet, QR-koden for telefonen og **Innstillinger → Telefontilgang og varsler** viser den riktige
lenken.

## Trinn 2 — Velg dashbordpassordet ditt

Ved første oppstart blir du bedt om å lage et passord. Velg et **sterkt** et — dette er det eneste
som står mellom klipperen din og alle andre som kan nå den adressen, og det er også
det som beskytter lenken utenfra hvis du slår den på senere.

Etterpå forblir du innlogget i den nettleseren; du trenger ikke skrive det inn hele tiden.

**Slik lagres det.** Passordet ditt lagres aldri som tekst. Det kjøres gjennom 600 000 runder med
PBKDF2-HMAC-SHA256 med et tilfeldig salt, og bare resultatet beholdes — på din egen maskin, i en fil
installasjonsprogrammet aldri leverer med. Oppgraderer du fra en eldre versjon, fungerer det eksisterende passordet ditt fortsatt; det
sikres på nytt automatisk neste gang du logger inn.

**Sperring ved feil passord.** Fem mislykkede forsøk sperrer den enheten i 15 minutter, og innloggingsskjermen
teller ned hvor mange forsøk du har igjen. Det gjelder **per enhet**, med vilje: hvis noen begynner å
gjette på lenken din utenfra, blir de sperret ute mens du fortsatt kan logge inn som vanlig hjemmefra.
Sperringen overlever en omstart av Toolkit, så den kan ikke fjernes ved å slå den av og på.

**Glemt det?** Bruk *Glemt passordet?* på innloggingsskjermen — se [Feilsøking](Troubleshooting-nb).
Det fjerner dashbordpassordet og logger Toolkit ut av Lymow-kontoen din, så en fremmed ikke kan
komme til klipperen din bare med et nytt passord.

## Trinn 3 — Logg inn med Lymow-kontoen din

Velg **region** og logg inn. Regionen må være den samme som Lymow-kontoen din ble
opprettet i:

- **USA øst (Ohio) — Amerika**
- **Europa (Irland)**
- **Asia og Stillehavet (Sydney)**
- **Asia og Stillehavet (Hongkong)**
- **Asia og Stillehavet (Singapore)**

> **Vises ikke klipperen?** Ni av ti ganger er det feil region. Bruk **Logg ut** →
> **Logg ut av denne enheten** øverst på siden, og logg inn igjen med en annen.

### E-post og passord

Fungerer overalt uten ekstra trinn. Det enkleste valget, særlig på en server uten skjerm.

### Logg inn med Google

Støttes på Windows, macOS, Linux, Docker og Home Assistant-tillegget. Hvordan det fullføres,
avhenger av hvor du sitter:

- **Ved datamaskinen som kjører Toolkit** — et innloggingsvindu åpnes, du velger Google-kontoen
  din, og det fullføres av seg selv. Vinduet kan **lukke seg selv** i det øyeblikket Google
  gir kontrollen tilbake; det er normalt. Gå tilbake til Toolkit-fanen, så er du innlogget.
- **Når du ser på fra telefonen eller en annen datamaskin** — innloggingsnettleseren kjører **på Toolkit-
  datamaskinen** og strømmes inn i dashbordet. To ting du kan forvente:
  - Telefonens **passordbehandler fyller ikke ut automatisk**, fordi nettleseren ikke er på
    telefonen din. Ha Google-passordet klart til å skrive inn én gang.
  - Alt annet fullføres av seg selv — ingenting å kopiere eller lime inn.

### Logg inn med Apple *(v2.5)*

For Lymow-appkontoer som er Apple-kontoer. Det fungerer overalt der Google-innlogging fungerer — Windows,
macOS, Linux, Docker og Home Assistant-tillegget — og fullføres på samme måte:

- **Ved datamaskinen som kjører Toolkit** — Apples innloggingsside åpnes i din egen nettleser. Skriv inn
  e-postadressen og passordet til Apple-kontoen din, og deretter den 6-sifrede koden Apple viser på iPhone, iPad eller
  Mac. Apples eget valg **Logg på med iPhone** er også tilgjengelig her.
- **Når du ser på fra telefonen eller en annen datamaskin** — innloggingssiden kjører **på Toolkit-
  datamaskinen** og strømmes inn i dashbordet. Logg inn med e-postadressen og passordet til Apple-kontoen din
  og den 6-sifrede koden; **Logg på med iPhone tilbys ikke der**, fordi det valget krever at
  nettleseren er enheten ved siden av iPhonen din, og denne er ikke det. Telefonens passordbehandler
  fyller heller ikke ut automatisk — ha passordet klart til å skrive inn én gang.

### Forbli innlogget *(v1.49)*

Lymow-innloggingen din har en levetid som Lymows egen sky bestemmer — omtrent en måned — og ingenting i
Toolkit kan forlenge den. Når den går ut, sier Toolkit **«Tokenet ditt har utløpt, logg inn på nytt.»** og
viser denne skjermen igjen, med e-postadressen og regionen allerede fylt ut. Klipperen din,
kartet, sonene og alle innstillinger er urørt, og den lagrede lenken utenfra fortsetter å
fungere, så du kan logge inn uansett hvor du er.

For å hindre at det skjer i det hele tatt, huker du av for **Forbli innlogget** før du logger inn. Toolkit logger da
seg selv inn igjen fra da av. For å gjøre det lagrer den Lymow-passordet ditt på den datamaskinen, så den ber
deg bekrefte først og forteller hva som beskytter det der:

- **Windows og macOS** overlater det til operativsystemets egen beskyttelse.
- **Alt annet, inkludert alle Raspberry Pi-er**, knytter det til maskinvaren i den maskinen — et kopiert
  SD-kort, en kopiert mappe eller en sikkerhetskopi åpner ingenting på en annen maskin.

Det er av som standard. Fjern avhukingen neste gang du logger inn, eller bruk **Logg ut** → **Logg ut av denne enheten**, for å fjerne det lagrede
passordet. **Google- og Apple-kontoer kan ikke bruke det** — det finnes ikke noe passord å lagre, så Google og
Apple spør igjen omtrent én gang i måneden.

Alt som noen med full tilgang til den datamaskinen kan lese, kan de lese mens den kjører; det
gjelder enhver app som logger seg inn selv, også den offisielle Lymow-appen. Det dette hindrer, er at en kopi
av filene dine er til nytte et annet sted.

Detaljer for hver plattform finner du i installasjonsveiledningene: **[Windows](Install-Windows-nb)** ·
**[macOS](Install-macOS-nb)** · **[Linux](Install-Linux-nb)** · **[Docker](Install-Docker-nb)** ·
**[Home Assistant](Install-Home-Assistant-nb)**.

## Trinn 4 — Velg klipperen din

Hvis kontoen din bare har **én** klipper, kobler Toolkit seg automatisk til den. Har du flere enn én,
velger du den øverst på siden — og neste gang åpnes den med **klipperen du brukte sist**.

> **Sikkerhet med flere klippere:** når du bytter klipper, viser Toolkit *«Laster denne klipperens
> gjeldende kart…»* til det levende kartet til akkurat den klipperen har kommet. Det er med vilje — det gjør det
> umulig å sende en kommando mot kartet til feil klipper, noe som kunne fått en robot til å miste
> posisjonen sin.

## Trinn 5 — La den varme opp

**Kalender** og **Friskhet**-kartet leser din *ekte* klippehistorikk fra Lymow-skyen, side
for side, pluss detaljene for hver enkelt klipping. Toolkit begynner å varme opp begge i det øyeblikket du
kobler til, så de er vanligvis klare når du åpner dem — men første gang, eller over en
treg forbindelse, må du regne med en kort lastesirkel. Etter det er de bufret, og lar du Toolkit
kjøre, holdes de varme.

## Trinn 6 — Sett den opp for vanlig bruk

En fornuftig første runde:

1. **[Innstillinger](Settings-Tab-nb)** → velg enheter (Britiske/Metriske), deretter **Tidssone** (en egen
   seksjon) — sett den til sonen **klipperen** står i. Den styrer alle tider Toolkit viser og
   alle tider den handler etter: logger, klippekalenderen, planer, nattlys og automatiske oppdateringer.
2. **[Innstillinger](Settings-Tab-nb)** → slå på de **[sikkerhetsvaktene](Safety-Guards-and-Auto-Recovery-nb)**
   du vil ha. Dette er funksjonen de fleste installerer Toolkit for.
3. **[Oversikt](Overview-Tab-nb)** → åpne **Klippeinnstillinger** og sjekk
   **[klippeinnstillingene](Cutting-Settings-Explained-nb)** dine.
4. **[Kalender](Calendar-and-Scheduling-nb)** → sett opp en plan.
5. **[Fjerntilgang og telefonen din](Remote-Access-and-Phone-nb)** → skann QR-koden og legg den til på
   startskjermen.

## Den ene regelen du må huske

**Toolkit fungerer bare mens den kjører.** Planlegging, automatisk sikkerhetspause og
feilgjenoppretting, varmekartene og innsamling av historikk skjer alle på *datamaskinen din*, ikke på klipperen.
Nettleserfanen trenger **ikke** være åpen — men programmet må kjøre. På
Windows og Linux setter installasjonsprogrammene det opp som en bakgrunnstjeneste som alltid er på; på macOS
lar du `./lymow` kjøre; med Docker og Home Assistant tar containeren seg av det.

## Står du fast?

**[Feilsøking](Troubleshooting-nb)** dekker når siden ikke kan nås, feil region, klipperen
ikke står i listen, og meldingen «en annen app bruker denne kontoen».


## Tofaktorautentisering ved første oppstart

Skjermen **Opprett et app-passord** har en bryter for **Aktiver tofaktorautentisering** (v1.51.0). Slå den på, så kjører QR-oppsettet for autentiseringsappen din rett etter at du har satt passordet — se **[Tofaktorautentisering](Two-Factor-Authentication-nb)** for hele veiledningen, inkludert gjenopprettingskoder.
