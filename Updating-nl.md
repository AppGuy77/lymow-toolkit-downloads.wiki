🌐 [🇬🇧 English](Updating) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · [🇨🇳 简体中文](Updating-zh) · [🇵🇱 Polski](Updating-pl) · [🇭🇷 Hrvatski](Updating-hr) · [🇸🇮 Slovenščina](Updating-sl) · [🇳🇴 Norsk bokmål](Updating-nb) · [🇲🇾 Bahasa Melayu](Updating-ms) · [🇮🇳 தமிழ்](Updating-ta)

# Bijwerken

Vanaf **v1.44.0** laat de Toolkit weten wanneer er een nieuwe versie is, en op Windows, macOS en
Linux kan hij die voor je installeren. Docker en Home Assistant tonen de melding en worden bijgewerkt
zoals altijd.

**Je gegevens blijven altijd bewaard.** Login, kaartback-ups, instellingen, geschiedenis, heatmaps en de
gemaaid-gebied-inkleuring overleven elke update op elk platform. Je hoeft nooit opnieuw in te loggen of
je schema's opnieuw op te bouwen.

Zie **[Releasegeschiedenis](Release-History)** voor wat er in elke versie is veranderd.

## Kom je van de v2 Beta

v2.7.0 is de laatste build op het betakanaal, dat twee weken na die release sluit. Een Windows-, Linux- of macOS-installatie
die de v2.7.0-update heeft gedaan, volgt vanaf dan vanzelf de officiële releases — je hoeft niets te doen. De Home
Assistant-add-on en Docker kunnen niet vanzelf overstappen: er blijft een regel „Ga over naar de officiële repository” onder de
kopregel staan tot de installatie vanuit de officiële repository of image draait. Zie [Beta](Beta-nl) voor de twee stappen.
Je gegevens blijven in beide gevallen bewaard.

## De updatemelding

Een knipperend **⚠️** verschijnt in de kopbalk, na **☕ Doneren**, als er een nieuwe versie beschikbaar is.
Klik erop om te zien wat er is veranderd, en daarna op **Nu bijwerken** (Windows, macOS, Linux).

De melding verschijnt ook als de maaier offline is of er geen maaier is verbonden *(v2.8.4)*: de Toolkit kijkt wanneer de pagina opent,
wanneer hij opnieuw verbinding maakt en wanneer je terugkomt op de pagina (hooguit één keer per uur), naast het schema dat je op het tabblad
Updates kiest. Dat de melding verschijnt, installeert nog niets — dat kies jij, of automatische updates doen het als je die hebt aangezet.

Je ziet hem stoppen, installeren en terugkomen — de pagina herlaadt zichzelf als het klaar is. Het duurt
ongeveer een minuut.

**Het wordt nooit bijgewerkt terwijl er een maaier bezig is.** Als **ook maar één** maaier op het account aan het maaien is, gepauzeerd is,
naar het laadstation gaat of terugkeert, wacht de update tot ze allemaal in het laadstation staan of inactief zijn — sinds v2.8.1 geldt dat
voor elke maaier, niet alleen voor die op het scherm. Een automatische update die tijdens een maaibeurt zou hebben gedraaid, wordt uitgesteld, niet
overgeslagen. Op Linux en macOS installeert de update de pakketten van de nieuwe versie voordat er een bestand wordt vervangen
(v2.8.1); lukt dat niet, dan stopt hij met de reden erbij en blijft de oude versie draaien.

## Het tabblad Updates

Vanaf **v2.7.1** is Updates **een eigen tabblad**, naast Overzicht, Afstandsbediening en Instellingen, in plaats van een sectie binnen Instellingen — zo is het makkelijk te vinden. Alles hieronder staat op dat tabblad.

| Instelling | Wat het doet |
|---|---|
| **Controleren op updates** (keuzelijst) | Hoe vaak er gekeken wordt: elke 4 of 12 uur, dagelijks, wekelijks, maandelijks — of nooit |
| **Controleren op updates** (knop) | Nu meteen kijken, in plaats van te wachten op de volgende geplande controle |
| **Updates automatisch installeren** | Installeert op een tijdstip dat jij kiest. **v2.8.1 zet dit eenmalig aan voor elke installatie**, met een melding — zet je het hier uit, dan blijft het uit |
| **Installeren om** | Het tijdstip van de dag voor automatische installaties — kies er een waarop de maaier normaal in het laadstation staat |
| **Versie om naar terug te draaien** | Terug naar een eerdere versie |

**"Installeren om" gebruikt je [Toolkit-tijdzone](Settings-Tab-nl), niet de klok van de machine waarop hij
draait.** Vóór v1.45.0 werd de klok van de host gebruikt, dus "3:00 uur" op een NAS of server die op UTC stond, betekende
iets heel anders. Stel eerst de tijdzone in.

Alleen echte releases worden ooit aangeboden. Testbuilds (`-inc`-versies) worden nooit aangekondigd.

## Terugdraaien

**Updates → Versie om naar terug te draaien** installeert een eerdere versie.

**Je kunt alleen terugdraaien naar v1.44.0 en nieuwer.** Eerdere releases hebben geen updater aan boord, dus
teruggaan naar zo'n versie zou je geen enkele manier meer geven om weer bij te werken, behalve handmatig opnieuw downloaden.
De keuzelijst biedt ze niet aan.

De lijst is leeg totdat je een versie hebt om naar terug te gaan — dat is normaal op een verse installatie, en
de pagina zegt dat ook in plaats van de optie te verbergen.

Teruggaan is riskanter dan vooruitgaan: een nieuwere versie kan oudere instellingen lezen, maar een
oudere versie heeft nooit iets nieuwers gezien. Ga alleen terug als een nieuwe versie je echt
een probleem heeft bezorgd.

## Windows

Gebruik **Nu bijwerken**, of download de nieuwere **`.msi`** en voer die uit. Hij installeert er gewoon overheen
— elke versie over elke andere — en ruimt na zichzelf op. De service herstart vanzelf,
en je pictogram in het systeemvak komt terug.

Kom je van een oude **`.exe`**-installatie? Gebruik **Nu bijwerken** of voer de `.msi` uit — die neemt dezelfde service en
installatiemap over en verwijdert het oude `.exe`-item uit Apps en onderdelen. Je hoeft niet eerst te verwijderen.

**Schijfruimte.** Tot en met v1.46.1 bewaarde elke machine die ooit had bijgewerkt het laatst gebruikte installatieprogramma —
ongeveer **143 MB**, met het installatielogboek — en niets verwijderde dat ooit. Vanaf v1.46.2 worden beide
verwijderd zodra de update is geland, en alles wat al op je machine is achtergebleven wordt bij de
volgende start opgeruimd. Een mislukte update bewaart zijn installatieprogramma en logboek een week, zodat de fout nog kan worden
onderzocht. De grootte die bij **Apps en onderdelen** wordt getoond, klopt nu ook; die lag voorheen
ruim boven wat er werkelijk is geïnstalleerd.

## macOS

Gebruik **Nu bijwerken**. Om in plaats daarvan handmatig bij te werken, download je de nieuwere `lymow-mac`-release en voer je uit:

```bash
sudo bash install.sh
```

`sudo` is vereist vanaf v1.44.0 — zie **[Installeren op macOS](Install-macOS-nl)** voor de reden.

## Linux / Ubuntu / Raspberry Pi

Gebruik **Nu bijwerken**, of download de nieuwere `lymow-ubuntu`-release, pak die uit en voer opnieuw uit:

```bash
sudo bash install.sh
```

Het is idempotent — het hergebruikt je login en back-ups, werkt de app bij en herstart de service.

## Docker

De Toolkit toont de melding, maar een container kan zichzelf niet vervangen — daarvoor zou toegang tot
de Docker-socket nodig zijn, en dat is root op de host. **Voor automatische updates** heeft het tabblad Updates
**Automatische updates aanzetten**, met genummerde stappen en knoppen om te kopiëren *(v2.8.1)*: een compose-blok voor de
onderhouden Watchtower-fork (`nickfedor/watchtower`) die alleen de container `lymow-toolkit` bijwerkt, om 3:00 uur 's nachts
in jouw tijdzone. Werk hem anders op de normale manier bij:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

`docker image prune -f` verwijdert de images van oude versies die niets meer gebruikt — veel Docker-installaties bewaren anders elke
oude versie. Het eigen logboek van de container wordt door de compose-bestanden beperkt tot 3 × 10 MB *(v2.8.3)*.

### Bijwerken vanaf een versie ouder dan v1.44.0 — doe dit één keer

Oudere installaties **bouwen de image op je eigen machine** in plaats van een voorgebouwde te downloaden, dus
`docker compose pull` doet daar niets en elke update bouwt helemaal opnieuw.

Vervang je `docker-compose.yml` door die in de nieuwe `lymow-docker`-download, of pas de
build-regel zelf aan:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

Daarna `docker compose pull && docker compose up -d`. Vanaf dan is een update gewoon een download.
Je `./data` — login, instellingen, kaartback-ups — blijft onaangetast.

**Om automatisch bij te werken**, draai je [Watchtower](https://hub.docker.com/r/nickfedor/watchtower) (de onderhouden fork die het tabblad Updates gebruikt) ernaast:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

Je map `./data` blijft door dit alles onaangetast.

## Home Assistant

Home Assistant toont een knop **Update** op de pagina van de add-on als er een nieuwe versie is. Klik
erop — dat is het hele proces.

**Om automatisch bij te werken**, zet je **Automatisch bijwerken** aan op diezelfde add-on-pagina. **Watchdog**,
ernaast, herstart de add-on als die ooit stopt — de moeite waard om aan te zetten voor een maaier die wordt bewaakt.
**v2.8.1 zet ze allebei eenmalig aan** voor de add-on (Home Assistant bevestigt het), en het tabblad Updates van de Toolkit
toont beide schakelaars.

Add-on-updates zijn van Supervisor, die al weet hoe ze veilig moeten, dus de Toolkit
probeert het niet zelf te doen.

## Hoe weet ik welke versie ik heb?

Die staat in de kopbalk van het dashboard. Als daar ooit **0.0.0** staat, is er iets misgegaan bij de
installatie — meld dat in een [bugrapport](Reporting-Bugs-and-Security-nl).

## Moet ik bijwerken?

Ja, over het algemeen wel — de meeste releases zijn bugfixes voor dingen waar mensen in de praktijk tegenaan lopen, en de
[changelog](Release-History) is in gewone taal geschreven, zodat je kunt zien of een fix jou
raakt. Alleen de nieuwste versie wordt ondersteund voor bugrapporten en beveiligingsfixes.
