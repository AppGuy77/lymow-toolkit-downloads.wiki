🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt)

# Push-ilmoitukset 🔔

Ilmoitukset puhelimesi lukitusnäytölle — **Työ alkoi**, **Etupiha valmis**, **Latausasemassa, latautuu**,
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
2. **Asennettu aloitusnäytölle.** Puhelinten on ajettava Toolkitia sen kuvakkeesta.
   - **Android:** napauta **Asenna tähän puhelimeen** — yksi napautus, ja puhelin pyytää lupaa asentaa.
   - **iPhone:** Applella ei ole asennuspainiketta. Napauta **Näytä, miten kuvake lisätään** nähdäksesi ne kaksi napautusta
     (Jaa ⬆️ → **Lisää aloitusnäyttöön**) ja avaa Toolkit sitten uudesta kuvakkeesta. Kytkin
     vapautuu itsestään.
3. **Selain, joka tukee pushia.** iPhone tarvitsee iOS 16.4:n tai uudemman.
4. **Ei Home Assistantin sisällä.** Avaa lisäosasta sen sijaan etälinkki.

Sivu näyttää vain sen, mikä sopii laitteeseen, jolla olet: puhelin näkee oman käyttöönottokorttinsa ja
puhelinluettelon; tietokone näkee **QR-koodin puhelimen käyttöönottoon**, osoitteen, tietokoneen kytkimen ja —
vain kun tietokoneen selaimet on sallittu — oman **Tämä tietokone** -korttinsa.

Kun kaikki neljä ovat ✅, napauta **Ota käyttöön tässä puhelimessa**. Puhelin kysyy kerran, saako Toolkit
näyttää ilmoituksia; vastaa Salli. Se puhelin näkyy nyt kohdassa **Ilmoituksia saavat puhelimet**, ja
kanava kytkeytyy päälle.

## Mitä saat, ja mistä sen valitset

**Samat 31 lyhyttä viestiä** kuin Home Assistant -kanavalla, samasta listasta: **Mitkä
ilmoitukset → Valitse…** avaa jokaisen viestin omalla päälle/pois-kytkimellään ja **Testaa**-painikkeella. Sivun **Lähetä
testi** lähettää yhden testin jokaiseen luettelon puhelimeen ja kertoo, mitä kukin vastasi.

## Säännöt

- **Yksi kanava kerrallaan.** Tämän kytkeminen päälle kytkee **Home Assistantin puhelinilmoitukset** pois,
  ja niiden kytkeminen päälle kytkee tämän pois. Sivu kertoo, kumpi on käytössä.
- **Jokainen luettelon puhelin saa jokaisen viestin**, kunnes painat sen kohdalla **Poista**. Ajatuksena on kaksi tai kolme
  puhelinta taloudessa.
- **Puhelin, joka tyhjentää selaintietonsa tai poistaa kuvakkeen**, putoaa luettelosta itsestään, kun
  viesti ei ensimmäisen kerran tavoita sitä, ja luettelo kertoo miksi. Kytke se uudelleen päälle siitä puhelimesta.
- **Salli tietokoneen selaimet** antaa myös PC:n Chromen, Edgen tai Firefoxin vastaanottaa ne ilman asennusvaihetta. Oletuksena pois; luettelossa jo olevat PC:t ohitetaan, kun se on pois päältä. Versiosta **v2.7.1** alkaen kytkin tulee voimaan heti, kun kytket sen päälle — kytke se päälle ja paina sitten **Ota käyttöön tälle tietokoneelle** — ja selain, joka estää push-ilmoitukset (esimerkiksi Brave), kertoo siitä ja neuvoo, mitä muuttaa, sen sijaan että epäonnistuisi hiljaa.
- **Osoite puhelimille.** Etälinkki, tai **Oma https-osoitteeni**, jos ajat omaa https-palvelua Toolkitin
  edessä (käänteinen välityspalvelin oikealla varmenteella). Pelkkä http-osoite hylätään —
  puhelinkin hylkäisi sen.

## Vianmääritys

- **Painike pysyy harmaana.** Lue sen yläpuolella oleva ❌-rivi: se nimeää sen yhden asian, joka pitää korjata.
- **”Ilmoitukset on estetty tälle sivustolle”.** Vastasit kerran Älä salli. Salli ne
  puhelimen selaimen asetuksissa Toolkitin osoitteelle ja palaa sitten takaisin.
- **Puhelin lakkasi saamasta viestejä.** Katso sen riviä: viesti, jota ei voitu toimittaa, näyttää
  syyn siinä. Jos rivi on poissa, puhelin pudotti tilauksensa — kytke se uudelleen päälle siitä
  puhelimesta.
- **iPhone ei näytä mitään.** Varmista, että avasit Toolkitin aloitusnäytön kuvakkeesta ja että
  kuvake lisättiin https-etälinkistä (http-kotiosoitteesta lisätty kuvake ei voi vastaanottaa
  pushia).
