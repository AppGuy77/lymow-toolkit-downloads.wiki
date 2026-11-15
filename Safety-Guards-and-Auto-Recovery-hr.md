🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt) · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · [🇵🇱 Polski](Safety-Guards-and-Auto-Recovery-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Safety-Guards-and-Auto-Recovery-sl) · [🇳🇴 Norsk bokmål](Safety-Guards-and-Auto-Recovery-nb) · [🇲🇾 Bahasa Melayu](Safety-Guards-and-Auto-Recovery-ms) · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Sigurnosne zaštite i automatski oporavak

🧰 **Samo u Toolkitu.** Ovo radi u pozadini, prati i **status** kosilice i njezine
**kodove pogrešaka i upozorenja** te automatski intervenira — pauzira košnju kad se uvjeti
pogoršaju, a poništava kvarove i nastavlja kad je riječ o uobičajenim lažnim uzbunama.

Sve se podešava u **[Postavke](Settings-Tab-hr)**. Svaka opcija ima **?** pomoć pri prelasku mišem koja je objašnjava
jednostavnim riječima, a svaki se dio može neovisno uključiti ili isključiti. S više kosilica,
**Iste postavke za sve kosilice** na vrhu odjeljka Upozorenja i pogreške *(v2.8.1)* daje svim kosilicama jedan skup
ovih postavki; kad je isključeno, kosilice koje mijenjate birate s popisa, a svako spremanje ih imenuje.

> ### ⚠️ Pročitajte ovo prije nego što se na bilo što od toga oslonite
> - **Radi samo dok Toolkit radi.** Zato je važna stalno uključena pozadinska
>   usluga. Toolkit isključen = nema zaštita.
> - **Nije zamjena za nadzor.** Ništa ovdje ne čini kosilicu sigurnom da je ostavite
>   u blizini ljudi, kućnih ljubimaca ili ruku. Pogledajte **[Sigurnost i odricanje od odgovornosti](Safety-and-Disclaimer-hr)**.
> - **Vlastiti firmver kosilice i dalje ima posljednju riječ.** Odbit će se kretati dok stvarna
>   opasnost — poput podizanja ili naginjanja — traje, bez obzira na to što Toolkit traži. Upravo
>   tako i treba biti.

---

## Svaki kvar ima vlastitu postavku ponovnog pokretanja

*(v1.46)* Pod **Postavke → Upozorenja i pogreške** pogreške i upozorenja koje kosilica može prijaviti
grupirani su prema dijelu stroja iz kojeg dolaze — **Noževi i košnja, Pogon i kotači, Zaglavljenje, proklizavanje i
prepreke, Stanica, punjenje i baterija, Navigacija i putanja, RTK i pozicioniranje, Senzori i kamera, Unutarnja i
nepoznata zaustavljanja**, **Ostali kvarovi** (svi preostali kodovi koje kosilica može prijaviti) te zaključana grupa **Sigurnosno kritično
(nikad se ne pokreće ponovno)**.
Otvorite kategoriju da biste vidjeli što svaki kvar znači i odabrali dvije stvari: hoće li Toolkit ponovno pokrenuti
košnju zbog njega i **koliko puta**.

To znači da se udarac u branik može ponoviti desetak puta, dok se neispravna kamera uopće ne ponavlja. Prije
v1.46 jedan prekidač i jedno polje „najviše pokušaja ponovnog pokretanja“ pokrivali su sve kvarove odjednom.

**Isključeni kvar nije zanemaren.** Kosilica se i dalje zaustavlja, i dalje dobivate upozorenje, i on se
i dalje upisuje u Zapisnik događaja. Toolkit ga jednostavno ne pokreće ponovno umjesto vas — upravo se tako
kosilica ponaša bez instaliranog Toolkita.

### Zadano uključeno

Većina kvarova zadano se ponovno pokreće — **isključite** one koje biste radije sami pregledali. Ovi počinju
**isključeno**: **Zaustavljena, nije prijavljen kod kvara**, **Kod koji Toolkit ne prepoznaje** *(v2.8.0)*, **Prejaka
struja noža (E#78)**, **Inicijalizacija je više puta zaredom neuspjela (E#85)**, **Nož zapeo u gustoj travi (E#89)**,
**Pregrijavanje noža (E#90)** te kodovi koje je Toolkit prvi put imenovao u v2.8.6 — kvarovi baterije, ažuriranja, WiFi-ja,
Bluetootha, karte, kanala i senzora pod **Ostali kvarovi** — koji se i dalje ponašaju kao neprepoznati
kod (pa se ponovno pokreću samo ako ste uključili **Kod koji Toolkit ne prepoznaje**). Svaki redak
prikazuje je li uključen.

**Kod koji Toolkit ne prepoznaje** pokriva svaki kod kvara za koji nema naziv. Nitko ne može reći je li
ponovno pokretanje zbog takvog koda sigurno — dva su se pokazala kao „izvan karte“ i uvijek iznova zabila kosilicu u
garažna vrata — pa se ostavlja na miru osim ako ne uključite taj redak.

### Kvarovi koji uvijek trebaju vas

**Podignuta, podizanje blokirano, opasan pad, prevelik nagib, izvan granica, izvan karte (#86, #87) i planer
rute koji gubi položaj kosilice (#88)** *(posljednja tri od v2.8.0)*. Dok je jedan od njih aktivan,
Toolkit kosilici ne šalje **baš ništa** — neće poništiti pogrešku i neće je ponovno pokrenuti.
Firmver je stao s razlogom, a ponovno pokretanje podignute kosilice znači noževe koji se vrte ondje gdje su
ruke. Nisu navedeni u kategorijama jer nema ničega za podešavanje.

### Kako funkcionira ponovno pokretanje

Toolkit **poništava pogrešku**, čeka vaše odbrojavanje **Čekanje prije ponovnog pokretanja**, šalje **Nastavi** i
ponavlja do broja zadanog za taj kvar, a zatim odustaje i upozorava vas. Upozorenja imenuju stvarni kvar —
npr. *„Signal kamere izgubljen (#32)“*.

Ponovno pokretanje ne može ukloniti stvarni kvar. Ako je uzrok još prisutan, kosilica se jednostavno ponovno zaustavi,
čemu i služi broj pokušaja.

**Jedan incident, jedan brojač** *(v2.8.0)*. Isti kvar koji se vrati unutar 10 minuta od posljednjeg ponovnog pokretanja
nastavlja brojanje tog pokretanja umjesto da započne novo, a brojač kreće ispočetka tek nakon 30
sekundi stvarne košnje. Prije ga je poništavao svaki nastavak koji je vozio 3 sekunde, pa se kosilica mogla
uvijek iznova slati natrag u istu prepreku.

**Nastavak se potvrđuje, ne pretpostavlja** (v1.45.0). Slanje naredbe i javljanje uspjeha nije
isto što i kretanje kosilice — prije v1.45.0 Toolkit je radio ono prvo, a nakon
podignutog kosišta tek je otprilike jedna kosilica od četiri doista ponovno krenula. Sada prati
vlastiti status kosilice i **šalje ponovno sve dok kosilica doista ne radi**, a zatim bilježi
ishod u zapisnik događaja: **`resume_confirmed`** s brojem potrebnih pokušaja ili
**`resume_not_confirmed`** sa stanjem u kojem je kosilica zapela. Ako se vaša kosilica ne pokrene ponovno,
traži se upravo taj drugi unos — i vrijedi ga priložiti ako to prijavite.

### Što se premjestilo u v1.46

Ove su postavke imale vlastita polja, a sada su postavka u retku vlastitog kvara. Vaši postojeći izbori
su preneseni.

| Prije | Sada |
|---|---|
| Uključi upozorenja noža u nadzor | Redci W#11 / W#12 / W#13 / W#32 pod **Noževi i košnja** |
| Automatsko poništavanje zaglavljenog branika (E44) + najviše pokušaja poništavanja E44 | Redak **Branik zaglavljen (E#44)** pod Prepreke i branik |
| Najviše pokušaja ponovnog pokretanja (jedno ograničenje za sve) | Vlastiti broj svakog kvara |
| Pri niskoj bateriji (#31) vrati se na stanicu | Redak **Baterija niska (E#31)** — vraća se na punjenje, pa nema broj pokušaja |

**Pregrijavanje motora (E#2)** i **Pregrijavanje noža (W#11)** čekali su vas od v1.46; od v1.55.0 zadano se
ponovno pokreću kao i ostali imenovani kvarovi — isključite njihove retke ako ih radije želite sami provjeriti.

### Oporavak od RTK kvarova

Vlastite RTK i pozicijske **pogreške** firmvera sada su obični redci na popisu kvarova, pod **RTK i
pozicioniranje**, i oporavljaju se osim ako ih ne isključite — na kartici Karta više nema zasebnog prekidača
*(v1.55.0)*.
Ono što je kod njih posebno nije se promijenilo: loš fiks je **stanje, a ne događaj**, pa njegovo poništavanje dok je
fiks i dalje loš samo ga ponovno podiže. Toolkit zato prije svakog pokušaja čeka da se fiks vrati i **ostane
vraćen**, a zadržani pokušaj ništa ne troši. To je nešto drugo od zaštita preciznosti
i veze u nastavku — one prate izmjerenu kvalitetu i čekaju da se **oporavi**, bez brojanja.

## 🛟 Podigni kosište za izvlačenje

Kosilica koja zapne u gustoj travi obično prijavljuje **zaglavljen nož**; ona koja nasjedne na terenu
prijavljuje **zaglavljenje** ili **proklizavanje kotača**. U oba slučaja podizanje kosišta obično je sve što je potrebno
da se izvuče.

Kad je ovo uključeno, oporavak postaje: **poništi pogrešku → podigni kosište na najvišu postavku → nastavi**.
Zatim se vraća na vašu uobičajenu visinu kad kosilica **besprijekorno** kosi onoliko vremena koliko ste
postavili — svaki novi kvar ponovno pokreće taj sat, pa se kosište nikad ne spušta odmah natrag u dio
koji ga je zaglavio.

| Postavka | |
|---|---|
| **Podigni kosište za izvlačenje** | Uključeno/isključeno — **zadano isključeno**, jer mijenja visinu košnje na vašem travnjaku |
| **Pokušaji podizanja kosišta** | 1–5, zadano **2** |
| **Vrati na uobičajenu visinu nakon** | Sekunde besprijekorne košnje, zadano **90** |

- Koristi se **samo** za kvarove zaglavljenja noža / zaglavljenja / proklizavanja. Kvar branika, baterije, GPS-a ili kamere nikad ne podiže
  kosište — više kosište ne rješava nijedan od njih.
- **Namjerno ograničeno.** Kad potrošite pokušaje, Toolkit staje, ostavlja kosilicu pauziranom i
  upozorava vas. Nož koji je doista zaglavljen ili kosilica koja je stvarno zapela čak i na najvećoj visini ne smiju
  se ponavljati unedogled.
- Visina se **uvijek vraća** — i ako košnja završi, ako otkažete ili ako se Toolkit ponovno pokrene
  usred spašavanja. Nikad ne ostaje podignuta.
- Svako podizanje i vraćanje upisuje se u **Zapisnik događaja** s visinama i rednim brojem pokušaja.

## Otpor noža — zaglavljenje, zapinjanje, prejaka struja, pregrijavanje

Otkriva nož koji se muči ili je stao **čak i kad kosilica i dalje javlja da je u stanju „Košnja“**.
Pauzira kosilicu i oporavlja se s istim postavkama kao gore.

Upravo ova zaštita spašava motor noža da se ne skuha u mokroj, gustoj travi.

## Branik zaglavljen (E#44)

Najčešća **lažna uzbuna** na ovim strojevima. Njegov je redak **Branik zaglavljen (E#44)** pod **Zaglavljenje,
proklizavanje i prepreke → Prepreke i branik**, zadano uključen: Toolkit ga **poništava i nastavlja**, do broja
pokušaja tog retka (1–100; prazno koristi globalnu vrijednost **Pokušaji**).

Od v1.45.0 najprije odčeka **Čekanje prije ponovnog pokretanja (sekunde)**, kao i svaki drugi kvar. Prije
se poništavao odmah, bez obzira na to što ste ondje postavili, pa je postavka izgledala neispravno.

## Zaglavljenje / otpor („Izvlačenje“)

„Zaglavljena — izvlačenje“ **vlastiti je manevar** kosilice: naišla je na nešto, pa se vraća unatrag, okreće
i pokušava ponovno — obično se oslobodi u nekoliko sekundi. **Zaustavi kosilicu kad naiđe na otpor** daje joj
**30 sekundi** da se najprije sama oslobodi, kao što to radi službena aplikacija, i pauzira je samo ako je
nakon toga i dalje zaglavljena. Sve verzije prije v2.2.3 pauzirale su je istog trenutka kad bi se to stanje pojavilo.
Na kod zastoja noža (zaglavljeni rezač) i dalje se reagira odmah. Hoće li se nakon toga ponovno pokrenuti, određuje
redak „Kosilica zaglavljena — pokušava se osloboditi“ pod Zaglavljenje, proklizavanje i prepreke.

Zapisnik događaja bilježi trenutak kad to počne: **Kosilica je naišla na otpor — pušta se da se sama oslobodi**. Ako
to vidite nekoliko puta dnevno na jednom mjestu, ondje je prepreka ili rub o koji kosilica stalno zapinje.

## 🛰 Zaštita RTK preciznosti — Pauza pri gubitku RTK-a

Pauzira košnju kad se **RTK izgubi** — nema fiksa ili samo običan GPS — i nastavlja kad se oporavi, kako ne bi kosila
dok nije sigurna gdje se nalazi.

*(v2.14.9)* Njezin prekidač, **Pauza pri gubitku RTK-a** (Karta → RTK preciznost), **isti je prekidač kao Pause on RTK loss u
službenoj aplikaciji Lymow**, a čuva ga kosilica: uključite ga ili isključite u jednoj i druga će to prikazati. Kad je uključen, kosilica se
i sama zaustavlja ako RTK ostane izgubljen (najprije do 30 minuta vozi pomoću kamere), a Toolkit pauzira košnju
čim se RTK izgubi i nastavlja je kad je RTK ponovno dobar. Redak ispod prekidača pokazuje što kosilica javlja.

Zaštita radi samostalno: ništa u Postavkama ne mora biti uključeno za nju. Možete dodati okidače *(v2.14.11)*:

- **Pauziraj i pri lošoj preciznosti** — zadano isključeno — s granicom **Pauziraj ako je preciznost lošija od**: pauzira dok
  kosilica još ima RTK, ali je njezina procjena preciznosti lošija od granice (kosilica u stanju RTK fiksno ispod drveća može
  javiti ±0,40 m). Ostala vam je uključena ako ste granicu promijenili prije v2.14.11. Granica spremljena za zonu ili
  kanal ondje vrijedi u svakom slučaju.
- **Pauziraj i pri plutajućem fiksu** (očitanje Plutajuće kosilice, otprilike 40 cm)
- **Pauziraj i bez fiksa** (uopće nema satelitskog fiksa ili samo običan GPS s točnošću od nekoliko metara). Procjenjuje se iz
  dva očitanja: oznake pozicioniranja kosilice i vlastitog statusa RTK prijemnika, koji zaštita traži
  svakih nekoliko sekundi — svježe očitanje Fiksno ili Plutajuće s prijemnika računa se kao fiks, jer
  sama oznaka 5 do 30 sekundi nakon svakog odlaska sa stanice pokazuje samo GPS, dok prijemnik
  ostaje Fiksno s preciznošću na razini centimetra (v2.2.2)

Dva dodatna pravila zasivljena su dok sama zaštita nije uključena — opcija se nikad ne može uključiti bez
prekidača koji joj je potreban, a dodir na zasivljenu opciju imenuje taj prekidač. Prozor uživo prikazuje što
zaštita vidi i što bi učinila, svaka je pauza potvrđena vlastitim stanjem Pauzirano kosilice, a pauza koju je
zaštita zadržala (unutar preskakanja kod stanice, tijekom vraćanja na stanicu) ili je nije mogla potvrditi upisuje se u zapisnik događaja.

Pragovi se mogu postaviti **po zoni ili kanalu** — strogo uz cestu, blago na otvorenom polju. Pogledajte
**[RTK i toplinske karte veze](RTK-and-Link-Heat-Maps-hr)**.

**Stanice u šupi ili garaži** *(v2.14.11)*: fiks je uz samu stanicu obično loš, pa zaštita nikad ne pauzira na
**kanalu do stanice** na karti, ni pri izlasku sa stanice do prvog dobrog fiksa u košnji — nije potrebna nikakva
postavka. **Preskoči blizu stanice** dodaje udaljenost po vašem izboru (do 15 m). Granica koju ste spremili za kanal do stanice
ondje i dalje vrijedi.

Svaka pauza i nastavak **bilježe se s lokacijom i preciznošću** u tom trenutku.

**Vi uvijek imate prednost** *(v2.8.1)*: kad pritisnete **Odustani**, **Pauziraj** ili **Na stanicu** dok RTK zaštita ili zaštita veze
drži vlastitu pauzu, zaštita odustaje — neće kasnije nastaviti košnju kad se signal vrati.
Zapisnik događaja to navodi („Automatski nastavak zaštite odbačen“).

**I vaš nastavak ima prednost** *(v2.14.11)*: nastavite košnju — iz službene aplikacije, drugog Toolkita ili ovoga — dok
RTK zaštita ili zaštita veze drži pauzu ili bi pauzirala, i ta se zaštita **povlači** umjesto da je ponovno pauzira. Ponovno
nadzire kad joj je signal nekoliko sekundi dobar ili kad je kosilica ponovno na stanici. Zapisnik događaja navodi „Zaštita
se povlači“ i „Zaštita ponovno nadzire“.

**Što vidite na zaslonu** *(v2.14.11)*: pauza koju je zaštita poslala, a kosilica prihvatila, nikad se ne prikazuje kao „Naredba se nije
mogla poslati“, čak ni kad oblak sporo potvrđuje (na primjer kad je službena aplikacija otvorena na istom računu)
— odgovor je vlastito stanje Pauzirano kosilice. Upozorenje koje se ponavlja prikazuje se jednom, s brojem (×3). Svaka promjena
postavki zaštite nalazi se u zapisniku događaja sa starom i novom vrijednošću.

## 📡 Zaštita RTK veze

**Zasebna, neovisna** zaštita koja pauzira košnju čim se **prekine radioveza između
RTK baze i kosilice**.

To je kvar u kojem kosilica prestane primati korekcije i **odluta izvan granica**,
a to je drugačiji problem od lošeg satelitskog fiksa — zato je to i druga zaštita.

- **Pauzira na mjestu**, čeka i **automatski nastavlja** kad se veza stabilno vrati.
- Namjerno **neće automatski otići na stanicu**, jer i za povratak na stanicu treba veza.
- Neobavezno: *pauziraj i kad je veza samo slaba*, ne samo potpuno prekinuta.
- **Po zoni i po kanalu:** mrtve zone LoRa-e prate teren, a u mnogima od njih kosilica
  dobro prati put pomoću kamere — pa svaka zona ili kanal može zadržati vašu globalnu postavku (bez prilagodbe, zadano) ili
  se postaviti na **Samo pri potpunom prekidu (zanemari slab)** ili **Nikad ne pauziraj ovdje**. Gdje se preklapaju, vrijedi najstroža
  postavka, a postavka po zoni može biti samo blaža od vaše globalne.
- **Preskoči blizu stanice:** stanica u garaži ili staji trajna je mrtva zona; zaštiti možete reći
  da ostavi kosilicu na miru unutar zadane udaljenosti od nje (do 15 m), pa više ne ostaje zarobljena na
  jedinom mjestu iz kojeg mora moći izaći.

Oboje se postavlja u 📡 **Toplinska karta veze ⚙️** na karti — pogledajte
**[RTK i toplinske karte veze](RTK-and-Link-Heat-Maps-hr)**.

Pokrećite je uz zaštitu preciznosti, bilo koju od njih samu ili nijednu — surađuju, pa se nikad
ne sukobljavaju oko toga kada nastaviti. Svaka pauza i nastavak bilježe se s lokacijom i
vrijednostima veze.

## Baterija niska (#31) → povratak na stanicu

Pogreška niske baterije šalje kosilicu da se **napuni i zatim automatski nastavi**, umjesto da ostane zarobljena
negdje u dvorištu.

---

## 🏠 Vlastiti „povratak na stanicu pri pogrešci“ kosilice

Vaša kosilica ima **vlastitu** postavku koja je šalje kući čim naiđe na bilo kakvu pogrešku. To je ista
postavka kao u službenoj aplikaciji Lymow, a Toolkit je sada prikazuje i postavlja (**Postavke → Upozorenja i pogreške**)
pa se njih dvije nikad ne mogu razilaziti.

**Ona nadjačava automatski nastavak i uvijek ima prednost.** Kosilica reagira unutar nekoliko sekundi od pogreške, dok
automatski nastavak namjerno čeka (zadano 15 sekundi) prije poništavanja i nastavka. Zato je, kad je ovo
uključeno, uobičajeni ishod kosilica koja se zatekne kako se **puni na stanici s nedovršenom košnjom**, a ne
ona koja je sama ponovno krenula.

- Ostavite je **uključenom** ako biste radije da se kosilica u nevolji sama sigurno parkira kod kuće.
- **Isključite** je ako želite da je automatski nastavak ponovno pokrene ondje gdje je stala.

Budući da ne mogu raditi obje, **uključivanje opcije Omogući sigurnosnu auto-pauzu isključuje ovu postavku na
kosilici** — doista je šalje i prikazuje prekidač zaključan na isključeno s razlogom. Prije v1.45.0
Toolkit je govorio da je to učinio, ali nikad ništa nije poslao, pa se kosilica i dalje sama vraćala kući dok
je zaslon tvrdio suprotno.

U svakom slučaju, Toolkit bilježi tu predaju u zapisnik događaja.

**Hoće li zatim kosilicu ponovno poslati van, odlučujete vi, a ne Toolkit.** Od v1.46.2
nedovršena košnja nastavlja se nakon punjenja samo kad je uključeno **Napuni i nastavi**
(**Postavke → Napuni i nastavi**, sprema se na kosilici) — izlazi na **vašoj** razini „Nastavi nakon
punjenja do“, a uz uključeno **Ne ometaj** samo unutar razdoblja Vrijeme početka do Vrijeme završetka kosilice, kao i sama kosilica.
Kad je ta postavka isključena, košnja ostaje parkirana dok je sami ne nastavite.

**Slanje na stanicu je naredba.** Ako kosilicu pošaljete kući gumbom Na stanicu, ona ostaje kod kuće čak i
kad je uključeno Napuni i nastavi — od v2.7.4 i nakon što se Toolkit ponovno pokrene ili ažurira, a kod
kvara na stanici nikad se ne „poništava i nastavlja“ s nje. Samo **Nastavi** ili pokretanje nove košnje ponovno je
šalje van. Kad drugi Toolkit ili aplikacija i dalje koristi isti Lymow račun, Toolkit sam ništa ne pokreće
ponovno dok to ne prestane (to javlja natpis). Prije v1.46.2 Toolkit ju je mogao sam ponovno izvesti van nakon punjenja — uključujući
i kad ste je namjerno poslali na stanicu kako biste je sklonili s kiše.

## 📡 Slab RTK signal (E#15)

Slab RTK signal je **stanje, a ne jednokratan događaj**. Poništavanje kvara dok je signal i dalje
slab samo ga ponovno podiže, pa od v1.46.2 oporavak **čeka da se fiks vrati i ostane
vraćen** prije poništavanja. Pokušaji zadržani tijekom čekanja **ne računaju se u vaše ograničenje pokušaja**, pa se
kosilica koja na nekoliko minuta izgubi fiks ispod stabla ne otpisuje nakon tri pokušaja.

Od v1.55.0 njegov su prekidač i broj pokušaja običan redak, **Slab RTK signal (E#15)**, pod **RTK i
pozicioniranje** u **Postavke → Upozorenja i pogreške**.

## 🚫 Otkazivanje košnji koje Toolkit nije pokrenuo *(v2.8.1)*

Zadano isključeno, u odjeljku Upozorenja i pogreške. Kad je uključeno, **nova** košnja pokrenuta ručno iz službene aplikacije,
vlastitim gumbom kosilice ili iz drugog Toolkita na računu završava se u roku od nekoliko sekundi, a **Nakon otkazivanja**
određuje što kosilica radi: **Pošalji je na stanicu** (zadatak se napušta, pa je Napuni i nastavi ne može ponovno
izvesti van) ili **Ostavi je gdje je stala**. Toolkit za pokretanje saznaje iz Lymowove vlastite poruke „Košnja pokrenuta“,
čak i dok je odspojen radi uštede prometa prema oblaku.

**Nikad** se ne otkazuje kada:
- ju je pokrenuo ovaj Toolkit (gumbi, njegovi vlastiti rasporedi, Način flote, više karata, Home Assistant preko ovog Toolkita);
- kosilica nastavlja nakon punjenja (Napuni i nastavi) ili iz pauze;
- ju je pokrenuo **raspored izrađen u službenoj aplikaciji** — Toolkit te rasporede čita s kosilice, a također
  osluškuje Lymowovu poruku „Zakazana košnja pokrenuta“, prije bilo kakvog otkazivanja ponovno čita popis rasporeda
  i uopće ne otkazuje ako ga ne može pročitati.

Zapisnik događaja navodi što se dogodilo („🚫 Košnja otkazana — Toolkit je nije pokrenuo“, a zatim je li kosilica
to potvrdila), a popis obavijesti ima vlastiti redak **Košnja otkazana**. Ostavite to isključeno ako košnje pokrećete ručno
iz službene aplikacije ili račun dijelite s drugim Toolkitom ili dodatkom za Home Assistant.

**Automatski oporavak nikad ne pokreće ponovno kosilicu na stanici** *(v2.8.1)*: kvar koji kosilica prijavi dok je na stanici ostavlja se
vama, čak i pri punoj bateriji. *(v2.8.6)* **Punjenje nije otkriveno (#51)** računa se kao da je na stanici — zapisnik događaja kaže
da provjerite kontakte za punjenje — a kvar na putu kući nastavlja se na putu kući, nikad natrag van na košnju;
kvar usred košnje i dalje nastavlja košnju.

## Što se bilježi

Svaka sigurnosna pauza, automatski nastavak i ponovni pokušaj upisuju se u **Zapisnik događaja** u
**[Napredni podaci](Advanced-Data-Tab-hr)**, s datumom i vremenom, lokacijom i očitanjima koja su
ih pokrenula — a za svako pokretanje, pauzu i nastavak navodi se tko ih je izazvao. Isključeno **Bilježi događaje** skriva samo
kodove pogrešaka i upozorenja kosilice; sve ostalo bilježi se **uvijek**.

**Zapisnik se čuva na disku.** Preživljava ponovna pokretanja, ažuriranja i zatvaranje preglednika — pa je „što je
Toolkit radio u 3 ujutro?“ pitanje na koje sljedećeg jutra doista možete odgovoriti.

**⬇️ Preuzmi (.txt)** na tom zapisniku ono je što treba priložiti prijavi pogreške.

## Preporučena početna konfiguracija

| Zaštita | Preporuka |
|---|---|
| Redak **Branik zaglavljen (E#44)** | **Uključeno** (zadano) — gotovo je uvijek lažna uzbuna |
| Ponovno pokretanje nakon kvarova | Sada se zadano sve ponovno pokreće — **isključite** kvarove koje biste radije sami pregledali, a globalne **Pokušaji** držite umjerenima (nekoliko, ne desetci) |
| Otpor noža (**Zaustavi kosilicu kad se usred košnje pojavi kvar** / **…kad naiđe na otpor**) | **Uključeno** |
| Zaštita RTK preciznosti | **Uključeno**, blago globalno, strogo u zonama uz ceste ili strmine |
| Zaštita RTK veze | **Uključeno** ako vam je kosilica ikad izgubila vezu usred košnje — zatim izuzmite konkretne mrtve zone koje ste potvrdili na toplinskoj karti veze |
| Redak **Baterija niska (E#31)** — povratak na stanicu | **Uključeno** |
| Podigni kosište za izvlačenje | **Uključeno** ako kosite visoku travu ili neravan teren — 2 pokušaja, povratak nakon 90 s |

Počnite oprezno, a zatim nakon tjedan dana pogledajte **Zapisnik događaja**. Ako zaštita stalno
pauzira, problem nije u zaštiti — ona vam govori nešto stvarno o tom mjestu.

---

## ⚠️ Pomozite da bude bolje

Oporavak od kvarova treba **povratne informacije iz stvarnog svijeta** — kodova pogrešaka ima više nego što će ih
ijedan travnjak ikad proizvesti. Ako vaša kosilica javi kod, a Toolkit ga dobro obradi ili
loše obradi, molimo javite:

- **Koji je to kod** bio (Zapisnik događaja ga imenuje)
- **Što se dogodilo** — je li se oporavila, vrtjela u petlji ili odustala?
- **Što ste očekivali**

Objavite to u [Facebook grupi](https://www.facebook.com/share/g/1Jc7YfPStf/) ili otvorite
[prijavu](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). Upravo se tako
logika oporavka doista poboljšava.
