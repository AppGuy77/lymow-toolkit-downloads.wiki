🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt) · [🇨🇳 简体中文](Maps-Zones-and-Backups-zh) · [🇵🇱 Polski](Maps-Zones-and-Backups-pl) · [🇭🇷 Hrvatski](Maps-Zones-and-Backups-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Maps-Zones-and-Backups-nb) · [🇲🇾 Bahasa Melayu](Maps-Zones-and-Backups-ms) · [🇮🇳 தமிழ்](Maps-Zones-and-Backups-ta)

# Zemljevidi, območja in varnostne kopije

Vaš zemljevid — območja, kanali, prepovedana območja, polnilna postaja in baza RTK — je shranjen v kosilnici in v vašem
računu Lymow. Toolkit ga bere v živo, ga natančno nariše in vam ponuja orodja za varnostno kopiranje in
obnovitev, ki jih uradna aplikacija nima.

> **Urejanje zemljevida deluje tudi prek oblaka** *(v2.11.0)*. Na **[zavihku Daljinsko](Remote-Tab-sl)** lahko območja preimenujete,
> izbrišete, združite in razdelite, **✏️ Uredi zemljevid** pa ustvari novo območje, prepovedano območje ali kanal ali na novo nariše mejo
> z vožnjo kosilnice ob sliki v živo — brez Bluetootha. Toolkit okoli zemljevida doda poimenovanje, varnostno kopiranje,
> obnovitev, kopiranje med kosilnicami in košnjo po več zemljevidih.

## Izbiranje in košnja območij ✅

Tapnite območja na zemljevidu, da jih izberete, nato uporabite plavajoči gumb **Kosi izbrana območja**.

**Umetnih omejitev ni.** Toolkit vam omogoča izbrati in pokositi **katero koli** območje — tudi
območja na več zemljevidih in območja, ki ste jih pravkar združili v uradni aplikaciji in še nimajo
imena. Območja nikoli niso posivljena kot »nedosegljiva«. Območje je mogoče kositi, kadar ga ima **kosilnica**
omogočenega, po istem pravilu kot v uradni aplikaciji. Če kosilnica nekam res ne more priti,
to sporoči *ona* — »Območje ni dosegljivo«; ta odločitev pripada firmwaru Lymow,
ne Toolkitu.

**Vaša izbira preživi zaprtje aplikacije.** Od v1.46.2: če izberete območja, zaženete košnjo in nato
zaprete Toolkit, ga ponovno odprete in izbrana območja se vrnejo **s svojimi številkami vrstnega reda košnje**, dokler
košnja teče. Obnovijo se samo območja, ki obstajajo na trenutno naloženem zemljevidu, košnja,
ki ste jo zagnali iz uradne aplikacije, pa se obnovi iz seznama območij same kosilnice. Ko je košnja končana,
se ne obnovi nič — končano opravilo svoje izbire nikoli ne nariše znova.

## Preimenovanje območja ✅ — brez Bluetootha

Izberite **eno** območje in pritisnite **Preimenuj območje**. Ime se pošlje kosilnici prek oblaka — po
isti poti, kot jo uporablja uradna aplikacija — Toolkit pa nato **zemljevid prebere nazaj** in preveri,
ali je bilo novo ime res uveljavljeno, preden vam sporoči, da je uspelo.

To je posebej priročno za sveže združeno območje, ki še nima imena, da ga pozneje zlahka
izberete. Novo ime se prikaže tudi v uradni aplikaciji.

## 🧩 Uporabi več zemljevidov — košnja po več zemljevidih 🧰

Kosilnica ima **hkrati samo en aktiven zemljevid**, zato uradna aplikacija sploh ne more kositi po
več zemljevidih. Toolkit to obide:

1. Vklopite **Uporabi več zemljevidov** in čez trenutni zemljevid položite območja drugega shranjenega zemljevida.
2. Tapnite območja na **obeh** zemljevidih v vrstnem redu, v katerem jih želite pokositi.
3. Zaženite košnjo — teče kot **eno opravilo**.

V ozadju Toolkit združi območja po zemljevidih in jih razvrsti: na postajo (varna točka,
skupna vsem zemljevidom), zamenjava aktivnega zemljevida, košnja te skupine in naprej na naslednjo.

> **Pogoj:** oba zemljevida morata uporabljati **isto polnilno postajo**. Uporabljata lahko **različni bazi RTK**
> *(v2.7)*: vsak shranjeni zemljevid si zapomni bazo, s katero je bil narejen, in ko košnja preklopi na zemljevid,
> narejen z drugo bazo, Toolkit kosilnico poveže s to bazo, počaka, da kosilnica to potrdi,
> nato pa pred košnjo počaka še na povezavo RTK. Če kosilnica povezavo zavrne, se košnja ustavi in
> pove zakaj. Veliko posest z več bazami lahko pokosite v eni košnji.

Ker to usmerja Toolkit, mora Toolkit teči ves čas košnje. Če jo morate ustaviti sredi
poti, je na voljo kontrolnik **Prekini več zemljevidov**.

## 💾 Varnostne kopije zemljevidov ✅

V **[Nastavitve](Settings-Tab-sl)** → Zemljevidi:

| Dejanje | Kaj naredi |
|---|---|
| **Varnostno kopiraj povezano kosilnico** | Shrani kopijo trenutnega zemljevida kosilnice |
| **Preimenuj** | Dajte ji smiselno ime — »Pomlad, pred združitvijo« |
| **Obnovi → *kosilnica*** | Pošlje shranjeni zemljevid v kosilnico, izbrano v Nastavitvah — in poveže bazo RTK, s katero je bil narejen, če se razlikuje od trenutno povezane |
| **Izbriši** | Odstrani obnovitveno točko |
| **Pokaži varnostne kopije od** | Prikaže obnovitvene točke druge kosilnice. Če eno od njih obnovite na to kosilnico, tako **kopirate zemljevid med kosilnicami**, ki si delita isto bazo RTK |

### Kdaj narediti varnostno kopijo

- **Preden v uradni aplikaciji znova kartirate, združite ali razdelite območja.** Napake pri kartiranju je težko
  razveljaviti, varnostna kopija pa vzame nekaj sekund. (Urejanja zemljevida z zavihka Daljinsko zemljevid najprej sama varnostno kopirajo.)
- **Pred posodobitvijo firmwara.**
- **Pred odstranitvijo Toolkita**, če želite obdržati kopije (glejte
  **[Odstranjevanje](Uninstalling-sl)**).
- Občasno, kar tako. Vaš zemljevid predstavlja prave ure hoje ob meji.

### Obnavljanje

Obnovitev zamenja trenutni zemljevid kosilnice. Kosilnica mora biti pri tem **v mirovanju in na postaji**.
Po obnovitvi pustite, da Toolkit zemljevid znova prebere — videli boste, kako se območja znova narišejo — preden
zaženete košnjo.

Vsaka varnostna kopija na seznamu prikazuje **bazo RTK**, s katero je bila narejena, in ali je to baza, s katero je
kosilnica zdaj povezana *(v2.7)*. Obnovitev zemljevida, narejenega z drugo bazo, to bazo poveže
samodejno, z istim ukazom, kot ga pošlje aplikacija Lymow, ko seznanite bazo; Toolkit počaka, da
kosilnica to potrdi, in vam sporoči rezultat. Če kosilnica zavrne, ostane na trenutni
bazi.

> ⚠️ **Kopiranje zemljevida na drugo kosilnico deluje samo, če obe kosilnici uporabljata isto bazo RTK**, saj
> so koordinate zemljevida relativne glede na resnični položaj te baze. Če zemljevid kopirate na kosilnico
> z drugo bazo, bodo območja na tleh na napačnem mestu.

## Kje so shranjeni podatki vašega zemljevida in zakaj so občutljivi

Vaš zemljevid je **meja vaše posesti v GPS**. Toolkit ga hrani na vašem lastnem računalniku:

| Platforma | Mesto |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | v mapi namestitve |
| Docker | mapa `./data` poleg `docker-compose.yml` |
| Home Assistant | trajna podatkovna mapa dodatka |

> 🔒 **Surovih podatkov zemljevida ali GPS nikoli ne prilepite v javno prijavo napake, objavo na forumu ali komentar na Facebooku.**
> To je lokacija vašega doma. Glejte
> **[Prijava napak in varnostnih težav](Reporting-Bugs-and-Security-sl)**.

## Poravnava satelitske slike 🧰

Satelitski posnetki so običajno zamaknjeni za nekaj čevljev (približno meter), zato so vaša območja videti napačna, tudi
ko so popolna. Na zemljevidu kliknite **🔓 Odkleni posnetke**, povlecite **fotografijo**, dokler
se ne ujema z vašimi resničnimi območji, nato jo znova zaklenite.

**Vaša območja se nikoli ne premaknejo — premakne se samo slika v ozadju.** Poravnava se zapomni za vsako
lokacijo in ponudnika posnetkov in je skupna vsem kosilnicam tam; z dvema ali več baznima postajama RTK dobi vsaka bazna postaja svojo
(**Nastavitve → Več RTK → Poravnaj posnetke**).


### 🗺️ Imena cest na satelitskem zemljevidu *(v1.46)*

Ko sta vklopljena **Satelit** in **Ulični zemljevid**, dobite hibridni pogled: ceste in imena krajev
so narisani čez letalsko fotografijo, tako da vidite trato in še vedno ločite, katera cesta je katera. Ko je
satelit izklopljen, je ozadje Ulični zemljevid kot prej. Ko sta izklopljena oba, dobite navadno ozadje, ki
deluje povsem brez povezave.

Oznak **🔓 poravnava posnetkov** nikoli ne premakne — ta premakne *fotografijo*, da se ujema z vašimi
območji, oznake pa so že na pravem mestu.


## Varnost pri več kosilnicah 🔒

Zemljevid vsake kosilnice je strogo ločen. **Nobene spremembe zemljevida in nobene košnje ni mogoče poslati, dokler
ne prispe lastni zemljevid te kosilnice v živo** — tako ukaz nikoli ne more delovati na zemljevidu druge kosilnice, zaradi česar
bi robot lahko izgubil svoj položaj.

Od v1.46.2 območje zemljevida med tem ni več prazno. Vaš **zadnji shranjeni zemljevid te
kosilnice** se nariše takoj, z oznako *»Prikazan je zemljevid iz vašega računa Lymow (prebrano pred …) — spremembe so zaklenjene, dokler kosilnica ne pošlje svojega.«*, in se zamenja v trenutku, ko prispe zemljevid v živo. Vsa dejanja na zemljevidu ostanejo do takrat zaklenjena, natanko kot prej — gledate lahko, ničesar pa ne morete spremeniti ali
zagnati košnje na zemljevidu, ki ga kosilnica ni potrdila.

Če se ta prenos prekine, Toolkit zdaj **sam vpraša znova**, namesto da bi v nedogled ostal pri
»Nalaganje trenutnega zemljevida te kosilnice…«. To stanje je bilo najpogostejše takoj po
posodobitvi in za izhod iz njega je bilo treba odpreti uradno aplikacijo.
