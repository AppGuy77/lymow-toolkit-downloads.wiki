🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt) · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · [🇵🇱 Polski](Home-Assistant-Entities-pl) · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Jūsu pļāvējs Home Assistant vidē

Šeit vienu nosaukumu «Home Assistant» dala divas dažādas lietas, un ir vērts zināt, kuru no tām
vēlaties:

| | Kas tas ir |
|---|---|
| **[Lietotne (papildinājums)](Install-Home-Assistant-lv)** | Viss Toolkit informācijas panelis, kas darbojas jūsu Home Assistant iekārtā. |
| **Šī lapa** | Publicē jūsu pļāvēju **Home Assistant vidē** kā ierīci ar entītijām, kurām varat veidot automatizācijas. |

Tie darbojas kopā, un katru var lietot atsevišķi. Šī lapa ir par otro.

---

> **Nav Home Assistant?** Tie paši paziņojumi sasniedz jūsu tālruni bez lietotnes un bez Home Assistant:
> **[Push paziņojumi](Push-Notifications-lv)**. Vienlaikus viens kanāls — viena ieslēgšana izslēdz otru.

## Ko jūs iegūstat

Ierīci ar aptuveni **70 entītijām**: akumulators, statuss un kļūdas, RTK pozīcija, precizitāte, satelīti
un korekciju vecums, WiFi vai 4G ar signāla stiprumu, pļaušanas augstums, asmeņu un braukšanas ātrums,
sesijas platība, laiks un progress, kopējie rādītāji, karšu inventārs, programmaparatūras un sērijas numuri.

**RTK fix** ir Toolkit spriedums, nevis neapstrādātais karodziņš: pļāvēja pozicionēšanas karodziņš, ko paceļ paša RTK uztvērēja svaigais rādījums, kad tas saka Fiksēts vai Float — tā pati vērtība, ko vērtē precizitātes uzraugs (v2.2.2). Neapstrādātais karodziņš joprojām ir pieejams kā **Position quality**.

Divas visnoderīgākās ir **Pašreizējā zona** un **Pašreizējais kanāls**. Pļāvējs neziņo nevienu no tām — Toolkit
tās aprēķina no tā pozīcijas attiecībā pret jūsu karti. Tur, kur zonas pārklājas, Pašreizējā zona ir tā, kas tiek pļauta — zona, kuru notiekošā pļaušana izvēlējās un vēl nav pabeigusi — nevis jebkurš daudzstūris, kurā pļāvējs nejauši atrodas. **Stacijas kanālā**, kad tas ieslēdzas, ir tīrs
garāžas durvju trigeris — daudz labāks nekā minēšana tikai pēc statusa.

**Atļaut Home Assistant vadīt pļāvēju** ieslēgšana pievieno pļāvēja entītiju (sākt, pauzēt, uz staciju), Uz staciju (paturēt uzdevumu), Uz staciju un atcelt uzdevumu, Atcelt uzdevumu, Notīrīt kļūdu, Pašpārbaude un Gaismu slēdzi, lai jūsu automatizācijas un paziņojumu pogas varētu darboties ar pļāvēju. Ieslēdzot to, tiek jautāts, vai pļāvējam jāpaliek savienotam ar mākoni vai tikai jāreaģē uz komandām *(v2.8.6)* — skatiet **Vienmēr uzturēt savienojumu** lapā **[Iestatījumi](Settings-Tab-lv)**. Tālvadības braukšana nav Home Assistant entītija: tas ir paša Toolkit tālvadības skats informācijas panelī. **Rūpnīcas iestatījumu atjaunošana nekad netiek atklāta.**

> Sākot ar v1.50.2, atsevišķas kameras entītijas vai Kameras slēdža nav — tiešraides kamera atrodas
> informācijas paneļa tālvadības kartītē (paša Toolkit cilnē Tālvadība, iegulta zemāk). Ja jums bija vecā
> kameras entītija, atjaunināšana to jūsu vietā noņem.

---

## Entītiju nosaukumi

Pļāvēja entītijas tiek nosauktas pļāvēja vārdā: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`,
`lawn_mower.johnny_5_mower` (atstarpes kļūst par pasvītrām). Jaunas entītijas šos nosaukumus saņem pašas. Jau esošās
entītijas patur savus vecos nosaukumus (piemēram, `sensor.device_3ee0c0ecf1e4_battery`), līdz tās pārdēvējat sadaļā
**Iestatījumi → Home Assistant → Entītiju nosaukumi**:

| | |
|---|---|
| **Priekšskatīt** | Rāda katras entītijas veco un jauno nosaukumu, automatizācijas, skriptus, ainas un informācijas paneļus, kas tiktu atjaunināti, un visu, kas jāmaina ar roku. Neko nemaina. |
| **Pārdēvēt tagad** | Saglabā rezerves kopiju, pārdēvē entītijas (to vēsture pārceļas līdzi) un atjaunina automatizācijas, skriptus, ainas un informācijas paneļus, kas tās izmanto. Vienumi, kas glabājas YAML failos, tiek uzskaitīti ar precīzu izmaiņu, kas jāveic ar roku. |
| **Lejupielādēt** | Saglabā šos vienumus **pašreizējā veidā** vai **ar ID pēc pļāvēja nosaukuma**, zem tiem pievienojot katra vecā un jaunā nosaukuma sarakstu meklēšanai un aizstāšanai. |
| **Atjaunot / Atjaunināt** | Ieliek lejupielādētu (vai rediģētu) failu atpakaļ Home Assistant vidē, pirms tam izveidojot rezerves kopiju tam, ko tas aizstāj. |

Izslēdzot **Iespējot Home Assistant un automatizācijas**, vispirms tiek saglabāta tā pati rezerves kopija; ieslēdzot to,
entītijas tiek nosauktas pļāvēja vārdā un tiek atjaunināts viss, kas tās izmanto.

## Ieslēgšana

Sadaļā **Iestatījumi → Home Assistant** ir divi konteineri, katrs ar savu slēdzi. **Tālruņa paziņojumi** ir augšā un
neprasa neko citu. **Home Assistant un automatizācijas** ir zem tā: viens slēdzis — **Iespējot Home Assistant un automatizācijas**.

Home Assistant ar šādām ierīcēm sazinās pa MQTT, tāpēc tam vajadzīgs brokeris: papildinājums **Mosquitto broker**.

- **Home Assistant papildinājumā:** ja Mosquitto vēl nav instalēts, virs slēdža ir poga **Instalēt Mosquitto**,
  kas atver papildinājuma lapu jaunā logā; slēdzis paliek pelēkots, kamēr Mosquitto nedarbojas, un pēc tam
  atdzīvojas pats bez pārlādēšanas. Kad tas ir ieslēgts, papildinājums paņem brokera pierakstīšanos no Home Assistant Supervisor
  un pats pievieno MQTT integrāciju, Lawn apgabalu un informācijas paneli. Ne adreses, ne paroles, ne piekļuves marķiera.
  Ja Mosquitto vēlāk apstājas, iestatīšana norāda to palaist (vai instalēt) sadaļā Settings → Add-ons → Mosquitto broker — Home
  Assistant neļauj papildinājumam palaist citus papildinājumus *(v2.8.1)*.
- **Windows, Docker, Linux vai macOS:** vispirms atveriet **Home Assistant adrese un piekļuves marķieris (nepieciešams ārpus pievienojumprogrammas)** virs slēdža un ievadiet
  tos (marķieris nāk no jūsu Home Assistant profila → Drošība → Ilgtermiņa piekļuves marķieri). Slēdzis
  pēc tam iestata visu, instalējot un palaižot Mosquitto caur šo marķieri, ja jūsu Home Assistant ir papildinājumi.

**Pirms ieslēgšanas** Toolkit meklē visu, kas varētu konfliktēt, un lūdz jūsu apstiprinājumu: Lymow-HA
integrāciju (tā un Toolkit dala vienu Lymow mākoņa savienojumu un izmet viens otru), automatizācijas, kas
jau atsaucas uz Lymow, MQTT integrāciju, kas norāda uz citu brokeri, — un iepriekšēju Toolkit instalāciju, kuras pļāvēju
ierīces, informācijas paneļi un Lawn apgabals tiek izmantoti atkārtoti uz vietas un kuras vecās brokera pierakstīšanās tiek noņemtas.

**Tas salabo sevi pats.** Katrā palaišanas reizē, tiklīdz pļāvējs ir tiešsaistē, Toolkit pārbauda, ka Home Assistant atbild, ka
brokeris pieņem saglabāto pierakstīšanos un ka pļāvēja entītijas ir uz vietas, un pats izpilda iestatīšanu vēlreiz, ja
kaut kas nav kārtībā. Vienīgais, ko tas nevar salabot, ir marķieris, kuru Home Assistant noraida: panelis to pasaka un lūdz jaunu.
Jums nekad nav jādzēš dati un jāsāk no jauna.

## Informācijas panelis, ko tas izveido

Viens informācijas panelis katram pļāvējam, nosaukts pļāvēja vārdā: pārskata rinda ar akumulatoru, statusu un kļūdām un zem tās
paša Toolkit **tālvadības skats** — tiešraides kamera un kursorsvira —, iegults no Toolkit. Nekas cits: tālvadības
braukšana nenotiek caur Home Assistant entītijām, un nav ne braukšanas pogu, ne kartīšu «Kur tas atrodas» un
«Vadība». Katra entītija joprojām ir pļāvēja ierīces lapā un Pārskatā jūsu automatizācijām.

Windows, Docker, Linux un macOS informācijas panelis ir Home Assistant sānjoslā ar robota ikonu. Papildinājumā
sānjoslas ieraksts ir pats Toolkit, tāpēc informācijas paneli sasniedz no Pārskata vai pēc tā adreses.

## Tālruņa paziņojumi

**Iestatījumi → Home Assistant → Tālruņa paziņojumi** — savs konteiners ar savu slēdzi (v1.60.2). Tam
**nav** vajadzīgs ne «Iespējot Home Assistant un automatizācijas», ne brokeris, ne kāda iestatīšana: push ziņas iet caur pašu Home Assistant uz
katru tālruni, kurā ir Home Assistant Companion lietotne. Papildinājumā nav vispār nekā, kas jāiestata; Windows,
Docker vai Linux tas izmanto Home Assistant adresi un piekļuves marķieri no konteinera «Home Assistant un automatizācijas» zemāk.

Ziņas ir īsas ar nolūku — tālrunis kā virsrakstu rāda pļāvēja nosaukumu, pamatteksts pasaka, ko tas dara:

| Pļaušana | Stacija un uzlāde | Problēmas | Toolkit darbības |
|---|---|---|---|
| Pļaušana sākta: Priekšējais, Aizmugurējais zāliens | Atgriežas stacijā uzlādēties — atlikusi uzdevuma daļa | Kļūda: asmeņu motors iestrēdzis | Grafiks «Darba dienas» neizdevās: … |
| Turpina uzdevumu: Aizmugurējais zāliens | Atgriežas stacijā uzlādēties — uzdevums pabeigts | AVĀRIJAS APTURĒŠANA | Grafiks «Darba dienas» izlaists: … |
| Zona pabeigta: Aizmugurējais zāliens | Pilnībā uzlādēts | Kļūda notīrīta | Toolkit atjaunināts uz 1.60.2 |
| Uzdevums pabeigts: 3 zonas, 412 m², 58 min (41%) | Apstājies pagalmā | Iestrēdzis zonā Aizmugurējais zāliens | Toolkit atjaunināšana neizdevās |
| Uzdevums atcelts / Uzdevums beidzies pie 41% — nepabeigts | | Pacelts | Nepieciešama jūsu palīdzība: automātiskā turpināšana padevās |
| Pauzē zonā Aizmugurējais zāliens / Pauzē: zema RTK precizitāte | | Bezsaistē / Atkal tiešsaistē | PAUZE NAV APSTIPRINĀTA, joprojām pļauj |
| | | Ģeožoga bloķēšana | Drošības aizsargs «RTK precizitāte» atteica |
| | | Uzlādes kļūme | Drošības apturēšana: … |
| | | Pļāvēja ziņojums #15 | Pabeigts 1. gājiens no 2 / Vairāku gājienu pļaušana apturēta: … |
| | | | Pierakstieties Lymow vēlreiz |
| | | | Pļaušana atcelta: to nesāka Toolkit |

Cēlonis un sekas ir viena push ziņa: kad Toolkit pauzē pļāvēju RTK precizitātes vai zudušā bāzes savienojuma dēļ, rinda
«Pauzē» nes iemeslu, un pļāvēja paša «Pauzē» mirkli vēlāk netiek atkārtots; turpināšana, ko veica Toolkit, ietilpst
rindā «Turpina uzdevumu» («Turpina uzdevumu: Aizmugurējais zāliens, RTK atpakaļ»). **Turpina uzdevumu** nosauc uzdevuma pirmo zonu, ko
pļāvējs vēl nav pabeidzis — kurp tas dodas, pat ja tas izbrauc no stacijas. **Katrs brauciens uz staciju ir viena push
ziņa** *(v2.8.5)*, kas tiek nosūtīta, tiklīdz zināms tā iznākums: «Atgriežas stacijā uzlādēties — atlikusi uzdevuma daļa» (vai «atlikusi uzdevuma daļa,
pats neturpinās», ja «Uzlāde un turpināšana» ir izslēgta, plus «(lietus)» atgriešanās gadījumā lietus dēļ), «— uzdevums pabeigts», «— uzdevums
atcelts» vai «— uzdevums beidzies pie 41%». Uzlādes pārtraukums ir šī push ziņa un pēc tam «Turpina uzdevumu»; «Pilnībā uzlādēts» tam netiek sūtīts.
Kļūdas brauciens uz mājām tiek paziņots ar pašas kļūdas push ziņu. «Dodas uz staciju», «Stacijā», «Lietus» un došanās uz staciju zemas uzlādes dēļ joprojām
izsauc Home Assistant notikumu, taču netiek sūtīti uz tālruni. «Kļūda» desmit sekundes gaida kļūmes nosaukumu.

**Katram paziņojumam ir savs slēdzis.** **Izvēlēties paziņojumus…** atver pilnu 31 ziņas sarakstu — viena rinda
katrai ziņai, katra ar ieslēgšanas/izslēgšanas slēdzi, precīzu tekstu, ko rādīs tālrunis, un pogu **Testēt**, kas šo vienu
ziņu tūlīt nosūta uz jūsu tālruņiem. «Visus ieslēgt» / «Visus izslēgt» katrai grupai, «Noklusējumi» un meklēšanas lodziņš; skaitlis blakus pogai rāda,
cik ir ieslēgtas. Tas ir viens saraksts visam kontam, saglabāts Toolkit, tāpēc katrs pārlūks redz vienu un to pašu. Ziņa
tiek nosūtīta tikai tad, ja «Push paziņojumi Home Assistant lietotnē» ir ieslēgts, tās grupa ir ieslēgta un tās pašas slēdzis ir ieslēgts; notikumu entītija joprojām nostrādā
pie katra notikuma. Ziņas un to pogas pienāk valodā, kas iestatīta Iestatījumos. Pogas **Pauze, Turpināt, Uz staciju, Apturēt un
uz staciju, Atcelt uzdevumu un Notīrīt kļūdu** ir pievienotas paziņojumam un izmanto to pašu komandu ceļu kā informācijas paneļa pogas, tāpēc
tām vajadzīgs **Atļaut Home Assistant vadīt pļāvēju**. Katrs notikums arī nostrādā kā Home Assistant **notikumu entītija** katram
pļāvējam — jūsu pašu automatizācijām un skaļruņu paziņojumiem.

Paziņojumi nav atkarīgi no notikumu žurnāla: tie tiek sūtīti arī tad, ja «Ierakstīt notikumus» ir izslēgts.

---

## Izslēgšana

Izslēdziet **Iespējot Home Assistant un automatizācijas**. Publicēšana apstājas, un saraksts ļauj izvēlēties, ko noņemt: pļāvēju
ierīces un to entītijas, kā arī informācijas paneļus un Lawn apgabalu (abi pēc noklusējuma atzīmēti). MQTT integrācija,
tās pierakstīšanās un Mosquitto brokeris tiek piedāvāti tikai tad, ja nekas cits Home Assistant vidē MQTT neizmanto, un pēc noklusējuma
nav atzīmēti — kāda cita Zigbee tilts vai sensori nekad neaiziet līdzi Toolkit. Papildinājumā pašu Mosquitto noņem
sadaļā Settings → Add-ons: Home Assistant neļauj papildinājumam noņemt citus papildinājumus, tāpēc saraksts to norāda
*(v2.8.1)*. Jūsu iestatījumi un marķieris tiek saglabāti, tāpēc
atkārtota ieslēgšana ir viens klikšķis. Izslēgts paliek izslēgts, arī papildinājumā.

## Problēmas?

**"Home Assistant already has an MQTT integration…"** — Home Assistant atļauj tikai vienu MQTT integrāciju,
un neviena no jūsu pļāvēja entītijām neatnāca caur to, kas tam ir, tāpēc tā norāda uz citu brokeri. Noņemiet
to sadaļā **Settings → Devices & Services → MQTT**, pēc tam izslēdziet **Iespējot Home Assistant un automatizācijas** un ieslēdziet atkal, neatzīmējot noņemšanas izvēles rūtiņas. Ja tikko ieslēdzāt
plūsmu, vispirms uzgaidiet dažas sekundes un mēģiniet vēlreiz.

**Home Assistant vidē nekas neparādās** — pārbaudiet, vai **Iespējot Home Assistant un automatizācijas** ir ieslēgts un panelis
rāda **Ieslēgts.** ar entītiju skaitu. Brokera adrese, lietotājvārds un parole ir ierastie vaininieki.

**Pogu un slēdžu nav** — **Atļaut Home Assistant vadīt pļāvēju** ir izslēgts. Kad tas ir izslēgts, tie vispār
netiek publicēti, tāpēc Home Assistant vidē nav ko atrast.

**"Home Assistant rejected the token"** — marķierus var atsaukt, un tie nepārdzīvo dažas atjaunošanas.
Izveidojiet jaunu un ielīmējiet to vēlreiz.

**«Šis Toolkit nepublicē: brokeris neapstiprināja savienojumu.»** — parasti brokera pierakstīšanās ir
izdzēsta Home Assistant vidē. Izslēdziet **Iespējot Home Assistant un automatizācijas** un ieslēdziet atkal, neatzīmējot noņemšanas izvēles rūtiņas: tas pamana, ka pierakstīšanās
vairs nedarbojas, izveido jaunu un atkal izveido savienojumu. Jūsu paša brokeris nekad netiek aiztikts.

Vairāk sadaļā **[Problēmu novēršana](Troubleshooting-lv)**.
