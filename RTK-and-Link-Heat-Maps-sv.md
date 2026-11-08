🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt) · [🇨🇳 简体中文](RTK-and-Link-Heat-Maps-zh) · [🇵🇱 Polski](RTK-and-Link-Heat-Maps-pl) · [🇭🇷 Hrvatski](RTK-and-Link-Heat-Maps-hr) · [🇸🇮 Slovenščina](RTK-and-Link-Heat-Maps-sl) · [🇳🇴 Norsk bokmål](RTK-and-Link-Heat-Maps-nb) · [🇲🇾 Bahasa Melayu](RTK-and-Link-Heat-Maps-ms) · [🇮🇳 தமிழ்](RTK-and-Link-Heat-Maps-ta)

# RTK- och länkvärmekartor

Två oberoende värmelager på kartan, vart och ett med sina egna ⚙️-inställningar. Visa det ena, båda eller
inget. De finns 🧰 bara i Toolkit, de byggs upp av **varje klippning du gör**, och de ger **ingen
extra molnanvändning** — datan flödar redan.

De svarar på två olika frågor, och att veta vilken som är vilken sparar en hel del gissande.

## 🛰 Flera RTK-baser *(v2.7.1)* 🧰

Om du kör **fler än en RTK-basstation** — en andra för en avlägsen del av tomten, eller en bas som
du flyttar mellan platser — mättes varje sparad karta in mot **en viss bas**. Klipparen
registrerar inte vilken, så en återställning av en karta kan lämna klipparen bunden till fel bas:
den skulle då klippa **förskjutet med avståndet mellan de två baserna**, ge ett fel om att basen
inte stämmer, och måla värmekartorna på fel plats.

**Inställningar → Multiple RTK** löser det:

- Den listar dina **baser**. Den som klipparen rapporterar finns redan där — ge den ett **namn**
  du känner igen (serienummerfälten är tillräckligt breda att läsa). Lägg till de övriga med
  serienummer och namn.
- Den låter dig **tilldela varje sparad karta en bas**. Varje karta du **säkerhetskopierar från
  Toolkit** stämplas med den bas den skapades på, så den fylls i av sig själv; äldre kartor ställer
  du in en gång för hand.
- Vid en **återställning**, och vid **varje byte i en körning med flera kartor**, **binder Toolkit
  kartans bas innan klipparen börjar klippa**, så att dess position och båda värmekartorna hamnar
  rätt.
- Basen byts bara **med klipparen på laddstationen** *(v2.8.0)*: en återställning när klipparen inte står på laddstationen
  nekas med ett meddelande, och en körning med flera kartor skickar först hem klipparen — att byta bas ute på gräsmattan
  kan placera den utanför sin karta.
- **Satellitbilder per bas** *(v2.8.0)*. Varje bas lägger dina kartor på satellitfotot lite
  olika, så varje bas får sin **egen bildjustering för varje bildleverantör**. Varje basrad
  visar om den är justerad för leverantören på skärmen, och **Rikta in bilder** säkerhetskopierar klipparens aktuella
  karta, läser in en av den basens kartor (klipparen på laddstationen) och öppnar kartan olåst med en banner: dra
  fotot på plats och tryck på **🔒 Lås bilder**. Sedan erbjuder den nästa bas, eller att lägga tillbaka din vanliga
  karta. Byter du bas byts justeringen av sig själv — även i flottläge, där bilden följer den
  valda klipparens bas och alla andra klippares konturer flyttas så att de stämmer. En bas du inte har justerat
  använder platsens justering; den du hade före v2.8.0 behålls för den bas klipparen var på.
- Den här sidan visar **hela serienumret** för varje bas; händelseloggen visar bara de sista 4 tecknen.
- En karta **utan tilldelad bas** behåller den bas klipparen är på nu — inget ändras för en tomt
  med bara en bas, där du aldrig behöver den här sidan alls.

Det här handlar bara om *vilken* bas klipparen lyssnar på. Var den basen *går att nå* är
**Länkvärme**-kartan nedan.

## Först: de två saker som kan gå fel

Din klippare positionerar sig med **RTK-GPS**: den tar emot satellitsignaler *och* en korrektionsström
från din **RTK-basstation**, som skickas över en **LoRa-radiolänk**. Båda måste fungera.

| Lager | Frågan det svarar på | Vanlig orsak till en dålig fläck |
|---|---|---|
| 🛰 **Precisionsvärme** | *Ser klipparen himlen tillräckligt bra här?* | Träd, byggnader, staket, signal som studsar mot väggar |
| 📡 **Länkvärme** | *Hör klipparen fortfarande basstationen här?* | Avstånd, terräng, en vägg eller sluttning mellan bas och klippare |

**En klippare som kör utanför gränsen har oftast ett länkproblem, inte ett precisionsproblem.** När
radiolänken bryts slutar korrektionerna komma fram och positionen driver iväg.

## 🛰 Precisionsvärme

Ett färgat rutnät som visar hur bra **satellitpositionens (RTK) fix** är över hela din tomt —
skarp / försämrad / dålig.

Använd den för att:

- **Placera din RTK-bas.** Flytta den, klipp, jämför. Det är det snabbaste sättet att hitta en verkligt
  bättre plats i stället för att gissa.
- **Hitta problemhörn** — den där rabatten under träden där den alltid blir ryckig.
- **Avgöra var du ska lätta på eller strama åt gränserna** (nedan).

## 📡 Länkvärme

Hur frisk **radiolänken bas ↔ klippare** är på varje plats. Det är den här som hittar
**döda kommunikationszoner** och de verkliga **räckvidds- och terränggränserna** för din installation.

Om ett avlägset hörn konsekvent är rött här hjälper ingen GPS-finjustering i världen — klipparen hör inte
sin bas där. Flytta basen högre upp eller mer centralt, eller acceptera att det hörnet behöver en annan
lösning.

## Så läser du dem

**Spara i (dagar)** *(v2.9.2, Karta ⚙️)*: kartorna Länkvärme och Precisionsvärme behåller var och en sina senaste 1–365 dagar (30 om du inte
ändrar det); äldre mätvärden tas bort varje timme.

- Båda väger **nyare klippningar tyngre**, så en **ihållande** död zon syns tydligt
  medan en enstaka störning bleknar bort. Det är med flit — det hindrar en dålig eftermiddag från att
  fläcka kartan för alltid.
- **Håll muspekaren var som helst** för att läsa av de exakta värdena för den platsen.
- **Välj dina egna färger** för varje band från en palett — ingen hexkod behövs.
- De målar bara **där klipparen faktiskt har kört**. Tomma ytor betyder ingen data ännu, inte
  bra data.

## 📡 Automatisk avbrottslogg 🧰

Om din klippare **slumpmässigt tappar RTK-länken och går offline** — och sedan kommer tillbaka några minuter senare,
ibland efter att ha kört utanför gränsen — fångar den här upp det åt dig.

Toolkit registrerar **varje avbrott och återhämtning på egen hand**, med:

- en **tidsstämpel**
- **platsen** där det hände
- **länkvärdena** vid tillfället

Så ett sällsynt, slumpmässigt bortfall fångas **utan att du sitter och tittar på en diagnostik-
skärm och väntar på det**. Läs det i **Länkvärme ⚙️**.

Det här är det enskilt mest användbara att bifoga när du rapporterar ett problem med att "min klippare
går hela tiden offline".

## 🛰 Precisionsgränser för RTK per zon 🧰

Du kan ställa in **hur exakt GPS-fixen måste vara innan Toolkit pausar klipparen** — och ställa in den
**separat för varje zon eller passage**.

Varför det spelar roll: en enda global tröskel tvingar fram ett omöjligt val om din tomt är blandad.
Striktnog för remsan intill vägen betyder att klipparen stannar hela tiden på det öppna fältet;
löst nog för fältet betyder inget verkligt skydd där det räknas.

Så:

- **Lösare** i vidöppna områden där ett ögonblick av drift är ofarligt.
- **Striktare** nära en väg, en avsats, en damm eller en rabatt.
- Där zoner **överlappar** gäller den **striktaste** gränsen.
- Det finns en **radie runt laddstationen där kontrollen hoppas över**, eftersom fixen normalt är
  dålig precis vid laddstationen — utan den frizonen skulle vakten hindra klipparen från att någonsin
  åka ut.

**Så ställer du in en:** markera zonerna eller passagerna på kartan **först**, öppna sedan ⚙️, ställ in
värdet och tryck på **Spara gräns för valda**. Sparade poster visar en 📍-symbol när du för muspekaren över dem på
kartan. **Rensa åsidosättning för valda** sätter tillbaka dem på den globala gränsen. Utan något markerat
är värdet du ställer in *det* globala gränsvärdet.

### Ställa in siffrorna

Gränsen och laddstationsradien använder **▼ ▲-knappar med en ruta du kan skriva i**, inte ett skjutreglage. Håll
en knapp nedtryckt för att flytta snabbt; stegstorleken blir finare ju mindre talet är, så 0,05 m är lika lätt att
pricka in som 87 m — vilket ett skjutreglage som spänner över hela intervallet aldrig kunde, särskilt med en tumme.

**Gränsen går upp till 100 m; laddstationsradien går upp till 15 m.** En gräns på 100 m låter absurd för en gräsmatta, och för en gräsmatta är den det. Den finns för laddstationer
inuti ett garage, en lada eller instucken bakom huset, där klipparen kan rapportera *tiotals meter* av
osäkerhet tills den backar ut i det öppna. Att sätta en så hög gräns är i praktiken att säga
"vakta inte här" — vilket är precis rätt på en plats som klipparen ändå navigerar på sin kamera.

> **Om du har satt en lös gräns någonstans och den ändå pausar**, se till att du är på v1.39 eller
> nyare. Före det fick en mycket dålig avläsning Toolkit att betrakta större delen av din tomt på en gång
> och sedan tillämpa den striktaste gräns det hittade någonstans — så den lösa gränsen du satte för just den
> platsen kunde aldrig träda i kraft. Gränsen för platsen där klipparen faktiskt befinner sig nu vinner.

## 📡 Länk (LoRa)-pausning per zon 🧰

Samma idé, tillämpad på **radiolänken** — och för de flesta är det här den mer användbara.

LoRa-döda punkter följer **terrängen**, inte din gräsmatta. Bakom ett skjul, nerför en sluttning, förbi en sten-
mur: länken faller där varenda gång, och på massor av de platserna fortsätter klipparen att
spåra alldeles utmärkt på sin kamera. Att stoppa klippningen där handlar inte om säkerhet, det är bara ett
avbrott. Men två zoner bort, intill en väg, är en tappad länk verkligen ett skäl att stanna.

Så varje zon och passage behåller ditt globala beteende om du inte ger den en av två åsidosättningar:

| Beteende | Vad som händer där |
|---|---|
| *Ingen åsidosättning* (standard) | Använder din globala inställning för länkvakt. **Rensa åsidosättning för valda** sätter tillbaka en plats hit |
| **Endast vid fullständigt tapp (ignorera svag)** | Ett verkligt bortfall pausar fortfarande; en enbart *svag* länk ignoreras **här** |
| **Pausa aldrig här** | Länkvakten är helt av för den platsen |

- Markera zoner/passager på kartan, öppna 📡 **Länkvärme ⚙️**, välj **Beteende för valda**, tryck på
  **Spara beteende för valda**. Sparade platser visar en 📡-symbol när du för muspekaren över.
- Där klipparen kan befinna sig i mer än en åt gången gäller det **striktaste** valet — ett
  undantag åsidosätter aldrig en striktare granne.
- En inställning per zon kan bara någonsin vara *lösare* än din globala, aldrig striktare.
- **Hoppa över nära laddstationen** fungerar här också, av samma skäl som precisionsvakten: en laddstation i en
  byggnad är en permanent död punkt, och att pausa där strandar klipparen på den enda plats den
  måste kunna köra ut från.

> **Börja snävt.** Undanta den specifika döda punkt du har bekräftat på länkvärmekartan — inte en
> hel halva av tomten. Vakten finns eftersom en klippare som tappar korrektionsdata kan driva ut
> över gränsen, och varje undantag är en plats där det inte kan hända.

Vakterna som agerar på allt detta — pausar och återupptar klippningen — finns på sidan
**[Säkerhetsvakter och automatisk återhämtning](Safety-Guards-and-Auto-Recovery-sv)**.

## Ett praktiskt arbetsflöde

1. **Klipp normalt i en vecka eller två.** Låt båda värmekartorna fyllas i.
2. **Titta på Länkvärme först.** Ett område som är genomgående dåligt är ett problem med basplacering
   eller terräng — åtgärda det innan du finjusterar något annat.
3. **Titta sedan på Precisionsvärme.** Ihållande dåliga fläckar under träd eller bredvid huset är
   fysik; planera runt dem.
4. **Sätt precisionsgränser per zon** — strikt där ett misstag är dyrt, löst där det inte är det.
5. **Undanta de bekräftade LoRa-döda punkterna** — de som Länkvärme visar röda varje gång, där du
   vet att klipparen fortsätter fint. Använd *Endast vid fullständigt tapp (ignorera svag)* först; ta till *Pausa aldrig här*
   bara där inte ens ett fullständigt tapp orsakar problem.
6. **Slå på skydden** i varje värmekartas ⚙️-fönster så att klipparen faktiskt pausar i stället för att klippa i
   blindo. Varje skydd fungerar på egen hand — inget i Inställningar behöver vara på, och fönstret visar live vad
   skyddet ser och skulle göra.
7. **Kolla avbrottsloggen** efter varje incident med att "den gick offline igen".

## Relaterat

- Livesiffror och RTK-inspelaren: **[Avancerade data](Advanced-Data-Tab-sv)**
- Vad som pausar och återupptar klippningen: **[Säkerhetsvakter](Safety-Guards-and-Auto-Recovery-sv)**


## 🛰 Områden med flytande och ingen fix *(v1.46)*

Två extra färger vid sidan av de tre precisionsfärgerna, påslagna tillsammans med **Visa områden med
flytande/ingen fix**. De svarar på en annan fråga än precisionsfärgerna: inte *hur snäv var fixen*, utan
*fanns det någon användbar fix alls*.

- **Flytande fix** — klipparen lyckades bara med en delvis fix där, ungefär 40 cm i stället för centimeter.
  Vanligen träd, en vägg eller ett tak som skär ner dess sikt mot himlen.
- **Ingen fix** — ingen RTK-lösning: antingen inget alls från satelliterna eller bara vanlig GPS,
  noggrann på meternivå — lika oanvändbar för att klippa mot en gräns.

**Punkter utan fix registrerades aldrig före v1.46.** De har ingen precisionsavläsning att lagra, så
kartan släppte dem helt enkelt — vilket innebar att det enda mest sevärda var det enda som saknades. De
registreras nu, och de påverkar **inte** siffrorna för genomsnittlig och värsta precision som visas i
värmekartsinställningarna, eftersom de aldrig mätte precision.

De två färgerna målar **ovanpå** precisionsfärgerna, så en fläck utan fix döljs aldrig under
en. De fungerar också på egen hand: stäng av precisionsvärmen och lämna dessa på, så visas bara områdena med
flytande och ingen fix.
