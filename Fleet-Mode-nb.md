🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt) · [🇨🇳 简体中文](Fleet-Mode-zh) · [🇵🇱 Polski](Fleet-Mode-pl) · [🇭🇷 Hrvatski](Fleet-Mode-hr) · [🇸🇮 Slovenščina](Fleet-Mode-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Fleet-Mode-ms) · [🇮🇳 தமிழ்](Fleet-Mode-ta)

# Flåtemodus

Flåtemodus kjører **to eller flere klippere som én**. Det er grunnen til at v2 finnes. Alt her krever 🚜-bryteren i
toppfeltet, som bare vises når Lymow-kontoen din har mer enn én klipper.

## Bryteren

🚜 i toppfeltet. **På:** alle klipperne på det valgte stedet vises på ett kart, og klippekontrollene virker på
hele flåten. **Av:** Toolkit for én klipper nøyaktig som før, med klippervelgeren i toppfeltet. Valget
huskes på serveren, så det overlever omstarter, andre nettlesere og oppdateringer.

## Steder

**Innstillinger → Steder.** Opprett navngitte steder («Hjemme», «Utleie») og knytt hver klipper til ett av dem. Klippervelgeren
i toppfeltet blir en **stedsvelger** i Flåtemodus: kartet, kameraene, flåtevelgerne og hver
klippervelger viser bare klipperne på det stedet. «Alle steder» viser alle klippere. En klipper du ikke har knyttet til noe sted, vises
bare under «Alle steder».

**Innstillinger → Tidssone → Tidssoner for steder:** hvert sted kan ha sin egen sone. Planlagte klipp, nattlyset
og tidsplanene fra den offisielle appen for klipperne på det stedet går etter den. La et sted stå på «Tidssone for Toolkit»
for å bruke sonen ovenfor; uten noen steder i det hele tatt gjelder den ene sonen for alle klippere.

## Flåtekartet

Alle klippernes soner på ett kart, hver klippers omriss i sin **egen farge**, pluss posisjonen i sanntid mens den klipper, eller
ladestasjonen når den står i ro. Kartet zoomer slik at hele stedet får plass når du åpner det. Lagene du slår på — klippet område,
friskhet, presisjonsvarmekart, varmekart for forbindelsen — tegnes for alle klipperne. Klippet område og friskhet kommer fra hver klippers
egen skyhistorikk, så alle installasjoner viser det samme bildet.

**Klipperfarger:** prikken ved siden av en klippers navn i sammendraget er en fargevelger. En farge som en annen klipper allerede
bruker, blir avvist. Fargen lagres på serveren og brukes på kartet, i tegnforklaringen, i kalenderen og i
kamerarutenettet.

**Statusbrikken** over kartet teller opp flåten: «1 Klipper · 1 Lader · 0 Pauset», pluss Venter, Kjører hjem,
Feil eller Fjernstyring når en klipper er i den tilstanden.

## Klippekontroller i Flåtemodus

Den flytende knapperaden blir værende. Det som endres, er hvor en kommando går:

- **Start klipp:** Start klipp-knappen er alltid på raden, selv mens en annen klipper er ute og klipper eller står på pause, så du
  kan sende klippere ut én om gangen. Velg soner på flåtekartet — fra hvilken som helst klipper — og hver sone sendes til
  klipperen som eier den. Ingenting valgt = du velger hvilke klippere som skal klippe alle sine soner. Uansett tilbyr velgeren
  bare klippere som kan starte akkurat nå — en som allerede klipper, er på vei til ladestasjonen eller holder et
  uferdig klipp som skal gjenopptas, står ikke på listen.
- **Hvem klipper hva** *(v2.15.0)*: når valgte soner ligger på kartet til mer enn én klipper, åpner Start klipp **Start klipp — hvem
  klipper hva**: én rad per del av plenen med klipperen som klipper den (sin egen klipper når den er ledig; en opptatt klipper kan
  ikke velges) og **Deretter**, en valgfri **andre omgang** med en annen klipper over det samme området — for eksempel en Lymow One
  først, deretter en Lymow One Plus. Den andre omgangen starter i det øyeblikket den første klipperen melder den sonen ferdig; den venter
  mens den klipperen er opptatt eller i Ikke forstyrr-timene sine, og forkastes, med en linje i hendelsesloggen, hvis det første
  klippet slutter før sonen er ferdig, eller etter et døgn.
- **Pause, Gjenoppta, Til ladestasjon, Avbryt oppgave, Fjern feil:** en velger åpnes som bare viser **klipperne handlingen gjelder
  akkurat nå** — klippere som klipper for Pause, pausede for Gjenoppta, de med feil for Fjern feil. Trykk for å velge,
  bekreft. En pauset klipper får alltid en **Gjenoppta**-knapp, på hver side, selv mens en annen klipper klipper.
- En klipper som lader med et **uferdig klipp**, får tilbud om **Gjenoppta**, aldri Start klipp (Start ville kastet
  resten av klippet). Til ladestasjon skjules mens en klipper kjører hjem, lader eller er ferdig ladet.
- **Flere omganger** i Flåtemodus: velg soner, angi omgangene, Start — hver klipper kjører sitt eget klipp med flere omganger på
  sine soner.

Hver kommando flåten sender, logges i hendelsesloggen til den klipperen: «🧹 Fjern feil sendt — av Flåtevelger».

## Faner per klipper

I Flåtemodus får **Fjernstyring**, **Avanserte data** og **Innstillinger** en **Klipper**-velger øverst, som viser
klipperne på det valgte stedet. Velg en klipper, så lastes alt på fanen inn på nytt for den: Fjernstyring kobler til
socketen og kameraet på nytt, Avanserte data laster inn hver logg og hvert panel på nytt, Innstillinger laster inn seksjonene sine per klipper på nytt (Advarsler og
feil, Lad opp og gjenoppta, Klippevalg, Kart). Bytter du sted i toppfeltet, listes velgerne på nytt, og hver fane flyttes
til en klipper på det stedet.

## Kalenderen

Kalenderen viser alle klippernes soner. Velg soner fra hvilken som helst klipper — hver klipper kjører sine egne — eller planlegg «alle
soner» for alle klippere på stedet. Tidsplanen lagres per klipper (én kopi hver, knyttet sammen), så
Aktiver / deaktiver, ▶ Nå, Hopp over og Slett virker på kopien til hver klipper. Valg på flere kart grupperes også per klipper.

## Kameraer

- **Kameravelger:** kartkameraet har en nedtrekksliste med klippere — rett det mot hvilken som helst klipper.
- **Kamerarutenett:** 📷 på kartet i Flåtemodus åpner alle klippernes kameraer samtidig. Trykk på et bilde for å se bare
  det kameraet i fullskjerm (de andre strømmene stopper); ⊞ Rutenett henter rutenettet tilbake og starter dem på nytt. Hver flis har sin
  egen **Auto / WiFi / 4G**-forbindelse (én innstilling per klipper, delt med Fjernstyring-fanen og Oversikt-kameraet, lagret på serveren), en rød **✕** for å fjerne en strøm, en **Hold på**-bryter (det
  kameraet forblir live når siden er i bakgrunnen; de andre stopper og starter på nytt når du kommer tilbake), lysknappen,
  telemetribrikken og klipperens egne oppgaveknapper.
- **Borte fra hjemmet** (lenken utenfra, Nabu Casa) bruker hver flis Toolkit-reléet med en gang i stedet for å prøve en
  direkte forbindelse som ikke kommer gjennom tunnelen (v2.1.8) — bildene kommer på sekunder, ikke etter et halvt minutt.
- **Telefoner:** rutenettet er én kolonne på høykant og to kolonner på tvers; sveip for resten. Fullskjerm er
  **kun liggende**: trykk ⛶ på høykant, så vises bildet på tvers til du snur telefonen; snu den tilbake
  til høykant, så avsluttes fullskjerm.
- 4G-strømmer bruker klipperens eget dataabonnement. Det finnes ingen grense på Toolkit-siden — hver flis bestemmer selv.

## Lagre og sende klippeinnstillinger

I Flåtemodus går **Lagre** uten noe valgt til **alle soner på alle klipperne på kartet**; med soner valgt
spør den **Valgte soner** eller **Alle soner**, og innstillingene for hver sone går til klipperen som eier den *(v2.10.3)*.
**Innstillinger → Send til andre klippere** sender klippeinnstillingene som vises i Oversikt, til alle soner på klipperne du velger
(alle klippere er valgt fra start) med én knapp, **Send til alle soner**. Skrivingen til hver klipper leses tilbake og
bekreftes i hendelsesloggen dens. **Start klipp** uten noe valgt spør fortsatt først hvilke klippere, så du kan klippe alle soner på
bare én.

## Advarsler og feil (per klipper)

**Autogjenopptak etter et stopp** virker nå av seg selv. En feil stopper klipperen, Toolkit venter den forsinkelsen du har valgt, fjerner
feilen og sender Gjenoppta, opptil **Forsøk** ganger. Feillisten er der du **slår av en
feil** (klipperen venter da på deg) eller gir en feil sitt eget antall forsøk. **Aktiver automatisk sikkerhetspause** styrer bare
om Toolkit selv stopper klipperen når en feil eller motstand oppstår midt i et klipp. Hver feil logges med
navn uansett hva bryterne står på, sammen med hva Toolkit gjorde med den.
