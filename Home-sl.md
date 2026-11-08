🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt) · [🇨🇳 简体中文](Home-zh) · [🇵🇱 Polski](Home-pl) · [🇭🇷 Hrvatski](Home-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Home-nb) · [🇲🇾 Bahasa Melayu](Home-ms) · [🇮🇳 தமிழ்](Home-ta)

# Lymow Toolkit Wiki

Brezplačna spremljevalna nadzorna plošča za robotsko kosilnico **Lymow One**. Zaženete jo na svojem
računalniku, se prijavite s **svojim računom Lymow** in upravlja vašo pravo kosilnico — poleg tega pa
zmore kup stvari, ki jih uradna aplikacija ne zmore: pravi načrtovalnik, koledar zgodovine košenj,
zemljevid svežine po območjih, toplotne karte RTK in radijske povezave ter varovala, ki kosilnico sama
ustavijo in obnovijo.

> **Neodvisen projekt skupnosti — ni povezan z družbo Lymow, je ne podpira in ga ta ne vzdržuje.**
> »Lymow« in »Lymow One« sta uporabljena samo za opis tega, s čim program deluje.

**[⬇️ Prenesite najnovejšo izdajo](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**

---

## ⚠️ Preden začnete

Ta programska oprema upravlja **pravi stroj z vrtečimi se rezili** in je na voljo **brez kakršne koli
garancije**. Preberite **[Varnost in izjava o omejitvi odgovornosti](Safety-and-Disclaimer-sl)** — besedilo je kratko.

---

## Zagon v 5 minutah

1. **Namestite ga** — spodaj izberite svojo platformo.
2. **Odprite nadzorno ploščo** v brskalniku, običajno `http://localhost:8787` (ali
   `http://<that-computer's-IP>:8787` s telefona).
3. **Nastavite geslo nadzorne plošče**, nato se **prijavite s svojim računom Lymow** — z istim e-poštnim naslovom in
   geslom (ali Googlovim računom), ki ju uporabljate v uradni aplikaciji Lymow.
4. **Pustite ga delovati.** Načrtovanje, varovala in beleženje zgodovine tečejo *z vašega
   računalnika*. Zavihek brskalnika **ne** rabi ostati odprt — program pa mora
   delovati. Vsak namestitveni program ga lahko nastavi kot storitev, ki ves čas teče v ozadju.

Celoten opis: **[Prvi zagon in prijava](First-Run-and-Sign-In-sl)**

---

## Navodila za namestitev

| Platforma | Navodila | Kaj prenesete |
|---|---|---|
| 🪟 **Windows 10/11** | **[Namestitev na Windows](Install-Windows-sl)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel ali Apple Silicon) | **[Namestitev na macOS](Install-macOS-sl)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Namestitev na Linux](Install-Linux-sl)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (kateri koli OS, NAS, Pi) | **[Namestitev z Dockerjem](Install-Docker-sl)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[Namestitev aplikacije (dodatka) Home Assistant](Install-Home-Assistant-sl)** | Repozitorij v trgovini z aplikacijami |
| 🌐 **Na spletu** (brez računalnika, ki je ves čas prižgan) | **[Toolkit na spletu (Northflank)](Install-Northflank-sl)** | Predloga Northflank |

Tudi: **[Posodabljanje](Updating-sl)** · **[Odstranjevanje](Uninstalling-sl)**

---

## Način flote (v2)

Dve ali več kosilnic, ki delujejo kot ena: **[Način flote](Fleet-Mode-sl)** — lokacije, zemljevid flote, upravljanje flote,
zavihki posameznih kosilnic, koledar flote, mreža kamer in nastavitve za vse kosilnice hkrati.

## Uporaba — šest zavihkov

Nadzorna plošča ima šest zavihkov. Vsak ima tukaj svojo stran:

| Zavihek | Kaj vsebuje |
|---|---|
| 📊 **[Pregled](Overview-Tab-sl)** | Stanje v živo, zemljevid, prekrivni sloji in gumbi Kosi / Premor / Na postajo |
| 📷 **[Daljinsko](Remote-Tab-sl)** | Kamera v živo, sami vozite kosilnico, vrtenje rezil, luč, povezava kamere WiFi / 4G, Uredi zemljevid |
| 🗓️ **[Koledar in načrtovanje](Calendar-and-Scheduling-sl)** | Koledar zgodovine košenj, svežina in načrtovalnik |
| 📜 **[Napredni podatki](Advanced-Data-Tab-sl)** | Dnevnik dogodkov, diagnostika, dnevniki RTK, izvozi |
| ⚙️ **[Nastavitve](Settings-Tab-sl)** | Varovala, varnostne kopije zemljevidov, račun, nočne luči, **časovni pas**, enote, oddaljeni dostop |
| ⬆️ **[Posodobitve](Updating-sl)** | Preverjanje posodobitev, samodejne posodobitve, povrnitev |

## Več podrobnosti

- **[Razlaga nastavitev košnje](Cutting-Settings-Explained-sl)** — višina, hitrost, vzorec, vrstni red
  košnje, razmik in edino pravilo, ki odloča, ali nastavitev velja za posamezno območje ali za vse.
- **[Zemljevidi, območja in varnostne kopije](Maps-Zones-and-Backups-sl)** — preimenovanje območij, košnja čez dva zemljevida,
  varnostno kopiranje in obnovitev, kopiranje zemljevida na drugo kosilnico.
- **[Toplotne karte RTK in povezave](RTK-and-Link-Heat-Maps-sl)** — poiščite mrtve točke, določite mesto za bazno postajo RTK
  in samodejno ujemite naključne izpade.
- **[Varovala in samodejna obnovitev](Safety-Guards-and-Auto-Recovery-sl)** — kaj ustavi
  kosilnico, katere napake odpravi namesto vas in česa namenoma ne bo storil.
- **[Oddaljeni dostop in vaš telefon](Remote-Access-and-Phone-sl)** — stalna povezava, koda
  QR in kako jo dodate na začetni zaslon kot aplikacijo.

## 📖 Vgrajeni slovar

Vsak izraz v aplikaciji je pojasnjen **v sami aplikaciji** — tapnite **📖** poleg različice. Razvrščen je po
zavihkih, omogoča iskanje, razpiše vsako okrajšavo, pojasni, kaj naredi vsaka možnost nastavitev, in zajema
vseh 152 kod napak in opozoril kosilnice. Odpre se na zavihku, ki ga ravno gledate.

## Ko gre kaj narobe

- **[Potisna obvestila](Push-Notifications-sl)** — obvestila na zaklenjenem zaslonu brez aplikacije in brez Home Assistanta, prek brskalnika na telefonu
- **[Odpravljanje težav](Troubleshooting-sl)** — začnite tukaj.
- **[Pogosta vprašanja](FAQ-sl)** — vprašanja, ki se pojavljajo najpogosteje.
- **[Prijava napak in varnostnih težav](Reporting-Bugs-and-Security-sl)** — kako prijaviti in
  česa nikoli ne prilepite javno.
- **[Zgodovina izdaj](Release-History)** — kaj se je spremenilo, najnovejše najprej.

---

## ☕ Donacije

Če vam je Toolkit koristen, lahko njegov razvoj podprete na
**<https://ko-fi.com/lymow_toolkit>**.

Je brezplačen in bo vedno ostal — donacij smo veseli, a jih nikoli ne pričakujemo.

## Skupnost

👉 **Skupina na Facebooku:** https://www.facebook.com/share/g/1Jc7YfPStf/

Vprašanja, zamisli za nove funkcije in »se je to zgodilo tudi vam?« sodijo tja. Poročila o napakah so
bolje kot [zahtevki (issues)](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose).

## Zahvala

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — integracija Home Assistant
za Lymow One, ki je pomagala zagnati ta projekt. Velika hvala temu projektu in njegovim avtorjem.
