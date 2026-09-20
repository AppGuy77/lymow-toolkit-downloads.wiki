🌐 [🇬🇧 English](Remote-Tab) · [🇳🇱 Nederlands](Remote-Tab-nl) · [🇩🇪 Deutsch](Remote-Tab-de) · [🇫🇷 Français](Remote-Tab-fr) · [🇪🇸 Español](Remote-Tab-es) · [🇩🇰 Dansk](Remote-Tab-da) · [🇫🇮 Suomi](Remote-Tab-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Remote-Tab-cs) · [🇸🇰 Slovenčina](Remote-Tab-sk) · [🇭🇺 Magyar](Remote-Tab-hu) · [🇪🇪 Eesti](Remote-Tab-et) · [🇱🇻 Latviešu](Remote-Tab-lv) · [🇱🇹 Lietuvių](Remote-Tab-lt) · [🇮🇹 Italiano](Remote-Tab-it) · [🇵🇹 Português](Remote-Tab-pt)

# 📷 Fliken Fjärrstyrning

Titta genom klipparens kamera och kör den själv.

> ⚠️ **Knivar.** Manuell knivrotation sätter riktiga knivar i rörelse. Håll människor, husdjur och händer på avstånd, och
> gör det aldrig med klipparen upp och ned eller upplyft. Se
> **[Säkerhet och ansvarsfriskrivning](Safety-and-Disclaimer-sv)**.

## Livekamera och körning 🧰

Titta på livekameran och kör med en joystick på skärmen. **Pilarna låses upp först när kameran faktiskt är live**, så att du alltid ser vart du skickar den. *(v1.55)* **Ingen bild, ingen körning:** roboten kan bara köras medan en livebild kommer in – samma regel som knivarna alltid haft – och det upprätthålls på servern, inte bara i webbläsaren. En frusen bild stänger av joysticken inom några sekunder, stoppar knivarna och lämnar fjärrstyrningen. Vrid telefonen – eller klicka på knappen **⛶** på bilden på en dator – för en helskärmsvy med en positions-minikarta. På telefoner är det telefonens **riktiga helskärm** (webbläsarens fält försvinner; iPhone kan be om ett tryck). Om telefonen lämnar helskärmen – tangentbord, avisering, ett oavsiktligt svep – tar en centrerad **⛶**-knapp på bilden dig direkt tillbaka. **✕ Avsluta** stannar ute tills du vrider igen eller själv trycker på **⛶**.

**Körhastigheten** går att ställa in direkt i fliken Fjärrstyrning.

> **Om ”klipphastighet”:** klipparens *klipp*hastighet ställs in vid starten av en klippning, inte
> live. Det finns inget molnkommando för att ändra hur fort den kör mitt i en klippning — det är
> enbart Bluetooth i den officiella appen — så Toolkit låtsas inte erbjuda det. Fliken Fjärrstyrnings
> körhastighet styr den manuella körningen, och klipphastigheten finns i
> **[Klippinställningar](Cutting-Settings-Explained-sv)**.

## Wi-Fi eller 4G — och din datakostnad

Kameran strömmar oavsett om klipparen är på ditt **Wi-Fi** hemma eller ute på **4G/mobildata**.

- Den **använder Wi-Fi först** (ingen mobildata) och går över till 4G på egen hand, och byter tillbaka
  till Wi-Fi så fort klipparen går att nå där igen.
- Statusen **talar alltid om vilken du är på**, så att du vet när du förbrukar
  mobildata.
- **Borta hemifrån, eller när den direkta länken inte kommer till stånd, kommer bilden ”via Toolkit”** (v1.56.2):
  Toolkit hämtar klipparens kamera över ditt hemnätverk och reläar den till dig över sin egen inloggade
  anslutning — genom bortalänken, Home Assistant och Nabu Casa. Säkra sidor avkodar den i programvara,
  iPhone spelar upp den som Apple HLS, och en Windows-dator på en vanlig `http://`-sida (Home Assistant i
  det lokala nätverket, `http://<address>:8787`) spelar upp den över WebRTC via Toolkit-datorns port **8788**
  (UDP + TCP), som Windows-installationsprogrammet öppnar. När reläet inte kan visa någon bild säger statusen exakt varför.
- En **Kameralänk**-kontroll (**Auto / Wi-Fi / 4G**) låter dig tvinga den. Låt den stå på **Auto**, eller välj **4G** om din robot bara kör på mobilnät. Den finns i båda kameravyerna och i helskärm. *(v1.55)* Ditt val sparas på servern, så varje webbläsare och telefon öppnas i det senast valda läget.
- *(v1.55)* **Kameran återansluter av sig själv** efter en förlorad eller frusen bild, i alla
  länklägen: den försöker **var 5:e sekund** – i enbart Wi-Fi så snart robotens egen Wi-Fi-signal når
  din Wi-Fi-nivå (**-70 dBm** om du inte ändrat den) – och visar den aktuella signalmätningen medan
  den väntar. Den fortsätter försöka så länge kameran är öppen.
- *(v1.56)* **Signalnivåerna sätter du själv**, per klippare, under **Inställningar → Kamera**:
  Wi-Fi-signalen där enbart Wi-Fi återansluter, en valfri lägsta 4G-signal före varje 4G-försök, regeln
  Auto använder för att lämna Wi-Fi för 4G (tappade bilder per sekund, eller en Wi-Fi-signalnivå, var
  och en med ett eget reglage) och Wi-Fi-signalen där Auto återgår. En liverad visar klipparens
  aktuella Wi-Fi- och 4G-mätningar, så att du väljer nivå utifrån det riktiga talet. Se
  **[Inställningar](Settings-Tab-sv)**.

> ### 📍 Var du installerar Toolkit spelar roll — bara för kameran
> Allt annat går via molnet, så Toolkit kan bo på **vilken dator som helst som alltid är på
> och har internet**. Det enda undantaget är den **kostnadsfria Wi-Fi-kameravägen**, som bara fungerar när
> Toolkit är på **samma nätverk som klipparen**. Installerar du den någon annanstans kommer kameran
> **alltid att använda 4G — det vill säga mobildata på klipparens SIM-kort**. För de flesta är det bäst att köra
> den hemma tillsammans med klipparen: gratis Wi-Fi-kamera hemma, 4G bara när klipparen
> rör sig utanför Wi-Fi-täckningen.

### Om kameran inte startar

- **Går Wi-Fi-kameran alltid över till 4G? Kontrollera routerns multicast-inställningar först.**
  Wi-Fi-bilden är en direktlänk mellan din telefon/dator och klipparen, och de hittar varandra
  med multicast. Slå PÅ **multicast routing** (LAN → IPTV) *och* **IGMP Snooping**
  (Wireless → Professional). Är någon av dem av kan Wi-Fi-kameran aldrig ansluta — i
  Toolkit *eller* i den officiella Lymow-appen — medan 4G fortsätter fungera. Se
  **[Felsökning](Troubleshooting-sv)** för ett exempel som bevisligen fungerar.
- Klipparen måste vara **vaken**. En kamera som visar ”starting…” och aldrig kommer igång är oftast
  en klippare som sover eller står dockad med kameran strömlös — väck den, och prova med
  klipparen av laddstationen.
- 4G-starten övervakas: om ingen video kommer försöker den **en gång** till automatiskt och
  säger sedan rakt ut att den inte kunde starta, i stället för att snurra i evighet.
- En ström som faller mitt i säger **”anslutning förlorad”** i stället för att se ut att fortfarande starta, och *(v1.55)* återansluter av sig själv var 5:e sekund.

Mer i **[Felsökning](Troubleshooting-sv)**.

## Du ser fortfarande vad klipparen gör 🧰

Klipparen rapporterar bara **en** status i taget, så i samma stund som du tar över fjärrstyrningen rapporterar den
”Fjärrstyrning” och inget annat — det brukade dölja om den laddade, eller om en klippning
stod pausad och väntade på dig.

Toolkit visar nu det **verkliga** tillståndet medan du kör:

- **Laddar** eller **Laddad** när den står på laddstationen och tar emot ström.
- **Återgår till laddstationen** när den är på väg hem för att ladda.
- **Klippning pausad** när det finns en oavslutad klippning under — med **Återuppta** fortfarande tillgänglig.
- **Väntar** när det verkligen inte pågår något annat.

Den råa statuskoden visas fortfarande under, så inget döljs för dig.

En **⚡ laddningsblixt** sitter också bredvid batteriet överallt där batteriet visas. Klipparen rapporterar
laddning separat från sin status, så blixten förblir korrekt under fjärrstyrning, på väg till
laddstationen och mitt i en klippning — den kan inte maskeras av vilket läge du än är i.

---

## Manuell knivrotation 🧰

Snurra knivarna på begäran i en vald hastighet — **Eco, Standard, Power, Turbo** — vilket är praktiskt
för att kontrollera att knivmotorn är frisk.

> ### 🛟 Inbyggd säkerhetsregel
> **I fliken Fjärrstyrning snurrar knivarna bara medan en livebild från kameran kommer fram.** Om
> videon stannar — tappad anslutning, stängd sida, kamerafel — stannar knivarna. Detta
> upprätthålls av Toolkit självt, inte av webbläsaren, så att stänga laptopen eller tappa Wi-Fi
> kan inte lämna knivar snurrande på en maskin som ingen tittar på.
>
> Detta gäller bara **manuell** knivrotation. Normal självgående klippning påverkas inte.

**Knivhastighet är en nivå, inte ett varvtal.** Klipparen godtar fyra nivåer — Eco, Standard,
Power, Turbo — så Toolkit visar namn i stället för påhittade rpm-värden. (Det *uppmätta*
varvtal kniven verkligen snurrar med syns i diagnostiken under
**[Avancerade data](Advanced-Data-Tab-sv)**.)

**Det du ser är det knivarna gör.** Knivhastighetsvisningen visar klipparens faktiska
tillstånd, inte vad som råkar vara valt i rullgardinsmenyn — att välja Turbo utan att trycka på Tillämpa
påstår inte att knivarna går på Turbo. Där hastigheten verkligen inte går att veta medan knivarna
körs manuellt **stoppar Toolkit dem** i stället för att visa dig ett okänt värde.

### Reglage på helskärmskameran (endast fliken Fjärrstyrning)

Att köra för hand innebär inte längre att du lämnar bilden. I den här flikens helskärmsvy får du:

- **Knivhastighetsknappar** längs högerkanten, bredvid joysticken — Eco, Std, Pwr, Turbo och **Av**.
  Om knivarna redan snurrar byter ett tryck på en hastighet direkt. Om de är av
  **startar** ett tryck dem, så den frågar först och kräver fortfarande livekameran.
- **Körhastighet** och **klipphöjd** längs nederkanten. Körhastigheten gäller direkt (inget
  skickas till klipparen förrän du faktiskt styr); klipphöjden skickas när du släpper reglaget.
- **Uppdragsknappar** — **Återuppta / Pausa**, **Docka** och **Avbryt uppdrag** — så att du kan stoppa, docka eller
  återuppta klipparen utan att lämna videon. Om klipparen har stannat på ett fel talar en banner om för dig
  varför, och Docka-knappen blir **⚠ Kvittera fel**. Samma knappar finns även på Översikt-
  sidans pop up-kamera, som inte längre bara är för visning.

**Fjärrstyrning kvitterar ett fel åt dig.** En klippare som stannat på ett fel rör sig inte när du för
joysticken förrän felet är kvitterat. Från **v1.53.0** kvitterar det att öppna kameran för att köra klipparen för hand
automatiskt ett fel som hade stoppat den, så att den rör sig så fort du styr — du får ett meddelande
om att det hände.

Från **v1.50.2** **följer** klipphöjdsreglaget **klipparens tillstånd** — det visar den klipp-, passage- eller
dockningshöjd klipparen faktiskt använder, och den ställs in på klipparen när fjärrkameran startar. Ett
valfritt reglage **Kom ihåg mina fjärrstyrningsinställningar** använder i stället den höjd du senast tillämpade här.
Klippaggregatet flyttas aldrig medan en klippning aktivt pågår.

**Av** stoppar knivarna och lämnar fjärrstyrningen — kameran fortsätter strömma och
joysticken förblir aktiv, så att röra den tar dig direkt tillbaka in.

### Få undan reglagen *(v1.49)*

Efter några sekunder utan beröring **tonas** kartreglagen och Kör/Klippaggregat-fältet **bort**, så att du ser
inget annat än kameran. **Joysticken rensar dem omedelbart** — det är då du bäst behöver
se vart du är på väg. Ett tryck på bilden tar dem direkt tillbaka, och **Håll reglagen synliga**
(bland kartreglagen) stänger av bortoningen för gott.

**Knivknapparna, Avsluta och livestatusraden tonas aldrig bort.** Ett stoppreglage på en maskin med
snurrande knivar ligger kvar där du når det.

Där videon inte fyller skärmen sitter kartreglagen i det svarta fältet bredvid den i stället för
över gräset, och Kör/Klippaggregat-fältet sitter längst ned vid kanten, där klipparens eget klippaggregat
redan skymmer sikten.

**Maximal körhastighet** finns bland de andra klipparinställningarna och är den hastighet klipparen kör med när
du trycker joysticken. Det är inte klipphastigheten — den ställs in per zon i
**[Klippinställningar](Cutting-Settings-Explained-sv)**.

## Anslutningar ✅

Finns även i den officiella appen, så det här är riktiga klipparinställningar:

- **4G-/mobildatareservlänk** — slå på eller av klipparens mobildatalänk.
- **Belysning** — den runda 💡-knappen på kameran tänder eller släcker belysningen. Den visar vad
  **klipparen själv** rapporterar: ditt tryck hålls tills klipparens egen senare rapport stämmer överens, och om
  klipparen tappar kommandot skickar Toolkit om det, upp till tre gånger, innan den visar klipparens
  läge och säger det i händelseloggen. Snabba tryck slutar där ditt sista tryck lämnade det, och knappen
  pulserar medan ett kommando är på väg. En streckad knapp betyder att klipparen inte har rapporterat sin belysning
  ännu och tillfrågas. **Medan klipparen laddar på laddstationen håller den sin egen belysning släckt**, så ett
  tryck då svarar ”Belysningen förblir släckt under laddning” i stället för att skicka kommandot; vid Väntar, under
  klippning och i fjärrstyrning fungerar belysningen. Klipparen tänder själv belysningen på varje tur tillbaka till
  laddstationen; Toolkit släcker aldrig den — klipparen behöver den för att se laddstationen. *(v1.60)*

Samma knapp sitter bredvid klipparens status på fliken **[Översikt](Overview-Tab-sv)**. För belysning
på timer, se **Kör på natten med belysning** i **[Inställningar](Settings-Tab-sv)** — det schemat
lagras på själva klipparen.
