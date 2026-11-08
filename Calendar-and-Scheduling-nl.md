🌐 [🇬🇧 English](Calendar-and-Scheduling) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt) · [🇨🇳 简体中文](Calendar-and-Scheduling-zh) · [🇵🇱 Polski](Calendar-and-Scheduling-pl) · [🇭🇷 Hrvatski](Calendar-and-Scheduling-hr) · [🇸🇮 Slovenščina](Calendar-and-Scheduling-sl) · [🇳🇴 Norsk bokmål](Calendar-and-Scheduling-nb) · [🇲🇾 Bahasa Melayu](Calendar-and-Scheduling-ms) · [🇮🇳 தமிழ்](Calendar-and-Scheduling-ta)

# 🗓️ Kalender en planning

Het tabblad dat de officiële app niet heeft: een echte kalender met je maaigeschiedenis, een versheidskaart die
je vertelt wat aan de beurt is, en een planner met regels die de maaier zelf niet kan.

> ### 🖥️ Schema's gaan af vanaf *je computer*
> Deze geavanceerde regels — meerdere beurten na elkaar op één dag, even/oneven dagen, instellingen per taak, meerdere kaarten,
> hoekrotatie — bestaan niet op de maaier, dus de Toolkit start elke maaibeurt op het juiste moment
> vanaf de machine waarop hij is geïnstalleerd. **De webpagina hoeft niet open te staan**, maar het
> programma moet wel draaien. Als de Toolkit uit is (of de computer slaapt) op het
> geplande tijdstip, start die maaibeurt niet. Op Windows en Linux stellen de installatieprogramma's dit in als een
> altijd-aan achtergrondservice; Docker en Home Assistant regelen het door de container te draaien.

## Kalender met maaigeschiedenis 🧰

Een **Dag / Week / Maand**-kalender van je **voltooide maaibeurten**, opgehaald uit de echte maaigeschiedenis
van je Lymow-account — dezelfde gegevens die de officiële app gebruikt.

Elke dag laat zien welke zones zijn gemaaid. Tik erop om te zien:

- **voltooiing in %**, **oppervlakte**, **looptijd** en **accuverbruik**
- een **miniatuur van het exacte pad dat de maaier heeft gereden**, met de echte **maaihoek** van elke zone
  erop getekend

**Alles wordt per zone bijgehouden.** Elke zone in een maaibeurt krijgt zijn eigen groene/oranje/rode versheidskleur
— dagen sinds *die* zone voor het laatst is gemaaid, gerekend vanaf vandaag — en de kleur van het item als geheel volgt
zijn **meest achterstallige zone**. Zo kan een zone die gisteren opnieuw is gemaaid groen zijn binnen de maaibeurt van vorige week.

Maaibeurten krijgen het label **Voltooid** of **Onderbroken**, en **alleen echt voltooide maaibeurten tellen mee**
voor versheid en geschiedenis.

## 🌱 Versheidsoverlay

Op de kaart kleurt de schakelaar **Versheid** elke zone naar **hoe lang geleden hij voor het laatst volledig is
gemaaid**:

- 🟢 **groen** — onlangs gemaaid
- 🟠 **oranje** — bijna aan de beurt
- 🔴 **rood** — achterstallig, of nog nooit gedaan

Jij stelt de drempels in dagen in. Het is de snelste manier om te zien wat als volgende gemaaid moet worden. Beweeg over een zone
voor een 🗓 **„Laatst gemaaid”**-datum.

Zet **Geavanceerd** aan om **elke maaier op je account** mee te nemen, zodat bij een gedeelde zone telt
welke maaier hem het laatst heeft gemaaid.

> **Hij gokt nooit.** Versheid rekent alleen zones mee die een **voltooide** maaibeurt daadwerkelijk
> heeft gemeld te hebben gemaaid. Een maaibeurt zonder zonelijst kleurt *niets* — de Toolkit gaat niet
> uit van „hij heeft waarschijnlijk alles gedaan”. Daarom kan een zone rood blijven tot een maaibeurt hem echt
> bestrijkt.

Je aan/uit-keuze wordt onthouden en opnieuw gecontroleerd elke keer dat je verbindt of van maaier wisselt.

> ### ⏳ Waarom de eerste keer laden even duurt
> De Kalender en Versheid zijn niet nep — ze lezen je **echte maaigeschiedenis uit de Lymow-
> cloud**, pagina voor pagina, plus de details per maaibeurt voor elke beurt. De Toolkit doet dat zo snel
> als hij kan (één hergebruikte verbinding, caching, parallel laden) en **warmt allebei op zodra je
> verbindt**, zodat ze meestal klaarstaan voordat je ze opent. Een net afgeronde maaibeurt verschijnt
> meteen. Maar bij een eerste keer openen, of een trage internetverbinding, kun je een korte laadindicator verwachten. Als je de
> Toolkit laat draaien, blijft hij warm.

## 📅 De planner

Begin met **Maaibeurt inplannen** op het tabblad Overzicht of Kalender.

**Wanneer hij start** *(v2.9.2)*: een geplande maaibeurt wacht tot de accu het hervatniveau van **Opladen & hervatten** bereikt
(**80%** als automatisch Opladen & hervatten uit staat) en start, met **Niet storen** aan, alleen binnen de uren van **Starttijd – Eindtijd**
— of automatisch Opladen & hervatten nu aan of uit staat *(v2.12)*. Met Niet storen uit mag hij op elk uur starten. Als die uren voor die dag op zijn, wordt de maaibeurt **overgeslagen** en krijg je een melding (gebeurtenislogboek en telefoonmelding). Een
start waar de maaier niet op reageert, wordt opnieuw geprobeerd.

**Zonevolgorde** *(v2.9.2)*: **Zones kiezen…** zet je zones in de **Maaivolgorde** waarin je ze aanvinkt; sleep er een om hem te verplaatsen.
Zones op andere opgeslagen kaarten worden kaart voor kaart gemaaid, in de volgorde waarin elke kaart voor het eerst voorkomt.

### Herhaalregels

- **Eenmalig (een datum)**, **Wekelijks (dagen)** of **Even dagen** / **Oneven dagen**.
- **Meerdere maaibeurten op dezelfde dag**, die **na elkaar** draaien — de volgende start wanneer
  de vorige klaar is. (De duur van een maaibeurt is vooraf niet te weten, dus aaneenschakelen is de
  enige manier om dit correct te doen.)

### Instellingen per taak

Elke geplande taak kan zijn eigen maaihoogte, maaisnelheid, messnelheid, patroon, baanafstand,
randrondes en -richting, obstakel- en doorgangsinstellingen, maaihoek en schaakbordinstellingen
hebben — of gewoon je opgeslagen instellingen gebruiken. Zie
**[Maai-instellingen uitgelegd](Cutting-Settings-Explained-nl)**.

> ⚠️ **Controleer de messnelheid van schema's die vóór v1.45.2 zijn gemaakt.** De lijst met messnelheden hier gebruikte een
> oudere nummering, dus wie **Power** koos, plande eigenlijk **Eco**, en **Turbo** plande
> **Standaard**. Dat is opgelost — maar een schema dat met de oude lijst is opgeslagen, is niet te onderscheiden van een
> correct schema, dus het leest als Eco of Standaard totdat je de taak opent en de snelheid opnieuw kiest.

### Handige extra's

- **Maaihoek elke beurt draaien** met een waarde die jij kiest (1–179°, was vast 30°),
  zodat hij niet elke keer precies dezelfde strepen legt — beter voor het gazon en minder zichtbare slijtage.
- **Plan over meerdere kaarten** in één taak.
- **Sla** één keer over, of **verwijder** een hele reeks.
- Een lopende geplande maaibeurt kan **veilig worden gestopt** — hij gaat eerst naar het laadstation als dat het juiste
  is om te doen.

### Hij kent ook de schema's uit de officiële app

De Toolkit **leest de schema's die je in de officiële Lymow-app hebt gemaakt**, toont ze op de
kalender, **waarschuwt je als een ervan overlapt met een Toolkit-maaibeurt**, en kan een schema uit de
officiële app voor je **verwijderen**. Zo voorkom je het klassieke probleem van twee planners die om dezelfde
maaier vechten.

*(v2.9.2)* Ze draaien op de maaier zelf, dus de regels van de Toolkit (laden, uren) gelden niet voor ze — de kalender zegt dat
ook. Open er een en druk op **✎ Bewerken in de Toolkit**: als je opslaat, wordt het een Toolkit-schema en wordt het uit de
Lymow-app verwijderd. De Toolkit controleert bij de maaier dat het verwijderd is, zodat het nooit twee keer draait; als de maaier dat niet bevestigt,
blijft je Toolkit-kopie uitgeschakeld en krijg je een melding. Elke zone maait met zijn eigen opgeslagen maai-instellingen.

*(v2.8.1)* Als je de kalender opent, worden ze opnieuw van de maaier gelezen, en een regel onder de kalender zegt wanneer ze
voor het laatst zijn gelezen (**📱 Schema's uit de officiële app: 2 min geleden van de maaier gelezen**). **Maaibeurten annuleren die de Toolkit niet heeft
gestart** (Waarschuwingen & fouten) annuleert nooit een maaibeurt die door een van deze schema's is gestart — zie
**[Veiligheidsbewakingen](Safety-Guards-and-Auto-Recovery-nl)**.

## 🔁 Opnieuw maaien

Bij elke maaibeurt in de kalender draait **Opnieuw maaien** diezelfde zones **nu meteen** opnieuw, of
opent het de planner **al ingevuld** met de zones en instellingen van die maaibeurt.

## Problemen met schema's oplossen

**Een geplande maaibeurt is niet gestart.** In volgorde van waarschijnlijkheid:

1. **De Toolkit draaide niet** op dat moment — computer uit, in slaapstand, service gestopt of
   container niet actief. Dit is veruit de meest voorkomende oorzaak.
2. **Tijdzone.** Schema's gaan af op hun **lokale** tijd, ingesteld in **Instellingen → Tijdzone** — sinds
   v1.45.0 een eigen sectie, en de moeite waard om als eerste te controleren. Die zone bepaalt ook **onder welke dag** elke
   maaibeurt op deze kalender wordt gezet; vóór v1.45.0 werd de zone van de browser gebruikt, zodat een
   maaibeurt laat op de avond op de verkeerde dag kon verschijnen.
3. **De maaier kon niet starten** — op het laadstation met een storing, lage accu, of „Maaien in de regen”
   uitgeschakeld terwijl het regende. Bekijk het **Gebeurtenislogboek** in **[Geavanceerde gegevens](Advanced-Data-Tab-nl)**.
4. **Een eerdere taak van dezelfde dag was nog niet klaar** — aaneengeschakelde taken wachten op de vorige.
5. **Verbindingsconflict** — als de officiële app of een tweede Toolkit-installatie de enige toegestane
   verbinding van je account vasthield. Zie **[Problemen oplossen](Troubleshooting-nl)**.

Het **Gebeurtenislogboek** legt vast wat er is gebeurd, in gewone taal, en is de juiste plek om als eerste
te kijken.
