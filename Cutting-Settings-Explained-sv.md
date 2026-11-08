🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt) · [🇨🇳 简体中文](Cutting-Settings-Explained-zh) · [🇵🇱 Polski](Cutting-Settings-Explained-pl) · [🇭🇷 Hrvatski](Cutting-Settings-Explained-hr) · [🇸🇮 Slovenščina](Cutting-Settings-Explained-sl) · [🇳🇴 Norsk bokmål](Cutting-Settings-Explained-nb) · [🇲🇾 Bahasa Melayu](Cutting-Settings-Explained-ms) · [🇮🇳 தமிழ்](Cutting-Settings-Explained-ta)

# Klippinställningar förklarade

Öppna **Klippinställningar** från kartan på **[Översikt-fliken](Overview-Tab-sv)**. Allt styrs med
reglage (enkelt på en telefon), med en **live-förhandsvisning av klippvinkeln** som ritar ut klippränderna på dina
zoner medan du drar.

En **Spara**-knapp sparar det du ändrade, och dina val **kommer ihåg** —
de studsar inte tillbaka till gamla värden, och de överlever en ny webbläsare.

**Tabellvy** *(v2.13)*: knappen **Formulär / Tabell** högst upp visar varje zon som en rad och varje inställning som en
kolumn, med en rad **Alla zoner** överst. Ändra de celler du vill och tryck på Spara — varje ändrad cell går till sin
zon, en ändring på raden Alla zoner till alla zoner. En zons eget värde markeras grönt, en osparad cell orange. Tryck på
en kolumns namn (på en telefon, en inställnings namn) för att sortera zonerna efter den, eller dra en zon i dess **⇅**-handtag (en visningsordning;
den ändrar inte ordningen klipparen klipper i). Håll muspekaren över eller tryck på en zons namn för att se dess klipplinjer; de följer
vinkeln medan du skriver den *(v2.14.5)*.

> **Ingenting här ändrar en klippning som redan pågår.** *(v1.47.1)* Klipparen lagrar dessa
> inställningar och använder dem från **nästa** klippning — så fungerar maskinen, det är inte en begränsning
> i Toolkit. Vill du prova en annan inställning på gräs du klipper just nu: stoppa klippningen, spara och
> starta den igen. Tidigare versioner hade en **Tillämpa på klipparen**-knapp som antydde annat; den har
> tagits bort, tillsammans med uppdelningen i ”live”- och ”kart”-inställningar.

---

## 🔑 Den enda regel som avgör vart en inställning hamnar

> **Inget markerat → inställningarna är GLOBALA, för alla zoner.**
> **Zoner markerade på kartan → bara de värden som SKILJER sig från det globala blir de zonernas
> anpassade inställningar.** Allt annat fortsätter att följa det globala.

Det är samma regel som den officiella appen använder. Den gäller höjd, hastighet, vinkel, mönster, korsklippning,
banavstånd, kant och hinderinställningar.

**Flera zoner markerade — var och en behåller sina egna** *(v2.8.5)*: varje inställning visar **Anpassad** (zonens egen, sparad på
klipparen), **Global** (zonen följer den globala) eller **Blandad** (de markerade zonerna skiljer sig åt — var och en behåller sin egen tills
du ändrar den inställningen). **↺ Använd global** sätter tillbaka en inställning för de markerade zonerna till den globala; den frågar först.

**Spara frågar en sak** *(v2.10.3)*: med valda zoner — **Valda zoner** (bara de zonerna får inställningarna) eller
**Alla zoner** (varje zon får de inställningar du ändrade, även en zon som hade ett eget värde för någon av dem; dess
övriga egna inställningar ligger kvar). Utan något valt går Spara till alla zoner utan att fråga. Bara de inställningar du
ändrade skrivs, och klipparens svar läses tillbaka.

**Det du ändrar stannar som du ställde in det** *(v2.12.1)*: panelen uppdateras ofta — en ny rapport från klipparen, ett nytt
val — och den målar aldrig över en kontroll du håller på att redigera; de andra kontrollerna fortsätter följa klipparen. Bara Spara,
eller att ladda om sidan, släpper din ändring. En **Alla zoner**-sparning bekräftas med klipparen zon för zon, och panelen
visar det nya värdet direkt.

**Klippning med ändringar du inte har sparat** *(v2.10.3)* frågar **Klipp med ändringar** (bara den här klippningen — dina sparade inställningar
kommer tillbaka efter den), **Klipp som sparat** (dina ändringar förblir osparade), **Spara till valda zoner & klipp** (bara med valda
zoner) eller **Spara till alla zoner & klipp**, och sista raden namnger de zoner den kommer att klippa. En sparning ändrar aldrig vilka
zoner som klipps: alla zoner klipps bara när ingen är vald. När inget är osparat frågar Klipp bara
**Starta klippning?** och varje zon klipps med sina sparade inställningar.

**Klipparens zoninställningar är det som gäller** *(v2.8.5)*. Toolkit och den officiella appen läser och skriver samma
globala konfiguration och konfigurationer per zon på klipparen. En ändring som görs i den officiella appen syns i Toolkit av sig själv
nästa gång klipparen skickar sin karta — det finns ingen varning om att de är ”oense” längre. En ändring som väntar på en upptagen
klippare sparas tills klipparen tar emot den. **Knivhastighet** sparas på klipparen för varje zon och ändras inte under en klippning.

Zoner med olika inställningar **klipps tillsammans i en och samma körning** — varje zon bär sina egna inställningar
på klipparen, så körningen behöver inte delas upp.

Inställningar per zon lagras ✅ **på klipparen**: banavstånd, mönster, korsklippningsvinkel, klippordning,
kantvarv och kantriktning, kantvarv runt förbjudna zoner, hinderdetektering, kantföljning, yttre
utkast, klipphöjd, klipphastighet och knivhastighet sparas alla till den zon du markerade. Zoner du
inte anpassat följer dina globala inställningar och ändras med dem. **Skanna kartkonfiguration (banavstånd m.m.)**
(Avancerade data → Skanning av firmware-fält) listar, för varje zon, vad den lagrar på egen hand och vad den kommer att klippa med.

---

## Klippinställningarna ✅

Det här är riktiga inställningar på klipparen, så den officiella Lymow-appen ser dem också. Alla används från
din nästa klippning.

| Inställning | Anmärkningar |
|---|---|
| **Klipphöjd** | Klippaggregatets höjd. |
| **Klipphastighet** | Hur fort den kör medan den klipper. |
| **Banavstånd** | **25 / 30 / 35 cm** — de värden klipparen accepterar. |
| **Knivhastighet** | **Eco · Standard · Power · Turbo**, visas som fyra knappar med din inställning markerad *(v1.47.1)* — se nedan. |

**Passagekörning** ligger längst ned i panelen under sin egen rubrik: **Klippaggregatets höjd i passager**,
**Hinderdetektering i passager** (standard **Smart**) och **Höj omnihjulen i passager**. Dessa konfigurerar
passagerna själva, så de gäller hela maskinen — de tillämpas oavsett om du har zoner
markerade eller inte. De sparas av Toolkit och **tillämpas på nytt vid varje klippstart**, så de kan inte
smygvägen återgå till klipparens standardvärden.

### Knivhastighet är en nivå, inte ett varvtal

Klipparen accepterar **fyra knivnivåer** — **Eco**, **Standard**, **Power** och **Turbo**. Sedan
v1.47.1 är de fyra knappar tvärs över panelen med den du är inställd på markerad, så du kan
se din knivhastighet utan att öppna någonting.

Toolkit visar bara namnen, med flit. Tidigare versioner erbjöd ett varvtal (3000–6000 rpm),
som klipparen kapade till sitt maxvärde — vilket innebar att kniven gick på **Turbo hela tiden**
oavsett vad du ställde in. Det är åtgärdat; om du ställde in ett varvtal i en gammal version migreras det till
motsvarande nivå.

(Det **uppmätta** varvtalet kniven faktiskt roterar med är en separat, verklig avläsning — den finns i
diagnostiken under **[Avancerade data](Advanced-Data-Tab-sv)**.)

### Knivhastighet per zon ✅

Du kan ställa in en knivnivå **per zon**, och den lagras på klipparen med zonens övriga
inställningar, redo för nästa klippning av den zonen.

---

## Kartinställningarna ✅ *(sparas in i kartan när inga zoner är markerade)*

Dessa skrivs in i själva kartan, på samma varsamma sätt som den officiella appen gör:

> **Klipparen måste vara inaktiv**, och **bara det du ändrat skrivs** (läs-slå ihop-skriv) — så
> att en sparning av en inställning inte av misstag kan nollställa de andra.

| Inställning | Alternativ |
|---|---|
| **Klippvinkel** | **Optimerad**, eller en fast vinkel 0–180° — även med korsklippning på (v2.12.0) |
| **Korsklippningsvinkel** | Korsningsvinkeln som Schackbräde använder, i förhållande till det första svepet |
| **Färg för korsklippning** | Färgen som kartan målar korsningssvepet med (v1.47) |
| **Färgopacitet** | Hur genomskinlig den färgen är (20–100%), så att du kan jämföra de två svepen (v1.47) |
| **Banavstånd** | **25 / 30 / 35 cm** (de värden klipparen accepterar) |
| **Klippordning** | **Mitten först**, **Kanten först**, eller **Endast mitten** |
| **Kantvarv** | Hur många kantvarv |
| **Kantriktning** | **Medurs**, **Moturs**, eller **Slumpmässigt** |
| **Kantvarv runt förbjudna zoner** | Varv runt förbjudna områden |
| **Hinderundvikning** | **Ingen**, **Endast beröring**, **Smart** eller **Smart (undvik ogräs under förflyttning)** |
| **Hinderdetektering vid kanten** | **Ingen**, **Endast beröring** eller **Smart** |
| **Exakt kantföljning** | På/av |
| **Inaktivera utkast utåt** | På/av |

**Var och en av dessa bekräftas på klipparen efter att den skrivits** — inklusive inställningar satta till
sitt ”avstängda” värde eller noll. Det spelar roll: de brukade tyst tappas bort på vägen till
klipparen, så att välja ”Kanten först” (eller stänga av något) verkade sparas men aldrig
tillämpades i verkligheten. Om en skrivning inte bekräftas säger Toolkit till i stället för att påstå att det lyckades.

---

## 🎨 Klippmönster ✅

| Mönster | Vad det gör |
|---|---|
| **Sicksack** | Den vanliga fram-och-tillbaka. |
| **Schackbräde (korsklippning)** | Korsklippning / schackmönster — två korsande omgångar, i din valda korsningsvinkel. |
| **Adaptiv sicksack** | Sicksack som anpassar sig efter zonens form. |

Schackmönstret skickas med exakt den kombination av inställningar klipparen behöver för att lägga
ut båda de korsande omgångarna korrekt — verifierat på en riktig maskin. Om Schackbräde aldrig verkade
fungera för dig förut är det därför.

### Se vad korsningssvepet täckte *(v1.47)*

En korsklippning klipper samma zon **två gånger, i två riktningar**. Båda brukade målas i samma
gröna, så det gick inte att avgöra om det andra svepet hade missat en rand.

Korsningssvepet målas nu i **sin egen färg** — orange som standard — ovanpå det första.
Överallt där det ännu inte nått fram visas det som klippt undertill, så en miss syns tydligt medan det
fortfarande är värt att göra något åt.

Både färgen och **Färgopacitet** (hur genomskinlig den är) ligger precis intill **Korsklippning**-kryssrutan, här och
i panelen för flera omgångar. Det är en och samma inställning: ändra den på ena stället och det andra följer med. Skruva
ned **Färgopacitet** för att se det första svepet genom det andra och jämföra dem.

Båda färgerna ligger kvar på kartan efter klippningen — genom en slutförd klippning, en avbruten, och en återgång
till laddstationen. När en ny klippning startar rensas färgen **bara för de zoner den klippningen faktiskt kommer att klippa**;
allt annat ligger kvar som du lämnade det. 🗑️-knappen rensar fortfarande allt för den klipparen.

> **Åtgärdat i v1.47.1:** i v1.47.0 kunde den här färgen dyka upp på en klippning som **inte** var en korsklippning —
> kartan målade grönt medan klipparen klippte, och färgade sedan om en del av det orange bakom maskinen. Den
> behandlade en vanlig omgångsgräns (från mitten till kantvarven, eller att gå vidare till nästa
> zon) som början på ett korsningssvep. Korsningsfärgen används nu bara där zonen faktiskt
> är inställd på korsklippning. Om du har orange från detta rensas det av sig självt när du uppdaterar — din
> täckning påverkas inte.

---

## ⧉ Klippning i flera omgångar (ikapp) 🧰

För högt eller förvuxet gräs — klipp samma zoner flera gånger i en och samma körning och ta ned gräset
gradvis i stället för att skalpera det. Fullständig beskrivning på sidan **[Översikt-fliken](Overview-Tab-sv)**.

**Varje omgång bär sina egna tre inställningar:**

| Per omgång | |
|---|---|
| **Klipphöjd** | hur lågt den omgången går |
| **Klipphastighet** | långsammare klipper bättre i tjockt gräs och är skonsammare mot knivmotorn |
| **Knivhastighet** | Eco / Standard / Power / Turbo för den omgången |
| **Banavstånd** | hur långt isär den omgången lägger sina linjer (25/30/35 cm) — kör bredare tidigt för att ta bort huvudmassan, tätare på finishen |

Så en körning i två omgångar kan krypa genom den första omgången på Turbo och 4", för att sedan avsluta snabbare och tystare
på 2". Dina vanliga inställningar återställs automatiskt när körningen tar slut.

**Zoner som är större än en laddning fungerar.** Om batteriet tar slut mitt i en omgång dockar klipparen,
laddar och slutför den omgången själv (dess beteende Ladda & återuppta) — körningen håller kvar
och nästa omgång skickas först när den nuvarande omgången verkligen tar slut. Översikten visar
”Flera omgångar · Omgång 1/2 pausad” medan den väntar. Om Ladda & återuppta är avstängt på klipparen
väntar körningen vid laddstationen tills du själv återupptar den oavslutade omgången.

**Stör ej-tiderna fungerar också** *(v2.13)*. Om de börjar mitt under en körning parkerar klipparen under dem med klippningen
oavslutad; Toolkit lämnar det uppdraget i fred, håller nästa omgång tills tiderna är slut, och om klipparen inte har
fortsatt av sig själv några minuter efter att de är slut skickar den ut klipparen igen för att avsluta. Händelseloggen säger när tiderna
började.

### Korsklippa en omgång

Ställ in det **i själva panelen för flera omgångar**, under Kant — kryssa i **Lägg till en korsklippning
(schackmönster)** och välj:

- **Endast sista omgången** — det vanliga valet. Vanliga omgångar tar ned gräset; finishomgången är
  korsklippt på din slutliga höjd.
- **Endast första omgången**
- **Varje omgång**

Korsningsvinkeln ställs in på samma ställe. Sedan v2.12.0 behåller ett korsklippningssvep den randvinkel du
valde (Optimerad eller din egen) — korsningsvinkeln är i förhållande till det första svepet, så som den officiella appen
3.0.10 gör. Ditt vanliga mönster återställs när körningen är klar.

**Klippvinkel** låter de icke-korsande omgångarna använda en fast vinkel även medan du
korsklipper, och **Klipp varje omgång i en annan vinkel** fördelar ut omgångarna *från* din vinkel (inte
från 0°). Den rutan är otillgänglig bara när det inte finns något att rotera från — en Optimerad vinkel utan
någon korsklippningsomgång.

## 🔄 Justera klippvinkelförskjutning — lägg aldrig samma ränder två gånger 🧰

Bredvid **Klippning i flera omgångar** på Karta-fliken finns **Justera klippvinkelförskjutning**. Slå på den så
**förskjuter klipparen sin klippvinkel en aning efter varje slutförd klippning**, så att den aldrig klipper i samma
riktning två gånger i rad — resultatet jämnas ut och hjulspår blir mindre troliga.

Den fungerar **per zon, precis som alla andra klippinställningar**: **markera zoner** på kartan för att ställa in
den för bara de zonerna, eller **markera ingenting** för att ställa in **standard för alla andra zoner**. En zon
som du har anpassat vinner alltid över standarden.

- **Vrid varje klippning med** — hur många grader varje klippning ska förskjutas (**1–179°**). Vinkeln slår runt vid 180°.
- En zon som är inställd på **Optimerad** roterar från den riktning klipparen skulle välja, så att även
  zoner med automatisk vinkel varierar.
- **Schackbräde**- och **Adaptiv sicksack**-zoner lämnas ifred — de mönstren väljer sin egen
  riktning.
- **Återställ vridning** återför varje berörd zon till dess ursprungliga vinkel; rotationen fortsätter sedan därifrån.

Den körs **i stället för** en ikapp-körning med flera omgångar, inte vid sidan av. **[Schemaläggaren](Calendar-and-Scheduling-sv)**
har samma idé för återkommande klippningar: **Vrid klippvinkeln varje körning** låter dig nu välja rotationen
per körning (1–179°) i stället för fasta 30°.

## Praktiska recept

**”Gräset växte mig över huvudet.”**
Flera omgångar, 3 omgångar, höjder som trappas ned (t.ex. hög → mellan → din vanliga höjd), kryssa i
*Klipp varje omgång i en annan vinkel*, Kant = *Endast sista omgången*.

**”Jag vill ha ränder som inte sliter in ett mönster i gräsmattan.”**
Slå på **Justera klippvinkelförskjutning** på Karta-fliken och välj hur många grader varje klippning ska förskjutas; eller använd för
schemalagda klippningar **[schemaläggarens](Calendar-and-Scheduling-sv)** **Vrid klippvinkeln varje körning**
med den rotation du vill ha.

**"En zon är risig och en är ett praktexemplar."**
Välj den risiga zonen → ställ in högre klipphöjd, Power-kniv, bredare avstånd → Spara → **Valda zoner**.
Välj den andra zonen → ställ in dina vanliga inställningar → Spara → **Valda zoner**. Båda zonerna klipps i samma körning, var och en med
sina egna inställningar.

**”Den skalperar nära kanten.”**
Prova att slå av **Exakt kantföljning** och färre kantvarv, och kontrollera klipphöjden i just den
zonen.

**”Schackmönstret syns inte.”**
**Klippmönster** = **Schackbräde (korsklippning)**, och sätt en **korsklippningsvinkel** som tydligt skiljer sig från
huvudklippvinkeln (45–90° isär läses bäst).


## Ett mönster du aldrig valt visas i förhandsvisningar?

Klipparen behåller sina inställningar tills något skriver om dem — så en korsklippning du ställde in för
länge sedan (i Toolkit eller den officiella appen) kan fortfarande vara LAGRAD på klipparen även om ingenting
i Toolkit väljer den. Sedan v1.51.1 visar förhandsvisningarna och mönsterrutan det lagrade
tillståndet ärligt. Så här rensar du det: avmarkera alla zoner, öppna Klippinställningar, välj **Sicksack**,
**Spara** — klipparen skrivs om och alla förhandsvisningar blir rena, permanent.
