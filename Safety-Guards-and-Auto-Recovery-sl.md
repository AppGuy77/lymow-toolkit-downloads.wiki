🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt) · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · [🇵🇱 Polski](Safety-Guards-and-Auto-Recovery-pl) · [🇭🇷 Hrvatski](Safety-Guards-and-Auto-Recovery-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Safety-Guards-and-Auto-Recovery-nb) · [🇲🇾 Bahasa Melayu](Safety-Guards-and-Auto-Recovery-ms) · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Varovala in samodejna obnovitev

🧰 **Samo v Toolkitu.** To teče v ozadju, spremlja tako **stanje** kosilnice kot njene
**kode napak in opozoril** ter samodejno poseže — začasno ustavi košnjo, ko se razmere
poslabšajo, ter počisti napake in nadaljuje, ko gre za vsakdanje lažne alarme.

Vse to nastavite v zavihku **[Nastavitve](Settings-Tab-sl)**. Vsaka možnost ima pomoč **?**, ki jo ob premiku miške razloži
v preprostem jeziku, in vsak del je mogoče vklopiti ali izklopiti neodvisno. Pri več kosilnicah
stikalo **Enake nastavitve za vse kosilnice** na vrhu razdelka Opozorila in napake *(v2.8.1)* vsem kosilnicam da en nabor
teh nastavitev; ko je izklopljeno, s seznama izberete kosilnice, ki jih spreminjate, in vsako shranjevanje jih navede.

> ### ⚠️ To preberite, preden se na karkoli od tega zanesete
> - **Deluje samo, dokler Toolkit teče.** Zato je pomembna stalno vklopljena storitev
>   v ozadju. Toolkit izklopljen = ni varoval.
> - **Ne nadomešča nadzora.** Nič tukaj ne naredi kosilnice dovolj varne, da bi jo pustili
>   v bližini ljudi, živali ali rok. Glejte **[Varnost in izjava o omejitvi odgovornosti](Safety-and-Disclaimer-sl)**.
> - **Zadnjo besedo ima še vedno vdelana programska oprema kosilnice.** Ne bo se premaknila, dokler resnična
>   nevarnost — na primer dvig ali nagib — traja, ne glede na to, kaj zahteva Toolkit. Tako
>   tudi mora biti.

---

## Vsaka napaka ima svojo nastavitev ponovnega zagona

*(v1.46)* V **Nastavitve → Opozorila in napake** so napake in opozorila, ki jih kosilnica lahko sporoči,
združena po delu stroja, iz katerega izvirajo — **Rezila in košnja, Pogon in kolesa, Obtičanje, zdrsavanje in
ovire, Postaja, polnjenje in baterija, Navigacija in pot, RTK in določanje položaja, Senzorji in kamera, Notranje in
neznane zaustavitve**, **Druge napake** (vse preostale kode, ki jih kosilnica lahko sporoči) ter zaklenjena skupina **Varnostno kritične (nikoli znova zagnane)**.
Odprite kategorijo, da vidite, kaj posamezna napaka pomeni, in izberite dvoje: ali Toolkit ob njej znova zažene
košnjo in **kolikokrat**.

Tako lahko udarec v odbijač sproži ducat ponovnih poskusov, pokvarjena kamera pa nobenega. Pred
v1.46 sta eno stikalo in eno polje »največ poskusov ponovnega zagona« pokrivala vse napake hkrati.

**Izklopljena napaka ni prezrta.** Kosilnica se še vedno ustavi, še vedno prejmete opozorilo in napaka
se še vedno zapiše v Dnevnik dogodkov. Toolkit je preprosto ne zažene znova namesto vas — točno tako se
kosilnica obnaša brez nameščenega Toolkita.

### Privzeto vklopljeno

Ob večini napak se košnja privzeto znova zažene — **izklopite** tiste, ki si jih raje ogledate sami. Na začetku so
**izklopljene**: **Ustavljena, brez sporočene kode napake**, **Koda, ki je Toolkit ne prepozna** *(v2.8.0)*, **Prevelik tok
rezil (E#78)**, **Inicializacija je večkrat spodletela (E#85)**, **Rezilo zataknjeno v gosti travi (E#89)**,
**Pregretje rezil (E#90)** ter kode, ki jih je Toolkit prvič poimenoval v v2.8.6 — napake baterije, posodobitve, WiFi,
Bluetootha, zemljevida, kanala in senzorjev pod **Druge napake** — ki se še naprej vedejo kot neprepoznana
koda (znova se zaženejo le, če ste vklopili **Koda, ki je Toolkit ne prepozna**). Vsaka vrstica
pokaže, ali je vklopljena.

**Koda, ki je Toolkit ne prepozna** zajema vsako kodo napake, za katero nima imena. Nihče ne more reči, ali je
ponovni zagon ob taki kodi varen — za dve se je izkazalo, da pomenita »zunaj zemljevida«, in sta kosilnico znova in znova
zapeljali v garažna vrata — zato ostane pri miru, razen če vrstico vklopite.

### Napake, ki vedno potrebujejo vas

**Dvig, blokiran dvig, nevaren padec, prevelik nagib, zunaj meja, zunaj zemljevida (#86, #87) in izguba položaja kosilnice
v načrtovalniku poti (#88)** *(zadnje tri od v2.8.0)*. Dokler je katera od teh aktivna,
Toolkit kosilnici ne pošlje **prav ničesar** — ne počisti napake in je ne zažene znova.
Vdelana programska oprema se je ustavila z razlogom, ponovni zagon dvignjene kosilnice pa pomeni rezila, ki se vrtijo tam,
kjer so roke. V kategorijah niso navedene, ker ni ničesar za nastaviti.

### Kako deluje ponovni zagon

Toolkit **počisti napako**, počaka odštevanje **Počakaj pred ponovnim zagonom**, pošlje **Nadaljuj** in
to ponavlja do števila, nastavljenega za to napako, preden odneha in vas opozori. Opozorila navedejo dejansko napako —
npr. *»Signal kamere izgubljen (#32)«*.

Ponovni zagon resnične napake ne more odpraviti na silo. Če vzrok še obstaja, se kosilnica preprosto znova ustavi —
prav za to je število poskusov.

**En dogodek, eno štetje** *(v2.8.0)*. Ista napaka, ki se vrne v 10 minutah po zadnjem ponovnem zagonu,
nadaljuje štetje tega ponovnega zagona, namesto da bi začela novo, štetje pa se začne znova šele po 30
sekundah prave košnje. Prej ga je ponastavilo vsako nadaljevanje, ki je vozilo 3 sekunde, zato je bilo kosilnico mogoče
znova in znova poslati v isto oviro.

**Nadaljevanje je potrjeno, ne predpostavljeno** (v1.45.0). Poslati ukaz in sporočiti uspeh ni
isto kot to, da se kosilnica premika — pred v1.45.0 je Toolkit naredil prvo, in po
dvigu kosilnega sklopa je le približno ena kosilnica od štirih dejansko spet speljala. Zdaj spremlja
lastno stanje kosilnice in **ukaz pošilja znova, dokler kosilnica res ne dela**, nato pa izid zapiše
v dnevnik dogodkov: **`resume_confirmed`** s številom potrebnih poskusov ali
**`resume_not_confirmed`** s stanjem, v katerem je kosilnica obtičala. Če se vaša kosilnica ne zažene znova,
je drugi vnos tisti, ki ga iščete — in vredno ga je priložiti, če težavo prijavite.

### Kaj se je premaknilo v v1.46

Te so imele svoja polja, zdaj pa so nastavitev v vrstici njihove napake. Vaše obstoječe izbire
so bile prenesene.

| Prej | Zdaj |
|---|---|
| Vključi opozorila rezil v spremljanje | Vrstice W#11 / W#12 / W#13 / W#32 pod **Rezila in košnja** |
| Samodejno čiščenje zagozdenega odbijača (E44) + največ poskusov čiščenja E44 | Vrstica **Odbijač zagozden (E#44)** pod Ovire in odbijač |
| Največ poskusov ponovnega zagona (ena omejitev za vse) | Lastno število vsake napake |
| Ob nizki bateriji (#31) vrni na postajo | Vrstica **Nizka baterija (E#31)** — vrne se na polnjenje, zato nima števila poskusov |

**Pregretje motorja (E#2)** in **Pregretje rezil (W#11)** sta od v1.46 čakala na vas; od v1.55.0 se privzeto
znova zaženeta kot druge poimenovane napake — izklopite njuni vrstici, če ju raje preverite sami.

### Obnovitev po napakah RTK

Lastne **napake** RTK in določanja položaja iz vdelane programske opreme so zdaj običajne vrstice na seznamu napak, pod **RTK in
določanje položaja**, in se obnovijo, razen če jih izključite — ločenega stikala na zavihku Zemljevid ni več *(v1.55.0)*.
Kar je pri njih posebnega, ostaja nespremenjeno: slab fiks je **stanje, ne dogodek**, zato ga čiščenje, medtem ko
je fiks še vedno slab, le znova sproži. Toolkit zato pred vsakim poskusom počaka, da se fiks vrne in **tudi
ostane**, zadržan poskus pa ne stane ničesar. To je nekaj drugega kot varovali natančnosti
in povezave spodaj — ti spremljata izmerjeno kakovost in počakata, da se **obnovi**, brez štetja.

## 🛟 Dvigni sklop za rešitev

Kosilnica, ki se zagozdi v gosti travi, običajno sporoči **zagozdeno rezilo**; tista, ki na terenu nasede,
sporoči **obtičanje** ali **zdrsavanje koles**. V obeh primerih je običajno dovolj dvigniti kosilni sklop,
in kosilnica se lahko odpelje.

Ko je to vklopljeno, obnovitev poteka tako: **počisti napako → dvigni sklop na najvišjo nastavitev → nadaljuj**.
Na vašo običajno višino se vrne, ko kosilnica **brez težav** kosi toliko časa, kot ste
nastavili — vsaka nova napaka to štetje časa začne znova, zato se sklop nikoli ne spusti naravnost nazaj v zaplato,
ki ga je zagozdila.

| Nastavitev | |
|---|---|
| **Dvigni sklop za rešitev** | Vklop/izklop — **privzeto izklopljeno**, ker spremeni višino košnje na vaši trati |
| **Poskusi dviga sklopa** | 1–5, privzeto **2** |
| **Vrni na običajno višino po** | Sekunde košnje brez težav, privzeto **90** |

- Uporablja se **samo** pri napakah zagozdenja / obtičanja / zdrsavanja. Napaka odbijača, baterije, GPS ali kamere sklopa
  nikoli ne dvigne — višji sklop ne odpravi nobene od teh.
- **Namenoma omejeno.** Ko porabite poskuse, Toolkit odneha, pusti kosilnico začasno ustavljeno in
  vas opozori. Rezila, ki je res zagozdeno, ali kosilnice, ki je res obtičala tudi pri največji višini,
  ni dovoljeno poskušati znova v nedogled.
- Višina se **vedno vrne** — tudi če se košnja konča, jo prekličete ali se Toolkit znova zažene
  sredi reševanja. Sklop nikoli ne ostane dvignjen.
- Vsak dvig in vrnitev se zapišeta v **Dnevnik dogodkov** z višinami in številko poskusa.

## Upor rezil — zagozdenje, obtičanje, prevelik tok, pregretje

Zazna rezilo, ki se muči ali je obstalo, **tudi ko kosilnica še vedno sporoča »Košnja«**.
Kosilnico začasno ustavi in jo obnovi z enakimi nastavitvami kot zgoraj.

Prav to varovalo prepreči, da bi se motor rezil v mokri, gosti travi pregrel do okvare.

## Odbijač zagozden (E#44)

Najpogostejši **lažni alarm** na teh strojih. Njegova vrstica je **Odbijač zagozden (E#44)** pod **Obtičanje,
zdrsavanje in ovire → Ovire in odbijač**, privzeto vklopljena: Toolkit ga **počisti in nadaljuje**, največ tolikokrat,
kolikor poskusov ima ta vrstica (1–100; prazno uporabi globalno vrednost **Poskusi**).

Od v1.45.0 najprej počaka čas **Počakaj pred ponovnim zagonom (sekunde)**, tako kot pri vseh drugih napakah. Prej
ga je počistil takoj, ne glede na to, kaj ste tam nastavili, zato je bilo videti, kot da nastavitev ne deluje.

## Obtičanje / upor (»Reševanje«)

»Obtičala — reševanje« je **lasten manever** kosilnice: v nekaj se je zaletela, zato zapelje vzvratno, se obrne
in poskusi znova — običajno se osvobodi v nekaj sekundah. **Ustavi kosilnico, ko naleti na upor** ji da
**30 sekund**, da se najprej sama osvobodi, tako kot uradna aplikacija, in jo začasno ustavi le, če je po tem
še vedno obtičala. Vse različice pred v2.2.3 so jo ustavile v trenutku, ko se je to stanje pojavilo. Na
kodo zastoja rezila (zagozden rezalnik) se še vedno odzove takoj. Ali se nato znova zažene, določa
vrstica »Kosilnica obtičala — poskuša se rešiti« pod Obtičanje, zdrsavanje in ovire.

Dnevnik dogodkov zabeleži trenutek, ko se to začne: **Kosilnica je naletela na upor — pustimo, da se sama osvobodi**. Če
to vidite večkrat na dan na istem mestu, je tam ovira ali rob, ob katerega se kosilnica vedno znova zatakne.

## 🛰 Varovalo natančnosti RTK — Premor ob izgubi RTK

Začasno ustavi košnjo, ko se **RTK izgubi** — ni fiksa ali je le navaden GPS — in jo nadaljuje, ko se obnovi, da kosilnica ne kosi,
medtem ko ni prepričana, kje je.

*(v2.14.9)* Njegovo stikalo, **Premor ob izgubi RTK** (Zemljevid → Natančnost RTK), je **isto stikalo kot Premor ob izgubi RTK v
uradni aplikaciji Lymow**, hrani pa ga kosilnica: vklopite ali izklopite ga v eni in druga to pokaže. Ko je vklopljeno, se kosilnica
tudi sama ustavi, če RTK ostane izgubljen (najprej do 30 minut vozi s pomočjo kamere), Toolkit pa začasno ustavi košnjo,
brž ko se RTK izgubi, in jo nadaljuje, ko je RTK spet dober. Vrstica pod stikalom pove, kaj sporoča kosilnica.

Varovalo deluje samostojno: v Nastavitvah ni treba ničesar vklopiti. Dodate lahko sprožilce *(v2.14.11)*:

- **Premor tudi ob slabi natančnosti** — privzeto izklopljeno — z omejitvijo **Premor, če je natančnost slabša od**: premor, ko
  ima kosilnica še RTK, a je njena ocena natančnosti slabša od omejitve (kosilnica s fiksom RTK Fiksno lahko pod drevesi sporoča
  ±0,40 m). Vklopljeno je ostalo, če ste omejitev spremenili pred v2.14.11. Omejitev, shranjena za območje ali
  kanal, tam velja v vsakem primeru.
- **Premor tudi ob plavajočem fiksu** (odčitek Plavajoče kosilnice, približno 40 cm)
- **Premor tudi brez fiksa** (sploh ni satelitskega fiksa ali le navaden GPS z natančnostjo nekaj metrov). Presoja se iz
  dveh odčitkov: zastavice položaja kosilnice in lastnega stanja sprejemnika RTK, ki ga varovalo zahteva
  vsakih nekaj sekund — svež odčitek Fiksno ali Plavajoče iz sprejemnika šteje kot fiks, ker
  sama zastavica po vsakem odhodu s postaje 5 do 30 sekund kaže le GPS, medtem ko sprejemnik
  ostaja Fiksno s centimetrsko natančnostjo (v2.2.2)

Dodatni pravili sta zatemnjeni, dokler samo varovalo ni vklopljeno — možnosti ni nikoli mogoče preklopiti brez
stikala, ki ga potrebuje, tap na zatemnjeno možnost pa to stikalo poimenuje. Okno v živo prikazuje, kaj
varovalo vidi in kaj bi storilo, vsak premor potrdi lastno stanje Začasno ustavljeno kosilnice, premor, ki ga je
varovalo zadržalo (znotraj preskoka ob postaji, med vračanjem na postajo) ali ga ni moglo potrditi, pa se zapiše v dnevnik dogodkov.

Pragove lahko nastavite **za vsako območje ali kanal** — strogo ob cesti, ohlapno na odprtem polju. Glejte
**[Toplotne karte RTK in povezave](RTK-and-Link-Heat-Maps-sl)**.

**Postaje v lopi ali garaži** *(v2.14.11)*: fiks je ob sami postaji običajno slab, zato varovalo nikoli ne ustavi košnje na
**kanalu do postaje** na zemljevidu niti med vožnjo od postaje do prvega dobrega fiksa košnje — nastavitev ni
potrebna. **Preskoči blizu postaje** doda še lastno razdaljo (do 15 m). Omejitev, ki ste jo shranili za kanal do postaje,
tam še vedno velja.

Vsak premor in nadaljevanje se **zabeležita z lokacijo in natančnostjo** v tistem trenutku.

**Zadnjo besedo imate vedno vi** *(v2.8.1)*: ko pritisnete **Prekliči**, **Premor** ali **Na postajo**, medtem ko varovalo RTK ali
povezave zadržuje svoj premor, varovalo popusti — kosilnice pozneje, ko se signal vrne, ne bo nadaljevalo.
Dnevnik dogodkov to pove (»Samodejno nadaljevanje varovala opuščeno«).

**Zmaga tudi vaš ukaz Nadaljuj** *(v2.14.11)*: nadaljujte košnjo — iz uradne aplikacije, drugega Toolkita ali tega — medtem ko
varovalo RTK ali povezave zadržuje premor ali bi ga sprožilo, in to varovalo se **umakne**, namesto da bi kosilnico znova ustavilo. Znova
bdi, ko je njegov signal nekaj sekund dober ali ko je kosilnica spet na postaji. Dnevnik dogodkov pove »Varovalo
se umika« in »Varovalo znova bdi«.

**Kaj vidite na zaslonu** *(v2.14.11)*: premor, ki ga je poslalo varovalo in ga je kosilnica izvedla, se nikoli ne prikaže kot »Ukaza ni bilo
mogoče poslati«, tudi ko ga oblak počasi potrdi (na primer, ko je na istem računu odprta uradna aplikacija)
— odgovor je lastno stanje Začasno ustavljeno kosilnice. Opozorilo, ki se ponavlja, se prikaže enkrat, s številom (×3). Vsaka sprememba
nastavitev varovala je v dnevniku dogodkov z njeno staro in novo vrednostjo.

## 📡 Varovalo povezave RTK

**Ločeno, neodvisno** varovalo, ki začasno ustavi košnjo v trenutku, ko **radijska povezava med
bazno postajo RTK in kosilnico izpade**.

To je vrsta odpovedi, pri kateri kosilnica neha prejemati popravke in **odtava zunaj meja**,
in je druga težava kot slab satelitski fiks — zato je to drugo varovalo.

- **Ustavi se na mestu**, počaka in **samodejno nadaljuje**, ko je povezava stabilno nazaj.
- Namenoma **ne pošlje kosilnice samodejno na postajo**, ker tudi vračanje na postajo potrebuje povezavo.
- Izbirno: *premor tudi, ko je povezava le šibka*, ne le ob popolnem izpadu.
- **Za vsako območje in kanal:** mrtve točke LoRa sledijo terenu in v mnogih od njih kosilnica
  s pomočjo kamere čisto dobro sledi poti — zato lahko vsako območje ali kanal ohrani vašo globalno nastavitev (brez preglasitve, privzeto) ali
  ga nastavite na **Samo ob popolnem izpadu (prezri šibko)** ali **Tukaj nikoli ne ustavi**. Kjer se prekrivajo, velja najstrožja,
  nastavitev za območje pa je lahko vedno le ohlapnejša od vaše splošne.
- **Preskoči blizu postaje:** postaja v garaži ali skednju je stalna mrtva točka; varovalu lahko naročite,
  naj kosilnico znotraj nastavljene razdalje od nje (do 15 m) pusti pri miru, da ne obtiči več na
  edinem mestu, iz katerega se mora zagotovo odpeljati.

Oboje se nastavi v 📡 **Toplotna karta povezave ⚙️** na zemljevidu — glejte
**[Toplotne karte RTK in povezave](RTK-and-Link-Heat-Maps-sl)**.

Uporabljajte ga skupaj z varovalom natančnosti, katerokoli od njiju samo ali nobenega — sodelujeta, zato se nikoli ne
prepirata, kdaj nadaljevati. Vsak premor in nadaljevanje se zabeležita z lokacijo in
vrednostmi povezave.

## Nizka baterija (#31) → vrnitev na postajo

Napaka nizke baterije pošlje kosilnico na **polnjenje in nato samodejno nadaljevanje**, namesto da bi obtičala
nekje na vrtu.

---

## 🏠 Lastna »vrnitev na postajo ob napaki« kosilnice

Vaša kosilnica ima **lastno** nastavitev, ki jo pošlje domov v trenutku, ko naleti na katerokoli napako. To je ista
nastavitev kot v uradni aplikaciji Lymow, Toolkit pa jo zdaj prikazuje in nastavlja (**Nastavitve → Opozorila in napake**),
zato si ti dve nikoli ne moreta nasprotovati.

**Prevlada nad samodejnim nadaljevanjem in vedno zmaga.** Kosilnica ukrepa v nekaj sekundah po napaki, medtem ko
samodejno nadaljevanje namenoma počaka (privzeto 15 sekund), preden počisti in nadaljuje. Ko je to
vklopljeno, je običajen izid kosilnica, ki **se polni na postaji z nedokončano košnjo**, ne
pa takšna, ki je sama spet speljala.

- Pustite jo **vklopljeno**, če želite, da se kosilnica v težavah varno parkira doma.
- **Izklopite** jo, če želite, da jo samodejno nadaljevanje spet zažene tam, kjer se je ustavila.

Ker ne moreta delovati obe hkrati, **vklop možnosti Omogoči samodejni varnostni premor to na
kosilnici izklopi** — ukaz se res pošlje, preklopnik pa je prikazan zaklenjen v izklopljenem položaju, z razlogom. Pred v1.45.0 je
Toolkit trdil, da je to storil, a ni poslal ničesar, zato se je kosilnica še naprej sama vozila domov, medtem ko
je zaslon kazal drugače.

V obeh primerih Toolkit predajo zabeleži v dnevnik dogodkov.

**Ali kosilnico nato pošlje nazaj ven, odločite vi, ne Toolkit.** Od v1.46.2 se
nedokončana košnja po polnjenju nadaljuje samo, ko je **Polnjenje in nadaljevanje** vklopljeno
(**Nastavitve → Polnjenje in nadaljevanje**, shranjeno na kosilnici) — odpelje se pri **vaši** ravni »Nadaljuj po
polnjenju do«, ob vklopljenem **Ne moti** pa le znotraj okna kosilnice od »Čas začetka« do »Čas konca«, tako kot kosilnica sama.
Ko je ta nastavitev izklopljena, košnja ostane parkirana, dokler je ne nadaljujete sami.

**Vrnitev na postajo je navodilo.** Če kosilnico pošljete domov z gumbom Na postajo, ostane doma, tudi
ko je Polnjenje in nadaljevanje vklopljeno — od v2.7.4 tudi po ponovnem zagonu ali posodobitvi Toolkita, koda napake
na postaji pa je nikoli ne »počisti in nadaljuje« s postaje. Ven jo spet pošlje le **Nadaljuj** ali začetek nove košnje.
Ko drug Toolkit ali aplikacija še naprej uporablja isti račun Lymow, Toolkit sam ne zažene znova ničesar,
dokler se to ne konča (o tem obvesti pasica). Pred v1.46.2 jo je Toolkit lahko sam pripeljal nazaj ven, ko se je napolnila — tudi
ko ste jo namerno poslali na postajo, da bi se umaknila pred dežjem.

## 📡 Šibek signal RTK (E#15)

Šibek signal RTK je **stanje, ne enkraten dogodek**. Čiščenje napake, medtem ko je signal še vedno
šibek, jo preprosto znova sproži, zato od v1.46.2 obnovitev **počaka, da se fiks vrne in tudi
ostane**, preden počisti. Poskusi, zadržani med čakanjem, **se ne štejejo v vašo omejitev poskusov**, zato
kosilnica, ki za nekaj minut izgubi fiks pod drevesom, ni odpisana po treh poskusih.

Od v1.55.0 sta njeno stikalo in število poskusov običajna vrstica, **Šibek signal RTK (E#15)**, pod **RTK in
določanje položaja** v **Nastavitve → Opozorila in napake**.

## 🚫 Prekliči košnje, ki jih ni začel Toolkit *(v2.8.1)*

Privzeto izklopljeno, v razdelku Opozorila in napake. Ko je vklopljeno, se **nova** košnja, začeta ročno iz uradne aplikacije,
z lastnim gumbom kosilnice ali iz drugega Toolkita na računu, konča v nekaj sekundah, **Po preklicu**
pa določi, kaj kosilnica naredi: **Pošlji jo na postajo** (opravilo je opuščeno, zato je Polnjenje in nadaljevanje ne more poslati
nazaj ven) ali **Pusti jo, kjer se je ustavila**. Toolkit za začetek izve iz Lymowovega lastnega sporočila »Košnja se je začela«,
tudi ko je odklopljen, da prihrani promet v oblaku.

**Nikoli** se ne prekliče, ko:
- jo je začel ta Toolkit (gumbi, njegovi lastni urniki, flota, več zemljevidov, Home Assistant prek tega Toolkita);
- kosilnica nadaljuje po polnjenju (Polnjenje in nadaljevanje) ali po premoru;
- jo je začel **urnik, narejen v uradni aplikaciji** — Toolkit te urnike prebere s kosilnice in tudi
  posluša Lymowovo sporočilo »Načrtovana košnja se je začela«, pred kakršnimkoli preklicem znova prebere seznam urnikov
  in sploh ne prekliče, če ga ne more prebrati.

Dnevnik dogodkov pove, kaj se je zgodilo (»🚫 Košnja preklicana — ni je začel Toolkit«, nato ali je kosilnica
to potrdila), seznam obvestil pa ima svojo vrstico **Košnja preklicana**. Pustite izklopljeno, če košnje začenjate ročno
iz uradne aplikacije ali si račun delite z drugim Toolkitom ali dodatkom za Home Assistant.

**Samodejna obnovitev nikoli znova ne zažene kosilnice na postaji** *(v2.8.1)*: napaka, ki jo kosilnica sporoči na postaji, ostane
za vas, tudi pri polni bateriji. *(v2.8.6)* **Polnjenje ni zaznano (#51)** šteje kot na postaji — dnevnik dogodkov svetuje,
naj preverite polnilne kontakte — napaka na poti domov se nadaljuje na poti domov, nikoli nazaj ven na košnjo;
napaka sredi košnje pa še vedno nadaljuje košnjo.

## Kaj se beleži

Vsak varnostni premor, samodejno nadaljevanje in ponovni poskus gre v **Dnevnik dogodkov** v
**[Napredni podatki](Advanced-Data-Tab-sl)**, z datumom in časom, lokacijo in odčitki, ki so ga
sprožili — pri vsakem začetku, premoru in nadaljevanju pa je navedeno, kdo ga je povzročil. Izklopljeno **Beleži dogodke** skrije le
kode napak in opozoril kosilnice; vse drugo se beleži **vedno**.

**Dnevnik se hrani na disku.** Preživi ponovne zagone, posodobitve in zaprtje brskalnika — zato je »kaj je
Toolkit počel ob treh zjutraj?« vprašanje, na katerega lahko naslednje jutro dejansko odgovorite.

**⬇️ Prenesi (.txt)** v tem dnevniku je tisto, kar priložite prijavi napake.

## Predlagana začetna nastavitev

| Varovalo | Predlog |
|---|---|
| Vrstica **Odbijač zagozden (E#44)** | **Vklopljeno** (privzeto) — skoraj vedno gre za lažni alarm |
| Ponovni zagoni ob napakah | Zdaj se privzeto znova zažene vse — **izklopite** napake, ki si jih raje ogledate sami, splošno vrednost **Poskusi** pa ohranite zmerno (nekaj, ne več deset) |
| Upor rezil (**Ustavi kosilnico, ko se sredi košnje pojavi napaka** / **…ko naleti na upor**) | **Vklopljeno** |
| Varovalo natančnosti RTK | **Vklopljeno**, splošno ohlapno, strogo na območjih ob cestah ali strminah |
| Varovalo povezave RTK | **Vklopljeno**, če je kosilnica kdaj sredi košnje izgubila povezavo — nato izvzemite posamezne mrtve točke, ki ste jih potrdili na toplotni karti povezave |
| Vrstica **Nizka baterija (E#31)** — vrnitev na postajo | **Vklopljeno** |
| Dvigni sklop za rešitev | **Vklopljeno**, če kosite visoko travo ali neraven teren — 2 poskusa, vrnitev po 90 s |

Začnite previdno, nato po enem tednu poglejte **Dnevnik dogodkov**. Če varovalo nenehno ustavlja košnjo,
problem ni varovalo — sporoča vam nekaj resničnega o tistem mestu.

---

## ⚠️ Pomagajte to izboljšati

Obnovitev po napakah potrebuje **povratne informacije iz resničnega sveta** — kod napak je več, kot jih bo katerakoli
posamezna trata kdaj sprožila. Če vaša kosilnica sporoči kodo in jo Toolkit obravnava dobro ali
slabo, nam to sporočite:

- **Katera koda** je bila (Dnevnik dogodkov jo poimenuje)
- **Kaj se je zgodilo** — se je obnovila, se vrtela v zanki ali odnehala?
- **Kaj ste pričakovali**

Objavite to v [skupini na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/) ali odprite
[prijavo težave](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). Točno tako se
logika obnovitve zares izboljšuje.
