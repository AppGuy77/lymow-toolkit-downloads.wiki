🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt) · [🇨🇳 简体中文](Fleet-Mode-zh) · [🇵🇱 Polski](Fleet-Mode-pl) · [🇭🇷 Hrvatski](Fleet-Mode-hr) · [🇸🇮 Slovenščina](Fleet-Mode-sl) · [🇳🇴 Norsk bokmål](Fleet-Mode-nb) · [🇲🇾 Bahasa Melayu](Fleet-Mode-ms) · [🇮🇳 தமிழ்](Fleet-Mode-ta)

# Flotes režīms

Flotes režīms darbina **divus vai vairākus pļāvējus kā vienu**. Tas ir v2 pastāvēšanas iemesls. Visam šeit vajadzīgs 🚜 slēdzis galvenē, kas parādās tikai tad, ja jūsu Lymow kontā ir vairāk nekā viens pļāvējs.

## Slēdzis

🚜 galvenē. **Ieslēgts:** katrs izvēlētās vietas pļāvējs tiek rādīts vienā kartē, un pļaušanas vadība darbojas uz floti. **Izslēgts:** viena pļāvēja Toolkit tieši tāpat kā līdz šim, ar pļāvēja atlasītāju galvenē. Izvēle tiek atcerēta serverī, tāpēc tā saglabājas pēc restartiem, citos pārlūkos un pēc atjauninājumiem.

## Atrašanās vietas

**Iestatījumi → Atrašanās vietas.** Izveidojiet nosauktas vietas ("Mājas", "Īre") un piešķiriet katru pļāvēju vienai no tām. Galvenes pļāvēja atlasītājs flotes režīmā kļūst par **atrašanās vietas atlasītāju**: karte, kameras, flotes atlasītāji un katrs pļāvēja atlasītājs rāda tikai šīs vietas pļāvējus. "Visas atrašanās vietas" rāda katru pļāvēju. Nepiešķirts pļāvējs ir redzams tikai sadaļā "Visas atrašanās vietas".

**Iestatījumi → Laika josla → Atrašanās vietu laika joslas:** katrai vietai var būt sava josla. Plānotās pļaušanas, nakts gaisma un šīs vietas pļāvēju oficiālās lietotnes grafiki darbojas pēc tās. Atstājiet vietu uz "Toolkit laika josla", lai izmantotu joslu augstāk; bez atrašanās vietām šī viena josla attiecas uz katru pļāvēju.

## Flotes karte

Katra pļāvēja zonas vienā kartē, katra pļāvēja kontūra **savā krāsā**, plus tā tiešā atrašanās vieta pļaušanas laikā vai uzlādes stacija miera stāvoklī. Atverot karte pietuvina atrašanās vietu. Ieslēgtie pārklājumi — nopļautā platība, svaigums, precizitātes siltums, savienojuma siltums — tiek zīmēti katram pļāvējam. Nopļautā platība un svaigums nāk no katra pļāvēja mākoņa vēstures, tāpēc katra instalācija rāda vienu un to pašu ainu.

**Pļāvēju krāsas:** punkts blakus pļāvēja nosaukumam kopsavilkumā ir krāsu atlasītājs. Krāsa, ko jau izmanto cits pļāvējs, tiek noraidīta. Krāsa tiek saglabāta serverī un izmantota kartē, leģendā, kalendārā un kameru režģī.

**Statusa josla** virs kartes skaita floti: "1 Pļauj · 1 Uzlādējas · 0 Pauzē", kā arī Gaida, Dodas uz staciju, Kļūme vai Tālvadība, kad kāds pļāvējs ir šādā stāvoklī.

## Pļaušanas vadība flotes režīmā

Peldošā josla paliek. Mainās tas, kurp nonāk komanda:

- **Sākt pļaušanu:** poga Sākt pļaušanu vienmēr ir joslā, pat kamēr cits pļāvējs ir ārā vai pauzēts, tāpēc pļāvējus var izsūtīt pa vienam. Izvēlieties zonas flotes kartē — no jebkura pļāvēja — un katra zona tiek nosūtīta pļāvējam, kuram tā pieder. Nekas nav izvēlēts = jūs izvēlaties, kuri pļāvēji pļauj visas savas zonas. Jebkurā gadījumā atlasītājs piedāvā tikai pļāvējus, kas var sākt tagad — tas, kas jau pļauj, dodas uz staciju vai kuram ir nepabeigta pļaušana, kas jāturpina, netiek uzskaitīts.
- **Kurš ko pļauj** *(v2.15.0)*: ja izvēlētās zonas atrodas vairāk nekā viena pļāvēja kartē, «Sākt pļaušanu» atver **Sākt pļaušanu — kurš
  ko pļauj**: pa vienai rindai katrai zāliena daļai ar pļāvēju, kas to pļauj (tās pašas pļāvējs, ja tas ir brīvs; aizņemtu pļāvēju
  izvēlēties nevar), un **Pēc tam** — **otrais gājiens** pēc izvēles ar citu pļāvēju tajā pašā laukumā, piemēram, vispirms Lymow One,
  pēc tam Lymow One Plus. Otrais gājiens sākas, tiklīdz pirmais pļāvējs ziņo, ka zona pabeigta; tas gaida,
  kamēr šis pļāvējs ir aizņemts vai tam ir «Netraucēt» stundas, un tiek atmests, ar rindu notikumu žurnālā, ja pirmā
  pļaušana beidzas, nepabeidzot zonu, vai pēc vienas dienas.
- **Pauze, Turpināt, Uz staciju, Atcelt uzdevumu, Notīrīt kļūmi:** atveras atlasītājs ar **tikai tiem pļāvējiem, uz kuriem darbība attiecas šobrīd** — pļaujošie Pauzei, pauzētie Turpināt, ar kļūmi — Notīrīt kļūmi. Pieskarieties, lai izvēlētos, apstipriniet. Pauzētam pļāvējam vienmēr ir poga **Turpināt**, katrā lapā, arī tad, kad cits pļāvējs pļauj.
- Pļāvējam, kas uzlādējas ar **nepabeigtu pļaušanu**, tiek piedāvāts **Turpināt**, nekad Sākt pļaušanu (Sākšana izmestu atlikušo pļaušanu). Poga Uz staciju ir paslēpta, kamēr pļāvējs dodas uz staciju, uzlādējas vai ir uzlādēts.
- **Vairāku gājienu pļaušana** flotes režīmā: izvēlieties zonas, iestatiet gājienus, Sākt — katrs pļāvējs veic savu vairāku gājienu pļaušanu ar savām zonām.

Katra flotes nosūtītā komanda tiek ierakstīta attiecīgā pļāvēja notikumu žurnālā: "🧹 Kļūmes notīrīšana nosūtīta — sūtītājs: Flotes atlasītājs".

## Cilnes katram pļāvējam

Flotes režīmā **Tālvadība**, **Papildu dati** un **Iestatījumi** augšpusē saņem atlasītāju **Pļāvējs** ar izvēlētās vietas pļāvējiem. Izvēlieties pļāvēju, un viss cilnē tiek pārlādēts tam: Tālvadība atkārtoti pieslēdz savu ligzdu un kameru, Papildu dati pārlādē katru žurnālu un paneli, Iestatījumi pārlādē savas pļāvējam specifiskās sadaļas (Brīdinājumi un kļūdas, Uzlāde un turpināšana, Pļaušanas opcijas, Kartes). Vietas maiņa galvenē no jauna aizpilda atlasītājus un pārslēdz katru cilni uz šīs vietas pļāvēju.

## Kalendārs

Kalendārs uzskaita katra pļāvēja zonas. Izvēlieties zonas no jebkura pļāvēja — katrs pļauj savas — vai ieplānojiet "visas zonas" katram vietas pļāvējam. Grafiks tiek glabāts katram pļāvējam (pa vienai kopijai, sasaistītām), tāpēc Iespējot / atspējot, ▶ Tagad, Izlaist un Dzēst darbojas uz katra pļāvēja kopiju. Vairāku karšu izvēles arī tiek grupētas pa pļāvējiem.

## Kameras

- **Kameras atlasītājs:** kartes kamerai ir pļāvēju nolaižamais saraksts — vērsiet to uz jebkuru pļāvēju.
- **Kameru režģis:** 📷 kartē flotes režīmā atver visu pļāvēju kameras vienlaikus. Pieskarieties attēlam, lai redzētu tikai šo kameru pilnekrānā (pārējās plūsmas apstājas); ⊞ Režģis atgriež režģi un tās atkal palaiž. Katrai flīzei ir savs **Auto / WiFi / 4G** savienojums (viens iestatījums katram pļāvējam, kopīgs ar cilni Tālvadība un Pārskata kameru, saglabāts serverī), sarkans **✕** plūsmas noņemšanai, slēdzis **Paturēt ieslēgtu** (šī kamera paliek tiešraidē, kad lapa ir fonā; pārējās apstājas un atsāk, kad atgriežaties), gaismas poga, telemetrijas josla un pļāvēja uzdevumu pogas.
- **Ārpus mājām** (attālā saite, Nabu Casa) katra flīze uzreiz izmanto Toolkit releju, nevis mēģina izveidot
  tiešu savienojumu, kas cauri tunelim nevar tikt (v2.1.8) — attēli parādās dažās sekundēs, nevis pēc pusminūtes.
- **Tālruņi:** režģis vertikāli ir viena kolonna, horizontāli — divas; pārējo velciet. Pilnekrāns ir **tikai horizontāli**: pieskarieties ⛶ vertikāli, un attēls tiek rādīts sāniski, līdz pagriežat tālruni; pagrieziet atpakaļ vertikāli, un pilnekrāns beidzas.
- 4G plūsmas izmanto pļāvēja datu plānu. Toolkit pusē ierobežojuma nav — katra flīze izlemj pati.

## Pļaušanas iestatījumu saglabāšana un sūtīšana

Flotes režīmā **Saglabāt** bez izvēlētām zonām nosūta iestatījumus **visām zonām katram pļāvējam kartē**; ja zonas ir izvēlētas,
tiek jautāts **Atlasītās zonas** vai **Visas zonas**, un katras zonas iestatījumi tiek nosūtīti pļāvējam, kuram tā pieder *(v2.10.3)*.
**Iestatījumi → Sūtīt citiem pļāvējiem** ar vienu pogu **Sūtīt visām zonām** nosūta Pārskatā redzamos pļaušanas iestatījumus visām to pļāvēju zonām, kurus izvēlaties
(sākumā izvēlēti ir visi). Katra pļāvēja ieraksts tiek nolasīts atpakaļ un apstiprināts tā notikumu žurnālā. **Sākt pļaušanu** bez izvēlētām zonām
joprojām vispirms jautā, kurus pļāvējus, tāpēc varat pļaut visas zonas tikai vienam.

## Brīdinājumi un kļūdas (katram pļāvējam)

**Automātiski turpināt pēc apstāšanās** tagad darbojas patstāvīgi. Kļūme aptur pļāvēju, Toolkit nogaida jūsu aizkavi, notīra kļūmi un nosūta Turpināt, līdz **Mēģinājumi** reizēm. Kļūmju sarakstā **izslēdzat kļūmi** (pļāvējs tad gaida jūs) vai piešķirat tai savu mēģinājumu skaitu. **Iespējot drošības autopauzi** nosaka tikai to, vai Toolkit pats aptur pļāvēju, kad pļaušanas laikā parādās kļūme vai pretestība. Katra kļūme tiek ierakstīta pēc nosaukuma neatkarīgi no slēdžiem, kopā ar to, ko Toolkit darīja.
