🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt) · [🇨🇳 简体中文](Troubleshooting-zh) · [🇵🇱 Polski](Troubleshooting-pl) · [🇭🇷 Hrvatski](Troubleshooting-hr) · [🇸🇮 Slovenščina](Troubleshooting-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Troubleshooting-ms) · [🇮🇳 தமிழ்](Troubleshooting-ta)

# Feilsøking

Start her. De fleste problemer havner i en av disse kategoriene.

---

## Kartet ser feil ut, eller klipperen min mangler på det

**Før v1.49.1** kunne Toolkit tegne en **sikkerhetskopi du lagret
tidligere** — noen ganger flere måneder gammel — hvis klipperens eget kart ikke hadde kommet ennå, uten at noe viste at det var en kopi. Det gjør den ikke lenger:
sikkerhetskopier brukes bare til gjenoppretting. Hvis kartet ikke kan vises, forteller Toolkit nå hvorfor
(sover, kobler til igjen, en annen app holder skyforbindelsen til kontoen din, eller en utløpt innlogging),
og når den viser kopien fra Lymow-kontoen din, sier den hvor gammel kopien er.

**Et manglende klipperikon** på et ellers riktig kart var en egen feil, også rettet i v1.49.1: en
klipper som sto parkert i kartets origo, rapporterte posisjonen sin på en måte kartet forkastet. Hvis ikonet
fortsatt mangler etter oppdateringen, sier kartet nå at ingen posisjon er rapportert — noen
klippere rapporterer bare posisjon mens de klipper.

## «Refresh Token has expired» / Toolkit ser tilkoblet ut, men ingenting virker

Lymow-innloggingen din har utløpt. Lymows sky gir hver innlogging en levetid på omtrent en måned, og
ingenting her kan forlenge den.

**Fra v1.49** sier Toolkit fra om det og viser innloggingsskjermen av seg selv, med e-postadressen og
regionen din allerede fylt inn — logg inn, så er du ferdig. Kryss av for **Forbli innlogget** mens du er der, så
spør den ikke igjen ([hvordan det er beskyttet](First-Run-and-Sign-In-nb)).

**På v1.48.2 og eldre** hadde den ingen måte å si fra på: klipperlisten feilet, knappene gjorde ingenting,
og løsningen var **Logg ut** (øverst til høyre) og logge inn igjen — den eneste handlingen som fjernet den lagrede
innloggingen.

**På v2.8.1** kunne en klipper som hadde gått i dvale (stoppet, ingenting å fange opp), skjule det igjen:
toppfeltet sa **frakoblet** eller **sover**, eller **kunne ikke koble til: CloudAuthExpired**, og innloggingsskjermen
kom aldri. **Fra v2.8.2** vises innloggingsskjermen uansett hvordan Toolkit finner det ut — også via
lenken utenfra, der innlogging med Google og Apple åpnes inne på siden — og med **Forbli innlogget** logger
Toolkit deg inn igjen av seg selv, selv mens den kjører.

Ingenting på klipperen påvirkes, og den lagrede lenken utenfra fortsetter å virke, så du kan logge
inn uansett hvor du er.

## 🌐 Jeg får ikke åpnet dashbordet i det hele tatt

**1. Kjører den faktisk?**

| Plattform | Sjekk |
|---|---|
| Windows | `Get-Service LymowToolkit` i PowerShell — eller bruk **Lymow Tray**-ikonet |
| Linux | kjør `sudo systemctl status lymow` |
| macOS | er Terminal-vinduet med `./lymow` fortsatt åpent? |
| Docker | `docker compose ps` og `docker compose logs --tail 50` |
| Home Assistant | tilleggssiden må si **Startet** |

**2. Når selve vertsmaskinen den?**

```bash
curl -v http://localhost:8787
```

- **Virker lokalt, feiler fra andre enheter** → brannmur eller feil IP → se avsnittet nedenfor.
- **Feiler lokalt også** → sjekk loggene:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / fanen **Logg** i tillegget
  - Se etter `Uvicorn running on http://0.0.0.0:8787` — mangler den linjen, startet den
    aldri, og feilen over den sier hvorfor.

**3. Bruker du Docker, og den virker på `localhost`, men avvises fra telefonen?**
Da bruker du nesten helt sikkert feil compose-fil. Linux/NAS/Pi bruker `docker-compose.yml`;
Docker Desktop på macOS/Windows bruker `docker-compose.desktop.yml`. Se
**[Installer med Docker](Install-Docker-nb)**.

---

## 📱 Virker på datamaskinen, ikke fra telefonen

1. **Riktig adresse?** Bruk datamaskinens **LAN-IP**, ikke `localhost`:
   `ipconfig` (Windows) · `hostname -I` (Linux) · Systeminnstillinger → Wi-Fi → Detaljer (macOS).
2. **Samme Wi-Fi?** Telefoner bytter gjerne stille over til mobilnett, eller til et gjestenett som er
   isolert fra resten av LAN-et.
3. **Brannmur** — den vanlige synderen:
   - **Linux:** `sudo ufw status verbose`; hvis 8787 ikke er tillatt:
     `sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload`
   - **Windows:** godta Docker/Windows-spørsmålet, eller i en PowerShell med administratorrettigheter:
     `New-NetFirewallRule -DisplayName "Lymow Toolkit" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787-8789,8792-8799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 18788-18799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 18788-18799`
     (`.msi`-installasjonsprogrammet legger til disse reglene for deg — har du fjernet dem, legger dette dem tilbake.
     18788-18799 bærer Wi-Fi-kamerabildet til nettlesere på andre PC-er i nettverket ditt.)
   - **macOS:** Systeminnstillinger → Nettverk → Brannmur → tillat innkommende tilkoblinger.

---

## 🔑 Problemer med innlogging

**Klipperen min vises ikke i listen.**
Ni av ti ganger er det **feil region**. Bruk **Logg ut** → **Logg ut av denne enheten** i toppfeltet, og logg så inn
igjen og velg **USA øst (Ohio) — Amerika**, **Europa (Irland)**, **Asia og Stillehavet (Sydney)**, **Asia og Stillehavet (Hongkong)** eller **Asia og Stillehavet (Singapore)** — den regionen Lymow-kontoen din
ble opprettet i.

**Innlogging med Google eller Apple blir ikke fullført.**
- Ser du på fra en **telefon eller en annen datamaskin**? Innloggingsnettleseren kjører på **Toolkit-datamaskinen**,
  så passordbehandleren på telefonen kan ikke fylle ut automatisk — skriv passordet én gang.
- **Apple fra en telefon eller en annen datamaskin:** bruk e-postadressen og passordet til Apple-kontoen din pluss den
  6-sifrede koden. Apples alternativ **Logg på med iPhone** tilbys bare når du logger inn ved selve
  Toolkit-datamaskinen.
- At innloggingsvinduet **lukker seg selv**, er normalt. Gå tilbake til Toolkit-fanen; du er
  som regel allerede logget inn.
- På en **Linux-server uten skjerm** bruker innloggingen en Chromium på selve maskinen. Hvis den ikke kunne installeres,
  bruker du **e-post/passord** i stedet — det trenger ingenting av dette.
- Se **[Første oppstart og innlogging](First-Run-and-Sign-In-nb)**.

**Jeg har glemt dashbordpassordet.**
Bruk **Glemt passordet?** på låseskjermen. Det fjerner passordet så du kan velge et nytt, og av
sikkerhetshensyn logger det også Toolkit ut av Lymow-kontoen din — så ingen kan nå klipperen din med bare
et nytt passord. Du logger inn på Lymow igjen etterpå; kartene, sikkerhetskopiene og innstillingene dine beholdes.

Til du logger inn på Lymow igjen, er planlagte klippinger og sikkerhetsvaktene stoppet.

---

## 🔌 «En annen app bruker denne kontoen» / forbindelsen brytes hele tiden

**Lymow-skyen tillater én tilkobling per konto.** Hvis den offisielle telefonappen, en annen
Toolkit-installasjon (for eksempel en NAS *og* et Home Assistant-tillegg) eller en annen integrasjon er logget inn
samtidig, sparker de hverandre av nett på omgang.

Toolkit oppdager dette og håndterer det på en skånsom måte — den sier fra i toppfeltet, trekker seg tilbake
i stedet for å kjempe om forbindelsen, og registrerer hvert brudd i **Hendelseslogg**. Kommandoer
som lysbryteren tåler et kort brudd i stedet for å feile.

**Løsningen:** kjør **én** Toolkit-instans, og lukk den offisielle Lymow-appen når du ikke
bruker den aktivt.

Toppfeltet skiller også **«kobler til klipperen igjen…»** fra en frisk forbindelse som står uvirksom, så du kan
se forskjell på et reelt problem og et stille et.

---

## 🎯 En sone klippes med feil mønster eller feil innstillinger

Før v1.50.3 kunne en klippestart i det stille slette deler av en sones lagrede innstillinger på
klipperen (klipperen erstatter en sones innstillinger i sin helhet, og Toolkit skrev bare en del av dem) — en
sone med egendefinert vinkel klippet da det globale mønsteret i stedet. v1.50.3 retter skrivingen, men en sone
som allerede var slettet, forblir slettet til den skrives på nytt: **åpne innstillingene for den sonen og
trykk Lagre én gang**. Hendelsesloggen viser da «Soneinnstillinger sendt» og «Soneinnstillinger bekreftet på
klipperen» med alt sonen faktisk kommer til å bruke.

## 📷 Kameraet vil ikke starte

1. **Er klipperen våken?** En klipper som står i ladestasjonen og sover, kan ikke drive kameraet. Vekk den, og prøv
   med klipperen **utenfor ladestasjonen**.
2. **Wi-Fi eller 4G.** Den gratis Wi-Fi-kameraveien virker bare når **Toolkit er på samme
   nettverk som klipperen**. Er den installert et annet sted, bruker kameraet alltid **4G — mobildata**.
   Statuslinjen viser hvilken du er på.

2b. **RUTEREN DIN MÅ TILLATE MULTICAST.** Dette er den aller vanligste årsaken til at «Wi-Fi-kameraet
   aldri kobler til, det faller alltid tilbake til 4G» — og det ser nøyaktig ut som et ødelagt kamera, både i
   Toolkit **og** i den offisielle Lymow-appen. Wi-Fi-kameraet er en **direkte forbindelse mellom
   telefonen/PC-en din og klipperen**, og de to finner hverandre ved hjelp av **multicast** (mDNS). Hvis ruteren
   blokkerer eller beskjærer multicast mellom trådløse enheter, kan de aldri møtes, så bildet starter aldri.
   Sjekk disse på ruteren (navnene varierer mellom merker):

   | Innstilling | Sett den til |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** (slå på) |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** (slå på) |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable (slå på) |

   Et eksempel som virker (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable,
   IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **Å slå IGMP Snooping AV ødelegger
   Wi-Fi-kameraet** — det må være PÅ, sammen med multicast routing.

   Sørg også for at klipperen og telefonen/PC-en din er på **samme nettverk** — ikke et gjeste- eller
   IoT-nettverk, som de fleste rutere med vilje isolerer fra alt annet.

   Det er ingenting galt med klipperen eller Toolkit når dette skjer: **4G fortsetter å virke** fordi
   den går ut via skyen i stedet for på tvers av ditt eget nettverk.

2c. **Et SVAKT Wi-Fi-signal er et annet problem.** Hvis Toolkit sier *«WiFi svakt (… dBm)»* med en måling på eller under **-75 dBm**, hjelper ingen ruterinnstilling — klipperens eget
   Wi-Fi er for svakt til å bære en videostrøm fra der den står. Flytt klipperen nærmere, sett opp
   et tilgangspunkt / en forsterker nær plenen, eller bruk 4G for kameraet. (Telemetri og kommandoer er
   små og klarer seg over en svak forbindelse lenge etter at videoen har stoppet.)
3. **Tvinge valget.** Kontrollen **Kameraforbindelse** (Auto / WiFi / 4G) lar deg velge. Hvis
   klipperen bare går på mobilnett, setter du den til **4G**. Valget gjelder per klipper og deles av
   Fjernstyring-fanen, kameraet i Oversikt og rutenettet, på alle enheter du logger inn fra.
3b. **Et avvist bilde sier hvorfor.** Når Toolkit ikke vil vise et WiFi-bilde, oppgir statusen
   årsaken — for eksempel at klipperen ikke har rapportert sin egen adresse ennå og at skyens oppføring for den
   tilhører en annen klipper — og den prøver igjen av seg selv så snart klipperen svarer.
   Det generelle rådet om «samme nettverk / multicast» vises bare når ingenting svarte i det hele tatt.
3c. **«WiFi gjennom Toolkit» er reléet** (v2.1.8). Borte fra hjemmet, via Home Assistant eller Nabu Casa, eller når
   den direkte forbindelsen ikke ble opprettet, henter Toolkit kameraet over hjemmenettverket ditt og videresender det til deg.
   Hvis det blir avvist, viser statusen Toolkits egen årsak —
   for eksempel at datadisken er full (Toolkit oppgir hvor mye ledig plass det er). En iPhone som viser **«Trykk for
   å starte direktebildet»**, betyr at telefonen selv blokkerte autoavspilling (Strømsparingsmodus): trykk på den. En
   Windows-PC, iPhone eller iPad på en vanlig `http://`-side dekoder reléet med Toolkits egen dekoder inne på siden
   *(v2.9)*, over samme tilkobling som siden — ingen ekstra port å åpne.
4. **Den prøver igjen én gang av seg selv** på 4G, og sier så tydelig at den ikke kunne starte, i stedet for å
   snurre i det uendelige. En strøm som faller ut midt i, sier **«Forbindelse mistet · venter…»**.
5. **På macOS eller Linux før v1.44.0 virket Wi-Fi-kameraet aldri i det hele tatt.** En komponent det
   trenger (ffmpeg), var ikke installert, så det falt i det stille tilbake til **4G — mobildata**, i hver
   økt. Oppdatering løser det — og fra v1.50.2 brukes ikke ffmpeg i det hele tatt: Wi-Fi-kameraet kjører på
   et mye mindre hjelpeprogram (go2rtc) som installasjonsprogrammet setter opp for deg, og det sier fra hvis det ikke kan.
6. **På macOS installerer du med `sudo`.** Uten det kjører Toolkit som en vanlig bakgrunnsapp,
   og macOS hindrer slike i å nå enheter på ditt eget nettverk — kameraet feiler med
   **«No route to host»** selv om klipperen kan nås. Se
   **[Installer på macOS](Install-macOS-nb)**.

Fra v1.44.0 sier Toolkit *hvorfor* kameraet feilet i stedet for alltid å skylde på Wi-Fi — en manglende
komponent, en klipper som ikke kan nås, og en avvist strøm gir nå ulike meldinger.

Se **[Fjernstyring-fanen](Remote-Tab-nb)**.

---

## 🌍 QR-koden viser bare den lokale IP-adressen min

Telefonskjermen viser `http://192.168.x.x:8787`, og lenken utenfra dukker aldri opp.

Lenken utenfra trenger et lite hjelpeprogram. Det følger med på Windows, Docker og Home Assistant,
og lastes ned når du installerer på **Linux eller macOS** — så hvis den nedlastingen ikke ble fullført, kunne tilgang
utenfra aldri starte. Før **v1.46.3** sa ingenting fra om det, og derfor så det ut som om
lenken bare var treg.

**Oppdater til v1.46.3 eller nyere.** Toolkit installerer hjelpeprogrammet selv ved oppstart og hver gang du
slår tilgang utenfra på igjen, sjekker at det virker før det brukes, og telefonskjermen forteller nå
om det lastes ned eller hvorfor det ikke kan starte. Det er ingenting å installere for hånd.

To andre ting verdt å sjekke: du må være **logget inn på Lymow-kontoen din** for at lenken skal
opprettes, og bryteren **Tilgang utenfra** (ved siden av QR-knappen) må være på. Alle detaljer i
**[Fjerntilgang og telefonen din](Remote-Access-and-Phone-nb)**.

---

## 🔁 Merket for Tilgang utenfra blinker mellom Starter og Tjenesten kjører ikke

Merket ved siden av bryteren **Tilgang utenfra** veksler mellom ⌛ Starter og ❌ Tjenesten kjører ikke med noen
sekunders mellomrom, men mower-xxxx-adressen åpnes likevel på telefonen.

Før **v2.7.0** beholdt reléet bare én nøkkel per Lymow-konto. Med to Toolkit-installasjoner logget inn på samme
konto — et Home Assistant-tillegg og en PC, eller en ny PC mens den gamle fortsatt kjører — kastet hver av dem den
andre av reléet omtrent hvert 30. sekund, og adressen din virket fra den som holdt den akkurat i det
øyeblikket. Toolkit-installasjonen som blinket, var den som ble avvist.

**Oppdater til v2.7.0 eller nyere.** Begge Toolkit-installasjonene forblir nå registrert, og merket sier hva som faktisk
skjer: **Nøkkelen ble avvist av reléet — registrerer på nytt** retter seg selv i løpet av omtrent 30 sekunder; **Adressen brukes
av en annen Toolkit på denne kontoen** betyr at den andre Toolkit-installasjonen holder adressen din (bare én kan det om
gangen, og denne sjekker igjen hvert 30. sekund); **Reléet er utilgjengelig** betyr at denne datamaskinen ikke når
reléserveren akkurat nå. Hvis du bare mente å kjøre én Toolkit, logger du ut av — eller avinstallerer — den du ikke
bruker lenger. Alle detaljer i **[Fjerntilgang og telefonen din](Remote-Access-and-Phone-nb)**.

---

## 🗓️ En planlagt klipping ble ikke kjørt

I rekkefølge etter sannsynlighet:

1. **Toolkit kjørte ikke** — datamaskinen av, i dvale, tjenesten stoppet, containeren nede.
   Tidsplaner utløses fra *datamaskinen din*. Dette er den vanligste årsaken.
2. **Tidssone** — **Innstillinger → Tidssone** (en egen seksjon siden v1.45.0); tidsplaner utløses på
   den lokale tiden, ikke i tidssonen til nettleseren eller maskinen som kjører Toolkit.
3. **Klipperen kunne ikke starte** — i ladestasjonen med en feil, lavt batteri, eller regn med «Klipp i regn»
   av.
4. **En kjedet oppgave samme dag** ventet fortsatt på at forrige klipping skulle bli ferdig.
5. **Konkurranse om forbindelsen** — se avsnittet ovenfor.

**Hendelseslogg** i **[Avanserte data](Advanced-Data-Tab-nb)** sier hvilken det var.

---

## 🌱 Friskhet / Kalender ser feil ut eller er treg

**Det tar litt tid første gang den åpnes.** Den leser din **faktiske** klippehistorikk fra
Lymow-skyen, side for side. Den varmes opp så snart du kobler til, og mellomlagrer etterpå. Lar du
Toolkit kjøre, holdes den varm.

**En sone jeg har klippet, er fortsatt rød.** Friskhet godskriver bare soner som en **fullført** klipping faktisk
rapporterte å ha klippet — den gjetter aldri. En avbrutt klipping, eller en klipping som ikke rapporterte noen soneliste,
farger ingenting. Dette er med vilje: en for optimistisk grønnfarge er verre enn en utdatert rød.

**Alt er grønt / alt er rødt.** Sjekk dagstersklene dine i
**[Innstillinger](Settings-Tab-nb)**, og prøv å slå **Avansert** av og på (som tar med alle klipperne på
kontoen). Ser det fortsatt tydelig feil ut, er det verdt å
[rapportere](Reporting-Bugs-and-Security-nb).

---

## 🖌️ Fargen for klippet område ser feil ut

- **Nesten ingenting farget, selv om fremdriften sier 50-60 %?** Det var en feil, rettet i
  **v1.45.1** — [oppdater](Updating-nb). Før det tegnet Toolkit klipperens rapport som et tynt
  spor av punkter i stedet for områdene den beskriver, så bare smale striper ble fylt ut og den
  åpne plenen så urørt ut.
- **Fargen ser mye tynnere ut enn før?** Det er med vilje, fra **v1.45.2**. Den ble tidligere
  tegnet omtrent fire ganger for bred — et bånd på omtrent 1,7 m for en klipper som klipper 16 tommer (41 cm) — noe som
  dekket over hull. Nå tegnes den med klipperens faktiske klippebredde, så glemte striper og overlapp vises
  ærlig. Selve det utfylte klippede området er uendret; det kommer rett fra klipperen.
- **Grønt overalt bortsett fra noen flekker inne i en sone?** De flekkene er riktige — klipperen
  rapporterer bitene den måtte hoppe over (hindringer, terreng den ikke nådde), og Toolkit viser
  dem i stedet for å late som om sonen er helt dekket.
- **En ferdig sone viser nå hull der den før ble helt grønn?** Det er med vilje, fra
  **v1.48.2**. Når en sone ble ferdig, ble hele formen tidligere fylt ut, noe som farget over terreng
  klipperen aldri faktisk nådde. Kartet viser nå bare det klipperen rapporterte å ha klippet, så en
  ferdig sone kan se flekkete ut — og der den gjør det, er plenen også flekkete.
- Den viser den **gjeldende klippeøkten** og **tømmes automatisk når en ny klipping starter** —
  fra Toolkit, den offisielle appen eller en tidsplan.
- **🗑️-knappen** sletter den permanent til du klipper igjen; slettingen overlever omstarter.
- Å slå av bryteren **Klippet** **skjuler** den bare — registreringen fortsetter.
- Farging skjer bare der klipperen faktisk klipper, så kanaler vises blå og forbudssoner
  forblir tomme. Det er riktig, ikke en feil.

---

## ⏸️ Klipperen tar pause hele tiden (eller aldri)

**Den tar pause hele tiden på ett sted.** Det stedet forteller deg noe reelt — sjekk
**[Varmekart for forbindelsen og presisjonsvarmekart](RTK-and-Link-Heat-Maps-nb)** for det. Hvis klipperen faktisk følger
sporet fint der på kameraet, setter du den sonen eller kanalen til **Bare ved fullt brudd (ignorer svak)** eller **Pause aldri
her** (forbindelsesvakt), eller gir den en løsere presisjonsgrense. Sett det for *akkurat det stedet*, ikke globalt.

**Den tar pause i det øyeblikket en klipping starter, selv med «Hopp over nær ladestasjonen» satt.** Rettet i v1.41. To
separate feil: innstillingen ble aldri brukt ved ladestasjonen, og verdien til presisjonsvakten ble aldri
lagret, så den ble nullstilt til 0 ved hver ny tilkobling og omstart. Oppdater, og sjekk så at verdien fortsatt er der
etter en omstart.

**Den vil ikke forlate ladestasjonen.** Hvis ladestasjonen står i en garasje, en låve eller tett inntil huset, er
fix-en og radioforbindelsen begge dårlige akkurat der. Siden v2.14.11 hopper presisjonsvakten av seg selv over ladestasjonskanalen og
utkjøringen fram til første gode fix; for alt utover det, eller for forbindelsesvakten, skrur du opp **Hopp over nær
ladestasjonen** — begge vaktene har en, opptil 15 m.

**Jeg gjenopptar den, og den tar pause igjen med en gang.** Før v2.14.11 pauset RTK-vakten en klipper du nettopp hadde gjenopptatt, mens
fix-en fortsatt var dårlig — også fra den offisielle appen. Siden v2.14.11 får et gjenopptak vakten til å tre tilbake til signalet har
vært bra igjen; oppdater.

**Den tok pause sekunder etter at den forlot ladestasjonen med «Bare GPS» på skjermen, og den offisielle appen sa
Fast.** Før v2.2.2 vurderte presisjonsvakten bare klipperens posisjoneringsflagg, og det flagget
viser Bare GPS i 5 til 30 sekunder etter hver avreise mens RTK-mottakeren forblir Fast med
centimeterpresisjon. Siden v2.2.2 kommer vurderingen fra begge målingene, så oppdater. Hvis det fortsatt
skjer, åpner du RTK-loggene: en rad med **Fix-kv.** 1 og **RTK** 2 er det blippet, bekreftet av
mottakeren; en rad med **Fix** 0 eller 1 og **RTK** 0 er et reelt tap av fix på det stedet.

**Jeg satte en løs grense, og den tar fortsatt pause.** På versjoner før v1.39 fikk en svært dårlig måling
Toolkit til å vurdere det meste av eiendommen samtidig og bruke den strengeste grensen den fant noe sted, så en
løs grense satt for akkurat det stedet kunne aldri tre i kraft. Oppdater. Sjekk også at ingenting som *overlapper*
det stedet, har en strengere innstilling — den strengeste gjelder alltid.

**Den tar aldri pause.** Bekreft at hovedbryteren for vakten er på i ⚙️-vinduet, og at Toolkit
faktisk kjører — vaktene virker bare mens den gjør det.

**Tilfeldige pauser, begge RTK-vaktene av, ingenting fra den offisielle appen, Gjenoppta virker alltid.** Det var
motstandsregelen. Klipperen rapporterer «sitter fast — frigjør seg» hver gang den rygger og snur for å komme forbi
noe, og alle versjoner før v2.2.3 satte den på pause i samme øyeblikk den tilstanden dukket opp — og avbrøt en
manøver klipperen ville ha fullført på egen hånd — og med Autogjenopptak av ble den så stående Pauset uten
feilkode (og dermed uten varsel i appen). Steder med dårlig RTK gjør det verre: klipperen svinger ut og sklir mer
der. Siden v2.2.3 gir regelen klipperen **30 sekunder** til å komme seg løs først, slik den offisielle
appen gjør. Oppdater, og åpne så hendelsesloggen: hver **Klipping pauset**-linje (🟡) sier **hvem som satte den på pause**
— Toolkit (og hvilken regel, vakt eller knapp), eller «IKKE beordret av Toolkit», som betyr at
klipperen tok pause selv eller at en annen app gjorde det. Siden v2.8.0 sier hver start (🟢) og hvert gjenopptak (🟣) det samme. Den linjen er det første du skal lese ved enhver pause du ikke
ventet.

## 🎮 Fjernstyring avsluttet klippingen min

Rettet i v1.41. Å forlate manuell styring avbrøt tidligere klippingen og forkastet fremdriften. Nå
**pauses** klippingen i stedet, så du trykker **Gjenoppta** og den fortsetter.

Siden v2.2.3 skjer den pausen bare når klipperen virkelig var under fjernstyring. Home Assistants
handlinger for stopp, ladestasjon og avbryt tar også klipperen ut av fjernstyringsmodus for sikkerhets skyld, og før v2.2.3 satte det
steget en klipper som bare klippet, på pause. Hendelsesloggen sier enten **Forlot fjernstyring — klippet pauset (ikke avbrutt), trykk Gjenoppta**
eller **Forlot fjernstyring — klippet ble ikke pauset**.

**Fra v2.8.2** er det bare når du forlater **Fjernstyring-fanen** at en klipper tas ut av fjernstyring — å bytte mellom de
andre fanene gjør det ikke lenger, så en klipper noen kjører fra den offisielle appen, får være i fred. En klipper som
Toolkit satte i fjernstyring og så forlot (siden ble lukket, telefonen låst, nettverket falt ut),
tas ut av den etter omtrent ett minutt: **Forlot fjernstyring — ingenting kjørte den eller så på kameraet (siden som styrte den, er borte)**,
og en pågående klipping pauses, aldri avbrytes.

## 🔒 «Oppdateringssjekken mislyktes — certificate verify failed»

Rettet i **v1.48.2**. Er du på en tidligere versjon, må du oppdatere for hånd én gang (hent
installasjonsprogrammet fra [siste utgivelse](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest));
etter det virker oppdateringer i appen som normalt.

Toolkit kunne logge inn, vise klipperen og kjøre perfekt, men likevel ikke klare å se etter eller installere
oppdateringer på grunn av en sertifikatfeil — og dens egen melding antydet lite hjelpsomt at et antivirusprogram eller en proxy
hadde skylden. Som regel var det ingen av dem. Ulike deler av Toolkit sjekket internettsertifikater
mot ulike lister, og delen som håndterte oppdateringer, brukte en som er tom på enkelte installasjoner.
Alle tilkoblinger bruker nå den samme verifiserte listen, **lagt til det datamaskinen din allerede
stoler på**, så ingenting som virket før, slutter å virke.

Hvis arbeidsplassen din eller antivirusprogrammet faktisk inspiserer sikre tilkoblinger, finnes sertifikatet deres ikke i
noens standardliste. Lagre det sertifikatet i en fil, og sett **`LYMOW_CA_BUNDLE`** til stien til filen:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"` og start så
  Lymow-tjenesten på nytt.
- **Linux/macOS:** legg til `LYMOW_CA_BUNDLE=/path/to/root.pem` i tjenestens miljø og start den på nytt.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem` med filen inne i den monterte `./data`.

Hvis filen ikke kan leses, sier Toolkit fra i stedet for å ignorere den i det stille.

---

## ⚙️ En innstilling blir ikke værende

- **Kartinnstillinger krever en klipper som står stille.** Klippevinkel, sporavstand, klipperekkefølge, kantrunder og
  lignende skrives inn i kartet, og klipperen må ikke klippe.
- **Sjekk hvor du lagret.** Ingenting valgt = **alle soner**. Soner valgt = Lagre spør
  **Valgte soner** (bare de sonene) eller **Alle soner** (alle sonene). Hvis en innstilling ser ut til å «gå tilbake»,
  ser du kanskje på en annen sone enn den du lagret. Se **[Klippeinnstillinger forklart](Cutting-Settings-Explained-nb)**.
- **Innstillinger per sone lagres på klipperen**, så de gjelder enten Toolkit
  kjører eller ikke. **Skann kartkonfigurasjon (sporavstand osv.)** (Avanserte data → Feltskanning av fastvare) viser, for hver sone, hva den lagrer selv
  og hva den kommer til å klippe med.
- Hver skriving til kartet blir **lest tilbake og bekreftet**. Hvis den ikke ble tatt i bruk, sier Toolkit fra
  i stedet for å påstå at den lyktes.

---

## 🪟 Windows Defender flagget installasjonsprogrammet

Det gamle usignerte **`.exe`**-installasjonsprogrammet kunne utløse en falsk positiv (ofte `Trojan:Script/Wacatac.H!ml`), et kjent
særtrekk ved maskinlæring som rammer usignerte installasjonsprogrammer i hele bransjen. `.exe` publiseres ikke lenger: last ned
**`.msi`**, som Defender lar være i fred. Se **[Installer på Windows](Install-Windows-nb)**.

---

## Versjonen viser 0.0.0

Noe gikk galt med installasjonen eller byggingen av containeren. Installer på nytt fra
[siste utgivelse](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest), og hvis
det vedvarer, [rapporter det](Reporting-Bugs-and-Security-nb).

---

## Står du fortsatt fast?

1. Hent **versjonen** din (toppfeltet) og **Hendelseslogg** — **⬇️ Last ned (.txt)** — fra
   **[Avanserte data](Advanced-Data-Tab-nb)**.
2. Spør i [Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/), eller åpne en
   [sak](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose).
3. **Ikke lim inn** kontoinnloggingen din eller rå kart-/GPS-data noe offentlig sted.
