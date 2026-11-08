🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Push paziņojumi 🔔

Paziņojumi jūsu tālruņa bloķēšanas ekrānā — **Pļaušana sākta**, **Zona pabeigta: Priekšējais zāliens**, **Atgriežas stacijā uzlādēties — atlikusi uzdevuma daļa**,
**Kļūda: …** — **bez instalējamas lietotnes un bez Home Assistant**. Tie iet caur jūsu tālruņa paša
pārlūku, kas ir bez maksas. *(v2.7.0)*

Toolkit katru ziņu nosūta jūsu tālrunī iebūvētajam push pakalpojumam (Android to nodrošina Google,
iPhone — Apple, Firefox — Mozilla), šifrētu tā, ka to var izlasīt tikai jūsu tālrunis. Nav neviena
konta ne pie viena un neviena mūsu trešās puses pakalpojuma pa vidu.

## Ieslēgšana — no tālruņa

Atveriet **Iestatījumi → Tālruņa piekļuve un paziņojumi** *tālrunī* un ritiniet līdz **Push paziņojumi**. Lapa pārbauda četras lietas un pie katras rāda ✅ vai
❌ ar norādi, kas jādara:

1. **Droša adrese (https).** Pārlūki atļauj push tikai https lapā, tāpēc atveriet Toolkit no
   tā **ārpusmājas saites** (adrese `mower-xxxx.lymowtk.cc` — skatiet **[Attālā piekļuve un jūsu tālrunis](Remote-Access-and-Phone-lv)**),
   nevis no mājas adreses `http://192.168…`. VPN to nemaina: jūs tik un tā nonākat uz http.
2. **Atvērts no sākuma ekrāna ikonas.** Tālruņiem Toolkit jādarbina no tā ikonas.
   - **Android:** pieskarieties **Instalēt šajā tālrunī** — viens pieskāriens, tālrunis piedāvā instalēt.
   - **iPhone:** Apple instalēšanas pogas nav. Pieskarieties **Parādīt, kā pievienot ikonu**, lai redzētu abus pieskārienus
     (Kopīgot ⬆️ → **Pievienot sākuma ekrānam**), pēc tam atveriet Toolkit no jaunās ikonas. Slēdzis
     atbloķējas pats.
3. **Šis pārlūks atbalsta push.** iPhone vajadzīga iOS 16.4 vai jaunāka.
4. **Ne Home Assistant iekšpusē.** No papildinājuma tā vietā atveriet ārpusmājas saiti.

Lapa rāda tikai to, kas atbilst ierīcei, kurā atrodaties: tālrunis redz savu ieslēgšanas kartīti un
tālruņu sarakstu; dators redz **QR kodu tālruņa iestatīšanai**, adresi un savu kartīti **Šis dators**.

Kad visas četras ir ✅, pieskarieties **Ieslēgt šajā tālrunī**. Tālrunis vienreiz jautā, vai Toolkit drīkst
rādīt paziņojumus; atbildiet «Atļaut». Šis tālrunis tagad parādās sadaļā **Tālruņi, kas saņem paziņojumus**, un
kanāls ieslēdzas.

## Ko jūs saņemat un kur to izvēlēties

**Tās pašas īsās ziņas** kā Home Assistant kanālā, no tā paša saraksta: **Kuri
paziņojumi → Izvēlēties…** atver katru ziņu ar savu ieslēgšanas/izslēgšanas slēdzi un pogu **Testēt**. **Sūtīt
testu** lapā nosūta vienu testu katram tālrunim sarakstā un ziņo, ko katrs atbildēja.

**Ziņojumu kopa** *(v2.8.5)*: **Pļaušana sākta** (ar zonām, kuras pļāvējs pļauj), **Zona pabeigta** (ar zonas nosaukumu),
**viens ziņojums par katru braucienu uz staciju**, tiklīdz zināms tā iznākums — *Atgriežas stacijā uzlādēties — atlikusi uzdevuma daļa*
(uzlādes pauze; «pats neturpinās», ja pļāvējs pats atpakaļ neizbrauks), *— uzdevums pabeigts*, *— uzdevums atcelts* vai
*— uzdevums beidzies pie N%* —, **Turpina uzdevumu**, kļūdas un brīdinājumi, nepieciešama manuāla darbība un **Pilnībā uzlādēts**.
**Uzdevums pabeigts** tiek sūtīts tikai tad, kad uzdevums patiešām ir pabeigts (pļāvēja paša gaita sasniedza beigas); citādi —
**Uzdevums beidzies pie N% — nepabeigts**. Paša Lymow ziņojumi par tiem pašiem notikumiem netiek atkārtoti. **Pauzē**,
**Apstājies pagalmā**, **Kļūda notīrīta**, **Toolkit atjaunināts** un **Vairāku gājienu pļaušana** versijā v2.8.5 tika
vienreiz izslēgti — jebkuru no tiem varat atkal ieslēgt sadaļā **Kuri paziņojumi**.

## Paša Lymow ziņojumi *(v2.8.1)*

Ziņojumi, ko saņem oficiālā Lymow lietotne — **pļaušana sākta**, **lietus**, **uzlādes kļūmes** un pārējie —, pienāk
arī šeit, pa to kanālu, kurš ir ieslēgts, ar pļāvēja nosaukumu virsrakstā un paša Lymow vārdiem. Katrs notikums ir
**viens** paziņojums: kad Lymow sūta ziņojumu par kaut ko, Toolkit paša ziņojums par to pašu notikumu
netiek sūtīts papildus. Atsevišķa slēdža nav — paziņojumi ir vai nu ieslēgti, vai izslēgti.

Šim nolūkam Toolkit tur jūsu pļāvēja **Paziņojumu līmenis** uz **Visi** (Iestatījumi → Tālruņa piekļuve un
paziņojumi → **Paša Lymow paziņojumi**). Tas ir tas pats iestatījums, kas oficiālajā lietotnē, tāpēc abās vienmēr redzama
viena un tā pati vērtība, un tur tas ir bloķēts, jo Toolkit šos ziņojumus izmanto arī, lai pamostos un rīkotos (skatiet
**[Papildu dati](Advanced-Data-Tab-lv)** → Mākoņa datplūsma). To, kas nonāk jūsu tālrunī, joprojām izvēlaties sadaļā **Kuri
paziņojumi**.

## Noteikumi

- **Vienlaikus viens kanāls.** Šī ieslēgšana izslēdz **Home Assistant tālruņa paziņojumus**,
  un to ieslēgšana izslēdz šo. Lapa pasaka, kurš ir aktīvs.
- **Katrs tālrunis sarakstā saņem katru ziņu**, līdz nospiežat pie tā **Noņemt**. Doma ir par diviem trim
  tālruņiem vienā mājsaimniecībā.
- **Tālrunis, kas notīra pārlūka datus vai izdzēš ikonu**, pats tiek izmests no saraksta,
  tiklīdz pirmo reizi kāda ziņa to nesasniedz, un saraksts pasaka, kāpēc. Ieslēdziet to no jauna no šī tālruņa.
- **Arī datori.** Datora Chrome, Edge vai Firefox var tos saņemt bez instalēšanas soļa: nospiediet
  **Ieslēgt šim datoram** tajā datorā. Kopš **v2.8.1** datoru pārlūkiem atsevišķa slēdža
  nav. Pārlūks, kas bloķē push (piemēram, Brave), to pasaka un norāda, kas jāmaina, nevis
  klusi neizdodas.
- **Adrese tālruņiem.** Ārpusmājas saite vai **Mana https adrese**, ja Toolkit priekšā darbiniet paši savu
  https (reversais starpniekserveris ar īstu sertifikātu). Vienkārša http adrese tiek noraidīta —
  arī tālrunis to noraidītu.

## Problēmu novēršana

- **Poga paliek pelēka.** Izlasiet ❌ rindu virs tās: tā nosauc to vienu lietu, kas jāsalabo.
- **«Paziņojumi šai vietnei ir bloķēti pārlūka iestatījumos — atļaujiet tos un mēģiniet vēlreiz».** Jūs vienreiz atbildējāt «Neatļaut». Atļaujiet tos tālruņa
  pārlūka iestatījumos Toolkit adresei, pēc tam nāciet atpakaļ.
- **Tālrunis pārstāja saņemt ziņas.** Apskatiet tā rindu: ziņa, ko neizdevās piegādāt, tur rāda
  iemeslu. Ja push pakalpojums noraidīja tālruņa abonementu (Apple saka
  *VapidPkHashMismatch*), tālrunis to atjauno pats, kad nākamreiz atverat Toolkit no tā
  ikonas *(v2.8.1)*. Ja rindas vairs nav, tālrunis atmeta savu abonementu — ieslēdziet to no jauna no
  šī tālruņa.
- **iPhone neko nerāda.** Pārliecinieties, ka atvērāt Toolkit no sākuma ekrāna ikonas un ka
  ikona tika pievienota no https ārpusmājas saites (ikona, kas pievienota no http mājas adreses, push nevar
  saņemt).
