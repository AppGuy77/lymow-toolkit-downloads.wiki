🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Push-értesítések 🔔

Értesítések a telefon lezárt képernyőjén — **Nyírás elindítva**, **Zóna befejezve: Front lawn**, **Visszatérés a töltőállomásra tölteni — a feladat még hátravan**,
**Hiba: …** — **telepítendő alkalmazás és Home Assistant nélkül**. A telefon saját böngészőjén
keresztül mennek, ami ingyenes. *(v2.7.0)*

A Toolkit minden üzenetet a telefonba beépített push-szolgáltatásnak küld el (Androidon a Google, iPhone-on
az Apple, Firefoxban a Mozilla üzemelteti), úgy titkosítva, hogy csak az Ön telefonja tudja elolvasni. Nincs
fiók senkinél, és nincs közbeiktatva semmilyen saját, harmadik féltől származó szolgáltatásunk.

## Bekapcsolás — a telefonról

Nyissa meg a **Beállítások → Telefonos elérés és értesítések** részt *a telefonon*, és görgessen a **Push-értesítések** szakaszhoz. Az oldal négy dolgot ellenőriz, és mindegyikhez ✅ vagy
❌ jelet mutat a teendővel:

1. **Biztonságos cím (https).** A böngészők csak https-oldalon engedélyezik a pusht, ezért a Toolkitet a
   **távoli hivatkozásáról** nyissa meg (a `mower-xxxx.lymowtk.cc` cím — lásd **[Távoli elérés és a telefon](Remote-Access-and-Phone-hu)**),
   ne a `http://192.168…` otthoni címről. Egy VPN ezen nem változtat: azzal is http-n köt ki.
2. **A kezdőképernyő ikonjáról megnyitva.** A telefonoknak az ikonjáról kell futtatniuk a Toolkitet.
   - **Android:** koppintson a **Telepítés erre a telefonra** gombra — egy koppintás, és a telefon felajánlja a telepítést.
   - **iPhone:** az Apple-nek nincs telepítés gombja. Koppintson a **Mutassa, hogyan adjam hozzá az ikont** gombra a két koppintásért
     (Megosztás ⬆️ → **Hozzáadás a kezdőképernyőhöz**), majd nyissa meg a Toolkitet az új ikonról. A kapcsoló
     magától feloldódik.
3. **Ez a böngésző támogatja a pusht.** iPhone-on iOS 16.4 vagy újabb kell.
4. **Nem a Home Assistanton belül.** A bővítményből inkább a távoli hivatkozást nyissa meg.

Az oldal csak azt mutatja, ami az éppen használt eszközhöz illik: a telefon a saját bekapcsoló kártyáját és a
telefonok listáját látja; a számítógép a **telefon beállításához szóló QR-kódot**, a címet és a saját **Ez a számítógép**
kártyáját.

Amikor mind a négy ✅, koppintson a **Bekapcsolás ezen a telefonon** gombra. A telefon egyszer megkérdezi, mutathat-e a Toolkit
értesítéseket; válaszoljon Engedélyezéssel. Az a telefon mostantól az **Értesítéseket kapó telefonok** alatt jelenik meg, és
a csatorna bekapcsol.

## Mit kap, és hol választhatja ki

**Ugyanazok a rövid üzenetek**, mint a Home Assistant-csatornán, ugyanabból a listából: a **Mely
értesítések → Válasszon…** minden üzenetet megnyit saját be/ki kapcsolóval és **Teszt** gombbal. Az oldalon a **Teszt
küldése** egy tesztet küld a lista minden telefonjára, és jelenti, mit válaszolt mindegyik.

**Az üzenetek** *(v2.8.5)*: **Nyírás elindítva** (azokkal a zónákkal, amelyeket nyír), **Zóna befejezve** (a zóna
nevével), **minden hazaútról egyetlen üzenet**, amint kiderül, mi lett az eredménye —
*Visszatérés a töltőállomásra tölteni — a feladat még hátravan* (töltési szünet; „magától nem folytatódik”, ha a
fűnyíró nem indul ki újra magától), *— feladat befejezve*, *— feladat megszakítva* vagy *— a feladat N%-nál véget
ért* —, **Feladat folytatása**, hibák és figyelmeztetések, kézi beavatkozás szükséges, valamint **Teljesen feltöltve**.
**Feladat befejezve** csak akkor, ha a feladat valóban befejeződött (a fűnyíró saját előrehaladása elérte a végét);
egyébként **A feladat N%-nál véget ért — befejezetlen**. A Lymow ugyanezekről az eseményekről szóló saját üzenetei nem ismétlődnek meg. A **Szüneteltetve**, a
**Megállt az udvaron**, a **Hiba törölve**, a **Toolkit frissítve** és a **Többmenetes** (menet kész) értesítést a
v2.8.5 egyszer kikapcsolta — bármelyiket újra bekapcsolhatja a **Mely értesítések** alatt.

## A Lymow saját üzenetei *(v2.8.1)*

Azok az üzenetek, amelyeket a hivatalos Lymow-alkalmazás kap — **nyírás elindult**, **eső**, **töltési hibák** és a többi —, ide is
megérkeznek, azon a csatornán, amelyik be van kapcsolva, a fűnyíró nevével a címben és a Lymow saját szavaival. Minden esemény
**egyetlen** értesítés: ha a Lymow üzenetet küld valamiről, a Toolkit ugyanarról az eseményről szóló saját üzenete már nem megy
ki. Nincs külön kapcsoló — az értesítések vagy be vannak kapcsolva, vagy ki.

Ehhez a Toolkit a fűnyíró **Értesítési szint** beállítását **Összes** értéken tartja (Beállítások → Telefonos elérés és
értesítések → **A Lymow saját értesítései**). Ez ugyanaz a beállítás, mint a hivatalos alkalmazásban, így mindkettő mindig
ugyanazt az értéket mutatja, és azért van ott zárolva, mert a Toolkit ezeket az üzeneteket arra is használja, hogy felébredjen és
cselekedjen (lásd: **[Részletes adatok](Advanced-Data-Tab-hu)** → Felhőforgalom). Hogy mi jut el a telefonjára, azt továbbra is a **Mely
értesítések** határozza meg.

## A szabályok

- **Egyszerre csak egy csatorna.** Ennek bekapcsolása kikapcsolja a **Home Assistant telefonos értesítéseit**,
  azok bekapcsolása pedig ezt kapcsolja ki. Az oldal megmondja, melyik aktív.
- **A lista minden telefonja minden üzenetet megkap**, amíg meg nem nyomja rajta az **Eltávolítás** gombot. Két-három
  telefon egy háztartásban — ez az elképzelés.
- **Az a telefon, amely törli a böngészőadatait vagy az ikont**, magától kikerül a listából, amikor egy
  üzenet először nem éri el, és a lista megmondja, miért. Kapcsolja be újra arról a telefonról.
- **Számítógépek is.** Egy PC Chrome, Edge vagy Firefox böngészője is megkaphatja őket, telepítési lépés nélkül: nyomja meg
  a **Bekapcsolás ehhez a számítógéphez** gombot azon a számítógépen. A **v2.8.1** óta nincs külön kapcsoló az asztali
  böngészőkhöz. Egy pusht blokkoló böngésző (például a Brave) ezt jelzi, és megmondja, mit kell módosítani, ahelyett, hogy
  csendben meghiúsulna.
- **Cím a telefonok számára.** A távoli hivatkozás, vagy a **Saját https-cím**, ha saját https-t futtat
  a Toolkit előtt (fordított proxy valódi tanúsítvánnyal). Egy sima http-cím el van utasítva —
  a telefon is elutasítaná.

## Hibaelhárítás

- **A gomb szürke marad.** Olvassa el a fölötte lévő ❌ sort: megnevezi az egyetlen javítandó dolgot.
- **„Az értesítések le vannak tiltva ehhez a webhelyhez a böngésző beállításaiban — engedélyezze őket, majd próbálja újra”.** Egyszer a Tiltás választ adta. Engedélyezze őket a
  telefon böngészőjének beállításaiban a Toolkit címéhez, majd jöjjön vissza.
- **Egy telefon nem kap többé üzeneteket.** Nézze meg a sorát: egy kézbesíthetetlen üzenet ott mutatja
  az okot. Ha a push-szolgáltatás elutasította a telefon feliratkozását (az Apple ilyenkor *VapidPkHashMismatch* hibát jelez),
  a telefon magától megújítja, amikor legközelebb az ikonjáról nyitja meg a Toolkitet *(v2.8.1)*. Ha a sor eltűnt, a telefon
  eldobta a feliratkozását — kapcsolja be újra arról a telefonról.
- **Az iPhone semmit nem mutat.** Győződjön meg róla, hogy a Toolkitet a kezdőképernyő ikonjáról nyitotta meg, és hogy az
  ikont a https távoli hivatkozásról adta hozzá (a http otthoni címről hozzáadott ikon nem tud pusht
  fogadni).
