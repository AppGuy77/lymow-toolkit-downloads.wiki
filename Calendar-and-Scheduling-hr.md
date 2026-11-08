🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt) · [🇨🇳 简体中文](Calendar-and-Scheduling-zh) · [🇵🇱 Polski](Calendar-and-Scheduling-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Calendar-and-Scheduling-sl) · [🇳🇴 Norsk bokmål](Calendar-and-Scheduling-nb) · [🇲🇾 Bahasa Melayu](Calendar-and-Scheduling-ms) · [🇮🇳 தமிழ்](Calendar-and-Scheduling-ta)

# 🗓️ Kalendar i raspoređivanje

Kartica koju službena aplikacija nema: pravi kalendar povijesti košnje, karta svježine koja vam
pokazuje što je na redu i planer s pravilima koja sama kosilica ne može izvesti.

> ### 🖥️ Rasporedi se pokreću s *vašeg računala*
> Ova napredna pravila — redoslijed košnji u istom danu, parni/neparni dani, postavke po zadatku, više karata,
> zakretanje kuta — ne postoje na kosilici, pa Toolkit svaku košnju pokreće u pravo vrijeme
> s računala na kojem je instaliran. **Web-stranica ne mora biti otvorena**, ali
> program mora raditi. Ako je Toolkit isključen (ili računalo spava) u
> zakazano vrijeme, ta košnja neće započeti. Na Windowsima i Linuxu instalacijski programi to postavljaju kao
> stalno uključenu pozadinsku uslugu; Docker i Home Assistant to rješavaju pokretanjem spremnika.

## Kalendar povijesti košnje 🧰

Kalendar **Dan / Tjedan / Mjesec** vaših **dovršenih košnji**, preuzet iz stvarne povijesti košnje
vašeg Lymow računa — istih podataka koje koristi službena aplikacija.

Svaki dan prikazuje koje su zone pokošene. Dodirnite jednu da biste vidjeli:

- **postotak dovršenosti**, **površinu**, **trajanje rada** i **potrošenu bateriju**
- **sličicu točne putanje kojom je kosilica vozila**, s ucrtanim stvarnim **kutom košnje**
  svake zone

**Sve se prati po zoni.** Svaka zona u košnji dobiva vlastitu zelenu/narančastu/crvenu boju svježine
— broj dana otkako je *ta* zona zadnji put pokošena, računato do danas — a ukupna boja stavke prati
njezinu **zonu koja najdulje čeka**. Tako zona ponovno pokošena jučer može biti zelena unutar košnje od prošlog tjedna.

Košnje su označene kao **Dovršeno** ili **Prekinuto**, a **u svježinu i povijest računaju se samo
stvarno dovršene košnje**.

## 🌱 Sloj svježine

Na karti prekidač **Svježina** boji svaku zonu prema tome **koliko je vremena prošlo otkako je zadnji put
potpuno pokošena**:

- 🟢 **zeleno** — nedavno pokošeno
- 🟠 **narančasto** — bliži se vrijeme košnje
- 🔴 **crveno** — kasni ili nikad nije pokošeno

Pragove u danima postavljate vi. To je najbrži način da vidite što sljedeće treba pokositi. Zadržite pokazivač
iznad zone za datum 🗓 **„Zadnje pokošeno“**.

Uključite **Napredno** kako biste obuhvatili **svaku kosilicu na svom računu**, pa se zajednička zona
računa prema onoj kosilici koja ju je zadnja pokosila.

> **Nikad ne nagađa.** Svježina uračunava samo zone za koje je **dovršena** košnja stvarno
> javila da ih je pokosila. Košnja koja nije javila popis zona ne boji *ništa* — Toolkit neće
> pretpostaviti „vjerojatno je sve napravila“. Zato zona može ostati crvena dok je košnja stvarno
> ne pokrije.

Vaš izbor uključeno/isključeno pamti se i ponovno provjerava svaki put kad se povežete ili promijenite kosilicu.

> ### ⏳ Zašto prvo učitavanje potraje trenutak
> Kalendar i Svježina nisu izmišljeni — čitaju vašu **stvarnu povijest košnje iz Lymow
> oblaka**, stranicu po stranicu, plus pojedinosti svake košnje. Toolkit to radi najbrže
> što može (jedna ponovno korištena veza, predmemorija, paralelno učitavanje) i **unaprijed učitava oboje čim se
> povežete**, pa su obično spremni prije nego što ih otvorite. Upravo dovršena košnja pojavljuje se
> odmah. No pri prvom otvaranju ili na sporoj internetskoj vezi očekujte kratko učitavanje. Ako
> Toolkit ostavite pokrenut, podaci ostaju spremni.

## 📅 Planer

Počnite od **Zakaži košnju** na kartici Pregled ili Kalendar.

**Kada počinje** *(v2.9.2)*: zakazana košnja čeka dok baterija ne dosegne razinu nastavka iz **Napuni i nastavi**
(**80 %** kad je automatsko Napuni i nastavi isključeno) i, uz uključeno **Ne ometaj**, počinje samo unutar svojih sati **Vrijeme početka – Vrijeme završetka**
— bez obzira je li automatsko Napuni i nastavi uključeno ili isključeno *(v2.12)*. Kad je Ne ometaj isključeno, može početi u bilo koje doba. Ako ti sati za taj dan isteknu, košnja se **preskače** i o tome ste obaviješteni (zapisnik događaja i obavijest na telefonu).
Pokretanje na koje kosilica ne reagira pokušava se ponovno.

**Redoslijed zona** *(v2.9.2)*: **Odaberite zone…** navodi vaše zone kao **Redoslijed košnje**, onim redom kojim ih označite; povucite jednu da je premjestite.
Zone na drugim spremljenim kartama kose se karta po karta, redoslijedom kojim se svaka karta prvi put pojavljuje.

### Pravila ponavljanja

- **Jednom (datum)**, **Tjedno (dani)** ili **Parni dani** / **Neparni dani**.
- **Više košnji u istom danu**, koje se izvode **jedna za drugom** — sljedeća počinje kad
  prethodna završi. (Trajanje košnje ne može se znati unaprijed, pa je ulančavanje
  jedini ispravan način za to.)

### Postavke po zadatku

Svaki zakazani zadatak može imati vlastitu visinu košnje, brzinu košnje, brzinu noževa, uzorak, razmak,
krugove po perimetru i smjer, postavke prepreka i kanala, kut košnje i postavke šahovnice
— ili jednostavno koristiti vaše spremljene postavke. Pogledajte
**[Objašnjenje postavki košnje](Cutting-Settings-Explained-hr)**.

> ⚠️ **Provjerite brzinu noževa na rasporedima izrađenima prije v1.45.2.** Popis brzina noževa ovdje je koristio
> stariju numeraciju, pa je odabir **Snažno** zapravo zakazao **Eko**, a **Turbo** je zakazao
> **Standardno**. To je ispravljeno — ali raspored spremljen sa starim popisom ne može se razlikovati od
> ispravnog, pa se prikazuje kao Eko ili Standardno dok ne otvorite zadatak i ponovno odaberete brzinu.

### Korisni detalji

- **Zakreni kut košnje pri svakom izvođenju** za iznos koji odaberete (1–179°, prije fiksnih 30°), tako da
  ne ostavlja posve iste pruge svaki put — bolje za travnjak i manje vidljivo trošenje.
- **Zakazivanje na više karata** u jednom zadatku.
- **Preskoči** pojedinačno ponavljanje ili **Izbriši** cijelu seriju.
- Zakazana košnja u tijeku može se **sigurno zaustaviti** — najprije se vraća na stanicu kad je to
  ispravno.

### Zna i za vaše rasporede iz službene aplikacije

Toolkit **čita rasporede koje ste izradili u službenoj aplikaciji Lymow**, prikazuje ih u
kalendaru, **upozorava vas kad se neki preklapa s košnjom iz Toolkita** i može vam **izbrisati**
raspored iz službene aplikacije. Time se izbjegava klasičan problem dvaju planera koji se bore oko
iste kosilice.

*(v2.9.2)* Izvode se na samoj kosilici, pa se pravila Toolkita (punjenje, sati) na njih ne primjenjuju — kalendar to i navodi.
Otvorite jedan i pritisnite **✎ Uredi u Toolkitu**: kad spremite, postaje raspored Toolkita i uklanja se iz
aplikacije Lymow. Toolkit s kosilicom provjerava da je uklonjen, pa se nikad ne izvodi dvaput; ako kosilica to ne potvrdi,
vaša kopija u Toolkitu ostaje isključena i o tome ste obaviješteni. Svaka zona kosi se vlastitim spremljenim postavkama košnje.

*(v2.8.1)* Otvaranje kalendara ponovno ih čita s kosilice, a redak ispod kalendara pokazuje kad su
zadnji put pročitani (**📱 Rasporedi službene aplikacije: pročitano s kosilice prije 2 min**). **Otkaži košnje koje Toolkit nije
pokrenuo** (Upozorenja i pogreške) nikad ne otkazuje košnju koju je pokrenuo neki od tih rasporeda — pogledajte
**[Sigurnosne zaštite](Safety-Guards-and-Auto-Recovery-hr)**.

## 🔁 Kosi ponovno

Na bilo kojoj košnji u kalendaru **Kosi ponovno** ili ponovno pokreće iste zone **odmah**, ili
otvara planer **unaprijed ispunjen** zonama i postavkama te košnje.

## Rješavanje problema s rasporedima

**Zakazana košnja nije se pokrenula.** Redom po vjerojatnosti:

1. **Toolkit nije radio** u to vrijeme — računalo isključeno ili u stanju mirovanja, usluga zaustavljena ili
   spremnik ugašen. Ovo je daleko najčešći uzrok.
2. **Vremenska zona.** Rasporedi se pokreću u svoje **lokalno** vrijeme, postavljeno u **Postavke → Vremenska zona** — to je
   zaseban odjeljak od v1.45.0 i vrijedi ga prvo provjeriti. Ta zona također određuje **pod kojim se danom** svaka
   košnja upisuje u ovaj kalendar; prije v1.45.0 koristila se zona preglednika, pa se
   košnja kasno navečer mogla pojaviti pod pogrešnim danom.
3. **Kosilica se nije mogla pokrenuti** — na stanici s kvarom, slaba baterija ili isključena „Košnja po kiši“
   dok pada kiša. Provjerite **Zapisnik događaja** u **[Naprednim podacima](Advanced-Data-Tab-hr)**.
4. **Prethodni zadatak istog dana nije završio** — ulančani zadaci čekaju onaj prije sebe.
5. **Nadmetanje za vezu** — ako je službena aplikacija ili druga instalacija Toolkita držala
   jedinu dopuštenu vezu vašeg računa. Pogledajte **[Rješavanje problema](Troubleshooting-hr)**.

**Zapisnik događaja** bilježi što se dogodilo, jasnim jezikom, i to je pravo mjesto na koje treba
prvo pogledati.
