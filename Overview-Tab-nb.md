🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt) · [🇨🇳 简体中文](Overview-Tab-zh) · [🇵🇱 Polski](Overview-Tab-pl) · [🇭🇷 Hrvatski](Overview-Tab-hr) · [🇸🇮 Slovenščina](Overview-Tab-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Overview-Tab-ms) · [🇮🇳 தமிழ்](Overview-Tab-ta)

# 📊 Oversikt-fanen

Hovedskjermen din: direktestatus, kartet og kontrollene som faktisk flytter klipperen.

> **To merker som brukes i hele denne wikien**
> ✅ **Også i den offisielle appen** — det endrer en ekte innstilling på klipperen eller kontoen din, så
> den offisielle Lymow-appen ser det også.
> 🧰 **Bare i Toolkit** — den offisielle appen kan ikke gjøre dette. Det virker fortsatt på den ekte klipperen din, men
> bare mens Toolkit kjører.

## Ordne siden 🧩 🧰 *(v2.9)*

**🔒 Oppsett**, helt til høyre i fanelinjen, låser opp Oversikt (og, på sin egen fane, Fjernstyring) slik at du kan
ordne den. Hver gang siden lastes, starter den låst, så ingenting flyttes ved et uhell, og når du forlater siden, låses den igjen.

- Dra en seksjon i håndtaket **⠿**. Markøren viser hvor den havner:
  - en **blå linje over raden** — *Ny rad*: den får en egen rad der;
  - en **oransje linje på en seksjon** — *Samme kolonne*: den stables i den seksjonens kolonne, over eller under den;
  - en **oransje ramme** med en linje på én side — *Ved siden av*: en ny kolonne ved siden av den, på den siden (opptil tre
    kolonner i en rad).
- Dra **kanten mellom to kolonner** for å stille bredden deres, og en seksjons **nederste kant** for å stille høyden
  (dobbeltklikk på den kanten for å angre).
- **Elementene i statuslinjen** *(v2.9.2)*: mens siden er låst opp, viser kartets statuslinje hvert element som en brikke — trykk på en for å
  vise (✓) eller skjule (+) den: GPS / RTK, Batteri, WiFi, 4G, Status, Klippefremdrift, Posisjon, Siste fullførte klipp. Fjernstyring
  har sitt eget valg for kameravisningene sine; en telefon og en datamaskin har hver sitt.
- Oppsettet lagres i Toolkit, så alle nettlesere viser den samme siden. En telefon viser én kolonne, i samme
  rekkefølge; snudd på siden bruker den hele bredden.
- **Tilbakestill oppsett** (vises mens siden er låst opp) setter siden tilbake slik den var fra start.

**På en telefon** *(v2.9.2)*, stående eller liggende, ligger toppfeltet og fanene i **☰**-menyen øverst til høyre
— klippervelgeren og tilkoblingen dens, fanene, 🔒 Oppsett, hjelp- og kontoknappene og lenken for dette nettverket
— slik at siden starter øverst.

## Statuslinje 🧰

En kompakt linje øverst, som også ligger over kameraet i fullskjerm og over kartet:

- **RTK-presisjonsnål** — grønn = Fast (presisjon på centimeternivå), oransje = Float (omtrentlig),
  rød = ingen fix — med direkteverdien, f.eks. ±0,02 m. Fargen er Toolkits vurdering ut fra to
  avlesninger, klipperens posisjoneringsflagg og RTK-mottakerens egen ferske status; når de
  er uenige, sier nålens hovertekst hvilken som avgjorde.
- **Batteri**-måler og prosent.
- **Status**-ord — Klipper, Pauset, Kjører til ladestasjonen, Lader, Feil og så videre.
- **WiFi**- og **4G**-ikoner — hvilken forbindelse klipperen faktisk bruker.

- **Fremdrift i %** for det pågående klippet.
- **📡 forbindelsesrate** — biter per sekund i sanntid på RTK-radioforbindelsen.

## Dashbord 🧰

Flisene **over kartet** viser de samme tingene i sin helhet: **Batteri**, **Status**, **GPS / RTK**,
**WiFi / 4G** (WiFi-linjen først, 4G under), **Posisjon**, **Klippefremdrift** og **Siste fullførte
klipp**. Tre knapper sitter ved siden av Dashbord-overskriften: det runde 💡 **lyset** — det samme som på
kameraet (tent = på, mørkt = av, stiplet = klipperen har ikke rapportert lyset sitt ennå); trykk på det for å slå
lyset av eller på, og se **[Fjernstyring-fanen](Remote-Tab-nb)** for hvordan Toolkit bekrefter det med klipperen —
📷 **kameraet**, som åpner denne klipperens eget direktekamera-vindu (også i Flåtemodus: bare denne klipperen, aldri
rutenettet), og 🎯 **sentrer**, som flytter kartet til denne klipperen. I Flåtemodus har hver rad sine egne tre.

- **▾ / ▸ utvider eller slår sammen** dashbordet. Utvidet viser alle flisene; sammenslått viser bare
  flisene du har beholdt, som én kompakt stripe med et antall — eller bare tittellinjen når ingen er beholdt.
- **Trykk på en flis for å beholde den.** Mens dashbordet er utvidet, beholder et trykk en flis for den sammenslåtte visningen og gir den en
  grønn ramme; trykk igjen for å fjerne den. Ingen avkrysningsbokser. Batteri, Status og GPS / RTK er beholdt
  fra start; fjerner du alle, kommer ingenting tilbake av seg selv.
- **Hva som huskes hvor.** Åpen eller lukket er et visningsvalg, så det lagres på denne enheten —
  åpent på en datamaskin, sammenslått på en telefon til du bestemmer noe annet. De beholdte flisene lagres for
  den klipperen på serveren, så alle nettlesere og telefoner viser den samme stripen.
- **I Flåtemodus** er dashbordet et tre: én rad per klipper, hver med sin egen ▾ / ▸, rammefarge,
  💡 lys og fliser. Dashbord-knappen slår sammen hele treet til én linje (hvor mange
  klippere); knappen på en rad slår sammen den klipperen til de beholdte flisene.
- **Flisene fyller bredden** *(v2.9)*, og en flis med mer å vise får mer plass.
- **Minimal** *(v2.9)*, bryteren i dashbordets overskrift, viser bare tittel og verdi for hver flis, på én linje der
  de får plass; detaljene i en flis står i hoverteksten. Telefoner starter i Minimal, og en telefon og en datamaskin har hvert sitt valg.

Hvis forbindelsen til Lymow-skyen ikke er i orden, sier toppfeltet det ærlig —
«kobler til igjen…», eller «en annen app bruker denne kontoen» når noe annet har tatt den
ene forbindelsen kontoen din har lov til (se **[Feilsøking](Troubleshooting-nb)**).

## Kartet 🧰

Dine ekte RTK-soner, tegnet over satellitt- eller veikartbilder.

- **Satellitt** og **Veikart** slås av og på hver for seg. Slå **begge av** for å skjule
  bakgrunnen helt og bare vise sonene dine — helt frakoblet, og mye ryddigere på en treg
  forbindelse. Det samme valget gjelder minikartet i kameravisningene.
- **🔓 Lås opp flyfoto** / **🔒 Lås flyfoto** — satellittbilder ligger vanligvis noen fot (omtrent én meter) feil. Lås opp,
  **dra bildet** til det passer med de ekte sonene dine, og lås det igjen. **Sonene dine
  flyttes aldri — bare bakgrunnsbildet gjør det**. Justeringen er **én innstilling per sted og
  bildeleverandør**: alle klippere i den hagen, alle nettlesere, kameraenes minikart og telefonlenken bruker
  den samme (en klipper som ikke er knyttet til et sted, deler én justering for hele kontoen). Med
  **to eller flere RTK-baser** får hver base sin egen justering *(v2.8.0)* — se
  **[Flere RTK-baser](RTK-and-Link-Heat-Maps-nb)**; etiketten ved siden av låsen sier da hvilken base den er
  justert for.
- Klipperen, ladestasjonen og RTK-basen tegnes i **ekte størrelse** (klipperen er 22 tommer (ca. 56 cm)
  bred) og beholder riktig størrelse når du zoomer. Klipperen glir jevnt mellom GPS-oppdateringene
  i stedet for å hoppe.
- **📷 Kameraikonet** (øverst til høyre) åpner direktebildet uten at du forlater kartet. Kameraet er ikke
  lenger bare til visning: **Start klipp / Pause / Gjenoppta**, **Til ladestasjon** (som blir **⚠ Fjern feil** ved en feil) og
  **Avbryt oppgave** sitter rett på bildet, så du kan handle ut fra det du ser — fjerne en feil, kjøre hjem,
  avbryte — uten å lukke kameraet. Et banner sier fra hvis klipperen har stoppet på en feil. En
  **Hold kameraet på**-bryter (i vinduet og i fullskjermvisningen) holder direktebildet i gang når du
  klikker i et annet vindu eller minimerer, i stedet for å stoppe for å spare data — den gjelder bare dette
  kameraet, aldri fjernstyringen, og på 4G fortsetter den å bruke mobildata mens vinduet er skjult.
- **🎯 Sentrer på klipperen** (rett under kameraikonet) flytter kartet til klipperen og zoomer inn
  på den — for når du har panorert bort for å se hele eiendommen, eller du har zoomet inn på en sone
  og ikke finner maskinen. I Flåtemodus, med flere klippere på det ene kartet, åpner den en velger
  så du kan velge hvilken klipper du vil sentrere på; en klipper som ikke har rapportert en direkteposisjon ennå, vises
  men er grået ut. Den flytter bare kartet: klipperen røres ikke, og overleggene og
  flyfotojusteringen din blir som de var. Den zoomer bare **inn**, så et trykk mens du allerede er
  nær, sentrerer på nytt uten å rykke deg ut igjen, og den fortsetter ikke å følge etterpå.

### Kartinnstillinger kan felles sammen

Alle kartkontrollene ligger i én **Kartinnstillinger**-boks over kartet — bakgrunnen og
flyfotoet (Satellitt, Veikart, leverandør, flyfotolås, ekstra kart, last inn på nytt) og overleggene
(Klippet, Presisjonsvarmekart, Varmekart for forbindelsen, Friskhet, Plott ved feil). Den felles sammen til tittellinjen med ▸
ved siden av navnet. Å felle sammen skjuler kontrollene, ikke malingen: et overlegg du har slått på, blir værende på
kartet. *(v2.9.2)* Åpen eller lukket lagres for alle telefoner eller alle datamaskiner, så alle telefonene dine viser det samme; lukket på en
telefon fra start. I fullskjerm fyller kartet skjermen, og disse bryterne sitter under statuslinjen.

### Kartoverlegg

### Klippervelgeren

Nedtrekkslisten øverst velger hvilken klipper Toolkit styrer — alle faner følger den. Ordet
etter navnet er om den klipperen kan nås. Siden **v1.48.2** sjekkes det på nytt mens du bruker
Toolkit, og mens du er tilkoblet, kommer det fra data som faktisk kommer inn fra den klipperen; før
det ble det lest én gang ved oppstart og aldri igjen, så en klipper som sov akkurat da, kunne
stå som **(frakoblet)** så lenge Toolkit kjørte, med direktedataene sine på skjermen. Hvis tilstanden
ikke kan bekreftes, vises navnet alene i stedet for et ord man ikke kan stå inne for.

En rad med brytere styrer hva som males oppå. Hver av dem husker om du lot den være på.

| Overlegg | Hva det viser |
|---|---|
| **Klippet** | Området som faktisk er klippet, slik klipperen selv rapporterer det — med uklippede flekker |
| **🛰 Presisjonsvarmekart** | Hvor god GPS/RTK-fixen er over hele eiendommen din |
| **📡 Varmekart for forbindelsen** | Hvor god radioforbindelsen mellom RTK-basen ↔ klipperen er på hvert sted |
| **Friskhet** | Hver sone farget etter hvor lenge siden den sist ble klippet helt |
| **📍 Plott ved feil** | Setter en markør der en klipper fikk en feilkode du har valgt — over hele flåten |

**Presisjonsvarmekart** og **Varmekart for forbindelsen** har sin egen side:
**[RTK- og forbindelsesvarmekart](RTK-and-Link-Heat-Maps-nb)**. **Friskhet** er beskrevet i
**[Kalender og planlegging](Calendar-and-Scheduling-nb)**.

### Klippet-overlegget i detalj

Det er dette som viser deg **striper som er gått glipp av, og overlapp**.

- Det maler **bakken klipperen rapporterer at den har klippet** — ikke en gjetning, og ikke et tynt spor av
  enkeltpunkter. Det bruker klipperens egen beskrivelse av det klippede området, det samme som
  Lymow-appen tegner, og det inkluderer de **uklippede flekkene som er igjen inne i en sone**, som synes gjennom
  så du ser nøyaktig hva som ble gått glipp av.
- Det **holder følge mens klippet fortsatt pågår**, så du kan se plenen fylles ut i stedet for å
  vente til klippet er ferdig.
- Bare der klipperen virkelig klipper (inne i sonene dine), **blått** der den kjører gjennom en
  kanal, og **aldri** inne i forbudte områder eller over åpen mark.
- **Malingen viser bare det klipperen din rapporterte at den klippet.** Fram til v1.48.1 ble en sone fylt ut
  helt i det øyeblikket klipperen sa at den var ferdig med den — noe som dekket bakke klipperen aldri nådde:
  rundt hindringer, striper den hoppet over, hjørner den ikke kom inn i. Siden **v1.48.2** er denne
  utfyllingen av hele sonen borte, så en ferdig sone kan vise ekte hull. Det er med vilje: et hull på
  kartet er et hull i plenen. Det gjelder både vanlige klipp og klipp med kryssklipping.
- Det viser **den pågående klippeøkten**, og overlever pauser og opplading midt i klippet.
- **Siden v1.47 tømmer et nytt klipp malingen bare for sonene det klippet faktisk skal klippe** —
  enten det kom fra Toolkit, den offisielle appen eller en tidsplan. Klipp forhagen, og baksiden
  blir nøyaktig som du forlot den. Før v1.47 tømte ethvert klipp hele kartet for den klipperen.
- **Kryssklippingens kryssende runde males i sin egen farge** (oransje som standard), oppå den
  første runden, så en stripe den ikke har nådd ennå, fortsatt vises som klippet under og skiller seg ut.
  Fargen og gjennomsiktigheten stilles ved siden av avkrysningsboksen **Kryssklipping** — se
  [Klippeinnstillinger](Cutting-Settings-Explained-nb). Begge fargene blir værende på kartet etter klippet,
  også etter en avbrytelse og retur til ladestasjonen.
- **Fargeruten** ved siden av bryteren er den levende firkanten som viser malingsfargen du har valgt;
  klikk på den for å endre den. Valget ditt lagres på tvers av nettlesere.
- **🗑️-knappen** sletter malingen for hånd. Slettingen er **permanent** — den kommer ikke
  tilbake senere, og den overlever omstarter — til du klipper igjen.
- Å slå bryteren **av skjuler bare** malingen. Registreringen fortsetter i bakgrunnen.
- Lagres **per klipper**, og overlever panorering, zooming, ny tilkobling, omstart av appen og bytte av
  klipper.

**Klipp startet fra den offisielle Lymow-appen.** Når et klipp startes fra den offisielle appen — eller av en
tidsplan satt opp i den — forteller klipperen aldri Toolkit hvilke soner klippet skal dekke; den
rapporterer bare soner etter hvert som den blir ferdig med dem. Klipp startet fra Toolkit påvirkes ikke. I praksis: hvis et
klipp startet fra appen avbrytes underveis, kan ikke Toolkit vite hvilken sone den delvise malingen hører
til, så den tømmes når neste klipp starter i stedet for å beholdes. Soner som blir ferdige, registreres
riktig uansett.

### Plott ved feil i detalj 🧰

Bryteren **📍 Plott ved feil** setter en farget **markør du kan trykke på, på kartet nøyaktig der en klipper
fikk en feil** — så du kan gå rett til problemstedet på plenen i stedet for å gjette hvor en
feil oppsto.

- Åpne **⚙️** for den og velg **feil- eller advarselskodene** du bryr deg om (for eksempel *E#44 — Støtfanger
  blokkert*). Listen er den samme feilkatalogen som klipperen rapporterer, så den kommer aldri i utakt. Trykk **＋** for å legge til
  en kode, **✕** for å fjerne en, og deretter **Lagre**.
- Kodene og markørfargen er **globale — de gjelder for alle klippere**. Dette er Flåtemodus: hver
  klippers feil vises på det ene felles kartet, **direkte**, og hver nål er **merket med klipperen** som
  utløste den (hold pekeren over en nål, eller trykk på den, for å se hvilken) så overlappende nåler aldri er tvetydige.
- Hver feil festes **der klipperen var** da den skjedde — samme posisjon som kartikonet *(v2.9)*. Når
  det øyeblikket ikke hadde noen posisjon, bruker nålen klipperens **sist kjente posisjon** og merkes **omtrentlig**
  (en stiplet ramme og en `~` i etiketten). Den finner aldri på en posisjon.
- **Hver forekomst plottes** *(v2.9)*. Samme kode på samme sted samles i én nål (**E16 ×3**, hver gang i
  hurtigvinduet); et annet sted får sin egen nål.
- Feil plottes fra det øyeblikket du **slår på overlegget**; eldre feil plottes ikke i ettertid. Nålene
  **blir værende gjennom innlasting på nytt og omstarter**, også for klippere som ikke er tilkoblet.
- I Flåtemodus med to eller flere RTK-baser flytter nålene seg sammen med sonene til klipperen sin. Et kart uten GPS-posisjon sier hvorfor
  det ikke kan plotte, og en feilstrøm som svikter, sier fra om det.
- Én **markørfarge** for alle feil, stilt i ⚙️ som de andre kartfargene, og lagret på tvers av
  nettlesere. Trykk på en markør for å se klipperen, koden, tidspunktet og den nøyaktige posisjonen.

### Kartet husker hvor du forlot det *(v1.47)*

Panorering og zoom lagres **per klipper**, så når du åpner Toolkit, kommer du tilbake dit du var
i stedet for å bli kastet ut til hele hagen. **🔄️-knappen**, rett under
fullskjermknappen, tilbakestiller visningen til hele hagen igjen.

### Forhåndsvisning av klippevinkel ✔️

Når du velger flere soner samtidig, tegner forhåndsvisningene av klippevinkel og kryssklipping **hver
sones egen vinkel** i stedet for å tvinge én felles vinkel på alle — så en forhåndsvisning av sjakkbrettmønster
over flere soner faktisk er nøyaktig.

### Velge soner som skal klippes ✅

Trykk på soner på kartet for å velge dem.

- **Ingen kunstige begrensninger.** Toolkit lar deg velge og klippe **hvilken som helst** sone — også soner
  på tvers av mer enn ett kart, og soner du nettopp har slått sammen i den offisielle appen som ikke har
  fått navn ennå. Den gråer ikke ut eller blokkerer soner som «utilgjengelige». En sone kan klippes når
  **klipperen** har den aktivert, som er den samme regelen den offisielle appen bruker. Hvis klipperen
  virkelig ikke kommer seg et sted, rapporterer *den* «Sonen kan ikke nås» — den avgjørelsen tilhører
  Lymow-fastvaren, ikke Toolkit.
- **Gi en sone nytt navn — uten Bluetooth.** Velg én sone og trykk **Gi sonen nytt navn**. Det nye navnet
  sendes til klipperen via skyen (samme kanal som den offisielle appen bruker), og Toolkit
  **leser kartet tilbake** for å bekrefte at det ble brukt før det sier ferdig. Praktisk for å gi navn til en nylig
  sammenslått sone. Det nye navnet vises også i den offisielle appen.

Mer: **[Kart, soner og sikkerhetskopier](Maps-Zones-and-Backups-nb)**.

## Flytende kontrollinje 🧰 — denne flytter den ekte klipperen

Tre store knapper festet nederst på skjermen, så de blir der de er mens du ruller:

- **Start klipp / Pause / Gjenoppta** — én knapp som følger klipperens tilstand. Hvis et klipp **ble brutt
  underveis** — den kjørte hjem for å lade, eller dens egen retur ved feil tok den hjem — står det
  **Gjenoppta**, ikke Start klipp, fordi oppgaven ikke er ferdig. (Start klipp der ville begynne et
  helt nytt klipp og kaste resten av klippingen.) Mens klipperen **kjører til ladestasjonen**,
  er det eneste valget **Pause**.
- **🏠 Til ladestasjon** — sender den hjem og tilbyr *Til ladestasjon — lad opp og gjenoppta* eller *Til ladestasjon og avbryt — kjør hjem, gi opp klippet*. Den
  blir automatisk **⚠ Fjern feil** når klipperen har en feil, så du kan fjerne den
  fra samme sted.
- **Avbryt oppgave** — stopper klippet der det er, uten å kjøre til ladestasjonen. Den er fortsatt tilgjengelig for et
  uferdig klipp som står i ladestasjonen, så du kan kaste det i stedet for å gjenoppta det.

Et uferdig klipp vises også som **Klipp på vent** med hvor langt det kom, i stedet for resultatet av forrige
klipp.

**Varsler på denne siden gjelder bare feil** — feil og advarsler fra klipperen, og Toolkits
forsøk på å fjerne dem og fortsette. Rutinehendelser (klipp startet, i ladestasjonen, innstillinger skrevet) går
til **[Hendelseslogg](Advanced-Data-Tab-nb)** uten å avbryte deg.

Hver handling som betyr noe (Start, Avbryt, Til ladestasjon) ber om en rask bekreftelse først, og
bekreftelsene vises **midt på skjermen** så de ikke kan gjemme seg bak noe.

## Klipperinnstillinger — ved siden av kartet ✂️

De fire innstillingene hvert klipp gjøres med, sitter i sin egen kolonne **til høyre for kartet** på en
bred skjerm (under det på en telefon): **Klippehøyde**, **Knivhastighet** (Eco / Standard / Power / Turbo
som fire knapper), **Klippehastighet** og **Sporavstand**. **Lagre** spør **Valgte soner** eller **Alle soner**
når soner er valgt; uten noe valgt lagres det til alle soner *(v2.10.3)*. Den leser verdiene tilbake fra
klipperen før den sier at de ble tatt i bruk. Mens **Tabell**-visningen av Klippeinnstillinger vises *(v2.14.5)*, er denne kolonnen
skjult — de fire innstillingene er tabellens første kolonner — og kartet og tabellen bruker hele bredden; under
et klipp blir bare **Bare dette klippet** værende. Den kommer tilbake når du bytter til Skjema eller lukker panelet.

### Bare dette klippet *(v2.13.1)* ✅

Mens et klipp pågår, ligger et **Bare dette klippet**-panel øverst i Klipperinnstillinger: **Klippehøyde**, **Knivhastighet**
og **Klippehastighet** for klippet som kjører — hver sone i det — uten å røre de lagrede soneinnstillingene dine. Det er
den offisielle appens innstillinger for «oppgave pågår». Trykk **Bruk på dette klippet**: hvis klipperen klipper, **setter
Toolkit den på pause, gjør endringen og gjenopptar**; hvis den allerede er pauset, tas endringen i bruk og den **forblir pauset** til
du gjenopptar når du er klar. Panelet sier om klipperen **godtok eller avviste** endringen — klipperen bestemmer,
Toolkit sier aldri bare «sendt». En klipper som har stoppet på en feil, må få feilen fjernet først.

## Klippeinnstillinger ✂️

Boksen **Klipping og planlegging** — under kartet på en bred skjerm, etter Klipperinnstillinger på en telefon —
inneholder knappen **Klippeparametere**, **Planlegg et klipp**, **Flere omganger (innhenting)** og **Juster klippevinkelforskyvning**. Klippeparametere åpner alt annet om *hvordan* den klipper, i fire grupper som felles
ut eller sammen med ▸ ved siden av navnet — **Klippemønster** (mønster, vinkel,
klipperekkefølge, direkte forhåndsvisning av stripene), **Hindringer**, **Kant** (kantrunder og retning) og
**Kanalinnstillinger**. Hver gruppe husker om du lot den stå åpen, på denne enheten. Én
**Lagre**-knapp beholder det du endret, og klipperen bruker det fra neste klipp.

**Skjema eller Tabell** *(v2.13)*: bryteren øverst i Klippeinnstillinger. **Skjema** er panelet beskrevet ovenfor.
**Tabell** viser hver sone som en rad og hver klippeinnstilling som en kolonne, med en **Alle soner**-rad øverst, så
du kan sammenligne soner og endre flere samtidig — trykk Lagre, og hver endret celle går til sin sone, en endring i
Alle soner-raden til alle soner. En sones egen verdi er merket grønt, en ulagret celle oransje (et antall ved siden av
bryteren sier hvor mange), og kryssklippevinkelen vises bare på en Sjakkbrett-rad. Trykk på navnet til en kolonne (på en telefon, navnet til en
innstilling) for å **sortere** sonene etter den, og trykk igjen for å snu rekkefølgen *(v2.14.5)*; eller dra en sone i håndtaket **⇅** for å
plassere den der du vil. Rekkefølgen huskes for alle nettlesere og telefoner og endrer ikke rekkefølgen klipperen
klipper i. Hold pekeren over eller trykk på navnet til en sone for å se **klippelinjene** dens i vinkelen tabellen viser; mens du endrer
Stripevinkel, Mønster eller Kryssklippevinkel, står bildet ved siden av boksen og følger det du skriver — på en telefon, over
tastaturet *(v2.14.5)*. På en telefon snus rutenettet på siden med innstillingsnavnene festet; i Flåtemodus får hver
klipper sin egen tabell. Valget huskes.

Det er én regel som avgjør om en innstilling lagres til bestemte soner eller til alt, og
den er verdt å forstå før du endrer noe:

👉 **[Klippeinnstillinger forklart](Cutting-Settings-Explained-nb)**

## Klipp i flere omganger (innhenting) ⧉ 🧰

For høyt eller gjengrodd gress: klipp de valgte sonene **flere ganger i én kjøring**, hver omgang med
sin **egen klippehøyde**, så du tar ned gresset gradvis i stedet for å snauklippe det.

- Slå på **⧉ Flere omganger (innhenting)** under kartkontrollene.
- Dra **Antall omganger** (1–9) — like mange klippehøydelinjer vises, én per omgang.
- Huk eventuelt av **Klipp hver omgang i en annen vinkel** for en renere, kryssmønstret finish.
- **Kant (omkrets)** styrer når kanten klippes: **Hver omgang (anbefalt)** (standard),
  **Bare første omgang** eller **Bare siste omgang**.
- Hver omgang kan også ha sin egen **sporavstand**, **klippehastighet**, **knivhastighet** og
  sitt eget **mønster** — ikke bare høyde. Hver omgang settes opp på klipperen og bekreftes før den begynner å
  klippe, og hvis en omgang ikke kan settes opp, **stopper kjøringen og sier hvilken innstilling som feilet**
  i stedet for å klippe den med innstillingene fra forrige omgang.
- Trykk **Start klipp**. Det kjører **på datamaskinen din** — du kan lukke siden. Fremdriftskortet viser **Omgang X/N** og samlet prosent.
- **Den kjører ikke hjem mellom omgangene.** Klipperen kjører normalt tilbake til ladestasjonen i det øyeblikket et klipp
  er ferdig; mellom omgangene klipper den turen ingenting, så Toolkit starter neste omgang der
  klipperen står. Hvis batteriet virkelig er lavt, får den kjøre og lade som vanlig.
- Den lagrede klippehøyden og vinkelen din **settes tilbake automatisk** når kjøringen er ferdig eller
  avbrytes.
- **Ikke forstyrr-timer** *(v2.13)*: hvis de begynner midt i en kjøring, får klipperens egen oppgave være i fred (klipperen parkerer
  i disse timene), neste omgang venter til de er over, og hvis klipperen ikke har fortsatt av seg selv noen minutter
  etter at de er over, sender Toolkit den ut igjen for å fullføre. Hendelsesloggen sier når timene begynte.

## Bruk flere kart 🧩 🧰

Legg sonene fra et annet lagret kart over det gjeldende, trykk på soner på **begge** kartene i
den rekkefølgen du vil, og klipp alle i én kjøring. Begge kartene må bruke samme ladestasjon og RTK-base så
de passer sammen. Den offisielle appen kan ikke klippe på tvers av kart i det hele tatt.
Se **[Kart, soner og sikkerhetskopier](Maps-Zones-and-Backups-nb)**.

## Sikkerhet med flere klippere 🔒 🧰

Hvis du har mer enn én klipper, holdes kartet til hver klipper adskilt. Når du bytter klipper, vises
**«Laster denne klipperens gjeldende kart…»** til den klipperens eget direktekart har kommet, så en
kommando aldri kan sendes mot en annen klippers kart — noe som kunne få en robot til å miste
posisjonen sin.

## Fullføring, historikk og varsler 🧰

- **Nøyaktig fullføring.** Når et klipp avsluttes, leser Toolkit klipperens **egen sluttrapport
  for oppgaven** — så du får den nøyaktige fullføringsprosenten og om den ble **Fullført** eller
  **Avbrutt**, ikke et anslag. Hvert ferdig klipp (prosent, areal, kjøretid) lagres i
  historikken din.
- **Varsler** i det øyeblikket klipperen begynner å klippe, tar pause, gjenopptar, kjører tilbake til
  ladestasjonen eller begynner å lade — pluss klipperens egne varsler, som regn oppdaget → kjører til
  ladestasjonen, ladeproblemer og ny fastvare tilgjengelig.

## Direktediagnostikk 🧰

Under kartet: **motor- og knivstatus** (overoppheting, blokkering/motstand, overstrøm, fast,
løftet/vippet) på vanlig norsk, pluss avlesninger for **RTK/GPS** og **nettverk/mobil**. Hele settet
finnes i **[Avanserte data](Advanced-Data-Tab-nb)**.
