🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt) · [🇨🇳 简体中文](Settings-Tab-zh) · [🇵🇱 Polski](Settings-Tab-pl) · [🇭🇷 Hrvatski](Settings-Tab-hr) · [🇸🇮 Slovenščina](Settings-Tab-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Settings-Tab-ms) · [🇮🇳 தமிழ்](Settings-Tab-ta)

# ⚙️ Innstillinger-fanen

Alt du stiller inn. Hver kontroll her har en **?**-hjelp ved siden av seg som forklarer, på vanlig
norsk, nøyaktig hva den gjør — kan en verdi endres, har den hjelp.

> **Innstillingene gjelder med en gang du gjør dem**, så forhåndsvisningen på kartet oppdateres mens du drar. Det betyr at du
> ikke trenger å lete etter en Lagre-knapp — men det betyr også at å åpne et vindu bare for å se ville endret
> ting. Hvert innstillingsvindu har derfor en **Avbryt**-knapp som setter alt tilbake nøyaktig
> slik du fant det, også kartfarger og overleggsbrytere. **Ferdig** beholder det du endret.

Fra **v1.44.0** er Innstillinger delt inn i **seksjoner langs venstre side** i stedet for én lang rulleside —
klikk på en seksjon for å hoppe rett til den. På en telefon blir seksjonene en rad med brikker øverst.
Toolkit husker hvilken du sist var i.

## 🚜 Kopier innstillinger til andre klippere 🧰

Kopierer denne klipperens Toolkit-innstillinger til **én annen klipper eller alle på en gang** — for deg som kjører
flere maskiner på samme kart, så du setter opp én og kopierer den i stedet for å gjøre jobben på nytt.

Kryss av for det som skal kopieres:

| | |
|---|---|
| **Sone- og klippeinnstillinger** | presisjonsgrenser per sone, moduser for forbindelsesvakten og klippeinnstillinger (høyde, klippehastighet, kniv, mønster, sporavstand, kant), pluss de globale klippeinnstillingene dine |
| **Sikkerhet, vakter, varmebånd og friskhet** | hele panelet Advarsler og feil (inkludert avbryting av klipp Toolkit ikke startet), pluss terskler for varmekartbåndene og dagterskler for friskhet — nedtonet mens **Samme innstillinger for alle klippere** er på, fordi alle klipperne allerede har de samme |
| **Innstillinger for kanalkjøring** | hindringsmodus, klippedekkhøyde i kanal, hjulløft |
| **Justering av flyfoto** | forskyvningen av flyfotoet som du dro på plass |

**Sjekk hva som kopieres** viser planen før du bekrefter. Ingenting sendes til noen klipper — en klipper
som ikke er tilkoblet, henter innstillingene neste gang den kobler til. Ladestasjonen, fjernforbindelsen, innloggingen,
klippehistorikken og dekningen kopieres aldri, og det gjør heller ikke registrert varme eller klippet område: det er
det hver maskin faktisk har målt.

Soneinnstillinger matches etter sone, så klipperne må være på samme kart.

## 🩹 Advarsler og feil 🧰

Den store, og grunnen til at mange installerer Toolkit. Den følger med på klipperens status
*og* feilkodene dens i bakgrunnen og griper inn automatisk — fjerner feil, pauser
ved dårlig GPS, fortsetter når ting kommer seg. Den endrer aldri hva klipperen *oppdager*; den bestemmer
hva som skjer etterpå.

*(v1.46)* **Hver feil har sin egen bryter og sitt eget antall omstartsforsøk**, gruppert etter
den delen av maskinen den kommer fra. Åpne en kategori for å se hva hver feil betyr, og velg hva
Toolkit gjør med den. En feil som er slått **av**, blir ikke ignorert — klipperen stopper fortsatt, og du får
fortsatt varsel; den blir bare ikke startet på nytt for deg.

**Noen feil trenger alltid deg** — løftet, veltet, utrygt fall, utenfor grensene. Toolkit sender
ingenting i det hele tatt til klipperen mens en slik feil er aktiv.

Den virker bare mens Toolkit kjører, og derfor er tjenesten som alltid er på, så viktig.

Det er også her **🛟 Hev klippedekket for å komme løs** finnes — ved blokkert kniv, fastkjørt klipper eller hjulspinn
hever den klippedekket, fortsetter og går tilbake til din høyde etter en feilfri kjøring, med et tak på antall forsøk.

**🏠 Klipperen kjører hjem ved feil** er også her. Den er en innstilling **på selve klipperen** —
den samme som den offisielle Lymow-appen har — vist og satt her så begge appene alltid er enige. I praksis
overstyrer den autogjenopptak: klipperen drar hjem i løpet av sekunder etter en feil, lenge før autogjenopptakets
ventetid er over. Slå den av hvis du heller vil at Toolkit skal få en stoppet klipper i gang igjen der den står.

**🚫 Avbryt klipp som Toolkit ikke startet** *(v2.8.1, av som standard)* avslutter et nytt klipp som ble startet for hånd
fra den offisielle appen, med klipperens knapp eller av en annen Toolkit — i løpet av sekunder — og **Etter avbrytelse**
sender klipperen til ladestasjonen eller lar den stå der den stoppet. Et klipp denne Toolkit startet, en fortsettelse etter lading
og et klipp startet av en tidsplan laget i den offisielle appen blir aldri avbrutt.

**⚙️ Samme innstillinger for alle klippere** *(v2.8.1)* står øverst i dette panelet når kontoen din har mer enn én
klipper. **På:** ett sett Advarsler og feil for alle klippere — feilhåndtering, autogjenopptak, redning ved å heve klippedekket, avbryting av
klipp Toolkit ikke startet, klipperens egen hjemkjøring ved feil, RTK- og forbindelsesvaktene og varmekartene
(Kart-fanen ⚙️), RTK-målingene og ladeloggene, Loggfør hendelser og friskhetsdagene — også en klipper som legges til senere.
Når du slår den på, spør den først, og alle klipperne får innstillingene til klipperen på skjermen. **Av:** hver klipper
har sine egne; klipperne vises som en liste — trykk på dem du endrer, og **Lagre** bruker det som vises på
hver av dem (panelet sier fra når de valgte klipperne er satt forskjellig). Hver lagring nevner klipperne den gjaldt
for, og hendelsesloggen til hver klipper registrerer det. Dette er innstillingene til denne Toolkit: en annen installasjon (Home
Assistant-tillegget, en annen datamaskin) har sine egne.

👉 Alle detaljer, alle valg og hva den med vilje ikke gjør:
**[Sikkerhetsvakter og automatisk gjenoppretting](Safety-Guards-and-Auto-Recovery-nb)**

## 💾 Kart — sikkerhetskopiering og gjenoppretting ✅

Ta sikkerhetskopi av det gjeldende kartet, **gi navn** til sikkerhetskopiene, **gjenopprett** et lagret kart og **kopier et kart
mellom to klippere** som deler samme RTK-base (vis den andre klipperens sikkerhetskopier og gjenopprett én). Sikkerhetskopiene er gjenopprettingspunkter i skyen, så du kan
gjenopprette dem til samme klipper eller en annen du eier.

👉 **[Kart, soner og sikkerhetskopier](Maps-Zones-and-Backups-nb)**

## 💾 Innstillinger — sikkerhetskopiering og gjenoppretting 🧰 *(v2.14.0)*

Flytt Toolkit til en annen datamaskin eller plattform (Windows, Mac, Linux, Docker eller Home Assistant-tillegget) uten
å sette den opp på nytt.

- **Last ned innstillinger** lagrer én fil med alle innstillingene du har gjort — preferanser, Advarsler og feil, tidsplaner,
  klippeinnstillinger per sone, forskyvningen av klippevinkelen, kanalinnstillinger, steder, navn på RTK-baser, justeringen av
  flyfotoet og Home Assistant-valgene dine — pluss det kartet viser: det klippede området, friskhetsregisteret og
  RTK- og forbindelsesvarmekartene. Innloggingen, passordene og tokenene dine er aldri med.
- På den nye Toolkit **logger du inn med samme metode som før** (e-post, Google eller Apple — adressen utenfra følger
  kontoen din), og deretter **Gjenopprett fra fil**. Toolkit viser hva filen vil endre og om klipperne i den er på
  denne kontoen, tar vare på en kopi av de nåværende innstillingene dine, skriver filens innstillinger og kontrollerer hver verdi etterpå.
- **Innstillinger fra før gjenopprettingen** laster ned den kopien, så en gjenoppretting kan angres ved å gjenopprette den.
- Gjenopprettingen venter mens en klipper klipper eller en kjøring med flere omganger eller flere kart pågår.
- Slå av den gamle Toolkit først: to Toolkit-installasjoner på én konto konkurrerer om adressen utenfra.

## 🛰 Flere RTK 🧰 *(v2.7.1)*

For en hage med **mer enn én RTK-basestasjon**. Gi hver base et navn og knytt hvert lagrede kart til
basen det ble kartlagt med, så gjenoppretting av et kart kobler riktig base før klipperen klipper, og
posisjonen og varmekartene stemmer — alltid bare med klipperen i ladestasjonen *(v2.8.0)*. Hver base får også
sin egen justering av flyfotoet: trykk **Juster flyfoto** på hver base én gang per flyfotoleverandør
*(v2.8.0)*. En hage med bare én base trenger aldri dette.

👉 **[RTK- og forbindelsesvarmekart](RTK-and-Link-Heat-Maps-nb)**

## 📷 Kamera — signalnivåer 🧰

Når direktekameraet mister bildet, kobler det seg til igjen av seg selv, og Auto bytter mellom WiFi og 4G
på egen hånd. Nivåene som styrer begge deler, stiller du inn her, **per klipper**, og de lagres på
selve Toolkit, så hver nettleser og enhet du logger inn fra, bruker de samme nivåene, og en oppdatering beholder
dem. Standardverdiene er nøyaktig det Toolkit gjorde før disse kontrollene fantes.

- **Bare WiFi — koble til igjen når WiFi-signalet er minst** (standard -70 dBm). Senk det mot
  -95 dBm hvis klipperen din jobber med svakt signal i en del av hagen og kameraet aldri kom tilbake av
  seg selv der.
- **Vent på et minste 4G-signal før hvert 4G-forsøk** (av som standard: et tapt 4G-bilde prøves på nytt
  hvert 5. sekund). Slå det på for å la hvert nytt forsøk vente på 4G-nivået på glidebryteren som dukker opp.
- **Auto — gå fra WiFi til 4G ved**: **Tapte bilder** (standard, 5 per sekund målt mot bildets egen
  normale bildefrekvens) eller **WiFi-signal (dBm)**. Hvert valg viser sin egen glidebryter. Et bilde under 3 bilder i
  sekundet er alltid en grunn til å bytte.
- **Auto — tilbake til WiFi når WiFi-signalet er minst** (standard -70 dBm). Det holder seg alltid minst
  5 dBm over nivået for å gå fra WiFi, så Auto ikke kan bytte fram og tilbake; Toolkit sier fra når den
  flytter et av dem for å holde avstanden.

En direktelinje over glidebryterne viser klipperens nåværende WiFi- og 4G-signal og, mens et Auto-bilde over WiFi
kjører, bildefrekvensen og tapte bilder, så du velger et nivå med det virkelige tallet foran
deg. **Gjenopprett standard** setter én klipper tilbake til oppførselen fra før 2.1.5. dBm er signalstyrke: nærmere
0 er sterkere, -65 dBm er sterkt, -95 dBm veldig svakt.

## 🌍 Konto ✅

Logg inn fra **hvilken som helst region** — **USA øst (Ohio) — Amerika**, **Europa (Irland)**, **Asia og Stillehavet (Sydney)**, **Asia og Stillehavet (Hongkong)**, **Asia og Stillehavet (Singapore)** — og det er en **Logg ut**-knapp
øverst: **Logg ut av denne enheten** for å bytte region eller konto, eller **Logg ut av alle enheter**
*(v2.8.0)* for å avslutte alle økter på Lymow-kontoen din på en gang — den offisielle appen på alle telefoner, alle
Toolkit-installasjoner og Home Assistant-tillegg. Alle logger da inn igjen med passordet ditt. Hvis klipperen din ikke vises i listen, er
regionen nesten alltid grunnen. Se **[Første oppstart og innlogging](First-Run-and-Sign-In-nb)**.

## 💡 Lys 🧰

Seksjonen **Lys** (kalt *Nattlys* før v2.7.2) styrer to separate lys på
klipperen: **frontlyset** den kjører med om natten, og de røde/grønne **indikator-LED-ene** på karosseriet.

### 🌙 Kjør om natten med lys

Dette er klipperens egen **Headlight Mode** (frontlysmodus — samme innstilling som i Lymow-appen), satt herfra.
Toolkit skriver tidsvinduet **til klipperen**, kontrollerer at klipperen tok det imot, og deretter
kjører klipperen det selv — enten Toolkit er åpen eller ikke. *(v2.7)*

Velg en **Modus**:

- **Faste tider** — Fra og Til som du angir.
- **Solnedgang til soloppgang** — beregnet hver dag ut fra klipperens egen posisjon (kartets origo eller
  siste GPS-posisjon), fordi klipperen ikke har noen dagslyssensor. **Margin** legger til minutter med mørke på
  hver side: vinduet åpner så mange minutter før solnedgang og lukker så mange minutter etter
  soloppgang (20–30 dekker skumring og daggry). Panelet viser dagens beregnede solnedgang, soloppgang og tidsvindu.

Uansett tennes lysene **bare mens klipperen faktisk klipper eller kjører** innenfor
tidsvinduet — aldri mens den venter, lader eller står i ladestasjonen. **Å kjøre tilbake til ladestasjonen regnes som
kjøring**: klipperen har lyset på hele veien hjem, fordi det er da den trenger å se
ladestasjonens QR-kode, og lyset slukkes når den er fremme.

Klipperen holder tidsvinduet sitt etter UTC-klokken; Toolkit regner om fra Toolkit-**tidssonen** din
(neste seksjon) den dagen den skriver, og skriver på nytt når sommertid endrer det. Linjen
**Lagret på klipperen** under tidsplanen viser hva klipperen faktisk har, i din tid, og
sier fra når en skriving ikke ble bekreftet. Å slå av tidsplanen fjerner bare et tidsvindu som Toolkit
skrev; et tidsvindu du satte i Lymow-appen, lar den være.

Kryss av for **Ta med indikator-LED-er** for at LED-ene på karosseriet (nedenfor) skal tennes i de samme nattlystimene
mens klipperen jobber — det er Toolkit som gjør det, så den må kjøre.

Et **manuelt** trykk på frontlyset slår det av eller på med en gang, på kameraet eller på **[Oversikt](Overview-Tab-nb)**.

### 💡 Indikator-LED-er *(v2.7.3)*

Klipperens røde og grønne **status-LED-er på karosseriet** — det Lymow-appen kaller **Vehicle LED**. Bryteren
slår dem **på eller av**, og viser alltid tilstanden klipperen selv melder, så en endring
her vises også i den offisielle appen. Av holder dem mørke; på tenner dem. Bruk **Ta med indikator-LED-er**
under *Kjør om natten med lys* (ovenfor) hvis du bare vil ha dem på i nattlystimene dine. I
**Flåtemodus** velger du klipperen i seksjonens velger — hver klippers LED-er er dens egne.

## 🕐 Tidssone 🧰

**Still inn denne tidlig — den påvirker mye mer enn det ser ut som.** Én sone styrer hvert klokkeslett
Toolkit *viser* deg og hvert klokkeslett den *handler* etter:

- tidsstempler i loggen og hendelsene
- **[klippekalenderen](Calendar-and-Scheduling-nb)** — inkludert hvilken dag hvert klipp havner på
- tidspunktene **tidsplanene** dine starter
- Fra/Til-vinduet for nattlyset ovenfor
- tidspunktet automatiske **[oppdateringer](Updating-nb)** installeres

Sett den til sonen **klipperen** din er i. Det er ikke alltid sonen til telefonen eller datamaskinen
du tilfeldigvis ser på Toolkit fra, og det er ikke sonen til maskinen som kjører den —
en NAS eller en server er veldig ofte satt til UTC.

### Klipperklokker *(v2.14.9)* ✅

Under sonevelgeren viser **Klipperklokker** hver tilkoblet klipper med fastvaren og tidssonen den bruker for
sine egne tidsplaner, nattlys og timer for Lad opp og gjenoppta. Det er **én innstilling som deles med den offisielle Lymow-appen**:
velg en sone her (eller gi klipperens sted sin egen sone), så skriver Toolkit den til klipperen og appen viser
den; velg en sone i appen, så har klipperen den, og Toolkit viser og bruker den. **Sett nå** skriver sonen som er valgt her,
med en gang. Klipperfastvare **v2.1.51.2 og nyere** holder sonen etter navn og justerer for sommertid av seg selv;
eldre fastvare holder en fast forskyvning fra UTC, som Toolkit retter ved hvert skifte til og fra sommertid. Tidsplaner laget
i den offisielle appen vises i [Kalender](Calendar-and-Scheduling-nb) på det tidspunktet klipperen faktisk kjører dem.

**Juster for sommertid** — la denne være **på**, så følger klokken årstidene slik
regionen din gjør, og 20:00 forblir 20:00 både sommer og vinter. Slå den **av**, så
holder Toolkit én fast forskyvning fra UTC hele året: New York blir værende på UTC−05:00 selv i juli. Panelet
viser forskyvningen som gjelder akkurat nå, og advarer deg når en fast forskyvning har kommet en time
i utakt med klokkene i regionen din.

## 🔋 Lad opp og gjenoppta ✅

To brytere, begge ekte innstillinger på klipperen — den offisielle appen ser også hver endring. Klipperen bruker Ikke forstyrr-timene
enten Automatisk Lad opp og gjenoppta er på eller av (den offisielle appen gjør det samme), så hver bryter er uavhengig
*(v2.12.1)*.

- **Automatisk Lad opp og gjenoppta** (bryter) — den offisielle appens bryter for Lad opp og gjenoppta. På: klipperen kjører til ladestasjonen for å lade ved
  returnivået ditt og drar ut igjen for å fullføre klippet når den når gjenopptaksnivået ditt, innenfor Ikke forstyrr-timene.
  Av: den klipper til batteriet er lavt og blir stående i ladestasjonen, og Toolkit sender den heller aldri ut igjen.
- **Ikke forstyrr** (bryter) — den offisielle appens Ikke forstyrr. På: klipp kan bare starte mellom **Starttid** og
  **Sluttid** (i din lokale tid; appen viser de samme timene omvendt) — ingen klipp startes utenfor dem,
  verken fra Toolkit, dens tidsplaner eller den offisielle appen, og klipperen drar bare ut igjen etter lading innenfor dem. Timene
  kan gå over midnatt (06:00 til 23:00 gir stille fra 23:00–06:00). Av: klipp kan starte når som helst — Toolkit
  skriver samme Starttid og Sluttid til klipperen, som er det den offisielle appen skriver når Ikke forstyrr er av.
- **Kjør til ladestasjonen ved** / **Gjenoppta etter lading til** — 5–95 % i trinn på 5 %; gjenopptak er alltid over retur.
- **Timer** *(v2.12.0)* — **Faste tider** = Starttid og Sluttid slik du angir dem. **Sol og dugg (automatisk)** =
  Toolkit regner ut timene hver dag fra klipperens posisjon og skriver dem til klipperen, så de gjelder selv når
  Toolkit er lukket. **Start klipping**: et bestemt antall **Minutter etter soloppgang**, eller **Når duggen har tørket (værvarsel)**. **Stopp klipping**: **Ved solnedgang** (minus **Minutter før solnedgang**), eller **Når duggen legger seg (værvarsel)**
  — som kan være godt etter mørkets frembrudd en tørr kveld. Et valg som bruker værvarsel, ber deg først godta å dele klipperens
  **område** (posisjonen avrundet til omtrent 11 km, aldri det nøyaktige stedet) med den gratis værtjenesten Open-Meteo;
  værvarselet hentes bare etter at du har godtatt, hver 3. time og hver dag, og **Stopp deling** avslutter det. Hvis
  værvarselet ikke kan hentes den dagen, følger timene soloppgang + minuttene dine og solnedgang, og statuslinjen sier fra.
  Statuslinjen viser dagens timer, soloppgang og solnedgang, når duggen tørker og legger seg, og om klipperen
  har bekreftet dem.

Panelet viser det klipperen selv melder. **Lagre** venter til klipperen har meldt sin nåværende innstilling,
sender hele innstillingen og sier så om klipperen bekreftet den. Toolkit holder seg til de samme timene når den
sender klipperen ut igjen etter lading. Hvis tidene noen gang ser nedtonet ut i Lymow-appen, angir du dem én gang til.

## 🌐 Språk 🧰

**Vis Toolkit på** ett av 24 språk: engelsk (USA), engelsk (Storbritannia), nederlandsk, tysk, fransk,
spansk, dansk, finsk, svensk, tsjekkisk, slovakisk, ungarsk, estisk, latvisk, litauisk, italiensk,
portugisisk, forenklet kinesisk, polsk, kroatisk, slovensk, norsk, malayisk og tamil. Hver fane, hjelpetekst, melding og wikilenkene følger det, og datoer og klokkeslett
skrives slik språket ditt skriver dem.

Valget **lagres på serveren**, så det er standarden for hele installasjonen — hver
nettleser, telefon og Home Assistant-panel som åpner Toolkit, viser samme språk. Du kan
også velge det på innloggingsskjermen før du har logget inn. Når du endrer det, lastes siden inn på nytt.

Oversettelsene blir gjennomgått av eiere i fellesskapet. Hvis en formulering ser feil ut, bruker du **Foreslå en
bedre formulering** i Språk-panelet — den åpner en forhåndsutfylt rapport med den aktuelle teksten.

## 📏 Enheter ✅

**Britiske eller metriske** enheter for alt som vises — presisjon i yards eller meter, areal, klippehøyde
og så videre.

## ⚙️ Klippevalg ✅

Ekte innstillinger på klipperen, der hver viser **hva klipperen din er satt til nå**, så du kan sammenligne
dem med den offisielle appen.

| Innstilling | Hva den gjør |
|---|---|
| **Klipp i regn** | Om klipperen skal klippe når det regner. Når den er av og det oppdages regn, kjører klipperen til ladestasjonen og du får et varsel — og en tidsplan som starter mens det regner, starter ikke noe klipp. |
| **Håndbrekk ved lading** | En parkeringsbrems for ladestasjonen: **På** låser klipperens hjul mens den lader, så den ikke kan rulle eller skyves av ladekontaktene. **Av** lar dem gå fritt. *(Het «Charging lock» (ladelås) før v1.48.1.)* |
| **Rute hjem til ladestasjonen** | Veien hjem. **Direkte rute** kjører rett tilbake over plenen; **Følg kanten** går i stedet langs kanten av sonen — lengre, men den holder seg til grensen. *(Nytt i v1.48.1.)* |
| **Ignorer ugress og småtrær under forflytning** | Den offisielle appens bryter *(v2.12.0)*: med Smart unngåelse av hindringer på lar **På** klipperen kjøre over ugress og småtrær mens den forflytter seg med knivene av (til en annen sone eller tilbake til ladestasjonen) i stedet for å styre rundt dem; **Av** styrer rundt dem. Lagret på klipperen; kan bare brukes mens Unngå hindringer er Smart, og klipperen må stå i ro for at den skal kunne endres. |

Alle fire lagres **på klipperen**, så de gjelder også for planlagte klipp og for klipp startet fra den
offisielle appen. Når du endrer en, leser Toolkit den tilbake fra klipperen og melder den først som
lagret når klipperen bekrefter den.

> **Rettet i v1.48.1:** alle disse innstillingene der verdien er en «null» — **Klipp i regn → Av**,
> **Håndbrekk ved lading** og **Følg kanten** — ble mistet på veien til klipperen, som
> da beholdt det den allerede hadde. Å velge dem så ut til å virke, men endret ingenting. Nå blir de
> brukt som de skal.

Nedtrekkslistene viser ikke lenger «Velg…» — hver starter på klipperens faktiske innstilling. Til klipperen
har meldt en, venter kontrollen i stedet for å vise en verdi den ikke har bekreftet.

## 📱 Telefontilgang og varsler 🧰

En gratis, sikker lenke for å nå Toolkit fra hvor som helst — **ingen konto å opprette, ingen ruteroppsett,
ingen portvideresending** — pluss en **QR-kode** for å legge den til på telefonens startskjerm som
en app.

Adressen er **permanent**: den forblir den samme etter at klipperen eller Toolkit starter på nytt, og
det **kontrolleres at den faktisk kobler til før QR-koden vises**, så du aldri skanner en død lenke.

👉 **[Fjerntilgang og telefonen din](Remote-Access-and-Phone-nb)** — inkludert hva det betyr for
sikkerheten, og hvordan du slår det av.

**Push-varsler** finnes i samme seksjon: varsler på låseskjermen uten app og uten Home
Assistant, gjennom telefonens egen nettleser, gratis. Slå det på fra telefonen: åpne Toolkit fra https-lenken
utenfra, legg den til på startskjermen (ett trykk på Android; to trykk på iPhone, vist på siden),
og trykk **Slå på for denne telefonen**. Samme meldinger og samme **Hvilke varsler**-liste som
Home Assistant-kanalen; én kanal om gangen. Hel side: **[Push-varsler](Push-Notifications-nb)**.

**Lymows egne varsler** *(v2.8.1)*: meldingene den offisielle appen får (klipping startet, regn, feil
ved lading) kommer gjennom samme kanal, én per hendelse. **Varselnivå** som vises der, er den offisielle
appens egen innstilling per klipper; Toolkit holder den på **Alle**, og den er låst, fordi Toolkit også våkner
og handler på disse meldingene. Hva som når telefonen din, velges fortsatt i **Hvilke varsler**.

**Hold tilkoblet hele tiden** *(v2.8.1, under Tilkoblinger)*: en bryter, av som standard. Når klipperen har stått
stille i ett minutt uten noe å registrere, kobler Toolkit fra Lymow-skyen slik den offisielle appen
gjør når den er lukket, og kobler til igjen i det øyeblikket Lymow sier at klipperen startet, fortsatte eller stoppet på grunn av
en feil, når du åpner siden, sender en kommando, før en tidsplan i Toolkit, og for kameraet. På = hold tilkoblet
døgnet rundt, som før. Se **[Avanserte data](Advanced-Data-Tab-nb)** → Skytrafikk.

**Nettverksprioritet** *(v2.8.6, under Tilkoblinger)*: klipperens egen innstilling, den samme som i den offisielle appen under
Innstillinger → Nettverk → Nettverksprioritet, for hver klipper. **WiFi foretrukket**: klipperen bruker WiFi når det er tilgjengelig,
og bytter til 4G av seg selv hvis WiFi faller ut. **4G foretrukket**: den bruker alltid mobildata når 4G er tilgjengelig —
det kan påløpe kostnader for mobildata. Toolkit spør før den bytter, og sier fra når klipperen har bekreftet det.


## 🌱 Friskhetsterskler 🧰

Hvor mange dager før en sone blir oransje, og hvor mange før den blir rød. Dekkes i
**[Kalender og planlegging](Calendar-and-Scheduling-nb)**.

## 🛰 RTK-presisjon og forbindelsesgrenser 🧰

Hvor presis GPS-posisjonen må være før Toolkit pauser klipperen, og hva en brutt radioforbindelse
gjør — begge kan settes **per sone eller kanal**, ikke bare globalt, pluss en avstand for «hopp over nær ladestasjonen»
for hver. Disse kontrollene finnes i kartets innstillinger for **Presisjonsvarmekart (🛰)** og **Varmekart for forbindelsen (📡)**,
der du kan se og velge sonene.

👉 **[RTK- og forbindelsesvarmekart](RTK-and-Link-Heat-Maps-nb)**

## 🔑 Dashbordpassord — ikke i Innstillinger

Passordet som beskytter selve nettsiden — atskilt fra Lymow-kontoen din. Det er det som
hindrer alle andre på nettverket ditt (eller på internett, hvis du har slått på fjernlenken) i å
kjøre klipperen din. Velg et sterkt passord.

Det finnes ingen passordkontroll i Innstillinger. Du angir det på Toolkits første skjermbilde (**Opprett et app-passord**, minst 4 tegn). For å endre det bruker du **Glemt passordet?** på opplåsingsskjermen: det fjerner
passordet så du kan angi et nytt, og av sikkerhetshensyn logger det også Toolkit ut av Lymow-kontoen din,
så du logger inn på Lymow igjen etterpå — inntil du gjør det, stopper planlagte klipp og sikkerhetsvaktene. Kartene,
sikkerhetskopiene og innstillingene dine beholdes. Se **[Første oppstart og innlogging](First-Run-and-Sign-In-nb)**.

En ekstra lås for det samme skjermbildet, **Tofaktorautentisering**, finnes i seksjonen **Sikkerhet** —
se **[Tofaktorautentisering](Two-Factor-Authentication-nb)**.

## 🔔 Oppdateringer — en egen fane

Oppdateringer er ikke en seksjon i Innstillinger: siden **v2.7.1** er det en egen fane, **Oppdateringer**, etter Innstillinger. Å se etter
oppdateringer, automatiske installasjoner, installasjonstidspunktet og **Tilbakerullingsversjon** finner du der — se **[Oppdatering](Updating-nb)**.

## Finner du ikke en innstilling?

Noen ting finnes der du bruker dem, i stedet for i Innstillinger:

| Du ser etter | Det er her |
|---|---|
| Klippehøyde, hastighet, mønster, vinkel, sporavstand, klipperekkefølge | **Klippeinnstillinger** på kartet — **[Klippeinnstillinger forklart](Cutting-Settings-Explained-nb)** |
| Knivhastighet per sone, RTK-grenser per sone | Innstillinger for kartoverlegg — **[RTK-varmekart](RTK-and-Link-Heat-Maps-nb)** |
| Farge for klippet område og tømming | Overleggsraden på kartet — **[Oversikt](Overview-Tab-nb)** |
| Kameraets valg av WiFi/4G | **[Fjernstyring-fanen](Remote-Tab-nb)** |
| Kameraets signalnivåer — nivå for å koble til igjen, minste 4G, når Auto går fra og tilbake | Seksjonen **Kamera** ovenfor |
| Tidsplaner | **[Kalender](Calendar-and-Scheduling-nb)** |
