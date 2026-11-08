🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt) · [🇨🇳 简体中文](Settings-Tab-zh) · [🇵🇱 Polski](Settings-Tab-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Settings-Tab-sl) · [🇳🇴 Norsk bokmål](Settings-Tab-nb) · [🇲🇾 Bahasa Melayu](Settings-Tab-ms) · [🇮🇳 தமிழ்](Settings-Tab-ta)

# ⚙️ Kartica Postavke

Sve što konfigurirate. Svaka kontrola ovdje ima pokraj sebe oblačić **?** koji jednostavnim
riječima objašnjava što točno radi — ako se vrijednost može promijeniti, ima i pomoć.

> **Postavke se primjenjuju čim ih promijenite**, pa se pregled karte osvježava dok povlačite. To znači da
> ne morate tražiti gumb Spremi — ali i to da bi otvaranje prozora samo radi pregleda promijenilo
> stvari. Zato svaki prozor postavki ima gumb **Odustani** koji sve vraća točno onako
> kako ste zatekli, uključujući boje karte i prekidače slojeva. **Gotovo** zadržava ono što ste promijenili.

Od **v1.44.0** Postavke su podijeljene u **odjeljke s lijeve strane** umjesto jednog dugog pomicanja —
kliknite odjeljak i odmah ćete skočiti na njega. Na telefonu odjeljci postaju red oznaka uz
vrh zaslona. Toolkit pamti u kojem ste odjeljku bili zadnji put.

## 🚜 Kopiraj postavke na druge kosilice 🧰

Kopira postavke Toolkita ove kosilice na **jednu drugu kosilicu ili na sve odjednom** — za rad s
više strojeva na istoj karti, tako da jedan postavite i kopirate postavke umjesto da ponavljate posao.

Označite što se prenosi:

| | |
|---|---|
| **Postavke zone i košnje** | ograničenja preciznosti po zoni, načini zaštite veze i postavke košnje (visina, brzina košnje, noževi, uzorak, razmak, perimetar) te vaše globalne postavke košnje |
| **Sigurnost, zaštite, pojasevi toplinske karte i svježina** | cijela ploča Upozorenja i pogreške (uključujući otkazivanje košnji koje Toolkit nije pokrenuo) te pragovi pojaseva toplinske karte i pragovi dana svježine — zasivljeno dok je uključeno **Iste postavke za sve kosilice**, jer sve kosilice već imaju iste |
| **Postavke prolaska kanalom** | način prepreka, visina kosišta u kanalu, podizanje kotača |
| **Poravnanje satelitskih snimaka** | pomak snimaka koji ste povukli na mjesto |

**Provjeri što će se kopirati** prikazuje plan prije nego što se odlučite. Ništa se ne šalje nijednoj kosilici — kosilica
koja nije povezana preuzima postavke sljedeći put kad se poveže. Stanica, udaljena veza, prijava,
povijest košnje i pokrivenost nikad se ne kopiraju, kao ni zabilježene toplinske karte ni oznaka pokošenog: to je
ono što je svaki stroj stvarno izmjerio.

Postavke zona usklađuju se po zoni, pa kosilice moraju biti na istoj karti.

## 🩹 Upozorenja i pogreške 🧰

Ono najvažnije i razlog zbog kojeg mnogi instaliraju Toolkit. U pozadini prati stanje kosilice
*i* njezine kodove pogrešaka te automatski intervenira — poništava kvarove, pauzira pri lošem GPS-u,
nastavlja kad se stanje oporavi. Nikad ne mijenja ono što kosilica *otkriva*; odlučuje što se događa dalje.

*(v1.46)* **Svaki kvar ima vlastiti prekidač i vlastiti broj pokušaja ponovnog pokretanja**, grupirano prema
dijelu stroja iz kojeg dolazi. Otvorite kategoriju da biste vidjeli što svaki kvar znači i odabrali što
Toolkit s njim radi. Kvar čiji je prekidač **isključen** ne zanemaruje se — kosilica se i dalje zaustavlja i vi
ste i dalje upozoreni; samo je Toolkit ne pokreće ponovno umjesto vas.

**Neki kvarovi uvijek traže vas** — podignuta, nagnuta, opasan pad, izvan granica. Toolkit kosilici
ne šalje baš ništa dok je takav kvar aktivan.

Radi samo dok je Toolkit pokrenut, zbog čega je važna usluga koja stalno radi.

Ovdje se nalazi i **🛟 Podigni kosište za izvlačenje** — pri zaglavljenim noževima, zaglavljenoj kosilici ili proklizavanju kotača
podiže kosište, nastavlja i nakon uspješne vožnje vraća se na vašu visinu, uz ograničen broj pokušaja.

Ovdje je i **🏠 Kosilica se pri pogrešci vraća na stanicu**. To je postavka **na samoj kosilici** —
ista kao u službenoj aplikaciji Lymow — prikazana i postavljena ovdje kako bi se obje aplikacije uvijek slagale. U praksi
nadjačava automatski nastavak: kosilica krene kući nekoliko sekundi nakon pogreške, dugo prije nego što istekne čekanje
automatskog nastavka. Isključite je ako želite da Toolkit zaustavljenu kosilicu ponovno pokrene ondje gdje jest.

**🚫 Otkaži košnje koje Toolkit nije pokrenuo** *(v2.8.1, zadano isključeno)* u roku od nekoliko sekundi prekida novu košnju koja je ručno
pokrenuta iz službene aplikacije, gumbom na kosilici ili drugim Toolkitom, a **Nakon otkazivanja**
šalje kosilicu na stanicu ili je ostavlja ondje gdje se zaustavila. Košnja koju je pokrenuo ovaj Toolkit, nastavak nakon punjenja
i košnja pokrenuta rasporedom izrađenim u službenoj aplikaciji nikad se ne otkazuju.

**⚙️ Iste postavke za sve kosilice** *(v2.8.1)* nalazi se na vrhu ove ploče kad vaš račun ima više od jedne
kosilice. **Uključeno:** jedan skup Upozorenja i pogrešaka za svaku kosilicu — postupanje s kvarovima, automatski nastavak, spašavanje kosišta,
otkazivanje košnji koje Toolkit nije pokrenuo, vlastiti povratak kosilice na stanicu pri pogrešci, RTK zaštite i zaštite veze te toplinske karte
(kartica Karta ⚙️), zapisnici RTK uzoraka i punjenja, Bilježi događaje i dani svježine — uključujući i kosilicu dodanu kasnije.
Uključivanje najprije traži potvrdu, a svaka kosilica preuzima postavke kosilice prikazane na zaslonu. **Isključeno:** svaka kosilica
ima vlastite; kosilice se prikazuju kao popis — dodirnite one koje mijenjate, a **Spremi** primjenjuje prikazano na
svaku od njih (ploča javlja kad su odabrane kosilice postavljene različito). Svako spremanje navodi kosilice za koje je
bilo, a zapisnik događaja svake kosilice to bilježi. Ovo su postavke ovog Toolkita: druga instalacija (dodatak za
Home Assistant, drugo računalo) čuva vlastite.

👉 Sve pojedinosti, svaka opcija i ono što namjerno neće učiniti:
**[Sigurnosne zaštite i automatski oporavak](Safety-Guards-and-Auto-Recovery-hr)**

## 💾 Karte — sigurnosna kopija i vraćanje ✅

Napravite sigurnosnu kopiju trenutne karte, **imenujte** sigurnosne kopije, **vratite** spremljenu kartu i **kopirajte kartu
između dviju kosilica** koje dijele istu RTK bazu (prikažite sigurnosne kopije druge kosilice i vratite jednu). Sigurnosne kopije su točke vraćanja u oblaku, pa ih možete
vratiti na istu kosilicu ili na drugu koju posjedujete.

👉 **[Karte, zone i sigurnosne kopije](Maps-Zones-and-Backups-hr)**

## 💾 Postavke — sigurnosna kopija i vraćanje 🧰 *(v2.14.0)*

Premjestite Toolkit na drugo računalo ili platformu (Windows, Mac, Linux, Docker ili dodatak za Home Assistant) bez
ponovnog postavljanja.

- **Preuzmi postavke** sprema jednu datoteku sa svim postavkama koje ste napravili — preferencijama, Upozorenjima i pogreškama, rasporedima,
  postavkama košnje po zoni, pomakom kuta košnje, postavkama kanala, lokacijama, nazivima RTK baza, poravnanjem
  satelitskih snimaka i vašim izborima za Home Assistant — te ono što karta prikazuje: oznaku pokošenog, zapis svježine te
  RTK toplinske karte i toplinske karte veze. Vaša prijava, lozinke i tokeni nikad nisu u njoj.
- Na novom Toolkitu **prijavite se istim načinom kao prije** (e-pošta, Google ili Apple — vaša adresa izvan doma prati
  vaš račun), zatim odaberite **Vrati iz datoteke**. Toolkit prikazuje što će datoteka promijeniti i jesu li njezine kosilice na
  ovom računu, čuva kopiju vaših trenutnih postavki, zapisuje postavke iz datoteke i nakon toga provjerava svaku vrijednost.
- **Postavke prije vraćanja** preuzima tu kopiju, pa se vraćanje može poništiti njezinim vraćanjem.
- Vraćanje čeka dok kosilica kosi ili dok je u tijeku višestruki prolaz ili košnja više karata.
- Najprije ugasite stari Toolkit: dva Toolkita na jednom računu natječu se za adresu izvan doma.

## 🛰 Više RTK baza 🧰 *(v2.7.1)*

Za dvorište s **više od jedne RTK bazne stanice**. Imenujte svaku bazu i dodijelite svaku spremljenu kartu
bazi na kojoj je snimljena, tako da vraćanje karte poveže pravu bazu prije nego što kosilica počne kositi, a njezin
položaj i toplinske karte se poklope — uvijek samo dok je kosilica na stanici *(v2.8.0)*. Svaka baza dobiva i
vlastito poravnanje satelitskih snimaka: pritisnite **Poravnaj snimke** na svakoj bazi jednom po pružatelju snimaka
*(v2.8.0)*. Dvorištu s jednom bazom ovo nikad ne treba.

👉 **[RTK toplinske karte i toplinske karte veze](RTK-and-Link-Heat-Maps-hr)**

## 📷 Kamera — razine signala 🧰

Kad kamera uživo izgubi sliku, sama se ponovno povezuje, a Auto sam prebacuje između WiFi-ja i 4G-a.
Razine koje upravljaju i jednim i drugim postavljate ovdje, **po kosilici**, i spremaju se na samom
Toolkitu, pa svaki preglednik i uređaj s kojeg se prijavite koristi iste razine, a ažuriranje ih zadržava.
Zadane vrijednosti točno su ono što je Toolkit radio prije nego što su te kontrole postojale.

- **Samo WiFi — ponovno poveži kad je WiFi signal barem** (zadano -70 dBm). Spustite je prema
  -95 dBm ako vaša kosilica u dijelu dvorišta radi uz slab signal, a kamera se ondje nikad nije sama vratila.
- **Pričekaj minimalni 4G signal prije svakog ponovnog pokušaja preko 4G** (zadano isključeno: izgubljena 4G slika ponovno se
  pokušava svakih 5 sekundi). Uključite ga kako bi svaki ponovni pokušaj čekao 4G razinu na klizaču koji se pojavi.
- **Auto — prijeđi s WiFi-ja na 4G pri**: **Ispuštene sličice** (zadano, 5 u sekundi u odnosu na uobičajenu
  brzinu same slike) ili **WiFi signal (dBm)**. Svaki izbor prikazuje vlastiti klizač. Slika s manje od 3 sličice u
  sekundi uvijek je razlog za prebacivanje.
- **Auto — vrati se na WiFi kad je WiFi signal barem** (zadano -70 dBm). Uvijek ostaje barem
  5 dBm iznad razine napuštanja, pa Auto ne može skakati amo-tamo; Toolkit to javi kad
  pomakne jednu od razina radi održavanja razmaka.

Redak uživo iznad klizača prikazuje trenutni WiFi i 4G signal kosilice te, dok radi Auto WiFi
slika, njezin broj sličica u sekundi i ispuštene sličice, pa razinu birate sa stvarnim brojem pred
sobom. **Vrati zadano** vraća jednu kosilicu na ponašanje od prije verzije 2.1.5. dBm je jačina signala: bliže
nuli je jače, -65 dBm je jak signal, -95 dBm vrlo slab.

## 🌍 Račun ✅

Prijavite se iz **bilo koje regije** — **Istok SAD-a (Ohio) — Amerike**, **Europa (Irska)**, **Azija i Pacifik (Sydney)**, **Azija i Pacifik (Hong Kong)**, **Azija i Pacifik (Singapur)** — a u zaglavlju je gumb **Odjava**:
**Odjava s ovog uređaja** za promjenu regije ili računa ili **Odjava sa svih uređaja**
*(v2.8.0)* za prekid svih sesija na vašem Lymow računu odjednom — službene aplikacije na svakom telefonu, svakog
Toolkita i dodatka za Home Assistant. Svi se zatim ponovno prijavljuju vašom lozinkom. Ako se vaša kosilica ne pojavljuje na popisu,
razlog je gotovo uvijek regija. Pogledajte **[Prvo pokretanje i prijava](First-Run-and-Sign-In-hr)**.

## 💡 Svjetla 🧰

Odjeljak **Svjetla** (prije v2.7.2 zvao se *Noćna svjetla*) upravlja dvama zasebnim svjetlima na
kosilici: **prednjim svjetlom** s kojim vozi noću i crvenim/zelenim **LED indikatorima** na kućištu.

### 🌙 Vožnja noću sa svjetlima

Ovo je vlastiti **Način prednjeg svjetla** kosilice (ista postavka kao u aplikaciji Lymow), postavljen odavde.
Toolkit zapisuje vremensko razdoblje **na kosilicu**, provjerava je li ga kosilica prihvatila, a kosilica ga zatim
izvodi sama — bio Toolkit otvoren ili ne. *(v2.7)*

Odaberite **Način**:

- **Fiksna vremena** — Od i Do koje postavite.
- **Od zalaska do izlaska sunca** — izračunava se svaki dan iz vlastitog položaja kosilice (ishodišta karte ili
  zadnjeg GPS fiksa), jer kosilica nema senzor dnevnog svjetla. **Margina** dodaje minute mraka sa
  svake strane: razdoblje se otvara toliko minuta prije zalaska sunca i zatvara toliko minuta nakon
  izlaska sunca (20–30 pokriva sumrak i zoru). Ploča prikazuje današnji izračunati zalazak, izlazak i razdoblje.

U oba slučaja svjetla se pale **samo dok kosilica stvarno kosi ili vozi** unutar
razdoblja — nikad dok čeka, puni se ili stoji na stanici. **Vožnja natrag na stanicu računa se kao
vožnja**: kosilica si svijetli cijelim putem kući, jer tada mora vidjeti
QR kod stanice, a svjetlo se gasi kad stigne.

Kosilica svoje razdoblje čuva po UTC satu; Toolkit ga pretvara iz **vremenske zone** vašeg Toolkita
(sljedeći odjeljak) na dan zapisa i ponovno ga zapisuje kad ga pomakne ljetno računanje vremena. Redak
**Pohranjeno na kosilici** ispod rasporeda prikazuje što kosilica stvarno drži, u vašem vremenu, i
javlja kad zapis nije potvrđen. Isključivanje rasporeda briše samo razdoblje koje je zapisao Toolkit;
razdoblje postavljeno u aplikaciji Lymow ostaje netaknuto.

Označite **Uključi i LED indikatore** kako bi se LED diode na kućištu (niže) palile u istim satima noćnog
svjetla dok kosilica radi — to radi Toolkit, pa mora biti pokrenut.

**Ručni** dodir prekidača prednjeg svjetla prebacuje ga odmah, na kameri ili na kartici **[Pregled](Overview-Tab-hr)**.

### 💡 LED indikatori *(v2.7.3)*

Crvene i zelene **statusne LED diode na kućištu** kosilice — ono što aplikacija Lymow zove **Vehicle LED**.
Prekidač ih **uključuje ili isključuje** i uvijek prikazuje stanje koje javlja sama kosilica, pa se promjena
ovdje vidi i u službenoj aplikaciji. Isključeno ih drži ugašenima; uključeno ih pali. Upotrijebite **Uključi i LED
indikatore** pod *Vožnja noću sa svjetlima* (iznad) ako ih želite upaljene samo u satima noćnog svjetla. U
**Načinu flote** odaberite kosilicu u izborniku odjeljka — LED diode svake kosilice su njezine vlastite.

## 🕐 Vremenska zona 🧰

**Postavite ovo rano — utječe na mnogo više nego što se čini.** Jedna zona upravlja svakim vremenom
koje vam Toolkit *prikazuje* i svakim vremenom prema kojem *djeluje*:

- vremenske oznake zapisnika i događaja
- **[kalendar košnje](Calendar-and-Scheduling-hr)** — uključujući dan na koji pada svaka košnja
- vremena pokretanja vaših **rasporeda**
- gore opisano razdoblje noćnog svjetla Od/Do
- vrijeme u koje se instaliraju automatska **[ažuriranja](Updating-hr)**

Postavite je na zonu u kojoj je vaša **kosilica**. To nije uvijek zona telefona ili računala
na kojem trenutno gledate Toolkit, a nije ni zona stroja na kojem radi —
NAS ili poslužitelj vrlo je često postavljen na UTC.

### Satovi kosilica *(v2.14.9)* ✅

Ispod izbornika zone, **Satovi kosilica** navodi svaku povezanu kosilicu s njezinim firmverom i vremenskom zonom koju čuva za
vlastite rasporede, noćna svjetla i sate funkcije Napuni i nastavi. To je **jedna postavka zajednička sa službenom aplikacijom Lymow**:
odaberite zonu ovdje (ili dodijelite Lokaciji kosilice vlastitu zonu) i Toolkit je zapisuje na kosilicu, pa je prikazuje i aplikacija;
postavite zonu u aplikaciji i kosilica je ima, pa je Toolkit prikazuje i koristi. **Postavi sada** odmah zapisuje ovdje odabranu
zonu. Firmver kosilice **v2.1.51.2 i noviji** čuva zonu po nazivu i sam se prilagođava ljetnom računanju vremena;
stariji firmver čuva fiksni pomak od UTC-a, koji Toolkit ispravlja pri svakoj promjeni ljetnog računanja vremena. Rasporedi izrađeni
u službenoj aplikaciji prikazuju se u [Kalendaru](Calendar-and-Scheduling-hr) u vrijeme kada ih kosilica stvarno izvodi.

**Prilagodi za ljetno vrijeme** — ostavite ovo **uključeno** i sat se mijenja s godišnjim dobima
kao u vašoj regiji, pa 20:00 ostaje 20:00 i ljeti i zimi. **Isključite** ga i
Toolkit cijele godine drži jedan pomak od UTC-a: New York ostaje na UTC−05:00 čak i u srpnju. Ploča
prikazuje pomak koji trenutno koristi i upozorava vas kad fiksni pomak odstupi za sat vremena
od satova u vašoj regiji.

## 🔋 Napuni i nastavi ✅

Dva prekidača, oba prave postavke kosilice — službena aplikacija također vidi svaku promjenu. Kosilica primjenjuje sate Ne ometaj
bez obzira na to je li Automatsko Napuni i nastavi uključeno ili isključeno (službena aplikacija radi isto), pa je svaki prekidač neovisan
*(v2.12.1)*.

- **Automatsko Napuni i nastavi** (prekidač) — prekidač Napuni i nastavi iz službene aplikacije. Uključeno: kosilica odlazi na stanicu puniti se
  na vašoj razini povratka i vraća se dovršiti košnju kad dosegne vašu razinu nastavka, unutar sati Ne ometaj.
  Isključeno: kosi dok se baterija ne isprazni i ostaje na stanici, a ni Toolkit je ne šalje natrag van.
- **Ne ometaj** (prekidač) — Ne ometaj iz službene aplikacije. Uključeno: košnje smiju počinjati samo između postavki **Vrijeme početka** i
  **Vrijeme završetka** (po vašem lokalnom vremenu; aplikacija prikazuje iste sate obrnuto) — izvan njih ne pokreće se nijedna košnja,
  ni iz Toolkita, ni iz njegovih rasporeda, ni iz službene aplikacije, a kosilica nakon punjenja izlazi van samo unutar njih. Sati
  mogu prelaziti ponoć (06:00 do 23:00 ostavlja 23:00–06:00 mirnim). Isključeno: košnje mogu počinjati u bilo koje doba — Toolkit
  na kosilicu zapisuje isto Vrijeme početka i završetka, što službena aplikacija zapisuje kad je Ne ometaj isključeno.
- **Povratak na stanicu pri** / **Nastavi nakon punjenja do** — 5–95 % u koracima od 5 %; nastavak je uvijek iznad povratka.
- **Sati** *(v2.12.0)* — **Fiksna vremena** = Vrijeme početka i Vrijeme završetka kako ste ih postavili. **Sunce i rosa (automatski)** =
  Toolkit svaki dan izračunava sate iz položaja kosilice i zapisuje ih na kosilicu, pa vrijede i kad je
  Toolkit zatvoren. **Pokreni košnju**: zadani broj **Minute nakon izlaska sunca** ili **Kad se rosa osuši (vremenska prognoza)**. **Zaustavi košnju**: **U zalazak sunca** (minus **Minute prije zalaska sunca**) ili **Kad padne rosa (vremenska prognoza)**
  — što za suhe večeri može biti dugo nakon mraka. Izbor s prognozom najprije traži vaš pristanak na dijeljenje
  **područja** vaše kosilice (njezin položaj zaokružen na oko 11 km, nikad točno mjesto) s besplatnom meteorološkom
  uslugom Open-Meteo; prognoza se traži tek nakon vašeg pristanka, svaka 3 sata i svaki dan, a **Prestani dijeliti** to prekida. Ako
  prognoza tog dana nije dostupna, sati se ravnaju prema izlasku sunca + vašim minutama i zalasku sunca, a redak stanja to javlja.
  Redak stanja prikazuje današnje sate, izlazak i zalazak sunca, kada se rosa osuši i kada padne te je li ih kosilica
  potvrdila.

Ploča prikazuje ono što javlja sama kosilica. **Spremi** čeka dok kosilica ne javi svoju trenutnu postavku,
šalje cijelu postavku i zatim javlja je li je kosilica potvrdila. Toolkit se drži istih sati kad
kosilicu nakon punjenja šalje natrag van. Ako se vremena u aplikaciji Lymow ikad prikažu zasivljeno, postavite ih još jednom.

## 🌐 Jezik 🧰

**Prikaži Toolkit na jeziku** — jednom od 24 jezika: engleski (SAD), engleski (UK), nizozemski, njemački, francuski,
španjolski, danski, finski, švedski, češki, slovački, mađarski, estonski, latvijski, litavski, talijanski,
portugalski, pojednostavljeni kineski, poljski, hrvatski, slovenski, norveški, malajski i tamilski. Prate ga svaka kartica, oblačić pomoći, poruka i poveznice na wiki, a datumi i vremena
pišu se onako kako ih piše vaš jezik.

Izbor je **spremljen na poslužitelju**, pa je standard za cijelu instalaciju — svaki
preglednik, telefon i ploča Home Assistanta koja otvori Toolkit prikazuje isti jezik. Možete ga
odabrati i na zaslonu za prijavu prije nego što se prijavite. Promjena ponovno učitava stranicu.

Prijevode pregledavaju vlasnici iz zajednice. Ako neki izraz zvuči pogrešno, upotrijebite
**Predložite bolju formulaciju** na ploči Jezik — otvara unaprijed ispunjenu prijavu s dotičnim tekstom.

## 📏 Jedinice ✅

**Imperijalne ili metričke** za sve što se prikazuje — preciznost u jardima ili metrima, površina, visina
košnje i tako dalje.

## ⚙️ Opcije košnje ✅

Prave postavke kosilice, a svaka prikazuje **na što je vaša kosilica trenutno postavljena**, pa ih možete usporediti
s onima u službenoj aplikaciji.

| Postavka | Što radi |
|---|---|
| **Košnja po kiši** | Hoće li kosilica kositi po kiši. Kad je isključeno i otkrije se kiša, kosilica se vraća na stanicu i dobivate obavijest — a raspored koji se aktivira za vrijeme kiše neće pokrenuti košnju. |
| **Ručna kočnica pri punjenju** | Parkirna kočnica za stanicu: **Uključeno** blokira kotače kosilice dok se puni, pa se ne može otkotrljati ni biti gurnuta s kontakata za punjenje. **Isključeno** ih ostavlja slobodnima. *(Prije v1.48.1 zvalo se „Zaključavanje punjenja”.)* |
| **Putanja povratka na stanicu** | Put kući. **Izravna ruta** vozi ravno natrag preko travnjaka; **Prati perimetar** umjesto toga ide uz rub zone — dulje, ali se drži granice. *(Novo u v1.48.1.)* |
| **Zanemari korov i mladice pri kretanju** | Prekidač službene aplikacije *(v2.12.0)*: uz pametno izbjegavanje prepreka, **Uključeno** omogućuje kosilici da vozi preko korova i mladica dok se kreće s isključenim noževima (do druge zone ili natrag na stanicu) umjesto da ih zaobilazi; **Isključeno** ih zaobilazi. Pohranjeno na kosilici; može se koristiti samo dok je izbjegavanje prepreka postavljeno na Pametno, a za promjenu kosilica mora mirovati. |

Sve četiri pohranjene su **na kosilici**, pa vrijede i za zakazane košnje i za košnje pokrenute iz
službene aplikacije. Kad jednu promijenite, Toolkit je ponovno očita s kosilice i javlja da je
spremljena tek kad je kosilica potvrdi.

> **Ispravljeno u v1.48.1:** svaka od ovih postavki čija je vrijednost „nula” — **Košnja po kiši → Isključeno**,
> **Ručna kočnica pri punjenju** i **Prati perimetar** — gubila se na putu do kosilice, koja je
> zatim zadržavala ono što je već imala. Činilo se da odabir radi, a ništa se nije mijenjalo. Sada se
> ispravno primjenjuju.

Padajući izbornici više ne prikazuju „Odaberi…” — svaki počinje od stvarne postavke vaše kosilice. Dok kosilica
ne javi postavku, kontrola čeka umjesto da prikaže vrijednost koju nije potvrdila.

## 📱 Pristup s telefona i obavijesti 🧰

Besplatna sigurna veza za pristup Toolkitu s bilo kojeg mjesta — **bez stvaranja računa, bez postavljanja
usmjerivača, bez prosljeđivanja portova** — plus **QR kod** za dodavanje na početni zaslon telefona kao
aplikacije.

Adresa je **trajna**: ostaje ista nakon ponovnog pokretanja kosilice ili Toolkita, a
**provjerava se da se stvarno povezuje prije nego što se prikaže QR**, pa nikad ne skenirate mrtvu poveznicu.

👉 **[Udaljeni pristup i vaš telefon](Remote-Access-and-Phone-hr)** — uključujući što to znači za
sigurnost i kako ga isključiti.

**Push obavijesti** nalaze se u istom odjeljku: obavijesti na zaključanom zaslonu bez aplikacije i bez
Home Assistanta, putem vlastitog preglednika telefona, besplatno. Uključite ih s telefona: otvorite Toolkit preko njegove
https veze izvan doma, dodajte ga na početni zaslon (jedan dodir na Androidu; dva dodira na iPhoneu, prikazano na stranici)
i pritisnite **Uključi za ovaj telefon**. Iste poruke i isti popis **Koje obavijesti** kao i kanal
Home Assistant; samo jedan kanal istodobno. Cijela stranica: **[Push obavijesti](Push-Notifications-hr)**.

**Lymowove vlastite obavijesti** *(v2.8.1)*: poruke koje dobiva službena aplikacija (košnja pokrenuta, kiša, kvarovi
punjenja) stižu istim kanalom, jedna po događaju. **Razina obavijesti** prikazana ondje vlastita je postavka službene
aplikacije za svaku kosilicu; Toolkit je drži na **Sve** i zaključana je, jer se Toolkit također budi
i djeluje na te poruke. Što stiže na vaš telefon i dalje se bira u **Koje obavijesti**.

**Ostani stalno povezan** *(v2.8.1, pod Povezivost)*: prekidač, zadano isključen. Kad je kosilica
zaustavljena minutu i nema se što bilježiti, Toolkit se odspaja od Lymow oblaka kao što to radi službena aplikacija
kad je zatvorena, i ponovno se povezuje čim Lymow javi da je kosilica pokrenula, nastavila ili se zaustavila zbog
pogreške, kad otvorite stranicu, pošaljete naredbu, prije rasporeda Toolkita i za kameru. Uključeno = stalno povezan
24 sata dnevno, kao prije. Pogledajte **[Napredni podaci](Advanced-Data-Tab-hr)** → Promet prema oblaku.

**Prioritet mreže** *(v2.8.6, pod Povezivost)*: vlastita postavka kosilice, ista kao u službenoj aplikaciji pod
Settings → Network → Network Priority, za svaku kosilicu. **Prednost WiFi**: kosilica koristi WiFi kad je dostupan
i sama prelazi na 4G ako WiFi padne. **Prednost 4G**: uvijek koristi mobilne podatke kad je 4G dostupan —
mogu se naplatiti troškovi mobilnih podataka. Toolkit pita prije prebacivanja i javlja kad je kosilica to potvrdila.


## 🌱 Pragovi svježine 🧰

Koliko dana prije nego što zona postane narančasta i koliko prije nego što postane crvena. Obrađeno u
**[Kalendar i raspoređivanje](Calendar-and-Scheduling-hr)**.

## 🛰 RTK preciznost i ograničenja veze 🧰

Koliko precizan GPS fiks mora biti prije nego što Toolkit pauzira kosilicu i što čini prekinuta radijska
veza — oboje se može postaviti **po zoni ili kanalu**, ne samo globalno, uz udaljenost „Preskoči blizu stanice”
za svaku. Te se kontrole nalaze u postavkama karte **Toplinska karta preciznosti (🛰)** i **Toplinska karta veze (📡)**,
gdje možete vidjeti i odabrati zone.

👉 **[RTK toplinske karte i toplinske karte veze](RTK-and-Link-Heat-Maps-hr)**

## 🔑 Lozinka nadzorne ploče — nije u Postavkama

Lozinka koja štiti samu web-stranicu — odvojena od vašeg Lymow računa. Ona sprječava
bilo koga drugog na vašoj mreži (ili na internetu, ako ste uključili udaljenu vezu) da
upravlja vašom kosilicom. Odaberite jaku lozinku.

U Postavkama nema kontrole za lozinku. Postavljate je na prvom zaslonu Toolkita (**Stvorite lozinku
aplikacije**, najmanje 4 znaka). Da biste je promijenili, upotrijebite **Zaboravili ste lozinku?** na zaslonu za otključavanje: to briše
lozinku kako biste mogli postaviti novu, a radi sigurnosti također odjavljuje Toolkit s vašeg Lymow računa,
pa se nakon toga ponovno prijavljujete u Lymow — dok to ne učinite, zakazane košnje i sigurnosne zaštite su zaustavljene. Vaše
karte, sigurnosne kopije i postavke ostaju sačuvane. Pogledajte **[Prvo pokretanje i prijava](First-Run-and-Sign-In-hr)**.

Druga brava za isti zaslon, **Dvofaktorska autentifikacija**, nalazi se u odjeljku **Sigurnost** —
pogledajte **[Dvofaktorska autentifikacija](Two-Factor-Authentication-hr)**.

## 🔔 Ažuriranja — vlastita kartica

Ažuriranja nisu odjeljak Postavki: od **v2.7.1** to je zasebna kartica **Ažuriranja**, nakon Postavki. Ondje su provjera
ažuriranja, automatske instalacije, vrijeme instalacije i **Verzija za vraćanje** — pogledajte **[Ažuriranje](Updating-hr)**.

## Ne možete pronaći postavku?

Neke se stvari nalaze ondje gdje ih koristite, a ne u Postavkama:

| Tražite | Nalazi se ovdje |
|---|---|
| Visina košnje, brzina, uzorak, kut, razmak, redoslijed košnje | **Postavke košnje** na karti — **[Objašnjenje postavki košnje](Cutting-Settings-Explained-hr)** |
| Brzina noževa po zoni, RTK ograničenja po zoni | Postavke slojeva karte — **[RTK toplinske karte](RTK-and-Link-Heat-Maps-hr)** |
| Boja oznake pokošenog i brisanje | Red slojeva na karti — **[Pregled](Overview-Tab-hr)** |
| Izbor WiFi/4G za kameru | **[Kartica Daljinski](Remote-Tab-hr)** |
| Razine signala kamere — razina ponovnog povezivanja, minimalni 4G, kad Auto napušta WiFi i vraća se | Odjeljak **Kamera** iznad |
| Rasporedi | **[Kalendar](Calendar-and-Scheduling-hr)** |
