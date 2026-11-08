🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt) · [🇨🇳 简体中文](Install-Home-Assistant-zh) · [🇵🇱 Polski](Install-Home-Assistant-pl) · [🇭🇷 Hrvatski](Install-Home-Assistant-hr) · [🇸🇮 Slovenščina](Install-Home-Assistant-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Install-Home-Assistant-ms) · [🇮🇳 தமிழ்](Install-Home-Assistant-ta)

# Installer Home Assistant-appen (tillegget)

Hele Toolkit-dashbordet, kjørt som en Home Assistant-app. Det er et godt hjem for det:
Home Assistant er alltid på, så planlegging, sikkerhetsvaktene og historikkinnsamlingen fortsetter
å virke døgnet rundt.

> **Du trenger Home Assistant OS eller Supervised.** Apper (tillegg) finnes ikke på **HA Container**
> eller **HA Core** — der bruker du **[Docker](Install-Docker-nb)**-pakken i stedet. Det er det samme
> programmet.

> ### 📛 «Tillegg» heter nå «Apper»
> Home Assistant **2026.2** (februar 2026) ga **Tillegg** det nye navnet **Apper** overalt i
> grensesnittet. Ingenting ved hvordan de virker, er endret — bare navnene. Denne siden bruker de nye
> navnene, med de gamle i parentes. Hvis Home Assistant-en din er eldre enn 2026.2, ser du etter
> **Tillegg** og **Tilleggsbutikk** der du ser **Apper** og **Appbutikk** nedenfor.


> **Kommer du fra v2 Beta-tillegget?** Beta-depotet stenges. Legg til det offisielle depotet nedenfor, installer
> **Lymow Toolkit** fra det, og stopp og avinstaller deretter beta-tillegget. Det er et eget tillegg med egne data, så
> logg inn én gang i det offisielle — kjør bare ett av de to om gangen (begge bruker vertsnettverket).

## 1. Legg til depotet

1. I Home Assistant går du til **Innstillinger → Apper** og velger **Installer app**.
   *(Før 2026.2: **Innstillinger → Tillegg → Tilleggsbutikk**.)*
2. Åpne **⋮**-menyen (øverst til høyre) → **Depoter**.
3. Lim inn denne URL-en og klikk **Legg til**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-downloads
   ```

**Snarvei:** [**åpne appbutikken på din egen Home Assistant**](https://my.home-assistant.io/redirect/supervisor_store/)
— den lenken finner adressen til instansen din for deg, så det er ingen adresse å skrive inn. Den
fortsetter også å virke når Home Assistant flytter på ting, og det er akkurat det som skjedde i
2026.2. Fortsett deretter fra trinn 2 ovenfor.

## 2. Installer

Finn **Lymow Toolkit** i butikklisten — oppdater siden hvis den ikke dukker opp med én gang —
og klikk **Installer**.

Appen **lastes ned ferdigbygd for maskinen din** (siden v2.1.7 bygges den ikke lenger på
boksen), så den første installasjonen tar et minutt eller to på en god forbindelse. Home Assistant fjerner
forrige versjons image ved hver oppdatering. Støttede arkitekturer: `amd64`, `aarch64`, `armv7`.

## 3. Start og åpne den

Klikk **Start**, deretter **Åpne webgrensesnitt**, og logg inn med Lymow-kontoen din.

**«Logg inn med Google»** og **«Logg inn med Apple»** virker her uten ekstra oppsett — de åpner en
nettleser på boksen rett inne i dashbordet (appen har Chromium med til dette), du logger inn hos Google
eller Apple der, og den fullfører av seg selv. Ingen kopiering og innliming. For Apple bruker du e-postadressen og
passordet til Apple-kontoen din pluss den sekssifrede koden. Se deretter **[Første oppstart og innlogging](First-Run-and-Sign-In-nb)**.

> **På et Home Assistant-system med lite kraft** (en eldre Raspberry Pi, en liten VM) kan innloggingen med Google eller Apple
> være **treg eller vanskelig** — den kjører en ekte nettleser på boksen, og lite minne eller en treg disk
> kan få den til å slite. En PC, en Mac eller en raskere maskin klarer det lett. Hvis Google-innloggingen
> ikke kommer opp på en liten boks, **logger du inn med e-post og passord** i stedet — det trenger ingenting av
> den nettleseren.

> **Førstegangsoppsett etter oppdatering til v1.50.0** (versjonen som la til sidepanelet): hvis
> panelet eller klipperentitetene dine ser feil ut rett etter oppdateringen, åpner du **Innstillinger → Home
> Assistant → Home Assistant og automasjoner**, slår **Aktiver Home Assistant og automasjoner** av med **klipperenhetene og entitetene deres** og **dashbordene og området Lawn** avkrysset, og deretter på igjen — og **gjentar dette et
> par ganger om nødvendig**, til det kommer opp rent. Dette er en engangs innkjøring etter
> ingress-endringen, ikke en feil ved klipperen din.

## Greit å vite

- **To veier inn, begge i bruk.** Fra **v1.50.0** vises Toolkit i sidepanelet i Home Assistant
  (ingress): klikk på den, så åpnes den inne i HA med Home Assistant-innloggingen din — ingen port, ikke noe ekstra
  passord, og det virker gjennom fjerntilgangen fra Nabu Casa. Den direkte adressen nedenfor virker fortsatt
  akkurat som før, og du trenger den fortsatt til én ting: QR-lenken til telefonen (en telefon som skanner den,
  er ikke inne i Home Assistant). Den gamle, separate kameraentiteten er avviklet fra v1.50.2 — direktekameraet
  ligger i Toolkit-panelet, og oppdateringen fjerner den gamle entiteten for deg.

- **Port 8787.** Appen kjører på Home Assistant-vertens eget nettverk, så alt på det lokale
  nettverket ditt kan nå `http://<home-assistant-ip>:8787` direkte — det er det som gjør at telefontilgang
  virker rett ut av esken. Hvis en annen app allerede bruker 8787, tar Toolkit neste ledige port og beholder den, og
  lenkene viser den faktiske porten *(v2.9)*. Home Assistant-panelet får sin egen port fra Supervisor. WiFi-kamerabildet
  til en nettleser på en vanlig `http://`-side går over det samme nettverket på portene **18788-18799** (UDP + TCP);
  det er ingenting å åpne på Home Assistant OS.
- **La den stå startet.** *Start ved oppstart* er på som standard. Planlagte klipp og automatisk
  gjenoppretting etter feil kjører fra appen, så hvis den er stoppet, skjer de ikke.
- **Dataene dine blir værende.** Innlogging, innstillinger og kartsikkerhetskopier ligger i appens varige
  datamappe og overlever hver oppdatering og ombygging.
- **Vil du også ha entiteter?** Denne appen er Toolkit-dashbordet. Toolkit kan *også* publisere
  klipperen din i Home Assistant som en enhet med rundt 70 entiteter og knapper, og bygge
  et dashbord for den til deg — se **[Klipperen din i Home Assistant](Home-Assistant-Entities-nb)**. Det
  virker enten Toolkit kjører som denne appen eller på en hvilken som helst annen maskin.
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** er en annen vei til
  entiteter; alle disse kan brukes side om side, med ett forbehold nedenfor.

> ### ⚠️ Én tilkobling per Lymow-konto
> Lymow-skyen tillater **én tilkobling per konto**. Hvis den offisielle telefonappen, en annen
> Toolkit-installasjon (for eksempel en NAS *og* denne appen) eller en annen integrasjon er logget inn
> samtidig, sparker de hverandre offline etter tur. Toolkit oppdager dette og sier det
> rett ut i toppfeltet («en annen app bruker denne kontoen») i stedet for å slåss om
> tilkoblingen — men løsningen er å kjøre **én** Toolkit og lukke den offisielle appen når du
> ikke bruker den. Se **[Feilsøking](Troubleshooting-nb)**.

## Automatiske oppdateringer

Home Assistant viser en **Oppdater**-knapp på tilleggssiden når en ny versjon er ute, og
Toolkit viser et ⚠️ i sitt eget toppfelt.

For å oppdatere uten å trykke på noe slår du på **Automatisk oppdatering** på tilleggssiden. **Watchdog**,
ved siden av, starter tillegget på nytt hvis det noen gang stopper — verdt å ha på for en klipper som overvåkes.
**v2.8.1 slår begge på én gang** for deg (Home Assistant bekrefter endringen), og fanen Oppdateringer i Toolkit
viser begge bryterne, så du kan slå dem av igjen.

Tilleggsoppdateringer hører til Supervisor, som allerede vet hvordan de gjøres trygt, så Toolkit
prøver ikke å oppdatere seg selv her.

## Oppdatering

Når en ny Toolkit-versjon er sluppet, viser Home Assistant en **Oppdater**-knapp på
appens side. Klikk på den — innloggingen, innstillingene og sikkerhetskopiene dine beholdes.

## Avinstallering

Appens side → **Avinstaller**. Det fjerner appen og dataene dens. For også å slutte å følge
depotet: **⋮ → Depoter** → fjern URL-en.

## Problemer?

- **Toolkit vises ikke i butikken** → oppdater siden, og last deretter inn nettleseren på nytt. Kontroller
  at depot-URL-en ble lagt til nøyaktig som ovenfor.
- **Installering eller oppdatering mislykkes under nedlastingen** → en treg eller avbrutt forbindelse er den vanlige
  årsaken. Prøv igjen, og sjekk appens logg for den faktiske feilen.
- **Se etter oppdateringer viser ingenting, og Home Assistants egne sider for Lagring eller Logger åpnes ikke**
  → Home Assistant-disken er sannsynligvis full: Home Assistant nekter tilleggsoppdateringer med under 2 GB ledig.
  Åpne Toolkit og se på **Avanserte data → Toolkit-datamaskinen**, som viser ledig plass på
  den disken. Versjoner før v2.1.7 etterlot ett image per oppdatering; frigjør plassen én gang fra
  Home Assistant-konsollen (`login`, deretter `docker image prune -a -f`), og start så Home Assistant på nytt.
- **Webgrensesnittet åpnes ikke** → sørg for at appen er **Startet**, og sjekk deretter fanen **Logg**.

Mer i **[Feilsøking](Troubleshooting-nb)**.
