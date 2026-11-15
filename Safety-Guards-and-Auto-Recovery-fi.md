🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt) · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · [🇵🇱 Polski](Safety-Guards-and-Auto-Recovery-pl) · [🇭🇷 Hrvatski](Safety-Guards-and-Auto-Recovery-hr) · [🇸🇮 Slovenščina](Safety-Guards-and-Auto-Recovery-sl) · [🇳🇴 Norsk bokmål](Safety-Guards-and-Auto-Recovery-nb) · [🇲🇾 Bahasa Melayu](Safety-Guards-and-Auto-Recovery-ms) · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Turvavahdit ja automaattinen palautuminen

🧰 **Vain Toolkit.** Tämä toimii taustalla, seuraa sekä leikkurin **tilaa** että sen
**virhe- ja varoituskoodeja** ja puuttuu peliin automaattisesti — keskeyttää leikkuun, kun olosuhteet
menevät huonoiksi, ja kuittaa viat ja jatkaa, kun kyse on jokapäiväisistä vääristä hälytyksistä.

Määritä kaikki kohdassa **[Asetukset](Settings-Tab-fi)**. Jokaisella vaihtoehdolla on **?**-hover, joka selittää sen
selkokielellä, ja jokaisen osan voi kytkeä päälle tai pois erikseen. Kun leikkureita on useampi kuin yksi,
Varoitukset ja virheet -osion ylimpänä oleva **Samat asetukset kaikille leikkureille** *(v2.8.1)* antaa kaikille leikkureille
yhteiset asetukset; kun se on pois päältä, valitset luettelosta leikkurit, joita olet muuttamassa, ja jokainen tallennus nimeää ne.

> ### ⚠️ Lue tämä, ennen kuin luotat mihinkään näistä
> - **Se toimii vain silloin, kun toolkit on käynnissä.** Juuri siksi aina päällä oleva
>   taustapalvelu on tärkeä. Toolkit pois = ei vahteja.
> - **Se ei korvaa valvontaa.** Mikään tästä ei tee leikkurista turvallista jättää
>   ihmisten, lemmikkien tai käsien lähelle. Katso **[Turvallisuus ja vastuuvapaus](Safety-and-Disclaimer-fi)**.
> - **Leikkurin omalla laiteohjelmistolla on silti viimeinen sana.** Se kieltäytyy liikkumasta, kun todellinen
>   vaara — kuten nostaminen tai kallistuminen — jatkuu, riippumatta siitä, mitä toolkit pyytää. Näin
>   sen kuuluukin olla.

---

## Jokaisella vialla on oma uudelleenkäynnistysasetuksensa

*(v1.46)* Kohdassa **Asetukset → Varoitukset ja virheet** leikkurin ilmoittamat virheet ja varoitukset on
ryhmitelty sen koneen osan mukaan, mistä ne tulevat — **Terä ja leikkuu, Veto ja pyörät, Jumi, luisto ja
esteet, Latausasema, lataus ja akku, Navigointi ja reitti, RTK ja paikannus, Anturit ja kamera, Sisäiset ja
tuntemattomat pysähdykset**, **Muut viat** (kaikki loput koodit, joita leikkuri voi ilmoittaa) sekä lukittu ryhmä **Turvallisuuskriittiset (ei käynnistetä uudelleen)**.
Avaa luokka nähdäksesi, mitä kukin vika tarkoittaa, ja valitse kaksi asiaa: käynnistääkö toolkit
leikkuun uudelleen sen takia, ja **kuinka monta kertaa**.

Se tarkoittaa, että puskurin kolahdus voi yrittää tusinan kertaa, kun taas kuollut kamera ei yritä uudelleen lainkaan. Ennen
versiota v1.46 yksi kytkin ja yksi ”uudelleenyritysten enimmäismäärä” -kenttä kattoi kaikki viat kerralla.

**Pois kytkettyä vikaa ei ohiteta.** Leikkuri pysähtyy silti, sinua hälytetään silti, ja se menee
silti Tapahtumalokiin. Toolkit ei vain käynnistä sitä uudelleen puolestasi — mikä on tarkalleen niin kuin
leikkuri käyttäytyy ilman asennettua toolkitia.

### Oletuksena päällä

Useimmat viat käynnistetään oletuksena uudelleen — kytke **pois** ne, jotka katsot
mieluummin itse. Nämä ovat aluksi **pois**: **Pysähtyi, vikakoodia ei ilmoitettu**, **Koodi, jota Toolkit ei
tunnista** *(v2.8.0)*, **Terän ylivirta (E#78)**, **Alustus epäonnistui toistuvasti (E#85)**, **Terä
juuttunut paksuun ruohoon (E#89)**, **Terän ylikuumeneminen (E#90)** sekä koodit, jotka Toolkit nimesi ensimmäisen kerran versiossa v2.8.6 — akku-, päivitys-, WiFi-,
Bluetooth-, kartta-, käytävä- ja anturiviat kohdassa **Muut viat** — jotka toimivat edelleen kuin tunnistamaton
koodi (eli ne käynnistetään uudelleen vain, jos olit kytkenyt **Koodi, jota Toolkit ei tunnista** päälle). Jokainen rivi
näyttää, onko se päällä.

**Koodi, jota Toolkit ei tunnista** kattaa minkä tahansa vikakoodin, jolle sillä ei ole nimeä. Kukaan ei voi sanoa, onko
uudelleenkäynnistys sellaisen koodin kohdalla turvallista — kaksi niistä osoittautui tarkoittavan ”kartan ulkopuolella” ja ajoi leikkurin
autotallin oveen yhä uudelleen — joten siihen ei kosketa, ellet kytke riviä päälle.

### Viat, jotka vaativat aina sinut

**Nostettu, nosto estetty, vaarallinen pudotus, liiallinen kallistus, rajojen ulkopuolella, kartan ulkopuolella (#86, #87) ja
reitinsuunnittelijan kadottama leikkurin sijainti (#88)** *(kolme viimeistä versiosta v2.8.0 alkaen)*. Kun jokin näistä on aktiivinen,
toolkit lähettää leikkurille **ei mitään** — se ei kuittaa virhettä eikä käynnistä sitä uudelleen.
Laiteohjelmisto pysähtyi syystä, ja nostetun leikkurin uudelleenkäynnistys tarkoittaa pyöriviä teriä siellä, missä käsiä
on. Niitä ei ole lueteltu luokissa, koska mitään ei ole määritettävänä.

### Miten uudelleenkäynnistys toimii

Toolkit **kuittaa virheen**, odottaa **Odotus ennen uudelleenkäynnistystä** -laskurin loppuun, lähettää **Jatka**-komennon ja
toistaa tämän kyseisen vian oman määrän verran ennen luovuttamista ja hälytystä. Hälytykset nimeävät todellisen vian —
esim. *”Camera signal lost (#32)”*.

Uudelleenkäynnistys ei voi pakottaa todellista vikaa pois. Jos syy on yhä olemassa, leikkuri vain pysähtyy uudelleen,
ja juuri sitä varten uudelleenyritysten määrä on.

**Yksi tapaus, yksi laskuri** *(v2.8.0)*. Sama vika, joka palaa 10 minuutin sisällä edellisestä uudelleenkäynnistyksestään,
jatkaa tuon uudelleenkäynnistyksen laskuria uuden aloittamisen sijaan, ja laskuri alkaa alusta vasta 30
sekunnin todellisen leikkuun jälkeen. Aiemmin mikä tahansa 3 sekuntia ajanut jatko nollasi sen, joten leikkuri voitiin lähettää
samaan esteeseen yhä uudelleen.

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
| Kuittaa puskurijumi automaattisesti (E44) + E44:n kuittausyritysten enimmäismäärä | **Puskuri jumissa (E#44)** -rivi kohdassa Esteet ja puskuri |
| Uudelleenyritysten enimmäismäärä (yksi katto kaikelle) | Kunkin vian oma määrä |
| Akun ollessa vähissä (#31) palaa latausasemalle | **Akku vähissä (E#31)** -rivi — se palaa lataukseen, joten sillä ei ole uudelleenyritysten määrää |

**Moottori ylikuumentunut (E#2)** ja **Terän ylikuumeneminen (W#11)** odottivat sinua versiosta v1.46 alkaen; versiosta v1.55.0 alkaen
ne käynnistetään oletuksena uudelleen kuten muutkin nimetyt viat — kytke niiden rivit pois, jos tarkistat ne mieluummin itse.

### RTK-vikojen palautuminen

Laiteohjelmiston omat RTK- ja paikannus-**virheet** ovat nyt tavallisia rivejä vikaluettelossa kohdassa **RTK ja paikannus**, ja ne käynnistetään uudelleen, ellet sulje niitä pois — Kartta-välilehdellä ei ole enää erillistä kytkintä *(v1.55.0)*. Se, mikä niissä on erityistä, ei muutu: huono fix on **tila, ei tapahtuma**, joten sen kuittaaminen fixin ollessa yhä huono vain nostaa sen uudelleen. Siksi Toolkit odottaa, että fix palaa ja **pysyy**, ennen jokaista yritystä, eikä pidätetty yritys maksa mitään. Se on eri asia kuin alla olevat tarkkuus- ja linkkivahdit — ne tarkkailevat mitattua laatua ja odottavat sen **palautumista** laskematta.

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

## Puskuri jumissa (E#44)

Näiden koneiden yleisin **väärä hälytys**. Sen rivi on **Puskuri jumissa (E#44)** kohdassa **Jumi,
luisto ja esteet → Esteet ja puskuri**, oletuksena päällä: toolkit **kuittaa sen ja jatkaa**, enintään
kyseisen rivin yritysmäärän verran (1–100; tyhjä käyttää yleistä **Yritykset**-arvoa).

Versiosta v1.45.0 alkaen se odottaa ensin **Odotus ennen uudelleenkäynnistystä (sekuntia)** -ajan loppuun, kuten jokainen muukin vika. Se
tapasi kuitata heti riippumatta siitä, mitä olit sinne asettanut, mikä sai asetuksen näyttämään rikkinäiseltä.

## Jumissa / vastus (”Irrottautuu”)

”Jumissa – irrottautuu” on leikkurin **oma liike**: se on osunut johonkin, peruuttaa, kääntyy ja yrittää uudelleen — yleensä irti muutamassa sekunnissa. **Pysäytä leikkuri, kun se kohtaa vastusta** antaa sille ensin **30 sekuntia** irrottautua itse, kuten virallinen sovellus tekee, ja keskeyttää sen vain, jos se on sen jälkeen yhä jumissa. Jokainen versio ennen v2.2.3:a keskeytti sen heti, kun tila ilmestyi. Terän tukoskoodi (jumiutunut terä) käsitellään edelleen heti. Uudelleenkäynnistyksen päättää rivi ”Leikkuri jumissa – yrittää päästä irti” kohdassa Jumissa, luisto & esteet.

Tapahtumaloki kirjaa hetken, jolloin se alkaa: **Leikkuri kohtasi vastusta — sen annetaan irrottautua itse**. Jos näet sen useita kertoja päivässä samassa paikassa, siinä paikassa on este tai reuna, johon leikkuri takertuu yhä uudelleen.

## 🛰 RTK-tarkkuusvahti — Keskeytys RTK-katkossa

Keskeyttää leikkuun, kun **RTK katoaa** — ei paikannusta tai vain pelkkä GPS — ja jatkaa, kun se palautuu, jotta se ei
leikkaa ollessaan epävarma siitä, missä se on.

*(v2.14.9)* Sen kytkin, **Keskeytys RTK-katkossa** (Kartta → RTK-tarkkuus), on **sama kytkin kuin Keskeytys RTK-katkossa
virallisessa Lymow-sovelluksessa**, ja leikkuri pitää sen: kytke se päälle tai pois kummassa tahansa, niin toinen näyttää saman. Kun se on päällä, leikkuri myös
pysähtyy itse, jos RTK pysyy kadonneena (se ajaa ensin kameransa varassa enintään 30 minuuttia), ja Toolkit keskeyttää leikkuun
heti, kun RTK katoaa, ja jatkaa sitä, kun RTK on taas kunnossa. Kytkimen alla oleva rivi kertoo, mitä leikkuri ilmoittaa.

Vahti toimii itsenäisesti: Asetuksissa ei tarvitse olla mitään päällä. Voit lisätä laukaisijoita *(v2.14.11)*:

- **Keskeytä myös heikolla tarkkuudella** — oletuksena pois — ja sen raja **Keskeytä, jos tarkkuus on huonompi kuin**: keskeytä,
  kun leikkurilla on yhä RTK, mutta sen tarkkuusarvio on rajaa huonompi (RTK kiinnitetty -tilassa oleva leikkuri voi ilmoittaa
  ±0,40 m puiden alla). Se pysyi päälläsi, jos olit muuttanut rajaa ennen versiota v2.14.11. Alueelle tai
  käytävälle tallennettu raja on voimassa siellä joka tapauksessa.
- **Keskeytä myös kelluvalla paikannuksella** (leikkurin Float-lukema, noin 40 cm)
- **Keskeytä myös, kun ei paikannusta** (ei lainkaan satelliittipaikannusta tai vain pelkkä GPS metrien tarkkuudella). Arvioidaan kahdesta lukemasta: leikkurin paikannuslipusta ja RTK-vastaanottimen omasta tilasta, jota valvonta kysyy muutaman sekunnin välein — vastaanottimen tuore Kiinnitetty- tai Kelluva-lukema lasketaan paikannukseksi, koska lippu yksin näyttää Vain GPS 5–30 sekuntia jokaisen latausasemalta lähdön jälkeen, vaikka vastaanotin pysyy kiinnitettynä senttimetritarkkuudella (v2.2.2)

Kaksi lisäsääntöä ovat harmaina, kunnes itse vartija on päällä — asetusta ei koskaan voi kytkeä ilman kytkintä, jota
se tarvitsee, ja harmaan asetuksen napautus nimeää sen kytkimen. Ikkuna näyttää livenä, mitä vartija näkee ja tekisi,
jokainen tauko vahvistetaan leikkurin omalla Keskeytetty-tilalla, ja tauko, jonka vartija pidätti (ohitussäteen
sisällä, telakoitumisen aikana) tai jota se ei voinut vahvistaa, kirjataan tapahtumalokiin.

Rajat voi asettaa **alue- tai käytäväkohtaisesti** — tiukat tien vieressä, löysät avoimella pellolla. Katso
**[RTK- ja yhteyskartat](RTK-and-Link-Heat-Maps-fi)**.

**Latausasema vajassa tai autotallissa** *(v2.14.11)*: paikannus on yleensä huono aivan latausasemalla, joten vahti ei koskaan keskeytä
kartan **latausaseman käytävällä** eikä latausasemalta lähtiessä ennen leikkuun ensimmäistä hyvää paikannusta — asetusta ei
tarvita. **Ohita latausaseman lähellä** lisää oman etäisyytesi (enintään 15 m). Latausaseman käytävälle tallentamasi raja
on silti voimassa siellä.

Jokainen keskeytys ja jatko **kirjataan sen hetkisen sijainnin ja tarkkuuden kanssa**.

**Sinun sanasi ratkaisee aina** *(v2.8.1)*: kun painat **Peruuta**, **Keskeytä** tai **Latausasemalle** RTK- tai yhteysvahdin
oman keskeytyksen aikana, vahti päästää irti — se ei jatka leikkuuta myöhemmin, kun signaali palaa. Tapahtumaloki
kertoo sen (”Vahdin automaattinen jatko peruttu”).

**Myös sinun jatkamisesi ratkaisee** *(v2.14.11)*: jatka leikkuria — virallisesta sovelluksesta, toisesta Toolkitista tai tästä — kun
RTK- tai yhteysvahti pitää sitä keskeytettynä tai keskeyttäisi sen, niin vahti **väistyy** sen sijaan, että keskeyttäisi sen uudelleen. Se
valvoo taas, kun sen signaali on ollut hyvä muutaman sekunnin tai leikkuri on taas latausasemalla. Tapahtumaloki sanoo ”Vahti
väistyy” ja ”Vahti valvoo taas”.

**Mitä näet näytöllä** *(v2.14.11)*: vahdin lähettämää ja leikkurin vastaanottamaa keskeytystä ei koskaan näytetä muodossa ”Komentoa ei voitu
lähettää”, vaikka pilvi vahvistaisi sen hitaasti (esimerkiksi kun virallinen sovellus on auki samalla tilillä)
— leikkurin oma Keskeytetty-tila on vastaus. Toistuva hälytys näkyy kerran, lukumäärän kanssa (×3). Jokainen muutos
vahdin asetuksiin näkyy tapahtumalokissa vanhan ja uuden arvon kanssa.

## 📡 RTK-yhteysvahti

**Erillinen, itsenäinen** vahti, joka keskeyttää leikkuun heti kun **radioyhteys RTK-
tukiaseman ja leikkurin välillä katkeaa**.

Tämä on se vikatila, jossa leikkuri lakkaa vastaanottamasta korjauksia ja **ajautuu alueen ulkopuolelle**,
ja se on eri ongelma kuin huono satelliittipaikannus — minkä vuoksi se on eri vahti.

- Se **keskeyttää paikan päälle**, odottaa ja **jatkaa automaattisesti**, kun yhteys on vakaasti palannut.
- Se tarkoituksella **ei palaa latausasemalle automaattisesti**, koska latausasemalle palaaminen tarvitsee myös yhteyden.
- Valinnainen: *keskeytä myös silloin, kun yhteys on vain heikko*, ei vain täysin katkennut.
- **Alue- ja käytäväkohtaisesti:** LoRa-katvealueet seuraavat maastoa, ja monissa niistä leikkuri
  seuraa reittiään hyvin kameransa avulla — joten jokainen alue tai käytävä voi pitää yleisen asetuksesi (ei ohitusta, oletus) tai
  se voidaan asettaa tilaan **Vain täydellä katkolla (ohita heikko)** tai **Älä koskaan keskeytä tässä**. Tiukin voittaa siellä missä ne
  menevät päällekkäin, ja aluekohtainen asetus voi olla vain löysempi kuin yleinen asetuksesi.
- **Ohita latausaseman lähellä:** autotallissa tai ladossa oleva latausasema on pysyvä katvealue; voit käskeä
  vahdin jättämään leikkurin rauhaan tietyn etäisyyden sisällä siitä (enintään 15 m), jottei se jää jumiin siihen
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
asetus kuin virallisessa Lymow-sovelluksessa, ja Toolkit näyttää ja asettaa sen nyt (**Asetukset → Varoitukset ja virheet**),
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
kesken jäänyt leikkuu jatketaan latauksen jälkeen vain, kun **Lataa ja jatka** on kytketty päälle
(**Asetukset → Lataa ja jatka**, tallennettu leikkurille) — se lähtee ulos **sinun** ”Jatka, kun ladattu”
-tasollasi, ja kun **Älä häiritse** on päällä, vain leikkurin Aloitusajan ja Päättymisajan välillä, kuten leikkuri itsekin.
Tuon asetuksen ollessa pois leikkuu pysyy pysäköitynä, kunnes jatkat sitä itse.

**Latausasemalle palauttaminen on käsky.** Jos lähetät leikkurin kotiin Latausasemalle-painikkeella, se pysyy kotona myös
Lataa ja jatka -asetuksen ollessa päällä — versiosta v2.7.4 alkaen myös Toolkitin uudelleenkäynnistyksen tai päivityksen jälkeen, eikä
latausasemalla olevaa vikakoodia koskaan ”kuitata ja jatketa” sieltä ulos. Vain **Jatka** tai uuden leikkuun aloittaminen lähettää sen
taas ulos. Kun toinen Toolkit tai sovellus käyttää jatkuvasti samaa Lymow-tiliä, Toolkit ei käynnistä itse mitään uudelleen,
ennen kuin se loppuu (ilmoituspalkki kertoo siitä). Ennen versiota v1.46.2 Toolkit saattoi tuoda sen itse takaisin ulos, kun se oli latautunut — myös silloin,
kun olit latausasemalle laittanut sen tarkoituksella, saadaksesi sen pois sateesta.

## 📡 Heikko RTK-signaali (E#15)

Heikko RTK-signaali on **tila, ei kertaluonteinen tapahtuma**. Vian kuittaaminen signaalin ollessa yhä
heikko vain nostaa sen uudelleen, joten versiosta v1.46.2 alkaen palautuminen **odottaa, että paikannus palaa ja pysyy
paikallaan** ennen kuittaamista. Odotellessa pidätetyt yritykset **eivät vähennä uudelleenyritysrajaasi**, joten
leikkuria, joka menettää paikannuksensa puun alla muutamaksi minuutiksi, ei hylätä kolmen yrityksen jälkeen.

Versiosta v1.55.0 alkaen sen kytkin ja uudelleenyritysten määrä ovat tavallinen rivi, **Heikko RTK-signaali (E#15)**, kohdassa **RTK ja
paikannus** valikossa **Asetukset → Varoitukset ja virheet**.

## 🚫 Peruuta leikkuut, joita Toolkit ei aloittanut *(v2.8.1)*

Oletuksena pois, kohdassa Varoitukset ja virheet. Kun se on päällä, **uusi** leikkuu, jonka joku aloitti käsin virallisesta
sovelluksesta tai leikkurin omalla painikkeella tai jonka tilin toinen Toolkit aloitti, lopetetaan sekunneissa, ja **Peruutuksen jälkeen**
määrää, mitä leikkuri tekee: **Lähetä se latausasemalle** (työ hylätään, joten Lataa ja jatka ei voi lähettää sitä
takaisin ulos) tai **Jätä se siihen, mihin pysähtyi**. Toolkit saa tiedon aloituksesta Lymow'n omasta ”leikkuu aloitettu”
-viestistä, myös silloin, kun sen yhteys on katkaistu pilviliikenteen säästämiseksi.

Leikkuuta ei **koskaan** peruuteta, kun:
- tämä Toolkit aloitti sen (painikkeet, sen omat aikataulut, Laivastotila, monikarttaleikkuu, Home Assistant tämän Toolkitin kautta);
- leikkuri jatkaa latauksen jälkeen (Lataa ja jatka) tai keskeytyksestä;
- sen aloitti **virallisessa sovelluksessa tehty aikataulu** — Toolkit lukee nuo aikataulut leikkurista ja kuuntelee
  myös Lymow'n ”Aikataulutettu leikkuu aloitettu” -viestiä, lukee aikataululuettelon uudelleen ennen kuin peruuttaa mitään,
  eikä peruuta lainkaan, jos se ei pysty lukemaan sitä.

Tapahtumaloki kertoo, mitä tapahtui (”🚫 Leikkuu peruutettu — Toolkit ei aloittanut sitä” ja sen jälkeen, vahvistiko leikkuri
sen), ja ilmoitusluettelossa on oma **Leikkuu peruutettu** -rivinsä. Jätä se pois päältä, jos aloitat leikkuita käsin
virallisesta sovelluksesta tai jaat tilin toisen Toolkitin tai Home Assistant -lisäosan kanssa.

**Automaattinen palautuminen ei koskaan käynnistä leikkuria uudelleen latausasemalla** *(v2.8.1)*: vika, jonka leikkuri
ilmoittaa ollessaan latausasemalla, jätetään sinun hoidettavaksesi, vaikka akku olisi täynnä. *(v2.8.6)* **Latausta ei havaita (#51)**
lasketaan latausasemalla olemiseksi — tapahtumaloki kehottaa tarkistamaan latauskoskettimet — ja kotimatkalla sattuneen vian
jälkeen jatketaan kotimatkaa, ei koskaan takaisin leikkaamaan; kesken leikkuun sattuneen vian jälkeen leikkuuta jatketaan edelleen.

## Mitä kirjataan

Jokainen turvakeskeytys, automaattinen jatko ja uudelleenyritys menee **Tapahtumalokiin** kohdassa
**[Lisätiedot](Advanced-Data-Tab-fi)**, päivämäärän ja kellonajan, sijainnin ja sen laukaisseiden lukemien kanssa — ja jokainen
aloitus, keskeytys ja jatko kertoo, kuka sen aiheutti. Kun **Tallenna tapahtumat** on pois, vain leikkurin virhe- ja
varoituskoodit piilotetaan; kaikki muu kirjataan **aina**.

**Loki säilytetään levyllä.** Se kestää uudelleenkäynnistykset, päivitykset ja selaimen sulkemisen — joten ”mitä
Toolkit teki kello 3 yöllä?” on kysymys, johon voit oikeasti vastata seuraavana aamuna.

Kyseisen lokin **⬇️ Lataa (.txt)** on se, mikä kannattaa liittää virheilmoitukseen.

## Ehdotettu aloituskokoonpano

| Vahti | Ehdotus |
|---|---|
| **Puskuri jumissa (E#44)** -rivi | **Päällä** (oletus) — se on lähes aina väärä hälytys |
| Vikojen uudelleenkäynnistykset | Kaikki käynnistyy nyt oletuksena uudelleen — kytke **pois** ne viat, jotka katsot mieluummin itse, ja pidä globaalit **Yritykset** maltillisina (kourallinen, ei kymmeniä) |
| Terän vastus (**Pysäytä leikkuri, kun vika ilmenee kesken leikkuun** / **…kun se kohtaa vastusta**) | **Päällä** |
| RTK-tarkkuusvahti | **Päällä**, löysä yleisesti, tiukka teiden tai pudotusten lähellä olevilla alueilla |
| RTK-yhteysvahti | **Päällä**, jos leikkuri on koskaan mennyt offline-tilaan kesken leikkuun — sitten vapauta ne tietyt katvealueet, jotka olet vahvistanut Yhteyskartalla |
| **Akku vähissä (E#31)** -rivi — palaa latausasemalle | **Päällä** |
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
