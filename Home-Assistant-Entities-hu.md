🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt)

# A fűnyíró a Home Assistantban

Két különböző dolog viseli itt a „Home Assistant” nevet, és érdemes tudni, melyikre van szüksége:

| | Mi ez |
|---|---|
| **[Az alkalmazás (add-on)](Install-Home-Assistant-hu)** | A teljes Toolkit-irányítópult, a Home Assistant gépén futtatva. |
| **Ez az oldal** | Közzéteszi a fűnyírót **a** Home Assistantban egy eszközként, entitásokkal, amelyekre automatizálni lehet. |

Együtt működnek, de bármelyik önmagában is használható. Ez az oldal a másodikról szól.

---

> **Nincs Home Assistant?** Ugyanezek az értesítések alkalmazás és Home Assistant nélkül is eljutnak a telefonjára:
> **[Push-értesítések](Push-Notifications-hu)**. Egyszerre csak egy csatorna — az egyik bekapcsolása kikapcsolja a másikat.

## Mit kap

Egy eszközt körülbelül **70 entitással**: akkumulátor, állapot és hibák, RTK-fix, pontosság, műholdak és a korrekció kora, WiFi vagy 4G jelerősséggel, vágásmagasság, kés- és haladási sebesség, munkamenet-terület, idő és haladás, élettartam-összesítők, térképleltár, firmware- és sorozatszámok.

Az **RTK fix** a Toolkit ítélete, nem a nyers jelző: a fűnyíró helymeghatározási jelzője, az RTK-vevő saját friss mérésével feljebb emelve, amikor az Fixet vagy Floatot jelent — ugyanaz az érték, amelyet a pontosságőr vizsgál (v2.2.2). A nyers jelző továbbra is elérhető **Position quality** néven.

A két leghasznosabb a **Current zone** (aktuális zóna) és a **Current channel** (aktuális átjáró). Egyiket sem jelenti a fűnyíró – a Toolkit a pozíciójából és a térképéből számítja ki. Ahol a zónák átfedik egymást, a Current zone az éppen nyírt zóna – az, amelyet a futó fűnyírás kiválasztott és még nem fejezett be –, nem pedig bármelyik sokszög, amelyben a fűnyíró éppen áll. Amikor az **In dock channel** bekapcsol, az tiszta garázsajtó-indító, sokkal jobb, mint pusztán az állapotból következtetni.

A **vezérlés** bekapcsolása hozzáadja a fűnyíró-entitást (indítás, szünet, dokkolás), a Dokkolás, a Dokkolás és feladat megszakítása, a Feladat megszakítása, a Hiba törlése, az Önellenőrzés lehetőséget és egy Világítás-kapcsolót, hogy az automatizálásai és az értesítések gombjai hathassanak a fűnyíróra. Bekapcsoláskor megkérdezi, hogy a fűnyíró maradjon-e folyamatosan csatlakozva a felhőhöz, vagy csak a parancsokra reagáljon *(v2.8.6)* — lásd a **Maradjon mindig csatlakozva** beállítást a **[Beállítások](Settings-Tab-hu)** oldalon. A távirányítás nem Home Assistant-entitás: az a Toolkit saját távirányító nézete a műszerfalon. **A gyári visszaállítás soha nem érhető el.**

> A v1.50.2-től nincs külön kamera-entitás vagy Kamera kapcsoló – az élő kamera az
> irányítópult távirányító-kártyáján él (maga a Toolkit Távirányító lapja, alább beágyazva). Ha megvolt a régi
> kamera-entitás, a frissítés eltávolítja Ön helyett.

---

## Entitásnevek

A fűnyíró entitásai a fűnyíróról kapják a nevüket: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`,
`lawn_mower.johnny_5_mower` (a szóközökből aláhúzásjelek lesznek). Az új entitások maguktól kapják ezeket a neveket. A már
meglévő entitások megtartják régi nevüket (például `sensor.device_3ee0c0ecf1e4_battery`), amíg át nem nevezi őket a
**Beállítások → Home Assistant → Entitásnevek** alatt:

| | |
|---|---|
| **Előnézet** | Megmutatja minden entitás régi és új nevét, azokat az automatizálásokat, szkripteket, jeleneteket és műszerfalakat, amelyek frissülnének, valamint mindent, amit kézzel kell módosítani. Semmit sem módosít. |
| **Átnevezés most** | Biztonsági mentést készít, átnevezi az entitásokat (az előzményeik velük együtt átkerülnek), és frissíti az azokat használó automatizálásokat, szkripteket, jeleneteket és műszerfalakat. A YAML-fájlokban tárolt elemek a pontos, kézzel elvégzendő módosítással együtt listázódnak. |
| **Letöltés** | Elmenti ezeket az elemeket **jelenlegi állapotukban** vagy **fűnyírónév szerinti azonosítókkal**, alattuk az összes régi és új név listájával a kereséshez és cseréhez. |
| **Visszaállítás / Frissítés** | Egy letöltött (vagy szerkesztett) fájlt tölt vissza a Home Assistantba, miután biztonsági mentést készített arról, amit felülír. |

A **Home Assistant és automatizálások engedélyezése** kikapcsolása előbb ugyanezt a biztonsági mentést készíti el; bekapcsolása a
fűnyíróról nevezi el az entitásokat, és frissíti azt, ami használja őket.

## Bekapcsolás

A **Beállítások → Home Assistant** két dobozból áll, mindegyiknek saját kapcsolója van. A **Telefonos értesítések** van felül, és
semmi másra nincs szüksége. A **Home Assistant és automatizálások** van alatta: egyetlen kapcsoló, a **Home Assistant és automatizálások engedélyezése**.

A Home Assistant az ilyen eszközökkel MQTT-n keresztül kommunikál, ezért szükség van egy brókerre: a **Mosquitto broker** bővítményre.

- **A Home Assistant-bővítményen:** ha a Mosquitto még nincs telepítve, egy **Mosquitto telepítése** gomb ül a kapcsoló
  fölött, és új ablakban nyitja meg a bővítmény oldalát; a kapcsoló szürke marad, amíg a Mosquitto nem fut, majd frissítés nélkül
  magától életre kel. Bekapcsolás után a bővítmény a Home Assistant Supervisorától veszi át a bróker bejelentkezési adatait,
  és magától hozzáadja az MQTT-integrációt, a Gyep területet és a műszerfalat. Nincs cím, nincs jelszó, nincs hozzáférési token.
  Ha a Mosquitto később leáll, a beállítás jelzi, hogy indítsa el (vagy telepítse) a Beállítások → Bővítmények → Mosquitto broker
  alatt — a Home Assistant nem engedi, hogy egy bővítmény más bővítményeket indítson el *(v2.8.1)*.
- **Windowson, Dockerben, Linuxon vagy macOS-en:** nyissa meg a kapcsoló fölötti **Home Assistant-cím és hozzáférési token** részt, és először
  adja meg ezeket (a token a Home Assistant-profiljából származik → Biztonság → Hosszú élettartamú hozzáférési tokenek). A kapcsoló
  ezután mindent beállít, és ezen a tokenen keresztül telepíti és elindítja a Mosquittót, ha a Home Assistantjában vannak bővítmények.

**Mielőtt bekapcsolna**, a Toolkit megkeres mindent, ami ütközhet, és megerősítést kér: a Lymow-HA
integrációt (az és a Toolkit ugyanazon az egy Lymow-felhőkapcsolaton osztozik, és kilökik egymást), a Lymow-ra
már hivatkozó automatizálásokat, egy másik brókerre mutató MQTT-integrációt — és egy korábbi Toolkit-telepítést, amelynek fűnyíró-
eszközeit, műszerfalait és Gyep területét helyben újrahasznosítja, régi bróker-bejelentkezéseit pedig eltávolítja.

**Önmagát javítja.** Minden indításkor, amint egy fűnyíró élő, a Toolkit ellenőrzi, hogy a Home Assistant válaszol-e, hogy a
bróker elfogadja-e a mentett bejelentkezést, és hogy a fűnyíró entitásai megvannak-e, és magától újra lefuttatja a beállítást, ha
bármi nincs rendben. Az egyetlen dolog, amit nem tud helyrehozni, egy olyan token, amelyet a Home Assistant elutasít: a panel ezt közli, és újat
kér. Soha nem kell adatokat törölnie és elölről kezdenie.

## Az épített irányítópult

Fűnyírónként egy műszerfal, a fűnyíróról elnevezve: egy áttekintő sor akkumulátorral, állapottal és hibákkal, alatta pedig a
Toolkit saját **távirányító nézete** — az élő kamera és a botkormány — a Toolkitből beágyazva. Semmi más: a
távirányítás nem Home Assistant-entitásokon keresztül történik, és nincsenek vezetőgombok, nincs „Hol van” és nincs
„Vezérlők” kártya. Minden entitás továbbra is ott van a fűnyíró eszközoldalán és az Áttekintésben az automatizálásaihoz.

Windowson, Dockerben, Linuxon és macOS-en a műszerfal a Home Assistant oldalsávjában van, a robot ikonnal. A bővítményen
az oldalsáv bejegyzése maga a Toolkit, így a műszerfal az Áttekintésből vagy a címén érhető el.

## Telefonos értesítések

**Beállítások → Home Assistant → Telefonos értesítések** — saját doboz saját kapcsolóval (v1.60.2). **Nincs**
szüksége a Közzététel a Home Assistantban lehetőségre, brókerre vagy bármilyen beállításra: a push-üzenetek magán a Home Assistanton keresztül mennek
minden telefonra, amelyen van Home Assistant Companion alkalmazás. A bővítményen egyáltalán nincs mit beállítani; Windowson,
Dockerben vagy Linuxon a lenti Entitások és műszerfal dobozból veszi a Home Assistant-címet és a hozzáférési tokent.

Az üzenetek szándékosan rövidek — a telefon a fűnyíró nevét mutatja címként, a szöveg pedig azt mondja, mit csinál:

| Nyírás | Dokkolás és töltés | Problémák | Toolkit-műveletek |
|---|---|---|---|
| Feladat elindítva (az ütemezés nevével) | Dokkolás (41%) | Hiba: A késmotor megakadt | A(z) Weekdays ütemezés meghiúsult: … |
| Feladat folytatása: Back Lawn | Dokkolás töltéshez (18%) | VÉSZLEÁLLÍTÁS | Toolkit frissítve erre: 1.60.2 |
| Back Lawn kész | Dokkolva, tölt (41%) | Hiba törölve | A Toolkit frissítése nem sikerült |
| Feladat befejezve: 3 zóna, 412 m², 58 perc (41%) | Teljesen feltöltve | Elakadt itt: Back Lawn | Beavatkozást igényel: az automatikus folytatás feladta |
| Szüneteltetve itt: Back Lawn / Szüneteltetve: gyenge RTK | Megállt az udvaron | Felemelve | SZÜNET NEM MEGERŐSÍTVE, még mindig Nyírás |
| | Eső, dokkolás | Offline / Újra online | A(z) RTK-pontosság biztonsági védelem meghiúsult |
| | | Geokerítés-zár | Dokkolás, akkumulátor 15% |
| | | Töltési hiba | Biztonsági leállítás: … |
| | | Fűnyíró-üzenet #14 | 1. menet a(z) 2 közül kész / A többmenetes nyírás leállt: … |
| | | | Jelentkezzen be újra a Lymow-ba |

Ok és okozat egyetlen push: amikor a Toolkit az RTK-pontosság vagy az elveszett bázis-kapcsolat miatt szünetelteti a fűnyírót, a Szüneteltetve
sor viszi az okot, és a fűnyíró saját, egy pillanattal későbbi Szüneteltetve üzenete nem ismétlődik meg; a Toolkit által indított folytatás a
Feladat folytatása sorban utazik („Feladat folytatása: Back Lawn, RTK visszatért”). A **Feladat folytatása** a feladat első olyan zónáját nevezi meg, amelyet a
fűnyíró még nem fejezett be — ahová tart, akkor is, ha a töltőállomásról indul. Egy feladat közbeni töltési szünet két
push, „Dokkolás töltéshez” és „Feladat folytatása”; a Dokkolva és a Teljesen feltöltve ehhez nem ismétlődik. Amikor a feladat
minden zónája kész, a hazaút „Feladat befejezve” az összesítésekkel. A „Hiba” tíz másodpercet vár a hiba nevére.

**Minden értesítésnek saját kapcsolója van.** Az **Értesítések kiválasztása…** megnyitja a 31 üzenet teljes listáját — üzenetenként egy
sor, mindegyik be/ki kapcsolóval, a pontos szöveggel, amelyet a telefon mutatni fog, és egy **Teszt** gombbal, amely azt az egy
üzenetet azonnal elküldi a telefonjaira. Csoportonként Mind be / Mind ki, Alapértelmezés és keresőmező; a gomb melletti számláló mutatja,
hány van bekapcsolva. Egyetlen lista az egész fiókra, a Toolkiten elmentve, így minden böngésző ugyanazt látja. Egy üzenet
csak akkor megy ki, ha a Push-értesítések be van kapcsolva, a csoportja be van kapcsolva és a saját kapcsolója is be van kapcsolva; az eseményentitás továbbra is kiváltódik
minden eseménynél. Az üzenetek és a gombjaik a Beállításokban megadott nyelven érkeznek. A **Szünet, Folytatás, Dokkolás, Feladat
megszakítása és Hiba törlése** gombok az értesítésen utaznak, és ugyanazt a parancsutat használják, mint a műszerfal gombjai, ezért
szükségük van **A Home Assistant vezérelheti a fűnyírót** lehetőségre. Minden esemény fűnyírónként egy Home Assistant **eseményentitást** is
kivált, a saját automatizálásaihoz és hangszórós bejelentéseihez.

Az értesítések nem függenek az eseménynaplótól: akkor is kimennek, ha az „Események naplózása” ki van kapcsolva.

---

## Kikapcsolás

Kapcsolja ki a **Home Assistant és automatizálások engedélyezése** lehetőséget. A közzététel leáll, és egy lista alapján választhatja ki, mit távolítson el: a
fűnyíró-eszközöket és entitásaikat, valamint a műszerfalakat és a Gyep területet (mindkettő alapból bejelölve). Az MQTT-integráció,
annak bejelentkezése és a Mosquitto broker csak akkor kerül felajánlásra, ha a Home Assistantban semmi más nem használ MQTT-t, és alapból
nincsenek bejelölve — valaki másnak a Zigbee-hídja vagy érzékelői soha nem mennek a Toolkittel. A bővítményen magát a Mosquittót a
Beállítások → Bővítmények alatt kell eltávolítani: a Home Assistant nem engedi, hogy egy bővítmény más bővítményeket távolítson el,
ezért a lista ezt jelzi *(v2.8.1)*. A beállításai és a tokenje megmaradnak, így a visszakapcsolás egyetlen kattintás. A kikapcsolt
állapot megmarad, a bővítményen is.

## Baj van?

**„Home Assistant already has an MQTT integration…”** – a Home Assistant csak egy MQTT-integrációt enged, és a fűnyíró egyik entitása sem érkezett a meglévőn keresztül, tehát az egy másik brókerre mutat. Távolítsa el a **Settings → Devices & Services → MQTT** alatt, majd nyomja meg újra a beállítást. Ha csak most kapcsolta be az adatfolyamot, előbb várjon néhány másodpercet, és próbálja újra.

**Semmi nem jelenik meg a Home Assistantban** – ellenőrizze, hogy a **Közzététel a Home Assistantban** be van-e kapcsolva, és a panel csatlakozottnak mutatja-e magát. A bróker címe, felhasználóneve és jelszava a szokásos ludasok.

**Hiányoznak a gombok és a kapcsolók** – **A Home Assistant vezérelheti a fűnyírót** ki van kapcsolva. Kikapcsolva egyáltalán nem kerülnek közzétételre, így nincs mit megtalálni a Home Assistantban.

**„Home Assistant rejected the token”** – a tokeneket vissza lehet vonni, és egyes visszaállításokat nem élnek túl. Hozzon létre egy újat, és illessze be ismét.

**„Not connected. Check the address, port, username and password.”** – általában a bróker bejelentkezését törölték a Home Assistantban. Nyomja meg újra a **Home Assistant beállítása** gombot: észreveszi, hogy a bejelentkezés már nem működik, létrehoz egy újat, és újracsatlakozik. A saját brókerét soha nem érinti.

Bővebben a **[Hibaelhárítás](Troubleshooting-hu)** oldalon.
