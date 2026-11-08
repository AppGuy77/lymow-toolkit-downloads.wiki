🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Asetukset-välilehti

Kaikki, mitä määrität. Jokaisella säätimellä täällä on vieressään **?**-osoitinvihje, joka selittää selkeällä
kielellä tarkalleen, mitä se tekee — jos arvoa voi muuttaa, sillä on ohje.

> **Asetukset astuvat voimaan sitä mukaa kun teet ne**, joten kartan esikatselu päivittyy raahatessasi. Se
> tarkoittaa, ettei sinun tarvitse etsiä Tallenna-painiketta — mutta se tarkoittaa myös, että ikkunan avaaminen
> pelkästään katsomista varten muuttaisi asioita. Jokaisessa asetusikkunassa on siksi **Peruuta**-painike, joka
> palauttaa kaiken tarkalleen sellaiseksi kuin se oli, kartan värit ja päällyskytkimet mukaan lukien. **Valmis** pitää muutoksesi.

Versiosta **v1.44.0** alkaen Asetukset on jaettu **osioihin vasemmalla** yhden pitkän vierityksen sijaan —
napsauta osiota hypätäksesi suoraan siihen. Puhelimessa osiot muuttuvat ylälaidan sirurittiviksi. Toolkit
muistaa, missä osiossa olit viimeksi.

## 🚜 Kopioi asetukset toisiin leikkureihin 🧰

Kopioi tämän leikkurin Toolkit-asetukset **yhteen toiseen leikkuriin tai niihin kaikkiin kerralla** — kun ajat
usealla koneella samalla kartalla, asetat yhden ja kopioit sen sen sijaan, että toistaisit työn.

Rastita, mikä siirtyy:

| | |
|---|---|
| **Alue- ja leikkuuasetukset** | aluekohtaiset tarkkuusrajat, yhteysvahtien tilat ja leikkuuasetukset (korkeus, leikkuunopeus, terät, kuvio, väli, reuna) sekä yleiset leikkuuasetuksesi |
| **Turvallisuus, vahdit, lämpökarttojen kaistat ja tuoreus** | koko Varoitukset ja virheet -paneeli (myös sellaisten leikkuiden peruutus, joita Toolkit ei aloittanut) sekä lämpökarttojen kaistarajat ja tuoreuden päivärajat — harmaana, kun **Samat asetukset kaikille leikkureille** on päällä, koska jokaisella leikkurilla on jo samat |
| **Käytävän ajoasetukset** | esteiden tila, käytävän leikkuukorkeus, pyörien nosto |
| **Satelliittikuvan kohdistus** | paikalleen raahaamasi kuvasiirtymä |

**Tarkista, mitä kopioidaan** näyttää suunnitelman ennen kuin sitoudut. Mitään ei lähetetä millekään leikkurille —
leikkuri, joka ei ole yhteydessä, poimii asetukset seuraavalla yhdistämiskerralla. Latausasemaa, etälinkkiä,
kirjautumista, leikkuuhistoriaa ja peittoa ei koskaan kopioida, eikä myöskään tallennettua kuvakarttaa tai
leikattua maalausta: ne ovat sitä, mitä kukin kone oikeasti mittasi.

Alueasetukset osuvat kohdalleen alueittain, joten leikkurien on oltava samalla kartalla.

## 🩹 Varoitukset ja virheet 🧰

Se iso juttu ja syy, miksi moni asentaa Toolkitin. Se seuraa taustalla leikkurin tilaa *ja* sen virhekoodeja
ja puuttuu peliin automaattisesti — kuittaa vikoja, keskeyttää huonolla GPS:llä, jatkaa kun asiat palautuvat.
Se ei koskaan muuta sitä, mitä leikkuri *havaitsee*; se päättää, mitä seuraavaksi tapahtuu.

*(v1.46)* **Jokaisella vialla on oma kytkimensä ja oma uudelleenkäynnistysyritysten määränsä**, ryhmiteltynä
sen koneen osan mukaan, josta se tulee. Avaa luokka nähdäksesi, mitä kukin vika tarkoittaa, ja valitse, mitä
Toolkit tekee sen suhteen. **Pois** kytketty vika ei jää huomiotta — leikkuri pysähtyy silti ja sinua silti
hälytetään; sitä ei vain käynnistetä uudelleen puolestasi.

**Jotkin viat vaativat aina sinua** — nostettu, kallistunut, vaarallinen pudotus, rajojen ulkopuolella. Toolkit
ei lähetä leikkurille yhtään mitään sellaisen ollessa aktiivinen.

Se toimii vain Toolkitin ollessa käynnissä, minkä vuoksi aina päällä oleva palvelu on tärkeä.

Täällä sijaitsee myös **🛟 Nosta leikkuuyksikkö irrottautumiseen** — terän jumissa, leikkurin ollessa jumissa
tai pyörän luistaessa se nostaa leikkuuyksikön, jatkaa ja palauttaa korkeutesi puhtaan ajon jälkeen, yrityksille
asetetulla ylärajalla.

**🏠 Leikkuri palaa latausasemalle virheen sattuessa** on myös täällä. Se on asetus **itse leikkurissa** —
sama, joka virallisessa Lymow-sovelluksessa on — näytettynä ja asetettuna täällä, jotta molemmat sovellukset
ovat aina yhtä mieltä. Käytännössä se ohittaa automaattisen jatkamisen: leikkuri suuntaa kotiin sekunneissa
virheestä, kauan ennen kuin automaattisen jatkamisen odotus on ohi. Laita se pois, jos haluat mieluummin, että
Toolkit saa pysähtyneen leikkurin taas käyntiin paikan päällä.

**🚫 Peruuta leikkuut, joita Toolkit ei aloittanut** *(v2.8.1, oletuksena pois)* lopettaa sekunneissa uuden leikkuun, joka
aloitettiin käsin virallisesta sovelluksesta tai leikkurin painikkeella tai jonka toinen Toolkit aloitti, ja **Peruutuksen jälkeen**
lähettää leikkurin latausasemalle tai jättää sen siihen, mihin se pysähtyi. Tämän Toolkitin aloittamaa leikkuuta, latauksen
jälkeistä jatkamista ja virallisessa sovelluksessa tehdyn aikataulun aloittamaa leikkuuta ei koskaan peruuteta.

**⚙️ Samat asetukset kaikille leikkureille** *(v2.8.1)* on tämän paneelin ylimpänä, kun tililläsi on useampi kuin yksi
leikkuri. **Päällä:** yhdet Varoitukset ja virheet -asetukset jokaiselle leikkurille — vikojen käsittely, automaattinen jatko,
leikkuuyksikön nosto irrottautumiseen, sellaisten leikkuiden peruutus, joita Toolkit ei aloittanut, leikkurin oma ”palaa
latausasemalle virheen sattuessa”, RTK- ja yhteysvahdit ja lämpökartat (Kartta-välilehti ⚙️), RTK-näyte- ja latauslokit,
Tallenna tapahtumat sekä tuoreuden päivärajat — myös myöhemmin lisätty leikkuri. Päälle kytkeminen kysyy ensin, ja
jokainen leikkuri saa näytöllä olevan leikkurin asetukset. **Pois:** jokaisella leikkurilla on omansa; leikkurit näkyvät
luettelona — napauta niitä, joita olet muuttamassa, ja **Tallenna** ottaa näytetyt asetukset käyttöön jokaisessa niistä
(paneeli kertoo, jos valituilla leikkureilla on eri asetukset). Jokainen tallennus nimeää leikkurit, joille se tehtiin,
ja jokaisen leikkurin tapahtumaloki kirjaa sen. Nämä ovat tämän Toolkitin asetuksia: toinen asennus (Home
Assistant -lisäosa, toinen tietokone) pitää omansa.

👉 Täysi kuvaus, kaikki vaihtoehdot ja se, mitä se tarkoituksella jättää tekemättä:
**[Turvavahdit ja automaattinen palautuminen](Safety-Guards-and-Auto-Recovery-fi)**

## 💾 Kartat — varmuuskopioi ja palauta ✅

Varmuuskopioi nykyinen karttasi, **nimeä** varmuuskopiosi, **palauta** tallennettu kartta ja **kopioi kartta
kahden leikkurin välillä**, jotka jakavat saman RTK-tukiaseman. Varmuuskopiot ovat pilvipalautuspisteitä, joten voit
palauttaa ne samaan leikkuriin tai toiseen omistamaasi leikkuriin.

👉 **[Kartat, alueet ja varmuuskopiot](Maps-Zones-and-Backups-fi)**

## 💾 Asetukset — varmuuskopio ja palautus 🧰 *(v2.14.0)*

Siirrä Toolkit toiseen tietokoneeseen tai alustaan (Windows, Mac, Linux, Docker tai Home Assistant -lisäosa) ilman,
että sitä tarvitsee asettaa uudelleen.

- **Lataa asetukset** tallentaa yhteen tiedostoon jokaisen tekemäsi asetuksen — valinnat, Varoitukset ja virheet, aikataulut,
  aluekohtaiset leikkuuasetukset, leikkuukulman poikkeaman, käytävän asetukset, sijainnit, RTK-tukiasemien nimet,
  satelliittikuvan kohdistuksen ja Home Assistant -valintasi — sekä sen, mitä kartta näyttää: leikatun maalauksen,
  tuoreustiedot sekä RTK- ja yhteyslämpökartat. Kirjautumisesi, salasanasi ja tunnisteesi eivät ole siinä koskaan.
- Uudessa Toolkitissa **kirjaudu samalla tavalla kuin ennen** (sähköposti, Google tai Apple — etäosoitteesi seuraa
  tiliäsi) ja valitse sitten **Palauta tiedostosta**. Toolkit näyttää, mitä tiedosto muuttaa ja ovatko sen leikkurit
  tällä tilillä, säilyttää kopion nykyisistä asetuksistasi, kirjoittaa tiedoston asetukset ja tarkistaa sen jälkeen jokaisen arvon.
- **Asetukset ennen palautusta** lataa tämän kopion, joten palautuksen voi perua palauttamalla sen.
- Palautus odottaa, kun leikkuri leikkaa tai monikerta- tai monikarttaleikkuu on käynnissä.
- Sammuta vanha Toolkit ensin: kaksi Toolkitia samalla tilillä kilpailevat etäosoitteesta.

## 🛰 Multiple RTK 🧰 *(v2.7.1)*

Pihalle, jossa on **useampi kuin yksi RTK-tukiasema**. Nimeä kukin tukiasema ja liitä kukin tallennettu kartta siihen
tukiasemaan, jolla se kartoitettiin, jotta kartan palauttaminen sitoo oikean tukiaseman ennen kuin leikkuri leikkaa ja sen
sijainti ja lämpökartat osuvat kohdalleen — aina vain leikkurin ollessa latausasemalla *(v2.8.0)*. Jokainen tukiasema saa myös
oman satelliittikuvan kohdistuksensa: paina kunkin tukiaseman **Kohdista satelliittikuva** -painiketta kerran kutakin satelliittikuvapalvelua kohden
*(v2.8.0)*. Yhden tukiaseman piha ei koskaan tarvitse tätä.

👉 **[RTK- ja yhteyskartat](RTK-and-Link-Heat-Maps-fi)**

## 📷 Kamera — signaalitasot 🧰

Kun live-kamera menettää kuvansa, se yhdistää itsestään uudelleen, ja Auto vaihtaa itse WiFin ja 4G:n välillä. Molempia ohjaavat tasot asetat tässä, **leikkurikohtaisesti**, ja ne tallennetaan Toolkitiin itseensä, joten jokainen selain ja laite, jolla kirjaudut, käyttää samoja tasoja ja päivitys säilyttää ne. Oletusarvot ovat täsmälleen se, mitä Toolkit teki ennen näitä säätimiä.

- **Vain WiFi — yhdistä uudelleen, kun WiFi-signaali on vähintään** (oletus -70 dBm). Laske sitä kohti -95 dBm, jos leikkurisi toimii heikolla signaalilla osassa pihaa eikä kamera koskaan palannut siellä itsestään.
- **Odota 4G-vähimmäissignaalia ennen jokaista 4G-yritystä** (oletuksena pois: kadonnutta 4G-kuvaa yritetään uudelleen 5 sekunnin välein). Kytke päälle, jotta jokainen yritys odottaa esiin tulevan liukusäätimen 4G-tasoa.
- **Auto — poistu WiFistä 4G:hen perusteella**: **Pudonneet kuvat** (oletus, 5 sekunnissa kuvan normaaliin nopeuteen verrattuna) tai **WiFi-signaali (dBm)**. Kumpikin valinta näyttää oman liukusäätimensä. Alle 3 kuvaa sekunnissa on aina syy vaihtaa.
- **Auto — palaa WiFiin, kun WiFi-signaali on vähintään** (oletus -70 dBm). Se pysyy aina vähintään 5 dBm poistumistason yläpuolella, jotta Auto ei voi pomppia edestakaisin; Toolkit kertoo, kun se siirtää toista pitääkseen välin.

Liukusäätimien yläpuolella oleva live-rivi näyttää leikkurin nykyisen WiFi- ja 4G-signaalin sekä Auto-WiFi-kuvan ollessa käynnissä sen kuvanopeuden ja pudonneet kuvat, joten valitset tason oikean luvun kanssa. **Palauta oletukset** palauttaa yhden leikkurin versiota 2.1.5 edeltävään toimintaan. dBm on signaalin voimakkuus: lähempänä nollaa on vahvempi, -65 dBm vahva, -95 dBm hyvin heikko.

## 🌍 Tili ✅

Kirjaudu sisään **miltä tahansa alueelta** — US, Eurooppa, Sydney, Hongkong, Singapore — ja otsikossa on **Kirjaudu ulos** -painike:
**Kirjaudu ulos tältä laitteelta** vaihtaaksesi alueen tai tilin, tai **Kirjaudu ulos kaikilta laitteilta**
*(v2.8.0)* päättääksesi kerralla jokaisen Lymow-tilisi istunnon — virallisen sovelluksen jokaisessa puhelimessa, jokaisen
Toolkitin ja Home Assistant -lisäosan. Niissä kaikissa kirjaudutaan sen jälkeen uudelleen sisään salasanallasi. Jos leikkurisi ei näy luettelossa, syy on
lähes aina alue. Katso **[Ensimmäinen käyttökerta ja kirjautuminen](First-Run-and-Sign-In-fi)**.

## 💡 Valot 🧰

**Valot**-osio (nimeltään *Yövalot* ennen versiota v2.7.2) hallitsee kahta erillistä leikkurin valoa: **ajovaloa**, jolla se ajaa yöllä, ja sen rungossa olevia punaisia/vihreitä **merkkivalo-LEDejä**.

### 🌙 Aja yöllä

Tämä on leikkurin oma **Ajovalotila** (sama asetus kuin Lymow-sovelluksessa), asetettuna täältä.
Toolkit kirjoittaa aikaikkunan **leikkurille**, tarkistaa, että leikkuri otti sen vastaan, ja leikkuri
noudattaa sitä sitten itse — oli Toolkit auki tai ei. *(v2.7)*

Valitse **Tila**:

- **Kiinteät ajat** — asettamasi Alkaen- ja Asti-ajat.
- **Auringonlaskusta nousuun** — lasketaan joka päivä leikkurin omasta sijainnista (kartan origosta tai
  viimeisestä GPS-paikannuksesta), koska leikkurissa ei ole valoisuusanturia. **Marginaali** lisää minuutteja pimeää
  kumpaankin päähän: ikkuna avautuu niin monta minuuttia ennen auringonlaskua ja sulkeutuu niin monta minuuttia
  auringonnousun jälkeen (20–30 kattaa ilta- ja aamuhämärän). Paneeli näyttää tälle päivälle lasketun auringonlaskun, auringonnousun ja ikkunan.

Kummassakin tapauksessa valot syttyvät **vain, kun leikkuri oikeasti leikkaa tai ajaa** ikkunan
sisällä — ei koskaan sen odottaessa, ladatessa tai seistessä latausasemalla. **Ajo takaisin latausasemalle lasketaan
ajamiseksi**: leikkuri sytyttää valonsa koko kotimatkan ajaksi, koska silloin sen on nähtävä
latausaseman QR-koodi, ja valo sammuu, kun se on perillä.

Leikkuri pitää ikkunansa UTC-ajassa; Toolkit muuntaa sen Toolkitin **aikavyöhykkeestäsi**
(seuraava osio) kirjoituspäivänä ja kirjoittaa sen uudelleen, kun kesäaika muuttaa sitä. Aikataulun alla oleva rivi
**Tallennettu leikkuriin** näyttää, mitä leikkurissa oikeasti on, sinun ajassasi, ja
kertoo, jos kirjoitusta ei vahvistettu. Aikataulun poiskytkeminen tyhjentää vain Toolkitin
kirjoittaman ikkunan; Lymow-sovelluksessa asettamaasi ikkunaan ei kosketa.

Rastita **Sisällytä merkkivalo-LEDit**, niin rungon LEDit (alla) syttyvät näiden samojen yövalotuntien aikana leikkurin työskennellessä — Toolkit hoitaa tämän, joten sen on oltava käynnissä.

**Manuaalinen** ajovalon napautus kytkee sen heti, kamerassa tai **[Yleiskuvassa](Overview-Tab-fi)**.

### 💡 Merkkivalo-LEDit *(v2.7.3)*

Leikkurin punaiset ja vihreät **rungon tila-LEDit** — se, mitä Lymow-sovellus kutsuu nimellä **Vehicle LED**. Kytkin kytkee ne **päälle tai pois**, ja se näyttää aina tilan, jonka leikkuri itse ilmoittaa, joten täällä tehty muutos näkyy myös virallisessa sovelluksessa. Pois pitää ne pimeinä; päällä sytyttää ne. Käytä **Sisällytä merkkivalo-LEDit** -valintaa kohdassa *Aja yöllä* (yllä), jos haluat ne päälle vain yövalotuntiesi ajaksi. **Laivastotilassa** valitse leikkuri osion valitsimesta — kunkin leikkurin LEDit ovat sen omat.

## 🕐 Aikavyöhyke 🧰

**Aseta tämä aikaisin — se vaikuttaa paljon laajemmin kuin miltä näyttää.** Yksi vyöhyke hallitsee jokaista
aikaa, jonka Toolkit *näyttää* sinulle, ja jokaista aikaa, jonka mukaan se *toimii*:

- lokien ja tapahtumien aikaleimat
- **[leikkuukalenteri](Calendar-and-Scheduling-fi)** — mukaan lukien se, mille päivälle kukin leikkuu osuu
- ajat, joina **aikataulusi** laukeavat
- yllä oleva yövalon Mistä/Mihin -ikkuna
- aika, jona automaattiset **[päivitykset](Updating-fi)** asentuvat

Aseta se sille vyöhykkeelle, jolla **leikkurisi** on. Se ei ole aina sen puhelimen tai tietokoneen vyöhyke,
jolla satut Toolkitia katsomaan, eikä se ole sitä ajavan koneen vyöhyke — NAS tai palvelin on hyvin usein
asetettu UTC:hen.

### Leikkureiden kellot *(v2.14.9)* ✅

Vyöhykevalitsimen alla **Leikkureiden kellot** luettelee jokaisen yhdistetyn leikkurin, sen laiteohjelmiston ja aikavyöhykkeen, jota se pitää
omia aikataulujaan, yövalojaan ja Lataa ja jatka -aikojaan varten. Se on **yksi asetus, joka on yhteinen virallisen Lymow-sovelluksen kanssa**:
valitse vyöhyke täällä (tai anna leikkurin sijainnille oma vyöhyke), niin Toolkit kirjoittaa sen leikkuriin ja sovellus näyttää
sen; aseta vyöhyke sovelluksessa, niin leikkurilla on se ja Toolkit näyttää ja käyttää sitä. **Aseta nyt** kirjoittaa täällä valitun vyöhykkeen
heti. Leikkurin laiteohjelmisto **v2.1.51.2 ja uudemmat** pitää vyöhykkeen nimellä ja huomioi kesäajan itse;
vanhempi laiteohjelmisto pitää kiinteän eron UTC-aikaan, jonka Toolkit korjaa jokaisen kesäajan vaihtuessa. Virallisessa sovelluksessa tehdyt aikataulut
näkyvät [Kalenterissa](Calendar-and-Scheduling-fi) sinä aikana, jona leikkuri ne oikeasti ajaa.

**Huomioi kesäaika** — jätä tämä **päälle**, niin kello siirtyy vuodenaikojen mukana niin kuin alueellasi
tehdään, jolloin klo 20.00 pysyy klo 20.00:na kesällä ja talvella. Laita se **pois**, niin Toolkit pitää yhtä
kiinteää poikkeamaa UTC:stä ympäri vuoden: New York pysyy vyöhykkeessä UTC−05:00 heinäkuussakin. Paneeli näyttää,
millä poikkeamalla se juuri nyt on, ja varoittaa, kun kiinteä poikkeama on ajautunut tunnin päähän alueesi
kelloista.

## 🔋 Lataa ja jatka ✅

Kaksi kytkintä, molemmat oikeita leikkurin asetuksia — myös virallinen sovellus näkee jokaisen muutoksen. Leikkuri noudattaa
Älä häiritse -aikoja riippumatta siitä, onko Automaattinen lataa ja jatka päällä vai pois (virallinen sovellus tekee samoin),
joten kumpikin kytkin on riippumaton *(v2.12.1)*.

- **Automaattinen lataa ja jatka** (kytkin) — virallisen sovelluksen Lataa ja jatka -kytkin. Päällä: leikkuri menee latausasemalle
  latautumaan paluutasollasi ja lähtee takaisin ulos viimeistelemään leikkuun, kun akku saavuttaa jatkamistasosi, Älä häiritse
  -aikojen sallimissa rajoissa. Pois: se leikkaa, kunnes akku on vähissä, ja jää latausasemalle, eikä Toolkitkaan lähetä sitä
  koskaan takaisin ulos.
- **Älä häiritse** (kytkin) — virallisen sovelluksen Älä häiritse. Päällä: leikkuut voivat alkaa vain **Aloitusajan** ja
  **Päättymisajan** välillä (paikallisessa ajassasi; sovellus näyttää samat ajat toisin päin) — niiden ulkopuolella ei aloiteta
  yhtään leikkuuta, ei Toolkitista, sen aikatauluista eikä virallisesta sovelluksesta, ja leikkuri lähtee latauksen jälkeen
  takaisin ulos vain niiden sisällä. Ajat voivat ylittää keskiyön (06:00–23:00 jättää ajan 23:00–06:00 rauhaan). Pois: leikkuut
  voivat alkaa mihin aikaan tahansa — Toolkit kirjoittaa leikkuriin saman Aloitus- ja Päättymisajan, jonka virallinen sovellus
  kirjoittaa, kun Älä häiritse on pois.
- **Palaa latausasemalle, kun** / **Jatka, kun ladattu** — 5–95 % 5 %:n askelin; jatkamistaso on aina paluutason yläpuolella.
- **Ajat** *(v2.12.0)* — **Kiinteät ajat** = Aloitusaika ja Päättymisaika sellaisina kuin olet ne asettanut. **Aurinko ja kaste (automaattinen)** =
  Toolkit laskee ajat joka päivä leikkurin sijainnista ja kirjoittaa ne leikkuriin, joten ne pysyvät voimassa myös
  Toolkitin ollessa suljettuna. **Aloita leikkuu**: valittu määrä **Minuutteja auringonnousun jälkeen** tai **Kun kaste on kuivunut**
  sääennusteen mukaan. **Lopeta leikkuu**: **Auringonlaskun aikaan** (miinus **Minuutteja ennen auringonlaskua**) tai **Kun kaste laskeutuu**
  ennusteen mukaan — mikä kuivana iltana voi olla reilusti pimeän tulon jälkeen. Ennustevalinta pyytää ensin suostumuksesi leikkurisi
  **alueen** (sen sijainti pyöristettynä noin 11 km:n tarkkuuteen, ei koskaan tarkka paikka) jakamiseen ilmaisen Open-Meteo-sääpalvelun
  kanssa; ennuste haetaan vasta suostumuksesi jälkeen, 3 tunnin välein ja joka päivä, ja **Lopeta jakaminen** päättää sen. Jos
  ennustetta ei sinä päivänä saada, ajat määräytyvät auringonnousun + minuuttiesi ja auringonlaskun mukaan, ja tilarivi kertoo sen.
  Tilarivi näyttää tämän päivän ajat, auringonnousun ja -laskun, milloin kaste kuivuu ja laskeutuu sekä vahvistiko leikkuri ne.

Paneeli näyttää sen, mitä leikkuri itse ilmoittaa. **Tallenna** odottaa, kunnes leikkuri on ilmoittanut nykyisen asetuksensa,
lähettää koko asetuksen ja kertoo sitten, vahvistiko leikkuri sen. Toolkit noudattaa samoja aikoja, kun se
lähettää leikkurin takaisin ulos latauksen jälkeen. Jos ajat näyttävät joskus harmailta Lymow-sovelluksessa, aseta ne vielä kerran.

## 🌐 Kieli 🧰

**Näytä Toolkit** yhdellä 17 kielestä: englanti (USA), englanti (UK), hollanti, saksa, ranska, espanja, tanska,
suomi, ruotsi, tšekki, slovakki, unkari, viro, latvia, liettua, italia ja portugali. Jokainen välilehti,
ohjeosoitin, viesti ja wikilinkki seuraa sitä, ja päivämäärät ja kellonajat kirjoitetaan niin kuin kielelläsi
kirjoitetaan.

Valinta **tallennetaan palvelimelle**, joten se on koko asennuksen vakioasetus — jokainen selain, puhelin ja
Home Assistant -paneeli, joka avaa Toolkitin, näyttää saman kielen. Voit valita sen myös kirjautumisruudussa
ennen sisäänkirjautumista. Sen vaihtaminen lataa sivun uudelleen.

Käännökset ovat yhteisön omistajien tarkastamia. Jos jokin ilmaisu näyttää väärältä, käytä Kieli-paneelin
**Ehdota parempaa sanamuotoa** -toimintoa — se avaa esitäytetyn raportin, jossa on kyseinen teksti.

## 📏 Yksiköt ✅

**Brittiläiset tai metriset** kaikelle näytetylle — tarkkuus jaardeina vs. metreinä, ala, leikkuukorkeus ja
niin edelleen.

## ⚙️ Leikkuuvalinnat ✅

Oikeita leikkurin asetuksia, joista jokainen näyttää, **mihin leikkurisi on tällä hetkellä asetettu**, jotta voit verrata
niitä viralliseen sovellukseen.

| Asetus | Mitä se tekee |
|---|---|
| **Leikkaa sateella** | Leikkaako leikkuri sateella. Kun se on pois ja sadetta havaitaan, leikkuri palaa latausasemalle ja saat ilmoituksen — eikä sateen aikana laukeava aikataulu aloita leikkuuta. |
| **Latauksen seisontajarru** | Latausaseman seisontajarru: **Päällä** lukitsee leikkurin pyörät latauksen ajaksi, jottei se voi vieriä eikä sitä voi työntää pois latauskoskettimilta. **Pois** jättää ne vapaiksi. *(Nimeltään ”Charging lock” ennen versiota v1.48.1.)* |
| **Paluureitti latausasemalle** | Kotireitti. **Suora reitti** ajaa suoraan nurmikon yli takaisin; **Reunaa pitkin** kiertää sen sijaan alueen reunaa — pidempi, mutta pysyy rajalla. *(Uusi versiossa v1.48.1.)* |
| **Ohita rikkaruohot ja taimet siirtyessä** | Virallisen sovelluksen kytkin *(v2.12.0)*: kun Älykäs esteiden väistö on käytössä, **Päällä** antaa leikkurin ajaa rikkaruohojen ja ohuiden taimien läpi sen sijaan, että se väistäisi ne; **Pois** käsittelee ne esteinä. Tallennetaan leikkuriin; näytetään vain, kun esteiden väistö on Älykäs. |

Kaikki kolme tallennetaan **leikkuriin**, joten ne koskevat myös aikataulutettuja leikkuita ja virallisesta
sovelluksesta aloitettuja leikkuita. Kun muutat jotakin, Toolkit lukee sen takaisin leikkurilta ja ilmoittaa
sen tallennetuksi vasta, kun leikkuri vahvistaa sen.

> **Korjattu versiossa v1.48.1:** mikä tahansa näistä asetuksista, jonka arvo on ”nolla” — **Leikkaa sateella → Pois**, the
> **Latauksen seisontajarru** ja **Reunaa pitkin** — putosi matkalla leikkurille, joka
> sitten piti sen, mitä sillä jo oli. Niiden valinta näytti toimivan eikä muuttanut mitään. Ne astuvat
> voimaan nyt kunnolla.

Pudotusvalikot eivät enää näytä ”Valitse…” — kukin alkaa leikkurisi oikeasta asetuksesta. Kunnes leikkuri on
ilmoittanut sellaisen, säädin odottaa sen sijaan, että näyttäisi arvon, jota se ei ole varmistanut.

## 📱 Puhelinkäyttö ja ilmoitukset 🧰

Ilmainen suojattu linkki, jolla tavoitat Toolkitin mistä tahansa — **ei tiliä luotavaksi, ei reitittimen
määrityksiä, ei porttiohjausta** — sekä **QR-koodi**, jolla lisäät sen puhelimesi aloitusnäytölle kuin
sovelluksen.

Osoite on **pysyvä**: se pysyy samana leikkurin tai Toolkitin uudelleenkäynnistyksen jälkeen, ja
**sen toimiva yhteys varmistetaan ennen QR:n näyttämistä**, joten et koskaan skannaa kuollutta linkkiä.

👉 **[Etäkäyttö ja puhelin](Remote-Access-and-Phone-fi)** — mukaan lukien mitä se merkitsee tietoturvalle ja
miten sen saa pois päältä.

**Push-ilmoitukset** ovat samassa osiossa: lukitusnäytön ilmoitukset ilman sovellusta ja ilman Home
Assistantia, puhelimen oman selaimen kautta, ilmaiseksi. Kytke se päälle puhelimesta: avaa Toolkit sen
https-etälinkistä, lisää se aloitusnäyttöön (yksi napautus Androidilla; kaksi napautusta iPhonella, sivulla näytetään miten)
ja paina **Ota käyttöön tässä puhelimessa**. Samat viestit ja sama **Mitkä ilmoitukset** -lista kuin
Home Assistant -kanavalla; yksi kanava kerrallaan. Koko sivu: **[Push-ilmoitukset](Push-Notifications-fi)**.

**Lymow'n omat ilmoitukset** *(v2.8.1)*: viestit, jotka virallinen sovellus saa (leikkuu aloitettu, sade, latausviat),
saapuvat samaa kanavaa pitkin, yksi tapahtumaa kohden. Siellä näkyvä **Ilmoitustaso** on virallisen sovelluksen oma
leikkurikohtainen asetus; Toolkit pitää sen tasolla **Kaikki**, ja se on lukittu, koska Toolkit myös herää noihin viesteihin
ja toimii niiden mukaan. Se, mitä puhelimeesi tulee, valitaan edelleen kohdassa **Mitkä ilmoitukset**.

**Pysy yhteydessä koko ajan** *(v2.8.1, kohdassa Yhteydet)*: kytkin, oletuksena pois. Kun leikkuri on ollut
minuutin pysähdyksissä ilman mitään tallennettavaa, Toolkit katkaisee yhteyden Lymow-pilveen, kuten virallinen sovellus
tekee suljettuna, ja yhdistää uudelleen heti, kun Lymow kertoo leikkurin aloittaneen, jatkaneen tai pysähtyneen
virheeseen, kun avaat sivun tai lähetät komennon, ennen Toolkitin aikataulua sekä kameraa varten. Päällä = yhteys pidetään
yllä kellon ympäri, kuten ennenkin. Katso **[Lisätiedot](Advanced-Data-Tab-fi)** → Pilviliikenne.

**Ensisijainen verkko** *(v2.8.6, kohdassa Yhteydet)*: leikkurin oma asetus, sama kuin virallisen sovelluksen
Settings → Network → Network Priority, kullekin leikkurille erikseen. **WiFi ensisijainen**: leikkuri käyttää WiFiä, kun se on
saatavilla, ja siirtyy itse 4G:hen, jos WiFi katkeaa. **4G ensisijainen**: se käyttää aina mobiilidataa, kun 4G on saatavilla —
mobiilidatasta voi aiheutua kuluja. Toolkit kysyy ennen vaihtamista ja kertoo, kun leikkuri on vahvistanut sen.


## 🌱 Tuoreuden raja-arvot 🧰

Kuinka monta päivää ennen kuin alue muuttuu oranssiksi ja kuinka monta ennen kuin se muuttuu punaiseksi.
Käsitellään sivulla **[Kalenteri ja aikataulutus](Calendar-and-Scheduling-fi)**.

## 🛰 RTK-tarkkuus ja yhteysrajat 🧰

Kuinka tarkka GPS-paikannuksen on oltava ennen kuin Toolkit keskeyttää leikkurin, ja mitä pudonnut radioyhteys
tekee — molemmat asetettavissa **aluekohtaisesti tai kanavakohtaisesti**, ei vain yleisesti, sekä kummallekin
”ohita latausaseman lähellä” -etäisyys. Nämä säätimet ovat kartan **Tarkkuuskartta (🛰)**- ja **Yhteyskartta (📡)**
-asetuksissa, joissa näet ja valitset alueet.

👉 **[RTK- ja yhteyskartat](RTK-and-Link-Heat-Maps-fi)**

## 🔑 Ohjauspaneelin salasana

Itse verkkosivua suojaava salasana — erillään Lymow-tilistäsi. Se estää muita verkossasi (tai internetissä,
jos otit etälinkin käyttöön) ajamasta leikkuriasi. Valitse vahva salasana.

## 🔔 Päivitykset ✅

Uutta versiossa **v1.44.0**. Kertoo, kun uusi versio on saatavilla, ja Windowsissa, macOS:ssä ja Linuxissa voi
asentaa sen puolestasi.

| Säädin | Mitä se tekee |
|---|---|
| **Tarkista päivitykset** | Katso juuri nyt sen sijaan, että odottaisit seuraavaa ajastettua tarkistusta |
| **Kuinka usein** | Tunneittain, päivittäin, viikoittain, kuukausittain — tai ei koskaan |
| **Asenna päivitykset automaattisesti** | Oletuksena pois. Asentaa alla asettamaasi aikaan |
| **Asenna kello** | Kellonaika automaattisille asennuksille — valitse sellainen, jolloin leikkuri on yleensä latausasemalla |
| **Palautettava versio** | Palaa aiempaan versioon (vain v1.44.0 ja uudemmat) |

Se **ei koskaan asenna leikkurin ollessa työssä** — jos **mikä tahansa** tilin leikkuri leikkaa, on keskeytettynä,
telakoituu tai palaa latausasemalle, päivitys odottaa, kunnes ne kaikki ovat latausasemalla tai valmiustilassa, sen
sijaan että ohittaisi päivän (versiosta v2.8.1 alkaen jokainen leikkuri, ei vain näytöllä oleva).

**v2.8.1 kytkee automaattiset päivitykset kerran päälle jokaisessa asennuksessa** (tässä asetettuun aikaan, kun jokainen
leikkuri on valmiustilassa) ja näyttää ilmoituksen; kytke ne tässä pois, niin ne pysyvät pois päältä. Linuxissa ja
macOS:ssä päivitys asentaa uuden version paketit ennen kuin se vaihtaa yhtään tiedostoa.

**Asenna kello** toimii yllä olevan **Aikavyöhyke**-osiosi mukaan, ei sitä ajavan koneen kellon mukaan —
NAS tai palvelin on hyvin usein asetettu UTC:hen. Korjattu versiossa v1.45.0.

**Dockerissa** ja **Home Assistantissa** Toolkit ei voi korvata itseään, joten sen omat automaattisen asennuksen
säätimet ovat siellä piilossa: Docker päivittyy komennolla `docker compose pull` (Päivitykset-välilehdellä on vaiheittaiset
**Ota automaattiset päivitykset käyttöön** -ohjeet Watchtowerin kanssa, v2.8.1), ja Home Assistantissa Toolkit kytkee
lisäosalle päälle Home Assistantin omat **Automaattinen päivitys**- ja **Watchdog**-kytkimet (v2.8.1) ja näyttää
molemmat kytkimet täällä.

Vain oikeita julkaisuja tarjotaan; testiversioita ei koskaan mainosteta. Tarkistus kysyy GitHubin julkiselta
julkaisusivulta, mikä on uusin versio — mitään sinusta tai leikkuristasi ei lähetetä, ja voit kytkeä sen
kokonaan pois.

Docker ja Home Assistant näyttävät ilmoituksen, mutta ne päivitetään omalla tavallaan — katso
**[Päivittäminen](Updating-fi)**.

## Etkö löydä asetusta?

Jotkin asiat sijaitsevat siellä, missä niitä käytät, eivätkä Asetuksissa:

| Etsit | Se on täällä |
|---|---|
| Leikkuukorkeus, nopeus, kuvio, kulma, väli, leikkuujärjestys | **Leikkuuasetukset** kartalla — **[Leikkuuasetukset](Cutting-Settings-Explained-fi)** |
| Aluekohtainen terien nopeus, aluekohtaiset RTK-rajat | Karttapäällysten asetukset — **[RTK-kartat](RTK-and-Link-Heat-Maps-fi)** |
| Leikatun maalauksen väri ja tyhjennys | Kartan päällysrivi — **[Yleiskuva](Overview-Tab-fi)** |
| Kameran Wi-Fi/4G-valinta | **[Kauko-ohjaus-välilehti](Remote-Tab-fi)** |
| Kameran signaalitasot — uudelleenyhdistystaso, 4G-minimi, milloin Auto lähtee ja palaa | Kohta **Kamera** yllä |
| Aikataulut | **[Kalenteri](Calendar-and-Scheduling-fi)** |
