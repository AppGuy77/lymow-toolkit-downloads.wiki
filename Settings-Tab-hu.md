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
| **Biztonság, védelmek, hősávok és frissesség** | a teljes Figyelmeztetések és hibák panel (a nem a Toolkit által indított nyírások megszakításával együtt), plusz a hőtérkép sávküszöbei és a frissesség napküszöbei – szürkén jelenik meg, amíg az **Azonos beállítások minden fűnyíróhoz** be van kapcsolva, mert már minden fűnyírónak ugyanaz a beállítása |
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

*(v1.46)* **Minden hibának saját kapcsolója és saját újraindítási próbálkozásszáma van**, a gép azon
része szerint csoportosítva, amelyből származik. Nyisson meg egy kategóriát, hogy lássa, mit jelent az egyes
hibák, és válassza ki, mit tegyen velük a Toolkit. Egy **kikapcsolt** hibát nem hagy figyelmen kívül – a
fűnyíró továbbra is leáll, és továbbra is riasztást kap; csak nem indítja újra helyette.

**Néhány hibához mindig szükség van Önre** – megemelve, megbillenve, veszélyes zuhanás, határon kívül. A Toolkit
egyáltalán semmit nem küld a fűnyírónak, amíg egy ilyen aktív.

Csak akkor működik, amíg a Toolkit fut, ezért fontos a mindig aktív szolgáltatás.

Itt található a **🛟 Vágóegység emelése kiszabaduláshoz** is – késelakadás, elakadt fűnyíró vagy kerékcsúszás
esetén megemeli a vágóegységet, folytatja, majd egy tiszta futás után visszaáll a magasságára, korlátozott számú próbálkozással.

A **🏠 Hiba esetén a fűnyíró visszatér a töltőállomásra** is itt van. Az egy beállítás **magán a fűnyírón** –
ugyanaz, amellyel a hivatalos Lymow-alkalmazás is rendelkezik – itt megjelenítve és beállítva, hogy a két alkalmazás
mindig egyetértsen. A gyakorlatban felülírja az automatikus folytatást: a fűnyíró egy hibától számított másodperceken
belül hazaindul, jóval az automatikus folytatás várakozási ideje előtt. Kapcsolja ki, ha inkább azt szeretné, hogy a
Toolkit helyben indítson újra egy leállt fűnyírót.

A **🚫 Nem a Toolkit által indított nyírások megszakítása** *(v2.8.1, alapból kikapcsolva)* másodperceken belül
megszakítja azt az új nyírást, amelyet kézzel indítottak a hivatalos alkalmazásból, a fűnyíró gombjával vagy egy másik
Toolkitből, a **Megszakítás után** pedig a töltőállomásra küldi a fűnyírót, vagy ott hagyja, ahol megállt. Soha nem
szakítja meg azt a nyírást, amelyet ez a Toolkit indított, a töltés utáni folytatást, sem a hivatalos alkalmazásban
készített ütemezés által indított nyírást.

Az **⚙️ Azonos beállítások minden fűnyíróhoz** *(v2.8.1)* a panel tetején található, ha a fiókjához egynél több
fűnyíró tartozik. **Be:** a Figyelmeztetések és hibák egyetlen közös készlete minden fűnyíróhoz – hibakezelés,
automatikus folytatás, vágóegység emelése kiszabaduláshoz, a nem a Toolkit által indított nyírások megszakítása, a
fűnyíró saját „hiba esetén vissza a töltőállomásra” funkciója, az RTK- és kapcsolati védelmek és hőtérképek (Térkép
lap ⚙️), az RTK-minta- és töltési naplók, az Események rögzítése és a Frissesség napjai –, a később hozzáadott
fűnyírót is beleértve. Bekapcsoláskor előbb megerősítést kér, és minden fűnyíró a képernyőn látható fűnyíró
beállításait kapja. **Ki:** minden fűnyírónak saját beállításai vannak; a fűnyírók listában jelennek meg – koppintson
a módosítandókra, és a **Mentés** a látható beállításokat mindegyikükre alkalmazza (a panel jelzi, ha a kiválasztott
fűnyírók eltérően vannak beállítva). Minden mentés megnevezi, mely fűnyírókra vonatkozott, és ezt minden fűnyíró
eseménynaplója rögzíti. Ezek ennek a Toolkitnek a beállításai: egy másik telepítés (a Home Assistant-bővítmény, egy
másik számítógép) a sajátját tartja meg.

👉 Teljes részletek, minden opció, és amit szándékosan nem tesz:
**[Biztonsági védelmek és automatikus helyreállítás](Safety-Guards-and-Auto-Recovery-hu)**

## 💾 Térképek – mentés és visszaállítás ✅

Mentse el az aktuális térképet, **nevezze el** a mentéseit, **állítson vissza** egy elmentett térképet, és **másoljon
térképet két fűnyíró között**, amelyek ugyanazt az RTK-bázist használják. A mentések felhő-visszaállítási pontok, így
visszaállíthatja őket ugyanarra a fűnyíróra vagy egy másik, saját fűnyírójára.

👉 **[Térképek, zónák és mentések](Maps-Zones-and-Backups-hu)**

## 💾 Beállítások — mentés és visszaállítás 🧰 *(v2.14.0)*

Helyezze át a Toolkitet egy másik számítógépre vagy platformra (Windows, Mac, Linux, Docker vagy a Home Assistant-bővítmény)
újrabeállítás nélkül.

- A **Beállítások letöltése** egyetlen fájlba menti minden beállítását – általános beállítások, Figyelmeztetések és hibák,
  ütemezések, zónánkénti vágási beállítások, a nyírási szög eltolása, átjáró-beállítások, helyszínek, RTK-bázisnevek, a
  műholdkép igazítása és a Home Assistant-beállításai –, valamint azt, amit a térkép mutat: a lenyírt terület színezését,
  a frissességi nyilvántartást, valamint az RTK- és kapcsolati hőtérképeket. A bejelentkezése, jelszavai és tokenjei soha nincsenek benne.
- Az új Toolkiten **jelentkezzen be ugyanazzal a módszerrel, mint korábban** (e-mail, Google vagy Apple – a távoli cím
  követi a fiókját), majd válassza a **Visszaállítás fájlból** lehetőséget. A Toolkit megmutatja, mi fog változni, és hogy a
  fájlban szereplő fűnyírók ehhez a fiókhoz tartoznak-e, másolatot készít a jelenlegi beállításairól, beírja a fájl
  beállításait, majd utána minden értéket ellenőriz.
- **A visszaállítás előtti beállítások** letölti ezt a másolatot, így egy visszaállítás visszavonható e másolat visszaállításával.
- A visszaállítás vár, amíg egy fűnyíró nyír, vagy amíg egy többmenetes vagy több térképes futás folyamatban van.
- Előbb állítsa le a régi Toolkitet: két Toolkit egy fiókon egymással versenyez a távoli címért.

## 🛰 Multiple RTK 🧰 *(v2.7.1)*

Olyan kertekhez, amelyekben **egynél több RTK-bázisállomás** van. Nevezze el az egyes bázisokat, és rendelje hozzá minden mentett térképet
ahhoz a bázishoz, amelyen felmérték, így egy térkép visszaállítása a megfelelő bázist köti hozzá, mielőtt a fűnyíró nyírni kezdene, és a fűnyíró
helyzete és a hőtérképek a helyükre illeszkednek — mindig csak akkor, amikor a fűnyíró a töltőállomásán áll *(v2.8.0)*. Minden bázis
saját műholdkép-igazítást is kap: nyomja meg a **Műholdkép igazítása** gombot minden bázisnál, műholdkép-szolgáltatónként egyszer
*(v2.8.0)*. Egyetlen bázissal rendelkező kertben erre soha nincs szükség.

👉 **[RTK- és kapcsolati hőtérképek](RTK-and-Link-Heat-Maps-hu)**

## 📷 Kamera — jelszintek 🧰

Ha az élő kamera elveszíti a képét, magától újracsatlakozik, az Auto pedig magától vált WiFi és 4G között. A mindkettőt vezérlő szinteket itt állítja be, **fűnyírónként**, és a Toolkitben magában tárolódnak, így minden böngésző és eszköz, ahonnan bejelentkezik, ugyanazokat a szinteket használja, és a frissítés megtartja őket. Az alapértelmezett értékek pontosan azok, amit a Toolkit e beállítások előtt tett.

- **Csak WiFi — újracsatlakozás, ha a WiFi-jel legalább** (alapértelmezett -70 dBm). Csökkentse -95 dBm felé, ha a fűnyírója a kert egy részén gyenge jellel dolgozik, és a kamera ott soha nem tért vissza magától.
- **Minimális 4G-jel megvárása minden 4G-próbálkozás előtt** (alapból ki: az elveszett 4G-képet 5 másodpercenként újrapróbálja). Kapcsolja be, hogy minden próbálkozás megvárja a megjelenő csúszka 4G-szintjét.
- **Auto — a WiFi elhagyása 4G-re ennek alapján**: **Elveszett képkockák** (alapértelmezett, 5 másodpercenként a kép normál sebességéhez képest) vagy **WiFi-jel (dBm)**. Mindkét választás saját csúszkát mutat. A 3 képkocka/másodperc alatti kép mindig ok a váltásra.
- **Auto — vissza a WiFire, ha a WiFi-jel legalább** (alapértelmezett -70 dBm). Mindig legalább 5 dBm-mel az elhagyási szint felett marad, hogy az Auto ne ugrálhasson ide-oda; a Toolkit jelzi, ha az egyiket a távolság megtartása miatt elmozdítja.

A csúszkák feletti élő sor a fűnyíró aktuális WiFi- és 4G-jelét mutatja, és amíg Auto WiFi-kép fut, annak képkockasebességét és elveszett képkockáit, így a szintet a valós számmal a szeme előtt választja. A **Visszaállítás alapértelmezettre** egy fűnyírót a 2.1.5 előtti viselkedésre állít vissza. A dBm a jelerősség: a 0-hoz közelebb erősebb, -65 dBm erős, -95 dBm nagyon gyenge.

## 🌍 Fiók ✅

Jelentkezzen be **bármely régióból** – USA, Európa, Sydney, Hongkong, Szingapúr –, és a fejlécben van egy **Kijelentkezés**
gomb: **Kijelentkezés erről az eszközről** a régió vagy a fiók váltásához, vagy **Kijelentkezés az összes eszközről**
*(v2.8.0)*, amely egyszerre lezár minden munkamenetet a Lymow-fiókján – a hivatalos alkalmazást minden telefonon, minden
Toolkitet és Home Assistant-bővítményt. Ezután mindenhol újra be kell jelentkezni az Ön jelszavával. Ha a fűnyírója nem jelenik meg a listában,
szinte mindig a régió az ok. Lásd: **[Első futtatás és bejelentkezés](First-Run-and-Sign-In-hu)**.

## 💡 Fények 🧰

A **Fények** szakasz (a v2.7.2 előtt *Éjszakai fény* néven) a fűnyíró két különálló lámpáját
vezérli: a **fényszórót**, amellyel éjszaka halad, és a testén lévő piros/zöld **jelző-LED-eket**.

### 🌙 Vezetés éjszaka

Ez a fűnyíró saját **Fényszóró mód** beállítása (ugyanaz, mint a Lymow-alkalmazásban), innen beállítva.
A Toolkit kiírja az időszakot **a fűnyíróra**, ellenőrzi, hogy a fűnyíró átvette, és a fűnyíró ezután
magától futtatja – akár nyitva van a Toolkit, akár nem. *(v2.7)*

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

Jelölje be a **Jelző-LED-ek bevonása** lehetőséget, hogy a (lenti) testen lévő LED-ek ugyanezekben
az éjszakaifény-órákban bekapcsoljanak, amíg a fűnyíró dolgozik – ezt a Toolkit végzi, ezért futnia kell.

A fényszóró **kézi** megkoppintása azonnal kapcsolja, a kamerán vagy az **[Áttekintés](Overview-Tab-hu)** lapon.

### 💡 Jelző-LED-ek *(v2.7.3)*

A fűnyíró testén lévő piros és zöld **állapotjelző LED-jei** – amit a Lymow-alkalmazás **Vehicle LED**
néven említ. A kapcsoló **be- vagy kikapcsolja** őket, és mindig azt az állapotot mutatja, amelyet
maga a fűnyíró jelent, így az itteni módosítás a hivatalos alkalmazásban is megjelenik. A Ki sötéten
tartja őket; a Be felgyújtja. Használja a *Vezetés éjszaka* alatti **Jelző-LED-ek bevonása**
lehetőséget (fent), ha csak az éjszakaifény-órák alatt szeretné bekapcsolni őket. **Fleet Mode**-ban
válassza ki a fűnyírót a szakasz választójából – minden fűnyíró LED-jei a sajátjai.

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

### Fűnyírók órái *(v2.14.9)* ✅

A zónaválasztó alatt a **Fűnyírók órái** felsorolja az összes csatlakoztatott fűnyírót a firmware-ével és azzal az időzónával, amelyet
a saját ütemezéseihez, az éjszakai fényhez és a Töltés és folytatás időszakához tart. Ez **egyetlen, a hivatalos Lymow-alkalmazással közös beállítás**:
válasszon itt időzónát (vagy adjon a fűnyíró Helyszínének saját időzónát), és a Toolkit kiírja a fűnyíróra, így az alkalmazás is azt
mutatja; ha az alkalmazásban állít be időzónát, a fűnyíró azt tárolja, így a Toolkit azt mutatja és használja. A **Beállítás most** azonnal kiírja az itt
kiválasztott időzónát. A **v2.1.51.2 és újabb** fűnyíró-firmware név szerint tárolja az időzónát, és magától igazodik a nyári időszámításhoz;
a régebbi firmware rögzített UTC-eltolást tárol, amelyet a Toolkit minden nyáriidőszámítás-váltáskor helyesbít. A hivatalos alkalmazásban
készített ütemezések a [Naptárban](Calendar-and-Scheduling-hu) abban az időpontban jelennek meg, amikor a fűnyíró ténylegesen futtatja őket.

**Nyári időszámítás figyelembevétele** – hagyja ezt **bekapcsolva**, és az óra az évszakokkal együtt mozog úgy,
ahogy a régiójában szokás, így este 8:00 este 8:00 marad nyáron és télen egyaránt. Kapcsolja **ki**, és a Toolkit
egész évben egyetlen UTC-hez képesti eltolást tart: New York júliusban is UTC−05:00 marad. A panel mutatja az éppen
érvényes eltolást, és figyelmeztet, ha egy rögzített eltolás egy órányira elcsúszott a régiója óráitól.

## 🔋 Töltés és folytatás ✅

Két kapcsoló, mindkettő valódi fűnyíró-beállítás — a hivatalos alkalmazás is lát minden módosítást. A fűnyíró a Ne
zavarjanak időszakot attól függetlenül alkalmazza, hogy az Automatikus töltés és folytatás be vagy ki van kapcsolva (a hivatalos
alkalmazás ugyanígy tesz), így a két kapcsoló független egymástól *(v2.12.1)*.

- **Automatikus töltés és folytatás** (kapcsoló) — a hivatalos alkalmazás Töltés és folytatás kapcsolója. Be: a fűnyíró a
  visszatérési szintnél dokkol tölteni, és a Ne zavarjanak időszakon belül visszaindul befejezni a nyírást, amint eléri a
  folytatási szintet. Ki: addig nyír, amíg az akkumulátor le nem merül, majd dokkolva marad, és a Toolkit sem küldi vissza.
- **Ne zavarjanak** (kapcsoló) — a hivatalos alkalmazás Ne zavarjanak funkciója. Be: nyírás csak a **Kezdési idő** és a
  **Befejezési idő** között indulhat (helyi idő szerint; az alkalmazás ugyanezeket az órákat fordítva jeleníti meg) — ezen
  kívül nem indul nyírás, sem a Toolkitből, sem annak ütemezéseiből, sem a hivatalos alkalmazásból, és a fűnyíró töltés után
  is csak ezen belül indul vissza. Az időszak átnyúlhat éjfélen (06:00-tól 23:00-ig esetén 23:00–06:00 a csendes időszak).
  Ki: nyírás bármely órában indulhat — a Toolkit ugyanazt a Kezdési és Befejezési időt írja a fűnyíróra, amit a hivatalos
  alkalmazás is ír kikapcsolt Ne zavarjanak esetén.
- **Vissza a töltőállomásra ennél** / **Folytatás, ha feltöltve eddig** — 5–95%, 5%-os lépésekben; a folytatási szint mindig a visszatérési szint felett van.
- **Időszak** *(v2.12.0)* — **Rögzített időpontok** = a Kezdési idő és a Befejezési idő, ahogy Ön beállította. **Nap és harmat (automatikus)** = a
  Toolkit minden nap kiszámítja az időszakot a fűnyíró helyzetéből, és a fűnyíróra írja, így az bezárt
  Toolkit mellett is érvényben marad. **Nyírás indítása**: megadott számú **Perccel napkelte után**, vagy **Amikor felszáradt a harmat** az
  időjárás-előrejelzés szerint. **Nyírás leállítása**: **Napnyugtakor** (mínusz a **Perccel napnyugta előtt** érték), vagy **Amikor kicsapódik a harmat** az
  előrejelzés szerint — ami egy száraz estén jóval sötétedés utánra is eshet. Az előrejelzésen alapuló választás először kéri az Ön beleegyezését ahhoz, hogy a
  fűnyíró **környékét** (a helyzetét körülbelül 11 km-re kerekítve, soha nem a pontos helyet) megossza az ingyenes Open-Meteo időjárás-
  szolgáltatással; az előrejelzés lekérése csak a beleegyezése után történik, 3 óránként és minden nap, a **Megosztás leállítása** pedig véget vet neki. Ha
  az előrejelzés aznap nem érhető el, az időszak a napkelte + az Ön percei és a napnyugta szerint alakul, és az állapotsor ezt jelzi.
  Az állapotsor mutatja a mai időszakot, a napkeltét és a napnyugtát, hogy mikor szárad fel és mikor csapódik ki a harmat, valamint hogy a fűnyíró
  megerősítette-e őket.

A panel azt mutatja, amit maga a fűnyíró jelent. A **Mentés** megvárja, amíg a fűnyíró jelenti a jelenlegi beállítását,
elküldi a teljes beállítást, majd közli, hogy a fűnyíró megerősítette-e. A Toolkit ugyanezeket az időket tartja, amikor
töltés után visszaküldi a fűnyírót. Ha az idők a Lymow-alkalmazásban valaha szürkének látszanak, állítsa be őket még egyszer.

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

Valódi fűnyíró-beállítások, mindegyik mutatja, **mire van a fűnyíró jelenleg állítva**, így összevetheti
őket a hivatalos alkalmazással.

| Beállítás | Mit csinál |
|---|---|
| **Nyírás esőben** | Nyír-e a fűnyíró az esőben. Amikor ki van kapcsolva, és esőt észlel, a fűnyíró visszatér a töltőállomásra, és értesítést kap – és egy eső közben induló ütemezés nem indít nyírást. |
| **Töltési rögzítőfék** | Rögzítőfék a töltőállomáshoz: **Be** rögzíti a fűnyíró kerekeit töltés közben, hogy ne tudjon elgurulni vagy letolni a töltőérintkezőkről. **Ki** szabadon hagyja őket. *(A v1.48.1 előtt „Charging lock” néven.)* |
| **Visszatérési útvonal a töltőállomásra** | A hazaút. A **Közvetlen útvonal** egyenesen vissza hajt a gyepen át; a **Határvonal mentén** ehelyett a zóna szélén körbe megy – hosszabb, de a szegélyhez tart. *(Új a v1.48.1-ben.)* |
| **Gyomok és facsemeték figyelmen kívül hagyása haladás közben** | A hivatalos alkalmazás kapcsolója *(v2.12.0)*: Intelligens akadálykerülés mellett a **Be** engedi, hogy a fűnyíró áthajtson a gyomokon és a vékony facsemetéken ahelyett, hogy kikerülné őket; a **Ki** akadályként kezeli őket. A fűnyírón tárolódik; csak akkor jelenik meg, amíg az akadálykerülés Intelligens. |

Mindhárom **a fűnyírón** van tárolva, így az ütemezett nyírásokra és a hivatalos alkalmazásból indított
nyírásokra is vonatkoznak. Amikor módosít egyet, a Toolkit visszaolvassa a fűnyíróról, és csak akkor jelenti
mentve, ha a fűnyíró megerősíti.

> **Javítva a v1.48.1-ben:** ezen beállítások bármelyike, amelynek értéke „nulla” – **Nyírás esőben → Ki**, a
> **Töltési rögzítőfék** és a **Határvonal mentén** –, a fűnyíró felé vezető úton eldobódott, ami
> ezután megtartotta, amije már volt. A kiválasztásuk működni látszott, és semmit nem változtatott. Most
> megfelelően érvényesülnek.

A legördülő menük már nem mutatnak „Select…” feliratot – mindegyik a fűnyíró valódi beállításáról indul. Amíg a
fűnyíró nem jelentett egyet, a vezérlő vár, ahelyett hogy egy meg nem erősített értéket mutatna.

## 📱 Telefonos elérés és értesítések 🧰

Ingyenes biztonságos kapcsolat a Toolkit eléréséhez bárhonnan – **nincs fiók létrehozása, nincs
router-beállítás, nincs portátirányítás** –, plusz egy **QR-kód**, amellyel egy alkalmazáshoz hasonlóan
felveheti a telefon kezdőképernyőjére.

A cím **állandó**: ugyanaz marad a fűnyíró vagy a Toolkit újraindítása után, és **ellenőrzött, hogy
ténylegesen kapcsolódik-e, mielőtt a QR megjelenik**, így sosem olvas be egy halott hivatkozást.

👉 **[Távoli hozzáférés és a telefonja](Remote-Access-and-Phone-hu)** – beleértve, mit jelent ez a
biztonság szempontjából, és hogyan kapcsolható ki.

A **Push-értesítések** ugyanebben a szakaszban élnek: értesítések a lezárt képernyőn, alkalmazás és Home
Assistant nélkül, a telefon saját böngészőjén keresztül, ingyen. A telefonról kapcsolja be: nyissa meg a Toolkitet a
https távoli hivatkozásáról, adja hozzá a kezdőképernyőhöz (Androidon egy koppintás; iPhone-on kettő, az oldalon megmutatva),
és nyomja meg a **Bekapcsolás ezen a telefonon** gombot. Ugyanazok az üzenetek és ugyanaz a **Mely értesítések** lista, mint a
Home Assistant-csatornán; egyszerre csak egy csatorna. Teljes oldal: **[Push-értesítések](Push-Notifications-hu)**.

**A Lymow saját értesítései** *(v2.8.1)*: a hivatalos alkalmazásnak szóló üzenetek (nyírás elindult, eső, töltési
hibák) ugyanazon a csatornán érkeznek, eseményenként egy. Az ott látható **Értesítési szint** a hivatalos alkalmazás
saját, fűnyírónkénti beállítása; a Toolkit **Összes** értéken tartja, és zárolva van, mert a Toolkit ezekre az
üzenetekre fel is ébred, és reagál rájuk. Hogy mi jut el a telefonjára, azt továbbra is a **Mely értesítések** alatt
lehet kiválasztani.

**Maradjon mindig csatlakozva** *(v2.8.1, a Kapcsolat alatt)*: kapcsoló, alapból kikapcsolva. Ha a fűnyíró
egy perce áll, és nincs mit rögzíteni, a Toolkit bontja a kapcsolatot a Lymow-felhővel, ahogy a hivatalos alkalmazás
is teszi, amikor be van zárva, és azonnal újra csatlakozik, amint a Lymow jelzi, hogy a fűnyíró elindult, folytatta a
munkát vagy hibával leállt, továbbá amikor megnyitja az oldalt, parancsot küld, egy Toolkit-ütemezés előtt, valamint a
kamerához. Be = a kapcsolat éjjel-nappal megmarad, mint korábban. Lásd: **[Részletes adatok](Advanced-Data-Tab-hu)** →
Felhőforgalom.

**Hálózati prioritás** *(v2.8.6, a Kapcsolat alatt)*: a fűnyíró saját beállítása, ugyanaz, mint a hivatalos
alkalmazásban a Beállítások → Hálózat → Hálózati prioritás, minden fűnyíróhoz külön. **WiFi előnyben**: a fűnyíró
Wi-Fi-t használ, ha az elérhető, és magától 4G-re vált, ha a Wi-Fi megszakad. **4G előnyben**: mindig mobiladatot
használ, ha a 4G elérhető — ez mobiladat-díjakkal járhat. A Toolkit a váltás előtt rákérdez, és jelzi, amikor a
fűnyíró megerősítette.


## 🌱 Frissességi küszöbök 🧰

Hány nap után vált egy zóna narancssárgára, és hány nap után pirosra. A
**[Naptár és ütemezés](Calendar-and-Scheduling-hu)** oldalon van tárgyalva.

## 🛰 RTK-pontosság és kapcsolati korlátok 🧰

Milyen pontosnak kell lennie a GPS-fixnek, mielőtt a Toolkit szünetelteti a fűnyírót, és mit tesz egy megszakadt
rádiókapcsolat – mindkettő beállítható **zónánként vagy átjárónként**, nem csak globálisan, plusz egy „kihagyás a
töltőállomás közelében” távolság mindegyikhez. Ezek a vezérlők a térkép **Pontossági hőtérkép (🛰)**- és **Kapcsolati
hőtérkép (📡)**-beállításaiban találhatók, ahol láthatja és kiválaszthatja a zónákat.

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

**Sosem telepít, amíg egy fűnyíró dolgozik** – ha a fiók **bármelyik** fűnyírója nyír, szünetel, dokkol vagy
visszatér, a frissítés megvárja, amíg mindegyik dokkolva vagy tétlen lesz, ahelyett hogy kihagyná a napot (a v2.8.1
óta minden fűnyíróra vonatkozik, nem csak a képernyőn láthatóra).

**A v2.8.1 minden telepítésen egyszer bekapcsolja az automatikus frissítéseket** (az itt beállított időpontban,
amikor minden fűnyíró tétlen), értesítéssel; ha itt kikapcsolja, kikapcsolva marad. Linuxon és macOS-en a frissítés
az új verzió csomagjait telepíti, mielőtt bármelyik fájlt lecserélné.

A **Telepítés ekkor** a fenti **Időzóna** szakasza szerint fut, nem az azt futtató gép
órája szerint – egy NAS vagy szerver nagyon gyakran UTC-re van állítva. Javítva a v1.45.0-ban.

**Dockeren** és **Home Assistanton** a Toolkit nem tudja lecserélni önmagát, ezért a saját automatikus telepítési
vezérlői ott rejtve vannak: a Docker a `docker compose pull` paranccsal frissül (a Frissítések lapon lépésről lépésre
haladó **Automatikus frissítések bekapcsolása** útmutató található a Watchtowerrel, v2.8.1), Home Assistanton pedig a
Toolkit bekapcsolja a Home Assistant saját **Auto update** és **Watchdog** funkcióját a bővítményhez (v2.8.1), és
mindkét kapcsolót itt mutatja.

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
| Kamera jelszintek — újracsatlakozási szint, minimális 4G, mikor lép ki és tér vissza az Auto | A fenti **Kamera** szakasz |
| Ütemezések | **[Naptár](Calendar-and-Scheduling-hu)** |
