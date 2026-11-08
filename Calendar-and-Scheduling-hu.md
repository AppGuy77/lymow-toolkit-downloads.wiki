🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt) · [🇨🇳 简体中文](Calendar-and-Scheduling-zh) · [🇵🇱 Polski](Calendar-and-Scheduling-pl) · [🇭🇷 Hrvatski](Calendar-and-Scheduling-hr) · [🇸🇮 Slovenščina](Calendar-and-Scheduling-sl) · [🇳🇴 Norsk bokmål](Calendar-and-Scheduling-nb) · [🇲🇾 Bahasa Melayu](Calendar-and-Scheduling-ms) · [🇮🇳 தமிழ்](Calendar-and-Scheduling-ta)

# 🗓️ Naptár és ütemezés

A lap, amely a hivatalos alkalmazásban nincs: valódi nyírási előzménynaptár, egy frissességi térkép, amely megmutatja, mi esedékes, és egy ütemező olyan szabályokkal, amelyekre maga a fűnyíró nem képes.

> ### 🖥️ Az ütemezések *az Ön számítógépéről* indulnak
> Ezek a haladó szabályok – aznapi sorbarendezés, páros/páratlan napok, feladatonkénti beállítások, több térkép,
> szögforgatás – nem léteznek a fűnyírón, ezért a Toolkit minden nyírást a megfelelő időben indít el
> arról a gépről, amelyre telepítették. **A weboldalnak nem kell nyitva lennie**, de a
> programnak futnia kell. Ha a Toolkit ki van kapcsolva (vagy a számítógép alszik) az
> ütemezett időpontban, az a nyírás nem indul el. Windowson és Linuxon a telepítők ezt
> mindig futó háttérszolgáltatásként állítják be; a Docker és a Home Assistant ezt a konténer futtatásával oldja meg.

## Nyírási előzménynaptár 🧰

A **befejezett nyírások** **Nap / Hét / Hónap** nézetű naptára, a Lymow-fiók valódi nyírási előzményeiből – ugyanabból az adatból, amelyet a hivatalos alkalmazás használ.

Minden nap megmutatja, mely zónákat nyírta le. Koppintson egyre a következőkhöz:

- **befejezettségi %**, **terület**, **futásidő** és **felhasznált akkumulátor**
- **egy bélyegkép a fűnyíró pontos útvonaláról**, rárajzolva az egyes zónák valódi **nyírási szögével**

**Minden zónánként követhető.** Egy nyíráson belül minden zóna saját zöld/narancs/piros frissességi színt kap – hány nap telt el *az adott* zóna utolsó nyírása óta a mai naphoz képest –, és a tétel összesített színe a **leginkább lejárt zónáját** követi. Így egy tegnap újranyírt zóna zöldnek látszhat a múlt heti nyíráson belül.

A nyírások **Befejezve** vagy **Megszakítva** jelzést kapnak, és **csak a valóban befejezett nyírások számítanak** a frissességbe és az előzményekbe.

## 🌱 Frissességi réteg

A térképen a **Frissesség** kapcsoló minden zónát aszerint színez, hogy **mennyi ideje volt utoljára teljesen lenyírva**:

- 🟢 **zöld** – nemrég nyírva
- 🟠 **narancs** – lassan esedékes
- 🔴 **piros** – lejárt, vagy soha nem volt nyírva

A napküszöböket Ön állítja be. Ez a leggyorsabb módja annak, hogy lássa, mit kell legközelebb nyírni. Vigye az egeret egy zónára a 🗓 **„Utoljára nyírva”** dátumért.

Kapcsolja be a **Haladó** módot, hogy **a fiók összes fűnyíróját** beleszámítsa, így egy közös zónába az számít, amelyik utoljára lenyírta.

> **Soha nem találgat.** A frissesség csak azokat a zónákat számítja be, amelyek nyírását egy **befejezett**
> nyírás ténylegesen jelentette. Egy zónalista nélkül jelentett nyírás *semmit* nem színez – a Toolkit nem
> feltételezi, hogy „valószínűleg mindent lenyírt”. Ezért maradhat egy zóna piros, amíg egy nyírás valóban
> le nem fedi.

A be/ki választását megjegyzi, és minden csatlakozáskor vagy fűnyíróváltáskor újra ellenőrzi.

> ### ⏳ Miért tart egy pillanatig az első betöltés
> A Naptár és a Frissesség nincs kitalálva – a **valódi nyírási előzményeket olvassák be a Lymow**
> **felhőből**, oldalról oldalra, plusz minden nyíráshoz a részletes adatokat. A Toolkit ezt olyan gyorsan teszi,
> amennyire csak lehet (egy újrahasznált kapcsolat, gyorsítótár, párhuzamos betöltés), és **mindkettőt bemelegíti abban a pillanatban, ahogy
> csatlakozik**, így általában készen állnak, mielőtt megnyitná őket. Egy éppen befejezett nyírás azonnal
> megjelenik. De az első megnyitáskor vagy lassú internetkapcsolatnál számítson egy rövid töltésre. Ha a
> Toolkit futva marad, bemelegített állapotban tartja.

## 📅 Az ütemező

Induljon a **Nyírás ütemezése** gombtól akár az Áttekintés, akár a Naptár lapon.

**Mikor indul** *(v2.9.2)*: az ütemezett nyírás megvárja, amíg az akkumulátor eléri a **Töltés és folytatás** folytatási szintjét
(**80%**, ha az Automatikus töltés és folytatás ki van kapcsolva), és bekapcsolt **Ne zavarjanak** mellett csak a **Kezdési idő – Befejezési idő**
közötti időszakban indul — attól függetlenül, hogy az Automatikus töltés és folytatás be vagy ki van kapcsolva *(v2.12)*. Kikapcsolt Ne zavarjanak mellett bármelyik órában elindulhat. Ha ez az időszak aznapra lejár, a nyírás **kimarad**, és erről értesítést kap (eseménynapló és telefonos
értesítés). Ha a fűnyíró nem hajt végre egy indítást, azt a rendszer újra megkísérli.

**Zónasorrend** *(v2.9.2)*: a **Zónák kiválasztása…** a zónákat egy **Nyírási sorrend** listában, a bejelölésük sorrendjében mutatja;
egy zóna áthelyezéséhez húzza el. A többi mentett térkép zónái térképenként kerülnek nyírásra, abban a sorrendben, ahogyan az egyes
térképek először előfordulnak.

### Ismétlési szabályok

- **Egyszer (egy dátumon)**, **Hetente (napok)**, vagy **Páros napok** / **Páratlan napok**.
- **Több nyírás ugyanazon a napon**, amelyek **egymás után** futnak – a következő akkor indul, amikor az előző befejeződik. (Egy nyírás hossza előre nem tudható, ezért a láncolás az egyetlen helyes módja ennek.)

### Feladatonkénti beállítások

Minden ütemezett feladat viheti saját vágásmagasságát, nyírási sebességét, késsebességét, mintáját, sávtávolságát, szegélyköreit és -irányát, akadály- és átjáró-beállításait, nyírási szögét és sakktáblaminta-beállításait – vagy egyszerűen használhatja a mentett beállításokat. Lásd: **[A nyírási beállítások részletesen](Cutting-Settings-Explained-hu)**.

> ⚠️ **Ellenőrizze a késsebességet a v1.45.2 előtt készített ütemezéseknél.** Az itteni késsebesség-lista egy
> régebbi számozáson volt, így az **Erős** választása valójában **Eco**-t ütemezett, a **Turbo** pedig
> **Normál**-t. Ez javítva van – de egy régi listával mentett ütemezés nem különböztethető meg egy
> helyestől, ezért Eco-ként vagy Normál-ként olvasódik, amíg meg nem nyitja a feladatot, és újra ki nem választja a sebességet.

### Kellemes apróságok

- **Nyírási szög elforgatása minden futásnál** az Ön által választott mértékkel (1–179°, korábban rögzített 30° volt), így
  nem fekteti le minden alkalommal pontosan ugyanazokat a sávokat — jobb a gyepnek és kevésbé feltűnő a kopás.
- **Ütemezés több térképen** egyetlen feladaton belül.
- **Kihagyás** egyetlen alkalomnál, vagy **Törlés** egy egész sorozatnál.
- Egy futó ütemezett nyírás **biztonságosan leállítható** – először a töltőállomásra megy, ha az a helyes.

### A hivatalos alkalmazás ütemezéseiről is tud

A Toolkit **beolvassa a hivatalos Lymow-alkalmazásban készített ütemezéseket**, megjeleníti őket a naptáron, **figyelmeztet, ha egyikük ütközik egy Toolkit-nyírással**, és **törölni** is tud egy hivatalos alkalmazásbeli ütemezést Ön helyett. Ez elkerüli azt a klasszikus gondot, hogy két ütemező küzd ugyanazért a fűnyíróért.

*(v2.9.2)* Ezek magán a fűnyírón futnak, így a Toolkit szabályai (töltés, időszak) nem vonatkoznak rájuk — ezt a naptár is
jelzi. Nyisson meg egyet, és nyomja meg a **✎ Szerkesztés a Toolkitben** gombot: mentéskor Toolkit-ütemezéssé válik, és törlődik a
Lymow alkalmazásból. A Toolkit a fűnyírónál ellenőrzi, hogy valóban törlődött, így sosem fut kétszer; ha a fűnyíró ezt nem erősíti
meg, a Toolkitben lévő példány kikapcsolva marad, és erről értesítést kap. Minden zóna a saját mentett vágási beállításaival nyír.

*(v2.8.1)* A naptár megnyitása újra kiolvassa őket a fűnyíróból, és a naptár alatti sor megmutatja, mikor történt
az utolsó kiolvasás (**📱 Hivatalos alkalmazás ütemezései: 2 perce kiolvasva a fűnyíróból**). A **Nem a Toolkit által
indított nyírások megszakítása** (Figyelmeztetések és hibák) soha nem szakít meg olyan nyírást, amelyet ezen ütemezések egyike indított — lásd:
**[Biztonsági védelmek](Safety-Guards-and-Auto-Recovery-hu)**.

## 🔁 Nyírás újra

A naptár bármelyik nyírásán a **Nyírás újra** vagy **most azonnal** újrafuttatja ugyanazokat a zónákat, vagy megnyitja az ütemezőt, **előre kitöltve** az adott nyírás zónáival és beállításaival.

## Ütemezési hibaelhárítás

**Egy ütemezett nyírás nem futott le.** Valószínűség szerint:

1. **A Toolkit nem futott** abban az időpontban – a számítógép ki volt kapcsolva, aludt, a szolgáltatás leállt, vagy a konténer nem futott. Ez messze a leggyakoribb ok.
2. **Időzóna.** Az ütemezések a **helyi** idejük szerint indulnak, amelyet a **Beállítások → Időzóna** alatt lehet megadni – a v1.45.0 óta saját szakasza van, és érdemes először ezt ellenőrizni. Ez az időzóna dönti el azt is, **melyik napra** kerül minden nyírás ezen a naptáron; a v1.45.0 előtt a böngésző időzónáját használta, így egy késő esti nyírás rossz napon jelenhetett meg.
3. **A fűnyíró nem tudott elindulni** – hibával a töltőállomáson, alacsony töltöttséggel, vagy a „Nyírás esőben” kikapcsolva esőben. Ellenőrizze az **Eseménynaplót** a **[Részletes adatok](Advanced-Data-Tab-hu)** alatt.
4. **Egy korábbi aznapi feladat nem fejeződött be** – a láncolt feladatok megvárják az előttük lévőt.
5. **Kapcsolati versengés** – ha a hivatalos alkalmazás vagy egy második Toolkit-telepítés foglalta a fiók egyetlen engedélyezett kapcsolatát. Lásd: **[Hibaelhárítás](Troubleshooting-hu)**.

Az **Eseménynapló** közérthetően rögzíti, mi történt, és ez a megfelelő hely, ahol először érdemes nézni.
