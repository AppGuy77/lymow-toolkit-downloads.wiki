🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt) · [🇨🇳 简体中文](Maps-Zones-and-Backups-zh) · [🇵🇱 Polski](Maps-Zones-and-Backups-pl) · [🇭🇷 Hrvatski](Maps-Zones-and-Backups-hr) · [🇸🇮 Slovenščina](Maps-Zones-and-Backups-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Maps-Zones-and-Backups-ms) · [🇮🇳 தமிழ்](Maps-Zones-and-Backups-ta)

# Kart, soner og sikkerhetskopier

Kartet ditt — soner, kanaler, forbudte områder, ladestasjonen og RTK-basen — ligger på klipperen og i
Lymow-kontoen din. Toolkit leser det direkte, tegner det nøyaktig og gir deg verktøy for sikkerhetskopiering og
gjenoppretting som den offisielle appen ikke har.

> **Kartredigering virker også via skyen** *(v2.11.0)*. Fra **[Fjernstyring-fanen](Remote-Tab-nb)** kan du gi nytt navn til,
> slette, slå sammen og dele soner, og **✏️ Rediger kart** lager en ny sone, et forbudt område eller en kanal eller tegner en grense på nytt
> ved at du kjører klipperen med livebildet — uten Bluetooth. Rundt kartet tilfører Toolkit navngivning, sikkerhetskopiering,
> gjenoppretting, kopiering mellom klippere og klipping på tvers av kart.

## Velge og klippe soner ✅

Trykk på soner på kartet for å velge dem, og bruk deretter den flytende knappen **Klipp valgte soner**.

**Det finnes ingen kunstige grenser.** Toolkit lar deg velge og klippe **hvilken som helst** sone — også
soner fordelt på mer enn ett kart, og soner du nettopp har slått sammen i den offisielle appen og som ennå ikke har
navn. Soner blir aldri grået ut som «ikke tilgjengelige». En sone kan klippes når **klipperen**
har den aktivert, samme regel som den offisielle appen bruker. Hvis klipperen virkelig ikke kan nå
et sted, melder *den* «Sonen kan ikke nås» — den avgjørelsen hører til
Lymow-fastvaren, ikke Toolkit.

**Utvalget ditt overlever at appen lukkes.** Fra v1.46.2 gjelder at hvis du velger soner, starter klippet og deretter
lukker Toolkit, får du de valgte sonene tilbake **med numrene for klipperekkefølgen** når du åpner den igjen, så
lenge klippet pågår. Bare soner som finnes på kartet som er lastet inn nå, gjenopprettes, og et
klipp du startet fra den offisielle appen, gjenopprettes fra klipperens egen soneliste. Når klippet er ferdig,
gjenopprettes ingenting — en fullført oppgave maler aldri utvalget sitt på nytt.

## Gi en sone nytt navn ✅ — uten Bluetooth

Velg **én** sone og trykk på **Gi sonen nytt navn**. Navnet sendes til klipperen over skyen — den
samme kanalen som den offisielle appen bruker — og Toolkit **leser deretter kartet tilbake** og bekrefter
at det nye navnet faktisk ble brukt, før den sier at det virket.

Dette er spesielt nyttig for en nylig sammenslått sone som ennå ikke har navn, så du lett kan velge den
senere. Det nye navnet vises også i den offisielle appen.

## 🧩 Bruk flere kart — klipp på tvers av mer enn ett kart 🧰

Klipperen har **ett aktivt kart om gangen**, og det er derfor den offisielle appen ikke kan klippe på tvers av
kart i det hele tatt. Toolkit kommer rundt det:

1. Slå på **Bruk flere kart** og legg sonene fra et annet lagret kart over det gjeldende.
2. Trykk på soner på **begge** kartene, i den rekkefølgen du vil ha dem klippet.
3. Start klippet — det kjører som **én jobb**.

Bak kulissene grupperer Toolkit sonene etter kart og tar dem i rekkefølge: til ladestasjonen (et trygt punkt
som er felles for alle kartene), bytt aktivt kart, klipp den gruppen, og videre til neste.

> **Krav:** begge kartene må bruke **samme ladestasjon**. De kan bruke **forskjellige RTK-baser**
> *(v2.7)*: hvert lagret kart registrerer basen det ble laget med, og når kjøringen bytter til et kart
> laget med en annen base, binder Toolkit klipperen til den basen, venter på at klipperen bekrefter
> det, og venter deretter på RTK-forbindelsen før den klipper. Hvis klipperen nekter bindingen, stopper kjøringen og
> sier hvorfor. En stor eiendom med flere baser kan klippes i én kjøring.

Fordi dette styres av Toolkit, må Toolkit kjøre gjennom hele kjøringen. Det finnes
en **Avbryt flerkart**-kontroll hvis du må stoppe den underveis.

## 💾 Kartsikkerhetskopier ✅

I **[Innstillinger](Settings-Tab-nb)** → Kart:

| Handling | Hva den gjør |
|---|---|
| **Sikkerhetskopier tilkoblet klipper** | Lagrer en kopi av klipperens gjeldende kart |
| **Gi nytt navn** | Gi den noe meningsfullt — «Vår, før sammenslåing» |
| **Gjenopprett → *klipper*** | Skyver et lagret kart til klipperen som er valgt i Innstillinger — og binder RTK-basen det ble laget med, hvis den er en annen enn den som er bundet nå |
| **Slett** | Fjerner et gjenopprettingspunkt |
| **Vis sikkerhetskopier fra** | Viser en annen klippers gjenopprettingspunkter. Å gjenopprette ett av dem til denne klipperen er måten du **kopierer et kart mellom klippere** som deler samme RTK-base |

### Når du bør ta sikkerhetskopi

- **Før du kartlegger på nytt, slår sammen eller deler soner** i den offisielle appen. Kartleggingsfeil er tunge å
  rette opp, og en sikkerhetskopi tar sekunder. (Kartendringer fra Fjernstyring-fanen tar selv en sikkerhetskopi av kartet først.)
- **Før en fastvareoppdatering.**
- **Før du avinstallerer Toolkit**, hvis du vil beholde kopier (se
  **[Avinstallering](Uninstalling-nb)**).
- Av og til, bare fordi. Kartet ditt er mange timer med gåing langs grensen.

### Gjenoppretting

Gjenoppretting erstatter klipperens gjeldende kart. Klipperen bør være **inaktiv og stå i ladestasjonen** når du
gjør det. Etter en gjenoppretting lar du Toolkit lese kartet på nytt — du ser sonene tegnes opp igjen — før
du starter et klipp.

Hver sikkerhetskopi i listen viser **RTK-basen** den ble laget med, og om det er basen
klipperen er bundet til nå *(v2.7)*. Å gjenopprette et kart laget med en annen base binder den basen
automatisk, med den samme kommandoen som Lymow-appen sender når du parer en base; Toolkit venter på at
klipperen bekrefter det, og forteller deg resultatet. Hvis klipperen nekter, blir den på sin nåværende
base.

> ⚠️ **Å kopiere et kart til en annen klipper virker bare hvis begge klipperne bruker samme RTK-base**, siden
> kartets koordinater er relative til den basens faktiske posisjon. Kopierer du et kart til en klipper
> på en annen base, havner sonene på feil sted på bakken.

## Hvor kartdataene dine ligger, og hvorfor de er sensitive

Kartet ditt er **GPS-grensen for eiendommen din**. Toolkit oppbevarer det på din egen datamaskin:

| Plattform | Plassering |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | inne i installasjonsmappen |
| Docker | `./data`-mappen ved siden av `docker-compose.yml` |
| Home Assistant | tilleggets varige datamappe |

> 🔒 **Lim aldri inn rå kart- eller GPS-data i en offentlig sak, et foruminnlegg eller en Facebook-kommentar.**
> Det er hjemmets plassering. Se
> **[Melde feil og sikkerhetsproblemer](Reporting-Bugs-and-Security-nb)**.

## Justere satellittbildet 🧰

Flyfoto ligger som regel et par fot (under en meter) feil, noe som får sonene dine til å se feil ut selv
når de er perfekte. Klikk på **🔓 Lås opp flyfoto** på kartet, dra **bildet** til
det stemmer med de faktiske sonene dine, og lås det så igjen.

**Sonene dine flyttes aldri — bare bakgrunnsbildet.** Justeringen huskes per
sted og bildeleverandør, felles for alle klippere der; med to eller flere RTK-baser får hver base sin egen
(**Innstillinger → Flere RTK → Juster flyfoto**).


### 🗺️ Veinavn på satellittkartet *(v1.46)*

Med både **Satellitt** og **Veikart** slått på får du en hybridvisning: veier og stedsnavn
tegnet over flyfotoet, så du kan se plenen og likevel skjønne hvilken vei som er hvilken. Med
satellitt av er Veikart bakgrunnen som før. Med begge av får du en enkel bakgrunn som
virker helt frakoblet.

Etikettene flyttes aldri av **🔓 justeringen av flyfotoet** — den forskyver *bildet* så det stemmer med
sonene dine, og etikettene står allerede på rett sted.


## Sikkerhet med flere klippere 🔒

Hver klippers kart holdes strengt atskilt. **Ingen kartendring og intet klipp kan sendes før
klipperens eget direkte kart har kommet inn** — så en kommando kan aldri virke på en annen klippers kart, noe som kunne
få en robot til å miste posisjonen sin.

Fra v1.46.2 står ikke kartområdet lenger tomt mens det skjer. **Det sist lagrede kartet for denne
klipperen** tegnes med én gang, merket *«Viser kartet fra Lymow-kontoen din (lest for … siden) — endringer er låst til
klipperen sender sitt eget.»*, og erstattes i det øyeblikket det direkte kartet strømmer inn. Hver karthandling
forblir låst til da, akkurat som før — du kan se, men du kan ikke endre noe eller
starte et klipp mot et kart klipperen ikke har bekreftet.

Hvis den strømmen blir avbrutt, **spør Toolkit nå på nytt av seg selv** i stedet for å bli stående på
«Laster denne klipperens gjeldende kart…» i det uendelige. Den tilstanden var mest vanlig rett etter
en oppdatering, og krevde at den offisielle appen ble åpnet for å bryte den.
