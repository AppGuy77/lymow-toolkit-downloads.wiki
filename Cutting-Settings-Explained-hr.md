🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt) · [🇨🇳 简体中文](Cutting-Settings-Explained-zh) · [🇵🇱 Polski](Cutting-Settings-Explained-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Cutting-Settings-Explained-sl) · [🇳🇴 Norsk bokmål](Cutting-Settings-Explained-nb) · [🇲🇾 Bahasa Melayu](Cutting-Settings-Explained-ms) · [🇮🇳 தமிழ்](Cutting-Settings-Explained-ta)

# Objašnjenje postavki košnje

Otvorite **Postavke košnje** s karte na kartici **[Pregled](Overview-Tab-hr)**. Sve su
klizači (lako na telefonu), uz **pregled kuta košnje uživo** koji crta pruge košnje na vašim
zonama dok povlačite.

Jedan gumb **Spremi** sprema ono što ste promijenili, a vaši se izbori **pamte** —
ne vraćaju se na stare vrijednosti i preživljavaju novi preglednik.

**Prikaz Tablica** *(v2.13)*: prekidač **Obrazac / Tablica** na vrhu prikazuje svaku zonu kao redak i svaku postavku kao
stupac, s retkom **Sve zone** na vrhu. Promijenite ćelije koje želite i pritisnite Spremi — svaka promijenjena ćelija ide u svoju
zonu, a promjena u retku Sve zone u svaku zonu. Vlastita vrijednost zone označena je zeleno, nespremljena ćelija narančasto. Dodirnite
naziv stupca (na telefonu naziv postavke) da poredate zone po njemu ili povucite zonu za njezinu ručku **⇅** (redoslijed
prikaza; ne mijenja redoslijed kojim kosilica kosi). Zadržite pokazivač iznad naziva zone ili ga dodirnite da vidite njezine linije košnje; one prate
kut dok ga upisujete *(v2.14.5)*.

> **Ništa ovdje ne mijenja košnju koja je već u tijeku.** *(v1.47.1)* Kosilica pohranjuje ove
> postavke i koristi ih od **sljedeće** košnje — tako stroj radi, to nije ograničenje
> Toolkita. Da isprobate drugu postavku na travi koju sada kosite: zaustavite košnju, spremite i
> ponovno je pokrenite. Ranije verzije imale su gumb **Primijeni na kosilicu** koji je sugerirao suprotno; on je
> uklonjen, zajedno s podjelom na postavke „uživo” i „karte”.

---

## 🔑 Jedno pravilo koje odlučuje kamo ide postavka

> **Ništa nije odabrano → postavke su GLOBALNE, za sve zone.**
> **Zone odabrane na karti → samo vrijednosti koje se RAZLIKUJU od globalnih postaju prilagođene
> postavke tih zona.** Sve ostalo i dalje slijedi globalne postavke.

To je isto pravilo koje koristi službena aplikacija. Obuhvaća visinu, brzinu, kut, uzorak, poprečnu košnju,
razmak, perimetar i postavke prepreka.

**Odabrano je više zona — svaka zadržava svoje** *(v2.8.5)*: svaka postavka kaže **Prilagođeno** (vlastita vrijednost zone, spremljena na
kosilici), **Globalno** (zona slijedi globalnu) ili **Miješano** (odabrane zone se razlikuju — svaka zadržava svoju dok
ne promijenite tu postavku). **↺ Koristi globalno** vraća jednu postavku odabranih zona na globalnu; prije toga pita.

**Spremi pita jedno** *(v2.10.3)*: s odabranim zonama — **Odabrane zone** (samo te zone dobivaju postavke) ili
**Sve zone** (svaka zona dobiva postavke koje ste promijenili, uključujući zonu koja je za neku od njih imala vlastitu vrijednost; njezine
ostale vlastite postavke ostaju). Kad ništa nije odabrano, Spremi ide u sve zone bez pitanja. Zapisuju se samo postavke koje ste promijenili,
a odgovor kosilice ponovno se očitava.

**Ono što promijenite ostaje kako ste postavili** *(v2.12.1)*: ploča se često osvježava — novo izvješće kosilice, novi
odabir — i nikad ne prebojava kontrolu koju uređujete; ostale kontrole i dalje prate kosilicu. Samo Spremi
ili ponovno učitavanje stranice otpušta vašu izmjenu. Spremanje u **Sve zone** potvrđuje se s kosilicom zonu po zonu, a ploča
odmah prikazuje novu vrijednost.

**Košnja s promjenama koje niste spremili** *(v2.10.3)* pita **Kosi s promjenama** (samo ova košnja — vaše spremljene postavke
vraćaju se nakon nje), **Kosi kako je spremljeno** (vaše promjene ostaju nespremljene), **Spremi u odabrane zone i kosi** (samo s odabranim
zonama) ili **Spremi u sve zone i kosi**, a zadnji redak navodi zone koje će kositi. Spremanje nikad ne mijenja koje se
zone kose: sve se zone kose samo kad nijedna nije odabrana. Kad nema ničeg nespremljenog, Kosi jednostavno pita
**Pokrenuti košnju?** i svaka zona kosi sa svojim spremljenim postavkama.

**Postavke zona na kosilici su istina** *(v2.8.5)*. Toolkit i službena aplikacija čitaju i zapisuju istu
globalnu konfiguraciju i konfiguracije po zonama na kosilici. Promjena napravljena u službenoj aplikaciji sama se pojavljuje u Toolkitu
sljedeći put kad kosilica pošalje svoju kartu — više nema upozorenja o „neslaganju”. Promjena koja čeka zauzetu kosilicu čuva se
dok je kosilica ne preuzme. **Brzina noževa** sprema se na kosilici za svaku zonu i ne mijenja se tijekom košnje.

Zone s različitim postavkama **kose se zajedno u jednom izvođenju** — svaka zona nosi vlastite postavke
na kosilici, pa izvođenje ne treba dijeliti.

Postavke po zonama ✅ **pohranjene su na kosilici**: razmak putanja, uzorak, kut poprečne košnje, redoslijed
košnje, broj i smjer krugova po perimetru, krugovi uz zabranjene zone, otkrivanje prepreka, praćenje ruba, vanjsko
pražnjenje, visina košnje, brzina košnje i brzina noževa — sve se sprema u zonu koju ste odabrali. Zone koje
niste prilagodili slijede vaše globalne postavke i mijenjaju se s njima. **Skeniraj konfiguraciju karte (razmak putanja itd.)**
(Napredni podaci → Skeniranje polja firmvera) navodi, za svaku zonu, što pohranjuje sama i s čime će kositi.

---

## Postavke reza ✅

To su stvarne postavke kosilice, pa ih vidi i službena aplikacija Lymow. Sve se koriste od
vaše sljedeće košnje.

| Postavka | Napomene |
|---|---|
| **Visina košnje** | Visina kosišta. |
| **Brzina košnje** | Koliko brzo vozi dok kosi. |
| **Razmak putanja** | **25 / 30 / 35 cm** — vrijednosti koje kosilica prihvaća. |
| **Brzina noževa** | **Eko · Standardno · Snažno · Turbo**, prikazano kao četiri gumba s istaknutom vašom postavkom *(v1.47.1)* — pogledajte niže. |

**Prolazak kanalom** nalazi se na dnu ploče pod vlastitim naslovom: **Visina kosišta u kanalu**,
**Otkrivanje prepreka u kanalu** (zadano **Pametno**) i **Podigni omni kotače u kanalima**. One konfiguriraju
same kanale, pa vrijede za cijeli stroj — primjenjuju se bez obzira na to imate li odabrane
zone. Toolkit ih sprema i **ponovno primjenjuje pri svakom pokretanju košnje**, pa se ne mogu
tiho vratiti na zadane vrijednosti kosilice.

### Brzina noževa je razina, a ne broj okretaja (RPM)

Kosilica prihvaća **četiri razine noževa** — **Eko**, **Standardno**, **Snažno** i **Turbo**. Od
v1.47.1 to su četiri gumba preko ploče s istaknutim onim koji ste postavili, pa
brzinu noževa vidite bez otvaranja ičega.

Toolkit namjerno prikazuje samo nazive. Ranije verzije nudile su broj okretaja (3000–6000),
koji je kosilica ograničila na svoj maksimum — što je značilo da je nož **stalno radio na Turbo**
bez obzira na postavku. To je ispravljeno; ako ste broj okretaja postavili u staroj verziji, preveden je u
odgovarajuću razinu.

(**Izmjereni** broj okretaja kojim se nož stvarno vrti zasebno je, stvarno očitanje — nalazi se u
dijagnostici **[Napredni podaci](Advanced-Data-Tab-hr)**.)

### Brzina noževa po zoni ✅

Razinu noževa možete postaviti **po zoni** i ona se pohranjuje na kosilici s ostalim
postavkama te zone, spremna za sljedeću košnju te zone.

---

## Postavke karte ✅ *(spremaju se u kartu kad nijedna zona nije odabrana)*

Zapisuju se u samu kartu, jednako pažljivo kao što to radi službena aplikacija:

> **Kosilica mora mirovati**, a **zapisuje se samo ono što ste promijenili** (čitaj-spoji-zapiši) — pa
> spremanje jedne postavke ne može slučajno poništiti ostale.

| Postavka | Opcije |
|---|---|
| **Kut košnje** | **Optimizirano** ili fiksni kut 0–180° — i s uključenom poprečnom košnjom (v2.12.0) |
| **Kut poprečne košnje** | Kut križanja koji koristi Šahovnica, u odnosu na prvi prolaz |
| **Boja bojanja poprečne košnje** | Boja kojom karta boji prolaz križanja (v1.47) |
| **Prozirnost bojanja** | Koliko je ta boja prozirna (20–100 %), da možete usporediti dva prolaza (v1.47) |
| **Razmak putanja** | **25 / 30 / 35 cm** (vrijednosti koje kosilica prihvaća) |
| **Redoslijed košnje** | **Prvo unutrašnjost**, **Prvo perimetar** ili **Samo unutrašnjost** |
| **Krugovi po perimetru** | Koliko krugova uz rub |
| **Smjer perimetra** | **U smjeru kazaljke**, **Suprotno od kazaljke** ili **Nasumično** |
| **Krugovi uz granicu zabranjene zone** | Krugovi oko zabranjenih zona |
| **Izbjegavanje prepreka** | **Nijedno**, **Samo dodir**, **Pametno** ili **Pametno (izbjegava korov tijekom vožnje)** |
| **Otkrivanje prepreka na perimetru** | **Nijedno**, **Samo dodir** ili **Pametno** |
| **Precizno praćenje ruba** | Uključeno/isključeno |
| **Onemogući vanjsko pražnjenje** | Uključeno/isključeno |

**Svaka od ovih postavki potvrđuje se na kosilici nakon zapisivanja** — uključujući postavke postavljene na
„isključeno” ili nultu vrijednost. To je važno: one su se prije tiho gubile na putu do
kosilice, pa je odabir „Prvo perimetar” (ili isključivanje nečega) izgledao spremljeno, ali se nikad
nije stvarno primijenio. Ako se zapis ne potvrdi, Toolkit vam to kaže umjesto da tvrdi da je uspjelo.

---

## 🎨 Uzorak košnje ✅

| Uzorak | Što radi |
|---|---|
| **Cik-cak** | Standardno kretanje naprijed-natrag. |
| **Šahovnica (poprečna košnja)** | Poprečna košnja / šahovski uzorak — dva prolaza koja se križaju, pod kutom križanja koji odaberete. |
| **Prilagodljivi cik-cak** | Cik-cak koji se prilagođava obliku zone. |

Šahovski uzorak šalje se s točnom kombinacijom postavki koja kosilici treba da ispravno izvede
oba prolaza koja se križaju — provjereno na stvarnom stroju. Ako vam Šahovnica prije nikad nije
radila, ovo je razlog.

### Što je prolaz križanja pokrio *(v1.47)*

Poprečna košnja kosi istu zonu **dvaput, u dva smjera**. Oba su se prije bojala istom
zelenom bojom, pa se nije moglo reći je li drugi prolaz propustio neku traku.

Prolaz križanja sada se boji **vlastitom bojom** — zadano narančastom — preko prvog.
Gdje još nije stigao, ispod se i dalje vidi kao pokošeno, pa se propust ističe dok se
još isplati nešto poduzeti.

I boja i **Prozirnost bojanja** (koliko je prozirna) nalaze se odmah pokraj potvrdnog okvira **Poprečna košnja**, ovdje i
na ploči višestrukog prolaza. To je jedna postavka: promijenite je na bilo kojem mjestu i drugo je slijedi. Smanjite
**Prozirnost bojanja** da prvi prolaz vidite kroz drugi i usporedite ih.

Obje boje ostaju na karti nakon košnje — kroz dovršenu košnju, otkazanu košnju i povratak
na stanicu. Pokretanje nove košnje briše boju **samo za zone koje će ta košnja stvarno kositi**;
sve ostalo ostaje kako ste ostavili. Gumb 🗑️ i dalje briše sve za tu kosilicu.

> **Ispravljeno u v1.47.1:** u v1.47.0 ova se boja mogla pojaviti na košnji koja **nije** bila poprečna —
> karta je bojala zeleno dok je kosilica kosila, a zatim dio prebojala narančasto iza stroja. To je
> bilo zato što se obična granica prolaza (iz unutrašnjosti u krugove po perimetru ili prelazak na sljedeću
> zonu) smatrala početkom prolaza križanja. Boja križanja sada se koristi samo gdje je zona
> stvarno postavljena na poprečnu košnju. Ako zbog ovoga imate narančastu boju, sama se briše kad ažurirate — vaša
> pokrivenost nije pogođena.

---

## ⧉ Višestruki prolaz (nadoknada) 🧰

Za visoku ili zaraslu travu — kosite iste zone nekoliko puta u jednom izvođenju, spuštajući travu
postupno umjesto da je oderete do tla. Sve pojedinosti na stranici **[Kartica Pregled](Overview-Tab-hr)**.

**Svaki prolaz ima vlastite tri postavke:**

| Po prolazu | |
|---|---|
| **Visina košnje** | koliko nisko ide taj prolaz |
| **Brzina košnje** | sporije bolje kosi gustu travu i blaže je prema motoru noževa |
| **Brzina noževa** | Eko / Standardno / Snažno / Turbo za taj prolaz |
| **Razmak putanja** | koliko su razmaknute linije tog prolaza (25/30/35 cm) — šire na početku da uklonite glavninu, gušće za završnicu |

Tako izvođenje u dva prolaza može prvi prolaz polako proći na Turbo i 4" (10 cm), a zatim završiti brže i tiše
na 2" (5 cm). Vaše uobičajene postavke automatski se vraćaju kad izvođenje završi.

**Zone veće od jednog punjenja rade.** Ako se baterija isprazni usred prolaza, kosilica se vraća na stanicu,
puni se i sama dovršava taj prolaz (njezino ponašanje Napuni i nastavi) — izvođenje čeka,
a sljedeći prolaz šalje se tek kad trenutni prolaz stvarno završi. Pregled dok čeka prikazuje
„Višestruki prolaz · Prolaz 1/2 na čekanju”. Ako je Napuni i nastavi na kosilici isključeno,
izvođenje čeka na stanici dok sami ne nastavite nedovršeni prolaz.

**Sati Ne ometaj također rade** *(v2.13)*. Ako počnu usred izvođenja, kosilica se zbog njih parkira s nedovršenom
košnjom; Toolkit ostavlja taj zadatak na miru, zadržava sljedeći prolaz dok sati ne završe i, ako kosilica
nekoliko minuta nakon njihova završetka nije sama nastavila, šalje je natrag van da dovrši. Zapisnik događaja navodi kada su sati
počeli.

### Poprečna košnja u prolazu

Postavite je **na samoj ploči višestrukog prolaza**, pod Perimetar (rub) — označite **Dodaj poprečni
(šahovski) prolaz** i odaberite:

- **Samo zadnji prolaz** — uobičajeni izbor. Obični prolazi spuštaju travu; završni prolaz
  kosi se poprečno na vašoj konačnoj visini.
- **Samo prvi prolaz**
- **Svaki prolaz**

I kut križanja postavlja se upravo tamo. Od v2.12.0 poprečni prolaz zadržava kut pruga koji ste
odabrali (Optimizirano ili vlastiti) — kut križanja je u odnosu na taj prvi prolaz, kao što to radi službena aplikacija
3.0.10. Vaš uobičajeni uzorak vraća se kad izvođenje završi.

**Kut košnje** omogućuje da prolazi bez križanja koriste fiksni kut čak i dok
kosite poprečno, a **Svaki prolaz pod drugim kutom** raspoređuje prolaze lepezasto *od* vašeg kuta (ne
od 0°). Taj okvir nije dostupan samo kad se nema od čega zakretati — Optimizirani kut bez
poprečnog prolaza.

## 🔄 Prilagodi pomak kuta košnje — nikad iste pruge dvaput 🧰

Pokraj opcije **Višestruki prolaz** na kartici Karta nalazi se **Prilagodi pomak kuta košnje**. Uključite ga i kosilica
**malo pomiče svoj kut košnje nakon svake dovršene košnje**, pa nikad ne kosi u istom smjeru
dvaput zaredom — završni izgled je ujednačeniji, a kolotrazi su manje vjerojatni.

Radi **po zoni, točno kao i svaka druga postavka košnje**: **odaberite zone** na karti da ga postavite
samo za te zone ili **ne odaberite ništa** da postavite **zadanu vrijednost za sve ostale zone**. Zona koju
ste prilagodili uvijek ima prednost pred zadanom vrijednošću.

- **Zakreni svaku košnju za** — za koliko stupnjeva pomaknuti svaku košnju (**1–179°**). Kut se nakon 180° vraća na početak.
- Zona postavljena na **Optimizirano** zakreće se od smjera koji bi kosilica odabrala, pa se mijenjaju čak i zone s automatskim
  kutom.
- Zone s uzorkom **Šahovnica** i **Prilagodljivi cik-cak** ostaju netaknute — ti uzorci sami biraju svoj
  smjer.
- **Vrati rotaciju** vraća svaku zahvaćenu zonu na njezin izvorni kut; rotacija se zatim nastavlja odande.

Radi **umjesto** nadoknade Višestrukim prolazom, ne uz nju. **[Planer](Calendar-and-Scheduling-hr)**
ima istu ideju za ponavljajuće košnje: **Zakreni kut košnje pri svakom izvođenju** sada vam omogućuje odabir rotacije
po izvođenju (1–179°) umjesto fiksnih 30°.

## Praktični recepti

**„Trava mi je prerasla.”**
Višestruki prolaz, 3 prolaza, visine koje se stepenasto spuštaju (npr. visoko → srednje → vaša uobičajena visina), označite
*Svaki prolaz pod drugim kutom*, Perimetar = *Samo zadnji prolaz*.

**„Želim pruge koje ne utiskuju uzorak u travnjak.”**
Uključite **Prilagodi pomak kuta košnje** na kartici Karta i odaberite za koliko stupnjeva pomaknuti svaku košnju; ili za
zakazane košnje upotrijebite opciju **Zakreni kut košnje pri svakom izvođenju** u **[planeru](Calendar-and-Scheduling-hr)**
s rotacijom koju želite.

**„Jedna je zona gruba, a druga za izlog.”**
Odaberite grubu zonu → postavite veću visinu košnje, nož Snažno, veći razmak → Spremi → **Odabrane zone**.
Odaberite drugu zonu → postavite svoje uobičajene postavke → Spremi → **Odabrane zone**. Obje zone kose se u jednom izvođenju, svaka sa
svojim postavkama.

**„Uz rub kosi preduboko.”**
Isprobajte isključiti **Precizno praćenje ruba** i manje krugova po perimetru te provjerite visinu košnje upravo u toj
zoni.

**„Šahovski izgled se ne vidi.”**
**Uzorak košnje** = **Šahovnica (poprečna košnja)** i postavite **kut poprečne košnje** jasno različit od glavnog kuta
košnje (najbolje izgleda razlika od 45–90°).


## U pregledima se prikazuje uzorak koji nikad niste odabrali?

Kosilica zadržava svoje postavke dok ih nešto ne prepiše — pa poprečna košnja koju ste davno
postavili (u Toolkitu ili službenoj aplikaciji) i dalje može biti POHRANJENA na kosilici iako je ništa
u Toolkitu ne odabire. Od v1.51.1 pregledi i okvir uzorka iskreno prikazuju to pohranjeno
stanje. Da je uklonite: poništite odabir svih zona, otvorite Parametri košnje, odaberite **Cik-cak**,
**Spremi** — kosilica se prepisuje i svaki pregled postaje čist, trajno.
