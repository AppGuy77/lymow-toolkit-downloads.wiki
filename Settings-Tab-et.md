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
| **Ohutus, kaitsed, soojuskaardi vahemikud ja värskus** | kogu paneel „Hoiatused ja vead“ (kaasa arvatud niitmiste tühistamine, mida Toolkit ei alustanud), pluss soojuskaardi vahemike piirid ja värskuse päevapiirid — hall, kui **Samad seaded kõigile niidukitele** on sees, sest kõigil niidukitel on juba samad seaded |
| **Koridori läbimise seaded** | takistuste režiim, koridori lõikepea kõrgus, ratta tõstmine |
| **Satelliidipildi joondus** | pildinihe, mille sa paika lohistasid |

**Vaata, mis kopeeritakse** näitab plaani enne kinnitamist. Ühelegi niidukile ei saadeta midagi — niiduk, mis pole ühendatud, võtab seaded üle järgmisel ühendumisel. Laadimisjaama, kaugühenduse linki, sisselogimist, niitmisajalugu ja kaetust ei kopeerita kunagi, samuti mitte salvestatud soojuskaarti ega niidetud värvi: need on see, mida iga masin ise mõõtis.

Tsooniseaded seotakse tsooni järgi, seega peavad niidukid olema samal kaardil.

## 🩹 Hoiatused ja vead 🧰

Suur asi ja põhjus, miks paljud Toolkiti üldse paigaldavad. See jälgib taustal niiduki olekut *ja* selle veakoode ning sekkub automaatselt — kustutab rikkeid, paneb halva GPS-i korral pausile, jätkab, kui olukord taastub. See ei muuda kunagi seda, mida niiduk *tuvastab*; see otsustab, mis edasi juhtub.

*(v1.46)* **Igal rikkel on oma lüliti ja oma taaskäivituskatsete arv**, rühmitatuna masina selle osa järgi, kust rike pärineb. Ava kategooria, et näha, mida iga rike tähendab, ja vali, mida Toolkit selle puhul teeb. **Välja** lülitatud riket ei eirata — niiduk peatub ikka ja sind teavitatakse ikka; lihtsalt seda ei taaskäivitata sinu eest.

**Mõned rikked vajavad alati sind** — üles tõstetud, kaldu, ohtlik langus, piiridest väljas. Toolkit ei saada niidukile midagi, kuni selline rike on aktiivne.

See toimib ainult siis, kui Toolkit töötab, ja just seepärast on pidevalt töötav teenus oluline.

Siin asub ka **🛟 Tõsta lõikepea vabanemiseks** — tera kinnikiilumise, kinni jäänud niiduki või ratta libisemise korral tõstab see lõikepea, jätkab ja naaseb pärast puhast läbimist sinu kõrgusele, katsete arv on piiratud.

**🏠 Vea korral naaseb niiduk laadimisjaama** on samuti siin. See on seade **niidukis endas** — sama, mis ametlikus Lymow rakenduses — kuvatud ja seatud siin, et mõlemad rakendused oleksid alati kooskõlas. Praktikas tühistab see automaatse jätkamise: niiduk suundub koju mõne sekundi jooksul pärast viga, ammu enne automaatse jätkamise ooteaja lõppu. Lülita see välja, kui eelistad, et Toolkit paneks peatunud niiduki kohapeal uuesti käima.

**🚫 Tühista niitmised, mida Toolkit ei alustanud** *(v2.8.1, vaikimisi väljas)* lõpetab mõne sekundi jooksul uue niitmise,
mille keegi alustas käsitsi ametlikust rakendusest või niiduki nupust või mille alustas mõni teine Toolkit, ja **Pärast tühistamist**
saadab niiduki laadimisjaama või jätab selle sinna, kus see peatus. Niitmist, mille alustas see Toolkit, jätkamist pärast laadimist
ja niitmist, mille alustas ametlikus rakenduses loodud ajakava, ei tühistata kunagi.

**⚙️ Samad seaded kõigile niidukitele** *(v2.8.1)* asub selle paneeli ülaosas, kui sinu kontol on rohkem kui üks
niiduk. **Sees:** üks ühine jaotise „Hoiatused ja vead“ seadistus kõigile niidukitele — rikete käsitlemine, automaatne jätkamine,
lõikepea tõstmine vabanemiseks, niitmiste tühistamine, mida Toolkit ei alustanud, niiduki enda „vea korral naase laadimisjaama“,
RTK ja ühenduse kaitsed ning soojuskaardid (Kaardi vaheleht ⚙️), RTK logi ja laadimislogi, „Salvesta sündmused“ ja värskuse
päevapiirid — kaasa arvatud hiljem lisatud niiduk. Sisselülitamisel küsitakse enne kinnitust ja iga niiduk võtab üle ekraanil
oleva niiduki seaded. **Väljas:** igal niidukil on oma seaded; niidukid on näidatud loendina — puuduta neid, mida muudad, ja
**Salvesta** rakendab näidatud seaded igaühele neist (paneel ütleb, kui valitud niidukid on seatud erinevalt). Iga salvestus
nimetab niidukid, mille jaoks see tehti, ja iga niiduki sündmuste logi talletab selle. Need on selle Toolkiti seaded: teine
paigaldus (Home Assistanti lisandmoodul, teine arvuti) hoiab oma seadeid.

👉 Täielik ülevaade, kõik valikud ja see, mida ta teadlikult ei tee:
**[Kaitsed ja automaatne taastumine](Safety-Guards-and-Auto-Recovery-et)**

## 💾 Kaardid — varunda ja taasta ✅

Varunda oma praegune kaart, **nimeta** oma varukoopiad, **taasta** salvestatud kaart ja **kopeeri kaart
kahe niiduki vahel**, mis jagavad sama RTK tugijaama. Varukoopiad on pilve taastepunktid, seega saad
need taastada samale niidukile või mõnele teisele, mis sulle kuulub.

👉 **[Kaardid, tsoonid ja varukoopiad](Maps-Zones-and-Backups-et)**

## 💾 Seaded — varunda ja taasta 🧰 *(v2.14.0)*

Vii Toolkit teise arvutisse või platvormile (Windows, Mac, Linux, Docker või Home Assistanti lisandmoodul) ilma
seda uuesti seadistamata.

- **Laadi seaded alla** salvestab ühte faili kõik sinu tehtud seaded — eelistused, „Hoiatused ja vead“, ajakavad,
  tsoonipõhised lõikeseaded, niitmisnurga nihe, koridori seaded, asukohad, RTK tugijaamade nimed, satelliidipildi
  joondus ja sinu Home Assistanti valikud — ning selle, mida kaart näitab: niidetud ala värvingu, värskuse ajaloo ning
  RTK ja ühenduse soojuskaardid. Sinu sisselogimist, paroole ja võtmeid selles kunagi pole.
- Uues Toolkitis **logi sisse samal viisil nagu varem** (e-post, Google või Apple — sinu kaugaadress järgneb
  sinu kontole), seejärel vali **Taasta failist**. Toolkit näitab, mida fail muudab ja kas selle niidukid on sellel
  kontol, jätab alles koopia sinu praegustest seadetest, kirjutab faili seaded ja kontrollib pärast iga väärtust.
- **Seaded enne taastamist** laadib selle koopia alla, nii et taastamise saab tagasi võtta, kui taastad selle koopia.
- Taastamine ootab, kui mõni niiduk parajasti niidab või kui käib mitme läbimise või mitme kaardi niitmine.
- Lülita vana Toolkit enne välja: kaks Toolkiti ühel kontol võistlevad kaugaadressi pärast.

## 🛰 Multiple RTK 🧰 *(v2.7.1)*

Kinnistule, kus on **rohkem kui üks RTK tugijaam**. Anna igale tugijaamale nimi ja määra iga salvestatud
kaart tugijaamale, mille peal see kaardistati, nii et kaardi taastamisel seotakse õige tugijaam enne, kui
niiduk niitma hakkab, ning selle asukoht ja soojuskaardid langevad kokku — alati ainult siis, kui niiduk on oma laadimisjaamas *(v2.8.0)*. Iga tugijaam saab
ka oma satelliidipildi joonduse: vajuta igal tugijaamal **Joonda satelliidipilt** üks kord iga satelliidipildi pakkuja kohta
*(v2.8.0)*. Ühe tugijaamaga kinnistu ei vaja seda kunagi.

👉 **[RTK ja ühenduse soojuskaardid](RTK-and-Link-Heat-Maps-et)**

## 📷 Kaamera — signaalitasemed 🧰

Kui otsekaamera pildi kaotab, ühendab see ise uuesti, ja Auto lülitub ise WiFi ja 4G vahel. Mõlemat juhtivad tasemed seate siin, **niiduki kaupa**, ja need salvestatakse Toolkitis endas, nii et iga brauser ja seade, millest sisse logite, kasutab samu tasemeid ja uuendus säilitab need. Vaikeväärtused on täpselt see, mida Toolkit tegi enne neid liugureid.

- **Ainult WiFi — ühenda uuesti, kui WiFi-signaal on vähemalt** (vaikimisi -70 dBm). Langetage seda -95 dBm poole, kui teie niiduk töötab osas aiast nõrga signaaliga ja kaamera ei tulnud seal kunagi ise tagasi.
- **Oota enne iga 4G-katset 4G miinimumsignaali** (vaikimisi väljas: kadunud 4G-pilti proovitakse uuesti iga 5 sekundi järel). Lülitage sisse, et iga katse ootaks ilmuva liuguri 4G-taset.
- **Auto — lahku WiFist 4G-le selle alusel**: **Kaotatud kaadrid** (vaikimisi, 5 sekundis pildi tavakiiruse suhtes) või **WiFi-signaal (dBm)**. Mõlemal valikul on oma liugur. Pilt alla 3 kaadri sekundis on alati põhjus lülituda.
- **Auto — tagasi WiFisse, kui WiFi-signaal on vähemalt** (vaikimisi -70 dBm). See jääb alati vähemalt 5 dBm lahkumistasemest kõrgemale, et Auto ei saaks edasi-tagasi hüpata; Toolkit ütleb, kui ta ühte neist vahe hoidmiseks liigutab.

Liugurite kohal olev reaalajas rida näitab niiduki praegust WiFi- ja 4G-signaali ning Auto WiFi-pildi töötamise ajal selle kaadrisagedust ja kaotatud kaadreid, nii et valite taseme tegeliku numbriga silme ees. **Taasta vaikeväärtused** viib ühe niiduki tagasi 2.1.5-eelsele käitumisele. dBm on signaali tugevus: lähemal nullile on tugevam, -65 dBm tugev, -95 dBm väga nõrk.

## 🌍 Konto ✅

Logi sisse **mis tahes piirkonnast** — USA, Euroopa, Sydney, Hongkong, Singapur — ja päises on nupp **Logi välja**:
**Logi sellest seadmest välja** piirkonna või konto vahetamiseks või **Logi kõigist seadmetest välja**
*(v2.8.0)*, et lõpetada korraga kõik seansid sinu Lymow kontol — ametlik rakendus igas telefonis, iga
Toolkit ja Home Assistanti lisandmoodul. Seejärel peab igaüks sinu parooliga uuesti sisse logima. Kui su niidukit loendis pole, on
peaaegu alati põhjuseks piirkond. Vaata **[Esimene käivitus ja sisselogimine](First-Run-and-Sign-In-et)**.

## 💡 Tuled 🧰

Jaotis **Tuled** (enne v2.7.2-t nimega *Öötuled*) juhib niidukil kaht eraldi tuld:
**esituld**, millega ta öösel sõidab, ja punaseid ja rohelisi **märgutule LED-e** tema kerel.

### 🌙 Öösel sõida tuledega

See on niiduki enda **Esitulede režiim** (sama seade mis Lymow rakenduses), määratud siit.
Toolkit kirjutab akna **niidukisse**, kontrollib, et niiduk selle vastu võttis, ja niiduk käitab
seda seejärel ise — olgu Toolkit lahti või mitte. *(v2.7)*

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

Märkige **Kaasa märgutule LED-id**, et kere LED-id (allpool) süttiksid neilsamadel öövalgusti
tundidel, kui niiduk töötab — seda teeb Toolkit, seega peab see töötama.

Esitule **käsitsi** puudutus lülitab selle kohe, kaameral või **[Ülevaate](Overview-Tab-et)** lehel.

### 💡 Märgutule LED-id *(v2.7.3)*

Niiduki punased ja rohelised **kere oleku-LED-id** — see, mida Lymow rakendus nimetab
**Vehicle LED**-iks. Lüliti lülitab need **sisse või välja** ja näitab alati olekut, mille niiduk
ise teatab, nii et siinne muudatus kajastub ka ametlikus rakenduses. Väljas hoiab need pimedas;
sees süütab need. Kasutage jaotise *Öösel sõida tuledega* (ülal) all valikut **Kaasa märgutule
LED-id**, kui soovite, et need põleksid ainult teie öövalgusti tundidel. **Fleet Mode** korral
valige niiduk jaotise valijast — iga niiduki LED-id on tema enda omad.

## 🕐 Ajavöönd 🧰

**Määra see kohe alguses — see mõjutab palju rohkem, kui esmapilgul paistab.** Üks vöönd juhib iga aega, mida Toolkit sulle *näitab*, ja iga aega, mille järgi ta *tegutseb*:

- logi- ja sündmuste ajatemplid
- **[niitmiskalender](Calendar-and-Scheduling-et)** — sealhulgas see, millisele päevale iga niitmine langeb
- ajad, millal su **ajakavad** käivituvad
- ülal olev öövalgusti Alates/Kuni vahemik
- aeg, millal automaatsed **[uuendused](Updating-et)** paigaldatakse

Määra see vöönd, kus su **niiduk** asub. See ei ole alati selle telefoni või arvuti vöönd, millest sa parasjagu Toolkitit vaatad, ega ka seda käitava masina vöönd — NAS või server on väga sageli seatud UTC-le.

### Niidukite kellad *(v2.14.9)* ✅

Vööndivalija all loetleb **Niidukite kellad** iga ühendatud niiduki koos selle püsivara ja ajavööndiga, mida ta hoiab
oma ajakavade, öövalgusti ja „Laadimine ja jätkamine“ tundide jaoks. See on **üks seade, mis on ühine ametliku Lymow rakendusega**:
vali siin vöönd (või anna niiduki asukohale oma vöönd) ja Toolkit kirjutab selle niidukisse, nii et rakendus näitab
seda; määra vöönd rakenduses ja see on niidukis, nii et Toolkit näitab ja kasutab seda. **Määra kohe** kirjutab siin valitud vööndi
kohe. Niiduki püsivara **v2.1.51.2 ja uuem** hoiab vööndit nime järgi ja arvestab suveajaga ise;
vanem püsivara hoiab kindlat nihet UTC suhtes, mida Toolkit parandab igal suveaja vahetumisel. Ametlikus rakenduses tehtud ajakavad
kuvatakse [Kalendris](Calendar-and-Scheduling-et) ajal, mil niiduk need tegelikult käivitab.

**Arvesta suveajaga** — jäta see **sisse** ja kell liigub aastaaegadega nii, nagu su piirkonnas kombeks, nii et 20:00 jääb 20:00-ks nii suvel kui talvel. Lülita see **välja** ja Toolkit hoiab terve aasta ühte ja sama nihet UTC suhtes: New York jääb UTC−05:00-le ka juulis. Paneel näitab, millisel nihkel see praegu on, ja hoiatab, kui fikseeritud nihe on su piirkonna kelladest tunni võrra eemale triivinud.

## 🔋 Laadimine ja jätkamine ✅

Kaks lülitit, mõlemad päris niidukiseaded — ametlik rakendus näeb samuti iga muudatust. Niiduk rakendab Mitte segada
tunde olenemata sellest, kas Automaatne laadimine ja jätkamine on sees või väljas (ametlik rakendus teeb sama), seega on kumbki lüliti sõltumatu
*(v2.12.1)*.

- **Automaatne laadimine ja jätkamine** (lüliti) — ametliku rakenduse lüliti Laadimine ja jätkamine. Sees: niiduk sõidab sinu
  naasmistasemel laadimisjaama laadima ja läheb tagasi välja niitmist lõpetama, kui jõuab sinu jätkamistasemeni, Mitte segada tundide sees.
  Väljas: ta niidab, kuni aku on tühjenemas, ja jääb laadimisjaama, ning ka Toolkit ei saada teda kunagi tagasi välja.
- **Mitte segada** (lüliti) — ametliku rakenduse Mitte segada. Sees: niitmised võivad alata ainult vahemikus **Algusaeg** kuni
  **Lõpuaeg** (sinu kohalikus ajas; rakendus näitab samu tunde vastupidi) — väljaspool neid ei alustata ühtegi niitmist,
  ei Toolkitist, selle ajakavadest ega ametlikust rakendusest, ja niiduk läheb pärast laadimist tagasi välja ainult nende sees. Tunnid
  võivad ületada keskööd (06:00 kuni 23:00 jätab vaikseks 23:00–06:00). Väljas: niitmised võivad alata igal kellaajal — Toolkit
  kirjutab niidukile sama Algusaja ja Lõpuaja, mille ametlik rakendus kirjutab, kui Mitte segada on väljas.
- **Naase laadimisjaama tasemel** / **Jätka, kui laetud kuni** — 5–95% 5% sammuga; jätkamistase on alati naasmistasemest kõrgem.
- **Tunnid** *(v2.12.0)* — **Fikseeritud ajad** = algusaeg ja lõpuaeg, nagu sina need määrasid. **Päike ja kaste (automaatne)** =
  Toolkit arvutab tunnid iga päev niiduki asukohast ja kirjutab need niidukisse, nii et need kehtivad ka suletud
  Toolkitiga. **Alusta niitmist**: sinu määratud **Minutid pärast päikesetõusu** või **Kui kaste on kuivanud**
  ilmaprognoosi järgi. **Lõpeta niitmine**: **Päikeseloojangul** (miinus **Minutid enne päikeseloojangut**) või **Kui kaste tekib**
  prognoosi järgi — kuival õhtul võib see olla tükk aega pärast pimeduse saabumist. Prognoosi valik küsib kõigepealt sinu
  nõusolekut jagada oma niiduki **piirkonda** (asukoht ümardatuna umbes 11 km täpsusele, mitte kunagi täpne koht) tasuta
  ilmateenusega Open-Meteo; prognoosi küsitakse alles pärast sinu nõusolekut, iga 3 tunni järel ja iga päev, ning
  **Lõpeta jagamine** lõpetab selle. Kui prognoosi sel päeval ei saada, käivad tunnid päikesetõusu + sinu minutite ja
  päikeseloojangu järgi ning olekurida ütleb seda. Olekurida näitab tänaseid tunde, päikesetõusu ja -loojangut, millal kaste
  kuivab ja tekib, ning kas niiduk need kinnitas.

Paneel näitab seda, mida niiduk ise teatab. **Salvesta** ootab, kuni niiduk on oma praegusest seadest teatanud,
saadab kogu seade ja ütleb seejärel, kas niiduk selle kinnitas. Toolkit peab kinni samadest kellaaegadest, kui ta
saadab niiduki pärast laadimist tagasi välja. Kui ajad paistavad Lymow rakenduses kunagi hallina, määra need veel kord.

## 🌐 Keel 🧰

**Näita Toolkitit keeles** — üks 17-st: inglise (USA), inglise (UK), hollandi, saksa, prantsuse, hispaania, taani, soome, rootsi, tšehhi, slovaki, ungari, eesti, läti, leedu, itaalia ja portugali. Iga vahekaart, abikohtspikker, teade ja wiki lingid järgivad seda ning kuupäevad ja kellaajad kirjutatakse nii, nagu su keeles kombeks.

Valik **salvestatakse serverisse**, seega on see standardiks kogu paigaldusele — iga brauser, telefon ja Home Assistanti paneel, mis Toolkiti avab, näitab sama keelt. Saad selle valida ka sisselogimiskuval, enne kui oled sisse loginud. Muutmine laadib lehe uuesti.

Tõlkeid vaatavad üle kogukonna omanikud. Kui mõni fraas kõlab valesti, kasuta Keele paneelis **Paku parem sõnastus** — see avab eeltäidetud aruande koos kõnealuse tekstiga.

## 📏 Ühikud ✅

**Inglise süsteem või meetermõõdustik** kõige kuvatava jaoks — täpsus jardides vs meetrites, pindala, lõikekõrgus jne.

## ⚙️ Niitmise valikud ✅

Päris niidukiseaded, millest igaüks näitab, **millele su niiduk on praegu seatud**, et saaksid neid
ametliku rakendusega võrrelda.

| Seade | Mida see teeb |
|---|---|
| **Niida vihmaga** | Kas niiduk niidab vihma käes. Kui see on väljas ja tuvastatakse vihma, naaseb niiduk laadimisjaama ja saad teate — ning vihma ajal käivituv ajakava ei alusta niitmist. |
| **Laadimispidur** | Seisupidur laadimisjaama jaoks: **Sees** lukustab niiduki rattad laadimise ajaks, nii et see ei saa veereda ega laadimiskontaktidelt maha lükatud saada. **Väljas** jätab need vabaks. *(Enne v1.48.1-t nimega „Charging lock“.)* |
| **Laadimisjaama naasmise tee** | Koduteekond. **Otsetee** sõidab otse üle muru tagasi; **Mööda perimeetrit** läheb selle asemel mööda tsooni serva — pikem, aga püsib piiril. *(Uus v1.48.1-s.)* |
| **Eira umbrohtu ja võsusid liikumise ajal** | Ametliku rakenduse lüliti *(v2.12.0)*: kui nutikas takistuste vältimine on sees, laseb **Sees** niidukil sõita läbi umbrohu ja peenikeste võsude, selle asemel et neist ümber sõita; **Väljas** käsitleb neid takistustena. Salvestatakse niidukisse; kuvatakse ainult siis, kui takistuste vältimine on „Nutikas“. |

Kõik kolm salvestatakse **niidukisse**, seega kehtivad need ka ajastatud niitmistele ja ametlikust rakendusest alustatud niitmistele. Kui muudad ühte, loeb Toolkit selle niidukist tagasi ja teatab salvestamisest alles siis, kui niiduk on seda kinnitanud.

> **Parandatud v1.48.1-s:** iga selline seade, mille väärtus on „null“ — **Niida vihmaga → Väljas**, 
> **Laadimispidur** ja **Mööda perimeetrit** — jäi teel niidukini kaduma, mistõttu
> jäi kehtima see, mis tal juba oli. Nende valimine näis toimivat, kuid ei muutnud midagi. Need rakenduvad nüüd
> korralikult.

Rippmenüüd ei näita enam „Vali…“ — igaüks algab su niiduki päris seadest. Kuni niiduk pole seda teatanud, ootab juhtelement, selle asemel et näidata väärtust, mida ta pole kinnitanud.

## 📱 Telefoni juurdepääs ja teavitused 🧰

Tasuta turvaline link Toolkiti poole pöördumiseks kõikjalt — **kontot pole vaja luua, ruuterit pole vaja seadistada, pordi suunamist pole vaja** — pluss **QR-kood**, et lisada see su telefoni avakuvale nagu rakendus.

Aadress on **püsiv**: see jääb samaks pärast niiduki või Toolkiti taaskäivitust ning **enne QR-koodi näitamist kontrollitakse, et see tõesti ühendub**, nii et sa ei skanni kunagi surnud linki.

👉 **[Juurdepääs eemalt ja sinu telefon](Remote-Access-and-Phone-et)** — sealhulgas mida see turvalisuse jaoks tähendab ja kuidas selle välja lülitada.

**Tõuketeavitused** elavad samas jaotises: lukustuskuva teavitused ilma rakenduse ja ilma Home Assistantita,
telefoni enda brauseri kaudu, tasuta. Lülita see sisse telefonist: ava Toolkit tema https-eemallingilt, lisa see
avakuvale (Androidis üks puudutus; iPhone'is kaks puudutust, näidatakse lehel) ja vajuta **Lülita sisse selle
telefoni jaoks**. Samad sõnumid ja sama loend **Millised teavitused** nagu Home Assistanti kanalil; korraga üks
kanal. Täisleht: **[Tõuketeavitused](Push-Notifications-et)**.

**Lymow' enda teavitused** *(v2.8.1)*: sõnumid, mida ametlik rakendus saab (niitmine algas, vihm, laadimise
rikked), tulevad sama kanali kaudu, üks iga sündmuse kohta. Seal näidatud **Teavitustase** on ametliku rakenduse enda
niidukipõhine seade; Toolkit hoiab seda väärtusel **Kõik** ja see on lukus, sest Toolkit ka ärkab nende sõnumite peale
ja tegutseb nende järgi. Mis sinu telefonini jõuab, valid endiselt jaotises **Millised teavitused**.

**Jää kogu aeg ühendatuks** *(v2.8.1, jaotises „Ühendus“)*: lüliti, vaikimisi väljas. Kui niiduk on minuti
seisnud ja midagi pole vaja salvestada, katkestab Toolkit ühenduse Lymow pilvega, nagu teeb suletud ametlik rakendus,
ja ühendub uuesti hetkel, kui Lymow teatab, et niiduk alustas, jätkas või peatus vea tõttu, kui avad lehe,
saadad käsu, enne Toolkiti ajakava ja kaamera jaoks. Sees = ühendus püsib ööpäev läbi, nagu varem.
Vaata **[Täpsemad andmed](Advanced-Data-Tab-et)** → Pilveliiklus.

**Võrgu eelistus** *(v2.8.6, jaotises „Ühendus“)*: niiduki enda seade, sama mis ametliku rakenduse
Seaded → Võrk → Võrgu eelistus, iga niiduki jaoks eraldi. **WiFi eelistatud**: niiduk kasutab Wi-Fi-t, kui see on saadaval,
ja lülitub ise 4G-le, kui Wi-Fi-ühendus katkeb. **4G eelistatud**: see kasutab alati mobiilset andmesidet, kui 4G on saadaval —
võivad lisanduda mobiilse andmeside tasud. Toolkit küsib enne ümberlülitamist ja teatab, kui niiduk on selle kinnitanud.


## 🌱 Värskuse piirid 🧰

Mitu päeva enne, kui tsoon muutub oranžiks, ja mitu enne, kui punaseks. Kirjeldatud lehel **[Kalender ja ajakava](Calendar-and-Scheduling-et)**.

## 🛰 RTK täpsus ja ühenduse piirid 🧰

Kui täpne peab GPS-fikseering olema, enne kui Toolkit niiduki pausile paneb, ja mida teeb katkenud raadioühendus — mõlemad seatavad **tsooni või koridori kaupa**, mitte ainult üldiselt, pluss igaühe jaoks „laadimisjaama lähedal vahelejätmise“ vahemaa. Need juhtelemendid asuvad kaardi **Täpsuse soojuskaardi (🛰)** ja **Ühenduse soojuskaardi (📡)** seadetes, kus saad tsoone näha ja valida.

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

See **ei paigalda kunagi, kui mõni niiduk töötab** — kui **ükskõik milline** niiduk kontol niidab, on pausil,
sõidab laadimisjaama või naaseb, ootab uuendus, kuni kõik on laadimisjaamas või ootel, selle asemel et päev vahele jätta
(alates versioonist v2.8.1 iga niiduki puhul, mitte ainult ekraanil oleva puhul).

**v2.8.1 lülitab automaatsed uuendused igas paigalduses ühe korra sisse** (siin määratud ajal, kui kõik niidukid on
ootel) ja annab sellest teada; lülita see siin välja ja see jääb väljas. Linuxis ja macOS-is paigaldab uuendus uue
versiooni paketid enne, kui ühtki faili välja vahetab.

**Paigalda kell** kasutab ülal olevat **Ajavööndi** jaotist, mitte seda käitava masina kella — NAS või server on väga sageli seatud UTC-le. Parandatud v1.45.0-s.

**Dockeris** ja **Home Assistantis** ei saa Toolkit ennast asendada, seega on tema enda automaatse paigalduse
juhtelemendid seal peidetud: Docker uueneb käsuga `docker compose pull` (vahelehel „Uuendused“ on samm-sammult
juhised **Lülita automaatsed uuendused sisse** koos Watchtoweriga, v2.8.1) ja Home Assistantis lülitab Toolkit
(v2.8.1) lisandmoodulil sisse Home Assistanti enda lülitid **Automaatne uuendamine** ja **Valvur** (Watchdog) ning
näitab mõlemat lülitit siin.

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
| Kaamera signaalitasemed — taasühenduse tase, 4G miinimum, millal Auto lahkub ja tagasi tuleb | Jaotis **Kaamera** ülal |
| Ajakavad | **[Kalender](Calendar-and-Scheduling-et)** |
