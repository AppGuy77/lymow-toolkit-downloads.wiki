🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt) · [🇨🇳 简体中文](RTK-and-Link-Heat-Maps-zh) · [🇵🇱 Polski](RTK-and-Link-Heat-Maps-pl) · [🇭🇷 Hrvatski](RTK-and-Link-Heat-Maps-hr) · [🇸🇮 Slovenščina](RTK-and-Link-Heat-Maps-sl) · [🇳🇴 Norsk bokmål](RTK-and-Link-Heat-Maps-nb) · [🇲🇾 Bahasa Melayu](RTK-and-Link-Heat-Maps-ms) · [🇮🇳 தமிழ்](RTK-and-Link-Heat-Maps-ta)

# RTK- og forbindelsesvarmekort

To uafhængige varmeoverlejringer på kortet, hver med sine egne ⚙️-indstillinger. Vis den ene, begge eller
ingen af dem. De findes kun i 🧰 Toolkittet, de bygges op af **hver eneste klipning, du kører**, og de bruger
**ingen ekstra skydata** — dataene strømmer allerede.

De besvarer to forskellige spørgsmål, og at vide, hvilket der er hvilket, sparer en masse gætteri.

## 🛰 Flere RTK-basestationer *(v2.7.1)* 🧰

Kører du **mere end én RTK-basestation** — en ekstra til en fjern del af grunden, eller en basestation, du flytter mellem steder — så blev hvert gemt kort opmålt mod **én bestemt basestation**. Plæneklipperen registrerer ikke hvilken, så en gendannelse af et kort kan efterlade plæneklipperen bundet til den forkerte basestation: den vil så klippe **forskudt med afstanden mellem de to basestationer**, give en fejl om, at basestationen ikke passer, og male varmekortene det forkerte sted.

**Indstillinger → Multiple RTK** løser det:

- Den viser dine **basestationer**. Den, plæneklipperen melder, står der allerede — giv den et **navn**, du kan genkende (serienummerfelterne er brede nok til at læse). Tilføj de andre med serienummer og navn.
- Den lader dig **tildele hvert gemt kort en basestation**. Ethvert kort, du **sikkerhedskopierer fra Toolkittet**, stemples med den basestation, det blev lavet på, så det udfyldes af sig selv; ældre kort sætter du én gang i hånden.
- Ved en **gendannelse**, og ved **hvert skift i en kørsel med flere kort**, **binder Toolkittet kortets basestation, før plæneklipperen klipper**, så dens position og begge varmekort flugter.
- Basestationen skiftes kun **med plæneklipperen på ladestationen** *(v2.8.0)*: en gendannelse væk fra ladestationen
  afvises med en besked, og en kørsel med flere kort sender først plæneklipperen hjem — et skift af basestation ude på plænen
  kunne placere den uden for dens kort.
- **Luftfoto pr. basestation** *(v2.8.0)*. Hver basestation lægger dine kort en smule anderledes på satellitfotoet,
  så hver basestation får sin **egen luftfotojustering for hver luftfotoudbyder**. Hver basestations række
  viser, om den er justeret for udbyderen på skærmen, og **Justér luftfoto** sikkerhedskopierer plæneklipperens nuværende
  kort, indlæser et af den basestations kort (plæneklipperen på ladestationen) og åbner kortet ulåst med et banner: træk
  fotoet på plads, og tryk på **🔒 Lås luftfoto**. Derefter tilbyder den den næste basestation eller at lægge dit sædvanlige kort
  tilbage. Et skift af basestation skifter justeringen af sig selv — også i Flådetilstand, hvor luftfotoet følger den
  valgte plæneklippers basestation, og alle de andre plæneklipperes omrids flyttes, så de passer. En basestation, du ikke har justeret,
  bruger stedets justering; den, du havde før v2.8.0, beholdes for den basestation, plæneklipperen var på.
- Denne side viser hver basestations **fulde serienummer**; hændelsesloggen viser kun de sidste 4 tegn.
- Et kort **uden tildelt basestation** beholder den basestation, plæneklipperen er på nu — intet ændrer sig for en have med kun én basestation, hvor du slet ikke har brug for denne side.

Dette handler kun om, *hvilken* basestation plæneklipperen lytter til. Hvor den basestation *kan nås*, er **Forbindelsesvarmekortet** nedenfor.

## Først: de to ting, der kan gå galt

Din plæneklipper finder sin position med **RTK-GPS**: den modtager satellitsignaler *og* en korrektionsstrøm
fra din **RTK-basestation**, som sendes over en **LoRa-radioforbindelse**. Begge dele skal virke.

| Overlejring | Spørgsmålet den besvarer | Typisk årsag til en dårlig plet |
|---|---|---|
| 🛰 **Præcisionsvarmekort** | *Kan plæneklipperen se himlen godt nok her?* | Træer, bygninger, hegn, signaler der kastes tilbage fra vægge |
| 📡 **Forbindelsesvarmekort** | *Kan plæneklipperen stadig høre basestationen her?* | Afstand, terræn, en mur eller en skråning mellem basestation og plæneklipper |

**En plæneklipper, der vandrer uden for området, har som regel et forbindelsesproblem, ikke et præcisionsproblem.** Når
radioforbindelsen falder ud, holder korrektionerne op med at komme, og positionen driver.

## 🛰 Præcisionsvarmekort

Et farvet gitter, der viser, hvor godt **satellitpositionsfixet (RTK)** er på tværs af din grund —
skarpt / forringet / dårligt.

Brug det til at:

- **Placere din RTK-basestation.** Flyt den, klip, sammenlign. Det er den hurtigste måde at finde et reelt
  bedre sted på i stedet for at gætte.
- **Finde problemhjørner** — det ene bed under træerne, hvor den altid bliver urolig.
- **Beslutte, hvor grænserne skal løsnes eller strammes** (nedenfor).

## 📡 Forbindelsesvarmekort

Hvor sund **radioforbindelsen mellem basestation og plæneklipper** er på hvert sted. Det er det kort, der finder
**døde kommunikationszoner** og de reelle **række- og terrængrænser** for din opsætning.

Er et fjernt hjørne konsekvent rødt her, hjælper ingen GPS-justering — plæneklipperen kan ikke høre
sin basestation dér. Flyt basestationen højere op eller mere centralt, eller acceptér, at det hjørne kræver en anden
tilgang.

## Sådan læser du dem

**Gem i (dage)** *(v2.9.2, Kort ⚙️)*: Forbindelsesvarmekortet og Præcisionsvarmekortet gemmer hver deres seneste 1–365 dage (30, medmindre
du ændrer det); ældre målinger fjernes hver time.

- Begge vægter **nylige omgange tungere**, så en **vedvarende** død zone træder tydeligt frem,
  mens et enkeltstående udsving toner væk. Det er med vilje — det forhindrer én dårlig eftermiddag i
  permanent at plette kortet.
- **Hold musen over et vilkårligt sted** for at aflæse de nøjagtige tal for netop den plet.
- **Vælg dine egne farver** for hvert bånd fra en palet — ingen indtastning af hex-koder.
- De maler kun **dér, hvor plæneklipperen faktisk har kørt**. Tomme områder betyder ingen data endnu, ikke
  gode data.

## 📡 Automatisk udfaldslog 🧰

Hvis din plæneklipper **tilfældigt mister RTK-forbindelsen og går offline** — og så kommer tilbage nogle minutter senere,
nogle gange efter at have vandret uden for området — så fanger denne det for dig.

Toolkittet registrerer **hvert udfald og hver genopretning helt af sig selv**, med:

- et **tidsstempel**
- **stedet**, hvor det skete
- **forbindelsesværdierne** på det tidspunkt

Så et sjældent, tilfældigt udfald bliver fanget, **uden at du skal sidde og stirre på en diagnostikskærm
og vente på det**. Læs den under **Forbindelsesvarmekort ⚙️**.

Det er det absolut mest nyttige at vedhæfte, når du rapporterer et „min plæneklipper går hele tiden offline“-
problem.

## 🛰 RTK-præcisionsgrænser per zone 🧰

Du kan indstille, **hvor præcist GPS-fixet skal være, før Toolkittet sætter plæneklipperen på pause** — og indstille det
**separat for hver zone eller kanal**.

Hvorfor det betyder noget: én global grænse tvinger dig til et umuligt valg, hvis din grund er blandet.
Streng nok til striben langs vejen betyder, at plæneklipperen konstant stopper på den åbne mark;
løs nok til marken betyder ingen reel beskyttelse dér, hvor det gælder.

Så:

- **Løsere** i store, åbne områder, hvor et øjebliks drift er harmløst.
- **Strengere** nær en vej, et brat fald, en dam eller et blomsterbed.
- Hvor zoner **overlapper**, gælder den **strengeste** grænse.
- Der er en **radius omkring ladestationen, hvor kontrollen springes over**, fordi fixet normalt er
  dårligt lige ved ladestationen — uden den friszone ville vagten forhindre plæneklipperen i nogensinde
  at køre ud.

**Sådan sætter du en:** vælg zonerne eller kanalerne på kortet **først**, åbn derefter ⚙️, sæt
værdien, og tryk på **Gem grænse for de valgte**. Gemte poster viser et 📍-mærke, når du holder musen over dem på
kortet. **Ryd tilsidesættelse for de valgte** sætter dem tilbage på den globale grænse. Er intet valgt,
*er* den værdi, du sætter, den globale grænse.

### Indstilling af tallene

Grænsen og radiussen ved ladestationen bruger **▼ ▲-knapper med et felt, du kan skrive i**, ikke en skyder. Hold en
knap nede for at gå hurtigt; trinstørrelsen bliver finere, jo mindre tallet er, så 0,05 m er lige så let at
ramme som 87 m — hvilket en skyder, der spænder over hele intervallet, aldrig kunne, især med en tommelfinger.

**Grænsen går op til 100 m; radius omkring ladestationen går op til 15 m.** En grænse på 100 m lyder absurd for en græsplæne, og for en græsplæne er det det også. Det findes til ladestationer
inde i en garage, en lade eller gemt bag huset, hvor plæneklipperen kan rapportere *ti-tal af meters*
usikkerhed, indtil den bakker ud i det fri. At sætte en grænse så højt er reelt det samme som at sige
„vogt ikke her“ — hvilket er præcis rigtigt et sted, hvor plæneklipperen alligevel navigerer på sit kamera.

> **Har du sat en løs grænse et sted, og den går stadig på pause**, så sørg for, at du er på v1.39 eller
> nyere. Før det fik en meget dårlig måling Toolkittet til at tage det meste af din grund i betragtning på én gang
> og derefter anvende den strengeste grænse, det fandt nogen steder — så den løse grænse, du havde sat for lige netop
> det sted, kunne aldrig slå igennem. Grænsen for det sted, plæneklipperen faktisk befinder sig på nu, vinder.

## 📡 Forbindelsespause (LoRa) per zone 🧰

Samme idé, anvendt på **radioforbindelsen** — og for de fleste er det denne, der er mest nyttig.

Døde LoRa-pletter følger **terrænet**, ikke din græsplæne. Bag et skur, ned ad en skråning, forbi en stenmur:
forbindelsen falder ud dér hver eneste gang, og mange af de steder bliver plæneklipperen ved med at
holde sporet perfekt på sit kamera. At stoppe klipningen dér er ikke sikkerhed, det er bare en
afbrydelse. Men to zoner længere væk, ved siden af en vej, er en tabt forbindelse virkelig en grund til at stoppe.

Så hver zone og kanal beholder din globale adfærd, medmindre du giver den en af to tilsidesættelser:

| Adfærd | Hvad der sker dér |
|---|---|
| *Ingen tilsidesættelse* (standard) | Bruger din globale indstilling for forbindelsesvagten. **Ryd tilsidesættelse for de valgte** sætter et sted tilbage hertil |
| **Kun ved fuldt udfald (ignorer svagt)** | Et reelt udfald sætter stadig på pause; en blot *svag* forbindelse ignoreres **her** |
| **Sæt aldrig på pause her** | Forbindelsesvagten er helt slået fra for det sted |

- Vælg zoner/kanaler på kortet, åbn 📡 **Forbindelsesvarmekort ⚙️**, vælg **Adfærd for de valgte**, og tryk på
  **Gem adfærd for de valgte**. Gemte steder viser et 📡-mærke, når du holder musen over dem.
- Hvor plæneklipperen kan befinde sig i mere end én på samme tid, gælder det **strengeste** valg — en
  undtagelse tilsidesætter aldrig en strengere nabo.
- En per-zone-indstilling kan kun nogensinde være *løsere* end din globale, aldrig strengere.
- **Spring over nær ladestationen** virker også her, af samme grund som ved præcisionsvagten: en ladestation i en
  bygning er en permanent død plet, og at sætte på pause dér strander plæneklipperen på det ene sted, den er
  nødt til at kunne køre ud fra.

> **Start småt.** Undtag den specifikke døde plet, du har bekræftet på forbindelsesvarmekortet — ikke en
> hel halvdel af grunden. Vagten findes, fordi en plæneklipper, der mister korrektionerne, kan drive uden for
> området, og hver undtagelse er et sted, hvor det ikke kan ske.

Vagterne, der handler på alt dette — at sætte klipningen på pause og genoptage den — er beskrevet på siden
**[Sikkerhedsvagter og automatisk genopretning](Safety-Guards-and-Auto-Recovery-da)**.

## En praktisk arbejdsgang

1. **Klip normalt i en uge eller to.** Lad begge varmekort fylde sig op.
2. **Kig på forbindelsesvarmekortet først.** Ethvert konsekvent dårligt område er et problem med basestationens placering eller
   terrænet — ret det, før du justerer noget som helst andet.
3. **Kig derefter på præcisionsvarmekortet.** Vedvarende dårlige pletter under træer eller op ad huset er
   fysik; planlæg uden om dem.
4. **Sæt præcisionsgrænser per zone** — strenge, hvor en fejl er dyr, løse, hvor den ikke er.
5. **Undtag de bekræftede døde LoRa-pletter** — dem, forbindelsesvarmekortet viser røde hver gang, og hvor du
   ved, at plæneklipperen kører fint videre. Brug *Kun ved fuldt udfald (ignorer svagt)* først; grib kun til *Sæt aldrig på pause her*
   dér, hvor selv et fuldt udfald ikke giver problemer.
6. **Slå værnene til** i hvert varmekorts ⚙️-vindue, så plæneklipperen faktisk holder pause i stedet for at klippe i
   blinde. Hvert værn virker af sig selv — intet i Indstillinger behøver at være slået til, og vinduet viser live,
   hvad værnet ser og ville gøre.
7. **Tjek udfaldsloggen** efter enhver „den gik offline igen“-hændelse.

## Relateret

- Livetal og RTK-optageren: **[Avancerede data](Advanced-Data-Tab-da)**
- Hvad der sætter klipningen på pause og genoptager den: **[Sikkerhedsvagter](Safety-Guards-and-Auto-Recovery-da)**


## 🛰 Float- og intet-fix-områder *(v1.46)*

To ekstra farver ved siden af de tre præcisionsfarver, som slås til sammen med **Vis Float-/intet-fix-områder**.
De besvarer et andet spørgsmål end præcisionsfarverne: ikke *hvor stramt var fixet*, men
*var der overhovedet et brugbart fix*.

- **Float-fix** — plæneklipperen opnåede kun et delvist fix dér, cirka 40 cm i stedet for centimeter.
  Som regel træer, en mur eller et tag, der skærer ned på dens udsyn til himlen.
- **Intet fix** — ingen RTK-løsning: enten slet intet fra satellitterne eller kun almindelig GPS,
  præcis på meter — lige så ubrugelig til at klippe til en grænse.

**Intet-fix-steder blev aldrig registreret før v1.46.** De har ingen præcisionsmåling at gemme, så
kortet smed dem simpelthen væk — hvilket betød, at det, der var allermest værd at se, var det, der manglede. De
registreres nu, og de påvirker **ikke** gennemsnits- og værst-tænkelige-præcisionstallene, der vises i
varmekortets indstillinger, fordi de aldrig har målt præcision.

De to farver males **oven på** præcisionsfarverne, så en intet-fix-plet aldrig gemmer sig under
en af dem. De virker også alene: slå præcisionsvarmekortet fra, og lad disse være slået til, så vises kun Float-
og intet-fix-områderne.
