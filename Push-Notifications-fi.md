🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Push-ilmoitukset 🔔

Ilmoitukset puhelimesi lukitusnäytölle — **Leikkuu aloitettu**, **Alue valmis: Etupiha**, **Palaa latausasemalle latautumaan — työtä jäljellä**,
**Virhe: …** — **ilman asennettavaa sovellusta ja ilman Home Assistantia**. Ne kulkevat puhelimesi oman
selaimen kautta, mikä on ilmaista. *(v2.7.0)*

Toolkit lähettää jokaisen viestin puhelimeesi sisäänrakennettuun push-palveluun (Androidilla Googlen,
iPhonella Applen ja Firefoxilla Mozillan ylläpitämä) salattuna niin, että vain puhelimesi voi lukea sen. Välissä ei ole
tiliä kenelläkään eikä mitään meidän kolmannen osapuolen palveluamme.

## Käyttöönotto — puhelimesta

Avaa **Asetukset → Puhelinkäyttö ja ilmoitukset** *puhelimessa* ja vieritä kohtaan **Push-ilmoitukset**. Sivu tarkistaa neljä asiaa ja näyttää jokaisesta ✅:n tai
❌:n sekä sen, mitä tehdä:

1. **Suojattu osoite (https).** Selaimet sallivat pushin vain https-sivulla, joten avaa Toolkit
   sen **etälinkistä** (`mower-xxxx.lymowtk.cc`-osoite — katso **[Etäkäyttö ja puhelin](Remote-Access-and-Phone-fi)**),
   ei `http://192.168…`-kotiosoitteesta. VPN ei muuta tätä: sekin vie sinut http-osoitteeseen.
2. **Avattu aloitusnäytön kuvakkeesta.** Puhelinten on ajettava Toolkitia sen kuvakkeesta.
   - **Android:** napauta **Asenna tähän puhelimeen** — yksi napautus, ja puhelin pyytää lupaa asentaa.
   - **iPhone:** Applella ei ole asennuspainiketta. Napauta **Näytä, miten kuvake lisätään** nähdäksesi ne kaksi napautusta
     (Jaa ⬆️ → **Lisää aloitusnäyttöön**) ja avaa Toolkit sitten uudesta kuvakkeesta. Kytkin
     vapautuu itsestään.
3. **Tämä selain tukee pushia.** iPhone tarvitsee iOS 16.4:n tai uudemman.
4. **Ei Home Assistantin sisällä.** Avaa lisäosasta sen sijaan etälinkki.

Sivu näyttää vain sen, mikä sopii laitteeseen, jolla olet: puhelin näkee oman käyttöönottokorttinsa ja
puhelinluettelon; tietokone näkee **QR-koodin puhelimen käyttöönottoon**, osoitteen ja oman **Tämä tietokone**
-korttinsa.

Kun kaikki neljä ovat ✅, napauta **Ota käyttöön tässä puhelimessa**. Puhelin kysyy kerran, saako Toolkit
näyttää ilmoituksia; vastaa Salli. Se puhelin näkyy nyt kohdassa **Ilmoituksia saavat puhelimet**, ja
kanava kytkeytyy päälle.

## Mitä saat, ja mistä sen valitset

**Samat lyhyet viestit** kuin Home Assistant -kanavalla, samasta listasta: **Mitkä
ilmoitukset → Valitse…** avaa jokaisen viestin omalla päälle/pois-kytkimellään ja **Testaa**-painikkeella. Sivun **Lähetä
testi** lähettää yhden testin jokaiseen luettelon puhelimeen ja kertoo, mitä kukin vastasi.

**Ilmoitusvalikoima** *(v2.8.5)*: **Leikkuu aloitettu** (ja alueet, joita se leikkaa), **Alue valmis** (ja alueen nimi),
**yksi viesti jokaisesta latausasemalle paluusta**, kun sen lopputulos on tiedossa — *Palaa latausasemalle latautumaan — työtä jäljellä*
(lataustauko; ”ei jatka itsestään”, kun se ei lähde itse takaisin ulos), *— työ valmis*, *— työ peruutettu* tai
*— työ päättyi N %:ssa* — **Työ jatkuu**, virheet ja varoitukset, toimenpidettä vaativat tilanteet ja **Täyteen ladattu**.
**Työ valmis** vain, kun työ on todella valmis (leikkurin oma edistyminen on saavuttanut lopun); muuten
**Työ päättyi N %:ssa — jäi kesken**. Lymow'n omia viestejä samoista tapahtumista ei toisteta. **Keskeytetty**,
**Pysähtyi pihalle**, **Virhe kuitattu**, **Toolkit päivitetty** ja **Monikertaleikkuu** kytkettiin pois kerran
versiossa v2.8.5 — kytke mikä tahansa niistä takaisin päälle kohdassa **Mitkä ilmoitukset**.

## Lymow'n omat viestit *(v2.8.1)*

Viestit, jotka virallinen Lymow-sovellus saa — **leikkuu aloitettu**, **sade**, **latausviat** ja muut — saapuvat
myös tänne sitä kanavaa pitkin, joka on päällä, otsikkonaan leikkurin nimi ja Lymow'n omin sanoin. Jokaisesta tapahtumasta tulee
**yksi** ilmoitus: kun Lymow lähettää viestin jostakin, Toolkitin omaa viestiä samasta tapahtumasta ei lähetetä
lisäksi. Erillistä kytkintä ei ole — ilmoitukset ovat joko päällä tai pois.

Tätä varten Toolkit pitää leikkurisi **Ilmoitustason** asetuksessa **Kaikki** (Asetukset → Puhelinkäyttö ja
ilmoitukset → **Lymow'n omat ilmoitukset**). Se on sama asetus kuin virallisessa sovelluksessa, joten molemmat näyttävät
aina saman arvon, ja se on lukittu siellä, koska Toolkit käyttää näitä viestejä myös herätäkseen ja toimiakseen (katso
**[Lisätiedot](Advanced-Data-Tab-fi)** → Pilviliikenne). Se, mitä puhelimeesi tulee, valitaan edelleen kohdassa **Mitkä
ilmoitukset**.

## Säännöt

- **Yksi kanava kerrallaan.** Tämän kytkeminen päälle kytkee **Home Assistantin puhelinilmoitukset** pois,
  ja niiden kytkeminen päälle kytkee tämän pois. Sivu kertoo, kumpi on käytössä.
- **Jokainen luettelon puhelin saa jokaisen viestin**, kunnes painat sen kohdalla **Poista**. Ajatuksena on kaksi tai kolme
  puhelinta taloudessa.
- **Puhelin, joka tyhjentää selaintietonsa tai poistaa kuvakkeen**, putoaa luettelosta itsestään, kun
  viesti ei ensimmäisen kerran tavoita sitä, ja luettelo kertoo miksi. Kytke se uudelleen päälle siitä puhelimesta.
- **Myös tietokoneet.** PC:n Chrome, Edge tai Firefox voi vastaanottaa ne ilman asennusvaihetta: paina
  **Ota käyttöön tälle tietokoneelle** kyseisellä tietokoneella. Versiosta **v2.8.1** alkaen tietokoneen selaimille ei ole
  erillistä kytkintä. Selain, joka estää push-ilmoitukset (esimerkiksi Brave), kertoo siitä ja neuvoo, mitä muuttaa, sen
  sijaan että epäonnistuisi hiljaa.
- **Osoite puhelimille.** Etälinkki, tai **Oma https-osoitteeni**, jos ajat omaa https-palvelua Toolkitin
  edessä (käänteinen välityspalvelin oikealla varmenteella). Pelkkä http-osoite hylätään —
  puhelinkin hylkäisi sen.

## Vianmääritys

- **Painike pysyy harmaana.** Lue sen yläpuolella oleva ❌-rivi: se nimeää sen yhden asian, joka pitää korjata.
- **”Ilmoitukset on estetty tälle sivustolle selaimen asetuksissa — salli ne ja yritä uudelleen”.** Vastasit kerran Älä salli. Salli ne
  puhelimen selaimen asetuksissa Toolkitin osoitteelle ja palaa sitten takaisin.
- **Puhelin lakkasi saamasta viestejä.** Katso sen riviä: viesti, jota ei voitu toimittaa, näyttää
  syyn siinä. Jos push-palvelu hylkäsi puhelimen tilauksen (Apple ilmoittaa
  *VapidPkHashMismatch*), puhelin uusii sen itse, kun seuraavan kerran avaat Toolkitin sen
  kuvakkeesta *(v2.8.1)*. Jos rivi on poissa, puhelin pudotti tilauksensa — kytke se uudelleen päälle siitä
  puhelimesta.
- **iPhone ei näytä mitään.** Varmista, että avasit Toolkitin aloitusnäytön kuvakkeesta ja että
  kuvake lisättiin https-etälinkistä (http-kotiosoitteesta lisätty kuvake ei voi vastaanottaa
  pushia).
