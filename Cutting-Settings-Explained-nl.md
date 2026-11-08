🌐 [🇬🇧 English](Cutting-Settings-Explained) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt) · [🇨🇳 简体中文](Cutting-Settings-Explained-zh) · [🇵🇱 Polski](Cutting-Settings-Explained-pl) · [🇭🇷 Hrvatski](Cutting-Settings-Explained-hr) · [🇸🇮 Slovenščina](Cutting-Settings-Explained-sl) · [🇳🇴 Norsk bokmål](Cutting-Settings-Explained-nb) · [🇲🇾 Bahasa Melayu](Cutting-Settings-Explained-ms) · [🇮🇳 தமிழ்](Cutting-Settings-Explained-ta)

# Maai-instellingen uitgelegd

Open **Maai-instellingen** vanaf de kaart op het **[tabblad Overzicht](Overview-Tab-nl)**. Alles bestaat uit
schuifregelaars (handig op een telefoon), met een **livevoorbeeld van de maaihoek** dat de maaibanen op je
zones tekent terwijl je sleept.

Eén **Opslaan**-knop slaat op wat je hebt gewijzigd, en je keuzes worden **onthouden** —
ze springen niet terug naar oude waarden en overleven een nieuwe browser.

**Tabelweergave** *(v2.13)*: de schakelaar **Formulier / Tabel** bovenaan toont elke zone als een rij en elke instelling als een
kolom, met bovenaan een rij **Alle zones**. Wijzig de cellen die je wilt en druk op Opslaan — elke gewijzigde cel gaat naar zijn
zone, een wijziging in de rij Alle zones naar elke zone. De eigen waarde van een zone is groen gemarkeerd, een niet-opgeslagen cel oranje. Tik op de
naam van een kolom (op een telefoon de naam van een instelling) om de zones daarop te sorteren, of sleep een zone aan haar **⇅**-greep (een
weergavevolgorde; het verandert niet de volgorde waarin de maaier maait). Houd de muis boven de naam van een zone of tik erop om haar maailijnen te zien; ze volgen
de hoek terwijl je die typt *(v2.14.5)*.

> **Niets hier verandert een maaibeurt die al bezig is.** *(v1.47.1)* De maaier slaat deze
> instellingen op en gebruikt ze vanaf de **volgende** maaibeurt — zo werkt de machine, het is geen beperking
> van de Toolkit. Wil je een andere instelling proberen op gras dat je nu aan het maaien bent: stop de maaibeurt, sla op en
> start hem opnieuw. Eerdere versies hadden een knop **Toepassen op maaier** die iets anders suggereerde; die is
> verwijderd, samen met de splitsing in „live”- en „kaart”-instellingen.

---

## 🔑 De ene regel die bepaalt waar een instelling terechtkomt

> **Niets geselecteerd → de instellingen zijn GLOBAAL, voor alle zones.**
> **Zones geselecteerd op de kaart → alleen de waarden die AFWIJKEN van de globale worden de aangepaste
> instellingen van die zones.** Al het andere blijft de globale instellingen volgen.

Dat is dezelfde regel die de officiële app gebruikt. Hij geldt voor hoogte, snelheid, hoek, patroon, kruismaaien,
baanafstand, rand en obstakelinstellingen.

**Meerdere zones geselecteerd — elke zone houdt de zijne** *(v2.8.5)*: bij elke instelling staat **Aangepast** (de eigen
instelling van de zone, opgeslagen op de maaier), **Globaal** (de zone volgt de globale) of **Gemengd** (de geselecteerde
zones verschillen — elke zone houdt de zijne tot je die instelling wijzigt). **↺ Globaal gebruiken** zet één instelling
van de geselecteerde zones terug naar de globale; er wordt eerst om bevestiging gevraagd.

**Opslaan vraagt één ding** *(v2.10.3)*: met geselecteerde zones — **Geselecteerde zones** (alleen die zones krijgen de instellingen) of
**Alle zones** (elke zone krijgt de instellingen die je hebt gewijzigd, ook een zone die voor een daarvan een eigen waarde had; zijn
overige eigen instellingen blijven). Zonder selectie gaat Opslaan zonder vragen naar alle zones. Alleen de instellingen die je hebt gewijzigd
worden geschreven, en het antwoord van de maaier wordt teruggelezen.

**Wat je wijzigt blijft zoals je het instelt** *(v2.12.1)*: het paneel wordt vaak ververst — een nieuwe melding van de maaier, een nieuwe
selectie — en het schildert nooit over een instelling heen die je aan het bewerken bent; de andere instellingen blijven de maaier volgen. Alleen Opslaan,
of de pagina opnieuw laden, laat je bewerking los. Een opslag voor **Alle zones** wordt zone voor zone met de maaier bevestigd, en het paneel
toont de nieuwe waarde meteen.

**Maaien met wijzigingen die je niet hebt opgeslagen** *(v2.10.3)* vraagt **Maaien met wijzigingen** (alleen deze maaibeurt — je opgeslagen instellingen
komen daarna terug), **Maaien zoals opgeslagen** (je wijzigingen blijven onopgeslagen), **Opslaan voor geselecteerde zones & maaien** (alleen met geselecteerde
zones) of **Opslaan voor alle zones & maaien**, en de laatste regel noemt de zones die hij gaat maaien. Een opslag verandert nooit welke
zones worden gemaaid: alle zones worden alleen gemaaid als er geen is geselecteerd. Zonder onopgeslagen wijzigingen vraagt Maaien gewoon
**Beginnen met maaien?** en elke zone maait met zijn opgeslagen instellingen.

**De zone-instellingen op de maaier zijn de waarheid** *(v2.8.5)*. De Toolkit en de officiële app lezen en schrijven
dezelfde globale configuratie en dezelfde configuraties per zone op de maaier. Een wijziging in de officiële app
verschijnt vanzelf in de Toolkit zodra de maaier zijn kaart weer verstuurt — er is geen waarschuwing meer dat ze het
„oneens” zijn. Een wijziging die op een bezige maaier wacht, wordt bewaard tot de maaier hem overneemt.
**Messnelheid** wordt per zone op de maaier opgeslagen en wordt tijdens het maaien niet gewijzigd.

Zones met verschillende instellingen **maaien samen in één run** — elke zone draagt zijn eigen instellingen
op de maaier, dus de run hoeft niet opgesplitst te worden.

Instellingen per zone worden ✅ **op de maaier opgeslagen**: baanafstand, patroon, kruismaaihoek, maaivolgorde,
randrondes en -richting, rondes om verboden zones, obstakeldetectie, rand volgen, uitworp naar buiten,
maaihoogte, maaisnelheid en messnelheid worden allemaal opgeslagen in de zone die je hebt geselecteerd. Zones die je
niet hebt aangepast, volgen je globale instellingen en veranderen ermee mee. **Kaartconfiguratie scannen (baanafstand enz.)**
(Geavanceerde gegevens → Firmware-veldscan) toont per zone wat hij zelf opslaat en waarmee hij gaat maaien.

---

## De maai-instellingen ✅

Dit zijn echte instellingen van de maaier, dus de officiële Lymow-app ziet ze ook. Ze worden allemaal gebruikt vanaf
je volgende maaibeurt.

| Instelling | Opmerkingen |
|---|---|
| **Maaihoogte** | De hoogte van het maaidek. |
| **Maaisnelheid** | Hoe snel hij rijdt tijdens het maaien. |
| **Baanafstand** | **25 / 30 / 35 cm** — de waarden die de maaier accepteert. |
| **Messnelheid** | **Eco · Standaard · Power · Turbo**, weergegeven als vier knoppen met jouw instelling gemarkeerd *(v1.47.1)* — zie hieronder. |

**Rijden door doorgangen** staat onderaan het paneel onder een eigen kopje: **Maaidekhoogte in doorgang**,
**Obstakeldetectie in doorgang** (standaard **Slim**) en **Omniwielen omhoog op doorgangen**. Deze configureren
de doorgangen zelf en gelden dus voor de hele machine — ze zijn van toepassing of je nu zones hebt
geselecteerd of niet. Ze worden door de Toolkit opgeslagen en **bij elke start van een maaibeurt opnieuw toegepast**, zodat ze niet
stilletjes kunnen terugvallen op de standaardwaarden van de maaier.

### Messnelheid is een niveau, geen toerental

De maaier kent **vier messniveaus** — **Eco**, **Standaard**, **Power** en **Turbo**. Sinds
v1.47.1 zijn het vier knoppen over de breedte van het paneel, waarbij het niveau dat je hebt ingesteld gemarkeerd is, zodat je
je messnelheid ziet zonder iets te hoeven openen.

De Toolkit toont bewust alleen de namen. Eerdere versies boden een rpm-getal (3000–6000) aan,
dat de maaier afkapte op zijn maximum — waardoor het mes **altijd op Turbo** draaide,
wat je ook instelde. Dat is opgelost; als je in een oude versie een rpm-waarde had ingesteld, wordt die omgezet naar
het bijpassende niveau.

(Het **gemeten** toerental waarmee het mes werkelijk draait, is een aparte, echte meting — je vindt het bij
**[Geavanceerde gegevens](Advanced-Data-Tab-nl)** onder diagnose.)

### Messnelheid per zone ✅

Je kunt een messniveau **per zone** instellen; het wordt op de maaier opgeslagen bij de andere instellingen van
die zone, klaar voor de volgende maaibeurt van die zone.

---

## De kaartinstellingen ✅ *(worden in de kaart opgeslagen als er geen zones zijn geselecteerd)*

Deze worden in de kaart zelf geschreven, op dezelfde zorgvuldige manier als de officiële app dat doet:

> **De maaier moet inactief zijn**, en **alleen wat je hebt gewijzigd wordt geschreven** (lezen-samenvoegen-schrijven) — zodat
> het opslaan van één instelling nooit per ongeluk de andere kan resetten.

| Instelling | Opties |
|---|---|
| **Maaihoek** | **Geoptimaliseerd**, of een vaste hoek van 0–180° — ook met kruismaaien aan (v2.12.0) |
| **Kruishoek** | De kruisingshoek die Schaakbord gebruikt, ten opzichte van de eerste beurt |
| **Kleur kruismaaispoor** | De kleur waarmee de kaart de kruisende beurt tekent (v1.47) |
| **Verfdekking** | Hoe doorzichtig die kleur is (20–100%), zodat je de twee beurten kunt vergelijken (v1.47) |
| **Baanafstand** | **25 / 30 / 35 cm** (de waarden die de maaier accepteert) |
| **Maaivolgorde** | **Binnenkant eerst**, **Rand eerst** of **Alleen binnenkant** |
| **Randrondes** | Hoeveel rondes langs de rand |
| **Randrichting** | **Met de klok mee**, **Tegen de klok in** of **Willekeurig** |
| **Randrondes verboden zone** | Rondes om verboden zones |
| **Obstakels ontwijken** | **Geen**, **Alleen aanraken**, **Slim** of **Slim (onkruid ontwijken tijdens het rijden)** |
| **Obstakeldetectie langs de rand** | **Geen**, **Alleen aanraken** of **Slim** |
| **Nauwkeurig de rand volgen** | Aan/uit |
| **Uitworp naar buiten uit** | Aan/uit |

**Elk van deze wordt na het schrijven op de maaier bevestigd** — ook instellingen die op „uit" of nul
staan. Dat is belangrijk: die gingen vroeger stilletjes verloren onderweg naar de
maaier, waardoor „Rand eerst" kiezen (of iets uitzetten) leek te worden opgeslagen, maar nooit
werkelijk werd toegepast. Als een schrijfactie niet wordt bevestigd, zegt de Toolkit dat in plaats van succes te melden.

---

## 🎨 Maaipatroon ✅

| Patroon | Wat het doet |
|---|---|
| **Zigzag** | Het standaard heen-en-weer. |
| **Schaakbord (kruismaaien)** | Kruismaaien / schaakbordpatroon — twee kruisende beurten, onder de kruisingshoek die jij kiest. |
| **Adaptieve zigzag** | Zigzag die zich aanpast aan de vorm van de zone. |

Het schaakbordpatroon wordt verstuurd met precies de combinatie van instellingen die de maaier nodig heeft om
beide kruisende beurten correct te maaien — geverifieerd op een echte machine. Als Schaakbord bij jou eerder nooit
leek te werken, is dit de reden.

### Zien wat de kruisende beurt heeft gemaaid *(v1.47)*

Bij kruismaaien wordt dezelfde zone **twee keer, in twee richtingen** gemaaid. Beide werden vroeger in hetzelfde
groen getekend, dus je kon niet zien of de tweede beurt een strook had gemist.

De kruisende beurt wordt nu in **een eigen kleur** getekend — standaard oranje — bovenop de eerste.
Overal waar hij nog niet is geweest, is eronder nog steeds als gemaaid te zien, zodat een gemiste strook opvalt terwijl
je er nog iets aan kunt doen.

Zowel de kleur als **Verfdekking** (hoe doorzichtig hij is) staan direct naast het selectievakje **Kruismaaien**, hier en
in het multi-pass-paneel. Het is één instelling: wijzig hem op de ene plek en de andere volgt. Zet
**Verfdekking** lager om de eerste beurt door de tweede heen te zien en ze te vergelijken.

Beide kleuren blijven na de maaibeurt op de kaart staan — na een voltooide maaibeurt, een geannuleerde, en een terugkeer
naar het laadstation. Een nieuwe maaibeurt starten wist de verf **alleen voor de zones die die maaibeurt echt gaat maaien**;
al het andere blijft zoals je het hebt achtergelaten. De knop 🗑️ wist nog steeds alles voor die maaier.

> **Opgelost in v1.47.1:** in v1.47.0 kon deze kleur verschijnen bij een maaibeurt die **geen** kruismaaibeurt was —
> de kaart tekende groen terwijl de maaier maaide, en kleurde daarna een deel ervan achter de machine oranje. Hij
> zag een gewone overgang tussen beurten (van de binnenkant naar de randrondes, of doorgaan naar de volgende
> zone) aan voor het begin van een kruisende beurt. De kruiskleur wordt nu alleen gebruikt waar de zone
> werkelijk op kruismaaien staat. Heb je hierdoor oranje op je kaart, dan verdwijnt dat vanzelf bij het bijwerken — je
> maaidekking wordt er niet door beïnvloed.

---

## ⧉ Multi-pass (inhaal)maaibeurt 🧰

Voor hoog of verwilderd gras — maai dezelfde zones meerdere keren in één run, zodat het gras geleidelijk
korter wordt in plaats van gescalpeerd. Alle details staan op de pagina **[tabblad Overzicht](Overview-Tab-nl)**.

**Elke beurt heeft zijn eigen drie instellingen:**

| Per beurt | |
|---|---|
| **Maaihoogte** | hoe laag die beurt gaat |
| **Maaisnelheid** | langzamer maait beter in dik gras en is zachter voor de messenmotor |
| **Messnelheid** | Eco / Standaard / Power / Turbo voor die beurt |
| **Baanafstand** | hoe ver de banen van die beurt uit elkaar liggen (25/30/35 cm) — begin breder om het grootste deel weg te halen, en eindig smaller |

Zo kan een run van twee beurten de eerste beurt langzaam op Turbo en 10 cm (4") doorkruipen, en daarna sneller en stiller afmaken
op 5 cm (2"). Je normale instellingen worden automatisch teruggezet als de run klaar is.

**Zones groter dan één acculading werken.** Als de accu halverwege een beurt leegraakt, gaat de maaier naar het laadstation,
laadt op en maakt die beurt zelf af (zijn gedrag Opladen & hervatten) — de run blijft staan
en de volgende beurt wordt pas verstuurd als de huidige beurt echt is afgelopen. Het Overzicht toont
„Multi-pass · Beurt 1/2 in de wacht” zolang hij wacht. Staat Opladen & hervatten uit op de maaier,
dan wacht de run bij het laadstation tot je de onafgemaakte beurt zelf hervat.

**Niet storen-uren werken ook** *(v2.13)*. Als ze midden in een run beginnen, parkeert de maaier ervoor met zijn maaibeurt
onafgemaakt; de Toolkit laat die taak met rust, houdt de volgende beurt vast tot de uren voorbij zijn, en als de maaier een paar minuten
nadat ze voorbij zijn niet uit zichzelf is verdergegaan, stuurt hij hem weer op pad om af te maken. Het Gebeurtenislogboek zegt wanneer de uren
begonnen.

### Een beurt kruismaaien

Stel het **in het multi-pass-paneel zelf** in, onder Rand (omtrek) — vink **Kruismaaibeurt (schaakbord)
toevoegen** aan en kies:

- **Alleen laatste beurt** — de gebruikelijke keuze. De gewone beurten maken het gras korter; de laatste beurt wordt
  kruisgemaaid op je uiteindelijke hoogte.
- **Alleen eerste beurt**
- **Elke beurt**

De kruisingshoek stel je daar ook in. Sinds v2.12.0 houdt een kruismaaibeurt de streephoek die je
hebt gekozen (Geoptimaliseerd of je eigen hoek) — de kruisingshoek is ten opzichte van die eerste beurt, zoals de officiële app
3.0.10 het doet. Je normale patroon wordt hersteld zodra de run klaar is.

**Maaihoek** laat de niet-kruisende beurten een vaste hoek gebruiken, ook terwijl je
kruismaait, en **Elke beurt onder een andere hoek maaien** waaiert de beurten uit *vanaf* jouw hoek (niet
vanaf 0°). Dat vakje is alleen niet beschikbaar als er niets is om vanaf te draaien — een Geoptimaliseerde hoek zonder
kruismaaibeurt.

## 🔄 Maaihoekverschuiving aanpassen — nooit twee keer dezelfde strepen leggen 🧰

Naast **Multi-pass** op het tabblad Kaart staat **Maaihoekverschuiving aanpassen**. Zet het aan en de maaier
**verschuift zijn maaihoek na elke voltooide maaibeurt een beetje**, zodat hij nooit twee keer achter elkaar in dezelfde
richting maait — het resultaat wordt gelijkmatiger en sporen zijn minder waarschijnlijk.

Het werkt **per zone, precies zoals elke andere maai-instelling**: **selecteer zones** op de kaart om het
alleen voor die zones in te stellen, of **selecteer niets** om de **standaard voor elke andere zone** in te stellen. Een zone
die je hebt aangepast, wint altijd van de standaard.

- **Draai elke maaibeurt met** — hoeveel graden elke maaibeurt wordt verschoven (**1–179°**). De hoek loopt rond bij 180°.
- Een zone die op **Geoptimaliseerd** staat, draait vanaf de richting die de maaier zou kiezen, zodat zelfs zones met
  automatische hoek variëren.
- **Schaakbord**- en **Adaptieve zigzag**-zones blijven ongemoeid — die patronen kiezen hun eigen
  richting.
- **Draaiing resetten** zet elke betrokken zone terug op zijn oorspronkelijke hoek; de draaiing gaat daarna vanaf daar verder.

Het draait **in plaats van** een Multi-pass-inhaalmaaibeurt, niet ernaast. De **[planner](Calendar-and-Scheduling-nl)**
heeft hetzelfde idee voor terugkerende maaibeurten: **Maaihoek elke beurt draaien** laat je nu de draaiing
per beurt kiezen (1–179°) in plaats van een vaste 30°.

## Praktische recepten

**„Mijn gras is uit de hand gelopen.”**
Multi-pass, 3 beurten, de hoogte stapsgewijs omlaag (bijv. hoog → midden → je normale hoogte), vink
*Elke beurt onder een andere hoek maaien* aan, Rand = *Alleen laatste beurt*.

**„Ik wil strepen die geen patroon in het gazon slijten.”**
Zet op het tabblad Kaart **Maaihoekverschuiving aanpassen** aan en kies hoeveel graden elke maaibeurt moet verschuiven; of gebruik voor
geplande maaibeurten in de **[planner](Calendar-and-Scheduling-nl)** de optie **Maaihoek elke beurt draaien**
met de draaiing die je wilt.

**"Eén zone is ruig en één is een pronkstuk."**
Selecteer de ruige zone → stel een hogere maaihoogte, messnelheid Power en bredere baanafstand in → Opslaan → **Geselecteerde zones**.
Selecteer de andere zone → stel je normale instellingen in → Opslaan → **Geselecteerde zones**. Beide zones maaien in één run, elk met
zijn eigen instellingen.

**„Hij scalpeert bij de rand.”**
Probeer **Nauwkeurig de rand volgen** uit en minder randrondes, en controleer de maaihoogte specifiek in
die zone.

**„Het schaakbordpatroon is niet te zien.”**
**Maaipatroon** = **Schaakbord (kruismaaien)**, en stel een **kruishoek** in die duidelijk afwijkt van de hoofdmaaihoek
(45–90° verschil komt het best uit).


## Een patroon dat je nooit hebt gekozen verschijnt in de voorbeelden?

De maaier houdt zijn instellingen vast tot iets ze overschrijft — dus een kruismaaibeurt die je lang geleden
hebt ingesteld (in de Toolkit of de officiële app) kan nog steeds OPGESLAGEN zijn op de maaier, ook al kiest niets
in de Toolkit hem. Sinds v1.51.1 tonen de voorbeelden en het patroonvak die opgeslagen
toestand eerlijk. Om hem te wissen: deselecteer alle zones, open Maaiparameters, kies **Zigzag**,
**Opslaan** — de maaier wordt overschreven en elk voorbeeld is weer schoon, blijvend.
