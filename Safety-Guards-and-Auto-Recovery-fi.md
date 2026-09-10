🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt)

# Turvavahdit ja automaattinen palautuminen

🧰 **Vain Toolkit.** Tämä toimii taustalla, seuraa sekä leikkurin **tilaa** että sen
**virhe- ja varoituskoodeja** ja puuttuu peliin automaattisesti — keskeyttää leikkuun, kun olosuhteet
menevät huonoiksi, ja kuittaa viat ja jatkaa, kun kyse on jokapäiväisistä vääristä hälytyksistä.

Määritä kaikki kohdassa **[Asetukset](Settings-Tab-fi)**. Jokaisella vaihtoehdolla on **?**-hover, joka selittää sen
selkokielellä, ja jokaisen osan voi kytkeä päälle tai pois erikseen.

> ### ⚠️ Lue tämä, ennen kuin luotat mihinkään näistä
> - **Se toimii vain silloin, kun toolkit on käynnissä.** Juuri siksi aina päällä oleva
>   taustapalvelu on tärkeä. Toolkit pois = ei vahteja.
> - **Se ei korvaa valvontaa.** Mikään tästä ei tee leikkurista turvallista jättää
>   ihmisten, lemmikkien tai käsien lähelle. Katso **[Turvallisuus ja vastuuvapaus](Safety-and-Disclaimer-fi)**.
> - **Leikkurin omalla laiteohjelmistolla on silti viimeinen sana.** Se kieltäytyy liikkumasta, kun todellinen
>   vaara — kuten nostaminen tai kallistuminen — jatkuu, riippumatta siitä, mitä toolkit pyytää. Näin
>   sen kuuluukin olla.

---

## Jokainen turvajärjestelmä seisoo omalla kytkimellään

*(v1.55)* Riippumattomia järjestelmiä on kolme, eikä yhden sammuttaminen koskaan poista toista käytöstä:

| Järjestelmä | Missä | Mitä se tekee |
|---|---|---|
| **Turvallisuuden automaattitauko** | Asetukset → Varoitukset & virheet | Pysäyttää robotin, kun vika tai vastus ilmenee sen vielä ajaessa |
| **Kuittaa viat ja jatka automaattisesti** | Asetukset → Varoitukset & virheet | Kuittaa virheen, odottaa, jatkaa, varmistaa, enintään **Yritykset** kertaa |
| **RTK-tarkkuusvartija** ja **RTK-yhteysvartija** | Kartta-välilehti | Keskeyttävät, kun kiinnitys tai radioyhteys heikkenee, ja jatkavat, kun se palautuu |

Asetus, joka tarvitsee toisen kytkimen, on **harmaana, kunnes se kytkin on päällä, samalla näytöllä**, ja muuten Toolkit kieltäytyy kytkemästä sitä päälle. Ennen versiota v1.55 Varoitukset & virheet -pääkytkin poisti hiljaa kaikki muut käytöstä ollessaan pois.

## Jokainen vika käynnistetään uudelleen, ellet sulje sitä pois

*(v1.55)* Kohdassa **Asetukset → Varoitukset & virheet** yksi kytkin (**Kuittaa viat ja jatka automaattisesti**), yksi **Yritykset**-luku (1–100 – ”ikuisesti” ei ole) ja yksi **Odota ennen uudelleenkäynnistystä** kattavat jokaisen vian. Vikalista näyttää **jokaisen koodin, jonka robotti voi ilmoittaa**, ryhmiteltynä koneen osan mukaan – **Terä & leikkuu, Veto & pyörät, Jumi / luisto / esteet, Latausasema / lataus / akku, Navigointi & reitti, RTK & paikannus, Anturit & kamera, Sisäinen, Muut** – ja jokainen käynnistetään uudelleen, ellet kytke sitä siellä pois. Rivillä voi olla oma yritysmäärä yleisen sijaan, joten puskurin tönäisy voi yrittää tusinan kertaa, kun rikkinäinen kamera saa yhden.

**Pois kytkettyä vikaa ei ohiteta.** Leikkuri pysähtyy silti, sinua hälytetään silti, ja se menee
silti Tapahtumalokiin. Toolkit ei vain käynnistä sitä uudelleen puolestasi — mikä on tarkalleen niin kuin
leikkuri käyttäytyy ilman asennettua toolkitia.

### Oletuksena päällä

*(v1.55)* **Kaikki**, paitsi pysähdys, joka ei ilmoita mitään vikakoodia (”Pysähtynyt, vikakoodia ei ilmoitettu” kohdassa Sisäinen), joka alkaa poissuljettuna, koska katsottavaa ei ole. Jos olit määrittänyt yksittäisiä vikoja ennen versiota v1.55, yritysmääräsi siirtyivät rivikohtaisina ohituksina.

### Viat, jotka vaativat aina sinut

**Nostettu, nosto estetty, vaarallinen pudotus, liiallinen kallistus, rajojen ulkopuolella sekä kaksi terän turvavaroitusta.** Kun jokin näistä on aktiivinen, Toolkit ei lähetä robotille **mitään** – se ei kuittaa virhettä, ei käynnistä robottia uudelleen eikä edes keskeytä sitä. Laiteohjelmisto pysähtyi syystä, ja nostetun robotin uudelleenkäynnistys tarkoittaa pyöriviä teriä siellä, missä on käsiä. Ne on listattu ryhmässä **Turvallisuuskriittiset**, lukittuina, jotta näet tarkalleen, mitkä viat kuuluvat sinulle.

### Miten uudelleenkäynnistys toimii

Toolkit **kuittaa virheen**, odottaa **Odotus ennen uudelleenkäynnistystä** -laskurin loppuun, lähettää **Jatka**-komennon ja
toistaa tämän kyseisen vian oman määrän verran ennen luovuttamista ja hälytystä. Hälytykset nimeävät todellisen vian —
esim. *”Camera signal lost (#32)”*.

Uudelleenkäynnistys ei voi pakottaa todellista vikaa pois. Jos syy on yhä olemassa, leikkuri vain pysähtyy uudelleen,
ja juuri sitä varten uudelleenyritysten määrä on.

**Jatko vahvistetaan, ei oleteta** (v1.45.0). Komennon lähettäminen ja onnistumisen ilmoittaminen ei ole
sama asia kuin leikkurin liikkuminen — ennen versiota v1.45.0 Toolkit teki edellisen, ja nostetun
leikkuuyksikön jälkeen vain noin joka neljäs leikkuri oikeasti lähti taas liikkeelle. Se seuraa nyt
leikkurin omaa tilaa ja **lähettää komennon uudelleen, kunnes leikkuri oikeasti toimii**, ja kirjaa sitten
tuloksen tapahtumalokiin: **`resume_confirmed`** yritysten lukumäärän kanssa, jonka se vaati, tai
**`resume_not_confirmed`** sen tilan kanssa, johon leikkuri on jäänyt jumiin. Jos leikkurisi ei käynnisty uudelleen,
tuo jälkimmäinen merkintä on se, jota kannattaa etsiä — ja kannattaa liittää mukaan, jos ilmoitat siitä.

### Mikä siirtyi versiossa v1.46

Näillä oli omat kenttänsä, ja ne ovat nyt asetuksena oman vikansa rivillä. Aiemmat valintasi
siirtyivät mukana.

| Ennen | Nyt |
|---|---|
| Sisällytä terävaroitukset valvontaan | W#11 / W#12 / W#13 / W#32 -rivit kohdassa **Terä ja leikkuu** |
| Kuittaa puskurijumi automaattisesti (E44) + E44:n kuittausyritysten enimmäismäärä | **Puskuri jumissa (#44)** -rivi kohdassa Esteet ja puskuri |
| Uudelleenyritysten enimmäismäärä (yksi katto kaikelle) | Kunkin vian oma määrä |
| Akun ollessa vähissä (#31) palaa latausasemalle | **Akku vähissä (#31)** -rivi — se palaa lataukseen, joten sillä ei ole uudelleenyritysten määrää |

**Moottori ylikuumentunut (#2)** ja **Terän ylikuumeneminen (W#11)** yritettiin ennen versiota v1.46 uudelleen kuten mitä tahansa muutakin
ja nyt ne odottavat sinua, ellet kytke niitä päälle.

### RTK-vikojen palautuminen

*(v1.55)* Laiteohjelmiston omat RTK- ja paikannus**virheet** ovat rivejä vikalistan kohdassa **RTK & paikannus**, ja ne käynnistetään uudelleen, ellei niitä ole suljettu pois, kuten kaikki muutkin. Niiden erityisyys ei ole muuttunut: huono kiinnitys on tila, ei tapahtuma, joten Toolkit odottaa ennen jokaista yritystä, että kiinnitys palaa ja **pysyy**, eikä pidätetty yritys maksa mitään. Se on eri asia kuin alla olevat tarkkuus- ja yhteysvartijat – ne seuraavat mitattua laatua ja keskeyttävät, kunnes se **palautuu**, laskematta mitään.

## 🛟 Nosta leikkuuyksikkö irrottautumiseen

Paksuun ruohoon juuttunut leikkuri ilmoittaa yleensä **terän jumin**; maastoon pohjaan ottanut
ilmoittaa **jumissa** tai **pyörän luiston**. Molemmissa tapauksissa leikkuuyksikön nostaminen riittää yleensä
päästämään sen ajamaan pois.

Tämän ollessa päällä palautuminen on: **kuittaa virhe → nosta leikkuuyksikkö korkeimpaan asetukseensa → jatka**.
Se palaa sitten normaalikorkeuteesi, kun leikkuri on leikannut **puhtaasti** asettamasi ajan verran
— mikä tahansa uusi vika käynnistää tuon kellon uudelleen, joten leikkuuyksikköä ei koskaan lasketa suoraan takaisin siihen
kohtaan, joka sen juututti.

| Asetus | |
|---|---|
| **Nosta leikkuuyksikkö irrottautumiseen** | Päällä/pois — **oletuksena pois**, koska se muuttaa nurmikkosi leikkuukorkeutta |
| **Leikkuuyksikön nostoyritykset** | 1–5, oletus **2** |
| **Palaa normaalikorkeuteen, kun kulunut** | Sekunteja puhdasta leikkuuta, oletus **90** |

- Käytetään **vain** jumi- / juuttumis- / luistovioissa. Puskuri-, akku-, GPS- tai kameravika ei koskaan nosta
  leikkuuyksikköä — korkeampi leikkuuyksikkö ei korjaa mitään niistä.
- **Rajattu tarkoituksella.** Kun yrityksesi ovat lopussa, toolkit pysähtyy, jättää leikkurin keskeytettynä ja
  hälyttää sinulle. Terää, joka on aidosti jumissa, tai leikkuria, joka on todella jumissa jopa maksimikorkeudella, ei
  saa yrittää loputtomiin.
- Korkeus **palautetaan aina** — myös jos leikkuu päättyy, peruutat tai toolkit käynnistyy uudelleen
  kesken pelastuksen. Sitä ei koskaan jätetä nostetuksi.
- Jokainen nosto ja palautus päätyy **Tapahtumalokiin** korkeuksien ja yrityksen numeron kanssa.

## Terän vastus — jumi, juuttuminen, ylivirta, ylikuumeneminen

Nappaa kamppailevan tai pysähtyneen terän **silloinkin, kun leikkuri ilmoittaa yhä ”Leikkaa”**.
Se keskeyttää leikkurin ja palautuu samoilla asetuksilla kuin yllä.

Tämä on se, joka pelastaa terämoottorin kypsymästä märässä, tuuheassa ruohossa.

## Puskurin jumi (virhe 44 / ”E44”)

Yleisin **väärä hälytys** näissä koneissa. Kun käytössä, toolkit **kuittaa sen ja
jatkaa**, yrittäen uudelleen muutaman sekunnin välein — asetat, kuinka monta yritystä, tai rajattomasti.

Versiosta v1.45.0 alkaen se odottaa ensin **Odotus ennen uudelleenkäynnistystä (sekuntia)** -ajan loppuun, kuten jokainen muukin vika. Se
tapasi kuitata heti riippumatta siitä, mitä olit sinne asettanut, mikä sai asetuksen näyttämään rikkinäiseltä.

## Jumissa / vastus (”Irrottautuu”)

Keskeyttää leikkurin, kun se kamppailee vapauttaakseen itsensä, sen sijaan että antaisi sen jauhaa paikallaan.

*(v1.56.4)* **”Escaping” on leikkurin oma liike**, joten Toolkit ei enää keskeytä sitä heti sen alkaessa. Kun leikkuri törmää johonkin ja peruuttaa irrottautuakseen, sillä on **30 sekuntia** aikaa päästä irti omin voimin ennen kuin vastussääntö keskeyttää sen — samoin kuin virallinen sovellus tekee. Leikkuri, joka on sen jälkeen yhä jumissa, tai joka ilmoittaa todellisen jumi- tai tukoskoodin, keskeytetään heti kuten ennenkin. Tämä oli syynä ”satunnaisiin taukoihin, joita en osaa selittää”, useimmiten siellä missä RTK-signaali on heikko ja leikkuri poikkeaa ja luistaa enemmän: tuon liikkeen keskeyttäminen heti sen alkaessa saattoi jättää leikkurin paikalleen ilman näkyvää vikaa ja ilman Lymow-sovelluksen ilmoitusta. Tapahtumaloki kirjaa jokaisen liikkeen — ”irrottautuu”, sitten joko leikkuri pääsee irti tai tauko — ja nimeää jokaiselle Toolkitin lähettämälle tauolle, mikä keskeytti leikkurin (tauko ilman Toolkitin syytä nimetään viralliseksi sovellukseksi, Home Assistantiksi tai toiseksi Toolkitiksi samalla tilillä). Kauko-ohjauksesta poistuminen ei enää keskeytä leikkuuta, joka ei koskaan ollut kauko-ohjauksessa.

## 🛰 RTK-tarkkuusvahti

Keskeyttää leikkuun, kun **sijainnin laatu heikkenee** — huono näkyvyys taivaalle, ajelehtiva paikannus — ja jatkaa,
kun se palautuu, jotta se ei leikkaa ollessaan epävarma siitä, missä se on.

Valitset laukaisimet:

- **”huonompi kuin” -tarkkuus** -liukusäädin
- **keskeytä Kelluva-paikannuksessa**
- **tauko, kun Ei paikannusta** (ei lainkaan satelliittipaikannusta tai vain pelkkä GPS metrien tarkkuudella). Arvioidaan kahdesta lukemasta: leikkurin paikannuslipusta ja RTK-vastaanottimen omasta tilasta, jota valvonta kysyy muutaman sekunnin välein — vastaanottimen tuore Kiinnitetty- tai Kelluva-lukema lasketaan paikannukseksi, koska lippu yksin näyttää Yksittäispiste 5–30 sekuntia jokaisen latausasemalta lähdön jälkeen, vaikka vastaanotin pysyy kiinnitettynä senttimetritarkkuudella (v1.56.3)

*(v1.55)* **Float-tauko toimii robotin oikeilla kiinnityslaadun arvoilla.** Aiemmat versiot lukivat Float-kiinnityksen ”RTK fixed” -tilaksi (robotti ilmoittaa 0 = ei signaalia, 1 = yksittäispiste, 2 = RTK Float, 3 = RTK Fixed), joten Float-sääntö ei voinut koskaan laueta ja jokainen näyttö näytti Float-kiinnityksen vihreänä. Float-kiinnitys näkyy nyt kaikkialla Floatina, oranssina. Vartija myös kertoo, mitä se teki: robotin huomiotta jättämä tauko kirjataan nimellä `rtk_pause_unconfirmed`, ja Float tai Ei kiinnitystä latausaseman toleranssisäteen sisällä nimellä `rtk_guard_blocked` syyn kera. Kun vartija on viritetty, robottia tarkkaillaan 5 sekunnin välein.

Rajat voi asettaa **alue- tai käytäväkohtaisesti** — tiukat tien vieressä, löysät avoimella pellolla —
sekä **suoja-alueen latausaseman ympärillä**, jossa tarkistus ohitetaan (paikannus on yleensä huono
aivan latausasemalla, ja ilman suoja-aluetta leikkuri ei koskaan pääsisi lähtemään). Katso
**[RTK- ja yhteyskartat](RTK-and-Link-Heat-Maps-fi)**.

Jokainen keskeytys ja jatko **kirjataan sen hetkisen sijainnin ja tarkkuuden kanssa**.

## 📡 RTK-yhteysvahti

**Erillinen, itsenäinen** vahti, joka keskeyttää leikkuun heti kun **radioyhteys RTK-
tukiaseman ja leikkurin välillä katkeaa**.

Tämä on se vikatila, jossa leikkuri lakkaa vastaanottamasta korjauksia ja **ajautuu alueen ulkopuolelle**,
ja se on eri ongelma kuin huono satelliittipaikannus — minkä vuoksi se on eri vahti.

- Se **keskeyttää paikan päälle**, odottaa ja **jatkaa automaattisesti**, kun yhteys on vakaasti palannut.
- Se tarkoituksella **ei palaa latausasemalle automaattisesti**, koska latausasemalle palaaminen tarvitsee myös yhteyden.
- Valinnainen: *keskeytä myös silloin, kun yhteys on vain heikko*, ei vain täysin katkennut.
- **Alue- ja käytäväkohtaisesti:** LoRa-katvealueet seuraavat maastoa, ja monissa niistä leikkuri
  seuraa reittiään hyvin kameransa avulla — joten jokainen alue tai käytävä voidaan asettaa **keskeyttämään normaalisti**, **vain
  täydessä katkoksessa** (ohita heikko yhteys siellä) tai **ei koskaan keskeyttämään täällä**. Tiukin voittaa siellä missä ne
  menevät päällekkäin, ja aluekohtainen asetus voi olla vain löysempi kuin yleinen asetuksesi.
- **Ohita latausaseman lähellä:** autotallissa tai ladossa oleva latausasema on pysyvä katvealue; voit käskeä
  vahdin jättämään leikkurin rauhaan tietyn etäisyyden sisällä siitä, jottei se jää jumiin siihen
  yhteen paikkaan, josta sen on päästävä ajamaan pois.

Molemmat asetetaan kartan 📡 **Yhteyskartta ⚙️** -valikossa — katso
**[RTK- ja yhteyskartat](RTK-and-Link-Heat-Maps-fi)**.

Aja sitä tarkkuusvahdin rinnalla, joko yksin tai ei kumpaakaan — ne toimivat yhdessä, joten ne eivät koskaan
taistele keskenään siitä, milloin jatkaa. Jokainen keskeytys ja jatko kirjataan sijainnin ja
yhteysarvojen kanssa.

## Akku vähissä (#31) → palaa latausasemalle

Akun vähissä -virhe lähettää leikkurin **lataamaan ja jatkamaan sitten automaattisesti**, sen sijaan että jättäisi sen
jumiin jonnekin pihalle.

---

## 🏠 Leikkurin oma ”palaa latausasemalle virheen sattuessa”

Leikkurillasi on **oma** asetuksensa, joka lähettää sen kotiin heti kun se kohtaa minkä tahansa virheen. Se on sama
asetus kuin virallisessa Lymow-sovelluksessa, ja Toolkit näyttää ja asettaa sen nyt (**Asetukset → Turvallisuus**),
jottei näiden kahden tarvitse koskaan olla eri mieltä.

**Se ohittaa automaattisen jatkon, ja se voittaa aina.** Leikkuri toimii sekunneissa virheestä, kun taas
automaattinen jatko odottaa tarkoituksella (oletuksena 15 sekuntia) ennen kuittaamista ja jatkamista. Joten tämän ollessa
päällä tavallinen lopputulos on leikkuri, joka löytyy **lataamasta latausasemalta kesken jääneen leikkuun kanssa**, eikä
sellainen, joka sai itsensä taas liikkeelle.

- Jätä se **päälle**, jos haluat mieluummin, että pulaan joutunut leikkuri pysäköi itsensä turvallisesti kotiin.
- Kytke se **pois**, jos haluat automaattisen jatkon saavan sen taas liikkeelle siellä, missä se pysähtyi.

Koska molemmat eivät voi toimia, **Ota automaattinen turvakeskeytys käyttöön -asetuksen kytkeminen päälle kytkee tämän pois
leikkurilta** — oikeasti lähettää sen ja näyttää kytkimen lukittuna pois syyn kera. Ennen versiota v1.45.0
Toolkit sanoi tehneensä sen, mutta ei koskaan lähettänyt mitään, joten leikkuri jatkoi ajamista itse kotiin, kun taas
näyttö väitti toisin.

Kummassakin tapauksessa Toolkit kirjaa vaihdon tapahtumalokiin.

**Se, lähettääkö se leikkurin sen jälkeen taas ulos, on sinun päätöksesi, ei Toolkitin.** Versiosta v1.46.2 alkaen
kesken jäänyt leikkuu jatketaan latauksen jälkeen vain, kun **Ota automaattinen lataus ja jatko käyttöön** on kytketty päälle
(**Asetukset → Automaattinen lataus**, tallennettu leikkurille) — ja se lähtee ulos **sinun** ”Jatka, kun ladattu”
-tasollasi. Tuon asetuksen ollessa pois leikkuu pysyy pysäköitynä, kunnes jatkat sitä itse.

**Latausasemalle palauttaminen on käsky.** Jos lähetät leikkurin kotiin Latausasemalle-painikkeella, se pysyy kotona myös
automaattisen latauksen ja jatkon ollessa päällä. Vain **Jatka** tai uuden leikkuun aloittaminen lähettää sen taas ulos.
Ennen versiota v1.46.2 Toolkit saattoi tuoda sen itse takaisin ulos, kun se oli latautunut — myös silloin,
kun olit latausasemalle laittanut sen tarkoituksella, saadaksesi sen pois sateesta.

## 📡 Heikko RTK-signaali (#15)

Heikko RTK-signaali on **tila, ei kertaluonteinen tapahtuma**. Vian kuittaaminen signaalin ollessa yhä
heikko vain nostaa sen uudelleen, joten versiosta v1.46.2 alkaen palautuminen **odottaa, että paikannus palaa ja pysyy
paikallaan** ennen kuittaamista. Odotellessa pidätetyt yritykset **eivät vähennä uudelleenyritysrajaasi**, joten
leikkuria, joka menettää paikannuksensa puun alla muutamaksi minuutiksi, ei hylätä kolmen yrityksen jälkeen.

Sen kytkin ja uudelleenyritysten määrä ovat muiden RTK-säätimien kanssa, kohdassa **Tarkkuuskartta** kartalla — ei
Varoitukset ja virheet -listassa.

## Mitä kirjataan

Jokainen turvakeskeytys, automaattinen jatko ja uudelleenyritys menee **Tapahtumalokiin** kohdassa
**[Lisätiedot](Advanced-Data-Tab-fi)**, aikaleiman, sijainnin ja sen laukaisseiden lukemien kanssa. Turvatoimet
kirjataan **aina**, vaikka olisit kytkenyt yleisen virhe-/varoitusvirran pois.

**Loki säilytetään levyllä.** Se kestää uudelleenkäynnistykset, päivitykset ja selaimen sulkemisen — joten ”mitä
Toolkit teki kello 3 yöllä?” on kysymys, johon voit oikeasti vastata seuraavana aamuna.

Kyseisen lokin **📋 Kopioi** on se, mikä kannattaa liittää virheilmoitukseen.

## Ehdotettu aloituskokoonpano

| Vahti | Ehdotus |
|---|---|
| Kuittaa viat ja jatka automaattisesti | **Päällä**, **Yritykset** noin 5; sulje pois jokainen vika, jonka haluat mieluummin katsoa ensin itse |
| Terän vastus | **Päällä** |
| RTK-tarkkuusvahti | **Päällä**, löysä yleisesti, tiukka teiden tai pudotusten lähellä olevilla alueilla |
| RTK-yhteysvahti | **Päällä**, jos leikkuri on koskaan mennyt offline-tilaan kesken leikkuun — sitten vapauta ne tietyt katvealueet, jotka olet vahvistanut Yhteyskartalla |
| Akku vähissä → latausasemalle | **Päällä** |
| Nosta leikkuuyksikkö irrottautumiseen | **Päällä**, jos leikkaat korkeaa tai epätasaista maastoa — 2 yritystä, 90 s palautus |

Aloita varovaisesti, katso sitten **Tapahtumalokia** viikon jälkeen. Jos vahti keskeyttää
jatkuvasti, vahti ei ole ongelma — se kertoo sinulle jotain todellista tuosta paikasta.

---

## ⚠️ Auta tekemään tästä parempi

Vikojen palautuminen tarvitsee **tosielämän palautetta** — kentällä on enemmän virhekoodeja kuin yksikään
nurmikko koskaan tuottaa. Jos leikkurisi antaa koodin ja toolkit käsittelee sen hyvin tai
käsittelee sen huonosti, kerro siitä:

- **Mikä koodi** se oli (Tapahtumaloki nimeää sen)
- **Mitä tapahtui** — palautuiko se, jäikö silmukkaan vai luovuttiko?
- **Mitä odotit**

Julkaise se [Facebook-ryhmässä](https://www.facebook.com/share/g/1Jc7YfPStf/) tai avaa
[issue-raportti](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). Juuri näin
palautumislogiikasta tulee parempi.
