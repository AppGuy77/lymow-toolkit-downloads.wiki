🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt) · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · [🇵🇱 Polski](Safety-Guards-and-Auto-Recovery-pl) · [🇭🇷 Hrvatski](Safety-Guards-and-Auto-Recovery-hr) · [🇸🇮 Slovenščina](Safety-Guards-and-Auto-Recovery-sl) · [🇳🇴 Norsk bokmål](Safety-Guards-and-Auto-Recovery-nb) · [🇲🇾 Bahasa Melayu](Safety-Guards-and-Auto-Recovery-ms) · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Säkerhetsvakter och automatisk återhämtning

🧰 **Endast Toolkit.** Det här körs i bakgrunden, övervakar både klipparens **status** och dess
**fel- och varningskoder**, och griper in automatiskt — pausar klippningen när förhållandena blir
dåliga, och kvitterar fel och återupptar när det handlar om vardagens falsklarm.

Allt ställs in under **[Inställningar](Settings-Tab-sv)**. Varje alternativ har ett **?** att hålla musen över som förklarar det
på vanlig svenska, och varje del kan slås på eller av oberoende av de andra. Med fler än en klippare ger
**Samma inställningar för alla klippare** överst i Varningar och fel *(v2.8.1)* alla klippare en gemensam uppsättning av
de här inställningarna; när det är avslaget väljer du i en lista vilka klippare du ändrar, och varje sparning namnger dem.

> ### ⚠️ Läs det här innan du förlitar dig på något av det
> - **Det fungerar bara medan Toolkit körs.** Det är därför den ständigt påslagna
>   bakgrundstjänsten spelar roll. Toolkit av = inga vakter.
> - **Det ersätter inte uppsikt.** Inget här gör klipparen säker att lämna
>   nära människor, husdjur eller händer. Se **[Säkerhet och ansvarsfriskrivning](Safety-and-Disclaimer-sv)**.
> - **Klipparens egen firmware har fortfarande sista ordet.** Den vägrar röra sig så länge en verklig
>   fara — som att den lyfts eller lutar — kvarstår, oavsett vad Toolkit ber om. Det
>   är precis som det ska vara.

---

## Varje fel har sin egen omstartsinställning

*(v1.46)* Under **Inställningar → Varningar och fel** är de fel och varningar klipparen kan rapportera
grupperade efter vilken del av maskinen de kommer från — **Kniv och klippning, Drivning och hjul, Fastkörning, slirning och
hinder, Dockning, laddning och batteri, Navigering och rutt, RTK och positionering, Sensorer och kamera, Interna och
okända stopp**, **Övriga fel** (alla återstående koder klipparen kan rapportera), samt en låst grupp **Säkerhetskritiskt
(startas aldrig om)**.
Öppna en kategori för att se vad varje fel betyder och välj två saker: om Toolkit ska starta om
klippningen för det, och **hur många gånger**.

Det betyder att en stöt mot stötfångaren kan försöka igen ett dussin gånger medan en död kamera inte försöker alls. Före
v1.46 täckte en enda brytare och en enda ruta för ”max antal omstartsförsök” alla fel på en gång.

**Ett fel som är AV ignoreras inte.** Klipparen stannar fortfarande, du larmas fortfarande, och det
hamnar fortfarande i Händelseloggen. Toolkit startar helt enkelt inte om den åt dig — vilket är precis så
klipparen beter sig utan Toolkit installerat.

### På som standard

De flesta fel startas om som standard — stäng **av** de du hellre vill titta på själv. Dessa är **av** från början: **Stannade, ingen felkod rapporterad**, **En kod som Toolkit inte
känner igen** *(v2.8.0)*, **Överström i kniv (E#78)**, **Initieringen misslyckades upprepade gånger (E#85)**, **Kniv
fast i tjockt gräs (E#89)**, **Övertemperatur i kniv (E#90)**, och de koder som Toolkit först namngav i v2.8.6 — batteri-, uppdaterings-, WiFi-,
Bluetooth-, kart-, passage- och sensorfel under **Övriga fel** — som fortsätter att bete sig som en okänd
kod (så de startas om bara om du har slagit på **En kod som Toolkit inte känner igen**). Varje rad
visar om den är på.

**En kod som Toolkit inte känner igen** omfattar varje felkod som Toolkit inte har något namn för. Ingen kan säga om det
är säkert att starta om vid en sådan kod — två av dem visade sig betyda ”utanför kartan” och körde en klippare in i en
garageport gång på gång — så den lämnas ifred om du inte slår på raden.

### Fel som alltid behöver dig

**Lyft, lyft blockerat, farligt stup, för stor lutning, utanför gränsen, utanför kartan (#86, #87) och att
ruttplaneraren tappar klipparens position (#88)** *(de tre sista från v2.8.0)*. Medan något av dessa är aktivt
skickar Toolkit **ingenting alls** till klipparen — det kvitterar inte felet och startar inte om den.
Firmwaren stannade av en anledning, och en lyft klippare som startar om betyder snurrande knivar där händer
finns. De listas inte i kategorierna, eftersom det inte finns något att konfigurera.

### Så fungerar en omstart

Toolkit **kvitterar felet**, väntar ut din nedräkning **Vänta före omstart**, skickar **Återuppta** och
upprepar upp till det felets eget antal innan det ger upp och larmar dig. Larmen namnger det faktiska felet —
t.ex. *”Kamerasignal förlorad (#32)”*.

En omstart kan inte tvinga bort ett verkligt fel. Om orsaken finns kvar stannar klipparen helt enkelt igen,
vilket är vad antalet försök är till för.

**En incident, en räkning** *(v2.8.0)*. Om samma fel kommer tillbaka inom 10 minuter efter sin senaste omstart
fortsätter den omstartens räkning i stället för att en ny börjar, och räkningen börjar om först efter 30
sekunders verklig klippning. Tidigare nollställdes den av varje återupptagning som körde i 3 sekunder, så en klippare kunde skickas tillbaka
in i samma hinder gång på gång.

**Återupptagningen bekräftas, den antas inte** (v1.45.0). Att skicka kommandot och rapportera att det lyckades är
inte samma sak som att klipparen rör sig — före v1.45.0 gjorde Toolkit det förstnämnda, och efter ett
höjt klippaggregat kom bara ungefär var fjärde klippare faktiskt igång igen. Nu bevakar den
klipparens egen status och **fortsätter skicka tills klipparen verkligen arbetar**, och antecknar sedan
resultatet i händelseloggen: **`resume_confirmed`** med antalet försök det tog, eller
**`resume_not_confirmed`** med det tillstånd klipparen har fastnat i. Om din klippare inte startar om är
det den andra posten du ska leta efter — och värd att ta med om du rapporterar det.

### Vad som flyttades i v1.46

De här hade tidigare egna rutor och är nu inställningen på det egna felets rad. Dina befintliga
val följde med.

| Var | Nu |
|---|---|
| Ta med knivvarningar i övervakningen | Raderna W#11 / W#12 / W#13 / W#32 under **Kniv och klippning** |
| Kvittera automatiskt fastklämd stötfångare (E44) + Max antal E44-försök | Raden **Stötfångare fastnat (E#44)** under Hinder och stötfångare |
| Max antal omstartsförsök (en gräns för allt) | Varje fels eget antal |
| Vid lågt batteri (#31), återgå till laddstationen | Raden **Lågt batteri (E#31)** — den återgår för att ladda, så den har inget antal försök |

**Motor överhettad (E#2)** och **Övertemperatur i kniv (W#11)** väntade på dig från v1.46; sedan v1.55.0 startas de om som standard precis som de andra namngivna felen — stäng av deras rader om du hellre vill kontrollera dem själv.

### Återhämtning från RTK-fel

Firmwarens egna RTK- och positionerings-**fel** är nu vanliga rader i fellistan, under **RTK och positionering**, som startas om om du inte utesluter dem — det finns inte längre någon separat brytare på Karta-fliken *(v1.55.0)*. Det som är särskilt med dem är oförändrat: ett dåligt fix är ett **tillstånd, inte en händelse**, så att rensa ett medan fixet fortfarande är dåligt får det bara att komma tillbaka. Toolkit väntar därför på att fixet kommer tillbaka och **håller sig kvar** före varje försök, och ett återhållet försök kostar ingenting. Det är något annat än precisions- och länkvakterna nedan — de bevakar den uppmätta kvaliteten och väntar på att den ska **återhämta sig**, utan att räkna.

## 🛟 Höj klippaggregatet för att komma loss

En klippare som kört fast i högt gräs rapporterar oftast **kniv fastklämd**; en som gått i backen
i terrängen rapporterar **fastkörd** eller **hjulslirning**. I båda fallen räcker det normalt att
höja klippaggregatet för att den ska kunna köra sig loss.

Med den här på blir återhämtningen: **kvittera felet → höj klippaggregatet till högsta läget →
återuppta**. Sedan går den tillbaka till din normala höjd när klipparen har klippt **rent** under
den tid du ställt in — varje nytt fel startar om den klockan, så klippaggregatet sänks aldrig rakt
ner i fläcken som körde fast den igen.

| Inställning | |
|---|---|
| **Höj klippaggregatet för att komma loss** | På/av — **av som standard**, eftersom det ändrar klipphöjden på din gräsmatta |
| **Försök att höja klippaggregatet** | 1–5, standard **2** |
| **Återgå till normal höjd efter** | Sekunder av ren klippning, standard **90** |

- Används **endast** vid fel som fastklämning / fastkörning / slirning. Ett fel på stötfångare,
  batteri, GPS eller kamera höjer aldrig klippaggregatet — en högre höjd löser inget av dem.
- **Begränsat med flit.** När dina försök är slut stannar Toolkit, låter klipparen stå pausad och
  larmar dig. En kniv som verkligen sitter fast, eller en klippare som är genuint fastkörd även på
  högsta höjden, får inte försökas om i all oändlighet.
- Höjden **återställs alltid** — även om klippningen tar slut, du avbryter eller Toolkit startar om
  mitt i räddningen. Den lämnas aldrig höjd.
- Varje höjning och återgång hamnar i **Händelseloggen** med höjderna och försöksnumret.

## Knivmotstånd — fastklämning, fastkörning, överström, övertemperatur

Fångar en kniv som kämpar eller har stannat **även när klipparen fortfarande rapporterar att den
”klipper”**. Den pausar klipparen och återhämtar sig med samma inställningar som ovan.

Det är den här som räddar en knivmotor från att koka ihjäl sig i vått, tjockt gräs.

## Stötfångare fastnat (E#44)

Det vanligaste **falsklarmet** på de här maskinerna. Dess rad är **Stötfångare fastnat (E#44)** under **Fastkörning,
slirning och hinder → Hinder och stötfångare**, på som standard: Toolkit **kvitterar det och återupptar**, upp till
radens antal försök (1–100; tomt använder det globala **Försök**).

Sedan v1.45.0 väntar den först ut **Vänta före omstart (sekunder)**, precis som alla andra fel. Den
brukade kvittera direkt oavsett vad du ställt in där, vilket fick inställningen att se trasig ut.

## Fastkörd / motstånd (”Tar sig loss”)

”Fast – tar sig loss” är klipparens **egen manöver**: den har kört in i något, backar, svänger och försöker igen — oftast loss inom några sekunder. **Stoppa klipparen när den stöter på motstånd** ger den först **30 sekunder** att arbeta sig loss, som den officiella appen gör, och pausar den bara om den fortfarande sitter fast därefter. Alla versioner före v2.2.3 pausade den i samma ögonblick som det tillståndet dök upp. En knivblockeringskod (en fastkilad kniv) hanteras fortfarande genast. Om den startas om efteråt avgörs av raden ”Klipparen sitter fast – försöker ta sig loss” under Fast, slirar & hinder.

Händelseloggen antecknar ögonblicket då det börjar: **Klipparen stötte på motstånd — den får ta sig loss själv**. Ser du det flera gånger om dagen på ett ställe har det stället ett hinder eller en kant som klipparen fastnar i gång på gång.

## 🛰 RTK-precisionsvakt — Pausa vid RTK-bortfall

Pausar klippningen när **RTK är borta** — ingen fix, eller bara vanlig GPS — och återupptar när RTK kommer tillbaka, så att den inte klipper
medan den är osäker på var den är.

*(v2.14.9)* Dess reglage, **Pausa vid RTK-bortfall** (Karta → RTK-precision), är **samma reglage som Pausa vid RTK-bortfall i den
officiella Lymow-appen**, lagrat på klipparen: slå på eller av det i den ena så visar den andra det. Med det på stannar klipparen också
av sig själv om RTK förblir borta (den kör först på sin kamera i upp till 30 minuter), och Toolkit pausar klippningen
så fort RTK är borta och återupptar den när RTK är bra igen. Raden under reglaget säger vad klipparen rapporterar.

Vakten fungerar på egen hand: inget i Inställningar behöver vara påslaget för den. Du kan lägga till utlösare *(v2.14.11)*:

- **Pausa även vid dålig precision** — av som standard — med sin gräns **Pausa om precisionen är sämre än**: pausa medan
  klipparen fortfarande har RTK men dess precisionsuppskattning är sämre än gränsen (en klippare med RTK fast kan rapportera
  ±0,40 m under träd). Den förblev påslagen för dig om du hade ändrat gränsen före v2.14.11. En gräns som sparats på en zon eller
  passage gäller där i vilket fall som helst.
- **Pausa även vid flytande fix** (klipparens Float-avläsning, ungefär 40 cm)
- **Pausa även vid ingen fix** (ingen satellitfix alls, eller bara vanlig GPS med meterprecision). Bedöms från två avläsningar: klipparens positioneringsflagga och RTK-mottagarens egen status, som skyddet frågar om var några sekunder — en färsk Fast- eller Flytande-avläsning från mottagaren räknas som fix, eftersom flaggan ensam visar Endast GPS i 5 till 30 sekunder efter varje avfärd från laddstationen medan mottagaren stannar på Fast med centimeterprecision (v2.2.2)

De två extra reglerna är nedtonade tills själva skyddet är på — ett alternativ går aldrig att slå på utan den
brytare det kräver, och ett tryck på ett nedtonat alternativ namnger den brytaren. Fönstret visar live vad skyddet ser
och skulle göra, varje paus bekräftas av klipparens eget Pausad-läge, och en paus som skyddet höll tillbaka (inom
undantagsradien, under dockning) eller inte kunde bekräfta skrivs till händelseloggen.

Tröskelvärden kan ställas in **per zon eller passage** — strikt bredvid en väg, löst på öppna fältet. Se
**[RTK- och länkvärmekartor](RTK-and-Link-Heat-Maps-sv)**.

**Laddstationer i en bod eller ett garage** *(v2.14.11)*: fixen är normalt dålig precis vid laddstationen, så vakten pausar aldrig på
kartans **laddningspassage**, och inte heller på vägen ut från laddstationen fram till klippningens första goda fix — ingen inställning
behövs. **Hoppa över nära laddstationen** lägger till ett eget avstånd (upp till 15 m). En gräns som du har sparat på laddningspassagen
gäller fortfarande där.

Varje paus och återupptagning **loggas med platsen och precisionen** vid tillfället.

**Du har alltid sista ordet** *(v2.8.1)*: när du trycker på **Avbryt**, **Pausa** eller **Docka** medan RTK- eller länkvakten
håller i sin egen paus släpper vakten taget — den återupptar inte klipparen senare när signalen kommer tillbaka.
Händelseloggen säger det (”Vaktens automatiska återupptagning slopad”).

**Även din återupptagning vinner** *(v2.14.11)*: återuppta klipparen — från den officiella appen, ett annat Toolkit eller det här — medan
RTK- eller länkvakten håller pausen eller skulle pausa, och den vakten **står tillbaka** i stället för att pausa den igen. Den bevakar
igen när dess signal har varit bra i några sekunder, eller när klipparen är tillbaka i laddstationen. Händelseloggen säger
”Vakten står tillbaka” och ”Vakten bevakar igen”.

**Vad du ser på skärmen** *(v2.14.11)*: en paus som vakten skickade och klipparen tog emot visas aldrig som
”Ett kommando kunde inte skickas”, även när molnet är långsamt med att bekräfta den (till exempel med den officiella appen öppen på samma konto)
— klipparens eget tillstånd Pausad är svaret. En varning som upprepas visas en gång, med ett antal (×3). Varje ändring av en
vakts inställningar finns i händelseloggen med sitt gamla och nya värde.

## 📡 RTK-länkvakt

En **separat, oberoende** vakt som pausar klippningen i samma stund som **radiolänken mellan
RTK-basstationen och klipparen tappas**.

Det här är felläget där en klippare slutar ta emot korrektioner och **driver utanför gränsen**,
och det är ett annat problem än en dålig satellitfix — vilket är därför det är en annan vakt.

- Den **pausar på platsen**, väntar och **återupptar automatiskt** när länken är stabilt tillbaka.
- Den **dockar avsiktligt inte automatiskt**, eftersom dockning också behöver länken.
- Valfritt: *pausa även när länken bara är svag*, inte bara helt tappad.
- **Per zon och per passage:** döda punkter för LoRa följer terrängen, och i många av dem klarar
  klipparen sig fint på kameran — så varje zon eller passage kan behålla din globala inställning (ingen åsidosättning, standard) eller
  ställas in på **Endast vid fullständigt tapp (ignorera svag)** eller **Pausa aldrig här**. Det striktaste vinner där de överlappar, och en inställning per zon kan bara någonsin vara
  lösare än din globala.
- **Hoppa över nära laddstationen:** en laddstation i ett garage eller en lada är en permanent död
  punkt; du kan säga åt vakten att lämna klipparen i fred inom ett visst avstånd från den (upp till 15 m), så att
  den slutar bli strandsatt på just den plats den måste kunna köra ut från.

Båda ställs in i kartans 📡 **Länkvärme ⚙️** — se
**[RTK- och länkvärmekartor](RTK-and-Link-Heat-Maps-sv)**.

Kör den tillsammans med precisionsvakten, ensam, eller ingen alls — de samarbetar, så de bråkar
aldrig med varandra om när det är dags att återuppta. Varje paus och återupptagning loggas med
platsen och länkvärdena.

## Lågt batteri (#31) → återgå till laddstationen

Ett fel om lågt batteri skickar klipparen för att **ladda och sedan återuppta automatiskt**, i
stället för att lämna den strandsatt någonstans på gården.

---

## 🏠 Klipparens egen ”återgå till laddstationen vid fel”

Din klippare har en **egen** inställning som skickar hem den i samma stund den råkar ut för något
fel. Det är samma inställning som i den officiella Lymow-appen, och Toolkit visar och ställer nu in
den (**Inställningar → Varningar och fel**) så att de två aldrig kan säga emot varandra.

**Den åsidosätter automatisk återupptagning och vinner alltid.** Klipparen agerar inom sekunder
efter ett fel, medan automatisk återupptagning avsiktligt väntar (15 sekunder som standard) innan
den kvitterar och återupptar. Så med den här på blir det vanliga utfallet en klippare som hittas
**laddande på laddstationen med en oavslutad klippning** i stället för en som fått igång sig själv
igen.

- Låt den vara **på** om du hellre vill att en klippare i knipa parkerar sig tryggt hemma.
- Slå **av** den om du vill att automatisk återupptagning får igång den igen där den stannade.

Eftersom de två inte kan fungera samtidigt **stänger Aktivera automatisk säkerhetspaus av detta på
klipparen** — skickar det verkligen, och visar reglaget låst i av-läge med anledningen. Före v1.45.0
sa Toolkit att det hade gjort det men skickade aldrig något, så klipparen fortsatte köra hem sig
själv medan skärmen påstod något annat.

Hur som helst antecknar Toolkit överlämningen i händelseloggen.

**Om den sedan skickar ut klipparen igen är ditt beslut, inte Toolkits.** Från v1.46.2 återupptas en
oavslutad klippning efter laddning bara när **Ladda & återuppta** är påslaget
(**Inställningar → Ladda & återuppta**, lagrat på klipparen) — den åker ut på **din** nivå ”Återuppta efter
laddning till”, och med **Stör ej** på bara inom klipparens Starttid till Sluttid, precis som klipparen själv.
Med den inställningen av står klippningen parkerad tills du själv återupptar den.

**Dockning är en instruktion.** Om du skickar hem klipparen med Docka-knappen stannar den hemma även
med Ladda & återuppta påslaget — från v2.7.4 även efter att Toolkit startats om eller uppdaterats, och en felkod
i laddstationen blir aldrig ”kvitterad och återupptagen” så att den åker ut. Bara **Återuppta**, eller att starta en ny
klippning, skickar ut den igen. När ett annat Toolkit eller en annan app fortsätter att använda samma Lymow-konto startar
Toolkit inte om något på egen hand förrän det upphör (en banner talar om det). Före v1.46.2 kunde Toolkit ta ut den igen på egen hand när den väl laddat — även
när du dockat den med flit, för att få undan den från regnet.

## 📡 Svag RTK-signal (E#15)

Svag RTK-signal är ett **tillstånd, inte en engångshändelse**. Att kvittera felet medan signalen
fortfarande är svag väcker det bara igen, så från v1.46.2 **väntar återhämtningen på att fixen
kommer tillbaka och stannar kvar** innan den kvitterar. Försök som hålls medan den väntar **räknas
inte mot din försöksgräns**, så en klippare som tappar sin fix under ett träd i några minuter
skrivs inte av efter tre försök.

Sedan v1.55.0 är dess brytare och antal försök en vanlig rad, **Svag RTK-signal (E#15)**, under **RTK och
positionering** i **Inställningar → Varningar och fel**.

## 🚫 Avbryt klippningar som Toolkit inte startade *(v2.8.1)*

Av som standard, under Varningar och fel. När det är på avslutas en **ny** klippning som startats för hand från den
officiella appen, med klipparens egen knapp eller av ett annat Toolkit på kontot inom några sekunder, och **Efter avbrytning**
avgör vad klipparen gör: **Skicka den till laddstationen** (jobbet överges, så Ladda & återuppta kan inte skicka ut den
igen) eller **Lämna den där den stannade**. Toolkit får veta om starten genom Lymows eget meddelande ”klippningen har startat”,
även medan det är frånkopplat för att spara molntrafik.

Den avbryts **aldrig** när:
- det här Toolkit startade den (knappar, dess egna scheman, flottläge, klippning över flera kartor, Home Assistant via det här Toolkit);
- klipparen fortsätter efter en laddning (Ladda & återuppta) eller efter en paus;
- ett **schema som skapats i den officiella appen** startade den — Toolkit läser de schemana från klipparen och lyssnar
  också efter Lymows meddelande ”Schemalagd klippning startad”, läser schemalistan igen innan det avbryter något,
  och avbryter inte alls om det inte kan läsa den.

Händelseloggen säger vad som hände (”🚫 Klippningen avbruten — Toolkit startade den inte”, sedan om klipparen
bekräftade det), och aviseringslistan har en egen rad **Klippningen avbruten**. Låt det vara av om du startar klippningar för hand
från den officiella appen eller delar kontot med ett andra Toolkit eller Home Assistant-tillägget.

**Automatisk återhämtning startar aldrig om en klippare som står i sin laddstation** *(v2.8.1)*: ett fel som klipparen rapporterar
medan den är dockad lämnas åt dig, även med fulladdat batteri. *(v2.8.6)* **Ingen laddning upptäckt (#51)** räknas som att
den står i laddstationen — händelseloggen säger att du ska kontrollera laddkontakterna — och ett fel på väg hem återupptas på väg
hem, aldrig ut igen för att klippa; ett fel mitt under klippningen återupptar fortfarande klippningen.

## Vad som loggas

Varje säkerhetspaus, automatisk återupptagning och nytt försök går till **Händelseloggen** i
**[Avancerade data](Advanced-Data-Tab-sv)**, med datum och tid, platsen och de mätvärden som
utlöste det — och varje start, paus och återupptagning anger vem som orsakade den. Med **Registrera händelser** av döljs bara
klipparens fel- och varningskoder; allt annat loggas **alltid**.

**Loggen sparas på disk.** Den överlever omstarter, uppdateringar och att du stänger webbläsaren —
så ”vad gjorde Toolkit klockan 3 på natten?” är en fråga du faktiskt kan besvara nästa morgon.

**⬇️ Ladda ner (.txt)** på den loggen är vad du ska bifoga en felrapport.

## Föreslagen startkonfiguration

| Vakt | Föreslaget |
|---|---|
| Raden **Stötfångare fastnat (E#44)** | **På** (standard) — det är nästan alltid ett falsklarm |
| Fel-omstarter | Allt startar nu om som standard — stäng **av** de fel du hellre vill titta på själv, och håll de globala **Försöken** måttliga (en handfull, inte dussintals) |
| Knivmotstånd (**Stoppa klipparen när ett fel uppstår under klippning** / **…när den stöter på motstånd**) | **På** |
| RTK-precisionsvakt | **På**, löst globalt, strikt på zoner nära vägar eller stup |
| RTK-länkvakt | **På** om du någonsin haft klipparen offline mitt i en klippning — undanta sedan de specifika döda punkter du bekräftat på länkvärmekartan |
| Raden **Lågt batteri (E#31)** — återgå till laddstationen | **På** |
| Höj klippaggregatet för att komma loss | **På** om du klipper högt eller ojämnt underlag — 2 försök, 90 s återgång |

Börja försiktigt och titta sedan på **Händelseloggen** efter en vecka. Om en vakt pausar hela
tiden är det inte vakten som är problemet — den säger något verkligt om just den platsen.

---

## ⚠️ Hjälp till att göra det här bättre

Felåterhämtning behöver **verklig återkoppling** — det finns fler felkoder där ute än någon
enskild gräsmatta någonsin kommer att ge upphov till. Om din klippare kastar ur sig en kod och
Toolkit hanterar den bra, eller hanterar den dåligt, berätta gärna:

- **Vilken kod** det var (Händelseloggen namnger den)
- **Vad som hände** — återhämtade den sig, gick den i loop eller gav den upp?
- **Vad du förväntade dig**

Lägg upp det i [Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/) eller öppna ett
[ärende](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). Det är genuint
så här återhämtningslogiken blir bättre.
