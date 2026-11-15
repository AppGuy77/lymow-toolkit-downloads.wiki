🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt) · [🇨🇳 简体中文](FAQ-zh) · [🇵🇱 Polski](FAQ-pl) · [🇭🇷 Hrvatski](FAQ-hr) · [🇸🇮 Slovenščina](FAQ-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](FAQ-ms) · [🇮🇳 தமிழ்](FAQ-ta)

# Vanlige spørsmål

## Det grunnleggende

**Hva er dette?**
Et gratis tilleggsdashbord for Lymow One. Du kjører det på din egen datamaskin; det logger inn
med Lymow-kontoen din og styrer den ekte klipperen din — og i tillegg får du en planlegger, en kalender
over klippehistorikken, et friskhetskart, varmekart for RTK og radioforbindelsen, og automatiske sikkerhetsvakter.

**Er det laget av Lymow?**
Nei. Det er et uavhengig fellesskapsprosjekt — **ikke tilknyttet, godkjent av eller støttet av
Lymow**. Ikke spør Lymows kundestøtte om det.

**Koster det noe?**
Nei. Det er gratis og åpen kildekode (GNU AGPL v3).

**Erstatter det den offisielle appen?**
Nei — det utfyller den. Noen ting, for eksempel fastvareoppdateringer, gjøres fortsatt i den offisielle appen. Kartredigering
virker i begge: fra v2.11.0 kan Toolkits **[Fjernstyring-fane](Remote-Tab-nb)** gi nytt navn til, slette, slå sammen og dele
soner, og med **✏️ Rediger kart** lager den soner, forbudssoner og kanaler ved at du kjører klipperen.

**Mister jeg garantien?**
Det snakker med klipperen din på samme måte som den offisielle appen, med din egen konto. Men du er
selv ansvarlig for å følge garantivilkårene og lokale lover. Se
**[Sikkerhet og ansvarsfraskrivelse](Safety-and-Disclaimer-nb)**.

---

### Kan jeg bruke Toolkit på mitt eget språk?

Ja. Innstillinger → **Språk** tilbyr 24 språk, og innloggingsskjermen har samme velger.
Valget lagres på serveren, så alle enheter som åpner Toolkit, følger det. Wikisider
som finnes på ditt språk, lenkes fra 📚-knappen på ditt språk; sider som ikke er oversatt ennå,
åpnes på engelsk. Se [Innstillinger](Settings-Tab-nb#-språk-).

## Drift

**Må datamaskinen min være på hele tiden?**
**Ja, for alt som skjer automatisk.** Planlegging, sikkerhetsvaktene, varmekartene og innsamlingen av historikk
kjører alle fra datamaskinen din. **Nettleserfanen trenger ikke være åpen** — men
programmet må kjøre.

**Hvilken maskin er best å kjøre det på?**
Noe som alltid er på og er stillegående: en Raspberry Pi, en NAS eller Home Assistant. En stasjonær PC fungerer
fint hvis du ikke setter den i dvale.

**Må det være på samme nettverk som klipperen?**
**Nei** — alt går gjennom skyen. Det **eneste** unntaket er den gratis Wi-Fi-veien for kameraet.
Installerer du det et annet sted, bruker kameraet alltid **4G/mobildata**. Se
**[Fjernstyring-fanen](Remote-Tab-nb)**.

**Kan jeg kjøre det på to datamaskiner samtidig?**
Egentlig ikke — Lymow-skyen tillater **én tilkobling per konto**, så to installasjoner (eller én
installasjon pluss den offisielle appen) vil bytte på å sparke hverandre ut. Velg én.

**Fungerer det med flere klippere?**
Ja. Velg klipperen øverst på siden. Kartet til hver klipper holdes strengt atskilt, så en kommando
aldri kan treffe feil klipper.

**Hvilke regioner støttes?**
USA øst (Ohio) — Amerika, Europa (Irland), Asia og Stillehavet (Sydney), Asia og Stillehavet (Hongkong) og Asia og Stillehavet (Singapore) — velg den Lymow-kontoen din hører til.

---

## Sikkerhet og styring

**Kan den klippe mens jeg er borte?**
Ja — det er det planlegging er til for. Men les
**[Sikkerhet og ansvarsfraskrivelse](Safety-and-Disclaimer-nb)**: en robot med kniver som går uten tilsyn, er
ditt valg og ditt ansvar.

**Hva skjer hvis internett faller ut midt i en klipping?**
Klipperen fortsetter å klippe — den er selvgående. Det som stopper, er Toolkits *overvåking*: vaktene
kan ikke pause den, og du kan ikke se den. Når forbindelsen kommer tilbake, kobler Toolkit seg til igjen
og henter inn historikken.

**Vil knivene snurre hvis kameraet faller ut under fjernstyring?**
Nei. Manuell knivrotasjon i Fjernstyring-fanen er bare tillatt **mens et levende kamerabilde
kommer inn**, og det håndheves av Toolkit selv. Mister du videoen, stopper knivene. Vanlig
selvgående klipping påvirkes ikke.

**Kan den stoppe klipperen hvis GPS-en blir dårlig?**
Ja — det er **RTK-presisjonsvakten**, med en egen **forbindelsesvakt** for når radioforbindelsen
til basestasjonen faller ut. Se
**[Sikkerhetsvakter](Safety-Guards-and-Auto-Recovery-nb)**.

---

## Funksjoner

**Hvorfor vises knivhastigheten som Eco/Standard/Power/Turbo i stedet for o/min?**
Fordi det er det klipperen faktisk godtar — fire nivåer. Tidligere versjoner tilbød et o/min-tall
som klipperen kuttet til maksimum, noe som betydde at kniven gikk på **Turbo hele tiden**.
Å vise navnene er ærlig. Det *målte* turtallet finner du i diagnostikken under
**[Avanserte data](Advanced-Data-Tab-nb)**.

**Kan jeg endre klippehastigheten under en klipping?**
Ja, fra v2.13: mens et klipp pågår, viser **Klipperinnstillinger** et panel **Bare dette klippet** — klippehøyde,
klippehastighet og knivhastighet for det pågående klippet, uten å røre de lagrede soneinnstillingene dine. Trykker du Bruk mens
klipperen klipper, setter den seg på pause, gjør endringen og fortsetter; panelet sier om klipperen godtok den.

**Hvorfor står det «presisjon» og ikke «nøyaktighet»?**
Fordi det er to forskjellige ting, og tallet klipperen rapporterer, er det første. **Presisjon**
er hvor sikkert klipperen mener den kjenner posisjonen sin — tallet ±0,02 m. **Nøyaktighet** er hvor
nær den posisjonen faktisk er der maskinen virkelig står. Du kan være ekstremt presis og
helt feil: en sikker posisjonsbestemmelse som bommer med tre fot (ca. 0,9 m), er presis og unøyaktig. Toolkit
ser bare klipperens eget presisjonsestimat, så det er det den kaller det.

**Kan jeg stille inn vaktene forskjellig i ulike deler av hagen?**
Ja — begge to, per sone og per kanal. Presisjonsgrensene kan være løsere på åpne flater og
strengere ved en vei; forbindelsesvakten kan få beskjed om å se bort fra svake forbindelser, eller ikke pause i det hele tatt, i en
bekreftet LoRa-dødsone der klipperen følger sporet fint med kameraet. Der soner overlapper, vinner den
strengeste innstillingen. Se **[RTK- og forbindelsesvarmekart](RTK-and-Link-Heat-Maps-nb)**.

**Ladestasjonen min står i en garasje, og klipperen vil ikke kjøre ut. Hva stiller jeg inn?**
Siden v2.14.11 lar presisjonsvakten den allerede være i fred på ladestasjonskanalen og på utkjøringen fra ladestasjonen
fram til første gode fix. Stopper den likevel, skrur du opp **Hopp over nær ladestasjonen** — det finnes for både presisjonsvakten
og forbindelsesvakten, opptil 15 m. Innenfor den radiusen holder vaktene seg i ro, og det er riktig: Lymows egen dokking og
utkjøring bruker kameraet, ikke satellittposisjonen.

**Jeg åpnet et innstillingsvindu bare for å se, og nå er innstillingene mine endret.**
Bruk **Avbryt** i stedet for Ferdig — hvert innstillingsvindu har en, og den setter alt tilbake nøyaktig
slik du fant det, inkludert kartfarger og bryterne for kartlag. (Disse vinduene tar i bruk endringer med en gang
slik at forhåndsvisningen av kartet oppdateres mens du drar, og det er derfor Avbryt finnes.)

**Hvorfor forblir en sone rød i Friskhet selv om jeg har klippet den?**
Friskhet teller bare soner som en **fullført** klipping faktisk rapporterte at den klippet. Den
gjetter aldri. En avbrutt klipping teller ikke.

**Hvorfor er satellittbildet forskjøvet i forhold til sonene mine?**
Satellittbilder bommer ofte med noen fot (en meter eller så). Bruk **🔓 Lås opp flyfoto** for å dra
*bildet* på plass — **sonene dine flytter seg aldri**. Justeringen er én innstilling per sted og
bildeleverandør, felles for alle klippere der, alle nettlesere og kameraets minikart. Med to eller flere RTK-baser
får hver base sin egen: **Innstillinger → Flere RTK → Juster flyfoto** *(v2.8.0)*.

**Kan jeg klippe soner fra to forskjellige kart i én kjøring?**
Ja — **Bruk flere kart**. Begge kartene må ha samme ladestasjon og RTK-base. Den offisielle appen
kan ikke gjøre dette i det hele tatt.

**Kan jeg gi nytt navn til en sone uten Bluetooth?**
Ja, via skyen, og Toolkit leser kartet tilbake for å bekrefte at det ble tatt i bruk. Det nye navnet
vises også i den offisielle appen. Fra v2.11.0 kan **[Fjernstyring-fanen](Remote-Tab-nb)** også slette, slå sammen og dele
soner, og **✏️ Rediger kart** lager nye soner, forbudssoner og kanaler og tegner grenser på nytt ved at du kjører
klipperen med livebildet — alt uten Bluetooth.

**Støtter det klipping bare av kanten eller bare av midten?**
Klipperekkefølge tilbyr **Midten først**, **Kanten først** og **Bare midten**. Se
**[Klippeinnstillinger](Cutting-Settings-Explained-nb)**.

**Kan jeg eksportere dataene mine?**
Ja — RTK-logger eksporteres til CSV/TXT, Hendelsesloggen har **📋 Kopier** og **⬇️ Last ned (.txt)**, og **Innstillinger → Sikkerhetskopiering
og gjenoppretting → Last ned innstillinger** lagrer alle innstillinger pluss den klippede fargen, friskhetsregisteret og varmekartene i én
fil. Kartsikkerhetskopier er gjenopprettingspunkter som oppbevares i Lymow-kontoen din (**Innstillinger → Kart**).

---

### Hvorfor bytter Wi-Fi-kameraet mitt alltid til 4G?

Nesten alltid på grunn av **multicast-innstillingene i ruteren**. Wi-Fi-bildet går rett fra
telefonen/PC-en din til klipperen, og de to finner hverandre via multicast — så hvis ruteren blokkerer det,
møtes de aldri, og kameraet faller tilbake til 4G (som går gjennom skyen i stedet).

Slå **begge** disse PÅ: **multicast-ruting** (vanligvis LAN → IPTV) og **IGMP Snooping**
(vanligvis Trådløst → Profesjonelt). Slår du av IGMP Snooping, slutter Wi-Fi-kameraet å virke.

Du vet at dette er årsaken når **Wi-Fi-kameraet i den offisielle Lymow-appen også svikter** — det
trenger det samme. Detaljer og et eksempel som fungerer: **[Feilsøking](Troubleshooting-nb)**.

Siden v2.1.8 prøver Toolkit sitt eget relé først («WiFi gjennom Toolkit»: Toolkit henter kameraet
over hjemmenettverket ditt og sender det videre til deg), så en ruter som blokkerer multicast, gir vanligvis likevel et
WiFi-bilde — 4G er bare siste utvei.

## Personvern og sikkerhet

**Hvor havner påloggingsopplysningene mine?**
Hos Lymow-skyen, på samme måte som med den offisielle appen. De lagres på **din** maskin. Ingen
andre mottar dem.

**Blir dataene mine sendt noe sted?**
Ingen analyse fra tredjeparter, ingen telemetri til prosjektet. Kartet, historikken og innstillingene dine blir liggende i
Toolkits datamappe på datamaskinen din.

**Er fjernlenken trygg?**
Den gjør dashbordet ditt tilgjengelig fra internett, beskyttet av dashbordpassordet ditt. Bruk et sterkt,
unikt passord, eller hold deg til tilgang via LAN/VPN. Den er på som standard; slår du **Tilgang utenfra** av (i linjen øverst på
dashbordet), stenges lenken, den skjules ikke bare. Se
**[Fjerntilgang](Remote-Access-and-Phone-nb)**.

**Hvorfor varslet Windows Defender om .exe-filen?**
En falsk positiv for et usignert installasjonsprogram. `.exe` publiseres ikke lenger — **`.msi`** er installasjonsprogrammet for Windows,
og Defender lar det være i fred. Detaljer i **[Installer på Windows](Install-Windows-nb)**.

---

## Oppdateringer og støtte

**Hvordan oppdaterer jeg?**
Last ned på nytt fra [siste utgivelse](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)
og installer over den gamle. Dataene dine beholdes. Se **[Oppdatering](Updating-nb)**.

**Hvordan finner jeg ut hva som er endret?**
**[Versjonshistorikk](Release-History)** — skrevet på enkelt språk.

**Hvor får jeg hjelp?**
[Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/) for spørsmål,
[saker](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose) for feil, og
et [privat sikkerhetsvarsel](https://github.com/AppGuy77/lymow-toolkit-downloads/security/advisories/new)
for sikkerhetsproblemer. Se **[Melde feil og sikkerhetsproblemer](Reporting-Bugs-and-Security-nb)**.

**Kan jeg bidra eller be om en funksjon?**
Ja — opprett et
[funksjonsønske](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose).
Tilbakemeldinger fra virkeligheten om **feilgjenoppretting** er spesielt verdifulle: hvilken feilkode, og hva som
skjedde.
