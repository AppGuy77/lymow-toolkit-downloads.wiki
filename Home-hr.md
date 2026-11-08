🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt) · [🇨🇳 简体中文](Home-zh) · [🇵🇱 Polski](Home-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Home-sl) · [🇳🇴 Norsk bokmål](Home-nb) · [🇲🇾 Bahasa Melayu](Home-ms) · [🇮🇳 தமிழ்](Home-ta)

# Lymow Toolkit Wiki

Besplatna prateća nadzorna ploča za robotsku kosilicu **Lymow One**. Pokrećete je na vlastitom
računalu, prijavljujete se **svojim Lymow računom** i ona upravlja vašom stvarnom kosilicom — a uz to
radi hrpu stvari koje službena aplikacija ne može: pravi planer, kalendar povijesti košnje,
kartu svježine po zonama, RTK i toplinske karte radioveze te sigurnosne zaštite koje same pauziraju
kosilicu i vraćaju je u rad.

> **Neovisan projekt zajednice — nije povezan s tvrtkom Lymow, niti ga ona odobrava ili podržava.**
> „Lymow“ i „Lymow One“ koriste se samo za opis onoga s čime radi.

**[⬇️ Preuzmite najnovije izdanje](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**

---

## ⚠️ Prije nego što počnete

Ovaj softver upravlja **stvarnim strojem s rotirajućim noževima** i isporučuje se **bez
ikakvog jamstva**. Pročitajte **[Sigurnost i odricanje od odgovornosti](Safety-and-Disclaimer-hr)** — kratko je.

---

## Pokrenite ga za 5 minuta

1. **Instalirajte ga** — odaberite svoju platformu u nastavku.
2. **Otvorite nadzornu ploču** u pregledniku, obično `http://localhost:8787` (ili
   `http://<that-computer's-IP>:8787` s telefona).
3. **Postavite lozinku nadzorne ploče**, a zatim se **prijavite svojim Lymow računom** — istom e-poštom i
   lozinkom (ili Google računom) koje koristite u službenoj aplikaciji Lymow.
4. **Ostavite ga da radi.** Raspoređivanje, sigurnosne zaštite i bilježenje povijesti rade *s vašeg
   računala*. Kartica preglednika **ne** mora ostati otvorena — ali program mora
   raditi. Svaki instalacijski program može ga postaviti kao pozadinsku uslugu koja stalno radi.

Cijeli vodič: **[Prvo pokretanje i prijava](First-Run-and-Sign-In-hr)**

---

## Upute za instalaciju

| Platforma | Vodič | Što preuzimate |
|---|---|---|
| 🪟 **Windows 10/11** | **[Instalacija na Windows](Install-Windows-hr)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel ili Apple Silicon) | **[Instalacija na macOS](Install-macOS-hr)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Instalacija na Linux](Install-Linux-hr)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (bilo koji OS, NAS, Pi) | **[Instalacija s Dockerom](Install-Docker-hr)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[Instalacija HA aplikacije (dodatka)](Install-Home-Assistant-hr)** | Repozitorij trgovine aplikacija |
| 🌐 **Na mreži** (bez računala koje stalno radi) | **[Pokretanje Toolkita na mreži (Northflank)](Install-Northflank-hr)** | Northflank predložak |

Također: **[Ažuriranje](Updating-hr)** · **[Deinstalacija](Uninstalling-hr)**

---

## Način flote (v2)

Upravljanje dvjema ili više kosilica kao jednom: **[Način flote](Fleet-Mode-hr)** — lokacije, karta flote, kontrole flote,
kartice po kosilici, Kalendar flote, mreža kamera i postavke za sve kosilice odjednom.

## Korištenje — šest kartica

Nadzorna ploča ima šest kartica. Svaka ovdje ima vlastitu stranicu:

| Kartica | Što sadrži |
|---|---|
| 📊 **[Pregled](Overview-Tab-hr)** | Stanje uživo, karta, slojevi i kontrole Kosi / Pauziraj / Na stanicu |
| 📷 **[Daljinski](Remote-Tab-hr)** | Kamera uživo, sami vozite kosilicu, vrtnja noževa, svjetlo, veza kamere WiFi / 4G, Uredi kartu |
| 🗓️ **[Kalendar i raspoređivanje](Calendar-and-Scheduling-hr)** | Kalendar povijesti košnje, svježina i planer |
| 📜 **[Napredni podaci](Advanced-Data-Tab-hr)** | Zapisnik događaja, dijagnostika, RTK zapisnici, izvozi |
| ⚙️ **[Postavke](Settings-Tab-hr)** | Sigurnosne zaštite, sigurnosne kopije karata, račun, noćna svjetla, **vremenska zona**, jedinice, udaljeni pristup |
| ⬆️ **[Ažuriranja](Updating-hr)** | Provjera ažuriranja, automatska ažuriranja, vraćanje na prethodnu verziju |

## Detaljnije

- **[Objašnjenje postavki košnje](Cutting-Settings-Explained-hr)** — visina, brzina, uzorak, redoslijed
  košnje, razmak i jedno pravilo koje odlučuje je li postavka po zoni ili globalna.
- **[Karte, zone i sigurnosne kopije](Maps-Zones-and-Backups-hr)** — preimenovanje zona, košnja preko dviju karata,
  sigurnosno kopiranje i vraćanje, kopiranje karte na drugu kosilicu.
- **[RTK i toplinske karte veze](RTK-and-Link-Heat-Maps-hr)** — pronađite mrtve točke, odaberite mjesto za RTK baznu stanicu
  i automatski uhvatite nasumične prekide.
- **[Sigurnosne zaštite i automatski oporavak](Safety-Guards-and-Auto-Recovery-hr)** — što pauzira
  kosilicu, što umjesto vas uklanja kvarove i što namjerno neće učiniti.
- **[Udaljeni pristup i vaš telefon](Remote-Access-and-Phone-hr)** — trajna poveznica, QR
  kod i kako je dodati na početni zaslon poput aplikacije.

## 📖 Ugrađeni pojmovnik

Svaki pojam u aplikaciji objašnjen je **u samoj aplikaciji** — dodirnite **📖** pokraj inačice. Grupiran je po
karticama, može se pretraživati, raspisuje svaku kraticu, objašnjava što rade opcije svake postavke i obuhvaća
svih 152 koda pogrešaka i upozorenja kosilice. Otvara se na kartici koju već gledate.

## Kad nešto ne valja

- **[Push obavijesti](Push-Notifications-hr)** — obavijesti na zaključanom zaslonu bez aplikacije i bez Home Assistanta, putem preglednika na samom telefonu
- **[Rješavanje problema](Troubleshooting-hr)** — počnite ovdje.
- **[Česta pitanja](FAQ-hr)** — pitanja koja se najčešće postavljaju.
- **[Prijava pogrešaka i sigurnost](Reporting-Bugs-and-Security-hr)** — kako prijaviti problem i
  što nikad ne lijepiti javno.
- **[Povijest izdanja](Release-History)** — što se promijenilo, najnovije prvo.

---

## ☕ Donacije

Ako vam je Toolkit koristan, njegov razvoj možete podržati na
**<https://ko-fi.com/lymow_toolkit>**.

Besplatan je i uvijek će biti — donacije su dobrodošle, ali se nikad ne očekuju.

## Zajednica

👉 **Facebook grupa:** https://www.facebook.com/share/g/1Jc7YfPStf/

Pitanja, ideje za nove značajke i „je li se i vama to dogodilo?“ — sve to spada ondje. Pogreške je
bolje prijaviti kao [issues](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose) na GitHubu.

## Zahvale

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — integracija za Home Assistant
za Lymow One koja je pomogla da ovaj projekt krene. Veliko hvala tom projektu i njegovim autorima.
