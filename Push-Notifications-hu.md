🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt)

# Push-értesítések 🔔

Értesítések a telefon lezárt képernyőjén — **Feladat elindítva**, **Front lawn kész**, **Dokkolva, tölt**,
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
2. **Telepítve a kezdőképernyőre.** A telefonoknak az ikonjáról kell futtatniuk a Toolkitet.
   - **Android:** koppintson a **Telepítés erre a telefonra** gombra — egy koppintás, és a telefon felajánlja a telepítést.
   - **iPhone:** az Apple-nek nincs telepítés gombja. Koppintson a **Mutassa, hogyan adjam hozzá az ikont** gombra a két koppintásért
     (Megosztás ⬆️ → **Hozzáadás a kezdőképernyőhöz**), majd nyissa meg a Toolkitet az új ikonról. A kapcsoló
     magától feloldódik.
3. **Pusht támogató böngésző.** iPhone-on iOS 16.4 vagy újabb kell.
4. **Nem a Home Assistanton belül.** A bővítményből inkább a távoli hivatkozást nyissa meg.

Az oldal csak azt mutatja, ami az éppen használt eszközhöz illik: a telefon a saját bekapcsoló kártyáját és a
telefonok listáját látja; a számítógép a **telefon beállításához szóló QR-kódot**, a címet, az asztali kapcsolót és —
csak amíg az asztali böngészők engedélyezve vannak — a saját **Ez a számítógép** kártyáját.

Amikor mind a négy ✅, koppintson a **Bekapcsolás ezen a telefonon** gombra. A telefon egyszer megkérdezi, mutathat-e a Toolkit
értesítéseket; válaszoljon Engedélyezéssel. Az a telefon mostantól az **Értesítéseket kapó telefonok** alatt jelenik meg, és
a csatorna bekapcsol.

## Mit kap, és hol választhatja ki

**Ugyanaz a 31 rövid üzenet**, mint a Home Assistant-csatornán, ugyanabból a listából: a **Mely
értesítések → Válasszon…** minden üzenetet megnyit saját be/ki kapcsolóval és **Teszt** gombbal. Az oldalon a **Teszt
küldése** egy tesztet küld a lista minden telefonjára, és jelenti, mit válaszolt mindegyik.

## A szabályok

- **Egyszerre csak egy csatorna.** Ennek bekapcsolása kikapcsolja a **Home Assistant telefonos értesítéseit**,
  azok bekapcsolása pedig ezt kapcsolja ki. Az oldal megmondja, melyik aktív.
- **A lista minden telefonja minden üzenetet megkap**, amíg meg nem nyomja rajta az **Eltávolítás** gombot. Két-három
  telefon egy háztartásban — ez az elképzelés.
- **Az a telefon, amely törli a böngészőadatait vagy az ikont**, magától kikerül a listából, amikor egy
  üzenet először nem éri el, és a lista megmondja, miért. Kapcsolja be újra arról a telefonról.
- **Az Asztali böngészők engedélyezése** lehetővé teszi, hogy egy PC Chrome, Edge vagy Firefox böngészője is megkapja őket, telepítési lépés nélkül. Alapból ki van kapcsolva; a listában már szereplő PC-k ki vannak hagyva, amíg ki van kapcsolva. A **v2.7.1**-től a kapcsoló abban a pillanatban életbe lép, amint bekapcsolja – kapcsolja be, majd nyomja meg a **Bekapcsolás ezen a számítógépen** gombot –, és egy pusht blokkoló böngésző (például a Brave) ezt jelzi, és megmondja, mit kell módosítani, ahelyett, hogy csendben meghiúsulna.
- **Cím a telefonok számára.** A távoli hivatkozás, vagy a **Saját https-cím**, ha saját https-t futtat
  a Toolkit előtt (fordított proxy valódi tanúsítvánnyal). Egy sima http-cím el van utasítva —
  a telefon is elutasítaná.

## Hibaelhárítás

- **A gomb szürke marad.** Olvassa el a fölötte lévő ❌ sort: megnevezi az egyetlen javítandó dolgot.
- **„Az értesítések le vannak tiltva ehhez a webhelyhez”.** Egyszer a Tiltás választ adta. Engedélyezze őket a
  telefon böngészőjének beállításaiban a Toolkit címéhez, majd jöjjön vissza.
- **Egy telefon nem kap többé üzeneteket.** Nézze meg a sorát: egy kézbesíthetetlen üzenet ott mutatja
  az okot. Ha a sor eltűnt, a telefon eldobta a feliratkozását — kapcsolja be újra arról a
  telefonról.
- **Az iPhone semmit nem mutat.** Győződjön meg róla, hogy a Toolkitet a kezdőképernyő ikonjáról nyitotta meg, és hogy az
  ikont a https távoli hivatkozásról adta hozzá (a http otthoni címről hozzáadott ikon nem tud pusht
  fogadni).
