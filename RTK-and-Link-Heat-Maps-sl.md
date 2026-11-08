🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt) · [🇨🇳 简体中文](RTK-and-Link-Heat-Maps-zh) · [🇵🇱 Polski](RTK-and-Link-Heat-Maps-pl) · [🇭🇷 Hrvatski](RTK-and-Link-Heat-Maps-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](RTK-and-Link-Heat-Maps-nb) · [🇲🇾 Bahasa Melayu](RTK-and-Link-Heat-Maps-ms) · [🇮🇳 தமிழ்](RTK-and-Link-Heat-Maps-ta)

# Toplotne karte RTK in povezave

Dve neodvisni toplotni prekrivki na zemljevidu, vsaka s svojimi nastavitvami ⚙️. Prikažite eno, obe ali nobene. Na voljo sta 🧰 samo v Toolkitu, nastaneta iz **vsake košnje, ki jo opravite**, in **ne povečata prometa v oblaku** — podatki že tečejo.

Odgovarjata na dve različni vprašanji in če veste, katera je katera, si prihranite veliko ugibanja.

## 🛰 Več baznih postaj RTK *(v2.7.1)* 🧰

Če uporabljate **več kot eno bazno postajo RTK** — drugo za oddaljen del posesti ali bazo, ki jo premikate med mesti — je bil vsak shranjen zemljevid posnet glede na **eno določeno bazo**. Kosilnica ne zabeleži, katero, zato bi obnovitev zemljevida lahko kosilnico vezala na napačno bazo: takrat bi kosila **zamaknjeno za razdaljo med obema bazama**, javila napako neujemanja baze in toplotne karte narisala na napačnem mestu.

**Nastavitve → Več RTK** to odpravi:

- Navede vaše **baze**. Tista, ki jo javlja kosilnica, je že na seznamu — dajte ji **ime**, ki ga boste prepoznali (polja za serijsko številko so dovolj široka za branje). Druge dodajte s serijsko številko in imenom.
- Omogoča, da **vsak shranjen zemljevid dodelite bazi**. Vsak zemljevid, ki ga **varnostno kopirate iz Toolkita**, je označen z bazo, na kateri je nastal, zato se izpolni sam; starejše zemljevide enkrat nastavite ročno.
- Ob **obnovitvi** in ob **vsaki menjavi pri košnji po več zemljevidih** Toolkit **veže bazo zemljevida, preden kosilnica začne kositi**, tako da se njen položaj in obe toplotni karti ujemajo.
- Baza se zamenja samo, **ko je kosilnica na svoji postaji** *(v2.8.0)*: obnovitev stran od postaje je zavrnjena s sporočilom, košnja po več zemljevidih pa kosilnico najprej pošlje domov — menjava baze zunaj na trati bi jo lahko postavila izven njenega zemljevida.
- **Satelitski posnetki za vsako bazo** *(v2.8.0)*. Vsaka baza postavi vaše zemljevide na satelitsko fotografijo malo drugače, zato vsaka baza dobi **lastno poravnavo posnetkov za vsakega ponudnika posnetkov**. Vsaka vrstica baze pove, ali je poravnana za ponudnika na zaslonu, **Poravnaj posnetke** pa varnostno kopira trenutni zemljevid kosilnice, naloži enega od zemljevidov te baze (kosilnica na postaji) in odpre zemljevid odklenjen, s pasico: povlecite fotografijo na mesto in pritisnite **🔒 Zakleni posnetke**. Nato ponudi naslednjo bazo ali vrnitev vašega običajnega zemljevida. Menjava baze samodejno zamenja tudi poravnavo — tudi v načinu flote, kjer posnetki sledijo bazi izbrane kosilnice, obrisi vseh drugih kosilnic pa se ustrezno premaknejo. Baza, ki je niste poravnali, uporablja poravnavo lokacije; poravnava, ki ste jo imeli pred v2.8.0, se ohrani za bazo, na kateri je bila kosilnica.
- Ta stran prikazuje **celotno serijsko številko** vsake baze; dnevnik dogodkov prikazuje samo njene zadnje 4 znake.
- Zemljevid **brez dodeljene baze** obdrži bazo, na kateri je kosilnica zdaj — za vrt z eno samo bazo se nič ne spremeni in te strani sploh ne potrebujete.

Tu gre samo za to, *katero* bazo kosilnica posluša. Kje je ta baza *dosegljiva*, pokaže spodnja **Toplotna karta povezave**.

## Najprej: dve stvari, ki lahko gredo narobe

Vaša kosilnica določa svoj položaj z **RTK GPS**: prejema satelitske signale *in* tok popravkov z vaše **bazne postaje RTK**, poslan prek **radijske povezave LoRa**. Delovati morata oba.

| Prekrivka | Na katero vprašanje odgovori | Tipičen vzrok slabega dela |
|---|---|---|
| 🛰 **Toplotna karta natančnosti** | *Ali kosilnica tukaj dovolj dobro vidi nebo?* | Drevesa, stavbe, ograje, signal, ki se odbija od sten |
| 📡 **Toplotna karta povezave** | *Ali kosilnica tukaj še sliši bazno postajo?* | Razdalja, teren, zid ali pobočje med bazo in kosilnico |

**Kosilnica, ki zaide čez meje, ima običajno težavo s povezavo, ne z natančnostjo.** Ko radijska povezava izpade, popravki prenehajo prihajati in položaj začne lezti.

## 🛰 Toplotna karta natančnosti

Barvna mreža, ki prikazuje, kako dober je **satelitski (RTK) fiks položaja** po vaši posesti — ostro / poslabšano / slabo.

Uporabite jo, da:

- **Izberete mesto za bazo RTK.** Premaknite jo, pokosite, primerjajte. To je najhitrejši način, da najdete res boljše mesto, namesto da ugibate.
- **Najdete problematične kote** — tisto gredo pod drevesi, kjer kosilnica vedno postane nemirna.
- **Se odločite, kje omejitve zrahljati ali zaostriti** (spodaj).

## 📡 Toplotna karta povezave

Kako zdrava je **radijska povezava baza ↔ kosilnica** na posameznem mestu. Ta najde **območja brez povezave** in dejanske **omejitve dosega in terena** vaše postavitve.

Če je oddaljen kot tukaj stalno rdeč, nobeno nastavljanje GPS ne pomaga — kosilnica tam ne sliši svoje baze. Postavite bazo višje ali bolj v sredino ali sprejmite, da ta kot potrebuje drugačen pristop.

## Kako ju brati

**Hrani (dni)** *(v2.9.2, Zemljevid ⚙️)*: toplotna karta povezave in toplotna karta natančnosti hranita vsaka svojih zadnjih 1–365 dni (30, če tega ne spremenite); starejše meritve se odstranijo vsako uro.

- Obe dajeta **novejšim prehodom večjo težo**, zato **trajno** mrtvo območje jasno izstopa, enkratna motnja pa zbledi. To je namerno — tako eno slabo popoldne ne obarva zemljevida za vedno.
- **Premaknite kazalec kamor koli**, da preberete točne številke za to mesto.
- **Izberite lastne barve** za vsak pas iz palete — brez tipkanja šestnajstiških kod.
- Rišeta samo tam, **kjer je kosilnica dejansko vozila**. Prazna območja pomenijo, da podatkov še ni, ne pa, da so podatki dobri.

## 📡 Samodejni dnevnik izpadov 🧰

Če vaša kosilnica **naključno izgubi povezavo RTK in ostane brez povezave** — nato pa se čez nekaj minut vrne, včasih potem ko je zašla čez meje — to ujame namesto vas.

Toolkit **sam zabeleži vsak izpad in vsako obnovitev**, z:

- **časovnim žigom**
- **lokacijo**, kjer se je zgodilo
- **vrednostmi povezave** v tistem trenutku

Tako je redek, naključen izpad zabeležen, **ne da bi morali sedeti pred diagnostičnim zaslonom in ga čakati**. Preberete ga v nastavitvah **Toplotna karta povezave ⚙️**.

To je najbolj uporabna stvar, ki jo lahko priložite, ko prijavljate težavo »moja kosilnica kar naprej izgublja povezavo«.

## 🛰 Omejitve natančnosti RTK po območjih 🧰

Nastavite lahko, **kako natančen mora biti fiks GPS, preden Toolkit začasno ustavi kosilnico** — in to **ločeno za vsako območje ali kanal**.

Zakaj je to pomembno: en sam globalni prag vas pri raznoliki posesti sili v nemogočo izbiro. Dovolj strog za pas ob cesti pomeni, da se kosilnica na odprtem polju nenehno ustavlja; dovolj ohlapen za polje pomeni, da tam, kjer šteje, ni prave zaščite.

Zato:

- **Ohlapneje** na širokih odprtih površinah, kjer trenutni odmik ne škodi.
- **Strožje** blizu ceste, strmega roba, ribnika ali cvetlične grede.
- Kjer se območja **prekrivajo**, velja **najstrožja** omejitev.
- Obstaja **polmer okoli postaje, v katerem se preverjanje preskoči**, ker je fiks tik ob postaji običajno slab — brez tega prizanesljivega območja varovalo kosilnici sploh ne bi pustilo oditi.

**Kako jo nastavite:** na zemljevidu **najprej** izberite območja ali kanale, nato odprite ⚙️, nastavite vrednost in pritisnite **Shrani omejitev za izbrane**. Shranjeni vnosi pokažejo značko 📍, ko se na zemljevidu z miško pomaknete nanje. **Počisti preglasitev na izbranih** jih vrne na globalno omejitev. Če ni izbrano nič, *je* vrednost, ki jo nastavite, globalna omejitev.

### Nastavljanje številk

Omejitev in polmer postaje uporabljata **gumba ▼ ▲ s poljem, v katero lahko tipkate**, ne drsnika. Držite gumb za hiter premik; korak je tem finejši, čim manjša je številka, zato je 0,05 m enako lahko doseči kot 87 m — česar drsnik čez celoten razpon nikoli ne bi zmogel, še posebej s palcem.

**Omejitev gre do 100 m; polmer okoli postaje do 15 m.** Omejitev 100 m se za trato sliši absurdno in za trato tudi je. Obstaja za postaje v garaži, skednju ali skrite za hišo, kjer lahko kosilnica javlja *več deset metrov* negotovosti, dokler ne zapelje ven na odprto. Tako visoka omejitev dejansko pomeni »tukaj ne varuj« — kar je povsem prav na mestu, kjer kosilnica tako ali tako navigira s kamero.

> **Če ste nekje nastavili ohlapno omejitev in se kosilnica vseeno ustavlja**, preverite, ali imate v1.39 ali
> novejšo. Pred tem je zaradi zelo slabe meritve Toolkit upošteval večino vaše posesti hkrati
> in nato uporabil najstrožjo omejitev, ki jo je kjer koli našel — zato ohlapna omejitev, ki ste jo nastavili za točno
> to mesto, nikoli ni mogla začeti veljati. Zdaj velja omejitev za mesto, kjer kosilnica dejansko je.

## 📡 Premor zaradi povezave (LoRa) po območjih 🧰

Ista zamisel, uporabljena za **radijsko povezavo** — in za večino ljudi je ta bolj uporabna.

Mrtve točke LoRa sledijo **terenu**, ne vaši trati. Za lopo, po pobočju navzdol, za kamnitim zidom: povezava tam izpade vsakič in na marsikaterem od teh mest kosilnica s kamero še naprej povsem dobro sledi poti. Ustavljanje košnje tam ni varnost, je le prekinitev. Dve območji naprej, ob cesti, pa je izpad povezave resnično razlog za ustavitev.

Zato vsako območje in vsak kanal ohrani vaše globalno vedenje, razen če mu določite eno od dveh preglasitev:

| Vedenje | Kaj se tam zgodi |
|---|---|
| *Brez preglasitve* (privzeto) | Uporablja vašo globalno nastavitev varovala povezave. **Počisti preglasitev na izbranih** vrne mesto sem |
| **Samo ob popolnem izpadu (prezri šibko)** | Pravi izpad še vedno povzroči premor; zgolj *šibka* povezava se **tukaj** prezre |
| **Tukaj nikoli ne ustavi** | Varovalo povezave je za to mesto povsem izklopljeno |

- Izberite območja/kanale na zemljevidu, odprite 📡 **Toplotna karta povezave ⚙️**, izberite **Vedenje za izbrane** in pritisnite **Shrani vedenje za izbrane**. Shranjena mesta ob premiku miške nanje pokažejo značko 📡.
- Kjer bi bila kosilnica lahko hkrati v več kot enem, velja **najstrožja** izbira — izjema nikoli ne preglasi strožjega soseda.
- Nastavitev po območju je lahko vedno samo *ohlapnejša* od globalne, nikoli strožja.
- **Preskoči blizu postaje** deluje tudi tukaj, iz istega razloga kot pri varovalu natančnosti: postaja v stavbi je trajna mrtva točka in premor tam pusti kosilnico obtičati prav na mestu, iz katerega mora znati zapeljati.

> **Začnite ozko.** Izvzemite točno tisto mrtvo točko, ki ste jo potrdili na toplotni karti povezave — ne
> cele polovice posesti. Varovalo obstaja, ker lahko kosilnica, ki izgubi popravke, zaide
> čez meje, in vsaka izjema je mesto, kjer vas varovalo pred tem ne more zaščititi.

Varovala, ki na podlagi vsega tega ukrepajo — začasno ustavijo in nadaljujejo košnjo — so opisana na strani **[Varnostna varovala in samodejna obnovitev](Safety-Guards-and-Auto-Recovery-sl)**.

## Praktičen potek dela

1. **Teden ali dva kosite kot običajno.** Pustite, da se obe toplotni karti napolnita.
2. **Najprej poglejte toplotno karto povezave.** Vsako stalno slabo območje je težava s postavitvijo baze ali s terenom — to odpravite, preden nastavljate kar koli drugega.
3. **Nato poglejte toplotno karto natančnosti.** Trajna slaba mesta pod drevesi ali ob hiši so fizika; načrtujte okoli njih.
4. **Nastavite omejitve natančnosti po območjih** — strogo tam, kjer je napaka draga, ohlapno, kjer ni.
5. **Izvzemite potrjene mrtve točke LoRa** — tiste, ki jih toplotna karta povezave vsakič pokaže rdeče in kjer veste, da kosilnica brez težav nadaljuje. Najprej uporabite *Samo ob popolnem izpadu (prezri šibko)*; po *Tukaj nikoli ne ustavi* sezite le tam, kjer niti popoln izpad ne povzroča težav.
6. **Vklopite varovala** v oknu ⚙️ vsake toplotne karte, da se kosilnica dejansko ustavi, namesto da kosi na slepo. Vsako varovalo deluje samostojno — za to ni treba vklopiti ničesar v Nastavitvah, okno pa sproti prikazuje, kaj varovalo vidi in kaj bi storilo.
7. **Preverite dnevnik izpadov** po vsakem dogodku »spet je izgubila povezavo«.

## Povezano

- Številke v živo in snemalnik RTK: **[Napredni podatki](Advanced-Data-Tab-sl)**
- Kaj začasno ustavi in nadaljuje košnjo: **[Varnostna varovala](Safety-Guards-and-Auto-Recovery-sl)**


## 🛰 Območja plavajočega fiksa in brez fiksa *(v1.46)*

Dve dodatni barvi poleg treh barv natančnosti, ki ju vklopite skupaj s **Pokaži območja plavajočega fiksa / brez fiksa**. Odgovarjata na drugačno vprašanje kot barve natančnosti: ne *kako tesen je bil fiks*, ampak *ali je sploh bil uporaben fiks*.

- **Plavajoči fiks** — kosilnica je tam dosegla le delni fiks, približno 40 cm namesto centimetrov. Običajno zaradi dreves, zidu ali strehe, ki ji zakrivajo pogled na nebo.
- **Brez fiksa** — ni rešitve RTK: bodisi s satelitov ni prišlo nič, bodisi le navaden GPS, natančen na metre — enako neuporaben za košnjo do meje.

**Mesta brez fiksa pred v1.46 niso bila nikoli zabeležena.** Nimajo meritve natančnosti, ki bi jo lahko shranili, zato jih je zemljevid preprosto izpustil — kar je pomenilo, da je manjkalo prav tisto, kar je bilo najbolj vredno videti. Zdaj se beležijo in **ne** vplivajo na povprečno in najslabšo natančnost, prikazano v nastavitvah toplotne karte, ker natančnosti nikoli niso izmerila.

Barvi se rišeta **nad** barvami natančnosti, zato območje brez fiksa nikoli ni skrito pod eno od njih. Delujeta tudi samostojno: izklopite toplotno karto natančnosti, ti dve pustite vklopljeni in prikazana so samo območja plavajočega fiksa in brez fiksa.
