🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt) · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · [🇵🇱 Polski](Home-Assistant-Entities-pl) · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Klipperen din i Home Assistant

To forskjellige ting deler navnet «Home Assistant» her, og det er lurt å vite hvilken du vil ha:

| | Hva det er |
|---|---|
| **[Appen (tillegget)](Install-Home-Assistant-nb)** | Hele Toolkit-dashbordet, som kjører på Home Assistant-maskinen din. |
| **Denne siden** | Publiserer klipperen din **inn i** Home Assistant som en enhet med entiteter du kan automatisere med. |

De fungerer sammen, og du kan bruke hver av dem alene. Denne siden handler om den andre.

---

> **Ingen Home Assistant?** De samme varslene når telefonen din uten noen app og uten Home Assistant:
> **[Push-varsler](Push-Notifications-nb)**. Én kanal om gangen — slår du på den ene, slås den andre av.

## Hva du får

En enhet med rundt **70 entiteter**: batteri, status og feil, RTK-fix, presisjon, satellitter og korreksjonenes alder, WiFi eller 4G med signalstyrke, klippehøyde, kniv- og kjørehastighet, økter med areal, tid og fremdrift, totaler for hele levetiden, oversikt over kart, fastvare og serienumre.

**RTK fix** er Toolkits vurdering, ikke det rå flagget: klipperens posisjoneringsflagg, hevet av RTK-mottakerens egen ferske måling når den sier Fixed eller Float — den samme verdien presisjonsvakten bedømmer ut fra (v2.2.2). Det rå flagget finnes fortsatt som **Position quality**.

De to mest nyttige er **Current zone** (nåværende sone) og **Current channel** (nåværende kanal). Klipperen melder ingen av dem — Toolkit regner dem ut fra posisjonen mot kartet ditt. Der soner overlapper, er Current zone sonen som klippes — sonen det pågående klippet valgte og ikke har fullført — ikke det polygonet klipperen tilfeldigvis står i. At **In dock channel** (i kanalen til ladestasjonen) slår seg på, er en ryddig utløser for garasjeporten, langt bedre enn å gjette ut fra status alene.

Slår du på **La Home Assistant styre klipperen**, legges klipperentiteten til (start, pause, til ladestasjon), samt Dock (keep task), Dock & cancel task, Cancel task, Clear error, Self-check og en Lights-bryter, slik at automasjonene dine og knappene i varslene kan styre klipperen. Når du slår det på, blir du spurt om klipperen skal holde seg koblet til skyen eller bare svare på kommandoer *(v2.8.6)* — se **Hold tilkoblet hele tiden** i **[Innstillinger](Settings-Tab-nb)**. Fjernkjøring er ikke en Home Assistant-entitet: det er Toolkits egen fjernstyringsvisning på dashbordet. **Tilbakestilling til fabrikkinnstillinger blir aldri gjort tilgjengelig.**

> Fra v1.50.2 finnes det ingen egen kameraentitet eller kamerabryter — direktekameraet ligger i
> dashbordets fjernstyringskort (Toolkits egen Fjernstyring-fane, innebygd nedenfor). Hvis du hadde den gamle
> kameraentiteten, fjerner oppdateringen den for deg.

---

## Entitetsnavn

Klipperens entiteter er oppkalt etter klipperen: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`, `lawn_mower.johnny_5_mower` (mellomrom blir understreker). Nye entiteter får disse navnene av seg selv. Entiteter du allerede hadde, beholder de gamle navnene sine (som `sensor.device_3ee0c0ecf1e4_battery`) til du gir dem nytt navn i **Innstillinger → Home Assistant → Entitetsnavn**:

| | |
|---|---|
| **Forhåndsvisning** | Viser hver entitets gamle og nye navn, automasjonene, skriptene, scenene og dashbordene som ville blitt oppdatert, og alt som må endres for hånd. Endrer ingenting. |
| **Gi nytt navn nå** | Lagrer en sikkerhetskopi, gir entitetene nye navn (historikken følger med) og oppdaterer automasjonene, skriptene, scenene og dashbordene som bruker dem. Elementer som ligger i YAML-filer, listes opp med den nøyaktige endringen du må gjøre for hånd. |
| **Last ned** | Lagrer disse elementene **slik de er nå** eller **med klippernavn-ID-ene**, med en liste over alle gamle og nye navn under for søk og erstatt. |
| **Gjenopprett / Oppdater** | Legger en nedlastet (eller redigert) fil tilbake i Home Assistant, etter å ha sikkerhetskopiert det den erstatter. |

Slår du **Aktiver Home Assistant og automasjoner** av, lagres den samme sikkerhetskopien først; slår du den på, får entitetene navn etter klipperen, og det som bruker dem, oppdateres.

## Slå det på

**Innstillinger → Home Assistant** har to beholdere, hver med sin egen bryter. **Telefonvarsler** ligger øverst og trenger ingenting annet. **Home Assistant og automasjoner** ligger under: én bryter, **Aktiver Home Assistant og automasjoner**.

Home Assistant snakker med enheter som denne over MQTT, så det trenger en broker: tillegget **Mosquitto broker**.

- **På Home Assistant-tillegget:** hvis Mosquitto ikke er installert ennå, ligger en **Installer Mosquitto**-knapp over bryteren og åpner tilleggets side i et nytt vindu; bryteren forblir grå til Mosquitto kjører, og blir så aktiv av seg selv uten oppdatering av siden. Når den er på, henter tillegget broker-innloggingen fra Home Assistants Supervisor og legger til MQTT-integrasjonen, området Lawn og dashbordet av seg selv. Ingen adresse, intet passord, intet tilgangstoken. Hvis Mosquitto stopper senere, sier oppsettet at du må starte (eller installere) det under Innstillinger → Tillegg → Mosquitto broker — Home Assistant lar ikke et tillegg starte andre tillegg *(v2.8.1)*.
- **På Windows, Docker, Linux eller macOS:** åpne **Home Assistant-adresse og tilgangstoken (kreves utenom tillegget)** over bryteren og skriv dem inn først (tokenet får du fra Home Assistant-profilen din → Sikkerhet → Langvarige tilgangstokener). Bryteren setter så opp alt, og installerer og starter Mosquitto via det tokenet når Home Assistant-oppsettet ditt har tillegg.

**Før den slås på**, ser Toolkit etter alt som kan kollidere, og ber deg bekrefte: Lymow-HA-integrasjonen (den og Toolkit deler den ene Lymow-skyforbindelsen og kaster hverandre ut), automasjoner som allerede viser til Lymow, en MQTT-integrasjon som peker på en annen broker — og en tidligere Toolkit-installasjon, der klipperenhetene, dashbordene og området Lawn gjenbrukes på stedet og de gamle broker-innloggingene fjernes.

**Den reparerer seg selv.** Ved hver oppstart, så snart en klipper er tilkoblet, sjekker Toolkit at Home Assistant svarer, at brokeren godtar den lagrede innloggingen og at klipperens entiteter finnes, og kjører oppsettet på nytt av seg selv hvis noe er galt. Det eneste den ikke kan reparere, er et token som Home Assistant avviser: panelet sier fra og ber om et nytt. Du trenger aldri å slette data og begynne på nytt.

## Dashbordet den lager

Ett dashbord per klipper, oppkalt etter klipperen: en oversiktslinje med batteri, status og feil, og under den Toolkits egen **fjernstyringsvisning** — direktekameraet og styrespaken — innebygd fra Toolkit. Ingenting annet: fjernkjøring skjer ikke via Home Assistant-entiteter, og det finnes ingen kjøreknapper, ikke noe «Where it is»-kort og ikke noe «Controls»-kort. Alle entiteter ligger fortsatt på klipperens enhetsside og i Oversikt for automasjonene dine.

På Windows, Docker, Linux og macOS ligger dashbordet i Home Assistants sidepanel med robotikonet. På tillegget er oppføringen i sidepanelet selve Toolkit, så dashbordet nås fra Oversikt eller via adressen sin.

## Telefonvarsler

**Innstillinger → Home Assistant → Telefonvarsler** — en egen beholder med egen bryter (v1.60.2). Den trenger **ikke** Aktiver Home Assistant og automasjoner, en broker eller noe oppsett: varslene går gjennom Home Assistant selv, til alle telefoner som har Home Assistant Companion-appen. På tillegget er det ingenting å sette opp i det hele tatt; på Windows, Docker eller Linux bruker den Home Assistant-adressen og tilgangstokenet fra beholderen Home Assistant og automasjoner nedenfor.

Meldingene er korte med vilje — telefonen viser klipperens navn som tittel, og teksten sier hva den gjør:

| Klipping | Hjemkjøring og lading | Problemer | Toolkit-handlinger |
|---|---|---|---|
| Klipping startet: Forhagen, Bakhagen | Kjører til ladestasjonen for å lade — gjenstår av jobben | Feil: Knivmotoren stoppet | Tidsplan Hverdager mislyktes: … |
| Gjenopptar jobben: Bakhagen | Kjører til ladestasjonen for å lade — jobb fullført | NØDSTOPP | Tidsplan Hverdager hoppet over: … |
| Sone fullført: Bakhagen | Fulladet | Feil fjernet | Toolkit oppdatert til 1.60.2 |
| Jobb fullført: 3 soner, 412 m², 58 min (41 %) | Stoppet i hagen | Sitter fast i Bakhagen | Toolkit-oppdatering mislyktes |
| Jobb avbrutt / Jobben endte på 41 % — uferdig | | Løftet | Trenger deg: autogjenopptak ga opp |
| Pauset i Bakhagen / Pauset: lav RTK | | Frakoblet / Tilbake på nett | PAUSE IKKE BEKREFTET, fortsatt Klipper |
| | | Geofence-lås | Sikkerhetsvakten RTK-presisjon sviktet |
| | | Ladefeil | Sikkerhetsstopp: … |
| | | Klippermelding #15 | Omgang 1 av 2 ferdig / Flere omganger stoppet: … |
| | | | Logg inn på Lymow igjen |
| | | | Klipp avbrutt: ikke startet av Toolkit |

Årsak og virkning er ett varsel: når Toolkit setter klipperen på pause på grunn av RTK-presisjon eller en tapt forbindelse til basen, har Pauset-linjen med årsaken, og klipperens egen Pauset et øyeblikk senere gjentas ikke; et gjenopptak som Toolkit utførte, følger med i Gjenopptar jobben-linjen («Gjenopptar jobben: Bakhagen, RTK tilbake»). **Gjenopptar jobben** navngir den første sonen i jobben som klipperen ikke har fullført — dit den er på vei, også når den starter fra ladestasjonen. **Hver tur til ladestasjonen er ett
varsel** *(v2.8.5)*, sendt når utfallet er kjent: «Kjører til ladestasjonen for å lade — gjenstår av jobben» (eller «gjenstår av jobben, gjenopptas ikke av seg selv» når Lad opp og gjenoppta er av, pluss «(regn)» ved hjemkjøring på grunn av regn), «— jobb fullført», «— jobb
avbrutt» eller «— jobben endte på 41 %». En ladepause er det varselet og deretter «Gjenopptar jobben»; Fulladet sendes ikke
for den. En hjemkjøring på grunn av en feil fortelles av feilens eget varsel. Kjører hjem, I ladestasjonen, Regn og hjemkjøring ved lavt batteri utløser fortsatt
Home Assistant-hendelsen, men sendes ikke til telefonen. «Feil» venter ti sekunder på navnet på feilen.

**Hvert varsel har sin egen bryter.** **Velg varsler…** åpner hele listen over de 31 meldingene — én rad per melding, hver med en av/på-bryter, den nøyaktige teksten telefonen vil vise, og en **Test**-knapp som sender akkurat den meldingen til telefonene dine nå. Alle på / Alle av per gruppe, Standard og et søkefelt; tallet ved siden av knappen viser hvor mange som er på. Det er én liste for hele kontoen, lagret i Toolkit, så alle nettlesere ser det samme. En melding sendes bare når Push-varsler til Home Assistant-appen er på, gruppen er på og dens egen bryter er på; hendelsesentiteten utløses fortsatt for hver hendelse. Meldingene og knappene deres kommer på språket som er valgt i Innstillinger. Knappene **Pause, Gjenoppta, Til ladestasjon, Stopp og kjør hjem, Avbryt oppgave og Fjern feil** følger med varselet og bruker samme kommandovei som knappene på dashbordet, så de krever **La Home Assistant styre klipperen**. Hver hendelse utløser også en Home Assistant-**hendelsesentitet** per klipper, for dine egne automasjoner og høyttalerkunngjøringer.

Varslene avhenger ikke av hendelsesloggen: de sendes selv om Loggfør hendelser er slått av.

---

## Slå det av

Slå av **Aktiver Home Assistant og automasjoner**. Publiseringen stopper, og en liste lar deg velge hva som skal fjernes: klipperenhetene og entitetene deres, og dashbordene og området Lawn (begge avkrysset som standard). MQTT-integrasjonen, innloggingen dens og Mosquitto-brokeren tilbys bare når ingenting annet i Home Assistant bruker MQTT, og er ikke avkrysset som standard — noen andres Zigbee-bro eller sensorer forsvinner aldri sammen med Toolkit. På tillegget fjernes selve Mosquitto under Innstillinger → Tillegg: Home Assistant lar ikke et tillegg fjerne andre tillegg, så listen sier fra om det *(v2.8.1)*. Innstillingene og tokenet ditt beholdes, så det er ett klikk å slå det på igjen. Av forblir av, også på tillegget.

## Problemer?

**«Home Assistant har allerede en MQTT-integrasjon…»** — Home Assistant tillater bare én MQTT-integrasjon, og ingen av klipperens entiteter kom gjennom den som finnes, så den peker på en annen broker. Fjern den under **Innstillinger → Enheter og tjenester → MQTT**, og slå deretter **Aktiver Home Assistant og automasjoner** av og på igjen, med fjerningene ikke avkrysset. Hvis du nettopp slo på strømmen av data, vent noen sekunder og prøv igjen først.

**Ingenting vises i Home Assistant** — sjekk at **Aktiver Home Assistant og automasjoner** er på og at panelet sier **På.** med et antall entiteter. Brokeradresse, brukernavn og passord er de vanlige synderne.

**Knappene og bryterne mangler** — **La Home Assistant styre klipperen** er av. Når den er av, publiseres de ikke i det hele tatt, så det finnes ingenting å finne i Home Assistant.

**«Home Assistant avviste tokenet»** — tokener kan trekkes tilbake og overlever ikke enkelte gjenopprettinger. Lag et nytt og lim det inn igjen.

**«Denne Toolkit publiserer ikke: brokeren bekreftet ikke tilkoblingen.»** — som regel er broker-innloggingen slettet i Home Assistant. Slå **Aktiver Home Assistant og automasjoner** av og på igjen, med fjerningene ikke avkrysset: den merker at innloggingen ikke lenger virker, lager en ny og kobler til på nytt. En broker du har satt opp selv, blir aldri rørt.

Mer i **[Feilsøking](Troubleshooting-nb)**.
