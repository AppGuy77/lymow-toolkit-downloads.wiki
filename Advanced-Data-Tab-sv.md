🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt) · [🇨🇳 简体中文](Advanced-Data-Tab-zh) · [🇵🇱 Polski](Advanced-Data-Tab-pl) · [🇭🇷 Hrvatski](Advanced-Data-Tab-hr) · [🇸🇮 Slovenščina](Advanced-Data-Tab-sl) · [🇳🇴 Norsk bokmål](Advanced-Data-Tab-nb) · [🇲🇾 Bahasa Melayu](Advanced-Data-Tab-ms) · [🇮🇳 தமிழ்](Advanced-Data-Tab-ta)

# 📜 Fliken Avancerade data

Allt avancerat på ett ställe, i hopfällbara sektioner. Inget här behövs för
den dagliga klippningen — men det är hit du går när något har gått fel, och det är det som gör
en bra felrapport.

## Klipphistorik och totalsummor 🧰

Dina slutförda klippningar och de löpande totalsummorna: klippt yta, nedlagd tid, slutförda klippningar.

**Ladda ner den.** Avsnittet Klipphistorik har ett **Exportperiod** — I dag, Denna vecka, Senaste 30 dagarna, Alla eller ett anpassat från/till — med **📋 Copy · ⬇ CSV · ⬇ TXT**. Filen är indelad i tre delar: dina **löpande totalsummor**, **varje klippning** i perioden (datum, zoner, yta, %, tid och förbrukat batteri) och en **uppdelning per zon**. Inställningarna per zon är dina **nuvarande** kartinställningar, eftersom klipparen lagrar vilka zoner varje klippning klippte och dess yta/tid/%, men inte de inställningar den använde vid tillfället. En stor **Alla**-export läser hela molnhistoriken, så den kan ta en stund — knapparna visar en spinner och förblir inaktiverade tills filen är klar, så en tryckning räcker.

## Livediagnostik 🧰

- **Motor- och knivstatus** — drivnings- och knivproblem som klipparen rapporterar, på vanlig svenska:
  överhettning, stopp/motstånd, överström, fastkörd, lyft/lutning. Motortemperatur och strömförbrukning
  finns också här; hög ström betyder att motorn kämpar mot något.
- **Toolkit-datorn** — ledigt utrymme på enheten där Toolkits data ligger, live. Blir röd under 2 GB: på Home
  Assistant är det gränsen där tilläggsuppdateringar inte längre erbjuds och databasen kan gå sönder. Panelen
  öppnas även när Home Assistants egen Lagring-sida inte gör det.
  Den säger också när disken är **skrivskyddad** (det gör Linux efter ett diskfel — disken kan vara på väg att gå
  sönder): då kan inget sparas, och kommandon till klipparen skickas ändå men rapporterar att ingen säkerhetskopia sparades.
- **RTK / GPS** — fixkvalitet (Ingen fix / Flytande / RTK fast) som Toolkits utslag från klipparens positioneringsflagga och RTK-mottagarens egen färska avläsning (en notering säger vilken som avgjorde när de inte stämmer överens), horisontell precision i meter, följda satelliter per band, signal-brus-förhållande och åldern på korrektionsdata från basen (lägre är färskare och bättre).
- **Nätverk / mobildata** — vilken länk klipparen använder, Wi-Fi-namn och signal, LTE-signal, SIM-
  status.
- **Allt (alla avkodade fält)** — varje värde klipparen skickar, i råformat. Användbart när någon ber dig kontrollera
  något specifikt.

Håll muspekaren över **?** bredvid ett värde för en förklaring på vanlig svenska av vad det betyder.

## 🔋 Batteri och laddning *(v1.46, ombyggd i v1.49)*

Ett batteri gör tre olika saker, och fram till v1.49 kunde den här loggen bara se en av dem. Den visste
om klipparen laddade, så **allt annat registrerades som stillastående på laddstationen** — inklusive
avslutade klippningar. En körning som använde 63 % av batteriet under två timmar visades som *”På laddstationen, laddar
inte — 99 % → 36 %”*, och den drog med sig siffran för urladdning under parkering.

Klippning, laddning och att stå på laddstationen är nu tre separata saker.

**Klippning** — en tur bort från laddstationen, från att den lämnar den tills den kommer tillbaka, inklusive resan hem
och eventuell fjärrstyrd körning. Den visar vad den turen kostade: batteri per timme, och **hur mycket gräsmatta det
gav**, i dina egna enheter. Den sista siffran är den att hålla ögonen på över en säsong — att klippt yta per procent
batteri sjunker är hur slöa knivar, tjock tillväxt eller ett åldrande batteripaket visar sig innan de överraskar
dig.

**Laddning** — en påfyllning, från den procentnivå klipparen dockade på upp till full, på en enda rad. En
dockad Lymow laddar inte till full och stannar sedan: den sjunker några procent, fyller på igen och
upprepar, ofta dussintals gånger per dag. En riktig påfyllning är utspridd över många sådana cykler, så de
sätts ihop igen — luckorna inräknade, eftersom den tiden är en del av hur lång tid det tog. En liten påfyllning av ett
redan fullt batteripaket räknas inte som en laddning.

**På laddstationen** — den långsamma urladdningen under parkering, mätt enbart från tid som faktiskt tillbringats parkerad.

Under dem behålls hela historiken över anslutningar och frånkopplingar exakt som förut, för det är det som
gör ett laddningsfel läsbart: varje fel klipparen rapporterade i det ögonblicket visas på sin rad,
vilket förvandlar *”fel 51 igen”* till *”fel 51 efter att den hade laddat i fyrtio minuter”*.

Den öppnas med en sammanfattning av det senaste dygnet på vanlig svenska, till exempel:

> Klippning använde ungefär 27 % av batteriet per timme under 2 körningar. Laddning tog ungefär 1,2 timmar för att
> fylla på 63 %. Parkerad på laddstationen förlorar den ungefär 3 % per timme. Ett fel rapporterades två gånger under laddning:
> Charging not detected.

Rader som registrerades **före v1.49** lämnas som de är och räknas inte in i någon av siffrorna — de kan
inte säga vilken av de två de var, och att gissa skulle lägga tillbaka klippning i laddstationssiffran. Att slå
**Registrera laddning** av och på igen startar en ren logg.

En rad per **ändring** av laddningstillstånd, aldrig en per avläsning, så en klippare som står parkerad en vecka
fyller inte filen. Registreringen är på som standard: den läser data som klipparen redan skickar, så den medför ingen
extra molnanvändning. Det finns ett reglage för att stoppa nya rader och en 🗑 för att rensa historiken.

## ☁️ Molntrafik 🧰 *(v2.8.1)*

Hur mycket Toolkit pratar med den här klipparen via Lymow-molnet:

- **Meddelanden skickade den senaste timmen.**
- **Läge** — vad Toolkit gör just nu, på en rad:
  - **I viloläge** — frånkopplad, inget skickas, som den officiella appen när den är stängd; Lymows nästa meddelande väcker den.
  - **Stannad** — inget att fånga upp, inget skickas; i viloläge inom en minut.
  - **Laddar** — batteriet läses av var 5:e minut för din avisering *Fulladdad*.
  - **Klipper** — ett meddelande var 30:e sekund (klipparen rapporterar sin position och status på egen hand); med en
    värmekarta på: varje RTK-avläsning som klipparens mottagare gör; med bara en vakt på: en var 15:e sekund.
  - **Den här sidan är öppen** — status var 3:e sekund, och målningen av klippt yta var 3:e sekund medan den klipper.
  - **Svarar inte** — klipparen svarar inte (avstängd, ingen signal): ett meddelande i minuten, i viloläge efter
    5 minuter om ingen tittar.
- **Senaste svar från klipparen** och **Anslutning** — ansluten eller i viloläge, och varför den hålls ansluten (”ett
  schema i Toolkit ska snart köras”, ”en vakt väntar på att återuppta klippningen”, …).

När klipparen står stilla utan något att fånga upp kopplar Toolkit från en minut senare och ansluter igen i samma
ögonblick som Lymow säger att klipparen startade, återupptog eller stannade på grund av ett fel, när du öppnar sidan
eller skickar ett kommando, före ett schema i Toolkit och för kameran. **Förbli ansluten hela tiden** (Inställningar →
Anslutning) håller det anslutet, som förut. Viloläge är inte ”offline” för Home Assistant, som
behåller de senaste värdena.

## Händelselogg 🧰

**Spara i (dagar)** *(v2.9.2)*: Händelselogg, Telemetrihistorik, Batteri och laddning och RTK-loggen har var sin
**Spara i**-ruta bredvid sitt reglage. Var och en behåller sina senaste 1–365 dagar (30 om du inte ändrar det); äldre poster
tas bort varje timme.

En daterad historik över allt som spelade roll. I flottläge väljer **Visa** **Den här flikens klippare** eller **Alla klippare** — alla
klippares händelser i en lista efter tid, där varje rad börjar med klipparens namn *(v2.15.0)*; en nedladdad logg får namn efter
klipparen vars händelser den innehåller.

- Varje **ändring i vad klipparen gör** — startad, återupptagen, pausad, på väg hem, dockad,
  laddar, fulladdad, väntar, fjärrstyrning, uppdaterar — och **vem som orsakade den**: den del av
  Toolkit som skickade kommandot (vilken knapp, regel eller vakt), eller **inte begärt av Toolkit** när
  den officiella appen, ett annat Toolkit på samma konto eller klipparen själv gjorde det. En start som klipparens
  eget schema gjorde anges som sådan när klipparen rapporterar det. *(v2.8.0)*
- Rader för start, återupptagning och slut **namnger zonerna** — ”2 av 5 zoner”, ”alla 5 zoner” eller ”zonerna inte
  rapporterade än” följt av en rad som namnger dem när klipparen väl gör det — och färgade markörer gör dem lätta att hitta:
  🟢 startad, 🟡 pausad, 🟣 återupptagen.
- Varje **säkerhetspaus, automatisk återupptagning och nytt försök** — med platsen och avläsningarna som
  utlöste den.
- Varje **fel och varning klipparen rapporterar, översatt till vanlig svenska** — ”Överström i kniv”, ”Klippare fastkörd”, ”Svag RTK-signal” och så vidare.
- **Anslutningshändelser** — tappade länkar, återanslutningar och kontokonflikter (”En annan app använder anslutningen för det här Lymow-kontot”).
- **Byten av RTK-bas**, med de sista 4 tecknen i varje serienummer och vem som bytte den.
- *(v2.8.1)* **📤 Skickat till klipparen** — varje kommando som Toolkit skickar, med vad som skickade det, så att
  ”inte begärt av Toolkit” kan kontrolleras mot listan. Varje ändring i vad klipparen gör registreras nu när den
  sker (inte bara de som en regelbunden kontroll fångade), körning av klipparen från fliken Fjärrstyrning tillskrivs
  Toolkit, en klippning som klipparens eget schema startade namnges varje gång, och en start som klipparen
  meddelar en stund senare får en uppföljningsrad.
- *(v2.8.1)* Raderna **Lymows egna meddelanden** (📲 ”Klippningen har startat…”), **Varningar och fel sparade** och **Avbryt
  klippningar som Toolkit inte startade: på/av**, samt raderna **😴 Frånkopplad från molnet tills det behövs / ⏰ Återansluten till molnet** med orsaken.

Varje rad har både sitt **datum** och sitt klockslag.

**Den sparas på disk**, så den överlever en omstart, en uppdatering eller att du helt enkelt stänger webbläsaren — den
logg du läser på morgonen har fortfarande kvar gårdagskvällen.

**Registrera händelser** slår på eller av klipparens fel- och varningskoder; **allt annat loggas
alltid** — starter, stopp, dockning, Toolkits egna kommandon och säkerhetsåtgärder. v2.8.0 slog på den
för alla användare, en enda gång.
Tillfälliga koder som fladdrar under uppstarten (som ”Location service init timeout”) loggas
sparsamt så att de inte översvämmar listan.

**📋 Kopiera** tar det som visas på skärmen; **⬇️ Ladda ner (.txt)** sparar hela den registrerade loggen som en textfil —
det är det enskilt mest användbara att bifoga en [felrapport](Reporting-Bugs-and-Security-sv).

## RTK-loggar 🧰

För att spåra problem med LoRa-radion eller GPS-navigeringen.

- En liveavläsning av **bitar per sekund** och **precision** i sidhuvudet.
- En valfri **inspelning** som loggar GPS- och LoRa-data tillsammans, **en rad per hjärtslag**. Den
  fortsätter spela in **utan att någon webbläsare är öppen**.
- Sedan **v1.48.2** frågar Toolkit klipparen **ungefär varannan sekund** medan inspelningen är på
  i stället för de vanliga 30 när ingen tittar — så snabbt som klipparen svarar. Det spelar roll:
  förut visade loggen hur ofta *Toolkit* frågade snarare än hur ofta *din klippare*
  rapporterade, så en klippare som rapporterade snabbt såg likadan ut som en som rapporterade långsamt. **Den använder
  märkbart mer data medan den är påslagen — stäng av den när du är klar med inspelningen.**
- Sortera den, filtrera på GNSS eller LoRa, **📋 kopiera** den eller **exportera till CSV eller TXT** — nedladdningen motsvarar
  den flik du står på.
- Varje rad börjar med **Klippare** — vilken maskin som producerade den, så att loggar från flera maskiner går
  att skilja åt — följt av **Status**: vad den klipparen gjorde i det ögonblicket (Klipper, Pausad,
  Dockar, Laddar, Fjärrstyrning och så vidare). Status är det sammanhang resten av raden behöver. En
  svag fix medan klipparen står på laddstationen under takfoten är normalt; samma siffror under
  **Klipper** är felet du jagar. Båda kolumnerna finns även i CSV- och TXT-nedladdningarna, med
  statusen utskriven i ord.
- Sedan provtidpunkten och avläsningarna: fixkvalitet som klipparens egen flagga (**Fixkval.**) och som Toolkits utslag (**Fix** — flaggan höjd av en färsk avläsning från RTK-mottagaren, värdet som precisionsvakten bedömer) sida vid sida, precision, korrektionsålder, LoRa-genomströmning per kanal, basstatus och felfrekvens, **satelliter totalt och antal per band (L1/L2/L5)**, **signal-brus-förhållande per band**, **radiostörning (CW)** och **mottagarförstärkning (PAG)** per kanal, samt position.
- Loggar du spelade in **före v1.41.1** visar också båda kolumnerna — statusen registrerades alltid,
  den visades bara inte. Inget behöver spelas in på nytt.

> Osäker på vad en kolumn betyder? **📖 Ordlistan** (bredvid versionen i sidhuvudet) definierar varenda
> en av dem, skriver ut varje förkortning och förklarar alla 113 fel- och varningskoder för klipparen.

Om din klippare slumpmässigt tappar sin RTK-länk och irrar iväg, slå på inspelningen och låt den gå —
exportera sedan fönstret kring händelsen. Se även den automatiska **avbrottsloggen** i
**[RTK- och länkvärmekartor](RTK-and-Link-Heat-Maps-sv)**, som fångar avbrott på egen hand utan att
du behöver titta.

## Telemetrihistorik och fältskannrar 🧰

En rullande historik över klipparens data, plus forskningsverktyg som skannar livedata efter nya eller
okända fält — det är så Toolkit fortsätter växa i takt med att klipparens firmware ändras.
**📋 Kopiera** tar hela skanningsresultatet.

Det här är rena observationsverktyg. De är säkra att köra och ändrar ingenting på
klipparen.

## Vad du ska skicka med en felrapport

1. Din **version** (visas i sidhuvudet).
2. **Händelseloggen** — **⬇️ Ladda ner (.txt)** — som täcker tiden då det gick fel.
3. Vad du förväntade dig jämfört med vad som hände, och när det hände.
4. Om det rör RTK/länken: en **export av RTK-loggen**.

> ⚠️ **Innan du klistrar in något offentligt:** de här exporterna kan innehålla dina **GPS-koordinater**,
> som är platsen för din fastighet. Klistra inte in rå kart- eller positionsdata i ett offentligt
> ärende. Se **[Rapportera buggar och säkerhetsproblem](Reporting-Bugs-and-Security-sv)**.
