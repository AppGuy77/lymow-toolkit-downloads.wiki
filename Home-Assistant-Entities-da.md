🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt) · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · [🇵🇱 Polski](Home-Assistant-Entities-pl) · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Din plæneklipper i Home Assistant

To forskellige ting deler navnet „Home Assistant“ her, og det er værd at vide, hvilken
du vil have:

| | Hvad det er |
|---|---|
| **[Appen (add-on)](Install-Home-Assistant-da)** | Hele Toolkit-dashboardet, der kører på din Home Assistant-maskine. |
| **Denne side** | Udgiver din plæneklipper **ind i** Home Assistant som en enhed med entiteter, du kan automatisere ud fra. |

De arbejder sammen, og du kan køre hver af dem for sig. Denne side handler om den anden.

---

> **Ingen Home Assistant?** De samme notifikationer når din telefon uden app og uden Home Assistant:
> **[Push-notifikationer](Push-Notifications-da)**. Én kanal ad gangen — slår du den ene til, slås den anden fra.

## Hvad du får

En enhed med omkring **70 entiteter**: batteri, status og fejl, RTK-fix, præcision, satellitter
og korrektionsalder, WiFi eller 4G med signalstyrke, klippehøjde, knivhastighed og kørehastighed, areal,
tid og fremdrift for sessionen, totaler for hele levetiden, kortoversigt, firmware- og serienumre.

**RTK fix** er Toolkittets dom, ikke det rå flag: plæneklipperens positioneringsflag, hævet af RTK-modtagerens egen friske måling, når den siger Fast eller Float — den samme værdi, præcisionsovervågningen bedømmer (v2.2.2). Det rå flag findes stadig som **Position quality**.

De to mest nyttige er **Current zone** og **Current channel**. Plæneklipperen rapporterer ingen af dem — 
Toolkit regner dem ud ud fra sin position i forhold til dit kort. Hvor zoner overlapper, er Current zone den zone, der klippes — den zone, den kørende klipning har valgt og ikke er færdig med — ikke den polygon, der tilfældigvis indeholder plæneklipperen. Når **In dock channel** slår til, er det en
ren trigger til garageporten, langt bedre end at gætte ud fra status alene.

Slår du **Tillad Home Assistant at styre plæneklipperen** til, tilføjes plæneklipper-entiteten (start, pause, ladestation), Dock (keep task), Dock & cancel task, Cancel task, Clear error, Self-check og en Lights-kontakt, så dine automatiseringer og notifikationsknapperne kan styre plæneklipperen. Når du slår den til, bliver du spurgt, om plæneklipperen skal forblive forbundet til skyen eller blot reagere på kommandoer *(v2.8.6)* — se **Forbliv tilsluttet hele tiden** under **[Indstillinger](Settings-Tab-da)**. Fjernkørsel er ikke en Home Assistant-entitet: det er Toolkittets egen fjernstyringsvisning på dashboardet. **Fabriksnulstilling er aldrig tilgængelig.**

> Fra v1.50.2 er der ingen separat kameraentitet eller Camera-kontakt — livekameraet findes i
> dashboardets fjernstyringskort (Toolkits egen Fjernstyring-fane, indlejret nedenfor). Havde du den gamle
> kameraentitet, fjerner opdateringen den for dig.

---

## Entitetsnavne

Plæneklipperens entiteter er opkaldt efter plæneklipperen: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`,
`lawn_mower.johnny_5_mower` (mellemrum bliver til understregninger). Nye entiteter får selv disse navne. Entiteter, du
allerede havde, beholder deres gamle navne (som `sensor.device_3ee0c0ecf1e4_battery`), indtil du omdøber dem under
**Indstillinger → Home Assistant → Entitetsnavne**:

| | |
|---|---|
| **Forhåndsvis** | Viser hver entitets gamle og nye navn, de automatiseringer, scripts, scener og dashboards, der ville blive opdateret, og alt, hvad der skal ændres manuelt. Ændrer intet. |
| **Omdøb nu** | Gemmer en sikkerhedskopi, omdøber entiteterne (deres historik følger med) og opdaterer de automatiseringer, scripts, scener og dashboards, der bruger dem. Elementer i YAML-filer vises med den præcise ændring, du skal lave manuelt. |
| **Download** | Gemmer disse elementer **som de er nu** eller **med id'er opkaldt efter plæneklipperen**, med en liste over alle gamle og nye navne nedenunder til søg og erstat. |
| **Gendan / Opdater** | Lægger en downloadet (eller redigeret) fil tilbage i Home Assistant efter at have taget en sikkerhedskopi af det, den erstatter. |

Når du slår **Slå Home Assistant & automatiseringer til** fra, gemmes først den samme sikkerhedskopi; når du slår den til,
opkaldes entiteterne efter plæneklipperen, og det, der bruger dem, opdateres.

## Sådan slår du det til

**Indstillinger → Home Assistant** har to bokse, hver med sin egen kontakt. **Telefonnotifikationer** ligger øverst og
kræver ikke andet. **Home Assistant & automatiseringer** ligger under den: én kontakt, **Slå Home Assistant & automatiseringer til**.

Home Assistant taler med enheder som denne over MQTT, så den skal bruge en broker: **Mosquitto broker**-add-on'et.

- **På Home Assistant-add-on'et:** er Mosquitto ikke installeret endnu, sidder der en knap **Installer Mosquitto** over
  kontakten, som åbner add-on'ets side i et nyt vindue; kontakten forbliver grå, indtil Mosquitto kører, og bliver så
  aktiv af sig selv uden genindlæsning. Når den er slået til, henter add-on'et broker-loginet fra Home Assistants Supervisor og
  tilføjer selv MQTT-integrationen, området Lawn og dashboardet. Ingen adresse, ingen adgangskode, intet adgangstoken.
  Stopper Mosquitto senere, siger opsætningen, at du skal starte (eller installere) det under Indstillinger → Add-ons →
  Mosquitto broker — Home Assistant tillader ikke et add-on at starte andre add-ons *(v2.8.1)*.
- **På Windows, Docker, Linux eller macOS:** åbn **Home Assistant-adresse & adgangstoken (kræves uden for add-on'et)** over kontakten, og indtast
  dem først (tokenet kommer fra din Home Assistant-profil → Sikkerhed → Langtidsholdbare adgangstokens). Kontakten
  sætter så det hele op og installerer og starter Mosquitto gennem det token, når din Home Assistant har add-ons.

**Før den slås til** leder Toolkittet efter alt, der kunne kollidere, og beder dig bekræfte: Lymow-HA-
integrationen (den og Toolkittet deler den ene Lymow-skyforbindelse og smider hinanden af), automatiseringer, der
allerede refererer til Lymow, en MQTT-integration, der peger på en anden broker — og en tidligere Toolkit-installation, hvis
plæneklipper-enheder, dashboards og område Lawn genbruges, som de er, og hvis gamle broker-logins fjernes.

**Det reparerer sig selv.** Ved hver start, så snart en plæneklipper er live, tjekker Toolkittet, at Home Assistant svarer, at
brokeren accepterer det gemte login, og at plæneklipperens entiteter findes, og kører selv opsætningen igen, hvis
noget er galt. Det ene, det ikke kan reparere, er et token, Home Assistant afviser: panelet siger det og beder om et
nyt. Du skal aldrig rydde data og starte forfra.

## Det dashboard, den bygger

Ét dashboard pr. plæneklipper, opkaldt efter plæneklipperen: en overblikslinje med batteri, status og fejl, og under den
Toolkittets egen **fjernstyringsvisning** — livekameraet og joysticket — indlejret fra Toolkittet. Intet andet: fjernkørsel
sker ikke gennem Home Assistant-entiteter, og der er ingen køreknapper, intet kort „Hvor den er“ og intet kort
„Betjening“. Alle entiteter findes stadig på plæneklipperens enhedsside og i Oversigt til dine automatiseringer.

På Windows, Docker, Linux og macOS ligger dashboardet i Home Assistants sidepanel med robotikonet. På add-on'et
er sidepanelets punkt Toolkittet selv, så dashboardet nås fra Oversigt eller via sin adresse.

## Telefonnotifikationer

**Indstillinger → Home Assistant → Telefonnotifikationer** — sin egen boks med sin egen kontakt (v1.60.2). Den kræver
**ikke** Slå Home Assistant & automatiseringer til, en broker eller nogen opsætning: push-beskederne går gennem Home Assistant selv til
hver telefon, der har Home Assistant Companion-appen. På add-on'et er der slet intet at sætte op; på Windows,
Docker eller Linux bruger den Home Assistant-adressen og adgangstokenet fra boksen Home Assistant & automatiseringer nedenfor.

Beskederne er korte med vilje — telefonen viser plæneklipperens navn som titel, og teksten siger, hvad den laver:

| Klipning | Ladestation & opladning | Problemer | Toolkit-handlinger |
|---|---|---|---|
| Klipning startet: Forhaven, Baghaven | Kører til ladestationen for at lade — job resterer | Fejl: Knivmotor gik i stå | Planen Hverdage fejlede: … |
| Genoptager job: Baghaven | Kører til ladestationen for at lade — job fuldført | NØDSTOP | Planen Hverdage blev sprunget over: … |
| Zone fuldført: Baghaven | Fuldt opladet | Fejl ryddet | Toolkit opdateret til 1.60.2 |
| Job fuldført: 3 zoner, 412 m², 58 min (41 %) | Stoppet i haven | Sidder fast i Baghaven | Toolkit-opdatering mislykkedes |
| Job annulleret / Job afsluttet ved 41 % — ufærdigt | | Løftet | Har brug for dig: automatisk genoptagelse gav op |
| På pause i Baghaven / På pause: RTK lav | | Offline / Online igen | PAUSE IKKE BEKRÆFTET, stadig Klipper |
| | | Geofence-lås | Sikringen RTK-præcision fejlede |
| | | Ladefejl | Sikkerhedsstop: … |
| | | Plæneklipperbesked nr. 15 | Omgang 1 af 2 færdig / Flere omgange stoppet: … |
| | | | Log ind på Lymow igen |
| | | | Klipning annulleret: ikke startet af Toolkittet |

Årsag og virkning er ét push: når Toolkittet sætter plæneklipperen på pause på grund af RTK-præcision eller en mistet baseforbindelse,
bærer linjen På pause årsagen, og plæneklipperens egen På pause et øjeblik senere gentages ikke; en genoptagelse, Toolkittet lavede, rider
med på linjen Genoptager job („Genoptager job: Baghaven, RTK tilbage“). **Genoptager job** nævner den første zone i jobbet, som
plæneklipperen ikke er færdig med — der, hvor den er på vej hen, også når den kører ud fra ladestationen. **Hver tur til ladestationen er ét
push** *(v2.8.5)*, sendt når udfaldet kendes: „Kører til ladestationen for at lade — job resterer“ (eller „job resterer, genoptager ikke af sig selv“
med Genoplad og genoptag slået fra, plus „(regn)“ ved hjemkørsel på grund af regn), „— job fuldført“, „— job annulleret“ eller „— job afsluttet ved 41%“.
En ladepause er det push og derefter „Genoptager job“; Fuldt opladet sendes ikke for den. En fejls hjemkørsel meldes af fejlens eget push.
Kører til ladestationen, I ladestationen, Regn og hjemkørsel ved lavt batteri udløser stadig Home Assistant-hændelsen, men sendes ikke
til telefonen. „Fejl“ venter ti sekunder på fejlens navn.

**Hver notifikation har sin egen kontakt.** **Vælg notifikationer…** åbner den fulde liste over de 31 beskeder — én række
pr. besked, hver med en til/fra-kontakt, den præcise tekst, telefonen viser, og en **Test**-knap, der sender netop den
besked til dine telefoner nu. Alle til / Alle fra pr. gruppe, Standard og et søgefelt; tallet ved siden af knappen viser,
hvor mange der er slået til. Det er én liste for hele kontoen, gemt på Toolkittet, så alle browsere ser det samme. En besked
sendes kun, når Push-notifikationer til Home Assistant-appen er slået til, dens gruppe er slået til, og dens egen kontakt er slået til; hændelsesenheden
udløses stadig ved hver hændelse. Beskederne og deres knapper kommer på det sprog, der er valgt i Indstillinger. Knapperne **Pause,
Genoptag, Ladestation, Stop og kør hjem, Annuller opgave og Ryd fejl** sidder på notifikationen og bruger samme kommandovej som dashboardets knapper, så de
kræver **Tillad Home Assistant at styre plæneklipperen**. Hver hændelse udløser også en Home Assistant-**hændelsesenhed** pr.
plæneklipper til dine egne automatiseringer og højttalerbeskeder.

Notifikationer afhænger ikke af hændelsesloggen: de sendes, selv når „Registrér hændelser“ er slået fra.

---

## Sådan slår du det fra

Slå **Slå Home Assistant & automatiseringer til** fra. Udgivelsen stopper, og en liste lader dig vælge, hvad der skal fjernes:
plæneklipper-enhederne og deres entiteter samt dashboards og området Lawn (begge med flueben som standard). MQTT-integrationen,
dens login og Mosquitto-brokeren tilbydes kun, når intet andet i Home Assistant bruger MQTT, og er uden flueben
som standard — en andens Zigbee-bro eller sensorer følger aldrig med Toolkittet. På add-on'et fjerner du selve Mosquitto
under Indstillinger → Add-ons: Home Assistant tillader ikke et add-on at fjerne andre add-ons, og det siger listen
*(v2.8.1)*. Dine indstillinger og dit token bevares, så
det er ét klik at slå til igen. Fra forbliver fra, også på add-on'et.

## Problemer?

**„Home Assistant already has an MQTT integration…“** — Home Assistant tillader kun én MQTT-
integration, og ingen af din plæneklippers entiteter kom ind gennem den, den har, så den peger på en
anden broker. Fjern den under **Indstillinger → Enheder og tjenester → MQTT**, og slå derefter **Slå Home Assistant & automatiseringer til** fra
og til igen, uden flueben ved det, der skal fjernes. Hvis du lige har slået feedet til, så vent et par sekunder og prøv igen først.

**Der dukker intet op i Home Assistant** — tjek, at **Slå Home Assistant & automatiseringer til** er slået til, og at panelet
siger **Til.** med et antal entiteter. Brokeradresse, brugernavn og adgangskode er de sædvanlige syndere.

**Knapperne og kontakterne mangler** — **Tillad Home Assistant at styre plæneklipperen** er slået fra.
Er den slået fra, udgives de slet ikke, så der er intet at finde i Home Assistant.

**„Home Assistant rejected the token“** — tokens kan tilbagekaldes og overlever ikke visse gendannelser.
Opret et nyt og indsæt det igen.

**„This Toolkit is not publishing: broker did not acknowledge the connection.“** — som regel er brokerloginet
blevet slettet i Home Assistant. Slå **Slå Home Assistant & automatiseringer til** fra og til igen, uden flueben ved det, der skal fjernes: den bemærker, at loginet ikke længere
virker, opretter et nyt og forbinder igen. En broker, du selv har sat op, røres aldrig.

Mere i **[Fejlfinding](Troubleshooting-da)**.
