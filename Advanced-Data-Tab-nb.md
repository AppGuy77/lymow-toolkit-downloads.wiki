🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt) · [🇨🇳 简体中文](Advanced-Data-Tab-zh) · [🇵🇱 Polski](Advanced-Data-Tab-pl) · [🇭🇷 Hrvatski](Advanced-Data-Tab-hr) · [🇸🇮 Slovenščina](Advanced-Data-Tab-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Advanced-Data-Tab-ms) · [🇮🇳 தமிழ்](Advanced-Data-Tab-ta)

# 📜 Avanserte data-fanen

Alt det avanserte på ett sted, i sammenleggbare seksjoner. Ingenting her trengs for
klippingen i hverdagen — men det er her du ser når noe har gått galt, og det er dette som gir
en god feilrapport.

## Klippehistorikk og totalt gjennom tiden 🧰

De fullførte klippene dine og de løpende totalene: klippet areal, brukt tid, fullførte klipp.

**Last den ned.** Seksjonen Klippehistorikk har en **Eksportperiode** — I dag, Denne uken, Siste 30 dager,
Alle, eller egen fra/til — med **📋 Kopier · ⬇ CSV · ⬇ TXT**. Filen er delt i tre deler:
**totalt gjennom tiden**, **hvert klipp** i perioden (dato, soner, areal, %, tid og batteri brukt), og
en **fordeling per sone**. Soneinnstillingene er de **nåværende** kartinnstillingene dine, fordi klipperen
lagrer hvilke soner hvert klipp tok og areal/tid/%, men ikke innstillingene den brukte da. En stor
**Alle**-eksport leser hele skyhistorikken, så den kan ta litt tid — knappene viser en snurrende indikator og
forblir deaktivert til filen er klar, så ett trykk er nok.

## Direktediagnostikk 🧰

- **Motor- og knivstatus** — drifts- og knivproblemer klipperen melder, på vanlig norsk:
  overoppheting, blokkering/motstand, overstrøm, fastkjøring, løft/helling. Motortemperatur og strømtrekk
  finner du også her; høyt strømtrekk betyr at motoren kjemper mot noe.
- **Toolkit-datamaskinen** — ledig plass på disken der Toolkit-dataene ligger, direkte. Blir rød
  under 2 GB: på Home Assistant er det punktet der tilleggsoppdateringer slutter å bli tilbudt og
  databasen kan svikte. Dette panelet åpnes fortsatt når Home Assistants egen Lagring-side ikke gjør det.
  Det sier også fra når disken er **skrivebeskyttet** (Linux gjør det etter en diskfeil — disken kan være i ferd med å
  svikte): da kan ingenting lagres, og kommandoer til klipperen går fortsatt ut, men melder at ingen sikkerhetskopi ble tatt.
- **RTK / GPS** — fix-kvalitet (Ingen fix / Float / RTK fast) som Toolkits vurdering ut fra klipperens
  posisjonsflagg og RTK-mottakerens egen ferske avlesning (en merknad sier hvilken som avgjorde når de
  er uenige), horisontal presisjon i meter,
  satellitter som spores per bånd, signal-til-støy-forhold, og alderen på korreksjonsdataene fra
  basen (lavere er ferskere og bedre).
- **Nettverk / mobilnett** — hvilken forbindelse klipperen bruker, Wi-Fi-navn og signal, LTE-signal,
  SIM-status.
- **Alt (alle dekodede felt)** — hver verdi klipperen sender, rått. Nyttig når noen ber deg sjekke
  noe bestemt.

Hold pekeren over **?** ved siden av en verdi for å få en forklaring på vanlig norsk av hva den betyr.

## 🔋 Batteri og lading *(v1.46, bygget om i v1.49)*

Et batteri gjør tre forskjellige ting, og frem til v1.49 kunne denne loggen bare se én av dem. Den visste
om klipperen ladet, så **alt annet ble registrert som å stå i ladestasjonen** — også
fullførte klipp. En kjøring som brukte 63 % av batteriet over to timer, dukket opp som *«I ladestasjonen, lader
ikke — 99 % → 36 %»*, og den dro tallet for tap i parkert tilstand med seg.

Klipping, opplading og det å stå i ladestasjonen er nå tre separate ting.

**Klipper** — én tur bort fra ladestasjonen, fra den kjører ut til den kommer tilbake, inkludert kjøringen hjem
og eventuell fjernstyrt kjøring. Den viser hva turen kostet: batteri brukt per time, og **hvor mye plen det
ga**, i dine egne enheter. Det siste tallet er det du bør følge med på gjennom en sesong — klippet plen per prosent
batteri som forsvinner, er der sløve kniver, tett vekst eller en aldrende batteripakke viser seg før de overrasker
deg.

**Lading** — én oppfylling, fra prosenten klipperen kom inn med til fullt, på én linje. En
Lymow i ladestasjonen lader ikke til fullt og stopper: den synker noen prosent, fyller seg opp igjen og
gjentar det, ofte flere dusin ganger om dagen. En ekte oppfylling er spredt over mange slike sykluser, så de blir
satt sammen igjen — med pausene, fordi den tiden er en del av hvor lang tid det tok. En liten påfylling på et
allerede fullt batteri regnes ikke som en opplading.

**I ladestasjonen** — det langsomme tapet mens den står parkert, målt bare ut fra tid den faktisk har stått parkert.

Under disse beholdes hele historikken over tilkoblinger og frakoblinger nøyaktig som før, fordi det er den som
gjør en ladefeil lesbar: en feil klipperen meldte i det øyeblikket, vises på raden sin,
som gjør *«feil 51 igjen»* til *«feil 51 etter at den hadde ladet i førti minutter»*.

Den åpner med et sammendrag på vanlig norsk av det siste døgnet, for eksempel:

> Klipping brukte omtrent 27 % av batteriet i timen over 2 kjøringer. Oppladingen tok omtrent 1,2 timer å fylle
> på 63 %. Parkert i ladestasjonen mister den omtrent 3 % i timen. En feil ble meldt to ganger under lading:
> Lading ikke registrert.

Rader registrert **før v1.49** blir stående som de er og telles ikke med i noen av tallene — de kan ikke
si hvilken av de to de var, og å gjette ville lagt klippingen tilbake i tallet for ladestasjonen. Slår du
**Loggfør lading** av og på igjen, starter en ren logg.

Én rad per **endring** i ladetilstand, aldri én per avlesning, så en klipper som står parkert i en uke, fyller ikke
filen. Opptaket er på som standard: det leser data klipperen allerede sender, så det gir ingen ekstra
skybruk. Det finnes en bryter som stopper nye rader, og en 🗑 som tømmer historikken.

## ☁️ Skytrafikk 🧰 *(v2.8.1)*

Hvor mye Toolkit snakker med denne klipperen gjennom Lymow-skyen:

- **Meldinger sendt den siste timen.**
- **Modus** — hva den gjør akkurat nå, på én linje:
  - **Sover** — frakoblet, ingenting sendt, som den offisielle appen når den er lukket; Lymows neste melding vekker den.
  - **Stoppet** — ingenting å fange opp, ingenting sendt; sover innen ett minutt.
  - **Lader** — batteriet leses hvert 5. minutt for *Fulladet*-varselet ditt.
  - **Klipper** — én melding hvert 30. sekund (klipperen melder posisjon og status av seg selv); med et
    varmekart på, hver RTK-avlesning klipperens kort gjør; med bare en vakt på, én hvert 15. sekund.
  - **Denne siden er åpen** — status hvert 3. sekund, og malingen av klippet område hvert 3. sekund mens den klipper.
  - **Svarer ikke** — klipperen svarer ikke (slått av, uten signal): én melding i minuttet, sover etter
    5 minutter med mindre noen ser på.
- **Siste svar fra klipperen** og **Tilkobling** — tilkoblet, eller sover, og hvorfor den holdes tilkoblet («en
  Toolkit-plan skal kjøre snart», «en vakt venter på å gjenoppta klippet», …).

Når klipperen står stoppet uten noe å fange opp, kobler Toolkit fra et minutt senere og kobler til igjen i det
øyeblikket Lymow sier at klipperen startet, gjenopptok eller stoppet på en feil, når du åpner siden eller sender en kommando,
før en Toolkit-plan og for kameraet. **Hold tilkoblet hele tiden** (Innstillinger → Tilkoblinger)
holder den tilkoblet, som før. Sover er ikke «frakoblet» for Home Assistant, som beholder de siste verdiene.

## Hendelseslogg 🧰

**Behold i (dager)** *(v2.9.2)*: Hendelseslogg, Telemetrihistorikk, Batteri og lading og RTK-loggen har hver en
**Behold i**-boks ved siden av bryteren sin. Hver beholder de siste 1–365 dagene (30 med mindre du endrer det); eldre oppføringer
fjernes hver time.

En datert historikk over alt som betydde noe. I Flåtemodus velger **Vis** **Denne fanens klipper** eller **Alle klippere** — alle
klippernes hendelser i én liste etter tid, og hver linje starter med klipperens navn *(v2.15.0)*; en nedlastet logg får navnet til
klipperen hvis hendelser den inneholder.

- Hver **endring i hva klipperen gjør** — startet, gjenopptatt, pauset, på vei hjem, i ladestasjonen,
  lader, fulladet, venter, fjernstyring, oppdaterer — og **hvem som forårsaket det**: den delen av
  Toolkit som sendte kommandoen (hvilken knapp, regel eller vakt), eller **ikke beordret av Toolkit** når
  den offisielle appen, et annet Toolkit på samme konto eller klipperen selv gjorde det. En start som
  klipperens egen plan gjorde, navngis som det når klipperen melder det. *(v2.8.0)*
- Start-, gjenopptakelses- og sluttlinjer **navngir sonene** — «2 av 5 soner», «alle 5 soner» eller «soner ikke meldt
  ennå» fulgt av en linje som navngir dem så snart klipperen gjør det — og fargede merker gjør dem lette å finne:
  🟢 startet, 🟡 pauset, 🟣 gjenopptatt.
- Hver **sikkerhetspause, automatisk gjenopptakelse og nytt forsøk** — med stedet og avlesningene som
  utløste den.
- Hver **feil og advarsel klipperen melder, oversatt til vanlig norsk** — «Overstrøm i
  kniv», «Klipperen sitter fast», «Svakt RTK-signal» og så videre.
- **Tilkoblingshendelser** — brudd på forbindelsen, gjenoppkoblinger og konkurranse om kontoen («En annen app bruker denne Lymow-kontoens tilkobling»).
- **Endringer av RTK-base**, med de 4 siste tegnene i hvert serienummer og hvem som byttet den.
- *(v2.8.1)* **📤 Sendt til klipperen** — hver kommando Toolkit sender, med hva som sendte den, så «ikke
  beordret av Toolkit» kan sjekkes mot listen. Hver endring i hva klipperen gjør, registreres nå
  i det den skjer (ikke bare de en regelmessig sjekk fanget opp), kjøring av klipperen fra Fjernstyring-fanen
  krediteres Toolkit, et klipp klipperens egen plan startet, navngis hver gang, og en start klipperen
  melder et øyeblikk senere, får en oppfølgingslinje.
- *(v2.8.1)* **Lymows egne meldinger** (📲 «Klippingen har startet…»), **Advarsler og feil lagret** og **Avbryt
  klipp Toolkit ikke startet: på/av**-linjer, og **😴 Frakoblet fra skyen til den trengs / ⏰ Koblet til skyen igjen**-linjer med årsaken.

Hver linje har både **dato** og klokkeslett.

**Den lagres på disk**, så den overlever en omstart, en oppdatering eller bare at du lukker nettleseren — loggen
du leser om morgenen, har fortsatt gårsdagens natt i seg.

**Loggfør hendelser** slår klipperens feil- og advarselskoder av eller på; **alt annet logges
alltid** — starter, stopp, hjemkjøring, Toolkits egne kommandoer og sikkerhetshandlinger. v2.8.0 slo det på
én gang for alle.
Forbigående koder som blafrer under oppstart (som «Tidsavbrudd ved oppstart av posisjonstjenesten»), logges
sparsomt så de ikke oversvømmer listen.

**📋 Kopier** tar det som vises på skjermen; **⬇️ Last ned (.txt)** lagrer hele den registrerte loggen som en tekstfil —
det er det aller nyttigste å legge ved en [feilrapport](Reporting-Bugs-and-Security-nb).

## RTK-logger 🧰

For å spore opp problemer med LoRa-radioen eller GPS-navigasjonen.

- En direkte visning av **bits per sekund** og **presisjon** i toppteksten.
- En valgfri **opptaker** som logger GPS- og LoRa-data sammen, **én rad per livstegn**. Den
  fortsetter å ta opp **uten at noen nettleser er åpen**.
- Siden **v1.48.2** spør Toolkit klipperen **omtrent hvert 2. sekund** mens opptaket er på,
  i stedet for de vanlige 30 når ingen ser på — så raskt som klipperen vil svare. Det betyr noe:
  før viste loggen hvor ofte *Toolkit* spurte, ikke hvor ofte *klipperen din*
  meldte, så en klipper som meldte raskt, så helt lik ut som en som meldte sakte. **Den bruker
  merkbart mer data mens den er slått på — slå den av når du er ferdig med opptaket.**
- Sorter den, filtrer på GNSS eller LoRa, **📋 kopier** den, eller **eksporter til CSV eller TXT** — nedlastingen følger
  den fanen du står på.
- Hver rad starter med **Klipper** — hvilken maskin som laget den, så logger fra flere maskiner fortsatt
  kan skilles fra hverandre — fulgt av **Status**: hva klipperen gjorde i det øyeblikket (Klipper, Pauset,
  Kjører hjem, Lader, Fjernstyring og så videre). Status er sammenhengen resten av raden trenger. En
  svak fix mens klipperen står i ladestasjonen under takskjegget, er normalt; de samme tallene under
  **Klipper** er feilen du jakter på. Begge kolonnene er også med i CSV- og TXT-nedlastingene, med
  statusen skrevet ut i ord.
- Så kommer tidspunktet for prøven og avlesningene: fix-kvalitet som klipperens eget flagg (**Fix-kv.**) og
  Toolkits vurdering (**Fix** — flagget hevet av en fersk avlesning fra RTK-mottakeren, verdien
  presisjonsvakten bedømmer ut fra) side om side, presisjon, korreksjonsalder, LoRa-gjennomstrømning
  per kanal, basestatus og feilrate, **totalt antall satellitter og antall per bånd (L1/L2/L5)**,
  **signal-til-støy per bånd**, **radiointerferens (CW)** og **mottakerforsterkning (PAG)** per kanal,
  og posisjon.
- Logger du tok opp **før v1.41.1**, viser også begge kolonnene — statusen ble alltid
  registrert, den ble bare ikke vist. Ingenting må tas opp på nytt.

> Usikker på hva en kolonne betyr? **📖 Ordliste** (ved siden av versjonen i toppteksten) definerer hver
> eneste av dem, skriver ut hver forkortelse og forklarer alle 113 feil- og advarselskoder for klipperen.

Hvis klipperen din tilfeldig mister RTK-forbindelsen og vandrer, slår du på opptakeren og lar den gå —
og eksporterer så tidsvinduet rundt hendelsen. Se også den automatiske **bruddloggen** i
**[RTK- og forbindelsesvarmekart](RTK-and-Link-Heat-Maps-nb)**, som fanger opp brudd av seg selv uten at
du må følge med.

## Telemetrihistorikk og feltskannere 🧰

En rullerende historikk over klipperens data, pluss forskningsverktøy som skanner direktedataene etter nye eller
ukjente felt — det er slik Toolkit fortsetter å vokse etter hvert som klipperens fastvare endres.
**📋 Kopier** tar hele skanneresultatet.

Dette er skrivebeskyttede observasjonsverktøy. De er trygge å kjøre, og de endrer ingenting på
klipperen.

## Hva du bør sende med en feilrapport

1. **Versjonen** din (vist i toppteksten).
2. **Hendelseslogg** — **⬇️ Last ned (.txt)** — som dekker tiden da det gikk galt.
3. Hva du forventet og hva som skjedde, og når det skjedde.
4. Hvis det gjelder RTK/forbindelsen: en **eksport av RTK-loggen**.

> ⚠️ **Før du limer inn noe offentlig:** disse eksportene kan inneholde **GPS-koordinatene** dine,
> som er stedet der eiendommen din ligger. Ikke lim inn rå kart- eller posisjonsdata i en offentlig
> sak. Se **[Melde feil og sikkerhetsproblemer](Reporting-Bugs-and-Security-nb)**.
