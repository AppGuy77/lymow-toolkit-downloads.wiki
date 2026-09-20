🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Beállítások lap

Minden, amit beállíthat. Itt minden vezérlő mellett van egy **?** hover, amely közérthetően
elmagyarázza, pontosan mit csinál – ha egy érték módosítható, van hozzá súgó.

> **A beállítások menet közben életbe lépnek**, így a térkép-előnézet frissül, miközben húz. Ez azt jelenti, hogy
> nem kell Mentés gombot keresnie – de azt is jelenti, hogy egy ablakot pusztán megnézni is megváltoztatna
> dolgokat. Ezért minden beállításablaknak van egy **Mégse** gombja, amely mindent pontosan visszaállít úgy,
> ahogy találta, a térképszíneket és a rétegkapcsolókat is beleértve. A **Kész** megtartja, amit módosított.

A **v1.44.0**-tól a Beállítások **bal oldali szakaszokra** van osztva egyetlen hosszú görgetés helyett –
kattintson egy szakaszra, hogy egyből odaugorjon. Telefonon a szakaszok egy sornyi chippé válnak a
tetején. A Toolkit megjegyzi, melyikben volt utoljára.

## 🚜 Beállítások másolása más fűnyírókra 🧰

Átmásolja ennek a fűnyírónak a Toolkit-beállításait **egy másik fűnyíróra vagy mindre egyszerre** – ha
több gépet futtat ugyanazon a térképen, így egyet állít be, majd átmásolja, ahelyett hogy megismételné a munkát.

Jelölje be, mi kerül át:

| | |
|---|---|
| **Zóna- és nyírási beállítások** | zónánkénti pontossági korlátok, kapcsolatvédelmi módok és nyírási beállítások (magasság, nyírási sebesség, kés, minta, sávtávolság, szegély), plusz a globális nyírási beállítások |
| **Biztonság, védelmek, hősávok és frissesség** | a teljes Biztonság panel, plusz a hőtérkép sávküszöbei és a frissesség napküszöbei |
| **Átjáróhasználati beállítások** | akadálymód, átjáró vágóegység-magasság, kerékemelés |
| **Műholdkép igazítása** | a helyére húzott képeltolás |

A **Másolandó elemek ellenőrzése** megmutatja a tervet, mielőtt véglegesítené. Semmi nem kerül elküldésre egyetlen
fűnyírónak sem – egy fűnyíró, amely nincs csatlakozva, a következő csatlakozáskor veszi fel a beállításokat. A
töltőállomás, a távoli kapcsolat, a bejelentkezés, a nyírási előzmények és a lefedettség sosem másolódik át, és a
rögzített hő vagy a nyírt festék sem: ezek azok, amiket az egyes gépek ténylegesen mértek.

A zónabeállítások zóna szerint egyeznek, ezért a fűnyíróknak ugyanazon a térképen kell lenniük.

## 🩹 Figyelmeztetések és hibák 🧰

A nagy funkció, és az ok, amiért sokan telepítik a Toolkitet. A háttérben figyeli a fűnyíró állapotát
*és* a hibakódjait, és automatikusan közbelép – törli a hibákat, szünetel rossz GPS esetén, folytatja,
amikor a dolgok helyreállnak. Sosem változtatja meg, amit a fűnyíró *érzékel*; azt dönti el,
mi történjen ezután.

*(v1.55)* Két **független** rendszer, mindegyik saját kapcsolóval:

- **Biztonsági automatikus szünet** – a fűnyíró leállítása, ha hiba vagy ellenállás lép fel, miközben még halad. A kapcsolója csak ezt a két szabályt vezérli.
- **Hibák automatikus törlése és folytatás** – törli a hibát, vár, folytat, megerősíti, hogy a fűnyíró dolgozik, és ezt legfeljebb **Kísérletek** alkalommal ismétli. **A fűnyíró által jelenthető minden hiba újraindul, hacsak ki nem zárja** a hibalistában, amely mindet a gép azon része szerint csoportosítva mutatja, ahonnan származnak. Egy sornak saját kísérletszáma lehet az általános helyett. A **kikapcsolt** hiba nincs figyelmen kívül hagyva – a fűnyíró továbbra is megáll, ön továbbra is értesítést kap; csak nem indul újra ön helyett.

Az egyik rendszer kikapcsolása soha nem tiltja le a másikat. A másik kapcsolót igénylő beállítás szürke, amíg az a kapcsoló be nincs kapcsolva – mindig ugyanazon a képernyőn –, és a Toolkit egyébként nem engedi bekapcsolni.

**Néhány hibához mindig önre van szükség** – megemelve, megdőlve, veszélyes lejtő, határon kívül. A **Biztonságkritikus** alatt szerepelnek, zárolva: a Toolkit semmit sem küld a fűnyírónak, amíg egyikük aktív.

Csak akkor működik, amíg a Toolkit fut, ezért fontos a mindig aktív szolgáltatás.

Itt található a **🛟 Vágóegység emelése kiszabaduláshoz** is – késelakadás, elakadt fűnyíró vagy kerékcsúszás
esetén megemeli a vágóegységet, folytatja, majd egy tiszta futás után visszaáll a magasságára, korlátozott számú próbálkozással.

A **🏠 Hiba esetén a fűnyíró visszatér a töltőállomásra** is itt van. Az egy beállítás **magán a fűnyírón** –
ugyanaz, amellyel a hivatalos Lymow-alkalmazás is rendelkezik – itt megjelenítve és beállítva, hogy a két alkalmazás
mindig egyetértsen. A gyakorlatban felülírja az automatikus folytatást: a fűnyíró egy hibától számított másodperceken
belül hazaindul, jóval az automatikus folytatás várakozási ideje előtt. Kapcsolja ki, ha inkább azt szeretné, hogy a
Toolkit helyben indítson újra egy leállt fűnyírót.

👉 Teljes részletek, minden opció, és amit szándékosan nem tesz:
**[Biztonsági védelmek és automatikus helyreállítás](Safety-Guards-and-Auto-Recovery-hu)**

## 💾 Térképek – mentés és visszaállítás ✅

Mentse el az aktuális térképet, **nevezze el** a mentéseit, **állítson vissza** egy elmentett térképet, és **másoljon
térképet két fűnyíró között**, amelyek ugyanazt az RTK-bázist használják. Az **Összes letöltése erre a PC-re** menti
őket a böngésző Letöltések mappájába `.zip` fájlként (csak asztali böngészőkben).

👉 **[Térképek, zónák és mentések](Maps-Zones-and-Backups-hu)**

## 🌍 Fiók ✅

Jelentkezzen be **bármely régióból** – USA, Európa, Sydney, Hongkong –, és a fejlécben van egy **Kijelentkezés**
gomb a régió vagy a fiók váltásához. Ha a fűnyírója nem jelenik meg a listában, szinte mindig a régió az ok.
Lásd: **[Első futtatás és bejelentkezés](First-Run-and-Sign-In-hu)**.

## 📶 Kamera — jelszintek 🧰

*(v1.56)* Az, hogy az élő kamera mikor csatlakozik újra, és az **Automatikus** mikor vált Wi-Fi és
4G között, eddig rögzített számok voltak a Toolkitben. Most Ön állítja be őket, **fűnyírónként**, és
magában a Toolkitben tárolódnak — így minden böngésző és telefon, ahonnan bejelentkezik, ugyanazokat
a szinteket használja, és a frissítés megtartja őket. Az alapértelmezések pontosan azok, amit a
Toolkit e vezérlők előtt tett, tehát semmi nem változik, amíg nem mozdít egy csúszkát.

| Vezérlő | Alapértelmezés | Mit csinál |
|---|---|---|
| **Csak Wi-Fi — újracsatlakozás, ha a Wi-Fi-jel legalább** | -70 dBm | Csak Wi-Fi módban a kép elvesztése után a Toolkit megvárja, hogy a fűnyíró kétszer egymás után ezzel a jellel vagy jobbal válaszoljon a hálózaton, majd magától újracsatlakozik. Csökkentse (-95 dBm felé), ha a fűnyíró a kert egy részén gyenge jellel dolgozik, és a kamera ott sosem tért vissza. |
| **Minimális 4G-jel megvárása minden 4G-próbálkozás előtt** | Ki | Ki: az elveszett 4G-képet 5 másodpercenként újrapróbálja, bármilyen is a jel. Be: minden próbálkozás előbb megvárja, hogy a fűnyíró 4G-jele elérje az ekkor megjelenő csúszkát (alapértelmezés -90 dBm). A 4G-értéket nem jelentő fűnyíró továbbra is időben próbálkozik. |
| **Automatikus — a Wi-Fi elhagyása 4G-re ez alapján** | Elveszett képkockák, 5 másodpercenként | Mi készteti az Automatikust a Wi-Fi-kép feladására. Az **Elveszett képkockák** magát a képet ítéli meg: két egymást követő másodperc, amelyben a csúszka számánál több képkocka vész el a normál sebességhez képest (a kép körülbelül 10 képkocka/mp, tehát az 5 a fele), 4G-re vált. A **Wi-Fi-jel (dBm)** a fűnyíró által jelentett jelet ítéli meg: három egymást követő, a csúszkán vagy alatta lévő mérés vált, a kamera megnyitásakor már ilyen alacsony jel pedig egyből 4G-re megy. A 3 képkocka/mp alatti kép mindig ok a váltásra. |
| **Automatikus — visszatérés Wi-Fi-re, ha a Wi-Fi-jel legalább** | -70 dBm | Amíg az Automatikus 4G-n van, 8 másodpercenként ellenőriz; két egymást követő ellenőrzés ezzel a jellel vagy jobbal visszahozza a képet Wi-Fi-re, és megszűnik a mobiladat-használat. Mindig legalább 5 dBm-mel az elhagyási szint felett marad, hogy az Automatikus ne ugrálhasson oda-vissza — ha az egyik csúszkát mozdítja, a másik követi, és a Toolkit szól róla. |

**Most** — ez a sor a fűnyíró aktuális Wi-Fi- és 4G-értékeit mutatja (és amíg Automatikus
Wi-Fi-kép fut, annak képkockasebességét és elveszett képkockáit), így a valós számmal a szeme előtt
állít be szintet. Az **Alapértelmezések visszaállítása** a fenti számokra állítja vissza azt a
fűnyírót.

A dBm a jelerősség, és negatív: **a 0-hoz közelebb erősebb** — -65 dBm erős, -95 dBm nagyon
gyenge. Maga az élő kamera, és az Automatikus / Wi-Fi / 4G választás a
**[Távirányítás lapon](Remote-Tab-hu)** van.

## 🌙 Vezetés éjszaka lámpákkal 🧰

Ez a fűnyíró saját **Fényszóró mód** beállítása (ugyanaz, mint a Lymow-alkalmazásban), innen beállítva.
A Toolkit kiírja az időszakot **a fűnyíróra**, ellenőrzi, hogy a fűnyíró átvette, és a fűnyíró ezután
magától futtatja – akár nyitva van a Toolkit, akár nem. *(v1.60)*

Válassza ki a **Mód** beállítást:

- **Rögzített időpontok** – az Ön által megadott Kezdet és Vég.
- **Napnyugtától napkeltéig** – naponta kiszámítva a fűnyíró saját pozíciójából (a térkép origója vagy
  az utolsó GPS-fix), mert a fűnyírónak nincs fényérzékelője. A **Ráhagyás** percnyi extra sötétséget ad
  mindkét oldalon: az időszak ennyi perccel napnyugta előtt nyílik, és ennyi perccel napkelte után
  zárul (20–30 lefedi a szürkületet és a hajnalt). A panel mutatja a mai kiszámított napnyugtát, napkeltét és időszakot.

A fények mindkét esetben **csak akkor kapcsolnak be, amíg a fűnyíró ténylegesen nyír vagy halad** az
időszakon belül – soha nem várakozás, töltés vagy a töltőállomáson állás közben. **A töltőállomásra való
visszavezetés vezetésnek számít**: a fűnyíró a teljes hazaút alatt magától világít, mert ekkor kell látnia
a töltőállomás QR-kódját, és a lámpa a megérkezéskor kikapcsol.

A fűnyíró az időszakot UTC szerint tárolja; a Toolkit a kiírás napján az Ön Toolkit-**időzónájából**
(következő szakasz) számítja át, és újraírja, amikor a nyári időszámítás megváltoztatja. Az ütemezés alatti
**A fűnyírón tárolva** sor azt mutatja, amit a fűnyíró ténylegesen tárol, az Ön idejében, és
jelzi, ha egy kiírás nem lett megerősítve. Az ütemezés kikapcsolása csak a Toolkit által kiírt időszakot
törli; a Lymow-alkalmazásban beállított időszak érintetlen marad.

A lámpa **kézi** megkoppintása azonnal kapcsolja, a kamerán vagy az **[Áttekintés](Overview-Tab-hu)** lapon.

## 🕐 Időzóna 🧰

**Állítsa be korán – sokkal többre van hatással, mint amilyennek látszik.** Egyetlen zóna vezérel minden időt,
amelyet a Toolkit *mutat* Önnek, és minden időt, amely szerint *cselekszik*:

- napló- és eseményidőbélyegek
- a **[nyírási naptár](Calendar-and-Scheduling-hu)** – beleértve, hogy melyik napra esik az egyes nyírások
- az idők, amikor az **ütemezései** elindulnak
- a fenti éjszakai fény Ettől/Eddig időablaka
- az idő, amikor az automatikus **[frissítések](Updating-hu)** települnek

Állítsa be arra a zónára, amelyben a **fűnyírója** van. Ez nem mindig annak a telefonnak vagy számítógépnek a
zónája, amelyen éppen nézi a Toolkitet, és nem is az azt futtató gép zónája – egy NAS vagy egy szerver nagyon
gyakran UTC-re van állítva.

**Nyári időszámítás figyelembevétele** – hagyja ezt **bekapcsolva**, és az óra az évszakokkal együtt mozog úgy,
ahogy a régiójában szokás, így este 8:00 este 8:00 marad nyáron és télen egyaránt. Kapcsolja **ki**, és a Toolkit
egész évben egyetlen UTC-hez képesti eltolást tart: New York júliusban is UTC−05:00 marad. A panel mutatja az éppen
érvényes eltolást, és figyelmeztet, ha egy rögzített eltolás egy órányira elcsúszott a régiója óráitól.

## 🔋 Automatikus újratöltés ✅

Dokkolás alacsony akkumulátorállásnál, majd a nyírás folytatása feltöltve. Ez egy valódi fűnyíró-beállítás, így a
hivatalos alkalmazás is látja.

## 🌐 Nyelv 🧰

**A Toolkit megjelenítése** 17 nyelv egyikén: angol (US), angol (UK), holland, német, francia,
spanyol, dán, finn, svéd, cseh, szlovák, magyar, észt, lett, litván, olasz
és portugál. Minden lap, súgó-hover, üzenet és a wiki-hivatkozások ezt követik, és a dátumok és idők úgy
vannak kiírva, ahogy az Ön nyelve írja őket.

A választás **a szerveren van elmentve**, így az egész telepítés szabványa – minden böngésző, telefon és
Home Assistant-panel, amely megnyitja a Toolkitet, ugyanazt a nyelvet mutatja. A bejelentkezési képernyőn is
kiválaszthatja, még mielőtt bejelentkezett volna. A módosítás újratölti az oldalt.

A fordításokat a közösség tulajdonosai ellenőrzik. Ha egy kifejezés rosszul hangzik, használja a **Jobb
megfogalmazás javaslása** lehetőséget a Nyelv panelen – ez egy előre kitöltött jelentést nyit meg a szóban forgó
szöveggel.

## 📏 Mértékegységek ✅

**Angolszász vagy metrikus** minden megjelenítetthez – pontosság yardban vagy méterben, terület, vágásmagasság
és így tovább.

## ⚙️ Nyírási opciók ✅

Három valódi fűnyíró-beállítás, mindegyik mutatja, **mire van a fűnyíró jelenleg állítva**, így összevetheti
őket a hivatalos alkalmazással.

| Beállítás | Mit csinál |
|---|---|
| **Nyírás esőben** | Nyír-e a fűnyíró az esőben. Amikor ki van kapcsolva, és esőt észlel, a fűnyíró visszatér a töltőállomásra, és értesítést kap – és egy eső közben induló ütemezés nem indít nyírást. |
| **Töltési rögzítőfék** | Rögzítőfék a töltőállomáshoz: **Be** rögzíti a fűnyíró kerekeit töltés közben, hogy ne tudjon elgurulni vagy letolni a töltőérintkezőkről. **Ki** szabadon hagyja őket. *(A v1.48.1 előtt „Charging lock” néven.)* |
| **Visszatérési útvonal a töltőállomásra** | A hazaút. A **Közvetlen útvonal** egyenesen vissza hajt a gyepen át; a **Határvonal mentén** ehelyett a zóna szélén körbe megy – hosszabb, de a szegélyhez tart. *(Új a v1.48.1-ben.)* |

Mindhárom **a fűnyírón** van tárolva, így az ütemezett nyírásokra és a hivatalos alkalmazásból indított
nyírásokra is vonatkoznak. Amikor módosít egyet, a Toolkit visszaolvassa a fűnyíróról, és csak akkor jelenti
mentve, ha a fűnyíró megerősíti.

> **Javítva a v1.48.1-ben:** ezen beállítások bármelyike, amelynek értéke „nulla” – **Nyírás esőben → Ki**, a
> **Töltési rögzítőfék** és a **Határvonal mentén** –, a fűnyíró felé vezető úton eldobódott, ami
> ezután megtartotta, amije már volt. A kiválasztásuk működni látszott, és semmit nem változtatott. Most
> megfelelően érvényesülnek.

A legördülő menük már nem mutatnak „Select…” feliratot – mindegyik a fűnyíró valódi beállításáról indul. Amíg a
fűnyíró nem jelentett egyet, a vezérlő vár, ahelyett hogy egy meg nem erősített értéket mutatna.

## 📱 Telefon és távoli hozzáférés 🧰

Ingyenes biztonságos kapcsolat a Toolkit eléréséhez bárhonnan – **nincs fiók létrehozása, nincs
router-beállítás, nincs portátirányítás** –, plusz egy **QR-kód**, amellyel egy alkalmazáshoz hasonlóan
felveheti a telefon kezdőképernyőjére.

A cím **állandó**: ugyanaz marad a fűnyíró vagy a Toolkit újraindítása után, és **ellenőrzött, hogy
ténylegesen kapcsolódik-e, mielőtt a QR megjelenik**, így sosem olvas be egy halott hivatkozást.

👉 **[Távoli hozzáférés és a telefonja](Remote-Access-and-Phone-hu)** – beleértve, mit jelent ez a
biztonság szempontjából, és hogyan kapcsolható ki.

## 🌱 Frissességi küszöbök 🧰

Hány nap után vált egy zóna narancssárgára, és hány nap után pirosra. A
**[Naptár és ütemezés](Calendar-and-Scheduling-hu)** oldalon van tárgyalva.

## 🛰 RTK-pontosság és kapcsolati korlátok 🧰

Mennyire pontosnak kell lennie a GPS-fixnek, mielőtt a Toolkit szünetelteti a fűnyírót, és mit tesz a megszakadt rádiókapcsolat – mindkettő beállítható **zónánként vagy csatornánként**, nem csak globálisan, plusz mindegyikhez egy „kihagyás a dokkoló közelében” távolság. Ezek a vezérlők a térkép **Pontossági térkép (🛰)** és **Kapcsolati térkép (📡)** beállításaiban vannak, ahol a zónák láthatók és kiválaszthatók. *(v1.55)* Minden őr saját kapcsolóján fut – már nem szükséges, hogy a Figyelmeztetések és hibák főkapcsolója be legyen kapcsolva.

👉 **[RTK- és kapcsolati hőtérképek](RTK-and-Link-Heat-Maps-hu)**

## 🔑 Irányítópult-jelszó

Az a jelszó, amely magát a weboldalt védi – elkülönül a Lymow-fiókjától. Ez akadályozza meg, hogy bárki más a
hálózatán (vagy az interneten, ha engedélyezte a távoli kapcsolatot) vezesse a fűnyírót. Válasszon erőset.

## 🔔 Frissítések ✅

Új a **v1.44.0**-ban. Jelzi, ha új verzió jelent meg, és Windowson, macOS-en és Linuxon telepíteni is
tudja helyette.

| Vezérlő | Mit csinál |
|---|---|
| **Frissítések keresése** | Nézzen utána most, ahelyett hogy a következő ütemezett ellenőrzésre várna |
| **Milyen gyakran** | Óránként, naponta, hetente, havonta – vagy soha |
| **Frissítések automatikus telepítése** | Alapból kikapcsolva. Az alább beállított időpontban telepít |
| **Telepítés ekkor** | Az automatikus telepítések napszaka – válasszon olyat, amikor a fűnyíró általában dokkolva van |
| **Visszalépési verzió** | Térjen vissza egy korábbi verzióra (csak v1.44.0 és újabb) |

**Sosem telepít, amíg a fűnyíró dolgozik** – ha nyír, szünetel, dokkol vagy visszatér, a frissítés megvárja,
amíg dokkolva vagy tétlen lesz, ahelyett hogy kihagyná a napot.

A **Telepítés ekkor** a fenti **Időzóna** szakasza szerint fut, nem az azt futtató gép
órája szerint – egy NAS vagy szerver nagyon gyakran UTC-re van állítva. Javítva a v1.45.0-ban.

**Dockeren** és **Home Assistanton** a Toolkit nem tudja lecserélni önmagát, ezért az automatikus telepítés
vezérlői ott rejtve vannak, ahelyett hogy tétlenül látszanának: a Docker a
`docker compose pull` paranccsal frissül, az add-on pedig a saját oldaláról a Home Assistantban.

Csak valódi kiadásokat kínál fel; a tesztváltozatokat sosem hirdeti. Az ellenőrzés a GitHub nyilvános
kiadási oldalától kérdezi meg, mi a legújabb verzió – semmi nem kerül elküldésre Önről vagy a fűnyírójáról, és
teljesen kikapcsolhatja.

A Docker és a Home Assistant mutatja az értesítést, de a saját módján frissül – lásd:
**[Frissítés](Updating-hu)**.

## Nem talál egy beállítást?

Néhány dolog ott van, ahol használja, nem pedig a Beállításokban:

| Amit keres | Itt van |
|---|---|
| Vágásmagasság, sebesség, minta, szög, sávtávolság, nyírási sorrend | **Nyírási beállítások** a térképen – **[Nyírási beállítások](Cutting-Settings-Explained-hu)** |
| Zónánkénti késsebesség, zónánkénti RTK-korlátok | Térképréteg-beállítások – **[RTK-hőtérképek](RTK-and-Link-Heat-Maps-hu)** |
| Nyírt festék színe és törlése | A rétegsor a térképen – **[Áttekintés](Overview-Tab-hu)** |
| Kamera Wi-Fi-/4G-választása | **[Távirányító lap](Remote-Tab-hu)** |
| Ütemezések | **[Naptár](Calendar-and-Scheduling-hu)** |
