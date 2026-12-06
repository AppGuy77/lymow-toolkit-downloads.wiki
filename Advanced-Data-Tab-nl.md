🌐 [🇬🇧 English](Advanced-Data-Tab) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt) · [🇨🇳 简体中文](Advanced-Data-Tab-zh) · [🇵🇱 Polski](Advanced-Data-Tab-pl) · [🇭🇷 Hrvatski](Advanced-Data-Tab-hr) · [🇸🇮 Slovenščina](Advanced-Data-Tab-sl) · [🇳🇴 Norsk bokmål](Advanced-Data-Tab-nb) · [🇲🇾 Bahasa Melayu](Advanced-Data-Tab-ms) · [🇮🇳 தமிழ்](Advanced-Data-Tab-ta)

# 📜 Tabblad Geavanceerde gegevens

Alles wat geavanceerd is op één plek, in inklapbare secties. Niets hiervan heb je nodig om
dagelijks te maaien — maar hier kijk je als er iets is misgegaan, en dit is wat een
goede bugmelding maakt.

## Maaigeschiedenis en totalen over de hele levensduur 🧰

Je voltooide maaibeurten en de lopende totalen: gemaaide oppervlakte, bestede tijd, voltooide maaibeurten.

**Download het.** Het gedeelte Maaigeschiedenis heeft een **Exportbereik** — Vandaag, Deze week, Laatste 30 dagen, Alle of een eigen van/tot — met **📋 Copy · ⬇ CSV · ⬇ TXT**. Het bestand is opgedeeld in drie delen: je **totalen ooit**, **elke maaibeurt** in het bereik (datum, zones, oppervlakte, %, tijd en gebruikte accu) en een **uitsplitsing per zone**. De instellingen per zone zijn je **huidige** kaartinstellingen, want de maaier bewaart wél welke zones elke maaibeurt heeft gemaaid en de oppervlakte/tijd/% ervan, maar niet de instellingen die hij toen gebruikte. Een grote **Alle**-export leest de hele cloudgeschiedenis, dus dat kan even duren — de knoppen tonen een laadindicator en blijven uitgeschakeld tot het bestand klaar is, dus één tik is genoeg.

## Live diagnose 🧰

- **Status motor & messen** — aandrijf- en mesproblemen die de maaier meldt, in gewone taal:
  oververhitting, blokkering/weerstand, overstroom, vastgelopen, optillen/kanteling. Motortemperatuur en stroomverbruik
  staan hier ook; een hoge stroom betekent dat de motor tegen iets vecht.
- **Toolkit-computer** — vrije ruimte op de schijf waarop de gegevens van de Toolkit staan, live. Wordt rood onder
  2 GB: op Home Assistant is dat het punt waarop add-on-updates niet meer worden aangeboden en de database kan
  uitvallen. Dit paneel opent ook als Home Assistants eigen Opslag-pagina dat niet doet.
  Het meldt ook wanneer de schijf **alleen-lezen** is (Linux doet dat na een schijffout — de schijf is mogelijk
  defect): er kan dan niets worden opgeslagen, en maaiercommando's gaan nog steeds uit maar melden dat er geen back-up is bewaard.
- **RTK / GPS** — fixkwaliteit (Geen fix / Float / RTK fixed) als oordeel van de Toolkit uit de positioneringsvlag van de maaier en de verse eigen meting van de RTK-ontvanger (een notitie zegt welke besliste als ze verschillen), horizontale precisie in meters, gevolgde satellieten per band, signaal-ruisverhouding en de ouderdom van de correctiegegevens van het basisstation (lager is verser en beter).
- **Netwerk / mobiel** — welke verbinding de maaier gebruikt, Wi-Fi-naam en signaal, LTE-signaal,
  simstatus.
- **Alles (alle gedecodeerde velden)** — elke waarde die de maaier stuurt, onbewerkt. Handig als iemand je vraagt iets
  specifieks te controleren.

Beweeg over de **?** naast een waarde voor een uitleg in gewone taal van wat die betekent.

## 🔋 Accu & opladen *(v1.46, opnieuw opgebouwd in v1.49)*

Een accu doet drie verschillende dingen, en tot v1.49 kon dit logboek er maar één van zien. Het wist
of de maaier aan het opladen was, dus **al het andere werd vastgelegd als stilstaan op het laadstation** — ook
afgeronde maaibeurten. Een rit die in twee uur 63% van de accu gebruikte, verscheen als *„Op het laadstation, niet
aan het opladen — 99% → 36%”*, en sleepte het cijfer voor ontlading in rust mee.

Maaien, opladen en op het laadstation staan zijn nu drie aparte dingen.

**Maaien** — één rit weg van het laadstation, van vertrek tot terugkomst, inclusief de rit naar huis
en eventueel rijden met de afstandsbediening. Het toont wat die rit heeft gekost: accuverbruik per uur, en **hoeveel gazon dat
heeft opgeleverd**, in je eigen eenheden. Dat laatste getal is het getal om over een seizoen in de gaten te houden — gemaaid gazon per procent
accu dat terugloopt, is hoe botte messen, dikke groei of een verouderend accupakket zichtbaar worden voordat ze je
verrassen.

**Opladen** — één volledige lading, van het percentage waarmee de maaier aanmeerde tot vol, op één regel. Een
Lymow op het laadstation laadt niet tot vol en stopt dan: hij zakt een paar procent, laadt zichzelf weer bij en
herhaalt dat, vaak tientallen keren per dag. Een echte lading is verspreid over veel van die cycli, dus die worden
weer samengevoegd — inclusief de gaten, want die tijd hoort bij hoe lang het duurde. Een klein beetje bijladen van een
al volle accu telt niet als een lading.

**Op het laadstation** — de langzame ontlading tijdens het geparkeerd staan, gemeten over alleen de tijd die echt geparkeerd is doorgebracht.

Daaronder wordt de volledige geschiedenis van aan- en afkoppelen precies zo bijgehouden als voorheen, want dat is wat
een laadstoring leesbaar maakt: elke storing die de maaier op dat moment meldde, staat op zijn eigen regel,
waardoor *„weer fout 51”* verandert in *„fout 51 nadat hij veertig minuten aan het opladen was”*.

Het begint met een samenvatting van de laatste dag in gewone taal, bijvoorbeeld:

> Maaien gebruikte ongeveer 27% van de accu per uur over 2 ritten. Opladen kostte ongeveer 1,2 uur om
> 63% terug te laden. Geparkeerd op het laadstation verliest hij ongeveer 3% per uur. Tijdens het opladen werd twee keer een storing gemeld:
> Opladen niet gedetecteerd.

Regels die **vóór v1.49** zijn vastgelegd, blijven zoals ze zijn en tellen voor geen van beide cijfers mee — ze kunnen
niet zeggen welke van de twee ze waren, en gokken zou maaien weer in het laadstationcijfer stoppen. Als je
**Opladen vastleggen** uit- en weer aanzet, begint een schoon logboek.

Eén regel per **verandering** van laadtoestand, nooit één per meting, dus een maaier die een week geparkeerd staat
vult het bestand niet. Vastleggen staat standaard aan: het leest gegevens die de maaier toch al stuurt, dus het kost
geen extra cloudverkeer. Er is een schakelaar om nieuwe regels te stoppen en een 🗑 om de geschiedenis te wissen.

## ☁️ Cloudverkeer 🧰 *(v2.8.1)*

Hoeveel de Toolkit via de Lymow-cloud met deze maaier praat:

- **Berichten verstuurd in het afgelopen uur.**
- **Modus** — wat hij op dit moment doet, in één regel:
  - **Slaapt** — geen verbinding, er wordt niets verstuurd, zoals bij de officiële app als die gesloten is; het volgende bericht van Lymow maakt hem wakker.
  - **Gestopt** — niets vast te leggen, niets verstuurd; binnen een minuut in slaapstand.
  - **Aan het opladen** — de accu wordt elke 5 minuten uitgelezen voor je melding *Volledig opgeladen*.
  - **Aan het maaien** — elke 30 seconden één bericht (de maaier meldt zijn positie en status uit zichzelf); met een
    heatmap aan elke RTK-meting die de module in de maaier doet; met alleen een bewaking aan één per 15 seconden.
  - **Deze pagina is open** — status elke 3 seconden, en het inkleuren van het gemaaide gebied elke 3 seconden tijdens het maaien.
  - **Reageert niet** — de maaier antwoordt niet (uitgeschakeld, geen signaal): één bericht per minuut, na
    5 minuten in slaapstand, tenzij iemand kijkt.
- **Laatste antwoord van de maaier** en **Verbinding** — verbonden of in slaapstand, en waarom de verbinding blijft
  bestaan („een Toolkit-schema is aan de beurt”, „een bewaking wacht om de maaibeurt te hervatten”, …).

Staat de maaier stil en is er niets vast te leggen, dan verbreekt de Toolkit een minuut later de verbinding en maakt hij weer
verbinding zodra Lymow meldt dat de maaier is gestart, hervat of door een fout is gestopt, als je de pagina opent of een opdracht
stuurt, vóór een Toolkit-schema en voor de camera. **Altijd verbonden blijven** (Instellingen → Verbinding)
houdt de verbinding in stand, zoals vroeger. Slaapstand is voor Home Assistant geen „offline”: Home Assistant houdt de laatste waarden vast.

## Gebeurtenislogboek 🧰

**Bewaren (dagen)** *(v2.9.2)*: het Gebeurtenislogboek, de Telemetriegeschiedenis, Accu & opladen en het RTK-logboek hebben elk een
vak **Bewaar** naast hun schakelaar. Elk bewaart de laatste 1–365 dagen (30 tenzij je dit wijzigt); oudere items worden
elk uur verwijderd.

Een geschiedenis met datum en tijd van alles wat ertoe deed. In Vlootmodus kiest **Tonen** de **Maaier van dit tabblad** of **Alle maaiers** — de
gebeurtenissen van elke maaier in één lijst op tijd, elke regel beginnend met de naam van de maaier *(v2.15.0)*; een gedownload logboek krijgt de naam van
de maaier van wie het de gebeurtenissen bevat.

- Elke **verandering in wat de maaier doet** — gestart, hervat, gepauzeerd, op weg naar huis, op het laadstation,
  aan het opladen, volledig opgeladen, wachtend, afstandsbediening, bijwerken — en **wie het veroorzaakte**: het deel van de
  Toolkit dat de opdracht stuurde (welke knop, regel of bewaking), of **niet door de Toolkit aangestuurd** als
  de officiële app, een andere Toolkit op hetzelfde account of de maaier zelf het deed. Een start door het
  eigen schema van de maaier wordt ook zo genoemd wanneer de maaier dat meldt. *(v2.8.0)*
- Start-, hervattings- en eindregels **noemen de zones** — „2 van 5 zones”, „alle 5 zones” of „zones nog niet
  gemeld”, gevolgd door een regel die ze noemt zodra de maaier dat doet — en gekleurde markeringen maken ze makkelijk te vinden:
  🟢 gestart, 🟡 gepauzeerd, 🟣 hervat.
- Elke **veiligheidspauze, automatische hervatting en nieuwe poging** — met de locatie en de meetwaarden die
  hem veroorzaakten.
- Elke **fout en waarschuwing die de maaier meldt, vertaald naar gewone taal** — „Mes: te hoge stroom”,
  „Maaier zit vast”, „Zwak RTK-signaal”, enzovoort.
- **Verbindingsgebeurtenissen** — wegvallende verbindingen, herverbindingen en accountconflicten („Een andere app gebruikt de verbinding van dit Lymow-account”).
- **Wijzigingen van het RTK-basisstation**, met de laatste 4 tekens van elk serienummer en wie het wisselde.
- *(v2.8.1)* **📤 Naar de maaier gestuurd** — elke opdracht die de Toolkit stuurt, met erbij wat hem verstuurde, zodat „niet
  door de Toolkit aangestuurd” aan de hand van de lijst kan worden gecontroleerd. Elke verandering in wat de maaier doet, wordt nu
  vastgelegd op het moment dat ze gebeurt (niet alleen de veranderingen die een regelmatige controle opving), rijden met de maaier vanuit
  het tabblad Afstandsbediening wordt aan de Toolkit toegeschreven, een maaibeurt die het eigen schema van de maaier heeft gestart, wordt
  elke keer zo genoemd, en een start die de maaier pas even later meldt, krijgt een aanvullende regel.
- *(v2.8.1)* **Eigen berichten van Lymow** (📲 „Het maaien is begonnen…”), regels **Waarschuwingen & fouten opgeslagen** en
  **Maaibeurten annuleren die de Toolkit niet heeft gestart: aan/uit**, en regels **😴 Verbinding met de cloud verbroken tot die nodig is / ⏰ Opnieuw verbonden met de cloud** met de reden.

Elke regel toont zowel de **datum** als de tijd.

**Het wordt op schijf bewaard**, dus het overleeft een herstart, een update of gewoon het sluiten van de browser — het
logboek dat je 's ochtends leest, bevat de afgelopen nacht nog.

**Gebeurtenissen vastleggen** zet de fout- en waarschuwingscodes van de maaier aan of uit; **al het andere wordt altijd
gelogd** — starten, stoppen, terugkeren naar het laadstation, de eigen opdrachten van de Toolkit en veiligheidsacties. v2.8.0 heeft het
eenmalig voor iedereen aangezet.
Tijdelijke codes die tijdens het opstarten heen en weer springen (zoals „Positieservice: starttime-out”) worden
spaarzaam gelogd, zodat ze de lijst niet overspoelen.

**📋 Kopiëren** pakt wat er op het scherm staat; **⬇️ Downloaden (.txt)** slaat het hele vastgelegde logboek op als tekstbestand —
dat is veruit het nuttigste om bij te voegen bij een [bugmelding](Reporting-Bugs-and-Security-nl).

## RTK-logboeken 🧰

Om LoRa-radio- of GPS-navigatieproblemen op te sporen.

- Een live uitlezing van **bits per seconde** en **nauwkeurigheid** in de kopregel.
- Een optionele **recorder** die GPS- en LoRa-gegevens samen logt, **één regel per hartslag**. Hij
  blijft opnemen **zonder dat er een browser open is**.
- Sinds **v1.48.2** vraagt de Toolkit, zolang de opname aanstaat, de maaier **ongeveer elke 2 seconden**
  in plaats van de gebruikelijke 30 als niemand kijkt — zo snel als de maaier wil antwoorden. Dat is belangrijk:
  vroeger liet het logboek zien hoe vaak *de Toolkit* vroeg in plaats van hoe vaak *je maaier*
  rapporteerde, zodat een snel rapporterende maaier er precies zo uitzag als een trage. **Het gebruikt
  merkbaar meer data zolang het aanstaat — zet het uit als je klaar bent met vastleggen.**
- Sorteer het, filter op GNSS of LoRa, **📋 kopieer** het, of **exporteer naar CSV of TXT** — de download volgt
  het tabblad waar je op staat.
- Elke regel begint met **Maaier** — welke machine hem heeft geproduceerd, zodat logboeken van meerdere machines herkenbaar
  blijven — gevolgd door **Status**: wat die maaier op dat moment deed (Aan het maaien, Gepauzeerd,
  Naar het laadstation, Aan het opladen, Afstandsbediening enzovoort). De status is de context die de rest van de regel nodig heeft. Een
  zwakke fix terwijl de maaier onder de dakrand op het laadstation staat, is normaal; dezelfde getallen tijdens
  **Aan het maaien** zijn de storing die je zoekt. Beide kolommen zitten ook in de CSV- en TXT-downloads, met
  de status voluit in woorden.
- Dan het tijdstip van de meting en de waarden: fixkwaliteit als de eigen vlag van de maaier (**Fixkwal.**) en als oordeel van de Toolkit (**Fix** — de vlag verhoogd door een verse meting van de RTK-ontvanger, de waarde waarop de precisiebewaking oordeelt) naast elkaar, precisie, ouderdom van de correcties, LoRa-doorvoer per kanaal, status en foutpercentage van het basisstation, **totaal aantal satellieten en aantallen per band (L1/L2/L5)**, **signaal-ruisverhouding per band**, **radiostoring (CW)** en **ontvangerversterking (PAG)** per kanaal, en positie.
- Logboeken die je **vóór v1.41.1** hebt opgenomen, tonen beide kolommen ook — de status werd altijd al
  vastgelegd, hij werd alleen niet getoond. Niets hoeft opnieuw opgenomen te worden.

> Weet je niet zeker wat een kolom betekent? De **📖 woordenlijst** (naast de versie in de kopregel) definieert
> ze allemaal, schrijft elke afkorting voluit en verklaart alle 113 fout- en waarschuwingscodes van de maaier.

Als je maaier zomaar zijn RTK-verbinding verliest en gaat dwalen, zet dan de recorder aan en laat hem lopen —
exporteer daarna het venster rond het incident. Zie ook het automatische **uitvallogboek** in
**[RTK- en verbindingskaarten](RTK-and-Link-Heat-Maps-nl)**, dat uitval vanzelf vastlegt zonder dat
je hoeft te kijken.

## Telemetriegeschiedenis en veldscanners 🧰

Een doorlopende geschiedenis van de gegevens van de maaier, plus onderzoekstools die de live gegevens doorzoeken op nieuwe of
onbekende velden — zo blijft de Toolkit groeien terwijl de firmware van de maaier verandert.
**📋 Kopiëren** pakt de volledige scanuitvoer.

Dit zijn alleen-lezen observatietools. Ze zijn veilig om te draaien en veranderen niets op
de maaier.

## Wat je bij een bugmelding meestuurt

1. Je **versie** (staat in de kopregel).
2. Het **Gebeurtenislogboek** — **⬇️ Downloaden (.txt)** — over de tijd waarin het misging.
3. Wat je verwachtte tegenover wat er gebeurde, en het tijdstip waarop het gebeurde.
4. Als het met RTK/de verbinding te maken heeft: een **export van het RTK-logboek**.

> ⚠️ **Voordat je iets ergens openbaar plakt:** deze exports kunnen je **GPS-coördinaten** bevatten,
> en dat is de locatie van je huis. Plak geen onbewerkte kaart- of positiegegevens in een openbare
> melding. Zie **[Bugs en beveiligingsproblemen melden](Reporting-Bugs-and-Security-nl)**.
