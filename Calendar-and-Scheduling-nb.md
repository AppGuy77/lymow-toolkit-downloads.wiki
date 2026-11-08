🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt) · [🇨🇳 简体中文](Calendar-and-Scheduling-zh) · [🇵🇱 Polski](Calendar-and-Scheduling-pl) · [🇭🇷 Hrvatski](Calendar-and-Scheduling-hr) · [🇸🇮 Slovenščina](Calendar-and-Scheduling-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Calendar-and-Scheduling-ms) · [🇮🇳 தமிழ்](Calendar-and-Scheduling-ta)

# 🗓️ Kalender og tidsplaner

Fanen den offisielle appen ikke har: en ekte kalender over klippehistorikken, et friskhetskart som viser
deg hva som står for tur, og en tidsplanlegger med regler klipperen selv ikke kan.

> ### 🖥️ Tidsplaner starter fra *din datamaskin*
> Disse avanserte reglene — flere klipp etter hverandre samme dag, partalls-/oddetallsdager, innstillinger per oppgave, flere kart,
> rotasjon av vinkelen — finnes ikke på klipperen, så Toolkit starter hvert klipp til riktig tid
> fra maskinen det er installert på. **Nettsiden trenger ikke være åpen**, men
> programmet må kjøre. Hvis Toolkit er av (eller datamaskinen sover) på
> det planlagte tidspunktet, starter ikke det klippet. På Windows og Linux setter installasjonsprogrammene dette opp som en
> bakgrunnstjeneste som alltid kjører; Docker og Home Assistant tar seg av det ved å kjøre containeren.

## Kalender over klippehistorikken 🧰

En **Dag / Uke / Måned**-kalender over de **fullførte klippene** dine, hentet fra den ekte klippehistorikken
i Lymow-kontoen din — de samme dataene som den offisielle appen bruker.

Hver dag viser hvilke soner som ble klippet. Trykk på en for å se:

- **fullføring i %**, **areal**, **kjøretid** og **batteri brukt**
- et **miniatyrbilde av nøyaktig den ruten klipperen kjørte**, med den faktiske **klippevinkelen** for hver sone tegnet
  inn

**Alt spores per sone.** Hver sone i et klipp får sin egen grønne/oransje/røde friskhetsfarge
— dager siden *akkurat den* sonen sist ble klippet, regnet fra i dag — og elementets samlede farge følger
**sonen som er mest på overtid**. Så en sone som ble klippet på nytt i går, kan vises grønn inne i forrige ukes klipp.

Klipp merkes **Fullført** eller **Avbrutt**, og **bare klipp som virkelig er fullført, teller**
med i friskhet og historikk.

## 🌱 Friskhetsvisning

På kartet farger **Friskhet**-bryteren hver sone etter **hvor lenge det er siden den sist ble klippet
helt**:

- 🟢 **grønn** — klippet nylig
- 🟠 **oransje** — snart på tide
- 🔴 **rød** — på overtid, eller aldri klippet

Du setter terskelene i dager. Det er den raskeste måten å se hva som bør klippes neste gang. Hold pekeren over en sone
for å se en 🗓 **«Sist klippet»**-dato.

Slå på **Avansert** for å ta med **alle klipperne på kontoen din**, slik at en delt sone regnes etter
den klipperen som klippet den sist.

> **Den gjetter aldri.** Friskhet godskriver bare soner som et **fullført** klipp faktisk
> rapporterte at det klippet. Et klipp som ikke rapporterte noen soneliste, farger *ingenting* — Toolkit vil ikke
> anta at «den gjorde nok alt». Derfor kan en sone forbli rød til et klipp virkelig
> dekker den.

Valget ditt (på/av) huskes og sjekkes på nytt hver gang du kobler til eller bytter klipper.

> ### ⏳ Hvorfor første innlasting tar et øyeblikk
> Kalenderen og Friskhet er ikke jukset til — de leser den **ekte klippehistorikken din fra Lymow-skyen**,
> side for side, pluss detaljene for hvert enkelt klipp. Toolkit gjør det så raskt
> det kan (én gjenbrukt tilkobling, hurtigbuffer, parallell innlasting) og **varmer opp begge i det øyeblikket du kobler til**,
> så de er vanligvis klare før du åpner dem. Et klipp som nettopp er ferdig, vises med
> en gang. Men første gang du åpner dem, eller på en treg internettforbindelse, må du regne med et kort ventehjul. Lar du
> Toolkit kjøre, holdes alt varmt.

## 📅 Tidsplanleggeren

Start fra **Planlegg et klipp** på enten Oversikt- eller Kalender-fanen.

**Når det starter** *(v2.9.2)*: et planlagt klipp venter til batteriet når gjenopptaksnivået for **Lad opp og gjenoppta**
(**80 %** når Automatisk Lad opp og gjenoppta er av), og når **Ikke forstyrr** er på, starter det bare innenfor tidsrommet **Starttid – Sluttid**
— enten Automatisk Lad opp og gjenoppta er på eller av *(v2.12)*. Når Ikke forstyrr er av, kan det starte når som helst på døgnet. Hvis det tidsrommet går ut for dagen, blir klippet **hoppet over**, og du får beskjed (hendelseslogg og telefonvarsel). En
start klipperen ikke reagerer på, blir forsøkt på nytt.

**Sonerekkefølge** *(v2.9.2)*: **Velg soner…** viser sonene dine i den **Klipperekkefølge** du huker dem av i; dra en for å flytte den.
Soner på andre lagrede kart klippes kart for kart, i den rekkefølgen hvert kart først dukker opp.

### Gjentaksregler

- **Én gang (en dato)**, **Ukentlig (dager)** eller **Partallsdager** / **Oddetallsdager**.
- **Flere klipp samme dag**, som kjøres **etter hverandre** — det neste starter når
  det forrige er ferdig. (Hvor lenge et klipp varer, kan ikke vites på forhånd, så kjeding er den
  eneste måten å gjøre dette riktig på.)

### Innstillinger per oppgave

Hver planlagte oppgave kan ha sin egen klippehøyde, klippehastighet, knivhastighet, mønster, sporavstand,
kantrunder og retning, hindrings- og kanalinnstillinger, klippevinkel og sjakkbrettinnstillinger
— eller den kan bare bruke de lagrede innstillingene dine. Se
**[Klippeinnstillinger forklart](Cutting-Settings-Explained-nb)**.

> ⚠️ **Sjekk knivhastigheten på tidsplaner laget før v1.45.2.** Listen over knivhastigheter her brukte en
> eldre nummerering, så valget **Power** planla egentlig **Eco**, og **Turbo** planla
> **Standard**. Det er rettet — men en tidsplan lagret med den gamle listen kan ikke skilles fra en
> riktig en, så den vises som Eco eller Standard til du åpner oppgaven og velger hastigheten på nytt.

### Fine detaljer

- **Roter klippevinkelen for hver kjøring** med et antall grader du velger (1–179°, var fast 30°), så den
  ikke legger nøyaktig de samme stripene hver gang — bedre for plenen og mindre synlig slitasje.
- **Planlegg på tvers av flere kart** i én oppgave.
- **Hopp over** én enkelt forekomst, eller **Slett** en hel serie.
- Et planlagt klipp som pågår, kan **stoppes trygt** — det kjører til ladestasjonen først når det er det
  riktige å gjøre.

### Den kjenner også til tidsplanene fra den offisielle appen

Toolkit **leser tidsplanene du har laget i den offisielle Lymow-appen**, viser dem i
kalenderen, **advarer deg når en overlapper et Toolkit-klipp**, og kan **slette** en tidsplan fra den
offisielle appen for deg. Det unngår det klassiske problemet med to tidsplanleggere som slåss om den samme
klipperen.

*(v2.9.2)* De kjører på selve klipperen, så Toolkits regler (lading, tidsrom) gjelder ikke for dem — det står
i kalenderen. Åpne en og trykk **✎ Rediger i Toolkit**: når du lagrer, blir den en Toolkit-tidsplan og fjernes fra
Lymow-appen. Toolkit sjekker med klipperen at den ble fjernet, så den aldri kjører to ganger; hvis klipperen ikke bekrefter,
holdes Toolkit-kopien din avslått, og du får beskjed. Hver sone klippes med sine egne lagrede klippeinnstillinger.

*(v2.8.1)* Når du åpner kalenderen, leses de fra klipperen på nytt, og en linje under kalenderen viser når de
sist ble lest (**📱 Tidsplaner fra den offisielle appen: lest fra klipperen for 2 min siden**). **Avbryt klipp Toolkit ikke startet**
(Advarsler og feil) avbryter aldri et klipp som en av disse tidsplanene startet — se
**[Sikkerhetsvakter](Safety-Guards-and-Auto-Recovery-nb)**.

## 🔁 Klipp igjen

På hvert klipp i kalenderen kan **Klipp igjen** enten kjøre de samme sonene på nytt **med en gang**, eller
åpne tidsplanleggeren **forhåndsutfylt** med sonene og innstillingene fra det klippet.

## Feilsøking for tidsplaner

**Et planlagt klipp kjørte ikke.** Etter hvor sannsynlig årsaken er:

1. **Toolkit kjørte ikke** på det tidspunktet — datamaskinen var av eller i dvale, tjenesten stoppet eller
   containeren nede. Dette er klart den vanligste årsaken.
2. **Tidssone.** Tidsplaner starter på sin **lokale** tid, som settes i **Innstillinger → Tidssone** — en
   egen seksjon siden v1.45.0, og verdt å sjekke først. Den sonen avgjør også **hvilken dag** hvert
   klipp føres under i denne kalenderen; før v1.45.0 brukte den nettleserens sone, så et klipp sent
   på kvelden kunne havne på feil dag.
3. **Klipperen kunne ikke starte** — i ladestasjonen med en feil, lavt batteri, eller «Klipp i regn» slått
   av mens det regnet. Sjekk **Hendelseslogg** i **[Avanserte data](Advanced-Data-Tab-nb)**.
4. **En tidligere oppgave samme dag var ikke ferdig** — kjedede oppgaver venter på den før.
5. **Kamp om tilkoblingen** — hvis den offisielle appen eller en annen Toolkit-installasjon holdt
   kontoens eneste tillatte tilkobling. Se **[Feilsøking](Troubleshooting-nb)**.

**Hendelseslogg** viser hva som skjedde, med vanlige ord, og er det første stedet du bør
se.
