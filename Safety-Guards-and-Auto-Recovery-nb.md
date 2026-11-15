🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt) · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · [🇵🇱 Polski](Safety-Guards-and-Auto-Recovery-pl) · [🇭🇷 Hrvatski](Safety-Guards-and-Auto-Recovery-hr) · [🇸🇮 Slovenščina](Safety-Guards-and-Auto-Recovery-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Safety-Guards-and-Auto-Recovery-ms) · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Sikkerhetsvakter og automatisk gjenoppretting

🧰 **Bare i Toolkit.** Dette kjører i bakgrunnen, følger med på både klipperens **status** og dens
**feil- og advarselskoder**, og griper inn automatisk — pauser klippet når forholdene blir
dårlige, og fjerner feil og gjenopptar når det er de vanlige falske alarmene.

Alt stilles inn i **[Innstillinger](Settings-Tab-nb)**. Hvert valg har en **?**-hjelp som forklarer det
på vanlig norsk, og hver del kan slås av eller på hver for seg. Med mer enn én klipper gir
**Samme innstillinger for alle klippere** øverst i Advarsler og feil *(v2.8.1)* alle klipperne ett sett av
disse innstillingene; slått av velger du fra en liste hvilke klippere du endrer, og hver lagring nevner dem.

> ### ⚠️ Les dette før du stoler på noe av det
> - **Det virker bare mens Toolkit kjører.** Derfor er den alltid påslåtte bakgrunnstjenesten
>   viktig. Toolkit av = ingen vakter.
> - **Det erstatter ikke tilsyn.** Ingenting her gjør klipperen trygg å la gå
>   der det er mennesker, dyr eller hender. Se **[Sikkerhet og ansvarsfraskrivelse](Safety-and-Disclaimer-nb)**.
> - **Klipperens egen fastvare har fortsatt siste ord.** Den nekter å kjøre så lenge en reell
>   fare — som at den er løftet eller vippet — vedvarer, uansett hva Toolkit ber om. Det
>   er akkurat slik det skal være.

---

## Hver feil har sin egen omstartsinnstilling

*(v1.46)* Under **Innstillinger → Advarsler og feil** er feilene og advarslene klipperen kan melde,
gruppert etter hvilken del av maskinen de kommer fra — **Kniv og klipping, Drift og hjul, Fastkjørt, hjulspinn og
hindringer, Hjemkjøring, lading og batteri, Navigasjon og rute, RTK og posisjonering, Sensorer og kamera, Interne og
ukjente stopp**, **Andre feil** (alle de øvrige kodene klipperen kan melde) og en låst gruppe **Sikkerhetskritisk
(startes aldri på nytt)**.
Åpne en kategori for å se hva hver feil betyr og velge to ting: om Toolkit starter klippet
på nytt ved den, og **hvor mange ganger**.

Det betyr at et støt mot støtfangeren kan prøves på nytt et dusin ganger, mens et dødt kamera ikke prøves på nytt i det hele tatt. Før
v1.46 dekket én enkelt bryter og én enkelt «maks antall omstartsforsøk»-boks alle feil på én gang.

**En feil som er slått AV, blir ikke ignorert.** Klipperen stopper fortsatt, du får fortsatt varsel, og den
havner fortsatt i hendelsesloggen. Toolkit starter den bare ikke på nytt for deg — som er nøyaktig slik
klipperen oppfører seg uten Toolkit installert.

### På som standard

De fleste feil startes på nytt som standard — slå **av** dem du heller vil se på selv. Disse starter som
**av**: **Stoppet, ingen feilkode meldt**, **En kode Toolkit ikke kjenner igjen** *(v2.8.0)*, **Overstrøm i
kniv (E#78)**, **Initialisering mislyktes gjentatte ganger (E#85)**, **Kniv sitter fast i tykt gress (E#89)**,
**Overtemperatur i kniv (E#90)**, og kodene Toolkit først ga navn i v2.8.6 — feil ved batteri, oppdatering, WiFi,
Bluetooth, kart, kanal og sensorer under **Andre feil** — som fortsatt oppfører seg som en ukjent
kode (så de startes bare på nytt hvis du hadde slått på **En kode Toolkit ikke kjenner igjen**). Hver rad
viser om den er på.

**En kode Toolkit ikke kjenner igjen** dekker alle feilkoder den ikke har noe navn på. Ingen kan si om
det er trygt å starte på nytt ved en slik kode — to av dem viste seg å bety «utenfor kartet» og kjørte en klipper inn i en
garasjeport gang på gang — så den får være i fred med mindre du slår raden på.

### Feil som alltid trenger deg

**Løftet, løft blokkert, utrygt fall, for stor helning, utenfor grensene, utenfor kartet (#86, #87) og at ruteplanleggeren
mister klipperens posisjon (#88)** *(de tre siste fra v2.8.0)*. Mens en av disse er aktiv,
sender Toolkit klipperen **ingenting i det hele tatt** — den fjerner ikke feilen og starter den ikke på nytt.
Fastvaren stoppet av en grunn, og en løftet klipper som starter på nytt betyr kniver som spinner der hender
er. De står ikke i kategoriene, fordi det ikke er noe å stille inn.

### Slik virker en omstart

Toolkit **fjerner feilen**, venter nedtellingen du har satt i **Vent før omstart**, sender **Gjenoppta**, og
gjentar opptil den feilens eget antall før den gir opp og varsler deg. Varslene nevner den faktiske feilen —
f.eks. *«Kamerasignal tapt (#32)»*.

En omstart kan ikke tvinge bort en reell feil. Er årsaken der fortsatt, stopper klipperen ganske enkelt igjen,
og det er det antall forsøk er til for.

**Én hendelse, én telling** *(v2.8.0)*. Kommer den samme feilen tilbake innen 10 minutter etter siste omstart,
fortsetter den tellingen fra den omstarten i stedet for å begynne på en ny, og tellingen starter først på nytt etter 30
sekunder med ekte klipping. Før nullstilte ethvert gjenopptak som kjørte i 3 sekunder den, så en klipper kunne sendes tilbake
inn i den samme hindringen gang på gang.

**Gjenopptaket blir bekreftet, ikke antatt** (v1.45.0). Å sende kommandoen og melde suksess er
ikke det samme som at klipperen kjører — før v1.45.0 gjorde Toolkit det første, og etter et
hevet klippedekk kom bare omtrent én av fire klippere faktisk i gang igjen. Nå følger den med på
klipperens egen status og **fortsetter å sende på nytt til klipperen virkelig arbeider**, og loggfører så
utfallet i hendelsesloggen: **`resume_confirmed`** med antall forsøk det tok, eller
**`resume_not_confirmed`** med tilstanden klipperen sitter fast i. Starter ikke klipperen din på nytt,
er det den andre oppføringen du skal se etter — og den er verdt å ta med hvis du melder fra om det.

### Hva som ble flyttet i v1.46

Disse hadde egne bokser og er nå innstillingen på sin egen feils rad. Valgene du allerede hadde,
ble tatt med over.

| Før | Nå |
|---|---|
| Ta med knivadvarsler i overvåkingen | Radene W#11 / W#12 / W#13 / W#32 under **Kniv og klipping** |
| Fjern blokkert støtfanger automatisk (E44) + Maks antall forsøk for E44 | Raden **Støtfanger blokkert (E#44)** under Hindringer og støtfanger |
| Maks antall omstartsforsøk (én grense for alt) | Hver feils eget antall |
| Ved lavt batteri (#31), kjør til ladestasjonen | Raden **Lavt batteri (E#31)** — den kjører hjem for å lade, så den har ikke noe antall forsøk |

**Motor overopphetet (E#2)** og **Overtemperatur i kniv (W#11)** ventet på deg fra v1.46; siden v1.55.0 startes de
på nytt som standard, slik som de andre navngitte feilene — slå av radene deres hvis du heller vil sjekke dem selv.

### Gjenoppretting ved RTK-feil

Fastvarens egne RTK- og posisjonerings**feil** er nå vanlige rader i feillisten, under **RTK og
posisjonering**, og gjenopprettes med mindre du unntar dem — det finnes ikke lenger en egen bryter på Kart-fanen
*(v1.55.0)*.
Det som er spesielt med dem, er uendret: en dårlig fix er en **tilstand, ikke en hendelse**, så å fjerne en mens
fixen fortsatt er dårlig, utløser den bare på nytt. Toolkit venter derfor på at fixen kommer tilbake og **holder
seg** før hvert forsøk, og et forsøk som holdes tilbake, koster ingenting. Det er noe annet enn presisjons-
og forbindelsesvaktene nedenfor — de følger med på målt kvalitet og venter på at den skal **komme seg**, uten telling.

## 🛟 Hev klippedekket for å komme løs

En klipper som har kjørt seg fast i tungt gress, melder vanligvis **blokkert kniv**; en som har satt seg fast i terrenget,
melder **sitter fast** eller **hjulspinn**. I begge tilfeller er det vanligvis nok å heve klippedekket
for å la den kjøre seg ut.

Med dette på blir gjenopprettingen: **fjern feilen → hev klippedekket til høyeste innstilling → gjenoppta**.
Den går så tilbake til normal høyde når klipperen har klippet **feilfritt** i den tiden du
har satt — enhver ny feil starter den klokken på nytt, så klippedekket senkes aldri rett tilbake ned i flekken
som fikk det til å sette seg fast.

| Innstilling | |
|---|---|
| **Hev klippedekket for å komme løs** | På/av — **av som standard**, siden den endrer klippehøyden på plenen din |
| **Forsøk på å heve klippedekket** | 1–5, standard **2** |
| **Tilbake til normal høyde etter** | Sekunder med feilfri klipping, standard **90** |

- Brukes **bare** ved feil for blokkering / fastkjøring / hjulspinn. En feil med støtfanger, batteri, GPS eller kamera hever aldri
  klippedekket — et høyere klippedekk løser ingen av dem.
- **Begrenset med vilje.** Når forsøkene dine er brukt opp, stopper Toolkit, lar klipperen stå på pause og
  varsler deg. En kniv som virkelig er blokkert, eller en klipper som sitter fast selv på maksimal høyde, skal
  ikke prøves på nytt i det uendelige.
- Høyden **settes alltid tilbake** — også hvis klippet avsluttes, du avbryter, eller Toolkit starter på nytt
  midt i redningen. Den blir aldri stående hevet.
- Hver heving og senking havner i **hendelsesloggen** med høydene og forsøksnummeret.

## Knivmotstand — blokkering, fastkjøring, overstrøm, overtemperatur

Fanger opp en kniv som strever eller har stoppet, **selv når klipperen fortsatt melder at den «Klipper»**.
Den pauser klipperen og gjenoppretter med de samme innstillingene som ovenfor.

Det er denne som redder en knivmotor fra å koke seg selv i vått, tykt gress.

## Støtfanger blokkert (E#44)

Den vanligste **falske alarmen** på disse maskinene. Raden er **Støtfanger blokkert (E#44)** under **Fastkjørt,
hjulspinn og hindringer → Hindringer og støtfanger**, på som standard: Toolkit **fjerner den og gjenopptar**, opptil
radens antall forsøk (1–100; tomt bruker de globale **Forsøk**).

Siden v1.45.0 venter den først ut **Vent før omstart (sekunder)**, som alle andre feil. Den
pleide å fjerne feilen umiddelbart uansett hva du hadde satt der, noe som fikk innstillingen til å se ødelagt ut.

## Fastkjørt / motstand («Frigjør seg»)

«Sitter fast — frigjør seg» er klipperens **egen manøver**: den har kjørt inn i noe, og den rygger, svinger
og prøver igjen — vanligvis er den løs i løpet av sekunder. **Stopp klipperen når den møter motstand** gir den
**30 sekunder** til å komme seg løs først, slik den offisielle appen gjør, og pauser bare hvis den
fortsatt sitter fast etter det. Alle versjoner før v2.2.3 pauset den i det øyeblikket den tilstanden dukket opp. En
kode for knivstans (en blokkert kniv) håndteres fortsatt med en gang. Om den startes på nytt etterpå, styres av
raden «Klipperen sitter fast — prøver å frigjøre seg» under Fastkjørt, hjulspinn og hindringer.

Hendelsesloggen registrerer øyeblikket det begynner: **Klipperen møtte motstand — lar den frigjøre seg selv**. Ser du
det flere ganger om dagen på ett sted, har det stedet en hindring eller en kant klipperen stadig henger seg opp i.

## 🛰 RTK-presisjonsvakt — Pause ved RTK-tap

Pauser klippet når **RTK går tapt** — ingen fix, eller bare vanlig GPS — og gjenopptar når den kommer tilbake, så den ikke
klipper mens den er usikker på hvor den er.

*(v2.14.9)* Bryteren, **Pause ved RTK-tap** (Kart → RTK-presisjon), er **den samme bryteren som Pause ved RTK-tap i den
offisielle Lymow-appen**, og den holdes av klipperen: slår du den på eller av i den ene, viser den andre det. Med den på stopper klipperen også
av seg selv hvis RTK forblir tapt (den kjører først på kameraet sitt i opptil 30 minutter), og Toolkit pauser klippet
så snart RTK går tapt, og gjenopptar det når RTK er god igjen. Linjen under bryteren viser hva klipperen melder.

Vakten virker på egen hånd: ingenting i Innstillinger trenger å være på for den. Du kan legge til utløsere *(v2.14.11)*:

- **Pause også ved dårlig presisjon** — av som standard — med grensen **Pause hvis presisjonen er dårligere enn**: pause mens
  klipperen fortsatt har RTK, men presisjonsestimatet er dårligere enn grensen (en klipper med RTK fast kan melde
  ±0,40 m under trær). Den forble på for deg hvis du hadde endret grensen før v2.14.11. En grense lagret på en sone eller
  kanal gjelder der uansett.
- **Pause også ved Float-fix** (klipperens Float-avlesning, omtrent 40 cm)
- **Pause også ved Ingen fix** (ingen satellittfix i det hele tatt, eller bare vanlig GPS med meters nøyaktighet). Vurderes ut fra
  to avlesninger: klipperens posisjoneringsflagg og RTK-mottakerens egen status, som vakten spør etter
  med noen få sekunders mellomrom — en fersk Fast- eller Float-avlesning fra mottakeren regnes som en fix, fordi
  flagget alene viser bare GPS i 5 til 30 sekunder etter hver avreise fra ladestasjonen, mens mottakeren
  forblir Fast med centimeterpresisjon (v2.2.2)

De to ekstra reglene er grået ut til selve vakten er på — et valg kan aldri slås på uten
bryteren det trenger, og et trykk på et grået valg nevner den bryteren. Vinduet viser direkte hva
vakten ser og ville gjort, hver pause bekreftes av klipperens egen Pauset-tilstand, og en pause som
vakten holdt tilbake (innenfor unntaket ved ladestasjonen, under hjemkjøring) eller ikke kunne bekrefte, skrives i hendelsesloggen.

Tersklene kan settes **per sone eller kanal** — strengt ved en vei, løst ute på det åpne jordet. Se
**[RTK- og forbindelsesvarmekart](RTK-and-Link-Heat-Maps-nb)**.

**Ladestasjon i et skur eller en garasje** *(v2.14.11)*: fixen er normalt dårlig rett ved ladestasjonen, så vakten tar aldri pause på
kartets **ladestasjonskanal**, og heller ikke på utkjøringen fra ladestasjonen før klippets første gode fix — ingen innstilling
trengs. **Hopp over nær ladestasjonen** legger til en avstand du velger selv (opptil 15 m). En grense du har lagret på ladestasjonskanalen,
gjelder fortsatt der.

Hver pause og hvert gjenopptak **loggføres med posisjonen og presisjonen** på det tidspunktet.

**Du vinner alltid** *(v2.8.1)*: når du trykker **Avbryt**, **Pause** eller **Til ladestasjon** mens RTK- eller forbindelsesvakten
holder sin egen pause, slipper vakten taket — den gjenopptar ikke klipperen senere når signalet kommer tilbake.
Hendelsesloggen sier det («Vaktens automatiske gjenopptak er frafalt»).

**Ditt gjenopptak vinner også** *(v2.14.11)*: gjenoppta klipperen — fra den offisielle appen, en annen Toolkit eller denne — mens
RTK- eller forbindelsesvakten holder den eller ville tatt pause, så **trer vakten tilbake** i stedet for å pause den igjen. Den overvåker
igjen når signalet har vært bra i noen sekunder, eller klipperen er tilbake i ladestasjonen. Hendelsesloggen sier «Vakten
trer tilbake» og «Vakten overvåker igjen».

**Hva du ser på skjermen** *(v2.14.11)*: en pause som vakten sendte og klipperen tok imot, vises aldri som «En kommando kunne
ikke sendes», selv når skyen er treg med å bekrefte den (for eksempel med den offisielle appen åpen på samme konto)
— klipperens egen Pauset-tilstand er svaret. Et varsel som gjentas, vises én gang med et antall (×3). Hver endring i en
vakts innstillinger står i hendelsesloggen med gammel og ny verdi.

## 📡 RTK-forbindelsesvakt

En **separat, uavhengig** vakt som pauser klippet i det øyeblikket **radioforbindelsen mellom
RTK-basen og klipperen faller ut**.

Dette er feilsituasjonen der en klipper slutter å motta korreksjoner og **driver ut over grensene**,
og det er et annet problem enn en dårlig satellittfix — derfor er det en annen vakt.

- Den **pauser der den står**, venter og **gjenopptar automatisk** når forbindelsen er stabilt tilbake.
- Den **kjører med vilje ikke hjem automatisk**, fordi hjemkjøring også trenger forbindelsen.
- Valgfritt: *pause også når forbindelsen bare er svak*, ikke bare når den er helt borte.
- **Per sone og per kanal:** døde LoRa-punkter følger terrenget, og i mange av dem
  navigerer klipperen fint på kameraet sitt — så hver sone eller kanal kan beholde den globale innstillingen din (ingen overstyring, standard) eller
  settes til **Bare ved fullt brudd (ignorer svak)** eller **Pause aldri her**. Det strengeste vinner der de
  overlapper, og en innstilling per sone kan bare være løsere enn den globale.
- **Hopp over nær ladestasjonen:** en ladestasjon i en garasje eller låve er et permanent dødt punkt; du kan be
  vakten la klipperen være i fred innenfor en angitt avstand fra den (opptil 15 m), så den slutter å bli stående fast på det
  ene stedet den må kunne kjøre ut fra.

Begge stilles inn i kartets 📡 **Varmekart for forbindelsen ⚙️** — se
**[RTK- og forbindelsesvarmekart](RTK-and-Link-Heat-Maps-nb)**.

Kjør den sammen med presisjonsvakten, en av dem alene, eller ingen av dem — de samarbeider, så de krangler aldri
om når klippet skal gjenopptas. Hver pause og hvert gjenopptak loggføres med posisjonen og
forbindelsesverdiene.

## Lavt batteri (#31) → kjør til ladestasjonen

En feil for lavt batteri sender klipperen til **lading og deretter automatisk gjenopptak**, i stedet for å la den bli stående
et sted i hagen.

---

## 🏠 Klipperens egen «hjem ved feil»

Klipperen din har sin **egen** innstilling som sender den hjem i det øyeblikket den får en feil. Det er den samme
innstillingen som i den offisielle Lymow-appen, og Toolkit viser og setter den nå (**Innstillinger → Advarsler og feil**),
så de to aldri kan være uenige.

**Den overstyrer automatisk gjenopptak, og den vinner alltid.** Klipperen reagerer i løpet av sekunder etter en feil, mens
automatisk gjenopptak med vilje venter (15 sekunder som standard) før den fjerner feilen og gjenopptar. Med dette
på er det vanlige utfallet derfor en klipper som **står og lader i ladestasjonen med et uferdig klipp**, i stedet for
en som har kommet seg i gang igjen selv.

- La den stå **på** hvis du heller vil at en klipper i trøbbel parkerer seg trygt hjemme.
- Slå den **av** hvis du vil at automatisk gjenopptak skal få den i gang igjen der den stoppet.

Fordi de to ikke kan virke samtidig, **slår Aktiver automatisk sikkerhetspause denne av på
klipperen** — sender det faktisk, og viser bryteren låst i av med årsaken. Før v1.45.0 sa
Toolkit at den hadde gjort det, men sendte aldri noe, så klipperen fortsatte å kjøre seg selv hjem mens
skjermen sa noe annet.

Uansett loggfører Toolkit overleveringen i hendelsesloggen.

**Om den så sender klipperen ut igjen, er din avgjørelse, ikke Toolkits.** Fra v1.46.2 gjenopptas et
uferdig klipp etter lading bare når **Lad opp og gjenoppta** er slått på
(**Innstillinger → Lad opp og gjenoppta**, lagret på klipperen) — den kjører ut ved **ditt** nivå for «Gjenoppta etter
lading til», og når **Ikke forstyrr** er på, bare innenfor klipperens Starttid til Sluttid, slik som klipperen selv.
Med den innstillingen av blir klippet stående parkert til du gjenopptar det selv.

**Hjemkjøring er en instruks.** Sender du klipperen hjem med Til ladestasjon-knappen, blir den hjemme selv
med Lad opp og gjenoppta slått på — fra v2.7.4 også etter at Toolkit starter på nytt eller oppdateres, og en feilkode
i ladestasjonen blir aldri «fjernet og gjenopptatt» ut derfra. Bare **Gjenoppta**, eller å starte et nytt klipp, sender den
ut igjen. Når en annen Toolkit eller app fortsetter å bruke den samme Lymow-kontoen, starter Toolkit ingenting på nytt
på egen hånd før det er over (et banner sier fra). Før v1.46.2 kunne Toolkit sende den ut igjen på egen hånd når den var ferdig ladet — også
når du med vilje hadde sendt den hjem for å få den ut av regnet.

## 📡 Svakt RTK-signal (E#15)

Svakt RTK-signal er en **tilstand, ikke en enkelthendelse**. Å fjerne feilen mens signalet fortsatt er
svakt, utløser den bare på nytt, så fra v1.46.2 **venter gjenopprettingen på at fixen kommer tilbake og
holder seg** før den fjerner feilen. Forsøk som holdes tilbake mens den venter, **teller ikke mot grensen for antall forsøk**, så en
klipper som mister fixen under et tre i noen minutter, blir ikke avskrevet etter tre forsøk.

Siden v1.55.0 er bryteren og antall forsøk en vanlig rad, **Svakt RTK-signal (E#15)**, under **RTK og
posisjonering** i **Innstillinger → Advarsler og feil**.

## 🚫 Avbryt klipp Toolkit ikke startet *(v2.8.1)*

Av som standard, i Advarsler og feil. Når den er på, avsluttes et **nytt** klipp som er startet for hånd fra den offisielle appen,
med klipperens egen knapp eller av en annen Toolkit på kontoen, i løpet av sekunder, og **Etter avbrytelse**
bestemmer hva klipperen gjør: **Send den til ladestasjonen** (jobben blir forlatt, så Lad opp og gjenoppta kan ikke sende den
ut igjen) eller **La den stå der den stoppet**. Toolkit får vite om starten fra Lymows egen «Klipping startet»-melding,
selv mens den er frakoblet for å spare skytrafikk.

Det blir **aldri** avbrutt når:
- denne Toolkit startet det (knapper, egne tidsplaner, Flåte, flere kart, Home Assistant gjennom denne Toolkit);
- klipperen fortsetter etter en lading (Lad opp og gjenoppta) eller fra en pause;
- en **tidsplan laget i den offisielle appen** startet det — Toolkit leser de tidsplanene fra klipperen og
  lytter også etter Lymows «Planlagt klipp startet»-melding, leser tidsplanlisten på nytt før den avbryter noe,
  og avbryter ikke i det hele tatt hvis den ikke får lest den.

Hendelsesloggen sier hva som skjedde («🚫 Klipp avbrutt — Toolkit startet det ikke», og deretter om klipperen
bekreftet det), og varslingslisten har sin egen rad **Klipp avbrutt**. La den være av hvis du starter klipp for hånd
fra den offisielle appen eller deler kontoen med en annen Toolkit eller Home Assistant-tillegget.

**Autogjenoppretting starter aldri en klipper på nytt i ladestasjonen** *(v2.8.1)*: en feil klipperen melder mens den står i ladestasjonen, overlates
til deg, selv med fullt batteri. *(v2.8.6)* **Lading ikke registrert (#51)** regnes som i ladestasjonen — hendelsesloggen ber deg
sjekke ladekontaktene — og en feil på vei hjem gjenopptas på vei hjem, aldri tilbake ut for å klippe; en
feil midt i et klipp gjenopptar fortsatt klippet.

## Hva som loggføres

Hver sikkerhetspause, hvert automatiske gjenopptak og hvert nytt forsøk havner i **hendelsesloggen** i
**[Avanserte data](Advanced-Data-Tab-nb)**, med dato og klokkeslett, posisjonen og avlesningene som
utløste det — og hver start, pause og gjenopptak sier hvem som forårsaket den. **Loggfør hendelser** av skjuler bare
klipperens feil- og advarselskoder; alt annet loggføres **alltid**.

**Loggen lagres på disk.** Den overlever omstarter, oppdateringer og at nettleseren lukkes — så «hva gjorde
Toolkit klokken 3 i natt?» er et spørsmål du faktisk kan svare på neste morgen.

**⬇️ Last ned (.txt)** i den loggen er det du skal legge ved en feilrapport.

## Foreslått startoppsett

| Vakt | Forslag |
|---|---|
| Raden **Støtfanger blokkert (E#44)** | **På** (standard) — det er nesten alltid en falsk alarm |
| Omstart ved feil | Alt startes på nytt som standard nå — slå **av** feilene du heller vil se på selv, og hold det globale **Forsøk** moderat (en håndfull, ikke dusinvis) |
| Knivmotstand (**Stopp klipperen når en feil oppstår under klippingen** / **…når den møter motstand**) | **På** |
| RTK-presisjonsvakt | **På**, løst globalt, strengt i soner nær veier eller stup |
| RTK-forbindelsesvakt | **På** hvis klipperen noen gang har gått frakoblet midt i et klipp — unnta så de konkrete døde punktene du har bekreftet på varmekartet for forbindelsen |
| Raden **Lavt batteri (E#31)** — kjør til ladestasjonen | **På** |
| Hev klippedekket for å komme løs | **På** hvis du klipper høyt gress eller ujevnt terreng — 2 forsøk, 90 s til tilbakestilling |

Start forsiktig, og se så på **hendelsesloggen** etter en uke. Pauser en vakt
hele tiden, er det ikke vakten som er problemet — den forteller deg noe reelt om det stedet.

---

## ⚠️ Hjelp oss å gjøre dette bedre

Gjenoppretting etter feil trenger **tilbakemeldinger fra virkeligheten** — det finnes flere feilkoder der ute enn
én plen noen gang vil gi. Hvis klipperen din gir en kode og Toolkit håndterer den godt, eller
dårlig, si gjerne fra:

- **Hvilken kode** det var (hendelsesloggen nevner den)
- **Hva som skjedde** — kom den seg, gikk den i sløyfe, eller ga den opp?
- **Hva du forventet**

Legg det ut i [Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/) eller opprett en
[sak](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). Det er
virkelig slik gjenopprettingslogikken blir bedre.
