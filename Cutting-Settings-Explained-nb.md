🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt) · [🇨🇳 简体中文](Cutting-Settings-Explained-zh) · [🇵🇱 Polski](Cutting-Settings-Explained-pl) · [🇭🇷 Hrvatski](Cutting-Settings-Explained-hr) · [🇸🇮 Slovenščina](Cutting-Settings-Explained-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Cutting-Settings-Explained-ms) · [🇮🇳 தமிழ்](Cutting-Settings-Explained-ta)

# Klippeinnstillinger forklart

Åpne **Klippeinnstillinger** fra kartet på **[Oversikt-fanen](Overview-Tab-nb)**. Alt er
skyveknapper (lett å bruke på telefonen), med en **direkte forhåndsvisning av klippevinkelen** som tegner klippestripene på
sonene dine mens du drar.

Én **Lagre**-knapp lagrer det du endret, og valgene dine **huskes** —
de spretter ikke tilbake til gamle verdier, og de overlever en ny nettleser.

**Tabellvisning** *(v2.13)*: bryteren **Skjema / Tabell** øverst viser hver sone som en rad og hver innstilling som en
kolonne, med en **Alle soner**-rad øverst. Endre cellene du vil og trykk Lagre — hver endrede celle går til sin
sone, en endring i Alle soner-raden til alle soner. En sones egen verdi er merket grønn, en ulagret celle oransje. Trykk på
navnet til en kolonne (på telefonen, navnet til en innstilling) for å sortere sonene etter den, eller dra en sone i håndtaket **⇅** (en visningsrekkefølge; den endrer ikke rekkefølgen klipperen klipper i). Hold pekeren over eller trykk på navnet til en sone for å se klippelinjene; de følger
vinkelen mens du skriver den *(v2.14.5)*.

> **Ingenting her endrer et klipp som allerede er i gang.** *(v1.47.1)* Klipperen lagrer disse
> innstillingene og bruker dem fra **neste** klipp — slik fungerer maskinen, det er ikke en begrensning
> i Toolkit. Vil du prøve en annen innstilling på gresset du klipper nå: stopp klippet, lagre, og
> start det igjen. Tidligere versjoner hadde en **Bruk på klipperen**-knapp som antydet noe annet; den er
> fjernet, sammen med oppdelingen i «direkte» og «kart»-innstillinger.

---

## 🔑 Den ene regelen som avgjør hvor en innstilling havner

> **Ingenting valgt → innstillingene er GLOBALE, for alle soner.**
> **Soner valgt på kartet → bare verdiene som AVVIKER fra de globale, blir disse sonenes
> egne innstillinger.** Alt annet fortsetter å følge de globale.

Det er den samme regelen som den offisielle appen bruker. Den gjelder høyde, hastighet, vinkel, mønster, kryssklipping,
sporavstand, kant og hindringsinnstillinger.

**Flere soner valgt — hver beholder sine egne** *(v2.8.5)*: hver innstilling viser **Egendefinert** (sonens egen, lagret på
klipperen), **Global** (sonen følger den globale) eller **Blandet** (de valgte sonene er ulike — hver beholder sin egen til
du endrer den innstillingen). **↺ Bruk global** setter én innstilling for de valgte sonene tilbake til den globale; den spør først.

**Lagre spør om én ting** *(v2.10.3)*: med soner valgt — **Valgte soner** (bare de sonene får innstillingene) eller
**Alle soner** (alle soner får innstillingene du endret, også en sone som hadde sin egen verdi for en av dem; dens
andre egne innstillinger blir stående). Med ingenting valgt går Lagre til alle soner uten å spørre. Bare innstillingene du endret,
skrives, og svaret fra klipperen leses tilbake.

**Det du endrer, blir stående slik du satte det** *(v2.12.1)*: panelet oppdateres ofte — en ny melding fra klipperen, et nytt
utvalg — og det maler aldri over en kontroll du redigerer; de andre kontrollene fortsetter å følge klipperen. Bare Lagre,
eller å laste siden på nytt, slipper redigeringen din. En lagring til **Alle soner** bekreftes med klipperen sone for sone, og panelet
viser den nye verdien med en gang.

**Klipping med endringer du ikke har lagret** *(v2.10.3)* spør **Klipp med endringer** (bare dette klippet — de lagrede innstillingene dine
kommer tilbake etterpå), **Klipp som lagret** (endringene dine forblir ulagret), **Lagre til valgte soner og klipp** (bare med soner
valgt) eller **Lagre til alle soner og klipp**, og den siste linjen navngir sonene den vil klippe. En lagring endrer aldri hvilke
soner som klippes: alle soner klippes bare når ingen er valgt. Er ingenting ulagret, spør Klipp bare
**Starte klipping?**, og hver sone klippes med sine lagrede innstillinger.

**Klipperens soneinnstillinger er sannheten** *(v2.8.5)*. Toolkit og den offisielle appen leser og skriver den samme
globale konfigurasjonen og de samme sonekonfigurasjonene på klipperen. En endring gjort i den offisielle appen vises i Toolkit av seg selv
neste gang klipperen sender kartet sitt — det finnes ikke lenger noen «uenige»-advarsel. En endring som venter på en opptatt klipper, beholdes
til klipperen tar imot den. **Knivhastighet** lagres på klipperen for hver sone og endres ikke under et klipp.

Soner med ulike innstillinger **klippes sammen i én kjøring** — hver sone har sine egne innstillinger
på klipperen, så kjøringen trenger ikke deles opp.

Soneinnstillinger er ✅ **lagret på klipperen**: sporavstand, mønster, kryssklippevinkel, klipperekkefølge, kantrunder og -retning, runder langs forbudte soner, hindringsregistrering, kantfølging, utkast
utover, klippehøyde, klippehastighet og knivhastighet lagres alle til sonen du valgte. Soner du
ikke har tilpasset, følger de globale innstillingene dine og endres med dem. **Skann kartkonfigurasjon (sporavstand osv.)**
(Avanserte data → Feltskanning av fastvare) viser, for hver sone, hva den lagrer selv og hva den vil klippe med.

---

## Klippeinnstillingene ✅

Dette er ekte innstillinger på klipperen, så den offisielle Lymow-appen ser dem også. Alle brukes fra
ditt neste klipp.

| Innstilling | Merknader |
|---|---|
| **Klippehøyde** | Høyden på klippedekket. |
| **Klippehastighet** | Hvor fort den kjører mens den klipper. |
| **Sporavstand** | **25 / 30 / 35 cm** — verdiene klipperen godtar. |
| **Knivhastighet** | **Eco · Standard · Power · Turbo**, vist som fire knapper med innstillingen din uthevet *(v1.47.1)* — se nedenfor. |

**Kanalkjøring** ligger nederst i panelet under sin egen overskrift: **Klippedekkhøyde i kanal**,
**Hindringsregistrering i kanal** (standard **Smart**) og **Hev omnihjulene i kanaler**. Disse konfigurerer
selve kanalene, så de gjelder hele maskinen — de gjelder enten du har soner
valgt eller ikke. De lagres av Toolkit og **brukes på nytt ved hver klippestart**, så de kan ikke
stille gå tilbake til klipperens standardverdier.

### Knivhastighet er et nivå, ikke et turtall

Klipperen godtar **fire knivnivåer** — **Eco**, **Standard**, **Power** og **Turbo**. Siden
v1.47.1 er de fire knapper på tvers av panelet med den du har valgt uthevet, så du kan
se knivhastigheten din uten å åpne noe.

Toolkit viser bare navnene, med vilje. Tidligere versjoner tilbød et turtall (3000–6000 rpm),
som klipperen begrenset til sitt maksimum — som betydde at kniven gikk på **Turbo hele tiden**
uansett hva du satte. Det er rettet; hvis du satte et turtall i en gammel versjon, er det overført til
det tilsvarende nivået.

(Det **målte** turtallet kniven faktisk roterer med, er en separat, ekte avlesning — den finnes i
diagnostikken under **[Avanserte data](Advanced-Data-Tab-nb)**.)

### Knivhastighet per sone ✅

Du kan sette et knivnivå **per sone**, og det lagres på klipperen sammen med sonens andre
innstillinger, klart til neste klipp av den sonen.

---

## Kartinnstillingene ✅ *(lagret i kartet når ingen soner er valgt)*

Disse skrives inn i selve kartet, på den samme forsiktige måten som den offisielle appen gjør det:

> **Klipperen må være inaktiv**, og **bare det du endret, skrives** (les-flett-skriv) — så
> å lagre én innstilling kan ikke tilbakestille de andre ved et uhell.

| Innstilling | Valg |
|---|---|
| **Klippevinkel** | **Optimalisert**, eller en fast vinkel 0–180° — også med kryssklipping på (v2.12.0) |
| **Kryssklippevinkel** | Kryssvinkelen Sjakkbrett bruker, i forhold til første omgang |
| **Malingsfarge for kryssklipping** | Fargen kartet maler den kryssende runden med (v1.47) |
| **Malingsopasitet** | Hvor gjennomsiktig den fargen er (20–100 %), så du kan sammenligne de to rundene (v1.47) |
| **Sporavstand** | **25 / 30 / 35 cm** (verdiene klipperen godtar) |
| **Klipperekkefølge** | **Midten først**, **Kanten først** eller **Bare midten** |
| **Kantrunder** | Hvor mange runder langs kanten |
| **Kantretning** | **Med klokken**, **Mot klokken** eller **Tilfeldig** |
| **Runder langs forbudte soner** | Runder rundt forbudte områder |
| **Unngå hindringer** | **Ingen**, **Bare berøring**, **Smart** eller **Smart (unngå ugress under transport)** |
| **Hindringsregistrering ved kanten** | **Ingen**, **Bare berøring** eller **Smart** |
| **Presis kantfølging** | På/av |
| **Deaktiver utkast utover** | På/av |

**Hver eneste av disse bekreftes på klipperen etter at den er skrevet** — også innstillinger satt til
«av» eller null. Det betyr noe: de pleide å forsvinne stille på veien til
klipperen, så å velge «Kanten først» (eller slå noe av) så ut til å bli lagret, men ble aldri
faktisk brukt. Hvis en skriving ikke bekreftes, sier Toolkit fra i stedet for å påstå at det lyktes.

---

## 🎨 Klippemønster ✅

| Mønster | Hva det gjør |
|---|---|
| **Sikksakk** | Det vanlige frem og tilbake. |
| **Sjakkbrett (kryssklipping)** | Kryssklipping / rutemønster — to kryssende omganger, i kryssvinkelen du har valgt. |
| **Adaptiv sikksakk** | Sikksakk som tilpasser seg formen på sonen. |

Rutemønsteret sendes med nøyaktig den kombinasjonen av innstillinger klipperen trenger for å legge
begge de kryssende omgangene riktig — bekreftet på en ekte maskin. Hvis Sjakkbrett aldri så ut
til å virke for deg før, er dette grunnen.

### Se hva den kryssende runden dekket *(v1.47)*

En kryssklipping klipper samme sone **to ganger, i to retninger**. Begge ble tidligere malt i samme
grønnfarge, så det fantes ingen måte å se om den andre runden hadde gått glipp av en stripe.

Den kryssende runden males nå i **sin egen farge** — oransje som standard — oppå den første.
Der den ikke har nådd ennå, vises det fortsatt som klippet under, så en glipp skiller seg ut mens det
fortsatt er verdt å gjøre noe med den.

Både fargen og **Malingsopasitet** (hvor gjennomsiktig den er) ligger rett ved siden av avkrysningsboksen **Kryssklipping**, her og
i panelet for flere omganger. Det er én innstilling: endre den det ene stedet, så følger det andre. Skru
**Malingsopasitet** ned for å se den første runden gjennom den andre og sammenligne dem.

Begge fargene blir værende på kartet etter klippet — gjennom et fullført klipp, et avbrutt et og en retur
til ladestasjonen. Å starte et nytt klipp fjerner malingen **bare for sonene det klippet faktisk vil klippe**;
alt annet blir stående slik du forlot det. 🗑️-knappen fjerner fortsatt alt for den klipperen.

> **Rettet i v1.47.1:** i v1.47.0 kunne denne fargen dukke opp på et klipp som **ikke** var en kryssklipping —
> kartet malte grønt mens klipperen klippet, og farget så en del av det oransje bak maskinen. Den
> behandlet en vanlig omgangsgrense (fra midten til kantrunder, eller videre til neste
> sone) som starten på en kryssende runde. Kryssfargen brukes nå bare der sonen faktisk er
> satt til kryssklipping. Har du oransje fra dette, forsvinner det av seg selv når du oppdaterer — dekningen
> din påvirkes ikke.

---

## ⧉ Klipp med flere omganger (innhenting) 🧰

For høyt eller gjengrodd gress — klipp de samme sonene flere ganger i én kjøring, og ta ned gresset
gradvis i stedet for å skalpere det. Alle detaljer står på siden **[Oversikt-fanen](Overview-Tab-nb)**.

**Hver omgang har sine egne tre innstillinger:**

| Per omgang | |
|---|---|
| **Klippehøyde** | hvor lavt den omgangen går |
| **Klippehastighet** | saktere klipper bedre i tett gress og er skånsommere mot knivmotoren |
| **Knivhastighet** | Eco / Standard / Power / Turbo for den omgangen |
| **Sporavstand** | hvor langt fra hverandre den omgangen legger linjene sine (25/30/35 cm) — kjør bredere tidlig for å ta unna det meste, tettere på avslutningen |

Så en kjøring med to omganger kan krype gjennom første omgang på Turbo og 4" (ca. 10 cm), og så avslutte raskere og roligere
på 2" (ca. 5 cm). De vanlige innstillingene dine settes tilbake automatisk når kjøringen er ferdig.

**Soner som er større enn én lading, fungerer.** Hvis batteriet går tomt midt i en omgang, kjører klipperen til ladestasjonen,
lader opp og fullfører den omgangen av seg selv (dens Lad opp og gjenoppta-oppførsel) — kjøringen venter,
og neste omgang sendes først når den nåværende omgangen faktisk er ferdig. Oversikt viser
«Flere omganger · Omgang 1/2 på vent» mens den venter. Hvis Lad opp og gjenoppta er av på klipperen,
venter kjøringen i ladestasjonen til du selv gjenopptar den uferdige omgangen.

**Ikke forstyrr-timer fungerer også** *(v2.13)*. Hvis de begynner midt i en kjøring, parkerer klipperen for dem med klippet
uferdig; Toolkit lar den oppgaven være i fred, holder igjen neste omgang til timene er over, og hvis klipperen ikke har
fortsatt av seg selv noen minutter etter at de er over, sender den den ut igjen for å fullføre. Hendelseslogg sier når timene
begynte.

### Kryssklipp en omgang

Still det inn **i selve panelet for flere omganger**, under Kant (omkrets) — kryss av for **Legg til en kryssklippingsomgang
(sjakkbrett)** og velg:

- **Bare siste omgang** — det vanlige valget. Vanlige omganger tar ned gresset; avslutningsomgangen
  kryssklippes på den endelige høyden din.
- **Bare første omgang**
- **Hver omgang**

Kryssvinkelen stilles også inn der. Siden v2.12.0 beholder en kryssklippingsomgang stripevinkelen du
valgte (Optimalisert eller din egen) — kryssvinkelen er i forhold til den første omgangen, slik den offisielle appen
3.0.10 gjør det. Det vanlige mønsteret ditt settes tilbake når kjøringen er ferdig.

**Klippevinkel** lar omgangene uten kryssklipping bruke en fast vinkel selv mens du
kryssklipper, og **Klipp hver omgang i en annen vinkel** sprer omgangene utover *fra* vinkelen din (ikke
fra 0°). Den boksen er utilgjengelig bare når det ikke finnes noe å rotere fra — en Optimalisert vinkel uten
kryssklippingsomgang.

## 🔄 Juster klippevinkelforskyvning — legg aldri de samme stripene to ganger 🧰

Ved siden av **Flere omganger** på Kart-fanen finner du **Juster klippevinkelforskyvning**. Slå den på, så
**forskyver klipperen klippevinkelen litt etter hvert fullførte klipp**, slik at den aldri klipper i samme retning
to ganger på rad — resultatet blir jevnere og hjulspor blir mindre sannsynlige.

Den virker **per sone, akkurat som alle andre klippeinnstillinger**: **velg soner** på kartet for å sette den
bare for de sonene, eller **velg ingenting** for å sette **standarden for alle andre soner**. En sone du
har tilpasset, vinner alltid over standarden.

- **Roter hvert klipp med** — hvor mange grader hvert klipp skal forskyves (**1–179°**). Vinkelen går rundt ved 180°.
- En sone satt til **Optimalisert** roterer fra retningen klipperen selv ville valgt, så selv soner med automatisk
  vinkel varierer.
- **Sjakkbrett**- og **Adaptiv sikksakk**-soner får være i fred — de mønstrene velger sin egen
  retning.
- **Tilbakestill rotasjon** setter hver berørte sone tilbake til den opprinnelige vinkelen; rotasjonen fortsetter så derfra.

Den kjører **i stedet for** en innhenting med Flere omganger, ikke sammen med den. **[Planleggeren](Calendar-and-Scheduling-nb)**
har den samme ideen for gjentatte klipp: **Roter klippevinkelen for hver kjøring** lar deg nå velge rotasjonen
per kjøring (1–179°) i stedet for faste 30°.

## Praktiske oppskrifter

**«Gresset har vokst fra meg.»**
Flere omganger, 3 omganger, høyder som trappes ned (f.eks. høy → middels → den vanlige høyden din), kryss av for
*Klipp hver omgang i en annen vinkel*, Kant = *Bare siste omgang*.

**«Jeg vil ha striper som ikke sliter et mønster inn i plenen.»**
Slå på **Juster klippevinkelforskyvning** på Kart-fanen og velg hvor mange grader hvert klipp skal forskyves; eller for
planlagte klipp, bruk **Roter klippevinkelen for hver kjøring** i **[planleggeren](Calendar-and-Scheduling-nb)**
med rotasjonen du vil ha.

**«Én sone er røff og én er et utstillingsvindu.»**
Velg den røffe sonen → sett høyere klippehøyde, Power-kniv, bredere sporavstand → Lagre → **Valgte soner**.
Velg den andre sonen → sett de vanlige innstillingene dine → Lagre → **Valgte soner**. Begge sonene klippes i én kjøring, hver med
sine egne innstillinger.

**«Den skalperer nær kanten.»**
Prøv å slå av **Presis kantfølging** og færre kantrunder, og sjekk klippehøyden i akkurat den
sonen.

**«Rutemønsteret vises ikke.»**
**Klippemønster** = **Sjakkbrett (kryssklipping)**, og sett en **kryssklippevinkel** som tydelig skiller seg fra hovedklippevinkelen (45–90° forskjell ser best ut).


## Viser forhåndsvisningene et mønster du aldri har valgt?

Klipperen beholder innstillingene sine til noe skriver dem på nytt — så en kryssklipping du satte opp for lenge
siden (i Toolkit eller i den offisielle appen) kan fortsatt være LAGRET på klipperen selv om ingenting
i Toolkit velger den. Siden v1.51.1 viser forhåndsvisningene og mønsterboksen den lagrede
tilstanden ærlig. Slik fjerner du den: fjern markeringen av alle soner, åpne Klippeparametere, velg **Sikksakk**,
**Lagre** — klipperen skrives på nytt, og hver forhåndsvisning blir ren, for godt.
