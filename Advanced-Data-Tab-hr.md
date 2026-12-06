🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt) · [🇨🇳 简体中文](Advanced-Data-Tab-zh) · [🇵🇱 Polski](Advanced-Data-Tab-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Advanced-Data-Tab-sl) · [🇳🇴 Norsk bokmål](Advanced-Data-Tab-nb) · [🇲🇾 Bahasa Melayu](Advanced-Data-Tab-ms) · [🇮🇳 தமிழ்](Advanced-Data-Tab-ta)

# 📜 Kartica Napredni podaci

Sve napredno na jednom mjestu, u sklopivim odjeljcima. Ništa od ovoga nije potrebno za
svakodnevnu košnju — ali ovdje gledate kad nešto pođe po zlu, i upravo to čini
dobru prijavu pogreške.

## Povijest košnje i ukupno od početka 🧰

Vaše dovršene košnje i zbirni podaci: pokošena površina, utrošeno vrijeme, dovršene košnje.

**Preuzmite je.** Odjeljak Povijest košnje ima **Raspon izvoza** — Danas, Ovaj tjedan, Zadnjih 30 dana,
Sve ili vlastiti raspon od/do — s **📋 Kopiraj · ⬇ CSV · ⬇ TXT**. Datoteka je podijeljena u tri dijela:
vaše **Ukupno od početka**, **svaka košnja** u rasponu (datum, zone, površina, %, vrijeme i potrošena baterija) i
**pregled po zonama**. Postavke po zonama su vaše **trenutne** postavke karte, jer kosilica
pamti koje je zone svaka košnja pokosila te njezinu površinu/vrijeme/%, ali ne i postavke koje je tada koristila. Veliki
izvoz **Sve** čita cijelu povijest iz oblaka, pa može potrajati — gumbi prikazuju indikator učitavanja i
ostaju onemogućeni dok datoteka nije spremna, pa je dovoljan jedan dodir.

## Dijagnostika uživo 🧰

- **Status motora i noževa** — problemi s pogonom i noževima koje kosilica prijavljuje, jednostavnim riječima:
  pregrijavanje, blokada/otpor, prejaka struja, zaglavljivanje, podizanje/nagib. Ovdje su i temperatura motora i struja koju vuče;
  velika struja znači da se motor s nečim bori.
- **Računalo s Toolkitom** — slobodan prostor na pogonu na kojem su podaci Toolkita, uživo. Postaje crveno
  ispod 2 GB: na Home Assistantu to je točka u kojoj se ažuriranja dodataka prestaju nuditi, a
  baza podataka može otkazati. Ova se ploča otvara i kad se vlastita stranica Pohrana u Home Assistantu ne otvara.
  Također javlja kada je pogon **samo za čitanje** (Linux to radi nakon pogreške diska — pogon možda
  otkazuje): tada se ništa ne može spremiti, a naredbe kosilici i dalje se šalju, ali javljaju da sigurnosna kopija nije zadržana.
- **RTK / GPS** — kvaliteta fiksa (Bez fiksa / Plutajuće / RTK fiksno) kao ocjena Toolkita na temelju oznake
  položaja kosilice i svježeg očitanja samog RTK prijamnika (napomena kaže koje je odlučilo kad se
  ne slažu), vodoravna preciznost u metrima,
  sateliti praćeni po pojasu, omjer signal-šum i starost korekcijskih podataka s
  baze (manje je svježije i bolje).
- **Mreža / mobilna mreža** — na kojoj je vezi kosilica, naziv i signal WiFi mreže, LTE signal, status
  SIM kartice.
- **Sve (sva dekodirana polja)** — svaka vrijednost koju kosilica šalje, neobrađena. Korisno kad vas netko zamoli da provjerite
  nešto određeno.

Zadržite pokazivač iznad **?** pokraj bilo koje vrijednosti za objašnjenje jednostavnim riječima.

## 🔋 Baterija i punjenje *(v1.46, preuređeno u v1.49)*

Baterija radi tri različite stvari, a do v1.49 ovaj je zapisnik vidio samo jednu od njih. Znao je
puni li se kosilica, pa je **sve ostalo bilježeno kao stajanje na stanici** — uključujući
dovršene košnje. Vožnja koja je u dva sata potrošila 63 % baterije pojavila se kao *„Na stanici, ne
puni se — 99 % → 36 %”*, a sa sobom je povukla i brojku pražnjenja na parkiranju.

Košnja, punjenje i stajanje na stanici sada su tri odvojene stvari.

**Košnja** — jedan odlazak sa stanice, od izlaska do povratka, uključujući vožnju kući
i svaku daljinsku vožnju. Prikazuje koliko je taj odlazak stajao: potrošenu bateriju po satu i **koliko je travnjaka
time pokošeno**, u vašim jedinicama. Taj posljednji broj valja pratiti tijekom sezone — kad pada pokošena površina po postotku
baterije, tako se otkrivaju tupi noževi, gusta trava ili baterija koja stari, prije nego što vas
iznenade.

**Punjenje** — jedno punjenje, od postotka s kojim je kosilica stigla na stanicu do punog, u jednom retku. Lymow
na stanici ne napuni se do kraja i stane: spusti se nekoliko posto, ponovno se dopuni i
to ponavlja, često desetke puta dnevno. Pravo punjenje raspoređeno je kroz mnogo takvih ciklusa, pa se oni
ponovno spajaju — zajedno s prazninama, jer je i to vrijeme dio trajanja punjenja. Malo dopunjavanje
već pune baterije ne računa se kao punjenje.

**Na stanici** — sporo pražnjenje dok je parkirana, mjereno samo iz vremena stvarno provedenog na parkiranju.

Ispod toga potpuna povijest spajanja i odspajanja čuva se točno kao prije, jer upravo ona
čini kvar punjenja čitljivim: svaki kvar koji je kosilica prijavila u tom trenutku prikazan je u njegovu retku,
pa *„opet pogreška 51”* postaje *„pogreška 51 nakon što se punila četrdeset minuta”*.

Počinje sažetkom zadnjeg dana jednostavnim riječima, na primjer:

> Košnja je trošila oko 27 % baterije na sat u 2 vožnje. Punjenje je trajalo oko 1,2 sata da
> vrati 63 %. Parkirana na stanici gubi oko 3 % na sat. Kvar je prijavljen dvaput tijekom punjenja:
> Punjenje nije otkriveno.

Retci zabilježeni **prije v1.49** ostavljeni su kakvi jesu i ne ulaze ni u jednu brojku — ne mogu
reći što su od to dvoje bili, a nagađanje bi košnju vratilo u brojku za stanicu. Isključivanje i ponovno uključivanje opcije
**Bilježi punjenje** pokreće čist zapisnik.

Jedan redak po **promjeni** stanja punjenja, nikad jedan po očitanju, pa kosilica parkirana tjedan dana ne
puni datoteku. Bilježenje je zadano uključeno: čita podatke koje kosilica već šalje, pa ne dodaje
promet prema oblaku. Postoji prekidač za zaustavljanje novih redaka i 🗑 za brisanje povijesti.

## ☁️ Promet prema oblaku 🧰 *(v2.8.1)*

Koliko Toolkit razgovara s ovom kosilicom preko Lymow oblaka:

- **Poruke poslane u zadnjih sat vremena.**
- **Način** — što trenutno radi, u jednom retku:
  - **Spava** — odspojeno, ništa se ne šalje, kao službena aplikacija kad je zatvorena; sljedeća Lymowova poruka ga budi.
  - **Zaustavljena** — ništa za bilježenje, ništa se ne šalje; spava unutar minute.
  - **Punjenje** — baterija se očitava svakih 5 minuta za vašu obavijest *Potpuno napunjena*.
  - **Košnja** — jedna poruka svakih 30 sekundi (kosilica sama javlja svoj položaj i status); s uključenom toplinskom
    kartom, svako RTK očitanje koje ploča kosilice napravi; samo s uključenom zaštitom, jedna svakih 15 sekundi.
  - **Ova je stranica otvorena** — status svake 3 sekunde, a bojanje pokošenog područja svake 3 sekunde dok kosi.
  - **Ne odgovara** — kosilica ne odgovara (isključena, bez signala): jedna poruka u minuti, spava nakon
    5 minuta ako nitko ne gleda.
- **Zadnji odgovor kosilice** i **Veza** — povezano ili spava, i zašto se veza drži („raspored
  Toolkita je na redu”, „zaštita čeka da nastavi košnju”, …).

Kad je kosilica zaustavljena i nema se što bilježiti, Toolkit se odspoji minutu kasnije i ponovno se poveže
čim Lymow javi da je kosilica počela, nastavila ili se zaustavila zbog pogreške, kad otvorite stranicu ili pošaljete naredbu,
prije rasporeda Toolkita i za kameru. **Ostani stalno povezan** (Postavke → Povezivost)
drži ga povezanim, kao prije. Spavanje za Home Assistant nije „izvan mreže” — on zadržava zadnje vrijednosti.

## Zapisnik događaja 🧰

**Čuvaj (dana)** *(v2.9.2)*: Zapisnik događaja, Povijest telemetrije, Baterija i punjenje te RTK zapisnik imaju svaki
okvir **Čuvaj** pokraj svog prekidača. Svaki čuva svojih zadnjih 1–365 dana (30 ako to ne promijenite); stariji unosi
brišu se svakih sat vremena.

Povijest s datumima svega što je bilo važno. U Načinu flote **Prikaži** odabire **Kosilica ove kartice** ili **Sve kosilice** — događaji svih
kosilica na jednom popisu po vremenu, a svaki redak počinje imenom kosilice *(v2.15.0)*; preuzeti zapisnik nosi ime
kosilice čije događaje sadrži.

- Svaka **promjena onoga što kosilica radi** — pokrenula, nastavila, pauzirala, vraća se kući, na stanici,
  puni se, potpuno napunjena, čeka, daljinsko upravljanje, ažurira se — i **tko ju je uzrokovao**: dio
  Toolkita koji je poslao naredbu (koji gumb, pravilo ili zaštita), ili **nije naredio Toolkit** kada
  je to učinila službena aplikacija, drugi Toolkit na istom računu ili sama kosilica. Pokretanje vlastitim
  rasporedom kosilice navodi se kao takvo kada ga kosilica prijavi. *(v2.8.0)*
- Retci pokretanja, nastavka i završetka **navode zone** — „2 od 5 zona”, „svih 5 zona” ili „zone još nisu
  prijavljene” nakon čega slijedi redak koji ih navodi čim ih kosilica javi — a obojene oznake olakšavaju njihovo pronalaženje:
  🟢 pokrenuto, 🟡 pauzirano, 🟣 nastavljeno.
- Svaka **sigurnosna pauza, automatski nastavak i ponovni pokušaj** — s lokacijom i očitanjima koja su
  ih pokrenula.
- Svaka **pogreška i upozorenje koje kosilica prijavi, prevedeni jednostavnim riječima** — „Prejaka struja
  noža”, „Kosilica zaglavljena”, „Slab RTK signal” i tako dalje.
- **Događaji veze** — prekidi veze, ponovna povezivanja i nadmetanje za račun („Druga aplikacija koristi vezu ovog Lymow računa”).
- **Promjene RTK baze**, sa zadnja 4 znaka svakog serijskog broja i tko ju je promijenio.
- *(v2.8.1)* **📤 Poslano kosilici** — svaka naredba koju Toolkit pošalje, s onim što ju je poslalo, pa se „nije
  naredio Toolkit” može provjeriti prema popisu. Svaka promjena onoga što kosilica radi sada se
  bilježi u trenutku kad se dogodi (ne samo one koje je uhvatila redovita provjera), vožnja kosilice s kartice Daljinski
  pripisuje se Toolkitu, košnja koju je pokrenuo vlastiti raspored kosilice navodi se svaki put, a pokretanje koje kosilica
  najavi trenutak kasnije dobiva naknadni redak.
- *(v2.8.1)* **Lymowove vlastite poruke** (📲 „Košnja je počela…”), retci **Upozorenja i pogreške spremljeni** i **Otkaži
  košnje koje Toolkit nije pokrenuo: uključeno/isključeno** te retci **😴 Odspojeno od oblaka dok ne zatreba / ⏰ Ponovno povezano s oblakom** s razlogom.

Svaki redak nosi svoj **datum** kao i vrijeme.

**Čuva se na disku**, pa preživljava ponovno pokretanje, ažuriranje ili jednostavno zatvaranje preglednika —
zapisnik koji čitate ujutro još sadrži prošlu noć.

**Bilježi događaje** uključuje ili isključuje kodove pogrešaka i upozorenja kosilice; **sve ostalo uvijek se
bilježi** — pokretanja, zaustavljanja, povratak na stanicu, vlastite naredbe Toolkita i sigurnosne radnje. v2.8.0 ga je uključio
jednom za sve.
Prijelazni kodovi koji se pale i gase tijekom pokretanja (poput „Istek inicijalizacije servisa lokacije”) bilježe se
štedljivo kako ne bi preplavili popis.

**📋 Kopiraj** uzima ono što je na zaslonu; **⬇️ Preuzmi (.txt)** sprema cijeli zabilježeni zapisnik kao tekstualnu datoteku —
to je najkorisnija stvar koju možete priložiti [prijavi pogreške](Reporting-Bugs-and-Security-hr).

## RTK zapisnici 🧰

Za pronalaženje problema s LoRa radiovezom ili GPS navigacijom.

- Prikaz **bitova u sekundi** i **preciznosti** uživo u zaglavlju.
- Neobavezni **snimač** koji bilježi GPS i LoRa podatke zajedno, **jedan redak po otkucaju (heartbeat)**. Nastavlja
  bilježiti **i bez otvorenog preglednika**.
- Od **v1.48.2**, dok je bilježenje uključeno, Toolkit pita kosilicu **otprilike svake 2 sekunde**
  umjesto uobičajenih 30 kad nitko ne gleda — onoliko brzo koliko kosilica odgovara. To je važno:
  prije je zapisnik pokazivao koliko često *Toolkit* pita, a ne koliko često *vaša kosilica*
  javlja, pa je kosilica koja javlja brzo izgledala isto kao ona koja javlja sporo. **Dok je uključeno,
  troši primjetno više podataka — isključite ga kad završite snimanje.**
- Sortirajte ga, filtrirajte po GNSS-u ili LoRa, **📋 kopirajte** ga ili **izvezite u CSV ili TXT** — preuzimanje odgovara
  kartici na kojoj se nalazite.
- Svaki redak počinje stupcem **Kosilica** — koji je stroj zapisao redak, pa zapisnici s više strojeva ostaju
  prepoznatljivi — nakon čega slijedi **Status**: što je ta kosilica radila u tom trenutku (Košnja, Pauzirano,
  Povratak na stanicu, Punjenje, Daljinsko upravljanje i tako dalje). Status je kontekst koji ostatak retka treba. Slab
  fiks dok kosilica stoji na stanici ispod strehe je normalan; isti brojevi u stanju
  **Košnja** su kvar koji tražite. Oba su stupca i u CSV i TXT preuzimanjima, sa
  statusom napisanim riječima.
- Zatim vrijeme uzorka i očitanja: kvaliteta fiksa kao vlastita oznaka kosilice (**Kval. fiksa**) i
  ocjena Toolkita (**Fiks** — oznaka podignuta svježim očitanjem RTK prijamnika, vrijednost prema kojoj
  prosuđuje zaštita preciznosti) jedna pokraj druge, preciznost, starost korekcije, LoRa protok
  po kanalu, status baze i stopa pogrešaka, **ukupni broj satelita i broj po pojasu (L1/L2/L5)**,
  **omjer signal-šum po pojasu**, **radijske smetnje (CW)** i **pojačanje prijamnika (PAG)** po kanalu
  te položaj.
- Zapisnici koje ste snimili **prije v1.41.1** također prikazuju oba stupca — status se oduvijek
  bilježio, samo nije bio prikazan. Ništa ne treba ponovno snimati.

> Niste sigurni što stupac znači? **📖 Pojmovnik** (pokraj verzije u zaglavlju) definira svaki
> od njih, raspisuje svaku kraticu i objašnjava svih 113 kodova pogrešaka i upozorenja kosilice.

Ako vaša kosilica nasumično gubi RTK vezu i luta, uključite snimač i pustite ga da radi —
zatim izvezite razdoblje oko incidenta. Pogledajte i automatski **zapisnik prekida** u
**[RTK i toplinske karte veze](RTK-and-Link-Heat-Maps-hr)**, koji sam bilježi prekide, a da vi
ne morate gledati.

## Povijest telemetrije i skeneri polja 🧰

Klizna povijest podataka kosilice, plus istraživački alati koji pretražuju podatke uživo tražeći nova ili
nepoznata polja — tako Toolkit nastavlja rasti kako se firmver kosilice mijenja.
**📋 Kopiraj** uzima cijeli rezultat skeniranja.

Ovo su alati za promatranje samo za čitanje. Sigurno ih je pokrenuti i ne mijenjaju ništa na
kosilici.

## Što poslati uz prijavu pogreške

1. Vašu **verziju** (prikazana je u zaglavlju).
2. **Zapisnik događaja** — **⬇️ Preuzmi (.txt)** — koji pokriva vrijeme kad je nešto pošlo po zlu.
3. Što ste očekivali, a što se dogodilo, i kada se to dogodilo.
4. Ako je povezano s RTK-om/vezom: **izvoz RTK zapisnika**.

> ⚠️ **Prije lijepljenja bilo gdje javno:** ovi izvozi mogu sadržavati vaše **GPS koordinate**,
> a to je lokacija vašeg posjeda. Ne lijepite neobrađene podatke karte ili položaja u javnu
> prijavu. Pogledajte **[Prijava pogrešaka i sigurnost](Reporting-Bugs-and-Security-hr)**.
