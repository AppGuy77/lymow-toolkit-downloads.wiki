🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt) · [🇨🇳 简体中文](Calendar-and-Scheduling-zh) · [🇵🇱 Polski](Calendar-and-Scheduling-pl) · [🇭🇷 Hrvatski](Calendar-and-Scheduling-hr) · [🇸🇮 Slovenščina](Calendar-and-Scheduling-sl) · [🇳🇴 Norsk bokmål](Calendar-and-Scheduling-nb) · [🇲🇾 Bahasa Melayu](Calendar-and-Scheduling-ms) · [🇮🇳 தமிழ்](Calendar-and-Scheduling-ta)

# 🗓️ Kalendārs un plānošana

Cilne, kuras oficiālajā lietotnē nav: īsts pļaušanas vēstures kalendārs, svaiguma karte, kas jums pasaka,
kas ir jāpļauj, un plānotājs ar noteikumiem, ko pats pļāvējs nespēj.

> ### 🖥️ Grafiki palaižas no *jūsu datora*
> Šie padziļinātie noteikumi — secība vienā dienā, pāra/nepāra dienas, iestatījumi katram uzdevumam, vairākas kartes,
> leņķa rotācija — pļāvējā neeksistē, tāpēc Toolkit palaiž katru pļaušanu īstajā laikā
> no mašīnas, uz kuras tas ir instalēts. **Tīmekļa lapai nav jābūt atvērtai**, bet
> programmai ir jādarbojas. Ja Toolkit ir izslēgts (vai dators guļ) plānotajā
> laikā, šī pļaušana nesāksies. Windows un Linux instalētāji to iestata kā
> pastāvīgi ieslēgtu fona pakalpojumu; Docker un Home Assistant to nodrošina, darbinot konteineru.

## Pļaušanas vēstures kalendārs 🧰

Jūsu **pabeigto pļaušanu** kalendārs **dienas / nedēļas / mēneša** skatā, iegūts no jūsu Lymow konta
īstās pļaušanas vēstures — tie paši dati, ko izmanto oficiālā lietotne.

Katrā dienā redzams, kuras zonas tika nopļautas. Pieskarieties kādai, lai redzētu:

- **pabeigtības %**, **platību**, **darbības laiku** un **patērēto akumulatoru**
- **sīktēlu ar precīzu ceļu, ko pļāvējs nobrauca**, ar katras zonas īsto **pļaušanas leņķi**, kas uz tā uzzīmēts

**Viss tiek izsekots katrai zonai atsevišķi.** Katra pļaušanā iesaistītā zona iegūst savu zaļo/oranžo/sarkano svaiguma
krāsu — dienas, kopš *tā* zona pēdējo reizi tika nopļauta, uz šodienu — un vienuma kopējā krāsa seko
tā **visvairāk nokavētajai zonai**. Tāpēc vakar no jauna nopļauta zona var izskatīties zaļa pagājušās nedēļas pļaušanā.

Pļaušanas tiek marķētas kā **Pabeigts** vai **Pārtraukts**, un **tikai patiešām pabeigtas pļaušanas ieskaitās**
svaigumā un vēsturē.

## 🌱 Svaiguma pārklājums

Kartē **Svaigums** slēdzis iekrāso katru zonu pēc tā, **cik ilgi pagājis kopš tā pēdējo reizi pilnībā
nopļauta**:

- 🟢 **zaļa** — nesen nopļauta
- 🟠 **oranža** — tuvojas termiņš
- 🔴 **sarkana** — nokavēts vai nekad nav darīts

Jūs iestatāt dienu sliekšņus. Tas ir ātrākais veids, kā redzēt, kas jāpļauj nākamais. Novietojiet peli virs zonas,
lai redzētu 🗓 **„Pēdējo reizi pļauts”** datumu.

Ieslēdziet **Papildu**, lai iekļautu **katru pļāvēju jūsu kontā**, tā koplietota zona tiek ieskaitīta
neatkarīgi no tā, kurš pļāvējs to nopļāva pēdējais.

> **Tas nekad neminē.** Svaigums ieskaita tikai zonas, ko **pabeigta** pļaušana patiešām
> ziņoja par nopļautām. Pļaušana, kas neziņoja zonu sarakstu, neiekrāso *neko* — Toolkit nepieņems,
> ka „tas droši vien izdarīja visu”. Tāpēc zona var palikt sarkana, līdz pļaušana to patiešām
> pārklāj.

Jūsu ieslēgts/izslēgts izvēle tiek atcerēta un pārbaudīta no jauna katru reizi, kad pieslēdzaties vai pārslēdzat pļāvējus.

> ### ⏳ Kāpēc pirmā ielāde aizņem brīdi
> Kalendārs un Svaigums nav viltoti — tie nolasa jūsu **īsto pļaušanas vēsturi no Lymow
> mākoņa**, lapu pa lapai, plus katras pļaušanas detaļas par katru gājienu. Toolkit to padara tik ātru,
> cik vien iespējams (viens atkārtoti izmantots savienojums, kešošana, paralēla ielāde) un **uzsilda abus tajā mirklī, kad
> pieslēdzaties**, tāpēc tie parasti ir gatavi, pirms tos atverat. Tikko pabeigta pļaušana parādās uzreiz.
> Bet pirmajā atvēršanā vai ar lēnu interneta savienojumu sagaidiet īsu griežamo indikatoru. Toolkit
> atstāšana darbojošos to uztur uzsildītu.

## 📅 Plānotājs

Sāciet ar **Plānot pļaušanu** vai nu Pārskata, vai Kalendāra cilnē.

**Kad tā sākas** *(v2.9.2)*: ieplānota pļaušana gaida, līdz akumulators sasniedz **Uzlāde un turpināšana** turpināšanas līmeni
(**80%**, ja Automātiskā uzlāde un turpināšana ir izslēgta), un, ja ieslēgts **Netraucēt**, sākas tikai sava laika loga **Sākuma laiks – Beigu laiks**
ietvaros — neatkarīgi no tā, vai Automātiskā uzlāde un turpināšana ir ieslēgta vai izslēgta *(v2.12)*. Ja Netraucēt ir izslēgts, tā var sākties jebkurā stundā. Ja šīs dienas laiks beidzas, pļaušana tiek **izlaista** un jums par to paziņo (notikumu žurnālā un ar paziņojumu tālrunī).
Sākumu, uz kuru pļāvējs nereaģē, mēģina vēlreiz.

**Zonu secība** *(v2.9.2)*: **Izvēlēties zonas…** uzskaita jūsu zonas tādā secībā, kādā tās atzīmējat (**Pļaušanas secība**); velciet zonu, lai to pārvietotu.
Zonas citās saglabātajās kartēs tiek pļautas karti pēc kartes, tādā secībā, kādā katra karte parādās pirmo reizi.

### Atkārtošanas noteikumi

- **Vienreiz (datums)**, **Katru nedēļu (dienas)** vai **Pāra dienas** / **Nepāra dienas**.
- **Vairākas pļaušanas vienā dienā**, kas darbojas **cita pēc citas** — nākamā sākas, kad
  iepriekšējā beidzas. (Pļaušanas ilgumu nav iespējams zināt iepriekš, tāpēc ķēdēšana ir
  vienīgais veids, kā to izdarīt pareizi.)

### Iestatījumi katram uzdevumam

Katrs plānotais uzdevums var nest savu pļaušanas augstumu, pļaušanas ātrumu, asmeņu ātrumu, rakstu, joslu attālumu,
perimetra apļus un virzienu, šķēršļu un kanālu iestatījumus, pļaušanas leņķi un šaha raksta
iestatījumus — vai arī tas var vienkārši izmantot jūsu saglabātos iestatījumus. Skatiet
**[Pļaušanas iestatījumi izskaidroti](Cutting-Settings-Explained-lv)**.

> ⚠️ **Pārbaudiet asmeņu ātrumu grafikos, kas izveidoti pirms v1.45.2.** Asmeņu ātruma saraksts šeit bija ar
> vecāku numerāciju, tāpēc, izvēloties **Jaudīgs**, patiesībā tika ieplānots **Eco**, bet **Turbo** ieplānoja
> **Standarta**. Tas ir novērsts — bet grafiku, kas saglabāts ar veco sarakstu, nevar atšķirt no
> pareiza, tāpēc tas rādās kā Eco vai Standarta, līdz atverat uzdevumu un izvēlaties ātrumu no jauna.

### Jaukas detaļas

- **Pagriezt pļaušanas leņķi katrā reizē** par jūsu izvēlētu lielumu (1–179°, agrāk fiksēts 30°), lai tas
  katru reizi neveidotu tieši tās pašas joslas — labāk zālienam un mazāk pamanāms nodilums.
- **Plānojiet vairākās kartēs** vienā uzdevumā.
- **Izlaist** vienu atsevišķu reizi vai **Dzēst** visu sēriju.
- Notiekošu plānotu pļaušanu var **droši apturēt** — tā vispirms dodas uz staciju, kad tas ir pareizi.

### Tas zina arī par jūsu oficiālās lietotnes grafikiem

Toolkit **nolasa grafikus, ko izveidojāt oficiālajā Lymow lietotnē**, parāda tos
kalendārā, **brīdina jūs, kad kāds pārklājas ar Toolkit pļaušanu**, un var **dzēst** oficiālās lietotnes
grafiku jūsu vietā. Tas novērš klasisko problēmu, kad divi plānotāji cīnās par vienu un to pašu
pļāvēju.

*(v2.9.2)* Tie darbojas pašā pļāvējā, tāpēc Toolkit noteikumi (uzlāde, laika logs) uz tiem neattiecas — kalendārs to
norāda. Atveriet kādu no tiem un nospiediet **✎ Rediģēt Toolkit**: kad saglabājat, tas kļūst par Toolkit grafiku un tiek noņemts no
Lymow lietotnes. Toolkit pārbauda pie pļāvēja, ka tas ir noņemts, tāpēc tas nekad neizpildās divreiz; ja pļāvējs to neapstiprina,
jūsu Toolkit kopija paliek izslēgta un jums par to paziņo. Katra zona tiek pļauta ar saviem saglabātajiem pļaušanas iestatījumiem.

*(v2.8.1)* Atverot kalendāru, tie tiek atkal nolasīti no pļāvēja, un rindiņa zem kalendāra norāda, kad tie
pēdējo reizi nolasīti (**📱 Oficiālās lietotnes grafiki: nolasīti no pļāvēja pirms 2 min**). **Atcelt pļaušanu, ko nav
sācis Toolkit** (Brīdinājumi un kļūdas) nekad neatceļ pļaušanu, ko sācis kāds no šiem grafikiem — skatiet
**[Drošības aizsargi](Safety-Guards-and-Auto-Recovery-lv)**.

## 🔁 Pļaut vēlreiz

Jebkurā kalendāra pļaušanā **Pļaut vēlreiz** vai nu palaiž tās pašas zonas no jauna **tūlīt pat**, vai
atver plānotāju, **iepriekš aizpildītu** ar tās pļaušanas zonām un iestatījumiem.

## Grafiku problēmu novēršana

**Plānota pļaušana nesākās.** Iespējamības secībā:

1. **Toolkit nedarbojās** tajā laikā — dators izslēgts, guļ, pakalpojums apturēts vai
   konteiners nedarbojas. Tas ir pārliecinoši visbiežākais iemesls.
2. **Laika josla.** Grafiki palaižas savā **vietējā** laikā, kas iestatīts sadaļā **Iestatījumi → Laika josla** — sava
   atsevišķa sadaļa kopš v1.45.0, un to ir vērts pārbaudīt vispirms. Šī josla arī nosaka, **kurā dienā** katra
   pļaušana tiek iereģistrēta šajā kalendārā; pirms v1.45.0 tas izmantoja pārlūkprogrammas joslu, tāpēc
   vēlā vakara pļaušana varēja parādīties nepareizā dienā.
3. **Pļāvējs nevarēja sākt** — stacijā ar kļūmi, zems akumulators vai „Pļaut lietū” izslēgts
   lietus laikā. Pārbaudiet **Notikumu žurnālu** sadaļā **[Papildu dati](Advanced-Data-Tab-lv)**.
4. **Iepriekšējs tās pašas dienas uzdevums nebija pabeidzies** — ķēdētie uzdevumi gaida iepriekšējo.
5. **Savienojuma konflikts** — ja oficiālā lietotne vai otra Toolkit instalācija turēja
   jūsu konta vienīgo atļauto savienojumu. Skatiet **[Problēmu novēršana](Troubleshooting-lv)**.

**Notikumu žurnāls** vienkāršā valodā reģistrē, kas notika, un tā ir pareizā vieta, kur skatīties
vispirms.
