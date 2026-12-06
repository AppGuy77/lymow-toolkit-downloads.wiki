🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt) · [🇨🇳 简体中文](Advanced-Data-Tab-zh) · [🇵🇱 Polski](Advanced-Data-Tab-pl) · [🇭🇷 Hrvatski](Advanced-Data-Tab-hr) · [🇸🇮 Slovenščina](Advanced-Data-Tab-sl) · [🇳🇴 Norsk bokmål](Advanced-Data-Tab-nb) · [🇲🇾 Bahasa Melayu](Advanced-Data-Tab-ms) · [🇮🇳 தமிழ்](Advanced-Data-Tab-ta)

# 📜 Täpsemate andmete vaheleht

Kõik täpsem ühes kohas, kokkuvolditavates sektsioonides. Miski siin ei ole igapäevaseks niitmiseks
vajalik — kuid siit vaatad siis, kui midagi läks valesti, ja just see teeb hea vearaporti.

## Niitmisajalugu ja kogusummad 🧰

Sinu lõpetatud niitmised ja jooksvad kogusummad: niidetud pindala, kulunud aeg, lõpetatud niitmiste arv.

**Laadi see alla.** Niitmisajaloo sektsioonis on **Ekspordi vahemik** — Täna, See nädal, Viimased 30 päeva, Kõik või kohandatud alates/kuni — koos valikutega **📋 Copy · ⬇ CSV · ⬇ TXT**. Fail on jaotatud kolme ossa: sinu **kogusummad**, **iga niitmine** vahemikus (kuupäev, tsoonid, pindala, %, aeg ja kulutatud aku) ning **tsoonipõhine jaotus**. Tsoonipõhised seaded on sinu **praegused** kaardiseaded, sest niiduk salvestab, millised tsoonid iga niitmine niitis, ning selle pindala/aja/%, aga mitte seadeid, mida ta tol ajal kasutas. Suur **Kõik**-eksport loeb kogu pilveajaloo, seega võib see veidi aega võtta — nupud näitavad laadimisikooni ja jäävad keelatuks, kuni fail on valmis, nii et üks puudutus on piisav.

## Reaalaja diagnostika 🧰

- **Mootori ja terade olek** — veo- ja teraprobleemid, millest niiduk teatab, lihtsas keeles:
  ülekuumenemine, kinnijäämine/takistus, ülevool, kinni jäänud, tõstmine/kalle. Siin on ka mootori
  temperatuur ja voolutarve; kõrge vool tähendab, et mootor võitleb millegagi.
- **Toolkiti arvuti** — vaba ruum kettal, kus on Toolkiti andmed, reaalajas. Alla 2 GB muutub punaseks: Home
  Assistantis on see piir, millest allpool lisandmoodulite uuendusi enam ei pakuta ja andmebaas võib üles öelda.
  See paneel avaneb ka siis, kui Home Assistanti enda Salvestusruumi leht ei avane.
  See ütleb ka, kui ketas on **kirjutuskaitstud** (Linux teeb seda pärast kettaviga — ketas võib olla rikkis):
  siis ei saa midagi salvestada, niiduki käsud lähevad ikka välja, aga teatavad, et varukoopiat ei tehtud.
- **RTK / GPS** — fikseeringu kvaliteet (Fikseering puudub / Ujuv / RTK fikseeritud) Toolkiti otsusena niiduki positsioneerimislipu ja RTK-vastuvõtja enda värske näidu põhjal (märkus ütleb, kumb otsustas, kui need lahku lähevad), horisontaalne täpsus meetrites, jälgitavad satelliidid sageduste kaupa, signaali-müra suhe ja tugijaama parandusandmete vanus (väiksem on värskem ja parem).
- **Võrk / mobiilside** — millisel ühendusel niiduk on, WiFi nimi ja signaal, LTE signaal, SIM-i olek.
- **Kõik (kõik dekodeeritud väljad)** — kõik niiduki saadetud väärtused, töötlemata kujul. Kasulik, kui keegi palub sul midagi
  konkreetset kontrollida.

Hoia kursorit iga väärtuse kõrval oleval **?**-il, et saada lihtne selgitus, mida see tähendab.

## 🔋 Aku ja laadimine *(v1.46, ümber ehitatud v1.49)*

Aku teeb kolme eri asja ja kuni versioonini v1.49 nägi see logi neist ainult ühte. See teadis, kas
niiduk laeb, seega **kõik muu kirjutati üles kui laadimisjaamas seismine** — kaasa arvatud lõpetatud
niitmised. Kahe tunni jooksul 63% akut kulutanud niitmine ilmus kui *„Laadimisjaamas, ei lae — 99% →
36%“* ja tõmbas paigalseisu tühjenemise numbri endaga kaasa.

Niitmine, taaslaadimine ja laadimisjaamas seismine on nüüd kolm eraldi asja.

**Niitmine** — üks väljasõit laadimisjaamast, lahkumisest tagasitulekuni, kaasa arvatud kojusõit ja
iga kaugjuhtimisel sõit. See näitab, mida see väljasõit maksis: kulunud aku tunnis ja **kui palju muru
see ostis**, sinu enda ühikutes. Just seda viimast numbrit tasub jälgida läbi hooaja — protsendi aku
kohta niidetud muru vähenemine on see, kuidas nürid terad, tihe kasv või vananev aku end näitavad, enne
kui sind üllatavad.

**Taaslaadimine** — üks täitmine, protsendist, millel niiduk dokkis, kuni täis, ühel real. Dokitud
Lymow ei lae täis ja jää seisma: see triivib mõne protsendi alla, laeb end tagasi täis ja kordab seda,
tihti kümneid kordi päevas. Päris täitmine on jaotatud paljude selliste tsüklite peale, seega pannakse
need kokku — koos pausidega, sest see aeg on osa sellest, kui kaua see võttis. Väikest lisalaadimist
juba täis akule ei loeta taaslaadimiseks.

**Laadimisjaamas** — aeglane tühjenemine paigal seistes, mõõdetud ainult ajast, mis tegelikult paigal
veedeti.

Nende all hoitakse täielikku ühendamise ja lahtiühendamise ajalugu täpselt nagu varem, sest just see
teeb laadimisrikke loetavaks: iga rike, millest niiduk sel hetkel teatas, kuvatakse selle real, mis muudab
*„jälle viga 51“* selleks, et *„viga 51 pärast seda, kui see oli nelikümmend minutit laadinud“*.

See avaneb viimase päeva lihtsa kokkuvõttega, näiteks:

> Niitmine kulutas 2 väljasõidu jooksul umbes 27% akut tunnis. Taaslaadimine võttis umbes 1,2 tundi,
> et panna tagasi 63%. Laadimisjaamas paigal seistes kaotab see umbes 3% tunnis. Laadimise ajal teatati
> rikkest kaks korda: Laadimist ei tuvastatud.

**Enne versiooni v1.49** salvestatud read jäetakse nii, nagu need on, ja neid ei arvestata kummagi
numbri sisse — need ei oska öelda, kumb neist kahest need olid, ja oletamine paneks niitmise tagasi
laadimisjaama numbrisse. Lülita **Salvesta laadimine** välja ja uuesti sisse, et alustada puhast logi.

Üks rida iga laadimisoleku **muutuse** kohta, mitte kunagi üks iga lugemi kohta, nii et nädalaks paigale
jäetud niiduk ei täida faili. Salvestamine on vaikimisi sees: see loeb andmeid, mida niiduk niigi saadab,
seega ei lisa see pilvekasutust. On lüliti uute ridade peatamiseks ja 🗑 ajaloo kustutamiseks.

## ☁️ Pilveliiklus 🧰 *(v2.8.1)*

Kui palju Toolkit selle niidukiga Lymow pilve kaudu suhtleb:

- **Viimase tunni jooksul saadetud sõnumid.**
- **Režiim** — mida see praegu teeb, ühel real:
  - **Unerežiimis** — ühendus katkestatud, midagi ei saadeta, nagu suletud ametlik rakendus; Lymow' järgmine sõnum äratab selle.
  - **Seisab** — midagi pole vaja salvestada, midagi ei saadeta; minuti jooksul unerežiimis.
  - **Laeb** — akut loetakse iga 5 minuti järel sinu teavituse *Täis laetud* jaoks.
  - **Niidab** — üks sõnum iga 30 sekundi järel (niiduk teatab oma asukoha ja oleku ise); kui soojuskaart
    on sees, iga näit, mille niiduki RTK-vastuvõtja teeb; kui sees on ainult kaitse, üks iga 15 sekundi järel.
  - **See leht on avatud** — olek iga 3 sekundi järel ja niitmise ajal niidetud ala värving iga 3 sekundi järel.
  - **Ei vasta** — niiduk ei vasta (välja lülitatud, signaal puudub): üks sõnum minutis, 5 minuti pärast
    unerežiim, kui keegi ei vaata.
- **Niiduki viimane vastus** ja **Ühendus** — ühendatud või unerežiimis ning miks ühendust hoitakse („Toolkiti
  ajakava on käivitumas“, „kaitse ootab, et niitmist jätkata“, …).

Kui niiduk seisab ja midagi pole vaja salvestada, katkestab Toolkit minuti pärast ühenduse ja ühendub uuesti
hetkel, kui Lymow teatab, et niiduk alustas, jätkas või peatus vea tõttu, kui avad lehe või saadad käsu,
enne Toolkiti ajakava ja kaamera jaoks. **Jää kogu aeg ühendatuks** (Seaded → Ühendus)
hoiab ühenduse alles, nagu varem. Home Assistanti jaoks ei tähenda unerežiim „võrgust väljas“ — see säilitab viimased väärtused.

## Sündmuste logi 🧰

**Säilita (päeva)** *(v2.9.2)*: sündmuste logil, telemeetria ajalool, aku ja laadimise logil ning RTK logil on igaühel oma lüliti kõrval
kast **Säilita**. Igaüks säilitab oma viimased 1–365 päeva (30, kui sa seda ei muuda); vanemad kirjed
eemaldatakse iga tund.

Kuupäevaga ajalugu kõigest, mis oli oluline. Pargirežiimis valib **Näita** kas **Selle vahelehe niiduk** või **Kõik niidukid** — kõigi
niidukite sündmused ühes loendis aja järgi, iga rida algab niiduki nimega *(v2.15.0)*; allalaaditud logi nimetatakse
niiduki järgi, kelle sündmusi see sisaldab.

- Iga **muutus selles, mida niiduk teeb** — alustas, jätkas, pausil, suundub koju, laadimisjaamas,
  laeb, täis laetud, ootab, kaugjuhtimine, uueneb — ja **kes selle põhjustas**: Toolkiti osa, mis
  käsu saatis (milline nupp, reegel või valvur), või **MITTE Toolkiti käsul**, kui seda tegi
  ametlik rakendus, teine Toolkit samal kontol või niiduk ise. Niiduki enda ajakava järgi tehtud
  alustamine nimetatakse sellisena, kui niiduk sellest teatab. *(v2.8.0)*
- Alustamise, jätkamise ja lõpu read **nimetavad tsoonid** — „5 tsoonist 2“, „kõik 5 tsooni“ või „tsoone pole veel
  teatatud“, millele järgneb rida, mis need nimetab, kui niiduk seda teeb — ja värvilised markerid teevad need kergesti leitavaks:
  🟢 alustatud, 🟡 pausil, 🟣 jätkatud.
- Iga **turvapaus, automaatne jätkamine ja korduskatse** — koos asukoha ja seda vallandanud lugemitega.
- Iga **viga ja hoiatus, millest niiduk teatab, lihtsasse keelde tõlgituna** — „Tera ülevool“,
  „Niiduk kinni“, „Nõrk RTK signaal“ jne.
- **Ühendussündmused** — ühenduse katkemised, taasühendumised ja konto konkurents („Mõni teine rakendus kasutab selle Lymow konto ühendust“).
- **RTK tugijaama vahetused** koos iga seerianumbri 4 viimase märgiga ja sellega, kes vahetuse tegi.
- *(v2.8.1)* **📤 Niidukile saadetud** — iga käsk, mille Toolkit saadab, koos sellega, mis selle saatis, nii et rida „MITTE
  Toolkiti käsul“ saab loendiga kontrollida. Iga muutus selles, mida niiduk teeb, salvestatakse nüüd kohe, kui see
  juhtub (mitte ainult need, mille regulaarne kontroll tabas), niiduki juhtimine Kaugjuhtimise vahelehelt omistatakse
  Toolkitile, niiduki enda ajakava alustatud niitmine nimetatakse iga kord sellisena ja alustamine, millest niiduk
  teatab hetk hiljem, saab järelrea.
- *(v2.8.1)* **Lymow' enda sõnumid** (📲 „Niitmine on alanud…“), read **Hoiatused ja vead salvestatud** ja **Tühista
  niitmised, mida Toolkit ei alustanud: sees/väljas** ning read **😴 Pilveühendus katkestatud, kuni seda vaja läheb / ⏰ Pilveühendus taastatud** koos põhjusega.

Igal real on nii **kuupäev** kui ka kellaaeg.

**Seda hoitakse kettal**, nii et see püsib üle taaskäivituse, uuenduse või lihtsalt brauseri sulgemise —
logi, mida hommikul loed, sisaldab endiselt eilset ööd.

**Salvesta sündmused** lülitab niiduki vea- ja hoiatuskoodid sisse või välja; **kõik muu logitakse
alati** — alustamised, peatumised, dokkimine, Toolkiti enda käsud ja turvatoimingud. v2.8.0 lülitas selle
kõigil ühe korra sisse.
Mööduvaid koode, mis käivitumisel vilguvad (nagu „Asukohateenuse käivituse ajalõpp“), logitakse
säästlikult, et need loendit ei uputaks.

**📋 Kopeeri** haarab selle, mis on ekraanil; **⬇️ Laadi alla (.txt)** salvestab kogu salvestatud logi tekstifailina —
see on ainuke kõige kasulikum asi, mille saad lisada [vearaportile](Reporting-Bugs-and-Security-et).

## RTK logid 🧰

LoRa raadio või GPS-navigatsiooni probleemide jälitamiseks.

- Reaalajas **bitti sekundis** ja **täpsuse** näit päises.
- Valikuline **salvesti**, mis logib GPS-i ja LoRa andmeid koos, **üks rida iga südamelöögi kohta**. See
  jätkab salvestamist **ilma avatud brauserita**.
- Alates versioonist **v1.48.2** küsib Toolkit salvestamise ajal niidukilt **umbes iga 2 sekundi järel**
  tavapärase 30 asemel, kui keegi ei vaata — nii kiiresti, kui niiduk vastab. See on oluline: varem
  näitas logi, kui tihti *Toolkit* küsis, mitte kui tihti *sinu niiduk* teatas, nii et kiiresti teatav
  niiduk nägi välja täpselt nagu aeglaselt teatav. **See kasutab sisselülitatuna märgatavalt rohkem
  andmesidet — lülita see välja, kui oled salvestamise lõpetanud.**
- Sordi seda, filtreeri GNSS-i või LoRa järgi, **📋 kopeeri** see või **ekspordi CSV- või TXT-vormingus** —
  allalaadimine vastab sellele, millisel vahelehel parasjagu oled.
- Iga rida algab veeruga **Mower** — milline masin selle tekitas, nii et mitme masina logid jäävad
  eristatavaks —, millele järgneb **Status**: mida see niiduk sel hetkel tegi (Niidab, Pausil, Sõidab
  laadimisjaama, Laeb, Kaugjuhtimine jne). Olek on kontekst, mida rea ülejäänud osa vajab. Nõrk
  fikseering, kui niiduk seisab räästa all laadimisjaamas, on normaalne; samad numbrid **niitmise** ajal
  on rike, mida jälitad. Mõlemad veerud on ka CSV- ja TXT-allalaadimistes, kus olek on sõnadega välja
  kirjutatud.
- Seejärel näidu aeg ja näidud: fikseeringu kvaliteet niiduki enda lipuna (**Fiks. kval.**) ja Toolkiti otsusena (**Fikseering** — lipp, mida RTK-vastuvõtja värske näit tõstab; väärtus, mida täpsusvalvur hindab) kõrvuti, täpsus, paranduste vanus, LoRa läbilaskevõime kanali kohta, tugijaama olek ja veamäär, **satelliite kokku ja arv sageduste kaupa (L1/L2/L5)**, **signaali-müra suhe sageduste kaupa**, **raadiohäired (CW)** ja **vastuvõtja võimendus (PAG)** kanali kohta ning asukoht.
- Logid, mille salvestasid **enne versiooni v1.41.1**, näitavad samuti mõlemat veergu — olekut salvestati
  alati, seda lihtsalt ei kuvatud. Midagi pole vaja uuesti salvestada.

> Pole kindel, mida mõni veerg tähendab? **📖 sõnastik** (päises versiooni kõrval) määratleb neist iga
> ühe,
> selgitab lahti iga lühendi ja seletab kõiki 113 niiduki vea- ja hoiatuskoodi.

Kui su niiduk kaotab juhuslikult RTK ühenduse ja hulgub ringi, lülita salvesti sisse ja lase sel
töötada — seejärel ekspordi intsidenti ümbritsev ajaaken. Vaata ka automaatset **katkestuste logi**
lehel **[RTK ja ühenduse soojuskaardid](RTK-and-Link-Heat-Maps-et)**, mis püüab katkestused ise kinni,
ilma et sina vaataksid.

## Telemeetria ajalugu ja väljaskannerid 🧰

Niiduki andmete jooksev ajalugu, pluss uurimistööriistad, mis skannivad reaalaja andmeid uute või
tundmatute väljade leidmiseks — nii Toolkit aina kasvab, kui niiduki püsivara muutub. **📋 Kopeeri**
haarab kogu skanni väljundi.

Need on ainult lugemiseks mõeldud vaatlustööriistad. Neid on ohutu käivitada ja need ei muuda niidukis
midagi.

## Mida vearaportiga kaasa saata

1. Sinu **versioon** (näidatud päises).
2. **Sündmuste logi** — **⬇️ Laadi alla (.txt)** — mis katab aja, mil asi valesti läks.
3. Mida ootasid vs mis juhtus, ja millal see juhtus.
4. Kui see puudutab RTK-d/ühendust: **RTK logi eksport**.

> ⚠️ **Enne kuhugi avalikku kleepimist:** need eksportfailid võivad sisaldada sinu **GPS-koordinaate**,
> mis on sinu kinnistu asukoht. Ära kleebi töötlemata kaardi- või asukohaandmeid avalikku
> vearaportisse. Vaata **[Vigadest ja turvaprobleemidest teatamine](Reporting-Bugs-and-Security-et)**.
