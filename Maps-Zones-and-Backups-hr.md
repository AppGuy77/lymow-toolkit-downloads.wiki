🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt) · [🇨🇳 简体中文](Maps-Zones-and-Backups-zh) · [🇵🇱 Polski](Maps-Zones-and-Backups-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Maps-Zones-and-Backups-sl) · [🇳🇴 Norsk bokmål](Maps-Zones-and-Backups-nb) · [🇲🇾 Bahasa Melayu](Maps-Zones-and-Backups-ms) · [🇮🇳 தமிழ்](Maps-Zones-and-Backups-ta)

# Karte, zone i sigurnosne kopije

Vaša karta — zone, kanali, zabranjene zone, stanica i RTK baza — nalazi se na kosilici i na vašem
Lymow računu. Toolkit je čita uživo, precizno je iscrtava i daje vam alate za sigurnosno kopiranje i
vraćanje kojih službena aplikacija nema.

> **Uređivanje karte radi i preko oblaka** *(v2.11.0)*. Na **[kartici Daljinski](Remote-Tab-hr)** možete preimenovati,
> brisati, spajati i dijeliti zone, a **✏️ Uredi kartu** stvara novu zonu, zabranjeno područje ili kanal ili ponovno iscrtava granicu
> vožnjom kosilice uz sliku uživo — bez Bluetootha. Oko karte Toolkit dodaje imenovanje, sigurnosno kopiranje,
> vraćanje, kopiranje između kosilica i košnju preko više karata.

## Odabir i košnja zona ✅

Dodirnite zone na karti da biste ih odabrali, zatim upotrijebite plutajući gumb **Kosi odabrane zone**.

**Nema umjetnih ograničenja.** Toolkit vam omogućuje da odaberete i pokosite **bilo koju** zonu — uključujući
zone na više karata i zone koje ste upravo spojili u službenoj aplikaciji i koje još nemaju
naziv. Zone nikad nisu zasivljene kao „nedostupne”. Zona se može kositi kad god je **kosilica**
ima omogućenu, po istom pravilu koje koristi službena aplikacija. Ako kosilica doista ne može doći
negdje, *ona* javlja „Zona nije dostupna” — tu odluku donosi firmver Lymow,
a ne Toolkit.

**Vaš odabir ostaje i nakon zatvaranja aplikacije.** Od v1.46.2, ako odaberete zone, pokrenete košnju i zatim
zatvorite Toolkit, ponovnim otvaranjem odabrane se zone vraćaju **s brojevima redoslijeda košnje**, sve dok
košnja traje. Vraćaju se samo zone koje postoje na trenutno učitanoj karti, a
košnja koju ste pokrenuli iz službene aplikacije vraća se iz kosilicina vlastitog popisa zona. Kad košnja završi,
ništa se ne vraća — završeni zadatak nikad ponovno ne iscrtava svoj odabir.

## Preimenovanje zone ✅ — Bluetooth nije potreban

Odaberite **jednu** zonu i pritisnite **Preimenuj zonu**. Naziv se šalje kosilici preko oblaka —
istim kanalom koji koristi službena aplikacija — a Toolkit zatim **ponovno čita kartu** i provjerava
je li novi naziv doista primijenjen prije nego što vam javi da je uspjelo.

To je osobito zgodno za tek spojenu zonu koja još nema naziv, kako biste je kasnije lako
odabrali. Novi naziv vidi se i u službenoj aplikaciji.

## 🧩 Koristi više karata — košnja preko više karata 🧰

Kosilica drži **samo jednu aktivnu kartu odjednom**, zbog čega službena aplikacija uopće ne može kositi
preko više karata. Toolkit to zaobilazi:

1. Uključite **Koristi više karata** i preklopite zone druge spremljene karte preko trenutne.
2. Dodirnite zone na **obje** karte, redoslijedom kojim ih želite pokositi.
3. Pokrenite košnju — izvodi se kao **jedan zadatak**.

U pozadini Toolkit grupira zone po kartama i slaže ih u niz: povratak na stanicu (sigurna točka
zajednička svim kartama), promjena aktivne karte, košnja te grupe i zatim sljedeća.

> **Uvjet:** obje karte moraju koristiti **istu stanicu**. Mogu koristiti **različite RTK baze**
> *(v2.7)*: svaka spremljena karta bilježi bazu s kojom je izrađena, a kad izvođenje prijeđe na kartu
> izrađenu s drugom bazom, Toolkit povezuje kosilicu s tom bazom, čeka da kosilica to potvrdi,
> a zatim čeka RTK vezu prije košnje. Ako kosilica odbije povezivanje, izvođenje se zaustavlja i
> kaže zašto. Veliko imanje s nekoliko baza može se pokositi u jednom izvođenju.

Budući da ovim upravlja Toolkit, Toolkit mora raditi tijekom cijelog izvođenja. Postoji
kontrola **Prekini više karata** ako ga trebate zaustaviti usred izvođenja.

## 💾 Sigurnosne kopije karata ✅

U **[Postavke](Settings-Tab-hr)** → Karte:

| Radnja | Što radi |
|---|---|
| **Napravi sigurnosnu kopiju povezane kosilice** | Sprema kopiju trenutne karte kosilice |
| **Preimenuj** | Dajte joj smislen naziv — „Proljeće, prije spajanja” |
| **Vrati → *kosilica*** | Vraća spremljenu kartu na kosilicu odabranu u Postavkama — i povezuje RTK bazu s kojom je izrađena, ako se razlikuje od trenutno povezane |
| **Izbriši** | Uklanja točku vraćanja |
| **Prikaži sigurnosne kopije od** | Prikazuje točke vraćanja druge kosilice. Vraćanjem jedne od njih na ovu kosilicu **kopirate kartu između kosilica** koje dijele istu RTK bazu |

### Kada napraviti sigurnosnu kopiju

- **Prije ponovnog mapiranja, spajanja ili dijeljenja zona** u službenoj aplikaciji. Pogreške pri mapiranju teško je
  poništiti, a sigurnosna kopija traje nekoliko sekundi. (Uređivanja karte s kartice Daljinski sama najprije naprave sigurnosnu kopiju karte.)
- **Prije ažuriranja firmvera.**
- **Prije deinstalacije Toolkita**, ako želite zadržati kopije (pogledajte
  **[Deinstalacija](Uninstalling-hr)**).
- S vremena na vrijeme, tek tako. Vaša karta predstavlja stvarne sate hodanja uz granicu.

### Vraćanje

Vraćanje zamjenjuje trenutnu kartu kosilice. Kosilica bi pritom trebala biti **u mirovanju i na stanici**.
Nakon vraćanja pustite Toolkit da ponovno pročita kartu — vidjet ćete kako se zone ponovno iscrtavaju — prije
pokretanja košnje.

Svaka sigurnosna kopija na popisu prikazuje **RTK bazu** s kojom je izrađena i je li to baza s kojom je
kosilica sada povezana *(v2.7)*. Vraćanje karte izrađene s drugom bazom automatski povezuje tu bazu,
istom naredbom koju šalje aplikacija Lymow kad uparujete bazu; Toolkit čeka da
kosilica to potvrdi i javlja vam rezultat. Ako kosilica odbije, ostaje na svojoj trenutnoj
bazi.

> ⚠️ **Kopiranje karte na drugu kosilicu radi samo ako obje kosilice koriste istu RTK bazu**, jer
> su koordinate karte relativne u odnosu na stvarni položaj te baze. Kopirate li kartu na kosilicu
> s drugom bazom, zone će na terenu biti na pogrešnom mjestu.

## Gdje se nalaze podaci vaše karte i zašto su osjetljivi

Vaša karta je **GPS granica vašeg posjeda**. Toolkit je čuva na vašem vlastitom računalu:

| Platforma | Lokacija |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | unutar instalacijske mape |
| Docker | mapa `./data` pokraj `docker-compose.yml` |
| Home Assistant | trajna mapa podataka dodatka |

> 🔒 **Nikad ne lijepite sirove podatke karte ili GPS-a u javnu prijavu problema, objavu na forumu ili komentar na Facebooku.**
> To je lokacija vašeg doma. Pogledajte
> **[Prijava pogrešaka i sigurnost](Reporting-Bugs-and-Security-hr)**.

## Poravnavanje satelitske snimke 🧰

Satelitske snimke obično su pomaknute za nekoliko stopa (oko metar), zbog čega vaše zone izgledaju pogrešno čak
i kad su savršene. Na karti kliknite **🔓 Otključaj snimke**, povlačite **sliku** dok
se ne poklopi s vašim stvarnim zonama, a zatim je ponovno zaključajte.

**Vaše se zone nikad ne pomiču — pomiče se samo pozadinska slika.** Poravnanje se pamti za svaku
lokaciju i pružatelja snimaka, zajedničko svim kosilicama na toj lokaciji; uz dvije ili više RTK baza svaka baza ima vlastito
(**Postavke → Više RTK baza → Poravnaj snimke**).


### 🗺️ Nazivi cesta na satelitskoj karti *(v1.46)*

Kad su **Satelit** i **Ulična karta** oboje uključeni, dobivate hibridni prikaz: ceste i nazivi mjesta
iscrtani su preko zračne snimke, pa vidite travnjak i još uvijek razlikujete ceste. Kad je
satelit isključen, Ulična karta je pozadina kao i prije. Kad su oboje isključeni, dobivate jednobojnu pozadinu koja
radi potpuno izvan mreže.

Oznake nikad ne pomiče **🔓 poravnanje snimaka** — ono pomiče *sliku* da se poklopi s vašim
zonama, a oznake su već na pravom mjestu.


## Sigurnost s više kosilica 🔒

Karta svake kosilice drži se strogo odvojeno. **Nijedna promjena karte i nijedna košnja ne mogu se poslati dok
ne stigne vlastita karta uživo te kosilice** — pa naredba nikad ne može djelovati na kartu druge kosilice, zbog čega
bi robot mogao izgubiti svoj položaj.

Od v1.46.2 područje karte više nije prazno dok se to događa. Vaša **posljednja spremljena karta za ovu
kosilicu** iscrtava se odmah, s oznakom *„Prikazuje se karta s vašeg Lymow računa (očitano prije …) — promjene su zaključane dok kosilica ne pošalje svoju.”*,
i zamjenjuje se čim stigne karta uživo. Sve radnje na karti ostaju zaključane do tada, točno kao i prije — možete gledati, ali ne možete ništa mijenjati niti
pokrenuti košnju na karti koju kosilica nije potvrdila.

Ako se taj prijenos prekine, Toolkit sada **sam ponovno traži kartu** umjesto da neograničeno stoji na
„Učitavanje trenutne karte ove kosilice…”. To se stanje prije najčešće pojavljivalo odmah nakon
ažuriranja, a za izlazak iz njega trebalo je otvoriti službenu aplikaciju.
