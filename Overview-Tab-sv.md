🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt) · [🇨🇳 简体中文](Overview-Tab-zh) · [🇵🇱 Polski](Overview-Tab-pl) · [🇭🇷 Hrvatski](Overview-Tab-hr) · [🇸🇮 Slovenščina](Overview-Tab-sl) · [🇳🇴 Norsk bokmål](Overview-Tab-nb) · [🇲🇾 Bahasa Melayu](Overview-Tab-ms) · [🇮🇳 தமிழ்](Overview-Tab-ta)

# 📊 Fliken Översikt

Din huvudskärm: livestatus, kartan och de reglage som faktiskt flyttar klipparen.

> **Två markeringar som används i hela den här wikin**
> ✅ **Finns även i den officiella appen** — ändrar en riktig inställning på klipparen eller ditt konto, så
> den officiella Lymow-appen ser den också.
> 🧰 **Endast Toolkit** — den officiella appen kan inte göra detta. Det påverkar fortfarande din riktiga klippare, men
> bara medan Toolkit är igång.

## Ordna sidan 🧩 🧰 *(v2.9)*

**🔒 Layout**, längst till höger i flikraden, låser upp Översikt (och, på sin egen flik, Fjärrstyrning) så att du kan
ordna sidan. Varje sidladdning börjar låst, så att inget flyttas av misstag, och när du lämnar sidan låses den igen.

- Dra en sektion i dess handtag **⠿**. Markören visar var den hamnar:
  - en **blå linje tvärs över raden** — *Ny rad*: den får en egen rad där;
  - en **orange linje på en sektion** — *Samma kolumn*: den staplas i den sektionens kolumn, ovanför eller under den;
  - en **orange kontur** med en linje på ena sidan — *Bredvid*: en ny kolumn intill den, på den sidan (upp till tre
    kolumner i en rad).
- Dra **kanten mellan två kolumner** för att ställa in deras bredd, och en sektions **nederkant** för att ställa in dess höjd
  (dubbelklicka på den kanten för att ångra).
- **Statusfältets objekt** *(v2.9.2)*: när layouten är upplåst visar kartans statusfält varje objekt som en etikett — tryck på en för att
  visa (✓) eller dölja (+) den: GPS / RTK, Batteri, WiFi, 4G, Status, Klippförlopp, Position, Senaste avslutade klippning. Fjärrstyrning
  har ett eget val för sina kameravyer; en telefon och en dator har var sitt.
- Layouten sparas i Toolkit, så att varje webbläsare visar samma sida. En telefon visar en kolumn, i samma
  ordning; i liggande läge använder den hela bredden.
- **Återställ layout** (visas medan sidan är upplåst) ställer tillbaka sidan som den var från början.

**På en telefon** *(v2.9.2)*, stående eller liggande, finns sidhuvudet och flikarna i menyn **☰** i det övre högra
hörnet — klipparväljaren och dess anslutning, flikarna, 🔒 Layout, hjälp- och kontoknapparna samt det här nätverkets
länk — så att sidan börjar högst upp.

## Statusfältet 🧰

Ett kompakt fält längst upp, som också läggs över helskärmskameran och kartan:

- **RTK-precisionsnål** — grön = Fast (centimeterprecision), orange = Flytande (ungefärlig), röd = ingen fix — med det aktuella värdet, t.ex. ±0,02 m. Färgen är Toolkits utslag från två avläsningar, klipparens positioneringsflagga och RTK-mottagarens egen färska status; när de inte stämmer överens säger nålens hovertext vilken som avgjorde.
- **Batteri**-mätare och procent.
- **Status**-ord — Klipper, Pausad, Återgår till laddstationen, Laddar, Fel och så vidare.
- **WiFi**- och **4G**-ikoner — vilken länk klipparen faktiskt använder.

- **Förlopp i %** för den pågående klippningen.
- **📡 länkhastighet** — bitar per sekund i realtid på RTK-radiolänken.

## Instrumentpanel 🧰

Korten **ovanför kartan** visar samma saker i sin helhet: **Batteri**, **Status**, **GPS / RTK**,
**WiFi / 4G** (WiFi-raden först, 4G under den), **Position**, **Klippförlopp** och **Senaste avslutade
klippning**. Tre knappar sitter bredvid rubriken Instrumentpanel: den runda 💡 **belysningsknappen** — samma som på
kameran (tänd = på, mörk = av, streckad = klipparen har inte rapporterat sin belysning ännu); tryck på den för att
tända eller släcka, och se **[Fliken Fjärrstyrning](Remote-Tab-sv)** för hur Toolkit bekräftar det med klipparen —
📷 **kameran**, som öppnar den här klipparens egen livekamera i ett popup-fönster (även i flottläge: bara den här klipparen, aldrig
rutnätet), och 🎯 **centrera**, som flyttar kartan till den här klipparen. I flottläge har varje rad sina egna tre.

- **▾ / ▸ fäller ut eller ihop** instrumentpanelen. Utfälld visar alla kort; ihopfälld visar bara de
  kort du har behållit, som en kompakt remsa med ett antal — eller bara titelraden när inga är behållna.
- **Tryck på ett kort för att behålla det.** I utfällt läge behåller ett tryck kortet för den ihopfällda vyn och ger det
  en grön kontur; tryck igen för att släppa det. Inga kryssrutor. Batteri, Status och GPS / RTK är behållna från
  början; släpper du alla kommer inget tillbaka av sig självt.
- **Vad som sparas var.** Öppen eller stängd är ett visningsval, så det sparas på den här enheten —
  öppen på en dator, ihopfälld på en telefon tills du bestämmer något annat. De behållna korten sparas för
  den klipparen på servern, så varje webbläsare och telefon visar samma remsa.
- **I flottläge** är instrumentpanelen ett träd: en rad per klippare, var och en med egen ▾ / ▸, konturfärg,
  💡 belysning och kort. Knappen Instrumentpanel fäller ihop hela trädet till en enda rad (hur många
  klippare); en rads knapp fäller ihop den klipparen till dess behållna kort.
- **Korten fyller bredden** *(v2.9)*, och ett kort med mer att visa får mer utrymme.
- **Minimal** *(v2.9)*, omkopplaren i instrumentpanelens rubrik, visar bara varje korts titel och värde, på en rad där de får plats; ett korts
  detaljer finns i dess verktygstips. Telefoner börjar i Minimal, och en telefon och en dator behåller var sitt val.

Om anslutningen till Lymows moln inte mår bra säger rubriken det rakt ut —
”reconnecting…” eller ”another app is using this account” när något annat har tagit den
enda anslutning ditt konto får ha (se **[Felsökning](Troubleshooting-sv)**).

## Kartan 🧰

Dina riktiga RTK-zoner, ritade över satellit- eller kartbilder.

- **Satellit** och **Vägkarta** slås på och av oberoende av varandra. Stäng av **båda** för att dölja
  bakgrunden helt och bara visa dina zoner — helt offline, och mycket renare på en långsam
  anslutning. Samma val gäller minikartan i kameravyerna.
- **🔓 Lås upp bilder** / **🔒 Lås bilder** — satellitfoton ligger oftast någon meter fel. Lås upp,
  **dra fotot** tills det stämmer med dina riktiga zoner, och lås det igen. **Dina zoner
  flyttas aldrig — bara bakgrundsbilden**. Justeringen är **en enda inställning per plats och
  bildleverantör**: alla klippare på den tomten, varje webbläsare, kamerornas minikartor och telefonlänken använder
  samma (en klippare utan plats delar en justering för hela kontot). Med
  **två eller fler RTK-baser** får varje bas sin egen justering *(v2.8.0)* — se
  **[Flera RTK-baser](RTK-and-Link-Heat-Maps-sv)**; etiketten bredvid låset talar då om vilken bas den är
  justerad för.
- Klipparen, laddstationen och RTK-basen ritas i **verklig storlek** (klipparen är 56 cm
  bred) och behåller rätt storlek när du zoomar. Klipparen glider mjukt mellan GPS-uppdateringarna
  i stället för att hoppa.
- **📷 Kameraikon** (uppe till höger) öppnar livevyn utan att lämna kartan. Kameran är inte längre bara för visning: **Starta klippning / Pausa / Återuppta**, **Docka** (som blir **⚠ Kvittera fel** vid ett fel) och **Avbryt uppdrag** sitter direkt på bilden, så att du kan agera på det du ser — kvittera ett fel, docka, avbryta — utan att stänga kameran. En banner talar om för dig om klipparen har stannat på ett fel. En **Håll kameran på**-brytare (i popup-fönstret och dess helskärm) håller livevyn igång när du klickar in i ett annat fönster eller minimerar, i stället för att stanna för att spara data — den påverkar bara den här kameran, aldrig fjärrstyrning, och på 4G fortsätter den använda mobildata medan fönstret är dolt.
- **🎯 Centrera på klipparen** (strax under kameraikonen) hoppar med kartan till klipparen och zoomar in
  på den — för när du har panorerat iväg för att titta på hela tomten, eller är inzoomad i en zon
  och inte hittar maskinen. I flottläge, med flera klippare på samma karta, öppnar den en väljare så att du väljer vilken klippare som ska centreras; en klippare som ännu inte har rapporterat någon live-position visas men är nedtonad. Den flyttar bara kartan: klipparen rörs inte, och dina lager och
  bildjusteringen ligger kvar som de var. Den zoomar bara **in**, så trycker du på den när du redan är
  nära centreras vyn utan att du rycks ut igen, och den fortsätter inte följa efteråt.

### Kartinställningarna fälls ihop

Alla kartreglage sitter i en enda behållare **Kartinställningar** ovanför kartan — bakgrund och
bilder (Satellit, Vägkarta, leverantör, bildlås, extra kartor, ladda om) och överläggen
(Klippt, Precisionsvärme, Länkvärme, Fräschhet, Felmarkering). Den fälls ihop till sin titelrad med ▸
bredvid namnet. Att fälla ihop döljer reglagen, inte målningen: ett överlägg du slog på ligger kvar på
kartan. *(v2.9.2)* Om den är öppen eller stängd sparas gemensamt för alla telefoner och för alla datorer, så att alla dina telefoner visar samma; stängd på en
telefon från början. I helskärmsläge fyller kartan skärmen och de här reglagen sitter under statusfältet.

### Kartlager

### Klipparväljaren

Rullgardinsmenyn längst upp väljer vilken klippare Toolkit styr — alla flikar följer den. Ordet
efter namnet är den klipparens nåbarhet. Sedan **v1.48.2** kontrolleras den om medan du använder
Toolkit, och medan du är ansluten kommer den från data som faktiskt anländer från den klipparen; innan
dess lästes den en gång vid start och aldrig mer, så en klippare som råkade sova i det ögonblicket kunde
visa **(offline)** så länge Toolkit kördes, med sina livedata på skärmen. Om tillståndet inte
kan bekräftas visas namnet ensamt i stället för ett ord som ingen kan gå i god för.

En rad med reglage styr vad som ritas ovanpå. Vart och ett kommer ihåg om du lämnade det på.

| Lager | Vad det visar |
|---|---|
| **Klippt** | Den yta som faktiskt klippts, så som klipparen själv rapporterar den — missade fläckar inräknade |
| **🛰 Precisionsvärme** | Hur bra GPS-/RTK-fixen är över hela tomten |
| **📡 Länkvärme** | Hur frisk radiolänken RTK-bas ↔ klippare är på varje ställe |
| **Fräschhet** | Varje zon färgad efter hur länge sedan den senast klipptes helt |
| **📍 Felmarkering** | Släpper en markör där en klippare stötte på en felkod du valt — i hela flottan |

**Precisionsvärme** och **Länkvärme** har en egen sida:
**[RTK- och länkvärmekartor](RTK-and-Link-Heat-Maps-sv)**. **Fräschhet** beskrivs i
**[Kalender och schemaläggning](Calendar-and-Scheduling-sv)**.

### Lagret Klippt i detalj

Det här är lagret som visar dig **missade remsor och överlapp**.

- Det målar **den mark klipparen rapporterar att den har klippt** — ingen gissning, och inte ett tunt
  spår av samplade punkter. Det använder klipparens egen redovisning av den klippta ytan, samma sak som Lymow-
  appen ritar, och det inkluderar de **oklippta fläckarna som blivit kvar inne i en zon**, som lyser igenom
  så att du ser exakt vad som missades.
- Det **hänger med medan klippningen fortfarande pågår**, så du kan se gräsmattan fyllas i i stället för att
  vänta på att klippningen ska ta slut.
- Bara där klipparen verkligen klipper (inne i dina zoner), **blått** där den kör genom en
  passage, och **aldrig** inne i förbjudna zoner eller över öppen mark.
- **Målningen visar bara det din klippare rapporterat att den klippt.** Fram till v1.48.1 fylldes en zon
  helt i samma ögonblick som klipparen sa att den var klar med den — vilket täckte mark klipparen aldrig nådde:
  runt hinder, remsor den hoppade över, hörn den inte kom in i. Sedan **v1.48.2** är den
  helzonsfyllningen borta, så en färdig zon kan visa riktiga luckor. Det är avsiktligt: en lucka på
  kartan är en lucka på gräsmattan. Det gäller vanliga klippningar och korsklippningar lika.
- Det visar den **pågående klippsessionen** och överlever pauser och laddningar mitt i klippningen.
- **Sedan v1.47 rensar en ny klippning målningen bara för de zoner som klippningen faktiskt kommer att klippa** —
  oavsett om den startades från Toolkit, den officiella appen eller ett schema. Klipp framsidan så
  förblir baksidan exakt som du lämnade den. Före v1.47 rensade varje klippning hela kartan för den klipparen.
- **En korsklippnings tvärsvep målas i en egen färg** (orange som standard), ovanpå det
  första svepet, så att en remsa den ännu inte nått fortfarande visas som klippt under och sticker ut.
  Färgen och dess genomskinlighet ställs in bredvid kryssrutan **Korsklippning** — se
  [Klippinställningar](Cutting-Settings-Explained-sv). Båda färgerna ligger kvar på kartan efter klippningen,
  även efter ett avbrott och en återgång till laddstationen.
- **Färgrutan** bredvid reglaget är den lilla rutan som visar din valda målningsfärg;
  klicka på den för att byta. Ditt val sparas mellan webbläsare.
- **🗑️-knappen** raderar målningen för hand. Den raderingen är **permanent** — den dyker inte
  upp igen senare och överlever omstarter — tills du klipper igen.
- Att slå **av** reglaget **döljer bara** målningen. Inspelningen fortsätter i bakgrunden.
- Sparas **per klippare** och överlever panorering, zoomning, återanslutningar, omstarter av programmet och byte
  av klippare.

**Klippningar som startats från den officiella Lymow-appen.** När en klippning startas från den officiella appen — eller av ett
schema som lagts in där — berättar klipparen aldrig för Toolkit vilka zoner klippningen kommer att täcka; den
rapporterar bara zoner allteftersom den blir klar med dem. Klippningar som startats från Toolkit påverkas inte. I praktiken: om en
app-startad klippning avbryts halvvägs kan Toolkit inte avgöra vilken zon den ofullständiga målningen hör
till, så den rensas när nästa klippning startar i stället för att behållas. Zoner som blir klara registreras
korrekt i båda fallen.

### Felmarkering i detalj 🧰

Reglaget **📍 Felmarkering** släpper en färgad, tryckbar **markör på kartan exakt där en klippare stötte på ett fel** — så att du kan gå rakt till problemstället på din gräsmatta i stället för att gissa var ett fel inträffade.

- Öppna dess **⚙️** och välj de **fel- eller varningskoder** du bryr dig om (till exempel *E#44 — Stötfångare fastnat*). Listan är samma felkatalog som klipparen rapporterar, så den avviker aldrig. Tryck på **＋** för att lägga till en kod, **✕** för att ta bort en, och sedan **Spara**.
- Koderna och markörfärgen är **globala — de gäller varje klippare**. Detta är Flottläge: varje klippares fel visas **live** på den enda delade kartan, och varje markör är **märkt med den klippare** som utlöste det (håll muspekaren över en markör, eller tryck på den, för att se vilken), så att överlappande markörer aldrig är tvetydiga.
- Varje fel markeras **där klipparen befann sig** när det inträffade — samma position som dess kartikon *(v2.9)*. När
  det ögonblicket saknade position använder markören klipparens **senast kända position** och markeras som **ungefärlig**
  (en streckad kontur och ett `~` på etiketten). Den hittar aldrig på en position.
- **Varje förekomst markeras** *(v2.9)*. Samma kod på samma ställe samlas i en markör (**E16 ×3**, varje tillfälle i dess
  popup); ett annat ställe får en egen markör.
- Fel markeras från det ögonblick du **slår på lagret**; det sker ingen retroaktiv markering av äldre fel. Markörerna
  **ligger kvar genom omladdningar och omstarter**, även för klippare som inte är anslutna.
- I flottläge med två eller fler RTK-baser flyttar markörerna med sin klippares zoner. En karta utan GPS-position säger varför
  den inte kan markera, och ett felflöde som misslyckas säger det.
- En **markörfärg** för alla fel, inställd i ⚙️ som de andra kartfärgerna, och sparad mellan webbläsare. Tryck på en markör för klipparen, koden, tiden och den exakta positionen.

### Kartan kommer ihåg var du var *(v1.47)*

Din panorering och zoom sparas **per klippare**, så när du öppnar Toolkit hamnar du där du var
i stället för att kastas ut till hela tomten. **🔄️-knappen**, direkt under helskärms-
knappen, återställer vyn till hela tomten igen.

### Förhandsvisning av klippvinkel ✔️

När du väljer flera zoner samtidigt ritar förhandsvisningarna av klippvinkel och korsklippning **varje
zons egen vinkel** i stället för att tvinga på alla en gemensam vinkel — så en förhandsvisning av schackmönster
över flera zoner blir faktiskt korrekt.

### Välja zoner att klippa ✅

Tryck på zoner på kartan för att välja dem.

- **Inga konstgjorda begränsningar.** Toolkit låter dig välja och klippa **vilken** zon som helst — inklusive zoner
  över mer än en karta, och zoner du just slagit ihop i den officiella appen som ännu inte har något
  namn. Den gråar inte ut eller spärrar zoner som ”onåbara”. En zon går att klippa så länge
  **klipparen** har den aktiverad, vilket är samma regel som den officiella appen använder. Om klipparen
  verkligen inte kan ta sig någonstans rapporterar *den* ”Zon ej nåbar” — det avgörandet tillhör
  Lymows firmware, inte Toolkit.
- **Byt namn på en zon — utan Bluetooth.** Välj en zon och tryck på **Byt namn på zon**. Det nya namnet
  går till klipparen via molnet (samma kanal som den officiella appen använder), och Toolkit
  **läser tillbaka kartan** för att bekräfta att det slog igenom innan den säger klart. Praktiskt för att namnge en nyss
  ihopslagen zon. Namnbytet syns i den officiella appen också.

Mer: **[Kartor, zoner och säkerhetskopior](Maps-Zones-and-Backups-sv)**.

## Det flytande knappfältet 🧰 — det här flyttar den riktiga klipparen

Tre stora knappar fästa längst ned på skärmen, så att de ligger kvar medan du bläddrar:

- **Starta klippning / Pausa / Återuppta** — en knapp som följer klipparens tillstånd. Om en klippning **bröts
  halvvägs** — den åkte tillbaka för att ladda, eller dess egen återgång-vid-fel tog den hem — står det
  **Återuppta**, inte Starta klippning, eftersom uppdraget inte är klart. (Starta klippning där skulle påbörja en
  helt ny klippning och kasta bort resten av klippningen.) Medan klipparen **kör mot laddstationen**
  är det enda valet **Pausa**.
- **🏠 Docka** — skickar hem den, med valet *Docka — ladda & återuppta* eller *Docka och avbryt — åk hem, ge upp*. Den
  blir automatiskt **⚠ Kvittera fel** när klipparen har ett fel, så att du kan kvittera det
  från samma ställe.
- **Avbryt uppdrag** — stoppar klippningen där den är, utan att docka. Den finns kvar för en
  oavslutad klippning som står på laddstationen, så att du kan kasta den i stället för att återuppta den.

En oavslutad klippning visas också som **Klippning pausad** med hur långt den kom, i stället för den förra klippningens
resultat.

**Aviseringarna på den här sidan gäller bara fel** — fel och varningar från klipparen, och Toolkits
försök att kvittera dem och återuppta. Rutinhändelser (klippning startad, dockad, inställningar skrivna) går
till **[Händelseloggen](Advanced-Data-Tab-sv)** utan att störa dig.

Varje åtgärd som betyder något (Starta, Avbryt, Docka) ber först om en snabb bekräftelse, och
bekräftelserna visas **mitt på skärmen** så att de inte kan gömma sig bakom något.

## Klipparinställningar — bredvid kartan ✂️

De fyra inställningar varje klippning klipps med ligger i en egen kolumn **till höger om kartan** på en
bred skärm (under den på en telefon): **Klipphöjd**, **Knivhastighet** (Eco / Standard / Power / Turbo
som fyra knappar), **Klipphastighet** och **Banavstånd**. **Spara** frågar **Valda zoner** eller **Alla zoner**
när zoner är markerade; utan något markerat sparar den till alla zoner *(v2.10.3)*. Den läser tillbaka värdena från
klipparen innan den säger att de tog. Medan **Tabell**-vyn i Klippinställningar visas *(v2.14.5)* är den här kolumnen
dold — dess fyra inställningar är tabellens första kolumner — och kartan och tabellen tar hela bredden; under
en klippning stannar bara **Bara den här klippningen** kvar. Den kommer tillbaka när du byter till Formulär eller stänger panelen.

### Bara den här klippningen *(v2.13.1)* ✅

Medan en klippning pågår sitter en panel **Bara den här klippningen** överst i Klipparinställningar: **Klipphöjd**, **Knivhastighet**
och **Klipphastighet** för den klippning som körs — varje zon i den — utan att röra dina sparade zoninställningar. Det är
den officiella appens inställningar för ”pågående uppdrag”. Tryck på **Tillämpa på den här klippningen**: om klipparen klipper
**pausar Toolkit den, gör ändringen och återupptar**; om den redan är pausad tillämpas ändringen och den **förblir pausad** tills
du återupptar när du är redo. Panelen säger om klipparen **godtog eller nekade** ändringen — klipparen bestämmer,
Toolkit säger aldrig bara ”skickat”. En klippare som stannat på ett fel måste kvitteras först.

## Klippinställningar ✂️

Rutan **Klippning & schemaläggning** — under kartan på en bred skärm, efter Klipparinställningar på en telefon —
innehåller knappen **Klippparametrar**, **Schemalägg en klippning**, **Flera omgångar (ikappklippning)** och **Justera klippvinkelförskjutning**.
Klippparametrar öppnar allt annat om *hur* den klipper, i fyra grupper som viks ut eller ihop med ▸ bredvid
namnen — **Klippmönster** (mönster, vinkel, klippordning, live-förhandsvisning av ränderna), **Hinder**, **Kant** (kantvarv och riktning) och
**Passageinställningar**. Varje grupp kommer ihåg om du lämnade den öppen, på den här enheten. En
**Spara**-knapp behåller det du ändrade, och klipparen använder det från din nästa klippning.

**Formulär eller Tabell** *(v2.13)*: knappen högst upp i Klippinställningar. **Formulär** är panelen som beskrivs ovan.
**Tabell** visar varje zon som en rad och varje klippinställning som en kolumn, med en rad **Alla zoner** överst, så att
du kan jämföra zoner och ändra flera på en gång — tryck på Spara så går varje ändrad cell till sin zon, en ändring på
raden Alla zoner till alla zoner. En zons eget värde markeras grönt, en osparad cell orange (en siffra bredvid
knappen säger hur många), och korsklippningsvinkeln visas bara på en Schackbräde-rad. Tryck på en kolumns namn (på en telefon, en
inställnings namn) för att **sortera** zonerna efter den, och tryck igen för att vända ordningen *(v2.14.5)*; eller dra en zon i dess **⇅**-handtag för att
lägga den där du vill. Ordningen kommer ihåg för alla webbläsare och telefoner och ändrar inte ordningen klipparen
klipper i. Håll muspekaren över eller tryck på en zons namn för att se **dess klipplinjer** i den vinkel tabellen visar; medan du ändrar dess Randvinkel,
Mönster eller Korsklippningsvinkel ligger bilden bredvid rutan och följer det du skriver — på en telefon, ovanför
tangentbordet *(v2.14.5)*. På en telefon vänds rutnätet på sidan med inställningsnamnen fastnålade; i Flottläge får varje
klippare en egen tabell. Valet kommer ihåg.

Det finns en regel som avgör om en inställning sparas till specifika zoner eller till allt, och
den är värd att förstå innan du ändrar något:

👉 **[Klippinställningar förklarade](Cutting-Settings-Explained-sv)**

## Klippning i flera omgångar (ikappklippning) ⧉ 🧰

För högt eller förvuxet gräs: klipp de valda zonerna **flera gånger i en och samma körning**, varje omgång med
sin **egen klipphöjd**, så att du tar ned gräset gradvis i stället för att skalpera det.

- Slå på **⧉ Flera omgångar (ikappklippning)** under kartreglagen.
- Dra **Antal omgångar** (1–9) — lika många klipphöjdsstaplar dyker upp, en per omgång.
- Bocka eventuellt i **Klipp varje omgång i en annan vinkel** för ett snyggare korsmönster.
- **Kant (yttre)** styr när kanten klipps: **Varje omgång (rekommenderas)** (standard),
  **Endast första omgången** eller **Endast sista omgången**.
- Varje omgång kan också ha sitt eget **banavstånd**, sin egen **klipphastighet**, **knivhastighet** och
  sitt eget **mönster** — inte bara höjd. Varje omgång ställs in på klipparen och bekräftas innan den börjar
  klippa, och om en omgång inte kan ställas in **stoppar körningen och talar om vilken inställning som misslyckades**
  i stället för att klippa den med den förra omgångens inställningar.
- Tryck på **Starta klippning**. Den körs **på din dator** — du kan stänga sidan. Förlopps-
  kortet visar **Omgång X/N** och den totala procenten.
- **Den kör inte hem mellan omgångarna.** Klipparen återgår normalt till laddstationen så fort en klippning
  är klar; mellan omgångarna klipper den resan ingenting, så Toolkit tar upp nästa omgång där
  klipparen står. Om batteriet verkligen är lågt får den åka och ladda som vanligt.
- Din sparade klipphöjd och vinkel **återställs automatiskt** när körningen är klar eller
  avbryts.
- **Stör ej-tiderna** *(v2.13)*: om de börjar mitt under en körning lämnas klipparens eget uppdrag i fred (klipparen parkerar
  under tiderna), nästa omgång väntar tills de är slut, och om klipparen inte har fortsatt av sig själv några minuter
  efter att de är slut skickar Toolkit ut den igen för att avsluta. Händelseloggen säger när tiderna började.

## Använd flera kartor 🧩 🧰

Lägg en annan sparad kartas zoner över den aktuella, tryck på zoner från **båda** kartorna i den
ordning du vill, och klipp dem alla i en körning. Båda kartorna måste använda samma laddstation och RTK-bas så
att de stämmer överens. Den officiella appen kan inte alls klippa över flera kartor.
Se **[Kartor, zoner och säkerhetskopior](Maps-Zones-and-Backups-sv)**.

## Säkerhet med flera klippare 🔒 🧰

Om du har mer än en klippare hålls varje klippares karta isolerad. När du byter klippare visas
**”Läser in den här klipparens aktuella karta…”** tills den klipparens egen livekarta har kommit fram, så att ett
kommando aldrig kan skickas mot en annan klippares karta — vilket skulle kunna få en robot att tappa sin
position.

## Slutförande, historik och aviseringar 🧰

- **Korrekt slutförande.** När en klippning avslutas läser Toolkit klipparens **egen slutrapport
  för uppdraget** — så du får den exakta slutförandeprocenten och om den blev **Slutförd** eller
  **Avbruten**, inte en uppskattning. Varje avslutad klippning (procent, yta, körtid) sparas i
  din historik.
- **Aviseringar** i samma stund som klipparen börjar klippa, pausar, återupptar, åker tillbaka till
  laddstationen eller börjar ladda — plus klipparens egna larm, som regn upptäckt → återgår till
  laddstationen, laddningsproblem och ny firmware tillgänglig.

## Livediagnostik 🧰

Under kartan: **motor- och knivstatus** (överhettning, stopp/motstånd, överström, fastkörd,
lyft/lutning) på vanlig svenska, plus avläsningar för **RTK/GPS** och **nätverk/mobildata**. Hela uppsättningen
finns i **[Avancerade data](Advanced-Data-Tab-sv)**.
