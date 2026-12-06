🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt) · [🇨🇳 简体中文](Fleet-Mode-zh) · [🇵🇱 Polski](Fleet-Mode-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Fleet-Mode-sl) · [🇳🇴 Norsk bokmål](Fleet-Mode-nb) · [🇲🇾 Bahasa Melayu](Fleet-Mode-ms) · [🇮🇳 தமிழ்](Fleet-Mode-ta)

# Način flote

Način flote upravlja s **dvije ili više kosilica kao jednom**. Zbog njega postoji v2. Za sve ovdje potreban je prekidač 🚜 u
zaglavlju, koji se pojavljuje samo kad vaš Lymow račun ima više od jedne kosilice.

## Prekidač

🚜 u zaglavlju. **Uključeno:** svaka kosilica na odabranoj lokaciji prikazuje se na jednoj karti, a kontrole košnje djeluju na
flotu. **Isključeno:** Toolkit za jednu kosilicu točno kao prije, s odabirom kosilice u zaglavlju. Izbor se
pamti na poslužitelju, pa ostaje nakon ponovnog pokretanja, u drugim preglednicima i nakon ažuriranja.

## Lokacije

**Postavke → Lokacije.** Izradite imenovana mjesta („Kuća“, „Najam“) i svaku kosilicu dodijelite jednom od njih. Odabir kosilice
u zaglavlju u Načinu flote postaje **odabir lokacije**: karta, kamere, odabiri flote i svaki
odabir kosilice prikazuju samo kosilice te lokacije. „Sve lokacije“ prikazuje svaku kosilicu. Kosilica koju niste dodijelili
prikazuje se samo pod „Sve lokacije“.

**Postavke → Vremenska zona → Vremenske zone lokacija:** svaka lokacija može imati vlastitu zonu. Zakazane košnje, noćno
svjetlo i rasporedi službene aplikacije za kosilice na tom mjestu rade prema njoj. Ostavite lokaciju na „Vremenska zona Toolkita“
da biste koristili zonu iznad; bez ijedne lokacije ta jedna zona vrijedi za svaku kosilicu.

## Karta flote

Zone svake kosilice na jednoj karti, obris svake kosilice u **vlastitoj boji**, uz njezin položaj uživo tijekom košnje ili
njezinu stanicu u mirovanju. Karta se pri otvaranju zumira tako da obuhvati lokaciju. Slojevi koje uključite — pokošeno područje,
svježina, toplinska karta preciznosti, toplinska karta veze — iscrtavaju se za svaku kosilicu. Pokošeno područje i svježina dolaze iz
vlastite povijesti u oblaku svake kosilice, pa svaka instalacija prikazuje istu sliku.

**Boje kosilica:** točka pokraj imena kosilice u sažetku služi za odabir boje. Boja koju već koristi druga kosilica
odbija se. Boja se sprema na poslužitelju i koristi se na karti, u legendi, kalendaru i mreži
kamera.

**Oznaka stanja** iznad karte broji flotu: „1 Košnja · 1 Punjenje · 0 Pauzirano“, plus Čekanje, Povratak na stanicu,
Kvar ili Daljinski kad je neka kosilica u tom stanju.

## Kontrole košnje u Načinu flote

Plutajuća traka ostaje. Mijenja se kamo naredba odlazi:

- **Pokreni košnju:** gumb Pokreni košnju uvijek je na traci, čak i dok je neka druga kosilica vani na košnji ili pauzirana, pa
  kosilice možete slati jednu po jednu. Odaberite zone na karti flote — bilo koje kosilice — i svaka se zona šalje
  kosilici kojoj pripada. Ništa odabrano = vi birate koje kosilice kose sve svoje zone. U oba slučaja odabir nudi
  samo kosilice koje mogu odmah započeti — ona koja već kosi, ide prema stanici ili drži
  nedovršenu košnju za nastavak nije na popisu.
- **Tko kosi što** *(v2.15.0)*: kad odabrane zone leže na karti više kosilica, Pokreni košnju otvara **Pokreni košnju — tko
  kosi što**: jedan redak po dijelu travnjaka s kosilicom koja ga kosi (vlastita kosilica kad je slobodna; zauzeta kosilica ne može se
  odabrati) i **Zatim**, neobavezni **drugi prolaz** druge kosilice preko istog tla — na primjer najprije Lymow One,
  zatim Lymow One Plus. Drugi prolaz počinje čim prva kosilica javi da je ta zona dovršena; čeka dok je ta kosilica
  zauzeta ili u svojim satima Ne ometaj, a odbacuje se, uz redak u zapisniku događaja, ako prva košnja završi prije
  dovršetka zone ili nakon jednog dana.
- **Pauziraj, Nastavi, Na stanicu, Otkaži zadatak, Poništi kvar:** otvara se odabir s popisom **samo onih kosilica na koje se radnja
  trenutno odnosi** — kosilice koje kose za Pauziraj, pauzirane za Nastavi, one s kvarom za Poništi kvar. Dodirnite za odabir,
  potvrdite. Pauzirana kosilica uvijek dobiva gumb **Nastavi**, na svakoj stranici, čak i dok druga kosilica kosi.
- Kosilici koja se puni s **nedovršenom košnjom** nudi se **Nastavi**, nikad Pokreni košnju (Pokretanje bi odbacilo
  ostatak košnje). Na stanicu je skriveno dok se kosilica vraća na stanicu, puni ili je napunjena.
- **Višestruki prolaz** u Načinu flote: odaberite zone, postavite prolaze, Pokreni — svaka kosilica izvodi vlastiti višestruki prolaz sa svojim
  zonama.

Svaka naredba koju flota pošalje bilježi se u zapisniku događaja te kosilice: „🧹 Poništavanje kvara poslano — iz odabira flote“.

## Kartice po kosilici

U Načinu flote kartice **Daljinski**, **Napredni podaci** i **Postavke** na vrhu dobivaju odabir **Kosilica** s popisom
kosilica na odabranoj lokaciji. Odaberite kosilicu i sve na kartici ponovno se učitava za nju: Daljinski ponovno spaja svoju
vezu i kameru, Napredni podaci ponovno učitavaju svaki zapisnik i ploču, Postavke ponovno učitavaju svoje odjeljke po kosilici (Upozorenja i
pogreške, Napuni i nastavi, Opcije košnje, Karte). Promjena lokacije u zaglavlju ponovno puni odabire i premješta svaku karticu
na kosilicu na toj lokaciji.

## Kalendar

Kalendar navodi zone svake kosilice. Odaberite zone bilo koje kosilice — svaka kosilica izvodi svoje — ili zakažite „sve
zone“ za svaku kosilicu na lokaciji. Raspored se sprema po kosilici (po jedna kopija za svaku, međusobno povezane), pa
Omogući / onemogući, ▶ Sada, Preskoči i Izbriši djeluju na kopiju svake kosilice. Odabiri na više karata također se grupiraju po kosilici.

## Kamere

- **Odabir kamere:** kamera na karti ima padajući izbornik kosilica — usmjerite je na bilo koju kosilicu.
- **Mreža kamera:** 📷 na karti u Načinu flote odjednom otvara kameru svake kosilice. Dodirnite sliku da biste vidjeli samo
  tu kameru na cijelom zaslonu (ostali prijenosi se zaustavljaju); ⊞ Mreža vraća mrežu i ponovno ih pokreće. Svaka pločica ima
  vlastitu vezu **Auto / WiFi / 4G** (jedna postavka po kosilici, zajednička s karticom Daljinski i kamerom u Pregledu, spremljena na poslužitelju), crveni **✕** za uklanjanje prijenosa, prekidač **Ostavi uključeno** (ta
  kamera ostaje uživo kad je stranica u pozadini; ostale se zaustavljaju i ponovno pokreću kad se vratite), tipku
  svjetla, oznaku telemetrije i vlastite gumbe zadataka kosilice.
- **Izvan doma** (veza izvan doma, Nabu Casa) svaka pločica odmah koristi relej Toolkita umjesto da pokušava
  izravnu vezu koja ne može proći kroz tunel (v2.1.8) — slike stižu za nekoliko sekundi, a ne nakon pola minute.
- **Telefoni:** mreža ima jedan stupac uspravno i dva stupca položeno; povucite za ostale. Cijeli zaslon je
  **samo položeno**: dodirnite ⛶ uspravno i slika se prikazuje položeno dok ne okrenete telefon; vratite ga
  uspravno i cijeli zaslon završava.
- 4G prijenosi koriste podatkovni paket same kosilice. Na strani Toolkita nema ograničenja — svaka pločica odlučuje sama.

## Spremanje i slanje postavki košnje

U Načinu flote **Spremi** bez ikakvog odabira ide u **sve zone svake kosilice na karti**; s odabranim zonama
pita **Odabrane zone** ili **Sve zone**, a postavke svake zone idu kosilici kojoj ona pripada *(v2.10.3)*.
**Postavke → Pošalji drugim kosilicama** šalje postavke košnje prikazane u Pregledu u sve zone kosilica koje odaberete
(na početku je odabrana svaka kosilica) jednim gumbom, **Pošalji u sve zone**. Zapis svake kosilice ponovno se čita i
potvrđuje u njezinu zapisniku događaja. **Pokreni košnju** bez ikakvog odabira i dalje prvo pita koje kosilice, pa možete pokositi sve zone
samo jedne.

## Upozorenja i pogreške (po kosilici)

**Auto-nastavak nakon zaustavljanja** sada radi samostalno. Kvar zaustavlja kosilicu, Toolkit čeka vašu odgodu, poništava
kvar i šalje Nastavi, najviše onoliko puta koliko je zadano u **Pokušaji**. Na popisu kvarova možete **isključiti
kvar** (kosilica tada čeka vas) ili mu dati vlastiti broj pokušaja. **Omogući sigurnosnu auto-pauzu** određuje samo
hoće li Toolkit sam zaustaviti kosilicu kad se tijekom košnje pojavi kvar ili otpor. Svaki se kvar bilježi po
imenu, bez obzira na prekidače, zajedno s onim što je Toolkit poduzeo.
