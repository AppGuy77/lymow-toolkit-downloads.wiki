🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt) · [🇨🇳 简体中文](Overview-Tab-zh) · [🇵🇱 Polski](Overview-Tab-pl) · [🇭🇷 Hrvatski](Overview-Tab-hr) · [🇸🇮 Slovenščina](Overview-Tab-sl) · [🇳🇴 Norsk bokmål](Overview-Tab-nb) · [🇲🇾 Bahasa Melayu](Overview-Tab-ms) · [🇮🇳 தமிழ்](Overview-Tab-ta)

# 📊 Vaheleht „Ülevaade“

Sinu peamine kuva: reaalajas olek, kaart ja juhtnupud, mis niidukit päriselt liigutavad.

> **Kaks tähist, mida selles vikis läbivalt kasutatakse**
> ✅ **Ka ametlikus rakenduses** — see muudab niiduki või sinu konto päris seadet, seega
> näeb seda ka ametlik Lymow rakendus.
> 🧰 **Ainult Toolkitis** — ametlik rakendus seda ei oska. See toimib ikkagi sinu päris niidukiga, aga
> ainult siis, kui Toolkit töötab.

## Lehe paigutamine 🧩 🧰 *(v2.9)*

**🔒 Paigutus** vahelehtede rea paremas otsas teeb Ülevaate (ja oma vahelehel ka Kaugjuhtimise) lukust lahti, et saaksid
seda paigutada. Iga lehe laadimine algab lukustatult, nii et midagi ei liigu kogemata, ja lehelt lahkumine lukustab selle uuesti.

- Lohista jaotist selle **⠿** pidemest. Marker näitab, kuhu see paigutub:
  - **sinine joon üle rea** — *Uus rida*: see saab seal oma rea;
  - **oranž joon jaotisel** — *Sama veerg*: see paigutub selle jaotise veergu, selle kohale või alla;
  - **oranž raam**, mille ühel küljel on joon — *Kõrvale*: uus veerg selle kõrvale, sellele küljele (kuni kolm
    veergu reas).
- Lohista **kahe veeru vahelist serva**, et määrata nende laiused, ja jaotise **alumist serva**, et määrata selle kõrgus
  (topeltklõps sellel serval võtab muudatuse tagasi).
- **Olekuriba üksused** *(v2.9.2)*: kui paigutus on lukust lahti, näitab kaardi olekuriba iga üksust väikese nupuna — puuduta
  üht, et seda näidata (✓) või peita (+): GPS / RTK, Aku, WiFi, 4G, Olek, Niitmise edenemine, Asukoht, Viimane lõpetatud niitmine.
  Kaugjuhtimine hoiab oma kaameravaadete jaoks oma valikut; telefon ja arvuti hoiavad kumbki enda oma.
- Paigutus salvestatakse Toolkitis, nii et iga brauser näitab sama lehte. Telefon näitab ühte veergu, samas
  järjekorras; külili pööratuna kasutab see kogu oma laiust.
- **Lähtesta paigutus** (nähtav, kui lukk on lahti) taastab lehe algse kuju.

**Telefonis** *(v2.9.2)*, nii püsti kui külili, on päis ja vahelehed paremas ülanurgas olevas menüüs **☰** —
niidukivalija ja selle ühendus, vahelehed, 🔒 Paigutus, abi- ja kontonupud ning selle võrgu link — nii et leht algab
kohe ülevalt.

## Olekuriba 🧰

Kompaktne riba ülaservas, mis kuvatakse ka täisekraankaamera ja kaardi peal:

- **RTK täpsuse märgis** — roheline = Fikseeritud (sentimeetritäpsus), oranž = Ujuv (ligikaudne), punane = fikseering puudub — koos reaalajas väärtusega, nt ±0,02 m. Värv on Toolkiti otsus kahe näidu põhjal: niiduki positsioneerimislipp ja RTK-vastuvõtja enda värske olek; kui need lähevad lahku, ütleb märgise kohtspikker, kumb otsustas.
- **Aku** näidik ja protsent.
- **Oleku**sõna — Niidab, Pausil, Naaseb laadimisjaama, Laeb, Viga jne.
- **WiFi** ja **4G** ikoonid — millist ühendust niiduk tegelikult kasutab.

- Praeguse niitmise **edenemine %**.
- **📡 ühenduse kiirus** — reaalajas bitti sekundis RTK raadioühendusel.

## Töölaud 🧰

Paanid **kaardi kohal** näitavad sama asja täies mahus: **Aku**, **Olek**, **GPS / RTK**,
**WiFi / 4G** (WiFi rida ees, 4G selle all), **Asukoht**, **Niitmise edenemine** ja **Viimane lõpetatud
niitmine**. Töölaua pealkirja kõrval on kolm nuppu: ümmargune 💡 **tuli** — sama, mis kaameral (põleb = sees,
tume = väljas, katkendjoonega = niiduk pole oma tule olekut veel teatanud); puuduta seda tule lülitamiseks ja vaata
**[Kaugjuhtimise vahelehelt](Remote-Tab-et)**, kuidas Toolkit selle niidukiga kinnitab — 📷 **kaamera**, mis avab
selle niiduki enda otsekaamera hüpikakna (ka Pargirežiimis: ainult see niiduk, mitte kunagi ruudustik), ja
🎯 **tsentreeri**, mis viib kaardi selle niiduki juurde. Pargirežiimis on igal real oma kolm nuppu.

- **▾ / ▸ avab või ahendab** töölaua. Avatuna näitab see kõiki paane; ahendatuna ainult neid paane, mille
  alles jätsid, ühe kompaktse ribana koos arvuga — või ainult pealkirjarida, kui ühtegi alles pole jäetud.
- **Puuduta paani, et see alles jätta.** Avatud vaates jätab puudutus paani ahendatud vaate jaoks alles ja annab
  sellele rohelise raami; puuduta uuesti, et see maha võtta. Märkeruute pole. Alguses on alles jäetud Aku, Olek ja
  GPS / RTK; võta need kõik maha ja midagi ei tule iseenesest tagasi.
- **Mida kus meeles peetakse.** Avatud või suletud on vaatamise valik, seega hoitakse seda selles seadmes —
  lauaarvutis avatud, telefonis ahendatud, kuni otsustad teisiti. Alles jäetud paanid salvestatakse selle niiduki
  kohta serverisse, nii et iga brauser ja telefon näitab sama riba.
- **Pargirežiimis** on töölaud puu: üks rida niiduki kohta, igaühel oma ▾ / ▸, raami värv, 💡 tuli ja paanid.
  Töölaua nupp ahendab kogu puu üheks reaks (mitu niidukit); rea nupp ahendab selle niiduki tema alles jäetud
  paanideni.
- **Paanid täidavad laiuse** *(v2.9)* ja paan, millel on rohkem öelda, saab rohkem ruumi.
- **Minimaalne** *(v2.9)*, lüliti töölaua päises, näitab igast paanist ainult pealkirja ja väärtust, ühel real, kui need mahuvad; paani
  üksikasjad on selle vihjes. Telefonid alustavad Minimaalse vaatega ning telefon ja arvuti jätavad kumbki meelde oma valiku.

Kui ühendus Lymow pilvega on kehv, ütleb päis seda ausalt — „ühendan uuesti…“ või „seda kontot kasutab teine rakendus“, kui midagi muud on hõivanud selle ainsa ühenduse, mida sinu konto lubab (vaata **[Tõrkeotsing](Troubleshooting-et)**).

## Kaart 🧰

Sinu päris RTK tsoonid, joonistatuna satelliidi- või tänavapildi peale.

- **Satelliit** ja **Tänavakaart** lülituvad teineteisest sõltumatult. Lülita **mõlemad välja**, et taust täielikult peita ja näidata ainult sinu tsoone — täiesti võrguühenduseta ja aeglase ühenduse korral palju puhtam. Sama valik kehtib ka kaameravaadete minikaardile.
- **🔓 Ava satelliidipilt** / **🔒 Lukusta satelliidipilt** — satelliidifotod on tavaliselt mõne meetri võrra nihkes. Ava lukk,
  **lohista fotot**, kuni see langeb kokku sinu tegelike tsoonidega, ja lukusta uuesti. **Sinu tsoonid
  ei liigu kunagi — ainult taustapilt**. Joondus on **üks seadistus asukoha ja satelliidipildi
  pakkuja kohta**: kõik selle aia niidukid, iga brauser, kaamera minikaardid ja telefonilink kasutavad
  sama (asukohata niiduk jagab ühte joondust kogu konto peale). Kui sul on
  **kaks või enam RTK tugijaama**, saab iga tugijaam oma joonduse *(v2.8.0)* — vaata
  **[Mitu RTK tugijaama](RTK-and-Link-Heat-Maps-et)**; luku kõrval olev silt ütleb siis, millise tugijaama jaoks
  see on joondatud.
- Niiduk, laadimisjaam ja RTK tugijaam joonistatakse **päris tegelikus mõõdus** (niiduk on 22 tolli lai) ja püsivad suurendades õiges suuruses. Niiduk libiseb GPS-uuenduste vahel sujuvalt, mitte ei hüppa.
- **📷 Kaamera ikoon** (üleval paremal) avab otsevaate kaarti sulgemata. Kaamera ei ole enam ainult vaatamiseks: **Alusta niitmist / Paus / Jätka**, **Laadimisjaama** (mis tõrke korral muutub nupuks **⚠ Kustuta rike**) ja **Tühista töö** asuvad otse pildil, nii et saad tegutseda selle järgi, mida näed — kustutada rike, saata laadimisjaama, tühistada — kaamerat sulgemata. Bänner annab teada, kui niiduk on tõrke tõttu peatunud. Lüliti **Hoia kaamera sees** (hüpikaknas ja selle täisekraanil) hoiab otsevaate töös, kui klõpsad teise aknasse või minimeerid, selle asemel et andmete säästmiseks peatuda — see mõjutab ainult seda kaamerat, mitte kunagi kaugjuhtimist, ja 4G puhul jätkab see mobiilse andmeside kasutamist, kui aken on peidetud.
- **🎯 Tsentreeri niidukile** (kohe kaameraikooni all) viib kaardi niiduki juurde ja suurendab sellele — juhuks, kui oled kogu krunti vaadates kõrvale kerinud, või oled tsooni sisse suurendanud ega leia masinat üles. Pargirežiimis, kui ühel kaardil on mitu niidukit, avab see valiku, et saaksid valida, millisele niidukile tsentreerida; niiduk, mis pole veel reaalajas asukohta teatanud, kuvatakse, kuid on tuhmistatud. See ainult liigutab kaarti: niidukit ei puudutata ning sinu kihid ja pildi joondus jäävad nii, nagu olid. See ainult suurendab **sisse**, seega juba lähedal olles vajutamine tsentreerib uuesti, tirimata sind tagasi välja, ega jää pärast järgnema.

### Kaardi seaded voltuvad kokku

Kõik kaardi juhtelemendid asuvad ühes konteineris **Kaardi seaded** kaardi kohal — taust ja pildid (Satelliit,
Tänavakaart, teenusepakkuja, pildi lukk, lisakaardid, uuesti laadimine) ning ülekatted (Niidetud, Täpsuse
soojuskaart, Ühenduse soojuskaart, Värskus, Märgistus vea korral). See voltub pealkirjareani nime kõrval oleva ▸
abil. Kokkuvoltimine peidab juhtelemendid, mitte joonistuse: sisselülitatud ülekate jääb kaardile. *(v2.9.2)* Avatud
või suletud olek salvestatakse eraldi kõigile telefonidele ja kõigile arvutitele, nii et kõik sinu telefonid näitavad sama;
telefonis alguses suletud. Täisekraanil täidab kaart kogu ekraani ja need lülitid asuvad olekuriba all.

### Kaardikihid

### Niiduki valija

Ülaservas olev rippmenüü valib, millist niidukit Toolkit juhib — iga vaheleht järgib seda. Nime järel olev sõna näitab selle niiduki kättesaadavust. Alates **v1.48.2** kontrollitakse seda Toolkiti kasutamise ajal uuesti ja ühenduse ajal tuleb see andmetest, mis sellelt niidukilt tegelikult saabuvad; varem loeti see korra käivitusel ega enam kunagi, nii et niiduk, kes oli sel hetkel magamas, võis lugeda **(võrguühenduseta)** nii kaua, kui Toolkit töötas, kuigi tema reaalajas andmed olid ekraanil. Kui olekut ei saa kinnitada, näidatakse nime üksinda, mitte sõna, mille taha ei saa seista.

Lülitite rida juhib seda, mis peale joonistatakse. Iga lüliti mäletab, kas jätsid selle sisse.

| Kiht | Mida see näitab |
|---|---|
| **Niidetud** | Tegelikult niidetud ala nii, nagu niiduk ise seda teatab — vahelejäänud laigud kaasa arvatud |
| **🛰 Täpsuse soojuskaart** | Kui hea on GPS/RTK fikseering üle kogu su krundi |
| **📡 Ühenduse soojuskaart** | Kui terve on RTK tugijaama ↔ niiduki raadioühendus igas kohas |
| **Värskus** | Iga tsoon värvitud selle järgi, kui kaua on möödas viimasest täielikust niitmisest |
| **📍 Märgistus vea korral** | Asetab markeri kohta, kus niiduk sattus sinu valitud veakoodile — kogu pargi ulatuses |

**Täpsuse soojuskaardil** ja **Ühenduse soojuskaardil** on oma lehekülg:
**[RTK ja ühenduse soojuskaardid](RTK-and-Link-Heat-Maps-et)**. **Värskust** käsitleb
**[Kalender ja ajakava](Calendar-and-Scheduling-et)**.

### Kiht „Niidetud“ lähemalt

See on see, mis näitab sulle **vahelejäänud ribasid ja kattumist**.

- See värvib **maapinna, mille niiduk teatab niitnuks** — mitte oletuse ega õhukese proovipunktide jälje. See kasutab niiduki enda aruannet niidetud ala kohta, sedasama, mida joonistab Lymow rakendus, ja see hõlmab **tsooni sisse jäänud niitmata laike**, mis paistavad läbi, nii et näed täpselt, mis jäi vahele.
- See **peab sammu, kuni niitmine veel käib**, nii et saad vaadata, kuidas muru täitub, selle asemel et oodata niitmise lõppu.
- Ainult seal, kus niiduk päriselt niidab (sinu tsoonide sees), **sinine** seal, kus ta läbib koridori, ja **mitte kunagi** keelualade sees ega üle lageda maa.
- **Värv näitab ainult seda, mida sinu niiduk teatas niitnuks.** Kuni versioonini v1.48.1 täideti tsoon täies ulatuses sel hetkel, kui niiduk ütles, et on selle lõpetanud — mis kattis maapinda, kuhu niiduk kunagi ei jõudnud: takistuste ümbert, vahele jäetud ribasid, nurki, kuhu ta ei pääsenud. Alates **v1.48.2** on see kogu tsooni täitmine kadunud, seega võib lõpetatud tsoon näidata päris tühikuid. See on tahtlik: tühik kaardil on tühik murul. See kehtib nii tavaliste kui ka ristniitmiste kohta.
- See näitab **praegust niitmisseanssi** ja jääb püsima üle pauside ja niitmisaegsete taaslaadimiste.
- **Alates v1.47 tühjendab uus niitmine värvi ainult nende tsoonide osas, mida see niitmine tegelikult niidab** — olgu see alanud Toolkitist, ametlikust rakendusest või ajakavast. Niida esikülg ja tagakülg jääb täpselt nii, nagu jätsid. Enne v1.47 tühjendas iga niitmine selle niiduki kogu kaardi.
- **Ristniitmise ristsuunaline läbimine värvitakse oma värviga** (vaikimisi oranž), esimese läbimise peale, nii et riba, kuhu ta pole veel jõudnud, näitab all niidetuna ja paistab silma. Värv ja selle läbipaistvus määratakse ruudu **Ristniitmine** kõrval — vaata [Lõikeseaded](Cutting-Settings-Explained-et). Mõlemad värvid jäävad pärast niitmist kaardile, sealhulgas pärast tühistamist ja laadimisjaama naasmist.
- **Värviruut** lüliti kõrval on elav ruut, mis näitab sinu valitud värvi; klõpsa seda, et seda muuta. Sinu valik salvestatakse üle brauserite.
- **🗑️ nupp** kustutab värvi käsitsi. See kustutamine on **püsiv** — see ei ilmu hiljem uuesti ja jääb püsima üle taaskäivituste — kuni järgmise niitmiseni.
- Lüliti **väljalülitamine ainult peidab** värvi. Salvestamine jätkub taustal.
- Hoitakse **iga niiduki kohta** ja jääb püsima üle kaardi liigutamise, suurendamise, taasühendamiste, rakenduse taaskäivituste ja niidukite vahetamise.

**Ametlikust Lymow rakendusest alustatud niitmised.** Kui niitmine alustatakse ametlikust rakendusest — või selle sees seatud ajakavast — ei ütle niiduk Toolkitile kunagi, milliseid tsoone see niitmine katab; ta teatab tsoonidest ainult siis, kui need lõpetab. Toolkitist alustatud niitmisi see ei mõjuta. Praktikas: kui rakendusest alustatud niitmine tühistatakse poole peal, ei oska Toolkit öelda, millisesse tsooni see osaline värv kuulub, seega tühjendatakse see järgmise niitmise alguses, mitte ei säilitata. Lõpetatud tsoonid salvestatakse mõlemal juhul õigesti.

### Märgistus vea korral üksikasjalikult 🧰

Lüliti **📍 Märgistus vea korral** asetab värvilise, puudutatava **markeri kaardile täpselt sinna, kus niiduk sattus veale** — nii saad minna otse murul asuvasse probleemkohta, selle asemel et arvata, kus viga tekkis.

- Ava selle **⚙️** ja vali **vea- või hoiatuskoodid**, mis sind huvitavad (näiteks *E#44 — Põrkeraud kinni*). Loend on sama veakataloog, mida niiduk teatab, seega ei kaldu see kunagi kõrvale. Vajuta koodi lisamiseks **＋**, eemaldamiseks **✕** ja seejärel **Salvesta**.
- Koodid ja markeri värv on **globaalsed — need kehtivad iga niiduki kohta**. See on Pargirežiim: iga niiduki vead ilmuvad **reaalajas** ühele jagatud kaardile ja iga marker on **märgistatud niidukiga**, mis selle esile kutsus (vii kursor markeri kohale või puuduta seda, et näha, milline), nii et kattuvad markerid ei ole kunagi mitmetähenduslikud.
- Iga viga kinnitatakse kaardile **sinna, kus niiduk oli**, kui see juhtus — samasse kohta kui selle kaardiikoon *(v2.9)*. Kui
  sellel hetkel asukohta polnud, kasutab marker niiduki **viimast teadaolevat asukohta** ja on märgitud **ligikaudseks**
  (katkendjoonega ääris ja `~` sildil). See ei mõtle asukohta kunagi välja.
- **Iga esinemine märgistatakse** *(v2.9)*. Sama kood samas kohas liitub üheks markeriks (**E16 ×3**, iga kord selle
  hüpikaknas); teine koht saab oma markeri.
- Vead märgistatakse alates hetkest, mil **lülitad kihi sisse**; vanemaid vigu tagantjärele ei kanta. Markerid
  **säilivad uuesti laadimiste ja taaskäivituste järel**, ka niidukite puhul, mis pole ühendatud.
- Pargirežiimis kahe või enama RTK tugijaamaga liiguvad markerid koos oma niiduki tsoonidega. Kaart, millel pole GPS-asukohta,
  ütleb, miks see märgistada ei saa, ja ebaõnnestunud veavoog annab sellest samuti teada.
- Üks **markeri värv** kõigi vigade jaoks, seatud ⚙️-menüüs nagu teised kaardivärvid, ja salvestatud eri brauserites. Puuduta markerit, et näha niidukit, koodi, kellaaega ja täpset asukohta.

### Kaart jätab meelde, kuhu selle jätsid *(v1.47)*

Sinu kaardi liigutamine ja suurendus hoitakse **iga niiduki kohta**, nii et Toolkiti avamine viib sind tagasi sinna, kus olid, selle asemel et hüpata välja kogu õue vaatele. **🔄️ nupp** otse täisekraaninupu all lähtestab vaate taas kogu õuele.

### Niitmisnurga eelvaade ✔️

Kui valid korraga mitu tsooni, joonistavad niitmisnurga ja ristniitmise eelvaated **iga tsooni enda nurga** asemel, et suruda kõigile üks ühine nurk peale — nii et mitme tsooni malelaua eelvaade on tegelikult täpne.

### Niidetavate tsoonide valimine ✅

Vali tsoonid, koputades neid kaardil.

- **Kunstlikke piiranguid pole.** Toolkit laseb sul valida ja niita **ükskõik millist** tsooni — sealhulgas mitmele kaardile jaotuvaid tsoone ja tsoone, mille just ametlikus rakenduses ühendasid ja millel pole veel nime. See ei tee tsoone halliks ega blokeeri neid kui „ligipääsmatuid“. Tsoon on niidetav alati, kui **niidukil** on see lubatud, mis on sama reegel, mida kasutab ametlik rakendus. Kui niiduk päriselt kuhugi ei pääse, teatab *tema* „Tsoon pole ligipääsetav“ — see otsus kuulub Lymowi püsivarale, mitte Toolkitile.
- **Nimeta tsoon ümber — Bluetoothi pole vaja.** Vali üks tsoon ja vajuta **Nimeta tsoon ümber**. Uus nimi läheb niidukile üle pilve (sama kanal, mida kasutab ametlik rakendus), ja Toolkit **loeb kaardi tagasi**, et kinnitada selle rakendumine, enne kui ütleb „valmis“. Mugav värskelt ühendatud tsooni nimetamiseks. Ümbernimetamine paistab ka ametlikus rakenduses.

Rohkem: **[Kaardid, tsoonid ja varukoopiad](Maps-Zones-and-Backups-et)**.

## Hõljuv juhtriba 🧰 — see liigutab päris niidukit

Kolm suurt nuppu, mis on kinnitatud ekraani alaserva, nii et need püsivad paigal, kui keritakse:

- **Alusta niitmist / Paus / Jätka** — üks nupp, mis järgib niiduki olekut. Kui niitmine **katkes poole peal** — läks tagasi laadima või viis tema enda vearežiimi naasmine ta koju — näitab see **Jätka**, mitte „Alusta niitmist“, sest töö pole lõpetatud. („Alusta niitmist“ alustaks siin täiesti uut niitmist ja viskaks ülejäänud niitmise minema.) Sel ajal, kui niiduk **sõidab laadimisjaama**, on ainus valik **Paus**.
- **🏠 Laadimisjaama** — saadab ta koju, pakkudes *Laadimisjaama — lae ja jätka* või *Laadimisjaama ja tühista — koju, töö jääb pooleli*. See muutub automaatselt **⚠ Kustuta rike** nupuks, kui niidukil on viga, nii et saad selle samast kohast kustutada.
- **Tühista töö** — peatab niitmise sealsamas, ilma laadimisjaama sõitmata. See jääb kättesaadavaks lõpetamata niitmise puhul, mis seisab laadimisjaamas, nii et saad selle minema visata, mitte jätkata.

Lõpetamata niitmine näitab end ka kui **Niitmine ootel** koos sellega, kui kaugele ta jõudis, eelmise niitmise tulemuse asemel.

**Selle lehe teated on ainult vigade kohta** — niiduki vead ja hoiatused ning Toolkiti katsed neid kustutada ja neist jätkata. Tavasündmused (niitmine alanud, laadimisjaamas, seaded kirjutatud) lähevad **[Sündmuste logisse](Advanced-Data-Tab-et)** ilma sind segamata.

Iga oluline toiming (Alusta, Tühista, Laadimisjaama) küsib enne kiiret kinnitust ja kinnitused ilmuvad **ekraani keskele**, nii et need ei saa millegi taha peituda.

## Niiduki seaded — kaardi kõrval ✂️

Neli seadet, millega iga niitmine niidetakse, asuvad laial ekraanil omaette veerus **kaardist paremal** (telefonis selle all): **Lõikekõrgus**, **Terade kiirus** (Eco / Standard / Power / Turbo nelja nupuna), **Niitmiskiirus** ja **Radade vahe**. **Salvesta** küsib **Valitud tsoonid** või **Kõik tsoonid**, kui tsoonid on valitud; kui midagi pole valitud, salvestab see kõigisse tsoonidesse *(v2.10.3)*. Enne kui ta ütleb, et väärtused rakendusid, loeb ta need niidukilt tagasi. Kuni Niitmise seadete **Tabeli** vaade on näha *(v2.14.5)*, on see veerg peidetud — selle neli seadet on tabeli esimesed veerud — ja kaart ning tabel võtavad kogu laiuse; niitmise ajal jääb alles vaid **Ainult see niitmine**. Veerg tuleb tagasi, kui lülitud Vormile või sulged paneeli.

### Ainult see niitmine *(v2.13.1)* ✅

Kui niitmine on pooleli, asub Niiduki seadete ülaosas paneel **Ainult see niitmine**: **Lõikekõrgus**, **Terade kiirus**
ja **Niitmiskiirus** käimasoleva niitmise jaoks — selle iga tsooni jaoks — puutumata sinu salvestatud tsooniseadeid. Need on
ametliku rakenduse „pooleli oleva töö“ seaded. Vajuta **Rakenda sellele niitmisele**: kui niiduk niidab, Toolkit
**paneb ta pausile, teeb muudatuse ja jätkab**; kui ta on juba pausil, muudatus rakendub ja ta **jääb pausile**, kuni
sa ise jätkad, kui oled valmis. Paneel ütleb, kas niiduk muudatuse **vastu võttis või tagasi lükkas** — otsustab niiduk,
Toolkit ei ütle kunagi lihtsalt „saadetud“. Rikke tõttu peatunud niidukil tuleb rike kõigepealt kustutada.

## Niitmise seaded ✂️

Kast **Niitmine ja ajastamine** — laial ekraanil kaardi all, telefonis pärast Niiduki seadeid —
sisaldab nuppe **Lõikeparameetrid**, **Ajasta niitmine**, **Mitmekordne niitmine (järelejõudmine)** ja **Reguleeri niitmisnurga nihet**. Lõikeparameetrid avab kõik muu selle kohta, *kuidas* see niidab, neljas rühmas, mis
käivad lahti ja kinni nende nimede kõrval oleva ▸ abil — **Niitmismuster** (muster, nurk,
niitmisjärjekord, otseeelvaade triipudest), **Takistused**, **Perimeeter** (servaringid ja suund) ja
**Koridori seaded**. Iga rühm jätab meelde, kas jätsid selle lahti, selles seadmes. Üks
**Salvesta** nupp säilitab sinu muudatused ja niiduk kasutab neid alates järgmisest niitmisest.

**Vorm või Tabel** *(v2.13)*: lüliti Niitmise seadete ülaosas. **Vorm** on ülal kirjeldatud paneel. **Tabel** näitab iga tsooni reana ja iga niitmisseadet veeruna, kõige peal rida **Kõik tsoonid**, nii et saad tsoone võrrelda ja mitut korraga muuta — vajuta Salvesta ja iga muudetud lahter läheb oma tsooni, muudatus real Kõik tsoonid igasse tsooni. Tsooni oma väärtus on märgitud roheliselt, salvestamata lahter oranžilt (lüliti kõrval olev arv ütleb, mitu neid on) ja ristniitmise nurk kuvatakse ainult Malelaua real. Puuduta veeru nime (telefonis seade nime), et tsoonid selle järgi **sorteerida**, ja puuduta uuesti, et järjekord ümber pöörata *(v2.14.5)*; või lohista tsooni selle **⇅** pidemest, et panna see sinna, kuhu soovid. Järjekord jäetakse meelde iga brauseri ja telefoni jaoks ega muuda järjekorda, milles niiduk niidab. Hõljuta kursorit tsooni nime kohal või puuduta seda, et näha **selle niitmisjooni** tabelis näidatud nurga all; kui muudad selle Ribade nurka, Mustrit või Ristniitmise nurka, on pilt kasti kõrval ja järgib seda, mida sisestad — telefonis klahvistiku kohal *(v2.14.5)*. Telefonis pöördub ruudustik külili ja seadete nimed on kinnitatud; Pargirežiimis saab iga niiduk oma tabeli. Valik jäetakse meelde.

On üks reegel, mis otsustab, kas seade salvestub kindlatesse tsoonidesse või kõigisse, ja seda tasub mõista, enne kui midagi muudad:

👉 **[Lõikeseaded selgitatuna](Cutting-Settings-Explained-et)**

## Mitmekordne (järelejõudmise) niitmine ⧉ 🧰

Kõrge või kinnikasvanud muru jaoks: niida valitud tsoonid **ühe käiguga mitu korda**, iga läbimine **oma lõikekõrgusega**, nii et lased muru järk-järgult alla, selle asemel et see paljaks niita.

- Lülita kaardijuhtnuppude all sisse **⧉ Mitmekordne niitmine (järelejõudmine)**.
- Lohista **Läbimiste arv** (1–9) — ilmub sama palju lõikekõrguse ribasid, üks iga läbimise kohta.
- Soovi korral märgi **Niida iga läbimine erineva nurga all** puhtama ristviirulise viimistluse jaoks.
- **Perimeeter (serv)** juhib, millal serva niidetakse: **Iga läbimine (soovitatav)** (vaikimisi), **Ainult esimene läbimine** või **Ainult viimane läbimine**.
- Iga läbimine võib kanda ka oma **radade vahet**, **niitmiskiirust**, **terade kiirust** ja **mustrit** — mitte ainult kõrgust. Iga läbimine seadistatakse niidukil ja kinnitatakse enne niitma asumist, ja kui läbimist ei õnnestu seadistada, siis käik **peatub ja ütleb sulle, milline seade ebaõnnestus**, selle asemel et niita see eelmise läbimise seadetega.
- Vajuta **Alusta niitmist**. See töötab **sinu arvutis** — lehe võid sulgeda. Edenemise kaart näitab **Läbimine X/N** ja üldist protsenti.
- **Läbimiste vahel ta koju ei sõida.** Niiduk naaseb tavaliselt laadimisjaama sel hetkel, kui niitmine lõpeb; läbimiste vahel see sõit ei niidaks midagi, seega võtab Toolkit järgmise läbimise sealt, kus niiduk seisab. Kui aku on päriselt tühjaks saamas, on tal lubatud tavapäraselt laadima minna.
- Sinu salvestatud lõikekõrgus ja nurk **pannakse automaatselt tagasi**, kui käik lõpeb või tühistatakse.
- **„Mitte segada“ tunnid** *(v2.13)*: kui need algavad niitmise keskel, jäetakse niiduki enda töö puutumata (niiduk pargib nendeks tundideks), järgmine läbimine ootab nende lõpuni, ja kui niiduk pole mõni minut pärast nende lõppu ise jätkanud, saadab Toolkit ta lõpetama tagasi välja. Sündmuste logi ütleb, millal tunnid algasid.

## Kasuta mitut kaarti 🧩 🧰

Aseta mõne teise salvestatud kaardi tsoonid praeguse peale, koputa tsoone **mõlemal** kaardil soovitud järjekorras ja niida need kõik ühe käiguga. Mõlemad kaardid peavad kasutama sama laadimisjaama ja RTK tugijaama, et need kokku langeksid. Ametlik rakendus ei oska üldse üle kaartide niita.
Vaata **[Kaardid, tsoonid ja varukoopiad](Maps-Zones-and-Backups-et)**.

## Mitme niiduki turvalisus 🔒 🧰

Kui sul on rohkem kui üks niiduk, hoitakse iga niiduki kaart eraldi. Niidukite vahetamine näitab **„Laadin selle niiduki praegust kaarti…“**, kuni selle niiduki enda elav kaart on kohale jõudnud, nii et käsku ei saa kunagi saata teise niiduki kaardi vastu — mis võiks panna roboti oma asukoha kaotama.

## Lõpetamine, ajalugu ja teated 🧰

- **Täpne lõpetamine.** Kui niitmine lõpeb, loeb Toolkit niiduki **enda töö lõpu aruande** — nii saad täpse lõpetamisprotsendi ja selle, kas ta **Lõpetas** või **Tühistati**, mitte hinnangu. Iga lõpetatud niitmine (protsent, ala, kestus) salvestatakse sinu ajalukku.
- **Teated** sel hetkel, kui niiduk hakkab niitma, teeb pausi, jätkab, suundub tagasi laadimisjaama või hakkab laadima — pluss niiduki enda teated, näiteks vihm tuvastatud → naaseb laadimisjaama, laadimisprobleem ja saadaval uus püsivara.

## Reaalajas diagnostika 🧰

Kaardi all: **mootori ja terade olek** (ülekuumenemine, kinnijäämine/takistus, ülevool, kinni, tõstmine/kalle) lihtsas keeles, pluss **RTK/GPS** ja **võrgu/mobiiliühenduse** näidud. Kogu komplekt asub **[Täpsemates andmetes](Advanced-Data-Tab-et)**.
