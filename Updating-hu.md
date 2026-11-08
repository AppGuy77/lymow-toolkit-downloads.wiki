🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · [🇨🇳 简体中文](Updating-zh) · [🇵🇱 Polski](Updating-pl) · [🇭🇷 Hrvatski](Updating-hr) · [🇸🇮 Slovenščina](Updating-sl) · [🇳🇴 Norsk bokmål](Updating-nb) · [🇲🇾 Bahasa Melayu](Updating-ms) · [🇮🇳 தமிழ்](Updating-ta)

# Frissítés

A **v1.44.0** verziótól a Toolkit jelzi, ha új verzió jelent meg, és Windowson, macOS-en és Linuxon
telepíteni is tudja. Docker és Home Assistant esetén megjelenik az értesítés, a frissítés pedig a megszokott
módon történik.

**Az adatok mindig megmaradnak.** A bejelentkezés, a térképmentések, a beállítások, az előzmények, a hőtérképek és a
lenyírt terület festése minden platformon minden frissítést túlél. Soha nem kell újra bejelentkezni vagy
újraépíteni az ütemezéseket.

Hogy az egyes verziókban mi változott, lásd: **[Kiadási előzmények](Release-History)**.

## A v2 Bétáról érkezve

A v2.7.0 az utolsó build a béta csatornán, amely a kiadása után két héttel bezárul. Az a Windows-, Linux- vagy macOS-
telepítés, amely felvette a v2.7.0 frissítést, ettől kezdve magától a hivatalos kiadásokat követi — nincs teendő. A Home
Assistant-bővítmény és a Docker nem tud magától átváltani: az „Áttérés a hivatalos tárolóra” sor a fejléc alatt addig
marad, amíg a telepítés a hivatalos tárolóból vagy image-ből nem fut. A két lépést lásd a [Béta](Beta-hu) oldalon.
Az adatai mindkét esetben megmaradnak.

## A frissítési értesítés

Villogó **⚠️** jelenik meg a fejlécben, a **☕ Adományozás** után, ha új verzió érhető el. Kattintson rá, hogy lássa, mi
változott, majd **Frissítés most** (Windows, macOS, Linux).

Akkor is megjelenik, ha a fűnyíró offline, vagy egyetlen fűnyíró sincs csatlakoztatva *(v2.8.4)*: a Toolkit az oldal
megnyitásakor, újracsatlakozáskor és akkor is ellenőrzi, amikor visszatér az oldalra (legfeljebb óránként egyszer), a
Frissítések lapon választott ütemezésen felül. A megjelenése semmit sem telepít — Ön dönt, vagy az automatikus
frissítés, ha bekapcsolta.

Látni fogja, ahogy leáll, telepít és visszatér – az oldal magától újratöltődik, amikor kész. Körülbelül egy
percet vesz igénybe.

**Soha nem frissít, amíg egy fűnyíró dolgozik.** Ha a fiók **bármelyik** fűnyírója nyír, szünetel, dokkol vagy
visszatér, a frissítés megvárja, amíg mindegyik a töltőállomáson van vagy tétlen – a v2.8.1 óta ez minden fűnyíróra
vonatkozik, nem csak a képernyőn láthatóra. A nyírás közben esedékes automatikus frissítés elhalasztódik, nem marad ki.
Linuxon és macOS-en a frissítés az új verzió csomagjait telepíti, mielőtt bármelyik fájlt lecserélné (v2.8.1); ha ez
nem sikerül, megáll, megadja az okát, és a régi verzió fut tovább.

## A Frissítések lap

A **v2.7.1**-től a Frissítések **saját lap**, az Áttekintés, a Távirányító és a Beállítások mellett, nem pedig a Beállításokon belüli szakasz – így könnyű megtalálni. Minden alábbi ezen a lapon található.

| Beállítás | Mit csinál |
|---|---|
| **Frissítések keresése** (legördülő lista) | Milyen gyakran nézzen: 4 vagy 12 óránként, naponta, hetente, havonta – vagy soha |
| **Frissítések keresése** (gomb) | Azonnali ellenőrzés a következő ütemezett ellenőrzés megvárása helyett |
| **Frissítések automatikus telepítése** | A választott időpontban telepít. **A v2.8.1 minden telepítésen egyszer bekapcsolja**, értesítéssel – ha itt kikapcsolja, kikapcsolva marad |
| **Telepítés ekkor** | Az automatikus telepítés napszaka – olyat válasszon, amikor a fűnyíró általában a töltőállomáson van |
| **Visszalépési verzió** | Visszatérés egy korábbi verzióra |

**A „Telepítés ekkor” a [Toolkit időzónáját](Settings-Tab-hu) használja, nem a futtató gép óráját.** A v1.45.0 előtt
a gazdagép óráját használta, így egy UTC-re állított NAS-on vagy szerveren a „3:00” egészen mást jelentett.
Előbb az időzónát állítsa be.

Csak valódi kiadásokat ajánl fel. Tesztbuildeket (`-inc` verziók) soha nem hirdet.

## Visszalépés

A **Frissítések → Visszalépési verzió** egy korábbi verziót telepít.

**Csak a v1.44.0 és újabb verziókra lehet visszalépni.** A korábbi kiadásokban nincs frissítő, így egy ilyenre
visszalépve nem maradna más frissítési lehetőség, mint a kézi újraletöltés. A választó nem ajánlja fel őket.

A lista üres, amíg nincs verzió, amelyre visszalépni lehet – friss telepítésen ez normális, és az oldal ezt ki is
írja, ahelyett hogy elrejtené a lehetőséget.

A visszalépés kockázatosabb, mint az előrelépés: egy újabb verzió tudja olvasni a régebbi beállításokat, de egy
régebbi verzió sosem látott semmi újabbat. Csak akkor lépjen vissza, ha egy új verzió ténylegesen problémát
okozott.

## Windows

Használja a **Frissítés most** gombot, vagy töltse le az újabb **`.msi`** fájlt, és futtassa. Egyszerűen a
meglévőre telepít – bármelyik verzió bármelyik másikra –, és rendet rak maga után. A szolgáltatás magától
újraindul, és a tálcaikon visszatér.

Régi **`.exe`** telepítésről vált? Használja a **Frissítés most** gombot, vagy futtassa az `.msi`-t – átveszi ugyanazt a szolgáltatást és
telepítési mappát, és eltávolítja a régi `.exe` bejegyzést a Programok telepítése és törlése listából. Előtte nem kell eltávolítani semmit.

**Lemezterület.** A v1.46.1-ig minden gép, amely valaha frissített, megőrizte az utoljára használt telepítőt –
körülbelül **143 MB** a telepítési naplóval együtt –, és semmi nem távolította el. A v1.46.2-től mindkettő
törlődik, amint a frissítés megérkezett, és ami már korábban ott maradt a gépen, azt a következő indítás
kitakarítja. Egy sikertelen frissítés egy hétig megőrzi a telepítőjét és a naplóját, hogy a hiba még
diagnosztizálható legyen. A **Programok hozzáadása vagy eltávolítása** alatt mutatott méret is helyes már;
korábban jóval nagyobbat jelzett a ténylegesen telepítettnél.

## macOS

Használja a **Frissítés most** gombot. Kézi frissítéshez töltse le az újabb `lymow-mac` kiadást, és futtassa:

```bash
sudo bash install.sh
```

A v1.44.0-tól `sudo` szükséges – hogy miért, lásd: **[Telepítés macOS-re](Install-macOS-hu)**.

## Linux / Ubuntu / Raspberry Pi

Használja a **Frissítés most** gombot, vagy töltse le az újabb `lymow-ubuntu` kiadást, csomagolja ki, és futtassa
újra:

```bash
sudo bash install.sh
```

Idempotens – újrahasználja a bejelentkezést és a mentéseket, frissíti az alkalmazást, és újraindítja a
szolgáltatást.

## Docker

A Toolkit megmutatja az értesítést, de egy konténer nem cserélheti le önmagát – ehhez a Docker socket elérése
kellene, ami a gazdagépen root. **Automatikus frissítéshez** a Frissítések lapon található az
**Automatikus frissítések bekapcsolása** rész számozott lépésekkel és Másolás gombokkal *(v2.8.1)*: egy compose-blokk a
Watchtower karbantartott forkjához (`nickfedor/watchtower`), amely csak a `lymow-toolkit` konténert frissíti, az Ön
időzónája szerint hajnali 3:00-kor. Egyébként a szokásos módon frissítse:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

A `docker image prune -f` eltávolítja a régi verziók olyan image-eit, amelyeket már semmi sem használ — sok Docker-telepítés
különben minden régi verziót megtart. Magának a konténernek a naplóját a compose-fájlok 3 × 10 MB-ra korlátozzák *(v2.8.3)*.

### Frissítés v1.44.0-nál régebbi verzióról – ezt egyszer kell megtenni

A régebbi telepítések **a saját gépen építik a képet** az előre elkészített letöltése helyett, így náluk a
`docker compose pull` nem csinál semmit, és minden frissítés nulláról épít újra.

Cserélje le a `docker-compose.yml` fájlt az új `lymow-docker` letöltésben lévőre, vagy módosítsa a build sort
saját kezűleg:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

Ezután `docker compose pull && docker compose up -d`. Ettől kezdve a frissítés egy letöltés.
A `./data` mappa – bejelentkezés, beállítások, térképmentések – érintetlen marad.

**Automatikus frissítéshez** futtassa mellette a [Watchtowert](https://hub.docker.com/r/nickfedor/watchtower) (a karbantartott változatot, amelyet a Frissítések lap is használ):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

A `./data` mappát mindez nem érinti.

## Home Assistant

A Home Assistant **Update** gombot mutat a bővítmény oldalán, ha új verzió jelent meg. Kattintson rá – ennyi az
egész folyamat.

**Automatikus frissítéshez** kapcsolja be az **Auto update** lehetőséget ugyanazon a bővítményoldalon. A mellette
lévő **Watchdog** újraindítja a bővítményt, ha valaha leállna – felügyelt fűnyíró mellett érdemes bekapcsolva
tartani. **A v2.8.1 egyszer mindkettőt bekapcsolja** a bővítménynél (a Home Assistant megerősíti), és a Toolkit
Frissítések lapja mindkét kapcsolót mutatja.

A bővítmények frissítése a Supervisor dolga, amely már tudja, hogyan tegye ezt biztonságosan, ezért a Toolkit
nem próbálja maga elvégezni.

## Honnan tudom, melyik verzión vagyok?

Az irányítópult fejlécében látható. Ha valaha **0.0.0** olvasható, valami hiba történt a telepítéssel – jelezze
egy [hibabejelentésben](Reporting-Bugs-and-Security-hu).

## Érdemes frissíteni?

Általában igen – a legtöbb kiadás olyan hibákat javít, amelyekbe a felhasználók a gyakorlatban belefutottak, és
a [változásnapló](Release-History) közérthetően van megírva, így látható, hogy egy javítás érinti-e Önt.
Hibabejelentéshez és biztonsági javításokhoz csak a legújabb verzió támogatott.
