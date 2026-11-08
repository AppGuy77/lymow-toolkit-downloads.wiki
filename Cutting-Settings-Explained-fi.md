🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt) · [🇨🇳 简体中文](Cutting-Settings-Explained-zh) · [🇵🇱 Polski](Cutting-Settings-Explained-pl) · [🇭🇷 Hrvatski](Cutting-Settings-Explained-hr) · [🇸🇮 Slovenščina](Cutting-Settings-Explained-sl) · [🇳🇴 Norsk bokmål](Cutting-Settings-Explained-nb) · [🇲🇾 Bahasa Melayu](Cutting-Settings-Explained-ms) · [🇮🇳 தமிழ்](Cutting-Settings-Explained-ta)

# Leikkuuasetukset selitettynä

Avaa **Leikkuuasetukset** kartalta **[Yleiskuva-välilehdellä](Overview-Tab-fi)**. Kaikki on
liukusäätimillä (helppo puhelimella), ja **reaaliaikainen leikkuukulman esikatselu** piirtää leikkuuraidat
alueillesi samalla kun vedät.

Yksi **Tallenna**-painike tallentaa muutoksesi, ja valintasi **muistetaan** —
ne eivät palaa vanhoihin arvoihin, ja ne säilyvät tuoreessa selaimessa.

**Taulukkonäkymä** *(v2.13)*: yläreunan **Lomake / Taulukko** -kytkin näyttää jokaisen alueen rivinä ja jokaisen asetuksen
sarakkeena, ylimpänä **Kaikki alueet** -rivi. Muuta haluamiasi soluja ja paina Tallenna — jokainen muutettu solu menee omalle
alueelleen, muutos Kaikki alueet -rivillä jokaiselle alueelle. Alueen oma arvo merkitään vihreällä, tallentamaton solu oranssilla. Napauta
sarakkeen nimeä (puhelimessa asetuksen nimeä) lajitellaksesi alueet sen mukaan, tai vedä aluetta sen **⇅**-kahvasta (näyttöjärjestys;
se ei muuta järjestystä, jossa leikkuri leikkaa). Vie osoitin alueen nimen päälle tai napauta sitä nähdäksesi sen leikkuulinjat; ne seuraavat
kulmaa, kun kirjoitat sitä *(v2.14.5)*.

> **Mikään täällä ei muuta jo käynnissä olevaa leikkuuta.** *(v1.47.1)* Leikkuri tallentaa nämä
> asetukset ja käyttää niitä **seuraavasta** leikkuusta alkaen — näin kone toimii, ei Toolkitin
> rajoitus. Kokeillaksesi eri asetusta nyt leikattavaan nurmeen: pysäytä leikkuu, tallenna ja
> käynnistä se uudelleen. Aiemmissa versioissa oli **Käytä leikkurissa** -painike, joka antoi ymmärtää toisin; se on
> poistettu, samoin kuin jako ”live”- ja ”kartta”-asetuksiin.

---

## 🔑 Se yksi sääntö, joka ratkaisee, minne asetus menee

> **Ei valintaa → asetukset ovat YLEISIÄ, kaikille alueille.**
> **Alueita valittuna kartalta → vain arvot, jotka POIKKEAVAT yleisistä, tulevat noiden alueiden
> mukautetuiksi asetuksiksi.** Kaikki muu seuraa edelleen yleisiä.

Se on sama sääntö, jota virallinen sovellus käyttää. Se kattaa korkeuden, nopeuden, kulman, kuvion, ristileikkuun,
linjavälin, reunan ja esteasetukset.

**Useita alueita valittuna — kukin säilyttää omansa** *(v2.8.5)*: jokaisessa asetuksessa lukee **Mukautettu** (alueen oma,
tallennettu leikkuriin), **Yleinen** (alue seuraa yleistä) tai **Vaihtelee** (valitut alueet eroavat toisistaan — kukin säilyttää
omansa, kunnes muutat kyseistä asetusta). **↺ Käytä yleistä** palauttaa valittujen alueiden yhden asetuksen yleiseen; se kysyy ensin.

**Tallenna kysyy yhden asian** *(v2.10.3)*: kun alueita on valittu — **Valitut alueet** (vain nämä alueet saavat asetukset) tai
**Kaikki alueet** (jokainen alue saa muuttamasi asetukset, myös alue, jolla oli oma arvo jollekin niistä; sen
muut omat asetukset säilyvät). Ilman valintaa Tallenna menee kaikille alueille kysymättä. Vain muuttamasi asetukset
kirjoitetaan, ja leikkurin vastaus luetaan takaisin.

**Muutoksesi pysyy sellaisena kuin asetit sen** *(v2.12.1)*: paneeli päivittyy usein — uusi raportti leikkurilta, uusi
valinta — eikä se koskaan kirjoita yli säädintä, jota olet muokkaamassa; muut säätimet seuraavat edelleen leikkuria. Vain
Tallenna tai sivun lataaminen uudelleen päästää muokkauksestasi irti. **Kaikki alueet** -tallennus vahvistetaan leikkurin
kanssa alue alueelta, ja paneeli näyttää uuden arvon heti.

**Leikkaaminen tallentamattomilla muutoksilla** *(v2.10.3)* kysyy **Leikkaa muutoksilla** (vain tämä leikkuu — tallennetut asetuksesi
palaavat sen jälkeen), **Leikkaa tallennetuilla** (muutoksesi jäävät tallentamatta), **Tallenna valittuihin alueisiin & leikkaa** (vain kun alueita
on valittu) tai **Tallenna kaikkiin alueisiin & leikkaa**, ja viimeinen rivi nimeää alueet, jotka se leikkaa. Tallennus ei koskaan muuta sitä, mitkä
alueet leikataan: kaikki alueet leikataan vain, kun yhtäkään ei ole valittu. Kun mitään ei ole tallentamatta, Leikkaa kysyy yksinkertaisesti
**Aloitetaanko leikkuu?** ja jokainen alue leikataan tallennetuilla asetuksillaan.

**Leikkurin alueasetukset ovat totuus** *(v2.8.5)*. Toolkit ja virallinen sovellus lukevat ja kirjoittavat samoja
yleisiä ja aluekohtaisia asetuksia leikkurissa. Virallisessa sovelluksessa tehty muutos näkyy Toolkitissa itsestään
seuraavan kerran, kun leikkuri lähettää karttansa — erimielisyysvaroitusta ei enää ole. Muutos, joka odottaa kiireistä
leikkuria, säilytetään, kunnes leikkuri ottaa sen vastaan. **Terien nopeus** tallennetaan leikkuriin aluekohtaisesti, eikä
sitä muuteta leikkuun aikana.

Alueet, joilla on eri asetukset, **leikataan yhdessä samalla ajolla** — jokainen alue kantaa omat asetuksensa
leikkurissa, joten ajoa ei tarvitse jakaa osiin.

Aluekohtaiset asetukset ✅ **tallentuvat leikkuriin**: leikkuulinjojen väli, kuvio, ristileikkuun kulma, leikkuu-
järjestys, reunakierrokset ja niiden suunta, kieltoalueen kierrokset, esteiden tunnistus, reunan seuranta, ulompi
purkaus, leikkuukorkeus, leikkuunopeus ja terien nopeus tallentuvat kaikki valitsemallesi alueelle. Alueet, joita
et ole mukauttanut, seuraavat yleisiä asetuksiasi ja muuttuvat niiden mukana. **Skannaa kartta-asetukset (leikkuulinjojen väli ym.)**
(Lisätiedot → Laiteohjelmiston kenttäskannaus) luettelee jokaiselle alueelle, mitä se itse tallentaa ja millä asetuksilla se leikkaa.

---

## Leikkuuasetukset ✅

Nämä ovat oikeita leikkurin asetuksia, joten myös virallinen Lymow-sovellus näkee ne. Kaikkia niitä käytetään
seuraavasta leikkuustasi alkaen.

| Asetus | Huomiot |
|---|---|
| **Leikkuukorkeus** | Leikkuuyksikön korkeus. |
| **Leikkuunopeus** | Kuinka nopeasti se ajaa leikatessaan. |
| **Leikkuulinjojen väli** | **25 / 30 / 35 cm** — arvot, jotka leikkuri hyväksyy. |
| **Terien nopeus** | **Eco · Vakio · Teho · Turbo**, näytetään neljänä painikkeena, joista asetuksesi on korostettuna *(v1.47.1)* — katso alta. |

**Käytäväajo** on paneelin alaosassa omalla otsikollaan: **Käytävän leikkuuyksikön korkeus**,
**Esteiden tunnistus käytävillä** (oletuksena **Älykäs**) ja **Nosta omnipyörät käytävillä**. Nämä määrittävät
käytävät itse, joten ne koskevat koko laitetta — ne ovat voimassa riippumatta siitä, onko alueita
valittuna. Toolkit tallentaa ne ja **ottaa ne käyttöön joka leikkuun alussa**, joten ne eivät voi
hiljaa palautua leikkurin oletusarvoihin.

### Terien nopeus on taso, ei kierrosluku

Leikkuri hyväksyy **neljä terätasoa** — **Eco**, **Vakio**, **Teho** ja **Turbo**. Versiosta
v1.47.1 alkaen ne ovat neljä painiketta paneelin poikki, ja valittuna oleva on korostettuna, joten näet
terien nopeuden avaamatta mitään.

Toolkit näyttää tarkoituksella vain nimet. Aiemmat versiot tarjosivat kierroslukuarvon (3000–6000),
jonka leikkuri rajasi maksimiinsa — eli terä pyöri **jatkuvasti Turbolla**
riippumatta siitä, mitä asetit. Se on korjattu; jos asetit kierrosluvun vanhassa versiossa, se siirretään
vastaavalle tasolle.

(**Mitattu** kierrosluku, jolla terä oikeasti pyörii, on erillinen, todellinen lukema — se on
**[Lisätiedot](Advanced-Data-Tab-fi)**-diagnostiikassa.)

### Aluekohtainen terien nopeus ✅

Voit asettaa terätason **aluekohtaisesti**, ja se tallentuu leikkuriin kyseisen alueen muiden
asetusten kanssa, valmiina alueen seuraavaa leikkuuta varten.

---

## Kartta-asetukset ✅ *(tallennetaan karttaan, kun alueita ei ole valittu)*

Nämä kirjoitetaan itse karttaan, samalla huolellisella tavalla kuin virallinen sovellus tekee sen:

> **Leikkurin on oltava valmiustilassa**, ja **vain muuttamasi kirjoitetaan** (lue-yhdistä-kirjoita) — joten
> yhden asetuksen tallentaminen ei voi vahingossa nollata muita.

| Asetus | Vaihtoehdot |
|---|---|
| **Leikkuukulma** | **Optimoitu** tai kiinteä kulma 0–180° — myös ristileikkuun ollessa päällä (v2.12.0) |
| **Ristileikkuun kulma** | Ristikkäiskulma, jota Shakkiruutu käyttää, suhteessa ensimmäiseen kertaan |
| **Ristileikkuun väri** | Väri, jolla kartta maalaa ristikkäisen kerran (v1.47) |
| **Värin peittävyys** | Kuinka läpinäkyvä väri on (20–100 %), jotta voit verrata kahta kertaa (v1.47) |
| **Leikkuulinjojen väli** | **25 / 30 / 35 cm** (arvot, jotka leikkuri hyväksyy) |
| **Leikkuujärjestys** | **Keskiosa ensin**, **Reuna ensin** tai **Vain keskiosa** |
| **Reunakierrokset** | Kuinka monta reunakierrosta |
| **Reunan suunta** | **Myötäpäivään**, **Vastapäivään** tai **Satunnainen** |
| **Kieltoalueen reunakierrokset** | Kierrokset kieltoalueiden ympäri |
| **Esteiden väistö** | **Ei mitään**, **Vain kosketus**, **Älykäs** tai **Älykäs (väistä rikkaruohot siirtyessä)** |
| **Esteiden tunnistus reunalla** | **Ei mitään**, **Vain kosketus** tai **Älykäs** |
| **Tarkka reunan seuranta** | Päällä/pois |
| **Estä heitto ulospäin** | Päällä/pois |

**Jokainen näistä vahvistetaan leikkurilta kirjoituksen jälkeen** — mukaan lukien asetukset, jotka on asetettu
”pois”- tai nolla-arvoon. Sillä on merkitystä: ne katosivat ennen hiljaa matkalla
leikkuriin, joten ”Reuna ensin” -valinta (tai jonkin poiskytkentä) näytti tallentuvan mutta ei koskaan
tullut oikeasti voimaan. Jos kirjoitus ei vahvistu, Toolkit kertoo sinulle onnistumisen väittämisen sijaan.

---

## 🎨 Leikkuukuvio ✅

| Kuvio | Mitä se tekee |
|---|---|
| **Siksak** | Tavallinen edestakainen. |
| **Shakkiruutu (ristileikkuu)** | Ristileikkuu / shakkiruutu — kaksi ristikkäistä kertaa valitsemallasi ristikkäiskulmalla. |
| **Mukautuva siksak** | Siksak, joka mukautuu alueen muotoon. |

Shakkiruutukuvio lähetetään täsmälleen sillä asetusten yhdistelmällä, jonka leikkuri tarvitsee
tehdäkseen molemmat ristikkäiset kerrat oikein — varmistettu oikealla laitteella. Jos Shakkiruutu ei koskaan
näyttänyt toimivan sinulla aiemmin, tästä syystä.

### Näe, mitä ristikkäinen kerta peitti *(v1.47)*

Ristileikkuu leikkaa saman alueen **kahdesti, kahteen suuntaan**. Molemmat maalattiin ennen samalla
vihreällä, joten ei ollut mitään keinoa nähdä, oliko toinen kerta jättänyt raidan väliin.

Ristikkäinen kerta maalataan nyt **omalla värillään** — oletuksena oranssilla — ensimmäisen päälle.
Missä tahansa se ei ole vielä ehtinyt, alla näkyy silti leikattu jälki, joten väliin jäänyt kohta erottuu, kun sille
vielä kannattaa tehdä jotain.

Sekä väri että **Värin peittävyys** (kuinka läpinäkyvä se on) ovat aivan **Ristileikkuu**-valintaruudun vieressä, sekä täällä että
monikertaleikkuun paneelissa. Se on yksi asetus: muuta sitä kummassa tahansa paikassa, niin toinen seuraa. Laske
**Värin peittävyys** -arvoa nähdäksesi ensimmäisen kerran toisen läpi ja verrataksesi niitä.

Molemmat värit pysyvät kartalla leikkuun jälkeen — valmiin leikkuun, peruutetun leikkuun ja
latausasemalle paluun läpi. Uuden leikkuun aloittaminen tyhjentää maalin **vain niiltä alueilta, jotka leikkuu oikeasti leikkaa**;
kaikki muu pysyy sellaisena kuin jätit sen. 🗑️-painike tyhjentää edelleen kaiken kyseiseltä leikkurilta.

> **Korjattu versiossa v1.47.1:** versiossa v1.47.0 tämä väri saattoi ilmestyä leikkuuseen, joka **ei** ollut ristileikkuu —
> kartta maalasi vihreää leikkurin leikatessa ja väritti sitten osan siitä oranssiksi koneen taakse. Se
> tulkitsi tavallisen kertojen rajan (sisäosasta reunakierroksiin tai siirtymisen seuraavalle
> alueelle) ristikkäisen kerran alkamiseksi. Ristikkäisväriä käytetään nyt vain siellä, missä alue on
> oikeasti asetettu ristileikkuuseen. Jos sinulla on tästä oranssia, se tyhjenee itsestään, kun päivität — 
> leikkuupeittoosi tämä ei vaikuta.

---

## ⧉ Monikertaleikkuu (kiinnikurominen) 🧰

Korkealle tai ylikasvaneelle nurmelle — leikkaa samat alueet useaan kertaan yhdellä ajolla ja tuo nurmi alas
vähitellen sen sijaan, että ajaisit sen liian lyhyeksi. Täydet tiedot **[Yleiskuva-välilehden](Overview-Tab-fi)** sivulla.

**Jokainen kerta kantaa omat kolme asetustaan:**

| Kerta kohti | |
|---|---|
| **Leikkuukorkeus** | kuinka matalalle kyseinen kerta menee |
| **Leikkuunopeus** | hitaampi leikkaa paremmin paksussa nurmessa ja on hellävaraisempi terämoottorille |
| **Terien nopeus** | Eco / Vakio / Teho / Turbo kyseiselle kerralle |
| **Leikkuulinjojen väli** | kuinka kaukana toisistaan kyseinen kerta piirtää linjansa (25/30/35 cm) — aja alussa leveämmällä päämassan poistoon, tiukemmalla viimeistelyssä |

Näin kaksikertainen ajo voi ryömiä ensimmäisen kerran läpi Turbolla ja korkeudella 4", ja viimeistellä sitten nopeammin ja hiljaisemmin
korkeudella 2". Normaalit asetuksesi palautetaan automaattisesti, kun ajo päättyy.

**Yhtä lataussykliä suuremmat alueet toimivat.** Jos akku tyhjenee kesken kerran, leikkuri palaa latausasemalle,
lataa ja viimeistelee kyseisen kerran itse (sen Lataa ja jatka -toiminto) — ajo pysyy odottamassa,
ja seuraava kerta lähetetään vasta, kun nykyinen kerta oikeasti päättyy. Yleiskuva näyttää
”Monikertaleikkuu · Kerta 1/2 odottaa”, kun se odottaa. Jos Lataa ja jatka on kytketty pois leikkurista,
ajo odottaa latausasemalla, kunnes jatkat keskeneräisen kerran itse.

**Myös Älä häiritse -ajat toimivat** *(v2.13)*. Jos ne alkavat kesken ajon, leikkuri pysäköityy niiden ajaksi leikkuu
kesken; Toolkit jättää sen tehtävän rauhaan, pidättää seuraavaa leikkuukertaa aikojen päättymiseen asti, ja jos leikkuri ei ole
jatkanut itsestään muutaman minuutin kuluessa niiden päättymisestä, lähettää sen takaisin viimeistelemään. Tapahtumaloki kertoo, milloin ajat
alkoivat.

### Ristileikkaa kerta

Aseta se **itse monikertaleikkuun paneelissa**, kohdassa Reuna — rastita **Lisää ristileikkuukerta (shakkiruutu)** ja valitse:

- **Vain viimeinen kerta** — tavanomainen valinta. Tavalliset kerrat tuovat nurmen alas; viimeistelykerta on
  ristileikkuu lopullisella korkeudellasi.
- **Vain ensimmäinen kerta**
- **Joka kerta**

Ristikkäiskulma asetetaan myös siinä samalla. Versiosta v2.12.0 alkaen ristileikkuukerta säilyttää valitsemasi raitakulman
(Optimoidun tai oman kulmasi) — ristikkäiskulma on suhteessa tuohon ensimmäiseen kertaan, kuten virallinen sovellus
3.0.10 sen tekee. Normaali kuviosi palautetaan, kun ajo päättyy.

**Leikkuukulma** antaa ei-ristikkäisten kertojen käyttää kiinteää kulmaa silloinkin, kun
ristileikkaat, ja **Leikkaa jokainen kerta eri kulmassa** viuhkoo kerrat *kulmastasi* (ei
0°:sta). Tuo valintaruutu ei ole käytettävissä vain silloin, kun mistään ei ole kääntää — Optimoitu kulma ilman
ristileikkuukertaa.

## 🔄 Säädä leikkuukulman poikkeamaa — älä koskaan aja samoja raitoja kahdesti 🧰

**Monikertaleikkuun** vieressä Kartta-välilehdellä on **Säädä leikkuukulman poikkeamaa**. Ota se käyttöön, niin leikkuri
**siirtää leikkuukulmaansa hieman jokaisen valmistuneen leikkuun jälkeen**, joten se ei koskaan leikkaa samaan suuntaan
kahdesti peräkkäin — lopputulos tasoittuu ja urien muodostuminen on epätodennäköisempää.

Se toimii **aluekohtaisesti, aivan kuten jokainen muu leikkuuasetus**: **valitse alueet** kartalta asettaaksesi sen
vain niille alueille, tai **älä valitse mitään** asettaaksesi **oletuksen kaikille muille alueille**. Mukauttamasi alue
voittaa aina oletuksen.

- **Käännä joka leikkuulla** — kuinka monta astetta kutakin leikkuuta siirretään (**1–179°**). Kulma kiertyy ympäri 180°:ssa.
- **Optimoiduksi** asetettu alue kääntyy siitä suunnasta, jonka leikkuri valitsisi, joten jopa automaattista kulmaa käyttävät
  alueet vaihtelevat.
- **Shakkiruutu**- ja **Mukautuva siksak** -alueet jätetään rauhaan — nuo kuviot valitsevat oman
  suuntansa.
- **Nollaa kääntö** palauttaa kunkin kyseisen alueen sen alkuperäiseen kulmaan; sen jälkeen kääntö jatkuu siitä eteenpäin.

Se toimii Monikertaleikkuun (kiinnikurominen) **sijasta**, ei sen rinnalla. **[Aikatauluttajalla](Calendar-and-Scheduling-fi)**
on sama idea toistuville leikkuille: **Käännä leikkuukulmaa joka ajolla** antaa nyt valita käännön
ajoa kohti (1–179°) kiinteän 30°:n sijaan.

## Käytännön reseptejä

**”Nurmi karkasi käsistäni.”**
Monikertaleikkuu, 3 kertaa, korkeudet askeltaen alas (esim. korkea → keskitaso → normaali korkeutesi), rastita
*Leikkaa jokainen kerta eri kulmassa*, Reuna = *Vain viimeinen kerta*.

**"Haluan raidat, jotka eivät kuluta kuviota nurmikkoon."**
Ota Kartta-välilehdellä käyttöön **Säädä leikkuukulman poikkeamaa** ja valitse, kuinka monta astetta kutakin leikkuuta siirretään; tai
ajastetuissa leikkuissa käytä **[aikatauluttajan](Calendar-and-Scheduling-fi)** **Käännä leikkuukulmaa joka ajolla** -asetusta
haluamallasi käännöllä.

**"Yksi alue on karu ja toinen esittelykappale."**
Valitse karu alue → aseta suurempi leikkuukorkeus, Teho-terät, leveämpi väli → Tallenna → **Valitut alueet**.
Valitse toinen alue → aseta tavalliset asetuksesi → Tallenna → **Valitut alueet**. Molemmat alueet leikataan yhdellä ajolla, kumpikin
omilla asetuksillaan.

**”Se ajaa reunan lähellä liian lyhyeksi.”**
Kokeile kytkeä **Tarkka reunan seuranta** pois ja vähentää reunakierroksia, ja tarkista leikkuukorkeus juuri kyseisellä
alueella.

**”Shakkiruutukuvio ei näy.”**
**Leikkuukuvio** = **Shakkiruutu (ristileikkuu)**, ja aseta **Ristileikkuun kulma** selvästi eri kuin pää-
leikkuukulma (45–90° ero näyttää parhaalta).


## Esikatseluissa näkyy kuvio, jota et ole koskaan valinnut?

Leikkuri säilyttää asetuksensa, kunnes jokin kirjoittaa ne yli — joten kauan sitten määrittämäsi ristileikkuu
(Toolkitissa tai virallisessa sovelluksessa) voi olla yhä TALLENNETTUNA leikkurissa, vaikka mikään
Toolkitissa ei sitä valitse. Versiosta v1.51.1 alkaen esikatselut ja kuvioruutu näyttävät tuon tallennetun
tilan rehellisesti. Tyhjennä se näin: poista kaikkien alueiden valinta, avaa Leikkuuparametrit, valitse **Siksak**,
**Tallenna** — leikkuri kirjoitetaan yli ja jokainen esikatselu menee puhtaaksi pysyvästi.
