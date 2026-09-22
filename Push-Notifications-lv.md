🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt)

# Push paziņojumi 🔔

Paziņojumi jūsu tālruņa bloķēšanas ekrānā — **Uzdevums sākts**, **Priekšējais zāliens pabeigts**, **Stacijā, uzlādējas**,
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
2. **Instalēts sākuma ekrānā.** Tālruņiem Toolkit jādarbina no tā ikonas.
   - **Android:** pieskarieties **Instalēt šajā tālrunī** — viens pieskāriens, tālrunis piedāvā instalēt.
   - **iPhone:** Apple instalēšanas pogas nav. Pieskarieties **Parādīt, kā pievienot ikonu**, lai redzētu abus pieskārienus
     (Kopīgot ⬆️ → **Pievienot sākuma ekrānam**), pēc tam atveriet Toolkit no jaunās ikonas. Slēdzis
     atbloķējas pats.
3. **Pārlūks, kas atbalsta push.** iPhone vajadzīga iOS 16.4 vai jaunāka.
4. **Ne Home Assistant iekšpusē.** No papildinājuma tā vietā atveriet ārpusmājas saiti.

Lapa rāda tikai to, kas atbilst ierīcei, kurā atrodaties: tālrunis redz savu ieslēgšanas kartīti un
tālruņu sarakstu; dators redz **QR kodu tālruņa iestatīšanai**, adresi, datora slēdzi un —
tikai kamēr datoru pārlūki ir atļauti — savu kartīti **Šis dators**.

Kad visas četras ir ✅, pieskarieties **Ieslēgt šajā tālrunī**. Tālrunis vienreiz jautā, vai Toolkit drīkst
rādīt paziņojumus; atbildiet «Atļaut». Šis tālrunis tagad parādās sadaļā **Tālruņi, kas saņem paziņojumus**, un
kanāls ieslēdzas.

## Ko jūs saņemat un kur to izvēlēties

**Tās pašas 31 īsās ziņas** kā Home Assistant kanālā, no tā paša saraksta: **Kuri
paziņojumi → Izvēlēties…** atver katru ziņu ar savu ieslēgšanas/izslēgšanas slēdzi un pogu **Testēt**. **Sūtīt
testu** lapā nosūta vienu testu katram tālrunim sarakstā un ziņo, ko katrs atbildēja.

## Noteikumi

- **Vienlaikus viens kanāls.** Šī ieslēgšana izslēdz **Home Assistant tālruņa paziņojumus**,
  un to ieslēgšana izslēdz šo. Lapa pasaka, kurš ir aktīvs.
- **Katrs tālrunis sarakstā saņem katru ziņu**, līdz nospiežat pie tā **Noņemt**. Doma ir par diviem trim
  tālruņiem vienā mājsaimniecībā.
- **Tālrunis, kas notīra pārlūka datus vai izdzēš ikonu**, pats tiek izmests no saraksta,
  tiklīdz pirmo reizi kāda ziņa to nesasniedz, un saraksts pasaka, kāpēc. Ieslēdziet to no jauna no šī tālruņa.
- **Atļaut datoru pārlūkus** ļauj tos saņemt arī datora Chrome, Edge vai Firefox, bez instalēšanas
  soļa. Pēc noklusējuma izslēgts; kamēr tas ir izslēgts, sarakstā jau esošie datori tiek izlaisti. Sākot ar **v2.7.1** slēdzis stājas spēkā tajā brīdī, kad to ieslēdzat — ieslēdziet to, pēc tam nospiediet **Ieslēgt šajā datorā** —, un pārlūks, kas bloķē push (piemēram, Brave), to pasaka un norāda, kas jāmaina, nevis klusi neizdodas.
- **Adrese tālruņiem.** Ārpusmājas saite vai **Mana https adrese**, ja Toolkit priekšā darbiniet paši savu
  https (reversais starpniekserveris ar īstu sertifikātu). Vienkārša http adrese tiek noraidīta —
  arī tālrunis to noraidītu.

## Problēmu novēršana

- **Poga paliek pelēka.** Izlasiet ❌ rindu virs tās: tā nosauc to vienu lietu, kas jāsalabo.
- **«Paziņojumi šai vietnei ir bloķēti».** Jūs vienreiz atbildējāt «Neatļaut». Atļaujiet tos tālruņa
  pārlūka iestatījumos Toolkit adresei, pēc tam nāciet atpakaļ.
- **Tālrunis pārstāja saņemt ziņas.** Apskatiet tā rindu: ziņa, ko neizdevās piegādāt, tur rāda
  iemeslu. Ja rindas vairs nav, tālrunis atmeta savu abonementu — ieslēdziet to no jauna no
  šī tālruņa.
- **iPhone neko nerāda.** Pārliecinieties, ka atvērāt Toolkit no sākuma ekrāna ikonas un ka
  ikona tika pievienota no https ārpusmājas saites (ikona, kas pievienota no http mājas adreses, push nevar
  saņemt).
