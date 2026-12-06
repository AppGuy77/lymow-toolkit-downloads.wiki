🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt) · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · [🇵🇱 Polski](Safety-Guards-and-Auto-Recovery-pl) · [🇭🇷 Hrvatski](Safety-Guards-and-Auto-Recovery-hr) · [🇸🇮 Slovenščina](Safety-Guards-and-Auto-Recovery-sl) · [🇳🇴 Norsk bokmål](Safety-Guards-and-Auto-Recovery-nb) · [🇲🇾 Bahasa Melayu](Safety-Guards-and-Auto-Recovery-ms) · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Biztonsági védelmek és automatikus helyreállítás

🧰 **Csak a Toolkit.** A háttérben fut, figyeli a fűnyíró **állapotát** és a **hiba- és
figyelmeztető kódjait** is, és automatikusan közbelép — szünetelteti a nyírást, amikor romlanak a
körülmények, illetve törli a hibákat és folytatja, ha ezek a mindennapos téves riasztások.

Mindent a **[Beállítások](Settings-Tab-hu)** oldalon állíthat be. Minden lehetőséghez tartozik egy **?** buboréksúgó, amely
közérthetően elmagyarázza, és minden rész egymástól függetlenül be- vagy kikapcsolható. Több fűnyíró esetén
a Figyelmeztetések és hibák tetején lévő **Azonos beállítások minden fűnyíróhoz** *(v2.8.1)* minden fűnyírónak egyetlen közös
beállításkészletet ad; kikapcsolva egy listából választhatja ki, mely fűnyírókat módosítja, és minden mentés megnevezi őket.

> ### ⚠️ Olvassa el, mielőtt bármelyikre támaszkodna
> - **Csak akkor működik, amíg a Toolkit fut.** Ezért fontos a mindig aktív háttér-
>   szolgáltatás. Toolkit kikapcsolva = nincsenek védelmek.
> - **Nem helyettesíti a felügyeletet.** Semmitől nem lesz biztonságos a fűnyírót emberek,
>   háziállatok vagy kezek közelében őrizetlenül hagyni. Lásd: **[Biztonság és felelősségkizárás](Safety-and-Disclaimer-hu)**.
> - **A fűnyíró saját firmware-e mondja ki a végső szót.** Nem hajlandó mozogni, amíg valódi
>   veszély — például megemelés vagy megdöntés — áll fenn, bármit is kér a Toolkit. És ez
>   pontosan így helyes.

---

## Minden hibának saját újraindítási beállítása van

*(v1.46)* A **Beállítások → Figyelmeztetések és hibák** alatt a fűnyíró által jelezhető hibák és figyelmeztetések
az érintett géprész szerint vannak csoportosítva — **Kés és vágás, Hajtás és kerekek, Elakadás, csúszás és
akadályok, Dokkolás, töltés és akkumulátor, Navigáció és útvonal, RTK és helymeghatározás, Érzékelők és kamera, Belső és
ismeretlen leállások**, **Egyéb hibák** (minden további kód, amelyet a fűnyíró jelezhet), valamint egy zárolt **Biztonságkritikus
(soha nem indul újra)** csoport.
Nyisson meg egy kategóriát, hogy lássa, mit jelentenek az egyes hibák, és válasszon két dolgot: újraindítsa-e miattuk a
Toolkit a nyírást, és **hányszor**.

Ez azt jelenti, hogy egy lökhárító-koccanás akár tucatszor is újrapróbálkozhat, míg egy halott kamera egyáltalán
nem. A v1.46 előtt egyetlen kapcsoló és egyetlen „max. újraindítási kísérlet” mező vonatkozott egyszerre minden hibára.

**A KIKAPCSOLT hibát nem hagyja figyelmen kívül.** A fűnyíró ekkor is megáll, ekkor is kap riasztást, és bekerül
az Eseménynaplóba is. A Toolkit csupán nem indítja újra Ön helyett — pontosan úgy, ahogy a fűnyíró a Toolkit
nélkül viselkedik.

### Alapból bekapcsolva

A legtöbb hiba alapból újraindul — kapcsolja **ki** azokat, amelyeket inkább maga
néz meg. Ezek **kikapcsolva** indulnak: **Leállt, hibakód nélkül**, **A Toolkit által nem
ismert kód** *(v2.8.0)*, **Késmotor túláram (E#78)**, **Az inicializálás többször sikertelen (E#85)**, **Kés
elakadt sűrű fűben (E#89)**, **Késmotor túlmelegedés (E#90)**, valamint azok a kódok, amelyeket a Toolkit a v2.8.6-ban nevezett meg először — akkumulátor-, frissítési, WiFi-,
Bluetooth-, térkép-, átjáró- és érzékelőhibák az **Egyéb hibák** alatt —, amelyek továbbra is ismeretlen kódként viselkednek
(tehát csak akkor indulnak újra, ha **A Toolkit által nem ismert kód** sort bekapcsolta). Minden sor
mutatja, hogy be van-e kapcsolva.

**A Toolkit által nem ismert kód** minden olyan hibakódra vonatkozik, amelynek nincs neve. Senki sem tudja megmondani, hogy
biztonságos-e egy ilyen kód után újraindítani — kettőről kiderült, hogy „térképen kívül” jelent, és az újraindítások újra meg újra
nekivezettek egy fűnyírót egy garázskapunak —, ezért a Toolkit nem nyúl hozzá, hacsak be nem kapcsolja a sort.

### Hibák, amelyekhez mindig Önre van szükség

**Megemelve, emelés blokkolva, veszélyes leejtés, túlzott dőlés, határon kívül, térképen kívül (#86, #87) és az útvonaltervező
elveszíti a fűnyíró pozícióját (#88)** *(az utolsó három a v2.8.0-tól)*. Amíg ezek egyike aktív, a
Toolkit **egyáltalán semmit** nem küld a fűnyírónak — nem törli a hibát, és nem indítja újra.
A firmware okkal állt le, egy megemelt fűnyíró újraindítása pedig azt jelenti, hogy a kések ott forognak, ahol kezek
vannak. Ezek nem szerepelnek a kategóriákban, mert nincs rajtuk mit beállítani.

### Hogyan zajlik az újraindítás

A Toolkit **törli a hibát**, kivárja a **Várakozás újraindítás előtt** visszaszámlálást, **Folytatást** küld, és
ezt az adott hiba saját számáig ismétli, mielőtt feladja és riasztást küld. A riasztások megnevezik a tényleges
hibát — pl. *„Kamerajel elveszett (#32)”*.

Az újraindítás nem tüntethet el egy valódi hibát. Ha az ok még fennáll, a fűnyíró egyszerűen újra leáll —
pontosan ezt korlátozza az újrapróbálkozás-szám.

**Egy incidens, egy számlálás** *(v2.8.0)*. Ha ugyanaz a hiba az utolsó újraindítása után 10 percen belül visszatér,
az annak az újraindításnak a számlálását folytatja ahelyett, hogy újat kezdene, és a számlálás csak 30 másodpercnyi
valódi nyírás után kezdődik elölről. Korábban bármely folytatás, amely 3 másodpercig haladt, lenullázta, így egy fűnyírót újra
meg újra vissza lehetett küldeni ugyanahhoz az akadályhoz.

**A folytatás megerősített, nem feltételezett** (v1.45.0). A parancs elküldése és a siker jelentése nem ugyanaz,
mint hogy a fűnyíró tényleg elindul — a v1.45.0 előtt a Toolkit az előbbit tette, és egy megemelt vágóegység után
csak nagyjából minden negyedik fűnyíró indult el valóban. Most figyeli a fűnyíró saját állapotát, és **addig
küldi újra, amíg a fűnyíró tényleg dolgozni nem kezd**, majd rögzíti az eredményt az eseménynaplóban:
**`resume_confirmed`** a szükséges kísérletek számával, vagy **`resume_not_confirmed`** azzal az állapottal,
amelyben a fűnyíró elakadt. Ha a fűnyíró nem indul újra, ezt a második bejegyzést keresse — és érdemes
mellékelni, ha hibát jelent.

### Mi került át a v1.46-ban

Ezeknek korábban saját mezőjük volt, most az adott hiba saját sorában lévő beállítás. A korábbi választásai
átkerültek.

| Régen | Most |
|---|---|
| Késfigyelmeztetések bevonása a figyelésbe | A **Kés és vágás** alatti W#11 / W#12 / W#13 / W#32 sorok |
| Lökhárító-beszorulás automatikus törlése (E44) + Max. E44 törlési kísérlet | A **Lökhárító beszorult (E#44)** sor az Akadályok és lökhárító alatt |
| Max. újraindítási kísérlet (egy közös korlát mindenre) | Minden hiba saját száma |
| Alacsony töltöttségnél (#31) vissza a töltőállomásra | Az **Alacsony töltöttség (E#31)** sor — tölteni tér vissza, így nincs újrapróbálkozás-száma |

A **Motor túlmelegedés (E#2)** és a **Késmotor túlmelegedés (W#11)** a v1.46-tól Önre várt; a v1.55.0 óta
a többi megnevezett hibához hasonlóan alapból újraindulnak — kapcsolja ki a soraikat, ha inkább maga ellenőrzi őket.

### RTK-hiba helyreállítása

A firmware saját RTK- és helymeghatározási **hibái** mostantól közönséges sorok a hibalistában, az **RTK és helymeghatározás** alatt, és újraindulnak, hacsak ki nem zárja őket — a Térkép lapon már nincs külön kapcsoló *(v1.55.0)*. Ami különleges bennük, az változatlan: a rossz fix egy **állapot, nem esemény**, ezért egyet törölni, amíg a fix még rossz, csak újra kiváltja. A Toolkit ezért minden próbálkozás előtt megvárja, amíg a fix visszatér és **marad**, és egy visszatartott próbálkozás nem kerül semmibe. Ez más, mint az alábbi pontossági és kapcsolat-őrök — azok a mért minőséget figyelik, és megvárják, amíg **helyreáll**, számolás nélkül.

## 🛟 Vágóegység emelése kiszabaduláshoz

A sűrű fűben elakadt fűnyíró általában **késbeszorulást** jelez; a terepen felfekvő pedig **elakadást** vagy
**kerékcsúszást**. Mindkét esetben a vágóegység megemelése rendszerint elég ahhoz, hogy ki tudjon hajtani.

Ha ez be van kapcsolva, a helyreállítás így alakul: **hiba törlése → vágóegység a legmagasabb fokozatba →
folytatás**. Ezután visszatér a normál magassághoz, amint a fűnyíró a beállított ideig **tisztán** nyírt —
bármilyen új hiba újraindítja ezt az időzítést, így a vágóegység soha nem ereszkedik vissza egyenesen abba a
foltba, amely beszorította.

| Beállítás | |
|---|---|
| **Vágóegység emelése kiszabaduláshoz** | Be/ki — **alapból ki**, mivel megváltoztatja a gyep vágásmagasságát |
| **Vágóegység-emelési kísérletek** | 1–5, alapértelmezett **2** |
| **Normál magasság visszaállítása ennyi után** | A tiszta nyírás másodpercei, alapértelmezett **90** |

- **Kizárólag** beszorulási / elakadási / csúszási hibáknál használatos. Lökhárító-, akkumulátor-, GPS- vagy
  kamerahiba soha nem emeli meg a vágóegységet — a magasabb vágóegység egyiket sem oldja meg.
- **Szándékosan korlátozott.** Ha elfogytak a kísérletei, a Toolkit leáll, szüneteltetve hagyja a fűnyírót, és
  riasztást küld. Egy valóban beszorult kést, vagy egy még maximális magasságban is ténylegesen elakadt fűnyírót
  nem szabad a végtelenségig próbálgatni.
- A magasság **mindig visszaáll** — akkor is, ha a nyírás véget ér, ha megszakítja, vagy ha a Toolkit a mentés
  közben újraindul. Soha nem marad megemelve.
- Minden emelés és visszaállítás bekerül az **Eseménynaplóba** a magasságokkal és a kísérlet sorszámával együtt.

## Késellenállás — beszorulás, elakadás, túláram, túlmelegedés

Elkapja a küszködő vagy leállt kést **akkor is, ha a fűnyíró még „Nyírás” állapotot jelez**. Szünetelteti a
fűnyírót, és a fentiekkel azonos beállítások szerint áll helyre.

Ez az, ami megóvja a késmotort attól, hogy nedves, sűrű fűben agyonhevítse magát.

## Lökhárító beszorult (E#44)

A leggyakoribb **téves riasztás** ezeken a gépeken. A sora a **Lökhárító beszorult (E#44)** az **Elakadás,
csúszás és akadályok → Akadályok és lökhárító** alatt, alapból bekapcsolva: a Toolkit **törli és folytatja**, legfeljebb az adott
sor kísérletszámáig (1–100; üresen az általános **Kísérletek** érték érvényes).

A v1.45.0 óta előbb kivárja a **Várakozás újraindítás előtt (másodperc)** időt, mint minden más hiba. Korábban
azonnal törölt, bármit is állított be ott, amitől a beállítás hibásnak tűnt.

## Elakadás / ellenállás („kiszabadulás”)

Az „elakadt – szabadul” a fűnyíró **saját manővere**: nekiment valaminek, tolat, fordul és újra próbálkozik — általában másodperceken belül kiszabadul. **A fűnyíró leállítása, ha ellenállásba ütközik** először **30 másodpercet** ad neki, hogy magától kiszabaduljon, ahogy a hivatalos app is teszi, és csak akkor szünetelteti, ha ezután is elakadva marad. A v2.2.3 előtti minden verzió abban a pillanatban szüneteltette, amint ez az állapot megjelent. A kés-elakadás kód (beszorult kés) továbbra is azonnal kezelve van. Az újraindításról ezután a „Fűnyíró elakadt – próbál kiszabadulni” sor dönt az Elakadás, csúszás és akadályok alatt.

Az eseménynapló rögzíti a pillanatot, amikor elkezdődik: **A fűnyíró ellenállásba ütközött — hagyjuk kiszabadulni**. Ha ezt naponta többször látja egy helyen, ott akadály vagy perem van, amelyen a fűnyíró újra és újra fennakad.

## 🛰 RTK pontosságvédelem — Szünet RTK-vesztéskor

Szünetelteti a nyírást, amikor **az RTK elvész** — nincs fix, vagy csak egyszerű GPS —, és folytatja, amint helyreáll, hogy ne nyírjon
akkor, amikor bizonytalan, hol van.

*(v2.14.9)* A kapcsolója, a **Szünet RTK-vesztéskor** (Térkép → RTK-pontosság), **ugyanaz a kapcsoló, mint a hivatalos Lymow-alkalmazás
Szünet RTK-vesztéskor kapcsolója**, és a fűnyíró tárolja: kapcsolja be vagy ki bármelyikben, és a másik ugyanazt mutatja. Bekapcsolva a fűnyíró
magától is megáll, ha az RTK tartósan hiányzik (előbb legfeljebb 30 percig a kamerájára hagyatkozva halad), a Toolkit pedig szünetelteti a nyírást,
amint az RTK elvész, és folytatja, ha az RTK újra jó. A kapcsoló alatti sor azt mutatja, amit a fűnyíró jelent.

A védelem önállóan működik: a Beállításokban semminek nem kell bekapcsolva lennie. További kiváltó okokat adhat hozzá *(v2.14.11)*:

- **Szünet gyenge pontosság esetén is** — alapból kikapcsolva — a **Szünet, ha a pontosság rosszabb, mint** határértékkel: szünet, amíg
  a fűnyírónak még van RTK-ja, de a becsült pontossága rosszabb a határértéknél (egy RTK Fixed állapotú fűnyíró fák alatt
  ±0,40 m-t is jelezhet). Bekapcsolva maradt, ha a v2.14.11 előtt módosította a határértéket. Egy zónához vagy
  átjáróhoz mentett határérték ott mindenképpen érvényes.
- **Szünet float fix esetén is** (a fűnyíró Float mérése, nagyjából 40 cm)
- **Szünet akkor is, ha nincs fix** (egyáltalán nincs műholdas fix, vagy csak egyszerű, méterpontos GPS). Két mérésből ítélve: a fűnyíró helymeghatározási jelzőjéből és az RTK-vevő saját állapotából, amelyet az őr néhány másodpercenként lekérdez — a vevő friss Fix vagy Float mérése fixnek számít, mert a jelző önmagában minden töltőállomásról való indulás után 5–30 másodpercig Csak GPS-t mutat, miközben a vevő centiméteres pontossággal Fix marad (v2.2.2)

A két kiegészítő szabály szürke, amíg maga a védelem nincs bekapcsolva — egy beállítás soha nem kapcsolható be a
szükséges kapcsoló nélkül, és a szürke beállításra koppintva megjelenik, melyik kapcsoló kell hozzá. Az ablak élőben
mutatja, mit lát a védelem és mit tenne, minden szünetet a fűnyíró saját Szüneteltetve állapota erősít meg, és az a
szünet, amelyet a védelem visszatartott (a töltőállomás kihagyási sugarán belül, dokkolás közben) vagy nem tudott
megerősíteni, bekerül az eseménynaplóba.

A küszöbök **zónánként vagy átjárónként** állíthatók — szigorúan egy út mellett, lazán a nyílt terepen. Lásd:
**[RTK- és kapcsolati hőtérképek](RTK-and-Link-Heat-Maps-hu)**.

**Fészerben vagy garázsban álló töltőállomás** *(v2.14.11)*: a fix a töltőállomásnál rendszerint gyenge, ezért a védelem soha nem tart szünetet
a térkép **dokkoló átjáróján**, sem a töltőállomásról kifelé vezető úton a nyírás első jó fixéig — ehhez nem kell semmit beállítani.
A **Kihagyás a töltőállomás közelében** ehhez egy saját távolságot ad hozzá (legfeljebb 15 m). A dokkoló átjáróhoz mentett határérték
ott továbbra is érvényes.

Minden szünet és folytatás **naplózásra kerül az akkori helyszínnel és pontossággal** együtt.

**Mindig Ön dönt** *(v2.8.1)*: ha a **Feladat megszakítása**, a **Szünet** vagy a **Dokkolás** gombot nyomja meg, miközben az RTK- vagy a
kapcsolatvédelem saját szünetet tart, a védelem elengedi a fűnyírót — később sem folytatja a nyírást, amikor a jel visszatér. Az
eseménynapló ezt rögzíti („A védelem automatikus folytatása elvetve”).

**Az Ön folytatása is győz** *(v2.14.11)*: ha folytatja a nyírást — a hivatalos alkalmazásból, egy másik Toolkitból vagy ebből —, miközben
az RTK- vagy a kapcsolatvédelem szünetet tart vagy szüneteltetne, az a védelem **félreáll**, ahelyett hogy újra szüneteltetné. Akkor
figyel újra, ha a jele néhány másodpercig jó volt, vagy a fűnyíró visszaért a töltőállomásra. Az eseménynaplóban „A védelem
félreáll” és „A védelem újra figyel” olvasható.

**Amit a képernyőn lát** *(v2.14.11)*: a védelem által küldött és a fűnyíró által végrehajtott szünet soha nem jelenik meg „Egy parancsot nem
sikerült elküldeni” üzenetként, akkor sem, ha a felhő lassan erősíti meg (például ha a hivatalos alkalmazás ugyanazzal a fiókkal nyitva van)
— a válasz a fűnyíró saját Szüneteltetve állapota. Az ismétlődő riasztás egyszer jelenik meg, számlálóval (×3). A védelem beállításainak
minden módosítása bekerül az eseménynaplóba a régi és az új értékkel.

## 📡 RTK kapcsolatvédelem

Egy **külön, független** védelem, amely abban a pillanatban szünetelteti a nyírást, amint **az RTK-bázis és a
fűnyíró közötti rádiókapcsolat megszakad**.

Ez az a hibajelenség, amikor a fűnyíró nem kap több korrekciót, és **kisodródik a határon kívülre** — ez más
probléma, mint egy gyenge műholdas fix, ezért külön védelem foglalkozik vele.

- **Helyben szünetel**, vár, és **automatikusan folytatja**, amint a kapcsolat stabilan visszatér.
- Szándékosan **nem dokkol automatikusan**, mert a dokkoláshoz szintén kell a kapcsolat.
- Választható: *akkor is szüneteltet, ha a kapcsolat csak gyenge*, nem csak teljesen megszakadt.
- **Zónánként és átjárónként:** a LoRa holtpontok a terepet követik, és sokban közülük a fűnyíró a kamerája
  alapján rendben követi az útját — így minden zóna vagy átjáró megtarthatja a globális beállítást (nincs felülírás, ez az alapértelmezett), vagy
  beállítható **Csak teljes kiesésnél (a gyengét figyelmen kívül hagyja)** vagy **Itt soha ne szüneteljen** értékre. Ahol átfedik egymást, a legszigorúbb érvényesül, és egy zónánkénti beállítás mindig csak
  lazább lehet a globálisnál.
- **Kihagyás a töltőállomás közelében:** egy garázsban vagy pajtában lévő töltőállomás állandó holtpont;
  megadhatja a védelemnek, hogy egy adott távolságon belül (legfeljebb 15 m) hagyja békén a fűnyírót, így nem reked meg az egyetlen
  olyan helyen, ahonnan ki kell tudnia hajtani.

Mindkettő a térkép 📡 **Kapcsolati hőtérkép ⚙️** részében állítható — lásd:
**[RTK- és kapcsolati hőtérképek](RTK-and-Link-Heat-Maps-hu)**.

Futtathatja a pontosságvédelem mellett, önmagában, vagy egyiket sem — együttműködnek, így soha nem kerülnek
összetűzésbe azon, mikor folytassanak. Minden szünet és folytatás naplózásra kerül a helyszínnel és a kapcsolati
értékekkel együtt.

## Alacsony töltöttség (#31) → vissza a töltőállomásra

Az alacsony töltöttség miatti hiba **tölteni, majd automatikusan folytatni** küldi a fűnyírót, ahelyett hogy valahol az
udvaron hagyná megrekedni.

---

## 🏠 A fűnyíró saját „hiba esetén vissza a töltőállomásra” funkciója

A fűnyírónak van egy **saját** beállítása, amely hazaküldi abban a pillanatban, amint bármilyen hibába ütközik.
Ez ugyanaz a beállítás, mint a hivatalos Lymow-alkalmazásban, és a Toolkit mostantól megjeleníti és beállítja
(**Beállítások → Figyelmeztetések és hibák**), így a kettő soha nem mondhat ellent egymásnak.

**Felülírja az automatikus folytatást, és mindig ez győz.** A fűnyíró egy hibától számított másodperceken belül
cselekszik, míg az automatikus folytatás szándékosan vár (alapból 15 másodpercet) a törlés és a folytatás előtt.
Így ha ez be van kapcsolva, a szokásos eredmény egy **a töltőállomáson töltő, befejezetlen nyírással** talált
fűnyíró, nem pedig egy magától újrainduló.

- Hagyja **bekapcsolva**, ha inkább azt szeretné, hogy egy bajba jutott fűnyíró biztonságosan hazaálljon.
- Kapcsolja **ki**, ha azt szeretné, hogy az automatikus folytatás ott indítsa újra, ahol megállt.

Mivel a kettő nem működhet egyszerre, **a Biztonsági automatikus szünet engedélyezése bekapcsolása ezt kikapcsolja
a fűnyírón** — ténylegesen el is küldi, és a kapcsolót zárolva, kikapcsolt állapotban, az okkal együtt mutatja. A
v1.45.0 előtt a Toolkit azt állította, hogy ezt megtette, de valójában semmit nem küldött, így a fűnyíró tovább
hajtott haza, miközben a képernyő mást mutatott.

Akárhogy is, a Toolkit rögzíti az átadást az eseménynaplóban.

**Hogy ezután visszaküldi-e a fűnyírót, az az Ön döntése, nem a Toolkité.** A v1.46.2-től egy befejezetlen nyírás
csak akkor folytatódik töltés után, ha a **Töltés és folytatás** be van kapcsolva
(**Beállítások → Töltés és folytatás**, a fűnyírón tárolva) — az **Ön** „Folytatás, ha feltöltve eddig:”
szintjén indul ki, és bekapcsolt **Ne zavarjanak** mellett csak a fűnyíró Kezdési és Befejezési ideje között, ahogy maga a fűnyíró is.
Ha ez a beállítás ki van kapcsolva, a nyírás parkolva marad, amíg saját maga nem folytatja.

**A dokkolás utasítás.** Ha a Dokkolás gombbal hazaküldi a fűnyírót, otthon marad akkor is, ha a Töltés és
folytatás be van kapcsolva — a v2.7.4-től a Toolkit újraindulása vagy frissítése után is, és ha a töltőállomáson hibakódot
jelez, a Toolkit soha nem „törli és folytatja”, hogy onnan kiküldje. Csak a **Folytatás** vagy egy új nyírás indítása küldi
ki újra. Ha egy másik Toolkit vagy alkalmazás továbbra is ugyanazt a Lymow-fiókot használja, a Toolkit semmit sem indít újra
magától, amíg ez véget nem ér (egy sáv jelzi ezt). A v1.46.2 előtt a Toolkit magától kihozhatta, amint feltöltött — akkor is,
ha Ön szándékosan dokkolta, hogy kimentse az esőből.

## 📡 Gyenge RTK-jel (E#15)

A gyenge RTK-jel **állapot, nem egyszeri esemény**. Ha úgy törli a hibát, hogy a jel még gyenge, az egyszerűen
újra kiváltja, ezért a v1.46.2-től a helyreállítás **megvárja, hogy a fix visszatérjen és tartósan visszatérjen**,
mielőtt törölne. A várakozás közben visszatartott próbálkozások **nem számítanak bele az újrapróbálkozási
korlátba**, így egy fűnyíró, amely néhány percre elveszíti a fixét egy fa alatt, nem esik ki három próbálkozás
után.

A v1.55.0 óta a kapcsolója és az újrapróbálkozás-száma egy közönséges sor, a **Gyenge RTK-jel (E#15)**, az **RTK és
helymeghatározás** alatt a **Beállítások → Figyelmeztetések és hibák** részben.

## 🚫 Nem a Toolkit által indított nyírások megszakítása *(v2.8.1)*

Alapból ki van kapcsolva, a Figyelmeztetések és hibák alatt található. Bekapcsolva a hivatalos alkalmazásból kézzel, a fűnyíró
saját gombjával vagy a fiók egy másik Toolkitjéből indított **új** nyírás másodperceken belül megszakad, és a **Megszakítás után**
dönti el, mit tegyen a fűnyíró: **Vissza a töltőállomásra** (a feladat megszűnik, így a Töltés és folytatás sem tudja újra
kiküldeni) vagy **Maradjon ott, ahol megállt**. A Toolkit a Lymow saját „nyírás elindult” üzenetéből értesül az indításról, akkor is,
ha a felhőforgalom kímélése érdekében éppen nincs csatlakozva.

A nyírás **soha** nem szakad meg, ha:
- ez a Toolkit indította (gombok, saját ütemezései, Flottamód, több térképes nyírás, a Home Assistant ezen a Toolkiten keresztül);
- a fűnyíró töltés után (Töltés és folytatás) vagy szünetből folytatja a munkát;
- egy **a hivatalos alkalmazásban készített ütemezés** indította — a Toolkit kiolvassa ezeket az ütemezéseket a fűnyíróból, és
  a Lymow „Ütemezett nyírás elindítva” üzenetét is figyeli, bármilyen megszakítás előtt újra kiolvassa az ütemezések listáját,
  és ha nem tudja kiolvasni, egyáltalán nem szakít meg semmit.

Az eseménynapló rögzíti, mi történt („🚫 Nyírás megszakítva — nem a Toolkit indította”, majd azt, hogy a fűnyíró
megerősítette-e), az értesítések listájában pedig saját **Nyírás megszakítva** sor van. Hagyja kikapcsolva, ha a hivatalos
alkalmazásból kézzel indít nyírásokat, vagy ha a fiókot egy második Toolkittel vagy a Home Assistant-bővítménnyel osztja meg.

**Az automatikus helyreállítás soha nem indítja újra a töltőállomáson álló fűnyírót** *(v2.8.1)*: a dokkolt állapotban
jelzett hibát Önre hagyja, teljesen feltöltött akkumulátor mellett is. *(v2.8.6)* A **Töltés nem észlelhető (#51)**
dokkolt állapotnak számít — az eseménynapló a töltőérintkezők ellenőrzését javasolja —, a hazaúton fellépő hiba után
pedig a fűnyíró a hazautat folytatja, soha nem indul vissza nyírni; a nyírás közben fellépő hiba után továbbra is a
nyírást folytatja.

## Mi kerül naplózásra

Minden biztonsági szünet, automatikus folytatás és újrapróbálkozás az **Eseménynaplóba** kerül a
**[Részletes adatok](Advanced-Data-Tab-hu)** lapon, dátummal és időponttal, helyszínnel és a kiváltó mérési értékekkel
együtt – és minden indítás, szünet és folytatás megmondja, ki okozta. Kikapcsolt **Események rögzítése** mellett csak a
fűnyíró hiba- és figyelmeztetéskódjai rejtettek; minden más **mindig** naplózásra kerül.

**A napló a lemezen marad.** Túléli az újraindításokat, a frissítéseket és a böngésző bezárását — így a „mit
csinált a Toolkit hajnali 3-kor?” kérdést másnap reggel valóban meg tudja válaszolni.

A napló **⬇️ Letöltés (.txt)** gombjával készült fájlt csatolja a hibajelentéshez.

## Javasolt kiindulási beállítás

| Védelem | Javasolt |
|---|---|
| **Lökhárító beszorult (E#44)** sor | **Be** (az alapértelmezett) — szinte mindig téves riasztás |
| Hiba-újraindítások | Most már minden alapból újraindul — kapcsolja **ki** azokat a hibákat, amelyeket inkább maga néz meg, és tartsa a globális **Próbálkozásokat** mérsékelten (néhány, nem tucatnyi) |
| Késellenállás (**A fűnyíró leállítása, ha nyírás közben hiba jelenik meg** / **…ha ellenállásba ütközik**) | **Be** |
| RTK pontosságvédelem | **Be**, globálisan laza, szigorú az utak vagy leszakadások melletti zónákban |
| RTK kapcsolatvédelem | **Be**, ha a fűnyíró valaha nyírás közben offline-ba került — majd mentesítse a Kapcsolati hőtérképen megerősített konkrét holtpontokat |
| **Alacsony töltöttség (E#31)** sor — vissza a töltőállomásra | **Be** |
| Vágóegység emelése kiszabaduláshoz | **Be**, ha magas vagy egyenetlen füvön nyír — 2 kísérlet, 90 s visszaállítás |

Kezdje óvatosan, majd egy hét után nézze meg az **Eseménynaplót**. Ha egy védelem folyamatosan szüneteltet, nem a
védelemmel van a baj — valami valósat közöl arról a helyről.

---

## ⚠️ Segítsen, hogy ez jobb legyen

A hibahelyreállításnak **valós visszajelzésre** van szüksége — több hibakód létezik, mint amennyit egyetlen gyep
valaha is produkál. Ha a fűnyírója kiad egy kódot, és a Toolkit jól kezeli, vagy rosszul kezeli, kérjük, jelezze:

- **Melyik kód** volt (az Eseménynapló megnevezi)
- **Mi történt** — helyreállt, körbe-körbe járt, vagy feladta?
- **Mit várt**

Írja meg a [Facebook-csoportban](https://www.facebook.com/share/g/1Jc7YfPStf/), vagy nyisson egy
[hibajegyet](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). A helyreállítási logika
valóban így lesz jobb.
