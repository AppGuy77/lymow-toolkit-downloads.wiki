🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt) · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · [🇵🇱 Polski](Safety-Guards-and-Auto-Recovery-pl) · [🇭🇷 Hrvatski](Safety-Guards-and-Auto-Recovery-hr) · [🇸🇮 Slovenščina](Safety-Guards-and-Auto-Recovery-sl) · [🇳🇴 Norsk bokmål](Safety-Guards-and-Auto-Recovery-nb) · [🇲🇾 Bahasa Melayu](Safety-Guards-and-Auto-Recovery-ms) · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Veiligheidsbewakingen en automatisch herstel

🧰 **Alleen in de Toolkit.** Dit draait op de achtergrond, houdt zowel de **status** van de maaier als zijn
**fout- en waarschuwingscodes** in de gaten en grijpt automatisch in — de maaibeurt pauzeren als de
omstandigheden slecht worden, en storingen wissen en hervatten als het de alledaagse valse alarmen zijn.

Je stelt het allemaal in onder **[Instellingen](Settings-Tab-nl)**. Elke optie heeft een **?**-hover die hem
in gewone taal uitlegt, en elk onderdeel kan onafhankelijk aan of uit worden gezet. Met meer dan één maaier
geeft **Dezelfde instellingen voor alle maaiers** bovenaan Waarschuwingen & fouten *(v2.8.1)* elke maaier één set van
deze instellingen; staat het uit, dan kies je in een lijst de maaiers die je wijzigt, en bij elke keer opslaan worden ze genoemd.

> ### ⚠️ Lees dit voordat je erop vertrouwt
> - **Het werkt alleen zolang de Toolkit draait.** Daarom is de altijd-aan achtergrondservice
>   zo belangrijk. Toolkit uit = geen bewakingen.
> - **Het is geen vervanging voor toezicht.** Niets hier maakt de maaier veilig genoeg om
>   achter te laten bij mensen, huisdieren of handen. Zie **[Veiligheid en disclaimer](Safety-and-Disclaimer-nl)**.
> - **De eigen firmware van de maaier heeft nog altijd het laatste woord.** Hij weigert te rijden zolang een echt
>   gevaar — zoals opgetild of gekanteld zijn — aanhoudt, wat de Toolkit ook vraagt. En dat
>   is precies zoals het hoort.

---

## Elke storing heeft zijn eigen herstartinstelling

*(v1.46)* Onder **Instellingen → Waarschuwingen & fouten** zijn de fouten en waarschuwingen die de maaier kan melden
gegroepeerd naar het deel van de machine waar ze vandaan komen — **Mes & maaien, Aandrijving & wielen, Vast, slippen &
obstakels, Laadstation, opladen & accu, Navigatie & route, RTK & positiebepaling, Sensoren & camera, Interne &
onbekende stops**, **Overige storingen** (alle overige codes die de maaier kan melden) en een vergrendelde groep **Veiligheidskritiek (nooit herstart)**.
Open een categorie om te zien wat elke storing betekent en kies twee dingen: of de Toolkit de maaibeurt
ervoor herstart, en **hoe vaak**.

Zo kan een bumpertik een dozijn keer opnieuw geprobeerd worden terwijl een dode camera helemaal niet opnieuw geprobeerd wordt. Vóór
v1.46 gold voor alle storingen tegelijk één schakelaar en één vakje „max. herstartpogingen”.

**Een storing die UIT staat wordt niet genegeerd.** De maaier stopt nog steeds, je wordt nog steeds gewaarschuwd en hij
komt nog steeds in het Gebeurtenislogboek. De Toolkit herstart hem alleen niet voor je — precies zoals de
maaier zich gedraagt zonder de Toolkit.

### Standaard aan

De meeste storingen worden standaard herstart — zet de storingen die je liever zelf bekijkt **uit**. Deze staan
standaard **uit**: **Gestopt, geen storingscode gemeld**, **Een code die de Toolkit niet herkent** *(v2.8.0)*, **Mes:
te hoge stroom (E#78)**, **Initialisatie herhaaldelijk mislukt (E#85)**, **Mes zit vast in dik gras (E#89)**,
**Mes: te heet (E#90)**, en de codes die de Toolkit sinds v2.8.6 bij naam kent — storingen van accu, update, WiFi,
Bluetooth, kaart, doorgang en sensoren onder **Overige storingen** — die zich blijven gedragen als een onbekende
code (ze worden dus alleen herstart als je **Een code die de Toolkit niet herkent** had aangezet). Elke rij
laat zien of hij aan staat.

**Een code die de Toolkit niet herkent** dekt elke storingscode waarvoor hij geen naam heeft. Niemand kan zeggen of
herstarten bij zo'n code veilig is — twee ervan bleken „buiten de kaart” te betekenen en lieten een maaier keer op keer tegen een
garagedeur rijden — dus wordt die rij met rust gelaten, tenzij je hem zelf aanzet.

### Storingen waar je altijd zelf bij moet zijn

**Opgetild, heffen geblokkeerd, onveilige afgrond, te schuin, buiten de grens, buiten de kaart (#86, #87) en de
routeplanner die de positie van de maaier kwijtraakt (#88)** *(de laatste drie sinds v2.8.0)*. Zolang een van deze actief is,
stuurt de Toolkit de maaier **helemaal niets** — hij wist de fout niet en herstart hem niet.
De firmware is met een reden gestopt, en een opgetilde maaier die herstart betekent draaiende messen waar handen
zijn. Ze staan niet in de categorieën, omdat er niets aan in te stellen is.

### Hoe een herstart werkt

De Toolkit **wist de fout**, wacht je aftelling **Wachttijd voor herstart** af, stuurt **Hervatten** en
herhaalt dat tot het eigen aantal van die storing voordat hij opgeeft en je waarschuwt. Meldingen noemen de echte storing —
bijv. *„Camerasignaal weg (#32)”*.

Een herstart kan een echte storing niet wegtoveren. Als de oorzaak er nog is, stopt de maaier gewoon opnieuw —
daar is het aantal pogingen voor.

**Eén incident, één telling** *(v2.8.0)*. Als dezelfde storing binnen 10 minuten na de laatste herstart terugkomt,
loopt de telling van die herstart door in plaats van dat er een nieuwe begint, en de telling begint pas opnieuw na 30
seconden echt maaien. Vroeger zette elke hervatting die 3 seconden reed hem terug op nul, zodat een maaier keer op keer
tegen hetzelfde obstakel kon worden teruggestuurd.

**Het hervatten wordt bevestigd, niet aangenomen** (v1.45.0). De opdracht sturen en succes melden is
niet hetzelfde als een maaier die rijdt — vóór v1.45.0 deed de Toolkit het eerste, en na een
omhooggezet maaidek kwam maar ongeveer één op de vier maaiers echt weer op gang. Hij kijkt nu naar de
eigen status van de maaier en **blijft opnieuw sturen tot de maaier echt aan het werk is**, en legt daarna de
uitkomst vast in het gebeurtenislogboek: **`resume_confirmed`** met het aantal pogingen dat het kostte, of
**`resume_not_confirmed`** met de toestand waarin de maaier blijft hangen. Als je maaier niet herstart, is
die tweede regel waar je naar moet zoeken — en de moeite waard om mee te sturen als je het meldt.

### Wat er in v1.46 is verplaatst

Deze hadden hun eigen vakjes en zijn nu de instelling op de rij van hun eigen storing. Je bestaande keuzes
zijn meegenomen.

| Was | Nu |
|---|---|
| Meswaarschuwingen meenemen in de bewaking | De rijen W#11 / W#12 / W#13 / W#32 onder **Mes & maaien** |
| Bumperblokkade (E44) automatisch wissen + Max. E44-wispogingen | De rij **Bumper geblokkeerd (E#44)** onder Obstakels & bumper |
| Max. herstartpogingen (één limiet voor alles) | Het eigen aantal van elke storing |
| Bij lage accu (#31) terug naar het laadstation | De rij **Accu bijna leeg (E#31)** — hij gaat terug om op te laden, dus die heeft geen aantal pogingen |

**Motor oververhit (E#2)** en **Mes: te heet (W#11)** wachtten vanaf v1.46 op jou; sinds v1.55.0 worden ze
standaard herstart, net als de andere benoemde storingen — zet hun rijen uit als je ze liever zelf controleert.

### Herstel na RTK-storing

De eigen RTK- en positiebepalings-**fouten** van de firmware zijn nu gewone rijen in de foutenlijst, onder **RTK & positiebepaling**, die opnieuw worden gestart tenzij je ze uitsluit — er is geen aparte schakelaar meer op het tabblad Kaart *(v1.55.0)*.
Wat er bijzonder aan is verandert niet: een slechte fix is een **toestand, geen gebeurtenis**, dus er een wissen terwijl de fix nog slecht is roept hem alleen opnieuw op. De Toolkit wacht daarom tot de fix terug is en **terug blijft** voor elke poging, en een uitgestelde poging kost niets. Dat is iets anders dan de precisie- en verbindingsbewakers hieronder — die letten op de gemeten kwaliteit en wachten tot die zich **herstelt**, zonder te tellen.

## 🛟 Maaidek omhoog om los te komen

Een maaier die vastloopt in hoog gras meldt meestal een **geblokkeerd mes**; een die op het terrein aan de grond zit
meldt **vast** of **wielslip**. In beide gevallen is het maaidek optillen normaal gesproken alles wat nodig is
om hem eruit te laten rijden.

Met dit aan wordt het herstel: **fout wissen → maaidek naar de hoogste stand → hervatten**.
Daarna gaat het dek terug naar je normale hoogte zodra de maaier zo lang **schoon** heeft gemaaid als jij
instelt — elke nieuwe storing zet die klok opnieuw op nul, zodat het dek nooit meteen weer zakt in de plek
die hem blokkeerde.

| Instelling | |
|---|---|
| **Maaidek omhoog om los te komen** | Aan/uit — **standaard uit**, omdat het de maaihoogte op je gazon verandert |
| **Pogingen maaidek omhoog** | 1–5, standaard **2** |
| **Terug naar normale hoogte na** | Seconden schoon maaien, standaard **90** |

- Wordt **alleen** gebruikt bij blokkade-, vast- en slipstoringen. Een bumper-, accu-, GPS- of camerastoring zet het dek nooit
  omhoog — een hoger dek lost geen van die dingen op.
- **Met opzet begrensd.** Zodra je pogingen op zijn, stopt de Toolkit, laat hij de maaier gepauzeerd staan en
  waarschuwt hij je. Een mes dat echt geblokkeerd zit, of een maaier die zelfs op de hoogste stand echt vastzit, mag
  niet eindeloos opnieuw geprobeerd worden.
- De hoogte wordt **altijd teruggezet** — ook als de maaibeurt eindigt, je annuleert of de Toolkit midden in de
  redding herstart. Het dek blijft nooit omhoog staan.
- Elke keer omhoog en terug komt in het **Gebeurtenislogboek**, met de hoogtes en het pogingnummer.

## Mesweerstand — blokkade, vast, te hoge stroom, te heet

Betrapt een mes dat het zwaar heeft of stilstaat, **ook als de maaier nog steeds meldt dat hij „aan het maaien” is**.
Het pauzeert de maaier en herstelt met dezelfde instellingen als hierboven.

Dit is degene die een mesmotor ervoor behoedt zichzelf te koken in nat, dik gras.

## Bumper geblokkeerd (E#44)

Het meest voorkomende **valse alarm** op deze machines. De rij ervoor is **Bumper geblokkeerd (E#44)** onder **Vast,
slippen & obstakels → Obstakels & bumper**, standaard aan: de Toolkit **wist het en hervat**, tot het aantal
pogingen van die rij (1–100; leeg gebruikt het algemene **Pogingen**).

Sinds v1.45.0 wacht hij eerst **Wachttijd voor herstart (seconden)** af, net als bij elke andere storing. Vroeger
wiste hij meteen, wat je daar ook had ingesteld, waardoor de instelling kapot leek.

## Vast / weerstand („Aan het losmaken”)

'Vast – werkt zich los' is de **eigen manoeuvre** van de maaier: hij is ergens tegenaan gereden, rijdt achteruit, draait en probeert opnieuw — meestal binnen seconden los. **Maaier stoppen als hij weerstand voelt** geeft hem eerst **30 seconden** om zichzelf los te werken, zoals de officiële app doet, en pauzeert alleen als hij daarna nog vastzit. Elke versie vóór v2.2.3 pauzeerde hem op het moment dat die toestand verscheen. Een mesblokkeringscode (een vastgelopen mes) wordt nog steeds direct afgehandeld. Of hij daarna opnieuw start bepaalt de rij 'Maaier vast – probeert zich los te werken' onder Vast, slippen & obstakels.

Het gebeurtenislogboek legt het moment vast waarop het begint: **Maaier voelde weerstand — hij mag zichzelf bevrijden**. Zie je dat meerdere keren per dag op één plek, dan zit daar een obstakel of een rand waar de maaier steeds achter blijft haken.

## 🛰 RTK-nauwkeurigheidsbewaking — Pauzeren bij RTK-verlies

Pauzeert de maaibeurt als **RTK wegvalt** — geen fix, of alleen kale gps — en hervat als het herstelt, zodat hij niet maait
terwijl hij niet zeker weet waar hij is.

*(v2.14.9)* De schakelaar ervan, **Pauzeren bij RTK-verlies** (Kaart → RTK-nauwkeurigheid), is **dezelfde schakelaar als Pauzeren bij RTK-verlies in de
officiële Lymow-app**, opgeslagen op de maaier: zet hem in een van beide aan of uit en de andere laat het zien. Als hij aan staat, stopt de maaier ook
zelf als RTK weg blijft (hij rijdt eerst maximaal 30 minuten op zijn camera), en pauzeert de Toolkit de maaibeurt
zodra RTK wegvalt en hervat hem als RTK weer goed is. De regel onder de schakelaar zegt wat de maaier meldt.

De bewaking werkt op zichzelf: er hoeft niets in Instellingen aan te staan. Je kunt triggers toevoegen *(v2.14.11)*:

- **Ook pauzeren bij slechte nauwkeurigheid** — standaard uit — met de limiet **Pauzeren als de nauwkeurigheid slechter is dan**: pauzeert zolang
  de maaier nog RTK heeft, maar zijn geschatte nauwkeurigheid slechter is dan de limiet (een maaier met RTK Fixed kan onder bomen
  ±0,40 m melden). Deze optie bleef bij jou aan als je de limiet vóór v2.14.11 had gewijzigd. Een limiet die voor een zone of
  doorgang is opgeslagen, geldt daar hoe dan ook.
- **Ook pauzeren bij Float-fix** (de Float-meting van de maaier, ongeveer 40 cm)
- **Ook pauzeren bij Geen fix** (helemaal geen satellietfix, of alleen kale gps op meters nauwkeurig). Beoordeeld uit twee metingen: de positioneringsvlag van de maaier en de eigen status van de RTK-ontvanger, die de bewaking elke paar seconden opvraagt — een verse Fixed- of Float-melding van de ontvanger telt als fix, want de vlag alleen toont na elk vertrek van het dock 5 tot 30 seconden Alleen gps terwijl de ontvanger met centimeterprecisie op Fixed blijft (v2.2.2)

De twee extra regels zijn grijs tot de beveiliging zelf aan staat — een optie is nooit in te schakelen zonder de
schakelaar die ze nodig heeft, en een tik op een grijze optie noemt die schakelaar. Het venster laat live zien wat de
beveiliging ziet en zou doen, elke pauze wordt bevestigd door de eigen Gepauzeerd-status van de maaier, en een pauze
die de beveiliging tegenhield (binnen de overslastraal, tijdens het aankoppelen) of niet kon bevestigen, komt in het
gebeurtenislog.

Drempels kunnen **per zone of doorgang** worden ingesteld — streng naast een weg, soepel in het open veld. Zie
**[RTK- en verbindingskaarten](RTK-and-Link-Heat-Maps-nl)**.

**Laadstations in een schuur of garage** *(v2.14.11)*: vlak bij het laadstation is de fix normaal gesproken slecht, dus pauzeert de bewaking nooit op
de **doorgang naar het laadstation** van de kaart, en ook niet op de rit weg van het laadstation tot de eerste goede fix van de maaibeurt — zonder dat je iets
hoeft in te stellen. **Bij het laadstation overslaan** voegt een eigen afstand toe (tot 15 m). Een limiet die je op de doorgang naar het laadstation hebt opgeslagen,
geldt daar nog steeds.

Elke pauze en hervatting wordt **gelogd met de locatie en de nauwkeurigheid** van dat moment.

**Jij wint altijd** *(v2.8.1)*: als je op **Annuleren**, **Pauzeren** of **Laadstation** drukt terwijl de RTK- of verbindingsbewaking
zijn eigen pauze vasthoudt, laat de bewaking los — hij hervat de maaier later niet als het signaal terugkomt. Het
gebeurtenislogboek meldt dat („Automatisch hervatten door de bewaking vervallen”).

**Ook jouw Hervatten wint** *(v2.14.11)*: hervat je de maaier — vanuit de officiële app, een andere Toolkit of deze — terwijl
de RTK- of verbindingsbewaking een pauze vasthoudt of zou pauzeren, dan **trekt die bewaking zich terug** in plaats van hem opnieuw te pauzeren. Hij bewaakt
weer zodra zijn signaal een paar seconden goed is geweest, of de maaier weer op zijn laadstation staat. Het gebeurtenislogboek meldt „Bewaking
trekt zich terug” en „Bewaking weer actief”.

**Wat je op het scherm ziet** *(v2.14.11)*: een pauze die de bewaking verstuurde en die de maaier uitvoerde, wordt nooit getoond als „Een opdracht kon
niet worden verstuurd”, ook niet als de cloud traag bevestigt (bijvoorbeeld als de officiële app op hetzelfde account open is)
— de eigen Gepauzeerd-status van de maaier is het antwoord. Een melding die zich herhaalt, verschijnt één keer, met een aantal (×3). Elke wijziging in de
instellingen van een bewaking staat in het gebeurtenislogboek, met de oude en de nieuwe waarde.

## 📡 RTK-verbindingsbewaking

Een **aparte, onafhankelijke** bewaking die de maaibeurt pauzeert zodra de **radioverbinding tussen het
RTK-basisstation en de maaier wegvalt**.

Dit is de storing waarbij een maaier geen correcties meer ontvangt en **buiten de grens drijft**,
en het is een ander probleem dan een slechte satellietfix — daarom is het een andere bewaking.

- Hij **pauzeert ter plekke**, wacht en **hervat automatisch** zodra de verbinding stabiel terug is.
- Hij gaat bewust **niet automatisch naar het laadstation**, omdat ook daarvoor de verbinding nodig is.
- Optioneel: *ook pauzeren als de verbinding alleen zwak is*, niet pas als hij helemaal wegvalt.
- **Per zone en per doorgang:** dode plekken van LoRa volgen het terrein, en op veel daarvan navigeert de maaier
  prima op zijn camera — dus elke zone of doorgang kan je globale instelling houden (geen overschrijving, de standaard) of
  worden ingesteld op **Alleen bij volledige uitval (zwak negeren)** of **Hier nooit pauzeren**. Waar ze overlappen wint de
  strengste, en een instelling per zone kan alleen maar soepeler zijn dan je globale instelling.
- **Bij het laadstation overslaan:** een laadstation in een garage of schuur is een permanente dode plek; je kunt de
  bewaking opdragen de maaier binnen een ingestelde afstand ervan met rust te laten (tot 15 m), zodat hij niet steeds strandt op de
  ene plek waar hij juist weg moet kunnen rijden.

Beide stel je in via 📡 **Verbindingskaart ⚙️** op de kaart — zie
**[RTK- en verbindingskaarten](RTK-and-Link-Heat-Maps-nl)**.

Gebruik hem samen met de nauwkeurigheidsbewaking, alleen, of geen van beide — ze werken samen, dus ze zitten
elkaar nooit in de weg over wanneer er hervat wordt. Elke pauze en hervatting wordt gelogd met de locatie en
de verbindingswaarden.

## Accu bijna leeg (#31) → terug naar het laadstation

Een lage-accufout stuurt de maaier naar het laadstation om **op te laden en daarna automatisch te hervatten**, in plaats van hem
ergens in de tuin te laten stranden.

---

## 🏠 De eigen „terug naar het laadstation bij een fout” van de maaier

Je maaier heeft zijn **eigen** instelling die hem naar huis stuurt zodra hij op welke fout dan ook stuit. Het is dezelfde
instelling als in de officiële Lymow-app, en de Toolkit toont en zet hem nu ook (**Instellingen → Waarschuwingen & fouten**),
zodat de twee nooit van elkaar kunnen afwijken.

**Hij overrulet het automatisch hervatten, en hij wint altijd.** De maaier handelt binnen seconden na een fout, terwijl
het automatisch hervatten bewust wacht (standaard 15 seconden) voordat het wist en hervat. Met dit
aan is de gebruikelijke uitkomst dus een maaier die je **opladend op het laadstation aantreft met een onafgemaakte maaibeurt**, in plaats van
een die zichzelf weer op gang heeft gebracht.

- Laat het **aan** als je liever hebt dat een maaier in de problemen zichzelf veilig thuis parkeert.
- Zet het **uit** als je wilt dat het automatisch hervatten hem weer op gang brengt waar hij stopte.

Omdat de twee niet allebei kunnen werken, **zet het aanzetten van Automatische veiligheidspauze aan dit uit op de
maaier** — het wordt echt verstuurd, en de schakelaar wordt vergrendeld uit getoond, met de reden erbij. Vóór v1.45.0 zei de
Toolkit dat hij dat had gedaan maar stuurde hij nooit iets, zodat de maaier zichzelf naar huis bleef rijden terwijl
het scherm iets anders zei.

Hoe dan ook legt de Toolkit de overdracht vast in het gebeurtenislogboek.

**Of hij de maaier daarna weer naar buiten stuurt, is jouw beslissing, niet die van de Toolkit.** Vanaf v1.46.2 wordt een
onafgemaakte maaibeurt na het opladen alleen hervat als **Opladen & hervatten** is ingeschakeld
(**Instellingen → Opladen & hervatten**, opgeslagen op de maaier) — hij vertrekt bij **jouw** niveau van „Hervatten na
opladen tot”, en met **Niet storen** aan alleen tussen de Starttijd en de Eindtijd van de maaier, net als de maaier zelf.
Staat die instelling uit, dan blijft de maaibeurt geparkeerd totdat je hem zelf hervat.

**Naar het laadstation sturen is een opdracht.** Als je de maaier met de knop Laadstation naar huis stuurt, blijft hij thuis, ook
met Opladen & hervatten aan — vanaf v2.7.4 ook nadat de Toolkit opnieuw is opgestart of is bijgewerkt, en een storingscode
op het laadstation wordt nooit „gewist en hervat” om hem weer naar buiten te sturen. Alleen **Hervatten**, of een nieuwe maaibeurt starten, stuurt hem
weer naar buiten. Als een andere Toolkit of app hetzelfde Lymow-account blijft gebruiken, herstart de Toolkit uit zichzelf niets
totdat dat stopt (een banner meldt dat). Vóór v1.46.2 kon de Toolkit hem na het opladen uit zichzelf weer naar buiten sturen — ook
als je hem bewust naar het laadstation had gestuurd, om hem uit de regen te halen.

## 📡 Zwak RTK-signaal (E#15)

Een zwak RTK-signaal is een **toestand, geen eenmalige gebeurtenis**. De storing wissen terwijl het signaal nog
zwak is, roept hem gewoon opnieuw op, dus vanaf v1.46.2 **wacht het herstel tot de fix terug is en terug blijft**
voordat het wist. Pogingen die tijdens het wachten worden vastgehouden **tellen niet mee voor je pogingenlimiet**, dus een
maaier die onder een boom een paar minuten zijn fix kwijtraakt, wordt niet na drie pogingen afgeschreven.

Sinds v1.55.0 zijn de schakelaar en het aantal pogingen hiervoor een gewone rij, **Zwak RTK-signaal (E#15)**, onder **RTK &
positiebepaling** in **Instellingen → Waarschuwingen & fouten**.

## 🚫 Maaibeurten annuleren die de Toolkit niet heeft gestart *(v2.8.1)*

Standaard uit, in Waarschuwingen & fouten. Staat het aan, dan wordt een **nieuwe** maaibeurt die met de hand is gestart vanuit de officiële app,
met de eigen knop van de maaier of door een andere Toolkit op het account binnen enkele seconden beëindigd, en **Na het annuleren**
bepaalt wat de maaier doet: **Naar het laadstation sturen** (de klus wordt opgegeven, dus Opladen & hervatten kan hem niet
opnieuw naar buiten sturen) of **Laten staan waar hij stopte**. De Toolkit hoort van de start via het eigen bericht „maaien gestart”
van Lymow, zelfs terwijl hij de verbinding heeft verbroken om cloudverkeer te besparen.

De maaibeurt wordt **nooit** geannuleerd als:
- deze Toolkit hem heeft gestart (knoppen, zijn eigen schema's, Vlootmodus, multikaart, Home Assistant via deze Toolkit);
- de maaier doorgaat na het opladen (Opladen & hervatten) of na een pauze;
- een **schema dat in de officiële app is gemaakt** hem heeft gestart — de Toolkit leest die schema's van de maaier en
  luistert ook naar het bericht „Geplande maaibeurt gestart” van Lymow, leest de schemalijst opnieuw voordat hij iets annuleert,
  en annuleert helemaal niets als hij die lijst niet kan lezen.

Het gebeurtenislogboek zegt wat er gebeurde („🚫 Maaibeurt geannuleerd — de Toolkit heeft hem niet gestart”, en daarna of de maaier
het bevestigde), en de meldingenlijst heeft een eigen rij **Maaibeurt geannuleerd**. Laat het uit als je maaibeurten met de hand start
vanuit de officiële app of het account deelt met een tweede Toolkit of de Home Assistant-add-on.

**Automatisch herstel herstart nooit een maaier op zijn laadstation** *(v2.8.1)*: een storing die de maaier meldt terwijl hij in het laadstation staat,
wordt aan jou overgelaten, ook bij een volle accu. *(v2.8.6)* **Opladen niet gedetecteerd (#51)** telt als in het laadstation — het
gebeurtenislogboek zegt dat je de laadcontacten moet controleren — en een storing op weg naar huis wordt op weg naar huis hervat, nooit
weer naar buiten om te maaien; een storing midden in het maaien hervat nog steeds het maaien.

## Wat er wordt gelogd

Elke veiligheidspauze, automatische hervatting en nieuwe poging gaat naar het **Gebeurtenislogboek** onder
**[Geavanceerde gegevens](Advanced-Data-Tab-nl)**, met datum en tijd, de locatie en de meetwaarden die
hem veroorzaakten — en bij elke start, pauze en hervatting staat wie die veroorzaakte. **Gebeurtenissen vastleggen** uit verbergt alleen de
fout- en waarschuwingscodes van de maaier; al het andere wordt **altijd** gelogd.

**Het logboek wordt op schijf bewaard.** Het overleeft herstarts, updates en het sluiten van de browser — dus „wat deed
de Toolkit om 3 uur 's nachts?” is een vraag die je de volgende ochtend echt kunt beantwoorden.

**⬇️ Downloaden (.txt)** bij dat logboek is wat je bij een bugmelding voegt.

## Aanbevolen beginconfiguratie

| Bewaking | Aanbevolen |
|---|---|
| Rij **Bumper geblokkeerd (E#44)** | **Aan** (de standaard) — het is bijna altijd een vals alarm |
| Fout-herstarts | Alles wordt nu standaard opnieuw gestart — zet de fouten **uit** die je liever zelf bekijkt, en houd de globale **Pogingen** bescheiden (een handvol, geen tientallen) |
| Mesweerstand (**Maaier stoppen als er tijdens het maaien een storing optreedt** / **…als hij weerstand voelt**) | **Aan** |
| RTK-nauwkeurigheidsbewaking | **Aan**, globaal soepel, streng in zones bij wegen of steile randen |
| RTK-verbindingsbewaking | **Aan** als je maaier ooit midden in een maaibeurt offline is gegaan — en zonder daarna de specifieke dode plekken uit die je op de Verbindingskaart hebt bevestigd |
| Rij **Accu bijna leeg (E#31)** — terug naar het laadstation | **Aan** |
| Maaidek omhoog om los te komen | **Aan** als je hoog of oneffen terrein maait — 2 pogingen, 90 s terug |

Begin voorzichtig en kijk na een week in het **Gebeurtenislogboek**. Als een bewaking voortdurend
pauzeert, is de bewaking niet het probleem — hij vertelt je iets echts over die plek.

---

## ⚠️ Help dit beter te maken

Storingsherstel heeft **feedback uit de praktijk** nodig — er bestaan meer foutcodes dan één
gazon ooit zal opleveren. Als je maaier een code geeft en de Toolkit het goed afhandelt, of
juist slecht, laat het dan weten:

- **Welke code** het was (het Gebeurtenislogboek noemt hem)
- **Wat er gebeurde** — herstelde hij, bleef hij in een lus hangen, of gaf hij op?
- **Wat je had verwacht**

Plaats het in de [Facebook-groep](https://www.facebook.com/share/g/1Jc7YfPStf/) of open een
[issue](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). Zo wordt de
herstellogica echt beter.
