🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt) · [🇨🇳 简体中文](Install-Home-Assistant-zh) · [🇵🇱 Polski](Install-Home-Assistant-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Install-Home-Assistant-sl) · [🇳🇴 Norsk bokmål](Install-Home-Assistant-nb) · [🇲🇾 Bahasa Melayu](Install-Home-Assistant-ms) · [🇮🇳 தமிழ்](Install-Home-Assistant-ta)

# Instalacija aplikacije za Home Assistant (dodatak)

Cijela nadzorna ploča Toolkita, pokrenuta kao aplikacija u Home Assistantu. To je za nju odlično mjesto:
Home Assistant uvijek radi, pa raspoređivanje, sigurnosne zaštite i bilježenje povijesti rade
neprekidno, danju i noću.

> **Potreban vam je Home Assistant OS ili Supervised.** Aplikacije (dodaci) ne postoje na **HA Container**
> ni na **HA Core** — na njima umjesto toga upotrijebite paket **[Docker](Install-Docker-hr)**. To je ista
> aplikacija.

> ### 📛 „Dodaci” se sada zovu „Aplikacije”
> Home Assistant **2026.2** (veljača 2026.) preimenovao je **Dodatke** (Add-ons) u **Aplikacije** (Apps) posvuda u
> sučelju. U načinu na koji rade ništa se nije promijenilo — samo nazivi. Ova stranica koristi nove
> nazive, sa starima u zagradama. Ako je vaš Home Assistant stariji od 2026.2, tražite
> **Dodaci** i **Trgovina dodataka** gdje god ispod vidite **Aplikacije** i **Trgovina aplikacija**.


> **Dolazite s dodatka v2 Beta?** Beta repozitorij se zatvara. Dodajte službeni repozitorij ispod, instalirajte
> **Lymow Toolkit** iz njega, zatim zaustavite i deinstalirajte beta dodatak. To je zaseban dodatak s vlastitim podacima, pa
> se jednom prijavite u službenom — istodobno pokrećite samo jedan od njih (oba koriste mrežu domaćina).

## 1. Dodajte repozitorij

1. U Home Assistantu idite na **Postavke → Aplikacije**, zatim odaberite **Instaliraj aplikaciju**.
   *(Prije 2026.2: **Postavke → Dodaci → Trgovina dodataka**.)*
2. Otvorite izbornik **⋮** (gore desno) → **Repozitoriji**.
3. Zalijepite ovaj URL i kliknite **Dodaj**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-downloads
   ```

**Prečac:** [**otvorite trgovinu aplikacija na vlastitom Home Assistantu**](https://my.home-assistant.io/redirect/supervisor_store/)
— ta poveznica sama pronalazi adresu vaše instance, pa ne morate upisivati nikakvu adresu. Također
nastavlja raditi kad Home Assistant premjesti stvari, a upravo se to dogodilo u
2026.2. Zatim nastavite od 2. koraka iznad.

## 2. Instalirajte

Pronađite **Lymow Toolkit** na popisu trgovine — osvježite stranicu ako se ne pojavi odmah —
i kliknite **Instaliraj**.

Aplikacija se **preuzima gotova za vaše računalo** (od v2.1.7 više se ne gradi na
uređaju), pa prva instalacija uz dobru vezu traje minutu-dvije. Home Assistant pri svakom ažuriranju uklanja
sliku prethodne verzije. Podržane arhitekture: `amd64`, `aarch64`, `armv7`.

## 3. Pokrenite je i otvorite

Kliknite **Pokreni**, zatim **Otvori web-sučelje** i prijavite se svojim Lymow računom.

**„Prijava putem Googlea”** i **„Prijava putem Applea”** ovdje rade bez dodatnog postavljanja — otvaraju
preglednik na uređaju izravno unutar nadzorne ploče (aplikacija za to sadrži Chromium), ondje se prijavite u Google
ili Apple i prijava se dovrši sama. Bez kopiranja i lijepljenja. Za Apple upotrijebite e-poštu i lozinku Apple računa
te 6-znamenkasti kod. Zatim pogledajte **[Prvo pokretanje i prijava](First-Run-and-Sign-In-hr)**.

> **Na slabijem sustavu Home Assistant** (stariji Raspberry Pi, mali VM) prijava putem Googlea ili Applea
> može biti **spora ili otežana** — na uređaju pokreće pravi preglednik, a malo memorije ili spor disk
> mogu ga usporiti. Računalo, Mac ili brži uređaj s tim se lako nose. Ako se prijava putem Googlea
> na malom uređaju ne pojavi, umjesto toga se **prijavite e-poštom i lozinkom** — za to ne treba ništa od
> tog preglednika.

> **Prvo postavljanje nakon ažuriranja na v1.50.0** (izdanje koje je dodalo ploču na bočnoj traci): ako
> ploča ili entiteti vaše kosilice odmah nakon ažuriranja izgledaju pogrešno, otvorite **Postavke → Home
> Assistant → Home Assistant i automatizacije**, isključite **Omogući Home Assistant i automatizacije** uz označeno **uređaji kosilica i njihovi entiteti** i **nadzorne ploče i područje Lawn**, zatim ga ponovno uključite — i **ponovite to
> nekoliko puta ako treba** dok se sve ne pojavi ispravno. To je jednokratno usklađivanje nakon promjene na ingress,
> a ne kvar vaše kosilice.

## Korisno je znati

- **Dva ulaza, oba aktivna.** Od **v1.50.0** Toolkit se pojavljuje na bočnoj traci Home Assistanta
  (ingress): kliknite ga i otvara se unutar HA-a, uz vašu prijavu u Home Assistant — bez porta, bez druge
  lozinke, i radi preko udaljenog pristupa Nabu Casa. Izravna adresa ispod i dalje radi
  točno kao prije, a treba vam još za jedno: QR poveznicu za telefon (telefon koji je skenira
  nije unutar Home Assistanta). Stari zasebni entitet kamere ukinut je od v1.50.2 — kamera uživo
  nalazi se na ploči Toolkita, a ažuriranje umjesto vas uklanja stari entitet.

- **Port 8787.** Aplikacija radi na vlastitoj mreži domaćina Home Assistanta, pa sve na vašem
  LAN-u može izravno doći do `http://<home-assistant-ip>:8787` — zbog čega pristup s telefona
  radi odmah. Ako neka druga aplikacija već koristi 8787, Toolkit uzima sljedeći slobodni port i zadržava ga, a njegove
  poveznice prikazuju stvarni *(v2.9)*. Ploča u Home Assistantu dobiva vlastiti port od Supervisora. Slika WiFi kamere
  za preglednik na običnoj `http://` stranici prolazi istom mrežom na portovima **18788-18799** (UDP + TCP);
  na Home Assistant OS-u ne treba ništa otvarati.
- **Ostavite je pokrenutom.** *Pokreni pri pokretanju sustava* (Start on boot) uključeno je prema zadanom. Zakazane košnje i automatski
  oporavak od kvarova izvode se iz aplikacije, pa ako je zaustavljena, ne događaju se.
- **Vaši podaci ostaju.** Prijava, postavke i sigurnosne kopije karata nalaze se u trajnoj mapi
  podataka aplikacije i preživljavaju svako ažuriranje i ponovnu izgradnju.
- **Želite i entitete?** Ova aplikacija je nadzorna ploča Toolkita. Toolkit *također* može objaviti vašu
  kosilicu u Home Assistant kao uređaj s oko 70 entiteta i gumba te vam izraditi
  nadzornu ploču za nju — pogledajte **[Vaša kosilica u Home Assistantu](Home-Assistant-Entities-hr)**. To
  radi bez obzira na to radi li Toolkit kao ova aplikacija ili na bilo kojem drugom računalu.
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** je još jedan put do
  entiteta; sve to može raditi istodobno, uz jedno upozorenje u nastavku.

> ### ⚠️ Jedna veza po Lymow računu
> Lymow oblak dopušta **jednu vezu po računu**. Ako su službena aplikacija za telefon, druga
> instalacija Toolkita (recimo NAS *i* ova aplikacija) ili neka druga integracija prijavljene
> istodobno, naizmjence izbacuju jedna drugu s mreže. Toolkit to prepoznaje i to jasno kaže
> u zaglavlju („druga aplikacija koristi ovaj račun”) umjesto da se bori za
> vezu — ali rješenje je pokretati **jedan** Toolkit i zatvoriti službenu aplikaciju kad je
> ne koristite. Pogledajte **[Rješavanje problema](Troubleshooting-hr)**.

## Automatska ažuriranja

Home Assistant prikazuje gumb **Ažuriraj** na stranici dodatka kad izađe nova verzija, a
Toolkit prikazuje ⚠️ u vlastitom zaglavlju.

Da biste ažurirali bez pritiskanja ičega, uključite **Automatsko ažuriranje** (Auto update) na stranici dodatka. **Watchdog**,
pokraj njega, ponovno pokreće dodatak ako se ikad zaustavi — vrijedi ga imati uključenog za kosilicu koju nadzirete.
**v2.8.1 jednom uključuje oba** umjesto vas (Home Assistant potvrđuje promjenu), a kartica Ažuriranja
u Toolkitu prikazuje oba prekidača kako biste ih mogli ponovno isključiti.

Ažuriranjima dodataka upravlja Supervisor, koji ih već zna sigurno izvesti, pa se Toolkit
ovdje ne pokušava sam ažurirati.

## Ažuriranje

Kad izađe nova verzija Toolkita, Home Assistant prikazuje gumb **Ažuriraj** na
stranici aplikacije. Kliknite ga — vaša prijava, postavke i sigurnosne kopije ostaju sačuvane.

## Deinstalacija

Stranica aplikacije → **Deinstaliraj**. Time se uklanjaju aplikacija i njezini podaci. Da biste prestali pratiti i
repozitorij: **⋮ → Repozitoriji** → uklonite URL.

## Problemi?

- **Toolkit se ne pojavljuje u trgovini** → osvježite stranicu, zatim ponovno učitajte preglednik. Provjerite
  je li URL repozitorija dodan točno kao gore.
- **Instalacija ili ažuriranje ne uspijeva tijekom preuzimanja** → uobičajeni je uzrok spora ili prekinuta veza.
  Pokušajte ponovno i u zapisniku aplikacije provjerite stvarnu pogrešku.
- **Provjera ažuriranja ne prikazuje ništa, a stranice Pohrana ili Zapisnici samog Home Assistanta ne otvaraju se**
  → disk Home Assistanta vjerojatno je pun: Home Assistant odbija ažuriranja dodataka kad je slobodno manje od 2 GB.
  Otvorite Toolkit i pogledajte **Napredni podaci → Računalo s Toolkitom**, gdje se prikazuje slobodni prostor na
  tom disku. Verzije prije v2.1.7 ostavljale su po jednu sliku iza svakog ažuriranja; uklonite ih jednom iz
  konzole Home Assistanta (`login`, zatim `docker image prune -a -f`), a zatim ponovno pokrenite Home Assistant.
- **Web-sučelje se ne otvara** → provjerite je li aplikacija **pokrenuta** (Started), zatim pogledajte njezinu karticu **Zapisnik** (Log).

Više u odjeljku **[Rješavanje problema](Troubleshooting-hr)**.
