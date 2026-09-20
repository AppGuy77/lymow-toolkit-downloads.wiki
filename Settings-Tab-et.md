🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Seadete vahekaart

Kõik, mida saad seadistada. Iga siinse juhtelemendi kõrval on **?** kohtspikker, mis selgitab lihtsas keeles täpselt, mida see teeb — kui väärtust saab muuta, on sellel abitekst.

> **Seaded rakenduvad kohe muutmise ajal**, nii et kaardi eelvaade uueneb lohistamise ajal. See tähendab, et
> sa ei pea otsima Salvesta nuppu — kuid see tähendab ka seda, et akna avamine ainult vaatamiseks muudaks
> midagi. Seepärast on igal seadete aknal **Tühista** nupp, mis paneb kõik täpselt tagasi
> nii, nagu leidsid, sealhulgas kaardi värvid ja kihtide lülitid. **Valmis** hoiab alles su muudatused.

Alates **v1.44.0**-st on Seaded jagatud **vasakul asuvateks jaotisteks** ühe pika kerimise asemel — klõpsa jaotist, et otse selle juurde hüpata. Telefonis muutuvad jaotised ülaservas siltide reaks. Toolkit jätab meelde, milline oli sul viimati avatud.

## 🚜 Kopeeri seaded teistele niidukitele 🧰

Kopeerib selle niiduki Toolkiti seaded **ühele teisele niidukile või kõigile korraga** — mitme masina kasutamiseks samal kaardil, nii et seadistad ühe ja kopeerid selle, selle asemel et tööd korrata.

Märgi, mis kaasa läheb:

| | |
|---|---|
| **Tsooni ja lõike seaded** | tsoonipõhised täpsuspiirid, ühenduse kaitse režiimid ja lõikeseaded (kõrgus, niitmiskiirus, tera, muster, radade vahe, perimeeter), pluss sinu üldised lõikeseaded |
| **Ohutus, kaitsed, soojuskaardi vahemikud ja värskus** | kogu Ohutuse paneel, pluss soojuskaardi vahemike piirid ja värskuse päevapiirid |
| **Koridori läbimise seaded** | takistuste režiim, koridori lõikepea kõrgus, ratta tõstmine |
| **Satelliidipildi joondus** | pildinihe, mille sa paika lohistasid |

**Vaata, mis kopeeritakse** näitab plaani enne kinnitamist. Ühelegi niidukile ei saadeta midagi — niiduk, mis pole ühendatud, võtab seaded üle järgmisel ühendumisel. Laadimisjaama, kaugühenduse linki, sisselogimist, niitmisajalugu ja kaetust ei kopeerita kunagi, samuti mitte salvestatud soojuskaarti ega niidetud värvi: need on see, mida iga masin ise mõõtis.

Tsooniseaded seotakse tsooni järgi, seega peavad niidukid olema samal kaardil.

## 🩹 Hoiatused ja vead 🧰

Suur asi ja põhjus, miks paljud Toolkiti üldse paigaldavad. See jälgib taustal niiduki olekut *ja* selle veakoode ning sekkub automaatselt — kustutab rikkeid, paneb halva GPS-i korral pausile, jätkab, kui olukord taastub. See ei muuda kunagi seda, mida niiduk *tuvastab*; see otsustab, mis edasi juhtub.

*(v1.55)* Kaks **sõltumatut** süsteemi, igaühel oma lüliti:

- **Turva-automaatpaus** — peatab niiduki, kui sõidu ajal ilmneb viga või takistus. Selle
  lüliti juhib ainult neid kahte reeglit.
- **Vigade automaatne kustutamine ja jätkamine** — kustutab vea, ootab, jätkab, kinnitab, et niiduk töötab,
  ja kordab kuni **Katsete** arv korda. **Iga viga, millest niiduk saab teatada, taaskäivitatakse, kui sa seda
  vigade loendis ei välista**; loend näitab neid kõiki, rühmitatuna masina osa järgi, kust need
  tulevad. Rida võib kanda oma katsete arvu globaalse asemel. **Välja** lülitatud viga
  ei jäeta tähelepanuta — niiduk peatub ikka ja sind hoiatatakse ikka; seda lihtsalt ei
  taaskäivitata sinu eest.

Ühe süsteemi väljalülitamine ei keela kunagi teist. Säte, mis vajab teist lülitit, on halliks
muudetud, kuni see lüliti on sees — alati samal ekraanil — ja muidu keeldub tööriistakomplekt seda
sisse lülitamast.

**Mõned vead vajavad alati sind** — tõstetud, kaldu, ohtlik langus, piiridest väljas. Need on loetletud
**Turvakriitiliste** all, lukustatuna: tööriistakomplekt ei saada niidukile mitte midagi, kuni üks neist on aktiivne.

See toimib ainult siis, kui Toolkit töötab, ja just seepärast on pidevalt töötav teenus oluline.

Siin asub ka **🛟 Tõsta lõikepea vabanemiseks** — tera kinnikiilumise, kinni jäänud niiduki või ratta libisemise korral tõstab see lõikepea, jätkab ja naaseb pärast puhast läbimist sinu kõrgusele, katsete arv on piiratud.

**🏠 Vea korral naaseb niiduk laadimisjaama** on samuti siin. See on seade **niidukis endas** — sama, mis ametlikus Lymow rakenduses — kuvatud ja seatud siin, et mõlemad rakendused oleksid alati kooskõlas. Praktikas tühistab see automaatse jätkamise: niiduk suundub koju mõne sekundi jooksul pärast viga, ammu enne automaatse jätkamise ooteaja lõppu. Lülita see välja, kui eelistad, et Toolkit paneks peatunud niiduki kohapeal uuesti käima.

👉 Täielik ülevaade, kõik valikud ja see, mida ta teadlikult ei tee:
**[Kaitsed ja automaatne taastumine](Safety-Guards-and-Auto-Recovery-et)**

## 💾 Kaardid — varunda ja taasta ✅

Varunda oma praegune kaart, **nimeta** oma varukoopiad, **taasta** salvestatud kaart ja **kopeeri kaart kahe niiduki vahel**, mis jagavad sama RTK tugijaama. **Laadi kõik oma kaardid sellesse arvutisse** salvestab need sinu brauseri Downloads kausta `.zip`-failina (ainult lauaarvuti brauserites).

👉 **[Kaardid, tsoonid ja varukoopiad](Maps-Zones-and-Backups-et)**

## 🌍 Konto ✅

Logi sisse **mis tahes piirkonnast** — USA, Euroopa, Sydney, Hongkong — ja päises on **Logi välja** nupp piirkonna või konto vahetamiseks. Kui su niidukit loendis pole, on peaaegu alati põhjuseks piirkond. Vaata **[Esimene käivitus ja sisselogimine](First-Run-and-Sign-In-et)**.

## 📶 Kaamera — signaalitasemed 🧰

*(v1.56)* See, millal otsekaamera uuesti ühendub ja millal **Automaatne** Wi-Fi ja 4G vahel
lülitub, olid seni Toolkiti sees kindlad arvud. Nüüd sead need sina ise, **niiduki kaupa**, ja need
salvestatakse Toolkitis endas — nii et iga brauser ja telefon, kust sisse logid, kasutab samu tasemeid
ja uuendus säilitab need. Vaikeväärtused on täpselt see, mida Toolkit enne nende seadistuste
olemasolu tegi, nii et midagi ei muutu enne, kui liigutad liugurit.

| Seadistus | Vaikimisi | Mida see teeb |
|---|---|---|
| **Ainult Wi-Fi — ühenda uuesti, kui Wi-Fi signaal on vähemalt** | -70 dBm | Pärast pildi kadumist režiimis ainult Wi-Fi ootab Toolkit, kuni niiduk vastab sinu võrgus kaks korda järjest selle signaali või paremaga, ja ühendub siis ise uuesti. Langeta seda (suunas -95 dBm), kui sinu niiduk töötab osas aiast nõrga signaaliga ja kaamera ei tulnud seal kunagi tagasi. |
| **Oota enne iga 4G katset 4G miinimumsignaali** | Väljas | Väljas: kadunud 4G pilti proovitakse uuesti iga 5 sekundi järel, olenemata signaalist. Sees: iga katse ootab kõigepealt, kuni niiduki 4G signaal saavutab siis ilmuva liuguri (vaikimisi -90 dBm). Niiduk, mis 4G väärtust ei teata, proovib ikkagi õigel ajal. |
| **Automaatne — lahku Wi-Fist 4G kasuks, kui** | Kadunud kaadrid, 5 sekundis | Mis paneb Automaatse Wi-Fi pildist loobuma. **Kadunud kaadrid** hindab pilti ennast: kaks järjestikust sekundit, mil tavalise sagedusega võrreldes kaob rohkem kaadreid kui liuguri arv (pilt jookseb umbes 10 kaadrit sekundis, nii et 5 on pool), lülitab 4G-le. **Wi-Fi signaal (dBm)** hindab niiduki teatatud signaali: kolm järjestikust näitu liuguri tasemel või allpool lülitavad ümber ja kaamera avamisel juba nii madal signaal läheb otse 4G-le. Alla 3 kaadri sekundis on alati põhjus ümber lülituda. |
| **Automaatne — naase Wi-Fisse, kui Wi-Fi signaal on vähemalt** | -70 dBm | Kui Automaatne on 4G-l, kontrollib see iga 8 sekundi järel; kaks järjestikust kontrolli selle signaali või paremaga toovad pildi tagasi Wi-Fisse ja lõpetavad mobiilse andmeside kasutamise. Hoitakse alati vähemalt 5 dBm lahkumistasemest kõrgemal, et Automaatne ei saaks edasi-tagasi hüpata — liigutad üht liugurit ja teine järgneb, ja Toolkit ütleb seda. |

**Praegu** näitab niiduki praegusi Wi-Fi ja 4G näite (ja Automaatse Wi-Fi pildi jooksmise ajal
selle kaadrisagedust ja kadunud kaadreid), nii et sead taseme tegelik number silme ees. **Taasta
vaikeväärtused** viib selle niiduki tagasi ülaltoodud arvudele.

dBm on signaali tugevus ja see on negatiivne: **nullile lähemal on tugevam** — -65 dBm on tugev,
-95 dBm väga nõrk. Otsekaamera ise ja valik Automaatne / Wi-Fi / 4G on
**[Kaugjuhtimise vahekaardil](Remote-Tab-et)**.

## 🌙 Öösel sõida tuledega 🧰

See on niiduki enda **Esitulede režiim** (sama seade mis Lymow rakenduses), määratud siit.
Toolkit kirjutab akna **niidukisse**, kontrollib, et niiduk selle vastu võttis, ja niiduk käitab
seda seejärel ise — olgu Toolkit lahti või mitte. *(v1.60)*

Vali **Režiim**:

- **Fikseeritud ajad** — sinu määratud Alates ja Kuni.
- **Päikeseloojangust tõusuni** — arvutatakse iga päev niiduki enda asukohast (kaardi lähtepunkt või
  viimane GPS-fikseering), sest niidukil pole valgusandurit. **Varu** lisab pimedaid minuteid
  mõlemasse otsa: aken avaneb nii mitu minutit enne päikeseloojangut ja sulgub nii mitu minutit pärast
  päikesetõusu (20–30 katab videviku ja koidu). Paneel näitab tänast arvutatud päikeseloojangut, -tõusu ja akent.

Mõlemal juhul süttivad tuled **ainult siis, kui niiduk aknas tegelikult niidab või sõidab** —
mitte kunagi ootamise, laadimise ega laadimisjaamas seismise ajal. **Laadimisjaama tagasisõit läheb
sõidu arvesse**: niiduk süütab tuled kogu koduteeks, sest just siis peab ta nägema
laadimisjaama QR-koodi, ja tuli kustub, kui ta kohale jõuab.

Niiduk hoiab oma akent UTC-ajas; Toolkit teisendab selle sinu Toolkiti **ajavööndist**
(järgmine jaotis) kirjutamise päeval ja kirjutab uuesti, kui suveaeg seda muudab. Rida
**Niidukisse salvestatud** ajakava all näitab, mida niiduk tegelikult hoiab, sinu ajas, ja
ütleb, kui kirjutamist ei kinnitatud. Ajakava väljalülitamine kustutab ainult akna, mille Toolkit
kirjutas; Lymow rakenduses määratud aken jäetakse puutumata.

Tule **käsitsi** puudutus lülitab selle kohe, kaameral või **[Ülevaate](Overview-Tab-et)** lehel.

## 🕐 Ajavöönd 🧰

**Määra see kohe alguses — see mõjutab palju rohkem, kui esmapilgul paistab.** Üks vöönd juhib iga aega, mida Toolkit sulle *näitab*, ja iga aega, mille järgi ta *tegutseb*:

- logi- ja sündmuste ajatemplid
- **[niitmiskalender](Calendar-and-Scheduling-et)** — sealhulgas see, millisele päevale iga niitmine langeb
- ajad, millal su **ajakavad** käivituvad
- ülal olev öövalgusti Alates/Kuni vahemik
- aeg, millal automaatsed **[uuendused](Updating-et)** paigaldatakse

Määra see vöönd, kus su **niiduk** asub. See ei ole alati selle telefoni või arvuti vöönd, millest sa parasjagu Toolkitit vaatad, ega ka seda käitava masina vöönd — NAS või server on väga sageli seatud UTC-le.

**Arvesta suveajaga** — jäta see **sisse** ja kell liigub aastaaegadega nii, nagu su piirkonnas kombeks, nii et 20:00 jääb 20:00-ks nii suvel kui talvel. Lülita see **välja** ja Toolkit hoiab terve aasta ühte ja sama nihet UTC suhtes: New York jääb UTC−05:00-le ka juulis. Paneel näitab, millisel nihkel see praegu on, ja hoiatab, kui fikseeritud nihe on su piirkonna kelladest tunni võrra eemale triivinud.

## 🔋 Automaatne laadimine ✅

Mine tühja aku korral laadimisjaama ja jätka seejärel niitmist, kui aku on täis. See on niiduki päris seade, seega näeb seda ka ametlik rakendus.

## 🌐 Keel 🧰

**Näita Toolkitit keeles** — üks 17-st: inglise (USA), inglise (UK), hollandi, saksa, prantsuse, hispaania, taani, soome, rootsi, tšehhi, slovaki, ungari, eesti, läti, leedu, itaalia ja portugali. Iga vahekaart, abikohtspikker, teade ja wiki lingid järgivad seda ning kuupäevad ja kellaajad kirjutatakse nii, nagu su keeles kombeks.

Valik **salvestatakse serverisse**, seega on see standardiks kogu paigaldusele — iga brauser, telefon ja Home Assistanti paneel, mis Toolkiti avab, näitab sama keelt. Saad selle valida ka sisselogimiskuval, enne kui oled sisse loginud. Muutmine laadib lehe uuesti.

Tõlkeid vaatavad üle kogukonna omanikud. Kui mõni fraas kõlab valesti, kasuta Keele paneelis **Paku parem sõnastus** — see avab eeltäidetud aruande koos kõnealuse tekstiga.

## 📏 Ühikud ✅

**Inglise süsteem või meetermõõdustik** kõige kuvatava jaoks — täpsus jardides vs meetrites, pindala, lõikekõrgus jne.

## ⚙️ Niitmise valikud ✅

Kolm päris niidukiseadet, millest igaüks näitab, **millele su niiduk on praegu seatud**, et saaksid neid ametliku rakendusega võrrelda.

| Seade | Mida see teeb |
|---|---|
| **Niida vihmaga** | Kas niiduk niidab vihma käes. Kui see on väljas ja tuvastatakse vihma, naaseb niiduk laadimisjaama ja saad teate — ning vihma ajal käivituv ajakava ei alusta niitmist. |
| **Laadimispidur** | Seisupidur laadimisjaama jaoks: **Sees** lukustab niiduki rattad laadimise ajaks, nii et see ei saa veereda ega laadimiskontaktidelt maha lükatud saada. **Väljas** jätab need vabaks. *(Enne v1.48.1-t nimega „Charging lock“.)* |
| **Laadimisjaama naasmise tee** | Koduteekond. **Otsetee** sõidab otse üle muru tagasi; **Mööda perimeetrit** läheb selle asemel mööda tsooni serva — pikem, aga püsib piiril. *(Uus v1.48.1-s.)* |

Kõik kolm salvestatakse **niidukisse**, seega kehtivad need ka ajastatud niitmistele ja ametlikust rakendusest alustatud niitmistele. Kui muudad ühte, loeb Toolkit selle niidukist tagasi ja teatab salvestamisest alles siis, kui niiduk on seda kinnitanud.

> **Parandatud v1.48.1-s:** iga selline seade, mille väärtus on „null“ — **Niida vihmaga → Väljas**, 
> **Laadimispidur** ja **Mööda perimeetrit** — jäi teel niidukini kaduma, mistõttu
> jäi kehtima see, mis tal juba oli. Nende valimine näis toimivat, kuid ei muutnud midagi. Need rakenduvad nüüd
> korralikult.

Rippmenüüd ei näita enam „Vali…“ — igaüks algab su niiduki päris seadest. Kuni niiduk pole seda teatanud, ootab juhtelement, selle asemel et näidata väärtust, mida ta pole kinnitanud.

## 📱 Telefon ja kaugjuurdepääs 🧰

Tasuta turvaline link Toolkiti poole pöördumiseks kõikjalt — **kontot pole vaja luua, ruuterit pole vaja seadistada, pordi suunamist pole vaja** — pluss **QR-kood**, et lisada see su telefoni avakuvale nagu rakendus.

Aadress on **püsiv**: see jääb samaks pärast niiduki või Toolkiti taaskäivitust ning **enne QR-koodi näitamist kontrollitakse, et see tõesti ühendub**, nii et sa ei skanni kunagi surnud linki.

👉 **[Juurdepääs eemalt ja sinu telefon](Remote-Access-and-Phone-et)** — sealhulgas mida see turvalisuse jaoks tähendab ja kuidas selle välja lülitada.

## 🌱 Värskuse piirid 🧰

Mitu päeva enne, kui tsoon muutub oranžiks, ja mitu enne, kui punaseks. Kirjeldatud lehel **[Kalender ja ajakava](Calendar-and-Scheduling-et)**.

## 🛰 RTK täpsus ja ühenduse piirid 🧰

Kui täpne peab GPS-fiks olema, enne kui tööriistakomplekt niiduki peatab, ja mida katkenud raadioside
teeb — mõlemat saab seadistada **tsooni või kanali kaupa**, mitte ainult globaalselt, lisaks igaühe jaoks
"jäta dokijaama lähedal vahele" kaugus. Need juhtelemendid asuvad kaardi **Täpsuskaardi (🛰)** ja **Ühenduskaardi (📡)**
seadetes, kus näed ja saad valida tsoone. *(v1.55)* Iga valvur töötab oma lülitiga — see
ei vaja enam Hoiatuste ja vigade pealülitit.

👉 **[RTK ja ühenduse soojuskaardid](RTK-and-Link-Heat-Maps-et)**

## 🔑 Töölaua parool

Parool, mis kaitseb veebilehte ennast — sinu Lymow kontost eraldi. See takistab kellelgi teisel sinu võrgus (või internetis, kui lubasid kaugühenduse lingi) sinu niidukit juhtimast. Vali tugev parool.

## 🔔 Uuendused ✅

Uus **v1.44.0**-s. Ütleb sulle, kui uus versioon on väljas, ning Windowsis, macOS-is ja Linuxis oskab selle sinu eest paigaldada.

| Juhtelement | Mida see teeb |
|---|---|
| **Kontrolli uuendusi** | Vaata kohe, selle asemel et oodata järgmist ajastatud kontrolli |
| **Kui sageli** | Tunnid, päevad, iganädalaselt, igakuiselt — või mitte kunagi |
| **Paigalda uuendused automaatselt** | Vaikimisi väljas. Paigaldab allpool määratud ajal |
| **Paigalda kell** | Kellaaeg automaatseks paigalduseks — vali aeg, mil niiduk on tavaliselt laadimisjaamas |
| **Tagasipööramise versioon** | Mine tagasi varasemale versioonile (ainult v1.44.0 ja uuemad) |

See **ei paigalda kunagi niiduki töötamise ajal** — kui niiduk niidab, on pausil, sõidab laadimisjaama või naaseb, ootab uuendus, kuni ta on laadimisjaamas või ootel, selle asemel et päev vahele jätta.

**Paigalda kell** kasutab ülal olevat **Ajavööndi** jaotist, mitte seda käitava masina kella — NAS või server on väga sageli seatud UTC-le. Parandatud v1.45.0-s.

**Dockeris** ja **Home Assistantis** ei saa Toolkit ennast asendada, seega on automaatse paigalduse juhtelemendid seal peidetud, selle asemel et neid tegevusetult näidata: Docker uueneb käsuga `docker compose pull` ja lisandmoodul uueneb Home Assistantis oma lehelt.

Pakutakse ainult päris väljalaskeid; testversioone ei reklaamita kunagi. Kontrollimine küsib GitHubi avalikult väljalaskelehelt, mis on uusim versioon — sinu või su niiduki kohta ei saadeta midagi ja saad selle täielikult välja lülitada.

Docker ja Home Assistant näitavad teadet, kuid neid uuendatakse omal moel — vaata **[Uuendamine](Updating-et)**.

## Ei leia mõnda seadet?

Mõned asjad asuvad seal, kus neid kasutad, mitte Seadetes:

| Mida otsid | See on siin |
|---|---|
| Lõikekõrgus, kiirus, muster, nurk, radade vahe, niitmise järjekord | **Niitmise seaded** kaardil — **[Lõikeseaded](Cutting-Settings-Explained-et)** |
| Tsoonipõhine terade kiirus, tsoonipõhised RTK piirid | Kaardikihi seaded — **[RTK soojuskaardid](RTK-and-Link-Heat-Maps-et)** |
| Niidetud värvi toon ja kustutamine | Kihtide rida kaardil — **[Ülevaade](Overview-Tab-et)** |
| Kaamera Wi-Fi/4G valik | **[Kaugjuhtimise vahekaart](Remote-Tab-et)** |
| Ajakavad | **[Kalender](Calendar-and-Scheduling-et)** |
