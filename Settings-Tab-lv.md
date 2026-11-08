🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Cilne “Iestatījumi”

Viss, ko konfigurējat. Katrai vadīklai šeit blakus ir **?** kursora palīdzība, kas vienkāršā
valodā izskaidro, tieši ko tā dara — ja vērtību var mainīt, tai ir palīdzība.

> **Iestatījumi stājas spēkā, tiklīdz tos veicat**, tāpēc kartes priekšskatījums atjaunojas, kamēr velkat. Tas nozīmē, ka jūs
> nemedījat Saglabāšanas pogu — bet tas arī nozīmē, ka loga atvēršana tikai apskatei mainītu
> lietas. Tāpēc katram iestatījumu logam ir poga **Atcelt**, kas atliek visu atpakaļ tieši tā,
> kā to atradāt, ieskaitot kartes krāsas un pārklājumu slēdžus. **Gatavs** saglabā to, ko mainījāt.

Sākot ar **v1.44.0**, iestatījumi ir sadalīti **sadaļās kreisajā pusē**, nevis vienā garā ritinājumā —
noklikšķiniet uz sadaļas, lai uz to uzreiz pārlektu. Tālrunī sadaļas kļūst par žetonu rindu ekrāna
augšā. Toolkit atceras, kurā no tām bijāt pēdējoreiz.

## 🚜 Kopēt iestatījumus uz citiem pļāvējiem 🧰

Kopē šī pļāvēja Toolkit iestatījumus uz **vienu citu pļāvēju vai visiem uzreiz** — lai darbinātu
vairākas mašīnas vienā kartē, jūs iestatāt vienu un iekopējat to, nevis atkārtojot darbu.

Atzīmējiet, kas tiek pārvietots:

| | |
|---|---|
| **Zonu un pļaušanas iestatījumi** | katras zonas precizitātes ierobežojumi, savienojuma aizsarga režīmi un pļaušanas iestatījumi (augstums, pļaušanas ātrums, asmeņi, raksts, atstarpes, perimetrs), plus jūsu globālie pļaušanas iestatījumi |
| **Drošība, aizsargi, karšu krāsu joslas un svaigums** | viss panelis «Brīdinājumi un kļūdas» (ieskaitot to pļaušanu atcelšanu, ko nav sācis Toolkit), plus karstuma kartes joslu sliekšņi un svaiguma dienu sliekšņi — atspējots (pelēks), kamēr ieslēgts **Vienādi iestatījumi visiem pļāvējiem**, jo visiem pļāvējiem jau ir vienādi iestatījumi |
| **Kanāla braukšanas iestatījumi** | šķēršļu režīms, kanāla mehānisma augstums, riteņu pacelšana |
| **Satelīta attēla izlīdzināšana** | attēla nobīde, ko ievilkāt vietā |

**Pārbaudīt, kas tiks kopēts** rāda plānu, pirms to apstiprināt. Nekas netiek nosūtīts nevienam pļāvējam — pļāvējs,
kas nav savienots, iestatījumus paņem nākamreiz, kad savienojas. Uzlādes stacija, tālvadības savienojums, pierakstīšanās,
pļaušanas vēsture un pārklājums nekad netiek kopēti, tāpat kā ierakstītais karstums vai nopļautais krāsojums: tie ir tas,
ko katra mašīna patiešām izmērīja.

Zonu iestatījumi sakrīt pēc zonas, tāpēc pļāvējiem jābūt vienā kartē.

## 🩹 Brīdinājumi un kļūdas 🧰

Lielā funkcija un iemesls, kāpēc daudzi cilvēki instalē Toolkit. Tā fonā vēro pļāvēja statusu
*un* tā kļūdu kodus un automātiski iesaistās — notīra kļūmes, pauzē
sliktas GPS gadījumā, turpina, kad lietas atkopjas. Tā nekad nemaina to, ko pļāvējs *konstatē*; tā izlemj,
kas notiek tālāk.

*(v1.46)* **Katrai kļūmei ir savs slēdzis un savs restartēšanas mēģinājumu skaits**, sagrupēti pēc tās
mašīnas daļas, no kuras tā nāk. Atveriet kategoriju, lai redzētu, ko katra kļūme nozīmē, un izvēlieties, ko
Toolkit ar to dara. **Izslēgta** kļūme netiek ignorēta — pļāvējs joprojām apstājas un jūs joprojām
tiekat brīdināts; tas vienkārši netiek jūsu vietā restartēts.

**Dažas kļūmes vienmēr prasa jūs** — pacelts, sasvērts, nedrošs kritums, ārpus robežām. Toolkit nesūta
pļāvējam pilnīgi neko, kamēr kāda no tām ir aktīva.

Tas darbojas tikai tad, kamēr Toolkit darbojas, tieši tāpēc pastāvīgi ieslēgtais pakalpojums ir svarīgs.

Šeit atrodas arī **🛟 Pacelt mehānismu, lai atbrīvotos** — asmeņu iestrēgšanas, iestrēguša pļāvēja vai riteņu
buksēšanas gadījumā tas paceļ mehānismu, turpina un pēc tīra piegājiena atgriežas jūsu augstumā, ar mēģinājumu ierobežojumu.

**🏠 Kļūdas gadījumā pļāvējs atgriežas stacijā** ir arī šeit. Tas ir iestatījums **pašā pļāvējā** —
tas pats, kas ir oficiālajā Lymow lietotnē — parādīts un iestatīts šeit, lai abas lietotnes vienmēr saskan. Praksē tas
apiet automātisko turpināšanu: pļāvējs dodas mājās dažu sekunžu laikā pēc kļūdas, ilgi pirms automātiskās turpināšanas
gaidīšana ir beigusies. Izslēdziet to, ja labprātāk vēlaties, lai Toolkit apturēto pļāvēju iedarbina turpat, kur tas ir.

**🚫 Atcelt pļaušanu, ko nav sācis Toolkit** *(v2.8.1, pēc noklusējuma izslēgts)* dažu sekunžu laikā pārtrauc
jaunu pļaušanu, kas sākta manuāli no oficiālās lietotnes, ar pļāvēja pogu vai no cita Toolkit, un **Pēc atcelšanas**
nosūta pļāvēju uz staciju vai atstāj to tur, kur tas apstājās. Pļaušana, ko sācis šis Toolkit, turpināšana pēc
uzlādes un pļaušana, ko sācis oficiālajā lietotnē izveidots grafiks, nekad netiek atcelta.

**⚙️ Vienādi iestatījumi visiem pļāvējiem** *(v2.8.1)* atrodas šī paneļa augšā, ja jūsu kontā ir vairāk nekā viens
pļāvējs. **Ieslēgts:** viens «Brīdinājumi un kļūdas» iestatījumu komplekts visiem pļāvējiem — kļūmju apstrāde,
automātiskā turpināšana, mehānisma pacelšana iestrēguša pļāvēja atbrīvošanai, to pļaušanu atcelšana, ko nav sācis
Toolkit, pļāvēja paša funkcija «kļūdas gadījumā atgriezties stacijā», RTK un savienojuma aizsargi un karstuma kartes
(cilne «Karte» ⚙️), RTK paraugu un uzlādes žurnāli, «Ierakstīt notikumus» un svaiguma dienu skaits — ieskaitot arī
vēlāk pievienotu pļāvēju. Pirms ieslēgšanas tiek prasīts apstiprinājums, un visi pļāvēji pārņem ekrānā redzamā
pļāvēja iestatījumus. **Izslēgts:** katram pļāvējam ir savi; pļāvēji tiek rādīti sarakstā — pieskarieties tiem,
kurus maināt, un **Saglabāt** katram no tiem piemēro redzamos iestatījumus (panelis norāda, ja izvēlētie pļāvēji
ir iestatīti atšķirīgi). Katra saglabāšana nosauc pļāvējus, kuriem tā bija paredzēta, un tā tiek ierakstīta katra
pļāvēja notikumu žurnālā. Tie ir šī Toolkit iestatījumi: cita instalācija (Home Assistant pievienojumprogramma,
cits dators) patur savus.

👉 Pilns apraksts, katra opcija un tas, ko tas apzināti nedarīs:
**[Drošības aizsargi un automātiskā atkopšana](Safety-Guards-and-Auto-Recovery-lv)**

## 💾 Kartes — dublēšana un atjaunošana ✅

Dublējiet savu pašreizējo karti, **nosauciet** savas rezerves kopijas, **atjaunojiet** saglabātu karti un **kopējiet karti
starp diviem pļāvējiem**, kuriem ir kopīga RTK bāze. Rezerves kopijas ir mākoņa atjaunošanas punkti, tāpēc jūs varat
tās atjaunot tajā pašā pļāvējā vai citā, kas jums pieder.

👉 **[Kartes, zonas un rezerves kopijas](Maps-Zones-and-Backups-lv)**

## 💾 Iestatījumi — rezerves kopija un atjaunošana 🧰 *(v2.14.0)*

Pārceliet Toolkit uz citu datoru vai platformu (Windows, Mac, Linux, Docker vai Home Assistant pievienojumprogrammu),
neiestatot to no jauna.

- **Lejupielādēt iestatījumus** saglabā vienu failu ar visiem jūsu veiktajiem iestatījumiem — preferencēm, «Brīdinājumi un kļūdas»,
  grafikiem, katras zonas pļaušanas iestatījumiem, pļaušanas leņķa nobīdi, kanāla iestatījumiem, atrašanās vietām, RTK bāzu nosaukumiem,
  satelīta attēla izlīdzināšanu un jūsu Home Assistant izvēlēm — plus to, ko rāda karte: nopļauto krāsojumu, svaiguma ierakstu
  un RTK un savienojuma karstuma kartes. Jūsu pierakstīšanās, paroles un marķieri tajā nekad nav iekļauti.
- Jaunajā Toolkit **pierakstieties ar to pašu metodi kā iepriekš** (e-pasts, Google vai Apple — jūsu attālās piekļuves adrese
  seko jūsu kontam), pēc tam **Atjaunot no faila**. Toolkit parāda, ko fails mainīs un vai tā pļāvēji ir šajā kontā,
  saglabā jūsu pašreizējo iestatījumu kopiju, ieraksta faila iestatījumus un pēc tam pārbauda katru vērtību.
- **Iestatījumi pirms atjaunošanas** lejupielādē šo kopiju, tāpēc atjaunošanu var atsaukt, atjaunojot to.
- Atjaunošana gaida, kamēr pļāvējs pļauj vai notiek vairāku gājienu vai vairāku karšu pļaušana.
- Vispirms izslēdziet veco Toolkit: divi Toolkit vienā kontā sacenšas par attālās piekļuves adresi.

## 🛰 Multiple RTK 🧰 *(v2.7.1)*

Dārzam ar **vairāk nekā vienu RTK bāzes staciju**. Nosauciet katru bāzi un piešķiriet katru saglabāto karti
tai bāzei, pret kuru tā uzmērīta, lai kartes atjaunošana piesaistītu pareizo bāzi, pirms pļāvējs sāk pļaut, un tā
pozīcija un karstuma kartes salāgotos — vienmēr tikai tad, kad pļāvējs ir savā stacijā *(v2.8.0)*. Katrai bāzei ir arī
savs satelītattēla salāgojums: nospiediet **Salāgot attēlu** pie katras bāzes vienreiz katram attēlu pakalpojumu sniedzējam
*(v2.8.0)*. Dārzam ar vienu bāzi tas nekad nav vajadzīgs.

👉 **[RTK un savienojuma karstuma kartes](RTK-and-Link-Heat-Maps-lv)**

## 📷 Kamera — signāla līmeņi 🧰

Kad tiešraides kamera zaudē attēlu, tā pati atkal pieslēdzas, un Auto pats pārslēdzas starp WiFi un 4G. Līmeņus, kas vada abus, iestatāt šeit, **katram pļāvējam**, un tie tiek saglabāti pašā Toolkit, tāpēc katrs pārlūks un ierīce, no kuras pierakstāties, izmanto tos pašus līmeņus un atjauninājums tos saglabā. Noklusējuma vērtības ir tieši tas, ko Toolkit darīja pirms šiem regulatoriem.

- **Tikai WiFi — pieslēgties atkal, kad WiFi signāls ir vismaz** (noklusējums -70 dBm). Pazeminiet to uz -95 dBm, ja jūsu pļāvējs daļā dārza strādā ar vāju signālu un kamera tur nekad neatgriezās pati.
- **Pirms katra 4G mēģinājuma gaidīt minimālo 4G signālu** (pēc noklusējuma izslēgts: zaudēto 4G attēlu mēģina vēlreiz katras 5 sekundes). Ieslēdziet, lai katrs mēģinājums gaidītu parādītā slīdņa 4G līmeni.
- **Auto — pamest WiFi uz 4G pēc**: **Zaudētie kadri** (noklusējums, 5 sekundē attiecībā pret attēla normālo ātrumu) vai **WiFi signāls (dBm)**. Katra izvēle rāda savu slīdni. Attēls zem 3 kadriem sekundē vienmēr ir iemesls pārslēgties.
- **Auto — atpakaļ uz WiFi, kad WiFi signāls ir vismaz** (noklusējums -70 dBm). Tas vienmēr paliek vismaz 5 dBm virs aiziešanas līmeņa, lai Auto nevarētu lēkāt šurpu turpu; Toolkit to pasaka, kad pārvieto vienu no tiem, lai saglabātu atstarpi.

Tiešraides rinda virs slīdņiem rāda pļāvēja pašreizējo WiFi un 4G signālu un, kamēr darbojas Auto WiFi attēls, tā kadru ātrumu un zaudētos kadrus, tāpēc līmeni izvēlaties ar īsto skaitli acu priekšā. **Atjaunot noklusējumu** atgriež vienu pļāvēju uz uzvedību pirms 2.1.5. dBm ir signāla stiprums: tuvāk 0 ir stiprāks, -65 dBm stiprs, -95 dBm ļoti vājš.

## 🌍 Konts ✅

Pierakstieties no **jebkura reģiona** — ASV, Eiropas, Sidnejas, Honkongas, Singapūras — un galvenē ir poga **Izrakstīties**:
**Izrakstīties šajā ierīcē**, lai mainītu reģionu vai kontu, vai **Izrakstīties visās ierīcēs**
*(v2.8.0)*, lai uzreiz beigtu visas jūsu Lymow konta sesijas — oficiālo lietotni katrā tālrunī, katru
Toolkit un Home Assistant papildinājumu. Pēc tam visi pierakstās no jauna ar jūsu paroli. Ja jūsu pļāvējs neparādās sarakstā,
gandrīz vienmēr pie tā ir vainīgs reģions. Sk. **[Pirmā palaišana un pierakstīšanās](First-Run-and-Sign-In-lv)**.

## 💡 Gaismas 🧰

Sadaļa **Gaismas** (līdz v2.7.2 saukta par *Nakts gaismas*) vada divas atsevišķas pļāvēja
gaismas: **lukturi**, ar ko tas brauc naktī, un sarkanos/zaļos **indikatoru LED** uz tā korpusa.

### 🌙 Naktī braukt ar gaismām

Tas ir pļāvēja paša lukturu režīms **“Headlight Mode”** (tas pats iestatījums, kas Lymow lietotnē), iestatāms no šejienes.
Toolkit ieraksta laika logu **pļāvējā**, pārbauda, ka pļāvējs to pieņēmis, un pēc tam pļāvējs
to izpilda pats — neatkarīgi no tā, vai Toolkit ir atvērts. *(v2.7)*

Izvēlieties **Režīmu**:

- **Fiksēti laiki** — jūsu iestatītie No un Līdz.
- **No saulrieta līdz saullēktam** — aprēķina katru dienu no pļāvēja paša pozīcijas (tā kartes sākumpunkta vai
  pēdējās GPS pozīcijas), jo pļāvējam nav dienasgaismas sensora. **Rezerve** pievieno tumsas minūtes
  abās pusēs: logs atveras tik minūtes pirms saulrieta un aizveras tik minūtes pēc
  saullēkta (20–30 nosedz krēslu un rītausmu). Panelis rāda šodienas aprēķināto saulrietu, saullēktu un laika logu.

Abos gadījumos gaismas ieslēdzas **tikai tad, kamēr pļāvējs patiešām pļauj vai brauc** laika loga
ietvaros — nekad, kamēr tas gaida, uzlādējas vai stāv stacijā. **Braukšana atpakaļ uz staciju skaitās kā
braukšana**: pļāvējs pats ieslēdz gaismu visam ceļam mājās, jo tieši tad tam jāredz
stacijas QR kods, un gaisma izslēdzas, tiklīdz tas ierodas.

Pļāvējs savu laika logu glabā pēc UTC pulksteņa; Toolkit to pārrēķina no jūsu Toolkit **laika joslas**
(nākamā sadaļa) ierakstīšanas dienā un ieraksta no jauna, kad to maina vasaras laiks. Rinda
**Glabājas pļāvējā** zem grafika rāda, kas pļāvējā patiešām glabājas, jūsu laikā, un
pasaka, ja ierakstīšana nav apstiprināta. Grafika izslēgšana dzēš tikai to laika logu, ko ierakstīja
Toolkit; Lymow lietotnē iestatīts logs paliek neskarts.

Atzīmējiet **Iekļaut indikatoru LED**, lai korpusa LED (zemāk) ieslēgtos šajās pašās nakts gaismas
stundās, kamēr pļāvējs strādā — to dara Toolkit, tāpēc tam ir jādarbojas.

**Manuāls** luktura pieskāriens to pārslēdz uzreiz — uz kameras vai **[Pārskatā](Overview-Tab-lv)**.

### 💡 Indikatoru LED *(v2.7.3)*

Pļāvēja sarkanie un zaļie **korpusa statusa LED** — tas, ko Lymow lietotne sauc par **Vehicle LED**.
Slēdzis tos **ieslēdz vai izslēdz** un vienmēr rāda stāvokli, ko ziņo pats pļāvējs, tāpēc izmaiņas
šeit parādās arī oficiālajā lietotnē. Izslēgts tos tur tumšus; ieslēgts tos iededz. Izmantojiet **Iekļaut
indikatoru LED** sadaļā *Naktī braukt ar gaismām* (augstāk), ja vēlaties tos ieslēgt tikai savās nakts
gaismas stundās. **Flotes režīmā** izvēlieties pļāvēju no sadaļas atlasītāja — katra pļāvēja LED ir savas.

## 🕐 Laika josla 🧰

**Iestatiet to agri — tā ietekmē daudz vairāk, nekā izskatās.** Viena josla nosaka katru laiku,
ko Toolkit jums *rāda*, un katru laiku, kad tas *rīkojas*:

- žurnāla un notikumu laikspiedolus
- **[pļaušanas kalendāru](Calendar-and-Scheduling-lv)** — ieskaitot to, kurā dienā katra pļaušana iekrīt
- laikus, kad izpildās jūsu **grafiki**
- iepriekš minēto nakts gaismas logu No/Līdz
- laiku, kad tiek instalēti automātiskie **[atjauninājumi](Updating-lv)**

Iestatiet to uz joslu, kurā atrodas jūsu **pļāvējs**. Tā ne vienmēr ir tā tālruņa vai datora josla,
kurā jūs gadās skatīties Toolkit, un tā nav mašīnas josla, kas to darbina —
NAS vai serveris ļoti bieži ir iestatīts uz UTC.

### Pļāvēju pulksteņi *(v2.14.9)* ✅

Zem joslas izvēles **Pļāvēju pulksteņi** uzskaita katru pievienoto pļāvēju ar tā programmaparatūru un laika joslu, kuru tas tur
saviem grafikiem, nakts gaismām un «Uzlāde un turpināšana» stundām. Tas ir **viens iestatījums, kas ir kopīgs ar oficiālo Lymow lietotni**:
izvēlieties joslu šeit (vai piešķiriet pļāvēja atrašanās vietai savu joslu), un Toolkit to ieraksta pļāvējā, tāpēc lietotne to
rāda; iestatiet joslu lietotnē, un pļāvējam tā ir, tāpēc Toolkit to rāda un izmanto. **Iestatīt tagad** uzreiz ieraksta šeit izvēlēto
joslu. Pļāvēja programmaparatūra **v2.1.51.2 un jaunāka** tur joslu pēc nosaukuma un vasaras laiku pielāgo pati;
vecāka programmaparatūra tur fiksētu nobīdi no UTC, kuru Toolkit izlabo katrā vasaras laika maiņā. Oficiālajā lietotnē izveidotie
grafiki [Kalendārā](Calendar-and-Scheduling-lv) parādās tajā laikā, kad pļāvējs tos patiešām izpilda.

**Ņemt vērā vasaras laiku** — atstājiet to **ieslēgtu**, un pulkstenis kustas līdz ar gadalaikiem tā,
kā to dara jūsu reģions, tāpēc plkst. 8:00 vakarā paliek plkst. 8:00 vakarā vasarā un ziemā. Izslēdziet to, un
Toolkit visu gadu tur vienu nobīdi no UTC: Ņujorka paliek uz UTC−05:00 pat jūlijā. Panelis
rāda nobīdi, uz kuras tas ir tieši tagad, un brīdina jūs, kad fiksēta nobīde ir aizdreifējusi stundu
prom no jūsu reģiona pulksteņiem.

## 🔋 Uzlāde un turpināšana ✅

Divi slēdži, abi ir īsti pļāvēja iestatījumi — arī oficiālā lietotne redz katru izmaiņu. Pļāvējs piemēro Netraucēt
stundas neatkarīgi no tā, vai Automātiskā uzlāde un turpināšana ir ieslēgta vai izslēgta (oficiālā lietotne dara tāpat), tāpēc katrs
slēdzis ir neatkarīgs *(v2.12.1)*.

- **Automātiskā uzlāde un turpināšana** (slēdzis) — oficiālās lietotnes slēdzis Uzlāde un turpināšana. Ieslēgts: pļāvējs dodas uz
  staciju uzlādēties pie jūsu atgriešanās līmeņa un atkal izbrauc pabeigt pļaušanu, tiklīdz sasniedz jūsu turpināšanas līmeni,
  Netraucēt stundu ietvaros. Izslēgts: tas pļauj, līdz akumulators ir zems, un paliek stacijā, un arī Toolkit to nekad nesūta atkal ārā.
- **Netraucēt** (slēdzis) — oficiālās lietotnes Netraucēt. Ieslēgts: pļaušanu var sākt tikai starp **Sākuma laiku** un
  **Beigu laiku** (jūsu vietējā laikā; lietotne tās pašas stundas rāda pretēji) — ārpus tām netiek sākta neviena pļaušana,
  ne no Toolkit, ne no tā grafikiem, ne no oficiālās lietotnes, un pēc uzlādes pļāvējs atkal izbrauc tikai to ietvaros. Stundas
  var šķērsot pusnakti (06:00 līdz 23:00 atstāj 23:00–06:00 klusu). Izslēgts: pļaušanu var sākt jebkurā stundā — Toolkit
  ieraksta pļāvējā tos pašus Sākuma un Beigu laikus, ko oficiālā lietotne ieraksta, kad Netraucēt ir izslēgts.
- **Atgriezties stacijā pie** / **Turpināt pēc uzlādes līdz** — 5–95% ar 5% soli; turpināšanas līmenis vienmēr ir virs atgriešanās līmeņa.
- **Stundas** *(v2.12.0)* — **Fiksēti laiki** = Sākuma laiks un Beigu laiks, kā jūs tos iestatāt. **Saule un rasa (automātiski)** =
  Toolkit katru dienu aprēķina stundas pēc pļāvēja pozīcijas un ieraksta tās pļāvējā, tāpēc tās saglabājas arī tad, kad
  Toolkit ir aizvērts. **Sākt pļaušanu**: noteikts skaits **Minūtes pēc saullēkta** vai **Kad rasa ir nožuvusi** pēc
  laika prognozes. **Beigt pļaušanu**: **Saulrietā** (mīnus **Minūtes pirms saulrieta**) vai **Kad sāk veidoties rasa** pēc
  prognozes — sausā vakarā tas var būt krietni pēc tumsas iestāšanās. Prognozes izvēle vispirms lūdz jūsu piekrišanu kopīgot jūsu
  pļāvēja **apkārtni** (tā pozīciju, noapaļotu līdz aptuveni 11 km, nekad precīzu vietu) ar bezmaksas laikapstākļu pakalpojumu
  Open-Meteo; prognoze tiek pieprasīta tikai pēc jūsu piekrišanas, ik pēc 3 stundām un katru dienu, un **Pārtraukt kopīgošanu** to beidz. Ja
  prognozi tajā dienā nevar iegūt, stundas nosaka saullēkts + jūsu minūtes un saulriets, un statusa rinda to pasaka.
  Statusa rinda rāda šodienas stundas, saullēktu un saulrietu, kad rasa nožūst un kad sāk veidoties, un to, vai pļāvējs
  tās apstiprināja.

Panelis rāda to, ko ziņo pats pļāvējs. **Saglabāt** gaida, līdz pļāvējs ir paziņojis savu pašreizējo iestatījumu,
nosūta visu iestatījumu un pēc tam pasaka, vai pļāvējs to apstiprināja. Toolkit ievēro tās pašas stundas, kad
pēc uzlādes sūta pļāvēju atkal ārā. Ja laiki Lymow lietotnē kādreiz izskatās pelēkoti, iestatiet tos vēlreiz.

## 🌐 Valoda 🧰

**Rādīt Toolkit** vienā no 17 valodām: angļu (ASV), angļu (Lielbritānijas), holandiešu, vācu, franču,
spāņu, dāņu, somu, zviedru, čehu, slovāku, ungāru, igauņu, latviešu, lietuviešu, itāļu
un portugāļu. Katra cilne, palīdzības kursors, ziņojums un wiki saites tam seko, un datumi un laiki tiek
rakstīti tā, kā tos raksta jūsu valoda.

Izvēle tiek **saglabāta serverī**, tāpēc tā ir standarts visai instalācijai — katra
pārlūkprogramma, tālrunis un Home Assistant panelis, kas atver Toolkit, rāda vienu un to pašu valodu. To varat
izvēlēties arī pierakstīšanās ekrānā, pirms esat pierakstījies. Tās maiņa pārlādē lapu.

Tulkojumus pārskata īpašnieki kopienā. Ja frāze skan nepareizi, izmantojiet **Ieteikt
labāku formulējumu** valodas panelī — tas atver iepriekš aizpildītu ziņojumu ar attiecīgo tekstu.

## 📏 Mērvienības ✅

**Impēriskās vai metriskās** visam, kas tiek parādīts — precizitāte jardos vai metros, platība, pļaušanas
augstums un tā tālāk.

## ⚙️ Pļaušanas opcijas ✅

Īsti pļāvēja iestatījumi, katrs rāda **to, uz ko jūsu pļāvējs pašlaik ir iestatīts**, lai jūs varētu tos salīdzināt
ar oficiālo lietotni.

| Iestatījums | Ko tas dara |
|---|---|
| **Pļaut lietū** | Vai pļāvējs pļaus lietū. Kad tas ir izslēgts un tiek konstatēts lietus, pļāvējs atgriežas stacijā un jūs saņemat paziņojumu — un grafiks, kas izpildās lietus laikā, nesāks pļaušanu. |
| **Uzlādes stāvbremze** | Stāvbremze stacijai: **Ieslēgts** bloķē pļāvēja riteņus, kamēr tas uzlādējas, lai tas nevarētu aizripot vai tikt nostumts no uzlādes kontaktiem. **Izslēgts** atstāj tos brīvus. *(Pirms v1.48.1 saukta par “Charging lock”.)* |
| **Ceļš atpakaļ uz staciju** | Ceļš mājās. **Tiešais ceļš** brauc taisni atpakaļ pāri zālienam; **Pa perimetru** tā vietā iet gar zonas malu — garāk, taču tas turas pie robežas. *(Jaunums v1.48.1.)* |
| **Ignorēt nezāles un jaunos kociņus pārvietojoties** | Oficiālās lietotnes slēdzis *(v2.12.0)*: ar ieslēgtu viedo šķēršļu apbraukšanu **Ieslēgts** ļauj pļāvējam braukt cauri nezālēm un tieviem jaunajiem kociņiem, nevis tos apbraukt; **Izslēgts** uzskata tos par šķēršļiem. Glabājas pļāvējā; tiek rādīts tikai tad, kamēr šķēršļu apbraukšana ir «Viedā». |

Visi trīs tiek glabāti **pļāvējā**, tāpēc tie attiecas arī uz plānotajām pļaušanām un uz pļaušanām, kas sāktas no
oficiālās lietotnes. Kad kādu maināt, Toolkit to nolasa atpakaļ no pļāvēja un ziņo par to kā
saglabātu tikai tad, kad pļāvējs to apstiprina.

> **Novērsts v1.48.1:** jebkurš no šiem iestatījumiem, kura vērtība ir “nulle” — **Pļaut lietū → Izslēgts**,
> **Uzlādes stāvbremze** un **Pa perimetru** — tika izmests ceļā uz pļāvēju, kas
> pēc tam paturēja to, kas tam jau bija. To izvēle šķita darbojamies un nemainīja neko. Tagad tie stājas
> spēkā pareizi.

Nolaižamie saraksti vairs nerāda “Select…” — katrs sākas ar jūsu pļāvēja īsto iestatījumu. Kamēr pļāvējs
nav ziņojis kādu, vadīkla gaida, nevis rādot vērtību, ko tā nav apstiprinājusi.

## 📱 Tālruņa piekļuve un paziņojumi 🧰

Bezmaksas drošs savienojums, lai sasniegtu Toolkit no jebkuras vietas — **nav jāizveido konts, nav jākonfigurē
maršrutētājs, nav portu pāradresācijas** — plus **QR kods**, lai to pievienotu sava tālruņa sākuma ekrānam kā
lietotni.

Adrese ir **pastāvīga**: tā paliek tā pati pēc pļāvēja vai Toolkit restartēšanas, un
tā ir **pārbaudīta, ka patiešām savienojas, pirms tiek parādīts QR**, tāpēc jūs nekad neskenējat mirušu saiti.

👉 **[Tālpiekļuve un jūsu tālrunis](Remote-Access-and-Phone-lv)** — ieskaitot to, ko tā nozīmē
drošībai un kā to izslēgt.

**Push paziņojumi** atrodas tajā pašā sadaļā: paziņojumi bloķēšanas ekrānā bez lietotnes un bez Home
Assistant, caur paša tālruņa pārlūku, bez maksas. Ieslēdziet tos no tālruņa: atveriet Toolkit no tā
https ārpusmājas saites, pievienojiet to sākuma ekrānam (viens pieskāriens Android; divi pieskārieni iPhone, parādīti lapā)
un nospiediet **Ieslēgt šajā tālrunī**. Tās pašas ziņas un tas pats saraksts **Kuri paziņojumi** kā
Home Assistant kanālam; vienlaikus viens kanāls. Pilna lapa: **[Push paziņojumi](Push-Notifications-lv)**.

**Paša Lymow paziņojumi** *(v2.8.1)*: ziņojumi, ko saņem oficiālā lietotne (pļaušana sākta, lietus, uzlādes
kļūmes), pienāk pa to pašu kanālu, viens par katru notikumu. Tur redzamais **Paziņojumu līmenis** ir oficiālās
lietotnes iestatījums katram pļāvējam; Toolkit to patur iestatītu uz **Visi**, un tas ir bloķēts, jo Toolkit arī
pamostas un rīkojas pēc šiem ziņojumiem. To, kas nonāk jūsu tālrunī, jūs joprojām izvēlaties sadaļā **Kuri paziņojumi**.

**Vienmēr uzturēt savienojumu** *(v2.8.1, sadaļā «Savienojums»)*: slēdzis, pēc noklusējuma
izslēgts. Kad pļāvējs minūti ir stāvējis un nav nekā, ko ierakstīt, Toolkit atvienojas no Lymow mākoņa, tāpat kā
aizvērta oficiālā lietotne, un atkal pieslēdzas tajā brīdī, kad Lymow ziņo, ka pļāvējs sāka, turpināja vai apstājās
kļūdas dēļ, kā arī tad, kad atverat lapu, nosūtāt komandu, pirms Toolkit grafika un kameras lietošanai. Ieslēgts =
savienojums tiek uzturēts visu diennakti, kā agrāk. Skatiet **[Papildu dati](Advanced-Data-Tab-lv)** → Mākoņa datplūsma.

**Tīkla prioritāte** *(v2.8.6, sadaļā «Savienojums»)*: paša pļāvēja iestatījums katram
pļāvējam, tas pats, kas oficiālās lietotnes Settings → Network → Network Priority. **Priekšroka WiFi**: pļāvējs
izmanto Wi-Fi, kad tas ir pieejams, un pats pārslēdzas uz 4G, ja Wi-Fi pazūd. **Priekšroka 4G**: tas vienmēr
izmanto mobilos datus, kad 4G ir pieejams — var tikt piemērota maksa par mobilajiem datiem. Toolkit pirms
pārslēgšanas jautā un paziņo, kad pļāvējs to ir apstiprinājis.


## 🌱 Svaiguma sliekšņi 🧰

Cik dienas, pirms zona kļūst oranža, un cik, pirms tā kļūst sarkana. Aprakstīts
**[Kalendārs un plānošana](Calendar-and-Scheduling-lv)**.

## 🛰 RTK precizitāte un savienojuma ierobežojumi 🧰

Cik precīzai jābūt GPS pozīcijai, pirms Toolkit pauzē pļāvēju, un ko dara pārtrūcis radiosavienojums —
abus var iestatīt **katrai zonai vai kanālam**, ne tikai globāli, plus katram “izlaist stacijas tuvumā”
attālums. Šīs vadīklas atrodas kartes **Precizitātes karte (🛰)** un **Savienojuma karte (📡)**
iestatījumos, kur varat redzēt un atlasīt zonas.

👉 **[RTK un savienojuma karstuma kartes](RTK-and-Link-Heat-Maps-lv)**

## 🔑 Paneļa parole

Parole, kas aizsargā pašu tīmekļa lapu — atsevišķa no jūsu Lymow konta. Tā ir tā, kas
liedz jebkuram citam jūsu tīklā (vai internetā, ja iespējojāt tālvadības savienojumu)
vadīt jūsu pļāvēju. Izvēlieties stipru.

## 🔔 Atjauninājumi ✅

Jaunums **v1.44.0**. Pasaka jums, kad iznākusi jauna versija, un operētājsistēmās Windows, macOS un Linux var
to jums instalēt.

| Vadīkla | Ko tā dara |
|---|---|
| **Meklēt atjauninājumus** | Skatīt tieši tagad, nevis gaidīt nākamo plānoto pārbaudi |
| **Cik bieži** | Stundas, dienas, reizi nedēļā, reizi mēnesī — vai nekad |
| **Instalēt atjauninājumus automātiski** | Pēc noklusējuma izslēgts. Instalē zemāk iestatītajā laikā |
| **Instalēt plkst.** | Diennakts laiks automātiskajām instalācijām — izvēlieties tādu, kad pļāvējs parasti ir stacijā |
| **Atgriežamā versija** | Atgriezieties pie agrākas versijas (tikai v1.44.0 un jaunākas) |

Tas **nekad neinstalē, kamēr pļāvējs strādā** — ja **kaut viens** konta pļāvējs pļauj, ir pauzē,
dodas uz staciju vai atgriežas, atjauninājums gaida, līdz visi ir stacijā vai dīkstāvē, nevis izlaiž dienu
(kopš v2.8.1 — visi pļāvēji, ne tikai ekrānā redzamais).

**v2.8.1 vienreiz ieslēdz automātiskos atjauninājumus katrā instalācijā** (šeit iestatītajā laikā, kad visi
pļāvēji ir dīkstāvē), par to paziņojot; izslēdziet to šeit, un tas paliks izslēgts. Linux un macOS sistēmā
atjauninājums vispirms instalē jaunās versijas pakotnes un tikai tad aizstāj jebkuru failu.

**Instalēt plkst.** darbojas pēc jūsu iepriekš minētās sadaļas **Laika josla**, nevis pēc
mašīnas pulksteņa, kas to darbina — NAS vai serveris ļoti bieži ir iestatīts uz UTC. Novērsts v1.45.0.

Vidē **Docker** un **Home Assistant** Toolkit nevar aizstāt pats sevi, tāpēc tā paša automātiskās instalēšanas
vadīklas tur ir paslēptas: Docker atjaunojas ar `docker compose pull` (cilnē «Atjauninājumi» ir soli pa solim
instrukcija **Ieslēgt automātiskos atjauninājumus** ar Watchtower, v2.8.1), bet Home Assistant vidē Toolkit
pievienojumprogrammai ieslēdz paša Home Assistant **Auto update** un **Watchdog** (v2.8.1) un rāda abus
slēdžus šeit.

Tiek piedāvāti tikai īsti laidieni; testa būvējumi nekad netiek reklamēti. Pārbaude jautā GitHub publiskajai
laidienu lapai, kāda ir jaunākā versija — nekas par jums vai jūsu pļāvēju netiek nosūtīts, un jūs to varat
pilnībā izslēgt.

Docker un Home Assistant rāda paziņojumu, taču tiek atjaunināti savā veidā — sk.
**[Atjaunināšana](Updating-lv)**.

## Neatrodat kādu iestatījumu?

Dažas lietas atrodas tur, kur tās lietojat, nevis sadaļā Iestatījumi:

| Ko meklējat | Tas ir šeit |
|---|---|
| Pļaušanas augstums, ātrums, raksts, leņķis, atstarpes, pļaušanas secība | **Pļaušanas iestatījumi** kartē — **[Pļaušanas iestatījumi](Cutting-Settings-Explained-lv)** |
| Katras zonas asmeņu ātrums, katras zonas RTK ierobežojumi | Kartes pārklājumu iestatījumi — **[RTK karstuma kartes](RTK-and-Link-Heat-Maps-lv)** |
| Nopļautā krāsojuma krāsa un notīrīšana | Pārklājumu rinda kartē — **[Pārskats](Overview-Tab-lv)** |
| Kameras Wi-Fi/4G izvēle | **[Cilne “Tālvadība”](Remote-Tab-lv)** |
| Kameras signāla līmeņi — atkalpieslēgšanās līmenis, 4G minimums, kad Auto aiziet un atgriežas | Sadaļa **Kamera** iepriekš |
| Grafiki | **[Kalendārs](Calendar-and-Scheduling-lv)** |
