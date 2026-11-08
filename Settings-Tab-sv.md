🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Fliken Inställningar

Allt du konfigurerar. Varje kontroll här har en **?**-hover bredvid sig som på vanlig
svenska förklarar exakt vad den gör — om ett värde kan ändras finns det hjälp för det.

> **Inställningarna tillämpas direkt när du gör dem**, så kartförhandsvisningen uppdateras medan du drar. Det betyder att du
> inte behöver leta efter någon Spara-knapp — men det betyder också att bara öppna ett fönster för att titta skulle kunna ändra
> saker. Varje inställningsfönster har därför en **Avbryt**-knapp som återställer allt exakt
> som du fann det, inklusive kartfärger och överlagringsreglage. **Klart** behåller det du ändrade.

Från **v1.44.0** är Inställningar uppdelade i **sektioner längs vänsterkanten** i stället för en enda lång rullning —
klicka på en sektion för att hoppa direkt dit. På en telefon blir sektionerna en rad med chips längst
upp. Toolkit kommer ihåg vilken du senast var i.

## 🚜 Kopiera inställningar till andra klippare 🧰

Kopierar den här klipparens Toolkit-inställningar till **en annan klippare eller alla på en gång** — för dig som kör
flera maskiner på samma karta, så att du ställer in en och kopierar i stället för att göra om arbetet.

Bocka i vad som ska följa med:

| | |
|---|---|
| **Zon- och klippinställningar** | precisionsgränser per zon, länkvaktens lägen och klippinställningar (höjd, klipphastighet, kniv, mönster, banavstånd, kant), plus dina globala klippinställningar |
| **Säkerhet, vakter, värmeband och fräschhet** | hela panelen Varningar och fel (inklusive avbrytning av klippningar som Toolkit inte startade), plus värmekartornas bandtrösklar och fräschhetens dagtrösklar — nedtonat medan **Samma inställningar för alla klippare** är på, eftersom alla klippare redan har samma |
| **Inställningar för passager** | hinderläge, klipphöjd i passager, hjullyft |
| **Inriktning av satellitbild** | den bildförskjutning du dragit på plats |

**Kontrollera vad som kopieras** visar planen innan du bekräftar. Inget skickas till någon klippare — en klippare
som inte är ansluten hämtar inställningarna nästa gång den ansluter. Laddstationen, fjärrlänken, inloggningen,
klipphistoriken och täckningen kopieras aldrig, och inte heller inspelad värme eller klippt färg: det är
vad varje maskin faktiskt har mätt.

Zoninställningar matchas per zon, så klipparna behöver vara på samma karta.

## 🩹 Varningar och fel 🧰

Den stora funktionen, och anledningen till att många installerar Toolkit. Den bevakar klipparens status
*och* dess felkoder i bakgrunden och griper in automatiskt — kvitterar fel, pausar
vid dålig GPS, återupptar när läget förbättras. Den ändrar aldrig vad klipparen *upptäcker*; den bestämmer
vad som händer härnäst.

*(v1.46)* **Varje fel har sitt eget reglage och sitt eget antal omstartsförsök**, grupperade efter den
del av maskinen felet kommer från. Öppna en kategori för att se vad varje fel betyder och välja vad
Toolkit gör åt det. Ett fel som är **av** ignoreras inte — klipparen stannar fortfarande och du
varnas fortfarande; den startas bara inte om åt dig.

**Vissa fel kräver alltid dig** — lyft, lutning, farligt fall, utanför gränsen. Toolkit skickar
inget alls till klipparen medan ett sådant är aktivt.

Det fungerar bara medan Toolkit körs, och det är därför den ständigt påslagna tjänsten är viktig.

Här finns också **🛟 Höj klippaggregatet för att komma loss** — vid en fastklämd kniv, fastkörd klippare eller
hjulslirning höjer den klippaggregatet, återupptar och går tillbaka till din höjd efter en felfri körning, med ett tak för antalet försök.

**🏠 Klipparen återgår till laddstationen vid fel** finns också här. Det är en inställning **på själva klipparen** —
samma som i den officiella Lymow-appen — som visas och ställs in här så att båda apparna alltid är överens. I praktiken går den före
automatisk återupptagning: klipparen kör hem inom några sekunder efter ett fel, långt innan väntetiden för automatisk
återupptagning har gått ut. Stäng av den om du hellre vill att Toolkit får igång en stoppad klippare där den står.

**🚫 Avbryt klippningar som Toolkit inte startade** *(v2.8.1, av som standard)* avslutar en ny klippning som startades för hand
från den officiella appen, med klipparens knapp eller av ett annat Toolkit — inom några sekunder — och **Efter avbrytning**
skickar klipparen till laddstationen eller lämnar den där den stannade. En klippning som det här Toolkit startade, en
återupptagning efter laddning och en klippning som startades av ett schema som skapats i den officiella appen avbryts aldrig.

**⚙️ Samma inställningar för alla klippare** *(v2.8.1)* finns högst upp i den här panelen när ditt konto har mer än en
klippare. **På:** en uppsättning Varningar och fel för alla klippare — felhantering, automatisk återupptagning, höjning av
klippaggregatet för att komma loss, avbrytning av klippningar som Toolkit inte startade, klipparens egen återgång till
laddstationen vid fel, RTK- och länkvakterna och värmekartorna (fliken Karta ⚙️), RTK-prov- och laddningsloggarna,
Registrera händelser och fräschhetsdagarna — även för en klippare som läggs till senare. Att slå på det frågar först, och
alla klippare får inställningarna från klipparen som visas på skärmen. **Av:** varje klippare har sina egna; klipparna
visas som en lista — tryck på dem du ändrar, så tillämpar **Spara** det som visas på var och en av dem (panelen säger
till när de valda klipparna är olika inställda). Varje sparning anger vilka klippare den gällde, och varje klippares
händelselogg registrerar den. Det här är inställningarna för det här Toolkit: en annan installation
(Home Assistant-tillägget, en annan dator) behåller sina egna.

👉 Alla detaljer, varje alternativ och vad den medvetet inte gör:
**[Säkerhetsvakter och automatisk återhämtning](Safety-Guards-and-Auto-Recovery-sv)**

## 💾 Kartor — säkerhetskopiera och återställ ✅

Säkerhetskopiera din nuvarande karta, **namnge** dina säkerhetskopior, **återställ** en sparad karta och **kopiera en karta
mellan två klippare** som delar samma RTK-basstation. Säkerhetskopior är återställningspunkter i molnet, så du kan
återställa dem på samma klippare eller på en annan som du äger.

👉 **[Kartor, zoner och säkerhetskopior](Maps-Zones-and-Backups-sv)**

## 💾 Inställningar — säkerhetskopiera och återställ 🧰 *(v2.14.0)*

Flytta Toolkit till en annan dator eller plattform (Windows, Mac, Linux, Docker eller Home Assistant-tillägget) utan
att ställa in det igen.

- **Ladda ner inställningar** sparar en fil med alla inställningar du har gjort — preferenser, Varningar och fel, scheman,
  klippinställningar per zon, klippvinkelförskjutningen, inställningar för passager, platser, namn på RTK-baser, inriktningen av
  satellitbilden och dina val för Home Assistant — plus det som kartan visar: den klippta färgen, fräschhetshistoriken och
  RTK- och länkvärmekartorna. Din inloggning, dina lösenord och tokens finns aldrig med i den.
- På det nya Toolkit **loggar du in med samma metod som tidigare** (e-post, Google eller Apple — din bortaadress följer
  ditt konto) och väljer sedan **Återställ från fil**. Toolkit visar vad filen kommer att ändra och om dess klippare finns på
  det här kontot, sparar en kopia av dina nuvarande inställningar, skriver filens inställningar och kontrollerar varje värde efteråt.
- **Inställningar från före återställningen** laddar ner den kopian, så att en återställning kan ångras genom att du återställer den.
- Återställningen väntar medan en klippare klipper eller en körning med flera passager eller flera kartor pågår.
- Stäng av det gamla Toolkit först: två Toolkit på samma konto konkurrerar om bortaadressen.

## 🛰 Multiple RTK 🧰 *(v2.7.1)*

För en tomt med **fler än en RTK-basstation**. Namnge varje bas och tilldela varje sparad karta
den bas den mättes in mot, så att en återställning av en karta binder rätt bas innan klipparen
börjar klippa och dess position och värmekartor hamnar rätt — och det sker bara med klipparen på laddstationen *(v2.8.0)*. Varje bas får
också sin egen justering av satellitbilden: tryck på **Rikta in bilder** för varje bas en gång per bildleverantör
*(v2.8.0)*. En tomt med bara en bas behöver aldrig det här.

👉 **[RTK- och länkvärmekartor](RTK-and-Link-Heat-Maps-sv)**

## 📷 Kamera — signalnivåer 🧰

När livekameran tappar bilden återansluter den av sig själv, och Auto byter själv mellan WiFi och 4G. Nivåerna som styr båda ställer du in här, **per robot**, och de sparas på själva Toolkit, så alla webbläsare och enheter du loggar in från använder samma nivåer och en uppdatering behåller dem. Standardvärdena är exakt det Toolkit gjorde innan dessa inställningar fanns.

- **Endast WiFi — återanslut när WiFi-signalen är minst** (standard -70 dBm). Sänk den mot -95 dBm om din robot arbetar med svag signal i en del av trädgården och kameran aldrig kom tillbaka av sig själv där.
- **Vänta på en lägsta 4G-signal före varje 4G-försök** (av som standard: en tappad 4G-bild prövas igen var 5:e sekund). Slå på det så att varje försök väntar på 4G-nivån på reglaget som visas.
- **Auto — lämna WiFi för 4G utifrån**: **Tappade bilder** (standard, 5 per sekund jämfört med bildens normala hastighet) eller **WiFi-signal (dBm)**. Varje val visar sitt eget reglage. En bild under 3 bilder per sekund är alltid ett skäl att byta.
- **Auto — tillbaka till WiFi när WiFi-signalen är minst** (standard -70 dBm). Den ligger alltid minst 5 dBm över lämna-nivån, så att Auto inte kan hoppa fram och tillbaka; Toolkit säger till när det flyttar en av dem för att hålla avståndet.

En liverad ovanför reglagen visar robotens aktuella WiFi- och 4G-signal och, medan en Auto-WiFi-bild går, dess bildhastighet och tappade bilder, så att du väljer en nivå med det riktiga talet framför dig. **Återställ standard** sätter en robot tillbaka till beteendet före 2.1.5. dBm är signalstyrka: närmare 0 är starkare, -65 dBm starkt, -95 dBm mycket svagt.

## 🌍 Konto ✅

Logga in från **vilken region som helst** — USA, Europa, Sydney, Hongkong, Singapore — och det finns en **Logga ut**-knapp
i sidhuvudet: **Logga ut från den här enheten** för att byta region eller konto, eller **Logga ut från alla enheter**
*(v2.8.0)* för att avsluta varje session på ditt Lymow-konto på en gång — den officiella appen på varje telefon, varje
Toolkit och varje Home Assistant-tillägg. Därefter loggar alla in igen med ditt lösenord. Om din klippare inte dyker upp i listan är
regionen nästan alltid orsaken. Se **[Första start och inloggning](First-Run-and-Sign-In-sv)**.

## 💡 Belysning 🧰

Sektionen **Belysning** (kallades *Nattbelysning* före v2.7.2) styr två separata ljus på
klipparen: **strålkastaren** den kör med på natten, och de röda/gröna **indikator-LED:erna** på höljet.

### 🌙 Kör på natten

Det här är klipparens eget **Strålkastarläge** (samma inställning som i Lymow-appen), inställt härifrån.
Toolkit skriver fönstret **till klipparen**, kontrollerar att klipparen tog emot det, och klipparen
kör det sedan själv — vare sig Toolkit är öppet eller inte. *(v2.7)*

Välj ett **Läge**:

- **Fasta tider** — de Från- och Till-tider du anger.
- **Solnedgång till soluppgång** — beräknas varje dag från klipparens egen position (kartans origo eller
  senaste GPS-fix), eftersom klipparen inte har någon dagsljussensor. **Marginal** lägger till minuter av mörker på
  var sida: fönstret öppnar så många minuter före solnedgången och stänger så många minuter efter
  soluppgången (20–30 täcker skymning och gryning). Panelen visar dagens beräknade solnedgång, soluppgång och fönster.

I båda fallen tänds belysningen **bara medan klipparen faktiskt klipper eller kör** inom
fönstret — aldrig medan den väntar, laddar eller står på laddstationen. **Att köra tillbaka till laddstationen räknas som
att köra**: klipparen tänder själv belysningen under hela resan hem, för det är då den behöver se
laddstationens QR-kod, och belysningen släcks när den har kommit fram.

Klipparen håller sitt fönster på UTC-klockan; Toolkit räknar om från din **tidszon** i Toolkit
(nästa avsnitt) den dag det skrivs, och skriver om när sommartiden ändrar det. Raden
**Lagrat på klipparen** under schemat visar vad klipparen faktiskt har, i din tid, och
säger till när en skrivning inte bekräftades. Att stänga av schemat rensar bara ett fönster som Toolkit
skrev; ett fönster som du har ställt in i Lymow-appen lämnas orört.

Bocka i **Inkludera indikator-LED:er** för att LED:erna på höljet (nedan) ska tändas under samma
nattbelysningstimmar medan klipparen arbetar — Toolkit gör det, så det måste vara igång.

Ett **manuellt** tryck på strålkastaren tänder eller släcker den direkt, på kameran eller på **[Översikt](Overview-Tab-sv)**.

### 💡 Indikator-LED:er *(v2.7.3)*

Klipparens röda och gröna **status-LED:er på höljet** — det som Lymow-appen kallar **Vehicle LED**.
Reglaget slår dem **på eller av**, och visar alltid det tillstånd klipparen själv rapporterar, så en
ändring här syns även i den officiella appen. Av håller dem släckta; på tänder dem. Använd
**Inkludera indikator-LED:er** under *Kör på natten* (ovan) om du vill ha dem tända bara under dina
nattbelysningstimmar. I **Flottläge**, välj klipparen från sektionens väljare — varje klippares LED:er
är dess egna.

## 🕐 Tidszon 🧰

**Ställ in den tidigt — den påverkar mycket mer än det verkar.** En enda tidszon styr varje tid
som Toolkit *visar* dig och varje tid den *agerar på*:

- tidsstämplar i loggar och händelser
- **[klippkalendern](Calendar-and-Scheduling-sv)** — inklusive vilken dag varje klippning hamnar på
- tiderna då dina **scheman** startar
- nattbelysningens Från/Till-fönster ovan
- tiden då automatiska **[uppdateringar](Updating-sv)** installeras

Ställ in den på den tidszon som **klipparen** befinner sig i. Det är inte alltid samma tidszon som telefonen eller datorn
du råkar titta på Toolkit från, och det är inte tidszonen för maskinen som kör den —
en NAS eller en server är mycket ofta inställd på UTC.

### Klipparnas klockor *(v2.14.9)* ✅

Under tidszonsväljaren listar **Klipparnas klockor** varje ansluten klippare med dess firmware och den tidszon den håller för
sina egna scheman, nattbelysningen och tiderna för Ladda & återuppta. Det är **en inställning som delas med den officiella Lymow-appen**:
välj en zon här (eller ge klipparens Plats en egen zon) så skriver Toolkit den till klipparen, så att appen visar
den; ställ in en zon i appen så har klipparen den, så att Toolkit visar och använder den. **Ställ in nu** skriver zonen som valts här
direkt. Klipparens firmware **v2.1.51.2 och nyare** sparar zonen med namn och justerar för sommartid på egen hand;
äldre firmware sparar en fast förskjutning från UTC, som Toolkit korrigerar vid varje sommartidsomställning. Scheman som gjorts
i den officiella appen visas på [Kalendern](Calendar-and-Scheduling-sv) vid den tid klipparen faktiskt kör dem.

**Justera för sommartid** — låt den vara **på** så följer klockan årstiderna på samma
sätt som din region gör, så att 20:00 förblir 20:00 sommar som vinter. Slå **av** den så håller
Toolkit en och samma UTC-förskjutning hela året: New York stannar på UTC−05:00 även i juli. Panelen
visar förskjutningen den använder just nu och varnar dig när en fast förskjutning har glidit en timme
ifrån klockorna i din region.

## 🔋 Ladda & återuppta ✅

Två reglage, båda riktiga klipparinställningar — den officiella appen ser också varje ändring. Klipparen tillämpar Stör ej-timmarna
oavsett om Ladda & återuppta automatiskt är på eller av (den officiella appen gör likadant), så varje reglage är oberoende
*(v2.12.1)*.

- **Ladda & återuppta automatiskt** (reglage) — den officiella appens reglage Ladda & återuppta. På: klipparen dockar för att ladda vid din
  återgångsnivå och ger sig ut igen för att slutföra klippningen när den når din återupptagningsnivå, inom Stör ej-timmarna.
  Av: den klipper tills batteriet är lågt och stannar dockad, och Toolkit skickar heller aldrig ut den igen.
- **Stör ej** (reglage) — den officiella appens Stör ej. På: klippningar får bara starta mellan **Starttid** och
  **Sluttid** (i din lokala tid; appen visar samma timmar omvänt) — ingen klippning startas utanför dem,
  vare sig från Toolkit, dess scheman eller den officiella appen, och klipparen ger sig bara ut igen efter en laddning inom dem. Timmarna
  kan passera midnatt (06:00 till 23:00 lämnar 23:00–06:00 tyst). Av: klippningar får starta när som helst på dygnet — Toolkit
  skriver samma Starttid och Sluttid till klipparen, vilket är vad den officiella appen skriver för Stör ej av.
- **Återgå till laddstationen vid** / **Återuppta efter laddning till** — 5–95% i steg om 5%; återupptagningsnivån ligger alltid över återgångsnivån.
- **Tider** *(v2.12.0)* — **Fasta tider** = den Starttid och Sluttid du själv ställer in. **Sol & dagg (automatiskt)** = Toolkit
  räknar ut tiderna varje dag utifrån klipparens position och skriver dem till klipparen, så att de gäller även när
  Toolkit är stängd. **Börja klippa**: ett valt antal **Minuter efter soluppgången**, eller **När daggen har torkat** enligt
  väderprognosen. **Sluta klippa**: **Vid solnedgången** (minus **Minuter före solnedgången**), eller **När daggen faller** enligt
  prognosen — vilket kan vara långt efter mörkrets inbrott en torr kväll. Ett prognosval ber dig först godkänna att din
  klippares **område** (dess position avrundad till ungefär 11 km, aldrig den exakta platsen) delas med den kostnadsfria
  vädertjänsten Open-Meteo; prognosen hämtas först när du har godkänt, var 3:e timme och varje dag, och **Sluta dela** avslutar det. Om
  prognosen inte kan hämtas den dagen följer tiderna soluppgången + dina minuter och solnedgången, och statusraden säger det.
  Statusraden visar dagens tider, soluppgång och solnedgång, när daggen torkar och faller, och om klipparen
  har bekräftat dem.

Panelen visar vad klipparen själv rapporterar. **Spara** väntar tills klipparen har rapporterat sin nuvarande inställning,
skickar hela inställningen och talar sedan om huruvida klipparen bekräftade den. Toolkit håller sig till samma tider när det
skickar ut klipparen igen efter en laddning. Om tiderna någon gång ser nedtonade ut i Lymow-appen, ställ in dem en gång till.

## 🌐 Språk 🧰

**Visa Toolkit på** ett av 17 språk: engelska (USA), engelska (Storbritannien), nederländska, tyska, franska,
spanska, danska, finska, svenska, tjeckiska, slovakiska, ungerska, estniska, lettiska, litauiska, italienska
och portugisiska. Varje flik, hjälphover, meddelande och wikilänk följer valet, och datum och tider
skrivs så som ditt språk skriver dem.

Valet **sparas på servern**, så det gäller för hela installationen — varje
webbläsare, telefon och Home Assistant-panel som öppnar Toolkit visar samma språk. Du kan
också välja det på inloggningsskärmen innan du har loggat in. Byte av språk laddar om sidan.

Översättningarna granskas av ägare i communityn. Om en formulering känns fel, använd **Föreslå en
bättre formulering** i Språk-panelen — det öppnar en förifylld rapport med texten i fråga.

## 📏 Enheter ✅

**Brittiska eller metriska enheter** för allt som visas — precision i yards eller meter, yta, klipphöjd
och så vidare.

## ⚙️ Klippalternativ ✅

Riktiga klipparinställningar som var och en visar **vad din klippare är inställd på just nu**, så att du kan jämföra
dem med den officiella appen.

| Inställning | Vad den gör |
|---|---|
| **Klipp i regn** | Om klipparen ska klippa i regn. När den är av och regn upptäcks återgår klipparen till laddstationen och du får en avisering — och ett schema som startar under regn drar inte igång någon klippning. |
| **Parkeringsbroms vid laddning** | En parkeringsbroms för laddstationen: **På** låser klipparens hjul medan den laddar så att den inte kan rulla eller knuffas bort från laddkontakterna. **Av** lämnar dem fria. *(Hette ”Laddningslås” före v1.48.1.)* |
| **Väg tillbaka till laddstationen** | Vägen hem. **Direkt väg** kör rakt tillbaka över gräsmattan; **Följ kanten** går längs zonens kant i stället — längre, men den håller sig till gränsen. *(Ny i v1.48.1.)* |
| **Ignorera ogräs & sly under förflyttning** | Den officiella appens omkopplare *(v2.12.0)*: med Smart hinderundvikning på låter **På** klipparen köra genom ogräs och tunn sly i stället för att styra runt dem; **Av** behandlar dem som hinder. Lagras på klipparen; visas bara när hinderundvikningen är Smart. |

Alla tre lagras **på klipparen**, så de gäller även schemalagda klippningar och klippningar som startas från den
officiella appen. När du ändrar en läser Toolkit tillbaka den från klipparen och rapporterar den som
sparad först när klipparen har bekräftat det.

> **Åtgärdat i v1.48.1:** de av de här inställningarna vars värde är en ”nolla” — **Klipp i regn → Av**,
> **Parkeringsbroms vid laddning** och **Följ kanten** — tappades bort på vägen till klipparen, som
> då behöll det den redan hade. Att välja dem såg ut att fungera men ändrade ingenting. Nu tillämpas de
> som de ska.

Rullgardinsmenyerna visar inte längre ”Välj…” — var och en börjar på klipparens verkliga inställning. Tills klipparen
har rapporterat en väntar kontrollen i stället för att visa ett värde den inte har bekräftat.

## 📱 Telefonåtkomst & aviseringar 🧰

En gratis säker länk för att nå Toolkit var du än är — **inget konto att skapa, ingen router-
konfiguration, ingen portvidarebefordran** — plus en **QR-kod** för att lägga till den på telefonens hemskärm som
en app.

Adressen är **permanent**: den förblir densamma efter att klipparen eller Toolkit startas om, och
den **verifieras faktiskt ansluta innan QR-koden visas**, så du skannar aldrig en död länk.

👉 **[Fjärråtkomst och din telefon](Remote-Access-and-Phone-sv)** — inklusive vad det innebär för
säkerheten och hur du stänger av det.

**Pushaviseringar** bor i samma avsnitt: aviseringar på låsskärmen utan app och utan Home
Assistant, via telefonens egen webbläsare, gratis. Slå på det från telefonen: öppna Toolkit från dess
https-bortalänk, lägg till det på hemskärmen (ett tryck på Android; två tryck på iPhone, visas på sidan)
och tryck på **Slå på för den här telefonen**. Samma meddelanden och samma lista **Vilka aviseringar** som
Home Assistant-kanalen; en kanal åt gången. Hela sidan: **[Pushaviseringar](Push-Notifications-sv)**.

**Lymows egna aviseringar** *(v2.8.1)*: meddelandena som den officiella appen får (klippning startad, regn,
laddningsfel) kommer via samma kanal, ett per händelse. **Aviseringsnivå**, som visas där, är den officiella
appens egen inställning per klippare; Toolkit håller den på **Alla** och den är låst, eftersom Toolkit också vaknar
och agerar på de meddelandena. Vad som når din telefon väljer du fortfarande i **Vilka aviseringar**.

**Förbli ansluten hela tiden** *(v2.8.1, under Anslutning)*: en brytare, av som standard. När klipparen har
stått stilla i en minut utan något att fånga upp kopplar Toolkit från Lymow-molnet, som den officiella appen gör
när den är stängd, och ansluter igen i samma ögonblick som Lymow säger att klipparen startade, återupptog eller
stannade på grund av ett fel, när du öppnar sidan, skickar ett kommando, före ett schema i Toolkit och för kameran.
På = förbli ansluten dygnet runt, som förut. Se **[Avancerade data](Advanced-Data-Tab-sv)** → Molntrafik.

**Nätverksprioritet** *(v2.8.6, under Anslutning)*: klipparens egen inställning, samma som den officiella appens
Inställningar → Nätverk → Nätverksprioritet, för varje klippare. **WiFi föredras**: klipparen använder Wi-Fi när det finns
och byter själv till 4G om Wi-Fi faller bort. **4G föredras**: den använder alltid mobildata när 4G finns —
avgifter för mobildata kan tillkomma. Toolkit frågar innan den byter och säger till när klipparen har bekräftat bytet.


## 🌱 Fräschhetströsklar 🧰

Hur många dagar innan en zon blir orange, och hur många innan den blir röd. Beskrivs i
**[Kalender och schemaläggning](Calendar-and-Scheduling-sv)**.

## 🛰 RTK-precision och länkgränser 🧰

Hur exakt GPS-fixen måste vara innan Toolkit pausar klipparen, och vad en tappad radiolänk
gör — båda kan ställas in **per zon eller passage**, inte bara globalt, plus ett avstånd för att ”hoppa över nära laddstationen”
för var och en. De här kontrollerna finns i kartans inställningar för **Precisionsvärme (🛰)** och **Länkvärme (📡)**,
där du kan se och välja zonerna.

👉 **[RTK- och länkvärmekartor](RTK-and-Link-Heat-Maps-sv)**

## 🔑 Lösenord för instrumentpanelen

Lösenordet som skyddar själva webbsidan — skilt från ditt Lymow-konto. Det är det som
hindrar någon annan på ditt nätverk (eller på internet, om du har aktiverat fjärrlänken) från att
köra din klippare. Välj ett starkt.

## 🔔 Uppdateringar ✅

Nytt i **v1.44.0**. Talar om när en ny version finns och kan, på Windows, macOS och Linux,
installera den åt dig.

| Kontroll | Vad den gör |
|---|---|
| **Sök efter uppdateringar** | Kolla nu direkt i stället för att vänta på nästa schemalagda kontroll |
| **Hur ofta** | Timmar, dagar, varje vecka, varje månad — eller aldrig |
| **Installera uppdateringar automatiskt** | Av som standard. Installerar vid den tid du anger nedan |
| **Installera kl.** | Tid på dygnet för automatiska installationer — välj en då klipparen normalt är dockad |
| **Version att återgå till** | Gå tillbaka till en tidigare version (endast v1.44.0 och nyare) |

Den **installerar aldrig medan en klippare arbetar** — om **någon** klippare på kontot klipper, är pausad,
dockar eller återvänder väntar uppdateringen tills alla är dockade eller inaktiva i stället för att hoppa över dagen
(alla klippare sedan v2.8.1, inte bara den på skärmen).

**v2.8.1 slår på automatiska uppdateringar en gång för varje installation** (vid tiden som anges här, när alla
klippare är inaktiva), med ett meddelande; slår du av det här förblir det avstängt. På Linux och macOS installerar
en uppdatering den nya versionens paket innan den byter ut någon fil.

**Installera kl.** följer din sektion **Tidszon** ovan, inte
klockan på maskinen som kör den — en NAS eller server är mycket ofta inställd på UTC. Åtgärdat i v1.45.0.

På **Docker** och **Home Assistant** kan Toolkit inte byta ut sig självt, så dess egna kontroller för automatisk
installation är dolda där: Docker uppdateras med `docker compose pull` (fliken Uppdateringar har steg-för-steg-
instruktioner under **Slå på automatiska uppdateringar** med Watchtower, v2.8.1), och på Home Assistant slår Toolkit
på Home Assistants egna **Automatisk uppdatering** och **Watchdog** för tillägget (v2.8.1) och visar båda
reglagen här.

Bara riktiga utgåvor erbjuds; testbyggen annonseras aldrig. Kontrollen frågar GitHubs offentliga
utgåvesida vilken den nyaste versionen är — inget om dig eller din klippare skickas, och du kan
stänga av den helt.

Docker och Home Assistant visar meddelandet men uppdateras på sitt eget sätt — se
**[Uppdatera](Updating-sv)**.

## Hittar du inte en inställning?

Vissa saker finns där du använder dem i stället för under Inställningar:

| Letar du efter | Den finns här |
|---|---|
| Klipphöjd, hastighet, mönster, vinkel, banavstånd, klippordning | **Klippinställningar** på kartan — **[Klippinställningar förklarade](Cutting-Settings-Explained-sv)** |
| Knivhastighet per zon, RTK-gränser per zon | Kartans överlagringsinställningar — **[RTK-värmekartor](RTK-and-Link-Heat-Maps-sv)** |
| Färg på klippt yta och rensning | Överlagringsraden på kartan — **[Översikt](Overview-Tab-sv)** |
| Val av Wi-Fi/4G för kameran | **[Fliken Fjärrstyrning](Remote-Tab-sv)** |
| Kamerans signalnivåer — återanslutningsnivå, lägsta 4G, när Auto lämnar och återgår | Avsnittet **Kamera** ovan |
| Scheman | **[Kalender](Calendar-and-Scheduling-sv)** |
