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
| **Sikkerhed, vagter, varmebånd og friskhed** | hele Sikkerhed-panelet samt varmekortenes båndtærskler og friskhedens dagstærskler |
| **Kørselsindstillinger for kanaler** | forhindringstilstand, klippedækkets højde i kanaler, hjulløft |
| **Justering af satellitbillede** | den billedforskydning, du trak på plads |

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

*(v1.55)* To **uafhængige** systemer, hver med sin egen kontakt:

- **Sikkerheds-autopause** – stop robotten, når en fejl eller modstand opstår, mens den stadig kører. Dens kontakt styrer kun de to regler.
- **Ryd fejl og genoptag automatisk** – rydder fejlen, venter, genoptager, bekræfter at robotten arbejder, og gentager op til **Forsøg** gange. **Alle fejl, robotten kan melde, genstartes, medmindre du udelukker dem** i fejllisten, som viser dem alle grupperet efter den del af maskinen, de kommer fra. En række kan have sit eget antal forsøg i stedet for det globale. En fejl, der er slået **fra**, ignoreres ikke – robotten stopper stadig, og du får stadig besked; den genstartes bare ikke for dig.

At slukke det ene system slår aldrig det andet fra. En indstilling, der kræver en anden kontakt, er nedtonet, indtil den kontakt er tændt – altid på samme skærm – og ellers nægter Toolkit at tænde den.

**Nogle fejl kræver altid dig** – løftet, vippet, usikkert fald, uden for grænserne. De er vist under **Sikkerhedskritisk**, låst: Toolkit sender slet intet til robotten, mens en af dem er aktiv.

Det virker kun, mens Toolkittet kører, og derfor betyder den altid kørende tjeneste noget.

Det er også her, **🛟 Hæv klippedækket for at komme fri** bor — ved en blokeret kniv, en fastsiddende plæneklipper eller
hjulspind hæver den klippedækket, genoptager og vender tilbage til din højde efter en ren kørsel, med et loft over antallet af forsøg.

**🏠 Plæneklipperen kører til ladestationen ved en fejl** er også her. Den er en indstilling **på selve plæneklipperen** —
den samme, som den officielle Lymow-app har — vist og sat her, så begge apps altid er enige. I praksis tilsidesætter den
automatisk genoptagelse: plæneklipperen kører hjem få sekunder efter en fejl, længe før den automatiske genoptagelses
ventetid er gået. Slå den fra, hvis du hellere vil have, at Toolkittet får en stoppet plæneklipper i gang igen, hvor den står.

👉 Alle detaljer, hver eneste valgmulighed, og hvad den bevidst ikke gør:
**[Sikkerhedsvagter og automatisk genopretning](Safety-Guards-and-Auto-Recovery-da)**

## 💾 Kort — sikkerhedskopiér og gendan ✅

Sikkerhedskopiér dit aktuelle kort, **navngiv** dine sikkerhedskopier, **gendan** et gemt kort, og **kopiér et kort
mellem to plæneklippere**, der deler samme RTK-basestation. **Hent alle dine kort til denne pc** gemmer
dem i din browsers Downloads-mappe som en `.zip` (kun desktop-browsere).

👉 **[Kort, zoner og sikkerhedskopier](Maps-Zones-and-Backups-da)**

## 🌍 Konto ✅

Log ind fra **enhver region** — US, Europa, Sydney, Hongkong — og der er en **Log ud**-knap
i toppen til at skifte region eller konto. Hvis din plæneklipper ikke dukker op på listen, er
regionen næsten altid grunden. Se **[Første start og login](First-Run-and-Sign-In-da)**.

## 📶 Kamera — signalniveauer 🧰

*(v1.56)* Hvornår livekameraet forbinder igen, og hvornår **Auto** skifter mellem Wi-Fi og 4G, var
indtil nu faste tal inde i Toolkittet. Nu sætter du dem selv, **pr. plæneklipper**, og de gemmes i
selve Toolkittet — så alle browsere og telefoner, du logger ind fra, bruger de samme niveauer, og en
opdatering beholder dem. Standardværdierne er præcis det, Toolkittet gjorde, før disse skydere
fandtes, så intet ændrer sig, før du flytter en skyder.

| Indstilling | Standard | Hvad den gør |
|---|---|---|
| **Kun Wi-Fi — forbind igen, når Wi-Fi-signalet er mindst** | -70 dBm | Efter et tabt billede i tilstanden kun Wi-Fi venter Toolkittet, til plæneklipperen svarer på dit netværk med dette signal eller bedre to gange i træk, og forbinder så igen af sig selv. Sænk det (mod -95 dBm), hvis din plæneklipper arbejder med svagt signal i en del af haven, og kameraet aldrig kom tilbage der. |
| **Vent på et minimum for 4G-signal før hvert 4G-forsøg** | Fra | Fra: et tabt 4G-billede forsøges igen hvert 5. sekund uanset signalet. Til: hvert forsøg venter først, til plæneklipperens 4G-signal når den skyder, der så vises (standard -90 dBm). En plæneklipper, der ikke rapporterer noget 4G-tal, forsøger stadig til tiden. |
| **Auto — forlad Wi-Fi til fordel for 4G ved** | Tabte billeder, 5 i sekundet | Hvad der får Auto til at opgive Wi-Fi-billedet. **Tabte billeder** bedømmer selve billedet: to sekunder i træk, hvor der tabes flere billeder end skyderens tal i forhold til den normale hastighed (billedet kører med cirka 10 billeder i sekundet, så 5 er halvdelen), skifter til 4G. **Wi-Fi-signal (dBm)** bedømmer det signal, plæneklipperen rapporterer: tre målinger i træk på eller under skyderen skifter, og et signal, der allerede er så lavt, når kameraet åbnes, går direkte til 4G. Et billede under 3 billeder i sekundet er altid en grund til at skifte. |
| **Auto — tilbage til Wi-Fi, når Wi-Fi-signalet er mindst** | -70 dBm | Mens Auto er på 4G, tjekker den hvert 8. sekund; to tjek i træk med dette signal eller bedre bringer billedet tilbage til Wi-Fi og stopper brugen af mobildata. Holdes altid mindst 5 dBm over forlad-niveauet, så Auto ikke kan hoppe frem og tilbage — flytter du den ene skyder, følger den anden med, og Toolkittet siger det. |

**Lige nu** viser plæneklipperens aktuelle Wi-Fi- og 4G-målinger (og, mens et Auto-Wi-Fi-billede
kører, dets billedhastighed og tabte billeder), så du sætter et niveau med det rigtige tal foran dig.
**Gendan standarder** sætter den plæneklipper tilbage til tallene ovenfor.

dBm er signalstyrke, og den er negativ: **tættere på 0 er stærkere** — -65 dBm er stærkt, -95 dBm
meget svagt. Selve livekameraet, og valget Auto / Wi-Fi / 4G, findes på
**[fanen Fjernstyring](Remote-Tab-da)**.

## 🌙 Kør om natten med lys 🧰

Det er plæneklipperens egen **Lygtetilstand** (samme indstilling som i Lymow-appen), sat herfra.
Toolkittet skriver vinduet **til plæneklipperen**, kontrollerer, at plæneklipperen tog imod det, og plæneklipperen
kører det derefter selv — uanset om Toolkittet er åbent eller ej. *(v1.60)*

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

Et **manuelt** tryk på lyset tænder eller slukker det nu, på kameraet eller på **[Oversigt](Overview-Tab-da)**.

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

**Juster for sommertid** — lad denne stå **til**, så følger uret årstiderne, sådan som
din region gør, så kl. 20:00 forbliver kl. 20:00 sommer og vinter. Slå den **fra**, og
Toolkittet holder én fast forskydning fra UTC hele året: New York bliver på UTC−05:00 selv i juli.
Panelet viser den forskydning, det står på lige nu, og advarer dig, når en fast forskydning er drevet en time
væk fra din regions ure.

## 🔋 Genoplad automatisk ✅

Kør til ladestationen ved lavt batteri, og genoptag derefter klipningen, når der er ladet op. Det er en rigtig plæneklipper-indstilling, så
den officielle app ser den også.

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

Tre rigtige plæneklipper-indstillinger, som hver viser, **hvad din plæneklipper er sat til lige nu**, så du kan sammenligne
dem med den officielle app.

| Indstilling | Hvad den gør |
|---|---|
| **Klip i regnvejr** | Om plæneklipperen klipper i regnvejr. Når den er slået fra, og der registreres regn, kører plæneklipperen til ladestationen, og du får en notifikation — og en tidsplan, der udløses under regn, starter ikke en klipning. |
| **Parkeringsbremse ved opladning** | En parkeringsbremse til ladestationen: **Til** låser plæneklipperens hjul, mens den lader, så den ikke kan rulle eller blive skubbet af ladekontakterne. **Fra** lader dem være fri. *(Hed „Ladelås“ før v1.48.1.)* |
| **Rute til ladestationen** | Vejen hjem. **Direkte rute** kører lige tilbage over plænen; **Følg kanten** følger zonens kant i stedet — længere, men den holder sig til grænsen. *(Ny i v1.48.1.)* |

Alle tre gemmes **på plæneklipperen**, så de gælder også for planlagte klipninger og klipninger startet fra den
officielle app. Når du ændrer en af dem, læser Toolkittet den tilbage fra plæneklipperen og melder først, at den er
gemt, når plæneklipperen bekræfter det.

> **Rettet i v1.48.1:** enhver af disse indstillinger, hvis værdi er et „nul“ — **Klip i regnvejr → Fra**,
> **Parkeringsbremse ved opladning** og **Følg kanten** — blev tabt på vejen til plæneklipperen, som
> så beholdt det, den allerede havde. At vælge dem så ud til at virke og ændrede ingenting. Nu gælder de
> korrekt.

Rullelisterne viser ikke længere „Vælg…“ — hver starter på din plæneklippers faktiske indstilling. Indtil plæneklipperen
har rapporteret en, venter kontrollen i stedet for at vise en værdi, den ikke har bekræftet.

## 📱 Telefon og fjernadgang 🧰

Et gratis, sikkert link til at nå Toolkittet hvor som helst fra — **ingen konto at oprette, ingen router-opsætning,
ingen port forwarding** — plus en **QR-kode** til at føje det til din telefons hjemmeskærm som
en app.

Adressen er **permanent**: den forbliver den samme, efter plæneklipperen eller Toolkittet genstarter, og
det er **verificeret, at den faktisk kan tilsluttes, før QR-koden vises**, så du aldrig scanner et dødt link.

👉 **[Fjernadgang og din telefon](Remote-Access-and-Phone-da)** — inklusive hvad det betyder for
sikkerheden, og hvordan du slår det fra.

## 🌱 Friskhedstærskler 🧰

Hvor mange dage der går, før en zone bliver orange, og hvor mange før den bliver rød. Dækket i
**[Kalender og tidsplaner](Calendar-and-Scheduling-da)**.

## 🛰 RTK-præcision og forbindelsesgrænser 🧰

Hvor præcist GPS-fixet skal være, før Toolkit sætter robotten på pause, og hvad et tabt radiolink gør – begge kan indstilles **pr. zone eller kanal**, ikke kun globalt, plus en »spring over nær ladestationen«-afstand for hver. Disse kontroller ligger i kortets indstillinger for **Præcisionskort (🛰)** og **Linkkort (📡)**, hvor du kan se og vælge zonerne. *(v1.55)* Hver vagt kører på sin egen kontakt – den kræver ikke længere, at hovedkontakten under Advarsler & fejl er tændt.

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

Den **installerer aldrig, mens plæneklipperen arbejder** — hvis den klipper, er på pause, er på vej til ladestationen eller
vender hjem, venter opdateringen, til den står i ladestationen eller er inaktiv, i stedet for at springe dagen over.

**Installer kl.** følger din sektion **Tidszone** ovenfor, ikke
uret på den maskine, der hoster det — en NAS eller server er meget ofte sat til UTC. Rettet i v1.45.0.

På **Docker** og **Home Assistant** kan Toolkittet ikke udskifte sig selv, så kontrollerne til automatisk installation
er skjult dér i stedet for at blive vist uden at gøre noget: Docker opdateres med
`docker compose pull`, og add-on'et opdateres fra sin egen side i Home Assistant.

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
| Tidsplaner | **[Kalender](Calendar-and-Scheduling-da)** |
