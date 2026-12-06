🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt) · [🇨🇳 简体中文](Fleet-Mode-zh) · [🇵🇱 Polski](Fleet-Mode-pl) · [🇭🇷 Hrvatski](Fleet-Mode-hr) · [🇸🇮 Slovenščina](Fleet-Mode-sl) · [🇳🇴 Norsk bokmål](Fleet-Mode-nb) · [🇲🇾 Bahasa Melayu](Fleet-Mode-ms) · [🇮🇳 தமிழ்](Fleet-Mode-ta)

# Flådetilstand

Flådetilstand kører **to eller flere plæneklippere som én**. Det er grunden til, at v2 findes. Alt her kræver 🚜-kontakten i toppen, som kun vises, når din Lymow-konto har mere end én plæneklipper.

## Kontakten

🚜 i toppen. **Til:** hver plæneklipper på den valgte lokation vises på ét kort, og klippekontrollerne virker på flåden. **Fra:** Toolkittet til én plæneklipper præcis som før, med plæneklippervælgeren i toppen. Valget huskes på serveren, så det overlever genstarter, andre browsere og opdateringer.

## Lokationer

**Indstillinger → Lokationer.** Opret navngivne steder ("Hjem", "Udlejning") og tildel hver plæneklipper ét. Toppens plæneklippervælger bliver en **lokationsvælger** i flådetilstand: kortet, kameraerne, flådevælgerne og hver plæneklippervælger viser kun den lokations plæneklippere. "Alle lokationer" viser alle plæneklippere. En plæneklipper, du ikke har tildelt, vises kun under "Alle lokationer".

**Indstillinger → Tidszone → Lokationernes tidszoner:** hver lokation kan have sin egen zone. Planlagte klipninger, natlyset og den officielle apps tidsplaner for plæneklipperne på det sted følger den. Lad en lokation stå på "Toolkittets tidszone" for at bruge zonen ovenfor; uden lokationer dækker den ene zone alle plæneklippere.

## Flådekortet

Hver plæneklippers zoner på ét kort, hver plæneklippers omrids i sin **egen farve**, plus dens live-position under klipning eller dens dock i hvile. Kortet zoomer til lokationen, når du åbner det. De overlays, du slår til — klippet område, friskhed, præcisionsvarme, forbindelsesvarme — tegnes for hver plæneklipper. Klippet område og friskhed kommer fra hver plæneklippers egen cloud-historik, så hver installation viser det samme billede.

**Plæneklipperfarver:** prikken ved en plæneklippers navn i overblikket er en farvevælger. En farve, en anden plæneklipper allerede bruger, afvises. Farven gemmes på serveren og bruges på kortet, i signaturforklaringen, kalenderen og kameragitteret.

**Statuspillen** over kortet tæller flåden: "1 Klipper · 1 Lader · 0 Pause", plus Venter, Docker, Fejl eller Fjernbetjening, når en plæneklipper er i den tilstand.

## Klippekontroller i flådetilstand

Den flydende bjælke bliver. Det, der ændrer sig, er, hvor en kommando går hen:

- **Start klipning:** knappen Start klipning er altid i bjælken, selv mens en anden plæneklipper er ude eller på pause, så du kan sende plæneklipperne ud én ad gangen. Vælg zoner på flådekortet — fra enhver plæneklipper — og hver zone sendes til den plæneklipper, den tilhører. Intet valgt = du vælger, hvilke plæneklippere der klipper alle deres zoner. Uanset hvad viser vælgeren kun plæneklippere, der kan starte nu — en, der allerede klipper, er på vej til ladestationen eller har en ufærdig klipning, der skal genoptages, står ikke på listen.
- **Hvem klipper hvad** *(v2.15.0)*: når valgte zoner ligger på mere end én plæneklippers kort, åbner Start klipning
  **Start klipning — hvem klipper hvad**: én række pr. del af græsplænen med den plæneklipper, der klipper den (dens egen
  plæneklipper, når den er ledig; en optaget plæneklipper kan ikke vælges) og **Derefter**, en valgfri **anden omgang** med
  en anden plæneklipper over det samme område — for eksempel først en Lymow One, derefter en Lymow One Plus. Anden omgang
  starter i det øjeblik, den første plæneklipper melder zonen færdig; den venter, mens den plæneklipper er optaget eller
  i sine Forstyr ikke-tider, og droppes, med en linje i hændelsesloggen, hvis den første klipning slutter, før zonen er
  færdig, eller efter en dag.
- **Pause, Genoptag, Ladestation, Annuller opgave, Ryd fejl:** en vælger åbner med **kun de plæneklippere, handlingen gælder for lige nu** — klippende plæneklippere til Pause, pausede til Genoptag, plæneklippere med fejl til Ryd fejl. Tryk for at vælge, bekræft. En pauset klipper får altid en **Genoptag**-knap, på hver side, også mens en anden plæneklipper klipper.
- En plæneklipper, der lader med en **ufærdig klipning**, tilbydes **Genoptag**, aldrig Start klipning (Start ville smide resten af klipningen væk). Ladestation er skjult, mens en plæneklipper kører til ladestationen, lader eller er opladet.
- **Flere omgange** i flådetilstand: vælg zoner, sæt omgangene, Start — hver plæneklipper kører sine egne omgange i sine zoner.

Hver kommando, flåden sender, logges i den plæneklippers hændelseslog: "🧹 Ryd fejl sendt — af flådevælgeren".

## Faner pr. plæneklipper

I flådetilstand får **Fjernstyring**, **Avancerede data** og **Indstillinger** en **Plæneklipper**-vælger øverst med plæneklipperne på den valgte lokation. Vælg en plæneklipper, og alt på fanen genindlæses for den: Fjernstyring genopretter sin socket og sit kamera, Avancerede data genindlæser hver log og hvert panel, Indstillinger genindlæser sine sektioner pr. plæneklipper (Advarsler og fejl, Genoplad og genoptag, Klippeindstillinger, Kort). Skifter du lokation i toppen, genudfyldes vælgerne, og hver fane flyttes til en plæneklipper på den lokation.

## Kalenderen

Kalenderen viser alle plæneklipperes zoner. Vælg zoner fra enhver plæneklipper — hver plæneklipper kører sine egne — eller planlæg "alle zoner" for hver plæneklipper på lokationen. Tidsplanen gemmes pr. plæneklipper (én kopi hver, bundet sammen), så Aktiver / deaktiver, ▶ Nu, Spring over og Slet virker på hver plæneklippers kopi. Flerkort-valg grupperes også pr. plæneklipper.

## Kameraer

- **Kameravælger:** kortets kamera har en plæneklipper-rullemenu — ret det mod enhver plæneklipper.
- **Kameragitter:** 📷 på kortet i flådetilstand åbner alle plæneklipperes kameraer på én gang. Tryk på et billede for kun at se det kamera i fuld skærm (de andre feeds stopper); ⊞ Gitter bringer gitteret tilbage og genstarter dem. Hver flise har sin egen **Auto / WiFi / 4G**-forbindelse (én indstilling pr. plæneklipper, delt med fanen Fjernstyring og Oversigtskameraet, gemt på serveren), et rødt **✕** til at fjerne et feed, en **Hold tændt**-kontakt (det kamera forbliver live, når siden er i baggrunden; de andre stopper og genstarter, når du vender tilbage), lysknappen, telemetripillen og plæneklipperens egne opgaveknapper.
- **Uden for hjemmet** (fjernlinket, Nabu Casa) tager hver flise Toolkit-relæet med det samme i stedet for at prøve en
  direkte forbindelse, der ikke kan komme gennem tunnelen (v2.1.8) — billederne kommer på sekunder, ikke efter et halvt minut.
- **Telefoner:** gitteret er én kolonne lodret og to kolonner vandret; swipe for resten. Fuld skærm er **kun vandret**: tryk på ⛶ lodret, og billedet vises sidelæns, indtil du drejer telefonen; drej tilbage til lodret, og fuld skærm slutter.
- 4G-feeds bruger plæneklipperens eget dataabonnement. Der er ingen grænse på Toolkit-siden — hver flise bestemmer selv.

## Gem og send klippeindstillinger

I flådetilstand går **Gem** uden valg til **alle zoner på hver plæneklipper på kortet**; med valgte zoner
spørger den **Valgte zoner** eller **Alle zoner**, og hver zones indstillinger går til den plæneklipper, der ejer den *(v2.10.3)*.
**Indstillinger → Send til andre plæneklippere** sender de klippeindstillinger, der vises under Oversigt, til alle zoner på de plæneklippere, du vælger
(hver plæneklipper er valgt fra start) med én knap, **Send til alle zoner**. Hver plæneklippers skrivning aflæses og
bekræftes i dens hændelseslog. **Start klipning** uden valg spørger stadig først, hvilke plæneklippere, så du kan klippe alle zoner på
kun én.

## Advarsler & fejl (pr. plæneklipper)

**Genoptag automatisk efter et stop** virker nu på egen hånd. En fejl stopper plæneklipperen, Toolkittet venter din forsinkelse, rydder fejlen og sender Genoptag, op til **Forsøg** gange. På fejllisten **slår du en fejl fra** (plæneklipperen venter så på dig) eller giver den sit eget antal forsøg. **Slå automatisk sikkerhedspause til** bestemmer kun, om Toolkittet selv stopper plæneklipperen, når en fejl eller modstand opstår midt i klipningen. Hver fejl logges med navn, uanset kontakterne, sammen med det, Toolkittet gjorde.
