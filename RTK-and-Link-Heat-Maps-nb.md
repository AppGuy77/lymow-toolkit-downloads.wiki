🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt) · [🇨🇳 简体中文](RTK-and-Link-Heat-Maps-zh) · [🇵🇱 Polski](RTK-and-Link-Heat-Maps-pl) · [🇭🇷 Hrvatski](RTK-and-Link-Heat-Maps-hr) · [🇸🇮 Slovenščina](RTK-and-Link-Heat-Maps-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](RTK-and-Link-Heat-Maps-ms) · [🇮🇳 தமிழ்](RTK-and-Link-Heat-Maps-ta)

# Varmekart for RTK og forbindelse

To uavhengige varmekartlag på kartet, hvert med sine egne ⚙️-innstillinger. Vis det ene, begge eller ingen. De finnes 🧰 bare i Toolkit, de bygges opp fra **hvert klipp du gjør**, og de gir **ingen ekstra skybruk** — dataene strømmer allerede inn.

De svarer på to forskjellige spørsmål, og å vite hvilket som er hvilket sparer deg for mye gjetting.

## 🛰 Flere RTK-baser *(v2.7.1)* 🧰

Hvis du bruker **mer enn én RTK-basestasjon** — en ekstra for en fjern del av eiendommen, eller en base du flytter mellom flere steder — ble hvert lagrede kart målt opp mot **én bestemt base**. Klipperen registrerer ikke hvilken, så en gjenoppretting av et kart kunne la klipperen bli bundet til feil base: da ville den klippe **forskjøvet med avstanden mellom de to basene**, gi en feil om at basen ikke stemmer, og tegne varmekartene på feil sted.

**Innstillinger → Flere RTK** løser det:

- Den viser **basene** dine. Den klipperen melder, står der allerede — gi den et **navn** du kjenner igjen (serienummerfeltene er brede nok til å lese). Legg til de andre med serienummer og navn.
- Den lar deg **knytte hvert lagrede kart til en base**. Alle kart du **sikkerhetskopierer fra Toolkit** blir merket med basen de ble laget på, så det fylles ut av seg selv; eldre kart stiller du inn én gang for hånd.
- Ved en **gjenoppretting**, og ved **hvert bytte i en kjøring med flere kart**, **binder Toolkit kartets base før klipperen begynner å klippe**, slik at posisjonen og begge varmekartene stemmer.
- Basen byttes bare **når klipperen står i ladestasjonen** *(v2.8.0)*: en gjenoppretting borte fra ladestasjonen avvises med en melding, og en kjøring med flere kart sender klipperen hjem først — å bytte base ute på plenen kunne plassere den utenfor kartet sitt.
- **Flyfoto per base** *(v2.8.0)*. Hver base legger kartene dine litt forskjellig på satellittbildet, så hver base får sin **egen justering av flyfotoet for hver flyfotoleverandør**. Hver baserad viser om den er justert for leverandøren på skjermen, og **Juster flyfoto** sikkerhetskopierer klipperens nåværende kart, laster inn et av kartene til den basen (klipperen i ladestasjonen) og åpner kartet ulåst med et banner: dra bildet på plass og trykk **🔒 Lås flyfoto**. Deretter tilbyr den neste base, eller å legge tilbake det vanlige kartet ditt. Når du bytter base, byttes justeringen av seg selv — også i Flåtemodus, der flyfotoet følger den valgte klipperens base og omrissene til alle de andre klipperne flyttes tilsvarende. En base du ikke har justert, bruker stedets justering; den du hadde før v2.8.0, beholdes for basen klipperen sto på.
- Denne siden viser hver bases **fulle serienummer**; hendelsesloggen viser bare de siste 4 tegnene.
- Et kart **uten tilknyttet base** beholder basen klipperen er på nå — ingenting endres for en hage med én base, der du aldri trenger denne siden i det hele tatt.

Dette handler bare om *hvilken* base klipperen lytter til. Hvor den basen *kan nås*, viser kartet **Varmekart for forbindelsen** nedenfor.

## Først: de to tingene som kan gå galt

Klipperen finner posisjonen sin med **RTK GPS**: den mottar satellittsignaler *og* en strøm av korreksjoner fra **RTK-basestasjonen** din, sendt over en **LoRa-radioforbindelse**. Begge må fungere.

| Kartlag | Spørsmålet det svarer på | Typisk årsak til et dårlig område |
|---|---|---|
| 🛰 **Presisjonsvarmekart** | *Ser klipperen himmelen godt nok her?* | Trær, bygninger, gjerder, signaler som spretter mot vegger |
| 📡 **Varmekart for forbindelsen** | *Hører klipperen fortsatt basestasjonen her?* | Avstand, terreng, en vegg eller skråning mellom base og klipper |

**En klipper som vandrer utenfor grensene, har som regel et forbindelsesproblem, ikke et presisjonsproblem.** Når radioforbindelsen faller ut, slutter korreksjonene å komme, og posisjonen driver.

## 🛰 Presisjonsvarmekart

Et farget rutenett som viser hvor god **satellittposisjonen (RTK)** er over hele eiendommen — skarp / svekket / dårlig.

Bruk det til å:

- **Plassere RTK-basen.** Flytt den, klipp, sammenlign. Det er den raskeste måten å finne et virkelig bedre sted på i stedet for å gjette.
- **Finne problemhjørner** — det ene bedet under trærne der den alltid blir urolig.
- **Bestemme hvor grensene skal løsnes eller strammes** (nedenfor).

## 📡 Varmekart for forbindelsen

Hvor sunn **radioforbindelsen base ↔ klipper** er på hvert sted. Det er dette kartet som finner **soner uten forbindelse** og de virkelige **rekkevidde- og terrenggrensene** for oppsettet ditt.

Hvis et fjernt hjørne stadig er rødt her, hjelper ingen GPS-justering — klipperen hører ikke basen sin der. Flytt basen høyere eller mer sentralt, eller godta at det hjørnet trenger en annen tilnærming.

## Slik leser du dem

**Behold i (dager)** *(v2.9.2, Kart ⚙️)*: Varmekart for forbindelsen og Presisjonsvarmekart beholder hver sine siste 1–365 dager (30 med mindre du endrer det); eldre målinger fjernes hver time.

- Begge vekter **nylige omganger tyngre**, så en **vedvarende** død sone skiller seg tydelig ut, mens en enkeltstående blipp blekner bort. Det er med vilje — det hindrer én dårlig ettermiddag i å flekke ned kartet for godt.
- **Hold pekeren hvor som helst** for å lese de nøyaktige tallene for det stedet.
- **Velg dine egne farger** for hvert bånd fra en palett — ingen hex-koder å skrive inn.
- De tegner bare **der klipperen faktisk har kjørt**. Tomme områder betyr at det ikke finnes data ennå, ikke at dataene er gode.

## 📡 Automatisk bruddlogg 🧰

Hvis klipperen din **tilfeldig mister RTK-forbindelsen og går frakoblet** — og så kommer tilbake noen minutter senere, noen ganger etter å ha vandret utenfor grensene — fanger denne det opp for deg.

Toolkit registrerer **hvert brudd og hver gjenoppretting av seg selv**, med:

- et **tidsstempel**
- **stedet** det skjedde
- **forbindelsesverdiene** på det tidspunktet

Så et sjeldent, tilfeldig brudd blir fanget opp **uten at du må sitte og stirre på en diagnoseskjerm og vente på det**. Les det i **Varmekart for forbindelsen ⚙️**.

Dette er det aller nyttigste å legge ved når du melder et «klipperen min går stadig frakoblet»-problem.

## 🛰 RTK-presisjonsgrenser per sone 🧰

Du kan stille inn **hvor presis GPS-posisjonen må være før Toolkit setter klipperen på pause** — og stille det inn **separat for hver sone eller kanal**.

Hvorfor det betyr noe: én global terskel tvinger deg til et umulig valg hvis eiendommen er variert. Streng nok for stripen langs veien betyr at klipperen stopper hele tiden på det åpne jordet; løs nok for jordet betyr ingen reell beskyttelse der det gjelder.

Derfor:

- **Løsere** i vidåpne områder der et øyeblikks drift er ufarlig.
- **Strengere** nær en vei, en skrent, en dam eller et blomsterbed.
- Der soner **overlapper**, gjelder den **strengeste** grensen.
- Det finnes en **radius rundt ladestasjonen der kontrollen hoppes over**, fordi posisjonen vanligvis er dårlig helt inntil ladestasjonen — uten den slingringssonen ville vakten hindret klipperen i noen gang å komme seg ut.

**Slik stiller du inn en:** velg sonene eller kanalene på kartet **først**, åpne så ⚙️, sett verdien og trykk **Lagre grense til valgte**. Lagrede oppføringer viser et 📍-merke når du holder pekeren over dem på kartet. **Fjern overstyring på valgte** setter dem tilbake til den globale grensen. Når ingenting er valgt, *er* verdien du setter den globale grensen.

### Stille inn tallene

Grensen og radiusen rundt ladestasjonen bruker **▼ ▲-knapper med en boks du kan skrive i**, ikke en glidebryter. Hold inne en knapp for å gå raskt; trinnstørrelsen blir finere jo mindre tallet er, så 0,05 m er like lett å treffe som 87 m — noe en glidebryter som spenner over hele området aldri kunne klart, særlig med en tommel.

**Grensen går opp til 100 m; radiusen rundt ladestasjonen går opp til 15 m.** En grense på 100 m høres absurd ut for en plen, og for en plen er det det. Den finnes for ladestasjoner inne i en garasje, en låve eller gjemt bak huset, der klipperen kan melde *flere titalls meter* usikkerhet til den rygger ut i det åpne. Å sette en så høy grense betyr i praksis «ikke vokt her» — som er helt riktig på et sted klipperen uansett navigerer på kameraet sitt.

> **Hvis du har satt en løs grense et sted og den likevel pauser**, sjekk at du har v1.39 eller
> nyere. Før det fikk en svært dårlig måling Toolkit til å vurdere det meste av eiendommen på én gang
> og så bruke den strengeste grensen den fant noe sted — så den løse grensen du satte for akkurat det
> stedet, kunne aldri tre i kraft. Grensen for stedet der klipperen faktisk er nå, vinner.

## 📡 Pause per sone for forbindelsen (LoRa) 🧰

Samme idé, brukt på **radioforbindelsen** — og for de fleste er dette den nyttigste.

Døde LoRa-flekker følger **terrenget**, ikke plenen din. Bak en bod, ned en skråning, forbi en steinmur: forbindelsen faller ut der hver eneste gang, og mange av de stedene holder klipperen sporet helt fint på kameraet sitt. Å stoppe klippingen der er ikke sikkerhet, det er bare et avbrudd. Men to soner bortenfor, ved en vei, er en brutt forbindelse virkelig en grunn til å stoppe.

Derfor beholder hver sone og kanal den globale atferden din, med mindre du gir den én av to overstyringer:

| Atferd | Hva som skjer der |
|---|---|
| *Ingen overstyring* (standard) | Bruker den globale innstillingen for forbindelsesvakten. **Fjern overstyring på valgte** setter et sted tilbake hit |
| **Bare ved fullt brudd (ignorer svak)** | Et ekte brudd gir fortsatt pause; en forbindelse som bare er *svak*, ignoreres **her** |
| **Pause aldri her** | Forbindelsesvakten er helt av for det stedet |

- Velg soner/kanaler på kartet, åpne 📡 **Varmekart for forbindelsen ⚙️**, velg **Oppførsel for valgte** og trykk
  **Lagre atferd til valgte**. Lagrede steder viser et 📡-merke når du holder pekeren over dem.
- Der klipperen kan være i mer enn én samtidig, gjelder det **strengeste** valget — et unntak overstyrer aldri en strengere nabo.
- En innstilling per sone kan bare være *løsere* enn den globale, aldri strengere.
- **Hopp over nær ladestasjonen** fungerer her også, av samme grunn som for presisjonsvakten: en ladestasjon i en bygning er en permanent død flekk, og en pause der etterlater klipperen strandet på det ene stedet den må kunne kjøre ut fra.

> **Start smalt.** Gjør unntak for den konkrete døde flekken du har bekreftet på Varmekart for forbindelsen — ikke
> en hel halvdel av eiendommen. Vakten finnes fordi en klipper som mister korreksjonene, kan drive ut
> over grensene, og hvert unntak er et sted der det ikke kan forhindres.

Vaktene som handler på alt dette — setter klippingen på pause og gjenopptar den — finner du på siden **[Sikkerhetsvakter og automatisk gjenoppretting](Safety-Guards-and-Auto-Recovery-nb)**.

## En praktisk arbeidsflyt

1. **Klipp som vanlig i en uke eller to.** La begge varmekartene fylles ut.
2. **Se på Varmekart for forbindelsen først.** Et område som stadig er dårlig, er et problem med plasseringen av basen eller terrenget — løs det før du justerer noe annet.
3. **Se deretter på Presisjonsvarmekart.** Vedvarende dårlige flekker under trær eller ved huset er fysikk; planlegg rundt dem.
4. **Sett presisjonsgrenser per sone** — strengt der en feil er dyr, løst der den ikke er det.
5. **Gjør unntak for de bekreftede døde LoRa-flekkene** — de som Varmekart for forbindelsen viser røde hver gang, der du vet at klipperen fortsetter helt fint. Bruk *Bare ved fullt brudd (ignorer svak)* først; ty til *Pause aldri her* bare der selv et fullt brudd ikke skaper problemer.
6. **Slå på vaktene** i ⚙️-vinduet for hvert varmekart, slik at klipperen faktisk tar pause i stedet for å klippe i blinde. Hver vakt fungerer for seg selv — ingenting i Innstillinger må være på for den, og vinduet viser direkte hva vakten ser og ville gjort.
7. **Sjekk bruddloggen** etter hver «den gikk frakoblet igjen»-hendelse.

## Relatert

- Direkte tall og RTK-opptakeren: **[Avanserte data](Advanced-Data-Tab-nb)**
- Hva som setter klippingen på pause og gjenopptar den: **[Sikkerhetsvakter](Safety-Guards-and-Auto-Recovery-nb)**


## 🛰 Float- og ingen fix-områder *(v1.46)*

To ekstra farger ved siden av de tre presisjonsfargene, slått på samlet med **Vis Float-/ingen fix-områder**. De svarer på et annet spørsmål enn presisjonsfargene: ikke *hvor stram var posisjonen*, men *fantes det en brukbar posisjon i det hele tatt*.

- **Float-fix** — klipperen fikk bare til en delvis fix der, omtrent 40 cm i stedet for centimeter. Vanligvis trær, en vegg eller et tak som begrenser utsikten mot himmelen.
- **Ingen fix** — ingen RTK-løsning: enten ingenting fra satellittene i det hele tatt, eller bare vanlig GPS, med noen meters nøyaktighet — like ubrukelig for å klippe langs en grense.

**Steder uten fix ble aldri registrert før v1.46.** De har ingen presisjonsmåling å lagre, så kartet droppet dem rett og slett — som betydde at det man helst burde se, var nettopp det som manglet. De registreres nå, og de påvirker **ikke** tallene for gjennomsnittlig og verste presisjon som vises i varmekartinnstillingene, fordi de aldri målte presisjon.

De to fargene tegnes **oppå** presisjonsfargene, så en flekk uten fix blir aldri skjult under en av dem. De fungerer også for seg selv: slå av presisjonsvarmekartet og la disse stå på, så vises bare Float- og ingen fix-områdene.
