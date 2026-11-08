🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt) · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · [🇵🇱 Polski](Home-Assistant-Entities-pl) · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Sinu niiduk Home Assistantis

Kaks eri asja jagavad siin nime „Home Assistant“ ja tasub teada, kumba sa soovid:

| | Mis see on |
|---|---|
| **[Rakendus (lisandmoodul)](Install-Home-Assistant-et)** | Kogu Toolkiti töölaud, mis töötab sinu Home Assistanti masinas. |
| **See leht** | Avaldab sinu niiduki **Home Assistanti** seadmena olemitega, mille põhjal saad automatiseerida. |

Need töötavad koos ja mõlemat saab kasutada ka eraldi. See leht käib teise kohta.

---

> **Home Assistanti pole?** Samad teavitused jõuavad sinu telefoni ilma rakenduse ja ilma Home Assistantita:
> **[Tõuketeavitused](Push-Notifications-et)**. Korraga üks kanal — ühe sisselülitamine lülitab teise välja.

## Mida sa saad

Seade umbes **70 olemiga**: aku, olek ja vead, RTK fikseering, täpsus, satelliidid ja korrektsiooni
vanus, WiFi või 4G koos signaalitugevusega, lõikekõrgus, terade ja sõidukiirus, seansi pindala, aeg
ja edenemine, kogusummad, kaartide loend, püsivara ja seerianumbrid.

**RTK fix** on Toolkiti otsus, mitte toorlipp: niiduki positsioneerimislipp, mida RTK-vastuvõtja enda värske näit tõstab, kui see ütleb Fikseeritud või Ujuv — sama väärtus, mida täpsusvalvur hindab (v2.2.2). Toorlipp on endiselt olemas nimega **Position quality**.

Kaks kõige kasulikumat on **Praegune tsoon** ja **Praegune koridor**. Niiduk ei teata kumbagi — Toolkit
arvutab need välja oma asukohast sinu kaardil. Kus tsoonid kattuvad, on Praegune tsoon see, mida parajasti niidetakse — tsoon, mille käimasolev niitmine valis ja pole veel lõpetanud — mitte suvaline hulknurk, kuhu niiduk juhtub jääma. **Laadimisjaama koridoris**, mis lülitub sisse, on puhas
garaažiukse käivitaja, palju parem kui pelgalt olekust oletamine.

Valiku **Luba Home Assistantil niidukit juhtida** sisselülitamine lisab niiduki olemi (alusta, paus, laadimisjaama), Laadimisjaama (töö jääb alles), Laadimisjaama ja tühista töö, Tühista töö, Kustuta viga, Enesekontroll ja tulede lüliti, nii et sinu automatiseerimised ja teavituste nupud saavad niidukit juhtida. Sisselülitamisel küsitakse, kas niiduk peaks jääma pilvega ühendatuks või ainult käskudele vastama *(v2.8.6)* — vaata **Jää kogu aeg ühendatuks** lehel **[Seaded](Settings-Tab-et)**. Kaugjuhtimisega sõitmine ei ole Home Assistanti olem: see on Toolkiti enda kaugvaade töölaual. **Tehaseseadete taastamist ei avata kunagi.**

> Alates versioonist v1.50.2 pole eraldi kaamera olemit ega kaamera lülitit — otsekaamera asub
> töölaua kaugjuhtimise kaardil (Toolkiti enda vaheleht „Kaugjuhtimine“, allpool põimituna). Kui sul oli vana
> kaamera olem, siis uuendus eemaldab selle sinu eest.

---

## Olemite nimed

Niiduki olemid on nimetatud niiduki järgi: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`,
`lawn_mower.johnny_5_mower` (tühikud muutuvad alakriipsudeks). Uued olemid saavad need nimed ise. Olemid, mis sul
juba olid, säilitavad oma vanad nimed (nagu `sensor.device_3ee0c0ecf1e4_battery`), kuni nimetad need ümber jaotises
**Seaded → Home Assistant → Olemite nimed**:

| | |
|---|---|
| **Eelvaade** | Näitab iga olemi vana ja uut nime, automatiseerimisi, skripte, stseene ja töölaudu, mida uuendataks, ning kõike, mida tuleb käsitsi muuta. Ei muuda midagi. |
| **Nimeta kohe ümber** | Salvestab varukoopia, nimetab olemid ümber (nende ajalugu liigub nendega kaasa) ja uuendab automatiseerimisi, skripte, stseene ja töölaudu, mis neid kasutavad. YAML-failides hoitavad üksused loetletakse koos täpse muudatusega, mis tuleb käsitsi teha. |
| **Laadi alla** | Salvestab need üksused **praegusel kujul** või **niiduki nimega ID-dega**, ning nende all on iga vana ja uue nime loend otsimiseks ja asendamiseks. |
| **Taasta / uuenda** | Paneb allalaaditud (või muudetud) faili tagasi Home Assistanti, olles enne varundanud selle, mille see asendab. |

Valiku **Luba Home Assistant ja automaatikad** väljalülitamine salvestab kõigepealt sama varukoopia; sisselülitamine
nimetab olemid niiduki järgi ja uuendab seda, mis neid kasutab.

## Sisselülitamine

**Seaded → Home Assistant** sisaldab kahte konteinerit, kummalgi oma lüliti. **Telefoniteavitused** on üleval ja
ei vaja midagi muud. **Home Assistant ja automatiseerimised** on selle all: üks lüliti, **Luba Home Assistant ja automaatikad**.

Home Assistant suhtleb selliste seadmetega MQTT kaudu, seega vajab ta brokerit: lisandmoodulit **Mosquitto broker**.

- **Home Assistanti lisandmoodulis:** kui Mosquitto pole veel paigaldatud, on lüliti kohal nupp **Paigalda
  Mosquitto**, mis avab lisandmooduli lehe uues aknas; lüliti jääb halliks, kuni Mosquitto töötab, ja ärkab siis
  ise ellu ilma värskendamata. Kui see on sees, võtab lisandmoodul brokeri sisselogimise Home Assistanti
  Supervisorilt ning lisab MQTT integratsiooni, ala Lawn ja töölaua ise. Ei aadressi, ei parooli, ei juurdepääsuvõtit.
  Kui Mosquitto hiljem seiskub, ütleb seadistus, et käivitaksid (või paigaldaksid) selle jaotises Seaded →
  Lisandmoodulid → Mosquitto broker — Home Assistant ei luba lisandmoodulil teisi lisandmooduleid käivitada *(v2.8.1)*.
- **Windowsis, Dockeris, Linuxis või macOS-is:** ava lüliti kohal **Home Assistanti aadress ja juurdepääsuvõti (nõutav väljaspool lisandmoodulit)**
  ja sisesta need kõigepealt (võti tuleb sinu Home Assistanti profiilist → Turvalisus → Pikaajalised
  juurdepääsuvõtmed). Lüliti seadistab seejärel kõik ise, paigaldades ja käivitades selle võtme kaudu ka
  Mosquitto, kui sinu Home Assistantil on lisandmoodulid.

**Enne sisselülitamist** otsib Toolkit kõike, mis võiks vastuollu minna, ja palub sul kinnitada: Lymow-HA
integratsioon (see ja Toolkit jagavad ühte Lymow pilveühendust ja viskavad teineteist maha), automatiseerimised,
mis juba viitavad Lymow'le, teisele brokerile suunatud MQTT integratsioon — ja varasem Toolkiti paigaldus, mille
niidukiseadmed, töölauad ja ala Lawn võetakse kohapeal uuesti kasutusse ning mille vanad brokeri sisselogimised
eemaldatakse.

**See parandab end ise.** Igal käivitusel, kui niiduk on ühendatud, kontrollib Toolkit, et Home Assistant vastab,
et broker võtab salvestatud sisselogimise vastu ja et niiduki olemid on olemas, ning käivitab seadistuse ise
uuesti, kui midagi on paigast ära. Ainus asi, mida ta parandada ei saa, on võti, mille Home Assistant tagasi
lükkab: paneel ütleb seda ja küsib uut. Sa ei pea kunagi andmeid kustutama ega otsast alustama.

## Töölaud, mille see ehitab

Üks töölaud niiduki kohta, nimetatud niiduki järgi: ülevaaterida aku, oleku ja vigadega ning selle all Toolkiti
enda **kaugvaade** — otsekaamera ja juhtkang — manustatuna Toolkitist. Ei midagi muud: kaugjuhtimisega sõitmine
ei käi läbi Home Assistanti olemite ning sõidunuppe, kaarti „Kus ta on“ ja kaarti „Juhtnupud“ ei ole. Iga olem on
endiselt niiduki seadmelehel ja Ülevaates sinu automatiseerimiste jaoks.

Windowsis, Dockeris, Linuxis ja macOS-is on töölaud Home Assistanti külgribal robotiikooniga. Lisandmoodulis on
külgriba kirje Toolkit ise, seega jõuab töölauale Ülevaate kaudu või selle aadressilt.

## Telefoniteavitused

**Seaded → Home Assistant → Telefoniteavitused** — oma konteiner oma lülitiga (v1.60.2). See **ei** vaja valikut
Luba Home Assistant ja automaatikad, brokerit ega mingit seadistamist: tõuketeavitused lähevad Home Assistanti enda kaudu
igasse telefoni, kus on Home Assistant Companion rakendus. Lisandmoodulis pole üldse midagi seadistada; Windowsis,
Dockeris või Linuxis kasutab see Home Assistanti aadressi ja juurdepääsuvõtit allolevast konteinerist Home Assistant ja
automaatikad.

Sõnumid on meelega lühikesed — telefon näitab pealkirjana niiduki nime, sisu ütleb, mida ta teeb:

| Niitmine | Laadimisjaam ja laadimine | Probleemid | Toolkiti tegevused |
|---|---|---|---|
| Niitmine alustatud: Esiaed, Tagaaed | Naaseb laadimiseks laadimisjaama — töö pooleli | Viga: teramootor kinni | Ajakava Argipäevad ebaõnnestus: … |
| Töö jätkub: Tagaaed | Naaseb laadimiseks laadimisjaama — töö valmis | HÄDASEISKAMINE | Ajakava Argipäevad jäeti vahele: … |
| Tsoon valmis: Tagaaed | Täis laetud | Viga kustutatud | Toolkit uuendatud versioonile 1.60.2 |
| Töö valmis: 3 tsooni, 412 m², 58 min (41%) | Seisab aias | Kinni tsoonis Tagaaed | Toolkiti uuendus ebaõnnestus |
| Töö tühistatud / Töö lõppes 41% juures — lõpetamata | | Üles tõstetud | Vajab sind: automaatne jätkamine loobus |
| Pausil tsoonis Tagaaed / Pausil: RTK nõrk | | Võrguühenduseta / Taas võrgus | PAUS KINNITAMATA, niidab endiselt |
| | | Geopiirde lukk | Ohutuskaitse RTK täpsus tõrkus |
| | | Laadimishäire | Turvaseiskamine: … |
| | | Niiduki sõnum nr 15 | Läbimine 1/2 valmis / Mitmekordne niitmine peatus: … |
| | | | Logi Lymow'sse uuesti sisse |
| | | | Niitmine tühistatud: seda ei alustanud Toolkit |

Põhjus ja tagajärg on üks tõuketeavitus: kui Toolkit paneb niiduki pausile RTK täpsuse või kadunud tugijaama
ühenduse pärast, kannab rida Pausil põhjust ja niiduki enda Pausil hetk hiljem ei kordu; Toolkiti tehtud
jätkamine sõidab kaasa reas Töö jätkub („Töö jätkub: Tagaaed, RTK tagasi“). **Töö jätkub** nimetab töö esimese
tsooni, mida niiduk pole veel lõpetanud — sinna ta suundubki, isegi kui ta stardib laadimisjaamast. **Iga sõit
laadimisjaama on üks tõuketeavitus** *(v2.8.5)*, mis saadetakse, kui selle tulemus on teada: „Naaseb laadimiseks
laadimisjaama — töö pooleli“ (või „töö pooleli, ei jätka ise“, kui Laadimine ja jätkamine on väljas, pluss „(vihm)“
vihma tõttu naasmisel), „— töö valmis“, „— töö tühistatud“ või „— töö lõppes 41% juures“. Laadimispaus on see
tõuketeavitus ja seejärel „Töö jätkub“; Täis laetud selle puhul ei saadeta. Vea tõttu kojusõidust räägib vea enda
tõuketeavitus. Laadimisjaama sõit, Laadimisjaamas, Vihm ja tühja aku tõttu laadimisjaama sõit käivitavad endiselt
Home Assistanti sündmuse, kuid telefoni neid ei saadeta. „Viga“ ootab kümme sekundit rikke nime.

**Igal teavitusel on oma lüliti.** **Vali teavitused…** avab täisloendi 31 sõnumist — iga sõnumi kohta üks rida,
igaühel sisse/välja lüliti, täpne tekst, mida telefon näitab, ja nupp **Testi**, mis saadab selle ühe sõnumi kohe
sinu telefonidesse. Rühma kaupa Kõik sisse / Kõik välja, Vaikeväärtused ja otsingukast; nupu kõrval olev loendur
näitab, mitu on sees. See on üks loend kogu konto kohta, salvestatud Toolkitisse, nii et kõik brauserid näevad
sama. Sõnum saadetakse ainult siis, kui Tõuketeavitused Home Assistanti rakendusse on sees, selle rühm on sees ja tema enda lüliti on sees;
sündmuse olem käivitub endiselt iga sündmuse peale. Sõnumid ja nende nupud saabuvad Seadetes valitud keeles.
Nupud **Paus, Jätka, Laadimisjaama, Peata ja laadimisjaama, Tühista töö ja Kustuta viga** on teavitusel ja kasutavad sama käsuteed nagu
töölaua nupud, seega vajavad valikut **Luba Home Assistantil niidukit juhtida**. Iga sündmus käivitab lisaks
niiduki kohta Home Assistanti **sündmuse olemi** sinu enda automatiseerimiste ja kõlariteadaannete jaoks.

Teavitused ei sõltu sündmuste logist: need saadetakse ka siis, kui „Salvesta sündmused“ on väljas.

---

## Väljalülitamine

Lülita **Luba Home Assistant ja automaatikad** välja. Avaldamine peatub ja loend laseb sul valida, mida
eemaldada: niidukiseadmed ja nende olemid ning töölauad ja ala Lawn (mõlemad vaikimisi märgitud). MQTT
integratsiooni, selle sisselogimist ja Mosquitto brokerit pakutakse ainult siis, kui miski muu Home Assistantis
MQTT-d ei kasuta, ja need on vaikimisi märkimata — kellegi teise Zigbee sild või andurid ei lähe kunagi koos
Toolkitiga. Lisandmoodulis eemaldad Mosquitto enda jaotises Seaded → Lisandmoodulid: Home Assistant ei luba
lisandmoodulil teisi lisandmooduleid eemaldada, seega ütleb loend seda *(v2.8.1)*. Sinu seaded ja võti säilivad,
nii et uuesti sisselülitamine on üks klõps. Väljas jääb väljas, ka lisandmoodulis.

## Probleeme?

**„Home Assistant already has an MQTT integration…“** — Home Assistant lubab ainult ühte MQTT
integratsiooni ja ükski sinu niiduki olemitest ei jõudnud kohale läbi selle, mis tal on, seega osutab
see teisele brokerile. Eemalda see menüüst **Settings → Devices & Services → MQTT**, seejärel lülita **Luba Home Assistant ja automaatikad** välja ja uuesti sisse, eemaldamise linnukesed maha võetud.
Kui just lülitasid voo sisse, oota esmalt paar sekundit ja proovi uuesti.

**Home Assistantis ei ilmu midagi** — kontrolli, et **Luba Home Assistant ja automaatikad** oleks sees ja paneel
ütleks **Sees.** koos olemite arvuga. Brokeri aadress, kasutajanimi ja parool on tavalised süüdlased.

**Nupud ja lülitid on puudu** — **Luba Home Assistantil niidukit juhtida** on väljas. Väljas olekus ei
avaldata neid üldse, seega pole Home Assistantis midagi leida.

**„Home Assistant rejected the token“** — võtmed saab tühistada ja need ei püsi mõne taastamise järel.
Loo uus ja kleebi see uuesti.

**„See Toolkit ei avalda: broker ei kinnitanud ühendust.“** — tavaliselt on brokeri sisselogimine Home Assistantis
kustutatud. Lülita **Luba Home Assistant ja automaatikad** välja ja uuesti sisse, eemaldamise linnukesed maha võetud: see märkab, et sisselogimine enam
ei tööta, loob uue ja ühendub uuesti. Sinu enda brokerit ei puudutata kunagi.

Rohkem leiad lehelt **[Tõrkeotsing](Troubleshooting-et)**.
