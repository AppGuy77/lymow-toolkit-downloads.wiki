🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · [🇨🇳 简体中文](Updating-zh) · [🇵🇱 Polski](Updating-pl) · [🇭🇷 Hrvatski](Updating-hr) · [🇸🇮 Slovenščina](Updating-sl) · [🇳🇴 Norsk bokmål](Updating-nb) · [🇲🇾 Bahasa Melayu](Updating-ms) · [🇮🇳 தமிழ்](Updating-ta)

# Päivittäminen

Versiosta **v1.44.0** alkaen Toolkit kertoo, kun uusi versio on julkaistu, ja Windowsissa, macOS:ssä ja
Linuxissa se voi asentaa sen puolestasi. Docker ja Home Assistant näyttävät ilmoituksen, ja ne päivitetään
kuten aina ennenkin.

**Tietosi säilyvät aina.** Kirjautuminen, kartan varmuuskopiot, asetukset, historia, kartat ja
leikatun alueen merkinnät säilyvät jokaisen päivityksen yli jokaisella alustalla. Sinun ei koskaan tarvitse kirjautua uudelleen tai
rakentaa aikataulujasi uudelleen.

Katso **[Julkaisuhistoria](Release-History)**, mikä muuttui kussakin versiossa.

## Tuletko v2 Betasta

v2.7.0 on betakanavan viimeinen versio, ja kanava sulkeutuu kaksi viikkoa sen julkaisun jälkeen. Windows-, Linux- tai
macOS-asennus, joka otti v2.7.0-päivityksen, seuraa siitä lähtien virallisia julkaisuja itsestään — mitään ei tarvitse tehdä.
Home Assistant -lisäosa ja Docker eivät voi vaihtaa itsestään: otsikon alla pysyy rivi ”Siirry viralliseen tietovarastoon”,
kunnes asennus pyörii virallisesta tietovarastosta tai kuvasta. Katso kaksi vaihetta sivulta [Beta](Beta-fi).
Tietosi säilyvät joka tapauksessa.

## Päivitysilmoitus

Vilkkuva **⚠️** ilmestyy yläpalkkiin **☕ Lahjoita** -painikkeen jälkeen, kun uusi versio on saatavilla.
Napsauta sitä nähdäksesi, mikä muuttui, ja sitten **Päivitä nyt** (Windows, macOS, Linux).

Se näkyy silloinkin, kun leikkuri on offline-tilassa tai yhtään leikkuria ei ole yhdistetty *(v2.8.4)*: Toolkit tarkistaa
päivitykset, kun sivu avautuu, kun yhteys palaa ja kun palaat sivulle (enintään kerran tunnissa), sen aikataulun lisäksi,
jonka valitset Päivitykset-välilehdellä. Pelkkä ilmoitus ei asenna mitään — asennuksesta päätät sinä, tai automaattiset
päivitykset, jos olet kytkenyt ne päälle.

Näet sen pysähtyvän, asentavan ja palaavan — sivu latautuu itse uudelleen, kun se on valmis. Se kestää
noin minuutin.

**Se ei koskaan päivitä leikkurin työskennellessä.** Jos **mikä tahansa** tilin leikkuri leikkaa, on keskeytettynä,
telakoituu tai palaa latausasemalle, päivitys odottaa, kunnes ne kaikki ovat latausasemalla tai valmiustilassa — versiosta v2.8.1
alkaen jokainen leikkuri, ei vain näytöllä oleva. Automaattinen päivitys, joka olisi ajettu leikkuun aikana, lykätään, ei
ohiteta. Linuxissa ja macOS:ssä päivitys asentaa uuden version paketit ennen kuin se vaihtaa yhtään tiedostoa
(v2.8.1); jos se epäonnistuu, päivitys pysähtyy ja kertoo syyn, ja vanha versio jatkaa toimintaansa.

## Päivitykset-välilehti

Versiosta **v2.7.1** alkaen Päivitykset on **oma välilehtensä** Yleiskuvan, Kauko-ohjauksen ja Asetusten vieressä sen sijaan, että se olisi Asetusten sisällä oleva osio — joten se on helppo löytää. Kaikki alla oleva on tällä välilehdellä.

| Asetus | Mitä se tekee |
|---|---|
| **Tarkista päivitykset** (pudotusvalikko) | Kuinka usein tarkistetaan: 4 tai 12 tunnin välein, päivittäin, viikoittain, kuukausittain — tai ei koskaan |
| **Tarkista päivitykset** (painike) | Tarkista heti sen sijaan, että odotettaisiin seuraavaa aikataulutettua tarkistusta |
| **Asenna päivitykset automaattisesti** | Asentaa valitsemaasi aikaan. **v2.8.1 kytkee sen kerran päälle jokaisessa asennuksessa** ja näyttää ilmoituksen — kytke se tässä pois, niin se pysyy pois päältä |
| **Asenna klo** | Automaattisten asennusten kellonaika — valitse sellainen, jolloin leikkuri on yleensä latausasemalla |
| **Palautettava versio** | Palaa aiempaan versioon |

**”Asenna klo” käyttää [Toolkitin aikavyöhykettä](Settings-Tab-fi), ei sitä ajavan koneen
kelloa.** Ennen versiota v1.45.0 se käytti isäntäkoneen kelloa, joten ”3:00” UTC-aikaan asetetulla NAS:lla tai palvelimella tarkoitti
aivan muuta. Aseta ensin aikavyöhyke.

Vain oikeita julkaisuja tarjotaan koskaan. Testiversioita (`-inc`-versiot) ei koskaan mainosteta.

## Aiemman version palautus

**Päivitykset → Palautettava versio** asentaa aiemman version.

**Vain versioon v1.44.0 ja uudempiin voi palata.** Aiemmissa julkaisuissa ei ole päivitystoimintoa, joten
niihin palaaminen jättäisi sinut ilman mahdollisuutta päivittää uudelleen muuten kuin lataamalla käsin.
Valitsin ei tarjoa niitä.

Luettelo on tyhjä, kunnes sinulla on versio, johon palata — se on normaalia tuoreessa asennuksessa, ja
sivu sanoo sen sen sijaan, että piilottaisi vaihtoehdon.

Taaksepäin meneminen on riskialttiimpaa kuin eteenpäin: uudempi versio osaa lukea vanhempia asetuksia, mutta
vanhempi versio ei ole koskaan nähnyt mitään uudempaa. Palaa taaksepäin vain, jos uusi versio on oikeasti aiheuttanut
sinulle ongelman.

## Windows

Käytä **Päivitä nyt** -painiketta tai lataa uudempi **`.msi`** ja aja se. Se asentuu suoraan vanhan
päälle — mikä tahansa versio minkä tahansa muun päälle — ja siivoaa jälkensä. Palvelu käynnistyy uudelleen itsestään,
ja ilmaisinalueen kuvakkeesi palaa.

Tuletko vanhasta **`.exe`**-asennuksesta? Käytä **Päivitä nyt** -painiketta tai aja `.msi` — se ottaa haltuunsa saman palvelun ja
asennuskansion ja poistaa vanhan `.exe`-merkinnän kohdasta Lisää tai poista sovellus. Ensin ei tarvitse poistaa asennusta.

**Levytila.** Versioon v1.46.1 asti jokainen koskaan päivittänyt kone säilytti viimeksi käyttämänsä asennusohjelman —
noin **143 MB** asennuslokin kanssa — eikä mikään koskaan poistanut sitä. Versiosta v1.46.2 alkaen molemmat
poistetaan, kun päivitys on valmis, ja kaikki koneellesi jo jäänyt siivotaan
seuraavalla käynnistyksellä. Epäonnistunut päivitys säilyttää asennusohjelmansa ja lokinsa viikon, jotta epäonnistuminen voidaan yhä
selvittää. Myös **Lisää tai poista sovellus** -kohdassa näytetty koko on nyt oikein; aiemmin se ilmoitettiin
selvästi todellista asennusta suurempana.

## macOS

Käytä **Päivitä nyt** -painiketta. Jos haluat päivittää käsin, lataa uudempi `lymow-mac`-julkaisu ja aja:

```bash
sudo bash install.sh
```

`sudo` vaaditaan versiosta v1.44.0 alkaen — katso syy kohdasta **[Asennus macOS:ään](Install-macOS-fi)**.

## Linux / Ubuntu / Raspberry Pi

Käytä **Päivitä nyt** -painiketta tai lataa uudempi `lymow-ubuntu`-julkaisu, pura se ja aja uudelleen:

```bash
sudo bash install.sh
```

Se on idempotentti — se käyttää olemassa olevaa kirjautumistasi ja varmuuskopioitasi, päivittää sovelluksen ja käynnistää palvelun uudelleen.

## Docker

Toolkit näyttää ilmoituksen, mutta kontti ei voi korvata itseään — se vaatisi pääsyn
Docker-sockettiin, joka on root-tasoinen isäntäkoneella. **Automaattisia päivityksiä varten** Päivitykset-välilehdellä on
kohta **Ota automaattiset päivitykset käyttöön**, jossa on numeroidut vaiheet ja Kopioi-painikkeet *(v2.8.1)*: compose-lohko
ylläpidetylle Watchtower-haaralle (`nickfedor/watchtower`), joka päivittää vain `lymow-toolkit`-kontin klo 3.00
aikavyöhykkeesi mukaan. Muuten päivitä se tavalliseen tapaan:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

`docker image prune -f` poistaa vanhojen versioiden levykuvat, joita mikään ei enää käytä — muuten monet Docker-asennukset säilyttävät
jokaisen vanhan version. Compose-tiedostot rajoittavat kontin oman lokin kokoon 3 × 10 MB *(v2.8.3)*.

### Päivitys versiota v1.44.0 vanhemmasta versiosta — tee tämä kerran

Vanhemmat asennukset **rakentavat levykuvan omalla koneellasi** sen sijaan, että hakisivat valmiiksi rakennetun, joten
`docker compose pull` ei tee niille mitään ja jokainen päivitys rakentaa kaiken alusta.

Korvaa `docker-compose.yml`-tiedostosi uuden `lymow-docker`-latauksen tiedostolla tai muuta
build-rivi itse:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

Sitten `docker compose pull && docker compose up -d`. Siitä lähtien päivitykset ovat pelkkä lataus.
`./data`-kansioosi — kirjautuminen, asetukset, kartan varmuuskopiot — ei kosketa.

**Automaattista päivitystä varten** aja [Watchtower](https://hub.docker.com/r/nickfedor/watchtower) (ylläpidetty haara, jota Päivitykset-välilehti käyttää) sen rinnalla:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

`./data`-kansioosi mikään näistä ei koske.

## Home Assistant

Home Assistant näyttää lisäosan sivulla **Päivitä**-painikkeen, kun uusi versio on julkaistu. Napsauta
sitä — siinä koko prosessi.

**Automaattista päivitystä varten** kytke samalla lisäosan sivulla päälle **Automaattinen päivitys**. Sen vieressä oleva **Watchdog**
käynnistää lisäosan uudelleen, jos se joskus pysähtyy — kannattaa pitää päällä, kun leikkuria valvotaan.
**v2.8.1 kytkee molemmat kerran päälle** lisäosalle (Home Assistant vahvistaa sen), ja Toolkitin Päivitykset-välilehti
näyttää molemmat kytkimet.

Lisäosien päivitykset kuuluvat Supervisorille, joka osaa jo tehdä ne turvallisesti, joten Toolkit
ei yritä tehdä sitä itse.

## Mistä tiedän, mikä versio minulla on?

Se näkyy ohjauspaneelin yläpalkissa. Jos siinä joskus lukee **0.0.0**, asennuksessa meni jotakin
pieleen — kerro siitä [virheilmoituksessa](Reporting-Bugs-and-Security-fi).

## Kannattaako päivittää?

Yleensä kyllä — useimmat julkaisut ovat korjauksia asioihin, joihin ihmiset ovat käytännössä törmänneet, ja
[muutosloki](Release-History) on kirjoitettu selkokielellä, jotta näet, koskeeko korjaus
sinua. Vain uusin versio on tuettu virheilmoituksia ja tietoturvakorjauksia varten.
