🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt) · [🇨🇳 简体中文](Advanced-Data-Tab-zh) · [🇵🇱 Polski](Advanced-Data-Tab-pl) · [🇭🇷 Hrvatski](Advanced-Data-Tab-hr) · [🇸🇮 Slovenščina](Advanced-Data-Tab-sl) · [🇳🇴 Norsk bokmål](Advanced-Data-Tab-nb) · [🇲🇾 Bahasa Melayu](Advanced-Data-Tab-ms) · [🇮🇳 தமிழ்](Advanced-Data-Tab-ta)

# 📜 Részletes adatok lap

Minden haladó funkció egy helyen, összecsukható szakaszokban. Itt semmi nem szükséges a
mindennapi nyíráshoz – de ide néz, ha valami elromlott, és ez az, amiből jó hibajelentés lesz.

## Nyírási előzmények és összesített adatok 🧰

A befejezett nyírások és a folyamatos összesítők: nyírt terület, eltöltött idő, befejezett nyírások.

**Töltse le.** A Nyírási előzmények szakaszban van egy **Exportálási tartomány** — Ma, Ez a hét, Utolsó 30 nap, Összes, vagy egyéni -tól/-ig — a **📋 Másolás · ⬇ CSV · ⬇ TXT** gombokkal. A fájl három részből áll: az **összesített adatok**, a tartományba eső **minden nyírás** (dátum, zónák, terület, %, idő és felhasznált akkumulátor), valamint egy **zónánkénti bontás**. A zónánkénti beállítások az Ön **jelenlegi** térképbeállításai, mert a fűnyíró azt tárolja, mely zónákat nyírt le az egyes nyírások, és azok területét/idejét/%-át, de nem a használt beállításokat. Egy nagy **Összes** export a teljes felhő-előzményt beolvassa, így eltarthat egy pillanatig — a gombok egy forgó jelzést mutatnak, és letiltva maradnak, amíg a fájl el nem készül, így egyetlen koppintás elég.

## Élő diagnosztika 🧰

- **Motor- és késállapot** – a fűnyíró által jelentett hajtási és késproblémák közérthetően:
  túlmelegedés, elakadás/ellenállás, túláram, elakadt, megemelés/megbillenés. A motorhőmérséklet és az áramfelvétel
  szintén itt található; a magas áram azt jelenti, hogy a motor küzd valamivel.
- **A Toolkit számítógépe** — szabad hely azon a meghajtón, ahol a Toolkit adatai vannak, élőben. 2 GB alatt
  pirosra vált: Home Assistant alatt ez az a pont, ahol már nem kínál bővítményfrissítést, és az adatbázis
  meghibásodhat. Ez a panel akkor is megnyílik, ha a Home Assistant saját Tárhely oldala nem.
  Azt is jelzi, ha a meghajtó **csak olvasható** (a Linux lemezhiba után teszi ezt – a meghajtó meghibásodhat):
  ekkor semmi nem menthető, a fűnyírónak szóló parancsok továbbra is kimennek, de jelzik, hogy nem készült biztonsági másolat.
- **RTK / GPS** — fix minősége (Nincs fix / Float / RTK fix) a Toolkit ítéleteként a fűnyíró helymeghatározási jelzőjéből és az RTK-vevő saját friss méréséből (egy megjegyzés megmondja, melyik döntött, ha nem értenek egyet), vízszintes pontosság méterben, sávonként követett műholdak, jel-zaj viszony és a bázisról érkező korrekciós adatok kora (az alacsonyabb frissebb és jobb).
- **Hálózat / mobilhálózat** – melyik kapcsolatot használja a fűnyíró, a Wi-Fi neve és jele, LTE-jel, SIM-
  állapot.
- **Minden (összes dekódolt mező)** – minden érték, amit a fűnyíró küld, nyersen. Hasznos, ha valaki arra kéri, hogy ellenőrizzen
  valami konkrétat.

Vigye a kurzort bármely érték melletti **?** fölé egy közérthető magyarázatért arról, hogy mit jelent.

## 🔋 Akkumulátor és töltés *(v1.46, újraépítve a v1.49-ben)*

Egy akkumulátor három különböző dolgot csinál, és a v1.49-ig ez a napló csak az egyiket látta. Tudta,
hogy a fűnyíró tölt-e, így **minden mást úgy rögzített, mintha a töltőállomáson állna** – a befejezett
nyírásokat is beleértve. Egy két óra alatt az akkumulátor 63%-át felhasználó futás így jelent meg: *„A
töltőállomáson, nem tölt – 99% → 36%”*, és magával rántotta a parkolási merülés adatát is.

A nyírás, az újratöltés és a töltőállomáson állás mostantól három különálló dolog.

**Nyírás** – egy út a töltőállomástól távol, az elhagyásától a visszatérésig, a hazaútat és minden
távvezérlést is beleértve. Megmutatja, mibe került az az út: óránként felhasznált akkumulátor, és **mennyi
füvet vett meg ezért**, a saját mértékegységeiben. Ez az utolsó szám az, amit egy szezonon át érdemes figyelni –
az akkumulátor százalékonként nyírt fűterület csökkenése az, ahogyan a tompa kések, a sűrű növés vagy egy
öregedő akkumulátor jelentkezik, mielőtt meglepné.

**Töltés** – egy feltöltés, attól a százaléktól, amelyen a fűnyíró dokkolt, egészen a teljesig, egyetlen
sorban. Egy dokkolt Lymow nem tölt teljesre, majd áll le: pár százalékot lecsúszik, visszatölti magát, és
ezt ismétli, gyakran naponta több tucatszor. Egy valódi feltöltés sok ilyen cikluson oszlik el, ezért ezeket
összerakjuk – a szünetekkel együtt, mert az az idő is része annak, mennyi ideig tartott. Egy már teljes
akkumulátor kis rátöltése nem számít újratöltésnek.

**A töltőállomáson** – a lassú merülés parkolás közben, csak a valóban parkolással töltött időből mérve.

Ezek alatt a teljes csatlakozási és leválasztási előzmény pontosan úgy marad meg, mint korábban, mert ez teszi
égy töltési hibát olvashatóvá: bármely hibát, amelyet a fűnyíró abban a pillanatban jelentett, a saját sorában
mutatja, ami az *„51-es hiba megint”*-et *„51-es hiba, miután negyven percig töltött”*-té alakítja.

Egy közérthető, az elmúlt napot összefoglaló szöveggel nyílik meg, például:

> A nyírás óránként az akkumulátor mintegy 27%-át használta 2 futáson át. Az újratöltés mintegy 1,2 órát vett igénybe, hogy
> visszatöltsön 63%-ot. A töltőállomáson parkolva óránként mintegy 3%-ot veszít. Töltés közben kétszer jelentett hibát:
> Töltés nem észlelhető.

A **v1.49 előtt** rögzített sorok úgy maradnak, ahogy vannak, és egyik számhoz sem számítanak bele – nem tudják
megmondani, melyik volt a kettő közül, és a találgatás visszatenné a nyírást a töltőállomás számába. A
**Töltés rögzítése** ki-, majd újbóli bekapcsolása tiszta naplót indít.

A töltési állapot minden **változásakor** egy sor, sosem olvasásonként egy, így egy hétig parkoló fűnyíró nem
tölti tele a fájlt. A rögzítés alapból be van kapcsolva: olyan adatot olvas, amelyet a fűnyíró már úgyis küld,
így nem jár többlet felhőhasználattal. Van egy kapcsoló az új sorok leállításához és egy 🗑 az előzmények törléséhez.

## ☁️ Felhőforgalom 🧰 *(v2.8.1)*

Mennyit kommunikál a Toolkit ezzel a fűnyíróval a Lymow-felhőn keresztül:

- **Az elmúlt órában küldött üzenetek.**
- **Mód** – mit csinál éppen, egy sorban:
  - **Alszik** – nincs csatlakozva, semmit nem küld, mint a bezárt hivatalos alkalmazás; a Lymow következő üzenete felébreszti.
  - **Áll** – nincs mit rögzíteni, semmi nem megy ki; egy percen belül alvó állapotba kerül.
  - **Töltés** – az akkumulátor töltöttségét 5 percenként kiolvassa a *Teljesen feltöltve* értesítéshez.
  - **Nyírás** – 30 másodpercenként egy üzenet (a fűnyíró magától jelenti a pozícióját és az állapotát); bekapcsolt
    hőtérképpel a fűnyíró RTK-vevőjének minden mérése; ha csak egy védelem van bekapcsolva, 15 másodpercenként egy.
  - **Ez az oldal nyitva van** – állapot 3 másodpercenként, nyírás közben pedig a lenyírt terület festése is 3 másodpercenként.
  - **Nem válaszol** – a fűnyíró nem válaszol (kikapcsolva, nincs jel): percenként egy üzenet, 5 perc után alvó
    állapot, hacsak valaki nem nézi.
- **Utolsó válasz a fűnyírótól** és **Kapcsolat** – csatlakozva vagy alszik, és miért marad csatlakozva („esedékes
  egy Toolkit-ütemezés”, „egy védelem a nyírás folytatására vár”, …).

Ha a fűnyíró áll, és nincs mit rögzíteni, a Toolkit egy perc múlva bontja a kapcsolatot, és azonnal újra csatlakozik,
amint a Lymow jelzi, hogy a fűnyíró elindult, folytatta a munkát vagy hibával leállt, továbbá amikor megnyitja az
oldalt vagy parancsot küld, egy Toolkit-ütemezés előtt, valamint a kamerához. A **Maradjon mindig csatlakozva**
(Beállítások → Kapcsolat) csatlakozva tartja, mint korábban. Az alvó állapot a Home Assistant számára
nem „offline”: az megtartja az utolsó értékeket.

## Eseménynapló 🧰

**Megőrzés (nap)** *(v2.9.2)*: az Eseménynapló, a Telemetria-előzmények, az Akkumulátor és töltés, valamint az RTK-napló kapcsolója mellett egy-egy
**Megőrzés:** mező található. Mindegyik az utolsó 1–365 napot őrzi meg (30-at, ha nem módosítja); a régebbi bejegyzéseket
a rendszer óránként eltávolítja.

Dátumozott előzmény mindenről, ami számított. Flottamódban a **Megjelenítés** választja ki **E fül fűnyíróját** vagy
az **Összes fűnyírót** — minden fűnyíró eseményei egyetlen, időrendi listában, minden sor a fűnyíró nevével kezdődik
*(v2.15.0)*; a letöltött napló annak a fűnyírónak a nevét kapja, amelynek eseményeit tartalmazza.

- Minden **változás abban, amit a fűnyíró éppen csinál** – indulás, folytatás, szünet, hazaindulás, dokkolás,
  töltés, teljesen feltöltve, várakozás, távirányítás, frissítés –, és hogy **ki okozta**: a Toolkit azon része,
  amely a parancsot küldte (melyik gomb, szabály vagy őr), vagy **nem a Toolkit utasítására**, ha a hivatalos
  alkalmazás, egy másik Toolkit ugyanazon a fiókon, vagy maga a fűnyíró tette. A fűnyíró saját ütemezése által indított
  nyírást a napló ekként nevezi meg, amikor a fűnyíró ezt jelenti. *(v2.8.0)*
- Az indítási, folytatási és befejezési sorok **megnevezik a zónákat** – „5 zónából 2”, „összes zóna (5)”, vagy „zónák még nincsenek
  jelentve”, amelyet egy, a zónákat megnevező sor követ, amint a fűnyíró jelenti őket –, a színes jelölők pedig könnyen megtalálhatóvá teszik őket:
  🟢 elindítva, 🟡 szüneteltetve, 🟣 folytatva.
- Minden **biztonsági szünet, automatikus folytatás és újrapróbálkozás** – a helyszínnel és az azt
  kiváltó értékekkel együtt.
- Minden **hiba és figyelmeztetés, amelyet a fűnyíró jelent, közérthetően lefordítva** – „Késmotor túláram”,
  „Fűnyíró elakadt”, „Gyenge RTK-jel” és így tovább.
- **Kapcsolati események** – kapcsolatmegszakadások, újracsatlakozások és fiókütközés („Egy másik alkalmazás
  is használja ennek a Lymow-fióknak a kapcsolatát”).
- **RTK-bázis-váltások**, minden sorozatszám utolsó 4 karakterével, és hogy ki váltotta át.
- *(v2.8.1)* **📤 Elküldve a fűnyírónak** – minden parancs, amelyet a Toolkit küld, azzal együtt, hogy mi küldte, így a
  „nem a Toolkit utasítására” bejegyzések összevethetők a listával. A fűnyíró tevékenységének minden változása mostantól
  azonnal rögzül (nem csak azok, amelyeket egy rendszeres ellenőrzés elkapott), ha a fűnyírót a Távirányító lapról
  vezetik, a napló azt a Toolkitnek tulajdonítja, a fűnyíró saját ütemezése által indított nyírást minden alkalommal
  megnevezi, és ha egy indítást a fűnyíró csak egy pillanattal később jelez, ahhoz egy kiegészítő sor kerül.
- *(v2.8.1)* **A Lymow saját üzenetei** (📲 „A nyírás elindult…”), a **Figyelmeztetések és hibák mentve** és a **Nem a Toolkit által
  indított nyírások megszakítása: be/ki** sorok, valamint a **😴 Kapcsolat bontva a felhővel, amíg nincs rá szükség / ⏰ Újracsatlakozva a felhőhöz** sorok az okkal együtt.

Minden sor a **dátumot** is tartalmazza, nem csak az időt.

**Lemezre van mentve**, így túléli az újraindítást, a frissítést vagy egyszerűen a böngésző bezárását – a
napló, amelyet reggel elolvas, még mindig tartalmazza a tegnap estét.

Az **Események rögzítése** a fűnyíró hiba- és figyelmeztetéskódjait kapcsolja be vagy ki; **minden más mindig
naplózódik** – indítások, leállások, dokkolás, a Toolkit saját parancsai és biztonsági műveletei. A v2.8.0 egyszer
mindenkinél bekapcsolta.
Az indításkor felvillanó átmeneti kódok (mint a „Location service init timeout”) csak takarékosan naplózódnak,
hogy ne árasszák el a listát.

A **📋 Másolás** azt fogja meg, ami a képernyőn van; a **⬇️ Letöltés (.txt)** a teljes rögzített naplót szövegfájlként menti –
ez a leghasznosabb dolog, amit egy [hibajelentéshez](Reporting-Bugs-and-Security-hu) csatolhat.

## RTK-naplók 🧰

A LoRa rádió- vagy GPS-navigációs problémák felderítéséhez.

- Élő **bit/másodperc**- és **pontosság**-kijelzés a fejlécben.
- Egy opcionális **rögzítő**, amely a GPS- és LoRa-adatokat együtt naplózza, **életjelenként egy sort**. A
  rögzítést **nyitott böngésző nélkül is** folytatja.
- A **v1.48.2** óta a rögzítés bekapcsolt állapotában a Toolkit **körülbelül 2 másodpercenként** kérdezi a
  fűnyírót a szokásos, senki által nem figyelt 30 helyett – olyan gyorsan, ahogy a fűnyíró válaszol. Ez fontos:
  korábban a napló azt mutatta, milyen gyakran kérdez *a Toolkit*, nem pedig azt, milyen gyakran jelent *a
  fűnyíró*, így egy gyorsan jelentő fűnyíró teljesen egyformának tűnt egy lassan jelentővel. **Bekapcsolt
  állapotában érezhetően több adatot használ – kapcsolja ki, ha befejezte a rögzítést.**
- Rendezze, szűrje GNSS vagy LoRa szerint, **📋 másolja**, vagy **exportálja CSV- vagy TXT-formátumba** – a
  letöltés ahhoz a laphoz igazodik, amelyiken éppen van.
- Minden sor a **Fűnyíró** oszloppal kezdődik – melyik gép állította elő, hogy a több gépről származó naplók
  megkülönböztethetők maradjanak –, ezt követi az **Állapot**: mit csinált az a fűnyíró abban a pillanatban
  (Nyírás, Szüneteltetve, Dokkolás, Töltés, Távirányítás és így tovább). Az állapot az a kontextus, amelyre a sor
  többi részének szüksége van. Egy gyenge fix, miközben a fűnyíró az eresz alatt a töltőállomáson áll, normális; ugyanezek
  a számok **Nyírás** közben az a hiba, amit keres. Mindkét oszlop benne van a CSV- és TXT-letöltésekben is, az
  állapottal szavakba kiírva.
- Aztán a minta ideje és a mérések: a fix minősége a fűnyíró saját jelzőjeként (**Fix min.**) és a Toolkit ítéleteként (**Fix** — az RTK-vevő friss mérésével feljebb emelt jelző, az az érték, amelyet a pontosságőr vizsgál) egymás mellett, pontosság, a korrekció kora, LoRa-átvitel csatornánként, bázisállapot és hibaarány, **összes műhold és sávonkénti darabszám (L1/L2/L5)**, **jel-zaj viszony sávonként**, **rádióinterferencia (CW)** és **vevőerősítés (PAG)** csatornánként, valamint a pozíció.
- A **v1.41.1 előtt** rögzített naplók is mutatják mindkét oszlopot – az állapot mindig is rögzítve volt, csak
  nem jelent meg. Semmit nem kell újrarögzíteni.

> Nem biztos benne, mit jelent egy oszlop? A **📖 Fogalomtár** (a fejlécben a verzió mellett) mindegyiket
> meghatározza, minden rövidítést kibont, és mind a 113 fűnyíró-hiba- és figyelmeztetéskódot elmagyarázza.

Ha a fűnyíró véletlenszerűen elveszíti az RTK-kapcsolatát és elkóborol, kapcsolja be a rögzítőt, és hagyja futni –
majd exportálja az esemény körüli időszakot. Lásd még az automatikus **kiesésnaplót** a
**[RTK- és kapcsolati hőtérképek](RTK-and-Link-Heat-Maps-hu)** oldalon, amely a kieséseket magától rögzíti, anélkül
hogy figyelnie kellene.

## Telemetria-előzmények és mezőletapogatók 🧰

A fűnyíró adatainak gördülő előzménye, plusz kutatóeszközök, amelyek az élő adatokban új vagy
ismeretlen mezőket keresnek – így fejlődik tovább a Toolkit, ahogy a fűnyíró firmware-e változik.
A **📋 Másolás** megfogja a teljes letapogatási kimenetet.

Ezek csak megfigyelő eszközök. Biztonságosan futtathatók, és semmit nem változtatnak meg a
fűnyírón.

## Mit küldjön egy hibajelentéssel

1. A **verziója** (a fejlécben látható).
2. Az **Eseménynapló** – **⬇️ Letöltés (.txt)** –, amely lefedi azt az időt, amikor elromlott.
3. Mit várt, szemben azzal, ami történt, és mikor történt.
4. Ha RTK-/kapcsolatfüggő: egy **RTK-naplóexport**.

> ⚠️ **Mielőtt bárhová nyilvánosan beillesztené:** ezek az exportok tartalmazhatják a **GPS-koordinátáit**,
> amelyek az ingatlana helyét jelentik. Ne illesszen be nyers térkép- vagy pozícióadatot nyilvános
> hibabejegyzésbe. Lásd: **[Hibák és biztonsági problémák jelentése](Reporting-Bugs-and-Security-hu)**.
