🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt) · [🇨🇳 简体中文](Overview-Tab-zh) · [🇵🇱 Polski](Overview-Tab-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Overview-Tab-sl) · [🇳🇴 Norsk bokmål](Overview-Tab-nb) · [🇲🇾 Bahasa Melayu](Overview-Tab-ms) · [🇮🇳 தமிழ்](Overview-Tab-ta)

# 📊 Kartica Pregled

Vaš glavni zaslon: stanje uživo, karta i kontrole koje doista pokreću kosilicu.

> **Dvije oznake koje se koriste u cijelom ovom wikiju**
> ✅ **Ima i u službenoj aplikaciji** — mijenja stvarnu postavku na kosilici ili vašem računu, pa
> je vidi i službena aplikacija Lymow.
> 🧰 **Samo u Toolkitu** — službena aplikacija to ne može. I dalje djeluje na vašu stvarnu kosilicu, ali
> samo dok Toolkit radi.

## Rasporedite stranicu 🧩 🧰 *(v2.9)*

**🔒 Izgled**, na desnom kraju retka kartica, otključava Pregled (a na vlastitoj kartici i Daljinski) kako biste ga mogli
rasporediti. Svako učitavanje stranice počinje zaključano, pa se ništa ne pomakne slučajno, a napuštanjem stranice ona se ponovno zaključava.

- Povucite odjeljak za njegovu ručicu **⠿**. Oznaka pokazuje gdje će završiti:
  - **plava crta preko retka** — *Novi redak*: ondje dobiva vlastiti redak;
  - **narančasta crta na odjeljku** — *Isti stupac*: slaže se u stupac tog odjeljka, iznad ili ispod njega;
  - **narančasti obrub** s crtom na jednoj strani — *Pokraj*: novi stupac uz njega, s te strane (do tri
    stupca u retku).
- Povucite **rub između dvaju stupaca** da biste postavili njihove širine, a **donji rub** odjeljka da biste postavili njegovu visinu
  (dvostruki klik na taj rub poništava promjenu).
- **Stavke trake stanja** *(v2.9.2)*: dok je otključano, traka stanja karte prikazuje svaku stavku kao oznaku — dodirnite je da biste je
  prikazali (✓) ili sakrili (+): GPS / RTK, Baterija, WiFi, 4G, Status, Napredak košnje, Položaj, Zadnja završena košnja. Daljinski
  zadržava vlastiti izbor za svoje prikaze kamere; telefon i računalo svaki zadržavaju svoj.
- Izgled se sprema u Toolkitu, pa svaki preglednik prikazuje istu stranicu. Telefon prikazuje jedan stupac, istim
  redoslijedom; okrenut položeno koristi svoju širinu.
- **Vrati izgled** (prikazuje se dok je otključano) vraća stranicu u izvorno stanje.

**Na telefonu** *(v2.9.2)*, uspravno ili položeno, zaglavlje i kartice nalaze se u izborniku **☰** u gornjem desnom
kutu — odabir kosilice i njezina veza, kartice, 🔒 Izgled, gumbi za pomoć i račun te veza za ovu mrežu
— pa stranica počinje od vrha.

## Traka stanja 🧰

Kompaktna traka na vrhu, koja se prikazuje i preko kamere na cijelom zaslonu i preko karte:

- **Oznaka RTK preciznosti** — zelena = Fiksno (preciznost na razini centimetra), narančasta = Plutajuće (približno),
  crvena = Bez fiksa — s brojem uživo, npr. ±0,02 m. Boja je procjena Toolkita iz dvaju
  očitanja: oznake pozicioniranja kosilice i svježeg vlastitog stanja RTK prijemnika; kada se
  ne slažu, opis pri prelasku mišem nad oznakom kaže koje je odlučilo.
- Pokazivač i postotak **Baterije**.
- Riječ **Status** — Košnja, Pauzirano, Povratak na stanicu, Punjenje, Pogreška i tako dalje.
- Ikone **WiFi** i **4G** — koju vezu kosilica stvarno koristi.

- **Napredak u %** trenutne košnje.
- **📡 brzina veze** — bitovi u sekundi uživo na RTK radijskoj vezi.

## Nadzorna ploča 🧰

Pločice **iznad karte** prikazuju iste stvari u cijelosti: **Baterija**, **Status**, **GPS / RTK**,
**WiFi / 4G** (najprije redak WiFi, ispod njega 4G), **Položaj**, **Napredak košnje** i **Zadnja završena
košnja**. Uz naslov Nadzorne ploče nalaze se tri gumba: okrugli 💡 **svjetlo** — isti kao na
kameri (upaljen = uključeno, taman = isključeno, isprekidan = kosilica još nije javila stanje svjetla); dodirnite ga da biste
prebacili svjetlo, a na **[kartici Daljinski](Remote-Tab-hr)** pogledajte kako Toolkit to potvrđuje s kosilicom — zatim
📷 **kamera**, koja otvara skočni prozor kamere uživo upravo ove kosilice (i u Načinu flote: samo ove kosilice, nikad
mrežu), te 🎯 **centriranje**, koje pomiče kartu na ovu kosilicu. U Načinu flote svaki redak ima vlastita tri gumba.

- **▾ / ▸ proširuje ili sažima** nadzornu ploču. Proširena prikazuje svaku pločicu; sažeta prikazuje samo
  pločice koje ste zadržali, kao jednu kompaktnu traku s brojem — ili samo redak s naslovom kada nijedna nije zadržana.
- **Dodirnite pločicu da biste je zadržali.** Dok je ploča proširena, dodir zadržava pločicu za sažeti prikaz i daje joj
  zeleni obrub; ponovni dodir je uklanja. Nema potvrdnih okvira. Baterija, Status i GPS / RTK zadržani su
  na početku; uklonite li ih sve, ništa se ne vraća samo od sebe.
- **Što se pamti i gdje.** Otvoreno ili zatvoreno izbor je prikaza, pa se čuva na ovom uređaju —
  otvoreno na računalu, sažeto na telefonu dok ne odlučite drukčije. Zadržane pločice spremaju se za
  tu kosilicu na poslužitelju, pa svaki preglednik i telefon prikazuju istu traku.
- **U Načinu flote** nadzorna ploča je stablo: jedan redak po kosilici, svaki s vlastitim ▾ / ▸, bojom
  obruba, 💡 svjetlom i pločicama. Gumb Nadzorna ploča sažima cijelo stablo u jedan redak (koliko
  kosilica); gumb retka sažima tu kosilicu na njezine zadržane pločice.
- **Pločice ispunjavaju širinu** *(v2.9)*, a pločica koja ima više reći dobiva više mjesta.
- **Minimalno** *(v2.9)*, prekidač u zaglavlju nadzorne ploče, prikazuje samo naslov i vrijednost svake pločice, u jednom retku gdje
  stanu; pojedinosti pločice nalaze se u njezinu opisu. Telefoni počinju u načinu Minimalno, a telefon i računalo svaki zadržavaju vlastiti izbor.

Ako veza s oblakom Lymow ne radi kako treba, zaglavlje to iskreno kaže —
„ponovno povezivanje…“ ili „druga aplikacija koristi ovaj račun“ kada je nešto drugo preuzelo
jedinu vezu koju vaš račun smije imati (pogledajte **[Rješavanje problema](Troubleshooting-hr)**).

## Karta 🧰

Vaše stvarne RTK zone, iscrtane preko satelitskih snimaka ili ulične karte.

- **Satelit** i **Ulična karta** uključuju se neovisno. Isključite **oboje** da biste sakrili
  pozadinu u potpunosti i prikazali samo svoje zone — potpuno izvan mreže i mnogo preglednije na sporoj
  vezi. Isti izbor vrijedi i za mini kartu u prikazima kamere.
- **🔓 Otključaj snimke** / **🔒 Zaključaj snimke** — satelitske fotografije obično su pomaknute nekoliko stopa (oko metar). Otključajte,
  **povucite fotografiju** dok se ne poklopi s vašim stvarnim zonama, zatim je ponovno zaključajte. **Vaše se zone
  nikad ne pomiču — pomiče se samo pozadinska slika**. Poravnanje je **jedna postavka po lokaciji i
  pružatelju snimaka**: svaka kosilica u tom dvorištu, svaki preglednik, mini karte kamere i veza za telefon koriste
  isto (kosilica koja nije dodijeljena lokaciji dijeli jedno poravnanje za cijeli račun). S
  **dvije ili više RTK baza** svaka baza dobiva vlastito poravnanje *(v2.8.0)* — pogledajte
  **[Više RTK baza](RTK-and-Link-Heat-Maps-hr)**; oznaka uz lokot tada kaže za koju je bazu
  poravnanje.
- Kosilica, stanica i RTK baza iscrtani su u **stvarnoj veličini** (kosilica je široka 22 inča (56 cm))
  i ostaju ispravne veličine dok zumirate. Kosilica glatko klizi između GPS ažuriranja
  umjesto da skače.
- **📷 Ikona kamere** (gore desno) otvara prikaz uživo bez napuštanja karte. Kamera više nije
  samo za gledanje: **Pokreni košnju / Pauziraj / Nastavi**, **Na stanicu** (koji pri kvaru postaje **⚠ Poništi kvar**) i
  **Otkaži zadatak** nalaze se izravno na slici, pa možete djelovati na ono što vidite — poništiti kvar, poslati na stanicu,
  otkazati — bez zatvaranja kamere. Natpis vam javlja ako se kosilica zaustavila zbog kvara. Prekidač
  **Ostavi kameru uključenom** (u skočnom prozoru i na njegovu cijelom zaslonu) održava prikaz uživo kada
  kliknete u drugi prozor ili ga smanjite, umjesto da se zaustavi radi uštede podataka — utječe samo na ovu
  kameru, nikad na daljinsko upravljanje, a na 4G nastavlja trošiti mobilne podatke dok je prozor skriven.
- **🎯 Centriraj na kosilicu** (odmah ispod ikone kamere) pomiče kartu na kosilicu i zumira
  na nju — za trenutke kada ste se odmaknuli gledajući cijelo imanje ili ste zumirali u zonu
  i ne možete pronaći stroj. U Načinu flote, s više kosilica na jednoj karti, otvara izbornik
  u kojem birate na koju kosilicu centrirati; kosilica koja još nije javila položaj uživo prikazuje se,
  ali zasivljeno. Pomiče samo kartu: kosilica se ne dira, a vaši slojevi i
  poravnanje snimaka ostaju kakvi su bili. Zumira samo **prema unutra**, pa dodir kada ste već
  blizu ponovno centrira bez naglog odmicanja, a nakon toga ne nastavlja pratiti kosilicu.

### Postavke karte se sklapaju

Svaka kontrola karte nalazi se u jednom spremniku **Postavke karte** iznad karte — pozadina i
snimke (Satelit, Ulična karta, pružatelj, zaključavanje snimaka, dodatne karte, ponovno učitavanje) i slojevi
(Pokošeno, Toplinska karta preciznosti, Toplinska karta veze, Svježina, Ucrtaj pri pogrešci). Sklapa se na redak s naslovom pomoću ▸
uz njegov naziv. Sklapanje skriva kontrole, ne i iscrtano: sloj koji ste uključili ostaje na
karti. *(v2.9.2)* Otvoreno ili zatvoreno sprema se za sve telefone ili za sva računala, pa svi vaši telefoni prikazuju isto; na
telefonu je na početku zatvoreno. Na cijelom zaslonu karta ispunjava zaslon, a ti se prekidači nalaze ispod trake stanja.

### Slojevi karte

### Odabir kosilice

Padajući izbornik na vrhu bira kojom kosilicom Toolkit upravlja — svaka ga kartica slijedi.
Riječ iza naziva označava dostupnost te kosilice. Od **v1.48.2** ponovno se provjerava dok koristite
Toolkit, a dok ste povezani dolazi iz podataka koji stvarno stižu s te kosilice; prije
toga čitala se jednom pri pokretanju i nikad više, pa je kosilica koja je u tom trenutku spavala mogla
pokazivati **(izvan mreže)** sve dok je Toolkit radio, iako su njezini podaci uživo bili na zaslonu. Ako se stanje
ne može potvrditi, prikazuje se samo naziv umjesto riječi iza koje se ne može stati.

Redak prekidača određuje što se iscrtava preko karte. Svaki pamti jeste li ga ostavili uključenim.

| Sloj | Što prikazuje |
|---|---|
| **Pokošeno** | Stvarno pokošenu površinu, kako je javlja sama kosilica — uključujući propuštene dijelove |
| **🛰 Toplinska karta preciznosti** | Koliko je dobar GPS/RTK fiks na cijelom vašem imanju |
| **📡 Toplinska karta veze** | Koliko je zdrava radijska veza RTK baza ↔ kosilica na svakom mjestu |
| **Svježina** | Svaka zona obojena prema tome koliko je prošlo od njezine zadnje potpune košnje |
| **📍 Ucrtaj pri pogrešci** | Postavlja oznaku na mjesto gdje je kosilica dobila kod kvara koji ste odabrali — u cijeloj floti |

**Toplinska karta preciznosti** i **Toplinska karta veze** imaju vlastitu stranicu:
**[RTK i toplinske karte veze](RTK-and-Link-Heat-Maps-hr)**. **Svježina** je opisana u
**[Kalendar i raspoređivanje](Calendar-and-Scheduling-hr)**.

### Sloj Pokošeno u pojedinostima

Ovo je sloj koji vam pokazuje **propuštene trake i preklapanja**.

- Iscrtava **tlo za koje kosilica javlja da ga je pokosila** — ne nagađanje, niti tanak trag
  uzorkovanih točaka. Koristi vlastiti izvještaj kosilice o pokošenoj površini, isto što iscrtava aplikacija
  Lymow, a to uključuje i **nepokošene dijelove ostavljene unutar zone**, koji se vide kroz sloj
  pa točno vidite što je propušteno.
- **Prati košnju dok još traje**, pa možete gledati kako se travnjak popunjava umjesto da
  čekate kraj košnje.
- Samo ondje gdje kosilica stvarno kosi (unutar vaših zona), **plavo** ondje gdje prolazi kroz
  kanal, a **nikad** unutar zabranjenih područja ili preko otvorenog terena.
- **Iscrtano prikazuje samo ono za što je vaša kosilica javila da je pokosila.** Do v1.48.1 zona se ispunjavala
  u cijelosti čim je kosilica javila da ju je završila — što je prekrivalo tlo do kojeg kosilica nikad nije stigla:
  oko prepreka, trake koje je preskočila, kutove u koje nije mogla ući. Od **v1.48.2** tog
  ispunjavanja cijele zone više nema, pa završena zona može pokazivati stvarne praznine. To je namjerno: praznina na
  karti je praznina na travnjaku. Vrijedi jednako za obične i za poprečne košnje.
- Prikazuje **trenutnu sesiju košnje** i preživljava pauze i punjenja usred košnje.
- **Od v1.47 nova košnja briše iscrtano samo za zone koje će ta košnja stvarno kositi** —
  bilo da je pokrenuta iz Toolkita, službene aplikacije ili rasporeda. Pokosite prednji dio, a stražnji
  ostaje točno onakav kakvim ste ga ostavili. Prije v1.47 svaka je košnja brisala cijelu kartu za tu kosilicu.
- **Poprečni prolaz poprečne košnje iscrtava se vlastitom bojom** (zadano narančastom), preko
  prvog prolaza, pa se traka do koje još nije stigao i dalje vidi kao pokošena ispod i ističe se.
  Boja i njezina prozirnost postavljaju se uz potvrdni okvir **Poprečna košnja** — pogledajte
  [Postavke košnje](Cutting-Settings-Explained-hr). Obje boje ostaju na karti nakon košnje,
  uključujući nakon otkazivanja i povratka na stanicu.
- **Uzorak boje** uz prekidač je kvadratić uživo koji pokazuje odabranu boju iscrtavanja;
  kliknite ga da biste je promijenili. Vaš se izbor sprema za sve preglednike.
- **Gumb 🗑️** ručno briše iscrtano. To je brisanje **trajno** — neće se
  kasnije ponovno pojaviti i preživljava ponovna pokretanja — dok ponovno ne pokosite.
- Isključivanje prekidača **samo skriva** iscrtano. Bilježenje se nastavlja u pozadini.
- Čuva se **po kosilici** i preživljava pomicanje, zumiranje, ponovna povezivanja, ponovna pokretanja aplikacije i promjenu
  kosilice.

**Košnje pokrenute iz službene aplikacije Lymow.** Kada je košnja pokrenuta iz službene aplikacije — ili
rasporedom postavljenim u njoj — kosilica Toolkitu nikad ne javlja koje će zone ta košnja obuhvatiti; javlja
zone tek kada ih završi. Košnje pokrenute iz Toolkita nisu pogođene. U praksi: ako se košnja pokrenuta iz aplikacije
otkaže na pola puta, Toolkit ne može znati kojoj zoni pripada to djelomično iscrtano, pa se ono briše
kada počne sljedeća košnja umjesto da se zadrži. Zone koje se završe u svakom se slučaju ispravno bilježe.

### Ucrtaj pri pogrešci u pojedinostima 🧰

Prekidač **📍 Ucrtaj pri pogrešci** postavlja obojenu **oznaku na karti, koju možete dodirnuti, na točno mjesto gdje je kosilica
dobila kvar** — pa možete otići ravno do problematičnog mjesta na travnjaku umjesto da nagađate gdje se
pogreška dogodila.

- Otvorite njegov **⚙️** i odaberite **kodove pogrešaka ili upozorenja** koji vas zanimaju (na primjer *E#44 — Branik
  zaglavljen*). Popis je isti katalog kvarova koji javlja kosilica, pa se nikad ne razilazi. Pritisnite **＋** da biste dodali
  kod, **✕** da biste ga uklonili, zatim **Spremi**.
- Kodovi i boja oznake su **globalni — vrijede za svaku kosilicu**. To je Način flote: kvarovi svake
  kosilice pojavljuju se na jednoj zajedničkoj karti, **uživo**, a svaka je oznaka **označena kosilicom** koja
  ju je izazvala (prijeđite mišem nad oznakom ili je dodirnite da vidite koja) pa preklopljene oznake nikad nisu dvosmislene.
- Svaki se kvar ucrtava **ondje gdje je kosilica bila** kada se dogodio — na istom položaju kao njezina ikona na karti *(v2.9)*. Kada
  taj trenutak nije imao položaj, oznaka koristi **zadnji poznati položaj** kosilice i označena je kao **približno**
  (isprekidani obrub i `~` na natpisu). Nikad ne izmišlja položaj.
- **Ucrtava se svaka pojava** *(v2.9)*. Isti kod na istom mjestu pridružuje se jednoj oznaci (**E16 ×3**, svako vrijeme u njezinu
  skočnom prozoru); drugo mjesto dobiva vlastitu oznaku.
- Kvarovi se ucrtavaju od trenutka kada **uključite sloj**; stariji kvarovi ne ucrtavaju se naknadno. Oznake
  **ostaju nakon ponovnog učitavanja i ponovnog pokretanja**, i za kosilice koje nisu povezane.
- U Načinu flote s dvije ili više RTK baza oznake se pomiču sa zonama svoje kosilice. Karta bez GPS položaja kaže zašto
  ne može ucrtavati, a izvor kvarova koji ne uspije to i javlja.
- Jedna **boja oznake** za sve kvarove, postavlja se u ⚙️ kao i ostale boje karte i sprema za sve
  preglednike. Dodirnite oznaku za kosilicu, kod, vrijeme i točan položaj.

### Karta pamti gdje ste je ostavili *(v1.47)*

Vaše pomicanje i zum čuvaju se **po kosilici**, pa vas otvaranje Toolkita vraća ondje gdje ste bili
umjesto da skoči na prikaz cijelog dvorišta. **Gumb 🔄️**, odmah ispod gumba za cijeli
zaslon, ponovno vraća prikaz na cijelo dvorište.

### Pregled kuta košnje ✔️

Kada odaberete više zona odjednom, pregledi kuta košnje i poprečne košnje iscrtavaju **vlastiti kut
svake zone** umjesto da nametnu jedan zajednički kut svima — pa je šahovski pregled
više zona doista točan.

### Odabir zona za košnju ✅

Dodirnite zone na karti da biste ih odabrali.

- **Bez umjetnih ograničenja.** Toolkit vam omogućuje odabrati i pokositi **bilo koju** zonu — uključujući zone
  na više od jedne karte i zone koje ste upravo spojili u službenoj aplikaciji a još nemaju
  naziv. Ne zasivljuje i ne blokira zone kao „nedostupne“. Zona se može kositi kad god
  ju je **kosilica** omogućila, što je isto pravilo kakvo koristi službena aplikacija. Ako kosilica
  doista ne može nekamo stići, *ona* javlja „Zona nije dostupna“ — ta odluka pripada
  firmveru Lymow, ne Toolkitu.
- **Preimenujte zonu — bez potrebe za Bluetoothom.** Odaberite jednu zonu i pritisnite **Preimenuj zonu**. Novi naziv
  ide do kosilice preko oblaka (istim kanalom koji koristi službena aplikacija), a Toolkit
  **ponovno očitava kartu** kako bi potvrdio da je primijenjen prije nego što kaže da je gotovo. Korisno za imenovanje tek
  spojene zone. Novi se naziv prikazuje i u službenoj aplikaciji.

Više: **[Karte, zone i sigurnosne kopije](Maps-Zones-and-Backups-hr)**.

## Plutajuća traka kontrola 🧰 — ovo pokreće stvarnu kosilicu

Tri velika gumba pričvršćena na dno zaslona, pa ostaju na mjestu dok se pomičete:

- **Pokreni košnju / Pauziraj / Nastavi** — jedan gumb koji prati stanje kosilice. Ako je košnja **prekinuta
  na pola puta** — otišla je na punjenje ili ju je vlastiti povratak pri pogrešci odveo kući — na njemu piše
  **Nastavi**, a ne Pokreni košnju, jer zadatak nije dovršen. (Pokreni košnju bi ondje započela
  potpuno novu košnju i odbacila ostatak košnje.) Dok se kosilica **vozi prema stanici**
  jedini je izbor **Pauziraj**.
- **🏠 Na stanicu** — šalje je kući, nudeći *Na stanicu — napuni i nastavi* ili *Na stanicu i otkaži — idi kući, napusti zadatak*. Automatski
  postaje **⚠ Poništi kvar** kada kosilica ima pogrešku, pa je možete poništiti
  s istog mjesta.
- **Otkaži zadatak** — zaustavlja košnju ondje gdje jest, bez povratka na stanicu. Ostaje dostupan za
  nedovršenu košnju koja čeka na stanici, pa je možete odbaciti umjesto da je nastavite.

Nedovršena košnja prikazuje se i kao **Košnja na čekanju** s time koliko je odmakla, umjesto rezultata
prethodne košnje.

**Upozorenja na ovoj stranici služe samo za pogreške** — pogreške i upozorenja s kosilice te pokušaje
Toolkita da ih poništi i nastavi. Rutinski događaji (košnja pokrenuta, na stanici, postavke zapisane) idu
u **[Zapisnik događaja](Advanced-Data-Tab-hr)** bez prekidanja.

Svaka važna radnja (Pokreni, Otkaži, Na stanicu) najprije traži kratku potvrdu, a
potvrde se pojavljuju u **sredini zaslona** pa se ne mogu sakriti iza ničega.

## Postavke kosilice — uz kartu ✂️

Četiri postavke s kojima se kosi svaka košnja nalaze se u vlastitom stupcu **desno od karte** na
širokom zaslonu (ispod nje na telefonu): **Visina košnje**, **Brzina noževa** (Eko / Standardno / Snažno / Turbo
kao četiri gumba), **Brzina košnje** i **Razmak putanja**. **Spremi** pita **Odabrane zone** ili **Sve zone**
kada su zone odabrane; kada ništa nije odabrano, sprema u sve zone *(v2.10.3)*. Ponovno očitava vrijednosti s
kosilice prije nego što kaže da su primijenjene. Dok je prikazan prikaz **Tablica** u Postavkama košnje *(v2.14.5)*, ovaj stupac
je skriven — njegove četiri postavke prvi su stupci tablice — a karta i tablica zauzimaju punu širinu; tijekom
košnje ostaje samo **Samo ova košnja**. Vraća se kada prijeđete na Obrazac ili zatvorite ploču.

### Samo ova košnja *(v2.13.1)* ✅

Dok košnja traje, na vrhu Postavki kosilice nalazi se ploča **Samo ova košnja**: **Visina košnje**, **Brzina noževa**
i **Brzina košnje** za košnju koja je u tijeku — za svaku zonu u njoj — bez diranja vaših spremljenih postavki zona. To su
postavke „zadatka u tijeku“ iz službene aplikacije. Pritisnite **Primijeni na ovu košnju**: ako kosilica kosi, Toolkit
**je pauzira, unosi promjenu i nastavlja**; ako je već pauzirana, promjena se primjenjuje i ona **ostaje pauzirana** dok
je ne nastavite kada budete spremni. Ploča kaže je li kosilica **prihvatila ili odbila** promjenu — odlučuje kosilica,
Toolkit nikad ne kaže samo „poslano“. Kosilica zaustavljena zbog kvara mora se najprije poništiti.

## Postavke košnje ✂️

Okvir **Košnja i raspoređivanje** — ispod karte na širokom zaslonu, nakon Postavki kosilice na telefonu —
sadrži gumb **Parametri košnje**, **Zakaži košnju**, **Višestruki prolaz (nadoknada)** i **Prilagodi pomak kuta
košnje**. Parametri košnje otvaraju sve ostalo o tome *kako* kosi, u četiri skupine koje se otvaraju
ili zatvaraju pomoću ▸ uz njihove nazive — **Uzorak košnje** (uzorak, kut,
redoslijed košnje, pregled traka uživo), **Prepreke**, **Perimetar** (krugovi uz rub i smjer) i
**Postavke kanala**. Svaka skupina pamti jeste li je ostavili otvorenom, na ovom uređaju. Jedan
gumb **Spremi** zadržava ono što ste promijenili, a kosilica to koristi od vaše sljedeće košnje.

**Obrazac ili Tablica** *(v2.13)*: prekidač na vrhu Postavki košnje. **Obrazac** je gore opisana ploča.
**Tablica** prikazuje svaku zonu kao redak i svaku postavku košnje kao stupac, s retkom **Sve zone** na vrhu, pa
možete usporediti zone i promijeniti više njih odjednom — pritisnite Spremi i svaka promijenjena ćelija ide u svoju zonu, a promjena u
retku Sve zone u svaku zonu. Vlastita vrijednost zone označena je zeleno, nespremljena ćelija narančasto (broj uz
prekidač kaže koliko ih je), a kut poprečne košnje prikazuje se samo u retku sa Šahovnicom. Dodirnite naziv stupca (na telefonu
naziv postavke) da biste **razvrstali** zone prema njemu, a ponovno dodirnite za obrnuti redoslijed *(v2.14.5)*; ili povucite zonu za njezinu ručicu **⇅** da biste
je stavili gdje želite. Redoslijed se pamti za svaki preglednik i telefon i ne mijenja redoslijed kojim kosilica
kosi. Prijeđite mišem nad nazivom zone ili ga dodirnite da biste vidjeli **njezine linije košnje** pod kutom koji tablica prikazuje; dok mijenjate njezin Kut
traka, Uzorak ili Kut poprečne košnje, slika stoji uz okvir i prati ono što upisujete — na telefonu iznad
tipkovnice *(v2.14.5)*. Na telefonu se mreža okreće bočno s prikvačenim nazivima postavki; u Načinu flote svaka
kosilica dobiva vlastitu tablicu. Izbor se pamti.

Postoji jedno pravilo koje odlučuje sprema li se postavka u određene zone ili u sve, i
vrijedi ga razumjeti prije nego što bilo što promijenite:

👉 **[Objašnjenje postavki košnje](Cutting-Settings-Explained-hr)**

## Košnja u višestrukom prolazu (nadoknada) ⧉ 🧰

Za visoku ili zaraslu travu: pokosite odabrane zone **nekoliko puta u jednom pokretanju**, svaki prolaz na
**vlastitoj visini košnje**, pa travu spuštate postupno umjesto da je skalpirate.

- Uključite **⧉ Višestruki prolaz (nadoknada)** ispod kontrola karte.
- Povucite **Broj prolaza** (1–9) — pojavljuje se toliko traka visine košnje, po jedna za svaki prolaz.
- Po želji označite **Svaki prolaz pod drugim kutom** za čišći unakrsni završni izgled.
- **Perimetar (rub)** određuje kada se kosi rub: **Svaki prolaz (preporučeno)** (zadano),
  **Samo prvi prolaz** ili **Samo zadnji prolaz**.
- Svaki prolaz može imati i vlastiti **razmak putanja**, **brzinu košnje**, **brzinu noževa** i
  **uzorak** — ne samo visinu. Svaki se prolaz postavlja na kosilici i potvrđuje prije nego što počne
  kositi, a ako se prolaz ne može postaviti, pokretanje se **zaustavlja i kaže vam koja postavka nije uspjela**
  umjesto da ga pokosi s postavkama prethodnog prolaza.
- Pritisnite **Pokreni košnju**. Radi **na vašem računalu** — možete zatvoriti stranicu. Kartica
  napretka prikazuje **Prolaz X/N** i ukupni postotak.
- **Ne vozi se kući između prolaza.** Kosilica se obično vraća na stanicu čim košnja
  završi; između prolaza taj put ništa ne kosi, pa Toolkit započinje sljedeći prolaz s mjesta gdje
  kosilica stoji. Ako je baterija doista slaba, smije otići na punjenje kao i obično.
- Vaša spremljena visina i kut košnje **automatski se vraćaju** kada pokretanje završi ili se
  otkaže.
- **Sati Ne ometaj** *(v2.13)*: ako počnu usred pokretanja, vlastiti zadatak kosilice ostaje netaknut (kosilica se parkira
  za to vrijeme), sljedeći prolaz čeka dok ne završe, a ako kosilica nekoliko minuta nakon njihova završetka nije sama nastavila,
  Toolkit je šalje natrag da završi. Zapisnik događaja kaže kada su sati počeli.

## Koristi više karata 🧩 🧰

Položite zone druge spremljene karte preko trenutne, dodirnite zone na **obje** karte
redoslijedom koji želite i pokosite ih sve u jednom pokretanju. Obje karte moraju koristiti istu stanicu i RTK bazu kako bi
se poklopile. Službena aplikacija uopće ne može kositi preko više karata.
Pogledajte **[Karte, zone i sigurnosne kopije](Maps-Zones-and-Backups-hr)**.

## Sigurnost s više kosilica 🔒 🧰

Ako imate više od jedne kosilice, karta svake kosilice drži se odvojeno. Pri promjeni kosilice prikazuje se
**„Učitavanje trenutne karte ove kosilice…“** dok ne stigne vlastita karta uživo te kosilice, pa se
naredba nikad ne može poslati prema karti druge kosilice — što bi moglo uzrokovati da robot izgubi
svoj položaj.

## Dovršetak, povijest i obavijesti 🧰

- **Točan dovršetak.** Kada košnja završi, Toolkit čita **vlastiti izvještaj kosilice o završetku
  zadatka** — pa dobivate točan postotak dovršenosti i je li **Dovršeno** ili
  **Otkazano**, a ne procjenu. Svaka završena košnja (postotak, površina, trajanje) sprema se u
  vašu povijest.
- **Obavijesti** u trenutku kada kosilica počne kositi, pauzira, nastavi, krene natrag prema
  stanici ili počne puniti — uz vlastita upozorenja kosilice, poput otkrivene kiše → povratak na
  stanicu, problema s punjenjem i dostupnog novog firmvera.

## Dijagnostika uživo 🧰

Ispod karte: **stanje motora i noževa** (pregrijavanje, zaglavljivanje/otpor, prevelika struja, zaglavljenost,
podizanje/nagib) jednostavnim jezikom, uz očitanja **RTK/GPS** i **mreže/mobilne veze**. Potpuni skup
nalazi se u **[Naprednim podacima](Advanced-Data-Tab-hr)**.
