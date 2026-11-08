🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt) · [🇨🇳 简体中文](Maps-Zones-and-Backups-zh) · [🇵🇱 Polski](Maps-Zones-and-Backups-pl) · [🇭🇷 Hrvatski](Maps-Zones-and-Backups-hr) · [🇸🇮 Slovenščina](Maps-Zones-and-Backups-sl) · [🇳🇴 Norsk bokmål](Maps-Zones-and-Backups-nb) · [🇲🇾 Bahasa Melayu](Maps-Zones-and-Backups-ms) · [🇮🇳 தமிழ்](Maps-Zones-and-Backups-ta)

# Térképek, zónák és mentések

A térképe – a zónák, az átjárók, a tiltott területek, a töltőállomás és az RTK-bázis – a fűnyírón és a
Lymow-fiókjában él. A Toolkit élőben olvassa, pontosan rajzolja ki, és olyan mentési és visszaállítási eszközöket
ad, amelyeket a hivatalos alkalmazás nem.

> **A térkép szerkesztése a felhőn keresztül is működik** *(v2.11.0)*. A **[Távirányító lapon](Remote-Tab-hu)** átnevezheti,
> törölheti, egyesítheti és feloszthatja a zónákat, a **✏️ Térkép szerkesztése** pedig új zónát, tiltott területet vagy átjárót hoz létre, vagy újrarajzol egy határt
> úgy, hogy az élő kép mellett vezeti a fűnyírót — Bluetooth nélkül. A térkép körül a Toolkit hozzáadja az elnevezést, a mentést,
> visszaállítás, fűnyírók közötti másolás és térképeken átnyúló nyírás.

## Zónák kijelölése és nyírása ✅

Koppintson a zónákra a térképen a kijelölésükhöz, majd használja a lebegő **Kijelölt zónák nyírása** gombot.

**Nincsenek mesterséges korlátok.** A Toolkit **bármely** zóna kijelölését és nyírását lehetővé teszi –
beleértve a több térképen átnyúló zónákat és az imént a hivatalos alkalmazásban egyesített, még névtelen
zónákat is. A zónák soha nem szürkülnek el „elérhetetlenként”. Egy zóna akkor nyírható, ha a **fűnyíró**
engedélyezte – ugyanaz a szabály, mint a hivatalos alkalmazásban. Ha a fűnyíró valóban nem ér el valahová, *ő*
jelzi, hogy „Zone not reachable” – ezt a Lymow firmware-e dönti el, nem a Toolkit.

**A kijelölése túléli az alkalmazás bezárását.** A v1.46.2-től kezdve, ha zónákat választ, elindítja a nyírást,
majd bezárja a Toolkitet, az újbóli megnyitás visszahozza a kijelölt zónákat **a nyírásisorrend-számaikkal**
együtt, amíg a nyírás fut. Csak az éppen betöltött térképen létező zónák állnak vissza, egy a hivatalos
alkalmazásból indított nyírás pedig a fűnyíró saját zónalistájából áll vissza. A nyírás befejeztével semmi nem
áll vissza – egy befejezett feladat soha nem festi újra a kijelölését.

## Zóna átnevezése ✅ – Bluetooth nélkül

Jelöljön ki **egy** zónát, és nyomja meg a **Zóna átnevezése** gombot. A név a felhőn keresztül jut el a fűnyíróhoz –
ugyanazon a csatornán, amelyet a hivatalos alkalmazás használ –, majd a Toolkit **visszaolvassa a térképet**, és
megerősíti, hogy az új név valóban érvénybe lépett, mielőtt szólna, hogy sikerült.

Ez különösen hasznos egy frissen egyesített, még névtelen zónánál, hogy később könnyen kiválaszthassa. Az
átnevezés a hivatalos alkalmazásban is megjelenik.

## 🧩 Több térkép használata – nyírás egynél több térképen 🧰

A fűnyíró **egyszerre egyetlen aktív térképet** tart, ezért a hivatalos alkalmazás egyáltalán nem tud térképeken
átnyúlva nyírni. A Toolkit ezt megkerüli:

1. Kapcsolja be a **Több térkép használata** lehetőséget, és fektessen egy másik mentett térkép zónáit az
   aktuálisra.
2. Koppintson **mindkét** térkép zónáira, abban a sorrendben, ahogy nyíratni szeretné őket.
3. Indítsa el a nyírást – **egyetlen feladatként** fut.

A háttérben a Toolkit térképenként csoportosítja a zónákat, és sorba rendezi őket: dokkolás (minden térkép
számára közös biztonságos pont), az aktív térkép átváltása, az adott csoport nyírása, majd tovább a következőre.

> **Követelmény:** mindkét térképnek **ugyanazt a töltőállomást** kell használnia. Használhatnak **különböző RTK-bázisokat**
> *(v2.7)*: minden mentett térkép rögzíti, melyik bázissal készült, és amikor a futtatás olyan térképre vált,
> amely másik bázissal készült, a Toolkit ahhoz a bázishoz köti a fűnyírót, megvárja a fűnyíró megerősítését,
> majd megvárja az RTK-kapcsolatot, mielőtt nyírna. Ha a fűnyíró elutasítja a kötést, a futtatás leáll, és
> megmondja, miért. Egy nagy, több bázissal rendelkező birtok egyetlen menetben lenyírható.

Mivel ezt a Toolkit vezényli, a Toolkitnek a teljes futás alatt futnia kell. Van egy **Többtérképes nyírás megszakítása** vezérlő, ha
útközben le kell állítania.

## 💾 Térképmentések ✅

A **[Beállítások](Settings-Tab-hu)** → Térképek menüpontban:

| Művelet | Mit csinál |
|---|---|
| **Csatlakoztatott fűnyíró mentése** | Másolatot ment a fűnyíró aktuális térképéről |
| **Átnevezés** | Adjon neki valami beszédeset – „Tavasz, egyesítés előtt” |
| **Visszaállítás → *fűnyíró*** | Egy mentett térkép feltöltése a Beállításokban kiválasztott fűnyíróra – és annak az RTK-bázisnak a kötése, amellyel készült, ha az eltér a most kötöttől |
| **Törlés** | Egy visszaállítási pont eltávolítása |
| **Mentések megjelenítése innen:** | Egy másik fűnyíró visszaállítási pontjainak listázása. Ha ezek egyikét erre a fűnyíróra állítja vissza, azzal **másol térképet olyan fűnyírók között**, amelyek ugyanazt az RTK-bázist használják |

### Mikor érdemes menteni

- **Mielőtt újratérképezne, zónákat egyesítene vagy felosztana** a hivatalos alkalmazásban. A térképezési hibákat
  fájdalmas visszavonni, egy mentés pedig másodpercek kérdése. (A Távirányító lapról végzett térképszerkesztések előtte maguktól mentik a térképet.)
- **Firmware-frissítés előtt.**
- **A Toolkit eltávolítása előtt**, ha szeretne másolatokat megtartani (lásd
  **[Eltávolítás](Uninstalling-hu)**).
- Időnként, csak úgy. A térképe valódi órákat jelent a határvonal bejárásával.

### Visszaállítás

A visszaállítás lecseréli a fűnyíró aktuális térképét. A fűnyírónak **tétlennek és dokkoltnak** kell lennie,
amikor ezt teszi. Visszaállítás után hagyja, hogy a Toolkit újraolvassa a térképet – látni fogja, ahogy a zónák
újrarajzolódnak –, mielőtt nyírást indít.

A listában minden mentés mutatja, melyik **RTK-bázissal** készült, és hogy ez-e az a bázis, amelyhez a
fűnyíró most kötve van *(v2.7)*. Egy másik bázissal készült térkép visszaállítása automatikusan ahhoz a
bázishoz köt, ugyanazzal a paranccsal, amelyet a Lymow-alkalmazás küld egy bázis párosításakor; a Toolkit megvárja,
amíg a fűnyíró megerősíti, és közli az eredményt. Ha a fűnyíró elutasítja, a jelenlegi bázisán
marad.

> ⚠️ **Egy térkép másik fűnyíróra másolása csak akkor működik, ha mindkét fűnyíró ugyanazt az RTK-bázist használja**, mivel
> a térkép koordinátái annak a bázisnak a valós helyzetéhez képest relatívak. Ha egy térképet másik bázison lévő
> fűnyíróra másol, a zónák rossz helyre kerülnek a terepen.

## Hol tárolódnak a térképadatai, és miért érzékenyek

A térképe az **ingatlana GPS-határvonala**. A Toolkit a saját számítógépén tartja:

| Platform | Hely |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | a telepítési mappán belül |
| Docker | a `docker-compose.yml` melletti `./data` mappa |
| Home Assistant | a bővítmény tartós adatmappája |

> 🔒 **Soha ne illesszen be nyers térkép- vagy GPS-adatot nyilvános hibajegybe, fórumbejegyzésbe vagy
> Facebook-hozzászólásba.**
> Ez az otthona helye. Lásd
> **[Hibák és biztonsági problémák jelentése](Reporting-Bugs-and-Security-hu)**.

## A műholdfotó igazítása 🧰

A műholdas felvétel általában néhány lábbal el van csúszva, ami miatt a zónái rosszul néznek ki még akkor is, ha
tökéletesek. A térképen kattintson a **🔓 Műholdkép feloldása** lehetőségre, húzza a **fotót**, amíg
illeszkedik a valódi zónáihoz, majd rögzítse újra.

**A zónái soha nem mozdulnak – csak a háttérkép.** Az igazítás helyszínenként és műholdkép-szolgáltatónként megjegyződik, és az ottani összes fűnyíró közösen használja; két vagy több RTK-bázis esetén minden bázis sajátot kap
(**Beállítások → Multiple RTK → Műholdkép igazítása**).


### 🗺️ Utcanevek a műholdas térképen *(v1.46)*

A **Műholdkép** és az **Utcatérkép** együttes bekapcsolásával hibrid nézetet kap: az utak és a helynevek a
légifotóra rajzolva, így látja a gyepet, és mégis meg tudja mondani, melyik út melyik. Kikapcsolt műholdkép
mellett az Utcatérkép a háttér, mint korábban. Mindkettő kikapcsolva egyszerű hátteret kap, amely teljesen
offline is működik.

A feliratokat a **🔓 képigazítás** soha nem mozgatja – az a *fotót* tolja el, hogy illeszkedjen a zónáihoz, a
feliratok pedig már a helyükön vannak.


## Több fűnyíró biztonsága 🔒

Minden fűnyíró térképe szigorúan elkülönítve marad. **Semmilyen térképmódosítás és semmilyen nyírás nem
küldhető, amíg az adott fűnyíró saját élő térképe meg nem érkezett** – így egy parancs soha nem hathat egy másik
fűnyíró térképére, ami miatt egy robot elveszíthetné a pozícióját.

A v1.46.2-től a térképterület már nem marad üresen, amíg ez zajlik. Az **ehhez a fűnyíróhoz utoljára mentett
térképe** azonnal kirajzolódik, „A Lymow-fiók térképe látható (… ezelőtt beolvasva) – a módosítások zárolva, amíg a
fűnyíró el nem küldi a sajátját.” felirattal, és lecserélődik abban a pillanatban, amikor az élő beérkezik. Minden
térképművelet addig zárva marad, pontosan mint korábban – nézelődhet, de nem módosíthat semmit, és nem
indíthat nyírást olyan térkép ellen, amelyet a fűnyíró nem erősített meg.

Ha ez az adatfolyam megszakad, a Toolkit mostantól **magától újra rákérdez**, ahelyett hogy vég nélkül a
„Loading this mower's current map…” állapoton ülne. Ez az állapot leggyakrabban közvetlenül egy frissítés után
fordult elő, és a hivatalos alkalmazás megnyitása kellett a feloldásához.
