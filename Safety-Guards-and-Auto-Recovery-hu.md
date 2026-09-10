🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt)

# Biztonsági védelmek és automatikus helyreállítás

🧰 **Csak a Toolkit.** A háttérben fut, figyeli a fűnyíró **állapotát** és a **hiba- és
figyelmeztető kódjait** is, és automatikusan közbelép — szünetelteti a nyírást, amikor romlanak a
körülmények, illetve törli a hibákat és folytatja, ha ezek a mindennapos téves riasztások.

Mindent a **[Beállítások](Settings-Tab-hu)** oldalon állíthat be. Minden lehetőséghez tartozik egy **?** buboréksúgó, amely
közérthetően elmagyarázza, és minden rész egymástól függetlenül be- vagy kikapcsolható.

> ### ⚠️ Olvassa el, mielőtt bármelyikre támaszkodna
> - **Csak akkor működik, amíg a Toolkit fut.** Ezért fontos a mindig aktív háttér-
>   szolgáltatás. Toolkit kikapcsolva = nincsenek védelmek.
> - **Nem helyettesíti a felügyeletet.** Semmitől nem lesz biztonságos a fűnyírót emberek,
>   háziállatok vagy kezek közelében őrizetlenül hagyni. Lásd: **[Biztonság és felelősségkizárás](Safety-and-Disclaimer-hu)**.
> - **A fűnyíró saját firmware-e mondja ki a végső szót.** Nem hajlandó mozogni, amíg valódi
>   veszély — például megemelés vagy megdöntés — áll fenn, bármit is kér a Toolkit. És ez
>   pontosan így helyes.

---

## Minden biztonsági rendszer a saját kapcsolóján áll

*(v1.55)* Három független rendszer van, és az egyik kikapcsolása soha nem tiltja le a másikat:

| Rendszer | Hol | Mit csinál |
|---|---|---|
| **Biztonsági automatikus szünet** | Beállítások → Figyelmeztetések és hibák | Leállítja a fűnyírót, ha hiba vagy ellenállás lép fel, miközben még halad |
| **Hibák automatikus törlése és folytatás** | Beállítások → Figyelmeztetések és hibák | Törli a hibát, vár, folytat, megerősít, legfeljebb **Kísérletek** alkalommal |
| **RTK pontossági őr** és **RTK kapcsolati őr** | Térkép lap | Szüneteltetnek, ha a fix vagy a rádiókapcsolat romlik, folytatnak, ha helyreáll |

A másik kapcsolót igénylő beállítás **szürke, amíg az a kapcsoló be nincs kapcsolva, ugyanazon a képernyőn**, és a Toolkit egyébként nem engedi bekapcsolni. A v1.55 előtt a Figyelmeztetések és hibák főkapcsolója csendben letiltotta az összes többit, ha ki volt kapcsolva.

## Minden hiba újraindul, hacsak ki nem zárja

*(v1.55)* A **Beállítások → Figyelmeztetések és hibák** alatt egy kapcsoló (**Hibák automatikus törlése és folytatás**), egy **Kísérletek** szám (1-től 100-ig – „örökké” nincs) és egy **Újraindítás előtti várakozás** fed le minden hibát. A hibalista a **fűnyíró által jelenthető minden kódot** mutatja, a gép azon része szerint csoportosítva, ahonnan származik – **Kés és vágás, Hajtás és kerekek, Elakadás / csúszás / akadályok, Dokkoló / töltés / akkumulátor, Navigáció és útvonal, RTK és helymeghatározás, Érzékelők és kamera, Belső, Egyéb** –, és mindegyik újraindul, hacsak ott ki nem kapcsolja. Egy sornak saját kísérletszáma lehet az általános helyett, így egy lökhárító-koccanás tucatszor próbálkozhat, míg egy halott kamera egyszer.

**A KIKAPCSOLT hibát nem hagyja figyelmen kívül.** A fűnyíró ekkor is megáll, ekkor is kap riasztást, és bekerül
az Eseménynaplóba is. A Toolkit csupán nem indítja újra Ön helyett — pontosan úgy, ahogy a fűnyíró a Toolkit
nélkül viselkedik.

### Alapból bekapcsolva

*(v1.55)* **Minden**, kivéve az olyan leállást, amely egyáltalán nem jelent hibakódot („Leállt, hibakód nélkül” a Belső alatt), amely kizárva indul, mert nincs mit megnézni. Ha a v1.55 előtt egyes hibákat külön beállított, a kísérletszámai soronkénti felülírásként átkerültek.

### Hibák, amelyekhez mindig Önre van szükség

**Megemelve, emelés blokkolva, veszélyes lejtő, túlzott dőlés, határon kívül, valamint két késbiztonsági figyelmeztetés.** Amíg ezek egyike aktív, a Toolkit **egyáltalán semmit** sem küld a fűnyírónak – nem törli a hibát, nem indítja újra, és még csak nem is szünetelteti. A firmware okkal állt le, és egy megemelt fűnyíró újraindulása forgó késeket jelent ott, ahol kezek vannak. A **Biztonságkritikus** alatt szerepelnek, zárolva, hogy pontosan lássa, mely hibák az önéi.

### Hogyan zajlik az újraindítás

A Toolkit **törli a hibát**, kivárja a **Várakozás újraindítás előtt** visszaszámlálást, **Folytatást** küld, és
ezt az adott hiba saját számáig ismétli, mielőtt feladja és riasztást küld. A riasztások megnevezik a tényleges
hibát — pl. *„Kamerajel elveszett (#32)”*.

Az újraindítás nem tüntethet el egy valódi hibát. Ha az ok még fennáll, a fűnyíró egyszerűen újra leáll —
pontosan ezt korlátozza az újrapróbálkozás-szám.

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
| Késfigyelmeztetések bevonása a figyelésbe | A **Kés és nyírás** alatti W#11 / W#12 / W#13 / W#32 sorok |
| Lökhárító-beszorulás automatikus törlése (E44) + Max. E44 törlési kísérlet | A **Lökhárító beszorult (#44)** sor az Akadályok és lökhárító alatt |
| Max. újraindítási kísérlet (egy közös korlát mindenre) | Minden hiba saját száma |
| Alacsony akkumulátornál (#31) vissza a töltőállomásra | Az **Akkumulátor lemerülőben (#31)** sor — tölteni tér vissza, így nincs újrapróbálkozás-száma |

A **Motor túlmelegedés (#2)** és a **Kés túlmelegedés (W#11)** a v1.46 előtt bármi máshoz hasonlóan
újrapróbálkozott, most viszont Önre várnak, hacsak be nem kapcsolja őket.

### RTK-hiba helyreállítása

*(v1.55)* A firmware saját RTK- és helymeghatározási **hibái** a hibalista **RTK és helymeghatározás** sorai, amelyek minden máshoz hasonlóan újraindulnak, hacsak nincsenek kizárva. Ami különleges bennük, nem változott: a rossz fix állapot, nem esemény, ezért a Toolkit minden kísérlet előtt megvárja, hogy a fix visszatérjen és **meg is maradjon**, és a visszatartott kísérlet nem kerül semmibe. Ez más, mint az alábbi pontossági és kapcsolati őrök – azok a mért minőséget figyelik, és addig szüneteltetnek, amíg **helyre nem áll**, számlálás nélkül.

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

## Lökhárító-beszorulás (44-es hiba / „E44”)

A leggyakoribb **téves riasztás** ezeken a gépeken. Ha engedélyezve van, a Toolkit **törli és folytatja**, néhány
másodpercenként újrapróbálva — Ön állítja be, hányszor, vagy korlátlanul.

A v1.45.0 óta előbb kivárja a **Várakozás újraindítás előtt (másodperc)** időt, mint minden más hiba. Korábban
azonnal törölt, bármit is állított be ott, amitől a beállítás hibásnak tűnt.

## Elakadás / ellenállás („kiszabadulás”)

Szünetelteti a fűnyírót, amikor a kiszabadulásáért küzd, ahelyett hogy hagyná tovább őrlődni.

*(v1.56.4)* **Az „Escaping" a fűnyíró saját manővere**, ezért a Toolkit már nem állítja le abban a pillanatban, amikor elkezdődik. Amikor a fűnyíró nekimegy valaminek és hátratolat, hogy kiszabadítsa magát, **30 másodpercet** kap arra, hogy magától kijusson, mielőtt az ellenállási szabály leállítaná — ugyanúgy, ahogy a hivatalos alkalmazás teszi. Az a fűnyíró, amely ezután is elakadva marad, vagy amely valódi elakadás- vagy beszorulás-kódot jelez, azonnal leáll, mint korábban. Ez állt a „véletlenszerű, megmagyarázhatatlan szünetek" mögött, leggyakrabban ott, ahol az RTK-jel gyenge és a fűnyíró jobban eltér és csúszik: ennek a manővernek az azonnali megszakítása a fűnyírót megjelenített hiba és a Lymow alkalmazás értesítése nélkül állva hagyhatta. Az eseménynapló minden manővert rögzít — „kiszabadul", majd vagy a fűnyíró, amely kijut, vagy a szünet —, és a Toolkit által küldött minden szünetnél megnevezi, mi állította le a fűnyírót (a Toolkit indoka nélküli szünetet a hivatalos alkalmazásként, a Home Assistantként vagy egy második, ugyanazon a fiókon lévő Toolkitként nevezi meg). A távirányításból való kilépés már nem szünetelteti azt a nyírást, amely soha nem volt távirányítás alatt.

## 🛰 RTK pontosságvédelem

Szünetelteti a nyírást, amikor **a pozíció minősége romlik** — rossz égrálátás, elcsúszó fix —, és folytatja,
amint helyreáll, hogy ne nyírjon akkor, amikor bizonytalan, hol van.

Ön választja meg a kiváltó feltételeket:

- egy **„rosszabb mint” pontosság** csúszka
- **szünet Float** fixnél
- **szünet Nincs fix esetén** (egyáltalán nincs műholdas fix, vagy csak egyszerű, méterpontos GPS). Két mérésből ítélve: a fűnyíró helymeghatározási jelzőjéből és az RTK-vevő saját állapotából, amelyet az őr néhány másodpercenként lekérdez — a vevő friss Fix vagy Float mérése fixnek számít, mert a jelző önmagában minden dokkolóból való indulás után 5–30 másodpercig Egypontos-t mutat, miközben a vevő centiméteres pontossággal Fix marad (v1.56.3)

*(v1.55)* **A Float melletti szünet a fűnyíró valódi fixminőség-értékeivel működik.** A korábbi verziók a Float fixet „RTK fixed”-ként olvasták (a fűnyíró 0 = nincs jel, 1 = egypontos, 2 = RTK Float, 3 = RTK Fixed értéket jelent), így a Float-szabály soha nem tudott kioldani, és minden képernyő zölden mutatta a Float fixet. A Float fix most mindenhol Floatként, narancssárgán jelenik meg. Az őr azt is jelenti, mit tett: a fűnyíró által figyelmen kívül hagyott szünet `rtk_pause_unconfirmed` néven, a dokkoló tűrési sugarán belüli Float vagy Nincs fix pedig `rtk_guard_blocked` néven kerül naplózásra az okkal együtt. Amíg egy őr élesítve van, a fűnyírót 5 másodpercenként figyeli.

A küszöbök **zónánként vagy átjárónként** állíthatók — szigorúan egy út mellett, lazán a nyílt terepen —, a
**töltőállomás körüli türelmi sugárral**, ahol az ellenőrzés kimarad (a fix a töltőállomásnál rendszerint gyenge,
türelmi sugár nélkül a fűnyíró soha nem tudna elindulni). Lásd:
**[RTK- és kapcsolati hőtérképek](RTK-and-Link-Heat-Maps-hu)**.

Minden szünet és folytatás **naplózásra kerül az akkori helyszínnel és pontossággal** együtt.

## 📡 RTK kapcsolatvédelem

Egy **külön, független** védelem, amely abban a pillanatban szünetelteti a nyírást, amint **az RTK-bázis és a
fűnyíró közötti rádiókapcsolat megszakad**.

Ez az a hibajelenség, amikor a fűnyíró nem kap több korrekciót, és **kisodródik a határon kívülre** — ez más
probléma, mint egy gyenge műholdas fix, ezért külön védelem foglalkozik vele.

- **Helyben szünetel**, vár, és **automatikusan folytatja**, amint a kapcsolat stabilan visszatér.
- Szándékosan **nem dokkol automatikusan**, mert a dokkoláshoz szintén kell a kapcsolat.
- Választható: *akkor is szüneteltet, ha a kapcsolat csak gyenge*, nem csak teljesen megszakadt.
- **Zónánként és átjárónként:** a LoRa holtpontok a terepet követik, és sokban közülük a fűnyíró a kamerája
  alapján rendben követi az útját — így minden zóna vagy átjáró beállítható úgy, hogy **a szokásos módon
  szüneteljen**, **csak teljes megszakadáskor** (a gyenge kapcsolatot ott figyelmen kívül hagyva), vagy **itt soha
  ne szüneteljen**. Ahol átfedik egymást, a legszigorúbb érvényesül, és egy zónánkénti beállítás mindig csak
  lazább lehet a globálisnál.
- **Kihagyás a töltőállomás közelében:** egy garázsban vagy pajtában lévő töltőállomás állandó holtpont;
  megadhatja a védelemnek, hogy egy adott távolságon belül hagyja békén a fűnyírót, így nem reked meg az egyetlen
  olyan helyen, ahonnan ki kell tudnia hajtani.

Mindkettő a térkép 📡 **Kapcsolati hőtérkép ⚙️** részében állítható — lásd:
**[RTK- és kapcsolati hőtérképek](RTK-and-Link-Heat-Maps-hu)**.

Futtathatja a pontosságvédelem mellett, önmagában, vagy egyiket sem — együttműködnek, így soha nem kerülnek
összetűzésbe azon, mikor folytassanak. Minden szünet és folytatás naplózásra kerül a helyszínnel és a kapcsolati
értékekkel együtt.

## Alacsony akkumulátor (#31) → vissza a töltőállomásra

Az alacsony akkumulátor hiba **tölteni, majd automatikusan folytatni** küldi a fűnyírót, ahelyett hogy valahol az
udvaron hagyná megrekedni.

---

## 🏠 A fűnyíró saját „hiba esetén vissza a töltőállomásra” funkciója

A fűnyírónak van egy **saját** beállítása, amely hazaküldi abban a pillanatban, amint bármilyen hibába ütközik.
Ez ugyanaz a beállítás, mint a hivatalos Lymow-alkalmazásban, és a Toolkit mostantól megjeleníti és beállítja
(**Beállítások → Biztonság**), így a kettő soha nem mondhat ellent egymásnak.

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
csak akkor folytatódik töltés után, ha az **Automatikus töltés és folytatás engedélyezése** be van kapcsolva
(**Beállítások → Automatikus töltés**, a fűnyírón tárolva) — és az **Ön** „Folytatás, ha feltöltve eddig:”
szintjén indul ki. Ha ez a beállítás ki van kapcsolva, a nyírás parkolva marad, amíg saját maga nem folytatja.

**A dokkolás utasítás.** Ha a Dokkolás gombbal hazaküldi a fűnyírót, otthon marad akkor is, ha az automatikus
töltés és folytatás be van kapcsolva. Csak a **Folytatás** vagy egy új nyírás indítása küldi ki újra. A v1.46.2
előtt a Toolkit magától kihozhatta, amint feltöltött — akkor is, ha Ön szándékosan dokkolta, hogy kimentse az
esőből.

## 📡 Gyenge RTK-jel (#15)

A gyenge RTK-jel **állapot, nem egyszeri esemény**. Ha úgy törli a hibát, hogy a jel még gyenge, az egyszerűen
újra kiváltja, ezért a v1.46.2-től a helyreállítás **megvárja, hogy a fix visszatérjen és tartósan visszatérjen**,
mielőtt törölne. A várakozás közben visszatartott próbálkozások **nem számítanak bele az újrapróbálkozási
korlátba**, így egy fűnyíró, amely néhány percre elveszíti a fixét egy fa alatt, nem esik ki három próbálkozás
után.

A kapcsolója és az újrapróbálkozás-száma a többi RTK-vezérlővel együtt található, a Térkép **Pontossági
hőtérkép** részében — nem a Figyelmeztetések és hibák listában.

## Mi kerül naplózásra

Minden biztonsági szünet, automatikus folytatás és újrapróbálkozás az **Eseménynaplóba** kerül a **[Részletes
adatok](Advanced-Data-Tab-hu)** lapon, időbélyeggel, helyszínnel és a kiváltó mérési értékekkel együtt. A biztonsági
műveletek **mindig** naplózásra kerülnek, még akkor is, ha kikapcsolta az általános hiba-/figyelmeztetés-folyamot.

**A napló a lemezen marad.** Túléli az újraindításokat, a frissítéseket és a böngésző bezárását — így a „mit
csinált a Toolkit hajnali 3-kor?” kérdést másnap reggel valóban meg tudja válaszolni.

A naplón lévő **📋 Másolás** az, amit egy hibajelentéshez mellékelni kell.

## Javasolt kiindulási beállítás

| Védelem | Javasolt |
|---|---|
| Hibák automatikus törlése és folytatás | **Be**, **Kísérletek** kb. 5; zárjon ki minden hibát, amelyet inkább előbb maga nézne meg |
| Késellenállás | **Be** |
| RTK pontosságvédelem | **Be**, globálisan laza, szigorú az utak vagy leszakadások melletti zónákban |
| RTK kapcsolatvédelem | **Be**, ha a fűnyíró valaha nyírás közben offline-ba került — majd mentesítse a Kapcsolati hőtérképen megerősített konkrét holtpontokat |
| Alacsony akkumulátor → töltőállomás | **Be** |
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
