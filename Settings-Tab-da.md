🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Fanen Indstillinger

Alt det, du konfigurerer. Hver kontrol her har et **?**-hover ved siden af sig, som med almindelige
ord forklarer præcis, hvad den gør — kan en værdi ændres, har den hjælp.

> **Indstillinger træder i kraft, mens du laver dem**, så kortvisningen opdateres, mens du trækker. Det betyder, at du
> ikke skal lede efter en Gem-knap — men det betyder også, at det ville ændre ting bare at åbne et vindue
> for at kigge. Hvert indstillingsvindue har derfor en **Annuller**-knap, som sætter alt tilbage præcis,
> som du fandt det, inklusive kortfarver og overlejringsknapper. **Færdig** beholder det, du ændrede.

Fra **v1.44.0** er Indstillinger delt op i **sektioner ned langs venstre side** i stedet for én lang rulleliste —
klik på en sektion for at hoppe direkte til den. På en telefon bliver sektionerne til en række chips øverst.
Toolkittet husker, hvilken du sidst var i.

## 🚜 Kopiér indstillinger til andre plæneklippere 🧰

Kopierer denne plæneklippers Toolkit-indstillinger til **én anden plæneklipper eller alle på én gang** — til dig,
der kører flere maskiner på samme kort, så du sætter én op og kopierer i stedet for at gentage arbejdet.

Sæt flueben ved det, der skal med:

| | |
|---|---|
| **Zone- og klippeindstillinger** | præcisionsgrænser per zone, forbindelsesvagtens tilstande og klippeindstillinger (højde, klippehastighed, kniv, mønster, afstand, kant) samt dine globale klippeindstillinger |
| **Sikkerhed, vagter, varmebånd og friskhed** | hele panelet Advarsler og fejl (inklusive annullering af klipninger, Toolkittet ikke startede) samt varmekortenes båndtærskler og friskhedens dagstærskler — nedtonet, mens **Samme indstillinger for alle plæneklippere** er slået til, fordi alle plæneklippere allerede har de samme |
| **Kørselsindstillinger for kanaler** | forhindringstilstand, klippedækkets højde i kanaler, hjulløft |
| **Justering af luftfoto** | den billedforskydning, du trak på plads |

**Se, hvad der kopieres** viser planen, før du bekræfter. Intet sendes til nogen plæneklipper — en plæneklipper,
der ikke er tilsluttet, samler indstillingerne op, næste gang den tilslutter. Ladestationen, fjernlinket, login,
klippehistorik og dækning kopieres aldrig, og det gør registreret varme og klippet-farvelægning heller ikke: det er
det, hver maskine faktisk har målt.

Zoneindstillinger matches per zone, så plæneklipperne skal være på samme kort.

## 🩹 Advarsler og fejl 🧰

Den store, og grunden til at mange installerer Toolkittet. Den overvåger plæneklipperens status
*og* dens fejlkoder i baggrunden og griber ind automatisk — rydder fejl, sætter på pause
ved dårlig GPS, genoptager, når tingene kommer sig. Den ændrer aldrig, hvad plæneklipperen *registrerer*; den bestemmer,
hvad der sker derefter.

*(v1.46)* **Hver fejl har sin egen kontakt og sit eget antal genstartsforsøg**, grupperet efter den
del af maskinen, den kommer fra. Åbn en kategori for at se, hvad hver fejl betyder, og vælg, hvad
Toolkittet gør ved den. En fejl, der er slået **fra**, ignoreres ikke — plæneklipperen stopper stadig, og du bliver
stadig advaret; den bliver bare ikke genstartet for dig.

**Nogle fejl kræver altid dig** — løftet, vippet, usikkert fald, uden for grænsen. Toolkittet sender
slet ingenting til plæneklipperen, mens en af dem er aktiv.

Det virker kun, mens Toolkittet kører, og derfor betyder den altid kørende tjeneste noget.

Det er også her, **🛟 Hæv klippedækket for at komme fri** bor — ved en blokeret kniv, en fastsiddende plæneklipper eller
hjulspind hæver den klippedækket, genoptager og vender tilbage til din højde efter en ren kørsel, med et loft over antallet af forsøg.

**🏠 Plæneklipperen kører til ladestationen ved en fejl** er også her. Den er en indstilling **på selve plæneklipperen** —
den samme, som den officielle Lymow-app har — vist og sat her, så begge apps altid er enige. I praksis tilsidesætter den
automatisk genoptagelse: plæneklipperen kører hjem få sekunder efter en fejl, længe før den automatiske genoptagelses
ventetid er gået. Slå den fra, hvis du hellere vil have, at Toolkittet får en stoppet plæneklipper i gang igen, hvor den står.

**🚫 Annuller klipninger, Toolkittet ikke startede** *(v2.8.1, slået fra som standard)* afslutter en ny klipning, der blev startet manuelt
fra den officielle app, med plæneklipperens knap eller af et andet Toolkit — inden for få sekunder — og **Efter annullering**
sender plæneklipperen til ladestationen eller lader den blive, hvor den stoppede. En klipning, som dette Toolkit startede, en genoptagelse efter en opladning
og en klipning startet af en tidsplan lavet i den officielle app annulleres aldrig.

**⚙️ Samme indstillinger for alle plæneklippere** *(v2.8.1)* står øverst i dette panel, når din konto har mere end én
plæneklipper. **Til:** ét sæt Advarsler og fejl for alle plæneklippere — fejlhåndtering, automatisk genoptagelse, frigørelse ved at hæve klippedækket, annullering af
klipninger, Toolkittet ikke startede, plæneklipperens egen kørsel til ladestationen ved fejl, RTK- og forbindelsesvagterne og varmekortene
(fanen Kort ⚙️), RTK-målings- og opladningsloggen, Registrér hændelser og dagene for Friskhed — også en plæneklipper, der tilføjes senere.
Når du slår det til, bliver du spurgt først, og alle plæneklippere får indstillingerne fra den plæneklipper, der vises på skærmen. **Fra:** hver plæneklipper
har sine egne; plæneklipperne vises som en liste — tryk på dem, du ændrer, og **Gem** anvender det viste på
hver af dem (panelet siger det, når de valgte plæneklippere er indstillet forskelligt). Hver gemning nævner de plæneklippere, den
gjaldt for, og hver plæneklippers hændelseslog registrerer den. Det er dette Toolkits indstillinger: en anden installation (Home
Assistant-add-on'et, en anden computer) har sine egne.

👉 Alle detaljer, hver eneste valgmulighed, og hvad den bevidst ikke gør:
**[Sikkerhedsvagter og automatisk genopretning](Safety-Guards-and-Auto-Recovery-da)**

## 💾 Kort — sikkerhedskopiér og gendan ✅

Sikkerhedskopiér dit aktuelle kort, **navngiv** dine sikkerhedskopier, **gendan** et gemt kort, og **kopiér et kort
mellem to plæneklippere**, der deler samme RTK-basestation. Sikkerhedskopier er gendannelsespunkter i skyen, så du kan
gendanne dem på den samme plæneklipper eller på en anden, du ejer.

👉 **[Kort, zoner og sikkerhedskopier](Maps-Zones-and-Backups-da)**

## 💾 Indstillinger — sikkerhedskopiér og gendan 🧰 *(v2.14.0)*

Flyt Toolkittet til en anden computer eller platform (Windows, Mac, Linux, Docker eller Home Assistant-add-on'et) uden
at sætte det op igen.

- **Download indstillinger** gemmer én fil med alle de indstillinger, du har lavet — præferencer, Advarsler og fejl, tidsplaner,
  klippeindstillinger pr. zone, klippevinkelforskydningen, kanalindstillinger, lokationer, RTK-basenavne, justeringen af
  satellitbilledet og dine Home Assistant-valg — plus det, kortet viser: klippet-farvelægningen, friskhedsoversigten og
  RTK- og forbindelsesvarmekortene. Dit login, dine adgangskoder og tokens er aldrig med.
- På det nye Toolkit **logger du ind med samme metode som før** (e-mail, Google eller Apple — adressen til dit fjernlink følger
  din konto) og vælger derefter **Gendan fra fil**. Toolkittet viser, hvad filen vil ændre, og om dens plæneklippere er på
  denne konto, gemmer en kopi af dine nuværende indstillinger, skriver filens indstillinger og tjekker hver værdi bagefter.
- **Indstillinger fra før gendannelsen** downloader den kopi, så en gendannelse kan fortrydes ved at gendanne den.
- Gendannelsen venter, mens en plæneklipper klipper, eller mens en klipning i flere omgange eller en flerkortskørsel er i gang.
- Luk det gamle Toolkit ned først: to Toolkits på én konto kæmper om adressen til fjernlinket.

## 🛰 Multiple RTK 🧰 *(v2.7.1)*

Til en have med **mere end én RTK-basestation**. Navngiv hver basestation, og tildel hvert gemt kort den
basestation, det blev opmålt på, så en gendannelse af et kort binder den rigtige basestation, før plæneklipperen klipper, og dens
position og varmekort flugter — altid kun med plæneklipperen på ladestationen *(v2.8.0)*. Hver basestation får også
sin egen justering af satellitbilledet: tryk på **Justér luftfoto** ved hver basestation én gang pr. luftfotoudbyder
*(v2.8.0)*. En have med kun én basestation har aldrig brug for det.

👉 **[RTK- og forbindelsesvarmekort](RTK-and-Link-Heat-Maps-da)**

## 📷 Kamera — signalniveauer 🧰

Når livekameraet taber billedet, forbinder det igen af sig selv, og Auto skifter selv mellem WiFi og 4G. Niveauerne, der styrer begge dele, sætter du her, **pr. robot**, og de gemmes på selve Toolkit, så alle browsere og enheder, du logger ind fra, bruger de samme niveauer, og en opdatering beholder dem. Standardværdierne er præcis det, Toolkit gjorde, før disse indstillinger fandtes.

- **Kun WiFi — forbind igen, når WiFi-signalet er mindst** (standard -70 dBm). Sænk det mod -95 dBm, hvis din robot arbejder med svagt signal i en del af haven, og kameraet aldrig kom tilbage af sig selv der.
- **Vent på et minimum af 4G-signal før hvert 4G-forsøg** (fra som standard: et tabt 4G-billede prøves igen hvert 5. sekund). Slå det til, så hvert forsøg venter på 4G-niveauet på den skyder, der kommer frem.
- **Auto — forlad WiFi for 4G ud fra**: **Tabte billeder** (standard, 5 i sekundet i forhold til billedets normale hastighed) eller **WiFi-signal (dBm)**. Hvert valg viser sin egen skyder. Et billede under 3 billeder i sekundet er altid en grund til at skifte.
- **Auto — tilbage til WiFi, når WiFi-signalet er mindst** (standard -70 dBm). Det bliver altid mindst 5 dBm over forlad-niveauet, så Auto ikke kan hoppe frem og tilbage; Toolkit siger det, når det flytter et af dem for at holde afstanden.

En live-linje over skyderne viser robottens aktuelle WiFi- og 4G-signal og, mens et Auto-WiFi-billede kører, dets billedhastighed og tabte billeder, så du vælger et niveau med det rigtige tal foran dig. **Gendan standard** sætter én robot tilbage til opførslen før 2.1.5. dBm er signalstyrke: tættere på 0 er stærkere, -65 dBm stærkt, -95 dBm meget svagt.

## 🌍 Konto ✅

Log ind fra **enhver region** — US, Europa, Sydney, Hongkong, Singapore — og der er en **Log ud**-knap
i toppen: **Log ud på denne enhed** for at skifte region eller konto, eller **Log ud på alle enheder**
*(v2.8.0)* for at afslutte alle sessioner på din Lymow-konto på én gang — den officielle app på alle telefoner, hvert
Toolkit og hver Home Assistant-add-on. Alle logger derefter ind igen med din adgangskode. Hvis din plæneklipper ikke dukker op på listen, er
regionen næsten altid grunden. Se **[Første start og login](First-Run-and-Sign-In-da)**.

## 💡 Lys 🧰

Sektionen **Lys** (kaldet *Natlys* før v2.7.2) styrer to separate lys på
plæneklipperen: **lygten**, den kører med om natten, og de røde/grønne **indikator-LED'er** på dens krop.

### 🌙 Kør om natten

Det er plæneklipperens egen **Lygtetilstand** (samme indstilling som i Lymow-appen), sat herfra.
Toolkittet skriver vinduet **til plæneklipperen**, kontrollerer, at plæneklipperen tog imod det, og plæneklipperen
kører det derefter selv — uanset om Toolkittet er åbent eller ej. *(v2.7)*

Vælg en **Tilstand**:

- **Faste tider** — det Fra og Til, du sætter.
- **Solnedgang til solopgang** — beregnes hver dag ud fra plæneklipperens egen position (kortets nulpunkt eller
  seneste GPS-fix), fordi plæneklipperen ikke har nogen dagslyssensor. **Margen** lægger minutter af mørke til på
  hver side: vinduet åbner så mange minutter før solnedgang og lukker så mange minutter efter
  solopgang (20–30 dækker skumring og daggry). Panelet viser dagens beregnede solnedgang, solopgang og vindue.

Uanset hvad tændes lyset **kun, mens plæneklipperen faktisk klipper eller kører** inden for
vinduet — aldrig mens den venter, oplader eller står i ladestationen. **Kørsel tilbage til ladestationen tæller som
kørsel**: plæneklipperen tænder selv lyset hele vejen hjem, fordi det er der, den skal kunne se
ladestationens QR-kode, og lyset slukker, når den er fremme.

Plæneklipperen holder sit vindue i UTC-tid; Toolkittet omregner fra din Toolkit-**tidszone**
(næste afsnit) den dag, den skriver, og skriver igen, når sommertid ændrer det. Linjen
**Gemt på plæneklipperen** under tidsplanen viser, hvad plæneklipperen faktisk har gemt, i din tid, og
siger, når en skrivning ikke blev bekræftet. Slår du tidsplanen fra, ryddes kun et vindue, Toolkittet
skrev; et vindue, du har sat i Lymow-appen, røres ikke.

Sæt flueben ved **Medtag indikator-LED'er**, så kroppens LED'er (nedenfor) tændes i de samme natlystimer,
mens plæneklipperen arbejder — det gør Toolkittet, så det skal køre.

Et **manuelt** tryk på lygten tænder eller slukker den nu, på kameraet eller på **[Oversigt](Overview-Tab-da)**.

### 💡 Indikator-LED'er *(v2.7.3)*

Plæneklipperens røde og grønne **status-LED'er på kroppen** — det, Lymow-appen kalder **Vehicle LED**. Kontakten
slår dem **til eller fra** og viser altid den tilstand, plæneklipperen selv rapporterer, så en ændring
her ses også i den officielle app. Fra holder dem mørke; til tænder dem. Brug **Medtag indikator-LED'er**
under *Kør om natten* (ovenfor), hvis du kun vil have dem tændt i dine natlystimer. I **Fleet Mode**
vælger du plæneklipperen fra sektionens vælger — hver plæneklippers LED'er er dens egne.

## 🕐 Tidszone 🧰

**Sæt den tidligt — den påvirker langt mere, end det ser ud til.** Én zone styrer hvert tidspunkt,
Toolkittet *viser* dig, og hvert tidspunkt, det *handler på*:

- tidsstempler i log og hændelser
- **[klippekalenderen](Calendar-and-Scheduling-da)** — inklusive hvilken dag hver klipning lander på
- de tidspunkter, dine **tidsplaner** udløses
- natlysets Fra/Til-vindue ovenfor
- tidspunktet, automatiske **[opdateringer](Updating-da)** installeres

Sæt den til den zone, din **plæneklipper** er i. Det er ikke altid zonen for den telefon eller computer,
du tilfældigvis kigger på Toolkittet fra, og det er ikke zonen for den maskine, der kører det —
en NAS eller en server er meget ofte sat til UTC.

### Plæneklippernes ure *(v2.14.9)* ✅

Under tidszonevælgeren viser **Plæneklippernes ure** hver tilsluttet plæneklipper med dens firmware og den tidszone, den selv bruger til
sine egne tidsplaner, natlys og Genoplad og genoptag-tider. Det er **én indstilling, der deles med den officielle Lymow-app**:
vælg en tidszone her (eller giv plæneklipperens Lokation sin egen tidszone), så skriver Toolkittet den til plæneklipperen, og appen viser
den; sæt en tidszone i appen, så har plæneklipperen den, og Toolkittet viser og bruger den. **Sæt nu** skriver den tidszone, der er valgt her,
med det samme. Plæneklipper-firmware **v2.1.51.2 og nyere** gemmer tidszonen ved navn og justerer selv for sommertid;
ældre firmware gemmer en fast forskydning fra UTC, som Toolkittet retter ved hvert sommertidsskifte. Tidsplaner oprettet
i den officielle app vises i [Kalenderen](Calendar-and-Scheduling-da) på det tidspunkt, plæneklipperen faktisk kører dem.

**Juster for sommertid** — lad denne stå **til**, så følger uret årstiderne, sådan som
din region gør, så kl. 20:00 forbliver kl. 20:00 sommer og vinter. Slå den **fra**, og
Toolkittet holder én fast forskydning fra UTC hele året: New York bliver på UTC−05:00 selv i juli.
Panelet viser den forskydning, det står på lige nu, og advarer dig, når en fast forskydning er drevet en time
væk fra din regions ure.

## 🔋 Genoplad og genoptag ✅

To kontakter, begge rigtige plæneklipper-indstillinger — den officielle app ser også hver ændring. Plæneklipperen anvender Forstyr ikke-
tiderne, uanset om Automatisk genoplad og genoptag er til eller fra (den officielle app gør det samme), så hver kontakt er uafhængig
*(v2.12.1)*.

- **Automatisk genoplad og genoptag** (kontakt) — den officielle apps Genoplad og genoptag-kontakt. Til: plæneklipperen kører til ladestationen for at lade op ved dit
  returniveau og kører ud igen for at gøre klipningen færdig, når den når dit genoptagelsesniveau, inden for Forstyr ikke-tiderne.
  Fra: den klipper, til batteriet er lavt, og bliver på ladestationen, og Toolkittet sender den heller aldrig ud igen.
- **Forstyr ikke** (kontakt) — den officielle apps Forstyr ikke. Til: klipninger må kun startes mellem **Starttidspunkt** og
  **Sluttidspunkt** (i din lokale tid; appen viser de samme tider den anden vej rundt) — ingen klipning startes uden for dem,
  hverken fra Toolkittet, dets tidsplaner eller den officielle app, og plæneklipperen kører kun ud igen efter en opladning inden for dem. Tiderne
  kan gå hen over midnat (06:00 til 23:00 holder 23:00–06:00 stille). Fra: klipninger må startes på alle tidspunkter — Toolkittet
  skriver de samme Start- og Sluttidspunkter til plæneklipperen, hvilket er det, den officielle app skriver, når Forstyr ikke er fra.
- **Kør til ladestationen ved** / **Genoptag efter opladning til** — 5–95 % i trin på 5 %; genoptagelse ligger altid over retur.
- **Tider** *(v2.12.0)* — **Faste tider** = Starttidspunktet og Sluttidspunktet, som du har sat dem. **Sol og dug (automatisk)** =
  Toolkittet regner tiderne ud hver dag ud fra plæneklipperens position og skriver dem til plæneklipperen, så de holder, selv
  når Toolkittet er lukket. **Start klipning**: et valgt antal **Minutter efter solopgang**, eller **Når duggen er tørret**
  ifølge vejrudsigten. **Stop klipning**: **Ved solnedgang** (minus **Minutter før solnedgang**), eller **Når duggen falder**
  ifølge vejrudsigten — hvilket kan være længe efter mørkets frembrud på en tør aften. Et prognosevalg beder dig først om at
  acceptere at dele din plæneklippers **område** (dens position afrundet til cirka 11 km, aldrig det nøjagtige sted) med den
  gratis vejrtjeneste Open-Meteo; prognosen hentes først, når du har accepteret, hver 3. time og hver dag, og **Stop deling**
  afslutter det. Kan prognosen ikke hentes den dag, følger tiderne solopgang + dine minutter og solnedgang, og statuslinjen
  siger det. Statuslinjen viser dagens tider, solopgang og solnedgang, hvornår duggen tørrer og falder, og om plæneklipperen
  har bekræftet dem.

Panelet viser det, plæneklipperen selv melder. **Gem** venter, til plæneklipperen har meldt sin nuværende indstilling,
sender hele indstillingen og siger derefter, om plæneklipperen bekræftede den. Toolkittet holder sig til de samme tider, når det
sender plæneklipperen ud igen efter en opladning. Ser tiderne nogensinde grå ud i Lymow-appen, så sæt dem én gang til.

## 🌐 Sprog 🧰

**Vis Toolkittet på** et af 17 sprog: engelsk (US), engelsk (UK), nederlandsk, tysk, fransk,
spansk, dansk, finsk, svensk, tjekkisk, slovakisk, ungarsk, estisk, lettisk, litauisk, italiensk
og portugisisk. Hver fane, hjælpe-hover, besked og wiki-linkene følger det, og datoer og klokkeslæt
skrives, sådan som dit sprog skriver dem.

Valget **gemmes på serveren**, så det er standarden for hele installationen — hver
browser, telefon og hvert Home Assistant-panel, der åbner Toolkittet, viser det samme sprog. Du kan
også vælge det på login-skærmen, før du er logget ind. Ændres det, genindlæses siden.

Oversættelserne gennemgås af ejere i fællesskabet. Læses en formulering forkert, så brug **Foreslå en
bedre formulering** i Sprog-panelet — det åbner en forudfyldt rapport med den pågældende tekst.

## 📏 Enheder ✅

**Imperial eller Metrisk** for alt, der vises — præcision i yards kontra meter, areal, klippehøjde
og så videre.

## ⚙️ Klippeindstillinger ✅

Rigtige plæneklipper-indstillinger, som hver viser, **hvad din plæneklipper er sat til lige nu**, så du kan sammenligne
dem med den officielle app.

| Indstilling | Hvad den gør |
|---|---|
| **Klip i regnvejr** | Om plæneklipperen klipper i regnvejr. Når den er slået fra, og der registreres regn, kører plæneklipperen til ladestationen, og du får en notifikation — og en tidsplan, der udløses under regn, starter ikke en klipning. |
| **Parkeringsbremse ved opladning** | En parkeringsbremse til ladestationen: **Til** låser plæneklipperens hjul, mens den lader, så den ikke kan rulle eller blive skubbet af ladekontakterne. **Fra** lader dem være fri. *(Hed „Ladelås“ før v1.48.1.)* |
| **Rute til ladestationen** | Vejen hjem. **Direkte rute** kører lige tilbage over plænen; **Følg kanten** følger zonens kant i stedet — længere, men den holder sig til grænsen. *(Ny i v1.48.1.)* |
| **Ignorer ukrudt og småtræer under kørsel** | Den officielle apps kontakt *(v2.12.0)*: med Smart undvigelse af forhindringer slået til lader **Til** plæneklipperen køre hen over ukrudt og tynde småtræer i stedet for at styre uden om dem; **Fra** behandler dem som forhindringer. Gemt på plæneklipperen; vises kun, mens undvigelse af forhindringer er sat til Smart. |

Alle tre gemmes **på plæneklipperen**, så de gælder også for planlagte klipninger og klipninger startet fra den
officielle app. Når du ændrer en af dem, læser Toolkittet den tilbage fra plæneklipperen og melder først, at den er
gemt, når plæneklipperen bekræfter det.

> **Rettet i v1.48.1:** enhver af disse indstillinger, hvis værdi er et „nul“ — **Klip i regnvejr → Fra**,
> **Parkeringsbremse ved opladning** og **Følg kanten** — blev tabt på vejen til plæneklipperen, som
> så beholdt det, den allerede havde. At vælge dem så ud til at virke og ændrede ingenting. Nu gælder de
> korrekt.

Rullelisterne viser ikke længere „Vælg…“ — hver starter på din plæneklippers faktiske indstilling. Indtil plæneklipperen
har rapporteret en, venter kontrollen i stedet for at vise en værdi, den ikke har bekræftet.

## 📱 Telefonadgang & notifikationer 🧰

Et gratis, sikkert link til at nå Toolkittet hvor som helst fra — **ingen konto at oprette, ingen router-opsætning,
ingen port forwarding** — plus en **QR-kode** til at føje det til din telefons hjemmeskærm som
en app.

Adressen er **permanent**: den forbliver den samme, efter plæneklipperen eller Toolkittet genstarter, og
det er **verificeret, at den faktisk kan tilsluttes, før QR-koden vises**, så du aldrig scanner et dødt link.

👉 **[Fjernadgang og din telefon](Remote-Access-and-Phone-da)** — inklusive hvad det betyder for
sikkerheden, og hvordan du slår det fra.

**Push-notifikationer** bor i samme sektion: notifikationer på låseskærmen uden app og uden Home
Assistant, gennem telefonens egen browser, gratis. Slå det til fra telefonen: åbn Toolkittet fra dets
https-fjernlink, føj det til hjemmeskærmen (ét tryk på Android; to tryk på iPhone, vist på siden),
og tryk på **Slå til for denne telefon**. Samme beskeder og samme liste **Hvilke notifikationer** som
Home Assistant-kanalen; én kanal ad gangen. Hele siden: **[Push-notifikationer](Push-Notifications-da)**.

**Lymows egne notifikationer** *(v2.8.1)*: de beskeder, den officielle app får (klipning startet, regn, ladefejl), kommer
gennem samme kanal, én pr. hændelse. Det **Notifikationsniveau**, der vises dér, er den officielle apps egen indstilling pr. plæneklipper;
Toolkittet holder det på **Alle**, og det er låst, fordi Toolkittet også vågner og reagerer på de beskeder.
Hvad der når frem til din telefon, vælges stadig under **Hvilke notifikationer**.

**Forbliv tilsluttet hele tiden** *(v2.8.1, under Forbindelse)*: en kontakt, slået fra som standard. Når plæneklipperen har
stået stille i et minut uden noget at indsamle, afbryder Toolkittet forbindelsen til Lymow-skyen, ligesom den officielle app
gør, når den er lukket, og opretter forbindelse igen, i samme øjeblik Lymow melder, at plæneklipperen er startet, har genoptaget eller er stoppet på
grund af en fejl, når du åbner siden, sender en kommando, før en Toolkit-tidsplan og til kameraet. Til = forbliv tilsluttet
døgnet rundt, som før. Se **[Avancerede data](Advanced-Data-Tab-da)** → Cloudtrafik.

**Netværksprioritet** *(v2.8.6, under Forbindelse)*: plæneklipperens egen indstilling, den samme som den officielle apps
Settings → Network → Network Priority, for hver plæneklipper. **WiFi foretrækkes**: plæneklipperen bruger Wi-Fi, når det er tilgængeligt,
og skifter selv til 4G, hvis Wi-Fi falder ud. **4G foretrækkes**: den bruger altid mobildata, når 4G er tilgængeligt —
der kan forekomme gebyrer for mobildata. Toolkittet spørger, før det skifter, og siger, når plæneklipperen har bekræftet det.


## 🌱 Friskhedstærskler 🧰

Hvor mange dage der går, før en zone bliver orange, og hvor mange før den bliver rød. Dækket i
**[Kalender og tidsplaner](Calendar-and-Scheduling-da)**.

## 🛰 RTK-præcision og forbindelsesgrænser 🧰

Hvor præcist GPS-fixet skal være, før Toolkittet sætter plæneklipperen på pause, og hvad en tabt radioforbindelse
gør — begge kan sættes **per zone eller kanal**, ikke kun globalt, plus en „spring over nær ladestationen“-afstand
for hver. Disse kontroller bor i kortets indstillinger for **Præcisionsvarmekort (🛰)** og **Forbindelsesvarmekort (📡)**,
hvor du kan se og vælge zonerne.

👉 **[RTK- og forbindelsesvarmekort](RTK-and-Link-Heat-Maps-da)**

## 🔑 Dashboard-adgangskode

Adgangskoden, der beskytter selve websiden — adskilt fra din Lymow-konto. Det er den, der
forhindrer alle andre på dit netværk (eller på internettet, hvis du har slået fjernlinket til) i at
køre din plæneklipper. Vælg en stærk en.

## 🔔 Opdateringer ✅

Ny i **v1.44.0**. Fortæller dig, når en ny version er ude, og kan på Windows, macOS og Linux
installere den for dig.

| Kontrol | Hvad den gør |
|---|---|
| **Søg efter opdateringer** | Kig efter lige nu i stedet for at vente på det næste planlagte tjek |
| **Hvor ofte** | Timer, dage, ugentligt, månedligt — eller aldrig |
| **Installer opdateringer automatisk** | Slået fra som standard. Installerer på det tidspunkt, du sætter nedenfor |
| **Installer kl.** | Tidspunkt på dagen for automatiske installationer — vælg et, hvor plæneklipperen normalt står i ladestationen |
| **Tilbagerulningsversion** | Gå tilbage til en tidligere version (kun v1.44.0 og nyere) |

Den **installerer aldrig, mens en plæneklipper arbejder** — hvis **bare én** plæneklipper på kontoen klipper, er på pause,
er på vej til ladestationen eller vender hjem, venter opdateringen, til de alle står i ladestationen eller er inaktive, i stedet for at springe dagen over
(alle plæneklippere siden v2.8.1, ikke kun den, der vises på skærmen).

**v2.8.1 slår automatiske opdateringer til én gang for alle installationer** (på det tidspunkt, der er sat her, når alle plæneklippere er
inaktive), med en meddelelse; slår du det fra her, forbliver det slået fra. På Linux og macOS installerer en opdatering den nye
versions pakker, før den udskifter nogen fil.

**Installer kl.** følger din sektion **Tidszone** ovenfor, ikke
uret på den maskine, der hoster det — en NAS eller server er meget ofte sat til UTC. Rettet i v1.45.0.

På **Docker** og **Home Assistant** kan Toolkittet ikke udskifte sig selv, så dets egne kontroller til automatisk installation
er skjult dér: Docker opdateres med `docker compose pull` (fanen Opdateringer har trin-for-trin-vejledningen
**Slå automatiske opdateringer til** med Watchtower, v2.8.1), og på Home Assistant slår Toolkittet
Home Assistants egen **Automatisk opdatering** og **Watchdog** til for add-on'et (v2.8.1) og viser begge
kontakter her.

Kun rigtige udgivelser tilbydes; testbuilds annonceres aldrig. Et tjek spørger GitHubs offentlige
udgivelsesside, hvad den nyeste version er — intet om dig eller din plæneklipper sendes, og du kan
slå det helt fra.

Docker og Home Assistant viser meddelelsen, men opdateres på deres egen måde — se
**[Opdatering](Updating-da)**.

## Kan du ikke finde en indstilling?

Nogle ting bor der, hvor du bruger dem, i stedet for i Indstillinger:

| Leder du efter | Den er her |
|---|---|
| Klippehøjde, hastighed, mønster, vinkel, afstand, klipperækkefølge | **Klippeindstillinger** på kortet — **[Klippeindstillinger](Cutting-Settings-Explained-da)** |
| Knivhastighed per zone, RTK-grænser per zone | Kortets overlejringsindstillinger — **[RTK-varmekort](RTK-and-Link-Heat-Maps-da)** |
| Farve på klippet-farvelægning og rydning | Overlejringsrækken på kortet — **[Oversigt](Overview-Tab-da)** |
| Kameraets valg af Wi-Fi/4G | **[Fanen Fjernstyring](Remote-Tab-da)** |
| Kameraets signalniveauer — genforbindelsesniveau, minimum 4G, hvornår Auto går og kommer tilbage | Afsnittet **Kamera** ovenfor |
| Tidsplaner | **[Kalender](Calendar-and-Scheduling-da)** |
