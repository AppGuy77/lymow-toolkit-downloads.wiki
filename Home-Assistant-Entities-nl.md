🌐 [🇬🇧 English](Home-Assistant-Entities) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt) · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · [🇵🇱 Polski](Home-Assistant-Entities-pl) · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Je maaier in Home Assistant

Twee verschillende dingen dragen hier de naam "Home Assistant", en het is handig om te weten welke
je wilt:

| | Wat het is |
|---|---|
| **[De app (add-on)](Install-Home-Assistant-nl)** | Het complete Toolkit-dashboard, draaiend op je Home Assistant-machine. |
| **Deze pagina** | Publiceert je maaier **in** Home Assistant als een apparaat met entiteiten waarop je kunt automatiseren. |

Ze werken samen, en je kunt ze ook elk apart gebruiken. Deze pagina gaat over de tweede.

---

> **Geen Home Assistant?** Dezelfde meldingen bereiken je telefoon zonder app en zonder Home Assistant:
> **[Pushmeldingen](Push-Notifications-nl)**. Eén kanaal tegelijk — de ene aanzetten zet de andere uit.

## Wat je krijgt

Een apparaat met ongeveer **70 entiteiten**: accu, status en fouten, RTK-fix, nauwkeurigheid, satellieten
en correctieleeftijd, WiFi of 4G met signaalsterkte, maaihoogte, mes- en rijsnelheid, oppervlakte,
tijd en voortgang van de sessie, totalen over de hele levensduur, kaartoverzicht, firmware en serienummers.

**RTK fix** is het oordeel van de Toolkit, niet de ruwe vlag: de positioneringsvlag van de maaier, verhoogd door de verse eigen meting van de RTK-ontvanger wanneer die Fixed of Float meldt — dezelfde waarde waarop de precisiebewaking oordeelt (v2.2.2). De ruwe vlag is er nog steeds als **Position quality**.

De twee nuttigste zijn **Huidige zone** en **Huidige doorgang**. De maaier meldt geen van beide — de
Toolkit leidt ze af uit zijn positie op je kaart. Waar zones overlappen, is Huidige zone de zone die gemaaid wordt — de zone die de lopende maaibeurt heeft gekozen en nog niet af is — niet zomaar de polygoon waar de maaier toevallig in staat. **In doorgang naar het laadstation** dat aan gaat is een
schone trigger voor de garagedeur, veel beter dan gokken op basis van alleen de status.

**Home Assistant de maaier laten bedienen** aanzetten voegt de maaier-entiteit (starten, pauzeren, naar het laadstation), Laadstation (taak behouden), Laadstation & taak annuleren, Taak annuleren, Fout wissen, Zelftest en een schakelaar voor de verlichting toe, zodat je automatiseringen en de knoppen op meldingen de maaier kunnen aansturen. Bij het aanzetten wordt gevraagd of de maaier verbonden moet blijven met de cloud of alleen op opdrachten moet reageren *(v2.8.6)* — zie **Altijd verbonden blijven** in **[Instellingen](Settings-Tab-nl)**. Op afstand rijden is geen Home Assistant-entiteit: dat is de eigen afstandsbedieningsweergave van de Toolkit op het dashboard. **Fabrieksinstellingen herstellen wordt nooit beschikbaar gemaakt.**

> Vanaf v1.50.2 is er geen aparte camera-entiteit of cameraschakelaar meer — de livecamera zit in de
> afstandsbedieningskaart van het dashboard (het eigen tabblad Afstandsbediening van de Toolkit, hieronder ingebed). Als je de oude
> camera-entiteit had, verwijdert het bijwerken die voor je.

---

## Entiteitsnamen

De entiteiten van de maaier worden naar de maaier genoemd: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`,
`lawn_mower.johnny_5_mower` (spaties worden underscores). Nieuwe entiteiten krijgen deze namen vanzelf. Entiteiten die je
al had, houden hun oude namen (zoals `sensor.device_3ee0c0ecf1e4_battery`) totdat je ze hernoemt in
**Instellingen → Home Assistant → Entiteitsnamen**:

| | |
|---|---|
| **Voorbeeld** | Toont de oude en de nieuwe naam van elke entiteit, de automatiseringen, scripts, scènes en dashboards die bijgewerkt zouden worden, en alles wat met de hand gewijzigd moet worden. Wijzigt niets. |
| **Nu hernoemen** | Slaat een back-up op, hernoemt de entiteiten (hun geschiedenis gaat met ze mee) en werkt de automatiseringen, scripts, scènes en dashboards bij die ze gebruiken. Items die in YAML-bestanden staan, worden vermeld met de exacte wijziging die je met de hand moet maken. |
| **Downloaden** | Slaat die items op **zoals ze nu zijn** of **met de maaiernaam-id's**, met daaronder een lijst van elke oude en nieuwe naam om te zoeken en te vervangen. |
| **Herstellen / Bijwerken** | Zet een gedownload (of bewerkt) bestand terug in Home Assistant, nadat er een back-up is gemaakt van wat het vervangt. |

Zet je **Home Assistant & automatiseringen inschakelen** uit, dan wordt eerst dezelfde back-up opgeslagen; zet je het aan, dan worden de
entiteiten naar de maaier genoemd en wordt bijgewerkt wat ze gebruikt.

## Aanzetten

**Instellingen → Home Assistant** heeft twee vakken, elk met een eigen schakelaar. **Telefoonmeldingen** staat bovenaan en
heeft verder niets nodig. **Home Assistant & automatiseringen** staat eronder: één schakelaar, **Home Assistant & automatiseringen inschakelen**.

Home Assistant praat via MQTT met apparaten zoals dit, dus het heeft een broker nodig: de add-on **Mosquitto broker**.

- **Op de Home Assistant-add-on:** is Mosquitto nog niet geïnstalleerd, dan staat er boven de schakelaar een knop **Mosquitto installeren**
  die de pagina van die add-on in een nieuw venster opent; de schakelaar blijft grijs tot Mosquitto draait, en komt dan
  vanzelf tot leven zonder te verversen. Eenmaal aan haalt de add-on de brokerlogin op bij de Supervisor van Home Assistant en
  voegt hij zelf de MQTT-integratie, het gebied Lawn en het dashboard toe. Geen adres, geen wachtwoord, geen toegangstoken.
  Stopt Mosquitto later, dan zegt de installatie dat je hem moet starten (of installeren) via Instellingen → Add-ons → Mosquitto broker — Home
  Assistant laat een add-on geen andere add-ons starten *(v2.8.1)*.
- **Op Windows, Docker, Linux of macOS:** open **Adres van Home Assistant & toegangstoken (vereist buiten de add-on)** boven de schakelaar en vul
  die eerst in (het token komt uit je Home Assistant-profiel → Beveiliging → Langdurige toegangstokens). De schakelaar
  zet dan alles op, en installeert en start Mosquitto via dat token als je Home Assistant add-ons heeft.

**Voordat hij aangaat** kijkt de Toolkit naar alles wat kan botsen en vraagt hij je om bevestiging: de Lymow-HA-
integratie (die en de Toolkit delen de ene Lymow-cloudverbinding en gooien elkaar eruit), automatiseringen die
al naar Lymow verwijzen, een MQTT-integratie die naar een andere broker wijst — en een eerdere Toolkit-installatie, waarvan de
maaierapparaten, dashboards en het gebied Lawn ter plekke worden hergebruikt en waarvan de oude brokerlogins worden verwijderd.

**Hij repareert zichzelf.** Bij elke start, zodra een maaier live is, controleert de Toolkit of Home Assistant antwoordt, of de
broker de opgeslagen login accepteert en of de entiteiten van de maaier aanwezig zijn, en draait hij de installatie vanzelf opnieuw als
er iets niet klopt. Het enige wat hij niet kan herstellen is een token dat Home Assistant weigert: het paneel zegt dat en vraagt om een
nieuwe. Je hoeft nooit gegevens te wissen en opnieuw te beginnen.

## Het dashboard dat hij bouwt

Eén dashboard per maaier, genoemd naar de maaier: een overzichtsregel met accu, status en fouten, en daaronder de
eigen **afstandsbedieningsweergave** van de Toolkit — de livecamera en de joystick — ingebed vanuit de Toolkit. Verder niets: op afstand
rijden gaat niet via Home Assistant-entiteiten, en er zijn geen rijknoppen, geen kaart „Waar het staat” en geen
kaart „Bediening”. Elke entiteit staat nog steeds op de apparaatpagina van de maaier en in Overzicht voor je automatiseringen.

Op Windows, Docker, Linux en macOS staat het dashboard in de zijbalk van Home Assistant met het robotpictogram. Op de add-on
is de zijbalkvermelding de Toolkit zelf, dus het dashboard bereik je via Overzicht of via zijn adres.

## Telefoonmeldingen

**Instellingen → Home Assistant → Telefoonmeldingen** — een eigen vak met een eigen schakelaar (v1.60.2). Het heeft
**geen** Home Assistant & automatiseringen inschakelen, broker of andere instelling nodig: de pushes lopen via Home Assistant zelf, naar
elke telefoon met de Home Assistant Companion-app. Op de add-on hoef je helemaal niets in te stellen; op Windows,
Docker of Linux gebruikt het het adres van Home Assistant en het toegangstoken uit het vak Home Assistant & automatiseringen eronder.

De berichten zijn met opzet kort — de telefoon toont de naam van de maaier als titel, de tekst zegt wat hij doet:

| Maaien | Aankoppelen & opladen | Problemen | Toolkit-acties |
|---|---|---|---|
| Maaien gestart: Voortuin, Achtertuin | Terug naar het laadstation om op te laden — klus nog niet af | Fout: Mesmotor geblokkeerd | Schema Weekdagen mislukt: … |
| Klus wordt hervat: Achtertuin | Terug naar het laadstation om op te laden — klus klaar | NOODSTOP | Schema Weekdagen overgeslagen: … |
| Zone klaar: Achtertuin | Volledig opgeladen | Fout gewist | Toolkit bijgewerkt naar 1.60.2 |
| Klus klaar: 3 zones, 412 m², 58 min (41%) | Gestopt in de tuin | Vastgelopen in Achtertuin | Toolkit-update mislukt |
| Klus geannuleerd / Klus beëindigd bij 41% — onafgemaakt | | Opgetild | Heeft je nodig: automatisch hervatten opgegeven |
| Gepauzeerd in Achtertuin / Gepauzeerd: RTK laag | | Offline / Weer online | PAUZE NIET BEVESTIGD, nog steeds Aan het maaien |
| | | Geofence-vergrendeling | Beveiliging RTK-precisie mislukt |
| | | Laadfout | Veiligheidsstop: … |
| | | Maaierbericht nr. 15 | Beurt 1 van 2 klaar / Multi-pass gestopt: … |
| | | | Log opnieuw in bij Lymow |
| | | | Maaibeurt geannuleerd: niet door de Toolkit gestart |

Oorzaak en gevolg zijn één push: als de Toolkit de maaier pauzeert voor RTK-precisie of een weggevallen basisstationverbinding, draagt de
regel Gepauzeerd de reden en wordt het eigen Gepauzeerd van de maaier even later niet herhaald; een hervatting door de Toolkit zit
in de regel Klus wordt hervat („Klus wordt hervat: Achtertuin, RTK terug”). **Klus wordt hervat** noemt de eerste zone van de klus die de
maaier nog niet af heeft — waar hij heen gaat, ook als hij vanaf het laadstation vertrekt. **Elke rit naar het laadstation is één
push** *(v2.8.5)*, verstuurd zodra de uitkomst bekend is: „Terug naar het laadstation om op te laden — klus nog niet af” (of „klus nog niet af,
hervat niet vanzelf” als Opladen & hervatten uit staat, plus „(regen)” bij een terugkeer wegens regen), „— klus klaar”, „— klus
geannuleerd” of „— klus beëindigd bij 41%”. Een laadpauze is die push en daarna „Klus wordt hervat”; Volledig opgeladen wordt daarvoor
niet verstuurd. De rit naar huis na een fout wordt gemeld door de eigen push van die fout. Naar het laadstation, In het laadstation, Regen en terugkeer bij lage accu
vuren nog steeds de Home Assistant-gebeurtenis af, maar worden niet naar de telefoon gepusht. „Fout” wacht tien seconden op de naam van de storing.

**Elke melding heeft een eigen schakelaar.** **Meldingen kiezen…** opent de volledige lijst met de 31 berichten — één rij
per bericht, elk met een aan/uit-schakelaar, de exacte tekst die de telefoon toont, en een **Test**-knop die dat ene
bericht nu naar je telefoons stuurt. Alles aan / Alles uit per groep, Standaard, en een zoekvak; het aantal naast de knop laat zien
hoeveel er aan staan. Het is één lijst voor het hele account, opgeslagen op de Toolkit, dus elke browser ziet hetzelfde. Een bericht
wordt alleen gepusht als Pushmeldingen naar de Home Assistant-app aan staat, de groep aan staat en de eigen schakelaar aan staat; de gebeurtenis-entiteit gaat nog steeds af
bij elke gebeurtenis. De berichten en hun knoppen komen binnen in de taal die in Instellingen is ingesteld. De knoppen **Pauzeren, Hervatten, Laadstation, Stop &
laadstation, Taak annuleren en Fout wissen** staan op de melding en gebruiken hetzelfde opdrachtpad als de knoppen van het dashboard, dus
ze hebben **Home Assistant de maaier laten bedienen** nodig. Elke gebeurtenis vuurt ook per maaier een Home Assistant-**gebeurtenis-entiteit** af,
voor je eigen automatiseringen en aankondigingen op speakers.

Meldingen hangen niet af van het gebeurtenislog: ze worden ook verstuurd als ‘Gebeurtenissen vastleggen’ uit staat.

---

## Uitzetten

Zet **Home Assistant & automatiseringen inschakelen** uit. Het publiceren stopt en een lijst laat je kiezen wat er weg mag: de
maaierapparaten en hun entiteiten, en de dashboards en het gebied Lawn (beide standaard aangevinkt). De MQTT-integratie,
zijn login en de Mosquitto-broker worden alleen aangeboden als niets anders in Home Assistant MQTT gebruikt, en staan standaard
uit — de Zigbee-bridge of sensoren van iemand anders gaan nooit mee met de Toolkit. Op de add-on verwijder je Mosquitto zelf via
Instellingen → Add-ons: Home Assistant laat een add-on geen andere add-ons verwijderen, dus de lijst zegt dat erbij
*(v2.8.1)*. Je instellingen en token blijven bewaard, dus
weer aanzetten is één klik. Uit blijft uit, ook op de add-on.

## Problemen?

**"Home Assistant already has an MQTT integration…"** — Home Assistant staat maar één MQTT-integratie
toe, en geen van de entiteiten van je maaier kwam binnen via de integratie die hij heeft, dus die wijst naar een
andere broker. Verwijder die onder **Settings → Devices & Services → MQTT**, zet daarna **Home Assistant & automatiseringen inschakelen** uit en weer aan, met de verwijderingen uitgevinkt.
Als je de feed net pas hebt aangezet, wacht dan eerst een paar seconden en probeer het opnieuw.

**Er verschijnt niets in Home Assistant** — controleer of **Home Assistant & automatiseringen inschakelen** aanstaat en het paneel
**Aan.** zegt met een aantal entiteiten. Het brokeradres, de gebruikersnaam en het wachtwoord zijn de gebruikelijke boosdoeners.

**De knoppen en schakelaars ontbreken** — **Home Assistant de maaier laten bedienen** staat uit.
Met die optie uit worden ze helemaal niet gepubliceerd, dus is er in Home Assistant niets te vinden.

**"Home Assistant rejected the token"** — tokens kunnen worden ingetrokken en overleven sommige herstelacties niet.
Maak een nieuwe aan en plak die opnieuw.

**"Deze Toolkit publiceert niet: broker heeft de verbinding niet bevestigd."** — meestal is de brokerlogin
in Home Assistant verwijderd. Zet **Home Assistant & automatiseringen inschakelen** uit en weer aan, met de verwijderingen uitgevinkt: hij merkt dat de login niet meer
werkt, maakt een nieuwe aan en verbindt opnieuw. Een broker van jezelf wordt nooit aangeraakt.

Meer in **[Problemen oplossen](Troubleshooting-nl)**.
