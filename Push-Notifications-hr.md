🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Push obavijesti 🔔

Obavijesti na zaključanom zaslonu vašeg telefona — **Košnja pokrenuta**, **Zona dovršena: Prednji travnjak**, **Povratak na stanicu radi punjenja — preostali zadatak**,
**Pogreška: …** — **bez instaliranja aplikacije i bez Home Assistanta**. Idu preko vlastitog preglednika vašeg telefona,
što je besplatno. *(v2.7.0)*

Toolkit svaku poruku šalje push usluzi ugrađenoj u vaš telefon (za Android je vodi Google,
za iPhone Apple, za Firefox Mozilla), šifriranu tako da je samo vaš telefon može pročitati. Nema
računa ni kod koga i nema naše usluge treće strane između.

## Uključivanje — s telefona

Otvorite **Postavke → Pristup s telefona i obavijesti** *na telefonu* i pomaknite se do **Push obavijesti**. Stranica provjerava četiri stvari i za svaku prikazuje ✅ ili
❌ s uputom što učiniti:

1. **Sigurna adresa (https).** Preglednici dopuštaju push samo na https stranici, pa Toolkit otvorite preko
   njegove **veze izvan doma** (adresa `mower-xxxx.lymowtk.cc` — pogledajte **[Udaljeni pristup i vaš telefon](Remote-Access-and-Phone-hr)**),
   a ne preko kućne adrese `http://192.168…`. VPN to ne mijenja: i s njim završavate na http.
2. **Otvoreno s ikone na početnom zaslonu.** Telefoni moraju pokretati Toolkit preko njegove ikone.
   - **Android:** dodirnite **Instaliraj na ovaj telefon** — jedan dodir, telefon pita za instalaciju.
   - **iPhone:** Apple nema gumb za instalaciju. Dodirnite **Pokaži mi kako dodati ikonu** za ta dva dodira
     (Dijeli ⬆️ → **Dodaj na početni zaslon**), zatim otvorite Toolkit preko nove ikone. Prekidač
     se otključava sam.
3. **Ovaj preglednik podržava push obavijesti.** iPhone treba iOS 16.4 ili noviji.
4. **Ne unutar Home Assistanta.** Iz dodatka umjesto toga otvorite vezu izvan doma.

Stranica prikazuje samo ono što odgovara uređaju na kojem ste: telefon vidi vlastitu karticu za uključivanje i
popis telefona; računalo vidi **QR za postavljanje telefona**, adresu i vlastitu karticu **Ovo računalo**.

Kad su sve četiri ✅, dodirnite **Uključi za ovaj telefon**. Telefon jednom pita smije li Toolkit
prikazivati obavijesti; odgovorite Dopusti. Taj se telefon sada pojavljuje pod **Telefoni koji primaju obavijesti**, a
kanal se uključuje.

## Što dobivate i gdje to birate

**Iste kratke poruke** kao kanal Home Assistanta, s istog popisa: **Koje
obavijesti → Odaberite…** otvara svaku poruku s vlastitim prekidačem uključeno/isključeno i gumbom **Test**. **Pošalji
test** na stranici šalje po jedan test svakom telefonu s popisa i javlja što je svaki odgovorio.

**Skup poruka** *(v2.8.5)*: **Košnja pokrenuta** (sa zonama koje kosi), **Zona dovršena** (s imenom zone),
**jedna poruka po odlasku na stanicu** kad je poznat njezin ishod — *Povratak na stanicu radi punjenja — preostali zadatak* (stanka
za punjenje; „neće se sam nastaviti“ kad se sama neće vratiti van), *— zadatak dovršen*, *— zadatak otkazan* ili
*— zadatak završen na N %* — **Nastavljanje zadatka**, pogreške i upozorenja, potrebna ručna radnja i **Potpuno napunjena**.
**Zadatak dovršen** samo kad je zadatak stvarno dovršen (vlastiti napredak kosilice stigao je do kraja); inače **Zadatak
završen na N % — nedovršen**. Lymowove vlastite poruke za iste događaje ne ponavljaju se. **Pauzirano**, **Zaustavljena u
dvorištu**, **Pogreška očišćena**, **Toolkit ažuriran** i **Višestruki prolaz** jednom su isključeni u v2.8.5 — svaku od njih možete ponovno
uključiti u **Koje obavijesti**.

## Lymowove vlastite poruke *(v2.8.1)*

Poruke koje dobiva službena aplikacija Lymow — **košnja pokrenuta**, **kiša**, **kvarovi punjenja** i ostale — također
stižu ovamo, na kanal koji je uključen, naslovljene imenom kosilice i Lymowovim riječima. Svaki događaj je
**jedna** obavijest: kad Lymow pošalje poruku o nečemu, Toolkitova vlastita poruka za isti događaj
ne šalje se dodatno. Nema zasebnog prekidača — obavijesti su uključene ili isključene.

Zbog toga Toolkit **Razinu obavijesti** vaše kosilice drži na **Sve** (Postavke → Pristup s telefona i
obavijesti → **Lymowove vlastite obavijesti**). To je ista postavka kao u službenoj aplikaciji, pa obje uvijek prikazuju
istu vrijednost, a ondje je zaključana jer Toolkit te poruke koristi i da bi se probudio i djelovao (pogledajte
**[Napredni podaci](Advanced-Data-Tab-hr)** → Promet prema oblaku). Što stiže na vaš telefon i dalje se bira u **Koje
obavijesti**.

## Pravila

- **Samo jedan kanal odjednom.** Uključivanje ovoga isključuje **obavijesti na telefon preko Home Assistanta**,
  a njihovo uključivanje isključuje ovo. Stranica pokazuje koji je aktivan.
- **Svaki telefon s popisa dobiva svaku poruku** dok na njemu ne pritisnete **Ukloni**. Zamisao je dva ili tri
  telefona u kućanstvu.
- **Telefon koji obriše podatke preglednika ili izbriše ikonu** sam se uklanja s popisa
  prvi put kad poruka do njega ne može stići, a popis navodi zašto. Ponovno ga uključite s tog telefona.
- **I računala.** Chrome, Edge ili Firefox na računalu mogu ih primati bez koraka instalacije: pritisnite
  **Uključi za ovo računalo** na tom računalu. Od **v2.8.1** nema zasebnog prekidača za
  preglednike na računalu. Preglednik koji blokira push (primjerice Brave) to i kaže, uz uputu što promijeniti, umjesto da
  tiho ne uspije.
- **Adresa za telefone.** Veza izvan doma ili **Moja vlastita https adresa** ako ispred Toolkita imate vlastiti https
  (obrnuti proxy sa stvarnim certifikatom). Obična http adresa se odbija —
  telefon bi je također odbio.

## Rješavanje problema

- **Gumb ostaje siv.** Pročitajte redak s ❌ iznad njega: navodi onu jednu stvar koju treba popraviti.
- **„Obavijesti su za ovu stranicu blokirane u postavkama preglednika — dopustite ih, pa pokušajte ponovno“.** Jednom ste odgovorili Nemoj dopustiti. Dopustite ih u
  postavkama preglednika na telefonu za adresu Toolkita, a zatim se vratite.
- **Telefon je prestao primati poruke.** Pogledajte njegov redak: poruka koja nije mogla biti isporučena ondje prikazuje
  razlog. Ako je push usluga odbila pretplatu telefona (Apple javlja
  *VapidPkHashMismatch*), telefon je sam obnavlja sljedeći put kad otvorite Toolkit preko njegove
  ikone *(v2.8.1)*. Ako redak nestane, telefon je odbacio svoju pretplatu — ponovno ga uključite s tog
  telefona.
- **iPhone ne prikazuje ništa.** Provjerite jeste li Toolkit otvorili preko ikone na početnom zaslonu i je li
  ikona dodana s https veze izvan doma (ikona dodana s kućne http adrese ne može primati
  push).
