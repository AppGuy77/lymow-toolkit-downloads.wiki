🌐 [🇬🇧 English](Overview-Tab) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt) · [🇨🇳 简体中文](Overview-Tab-zh) · [🇵🇱 Polski](Overview-Tab-pl) · [🇭🇷 Hrvatski](Overview-Tab-hr) · [🇸🇮 Slovenščina](Overview-Tab-sl) · [🇳🇴 Norsk bokmål](Overview-Tab-nb) · [🇲🇾 Bahasa Melayu](Overview-Tab-ms) · [🇮🇳 தமிழ்](Overview-Tab-ta)

# 📊 Tabblad Overzicht

Je hoofdscherm: de live status, de kaart en de knoppen die de maaier echt in beweging zetten.

> **Twee labels die je in deze hele wiki tegenkomt**
> ✅ **Ook in de officiële app** — het wijzigt een echte instelling op de maaier of in je account, dus
> de officiële Lymow-app ziet het ook.
> 🧰 **Alleen in de Toolkit** — dit kan de officiële app niet. Het werkt nog steeds op je echte maaier, maar
> alleen zolang de Toolkit draait.

## De pagina indelen 🧩 🧰 *(v2.9)*

**🔒 Indeling**, aan het rechtereinde van de tabrij, ontgrendelt het Overzicht (en, op zijn eigen tabblad, de Afstandsbediening) zodat je
het kunt indelen. Elke keer dat de pagina laadt, begint die vergrendeld, zodat er niets per ongeluk verschuift, en als je de pagina
verlaat, wordt die weer vergrendeld.

- Sleep een sectie aan haar **⠿**-greep. De markering laat zien waar ze terechtkomt:
  - een **blauwe lijn over de rij** — *Nieuwe rij*: ze krijgt daar een eigen rij;
  - een **oranje lijn op een sectie** — *Zelfde kolom*: ze wordt gestapeld in de kolom van die sectie, erboven of eronder;
  - een **oranje omlijning** met een lijn aan één kant — *Ernaast*: een nieuwe kolom ernaast, aan die kant (tot drie
    kolommen in een rij).
- Sleep de **rand tussen twee kolommen** om hun breedte in te stellen, en de **onderrand** van een sectie om haar hoogte in te
  stellen (dubbelklik op die rand om dat ongedaan te maken).
- **De onderdelen van de statusbalk** *(v2.9.2)*: zolang de indeling ontgrendeld is, toont de statusbalk van de kaart elk onderdeel als een chip — tik erop om het
  te tonen (✓) of te verbergen (+): GPS / RTK, Accu, WiFi, 4G, Status, Maaivoortgang, Positie, Laatste afgeronde maaibeurt. De Afstandsbediening
  houdt een eigen keuze bij voor haar cameraweergaven; een telefoon en een computer houden elk hun eigen keuze.
- De indeling wordt op de Toolkit opgeslagen, dus elke browser toont dezelfde pagina. Een telefoon toont één kolom, in dezelfde
  volgorde; dwars gehouden gebruikt hij zijn volle breedte.
- **Indeling resetten** (zichtbaar zolang de pagina ontgrendeld is) zet de pagina terug zoals ze oorspronkelijk was.

**Op een telefoon** *(v2.9.2)*, rechtop of dwars, staan de kop en de tabbladen in het **☰**-menu in de rechterbovenhoek
— de maaierkiezer en zijn verbinding, de tabbladen, 🔒 Indeling, de knoppen voor help en account, en de link van dit
netwerk — zodat de pagina bovenaan begint.

## Statusbalk 🧰

Een compacte balk bovenaan, die ook over de camera op volledig scherm en over de kaart heen ligt:

- **RTK-nauwkeurigheidsspeld** — groen = Fixed (centimeterprecisie), oranje = Float (bij benadering), rood = geen fix — met de live waarde, bijv. ±0,02 m. De kleur is het oordeel van de Toolkit uit twee metingen, de positioneringsvlag van de maaier en de verse eigen status van de RTK-ontvanger; als ze verschillen, zegt de hover van de speld welke besliste.
- **Accu**-meter en percentage.
- **Status**-woord — Aan het maaien, Gepauzeerd, Terug naar laadstation, Aan het opladen, Fout, enzovoort.
- **WiFi**- en **4G**-iconen — welke verbinding de maaier op dat moment echt gebruikt.

- **Voortgang %** van de huidige maaibeurt.
- **📡 verbindingssnelheid** — de live bits per seconde op de RTK-radioverbinding.

## Dashboard 🧰

De tegels **boven de kaart** tonen dezelfde dingen volledig: **Accu**, **Status**, **GPS / RTK**,
**WiFi / 4G** (eerst de WiFi-regel, daaronder 4G), **Positie**, **Maaivoortgang** en **Laatste afgeronde
maaibeurt**. Naast de kop Dashboard staan drie knoppen: de ronde 💡-**lampknop** — dezelfde als op
de camera (verlicht = aan, donker = uit, gestreept = de maaier heeft zijn lamp nog niet gemeld); tik erop om de
lamp om te schakelen, en zie het **[tabblad Afstandsbediening](Remote-Tab-nl)** voor hoe de Toolkit dit bij de maaier bevestigt — de
📷-**camera**, die de eigen livecamera-pop-up van deze maaier opent (ook in de Vlootmodus: alleen deze maaier, nooit
het raster), en 🎯 **centreren**, dat met de kaart naar deze maaier springt. In de Vlootmodus heeft elke rij zijn eigen drie.

- **▾ / ▸ klapt het dashboard uit of in.** Uitgeklapt zie je elke tegel; ingeklapt alleen de
  tegels die je hebt vastgezet, als één compacte strook met een teller — of alleen de titelregel als er geen zijn vastgezet.
- **Tik op een tegel om hem vast te zetten.** Uitgeklapt zet een tik een tegel vast voor de ingeklapte weergave en geeft hem een
  groene rand; tik nog eens om hem los te laten. Geen selectievakjes. Accu, Status en GPS / RTK staan om te beginnen
  vast; laat je ze allemaal los, dan komt er niets vanzelf terug.
- **Wat waar wordt onthouden.** Open of dicht is een weergavekeuze en wordt dus op dit apparaat bewaard —
  open op een desktop, ingeklapt op een telefoon tot je anders beslist. De vastgezette tegels worden voor
  die maaier op de server opgeslagen, zodat elke browser en telefoon dezelfde strook toont.
- **In de Vlootmodus** is het dashboard een boom: één rij per maaier, elk met een eigen ▾ / ▸, randkleur,
  💡-lamp en tegels. De knop Dashboard klapt de hele boom in tot één regel (hoeveel
  maaiers); de knop van een rij klapt die maaier in tot zijn vastgezette tegels.
- **De tegels vullen de breedte** *(v2.9)*, en een tegel met meer te vertellen krijgt meer ruimte.
- **Minimaal** *(v2.9)*, de schakelaar in de koptekst van het dashboard, toont van elke tegel alleen de titel en de waarde, op één regel waar ze passen; de
  details van een tegel staan in zijn tooltip. Telefoons starten in Minimaal, en een telefoon en een computer onthouden elk hun eigen keuze.

Als de verbinding met de Lymow-cloud niet lekker loopt, zegt de kopregel dat eerlijk —
„opnieuw verbinden…”, of „een andere app gebruikt dit account” wanneer iets anders de
ene verbinding heeft ingenomen die je account mag hebben (zie **[Problemen oplossen](Troubleshooting-nl)**).

## De kaart 🧰

Je echte RTK-zones, getekend over een satellietfoto of stratenkaart.

- **Luchtfoto** en **Stratenkaart** schakel je onafhankelijk van elkaar in en uit. Zet ze **allebei uit** om de
  achtergrond helemaal te verbergen en alleen je zones te tonen — volledig offline, en een stuk rustiger op een trage
  verbinding. Dezelfde keuze geldt voor de minikaart in de cameraweergaven.
- **🔓 Luchtfoto ontgrendelen** / **🔒 Luchtfoto vastzetten** — satellietfoto's zitten er meestal een meter of wat naast. Ontgrendel,
  **sleep de foto** tot hij op je echte zones past, en zet hem weer vast. **Je zones
  bewegen nooit — alleen de achtergrondfoto**. De uitlijning is **één instelling per locatie en
  luchtfotobron**: alle maaiers in die tuin, elke browser, de minikaarten van de camera en de telefoonlink gebruiken
  dezelfde (een maaier zonder locatie deelt één uitlijning voor het hele account). Met
  **twee of meer RTK-basisstations** krijgt elk basisstation een eigen uitlijning *(v2.8.0)* — zie
  **[Meerdere RTK-basisstations](RTK-and-Link-Heat-Maps-nl)**; het label naast het slot zegt dan voor welk basisstation hij
  is uitgelijnd.
- De maaier, het laadstation en het RTK-basisstation worden op **ware grootte** getekend (de maaier is 56 cm
  breed) en blijven op de juiste schaal terwijl je in- en uitzoomt. De maaier glijdt soepel tussen GPS-updates door
  in plaats van te springen.
- **📷 Camerapictogram** (rechtsboven) opent de liveweergave zonder de kaart te verlaten. De camera is niet meer alleen om te kijken: **Maaien starten / Pauzeren / Hervatten**, **Laadstation** (wordt bij een storing **⚠ Storing wissen**) en **Taak annuleren** staan direct op het beeld, zodat je kunt reageren op wat je ziet — een storing wissen, naar het laadstation sturen, annuleren — zonder de camera te sluiten. Een banner vertelt je of de maaier op een storing is gestopt. Een schakelaar **Camera aan laten** (in de pop-up en het volledige scherm) houdt de liveweergave draaiende wanneer je naar een ander venster klikt of minimaliseert, in plaats van te stoppen om data te besparen — hij werkt alleen op deze camera, nooit op de afstandsbediening, en bij 4G blijft hij mobiele data gebruiken terwijl het venster verborgen is.
- **🎯 Centreren op de maaier** (net onder het camera-icoon) springt met de kaart naar de maaier en zoomt erop
  in — voor als je bent weggeschoven om het hele terrein te bekijken, of als je op een zone hebt ingezoomd
  en de machine niet meer kunt vinden. In de Vlootmodus, met meerdere maaiers op één kaart, opent het een keuzelijst zodat je kiest op welke maaier je wilt centreren; een maaier die nog geen live-positie heeft doorgegeven wordt getoond, maar grijs. Het verplaatst alleen de kaart: de maaier wordt niet aangeraakt en je overlays en
  de uitlijning van de foto blijven zoals ze waren. Het zoomt alleen **in**, dus als je er al dichtbij zit, centreert
  een tik alleen opnieuw zonder je weer naar buiten te trekken, en het blijft daarna niet meevolgen.

### Kaartinstellingen klappen in

Elke kaartknop zit in één vak **Kaartinstellingen** boven de kaart — de achtergrond en
beelden (Satelliet, Stratenkaart, aanbieder, beeldvergrendeling, extra kaarten, herladen) en de overlays
(Gemaaid, Nauwkeurigheidskaart, Verbindingskaart, Versheid, Markeren bij fout). Het klapt in tot zijn titelregel met de ▸
naast de naam. Inklappen verbergt de knoppen, niet de tekening: een overlay die je hebt aangezet blijft op de
kaart staan. *(v2.9.2)* Open of dicht wordt bewaard voor al je telefoons of al je computers, zodat al je telefoons hetzelfde tonen; om te beginnen
dicht op een telefoon. Op volledig scherm vult de kaart het scherm en staan deze schakelaars onder de statusbalk.

### Kaartoverlays

### De maaierkeuze

Het keuzemenu bovenaan bepaalt welke maaier de Toolkit bestuurt — elk tabblad volgt die keuze. Het
woord achter de naam is de bereikbaarheid van die maaier. Sinds **v1.48.2** wordt die opnieuw gecontroleerd terwijl je de
Toolkit gebruikt, en zolang je verbonden bent komt hij uit gegevens die echt van die maaier binnenkomen; daarvoor
werd hij één keer bij het opstarten gelezen en daarna nooit meer, zodat een maaier die op dat moment sliep
**(offline)** kon blijven tonen zolang de Toolkit draaide, met zijn live gegevens gewoon op het scherm. Als de toestand
niet bevestigd kan worden, staat alleen de naam er, in plaats van een woord waar niemand achter kan staan.

Een rij schakelaars bepaalt wat erbovenop wordt getekend. Elke schakelaar onthoudt of je hem aan had staan.

| Overlay | Wat het toont |
|---|---|
| **Gemaaid** | De oppervlakte die echt gemaaid is, zoals de maaier het zelf meldt — inclusief overgeslagen stukken |
| **🛰 Nauwkeurigheidskaart** | Hoe goed de GPS/RTK-fix is over je hele terrein |
| **📡 Verbindingskaart** | Hoe gezond de radioverbinding tussen RTK-basisstation en maaier op elke plek is |
| **Versheid** | Elke zone gekleurd naar hoe lang geleden hij voor het laatst volledig is gemaaid |
| **📍 Markeren bij fout** | Plaatst een markering waar een maaier op een door jou gekozen foutcode stuitte — over de hele vloot |

**Nauwkeurigheidskaart** en **Verbindingskaart** hebben hun eigen pagina:
**[RTK- en verbindingskaarten](RTK-and-Link-Heat-Maps-nl)**. **Versheid** wordt uitgelegd in
**[Kalender en planning](Calendar-and-Scheduling-nl)**.

### De Gemaaid-overlay in detail

Dit is de overlay die je **overgeslagen banen en overlap** laat zien.

- Hij kleurt **de grond die de maaier meldt gemaaid te hebben** — geen schatting, en geen dun spoor van
  bemonsterde punten. Hij gebruikt het eigen verslag van de maaier over de gemaaide oppervlakte, hetzelfde wat de Lymow-app
  tekent, en daar horen ook de **ongemaaide plekken binnen een zone** bij, die erdoorheen zichtbaar blijven
  zodat je precies ziet wat er is gemist.
- Hij **loopt mee terwijl de maaibeurt nog bezig is**, zodat je het gazon ziet vollopen in plaats van
  te wachten tot de maaibeurt klaar is.
- Alleen waar de maaier echt maait (binnen je zones), **blauw** waar hij door een
  doorgang rijdt, en **nooit** binnen verboden zones of over open terrein.
- **De kleuring toont alleen wat je maaier heeft gemeld te hebben gemaaid.** Tot en met v1.48.1 werd een zone helemaal
  gevuld zodra de maaier meldde dat hij ermee klaar was — en dat bedekte ook grond die de maaier nooit had bereikt:
  rond obstakels, banen die hij oversloeg, hoeken waar hij niet in kon. Sinds **v1.48.2** is die
  hele-zone-vulling weg, dus een afgeronde zone kan echte gaten tonen. Dat is bewust: een gat op de
  kaart is een gat in het gazon. Het geldt voor gewone maaibeurten en voor kruismaaien.
- Hij toont de **huidige maaisessie** en overleeft pauzes en tussentijds bijladen.
- **Sinds v1.47 wist een nieuwe maaibeurt de kleuring alleen voor de zones die die maaibeurt echt gaat maaien** —
  of hij nu uit de Toolkit, de officiële app of een schema komt. Maai de voortuin en de achtertuin
  blijft precies zoals je hem achterliet. Vóór v1.47 wiste elke maaibeurt de hele kaart van die maaier.
- **De kruisende ronde van kruismaaien krijgt zijn eigen kleur** (standaard oranje), bovenop de
  eerste ronde, zodat een baan die hij nog niet heeft bereikt eronder nog steeds als gemaaid zichtbaar is en opvalt.
  De kleur en de doorzichtigheid stel je in naast het selectievakje **Kruismaaien** — zie
  [Maai-instellingen](Cutting-Settings-Explained-nl). Beide kleuren blijven na de maaibeurt op de kaart staan,
  ook na een annulering en een terugkeer naar het laadstation.
- Het **kleurvakje** naast de schakelaar is het live vierkantje met je gekozen kleur;
  klik erop om hem te veranderen. Je keuze wordt in alle browsers bewaard.
- De **🗑️-knop** wist de kleuring met de hand. Dat wissen is **definitief** — het komt later niet
  terug, ook niet na een herstart — tot je opnieuw maait.
- De schakelaar **uitzetten verbergt alleen** de kleuring. Het vastleggen gaat op de achtergrond gewoon door.
- Wordt **per maaier** bewaard en overleeft schuiven, zoomen, opnieuw verbinden, herstarts van de app en het wisselen
  van maaier.

**Maaibeurten gestart vanuit de officiële Lymow-app.** Als een maaibeurt vanuit de officiële app wordt gestart — of door
een schema dat daarin is ingesteld — vertelt de maaier de Toolkit nooit welke zones die maaibeurt gaat bestrijken; hij
meldt zones pas als hij ze afrondt. Maaibeurten die vanuit de Toolkit zijn gestart, hebben hier geen last van. In de praktijk: als een
vanuit de app gestarte maaibeurt halverwege wordt geannuleerd, kan de Toolkit niet zien bij welke zone die gedeeltelijke kleuring
hoort, dus wordt die gewist zodra de volgende maaibeurt begint, in plaats van bewaard. Zones die wel worden afgerond, worden
in beide gevallen correct vastgelegd.

### Markeren bij fout in detail 🧰

De schakelaar **📍 Markeren bij fout** plaatst een gekleurde, aantikbare **markering op de kaart op exact de plek waar een maaier op een fout stuitte** — zo loop je rechtstreeks naar de probleemplek op je gazon in plaats van te raden waar een fout optrad.

- Open de bijbehorende **⚙️** en kies de **fout- of waarschuwingscodes** die je interesseren (bijvoorbeeld *E#44 — Bumper geblokkeerd*). De lijst is dezelfde foutcatalogus die de maaier meldt, dus hij wijkt nooit af. Druk op **＋** om een code toe te voegen, op **✕** om er een te verwijderen en daarna op **Opslaan**.
- De codes en de markeringskleur zijn **globaal — ze gelden voor elke maaier**. Dit is de Vlootmodus: de fouten van elke maaier verschijnen **live** op de ene gedeelde kaart, en elke markering is **gelabeld met de maaier** die haar veroorzaakte (beweeg de muis over een markering, of tik erop, om te zien welke), zodat overlappende markeringen nooit dubbelzinnig zijn.
- Elke fout krijgt een markering **op de plek waar de maaier was** toen de fout optrad — dezelfde positie als zijn kaartpictogram *(v2.9)*.
  Had dat moment geen positie, dan gebruikt de markering de **laatst bekende positie** van de maaier en wordt zij als **bij benadering**
  aangeduid (een stippellijn en een `~` op het label). Zij verzint nooit een positie.
- **Elk voorval wordt gemarkeerd** *(v2.9)*. Dezelfde code op dezelfde plek komt samen in één markering (**E16 ×3**, met elk tijdstip in de
  pop-up); een andere plek krijgt een eigen markering.
- Fouten worden gemarkeerd vanaf het moment dat je **de overlay inschakelt**; er is geen terugwerkende markering van oudere fouten.
  De markeringen **blijven staan na herladen en herstarten**, ook voor maaiers die niet verbonden zijn.
- In de Vlootmodus met twee of meer RTK-basisstations bewegen de markeringen mee met de zones van hun maaier. Een kaart zonder
  GPS-positie zegt waarom ze niet kan markeren, en als de foutenfeed mislukt, wordt dat gemeld.
- Eén **markeringskleur** voor alle fouten, ingesteld in de ⚙️ net als de andere kaartkleuren, en opgeslagen over browsers heen. Tik op een markering voor de maaier, de code, de tijd en de exacte positie.

### De kaart onthoudt waar je gebleven was *(v1.47)*

Je schuif- en zoomstand worden **per maaier** bewaard, dus als je de Toolkit opent, sta je weer waar je was
in plaats van uitgezoomd op de hele tuin. De **🔄️-knop**, direct onder de knop voor volledig scherm,
zet de weergave weer terug op de hele tuin.

### Voorbeeld van de maaihoek ✔️

Als je meerdere zones tegelijk selecteert, tekenen de voorbeelden van de maaihoek en van kruismaaien **de eigen
hoek van elke zone** in plaats van één gedeelde hoek op alle zones te forceren — zodat een voorbeeld van een
schaakbordpatroon over meerdere zones echt klopt.

### Zones kiezen om te maaien ✅

Tik op zones op de kaart om ze te selecteren.

- **Geen kunstmatige beperkingen.** De Toolkit laat je **elke** zone selecteren en maaien — ook zones
  verspreid over meer dan één kaart, en zones die je net in de officiële app hebt samengevoegd en die nog geen
  naam hebben. Hij maakt zones niet grijs en blokkeert ze niet als „onbereikbaar”. Een zone is te maaien zodra
  de **maaier** hem heeft ingeschakeld, en dat is dezelfde regel die de officiële app gebruikt. Als de maaier
  echt ergens niet kan komen, meldt *hij* „Zone niet bereikbaar” — dat oordeel ligt bij de
  Lymow-firmware, niet bij de Toolkit.
- **Een zone hernoemen — zonder Bluetooth.** Selecteer één zone en druk op **Zone hernoemen**. De nieuwe naam
  gaat via de cloud naar de maaier (hetzelfde kanaal dat de officiële app gebruikt), en de Toolkit
  **leest de kaart terug** om te bevestigen dat hij is toegepast voordat hij „klaar” zegt. Handig om een net
  samengevoegde zone een naam te geven. De nieuwe naam verschijnt ook in de officiële app.

Meer: **[Kaarten, zones en back-ups](Maps-Zones-and-Backups-nl)**.

## Zwevende bedieningsbalk 🧰 — hiermee beweegt de echte maaier

Drie grote knoppen die onderaan het scherm vastzitten, zodat ze blijven staan terwijl je scrolt:

- **Maaien starten / Pauzeren / Hervatten** — één knop die de toestand van de maaier volgt. Als een maaibeurt **halverwege is
  afgebroken** — hij ging terug om op te laden, of zijn eigen terugkeer-bij-fout bracht hem naar huis — staat hier
  **Hervatten**, niet Maaien starten, omdat de taak nog niet af is. (Maaien starten zou daar een
  gloednieuwe maaibeurt beginnen en de rest van de beurt weggooien.) Terwijl de maaier **naar het laadstation rijdt**
  is de enige keuze **Pauzeren**.
- **🏠 Laadstation** — stuurt hem naar huis, met de keuze *Laadstation — opladen & hervatten* of *Laadstation & annuleren — naar huis, afbreken*. De knop
  verandert automatisch in **⚠ Storing wissen** als de maaier een fout heeft, zodat je die
  vanaf dezelfde plek kunt wissen.
- **Taak annuleren** — stopt de maaibeurt waar hij is, zonder naar het laadstation te gaan. De knop blijft beschikbaar voor een
  onafgemaakte maaibeurt die op het laadstation staat, zodat je die kunt weggooien in plaats van hervatten.

Een onafgemaakte maaibeurt wordt ook getoond als **Maaibeurt in de wacht**, met hoe ver hij is gekomen, in plaats van het resultaat
van de vorige maaibeurt.

**Meldingen op deze pagina gaan alleen over fouten** — fouten en waarschuwingen van de maaier, en de pogingen van de Toolkit
om ze te wissen en door te gaan. Routinegebeurtenissen (maaibeurt gestart, op het laadstation, instellingen weggeschreven) gaan
naar het **[Gebeurtenislogboek](Advanced-Data-Tab-nl)** zonder je te storen.

Elke actie die ertoe doet (Starten, Annuleren, Laadstation) vraagt eerst om een korte bevestiging, en
bevestigingen verschijnen **midden op het scherm**, zodat ze nergens achter kunnen verdwijnen.

## Maaierinstellingen — naast de kaart ✂️

De vier instellingen waarmee elke maaibeurt wordt gemaaid staan in hun eigen kolom **rechts van de kaart** op een
breed scherm (eronder op een telefoon): **Maaihoogte**, **Messnelheid** (Eco / Standaard / Power / Turbo
als vier knoppen), **Maaisnelheid** en **Baanafstand**. **Opslaan** vraagt **Geselecteerde zones** of **Alle zones**
als er zones geselecteerd zijn; zonder selectie slaat het op voor alle zones *(v2.10.3)*. Het leest de waarden terug van
de maaier voordat het zegt dat ze zijn overgenomen. Zolang de **Tabel**-weergave van Maai-instellingen wordt getoond *(v2.14.5)*, is deze kolom
verborgen — haar vier instellingen zijn de eerste kolommen van de tabel — en nemen de kaart en de tabel de volle breedte; tijdens
een maaibeurt blijft alleen **Alleen deze maaibeurt** staan. Ze komt terug zodra je naar Formulier wisselt of het paneel sluit.

### Alleen deze maaibeurt *(v2.13.1)* ✅

Terwijl een maaibeurt bezig is, staat bovenaan Maaierinstellingen een vak **Alleen deze maaibeurt**: **Maaihoogte**, **Messnelheid**
en **Maaisnelheid** voor de maaibeurt die loopt — elke zone erin — zonder je opgeslagen zone-instellingen aan te raken. Het zijn
de instellingen „taak in uitvoering” van de officiële app. Druk op **Toepassen op deze maaibeurt**: is de maaier aan het maaien, dan
**pauzeert de Toolkit hem, voert de wijziging door en hervat**; is hij al gepauzeerd, dan wordt de wijziging doorgevoerd en **blijft hij gepauzeerd**
tot jij hem hervat wanneer je er klaar voor bent. Het vak zegt of de maaier de wijziging **heeft geaccepteerd of geweigerd** — de maaier beslist,
de Toolkit zegt nooit zomaar „verzonden”. Een maaier die op een storing is gestopt, moet eerst worden gewist.

## Maai-instellingen ✂️

Het vak **Maaien & plannen** — onder de kaart op een breed scherm, na Maaierinstellingen op een telefoon —
bevat de knop **Maaiparameters**, **Maaibeurt inplannen**, **Multi-pass (inhalen)** en **Maaihoekverschuiving
aanpassen**. Maaiparameters opent al het andere over *hoe* hij maait, in vier groepen die
open- of dichtklappen met de ▸ naast hun namen — **Maaipatroon** (patroon, hoek,
maaivolgorde, live streeppatroonvoorbeeld), **Obstakels**, **Rand** (randrondes en richting) en
**Doorgang-instellingen**. Elke groep onthoudt of je hem open hebt gelaten, op dit apparaat. Eén
**Opslaan**-knop bewaart wat je hebt gewijzigd, en de maaier gebruikt het vanaf je volgende maaibeurt.

**Formulier of Tabel** *(v2.13)*: de schakelaar bovenaan Maai-instellingen. **Formulier** is het paneel dat hierboven is beschreven.
**Tabel** toont elke zone als een rij en elke maai-instelling als een kolom, met bovenaan een rij **Alle zones**, zodat
je zones kunt vergelijken en er meerdere tegelijk kunt wijzigen — druk op Opslaan en elke gewijzigde cel gaat naar zijn zone, een wijziging in
de rij Alle zones naar elke zone. De eigen waarde van een zone is groen gemarkeerd, een niet-opgeslagen cel oranje (een teller naast de
schakelaar zegt hoeveel), en de kruishoek wordt alleen op een Schaakbord-rij getoond. Tik op de naam van een kolom (op een telefoon de naam van een
instelling) om de zones daarop te **sorteren**, en tik nog eens om de volgorde om te keren *(v2.14.5)*; of sleep een zone aan haar **⇅**-greep om
haar te zetten waar je wilt. De volgorde wordt onthouden voor elke browser en telefoon en verandert niet de volgorde waarin de maaier
maait. Houd de muis boven de naam van een zone of tik erop om **haar maailijnen** te zien onder de hoek die de tabel toont; terwijl je haar Maaihoek,
Patroon of Kruishoek wijzigt, staat de afbeelding naast het vak en volgt ze wat je typt — op een telefoon boven het
toetsenbord *(v2.14.5)*. Op een telefoon kantelt het raster zijwaarts met de namen van de instellingen vastgezet; in de Vlootmodus krijgt elke
maaier zijn eigen tabel. De keuze wordt onthouden.

Er is één regel die bepaalt of een instelling voor specifieke zones of voor alles wordt opgeslagen, en
die is de moeite waard om te begrijpen voordat je iets verandert:

👉 **[Maai-instellingen uitgelegd](Cutting-Settings-Explained-nl)**

## Multi-pass-maaibeurt (inhalen) ⧉ 🧰

Voor hoog of verwilderd gras: maai de gekozen zones **meerdere keren in één run**, elke beurt op
zijn **eigen maaihoogte**, zodat je het gras stap voor stap omlaag brengt in plaats van het te scalperen.

- Zet **⧉ Multi-pass (inhalen)** aan onder de kaartknoppen.
- Sleep **Aantal beurten** (1–9) — er verschijnen evenveel maaihoogtebalken, één per beurt.
- Vink eventueel **Elke beurt onder een andere hoek maaien** aan voor een mooier kruiselings resultaat.
- **Rand (omtrek)** bepaalt wanneer de rand wordt gemaaid: **Elke beurt (aanbevolen)** (standaard),
  **Alleen eerste beurt** of **Alleen laatste beurt**.
- Elke beurt kan ook zijn eigen **baanafstand**, **maaisnelheid**, **messnelheid** en
  **patroon** hebben — niet alleen de hoogte. Elke beurt wordt op de maaier ingesteld en bevestigd voordat hij begint
  te maaien, en als een beurt niet ingesteld kan worden, **stopt de run en vertelt hij welke instelling mislukte**
  in plaats van te maaien met de instellingen van de vorige beurt.
- Druk op **Maaien starten**. Het draait **op je computer** — je kunt de pagina sluiten. De voortgangskaart
  toont **Beurt X/N** en het totale percentage.
- **Hij rijdt tussen de beurten niet naar huis.** Normaal keert de maaier terug naar het laadstation zodra een maaibeurt
  klaar is; tussen twee beurten maait die rit niets, dus de Toolkit pakt de volgende beurt op vanaf de plek waar
  de maaier staat. Als de accu echt bijna leeg is, mag hij zoals gewoonlijk gaan opladen.
- Je opgeslagen maaihoogte en hoek worden **automatisch teruggezet** wanneer de run klaar is of wordt
  geannuleerd.
- **Niet storen-uren** *(v2.13)*: als ze midden in een run beginnen, wordt de eigen taak van de maaier met rust gelaten (de maaier parkeert
  voor de uren), de volgende beurt wacht tot ze voorbij zijn, en als de maaier een paar minuten nadat ze voorbij zijn niet uit zichzelf
  is verdergegaan, stuurt de Toolkit hem weer op pad om af te maken. Het Gebeurtenislogboek zegt wanneer de uren begonnen.

## Meerdere kaarten gebruiken 🧩 🧰

Leg de zones van een andere opgeslagen kaart over de huidige heen, tik zones op **beide** kaarten aan in de
volgorde die je wilt, en maai ze allemaal in één run. Beide kaarten moeten hetzelfde laadstation en RTK-basisstation gebruiken,
zodat ze op elkaar passen. De officiële app kan helemaal niet over meerdere kaarten heen maaien.
Zie **[Kaarten, zones en back-ups](Maps-Zones-and-Backups-nl)**.

## Veiligheid met meerdere maaiers 🔒 🧰

Heb je meer dan één maaier, dan wordt de kaart van elke maaier apart gehouden. Bij het wisselen van maaier zie je
**„Huidige kaart van deze maaier laden…”** totdat de eigen live kaart van die maaier is binnengekomen, zodat een
commando nooit tegen de kaart van een andere maaier kan worden verstuurd — iets waardoor een robot zijn
positie zou kunnen kwijtraken.

## Afronding, geschiedenis en meldingen 🧰

- **Nauwkeurige afronding.** Als een maaibeurt eindigt, leest de Toolkit het **eigen eindverslag van de
  maaier** — zodat je het exacte percentage krijgt en of hij **Voltooid** of
  **Geannuleerd** is, geen schatting. Elke afgeronde maaibeurt (percentage, oppervlakte, looptijd) wordt opgeslagen in
  je geschiedenis.
- **Meldingen** op het moment dat de maaier begint te maaien, pauzeert, hervat, terug naar het
  laadstation gaat of begint op te laden — plus de eigen meldingen van de maaier, zoals regen gedetecteerd → terug naar het
  laadstation, laadproblemen en nieuwe firmware beschikbaar.

## Live diagnose 🧰

Onder de kaart: **motor- en messtatus** (oververhitting, blokkering/weerstand, overstroom, vastgelopen,
optillen/kanteling) in gewone taal, plus **RTK/GPS**- en **netwerk/mobiele** uitlezingen. De volledige set
staat in **[Geavanceerde gegevens](Advanced-Data-Tab-nl)**.
