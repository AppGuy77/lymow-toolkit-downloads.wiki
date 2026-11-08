🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt) · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · [🇵🇱 Polski](Home-Assistant-Entities-pl) · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Leikkurisi Home Assistantissa

Kaksi eri asiaa jakaa täällä nimen ”Home Assistant”, ja on hyvä tietää, kumman
haluat:

| | Mikä se on |
|---|---|
| **[Sovellus (lisäosa)](Install-Home-Assistant-fi)** | Koko Toolkitin ohjauspaneeli, joka pyörii Home Assistant -koneellasi. |
| **Tämä sivu** | Julkaisee leikkurisi **Home Assistantiin** laitteena, jonka entiteeteillä voit automatisoida. |

Ne toimivat yhdessä, ja voit ajaa kumman tahansa yksinäänkin. Tämä sivu käsittelee jälkimmäistä.

---

> **Ei Home Assistantia?** Samat ilmoitukset tavoittavat puhelimesi ilman sovellusta ja ilman Home Assistantia:
> **[Push-ilmoitukset](Push-Notifications-fi)**. Yksi kanava kerrallaan — toisen kytkeminen päälle kytkee toisen pois.

## Mitä saat

Laitteen, jossa on noin **70 entiteettiä**: akku, tila ja virheet, RTK-paikannus, tarkkuus, satelliitit
ja korjauksen ikä, WiFi tai 4G signaalin voimakkuuden kera, leikkuukorkeus, terien ja ajon nopeus, leikkuukerran
pinta-ala, aika ja edistyminen, elinaikaiset kokonaismäärät, karttaluettelo, laiteohjelmisto- ja sarjanumerot.

**RTK fix** on Toolkitin tuomio, ei raaka lippu: leikkurin paikannuslippu, jota RTK-vastaanottimen oma tuore lukema nostaa, kun se sanoo Kiinnitetty tai Kelluva — sama arvo, jota tarkkuusvalvonta arvioi (v2.2.2). Raaka lippu on edelleen saatavilla nimellä **Position quality**.

Kaksi hyödyllisintä ovat **Nykyinen alue** ja **Nykyinen käytävä**. Leikkuri ei ilmoita kumpaakaan —
Toolkit päättelee ne sijainnistaan karttaasi vasten. Siellä missä alueet menevät päällekkäin, Nykyinen alue on se alue, jota parhaillaan leikataan — alue, jonka käynnissä oleva leikkuu valitsi eikä ole vielä saanut valmiiksi — ei mikä tahansa monikulmio, jonka sisällä leikkuri sattuu olemaan. **Latausaseman käytävässä** -tilan syttyminen on
siisti autotallin oven avaaja, paljon parempi kuin pelkän tilan arvailu.

Kun **Salli Home Assistantin ohjata leikkuria** kytketään päälle, mukaan tulevat leikkurientiteetti (aloita, keskeytä, latausasemalle), Latausasemalle (pidä tehtävä), Asemalle ja peruuta tehtävä, Peruuta tehtävä, Kuittaa virhe, Itsetarkistus ja Valot-kytkin, joten automaatiosi ja ilmoitusten painikkeet voivat ohjata leikkuria. Päälle kytkettäessä kysytään, pitäisikö leikkurin pysyä yhteydessä pilveen vai vain vastata komentoihin *(v2.8.6)* — katso **Pysy yhteydessä koko ajan** sivulta **[Asetukset](Settings-Tab-fi)**. Kauko-ohjausajo ei ole Home Assistant -entiteetti: se on Toolkitin oma kauko-ohjausnäkymä kojelaudalla. **Tehdasasetusten palautusta ei koskaan julkaista.**

> Versiosta v1.50.2 alkaen ei ole erillistä kameraentiteettiä eikä Kamera-kytkintä — livekamera on
> ohjauspaneelin kauko-ohjauskortissa (Toolkitin oma Kauko-ohjaus-välilehti, upotettuna alle). Jos sinulla oli vanha
> kameraentiteetti, päivitys poistaa sen puolestasi.

---

## Entiteettien nimet

Leikkurin entiteetit nimetään leikkurin mukaan: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`,
`lawn_mower.johnny_5_mower` (välilyönneistä tulee alaviivoja). Uudet entiteetit saavat nämä nimet itsestään. Jo olemassa
olevat entiteettisi säilyttävät vanhat nimensä (kuten `sensor.device_3ee0c0ecf1e4_battery`), kunnes nimeät ne uudelleen kohdassa
**Asetukset → Home Assistant → Entiteettien nimet**:

| | |
|---|---|
| **Esikatsele** | Näyttää jokaisen entiteetin vanhan ja uuden nimen, automaatiot, skriptit, tilanteet ja kojelaudat, jotka päivitettäisiin, sekä kaiken, mikä on muutettava käsin. Ei muuta mitään. |
| **Nimeä uudelleen nyt** | Tallentaa varmuuskopion, nimeää entiteetit uudelleen (niiden historia siirtyy mukana) ja päivittää niitä käyttävät automaatiot, skriptit, tilanteet ja kojelaudat. YAML-tiedostoissa säilytettävät kohteet luetellaan tarkan, käsin tehtävän muutoksen kera. |
| **Lataus** | Tallentaa nuo kohteet **nykyisellään** tai **leikkurin nimen mukaisilla tunnuksilla**, ja niiden alla on luettelo jokaisesta vanhasta ja uudesta nimestä etsimistä ja korvaamista varten. |
| **Palauta / Päivitä** | Vie ladatun (tai muokatun) tiedoston takaisin Home Assistantiin varmuuskopioituaan ensin sen, mitä se korvaa. |

**Ota Home Assistant ja automaatiot käyttöön** -asetuksen kytkeminen pois tallentaa ensin saman varmuuskopion; päälle kytkeminen nimeää
entiteetit leikkurin mukaan ja päivittää sen, mikä niitä käyttää.

## Päälle kytkeminen

**Asetukset → Home Assistant** sisältää kaksi laatikkoa, kummallakin oma kytkimensä. **Puhelinilmoitukset** on ylimpänä eikä
tarvitse mitään muuta. **Home Assistant ja automaatiot** on sen alla: yksi kytkin, **Ota Home Assistant ja automaatiot käyttöön**.

Home Assistant keskustelee tällaisten laitteiden kanssa MQTT:n yli, joten se tarvitsee välittäjän: **Mosquitto broker** -lisäosan.

- **Home Assistant -lisäosassa:** jos Mosquittoa ei ole vielä asennettu, kytkimen yläpuolella on **Asenna Mosquitto** -painike,
  joka avaa lisäosan sivun uuteen ikkunaan; kytkin pysyy harmaana, kunnes Mosquitto on käynnissä, ja herää sitten
  itsestään ilman sivun päivitystä. Kun se on päällä, lisäosa hakee välittäjän kirjautumistunnukset Home Assistantin Supervisorilta
  ja lisää MQTT-integraation, Lawn-alueen ja kojelaudan itse. Ei osoitetta, ei salasanaa, ei käyttöoikeustunnusta.
  Jos Mosquitto pysähtyy myöhemmin, määritys kehottaa käynnistämään (tai asentamaan) sen kohdassa Asetukset → Lisäosat →
  Mosquitto broker — Home Assistant ei salli lisäosan käynnistää muita lisäosia *(v2.8.1)*.
- **Windowsilla, Dockerissa, Linuxilla tai macOS:llä:** avaa kytkimen yläpuolelta **Home Assistantin osoite ja käyttöoikeustunnus (vaaditaan lisäosan ulkopuolella)** ja syötä
  ne ensin (tunnus tulee Home Assistant -profiilistasi → Turvallisuus → Pitkäikäiset käyttöoikeustunnukset). Kytkin
  määrittää sitten kaiken ja asentaa ja käynnistää Mosquitton tuon tunnuksen kautta, jos Home Assistantissasi on lisäosat.

**Ennen päälle kytkemistä** Toolkit etsii kaiken, mikä voisi olla ristiriidassa, ja pyytää vahvistuksesi: Lymow-HA-
integraation (se ja Toolkit jakavat saman yhden Lymow-pilviyhteyden ja pudottavat toisensa), automaatiot,
jotka jo viittaavat Lymow'hun, toiseen välittäjään osoittavan MQTT-integraation — ja aiemman Toolkit-asennuksen, jonka leikkurilaitteet,
kojelaudat ja Lawn-alue otetaan uudelleen käyttöön paikallaan ja jonka vanhat välittäjän kirjautumistunnukset poistetaan.

**Se korjaa itsensä.** Jokaisella käynnistyksellä, kun leikkuri on yhteydessä, Toolkit tarkistaa, että Home Assistant vastaa, että
välittäjä hyväksyy tallennetut tunnukset ja että leikkurin entiteetit ovat paikallaan, ja ajaa määrityksen uudelleen itse, jos
jokin on pielessä. Ainoa asia, jota se ei voi korjata, on tunnus, jonka Home Assistant hylkää: paneeli kertoo siitä ja pyytää uuden.
Sinun ei koskaan tarvitse tyhjentää tietoja ja aloittaa alusta.

## Ohjausnäkymä, jonka se rakentaa

Yksi kojelauta leikkuria kohti, nimetty leikkurin mukaan: silmäysrivi, jossa akku, tila ja virheet, ja sen alla
Toolkitin oma **kauko-ohjausnäkymä** — livekamera ja ohjaussauva — upotettuna Toolkitista. Ei muuta: kauko-ohjausajoa
ei tehdä Home Assistant -entiteettien kautta, eikä ajopainikkeita, ”Missä se on” -korttia tai
”Säätimet”-korttia ole. Jokainen entiteetti on yhä leikkurin laitesivulla ja Yleiskuvassa automaatioitasi varten.

Windowsilla, Dockerissa, Linuxilla ja macOS:llä kojelauta on Home Assistantin sivupalkissa robottikuvakkeella. Lisäosassa
sivupalkin kohta on Toolkit itse, joten kojelautaan pääsee Yleiskuvasta tai sen osoitteella.

## Puhelinilmoitukset

**Asetukset → Home Assistant → Puhelinilmoitukset** — oma laatikkonsa omalla kytkimellään (v1.60.2). Se
**ei** tarvitse Ota Home Assistant ja automaatiot käyttöön -asetusta, välittäjää eikä mitään määritystä: push-viestit kulkevat Home Assistantin itsensä kautta
jokaiseen puhelimeen, jossa on Home Assistant Companion -sovellus. Lisäosassa ei tarvitse määrittää yhtään mitään; Windowsilla,
Dockerissa tai Linuxilla se käyttää Home Assistantin osoitetta ja käyttöoikeustunnusta alempana olevasta Home Assistant ja automaatiot -laatikosta.

Viestit ovat tarkoituksella lyhyitä — puhelin näyttää leikkurin nimen otsikkona, ja sisältö kertoo, mitä se tekee:

| Leikkuu | Latausasema ja lataus | Ongelmat | Toolkitin toimet |
|---|---|---|---|
| Leikkuu aloitettu: Etupiha, Takapiha | Palaa latausasemalle latautumaan — työtä jäljellä | Virhe: Terämoottori jumissa | Aikataulu Arkipäivät epäonnistui: … |
| Työ jatkuu: Takapiha | Palaa latausasemalle latautumaan — työ valmis | HÄTÄPYSÄYTYS | Aikataulu Arkipäivät ohitettu: … |
| Alue valmis: Takapiha | Täyteen ladattu | Virhe kuitattu | Toolkit päivitetty versioon 1.60.2 |
| Työ valmis: 3 aluetta, 412 m², 58 min (41 %) | Pysähtyi pihalle | Jumissa alueella Takapiha | Toolkitin päivitys epäonnistui |
| Työ peruutettu / Työ päättyi 41 %:ssa — jäi kesken | | Nostettu | Tarvitsee sinua: automaattinen jatkaminen luovutti |
| Keskeytetty alueella Takapiha / Keskeytetty: RTK heikko | | Offline / Taas yhteydessä | KESKEYTYSTÄ EI VAHVISTETTU, yhä Leikkaa |
| | | Geoaidan lukitus | Suoja RTK-tarkkuus epäonnistui |
| | | Latausvika | Turvapysäytys: … |
| | | Leikkurin viesti nro 15 | Kierros 1/2 valmis / Monikertaleikkuu pysäytetty: … |
| | | | Kirjaudu Lymow’hun uudelleen |
| | | | Leikkuu peruutettu: ei Toolkitin aloittama |

Syy ja seuraus ovat yksi push-viesti: kun Toolkit keskeyttää leikkurin RTK-tarkkuuden tai kadonneen tukiasemayhteyden vuoksi,
Keskeytetty-rivi kantaa syyn, eikä leikkurin omaa Keskeytetty-ilmoitusta hetkeä myöhemmin toisteta; Toolkitin tekemä jatkaminen
kulkee Työ jatkuu -rivillä (”Työ jatkuu: Takapiha, RTK palasi”). **Työ jatkuu** nimeää työn ensimmäisen alueen, jota
leikkuri ei ole saanut valmiiksi — sen, minne se on menossa, silloinkin kun se lähtee liikkeelle latausasemalta. **Jokainen käynti latausasemalla on yksi
push-viesti** *(v2.8.5)*, joka lähetetään, kun sen lopputulos on tiedossa: ”Palaa latausasemalle latautumaan — työtä jäljellä” (tai ”työtä jäljellä,
ei jatka itsestään”, kun Lataa ja jatka on pois, sekä ”(sade)” sateen takia palattaessa), ”— työ valmis”, ”— työ
peruutettu” tai ”— työ päättyi 41 %:ssa”. Lataustauko on tuo push-viesti ja sen jälkeen ”Työ jatkuu”; Täyteen ladattu -viestiä ei lähetetä
sille. Virheen aiheuttamasta kotimatkasta kertoo virheen oma push-viesti. Telakoituminen, Latausasemassa, Sade ja telakoituminen akun ollessa vähissä
laukaisevat edelleen Home Assistant -tapahtuman, mutta niitä ei lähetetä puhelimeen. ”Virhe” odottaa kymmenen sekuntia vian nimeä.

**Jokaisella ilmoituksella on oma kytkimensä.** **Valitse ilmoitukset…** avaa täyden listan niistä 31 viestistä — yksi rivi
viestiä kohti, kussakin päälle/pois-kytkin, tarkka teksti, jonka puhelin näyttää, ja **Testaa**-painike, joka lähettää sen yhden
viestin puhelimiisi heti. Kaikki päälle / Kaikki pois ryhmittäin, Oletukset ja hakukenttä; painikkeen vieressä oleva lukumäärä kertoo,
kuinka moni on päällä. Se on yksi lista koko tilille, tallennettuna Toolkitiin, joten jokainen selain näkee saman. Viesti
lähetetään vain, kun Push-ilmoitukset Home Assistant -sovellukseen on päällä, sen ryhmä on päällä ja sen oma kytkin on päällä; tapahtumaentiteetti laukeaa silti
jokaisesta tapahtumasta. Viestit ja niiden painikkeet saapuvat Asetuksissa valitulla kielellä. Painikkeet **Keskeytä, Jatka, Latausasemalle, Pysäytä ja latausasemalle, Peruuta
tehtävä ja Kuittaa virhe** ovat ilmoituksessa ja käyttävät samaa komentoreittiä kuin kojelaudan painikkeet, joten
ne vaativat asetuksen **Salli Home Assistantin ohjata leikkuria**. Jokainen tapahtuma laukaisee myös Home Assistantin **tapahtumaentiteetin**
leikkuria kohti omille automaatioillesi ja kaiutinkuulutuksillesi.

Ilmoitukset eivät riipu tapahtumalokista: ne lähetetään, vaikka ”Tallenna tapahtumat” olisi pois päältä.

---

## Pois kytkeminen

Kytke **Ota Home Assistant ja automaatiot käyttöön** pois päältä. Julkaisu loppuu, ja luettelosta voit valita, mitä poistetaan:
leikkurilaitteet entiteetteineen sekä kojelaudat ja Lawn-alue (molemmat oletuksena valittuina). MQTT-integraatio,
sen tunnukset ja Mosquitto-välittäjä tarjotaan vain, jos mikään muu Home Assistantissa ei käytä MQTT:tä, ja ne ovat oletuksena
valitsematta — jonkun toisen Zigbee-silta tai anturit eivät koskaan lähde Toolkitin mukana. Lisäosassa itse Mosquitto
poistetaan kohdasta Asetukset → Lisäosat: Home Assistant ei salli lisäosan poistaa muita lisäosia, joten luettelo kertoo
sen *(v2.8.1)*. Asetuksesi ja tunnuksesi säilyvät, joten uudelleen päälle kytkeminen on yksi napsautus. Pois pysyy poissa,
myös lisäosassa.

## Ongelmia?

**”Home Assistant already has an MQTT integration…”** — Home Assistant sallii vain yhden MQTT-
integraation, eikä yksikään leikkurisi entiteeteistä saapunut sen kautta joka sillä on, joten se osoittaa
eri välittäjään. Poista se kohdasta **Settings → Devices & Services → MQTT** ja kytke sitten **Ota Home Assistant ja automaatiot käyttöön** pois ja takaisin päälle niin, että poistovalinnat eivät ole valittuina.
Jos kytkit syötteen juuri päälle, odota muutama sekunti ja yritä ensin uudelleen.

**Home Assistantissa ei näy mitään** — tarkista, että **Ota Home Assistant ja automaatiot käyttöön** on päällä ja paneeli
sanoo **Päällä.** ja entiteettien lukumäärän. Välittäjän osoite, käyttäjätunnus ja salasana ovat tavallisimmat syylliset.

**Painikkeet ja kytkimet puuttuvat** — **Salli Home Assistantin ohjata leikkuria** on pois.
Pois päältä niitä ei julkaista lainkaan, joten Home Assistantissa ei ole mitään löydettävää.

**”Home Assistant rejected the token”** — tunnukset voidaan mitätöidä eivätkä ne selviä joistakin palautuksista.
Luo uusi ja liitä se uudelleen.

**”Tämä Toolkit ei julkaise: välittäjä ei kuitannut yhteyttä.”** — yleensä välittäjän kirjautumistunnukset on
poistettu Home Assistantista. Kytke **Ota Home Assistant ja automaatiot käyttöön** pois ja takaisin päälle niin, että poistovalinnat eivät ole valittuina: se huomaa, ettei kirjautuminen enää
toimi, luo uuden ja yhdistää uudelleen. Omaan välittäjääsi ei koskaan kosketa.

Lisää kohdassa **[Vianmääritys](Troubleshooting-fi)**.
