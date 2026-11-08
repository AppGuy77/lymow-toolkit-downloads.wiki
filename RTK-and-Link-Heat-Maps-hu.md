🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt) · [🇨🇳 简体中文](RTK-and-Link-Heat-Maps-zh) · [🇵🇱 Polski](RTK-and-Link-Heat-Maps-pl) · [🇭🇷 Hrvatski](RTK-and-Link-Heat-Maps-hr) · [🇸🇮 Slovenščina](RTK-and-Link-Heat-Maps-sl) · [🇳🇴 Norsk bokmål](RTK-and-Link-Heat-Maps-nb) · [🇲🇾 Bahasa Melayu](RTK-and-Link-Heat-Maps-ms) · [🇮🇳 தமிழ்](RTK-and-Link-Heat-Maps-ta)

# RTK- és kapcsolati hőtérképek

Két független hőtérképréteg a térképen, mindegyiknek saját ⚙️ beállításai vannak. Megjeleníthető bármelyik, mindkettő vagy egyik sem. 🧰 Csak a Toolkitben érhetők el, **minden egyes nyírásból** épülnek fel, és **nem járnak plusz felhőhasználattal** – az adat amúgy is folyamatosan érkezik.

Két különböző kérdésre válaszolnak, és ha tudjuk, melyik melyikre, sok találgatást megspórolunk.

## 🛰 Több RTK-bázis *(v2.7.1)* 🧰

Ha **egynél több RTK-bázisállomást** használ – egy másodikat a telek egy távoli részéhez, vagy egy bázist, amelyet helyek között mozgat –, akkor minden mentett térképet **egy adott bázishoz** mértek fel. A fűnyíró nem rögzíti, hogy melyikhez, így egy térkép visszaállítása a fűnyírót a rossz bázishoz kötheti: ekkor **a két bázis közötti távolsággal eltolva** nyírna, bázis-eltérési hibát dobna, és a hőtérképeket rossz helyre festené.

A **Beállítások → Multiple RTK** ezt oldja meg:

- Felsorolja a **bázisait**. Az, amelyet a fűnyíró jelent, már ott van – adjon neki egy **nevet**, amelyet felismer (a sorozatszám-mezők elég szélesek ahhoz, hogy olvashatók legyenek). A többit sorozatszám és név alapján adja hozzá.
- Lehetővé teszi, hogy **minden mentett térképet hozzárendeljen egy bázishoz**. Minden térkép, amelyről **a Toolkitben biztonsági mentést készít**, meg van jelölve azzal a bázissal, amelyen készült, így magától kitöltődik; a régebbi térképeket egyszer, kézzel állítja be.
- **Visszaállításkor**, és egy **többtérképes futtatás minden váltásakor** a Toolkit **beköti a térkép bázisát, mielőtt a fűnyíró nyírni kezdene**, így a fűnyíró helyzete és mindkét hőtérkép a helyükre illeszkedik.
- A Toolkit csak **akkor vált bázist, amikor a fűnyíró a töltőállomásán áll** *(v2.8.0)*: a töltőállomástól távol kért
  visszaállítást egy üzenettel elutasítja, a többtérképes futtatás pedig előbb hazaküldi a fűnyírót – ha kint a gyepen
  váltana bázist, a fűnyíró a térképén kívülre kerülhetne.
- **Műholdkép bázisonként** *(v2.8.0)*. Minden bázis kissé másképp helyezi el a térképeit a műholdképen,
  ezért minden bázis **saját műholdkép-igazítást kap minden műholdkép-szolgáltatóhoz**. Minden bázissor
  jelzi, hogy igazítva van-e a képernyőn látható szolgáltatóhoz, a **Műholdkép igazítása** pedig biztonsági mentést készít a fűnyíró jelenlegi
  térképéről, betölti az adott bázis egyik térképét (a fűnyíró a töltőállomásán áll), és feloldva nyitja meg a térképet egy szalaggal: húzza a
  képet a helyére, és nyomja meg a **🔒 Műholdkép rögzítése** gombot. Ezután felajánlja a következő bázist, vagy a szokásos térkép
  visszaállítását. A bázisváltás magától átváltja az igazítást – Flottamódban is, ahol a műholdkép a kiválasztott
  fűnyíró bázisát követi, és az összes többi fűnyíró körvonalai ehhez igazodva eltolódnak. Egy még nem igazított bázis
  a helyszín igazítását használja; a v2.8.0 előtti igazítás annál a bázisnál marad meg, amelyen a fűnyíró akkor volt.
- Ez az oldal minden bázis **teljes sorozatszámát** mutatja; az eseménynapló csak az utolsó 4 karakterét.
- Egy térkép, amelyhez **nincs bázis rendelve**, megtartja azt a bázist, amelyen a fűnyíró most van – egyetlen bázissal rendelkező kertben semmi nem változik, ahol erre az oldalra egyáltalán nincs szükség.

Ez csak arról szól, hogy *melyik* bázisra hallgat a fűnyíró. Hogy az a bázis hol *érhető el*, azt az alábbi **Kapcsolati hőtérkép** mutatja.

## Először a két dolog, ami elromolhat

A fűnyíró **RTK GPS**-szel határozza meg a helyzetét: műholdas jeleket kap, *és* egy korrekciós adatfolyamot az **RTK-bázisállomástól**, amely egy **LoRa rádiókapcsolaton** át érkezik. Mindkettőnek működnie kell.

| Réteg | Melyik kérdésre válaszol | A rossz folt tipikus oka |
|---|---|---|
| 🛰 **Pontossági hőtérkép** | *Elég jól látja itt a fűnyíró az eget?* | Fák, épületek, kerítések, falakról visszaverődő jel |
| 📡 **Kapcsolati hőtérkép** | *Hallja még itt a fűnyíró a bázisállomást?* | Távolság, terep, fal vagy lejtő a bázis és a fűnyíró között |

**Ha a fűnyíró kicsúszik a határon, az általában kapcsolati, nem pontossági probléma.** Amikor a rádiókapcsolat megszakad, a korrekciók nem érkeznek meg, és a pozíció elcsúszik.

## 🛰 Pontossági hőtérkép

Színes rács, amely megmutatja, mennyire jó a **műholdas (RTK) pozíciófix** a telek különböző pontjain – éles / romló / gyenge.

Ezekre használható:

- **Az RTK-bázis elhelyezése.** Helyezze át, nyírjon, hasonlítsa össze. Ez a leggyorsabb módja annak, hogy találgatás helyett tényleg jobb helyet találjon.
- **Problémás sarkok felderítése** – az a fák alatti ágyás, ahol mindig kapkodni kezd.
- **Annak eldöntése, hol lazítson vagy szigorítson a határértékeken** (lásd lentebb).

## 📡 Kapcsolati hőtérkép

Mennyire jó a **bázis ↔ fűnyíró rádiókapcsolat** az egyes pontokon. Ez az, amelyik megtalálja a **holt kapcsolati zónákat**, valamint a felállás valódi **hatótávolsági és terepbeli korlátait**.

Ha egy távoli sarok itt tartósan piros, semmilyen GPS-hangolás nem segít – a fűnyíró ott nem hallja a bázisát. Helyezze a bázist magasabbra vagy központibb helyre, vagy fogadja el, hogy az a sarok más megközelítést kíván.

## Hogyan olvasható

**Megőrzés (nap)** *(v2.9.2, Térkép ⚙️)*: a Kapcsolati hőtérkép és a Pontossági hőtérkép egyaránt az utolsó 1–365 napot őrzi meg (30-at, ha
nem módosítja); a régebbi méréseket a rendszer óránként eltávolítja.

- Mindkettő **erősebben súlyozza a friss menetet**, így egy **tartós** holt zóna élesen kirajzolódik, míg egy egyszeri kiugrás elhalványul. Ez szándékos – megakadályozza, hogy egyetlen rossz délután véglegesen beszínezze a térképet.
- **Vigye az egeret bárhová**, hogy leolvassa az adott pont pontos értékeit.
- **Válasszon saját színeket** minden sávhoz egy palettáról – nem kell hexkódot begépelni.
- Csak ott festenek, **ahol a fűnyíró ténylegesen járt**. Az üres területek azt jelentik, hogy még nincs adat, nem azt, hogy jó az adat.

## 📡 Automatikus kiesési napló 🧰

Ha a fűnyíró **véletlenszerűen elveszíti az RTK-kapcsolatot és offline állapotba kerül** – majd percekkel később visszatér, néha miután kicsúszott a határon –, ezt itt elkapja Ön helyett.

A Toolkit **magától rögzít minden kiesést és helyreállást**, a következőkkel:

- **időbélyeg**
- a **hely**, ahol történt
- a **kapcsolati értékek** az adott pillanatban

Így egy ritka, véletlenszerű kiesés is rögzül **anélkül, hogy egy diagnosztikai képernyő előtt ülve várná, mikor következik be**. A **Kapcsolati hőtérkép ⚙️** ablakában olvasható.

Ez a leghasznosabb dolog, amit egy „a fűnyíróm folyton offline lesz” probléma bejelentésekor csatolni lehet.

## 🛰 Zónánkénti RTK-pontossági határértékek 🧰

Beállítható, **mennyire pontosnak kell lennie a GPS-fixnek, mielőtt a Toolkit szünetelteti a fűnyírót** – és ez **külön-külön megadható minden zónára vagy átjáróra**.

Miért fontos ez: egyetlen globális küszöb lehetetlen választás elé állít, ha a telek vegyes. Ha elég szigorú az út menti sávhoz, akkor a fűnyíró folyton megáll a nyílt mezőn; ha elég laza a mezőhöz, akkor ott nincs valódi védelem, ahol számítana.

Tehát:

- **Lazább** a nyílt területeken, ahol egy pillanatnyi elcsúszás ártalmatlan.
- **Szigorúbb** út, meredek lejtés, tó vagy virágágyás közelében.
- Ahol a zónák **átfednek**, a **legszigorúbb** határérték érvényesül.
- Van egy **sugár a töltőállomás körül, ahol a Toolkit átugorja az ellenőrzést**, mert a fix a töltőállomásnál általában rossz – e türelmi zóna nélkül a védelem soha nem engedné el a fűnyírót.

**Beállítás menete:** **először** jelölje ki a zónákat vagy átjárókat a térképen, majd nyissa meg a ⚙️-t, adja meg az értéket, és nyomja meg a **Határérték mentése a kijelöltekre** gombot. A mentett bejegyzések 📍 jelvényt mutatnak, ha az egeret rájuk viszi a térképen. A **Felülírás törlése a kijelölteken** visszaállítja őket a globális határértékre. Ha semmi nincs kijelölve, a megadott érték *maga* a globális határérték.

### A számok beállítása

A határérték és a töltőállomás körüli sugár **▼ ▲ gombokkal, egy beírható mezővel** állítható, nem csúszkával. Tartsa lenyomva a gombot a gyors mozgáshoz; a lépésköz annál finomabb, minél kisebb a szám, így a 0,05 m ugyanolyan könnyen eltalálható, mint a 87 m – amit egy az egész tartományt átfogó csúszka soha nem tudna, főleg ujjal.

**A határ legfeljebb 100 m lehet; a töltőállomás körüli sugár legfeljebb 15 m.** A 100 m-es határ egy gyephez képtelenségnek hangzik, és egy gyephez az is. Azért van, hogy a garázsban, pajtában vagy a ház mögé bújtatott töltőállomások esetén is működjön, ahol a fűnyíró *több tíz méter* bizonytalanságot jelezhet, amíg ki nem tolat a nyílt terepre. Ilyen magas határérték beállítása gyakorlatilag azt jelenti: „itt ne legyen védelem” – ami pontosan helyes egy olyan helyen, ahol a fűnyíró amúgy is a kamerájával navigál.

> **Ha valahol laza határértéket állított be, és mégis megáll**, győződjön meg róla, hogy a v1.39
> vagy újabb verziót használja. Azelőtt egy nagyon rossz leolvasás miatt a Toolkit egyszerre a telek nagy részét vette figyelembe,
> majd a bárhol talált legszigorúbb határértéket alkalmazta – így az adott helyre beállított laza határérték
> soha nem léphetett életbe. Annak a helynek a határértéke nyer, ahol a fűnyíró éppen van.

## 📡 Zónánkénti kapcsolati (LoRa) szüneteltetés 🧰

Ugyanez az elv a **rádiókapcsolatra** alkalmazva – és a legtöbb embernek ez a hasznosabb.

A LoRa holt pontjai a **terepet** követik, nem a gyepet. Egy fészer mögött, egy lejtőn lefelé, egy kőfalon túl: a kapcsolat ott minden alkalommal megszakad, és e helyek jó részén a fűnyíró tökéletesen tovább követi magát a kamerájával. Ott leállítani a nyírást nem biztonság, csak megszakítás. De két zónával arrébb, egy út mellett a megszakadt kapcsolat valóban ok a megállásra.

Így minden zóna és átjáró a globális viselkedést követi, hacsak nem ad neki két felülírás egyikét:

| Viselkedés | Mi történik ott |
|---|---|
| *Nincs felülírás* (alapértelmezett) | A globális kapcsolatvédelmi beállítást használja. A **Felülírás törlése a kijelölteken** ide állít vissza egy helyet |
| **Csak teljes kiesésnél (a gyengét figyelmen kívül hagyja)** | Egy valódi kiesés továbbra is szünetet okoz; egy pusztán *gyenge* kapcsolatot **itt** figyelmen kívül hagy |
| **Itt soha ne szüneteljen** | A kapcsolatvédelem teljesen ki van kapcsolva azon a helyen |

- Jelölje ki a zónákat/átjárókat a térképen, nyissa meg a 📡 **Kapcsolati hőtérkép ⚙️**-t, válassza ki a **Viselkedés a kijelöltekhez** értéket, nyomja meg a **Viselkedés mentése a kijelöltekre** gombot. A mentett helyek 📡 jelvényt mutatnak, ha rájuk viszi az egeret.
- Ahol a fűnyíró egyszerre több helyen is lehet, a **legszigorúbb** választás érvényesül – egy kivétel soha nem írja felül a szigorúbb szomszédot.
- Egy zónánkénti beállítás mindig csak *lazább* lehet a globálisnál, szigorúbb soha.
- A **Kihagyás a töltőállomás közelében** itt is működik, ugyanazon okból, mint a pontosságvédelemnél: egy épületben lévő töltőállomás állandó holt pont, és ott megállni azt jelenti, hogy a fűnyíró pont azon az egy helyen ragad, ahonnan ki kell tudnia hajtani.

> **Kezdje szűken.** Csak azt a konkrét holt pontot mentesítse, amelyet a Kapcsolati hőtérképen megerősített – ne
> a telek egész felét. A védelem azért van, mert egy fűnyíró, amely elveszti a korrekciókat, kicsúszhat a határon,
> és minden kivétel egy hely, ahol ez nem történhet meg.

A mindezekre reagáló védelmek – a nyírás szüneteltetése és folytatása – a **[Biztonsági védelmek és automatikus helyreállítás](Safety-Guards-and-Auto-Recovery-hu)** oldalon találhatók.

## Gyakorlati munkamenet

1. **Nyírjon a szokásos módon egy-két hétig.** Hagyja, hogy mindkét hőtérkép feltöltődjön.
2. **Először a Kapcsolati hőtérképet nézze meg.** Bármely tartósan rossz terület bázis-elhelyezési vagy terepbeli probléma – ezt javítsa, mielőtt bármi mást hangolna.
3. **Aztán nézze meg a Pontossági hőtérképet.** A fák alatt vagy a ház mellett tartósan gyenge foltok fizika kérdései; tervezzen ezek köré.
4. **Állítson be zónánkénti pontossági határértékeket** – szigorút ott, ahol egy hiba drága, lazát ott, ahol nem.
5. **Mentesítse a megerősített LoRa holt pontokat** – azokat, amelyeket a Kapcsolati hőtérkép minden alkalommal pirosan mutat, és ahol tudja, hogy a fűnyíró rendben tovább megy. Először a *Csak teljes kiesésnél (a gyengét figyelmen kívül hagyja)* opciót használja; az *Itt soha ne szüneteljen* csak ott, ahol még egy teljes kiesés sem okoz gondot.
6. **Kapcsolja be a védelmeket** az egyes hőtérképek ⚙️ ablakában, hogy a fűnyíró tényleg megálljon, ne vakon
   nyírjon. Minden védelem önállóan működik — a Beállításokban semminek nem kell bekapcsolva lennie, és az ablak élőben
   mutatja, mit lát a védelem és mit tenne.
7. **Ellenőrizze a kiesési naplót** minden „megint offline lett” eset után.

## Kapcsolódó

- Élő értékek és az RTK-rögzítő: **[Részletes adatok](Advanced-Data-Tab-hu)**
- Mi szünetelteti és folytatja a nyírást: **[Biztonsági védelmek](Safety-Guards-and-Auto-Recovery-hu)**


## 🛰 Float és nincs fix területek *(v1.46)*

Két további szín a három pontossági szín mellett, amelyek a **Float / nincs fix területek megjelenítése** kapcsolóval együtt jelennek meg. Más kérdésre válaszolnak, mint a pontossági színek: nem arra, hogy *mennyire volt szoros a fix*, hanem arra, hogy *volt-e egyáltalán használható fix*.

- **Float fix** – a fűnyíró ott csak részleges fixet ért el, nagyjából 40 cm-t centiméterek helyett. Általában fák, fal vagy tető takarja el az égre való rálátását.
- **Nincs fix** — nincs RTK-megoldás: vagy semmi a műholdakról, vagy csak hagyományos GPS,
  méteres pontossággal — a határig nyíráshoz ugyanúgy használhatatlan.

**A nincs fix pontokat a v1.46 előtt soha nem rögzítette a Toolkit.** Nincs hozzájuk tárolható pontossági érték, így a térkép egyszerűen elhagyta őket – ami azt jelentette, hogy pont a leginkább látni érdemes dolog hiányzott. Most már rögzülnek, és **nem** befolyásolják a hőtérkép beállításaiban látható átlagos és legrosszabb pontossági értékeket, mert soha nem mértek pontosságot.

A két szín a pontossági színek **fölé** fest, így egy nincs fix folt soha nem tűnik el alattuk. Önállóan is működnek: kapcsolja ki a pontossági hőtérképet, és hagyja ezeket bekapcsolva, ekkor csak a Float és a nincs fix területek látszanak.
