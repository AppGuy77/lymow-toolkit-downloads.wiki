🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt)

# Sikkerhedsvagter og automatisk genopretning

🧰 **Kun Toolkit.** Dette kører i baggrunden, holder øje med både plæneklipperens **status** og dens
**fejl- og advarselskoder** og griber automatisk ind — sætter klipningen på pause, når forholdene bliver
dårlige, og rydder fejl og genoptager, når det er de daglige falske alarmer.

Konfigurer det hele i **[Indstillinger](Settings-Tab-da)**. Hver indstilling har et **?**-hover, der forklarer den
i almindeligt sprog, og hver del kan slås til eller fra uafhængigt af de andre.

> ### ⚠️ Læs dette, før du stoler på noget af det
> - **Det virker kun, mens Toolkit kører.** Det er derfor den altid-tændte baggrunds-
>   tjeneste betyder noget. Toolkit slukket = ingen vagter.
> - **Det er ikke en erstatning for opsyn.** Intet her gør det sikkert at efterlade plæneklipperen
>   i nærheden af mennesker, kæledyr eller hænder. Se **[Sikkerhed og ansvarsfraskrivelse](Safety-and-Disclaimer-da)**.
> - **Plæneklipperens egen firmware har stadig det sidste ord.** Den vil nægte at køre, mens en reel
>   fare — som at blive løftet eller vippet — varer ved, uanset hvad Toolkit beder om. Det
>   er præcis, som det skal være.

---

## Hvert sikkerhedssystem står på sin egen kontakt

*(v1.55)* Der er tre uafhængige systemer, og at slukke ét slår aldrig et andet fra:

| System | Hvor | Hvad det gør |
|---|---|---|
| **Sikkerheds-autopause** | Indstillinger → Advarsler & fejl | Stopper robotten, når en fejl eller modstand opstår, mens den stadig kører |
| **Ryd fejl og genoptag automatisk** | Indstillinger → Advarsler & fejl | Rydder fejlen, venter, genoptager, bekræfter, op til **Forsøg** gange |
| **RTK-præcisionsvagt** og **RTK-linkvagt** | Fanen Kort | Sætter på pause, når fixet eller radiolinket forringes, og genoptager, når det er tilbage |

En indstilling, der kræver en anden kontakt, er **nedtonet, indtil den kontakt er tændt, på samme skærm**, og ellers nægter Toolkit at tænde den. Før v1.55 slog hovedkontakten under Advarsler & fejl stille alle de andre fra, når den var slukket.

## Hver fejl genstartes, medmindre du udelukker den

*(v1.55)* Under **Indstillinger → Advarsler & fejl** dækker én kontakt (**Ryd fejl og genoptag automatisk**), ét antal **Forsøg** (1 til 100 – der findes intet »for evigt«) og én **Vent før genstart** alle fejl. Fejllisten viser **hver kode, robotten kan melde**, grupperet efter den del af maskinen, den kommer fra – **Kniv & klipning, Drev & hjul, Fastkørt / skrid / forhindringer, Ladestation / opladning / batteri, Navigation & rute, RTK & positionering, Sensorer & kamera, Intern, Andre** – og hver enkelt genstartes, medmindre du slår den fra dér. En række kan have sit eget antal forsøg i stedet for det globale, så et kofangerstød kan prøve et dusin gange, mens et dødt kamera får ét.

**En fejl, der er slået FRA, ignoreres ikke.** Plæneklipperen stopper stadig, du bliver stadig adviseret, og den
kommer stadig i Hændelsesloggen. Toolkit genstarter den bare ikke for dig — hvilket er præcis, som
plæneklipperen opfører sig, uden at Toolkit er installeret.

### Slået til som standard

*(v1.55)* **Alt**, undtagen et stop, der slet ingen fejlkode melder (»Stoppet, ingen fejlkode meldt« under Intern), som starter udelukket, fordi der intet er at slå op. Havde du konfigureret enkelte fejl før v1.55, blev dine antal forsøg videreført som tilsidesættelser pr. række.

### Fejl, der altid kræver dig

**Løftet, løft blokeret, usikkert fald, for stor hældning, uden for grænserne samt to knivsikkerhedsadvarsler.** Mens en af disse er aktiv, sender Toolkit **slet intet** til robotten – den rydder ikke fejlen, genstarter den ikke og sætter den ikke engang på pause. Firmwaren stoppede af en grund, og en løftet robot, der genstarter, betyder knive, der drejer, hvor der er hænder. De er vist under **Sikkerhedskritisk**, låst, så du kan se præcis, hvilke fejl der er dine.

### Sådan fungerer en genstart

Toolkit **rydder fejlen**, venter din **Vent før genstart**-nedtælling, sender **Genoptag** og
gentager op til den fejls eget antal, før den giver op og adviserer dig. Adviseringer navngiver den faktiske fejl —
f.eks. *„Kamerasignal tabt (#32)“*.

En genstart kan ikke tvinge en reel fejl væk. Hvis årsagen stadig er der, stopper plæneklipperen bare igen,
og det er det, antallet af forsøg er til for.

**Genoptagelsen bekræftes, den antages ikke** (v1.45.0). At sende kommandoen og melde succes er
ikke det samme som, at plæneklipperen bevæger sig — før v1.45.0 gjorde Toolkit det første, og efter et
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
| Ryd kofangerblokering automatisk (E44) + Maks. antal E44-rydningsforsøg | Rækken **Kofanger blokeret (#44)** under Forhindringer og kofanger |
| Maks. antal genstartsforsøg (ét loft for alt) | Hver fejls eget antal |
| Ved lavt batteri (#31): kør til ladestationen | Rækken **Lavt batteri (#31)** — den kører tilbage for at lade, så den har intet antal forsøg |

**Motor overophedet (#2)** og **Kniv overophedet (W#11)** blev prøvet igen ligesom alt andet før
v1.46 og venter nu på dig, medmindre du slår dem til.

### RTK-fejlgenopretning

*(v1.55)* Firmwarens egne RTK- og positionerings**fejl** er rækker under **RTK & positionering** i fejllisten, genstartet medmindre udelukket ligesom alt andet. Det særlige ved dem er uændret: et dårligt fix er en tilstand, ikke en hændelse, så Toolkit venter, til fixet kommer tilbage og **bliver** tilbage, før hvert forsøg, og et tilbageholdt forsøg koster intet. Det er noget andet end præcisions- og linkvagterne nedenfor – de overvåger den målte kvalitet og sætter på pause, indtil den **kommer tilbage**, helt uden at tælle.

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
- **Loft med vilje.** Når dine forsøg er brugt op, stopper Toolkit, lader plæneklipperen stå på pause og
  adviserer dig. En kniv, der virkelig er blokeret, eller en plæneklipper, der virkelig sidder fast selv ved maksimal højde, må
  ikke prøves igen i det uendelige.
- Højden **sættes altid tilbage** — også hvis klipningen slutter, du annullerer, eller Toolkit genstarter
  midt i en redning. Den efterlades aldrig hævet.
- Hver hævning og tilbagevenden lander i **Hændelsesloggen** med højderne og forsøgsnummeret.

## Knivmodstand — blokering, fastkørt, overstrøm, overophedning

Fanger en kniv, der kæmper eller er stoppet, **selv når plæneklipperen stadig melder, at den „Klipper“**.
Den sætter plæneklipperen på pause og genopretter med de samme indstillinger som ovenfor.

Det er den, der redder en knivmotor fra at koge sig selv i vådt, tykt græs.

## Kofangerblokering (fejl 44 / „E44“)

Den mest almindelige **falske alarm** på disse maskiner. Når den er slået til, **rydder Toolkit den og
genoptager**, med nyt forsøg hvert par sekunder — du bestemmer hvor mange forsøg, eller ubegrænset.

Siden v1.45.0 venter den først **Vent før genstart (sekunder)** ud, ligesom alle andre fejl. Den
plejede at rydde med det samme, uanset hvad du havde sat der, hvilket fik indstillingen til at se defekt ud.

## Sidder fast / modstand („Frigør sig“)

Sætter plæneklipperen på pause, når den kæmper for at frigøre sig, i stedet for at lade den male løs.

*(v1.56.4)* **»Escaping« er plæneklipperens egen manøvre**, så Toolkit sætter den ikke længere på pause i det øjeblik, den begynder. Når plæneklipperen støder ind i noget og bakker for at frigøre sig, får den **30 sekunder** til at komme fri ved egen hjælp, før modstandsreglen sætter den på pause — ligesom den officielle app gør. En plæneklipper, der stadig sidder fast bagefter, eller som melder en rigtig fastkørsels- eller blokeringskode, sættes på pause med det samme som før. Det var det, der lå bag »tilfældige pauser, jeg ikke kan forklare«, oftest hvor RTK-signalet er svagt, og plæneklipperen afviger og skrider mere: at afbryde den manøvre i samme øjeblik den begyndte kunne efterlade plæneklipperen stående uden nogen fejl vist og uden besked fra Lymow-appen. Hændelsesloggen registrerer hver manøvre — »frigør sig«, derefter enten plæneklipperen, der kommer fri, eller pausen — og navngiver for hver pause, Toolkit sender, hvad der satte plæneklipperen på pause (en pause uden en Toolkit-grund navngives som den officielle app, Home Assistant eller et andet Toolkit på samme konto). At forlade fjernstyringen sætter ikke længere en klipning på pause, der aldrig var under fjernstyring.

## 🛰 RTK-præcisionsvagt

Sætter klipningen på pause, når **positionskvaliteten forringes** — dårligt udsyn til himlen, driftende fix — og genoptager,
når den genopretter sig, så den ikke klipper, mens den er usikker på, hvor den er.

Du vælger udløserne:

- en **„dårligere end“-præcisions**skyder
- **pause ved Float**-fix
- **pause ved Intet fix** (slet intet satellitfix, eller kun almindelig GPS med meters præcision). Bedømt ud fra to målinger: robottens positioneringsflag og RTK-modtagerens egen status, som overvågningen spørger om med få sekunders mellemrum — en frisk Fast- eller Float-måling fra modtageren tæller som fix, fordi flaget alene viser Enkeltpunkt i 5 til 30 sekunder efter hver afgang fra ladestationen, mens modtageren bliver på Fast med centimeterpræcision (v1.56.3)

*(v1.55)* **Pause ved Float virker ud fra robottens rigtige fixkvalitetstal.** Tidligere versioner læste et Float-fix som »RTK fixed« (robotten melder 0 = intet signal, 1 = enkeltpunkt, 2 = RTK Float, 3 = RTK Fixed), så Float-reglen kunne aldrig udløses, og alle skærme viste et Float-fix med grønt. Et Float-fix vises nu som Float, med orange, overalt. Vagten melder også, hvad den gjorde: en pause, robotten ignorerer, logges som `rtk_pause_unconfirmed`, og et Float eller Intet fix inden for ladestationens tolerance logges som `rtk_guard_blocked` med årsagen. Mens en vagt er aktiv, overvåges robotten hvert 5. sekund.

Tærskler kan sættes **per zone eller kanal** — strenge ved en vej, løse på den åbne mark —
med en **friradius omkring ladestationen**, hvor kontrollen springes over (fixet er normalt dårligt
lige ved ladestationen, og uden friradiussen kunne plæneklipperen aldrig køre af sted). Se
**[RTK- og forbindelsesvarmekort](RTK-and-Link-Heat-Maps-da)**.

Hver pause og genoptagelse **logges med stedet og præcisionen** på det tidspunkt.

## 📡 RTK-forbindelsesvagt

En **separat, uafhængig** vagt, der sætter klipningen på pause i det øjeblik, **radioforbindelsen mellem
RTK-basen og plæneklipperen falder bort**.

Det er den fejltilstand, hvor en plæneklipper holder op med at modtage korrektioner og **driver uden for området**,
og det er et andet problem end et dårligt satellitfix — og derfor er det en anden vagt.

- Den **sætter på pause på stedet**, venter og **genoptager automatisk**, når forbindelsen er stabilt tilbage.
- Den vil bevidst **ikke køre til ladestationen automatisk**, fordi det også kræver forbindelsen at dokke.
- Valgfrit: *sæt også på pause, når forbindelsen kun er svag*, ikke kun helt væk.
- **Per zone og per kanal:** LoRa-dødzoner følger terrænet, og i mange af dem klarer plæneklipperen sig
  fint på sit kamera — så hver zone eller kanal kan sættes til **pause som normalt**, **kun ved
  et fuldt bortfald** (ignorér en svag forbindelse der) eller **aldrig pause her**. Strengest vinder, hvor de
  overlapper, og en per-zone-indstilling kan aldrig være andet end løsere end din globale.
- **Spring over nær ladestationen:** en ladestation i en garage eller lade er en permanent dødzone; du kan bede
  vagten om at lade plæneklipperen være inden for en fastsat afstand af den, så den holder op med at strande netop det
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
indstilling som i den officielle Lymow-app, og Toolkit viser og sætter den nu (**Indstillinger → Sikkerhed**),
så de to aldrig kan være uenige.

**Den tilsidesætter automatisk genoptagelse og vinder altid.** Plæneklipperen handler inden for sekunder efter en fejl, mens
automatisk genoptagelse bevidst venter (15 sekunder som standard), før den rydder og genoptager. Så med dette
slået til er det sædvanlige udfald en plæneklipper, der findes **opladende på ladestationen med en ufærdig klipning**, snarere end
en, der kom i gang igen af sig selv.

- Lad den være **slået til**, hvis du hellere vil have, at en plæneklipper i vanskeligheder parkerer sig selv sikkert hjemme.
- Slå den **fra**, hvis du vil have automatisk genoptagelse til at få den i gang igen, hvor den stoppede.

Fordi de to ikke kan virke samtidig, **slår det at aktivere Slå automatisk sikkerhedspause til dette fra på
plæneklipperen** — sender det faktisk og viser kontakten låst fra med begrundelsen. Før v1.45.0 sagde
Toolkit, at den havde gjort det, men sendte aldrig noget, så plæneklipperen blev ved med at køre hjem, mens
skærmen sagde noget andet.

Uanset hvad registrerer Toolkit overdragelsen i hændelsesloggen.

**Om den så sender plæneklipperen ud igen, er din beslutning, ikke Toolkits.** Fra v1.46.2 genoptages en
ufærdig klipning først efter opladning, når **Slå Genoplad og genoptag automatisk til** er slået til
(**Indstillinger → Genoplad automatisk**, gemt på plæneklipperen) — og den kører ud ved **dit** „Genoptag efter
opladning til“-niveau. Med den indstilling slået fra bliver klipningen parkeret, indtil du selv genoptager den.

**At sende til ladestationen er en instruktion.** Hvis du sender plæneklipperen hjem med Ladestation-knappen, bliver den hjemme selv
med Genoplad og genoptag automatisk slået til. Kun **Genoptag** eller det at starte en ny klipning sender den ud
igen. Før v1.46.2 kunne Toolkit selv bringe den ud igen, når den havde ladet op — også
når du bevidst havde sendt den til ladestationen for at få den ud af regnen.

## 📡 Svagt RTK-signal (#15)

Svagt RTK-signal er en **tilstand, ikke en engangshændelse**. At rydde fejlen, mens signalet stadig er
svagt, rejser den bare igen, så fra v1.46.2 **venter genopretningen på, at fixet kommer tilbage og bliver
tilbage**, før den rydder. Forsøg, der holdes tilbage under ventetiden, **tæller ikke mod din forsøgsgrænse**, så en
plæneklipper, der mister sit fix under et træ i et par minutter, ikke afskrives efter tre forsøg.

Dens kontakt og antal forsøg findes sammen med de andre RTK-kontroller, i **Præcisionsvarmekort** på Kortet — ikke
i listen Advarsler og fejl.

## Hvad der logges

Hver sikkerhedspause, automatisk genoptagelse og gentagelse går til **Hændelsesloggen** i
**[Avancerede data](Advanced-Data-Tab-da)**, med et tidsstempel, stedet og de aflæsninger, der
udløste den. Sikkerhedshandlinger logges **altid**, også hvis du har slået den generelle
strøm af fejl/advarsler fra.

**Loggen gemmes på disken.** Den overlever genstarter, opdateringer og at lukke browseren — så „hvad gjorde
Toolkit kl. 3 om natten?“ er et spørgsmål, du faktisk kan besvare næste morgen.

**📋 Kopiér** på den log er det, du skal vedhæfte til en fejlrapport.

## Foreslået startkonfiguration

| Vagt | Foreslået |
|---|---|
| Ryd fejl og genoptag automatisk | **Til**, **Forsøg** omkring 5; udeluk enhver fejl, du hellere selv vil se på først |
| Knivmodstand | **Til** |
| RTK-præcisionsvagt | **Til**, løs globalt, streng på zoner nær veje eller afsatser |
| RTK-forbindelsesvagt | **Til**, hvis du nogensinde har oplevet, at plæneklipperen gik offline midt i en klipning — undtag så de bestemte dødzoner, du har bekræftet på forbindelsesvarmekortet |
| Lavt batteri → ladestation | **Til** |
| Hæv klippedækket for at komme fri | **Til**, hvis du klipper højt eller ujævnt terræn — 2 forsøg, 90 s tilbagevenden |

Start konservativt, og kig så på **Hændelsesloggen** efter en uge. Hvis en vagt sætter på pause
hele tiden, er vagten ikke problemet — den fortæller dig noget reelt om det sted.

---

## ⚠️ Hjælp med at gøre dette bedre

Fejlgenopretning har brug for **feedback fra den virkelige verden** — der er flere fejlkoder derude, end nogen
enkelt græsplæne nogensinde frembringer. Hvis din plæneklipper kaster en kode, og Toolkit håndterer den godt eller
håndterer den dårligt, så sig venligst til:

- **Hvilken kode** det var (Hændelsesloggen navngiver den)
- **Hvad der skete** — kom den sig, gik den i løkke, eller gav den op?
- **Hvad du forventede**

Slå det op i [Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/) eller åbn et
[issue](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). Det er
virkelig sådan, genopretningslogikken bliver bedre.
