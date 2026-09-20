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
| **Drošība, aizsargi, karstuma joslas un svaigums** | viss Drošības panelis, plus karstuma kartes joslu sliekšņi un svaiguma dienu sliekšņi |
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

*(v1.55)* Divas **neatkarīgas** sistēmas, katra ar savu slēdzi:

- **Drošības automātiskā pauze** — aptur pļāvēju, kad braukšanas laikā parādās kļūda vai pretestība.
  Tās slēdzis pārvalda tikai šos divus noteikumus.
- **Automātiski notīrīt kļūdas un atsākt** — notīra kļūdu, gaida, atsāk, pārliecinās, ka pļāvējs strādā,
  un atkārto līdz **Mēģinājumu** skaitam reižu. **Katra kļūda, par kuru pļāvējs var ziņot, tiek restartēta, ja vien jūs to
  neizslēdzat** kļūdu sarakstā, kas rāda tās visas, grupētas pēc mašīnas daļas, no kuras tās
nāk. Rindai var būt savs mēģinājumu skaits globālā vietā. **Izslēgta** kļūda
  netiek ignorēta — pļāvējs joprojām apstājas un jūs joprojām saņemat brīdinājumu; tā tikai netiek
  restartēta jūsu vietā.

Vienas sistēmas izslēgšana nekad neatspējo otru. Iestatījums, kam nepieciešams cits slēdzis, ir pelēks,
līdz šis slēdzis ir ieslēgts — vienmēr tajā pašā ekrānā — un rīkkopa citādi atsakās to
ieslēgt.

**Dažām kļūdām vienmēr esat vajadzīgs jūs** — pacelts, sasvērts, nedrošs kritums, ārpus robežām. Tās ir uzskaitītas
sadaļā **Drošībai kritiskās**, bloķētas: rīkkopa nesūta pļāvējam pilnīgi nekā, kamēr kāda no tām ir aktīva.

Tas darbojas tikai tad, kamēr Toolkit darbojas, tieši tāpēc pastāvīgi ieslēgtais pakalpojums ir svarīgs.

Šeit atrodas arī **🛟 Pacelt mehānismu, lai atbrīvotos** — asmeņu iestrēgšanas, iestrēguša pļāvēja vai riteņu
buksēšanas gadījumā tas paceļ mehānismu, turpina un pēc tīra piegājiena atgriežas jūsu augstumā, ar mēģinājumu ierobežojumu.

**🏠 Kļūdas gadījumā pļāvējs atgriežas stacijā** ir arī šeit. Tas ir iestatījums **pašā pļāvējā** —
tas pats, kas ir oficiālajā Lymow lietotnē — parādīts un iestatīts šeit, lai abas lietotnes vienmēr saskan. Praksē tas
apiet automātisko turpināšanu: pļāvējs dodas mājās dažu sekunžu laikā pēc kļūdas, ilgi pirms automātiskās turpināšanas
gaidīšana ir beigusies. Izslēdziet to, ja labprātāk vēlaties, lai Toolkit apturēto pļāvēju iedarbina turpat, kur tas ir.

👉 Pilns apraksts, katra opcija un tas, ko tas apzināti nedarīs:
**[Drošības aizsargi un automātiskā atkopšana](Safety-Guards-and-Auto-Recovery-lv)**

## 💾 Kartes — dublēšana un atjaunošana ✅

Dublējiet savu pašreizējo karti, **nosauciet** savas rezerves kopijas, **atjaunojiet** saglabātu karti un **kopējiet karti
starp diviem pļāvējiem**, kuriem ir kopīga RTK bāze. **Lejupielādēt visas kartes šajā datorā** saglabā
tās jūsu pārlūkprogrammas lejupielāžu mapē kā `.zip` (tikai galddatoru pārlūkprogrammās).

👉 **[Kartes, zonas un rezerves kopijas](Maps-Zones-and-Backups-lv)**

## 🌍 Konts ✅

Pierakstieties no **jebkura reģiona** — ASV, Eiropas, Sidnejas, Honkongas — un galvenē ir poga **Izrakstīties**,
lai mainītu reģionu vai kontu. Ja jūsu pļāvējs neparādās sarakstā, gandrīz vienmēr pie tā ir vainīgs
reģions. Sk. **[Pirmā palaišana un pierakstīšanās](First-Run-and-Sign-In-lv)**.

## 📶 Kamera — signāla līmeņi 🧰

*(v1.56)* Tas, kad tiešraides kamera atkārtoti savienojas un kad **Auto** pārslēdzas starp Wi-Fi
un 4G, līdz šim bija fiksēti skaitļi Toolkit iekšienē. Tagad tos iestatāt jūs paši, **katram
pļāvējam**, un tie tiek saglabāti pašā Toolkit — tāpēc katrs pārlūks un tālrunis, no kura
pierakstāties, izmanto tos pašus līmeņus, un atjauninājums tos saglabā. Noklusējuma vērtības ir tieši
tas, ko Toolkit darīja pirms šo vadīklu ieviešanas, tāpēc nekas nemainās, kamēr nepabīdāt slīdni.

| Vadīkla | Noklusējums | Ko tā dara |
|---|---|---|
| **Tikai Wi-Fi — atkārtoti savienot, kad Wi-Fi signāls ir vismaz** | -70 dBm | Pēc attēla zuduma režīmā tikai Wi-Fi Toolkit gaida, līdz pļāvējs jūsu tīklā divas reizes pēc kārtas atbild ar šādu signālu vai labāku, un tad pats atkārtoti savienojas. Pazeminiet to (virzienā uz -95 dBm), ja jūsu pļāvējs daļā zālāja strādā ar vāju signālu un kamera tur nekad neatgriezās. |
| **Pirms katra 4G mēģinājuma gaidīt minimālo 4G signālu** | Izslēgts | Izslēgts: zaudētais 4G attēls tiek mēģināts atkal ik pēc 5 sekundēm neatkarīgi no signāla. Ieslēgts: katrs mēģinājums vispirms gaida, līdz pļāvēja 4G signāls sasniedz slīdni, kas tad parādās (noklusējums -90 dBm). Pļāvējs, kas neziņo 4G vērtību, tik un tā mēģina laikā. |
| **Auto — pamest Wi-Fi par labu 4G pēc** | Zaudētie kadri, 5 sekundē | Kas liek Auto atteikties no Wi-Fi attēla. **Zaudētie kadri** vērtē pašu attēlu: divas sekundes pēc kārtas, kurās tiek zaudēts vairāk kadru nekā slīdņa skaitlis attiecībā pret parasto ātrumu (attēls darbojas ar aptuveni 10 kadriem sekundē, tāpēc 5 ir puse), pārslēdz uz 4G. **Wi-Fi signāls (dBm)** vērtē pļāvēja ziņoto signālu: trīs nolasījumi pēc kārtas slīdņa līmenī vai zem tā pārslēdz, un signāls, kas jau ir tik zems kameras atvēršanas brīdī, uzreiz pāriet uz 4G. Attēls zem 3 kadriem sekundē vienmēr ir iemesls pārslēgties. |
| **Auto — atgriezties uz Wi-Fi, kad Wi-Fi signāls ir vismaz** | -70 dBm | Kamēr Auto ir uz 4G, tas pārbauda ik pēc 8 sekundēm; divas pārbaudes pēc kārtas ar šādu signālu vai labāku atgriež attēlu uz Wi-Fi un pārtrauc mobilo datu izmantošanu. Vienmēr tiek turēts vismaz 5 dBm virs pamešanas līmeņa, lai Auto nevarētu lēkāt šurpu turpu — pabīdiet vienu slīdni, un otrs seko, un Toolkit to pasaka. |

**Pašlaik** rāda pļāvēja pašreizējos Wi-Fi un 4G rādījumus (un, kamēr darbojas Auto Wi-Fi attēls,
tā kadru ātrumu un zaudētos kadrus), lai līmeni iestatītu ar īsto skaitli acu priekšā. **Atjaunot
noklusējumus** atgriež šo pļāvēju uz augstāk minētajiem skaitļiem.

dBm ir signāla stiprums, un tas ir negatīvs: **tuvāk 0 ir stiprāks** — -65 dBm ir stiprs, -95 dBm
ļoti vājš. Pati tiešraides kamera un izvēle Auto / Wi-Fi / 4G atrodas
**[cilnē Tālvadība](Remote-Tab-lv)**.

## 🌙 Naktī braukt ar gaismām 🧰

Tas ir pļāvēja paša lukturu režīms **“Headlight Mode”** (tas pats iestatījums, kas Lymow lietotnē), iestatāms no šejienes.
Toolkit ieraksta laika logu **pļāvējā**, pārbauda, ka pļāvējs to pieņēmis, un pēc tam pļāvējs
to izpilda pats — neatkarīgi no tā, vai Toolkit ir atvērts. *(v1.60)*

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

**Manuāls** gaismas pieskāriens to pārslēdz uzreiz — uz kameras vai **[Pārskatā](Overview-Tab-lv)**.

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

**Ņemt vērā vasaras laiku** — atstājiet to **ieslēgtu**, un pulkstenis kustas līdz ar gadalaikiem tā,
kā to dara jūsu reģions, tāpēc plkst. 8:00 vakarā paliek plkst. 8:00 vakarā vasarā un ziemā. Izslēdziet to, un
Toolkit visu gadu tur vienu nobīdi no UTC: Ņujorka paliek uz UTC−05:00 pat jūlijā. Panelis
rāda nobīdi, uz kuras tas ir tieši tagad, un brīdina jūs, kad fiksēta nobīde ir aizdreifējusi stundu
prom no jūsu reģiona pulksteņiem.

## 🔋 Automātiskā uzlāde ✅

Dodieties uz staciju pie zema akumulatora, pēc tam turpiniet pļaušanu, kad uzlādēts. Šis ir īsts pļāvēja iestatījums, tāpēc to redz
arī oficiālā lietotne.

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

Trīs īsti pļāvēja iestatījumi, katrs rāda **to, uz ko jūsu pļāvējs pašlaik ir iestatīts**, lai jūs varētu tos salīdzināt
ar oficiālo lietotni.

| Iestatījums | Ko tas dara |
|---|---|
| **Pļaut lietū** | Vai pļāvējs pļaus lietū. Kad tas ir izslēgts un tiek konstatēts lietus, pļāvējs atgriežas stacijā un jūs saņemat paziņojumu — un grafiks, kas izpildās lietus laikā, nesāks pļaušanu. |
| **Uzlādes stāvbremze** | Stāvbremze stacijai: **Ieslēgts** bloķē pļāvēja riteņus, kamēr tas uzlādējas, lai tas nevarētu aizripot vai tikt nostumts no uzlādes kontaktiem. **Izslēgts** atstāj tos brīvus. *(Pirms v1.48.1 saukta par “Charging lock”.)* |
| **Ceļš atpakaļ uz staciju** | Ceļš mājās. **Tiešais ceļš** brauc taisni atpakaļ pāri zālienam; **Pa perimetru** tā vietā iet gar zonas malu — garāk, taču tas turas pie robežas. *(Jaunums v1.48.1.)* |

Visi trīs tiek glabāti **pļāvējā**, tāpēc tie attiecas arī uz plānotajām pļaušanām un uz pļaušanām, kas sāktas no
oficiālās lietotnes. Kad kādu maināt, Toolkit to nolasa atpakaļ no pļāvēja un ziņo par to kā
saglabātu tikai tad, kad pļāvējs to apstiprina.

> **Novērsts v1.48.1:** jebkurš no šiem iestatījumiem, kura vērtība ir “nulle” — **Pļaut lietū → Izslēgts**,
> **Uzlādes stāvbremze** un **Pa perimetru** — tika izmests ceļā uz pļāvēju, kas
> pēc tam paturēja to, kas tam jau bija. To izvēle šķita darbojamies un nemainīja neko. Tagad tie stājas
> spēkā pareizi.

Nolaižamie saraksti vairs nerāda “Select…” — katrs sākas ar jūsu pļāvēja īsto iestatījumu. Kamēr pļāvējs
nav ziņojis kādu, vadīkla gaida, nevis rādot vērtību, ko tā nav apstiprinājusi.

## 📱 Tālrunis un tālpiekļuve 🧰

Bezmaksas drošs savienojums, lai sasniegtu Toolkit no jebkuras vietas — **nav jāizveido konts, nav jākonfigurē
maršrutētājs, nav portu pāradresācijas** — plus **QR kods**, lai to pievienotu sava tālruņa sākuma ekrānam kā
lietotni.

Adrese ir **pastāvīga**: tā paliek tā pati pēc pļāvēja vai Toolkit restartēšanas, un
tā ir **pārbaudīta, ka patiešām savienojas, pirms tiek parādīts QR**, tāpēc jūs nekad neskenējat mirušu saiti.

👉 **[Tālpiekļuve un jūsu tālrunis](Remote-Access-and-Phone-lv)** — ieskaitot to, ko tā nozīmē
drošībai un kā to izslēgt.

## 🌱 Svaiguma sliekšņi 🧰

Cik dienas, pirms zona kļūst oranža, un cik, pirms tā kļūst sarkana. Aprakstīts
**[Kalendārs un plānošana](Calendar-and-Scheduling-lv)**.

## 🛰 RTK precizitāte un savienojuma ierobežojumi 🧰

Cik precīzs jābūt GPS fiksam, pirms rīkkopa aptur pļāvēju, un ko dara pārtrūkusi radio
saite — abus var iestatīt **katrai zonai vai kanālam**, ne tikai globāli, plus katram "izlaist pie dokstacijas"
attālumu. Šīs vadīklas atrodas kartes **Precizitātes kartes (🛰)** un **Saites kartes (📡)**
iestatījumos, kur varat redzēt un atlasīt zonas. *(v1.55)* Katrs sargs darbojas ar savu slēdzi — tam
vairs nav nepieciešams ieslēgts Brīdinājumu un kļūdu galvenais slēdzis.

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

Tas **nekad neinstalē, kamēr pļāvējs strādā** — ja tas pļauj, ir pauzē, dodas uz staciju vai
atgriežas, atjauninājums gaida, līdz tas ir stacijā vai dīkstāvē, nevis izlaižot dienu.

**Instalēt plkst.** darbojas pēc jūsu iepriekš minētās sadaļas **Laika josla**, nevis pēc
mašīnas pulksteņa, kas to darbina — NAS vai serveris ļoti bieži ir iestatīts uz UTC. Novērsts v1.45.0.

Operētājsistēmās **Docker** un **Home Assistant** Toolkit nevar aizstāt pats sevi, tāpēc automātiskās instalēšanas
vadīklas tur ir paslēptas, nevis parādītas neko nedarot: Docker atjaunojas ar
`docker compose pull`, un pievienojumprogramma atjaunojas no savas lapas Home Assistant.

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
| Grafiki | **[Kalendārs](Calendar-and-Scheduling-lv)** |
