🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt)

# Drošības aizsargi un automātiskā atkopšana

🧰 **Pieejams tikai Toolkit.** Tas darbojas fonā, vēro gan pļāvēja **statusu**, gan tā
**kļūdu un brīdinājumu kodus**, un iejaucas automātiski — apturot pļaušanu, kad apstākļi kļūst
slikti, un notīrot kļūmes un turpinot pļaušanu, kad tie ir ikdienišķie viltus trauksmes signāli.

Visu to konfigurējiet sadaļā **[Iestatījumi](Settings-Tab-lv)**. Katrai iespējai ir **?** uzvedne, kas to izskaidro
vienkāršā valodā, un katru daļu var ieslēgt vai izslēgt atsevišķi.

> ### ⚠️ Izlasiet šo, pirms uz kaut ko no tā paļaujaties
> - **Tas darbojas tikai tad, kamēr Toolkit ir palaists.** Tieši tāpēc ir svarīgs vienmēr ieslēgtais fona
>   pakalpojums. Toolkit izslēgts = nekādu aizsargu.
> - **Tas neaizstāj uzraudzību.** Nekas no šeit minētā nepadara pļāvēju drošu, lai to atstātu
>   cilvēku, mājdzīvnieku vai roku tuvumā. Skatiet **[Drošība un atruna](Safety-and-Disclaimer-lv)**.
> - **Pļāvēja paša programmaparatūrai joprojām ir pēdējais vārds.** Tā atteiksies kustēties, kamēr pastāv īsts
>   apdraudējums — piemēram, ka tas ir pacelts vai sasvērts — lai ko arī Toolkit prasītu. Tas
>   ir tieši tā, kā tam jābūt.

---

## Katra drošības sistēma stāv uz sava slēdža

*(v1.55)* Ir trīs neatkarīgas sistēmas, un vienas izslēgšana nekad neatspējo citu:

| Sistēma | Kur | Ko tā dara |
|---|---|---|
| **Drošības automātiskā pauze** | Iestatījumi → Brīdinājumi un kļūdas | Aptur pļāvēju, kad braukšanas laikā parādās kļūda vai pretestība |
| **Automātiski notīrīt kļūdas un atsākt** | Iestatījumi → Brīdinājumi un kļūdas | Notīra kļūdu, gaida, atsāk, pārliecinās, līdz **Mēģinājumu** skaitam reižu |
| **RTK precizitātes sargs** un **RTK saites sargs** | Kartes cilne | Pauze, kad fikss vai radio saite pasliktinās; atsākšana, kad tā atjaunojas |

Iestatījums, kam nepieciešams cits slēdzis, ir **pelēks, līdz šis slēdzis ir ieslēgts tajā pašā
ekrānā**, un rīkkopa citādi atsakās to ieslēgt. Pirms v1.55 Brīdinājumu un kļūdu galvenais
slēdzis, būdams izslēgts, klusi atspējoja visus pārējos.

## Katra kļūda tiek restartēta, ja vien jūs to neizslēdzat

*(v1.55)* Sadaļā **Iestatījumi → Brīdinājumi un kļūdas** viens slēdzis (**Automātiski notīrīt kļūdas un atsākt**), viens
**Mēģinājumu** skaits (1 līdz 100 — "mūžīgi" nav) un viens **Gaidīt pirms restarta** aptver katru
kļūdu. Kļūdu saraksts rāda **katru kodu, par kuru pļāvējs var ziņot**, grupētu pēc mašīnas daļas, no kuras
tas nāk — **Asmens un pļaušana, Piedziņa un riteņi, Iestrēgšana / slīdēšana / šķēršļi, Dokošana / uzlāde /
akumulators, Navigācija un ceļš, RTK un pozicionēšana, Sensori un kamera, Iekšējās, Citas** — un katra no tām
tiek restartēta, ja vien jūs to tur neizslēdzat. Rindai var būt savs mēģinājumu skaits globālā
vietā, tāpēc bufera sitiens var mēģināt divpadsmit reizes, kamēr nestrādājoša kamera saņem vienu.

**Izslēgta kļūme netiek ignorēta.** Pļāvējs joprojām apstājas, jūs joprojām saņemat brīdinājumu, un tā
joprojām nonāk notikumu žurnālā. Toolkit vienkārši jūsu vietā to nerestartē — kas ir tieši tā, kā
pļāvējs uzvedas bez uzstādīta Toolkit.

### Ieslēgts pēc noklusējuma

*(v1.55)* **Viss**, izņemot apstāšanos, kas neziņo nekādu kļūdas kodu ("Apstājies, kļūdas kods
nav ziņots" sadaļā Iekšējās), kura sākotnēji ir izslēgta, jo nav ko uzmeklēt. Ja pirms v1.55 bijāt
konfigurējis atsevišķas kļūdas, jūsu mēģinājumu skaiti tika pārnesti kā rindu pārrakstījumi.

### Kļūmes, kurām vienmēr vajag jūs

**Pacelts, pacelšana bloķēta, nedrošs kritums, pārmērīgs sasvērums, ārpus robežām un divi asmeņu drošības brīdinājumi.**
Kamēr kāds no tiem ir aktīvs, rīkkopa nesūta pļāvējam **pilnīgi nekā** — tā nenotīrīs
kļūdu, nerestartēs to un pat neapturēs. Programmaparatūra apstājās ar iemeslu, un
pacelta pļāvēja restartēšana nozīmē rotējošus asmeņus tur, kur ir rokas. Tās ir uzskaitītas
sadaļā **Drošībai kritiskās**, bloķētas, lai jūs precīzi redzētu, kuras kļūdas ir jūsu.

### Kā notiek restarts

Toolkit **notīra kļūdu**, nogaida jūsu **Gaidīt pirms restarta** atskaiti, sūta **Turpināt** un
atkārto to līdz šīs kļūmes savam skaitam, pirms padodas un jūs brīdina. Brīdinājumi nosauc konkrēto kļūmi —
piemēram, *“Zudis kameras signāls (#32)”*.

Restarts nevar likvidēt īstu kļūmi. Ja cēlonis joprojām pastāv, pļāvējs vienkārši apstājas atkal,
tieši tāpēc ir mēģinājumu skaits.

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
| Automātiski notīrīt bufera iesprūšanu (E44) + Maks. E44 notīrīšanas mēģinājumi | Rinda **Buferis iestrēdzis (#44)** sadaļā Šķēršļi un buferis |
| Maks. restartu mēģinājumi (viens ierobežojums visam) | Katras kļūmes savs skaits |
| Zemas uzlādes gadījumā (#31) atgriezties stacijā | Rinda **Zems akumulatora līmenis (#31)** — tas atgriežas uzlādēties, tāpēc tam nav atkārtojumu skaita |

**Motora pārkaršana (#2)** un **Asmeņu pārkaršana (W#11)** pirms v1.46 tika mēģinātas tāpat kā jebkas cits,
bet tagad gaida jūs, ja vien tās neieslēdzat.

### RTK kļūmju atkopšana

*(v1.55)* Programmaparatūras pašas RTK un pozicionēšanas **kļūdas** ir rindas sadaļā **RTK un pozicionēšana**
kļūdu sarakstā un tiek restartētas kā viss cits, ja vien nav izslēgtas. Kas tajās ir īpašs, nav
mainījies: slikts fikss ir stāvoklis, ne notikums, tāpēc rīkkopa pirms katra mēģinājuma gaida, lai fikss atgrieztos un
**paliktu** atgriezies, un aizturēts mēģinājums nemaksā nekā. Tas atšķiras no
precizitātes un saites sargiem zemāk — tie uzrauga izmērīto kvalitāti un aptur, līdz tā **atjaunojas**,
bez jebkādas skaitīšanas.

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

## Bufera iesprūšana (kļūda 44 / “E44”)

Visbiežākais **viltus trauksmes signāls** uz šīm mašīnām. Kad ieslēgts, Toolkit **notīra to un
turpina**, mēģinot ik pēc dažām sekundēm — jūs iestatāt, cik mēģinājumu, vai neierobežoti.

Kopš v1.45.0 tas vispirms nogaida **Gaidīt pirms restarta (sekundes)**, tāpat kā katra cita kļūme. Agrāk tas
notīrīja uzreiz neatkarīgi no tā, ko tur bijāt iestatījis, un tāpēc iestatījums izskatījās salauzts.

## Iestrēgšana / pretestība (“izkļūst”)

Aptur pļāvēju, kad tas cīnās, lai atbrīvotos, tā vietā, lai ļautu tam beržoties izsmelties.

*(v1.56.4)* **„Escaping" ir paša pļāvēja manevrs**, tāpēc Toolkit to vairs nepauzē brīdī, kad tas sākas. Kad pļāvējs uzbrauc kaut kam un atkāpjas, lai atbrīvotos, tam ir **30 sekundes**, lai tiktu ārā pats, pirms pretestības noteikums to pauzē — tāpat kā to dara oficiālā lietotne. Pļāvējs, kas arī pēc tam joprojām ir iestrēdzis, vai kas ziņo par īstu iestrēgšanas vai iesprūšanas kodu, tiek pauzēts nekavējoties kā agrāk. Tieši tas slēpās aiz „nejaušām pauzēm, kuras nespēju izskaidrot", visbiežāk tur, kur RTK signāls ir vājš un pļāvējs vairāk novirzās un slīd: šī manevra pārtraukšana tā sākumā varēja atstāt pļāvēju stāvam bez parādītas kļūdas un bez Lymow lietotnes paziņojuma. Notikumu žurnāls reģistrē katru manevru — „atbrīvojas", pēc tam vai nu pļāvēju, kas tiek vaļā, vai pauzi — un katrai pauzei, ko Toolkit nosūta, nosauc, kas pļāvēju pauzēja (pauze bez Toolkit iemesla tiek nosaukta kā oficiālā lietotne, Home Assistant vai otrs Toolkit tajā pašā kontā). Iziešana no tālvadības vairs nepauzē pļaušanu, kas nekad nebija tālvadībā.

## 🛰 RTK precizitātes aizsargs

Aptur pļaušanu, kad **pozīcijas kvalitāte pasliktinās** — slikta debesu redzamība, dreifējoša pozīcija — un turpina,
kad tā atjaunojas, lai tas nepļauj, kamēr nav drošs, kur atrodas.

Jūs izvēlaties trigerus:

- slīdnis **“sliktāk nekā” precizitāte**
- **pauze pie Float** pozīcijas
- **pauze pie Nav pozīcijas** (vispār nav satelītu fiksācijas vai ir tikai vienkāršs GPS ar metru precizitāti). Vērtē pēc diviem rādījumiem: pļāvēja pozicionēšanas karodziņa un paša RTK uztvērēja stāvokļa, ko uzraugs vaicā ik pēc dažām sekundēm — uztvērēja svaigs Fiksēts vai Float rādījums skaitās kā fiksācija, jo karodziņš viens pats pēc katras izbraukšanas no bāzes 5–30 sekundes rāda Viens punkts, kamēr uztvērējs paliek Fiksēts ar centimetru precizitāti (v1.56.3)

*(v1.55)* **Pauze pie Float darbojas pēc pļāvēja reālajiem fiksa kvalitātes skaitļiem.** Iepriekšējās versijas lasīja
Float fiksu kā "RTK fiksēts" (pļāvējs ziņo 0 = nav signāla, 1 = viens punkts, 2 = RTK Float,
3 = RTK Fixed), tāpēc Float noteikums nekad nevarēja nostrādāt un katrs ekrāns rādīja Float fiksu zaļu.
Float fikss tagad visur tiek rādīts kā Float, oranžā krāsā. Sargs arī ziņo, ko tas darīja: pauze,
ko pļāvējs ignorē, tiek reģistrēta kā `rtk_pause_unconfirmed`, un Float vai fiksa trūkums dokstacijas
labvēlības rādiusā tiek reģistrēts kā `rtk_guard_blocked` ar iemeslu. Kamēr sargs ir aktivizēts, pļāvējs
tiek uzraudzīts ik pēc 5 sekundēm.

Sliekšņus var iestatīt **katrai zonai vai kanālam** — stingri gar ceļu, vaļīgi atklātā laukā —
ar **atlaides rādiusu ap staciju**, kurā pārbaude tiek izlaista (pozīcija tieši pie stacijas parasti ir vāja,
un bez atlaides pļāvējs nekad nevarētu izbraukt). Skatiet
**[RTK un savienojuma karstuma kartes](RTK-and-Link-Heat-Maps-lv)**.

Katra pauze un turpināšana tiek **reģistrēta ar atrašanās vietu un precizitāti** tajā brīdī.

## 📡 RTK savienojuma aizsargs

**Atsevišķs, neatkarīgs** aizsargs, kas aptur pļaušanu brīdī, kad **radiosavienojums starp
RTK bāzi un pļāvēju pārtrūkst**.

Šis ir tas atteices veids, kad pļāvējs pārstāj saņemt korekcijas un **noklīst ārpus robežām**,
un tā ir cita problēma nekā slikta satelītu pozīcija — tāpēc tas ir cits aizsargs.

- Tas **apstājas uz vietas**, gaida un **automātiski turpina**, tiklīdz savienojums ir stabili atpakaļ.
- Tas apzināti **neatgriezīsies stacijā automātiski**, jo arī pieslēgšanās stacijai prasa savienojumu.
- Pēc izvēles: *apturēt arī tad, kad savienojums ir tikai vājš*, ne tikai pilnībā zudis.
- **Katrai zonai un kanālam:** LoRa mirušie punkti seko reljefam, un daudzos no tiem pļāvējs
  labi seko līdzi pēc kameras — tāpēc katrai zonai vai kanālam var iestatīt **pauzēt kā parasti**, **tikai pie
  pilnīga pārrāvuma** (ignorēt vāju savienojumu tur) vai **nekad neapturēt šeit**. Tur, kur tie pārklājas, uzvar stingrākais,
  un zonas iestatījums var būt tikai vaļīgāks par jūsu globālo.
- **Izlaist stacijas tuvumā:** stacija garāžā vai šķūnī ir pastāvīga mirusī vieta; jūs varat likt
  aizsargam pļāvēju nekustināt noteiktā attālumā no tās, lai tas nepaliktu iestrēdzis tajā
  vienā vietā, no kuras tam ir jāspēj izbraukt.

Abus iestata kartes 📡 **Savienojuma karte ⚙️** — skatiet
**[RTK un savienojuma karstuma kartes](RTK-and-Link-Heat-Maps-lv)**.

Palaidiet to līdzās precizitātes aizsargam, vai nu atsevišķi, vai nevienu — tie sadarbojas, tāpēc nekad necīnās
savā starpā par to, kad turpināt. Katra pauze un turpināšana tiek reģistrēta ar atrašanās vietu un
savienojuma vērtībām.

## Zema uzlāde (#31) → atgriezties stacijā

Zemas uzlādes kļūda sūta pļāvēju **uzlādēties un pēc tam automātiski turpināt**, tā vietā, lai atstātu to
iestrēgušu kaut kur pagalmā.

---

## 🏠 Paša pļāvēja “atgriezties stacijā kļūdas gadījumā”

Jūsu pļāvējam ir **savs** iestatījums, kas sūta to mājās brīdī, kad tas saskaras ar jebkuru kļūdu. Tas ir tas pats
iestatījums, kas oficiālajā Lymow lietotnē, un Toolkit tagad to rāda un iestata (**Iestatījumi → Drošība**),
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
nepabeigta pļaušana pēc uzlādes tiek turpināta tikai tad, kad ir ieslēgts **Iespējot automātisko uzlādi un turpināšanu**
(**Iestatījumi → Automātiskā uzlāde**, glabājas pļāvējā) — un tas izbrauc jūsu
“Turpināt pēc uzlādes līdz” līmenī. Ja šis iestatījums ir izslēgts, pļaušana paliek novietota, līdz to turpināt pats.

**Pieslēgšanās stacijai ir norādījums.** Ja sūtāt pļāvēju mājās ar pogu Uz staciju, tas paliek mājās pat
ar ieslēgtu automātisko uzlādi un turpināšanu. Tikai **Turpināt** vai jaunas pļaušanas sākšana sūta to atkal ārā.
Pirms v1.46.2 Toolkit varēja to pēc uzlādes izvest atpakaļ pats — arī tad,
kad bijāt to apzināti nosūtījis stacijā, lai izvestu no lietus.

## 📡 Vājš RTK signāls (#15)

Vājš RTK signāls ir **stāvoklis, nevis vienreizējs notikums**. Kļūmes notīrīšana, kamēr signāls joprojām ir
vājš, vienkārši izraisa to atkal, tāpēc kopš v1.46.2 atkopšana **gaida, līdz pozīcija atgriežas un paliek
atpakaļ**, pirms notīra. Mēģinājumi, kas aizturēti gaidīšanas laikā, **netiek ieskaitīti jūsu atkārtojumu ierobežojumā**, tāpēc
pļāvējs, kas uz dažām minūtēm zaudē pozīciju zem koka, netiek norakstīts pēc trim mēģinājumiem.

Tā slēdzis un atkārtojumu skaits atrodas kopā ar pārējām RTK vadīklām, sadaļā **Precizitātes karte** kartē — nevis
sarakstā Brīdinājumi un kļūdas.

## Kas tiek reģistrēts

Katra drošības pauze, automātiskā turpināšana un atkārtojums nonāk **notikumu žurnālā** sadaļā
**[Papildu dati](Advanced-Data-Tab-lv)**, ar laika zīmogu, atrašanās vietu un rādījumiem, kas to
izraisīja. Drošības darbības tiek reģistrētas **vienmēr**, pat ja esat izslēdzis vispārīgo
kļūdu/brīdinājumu plūsmu.

**Žurnāls tiek glabāts diskā.** Tas pārdzīvo restartus, atjauninājumus un pārlūkprogrammas aizvēršanu — tāpēc “ko
Toolkit izdarīja pulksten 3 naktī?” ir jautājums, uz kuru nākamajā rītā patiešām varat atbildēt.

**📋 Kopēt** pie šī žurnāla ir tas, kas jāpievieno kļūdu ziņojumam.

## Ieteicamā sākuma konfigurācija

| Aizsargs | Ieteikums |
|---|---|
| Automātiski notīrīt kļūdas un atsākt | **Ieslēgts**, **Mēģinājumi** apmēram 5; izslēdziet katru kļūdu, ko labprātāk vispirms apskatītu pats |
| Asmens pretestība | **Ieslēgts** |
| RTK precizitātes aizsargs | **Ieslēgts**, globāli vaļīgs, stingrs zonās gar ceļiem vai nolaidumiem |
| RTK savienojuma aizsargs | **Ieslēgts**, ja pļāvējs jebkad ir pazudis bezsaistē pļaušanas vidū — tad atbrīvojiet konkrētās mirušās vietas, ko esat apstiprinājis savienojuma kartē |
| Zema uzlāde → stacija | **Ieslēgts** |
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
