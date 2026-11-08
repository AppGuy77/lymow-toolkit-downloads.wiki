🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt) · [🇨🇳 简体中文](RTK-and-Link-Heat-Maps-zh) · [🇵🇱 Polski](RTK-and-Link-Heat-Maps-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](RTK-and-Link-Heat-Maps-sl) · [🇳🇴 Norsk bokmål](RTK-and-Link-Heat-Maps-nb) · [🇲🇾 Bahasa Melayu](RTK-and-Link-Heat-Maps-ms) · [🇮🇳 தமிழ்](RTK-and-Link-Heat-Maps-ta)

# RTK i toplinske karte veze

Dva neovisna toplinska sloja na karti, svaki sa svojim ⚙️ postavkama. Prikažite jedan, oba ili nijedan. Postoje 🧰 samo u Toolkitu, grade se iz **svake vaše košnje** i ne dodaju **nikakvu dodatnu potrošnju oblaka** — podaci ionako već stižu.

Odgovaraju na dva različita pitanja, a kad znate koje je koje, uštedjet ćete puno nagađanja.

## 🛰 Više RTK baza *(v2.7.1)* 🧰

Ako koristite **više od jedne RTK bazne stanice** — drugu za udaljeni dio posjeda ili bazu koju premještate s mjesta na mjesto — svaka spremljena karta snimljena je prema **jednoj određenoj bazi**. Kosilica ne bilježi kojoj, pa bi vraćanje karte moglo ostaviti kosilicu vezanu uz pogrešnu bazu: tada bi kosila **pomaknuto za udaljenost između dviju baza**, javila pogrešku neusklađenosti baze i iscrtala toplinske karte na pogrešnom mjestu.

**Postavke → Više RTK baza** to rješava:

- Navodi vaše **baze**. Ona koju kosilica javlja već je ondje — dajte joj **naziv** koji ćete prepoznati (polja serijskog broja dovoljno su široka da se mogu pročitati). Ostale dodajte prema serijskom broju i nazivu.
- Omogućuje vam da **svaku spremljenu kartu dodijelite bazi**. Svaka karta koju **sigurnosno kopirate iz Toolkita** označena je bazom na kojoj je napravljena, pa se popunjava sama; starije karte jednom postavite ručno.
- Pri **vraćanju** i pri **svakoj promjeni karte tijekom košnje više karata** Toolkit **veže bazu karte prije nego što kosilica počne kositi**, pa se njezin položaj i obje toplinske karte poklapaju.
- Baza se mijenja samo **dok je kosilica na stanici** *(v2.8.0)*: vraćanje izvan stanice odbija se uz poruku, a košnja više karata najprije šalje kosilicu kući — promjena baze vani na travnjaku mogla bi je smjestiti izvan njezine karte.
- **Satelitske snimke po bazi** *(v2.8.0)*. Svaka baza smješta vaše karte na satelitsku fotografiju malo drukčije, pa svaka baza dobiva **vlastito poravnanje snimki za svakog pružatelja snimki**. Svaki redak baze pokazuje je li poravnan za pružatelja na zaslonu, a **Poravnaj snimke** sigurnosno kopira trenutačnu kartu kosilice, učita jednu od karata te baze (kosilica na stanici) i otvori kartu otključanu uz natpis: povucite fotografiju na mjesto i pritisnite **🔒 Zaključaj snimke**. Zatim nudi sljedeću bazu ili vraćanje vaše uobičajene karte. Promjena baze sama mijenja i poravnanje — i u Načinu flote, gdje snimke prate bazu odabrane kosilice, a obrisi svih ostalih kosilica pomiču se da se poklope. Baza koju niste poravnali koristi poravnanje lokacije; ono koje ste imali prije v2.8.0 zadržava se za bazu na kojoj je kosilica tada bila.
- Ova stranica prikazuje **puni serijski broj** svake baze; zapisnik događaja prikazuje samo njegova zadnja 4 znaka.
- Karta **bez dodijeljene baze** zadržava bazu na kojoj je kosilica sada — u dvorištu s jednom bazom ništa se ne mijenja i ova vam stranica uopće nije potrebna.

Ovo se odnosi samo na to *koju* bazu kosilica sluša. Gdje je ta baza *dostupna*, pokazuje karta **Toplinska karta veze** u nastavku.

## Najprije, dvije stvari koje mogu poći po zlu

Vaša kosilica određuje svoj položaj pomoću **RTK GPS-a**: prima satelitske signale *i* tok korekcija s vaše **RTK bazne stanice**, poslan preko **LoRa radijske veze**. Oboje mora raditi.

| Sloj | Pitanje na koje odgovara | Uobičajeni uzrok lošeg dijela |
|---|---|---|
| 🛰 **Toplinska karta preciznosti** | *Vidi li kosilica ovdje nebo dovoljno dobro?* | Drveće, zgrade, ograde, signal koji se odbija od zidova |
| 📡 **Toplinska karta veze** | *Čuje li kosilica ovdje još baznu stanicu?* | Udaljenost, teren, zid ili kosina između baze i kosilice |

**Kosilica koja odluta izvan granica obično ima problem s vezom, a ne s preciznošću.** Kad radijska veza padne, korekcije prestanu stizati i položaj počne odstupati.

## 🛰 Toplinska karta preciznosti

Obojena mreža koja pokazuje koliko je dobar **satelitski (RTK) fiks položaja** na cijelom vašem posjedu — oštro / oslabljeno / loše.

Koristite je za:

- **Postavljanje RTK baze.** Premjestite je, kosite, usporedite. To je najbrži način da pronađete doista bolje mjesto umjesto nagađanja.
- **Pronalaženje problematičnih kutova** — onu jednu gredicu ispod drveća gdje kosilica uvijek postane nemirna.
- **Odluku gdje ublažiti ili pooštriti ograničenja** (u nastavku).

## 📡 Toplinska karta veze

Koliko je zdrava **radijska veza baza ↔ kosilica** na svakom mjestu. Ova karta pronalazi **mrtve zone komunikacije** i stvarna **ograničenja dometa i terena** vašeg postava.

Ako je udaljeni kut ovdje stalno crven, nikakvo podešavanje GPS-a neće pomoći — kosilica ondje ne čuje svoju bazu. Postavite bazu više ili središnje ili prihvatite da taj kut treba drukčiji pristup.

## Kako ih čitati

**Čuvaj (dana)** *(v2.9.2, Karta ⚙️)*: toplinska karta veze i toplinska karta preciznosti čuvaju svoja zadnja 1–365 dana (30 ako ne promijenite); starija očitanja uklanjaju se svaki sat.

- Obje daju **veću težinu nedavnim prolazima**, pa se **trajna** mrtva zona jasno ističe, a jednokratni skok izblijedi. To je namjerno — sprječava da jedno loše poslijepodne trajno uprlja kartu.
- **Zadržite pokazivač bilo gdje** da pročitate točne brojke za to mjesto.
- **Odaberite vlastite boje** za svaki raspon iz palete — bez upisivanja heksadecimalnih kodova.
- Boje se samo **ondje gdje je kosilica stvarno vozila**. Prazna područja znače da još nema podataka, a ne da su podaci dobri.

## 📡 Automatski zapisnik prekida 🧰

Ako vaša kosilica **nasumično gubi RTK vezu i odlazi izvan mreže** — a zatim se vrati nekoliko minuta kasnije, ponekad nakon što odluta izvan granica — ovo to bilježi umjesto vas.

Toolkit **sam bilježi svaki prekid i oporavak**, uz:

- **vremensku oznaku**
- **mjesto** na kojem se dogodio
- **vrijednosti veze** u tom trenutku

Tako se rijedak, nasumičan prekid zabilježi **bez da sjedite i gledate dijagnostički zaslon čekajući ga**. Pročitajte ga u **Toplinska karta veze ⚙️**.

To je najkorisnija stvar koju možete priložiti kad prijavljujete problem „moja kosilica stalno odlazi izvan mreže”.

## 🛰 Ograničenja RTK preciznosti po zoni 🧰

Možete postaviti **koliko precizan GPS fiks mora biti prije nego što Toolkit pauzira kosilicu** — i postaviti to **zasebno za svaku zonu ili kanal**.

Zašto je to važno: jedan globalni prag nameće nemoguć izbor ako je vaš posjed raznolik. Dovoljno strog za pojas uz cestu znači da kosilica stalno staje na otvorenom polju; dovoljno blag za polje znači da nema prave zaštite ondje gdje je važna.

Dakle:

- **Blaže** na širokim otvorenim područjima gdje trenutačno odstupanje ne šteti.
- **Strože** uz cestu, strminu, ribnjak ili cvjetnu gredicu.
- Gdje se zone **preklapaju**, vrijedi **najstrože** ograničenje.
- Postoji **polumjer oko stanice unutar kojeg se provjera preskače**, jer je fiks uz samu stanicu obično loš — bez te zone poštede zaštita nikad ne bi pustila kosilicu da ode.

**Kako postaviti ograničenje:** **najprije** odaberite zone ili kanale na karti, zatim otvorite ⚙️, postavite vrijednost i pritisnite **Spremi ograničenje za odabrane**. Spremljeni unosi prikazuju značku 📍 kad zadržite pokazivač iznad njih na karti. **Ukloni prilagodbu za odabrane** vraća ih na globalno ograničenje. Ako ništa nije odabrano, vrijednost koju postavite *jest* globalno ograničenje.

### Postavljanje brojki

Ograničenje i polumjer oko stanice koriste **gumbe ▼ ▲ s okvirom u koji možete upisivati**, a ne klizač. Držite gumb za brzo pomicanje; korak je finiji što je broj manji, pa je 0,05 m jednako lako pogoditi kao 87 m — što klizač preko cijelog raspona nikad ne bi mogao, pogotovo palcem.

**Ograničenje ide do 100 m; polumjer oko stanice ide do 15 m.** Ograničenje od 100 m zvuči apsurdno za travnjak, i za travnjak to i jest. Postoji za stanice u garaži, staji ili skrivene iza kuće, gdje kosilica može javljati nesigurnost od *nekoliko desetaka metara* dok ne izađe na otvoreno. Postaviti tako visoko ograničenje zapravo znači reći „ovdje ne štiti” — što je točno ono što treba na mjestu kroz koje kosilica ionako navigira pomoću kamere.

> **Ako ste negdje postavili blago ograničenje, a kosilica i dalje pauzira**, provjerite imate li v1.39 ili
> noviju. Prije toga je vrlo loše očitanje navelo Toolkit da odjednom razmotri veći dio vašeg posjeda
> i zatim primijeni najstrože ograničenje koje je igdje pronašao — pa blago ograničenje koje ste postavili za točno to
> mjesto nikad nije moglo stupiti na snagu. Sada prednost ima ograničenje za mjesto na kojem se kosilica stvarno nalazi.

## 📡 Pauziranje zbog veze (LoRa) po zoni 🧰

Ista ideja, primijenjena na **radijsku vezu** — i za većinu ljudi ovo je korisnije od dvoga.

Mrtve zone LoRa-e prate **teren**, a ne vaš travnjak. Iza šupe, niz kosinu, iza kamenog zida: veza ondje pada svaki put, a na mnogima od tih mjesta kosilica i dalje savršeno dobro drži putanju pomoću kamere. Zaustavljanje košnje ondje nije sigurnost, nego samo prekid. Ali dvije zone dalje, uz cestu, izgubljena veza doista jest razlog za zaustavljanje.

Zato svaka zona i kanal zadržavaju vaše globalno ponašanje, osim ako im ne zadate jednu od dviju prilagodbi:

| Ponašanje | Što se ondje događa |
|---|---|
| *Bez prilagodbe* (zadano) | Koristi vašu globalnu postavku zaštite veze. **Ukloni prilagodbu za odabrane** vraća mjesto ovamo |
| **Samo pri potpunom prekidu (zanemari slab)** | Pravi prekid i dalje pauzira; samo *slaba* veza zanemaruje se **ovdje** |
| **Nikad ne pauziraj ovdje** | Zaštita veze za to je mjesto potpuno isključena |

- Odaberite zone/kanale na karti, otvorite 📡 **Toplinska karta veze ⚙️**, odaberite **Ponašanje za odabrane** i pritisnite
  **Spremi ponašanje za odabrane**. Spremljena mjesta prikazuju značku 📡 kad zadržite pokazivač.
- Gdje bi kosilica mogla biti u više zona odjednom, vrijedi **najstroži** izbor — izuzeće nikad ne nadjačava strožeg susjeda.
- Postavka po zoni može biti samo *blaža* od vaše globalne, nikad stroža.
- **Preskoči blizu stanice** radi i ovdje, iz istog razloga kao kod zaštite preciznosti: stanica u zgradi trajna je mrtva zona, a pauziranje ondje ostavlja kosilicu zarobljenu na jedinom mjestu iz kojeg mora moći izaći.

> **Počnite usko.** Izuzmite konkretnu mrtvu zonu koju ste potvrdili na toplinskoj karti veze — ne cijelu polovicu
> posjeda. Zaštita postoji jer kosilica koja izgubi korekcije može odlutati izvan
> granica, a svako izuzeće mjesto je na kojem se to ne može spriječiti.

Zaštite koje djeluju na temelju svega ovoga — pauziranje i nastavljanje košnje — nalaze se na stranici **[Sigurnosne zaštite i automatski oporavak](Safety-Guards-and-Auto-Recovery-hr)**.

## Praktičan postupak

1. **Kosite normalno tjedan ili dva.** Pustite da se obje toplinske karte popune.
2. **Najprije pogledajte toplinsku kartu veze.** Svako stalno loše područje problem je položaja baze ili terena — riješite to prije nego što podešavate bilo što drugo.
3. **Zatim pogledajte toplinsku kartu preciznosti.** Trajno loši dijelovi ispod drveća ili uz kuću posljedica su fizike; planirajte oko njih.
4. **Postavite ograničenja preciznosti po zoni** — strogo ondje gdje je pogreška skupa, blago ondje gdje nije.
5. **Izuzmite potvrđene mrtve zone LoRa-e** — one koje toplinska karta veze svaki put prikazuje crveno, a za koje znate da kosilica ondje dobro nastavlja. Najprije koristite *Samo pri potpunom prekidu (zanemari slab)*; *Nikad ne pauziraj ovdje* koristite samo ondje gdje ni potpuni prekid ne stvara probleme.
6. **Uključite zaštite** u ⚙️ prozoru svake toplinske karte kako bi kosilica stvarno pauzirala umjesto da kosi naslijepo. Svaka zaštita radi samostalno — za nju ništa u Postavkama ne mora biti uključeno, a prozor uživo prikazuje što zaštita vidi i što bi učinila.
7. **Provjerite zapisnik prekida** nakon svakog incidenta „opet je otišla izvan mreže”.

## Povezano

- Brojke uživo i RTK snimač: **[Napredni podaci](Advanced-Data-Tab-hr)**
- Što pauzira i nastavlja košnju: **[Sigurnosne zaštite](Safety-Guards-and-Auto-Recovery-hr)**


## 🛰 Područja plutajućeg fiksa i bez fiksa *(v1.46)*

Dvije dodatne boje uz tri boje preciznosti, koje se uključuju zajedno s **Prikaži područja plutajućeg / bez fiksa**. Odgovaraju na drukčije pitanje od boja preciznosti: ne *koliko je fiks bio točan*, nego *je li uopće postojao upotrebljiv fiks*.

- **Plutajući fiks** — kosilica je ondje uspjela dobiti samo djelomičan fiks, otprilike 40 cm umjesto nekoliko centimetara. Obično drveće, zid ili krov smanjuju njezin pogled na nebo.
- **Bez fiksa** — nema RTK rješenja: ili ništa sa satelita, ili samo obični GPS, točan na nekoliko metara — jednako beskoristan za košnju do granice.

**Mjesta bez fiksa prije v1.46 nikad se nisu bilježila.** Nemaju očitanje preciznosti koje bi se spremilo, pa ih je karta jednostavno izostavljala — što je značilo da je upravo ono što je najvrjednije vidjeti bilo jedino što nedostaje. Sada se bilježe i **ne** utječu na prosječnu i najlošiju preciznost prikazanu u postavkama toplinske karte, jer nikad nisu mjerila preciznost.

Te se dvije boje iscrtavaju **preko** boja preciznosti, pa područje bez fiksa nikad nije skriveno ispod njih. Rade i samostalno: isključite toplinsku kartu preciznosti, a ove ostavite uključene, i prikazat će se samo područja plutajućeg fiksa i bez fiksa.
