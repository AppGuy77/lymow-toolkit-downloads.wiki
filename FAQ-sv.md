🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt) · [🇨🇳 简体中文](FAQ-zh) · [🇵🇱 Polski](FAQ-pl) · [🇭🇷 Hrvatski](FAQ-hr) · [🇸🇮 Slovenščina](FAQ-sl) · [🇳🇴 Norsk bokmål](FAQ-nb) · [🇲🇾 Bahasa Melayu](FAQ-ms) · [🇮🇳 தமிழ்](FAQ-ta)

# Vanliga frågor

## Grunderna

**Vad är det här?**
En gratis kompletterande instrumentpanel för Lymow One. Du kör den på din egen dator; den loggar in med ditt Lymow-konto och styr din riktiga klippare — dessutom lägger den till ett schema, en kalender med klipphistorik, en fräschhetskarta, värmekartor för RTK och radiolänk samt automatiska säkerhetsvakter.

**Är det gjort av Lymow?**
Nej. Det är ett oberoende communityprojekt — **inte knutet till, godkänt av eller supportat av Lymow**. Fråga inte Lymows support om det.

**Kostar det något?**
Nej. Det är gratis och öppen källkod (GNU AGPL v3).

**Ersätter det den officiella appen?**
Nej — det kompletterar den. Vissa saker, till exempel firmwareuppdateringar, görs fortfarande i den officiella appen. Kartredigering fungerar i båda: från v2.11.0 kan Toolkits **[fliken Fjärrstyrning](Remote-Tab-sv)** byta namn på, ta bort, slå ihop och dela zoner och, med **✏️ Redigera karta**, skapa zoner, förbjudna zoner och passager genom att köra klipparen.

**Upphäver det min garanti?**
Det pratar med din klippare på samma sätt som den officiella appen, med ditt eget konto. Men du ansvarar själv för att följa dina garantivillkor och lokala lagar. Se **[Säkerhet och ansvarsfriskrivning](Safety-and-Disclaimer-sv)**.

---

### Kan jag använda Toolkit på mitt eget språk?

Ja. Inställningar → **Språk** erbjuder 24 språk, och inloggningsskärmen har samma väljare. Valet sparas på servern, så varje enhet som öppnar Toolkit följer det. Wikisidor som finns på ditt språk länkas från 📚-knappen på ditt språk; sidor som inte översatts ännu öppnas på engelska. Se [Inställningar](Settings-Tab-sv#-språk-).

## Att köra det

**Måste min dator vara på hela tiden?**
**Ja, för allt som är automatiskt.** Schemaläggning, säkerhetsvakterna, värmekartorna och historikinsamlingen körs alla från din dator. **Webbläsarfliken behöver inte vara öppen** — men programmet måste vara igång.

**Vilken maskin är bäst att köra det på?**
Något som alltid är på och tyst: en Raspberry Pi, en NAS eller Home Assistant. En stationär dator fungerar bra om du inte låter den gå i viloläge.

**Måste det vara på samma nätverk som klipparen?**
**Nej** — allt går via molnet. Det **enda** undantaget är den kostnadsfria Wi-Fi-kameravägen. Installerar du det någon annanstans använder kameran alltid **4G/mobildata**. Se **[fliken Fjärrstyrning](Remote-Tab-sv)**.

**Kan jag köra det på två datorer samtidigt?**
Inte riktigt — Lymow-molnet tillåter **en anslutning per konto**, så två instanser (eller en instans plus den officiella appen) turas om att sparka ut varandra. Välj en.

**Fungerar det med flera klippare?**
Ja. Välj klipparen i sidhuvudet. Varje klippares karta hålls strikt isolerad så att ett kommando aldrig kan träffa fel klippare.

**Vilka regioner stöds?**
USA, östra (Ohio) — Amerika, Europa (Irland), Asien och Stillahavsområdet (Sydney), Asien och Stillahavsområdet (Hongkong) och Asien och Stillahavsområdet (Singapore) — välj den som ditt Lymow-konto tillhör.

---

## Säkerhet och styrning

**Kan den klippa när jag är borta?**
Ja — det är det schemaläggningen är till för. Men läs **[Säkerhet och ansvarsfriskrivning](Safety-and-Disclaimer-sv)**: en robot med knivar som går utan uppsikt är ditt beslut och ditt ansvar.

**Vad händer om mitt internet försvinner mitt i en klippning?**
Klipparen fortsätter klippa — den är autonom. Det som upphör är Toolkits *övervakning*: vakterna kan inte pausa den och du kan inte se den. När anslutningen kommer tillbaka återansluter Toolkit och hämtar upp historiken.

**Snurrar knivarna om kameran försvinner under fjärrstyrning?**
Nej. Manuell knivrotation i fliken Fjärrstyrning tillåts bara **medan en livebild från kameran tas emot**, vilket Toolkit själv upprätthåller. Försvinner videon stannar knivarna. Vanlig autonom klippning påverkas inte.

**Kan den stoppa klipparen om GPS:en blir dålig?**
Ja — det är **RTK-precisionsvakten**, med en separat **länkvakt** för när radioanslutningen till basstationen bryts. Se **[Säkerhetsvakter](Safety-Guards-and-Auto-Recovery-sv)**.

---

## Funktioner

**Varför visas knivhastigheten som Eco/Standard/Power/Turbo i stället för varv per minut?**
För att det är vad klipparen faktiskt tar emot — fyra nivåer. Tidigare versioner erbjöd ett rpm-värde som klipparen begränsade till max, vilket innebar att kniven gick på **Turbo hela tiden**. Att visa namnen är ärligt. Det *uppmätta* varvtalet finns i diagnostiken under **[Avancerade data](Advanced-Data-Tab-sv)**.

**Kan jag ändra klipphastigheten under en klippning?**
Ja, från v2.13: medan en klippning pågår visar **Klipparinställningar** en panel **Bara den här klippningen** — klipphöjd, klipphastighet och knivhastighet för den pågående klippningen, utan att röra dina sparade zoninställningar. Tillämpar du medan klipparen klipper pausar den, gör ändringen och återupptar; panelen visar om klipparen godtog den.

**Varför står det ”precision” och inte ”noggrannhet”?**
För att det är olika saker, och siffran klipparen rapporterar är den första. **Precision** är hur snävt klipparen tror sig veta sin position — siffran ±0,02 m. **Noggrannhet** är hur nära den positionen faktiskt är där maskinen verkligen står. Man kan vara extremt precis och helt fel: en självsäker fix som ligger en meter fel är precis och onoggrann. Toolkit ser bara klipparens egen precisionsuppskattning, så det är det den kallar det.

**Kan jag ställa in vakterna olika i olika delar av trädgården?**
Ja — båda två, per zon och per passage. Precisionsgränserna kan vara lösare på öppen mark och strängare vid en väg; länkvakten kan sättas att ignorera svaga länkar, eller att inte pausa alls, i en bekräftad LoRa-dödfläck där klipparen navigerar bra på kameran. Där zoner överlappar vinner den strängaste inställningen. Se **[RTK- och länkvärmekartor](RTK-and-Link-Heat-Maps-sv)**.

**Min laddstation står i ett garage och klipparen åker inte ut. Vad ska jag ställa in?**
Sedan v2.14.11 låter precisionsvakten den redan vara i fred på laddningspassagen och på vägen ut från laddstationen
fram till den första goda fixen. Stannar den ändå, höj **Hoppa över nära laddstationen** — finns för både precisionsvakten
och länkvakten, upp till 15 m. Inom den radien håller vakterna tyst, vilket är rätt: Lymows egen dockning och
utkörning använder kameran, inte satellitfixen.

**Jag öppnade ett inställningsfönster bara för att titta och nu har mina inställningar ändrats.**
Använd **Avbryt** i stället för Klart — varje inställningsfönster har en, och den återställer allt exakt som du fann det, inklusive kartfärger och överläggsomkopplare. (De här fönstren tillämpar ändringar live så att kartförhandsvisningen uppdateras medan du drar, vilket är därför Avbryt finns.)

**Varför förblir en zon röd i Fräschhet trots att jag klippt den?**
Fräschhet krediterar bara zoner som en **slutförd** klippning faktiskt rapporterade som klippta. Den gissar aldrig. En avbruten klippning räknas inte.

**Varför ligger satellitfotot förskjutet mot mina zoner?**
Satellitbilder ligger oftast någon meter fel. Använd **🔓 Lås upp bilder** för att dra
*fotot* på plats — **dina zoner flyttas aldrig**. Justeringen är en enda inställning per plats och
bildleverantör, gemensam för alla klippare där, varje webbläsare och kamerornas minikartor. Med två eller fler
RTK-baser får varje bas sin egen: **Inställningar → Multiple RTK → Rikta in bilder** *(v2.8.0)*.

**Kan jag klippa zoner från två olika kartor i en och samma körning?**
Ja — **Använd flera kartor**. Båda kartorna måste dela samma laddstation och RTK-bas. Den officiella appen kan inte göra det alls.

**Kan jag byta namn på en zon utan Bluetooth?**
Ja, via molnet, och Toolkit läser tillbaka kartan för att bekräfta att det tillämpades. Namnbytet syns även i den officiella appen. Från v2.11.0 kan **[fliken Fjärrstyrning](Remote-Tab-sv)** också ta bort, slå ihop och dela zoner, och **✏️ Redigera karta** skapar nya zoner, förbjudna zoner och passager och ritar om gränser genom att du kör klipparen med livebilden — allt utan Bluetooth.

**Stöder det klippning av endast kanten eller endast mitten?**
Klippordning erbjuder **Mitten först**, **Kanten först** och **Endast mitten**. Se **[Klippinställningar](Cutting-Settings-Explained-sv)**.

**Kan jag exportera mina data?**
Ja — RTK-loggar exporteras till CSV/TXT, Händelseloggen har **📋 Kopiera** och **⬇️ Ladda ner (.txt)**, och **Inställningar → Säkerhetskopiera och återställ → Ladda ner inställningar** sparar alla inställningar plus den klippta färgen, fräschhetsposten och värmekartorna i en enda fil. Kartsäkerhetskopior är återställningspunkter som sparas i ditt Lymow-konto (**Inställningar → Kartor**).

---

### Varför byter min Wi-Fi-kamera alltid till 4G?

Nästan alltid din **routers multicast-inställningar**. Wi-Fi-bilden går direkt från din telefon/dator till klipparen, och de två hittar varandra via multicast — så om routern blockerar det möts de aldrig och kameran faller tillbaka på 4G (som går via molnet i stället).

Slå PÅ **båda** dessa: **multicast routing** (vanligtvis LAN → IPTV) och **IGMP Snooping** (vanligtvis Wireless → Professional). Att stänga av IGMP Snooping gör att Wi-Fi-kameran slutar fungera.

Du kan se att det här är orsaken när **den officiella Lymow-appens Wi-Fi-kamera också misslyckas** — den behöver samma sak. Detaljer och ett känt fungerande exempel: **[Felsökning](Troubleshooting-sv)**.

Sedan v2.1.8 provar Toolkit först sitt eget relä (”WiFi via Toolkit”: Toolkit hämtar kameran
över ditt hemnätverk och skickar den vidare till dig), så en router som blockerar multicast får
oftast ändå en WiFi-bild — 4G är bara sista utvägen.

## Integritet och säkerhet

**Vart tar mina inloggningsuppgifter vägen?**
Till Lymow-molnet, precis som med den officiella appen. De lagras på **din** maskin. Ingen annan får dem.

**Skickas mina data någonstans?**
Ingen analys från tredje part, ingen telemetri till projektet. Din karta, historik och dina inställningar stannar i Toolkits datamapp på din dator.

**Är fjärrlänken säker?**
Den exponerar din instrumentpanel mot internet, skyddad av ditt lösenord för instrumentpanelen. Använd ett starkt, unikt lösenord, eller håll dig till åtkomst via lokalt nätverk/VPN. Den är på som standard; slå av **Bortaåtkomst** (i listen högst upp på instrumentpanelen) så stängs länken ner, inte bara döljs. Se **[Fjärråtkomst](Remote-Access-and-Phone-sv)**.

**Varför flaggade Windows Defender .exe-filen?**
Ett falskt larm för osignerade installationsprogram. `.exe` publiceras inte längre — **`.msi`** är installationsprogrammet för Windows, och Defender lämnar det i fred. Detaljer i **[Installera på Windows](Install-Windows-sv)**.

---

## Uppdateringar och support

**Hur uppdaterar jag?**
Ladda ner på nytt från den [senaste versionen](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest) och installera över den gamla. Dina data behålls. Se **[Uppdatera](Updating-sv)**.

**Hur vet jag vad som ändrats?**
**[Versionshistorik](Release-History)** — skriven på vanlig engelska.

**Var får jag hjälp?**
[Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/) för frågor, [ärenden](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose) för buggar, och en [privat säkerhetsrapport](https://github.com/AppGuy77/lymow-toolkit-downloads/security/advisories/new) för säkerhetsproblem. Se **[Rapportera buggar](Reporting-Bugs-and-Security-sv)**.

**Kan jag bidra eller önska en funktion?**
Ja — öppna en [funktionsönskan](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). Verklig återkoppling om **felåterhämtning** är särskilt värdefull: vilken felkod, och vad som hände.
