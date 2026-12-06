🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt) · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · [🇵🇱 Polski](Safety-Guards-and-Auto-Recovery-pl) · [🇭🇷 Hrvatski](Safety-Guards-and-Auto-Recovery-hr) · [🇸🇮 Slovenščina](Safety-Guards-and-Auto-Recovery-sl) · [🇳🇴 Norsk bokmål](Safety-Guards-and-Auto-Recovery-nb) · [🇲🇾 Bahasa Melayu](Safety-Guards-and-Auto-Recovery-ms) · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Sikkerhedsvagter og automatisk genopretning

🧰 **Kun Toolkittet.** Dette kører i baggrunden, holder øje med både plæneklipperens **status** og dens
**fejl- og advarselskoder** og griber automatisk ind — sætter klipningen på pause, når forholdene bliver
dårlige, og rydder fejl og genoptager, når det er de daglige falske alarmer.

Konfigurer det hele i **[Indstillinger](Settings-Tab-da)**. Hver indstilling har et **?**-hover, der forklarer den
i almindeligt sprog, og hver del kan slås til eller fra uafhængigt af de andre. Har du mere end én plæneklipper,
giver **Samme indstillinger for alle plæneklippere** øverst i Advarsler og fejl *(v2.8.1)* alle plæneklippere ét fælles sæt af
disse indstillinger; slået fra vælger du de plæneklippere, du ændrer, på en liste, og hver gemning nævner dem.

> ### ⚠️ Læs dette, før du stoler på noget af det
> - **Det virker kun, mens Toolkittet kører.** Det er derfor den altid-tændte baggrunds-
>   tjeneste betyder noget. Toolkittet slukket = ingen vagter.
> - **Det er ikke en erstatning for opsyn.** Intet her gør det sikkert at efterlade plæneklipperen
>   i nærheden af mennesker, kæledyr eller hænder. Se **[Sikkerhed og ansvarsfraskrivelse](Safety-and-Disclaimer-da)**.
> - **Plæneklipperens egen firmware har stadig det sidste ord.** Den vil nægte at køre, mens en reel
>   fare — som at blive løftet eller vippet — varer ved, uanset hvad Toolkittet beder om. Det
>   er præcis, som det skal være.

---

## Hver fejl har sin egen genstartsindstilling

*(v1.46)* Under **Indstillinger → Advarsler og fejl** er de fejl og advarsler, plæneklipperen kan melde,
grupperet efter den del af maskinen, de kommer fra — **Kniv og klipning, Drev og hjul, Fastkørsel, hjulspin og
forhindringer, Ladestation, opladning og batteri, Navigation og rute, RTK og positionering, Sensorer og kamera, Interne og
ukendte stop**, **Andre fejl** (alle øvrige koder, plæneklipperen kan melde) og en låst gruppe **Sikkerhedskritisk (genstartes aldrig)**.
Åbn en kategori for at se, hvad hver fejl betyder, og vælg to ting: om Toolkittet genstarter
klipningen for den, og **hvor mange gange**.

Det betyder, at et kofangerstød kan prøve igen et dusin gange, mens et dødt kamera slet ikke prøver igen. Før
v1.46 dækkede én kontakt og ét felt til „maks. antal genstartsforsøg“ alle fejl på én gang.

**En fejl, der er slået FRA, ignoreres ikke.** Plæneklipperen stopper stadig, du bliver stadig adviseret, og den
kommer stadig i Hændelsesloggen. Toolkittet genstarter den bare ikke for dig — hvilket er præcis, som
plæneklipperen opfører sig, uden at Toolkittet er installeret.

### Slået til som standard

De fleste fejl genstarter som standard — slå dem **fra**, du hellere selv vil
kigge på. Disse starter som **fra**: **Stoppet, ingen fejlkode rapporteret**, **En kode, som Toolkittet ikke
genkender** *(v2.8.0)*, **Overstrøm i kniv (E#78)**, **Initialisering mislykkedes gentagne gange (E#85)**, **Kniv
sidder fast i tæt græs (E#89)**, **Kniv overophedet (E#90)** og de koder, Toolkittet først navngav i v2.8.6 — batteri-, opdaterings-, WiFi-, Bluetooth-, kort-, kanal- og sensorfejl under **Andre fejl** — som fortsat opfører sig som en ukendt kode (så de kun genstartes, hvis du havde slået **En kode, som Toolkittet ikke genkender** til). Hver række viser, om den er slået til.

**En kode, som Toolkittet ikke genkender** dækker enhver fejlkode, det ikke har et navn til. Ingen kan sige, om
en genstart på sådan en kode er sikker — to af dem viste sig at betyde „uden for kortet“ og kørte en plæneklipper ind i en
garageport igen og igen — så den lades i fred, medmindre du slår rækken til.

### Fejl, der altid kræver dig

**Løftet, løft blokeret, usikkert fald, for kraftig hældning, uden for området, uden for kortet (#86, #87) og at
ruteplanlæggeren mister plæneklipperens position (#88)** *(de sidste tre fra v2.8.0)*. Mens en af disse er aktiv,
sender Toolkittet **slet intet** til plæneklipperen — den vil hverken rydde fejlen eller genstarte den.
Firmwaren stoppede af en grund, og en løftet plæneklipper, der genstarter, betyder knive, der kører, hvor hænder
er. De står ikke i kategorierne, fordi der ikke er noget at konfigurere.

### Sådan fungerer en genstart

Toolkittet **rydder fejlen**, venter din **Vent før genstart**-nedtælling, sender **Genoptag** og
gentager op til den fejls eget antal, før den giver op og adviserer dig. Adviseringer navngiver den faktiske fejl —
f.eks. *„Kamerasignal tabt (#32)“*.

En genstart kan ikke tvinge en reel fejl væk. Hvis årsagen stadig er der, stopper plæneklipperen bare igen,
og det er det, antallet af forsøg er til for.

**Én episode, én optælling** *(v2.8.0)*. Kommer den samme fejl tilbage inden for 10 minutter efter sin seneste genstart,
fortsætter den genstarts optælling i stedet for at starte en ny, og optællingen starter først forfra efter 30
sekunders reel klipning. Før nulstillede enhver genoptagelse, der kørte i 3 sekunder, den, så en plæneklipper kunne blive sendt
ind i den samme forhindring igen og igen.

**Genoptagelsen bekræftes, den antages ikke** (v1.45.0). At sende kommandoen og melde succes er
ikke det samme som, at plæneklipperen bevæger sig — før v1.45.0 gjorde Toolkittet det første, og efter et
hævet klippedæk kom kun cirka én plæneklipper ud af fire faktisk i gang igen. Den holder nu øje med
plæneklipperens egen status og **bliver ved med at sende igen, indtil plæneklipperen virkelig arbejder**, og registrerer derefter
resultatet i hændelsesloggen: **`resume_confirmed`** med det antal forsøg, det tog, eller
**`resume_not_confirmed`** med den tilstand, plæneklipperen sidder fast i. Hvis din plæneklipper ikke genstarter,
er det den anden post, du skal kigge efter — og værd at tage med, hvis du rapporterer det.

### Hvad der flyttede i v1.46

Disse havde deres egne felter og er nu indstillingen på deres egen fejls række. Dine eksisterende valg
blev overført.

| Før | Nu |
|---|---|
| Medtag knivadvarsler i overvågning | Rækkerne W#11 / W#12 / W#13 / W#32 under **Kniv og klipning** |
| Ryd kofangerblokering automatisk (E44) + Maks. antal E44-rydningsforsøg | Rækken **Kofanger blokeret (E#44)** under Forhindringer og kofanger |
| Maks. antal genstartsforsøg (ét loft for alt) | Hver fejls eget antal |
| Ved lavt batteri (#31): kør til ladestationen | Rækken **Lavt batteri (E#31)** — den kører tilbage for at lade, så den har intet antal forsøg |

**Motor overophedet (E#2)** og **Kniv overophedet (W#11)** ventede på dig fra v1.46; siden v1.55.0 genstarter de som standard
ligesom de andre navngivne fejl — slå deres rækker fra, hvis du hellere selv vil tjekke dem.

### RTK-fejlgenopretning

Firmwarens egne RTK- og positionerings-**fejl** er nu almindelige rækker i fejllisten, under **RTK og positionering**, genstartet medmindre du udelukker dem — der er ikke længere en separat kontakt på Kort-fanen *(v1.55.0)*. Det særlige ved dem er uændret: et dårligt fix er en **tilstand, ikke en hændelse**, så at rydde et mens fixet stadig er dårligt får det bare til at dukke op igen. Toolkittet venter derfor på, at fixet kommer tilbage og **bliver**, før hvert forsøg, og et tilbageholdt forsøg koster ingenting. Det er noget andet end præcisions- og forbindelsesvagterne nedenfor — de holder øje med den målte kvalitet og venter på, at den **retter sig**, uden at tælle.

## 🛟 Hæv klippedækket for at komme fri

En plæneklipper, der sidder fast i tungt græs, melder som regel en **knivblokering**; en, der har taget grunden på terrænet,
melder **sidder fast** eller **hjulspin**. I begge tilfælde er det normalt nok at hæve klippedækket
til at lade den køre fri.

Med dette slået til bliver genopretningen: **ryd fejlen → hæv klippedækket til dets højeste indstilling → genoptag**.
Den vender så tilbage til din normale højde, når plæneklipperen har klippet **rent** i den tid, du
indstiller — enhver ny fejl nulstiller det ur, så klippedækket aldrig sænkes direkte tilbage ned i det stykke,
der blokerede det.

| Indstilling | |
|---|---|
| **Hæv klippedækket for at komme fri** | Til/fra — **fra som standard**, da det ændrer klippehøjden på din græsplæne |
| **Forsøg på at hæve klippedækket** | 1–5, standard **2** |
| **Tilbage til normal højde efter** | Sekunders ren klipning, standard **90** |

- Bruges **kun** til blokerings-/fastkørt-/spin-fejl. En kofanger-, batteri-, GPS- eller kamerafejl hæver aldrig
  klippedækket — et højere klippedæk løser ingen af dem.
- **Loft med vilje.** Når dine forsøg er brugt op, stopper Toolkittet, lader plæneklipperen stå på pause og
  adviserer dig. En kniv, der virkelig er blokeret, eller en plæneklipper, der virkelig sidder fast selv ved maksimal højde, må
  ikke prøves igen i det uendelige.
- Højden **sættes altid tilbage** — også hvis klipningen slutter, du annullerer, eller Toolkittet genstarter
  midt i en redning. Den efterlades aldrig hævet.
- Hver hævning og tilbagevenden lander i **Hændelsesloggen** med højderne og forsøgsnummeret.

## Knivmodstand — blokering, fastkørt, overstrøm, overophedning

Fanger en kniv, der kæmper eller er stoppet, **selv når plæneklipperen stadig melder, at den „Klipper“**.
Den sætter plæneklipperen på pause og genopretter med de samme indstillinger som ovenfor.

Det er den, der redder en knivmotor fra at koge sig selv i vådt, tykt græs.

## Kofanger blokeret (E#44)

Den mest almindelige **falske alarm** på disse maskiner. Dens række er **Kofanger blokeret (E#44)** under **Fastkørsel, hjulspin og forhindringer → Forhindringer og kofanger**, slået til som standard: Toolkittet **rydder den og
genoptager**, op til rækkens antal forsøg (1–100; tomt felt bruger det globale **Forsøg**).

Siden v1.45.0 venter den først **Vent før genstart (sekunder)** ud, ligesom alle andre fejl. Den
plejede at rydde med det samme, uanset hvad du havde sat der, hvilket fik indstillingen til at se defekt ud.

## Sidder fast / modstand („Frigør sig“)

»Sidder fast – slipper fri« er plæneklipperens **egen manøvre**: den er kørt ind i noget, bakker, drejer og prøver igen — som regel fri inden for få sekunder. **Stop plæneklipperen, når den møder modstand** giver den først **30 sekunder** til at arbejde sig fri, som den officielle app gør, og sætter den kun på pause, hvis den stadig sidder fast derefter. Alle versioner før v2.2.3 satte den på pause i samme øjeblik, den tilstand dukkede op. En kniv-blokeringskode (en fastklemt kniv) håndteres stadig straks. Om den genstartes bagefter, afgøres af rækken »Plæneklipper sidder fast – prøver at slippe fri« under Fastkørt, glider & forhindringer.

Hændelsesloggen registrerer det øjeblik, det begynder: **Plæneklipperen mødte modstand — den får lov at slippe fri selv**. Ser du det flere gange om dagen på ét sted, har det sted en forhindring eller en kant, som plæneklipperen bliver ved med at hænge i.

## 🛰 RTK-præcisionsvagt — Pause ved RTK-tab

Sætter klipningen på pause, når **RTK er tabt** — intet fix eller kun almindelig GPS — og genoptager, når RTK vender tilbage, så den ikke
klipper, mens den er usikker på, hvor den er.

*(v2.14.9)* Dens kontakt, **Pause ved RTK-tab** (Kort → RTK-præcision), er den **samme kontakt som Pause ved RTK-tab i den
officielle Lymow-app**, gemt på plæneklipperen: slå den til eller fra det ene sted, så viser det andet det. Når den er til, stopper plæneklipperen også
af sig selv, hvis RTK forbliver tabt (den kører først på sit kamera i op til 30 minutter), og Toolkittet sætter klipningen på pause,
så snart RTK er tabt, og genoptager den, når RTK er god igen. Linjen under kontakten siger, hvad plæneklipperen rapporterer.

Vagten virker af sig selv: intet i Indstillinger behøver at være slået til for den. Du kan tilføje udløsere *(v2.14.11)*:

- **Sæt også på pause ved dårlig præcision** — slået fra som standard — med sin grænse **Sæt på pause, hvis præcisionen er dårligere end**: sæt på pause, mens
  plæneklipperen stadig har RTK, men dens præcisionsestimat er dårligere end grænsen (en plæneklipper med RTK fast kan melde
  ±0,40 m under træer). Den forblev slået til for dig, hvis du havde ændret grænsen før v2.14.11. En grænse, der er gemt på en zone eller
  kanal, gælder dér under alle omstændigheder.
- **Sæt også på pause ved Float-fix** (plæneklipperens Float-måling, cirka 40 cm)
- **Sæt også på pause ved intet fix** (slet intet satellitfix, eller kun almindelig GPS med meters præcision). Bedømt ud fra to målinger: plæneklipperens positioneringsflag og RTK-modtagerens egen status, som overvågningen spørger om med få sekunders mellemrum — en frisk Fast- eller Float-måling fra modtageren tæller som fix, fordi flaget alene viser Kun GPS i 5 til 30 sekunder efter hver afgang fra ladestationen, mens modtageren bliver på Fast med centimeterpræcision (v2.2.2)

De to ekstra regler er nedtonede, indtil selve værnet er slået til — en indstilling kan aldrig slås til uden den
kontakt, den kræver, og et tryk på en nedtonet indstilling nævner den kontakt. Vinduet viser live, hvad værnet ser og
ville gøre, hver pause bekræftes af plæneklipperens egen Pause-tilstand, og en pause, som værnet holdt tilbage (inden
for undtagelsesradius, under docking) eller ikke kunne bekræfte, skrives i hændelsesloggen.

Tærskler kan sættes **per zone eller kanal** — strenge ved en vej, løse på den åbne mark. Se
**[RTK- og forbindelsesvarmekort](RTK-and-Link-Heat-Maps-da)**.

**Ladestationer i et skur eller en garage** *(v2.14.11)*: fixet er normalt dårligt lige ved ladestationen, så vagten sætter aldrig på pause på
kortets **kanal til ladestationen** og heller ikke på vejen ud fra ladestationen indtil klipningens første gode fix — ingen indstilling
nødvendig. **Spring over nær ladestationen** lægger en afstand efter eget valg til (op til 15 m). En grænse, du har gemt på kanalen til
ladestationen, gælder stadig dér.

Hver pause og genoptagelse **logges med stedet og præcisionen** på det tidspunkt.

**Du vinder altid** *(v2.8.1)*: trykker du på **Annuller**, **Pause** eller **Ladestation**, mens RTK- eller forbindelsesvagten
holder sin egen pause, giver vagten slip — den genoptager ikke plæneklipperen senere, når signalet kommer tilbage.
Hændelsesloggen siger det („Vagtens automatiske genoptagelse opgivet“).

**Også din genoptagelse vinder** *(v2.14.11)*: genoptag plæneklipperen — fra den officielle app, et andet Toolkit eller dette — mens
RTK- eller forbindelsesvagten holder pausen eller ville sætte den på pause, og vagten **holder inde** i stedet for at sætte den på pause igen.
Den holder øje igen, når dens signal har været godt i nogle sekunder, eller plæneklipperen er tilbage i ladestationen. Hændelsesloggen
siger „Vagten holder inde“ og „Vagten holder øje igen“.

**Hvad du ser på skærmen** *(v2.14.11)*: en pause, som vagten sendte, og som plæneklipperen tog imod, vises aldrig som
„En kommando kunne ikke sendes“, selv når skyen er langsom til at bekræfte den (for eksempel med den officielle app åben på samme konto)
— plæneklipperens egen tilstand På pause er svaret. En advarsel, der gentager sig, vises én gang med et antal (×3). Hver ændring af en
vagts indstillinger står i hændelsesloggen med den gamle og den nye værdi.

## 📡 RTK-forbindelsesvagt

En **separat, uafhængig** vagt, der sætter klipningen på pause i det øjeblik, **radioforbindelsen mellem
RTK-basen og plæneklipperen falder bort**.

Det er den fejltilstand, hvor en plæneklipper holder op med at modtage korrektioner og **driver uden for området**,
og det er et andet problem end et dårligt satellitfix — og derfor er det en anden vagt.

- Den **sætter på pause på stedet**, venter og **genoptager automatisk**, når forbindelsen er stabilt tilbage.
- Den vil bevidst **ikke køre til ladestationen automatisk**, fordi det også kræver forbindelsen at dokke.
- Valgfrit: *sæt også på pause, når forbindelsen kun er svag*, ikke kun helt væk.
- **Per zone og per kanal:** LoRa-dødzoner følger terrænet, og i mange af dem klarer plæneklipperen sig
  fint på sit kamera — så hver zone eller kanal kan beholde din globale indstilling (ingen tilsidesættelse, standard) eller sættes til **Kun ved
  fuldt udfald (ignorer svagt)** eller **Sæt aldrig på pause her**. Strengest vinder, hvor de
  overlapper, og en per-zone-indstilling kan aldrig være andet end løsere end din globale.
- **Spring over nær ladestationen:** en ladestation i en garage eller lade er en permanent dødzone; du kan bede
  vagten om at lade plæneklipperen være inden for en fastsat afstand af den (op til 15 m), så den holder op med at strande netop det
  ene sted, den skal kunne køre ud fra.

Begge sættes i kortets 📡 **Forbindelsesvarmekort ⚙️** — se
**[RTK- og forbindelsesvarmekort](RTK-and-Link-Heat-Maps-da)**.

Kør den sammen med præcisionsvagten, hver for sig, eller ingen af dem — de samarbejder, så de aldrig
kæmper mod hinanden om, hvornår der skal genoptages. Hver pause og genoptagelse logges med stedet og
forbindelsesværdierne.

## Lavt batteri (#31) → kør til ladestationen

En fejl om lavt batteri sender plæneklipperen til at **lade op og derefter genoptage automatisk**, i stedet for at lade den strande
et sted i haven.

---

## 🏠 Plæneklipperens egen „kør til ladestationen ved en fejl“

Din plæneklipper har sin **egen** indstilling, der sender den hjem i det øjeblik, den rammer en hvilken som helst fejl. Det er den samme
indstilling som i den officielle Lymow-app, og Toolkittet viser og sætter den nu (**Indstillinger → Advarsler og fejl**),
så de to aldrig kan være uenige.

**Den tilsidesætter automatisk genoptagelse og vinder altid.** Plæneklipperen handler inden for sekunder efter en fejl, mens
automatisk genoptagelse bevidst venter (15 sekunder som standard), før den rydder og genoptager. Så med dette
slået til er det sædvanlige udfald en plæneklipper, der findes **opladende på ladestationen med en ufærdig klipning**, snarere end
en, der kom i gang igen af sig selv.

- Lad den være **slået til**, hvis du hellere vil have, at en plæneklipper i vanskeligheder parkerer sig selv sikkert hjemme.
- Slå den **fra**, hvis du vil have automatisk genoptagelse til at få den i gang igen, hvor den stoppede.

Fordi de to ikke kan virke samtidig, **slår det at aktivere Slå automatisk sikkerhedspause til dette fra på
plæneklipperen** — sender det faktisk og viser kontakten låst fra med begrundelsen. Før v1.45.0 sagde
Toolkittet, at den havde gjort det, men sendte aldrig noget, så plæneklipperen blev ved med at køre hjem, mens
skærmen sagde noget andet.

Uanset hvad registrerer Toolkittet overdragelsen i hændelsesloggen.

**Om den så sender plæneklipperen ud igen, er din beslutning, ikke Toolkits.** Fra v1.46.2 genoptages en
ufærdig klipning først efter opladning, når **Genoplad og genoptag** er slået til
(**Indstillinger → Genoplad og genoptag**, gemt på plæneklipperen) — den kører ud ved **dit** „Genoptag efter
opladning til“-niveau, og med **Forstyr ikke** slået til kun inden for plæneklipperens Starttidspunkt til Sluttidspunkt, ligesom plæneklipperen selv.
Med den indstilling slået fra bliver klipningen parkeret, indtil du selv genoptager den.

**At sende til ladestationen er en instruktion.** Hvis du sender plæneklipperen hjem med Ladestation-knappen, bliver den hjemme selv
med Genoplad og genoptag slået til — fra v2.7.4 også efter at Toolkittet genstarter eller opdateres, og en fejlkode
på ladestationen bliver aldrig „ryddet og genoptaget“ for at sende den ud derfra. Kun **Genoptag** eller det at starte en ny klipning sender den
ud igen. Når et andet Toolkit eller en anden app bliver ved med at bruge den samme Lymow-konto, genstarter Toolkittet intet af
sig selv, før det ophører (et banner siger det). Før v1.46.2 kunne Toolkittet selv bringe den ud igen, når den havde ladet op — også
når du bevidst havde sendt den til ladestationen for at få den ud af regnen.

## 📡 Svagt RTK-signal (E#15)

Svagt RTK-signal er en **tilstand, ikke en engangshændelse**. At rydde fejlen, mens signalet stadig er
svagt, rejser den bare igen, så fra v1.46.2 **venter genopretningen på, at fixet kommer tilbage og bliver
tilbage**, før den rydder. Forsøg, der holdes tilbage under ventetiden, **tæller ikke mod din forsøgsgrænse**, så en
plæneklipper, der mister sit fix under et træ i et par minutter, ikke afskrives efter tre forsøg.

Siden v1.55.0 er dens kontakt og antal forsøg en almindelig række, **Svagt RTK-signal (E#15)**, under **RTK og positionering**
i **Indstillinger → Advarsler og fejl**.

## 🚫 Annuller klipninger, Toolkittet ikke startede *(v2.8.1)*

Slået fra som standard, under Advarsler og fejl. Når den er slået til, bliver en **ny** klipning — startet manuelt fra den
officielle app, med plæneklipperens egen knap eller af et andet Toolkit på kontoen — afsluttet inden for få sekunder, og
**Efter annullering** bestemmer, hvad plæneklipperen så gør: **Send den til ladestationen** (opgaven opgives, så Genoplad og
genoptag ikke kan sende den ud igen) eller **Lad den blive, hvor den stoppede**. Toolkittet hører om starten fra Lymows
egen besked „Klipning startet“, også mens forbindelsen er afbrudt for at spare cloudtrafik.

Den annulleres **aldrig**, når:
- dette Toolkit startede den (knapper, dets egne tidsplaner, flådetilstand, multikort, Home Assistant via dette Toolkit);
- plæneklipperen fortsætter efter en opladning (Genoplad og genoptag) eller efter en pause;
- en **tidsplan lavet i den officielle app** startede den — Toolkittet læser disse tidsplaner fra plæneklipperen og lytter
  også efter Lymows besked „Planlagt klipning startet“, læser listen over tidsplaner igen, før det annullerer noget,
  og annullerer slet ikke, hvis det ikke kan læse den.

Hændelsesloggen fortæller, hvad der skete („🚫 Klipning annulleret — Toolkittet startede den ikke“ og derefter, om
plæneklipperen bekræftede det), og notifikationslisten har sin egen række **Klipning annulleret**. Lad den være slået fra, hvis
du starter klipninger manuelt fra den officielle app eller deler kontoen med et andet Toolkit eller Home Assistant-add-on'et.

**Automatisk genopretning genstarter aldrig en plæneklipper i ladestationen** *(v2.8.1)*: en fejl, som plæneklipperen melder,
mens den står i ladestationen, overlades til dig, selv med fuldt batteri. *(v2.8.6)* **Opladning ikke registreret (#51)** tæller
som at stå i ladestationen — hændelsesloggen beder dig tjekke ladekontakterne — og en fejl på vej hjem genoptages på vej
hjem, aldrig ud igen for at klippe; en fejl midt i en klipning genoptager stadig klipningen.

## Hvad der logges

Hver sikkerhedspause, automatisk genoptagelse og gentagelse går til **Hændelsesloggen** i
**[Avancerede data](Advanced-Data-Tab-da)**, med dato og klokkeslæt, stedet og de aflæsninger, der
udløste den — og hver start, pause og genoptagelse siger, hvem der forårsagede den. **Registrér hændelser** slået fra skjuler kun
plæneklipperens fejl- og advarselskoder; alt andet logges **altid**.

**Loggen gemmes på disken.** Den overlever genstarter, opdateringer og at lukke browseren — så „hvad gjorde
Toolkittet kl. 3 om natten?“ er et spørgsmål, du faktisk kan besvare næste morgen.

**⬇️ Download (.txt)** i den log er det, du skal vedhæfte til en fejlrapport.

## Foreslået startkonfiguration

| Vagt | Foreslået |
|---|---|
| Rækken **Kofanger blokeret (E#44)** | **Til** (standard) — det er næsten altid en falsk alarm |
| Fejl-genstarter | Alt genstartes nu som standard — slå de fejl **fra**, du hellere selv vil se på, og hold de globale **Forsøg** beskedne (en håndfuld, ikke snesevis) |
| Knivmodstand (**Stop plæneklipperen, når en fejl opstår midt i klipningen** / **…når den møder modstand**) | **Til** |
| RTK-præcisionsvagt | **Til**, løs globalt, streng på zoner nær veje eller afsatser |
| RTK-forbindelsesvagt | **Til**, hvis du nogensinde har oplevet, at plæneklipperen gik offline midt i en klipning — undtag så de bestemte dødzoner, du har bekræftet på forbindelsesvarmekortet |
| Rækken **Lavt batteri (E#31)** — kør til ladestationen | **Til** |
| Hæv klippedækket for at komme fri | **Til**, hvis du klipper højt eller ujævnt terræn — 2 forsøg, 90 s tilbagevenden |

Start konservativt, og kig så på **Hændelsesloggen** efter en uge. Hvis en vagt sætter på pause
hele tiden, er vagten ikke problemet — den fortæller dig noget reelt om det sted.

---

## ⚠️ Hjælp med at gøre dette bedre

Fejlgenopretning har brug for **feedback fra den virkelige verden** — der er flere fejlkoder derude, end nogen
enkelt græsplæne nogensinde frembringer. Hvis din plæneklipper kaster en kode, og Toolkittet håndterer den godt eller
håndterer den dårligt, så sig venligst til:

- **Hvilken kode** det var (Hændelsesloggen navngiver den)
- **Hvad der skete** — kom den sig, gik den i løkke, eller gav den op?
- **Hvad du forventede**

Slå det op i [Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/) eller åbn et
[issue](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). Det er
virkelig sådan, genopretningslogikken bliver bedre.
