🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt) · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · [🇵🇱 Polski](Safety-Guards-and-Auto-Recovery-pl) · [🇭🇷 Hrvatski](Safety-Guards-and-Auto-Recovery-hr) · [🇸🇮 Slovenščina](Safety-Guards-and-Auto-Recovery-sl) · [🇳🇴 Norsk bokmål](Safety-Guards-and-Auto-Recovery-nb) · [🇲🇾 Bahasa Melayu](Safety-Guards-and-Auto-Recovery-ms) · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Drošības aizsargi un automātiskā atkopšana

🧰 **Pieejams tikai Toolkit.** Tas darbojas fonā, vēro gan pļāvēja **statusu**, gan tā
**kļūdu un brīdinājumu kodus**, un iejaucas automātiski — apturot pļaušanu, kad apstākļi kļūst
slikti, un notīrot kļūmes un turpinot pļaušanu, kad tie ir ikdienišķie viltus trauksmes signāli.

Visu to konfigurējiet sadaļā **[Iestatījumi](Settings-Tab-lv)**. Katrai iespējai ir **?** uzvedne, kas to izskaidro
vienkāršā valodā, un katru daļu var ieslēgt vai izslēgt atsevišķi. Ja ir vairāk nekā viens pļāvējs,
**Vienādi iestatījumi visiem pļāvējiem** sadaļas «Brīdinājumi un kļūdas» augšā *(v2.8.1)* piešķir visiem pļāvējiem vienu
šo iestatījumu kopu; ja tas ir izslēgts, pļāvējus, kurus maināt, izvēlaties no saraksta, un katra saglabāšana tos nosauc.

> ### ⚠️ Izlasiet šo, pirms uz kaut ko no tā paļaujaties
> - **Tas darbojas tikai tad, kamēr Toolkit ir palaists.** Tieši tāpēc ir svarīgs vienmēr ieslēgtais fona
>   pakalpojums. Toolkit izslēgts = nekādu aizsargu.
> - **Tas neaizstāj uzraudzību.** Nekas no šeit minētā nepadara pļāvēju drošu, lai to atstātu
>   cilvēku, mājdzīvnieku vai roku tuvumā. Skatiet **[Drošība un atruna](Safety-and-Disclaimer-lv)**.
> - **Pļāvēja paša programmaparatūrai joprojām ir pēdējais vārds.** Tā atteiksies kustēties, kamēr pastāv īsts
>   apdraudējums — piemēram, ka tas ir pacelts vai sasvērts — lai ko arī Toolkit prasītu. Tas
>   ir tieši tā, kā tam jābūt.

---

## Katrai kļūmei ir savs restarta iestatījums

*(v1.46)* Sadaļā **Iestatījumi → Brīdinājumi un kļūdas** kļūdas un brīdinājumi, par kuriem pļāvējs var ziņot, ir
grupēti pēc ierīces daļas, no kuras tie nāk — **Asmens un pļaušana, Piedziņa un riteņi, Iestrēgšana, buksēšana un
šķēršļi, Stacija, uzlāde un akumulators, Navigācija un maršruts, RTK un pozicionēšana, Sensori un kamera, Iekšējas un
nezināmas apstāšanās**, **Citas kļūmes** (visi pārējie kodi, par kuriem pļāvējs var ziņot), kā arī bloķēta grupa **Drošībai kritiskās (nekad netiek restartētas)**.
Atveriet kategoriju, lai redzētu, ko katra kļūme nozīmē, un izvēlieties divas lietas: vai Toolkit restartē
pļaušanu tās gadījumā un **cik reižu**.

Tas nozīmē, ka buferi triecienu var mēģināt duci reižu, bet mirusi kamera netiek mēģināta vispār. Pirms
v1.46 viens slēdzis un viens lodziņš “maks. restartu mēģinājumi” attiecās uz visām kļūmēm vienlaikus.

**Izslēgta kļūme netiek ignorēta.** Pļāvējs joprojām apstājas, jūs joprojām saņemat brīdinājumu, un tā
joprojām nonāk notikumu žurnālā. Toolkit vienkārši jūsu vietā to nerestartē — kas ir tieši tā, kā
pļāvējs uzvedas bez uzstādīta Toolkit.

### Ieslēgts pēc noklusējuma

Lielākā daļa kļūmju pēc noklusējuma tiek restartētas — **izslēdziet** tās, kuras labāk vēlaties
apskatīt paši. Šīs sākotnēji ir **izslēgtas**: **Apstājies, kļūmes kods nav ziņots**, **Kods, ko Toolkit
neatpazīst** *(v2.8.0)*, **Asmeņu pārstrāva (E#78)**, **Inicializācija atkārtoti neizdevās (E#85)**, **Asmens
iestrēdzis biezā zālē (E#89)**, **Asmeņu pārkaršana (E#90)**, kā arī kodi, kurus Toolkit pirmo reizi nosauca v2.8.6 — akumulatora, atjaunināšanas, WiFi, Bluetooth, kartes, kanāla un sensoru kļūmes sadaļā **Citas kļūmes** —, kas joprojām uzvedas kā neatpazīts kods (tāpēc tās tiek restartētas tikai tad, ja bijāt ieslēdzis **Kods, ko Toolkit neatpazīst**). Katra rinda rāda, vai tā ir ieslēgta.

**Kods, ko Toolkit neatpazīst** aptver jebkuru kļūmes kodu, kuram tam nav nosaukuma. Neviens nevar pateikt, vai
restartēšana pēc šāda koda ir droša — divi no tiem izrādījās nozīmējam “ārpus kartes” un atkal un atkal iedzina pļāvēju
garāžas durvīs —, tāpēc Toolkit tos neaiztiek, ja vien jūs neieslēdzat šo rindu.

### Kļūmes, kurām vienmēr vajag jūs

**Pacelts, pacelšana bloķēta, nedrošs kritums, pārmērīga sasvēršanās, ārpus robežām, ārpus kartes (#86, #87) un
maršruta plānotājs zaudējis pļāvēja pozīciju (#88)** *(pēdējās trīs kopš v2.8.0)*. Kamēr kāda no tām ir aktīva,
Toolkit pļāvējam nesūta **pilnīgi neko** — tas nenotīrīs kļūdu un nerestartēs to.
Programmaparatūra apstājās kāda iemesla dēļ, un pacelta pļāvēja restartēšana nozīmē asmeņus, kas griežas tur, kur ir
rokas. Tās nav uzskaitītas kategorijās, jo nav nekā, ko konfigurēt.

### Kā notiek restarts

Toolkit **notīra kļūdu**, nogaida jūsu **Gaidīt pirms restarta** atskaiti, sūta **Turpināt** un
atkārto to līdz šīs kļūmes savam skaitam, pirms padodas un jūs brīdina. Brīdinājumi nosauc konkrēto kļūmi —
piemēram, *“Zudis kameras signāls (#32)”*.

Restarts nevar likvidēt īstu kļūmi. Ja cēlonis joprojām pastāv, pļāvējs vienkārši apstājas atkal,
tieši tāpēc ir mēģinājumu skaits.

**Viens incidents — viens skaitītājs** *(v2.8.0)*. Ja tā pati kļūme atkārtojas 10 minūšu laikā pēc tās pēdējā restarta,
tiek turpināts šī restarta skaitītājs, nevis sākts jauns, un skaitītājs sākas no jauna tikai pēc 30
sekundēm īstas pļaušanas. Agrāk to atiestatīja jebkura turpināšana, kas nobrauca 3 sekundes, tāpēc pļāvēju varēja sūtīt atpakaļ
tajā pašā šķērslī atkal un atkal.

**Turpināšana tiek apstiprināta, nevis pieņemta** (v1.45.0). Komandas nosūtīšana un ziņošana par panākumiem nav
tas pats, kas pļāvēja kustēšanās — pirms v1.45.0 Toolkit darīja pirmo, un pēc pacelta pļaušanas
mehānisma tikai apmēram viens pļāvējs no četriem patiešām atkal iebrauca gaitā. Tagad tas vēro
pļāvēja paša statusu un **turpina sūtīt no jauna, līdz pļāvējs patiešām darbojas**, pēc tam ieraksta
iznākumu notikumu žurnālā: **`resume_confirmed`** ar mēģinājumu skaitu, kas tam vajadzēja, vai
**`resume_not_confirmed`** ar stāvokli, kurā pļāvējs ir iestrēdzis. Ja jūsu pļāvējs neatsāk darbu,
šis otrais ieraksts ir tas, ko meklēt — un to vērts iekļaut, ja par to ziņojat.

### Kas mainījās v1.46

Šiem bija savi lodziņi, un tagad tas ir iestatījums pašas kļūmes rindā. Jūsu esošās izvēles
tika pārnestas.

| Bija | Tagad |
|---|---|
| Iekļaut asmeņu brīdinājumus uzraudzībā | W#11 / W#12 / W#13 / W#32 rindas sadaļā **Asmens un pļaušana** |
| Automātiski notīrīt bufera iesprūšanu (E44) + Maks. E44 notīrīšanas mēģinājumi | Rinda **Buferis iesprūdis (E#44)** sadaļā Šķēršļi un buferis |
| Maks. restartu mēģinājumi (viens ierobežojums visam) | Katras kļūmes savs skaits |
| Zemas uzlādes gadījumā (#31) atgriezties stacijā | Rinda **Zems uzlādes līmenis (E#31)** — tas atgriežas uzlādēties, tāpēc tam nav atkārtojumu skaita |

**Motora pārkaršana (E#2)** un **Asmeņu pārkaršana (W#11)** no v1.46 gaidīja jūs; kopš v1.55.0 tās pēc noklusējuma tiek restartētas tāpat kā pārējās nosauktās kļūmes — izslēdziet to rindas, ja labāk vēlaties tās pārbaudīt paši.

### RTK kļūmju atkopšana

Aparātprogrammatūras pašas RTK un pozicionēšanas **kļūdas** tagad ir parastas rindas kļūdu sarakstā sadaļā **RTK un pozicionēšana**, kas tiek restartētas, ja vien tās neizslēdzat — cilnē Karte vairs nav atsevišķa slēdža *(v1.55.0)*. Tas, kas tajās ir īpašs, nemainās: slikts fix ir **stāvoklis, nevis notikums**, tāpēc tā notīrīšana, kamēr fix joprojām ir slikts, to tikai atkal izraisa. Tāpēc Toolkit pirms katra mēģinājuma gaida, līdz fix atgriežas un **paliek**, un aizturēts mēģinājums neko nemaksā. Tas ir kaut kas cits nekā precizitātes un savienojuma sargi zemāk — tie vēro izmērīto kvalitāti un gaida, līdz tā **atjaunojas**, neskaitot.

## 🛟 Pacelt mehānismu, lai atbrīvotos

Biezā zālē iestidzis pļāvējs parasti ziņo par **asmens iesprūšanu**; reljefā iestrēdzis
ziņo par **iestrēgšanu** vai **riteņu buksēšanu**. Abos gadījumos pļaušanas mehānisma pacelšana parasti ir viss, kas vajadzīgs,
lai tas varētu izbraukt.

Ja tas ir ieslēgts, atkopšana kļūst par: **notīrīt kļūdu → pacelt mehānismu tā augstākajā iestatījumā → turpināt**.
Pēc tam tas atgriežas jūsu parastajā augstumā, tiklīdz pļāvējs ir pļāvis **tīri** jūsu iestatīto laiku —
jebkura jauna kļūme sāk šo pulksteni no jauna, tāpēc mehānisms nekad netiek nolaists atpakaļ tieši tajā vietā,
kas to iesprostoja.

| Iestatījums | |
|---|---|
| **Pacelt mehānismu, lai atbrīvotos** | Ieslēgts/izslēgts — **izslēgts pēc noklusējuma**, jo tas maina pļaušanas augstumu jūsu zālienā |
| **Mehānisma pacelšanas mēģinājumi** | 1–5, noklusējums **2** |
| **Atgriezties parastajā augstumā pēc** | Tīras pļaušanas sekundes, noklusējums **90** |

- Izmanto **tikai** iesprūšanas / iestrēgšanas / buksēšanas kļūmēm. Bufera, akumulatora, GPS vai kameras kļūme nekad neceļ
  mehānismu — augstāks mehānisms nevienu no tām neatrisina.
- **Ierobežots ar nolūku.** Kad jūsu mēģinājumi ir izlietoti, Toolkit apstājas, atstāj pļāvēju apturētu un
  jūs brīdina. Asmeni, kas patiešām iesprūdis, vai pļāvēju, kas tiešām iestrēdzis pat maksimālajā augstumā, nedrīkst
  mēģināt atbrīvot bezgalīgi.
- Augstums tiek **vienmēr atjaunots** — arī tad, ja pļaušana beidzas, jūs to atceļat vai Toolkit restartējas
  glābšanas vidū. Tas nekad netiek atstāts pacelts.
- Katra pacelšana un atgriešanās nonāk **notikumu žurnālā** ar augstumiem un mēģinājuma numuru.

## Asmens pretestība — iesprūšana, iestrēgšana, pārstrāva, pārkaršana

Notver cīnošos vai apstājušos asmeni **pat tad, kad pļāvējs joprojām ziņo, ka tas “pļauj”**.
Tas aptur pļāvēju un atkopjas ar tiem pašiem iestatījumiem kā iepriekš.

Tieši šī pasargā asmens motoru no pārkaršanas slapjā, biezā zālē.

## Buferis iesprūdis (E#44)

Visbiežākais **viltus trauksmes signāls** uz šīm ierīcēm. Tā rinda ir **Buferis iesprūdis (E#44)** sadaļā **Iestrēgšana, buksēšana un šķēršļi → Šķēršļi un buferis**, pēc noklusējuma ieslēgta: Toolkit **notīra to un
turpina**, līdz šīs rindas mēģinājumu skaitam (1–100; tukšs lauks izmanto globālo vērtību **Mēģinājumi**).

Kopš v1.45.0 tas vispirms nogaida **Gaidīt pirms restarta (sekundes)**, tāpat kā katra cita kļūme. Agrāk tas
notīrīja uzreiz neatkarīgi no tā, ko tur bijāt iestatījis, un tāpēc iestatījums izskatījās salauzts.

## Iestrēgšana / pretestība (“izkļūst”)

„Iestrēdzis – atbrīvojas“ ir pļāvēja **paša manevrs**: tas ir ietriecies kaut kur, atkāpjas, pagriežas un mēģina vēlreiz — parasti atbrīvojas dažu sekunžu laikā. **Apturēt pļāvēju, kad tas sastop pretestību** vispirms dod tam **30 sekundes**, lai tas atbrīvotos pats, kā to dara oficiālā lietotne, un pauzē to tikai tad, ja pēc tam tas joprojām ir iestrēdzis. Katra versija pirms v2.2.3 to pauzēja tajā pašā brīdī, kad šis stāvoklis parādījās. Asmens nosprostojuma kods (iesprūdis asmens) joprojām tiek apstrādāts nekavējoties. Vai pēc tam restartēt, izlemj rinda „Pļāvējs iestrēdzis – mēģina atbrīvoties“ sadaļā Iestrēgšana, slīdēšana un šķēršļi.

Notikumu žurnāls ieraksta brīdi, kad tas sākas: **Pļāvējs sastapa pretestību — tam ļauj atbrīvoties pašam**. Ja vienā vietā to redzat vairākas reizes dienā, tur ir šķērslis vai mala, aiz kuras pļāvējs arvien aizķeras.

## 🛰 RTK precizitātes aizsargs — Pauze pie RTK zuduma

Aptur pļaušanu, kad **RTK ir zudis** — nav pozīcijas vai ir tikai vienkāršs GPS — un turpina, kad tas atjaunojas, lai tas nepļauj,
kamēr nav drošs, kur atrodas.

*(v2.14.9)* Tā slēdzis **Pauze pie RTK zuduma** (Karte → RTK precizitāte) ir **tas pats slēdzis, kas «Pauze pie RTK zuduma»
oficiālajā Lymow lietotnē**, un to tur pļāvējs: ieslēdziet vai izslēdziet to jebkurā no abām, un otra to rāda. Kad tas ir ieslēgts, pļāvējs arī
apstājas pats, ja RTK paliek zudis (vispirms tas līdz 30 minūtēm brauc pēc savas kameras), un Toolkit aptur pļaušanu,
tiklīdz RTK zūd, un turpina to, kad RTK atkal ir labs. Rinda zem slēdža saka, ko ziņo pļāvējs.

Aizsargs darbojas patstāvīgi: Iestatījumos tam nekam nav jābūt ieslēgtam. Varat pievienot izraisītājus *(v2.14.11)*:

- **Apturēt arī pie sliktas precizitātes** — pēc noklusējuma izslēgts — ar savu ierobežojumu **Apturēt, ja precizitāte sliktāka par**: apturēt, kamēr
  pļāvējam vēl ir RTK, bet tā precizitātes novērtējums ir sliktāks par ierobežojumu (pļāvējs ar RTK fiksēts zem kokiem var ziņot
  ±0,40 m). Tas palika ieslēgts, ja ierobežojumu bijāt mainījis pirms v2.14.11. Zonai vai kanālam saglabāts ierobežojums
  tur ir spēkā jebkurā gadījumā.
- **Apturēt arī pie Float pozīcijas** (pļāvēja Float rādījums, aptuveni 40 cm)
- **Apturēt arī, ja nav pozīcijas** (vispār nav satelītu fiksācijas vai ir tikai vienkāršs GPS ar metru precizitāti). Vērtē pēc diviem rādījumiem: pļāvēja pozicionēšanas karodziņa un paša RTK uztvērēja stāvokļa, ko uzraugs vaicā ik pēc dažām sekundēm — uztvērēja svaigs Fiksēts vai Float rādījums skaitās kā fiksācija, jo karodziņš viens pats pēc katras izbraukšanas no bāzes 5–30 sekundes rāda Tikai GPS, kamēr uztvērējs paliek Fiksēts ar centimetru precizitāti (v2.2.2)

Abi papildu noteikumi ir pelēki, kamēr nav ieslēgta pati aizsardzība — opciju nekad nevar ieslēgt bez slēdža, kas tai
vajadzīgs, un pieskāriens pelēkai opcijai nosauc šo slēdzi. Logs tiešraidē rāda, ko aizsardzība redz un ko tā darītu,
katru pauzi apstiprina paša pļāvēja stāvoklis Pauzē, un pauze, ko aizsardzība aizturēja (stacijas izlaišanas rādiusā,
kamēr pļāvējs dodas uz staciju) vai nevarēja apstiprināt, tiek ierakstīta notikumu žurnālā.

Sliekšņus var iestatīt **katrai zonai vai kanālam** — stingri gar ceļu, vaļīgi atklātā laukā. Skatiet
**[RTK un savienojuma karstuma kartes](RTK-and-Link-Heat-Maps-lv)**.

**Stacijas šķūnī vai garāžā** *(v2.14.11)*: pozīcija tieši pie stacijas parasti ir vāja, tāpēc aizsargs nekad neaptur pļāvēju
kartes **stacijas kanālā**, ne arī izbraucot no stacijas līdz pļaušanas pirmajai labajai pozīcijai — iestatījums nav
vajadzīgs. **Izlaist stacijas tuvumā** pievieno jūsu paša izvēlētu attālumu (līdz 15 m). Stacijas kanālam saglabāts ierobežojums
tur joprojām ir spēkā.

Katra pauze un turpināšana tiek **reģistrēta ar atrašanās vietu un precizitāti** tajā brīdī.

**Jūsu vārds vienmēr ir noteicošais** *(v2.8.1)*: ja nospiežat **Atcelt**, **Pauze** vai **Uz staciju**, kamēr RTK vai savienojuma aizsargs
tur savu pauzi, aizsargs atkāpjas — tas vēlāk neliks pļāvējam turpināt, kad signāls atgriezīsies. Notikumu
žurnāls to norāda («Aizsarga automātiskā turpināšana atcelta»).

**Arī jūsu Turpināt ir noteicošais** *(v2.14.11)*: turpiniet pļāvēja darbu — no oficiālās lietotnes, cita Toolkit vai šī — kamēr
RTK vai savienojuma aizsargs to tur pauzē vai apturētu, un šis aizsargs **atkāpjas**, nevis aptur to atkal. Tas atkal
uzrauga, tiklīdz tā signāls dažas sekundes ir bijis labs vai pļāvējs ir atpakaļ stacijā. Notikumu žurnāls norāda «Aizsargs
atkāpjas» un «Aizsargs atkal uzrauga».

**Ko redzat ekrānā** *(v2.14.11)*: pauze, ko aizsargs nosūtīja un pļāvējs pieņēma, nekad netiek rādīta kā «Komandu neizdevās
nosūtīt», pat ja mākonis to apstiprina lēni (piemēram, ja oficiālā lietotne ir atvērta tajā pašā kontā)
— atbilde ir paša pļāvēja stāvoklis Pauzē. Atkārtots brīdinājums tiek rādīts vienreiz, ar skaitu (×3). Katra aizsarga
iestatījumu izmaiņa ir notikumu žurnālā ar veco un jauno vērtību.

## 📡 RTK savienojuma aizsargs

**Atsevišķs, neatkarīgs** aizsargs, kas aptur pļaušanu brīdī, kad **radiosavienojums starp
RTK bāzi un pļāvēju pārtrūkst**.

Šis ir tas atteices veids, kad pļāvējs pārstāj saņemt korekcijas un **noklīst ārpus robežām**,
un tā ir cita problēma nekā slikta satelītu pozīcija — tāpēc tas ir cits aizsargs.

- Tas **apstājas uz vietas**, gaida un **automātiski turpina**, tiklīdz savienojums ir stabili atpakaļ.
- Tas apzināti **neatgriezīsies stacijā automātiski**, jo arī pieslēgšanās stacijai prasa savienojumu.
- Pēc izvēles: *apturēt arī tad, kad savienojums ir tikai vājš*, ne tikai pilnībā zudis.
- **Katrai zonai un kanālam:** LoRa mirušie punkti seko reljefam, un daudzos no tiem pļāvējs
  labi seko līdzi pēc kameras — tāpēc katrai zonai vai kanālam var paturēt jūsu globālo iestatījumu (bez pārrakstīšanas, noklusējums) vai iestatīt **Tikai pie
  pilnīga pārrāvuma (ignorēt vāju)** vai **Nekad neapturēt šeit**. Tur, kur tie pārklājas, uzvar stingrākais,
  un zonas iestatījums var būt tikai vaļīgāks par jūsu globālo.
- **Izlaist stacijas tuvumā:** stacija garāžā vai šķūnī ir pastāvīga mirusī vieta; jūs varat likt
  aizsargam pļāvēju nekustināt noteiktā attālumā no tās (līdz 15 m), lai tas nepaliktu iestrēdzis tajā
  vienā vietā, no kuras tam ir jāspēj izbraukt.

Abus iestata kartes 📡 **Savienojuma karte ⚙️** — skatiet
**[RTK un savienojuma karstuma kartes](RTK-and-Link-Heat-Maps-lv)**.

Palaidiet to līdzās precizitātes aizsargam, vai nu atsevišķi, vai nevienu — tie sadarbojas, tāpēc nekad necīnās
savā starpā par to, kad turpināt. Katra pauze un turpināšana tiek reģistrēta ar atrašanās vietu un
savienojuma vērtībām.

## Zems uzlādes līmenis (#31) → atgriezties stacijā

Zemas uzlādes kļūda sūta pļāvēju **uzlādēties un pēc tam automātiski turpināt**, tā vietā, lai atstātu to
iestrēgušu kaut kur pagalmā.

---

## 🏠 Paša pļāvēja “atgriezties stacijā kļūdas gadījumā”

Jūsu pļāvējam ir **savs** iestatījums, kas sūta to mājās brīdī, kad tas saskaras ar jebkuru kļūdu. Tas ir tas pats
iestatījums, kas oficiālajā Lymow lietotnē, un Toolkit tagad to rāda un iestata (**Iestatījumi → Brīdinājumi un kļūdas**),
lai tie divi nekad nevarētu būt pretrunā.

**Tas pārraksta automātisko turpināšanu, un tas vienmēr uzvar.** Pļāvējs rīkojas dažu sekunžu laikā pēc kļūdas, kamēr
automātiskā turpināšana apzināti gaida (pēc noklusējuma 15 sekundes), pirms notīra un turpina. Tāpēc, kad tas
ir ieslēgts, parastais iznākums ir pļāvējs, kas atrasts **uzlādējamies stacijā ar nepabeigtu pļaušanu**, nevis
tāds, kas pats atkal iebrauca gaitā.

- Atstājiet to **ieslēgtu**, ja vēlaties, lai nepatikšanās nonācis pļāvējs pats droši noliktos mājās.
- Izslēdziet to, ja vēlaties, lai automātiskā turpināšana to atkal iedarbina tur, kur tas apstājās.

Tā kā abi nevar strādāt vienlaikus, **iespējojot drošības autopauzi, tā izslēdz šo uz
pļāvēja** — tiešām to nosūta un rāda slēdzi bloķēti izslēgtu ar iemeslu. Pirms v1.45.0 Toolkit
teica, ka tā izdarīja, bet neko nesūtīja, tāpēc pļāvējs turpināja braukt mājās pats, kamēr
ekrāns teica citādi.

Katrā ziņā Toolkit ieraksta šo nodošanu notikumu žurnālā.

**Vai tas pēc tam sūta pļāvēju atkal ārā, ir jūsu, nevis Toolkit lēmums.** Sākot ar v1.46.2,
nepabeigta pļaušana pēc uzlādes tiek turpināta tikai tad, kad ir ieslēgta **Uzlāde un turpināšana**
(**Iestatījumi → Uzlāde un turpināšana**, glabājas pļāvējā) — tas izbrauc **jūsu** “Turpināt pēc uzlādes līdz”
līmenī un, ja ieslēgts **Netraucēt**, tikai starp pļāvēja sākuma laiku un beigu laiku, tāpat kā pats pļāvējs.
Ja šis iestatījums ir izslēgts, pļaušana paliek novietota, līdz to turpināt pats.

**Pieslēgšanās stacijai ir norādījums.** Ja sūtāt pļāvēju mājās ar pogu Uz staciju, tas paliek mājās pat tad,
ja ir ieslēgta «Uzlāde un turpināšana» — sākot ar v2.7.4, arī pēc Toolkit restartēšanas vai atjaunināšanas, un kļūdas
kods stacijā nekad netiek «notīrīts un turpināts», izsūtot pļāvēju ārā. Tikai **Turpināt** vai jaunas pļaušanas sākšana sūta to
atkal ārā. Kamēr cits Toolkit vai lietotne turpina lietot to pašu Lymow kontu, Toolkit pats neko nerestartē,
līdz tas beidzas (to norāda paziņojuma josla). Pirms v1.46.2 Toolkit varēja to pēc uzlādes izvest atpakaļ pats — arī tad,
kad bijāt to apzināti nosūtījis stacijā, lai izvestu no lietus.

## 📡 Vājš RTK signāls (E#15)

Vājš RTK signāls ir **stāvoklis, nevis vienreizējs notikums**. Kļūmes notīrīšana, kamēr signāls joprojām ir
vājš, vienkārši izraisa to atkal, tāpēc kopš v1.46.2 atkopšana **gaida, līdz pozīcija atgriežas un paliek
atpakaļ**, pirms notīra. Mēģinājumi, kas aizturēti gaidīšanas laikā, **netiek ieskaitīti jūsu atkārtojumu ierobežojumā**, tāpēc
pļāvējs, kas uz dažām minūtēm zaudē pozīciju zem koka, netiek norakstīts pēc trim mēģinājumiem.

Kopš v1.55.0 tā slēdzis un atkārtojumu skaits ir parasta rinda **Vājš RTK signāls (E#15)** sadaļā **RTK un pozicionēšana** lapā **Iestatījumi → Brīdinājumi un kļūdas**.

## 🚫 Atcelt pļaušanu, ko nav sācis Toolkit *(v2.8.1)*

Pēc noklusējuma izslēgts, sadaļā «Brīdinājumi un kļūdas». Kad tas ir ieslēgts, **jauna** pļaušana, kas ar roku sākta no oficiālās lietotnes,
ar pļāvēja paša pogu vai no cita Toolkit šajā kontā, tiek pārtraukta dažu sekunžu laikā, un **Pēc atcelšanas**
nosaka, ko pļāvējs dara: **Nosūtīt uz staciju** (uzdevums tiek pamests, tāpēc «Uzlāde un turpināšana» nevar to
atkal izsūtīt pļaut) vai **Atstāt tur, kur apstājās**. Toolkit uzzina par sākumu no paša Lymow ziņojuma «pļaušana sākta»,
pat tad, kad tas ir atvienojies, lai taupītu mākoņa datplūsmu.

Tā **nekad** netiek atcelta, ja:
- to sāka šis Toolkit (pogas, tā paša grafiki, Flotes režīms, vairāku karšu pļaušana, Home Assistant caur šo Toolkit);
- pļāvējs turpina darbu pēc uzlādes («Uzlāde un turpināšana») vai pēc pauzes;
- to sāka **oficiālajā lietotnē izveidots grafiks** — Toolkit nolasa šos grafikus no pļāvēja un arī
  uztver paša Lymow ziņojumu «Plānotā pļaušana sākta», pirms jebko atceļ, vēlreiz nolasa grafiku sarakstu
  un vispār neko neatceļ, ja to nevar nolasīt.

Notikumu žurnāls norāda, kas notika («🚫 Pļaušana atcelta — to nesāka Toolkit», pēc tam — vai pļāvējs
to apstiprināja), un paziņojumu sarakstā ir sava rinda **Pļaušana atcelta**. Atstājiet to izslēgtu, ja sākat pļaušanu ar roku
no oficiālās lietotnes vai koplietojat kontu ar otru Toolkit vai Home Assistant papildinājumu.

**Automātiskā atkopšana nekad nerestartē pļāvēju, kas atrodas stacijā** *(v2.8.1)*: kļūmi, par ko pļāvējs ziņo,
stāvot stacijā, tā atstāj jums, pat ja akumulators ir pilns. *(v2.8.6)* **Uzlāde nav konstatēta (#51)** tiek
uzskatīta par atrašanos stacijā — notikumu žurnālā norādīts pārbaudīt uzlādes kontaktus —, un pēc kļūmes ceļā uz
staciju pļāvējs turpina ceļu uz staciju, nekad neatgriežoties pļaut; pēc kļūmes pļaušanas vidū pļaušana joprojām
tiek turpināta.

## Kas tiek reģistrēts

Katra drošības pauze, automātiskā turpināšana un atkārtojums nonāk **notikumu žurnālā** sadaļā
**[Papildu dati](Advanced-Data-Tab-lv)**, ar datumu un laiku, atrašanās vietu un rādījumiem, kas to
izraisīja — un katrs sākums, pauze un turpināšana pasaka, kas to izraisīja. Ja **Ierakstīt notikumus** ir izslēgts, tiek paslēpti tikai
pļāvēja kļūdu un brīdinājumu kodi; viss pārējais tiek reģistrēts **vienmēr**.

**Žurnāls tiek glabāts diskā.** Tas pārdzīvo restartus, atjauninājumus un pārlūkprogrammas aizvēršanu — tāpēc “ko
Toolkit izdarīja pulksten 3 naktī?” ir jautājums, uz kuru nākamajā rītā patiešām varat atbildēt.

**⬇️ Lejupielādēt (.txt)** pie šī žurnāla ir tas, kas jāpievieno kļūdu ziņojumam.

## Ieteicamā sākuma konfigurācija

| Aizsargs | Ieteikums |
|---|---|
| Rinda **Buferis iesprūdis (E#44)** | **Ieslēgts** (noklusējums) — tas gandrīz vienmēr ir viltus trauksmes signāls |
| Kļūdu restarti | Tagad viss pēc noklusējuma tiek restartēts — izslēdziet kļūdas, kuras labprātāk apskatāt pats, un turiet globālos **Mēģinājumus** pieticīgus (sauja, nevis desmiti) |
| Asmens pretestība (**Apturēt pļāvēju, ja pļaušanas laikā parādās kļūme** / **…kad tas sastop pretestību**) | **Ieslēgts** |
| RTK precizitātes aizsargs | **Ieslēgts**, globāli vaļīgs, stingrs zonās gar ceļiem vai nolaidumiem |
| RTK savienojuma aizsargs | **Ieslēgts**, ja pļāvējs jebkad ir pazudis bezsaistē pļaušanas vidū — tad atbrīvojiet konkrētās mirušās vietas, ko esat apstiprinājis savienojuma kartē |
| Rinda **Zems uzlādes līmenis (E#31)** — atgriezties stacijā | **Ieslēgts** |
| Pacelt mehānismu, lai atbrīvotos | **Ieslēgts**, ja pļaujat garu vai nelīdzenu zemi — 2 mēģinājumi, 90 s atgriešanās |

Sāciet piesardzīgi, pēc tam pēc nedēļas apskatiet **notikumu žurnālu**. Ja kāds aizsargs pauzē
pastāvīgi, aizsargs nav problēma — tas jums pastāsta kaut ko īstu par to vietu.

---

## ⚠️ Palīdziet padarīt to labāku

Kļūmju atkopšanai vajadzīga **reālās pasaules atgriezeniskā saite** — kļūdu kodu ir vairāk, nekā jebkurš
viens zāliens jebkad radīs. Ja jūsu pļāvējs izmet kodu un Toolkit ar to tiek galā labi vai
slikti, lūdzu, pasakiet:

- **Kāds kods** tas bija (notikumu žurnāls to nosauc)
- **Kas notika** — vai tas atkopās, cilpoja vai padevās?
- **Ko jūs gaidījāt**

Ievietojiet to [Facebook grupā](https://www.facebook.com/share/g/1Jc7YfPStf/) vai atveriet
[problēmas ziņojumu](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). Tieši šādi
atkopšanas loģika patiešām kļūst labāka.
