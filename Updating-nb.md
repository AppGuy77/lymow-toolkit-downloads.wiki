🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · [🇨🇳 简体中文](Updating-zh) · [🇵🇱 Polski](Updating-pl) · [🇭🇷 Hrvatski](Updating-hr) · [🇸🇮 Slovenščina](Updating-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Updating-ms) · [🇮🇳 தமிழ்](Updating-ta)

# Oppdatering

Fra **v1.44.0** sier Toolkit fra når en ny versjon er ute, og på Windows, macOS og
Linux kan den installere den for deg. Docker og Home Assistant viser varselet og oppdateres
slik de alltid har blitt.

**Dataene dine beholdes alltid.** Innlogging, kartsikkerhetskopier, innstillinger, historikk, varmekart og
fargen på klippede områder overlever hver oppdatering på alle plattformer. Du trenger aldri å logge inn igjen eller
bygge opp tidsplanene dine på nytt.

Se **[Versjonshistorikk](Release-History)** for hva som er endret i hver versjon.

## Kommer du fra v2 Beta

v2.7.0 er den siste versjonen på betakanalen, som stenges to uker etter at den ble sluppet. En installasjon på Windows, Linux eller macOS
som tok oppdateringen til v2.7.0, følger de offisielle versjonene av seg selv fra da av — ingenting å gjøre. Home
Assistant-tillegget og Docker kan ikke bytte av seg selv: en «Flytt til det offisielle depotet»-linje under
toppfeltet blir stående til installasjonen kjører fra det offisielle depotet eller imaget. Se [Beta](Beta-nb) for de to trinnene.
Dataene dine beholdes uansett.

## Oppdateringsvarselet

Et blinkende **⚠️** dukker opp i toppfeltet, etter **☕ Doner**, når en ny versjon er tilgjengelig.
Klikk på det for å se hva som er endret, og deretter på **Oppdater nå** (Windows, macOS, Linux).

Det vises også når klipperen er offline eller ingen klipper er tilkoblet *(v2.8.4)*: Toolkit ser etter når siden åpnes,
når den kobler til igjen og når du kommer tilbake til den (høyst én gang i timen), i tillegg til tidsplanen du velger på fanen
Oppdateringer. Å se varselet installerer ingenting — det er du som velger, eller automatiske oppdateringer gjør det hvis du har slått dem på.

Du ser den stoppe, installere og komme tilbake — siden laster seg inn på nytt av seg selv når den er ferdig. Det tar
omtrent ett minutt.

**Den oppdaterer aldri mens en klipper arbeider.** Hvis **en hvilken som helst** klipper på kontoen klipper, er pauset,
kjører til ladestasjonen eller er på vei hjem, venter oppdateringen til alle står i ladestasjonen eller er inaktive — alle klippere siden v2.8.1,
ikke bare den på skjermen. En automatisk oppdatering som ville ha kjørt under et klipp, utsettes, den hoppes ikke
over. På Linux og macOS installerer oppdateringen den nye versjonens pakker før den bytter ut noen fil
(v2.8.1); hvis det mislykkes, stopper den med årsaken, og den gamle versjonen fortsetter å kjøre.

## Fanen Oppdateringer

Fra **v2.7.1** er Oppdateringer **sin egen fane**, ved siden av Oversikt, Fjernstyring og Innstillinger, i stedet for en
del inne i Innstillinger — så den er lett å finne. Alt nedenfor ligger på den fanen.

| Innstilling | Hva den gjør |
|---|---|
| **Se etter oppdateringer** (nedtrekksliste) | Hvor ofte det skal sjekkes: hver 4. eller 12. time, daglig, ukentlig, månedlig — eller aldri |
| **Se etter oppdateringer** (knapp) | Ser etter med én gang, i stedet for å vente på neste planlagte sjekk |
| **Installer oppdateringer automatisk** | Installerer på et tidspunkt du velger. **v2.8.1 slår den på én gang for hver installasjon**, med et varsel — slår du den av her, forblir den av |
| **Installer kl.** | Tidspunktet på dagen for automatiske installasjoner — velg et tidspunkt da klipperen vanligvis står i ladestasjonen |
| **Tilbakerullingsversjon** | Gå tilbake til en tidligere versjon |

**«Installer kl.» bruker [tidssonen i Toolkit](Settings-Tab-nb), ikke klokken på maskinen som kjører
den.** Før v1.45.0 brukte den vertens klokke, så «03:00» på en NAS eller server satt til UTC betydde
noe helt annet. Still inn sonen først.

Bare ekte versjoner blir noen gang tilbudt. Testbygg (`-inc`-versjoner) blir aldri annonsert.

## Rulle tilbake

**Oppdateringer → Tilbakerullingsversjon** installerer en tidligere versjon.

**Du kan bare rulle tilbake til v1.44.0 og nyere.** Tidligere versjoner har ingen oppdaterer, så
å gå tilbake til en av dem ville gitt deg ingen måte å oppdatere igjen på, bortsett fra å laste ned på nytt for hånd.
Velgeren tilbyr dem ikke.

Listen er tom til du har en versjon å gå tilbake til — det er normalt på en ny installasjon, og
siden sier det i stedet for å skjule valget.

Å gå bakover er mer risikabelt enn å gå fremover: en nyere versjon kan lese eldre innstillinger, men en
eldre versjon har aldri sett noe nyere. Gå bare tilbake hvis en ny versjon faktisk har skapt
et problem for deg.

## Windows

Bruk **Oppdater nå**, eller last ned den nyere **`.msi`**-filen og kjør den. Den installeres rett over
den gamle — hvilken som helst versjon over hvilken som helst annen — og rydder opp etter seg. Tjenesten starter på nytt av seg selv,
og ikonet i systemstatusfeltet kommer tilbake.

Kommer du fra en gammel **`.exe`**-installasjon? Bruk **Oppdater nå** eller kjør `.msi`-filen — den tar over den samme tjenesten og
installasjonsmappen og fjerner den gamle `.exe`-oppføringen fra Legg til/fjern programmer. Du trenger ikke avinstallere først.

**Diskplass.** Frem til v1.46.1 beholdt hver maskin som noen gang hadde oppdatert, installasjonsprogrammet den sist brukte —
omtrent **143 MB**, med installasjonsloggen — og ingenting fjernet det noen gang. Fra v1.46.2 slettes begge
når oppdateringen er på plass, og alt som allerede ligger igjen på maskinen din, ryddes bort ved
neste oppstart. En mislykket oppdatering beholder installasjonsprogrammet og loggen i en uke, så feilen fortsatt kan
feilsøkes. Størrelsen som vises i **Legg til eller fjern programmer**, er nå også riktig; tidligere ble den oppgitt
langt over det som faktisk er installert.

## macOS

Bruk **Oppdater nå**. For å oppdatere for hånd i stedet laster du ned den nyere `lymow-mac`-versjonen og kjører:

```bash
sudo bash install.sh
```

`sudo` kreves fra v1.44.0 — se **[Installer på macOS](Install-macOS-nb)** for hvorfor.

## Linux / Ubuntu / Raspberry Pi

Bruk **Oppdater nå**, eller last ned den nyere `lymow-ubuntu`-versjonen, pakk den ut og kjør på nytt:

```bash
sudo bash install.sh
```

Det er idempotent — det gjenbruker innloggingen og sikkerhetskopiene dine, oppdaterer appen og starter tjenesten på nytt.

## Docker

Toolkit viser varselet, men en container kan ikke erstatte seg selv — det ville kreve tilgang til
Docker-socketen, som tilsvarer root på verten. **For automatiske oppdateringer** har fanen Oppdateringer
**Slå på automatiske oppdateringer** med nummererte trinn og Kopier-knapper *(v2.8.1)*: en compose-blokk for den
vedlikeholdte Watchtower-forken (`nickfedor/watchtower`) som bare oppdaterer `lymow-toolkit`-containeren kl. 03:00
i din tidssone. Ellers oppdaterer du den på vanlig måte:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

`docker image prune -f` fjerner imagene til gamle versjoner som ingenting bruker lenger — mange Docker-oppsett beholder ellers hver
gamle versjon. Containerens egen logg er begrenset til 3 × 10 MB av compose-filene *(v2.8.3)*.

### Oppdatering fra en versjon eldre enn v1.44.0 — gjør dette én gang

Eldre installasjoner **bygger imaget på din egen maskin** i stedet for å hente et ferdigbygd, så
`docker compose pull` gjør ingenting for dem, og hver oppdatering bygger alt på nytt fra bunnen av.

Erstatt `docker-compose.yml` med den i den nye `lymow-docker`-nedlastingen, eller endre
build-linjen selv:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

Kjør deretter `docker compose pull && docker compose up -d`. Fra da av er oppdateringer bare en nedlasting.
`./data` — innlogging, innstillinger, kartsikkerhetskopier — blir ikke rørt.

**For å oppdatere automatisk** kjører du [Watchtower](https://hub.docker.com/r/nickfedor/watchtower) (den vedlikeholdte forgreningen som fanen Oppdateringer bruker) ved siden av:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

`./data`-mappen din blir ikke rørt av noe av dette.

## Home Assistant

Home Assistant viser en **Oppdater**-knapp på tilleggssiden når en ny versjon er ute. Klikk på
den — det er hele prosessen.

**For å oppdatere automatisk** slår du på **Automatisk oppdatering** på den samme tilleggssiden. **Watchdog**,
ved siden av, starter tillegget på nytt hvis det noen gang stopper — verdt å ha på for en klipper som overvåkes.
**v2.8.1 slår begge på én gang** for tillegget (Home Assistant bekrefter det), og fanen Oppdateringer i Toolkit
viser begge bryterne.

Tilleggsoppdateringer hører til Supervisor, som allerede vet hvordan de gjøres trygt, så Toolkit
prøver ikke å gjøre det selv.

## Hvordan vet jeg hvilken versjon jeg har?

Den vises i toppfeltet på dashbordet. Hvis det noen gang står **0.0.0**, har noe gått galt med
installasjonen — si fra i en [feilrapport](Reporting-Bugs-and-Security-nb).

## Bør jeg oppdatere?

Ja, som regel — de fleste versjoner retter feil folk har støtt på i praksis, og
[endringsloggen](Release-History) er skrevet på et enkelt språk, så du kan se om en rettelse gjelder
deg. Bare den nyeste versjonen støttes for feilrapporter og sikkerhetsrettelser.
