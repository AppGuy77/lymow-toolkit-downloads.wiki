🌐 [🇬🇧 English](Remote-Tab) · [🇳🇱 Nederlands](Remote-Tab-nl) · [🇩🇪 Deutsch](Remote-Tab-de) · [🇫🇷 Français](Remote-Tab-fr) · [🇪🇸 Español](Remote-Tab-es) · [🇩🇰 Dansk](Remote-Tab-da) · [🇫🇮 Suomi](Remote-Tab-fi) · [🇸🇪 Svenska](Remote-Tab-sv) · [🇨🇿 Čeština](Remote-Tab-cs) · [🇸🇰 Slovenčina](Remote-Tab-sk) · [🇭🇺 Magyar](Remote-Tab-hu) · [🇪🇪 Eesti](Remote-Tab-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Remote-Tab-lt) · [🇮🇹 Italiano](Remote-Tab-it) · [🇵🇹 Português](Remote-Tab-pt)

# 📷 Cilne “Tālvadība”

Vērojiet caur pļāvēja kameru un vadiet to pats.

> ⚠️ **Asmeņi.** Manuāla asmeņu griešana kustina īstus asmeņus. Turiet cilvēkus, mājdzīvniekus un rokas nost, un
> nekad nedariet to ar pļāvēju apgāztu otrādi vai paceltu. Sk.
> **[Drošība un atruna](Safety-and-Disclaimer-lv)**.

## Tiešraides kamera un braukšana 🧰

Skatieties tiešraides kameru un vadiet pļāvēju ar ekrāna kursorsviru. **Bultiņas atbloķējas tikai tad, kad
kamera patiešām darbojas**, lai jūs vienmēr redzētu, kurp to sūtāt. *(v1.55)* **Nav attēla,
nav braukšanas:** pļāvēju var vadīt tikai tad, kamēr pienāk tiešraides attēls — tas pats noteikums, kas asmeņiem
ir bijis vienmēr — un tas tiek nodrošināts serverī, ne tikai pārlūkā. Sastindzis
attēls dažu sekunžu laikā atspējo kursorsviru, aptur asmeņus un iziet no tālvadības. Pagrieziet tālruni —
vai datorā noklikšķiniet uz pogas **⛶** uz attēla — pilnekrāna skatam ar pozīcijas
minikarti. Tālruņos tas ir jūsu tālruņa **īstais pilnekrāns** (pārlūka joslas pazūd;
iPhone var prasīt vienu pieskārienu). Ja tālrunis iziet no pilnekrāna — tastatūra, paziņojums,
nejaušs vilkums — centrēta poga **⛶** uz attēla atved jūs tieši atpakaļ. Nospiežot
**✕ Iziet**, jūs paliekat ārā, līdz atkal pagriežat tālruni vai pats pieskaraties **⛶**.

**Braukšanas ātrums** ir regulējams turpat cilnē “Tālvadība”.

> **Piezīme par “moving speed” (braukšanas ātrumu):** pļāvēja *pļaušanas* ātrums tiek iestatīts pļaušanas sākumā, nevis
> tiešsaistē. Nav mākoņa komandas, kas mainītu, cik ātri tas brauc pļaušanas laikā — tas ir
> pieejams tikai caur Bluetooth oficiālajā lietotnē — tāpēc Toolkit neizliekas, ka to piedāvā. Cilnes
> “Tālvadība” braukšanas ātrums vada manuālu braukšanu, un pļaušanas ātrums atrodas
> **[Pļaušanas iestatījumi](Cutting-Settings-Explained-lv)**.

## Wi-Fi vai 4G — un jūsu datu rēķins

Kamera straumē neatkarīgi no tā, vai pļāvējs ir jūsu mājas **Wi-Fi** tīklā vai laukā ar **4G/mobilo tīklu**.

- Tas **vispirms izmanto Wi-Fi** (bez mobilajiem datiem) un pats pārslēdzas uz 4G, atgriežoties
  Wi-Fi tajā brīdī, kad pļāvējs tur atkal ir sasniedzams.
- Statuss **vienmēr pasaka, kurā no tiem esat**, tāpēc jūs zināt, kad tērējat
  mobilos datus.
- **Ārpus mājām vai tad, kad tiešais savienojums neizveidojas, attēls nāk “caur Toolkit”** (v1.56.2): Toolkit
  paņem pļāvēja kameras attēlu jūsu mājas tīklā un pārraida to jums pa savu pieteikto savienojumu — caur
  attālo saiti, Home Assistant un Nabu Casa. Drošās lapas to atkodē programmatūriski, iPhone to atskaņo kā
  Apple HLS, bet Windows dators, kas lapu atver ar vienkāršu `http://` (Home Assistant lokālajā tīklā,
  `http://<address>:8787`), to atskaņo pa WebRTC caur Toolkit datora portu **8788** (UDP + TCP), ko atver
  Windows instalētājs. Kad relejs attēlu parādīt nevar, statuss precīzi pasaka, kāpēc.
- Vadīkla **Kameras saite** (**Auto / Wi-Fi / 4G**) ļauj to uzspiest. Atstājiet to uz **Auto**
  vai izvēlieties **4G**, ja jūsu pļāvējs vienmēr darbojas tikai mobilajā tīklā. Tā ir abos kameras skatos un
  pilnekrānā. *(v1.55)* Jūsu izvēle tiek saglabāta serverī, tāpēc katrs pārlūks un tālrunis atveras
  pēdējā izvēlētajā režīmā.
- *(v1.55)* **Kamera atkārtoti savienojas pati** pēc zaudēta vai sastinguša attēla, katrā
  savienojuma režīmā: tā mēģina **ik pēc 5 sekundēm** — režīmā tikai Wi-Fi, tiklīdz pļāvēja paša Wi-Fi
  signāls sasniedz jūsu Wi-Fi līmeni (**-70 dBm**, ja vien jūs to nemainījāt) — un gaidot rāda
  signāla tiešo rādījumu. Tā turpina mēģināt tik ilgi, kamēr kamera ir atvērta.
- *(v1.56)* **Signāla līmeņus iestatāt jūs paši**, katram pļāvējam, sadaļā **Iestatījumi → Kamera**:
  Wi-Fi signāls, pie kura tikai Wi-Fi atkārtoti savienojas, neobligāts minimālais 4G signāls pirms
  katra 4G mēģinājuma, noteikums, pēc kura Auto pamet Wi-Fi par labu 4G (zaudētie kadri sekundē vai
  Wi-Fi signāla līmenis, katram savs slīdnis), un Wi-Fi signāls, pie kura Auto atgriežas. Tiešraides
  rinda rāda pļāvēja pašreizējos Wi-Fi un 4G rādījumus, lai līmeni izvēlētos pēc īstā skaitļa. Skatiet
  **[Iestatījumi](Settings-Tab-lv)**.

> ### 📍 Tam, kur instalējat Toolkit, ir nozīme — tikai kamerai
> Viss pārējais notiek caur mākoni, tāpēc Toolkit var atrasties **jebkurā pastāvīgi ieslēgtā datorā
> ar internetu**. Vienīgais izņēmums ir **bezmaksas Wi-Fi kameras ceļš**, kas darbojas tikai tad, kad
> Toolkit ir **tajā pašā tīklā, kur pļāvējs**. Instalējiet to citur, un kamera
> **vienmēr izmantos 4G — tie ir mobilie dati jūsu pļāvēja SIM kartē**. Vairumam cilvēku labākais ir palaist
> to mājās blakus pļāvējam: bezmaksas Wi-Fi kamera mājās, 4G tikai tad, kad pļāvējs
> aizklīst ārpus Wi-Fi tvēruma.

### Ja kamera nesākas

- **Wi-Fi kamera vienmēr pārslēdzas uz 4G? Vispirms pārbaudiet sava maršrutētāja multicast iestatījumus.**
  Wi-Fi attēls ir tiešs savienojums starp jūsu tālruni/datoru un pļāvēju, un tie atrod viens otru,
  izmantojot multicast. Ieslēdziet **multicast routing** (LAN → IPTV) *un* **IGMP Snooping**
  (Wireless → Professional). Ja kaut viens no tiem ir izslēgts, Wi-Fi kamera nekad nevar savienoties — ne
  Toolkit, *ne* oficiālajā Lymow lietotnē — kamēr 4G turpina strādāt. Sk.
  **[Problēmu novēršana](Troubleshooting-lv)** par pārbaudītu piemēru.
- Pļāvējam jābūt **nomodā**. Kamera, kas ziņo “starting…” un nekad nepienāk, visbiežāk
  ir pļāvējs, kas guļ vai ir stacijā ar neieslēgtu kameru — pamodiniet to un mēģiniet ar pļāvēju
  nost no stacijas.
- 4G palaišana tiek novērota: ja video nepienāk, tas automātiski atkārto mēģinājumu **vienu reizi** un pēc tam
  skaidri pasaka, ka nevarēja sākt, nevis riņķojot mūžīgi.
- Straume, kas pārtrūkst vidū, saka **"savienojums zaudēts"**, nevis izskatās, ka tā joprojām
  startē, un *(v1.55)* atjauno savienojumu pati ik pēc 5 sekundēm.

Vairāk **[Problēmu novēršana](Troubleshooting-lv)**.

## Jūs joprojām redzat, ko pļāvējs dara 🧰

Pļāvējs ziņo tikai **vienu** statusu vienlaikus, tāpēc tajā brīdī, kad pārņemat tālvadību, tas ziņo
“Remote control” (tālvadība) un neko citu — agrāk tas slēpa, vai tas uzlādējas vai vai pļaušana
gaidīja pauzē uz jums.

Toolkit tagad rāda **īsto** stāvokli, kamēr jūs braucat:

- **Uzlādējas** vai **Uzlādēts**, kad tas sēž stacijā un ņem strāvu.
- **Atgriežas uzlādes stacijā**, kad tas dodas mājās uzlādēties.
- **Pļaušana pauzē**, kad zem tā ir nepabeigta pļaušana — ar joprojām pieejamu **Turpināt**.
- **Gaida**, kad patiešām nekas cits nenotiek.

Neapstrādātais statusa kods joprojām ir redzams zemāk, tāpēc no jums nekas netiek slēpts.

**⚡ uzlādes zibsnis** arī sēž blakus akumulatoram visur, kur parādās akumulators. Pļāvējs ziņo
uzlādi atsevišķi no sava statusa, tāpēc zibsnis paliek pareizs tālvadībā, ceļā uz
staciju un pļaušanas vidū — to nevar aizsegt neatkarīgi no tā, kādā režīmā esat.

---

## Manuāla asmeņu griešana 🧰

Grieziet asmeņus pēc pieprasījuma izvēlētā ātrumā — **Eco, Standarta, Jaudīgs, Turbo** — kas ir noderīgi,
lai pārbaudītu, vai asmeņu motors ir veselīgs.

> ### 🛟 Iebūvēts drošības noteikums
> **Cilnē “Tālvadība” asmeņi griežas tikai tad, kamēr pienāk tiešraides kameras attēls.** Ja
> video apstājas — pārtrūcis savienojums, aizvērta lapa, kameras kļūme — asmeņi apstājas. To
> nodrošina pats Toolkit, nevis pārlūkprogramma, tāpēc, aizverot klēpjdatoru vai zaudējot Wi-Fi,
> asmeņi nevar palikt griežoties uz mašīnas, kuru neviens nevēro.
>
> Tas attiecas tikai uz **manuālu** asmeņu griešanu. Parasta autonoma pļaušana netiek aiztikta.

**Asmeņu ātrums ir līmenis, nevis apgriezienu skaits (RPM).** Pļāvējs pieņem četrus līmeņus — Eco, Standarta,
Jaudīgs, Turbo — tāpēc Toolkit rāda nosaukumus, nevis izdomātas RPM vērtības. (*Izmērītais*
RPM, ar kādu asmens patiešām griežas, ir redzams
**[Papildu dati](Advanced-Data-Tab-lv)** diagnostikā.)

**Tas, ko jūs redzat, ir tas, ko asmeņi dara.** Asmeņu ātruma rādījums rāda pļāvēja faktisko
stāvokli, nevis to, kas gadās būt atlasīts nolaižamajā sarakstā — izvēloties Turbo un nenospiežot Lietot,
tas neapgalvo, ka asmeņi ir Turbo režīmā. Ja ātrumu patiešām nevar zināt, kamēr asmeņi darbojas
manuāli, Toolkit **tos aptur**, nevis rādot jums nezināmu vērtību.

### Vadīklas pilnekrāna kamerā (tikai cilnē “Tālvadība”)

Braukšana ar roku vairs nenozīmē attēla pamešanu. Šīs cilnes pilnekrāna skatā jums ir pieejami:

- **Asmeņu ātruma pogas** pa labi, blakus kursorsvirai — Eco, Std, Jaud., Turbo un **Izslēgts**.
  Ja asmeņi jau griežas, uzsitot ātrumu, tas mainās uzreiz. Ja tie ir izslēgti,
  uzsitot vienu, tas **tos iedarbina**, tāpēc tas vispirms jautā un joprojām prasa tiešraides kameru.
- **Braukšanas ātrums** un **pļaušanas augstums** gar apakšu. Braukšanas ātrums stājas spēkā uzreiz (nekas netiek
  nosūtīts pļāvējam, kamēr jūs patiešām nestūrējat); pļaušanas augstums tiek nosūtīts, kad atlaižat slīdni.
- **Uzdevumu pogas** — **Turpināt / Pauze**, **Uz staciju** un **Atcelt uzdevumu** — lai jūs varētu apturēt pļāvēju, nosūtīt to uz staciju vai turpināt tā darbu, neatstājot video. Ja pļāvējs ir apstājies kļūmes dēļ, baneris pasaka, kāpēc, un poga “Uz staciju” kļūst par **⚠ Notīrīt kļūmi**. Šīs pašas pogas ir arī Pārskata lapas uznirstošajā kamerā, kas vairs nav tikai skatīšanai.

**Tālvadība notīra kļūmi jūsu vietā.** Pļāvējs, kas apstājies kļūdas dēļ, nekustēsies, kad stumjat kursorsviru, kamēr kļūda nav notīrīta. Sākot ar **v1.53.0**, kameras atvēršana, lai brauktu ar pļāvēju manuāli, automātiski notīra kļūmi, kas to bija apturējusi, tāpēc tas kustas, tiklīdz sākat stūrēt — jūs saņemat ziņojumu, ka tas noticis.

Sākot ar **v1.50.2** pļaušanas augstuma slīdnis **seko pļāvēja stāvoklim** — tas rāda pļaušanas, kanāla vai
stacijas augstumu, ko pļāvējs patiešām izmanto, un tiek iestatīts pļāvējā, kad sākas tālvadības kamera.
Neobligāts slēdzis **Atcerēties manus tālvadības iestatījumus** tā vietā izmanto augstumu, ko šeit pēdējoreiz lietojāt.
Mehānisms nekad netiek pārvietots, kamēr pļaušana aktīvi notiek.

**Izslēgts** aptur asmeņus un iziet no tālvadības — kamera turpina straumēt un
kursorsvira paliek aktīva, tāpēc, to pakustinot, jūs uzreiz atgriežaties atpakaļ.

### Vadīklu novākšana no ceļa *(v1.49)*

Pēc dažām sekundēm bez pieskāriena kartes slēdži un braukšanas/mehānisma josla **pakāpeniski nozūd**, tāpēc jūs redzat
tikai kameru. **Kursorsviras lietošana tos uzreiz notīra** — tieši tad jums visvairāk vajag
redzēt, kurp braucat. Pieskāriens attēlam tos uzreiz atved atpakaļ, un **Rādīt vadīklas pastāvīgi**
(ar kartes slēdžiem) izslēdz nozušanu pavisam.

**Asmeņu pogas, Iziet un tiešā statusa rinda nekad nenozūd.** Apturēšanas vadīkla uz mašīnas ar
griežošiem asmeņiem paliek tur, kur to varat aizsniegt.

Ja video neaizpilda ekrānu, kartes slēdži sēž melnajā joslā tam blakus, nevis
virs zāles, un braukšanas/mehānisma josla sēž pašā apakšējā malā, kur pļāvēja paša mehānisms
jau aizsedz skatu.

**Maks. braukšanas ātrums** atrodas kopā ar pārējiem pļāvēja iestatījumiem un ir ātrums, ar kādu pļāvējs brauc, kad
jūs spiežat kursorsviru. Tas nav pļaušanas ātrums — tas tiek iestatīts katrai zonai
**[Pļaušanas iestatījumi](Cutting-Settings-Explained-lv)**.

## Savienojamība ✅

Pieejams arī oficiālajā lietotnē, tāpēc šie ir īsti pļāvēja iestatījumi:

- **4G / mobilā tīkla rezerves savienojums** — ieslēdziet vai izslēdziet pļāvēja mobilā tīkla savienojumu.
- **Gaisma** — apaļā 💡 poga uz kameras ieslēdz vai izslēdz gaismas. Tā rāda to, ko ziņo
  **pats pļāvējs**: jūsu pieskāriens tiek paturēts, līdz pļāvēja paša vēlākais ziņojums tam piekrīt, un, ja
  pļāvējs komandu atmet, Toolkit to sūta atkārtoti — līdz trim reizēm —, pirms rāda pļāvēja
  stāvokli un to pasaka notikumu žurnālā. Ātri pieskārieni beidzas tur, kur tos atstāja jūsu pēdējais pieskāriens, un poga
  pulsē, kamēr komanda ir ceļā. Poga ar pārtrauktu līniju nozīmē, ka pļāvējs vēl nav ziņojis par savu gaismu
  un tam tiek jautāts. **Kamēr pļāvējs uzlādējas stacijā, tas savu gaismu tur izslēgtu**, tāpēc
  pieskāriens tad atbild “Uzlādes laikā gaismas paliek izslēgtas”, nevis sūta komandu; statusā “Gaida”, pļaujot
  un tālvadībā gaisma darbojas. Pļāvējs pats ieslēdz gaismu katrā braucienā atpakaļ uz
  staciju; Toolkit to nekad neizslēdz — pļāvējam tā vajadzīga, lai redzētu staciju. *(v1.60)*

Tā pati poga atrodas blakus pļāvēja statusam **[Pārskatā](Overview-Tab-lv)**. Par gaismām
pēc grafika skatiet **Naktī braukt ar gaismām** sadaļā **[Iestatījumi](Settings-Tab-lv)** — šis grafiks
glabājas pašā pļāvējā.
