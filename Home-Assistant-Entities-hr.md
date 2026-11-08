🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt) · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · [🇵🇱 Polski](Home-Assistant-Entities-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Vaša kosilica u Home Assistantu

Ovdje dvije različite stvari nose naziv „Home Assistant” i vrijedi znati koju želite:

| | Što je to |
|---|---|
| **[Aplikacija (dodatak)](Install-Home-Assistant-hr)** | Cijela nadzorna ploča Toolkita, pokrenuta na vašem Home Assistant računalu. |
| **Ova stranica** | Objavljuje vašu kosilicu **u** Home Assistant kao uređaj s entitetima na kojima možete graditi automatizacije. |

Rade zajedno, a svaku možete koristiti i samostalno. Ova stranica govori o drugoj.

---

> **Nemate Home Assistant?** Iste obavijesti stižu na vaš telefon bez aplikacije i bez Home Assistanta:
> **[Push obavijesti](Push-Notifications-hr)**. Jedan po jedan kanal — uključivanje jednog isključuje drugi.

## Što dobivate

Uređaj s oko **70 entiteta**: baterija, status i pogreške, RTK fiks, preciznost, sateliti i starost korekcija, WiFi ili 4G s jačinom signala, visina košnje, brzina noževa i brzina vožnje, površina, vrijeme i napredak sesije, ukupni zbrojevi, popis karata, firmver i serijski brojevi.

**RTK fix** je procjena Toolkita, a ne sirova oznaka: oznaka pozicioniranja kosilice, podignuta svježim očitanjem samog RTK prijemnika kad ono kaže Fiksno ili Plutajuće — ista vrijednost prema kojoj prosuđuje zaštita preciznosti (v2.2.2). Sirova oznaka i dalje postoji kao **Position quality**.

Dva najkorisnija su **Current zone** (trenutačna zona) i **Current channel** (trenutačni kanal). Kosilica ne javlja ni jedno ni drugo — Toolkit ih izračunava iz njezina položaja na vašoj karti. Gdje se zone preklapaju, Current zone je zona koja se kosi — zona koju je pokrenuta košnja odabrala i još nije dovršila — a ne bilo koji poligon u kojem se kosilica slučajno nalazi. Uključivanje **In dock channel** (u kanalu stanice) čist je okidač za garažna vrata, puno bolji od nagađanja samo prema statusu.

Uključivanje **Dopusti Home Assistantu upravljanje kosilicom** dodaje entitet kosilice (pokretanje, pauza, stanica), Dock (keep task), Dock & cancel task, Cancel task, Clear error, Self-check i prekidač za svjetla, kako bi vaše automatizacije i gumbi na obavijestima mogli djelovati na kosilicu. Pri uključivanju pita treba li kosilica ostati stalno povezana s oblakom ili samo odgovarati na naredbe *(v2.8.6)* — pogledajte **Ostani stalno povezan** u **[Postavke](Settings-Tab-hr)**. Daljinska vožnja nije entitet Home Assistanta: to je vlastiti daljinski prikaz Toolkita na nadzornoj ploči. **Vraćanje na tvorničke postavke nikad nije izloženo.**

> Od v1.50.2 više nema zasebnog entiteta kamere ni prekidača Kamera — kamera uživo nalazi se u
> kartici daljinskog upravljanja na nadzornoj ploči (vlastita kartica Daljinski Toolkita, ugrađena ispod). Ako ste imali stari
> entitet kamere, ažuriranje ga uklanja umjesto vas.

---

## Nazivi entiteta

Entiteti kosilice nazvani su po kosilici: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`, `lawn_mower.johnny_5_mower` (razmaci postaju podvlake). Novi entiteti sami dobivaju takve nazive. Entiteti koje ste već imali zadržavaju stare nazive (poput `sensor.device_3ee0c0ecf1e4_battery`) dok ih ne preimenujete u **Postavke → Home Assistant → Nazivi entiteta**:

| | |
|---|---|
| **Pretpregled** | Prikazuje stari i novi naziv svakog entiteta, automatizacije, skripte, scene i nadzorne ploče koje bi se ažurirale te sve što se mora promijeniti ručno. Ne mijenja ništa. |
| **Preimenuj sada** | Sprema sigurnosnu kopiju, preimenuje entitete (njihova povijest seli se s njima) i ažurira automatizacije, skripte, scene i nadzorne ploče koje ih koriste. Stavke pohranjene u YAML datotekama navode se uz točnu promjenu koju treba napraviti ručno. |
| **Preuzmi** | Sprema te stavke **kakve su sada** ili **s ID-ovima prema nazivu kosilice**, a ispod je popis svih starih i novih naziva za traženje i zamjenu. |
| **Vrati / Ažuriraj** | Vraća preuzetu (ili uređenu) datoteku u Home Assistant, nakon što sigurnosno kopira ono što zamjenjuje. |

Isključivanje **Omogući Home Assistant i automatizacije** najprije sprema istu sigurnosnu kopiju; uključivanje imenuje entitete po kosilici i ažurira ono što ih koristi.

## Uključivanje

**Postavke → Home Assistant** ima dva okvira, svaki s vlastitim prekidačem. **Obavijesti na telefon** su na vrhu i ne trebaju ništa drugo. **Home Assistant i automatizacije** nalazi se ispod: jedan prekidač, **Omogući Home Assistant i automatizacije**.

Home Assistant s ovakvim uređajima komunicira preko MQTT-a, pa mu treba broker: dodatak **Mosquitto broker**.

- **Na Home Assistant dodatku:** ako Mosquitto još nije instaliran, iznad prekidača nalazi se gumb **Instaliraj Mosquitto** koji otvara stranicu dodatka u novom prozoru; prekidač ostaje siv dok Mosquitto ne radi, a zatim se sam aktivira bez osvježavanja. Kad je uključen, dodatak preuzima prijavu za broker od Supervisora Home Assistanta te sam dodaje MQTT integraciju, područje Lawn i nadzornu ploču. Bez adrese, bez lozinke, bez pristupnog tokena. Ako Mosquitto kasnije prestane raditi, postavljanje vam kaže da ga pokrenete (ili instalirate) u Postavke → Dodaci → Mosquitto broker — Home Assistant ne dopušta dodatku da pokreće druge dodatke *(v2.8.1)*.
- **Na Windowsu, Dockeru, Linuxu ili macOS-u:** otvorite **Adresa Home Assistanta i pristupni token (obavezno izvan dodatka)** iznad prekidača i najprije ih unesite (token dobivate u svom Home Assistant profilu → Sigurnost → Dugotrajni pristupni tokeni). Prekidač zatim sve postavlja, a Mosquitto instalira i pokreće pomoću tog tokena ako vaš Home Assistant ima dodatke.

**Prije uključivanja** Toolkit traži sve što bi se moglo sukobiti i traži da potvrdite: integraciju Lymow-HA (ona i Toolkit dijele jednu Lymow vezu s oblakom i međusobno se izbacuju), automatizacije koje se već pozivaju na Lymow, MQTT integraciju usmjerenu na drugi broker — i prethodnu instalaciju Toolkita, čiji se uređaji kosilica, nadzorne ploče i područje Lawn ponovno koriste na istom mjestu, a njezine stare prijave za broker uklanjaju se.

**Sam se popravlja.** Pri svakom pokretanju, čim je kosilica aktivna, Toolkit provjerava odgovara li Home Assistant, prihvaća li broker spremljenu prijavu i jesu li entiteti kosilice prisutni, te sam ponovno pokreće postavljanje ako nešto nije u redu. Jedino što ne može popraviti jest token koji Home Assistant odbija: ploča to kaže i traži novi. Nikad ne morate brisati podatke i počinjati ispočetka.

## Nadzorna ploča koju gradi

Jedna nadzorna ploča po kosilici, nazvana po kosilici: redak za brzi pregled s baterijom, statusom i pogreškama, a ispod njega vlastiti **daljinski prikaz** Toolkita — kamera uživo i joystick — ugrađen iz Toolkita. Ništa drugo: daljinska vožnja ne obavlja se preko entiteta Home Assistanta i nema gumba za vožnju, kartice „Where it is” ni kartice „Controls”. Svaki je entitet i dalje na stranici uređaja kosilice i u Pregledu za vaše automatizacije.

Na Windowsu, Dockeru, Linuxu i macOS-u nadzorna ploča nalazi se na bočnoj traci Home Assistanta s ikonom robota. Na dodatku je stavka bočne trake sam Toolkit, pa se do nadzorne ploče dolazi iz Pregleda ili preko njezine adrese.

## Obavijesti na telefon

**Postavke → Home Assistant → Obavijesti na telefon** — vlastiti okvir s vlastitim prekidačem (v1.60.2). **Ne** treba Omogući Home Assistant i automatizacije, broker ni ikakvo postavljanje: obavijesti idu kroz sam Home Assistant, na svaki telefon koji ima aplikaciju Home Assistant Companion. Na dodatku uopće nema ničega za postaviti; na Windowsu, Dockeru ili Linuxu koristi adresu Home Assistanta i pristupni token iz okvira Home Assistant i automatizacije ispod.

Poruke su namjerno kratke — telefon prikazuje naziv kosilice kao naslov, a tekst kaže što radi:

| Košnja | Stanica i punjenje | Problemi | Radnje Toolkita |
|---|---|---|---|
| Košnja pokrenuta: Prednji, Stražnji travnjak | Povratak na stanicu radi punjenja — preostali zadatak | Pogreška: motor noževa zaustavljen | Raspored Radnim danima nije uspio: … |
| Nastavljanje zadatka: Stražnji travnjak | Povratak na stanicu radi punjenja — zadatak dovršen | ZAUSTAVLJANJE U NUŽDI | Raspored Radnim danima preskočen: … |
| Zona dovršena: Stražnji travnjak | Potpuno napunjena | Pogreška očišćena | Toolkit ažuriran na 1.60.2 |
| Zadatak dovršen: 3 zone, 412 m², 58 min (41 %) | Zaustavljena u dvorištu | Zaglavljena u Stražnji travnjak | Ažuriranje Toolkita nije uspjelo |
| Zadatak otkazan / Zadatak završen na 41 % — nedovršen | | Podignuta | Treba vas: auto-nastavak je odustao |
| Pauzirano u Stražnji travnjak / Pauzirano: RTK slab | | Izvan mreže / Ponovno na mreži | PAUZA NIJE POTVRĐENA, i dalje Košnja |
| | | Zaključavanje geo-ograde | Sigurnosna zaštita RTK preciznost nije uspjela |
| | | Kvar punjenja | Sigurnosno zaustavljanje: … |
| | | Poruka kosilice #15 | Prolaz 1 od 2 gotov / Višestruki prolaz zaustavljen: … |
| | | | Ponovno se prijavite u Lymow |
| | | | Košnja otkazana: nije je pokrenuo Toolkit |

Uzrok i posljedica jedna su obavijest: kad Toolkit pauzira kosilicu zbog RTK preciznosti ili izgubljene veze s bazom, redak Pauzirano navodi razlog, a vlastito Pauzirano kosilice trenutak kasnije ne ponavlja se; nastavak koji je pokrenuo Toolkit dolazi u retku Nastavljanje zadatka („Nastavljanje zadatka: Stražnji travnjak, RTK vraćen”). **Nastavljanje zadatka** navodi prvu zonu zadatka koju kosilica nije dovršila — kamo ide, čak i kad kreće sa stanice. **Svaki odlazak na stanicu jedna je
obavijest** *(v2.8.5)*, poslana kad je poznat njegov ishod: „Povratak na stanicu radi punjenja — preostali zadatak” (ili „zadatak preostaje,
neće se sam nastaviti” kad je Napuni i nastavi isključeno, uz „(kiša)” za povratak zbog kiše), „— zadatak dovršen”, „— zadatak
otkazan” ili „— zadatak završen na 41 %”. Pauza za punjenje je ta obavijest, a zatim „Nastavljanje zadatka”; Potpuno napunjena se
za nju ne šalje. Vožnju kući zbog pogreške javlja vlastita obavijest te pogreške. Povratak na stanicu, Na stanici, Kiša i povratak zbog niske baterije i dalje
aktiviraju događaj Home Assistanta, ali se ne šalju na telefon. „Pogreška” čeka deset sekundi na naziv kvara.

**Svaka obavijest ima vlastiti prekidač.** **Odaberite obavijesti…** otvara cijeli popis od 31 poruke — jedan redak po poruci, svaki s prekidačem za uključivanje/isključivanje, točnim tekstom koji će telefon prikazati i gumbom **Test** koji tu jednu poruku odmah šalje na vaše telefone. Sve uključeno / Sve isključeno po grupi, Zadano i okvir za pretraživanje; brojač pokraj gumba pokazuje koliko ih je uključeno. To je jedan popis za cijeli račun, spremljen na Toolkitu, pa svaki preglednik vidi isto. Poruka se šalje samo kad je uključeno Push obavijesti u aplikaciju Home Assistant, njezina grupa uključena i njezin vlastiti prekidač uključen; entitet događaja i dalje se aktivira za svaki događaj. Poruke i njihovi gumbi stižu na jeziku postavljenom u Postavkama. Gumbi **Pauziraj, Nastavi, Na stanicu, Zaustavi i vrati na stanicu, Otkaži zadatak i Očisti pogrešku** nalaze se na obavijesti i koriste isti put naredbi kao gumbi nadzorne ploče, pa trebaju **Dopusti Home Assistantu upravljanje kosilicom**. Svaki događaj također aktivira **entitet događaja** Home Assistanta po kosilici, za vaše vlastite automatizacije i najave na zvučnicima.

Obavijesti ne ovise o zapisniku događaja: šalju se čak i kad je Bilježi događaje isključeno.

---

## Isključivanje

Isključite **Omogući Home Assistant i automatizacije**. Objavljivanje prestaje, a popis vam omogućuje da odaberete što ukloniti: uređaje kosilica i njihove entitete te nadzorne ploče i područje Lawn (oboje zadano označeno). MQTT integracija, njezina prijava i Mosquitto broker nude se samo kad ništa drugo u Home Assistantu ne koristi MQTT i zadano su neoznačeni — tuđi Zigbee most ili senzori nikad ne odlaze s Toolkitom. Na dodatku se sam Mosquitto uklanja u Postavke → Dodaci: Home Assistant ne dopušta dodatku da uklanja druge dodatke, pa popis to i kaže *(v2.8.1)*. Vaše postavke i token se zadržavaju, pa je ponovno uključivanje jedan klik. Isključeno ostaje isključeno, i na dodatku.

## Problemi?

**„Home Assistant already has an MQTT integration…”** — Home Assistant dopušta samo jednu MQTT integraciju, a nijedan entitet vaše kosilice nije stigao kroz onu koju ima, pa je usmjerena na drugi broker. Uklonite je u **Postavke → Uređaji i usluge → MQTT**, zatim isključite **Omogući Home Assistant i automatizacije** i ponovno ga uključite, s neoznačenim uklanjanjima.
Ako ste upravo uključili prijenos podataka, najprije pričekajte nekoliko sekundi i pokušajte ponovno.

**U Home Assistantu se ništa ne pojavljuje** — provjerite je li **Omogući Home Assistant i automatizacije** uključeno i piše li na ploči **Uključeno.** s brojem entiteta. Adresa brokera, korisničko ime i lozinka uobičajeni su krivci.

**Gumbi i prekidači nedostaju** — **Dopusti Home Assistantu upravljanje kosilicom** je isključeno. Dok je isključeno, oni se uopće ne objavljuju, pa u Home Assistantu nema ničega za pronaći.

**„Home Assistant rejected the token”** — tokeni se mogu opozvati i ne prežive neka vraćanja. Stvorite novi i ponovno ga zalijepite.

**„Ovaj Toolkit ne objavljuje: broker nije potvrdio vezu.”** — obično je prijava za broker izbrisana u Home Assistantu. Isključite **Omogući Home Assistant i automatizacije** i ponovno ga uključite, s neoznačenim uklanjanjima: primijetit će da prijava više ne radi, stvoriti novu i ponovno se povezati. Vaš vlastiti broker nikad se ne dira.

Više u **[Rješavanje problema](Troubleshooting-hr)**.
