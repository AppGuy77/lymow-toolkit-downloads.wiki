🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt) · [🇨🇳 简体中文](Advanced-Data-Tab-zh) · [🇵🇱 Polski](Advanced-Data-Tab-pl) · [🇭🇷 Hrvatski](Advanced-Data-Tab-hr) · [🇸🇮 Slovenščina](Advanced-Data-Tab-sl) · [🇳🇴 Norsk bokmål](Advanced-Data-Tab-nb) · [🇲🇾 Bahasa Melayu](Advanced-Data-Tab-ms) · [🇮🇳 தமிழ்](Advanced-Data-Tab-ta)

# 📜 Lisätiedot-välilehti

Kaikki edistynyt yhdessä paikassa, avattavina osioina. Mikään täällä ei ole tarpeen jokapäiväisessä leikkuussa — mutta täältä katsot, kun jokin meni pieleen, ja tästä syntyy hyvä virheilmoitus.

## Leikkuuhistoria ja kokonaismäärät 🧰

Valmiit leikkuusi ja juoksevat kokonaismäärät: leikattu pinta-ala, käytetty aika ja tehdyt leikkuut.

**Lataa se.** Leikkuuhistoria-osiossa on **Vientijakso** — Tänään, Tämä viikko, Viimeiset 30 päivää, Kaikki tai mukautettu alkaen/päättyen — sekä **📋 Copy · ⬇ CSV · ⬇ TXT**. Tiedosto on jaettu kolmeen osaan: **juoksevat kokonaismääräsi**, **jokainen leikkuu** jaksolla (päivämäärä, alueet, pinta-ala, %, aika ja käytetty akku) sekä **aluekohtainen erittely**. Aluekohtaiset asetukset ovat **nykyiset** karttasi asetukset, koska leikkuri tallentaa, mitkä alueet kukin leikkuu leikkasi sekä sen pinta-alan/ajan/%:n, mutta ei asetuksia, joita se käytti tuolloin. Suuri **Kaikki**-vienti lukee koko pilvihistorian, joten se voi kestää hetken — painikkeissa näkyy pyörintäkuvake ja ne pysyvät poissa käytöstä, kunnes tiedosto on valmis, joten yksi napautus riittää.

## Reaaliaikainen diagnostiikka 🧰

- **Moottorin ja terien tila** — ajo- ja teräongelmat, joita leikkuri ilmoittaa, selkokielellä:
  ylikuumeneminen, jumi/vastus, ylivirta, jumissa, nosto/kallistus. Myös moottorin lämpötila ja virrankulutus
  ovat täällä; suuri virta tarkoittaa, että moottori kamppailee jotakin vastaan.
- **Toolkit-tietokone** — vapaa tila asemalla, jolla Toolkitin data on, reaaliajassa. Muuttuu punaiseksi alle
  2 GB:n: Home Assistantissa se on raja, jonka alapuolella lisäosien päivityksiä ei enää tarjota ja tietokanta voi
  pettää. Tämä paneeli aukeaa silloinkin, kun Home Assistantin oma Tallennustila-sivu ei aukea.
  Se kertoo myös, kun asema on **vain luku -tilassa** (Linux tekee niin levyvirheen jälkeen — asema saattaa olla
  vikaantumassa): silloin mitään ei voi tallentaa, ja leikkurin komennot lähtevät silti, mutta ilmoittavat, ettei varmuuskopiota tallennettu.
- **RTK / GPS** — paikannuksen laatu (Ei paikannusta / Kelluva / RTK kiinnitetty) Toolkitin tuomiona leikkurin paikannuslipusta ja RTK-vastaanottimen omasta tuoreesta lukemasta (huomautus kertoo, kumpi ratkaisi, kun ne ovat eri mieltä), vaakasuuntainen tarkkuus metreinä, seuratut satelliitit taajuusalueittain, signaali-kohinasuhde ja tukiaseman korjaustiedon ikä (pienempi on tuoreempi ja parempi).
- **Verkko / mobiiliverkko** — millä yhteydellä leikkuri on, Wi-Fi-verkon nimi ja signaali, LTE-signaali, SIM-kortin
  tila.
- **Kaikki (kaikki tulkitut kentät)** — jokainen arvo, jonka leikkuri lähettää, raakana. Hyödyllinen, kun joku pyytää sinua tarkistamaan
  jotain tiettyä.

Vie osoitin minkä tahansa arvon vieressä olevan **?**-merkin päälle saadaksesi selkokielisen selityksen siitä, mitä se tarkoittaa.

## 🔋 Akku ja lataus *(v1.46, uudistettu versiossa v1.49)*

Akku tekee kolmea eri asiaa, ja versioon v1.49 asti tämä loki näki niistä vain yhden. Se tiesi,
latasiko leikkuri, joten **kaikki muu kirjattiin latausasemalla seisomiseksi** — myös
valmiit leikkuut. Leikkuu, joka käytti 63 % akusta kahdessa tunnissa, näkyi muodossa *”Latausasemalla, ei
lataa — 99 % → 36 %”*, ja se veti mukanaan seisonta-ajan purkautumislukemaa.

Leikkaaminen, uudelleenlataus ja latausasemalla seisominen ovat nyt kolme erillistä asiaa.

**Leikkaaminen** — yksi käynti pois latausasemalta, lähdöstä paluuseen, mukaan lukien kotimatka
ja kaikki kauko-ohjattu ajo. Se näyttää, mitä tuo käynti maksoi: tunnissa käytetty akku ja **kuinka paljon
nurmikkoa sillä sai**, omissa yksiköissäsi. Juuri tuota viimeistä lukua kannattaa seurata kauden mittaan —
akkuprosenttia kohti leikatun nurmikon väheneminen on tapa, jolla tylsät terät, tuuhea kasvu tai vanheneva
akku paljastuvat ennen kuin ne yllättävät sinut.

**Uudelleenlataus** — yksi täyttö, prosentista, jolla leikkuri saapui asemalle, aina täyteen, yhdellä rivillä.
Latausasemalla oleva Lymow ei lataa täyteen ja pysähdy: se valuu muutaman prosentin alas, täydentää itsensä
takaisin ja toistaa tämän, usein kymmeniä kertoja päivässä. Todellinen täyttö jakautuu monelle tällaiselle
kierrolle, joten ne kootaan takaisin yhteen — tauot mukaan lukien, koska sekin aika kuuluu siihen, kauanko se
kesti. Jo täyteen ladatun akun pientä täydennystä ei lasketa uudelleenlataukseksi.

**Latausasemalla** — hidas purkautuminen asemalla ollessa, mitattuna vain aidosti asemalla vietetystä ajasta.

Niiden alla säilytetään täydellinen kytkentä- ja irrotushistoria täsmälleen kuten ennenkin, koska juuri se tekee
latausviasta luettavan: jokainen vika, jonka leikkuri ilmoitti sillä hetkellä, näkyy omalla rivillään,
mikä muuttaa *”taas virhe 51”* muotoon *”virhe 51 sen jälkeen, kun se oli ladannut neljäkymmentä minuuttia”*.

Se avautuu selkokielisellä yhteenvedolla viime päivästä, esimerkiksi:

> Leikkaaminen käytti noin 27 % akusta tunnissa 2 leikkuun aikana. Uudelleenlataus kesti noin 1,2 tuntia palauttaakseen
> takaisin 63 %. Asemalla seistessä se menettää noin 3 % tunnissa. Vika ilmoitettiin kahdesti latauksen aikana:
> Latausta ei havaita.

**Ennen versiota v1.49** kirjatut rivit jätetään ennalleen eikä niitä lasketa kumpaankaan lukemaan — ne eivät
voi kertoa, kumpi kahdesta ne olivat, ja arvaaminen palauttaisi leikkaamisen takaisin latausaseman lukemaan.
**Tallenna lataus** -asetuksen kytkeminen pois ja takaisin päälle aloittaa puhtaan lokin.

Yksi rivi latauksen tilan **muutosta** kohti, ei koskaan yhtä riviä lukemaa kohti, joten viikon asemalla ollut
leikkuri ei täytä tiedostoa. Tallennus on oletuksena päällä: se lukee tietoja, joita leikkuri jo lähettää,
joten se ei lisää pilvikäyttöä. Käytössä on kytkin uusien rivien pysäyttämiseen ja 🗑, jolla historian voi tyhjentää.

## ☁️ Pilviliikenne 🧰 *(v2.8.1)*

Kuinka paljon Toolkit viestii tämän leikkurin kanssa Lymow-pilven kautta:

- **Viimeisen tunnin aikana lähetetyt viestit.**
- **Tila** — mitä se tekee juuri nyt, yhdellä rivillä:
  - **Lepotilassa** — ei yhteyttä, mitään ei lähetetä, kuten virallinen sovellus suljettuna; Lymow'n seuraava viesti herättää sen.
  - **Pysähdyksissä** — ei tallennettavaa, mitään ei lähetetä; lepotilaan minuutin kuluessa.
  - **Lataus** — akku luetaan 5 minuutin välein *Täyteen ladattu* -ilmoitustasi varten.
  - **Leikkaa** — yksi viesti 30 sekunnin välein (leikkuri ilmoittaa sijaintinsa ja tilansa itse); kun lämpökartta
    on päällä, jokainen leikkurin vastaanottimen tekemä RTK-lukema; kun vain vahti on päällä, yksi 15 sekunnin välein.
  - **Tämä sivu on auki** — tila 3 sekunnin välein ja leikatun alueen väritys 3 sekunnin välein leikkuun aikana.
  - **Ei vastaa** — leikkuri ei vastaa (sammutettu, ei signaalia): yksi viesti minuutissa, lepotilaan
    5 minuutin kuluttua, ellei joku katso.
- **Leikkurin viimeisin vastaus** ja **Yhteys** — yhteydessä tai lepotilassa, ja miksi yhteys pidetään yllä (”Toolkitin
  aikataulu on alkamassa”, ”vahti odottaa leikkuun jatkamista”, …).

Kun leikkuri on pysähdyksissä ilman mitään tallennettavaa, Toolkit katkaisee yhteyden minuuttia myöhemmin ja yhdistää
uudelleen heti, kun Lymow kertoo leikkurin aloittaneen, jatkaneen tai pysähtyneen virheeseen, kun avaat sivun tai lähetät
komennon, ennen Toolkitin aikataulua sekä kameraa varten. **Pysy yhteydessä koko ajan** (Asetukset → Yhteydet)
pitää yhteyden yllä, kuten ennenkin. Lepotila ei ole Home Assistantille ”offline”: se säilyttää viimeisimmät arvot.

## Tapahtumaloki 🧰

**Säilytä (päivää)** *(v2.9.2)*: Tapahtumalokilla, Telemetriahistorialla, Akku ja lataus -lokilla sekä RTK-lokilla on kullakin
**Säilytä**-kenttä kytkimensä vieressä. Kukin säilyttää viimeiset 1–365 päivää (30, ellet muuta sitä); vanhemmat merkinnät
poistetaan tunnin välein.

Päivätty historia kaikesta olennaisesta. Laivastotilassa **Näytä**-valinnalla valitaan **Tämän välilehden leikkuri** tai **Kaikki leikkurit** — kaikkien
leikkurien tapahtumat yhdessä aikajärjestyksessä olevassa luettelossa, ja jokainen rivi alkaa leikkurin nimellä *(v2.15.0)*; ladattu loki nimetään
sen leikkurin mukaan, jonka tapahtumia se sisältää.

- Jokainen **muutos siinä, mitä leikkuri tekee** — aloitus, jatko, keskeytys, paluu kotiin, telakoituminen,
  lataus, täyteen ladattu, odotus, kauko-ohjaus, päivitys — ja **kuka sen aiheutti**: se Toolkitin osa,
  joka lähetti komennon (mikä painike, sääntö tai vahti), tai **ei Toolkitin antama komento**, kun
  virallinen sovellus, toinen Toolkit samalla tilillä tai leikkuri itse teki sen. Leikkurin oman ajastuksen
  käynnistämä aloitus nimetään sellaiseksi, kun leikkuri ilmoittaa siitä. *(v2.8.0)*
- Aloitus-, jatko- ja päättymisrivit **nimeävät alueet** — ”2/5 aluetta”, ”kaikki 5 aluetta” tai ”alueita ei ole vielä
  ilmoitettu”, jota seuraa alueet nimeävä rivi heti, kun leikkuri ilmoittaa ne — ja värilliset merkit tekevät niistä helposti löydettäviä:
  🟢 aloitettu, 🟡 keskeytetty, 🟣 jatkettu.
- Jokainen **turvakeskeytys, automaattinen jatko ja uudelleenyritys** — sekä sijainti ja lukemat, jotka
  sen laukaisivat.
- Jokainen **virhe ja varoitus, jonka leikkuri ilmoittaa, käännettynä selkokielelle** — ”Terän
  ylivirta”, ”Leikkuri jumissa”, ”Heikko RTK-signaali” ja niin edelleen.
- **Yhteystapahtumat** — yhteyden katkeamiset, uudelleenyhdistämiset ja tilin päällekkäiskäyttö (”Toinen
  sovellus käyttää tämän Lymow-tilin yhteyttä”).
- **RTK-tukiaseman vaihdot**, mukana kunkin sarjanumeron 4 viimeistä merkkiä ja tieto siitä, kuka tukiaseman vaihtoi.
- *(v2.8.1)* **📤 Lähetetty leikkurille** — jokainen Toolkitin lähettämä komento ja se, mikä sen lähetti, joten ”EI Toolkitin
  antama komento” voidaan tarkistaa luettelosta. Jokainen muutos siinä, mitä leikkuri tekee, kirjataan nyt heti sen
  tapahtuessa (ei vain ne, jotka säännöllinen tarkistus sattui huomaamaan), leikkurin ajaminen Kauko-ohjaus-välilehdeltä
  merkitään Toolkitin tekemäksi, leikkurin oman ajastuksen aloittama leikkuu nimetään sellaiseksi joka kerta, ja aloitus,
  josta leikkuri ilmoittaa hetken myöhemmin, saa jatkorivin.
- *(v2.8.1)* Rivit **Lymow'n omat viestit** (📲 ”Leikkuu on alkanut…”), **Varoitukset ja virheet tallennettu** ja **Peruuta
  leikkuut, joita Toolkit ei aloittanut: päällä/pois** sekä rivit **😴 Yhteys pilveen katkaistu, kunnes sitä tarvitaan / ⏰ Yhdistetty uudelleen pilveen** syineen.

Jokaisella rivillä on kellonajan lisäksi myös **päivämäärä**.

**Se säilytetään levyllä**, joten se selviää uudelleenkäynnistyksestä, päivityksestä tai vain selaimen
sulkemisesta — aamulla lukemassasi lokissa on yhä eilinen yö tallessa.

**Tallenna tapahtumat** kytkee leikkurin virhe- ja varoituskoodit päälle tai pois; **kaikki muu kirjataan
aina** — aloitukset, pysähdykset, telakoitumiset, Toolkitin omat komennot ja turvatoimet. Versio v2.8.0 kytki sen
kertaalleen päälle kaikille.
Käynnistyksen aikana välkkyvät ohimenevät koodit (kuten ”Paikannuspalvelun alustuksen aikakatkaisu”) kirjataan
säästeliäästi, jotteivät ne täytä luetteloa.

**📋 Kopioi** nappaa näytöllä näkyvän; **⬇️ Lataa (.txt)** tallentaa koko tallennetun lokin tekstitiedostona —
se on hyödyllisin yksittäinen asia, jonka voi liittää [virheilmoitukseen](Reporting-Bugs-and-Security-fi).

## RTK-lokit 🧰

LoRa-radion tai GPS-navigoinnin ongelmien jäljittämiseen.

- Reaaliaikainen **bittiä sekunnissa**- ja **tarkkuus**lukema otsikkopalkissa.
- Valinnainen **tallennin**, joka kirjaa GPS- ja LoRa-tiedot yhdessä, **yksi rivi sykettä kohti**. Se
  jatkaa tallentamista **ilman avointa selainta**.
- **Versiosta v1.48.2** alkaen tallennuksen ollessa päällä Toolkit kysyy leikkurilta **noin 2 sekunnin välein**
  tavanomaisen 30:n sijaan silloin, kun kukaan ei katso — niin nopeasti kuin leikkuri vastaa. Sillä on
  merkitystä: aiemmin loki näytti, kuinka usein *Toolkit* kysyi, eikä sitä, kuinka usein *leikkurisi* ilmoitti
  tiedot, joten nopeasti ilmoittava leikkuri näytti samalta kuin hitaasti ilmoittava. **Se käyttää huomattavasti
  enemmän dataa ollessaan päällä — kytke se pois, kun olet saanut kaappauksen valmiiksi.**
- Lajittele se, suodata GNSS:n tai LoRan mukaan, **📋 kopioi** se tai **vie CSV- tai TXT-muotoon** — lataus
  vastaa sitä välilehteä, jolla olet.
- Jokainen rivi alkaa sarakkeella **Leikkuri** — mikä laite sen tuotti, jotta useiden laitteiden lokit pysyvät
  tunnistettavina — jota seuraa **Tila**: mitä tuo leikkuri teki sillä hetkellä (Leikkaa, Keskeytetty,
  Palaa latausasemalle, Latautuu, Kauko-ohjaus ja niin edelleen). Tila on se konteksti, jonka rivin loppuosa
  tarvitsee. Heikko paikannus leikkurin seisoessa latausasemalla räystään alla on normaalia; samat lukemat
  **Leikkaa**-tilan aikana ovat se vika, jota jäljität. Molemmat sarakkeet ovat myös CSV- ja TXT-latauksissa,
  tila sanoiksi kirjoitettuna.
- Sitten näytteen aika ja lukemat: paikannuksen laatu leikkurin omana lippuna (**Paik. laatu**) ja Toolkitin tuomiona (**Paikannus** — lippu, jota RTK-vastaanottimen tuore lukema nostaa; arvo, jota tarkkuusvalvonta arvioi) rinnakkain, tarkkuus, korjaustiedon ikä, LoRa-läpäisy kanavittain, tukiaseman tila ja virhesuhde, **satelliitit yhteensä ja määrät taajuusalueittain (L1/L2/L5)**, **signaali-kohinasuhde taajuusalueittain**, **radiohäiriöt (CW)** ja **vastaanottimen vahvistus (PAG)** kanavittain sekä sijainti.
- **Ennen versiota v1.41.1** tallentamasi lokit näyttävät myös molemmat sarakkeet — tila tallennettiin aina,
  sitä ei vain näytetty. Mitään ei tarvitse tallentaa uudelleen.

> Etkö ole varma, mitä jokin sarake tarkoittaa? **📖 sanasto** (versionumeron vieressä otsikkopalkissa) määrittelee jokaisen
> niistä, avaa jokaisen lyhenteen ja selittää kaikki 113 leikkurin virhe- ja varoituskoodia.

Jos leikkurisi pudottaa RTK-yhteytensä satunnaisesti ja harhailee, kytke tallennin päälle ja anna sen käydä —
vie sitten tapahtumaa ympäröivä ajanjakso. Katso myös automaattinen **katkosloki** kohdassa
**[RTK- ja yhteyskartat](RTK-and-Link-Heat-Maps-fi)**, joka nappaa katkokset itsestään ilman että
sinun tarvitsee katsoa.

## Telemetriahistoria ja kenttäskannerit 🧰

Jatkuvasti päivittyvä historia leikkurin tiedoista sekä tutkimustyökalut, jotka skannaavat reaaliaikaisesta
datasta uusia tai tuntemattomia kenttiä — näin Toolkit kasvaa jatkuvasti leikkurin laiteohjelmiston muuttuessa.
**📋 Kopioi** nappaa koko skannauksen tuloksen.

Nämä ovat vain luku -tarkkailutyökaluja. Niiden ajaminen on turvallista eivätkä ne muuta leikkurissa mitään.

## Mitä liittää virheilmoitukseen

1. **Versiosi** (näkyy otsikkopalkissa).
2. **Tapahtumaloki** — **⬇️ Lataa (.txt)** — ajalta, jolloin vika ilmeni.
3. Mitä odotit vs. mitä tapahtui, ja milloin se tapahtui.
4. Jos kyse on RTK:sta/yhteydestä: **RTK-lokin vienti**.

> ⚠️ **Ennen kuin liität mihinkään julkiseen:** nämä viennit voivat sisältää **GPS-koordinaattisi**,
> jotka ovat kiinteistösi sijainti. Älä liitä raakaa kartta- tai sijaintidataa julkiseen
> issueen. Katso **[Virheiden ja tietoturvaongelmien ilmoittaminen](Reporting-Bugs-and-Security-fi)**.
