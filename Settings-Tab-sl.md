🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt) · [🇨🇳 简体中文](Settings-Tab-zh) · [🇵🇱 Polski](Settings-Tab-pl) · [🇭🇷 Hrvatski](Settings-Tab-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Settings-Tab-nb) · [🇲🇾 Bahasa Melayu](Settings-Tab-ms) · [🇮🇳 தமிழ்](Settings-Tab-ta)

# ⚙️ Zavihek Nastavitve

Vse, kar nastavite. Vsak kontrolnik tukaj ima ob sebi pomoč **?**, ki v preprostem jeziku pojasni, kaj točno naredi — če je vrednost mogoče spremeniti, ima pomoč.

> **Nastavitve začnejo veljati takoj, ko jih spremenite**, zato se predogled zemljevida posodablja med vlečenjem. To pomeni, da
> vam ni treba iskati gumba Shrani — pomeni pa tudi, da bi že samo odpiranje okna za ogled
> lahko kaj spremenilo. Zato ima vsako okno nastavitev gumb **Prekliči**, ki vse vrne natanko tako,
> kot ste našli, vključno z barvami zemljevida in stikali prekrivk. **Končano** ohrani, kar ste spremenili.

Od **v1.44.0** so Nastavitve razdeljene na **razdelke na levi** namesto enega dolgega drsenja — kliknite razdelek, da skočite naravnost nanj. Na telefonu se razdelki spremenijo v vrsto oznak na vrhu. Toolkit si zapomni, v katerem ste bili nazadnje.

## 🚜 Kopiraj nastavitve v druge kosilnice 🧰

Kopira nastavitve Toolkita te kosilnice v **eno drugo kosilnico ali v vse hkrati** — za uporabo več strojev na istem zemljevidu, tako da eno nastavite in nastavitve kopirate, namesto da delo ponavljate.

Označite, kaj se prenese:

| | |
|---|---|
| **Nastavitve območja in košnje** | omejitve natančnosti po območjih, načini varovala povezave in nastavitve košnje (višina, hitrost košnje, rezilo, vzorec, razmik, obod) ter vaše globalne nastavitve košnje |
| **Varnost, varovala, toplotni pasovi in svežina** | celotna plošča Opozorila in napake (vključno s preklicem košenj, ki jih ni začel Toolkit) ter pragovi pasov toplotne karte in pragovi dni svežine — zatemnjeno, dokler je vklopljeno **Enake nastavitve za vse kosilnice**, ker imajo vse kosilnice že enake |
| **Nastavitve vožnje po kanalu** | način ovir, višina sklopa v kanalu, dvig koles |
| **Poravnava satelitskih posnetkov** | odmik posnetkov, ki ste ga povlekli na mesto |

**Preveri, kaj se bo kopiralo** pokaže načrt, preden potrdite. Nobeni kosilnici se nič ne pošlje — kosilnica, ki ni povezana, prevzame nastavitve ob naslednji povezavi. Postaja, oddaljena povezava, prijava, zgodovina košnje in pokritost se nikoli ne kopirajo, prav tako ne zabeležena toplota ali pobarvano pokošeno: to je tisto, kar je vsak stroj dejansko izmeril.

Nastavitve območij se ujemajo po območjih, zato morajo biti kosilnice na istem zemljevidu.

## 🩹 Opozorila in napake 🧰

Najpomembnejši razdelek in razlog, zakaj veliko ljudi namesti Toolkit. V ozadju spremlja stanje kosilnice *in* njene kode napak ter samodejno ukrepa — odpravlja napake, začasno ustavi ob slabem GPS, nadaljuje, ko se razmere popravijo. Nikoli ne spremeni, kaj kosilnica *zazna*; odloči, kaj se zgodi potem.

*(v1.46)* **Vsaka napaka ima svoje stikalo in svoje število poskusov ponovnega zagona**, razvrščeno po delu stroja, iz katerega izvira. Odprite kategorijo, da vidite, kaj pomeni posamezna napaka, in izberite, kaj naj Toolkit stori. Napaka z **izklopljenim** stikalom ni prezrta — kosilnica se še vedno ustavi in še vedno prejmete opozorilo; le znova se ne zažene namesto vas.

**Nekatere napake vedno potrebujejo vas** — dvignjena, nagnjena, nevaren padec, zunaj meja. Dokler je taka napaka aktivna, Toolkit kosilnici ne pošlje prav ničesar.

Deluje samo, dokler Toolkit teče, zato je storitev, ki teče ves čas, tako pomembna.

Tukaj je tudi **🛟 Dvigni sklop za rešitev** — ob zagozdenem rezilu, zataknjeni kosilnici ali zdrsavanju koles dvigne sklop, nadaljuje in se po čisti vožnji vrne na vašo višino, z omejitvijo števila poskusov.

Tukaj je tudi **🏠 Kosilnica se ob napaki vrne na postajo**. To je nastavitev **na sami kosilnici** — ista, kot jo ima uradna aplikacija Lymow — prikazana in nastavljena tukaj, da se obe aplikaciji vedno ujemata. V praksi prevlada nad samodejnim nadaljevanjem: kosilnica se v nekaj sekundah po napaki odpravi domov, dolgo preden se izteče čakanje samodejnega nadaljevanja. Izklopite jo, če raje želite, da Toolkit ustavljeno kosilnico znova spravi v tek tam, kjer je.

**🚫 Prekliči košnje, ki jih ni začel Toolkit** *(v2.8.1, privzeto izklopljeno)* v nekaj sekundah konča novo košnjo, ki je bila ročno začeta iz uradne aplikacije, z gumbom na kosilnici ali iz drugega Toolkita, **Po preklicu** pa kosilnico pošlje na postajo ali jo pusti, kjer se je ustavila. Košnja, ki jo je začel ta Toolkit, nadaljevanje po polnjenju in košnja, ki jo je začel urnik iz uradne aplikacije, se nikoli ne prekličejo.

**⚙️ Enake nastavitve za vse kosilnice** *(v2.8.1)* je na vrhu te plošče, kadar ima vaš račun več kot eno kosilnico. **Vklopljeno:** en nabor Opozoril in napak za vse kosilnice — obravnava napak, samodejno nadaljevanje, reševanje sklopa, preklic košenj, ki jih ni začel Toolkit, lastna vrnitev kosilnice na postajo ob napaki, varovali RTK in povezave ter toplotne karte (zavihek Zemljevid ⚙️), dnevnika vzorcev RTK in polnjenja, Beleži dogodke in dnevi svežine — vključno s kosilnico, dodano pozneje. Vklop najprej vpraša, vse kosilnice pa prevzamejo nastavitve kosilnice na zaslonu. **Izklopljeno:** vsaka kosilnica ima svoje; kosilnice so prikazane kot seznam — tapnite tiste, ki jih spreminjate, in **Shrani** uporabi prikazano za vsako od njih (plošča pove, kadar so izbrane kosilnice nastavljene različno). Vsako shranjevanje navede kosilnice, za katere je bilo, dnevnik dogodkov vsake kosilnice pa ga zabeleži. To so nastavitve tega Toolkita: druga namestitev (dodatek Home Assistant, drug računalnik) ima svoje.

👉 Vse podrobnosti, vse možnosti in česa namenoma ne počne:
**[Varnostna varovala in samodejna obnovitev](Safety-Guards-and-Auto-Recovery-sl)**

## 💾 Zemljevidi — varnostno kopiranje in obnovitev ✅

Varnostno kopirajte trenutni zemljevid, **poimenujte** varnostne kopije, **obnovite** shranjen zemljevid in **kopirajte zemljevid med dvema kosilnicama**, ki si delita isto bazo RTK (prikažite varnostne kopije druge kosilnice in eno obnovite). Varnostne kopije so obnovitvene točke v oblaku, zato jih lahko obnovite na isto kosilnico ali na drugo, ki je vaša.

👉 **[Zemljevidi, območja in varnostne kopije](Maps-Zones-and-Backups-sl)**

## 💾 Nastavitve — varnostno kopiranje in obnovitev 🧰 *(v2.14.0)*

Prenesite Toolkit na drug računalnik ali platformo (Windows, Mac, Linux, Docker ali dodatek Home Assistant), ne da bi ga znova nastavljali.

- **Prenesi nastavitve** shrani eno datoteko z vsemi nastavitvami, ki ste jih naredili — prednostne nastavitve, Opozorila in napake, urnike, nastavitve košnje po območjih, odmik kota košnje, nastavitve kanalov, lokacije, imena baz RTK, poravnavo satelitskih posnetkov in vaše izbire za Home Assistant — ter to, kar prikazuje zemljevid: pobarvano pokošeno, zapis svežine ter toplotni karti RTK in povezave. Vaše prijave, gesel in žetonov ni nikoli v njej.
- V novem Toolkitu se **prijavite na enak način kot prej** (e-pošta, Google ali Apple — vaš naslov od zunaj sledi vašemu računu), nato izberite **Obnovi iz datoteke**. Toolkit pokaže, kaj bo datoteka spremenila in ali so njene kosilnice na tem računu, shrani kopijo vaših trenutnih nastavitev, zapiše nastavitve iz datoteke in nato preveri vsako vrednost.
- **Nastavitve izpred obnovitve** prenese to kopijo, zato je obnovitev mogoče razveljaviti tako, da obnovite njo.
- Obnovitev počaka, dokler kosilnica kosi ali dokler teče večkratna košnja ali košnja po več zemljevidih.
- Najprej zaustavite stari Toolkit: dva Toolkita na enem računu tekmujeta za naslov od zunaj.

## 🛰 Več RTK 🧰 *(v2.7.1)*

Za vrt z **več kot eno bazno postajo RTK**. Poimenujte vsako bazo in vsak shranjen zemljevid dodelite bazi, na kateri je bil posnet, tako da obnovitev zemljevida veže pravo bazo, preden kosilnica začne kositi, in se njen položaj ter toplotne karte ujemajo — vedno le s kosilnico na postaji *(v2.8.0)*. Vsaka baza dobi tudi svojo poravnavo satelitskih posnetkov: pritisnite **Poravnaj posnetke** na vsaki bazi enkrat za vsakega ponudnika posnetkov *(v2.8.0)*. Vrt z eno samo bazo tega nikoli ne potrebuje.

👉 **[Toplotne karte RTK in povezave](RTK-and-Link-Heat-Maps-sl)**

## 📷 Kamera — ravni signala 🧰

Ko kamera v živo izgubi sliko, se sama znova poveže, način Samodejno pa sam preklaplja med WiFi in 4G. Ravni, ki usmerjajo oboje, nastavite tukaj, **za vsako kosilnico posebej**, shranjene pa so v samem Toolkitu, zato vsak brskalnik in vsaka naprava, s katere se prijavite, uporablja enake ravni, posodobitev pa jih ohrani. Privzete vrednosti so natanko to, kar je Toolkit počel, preden so ti kontrolniki obstajali.

- **Samo WiFi — znova poveži, ko je signal WiFi vsaj** (privzeto -70 dBm). Znižajte ga proti -95 dBm, če vaša kosilnica v delu vrta dela pri šibkem signalu in se kamera tam nikoli ni sama vrnila.
- **Pred vsakim ponovnim poskusom 4G počakaj na najmanjši signal 4G** (privzeto izklopljeno: izgubljena slika 4G se znova poskusi vsakih 5 sekund). Vklopite ga, da vsak ponovni poskus počaka na raven 4G na drsniku, ki se prikaže.
- **Samodejno — z WiFi preklopi na 4G ob**: **Izpuščene sličice** (privzeto, 5 na sekundo glede na običajno hitrost same slike) ali **Signal WiFi (dBm)**. Vsaka izbira pokaže svoj drsnik. Slika pod 3 sličicami na sekundo je vedno razlog za preklop.
- **Samodejno — vrni se na WiFi, ko je signal WiFi vsaj** (privzeto -70 dBm). Vedno ostane vsaj 5 dBm nad ravnjo za preklop na 4G, zato Samodejno ne more preskakovati sem in tja; Toolkit to pove, kadar eno od ravni premakne, da ohrani razmik.

Vrstica v živo nad drsniki prikazuje trenutni signal WiFi in 4G kosilnice ter, medtem ko teče slika Samodejno prek WiFi, njeno hitrost sličic in izpuščene sličice, tako da raven izberete z resnično številko pred seboj. **Obnovi privzeto** vrne eno kosilnico na vedenje izpred različice 2.1.5. dBm je moč signala: bližje 0 je močnejši, -65 dBm je močan, -95 dBm zelo šibek.

## 🌍 Račun ✅

Prijavite se iz **katere koli regije** — **ZDA vzhod (Ohio) — Amerike**, **Evropa (Irska)**, **Azija in Pacifik (Sydney)**, **Azija in Pacifik (Hongkong)**, **Azija in Pacifik (Singapur)** — v glavi pa je gumb **Odjava**: **Odjava iz te naprave** za zamenjavo regije ali računa ali **Odjava iz vseh naprav** *(v2.8.0)*, da hkrati končate vse seje na svojem računu Lymow — uradno aplikacijo na vsakem telefonu, vsak Toolkit in dodatek Home Assistant. Vsi se nato znova prijavijo z vašim geslom. Če vaše kosilnice ni na seznamu, je razlog skoraj vedno regija. Glejte **[Prvi zagon in prijava](First-Run-and-Sign-In-sl)**.

## 💡 Luči 🧰

Razdelek **Luči** (pred v2.7.2 imenovan *Nočne luči*) upravlja dve ločeni luči na kosilnici: **žaromet**, s katerim vozi ponoči, in rdeče/zelene **indikatorske lučke** na ohišju.

### 🌙 Nočna vožnja z lučmi

To je lastni **Način žarometa** kosilnice (ista nastavitev kot v aplikaciji Lymow), nastavljen od tukaj. Toolkit zapiše okno **v kosilnico**, preveri, ali ga je kosilnica sprejela, nato pa ga kosilnica izvaja sama — ne glede na to, ali je Toolkit odprt. *(v2.7)*

Izberite **Način**:

- **Fiksni časi** — Od in Do, ki ju nastavite.
- **Od sončnega zahoda do vzhoda** — izračunano vsak dan iz lastnega položaja kosilnice (izhodišča njenega zemljevida ali zadnjega fiksa GPS), ker kosilnica nima senzorja dnevne svetlobe. **Rezerva** doda minute teme na vsaki strani: okno se odpre toliko minut pred sončnim zahodom in zapre toliko minut po sončnem vzhodu (20–30 pokrije mrak in zoro). Plošča prikazuje današnji izračunani sončni zahod, sončni vzhod in okno.

V obeh primerih se luči prižgejo **samo, ko kosilnica v oknu dejansko kosi ali vozi** — nikoli, ko čaka, se polni ali stoji na postaji. **Vožnja nazaj na postajo šteje kot vožnja**: kosilnica sveti vso pot domov, ker mora takrat videti kodo QR postaje, luč pa ugasne, ko prispe.

Kosilnica hrani svoje okno po uri UTC; Toolkit ga na dan zapisa pretvori iz **časovnega pasu** vašega Toolkita (naslednji razdelek) in ga zapiše znova, ko ga spremeni poletni čas. Vrstica **Shranjeno na kosilnici** pod urnikom pokaže, kaj kosilnica dejansko hrani, v vašem času, in pove, kadar zapis ni bil potrjen. Izklop urnika počisti samo okno, ki ga je zapisal Toolkit; okno, ki ste ga nastavili v aplikaciji Lymow, ostane nedotaknjeno.

Označite **Vključi indikatorske lučke**, da se lučke na ohišju (spodaj) prižgejo v istih urah nočnih luči, ko kosilnica dela — to naredi Toolkit, zato mora teči.

**Ročni** dotik stikala žarometa ga preklopi takoj, na kameri ali na zavihku **[Pregled](Overview-Tab-sl)**.

### 💡 Indikatorske lučke *(v2.7.3)*

Rdeče in zelene **statusne lučke na ohišju** kosilnice — v aplikaciji Lymow imenovane **Vehicle LED** (LED vozila). Stikalo jih **vklopi ali izklopi** in vedno prikazuje stanje, ki ga sporoča sama kosilnica, zato je sprememba tukaj vidna tudi v uradni aplikaciji. Izklopljeno jih pusti temne; vklopljeno jih prižge. Uporabite **Vključi indikatorske lučke** pod *Nočna vožnja z lučmi* (zgoraj), če želite, da svetijo samo v urah nočnih luči. V **Načinu flote** izberite kosilnico v izbirniku razdelka — lučke vsake kosilnice so njene lastne.

## 🕐 Časovni pas 🧰

**Nastavite ga zgodaj — vpliva na veliko več, kot je videti.** En pas določa vsak čas, ki vam ga Toolkit *prikaže*, in vsak čas, ob katerem *ukrepa*:

- časovne žige dnevnika in dogodkov
- **[koledar košnje](Calendar-and-Scheduling-sl)** — vključno s tem, na kateri dan pade posamezna košnja
- čase, ob katerih se sprožijo vaši **urniki**
- okno Od/Do nočnih luči zgoraj
- čas, ob katerem se namestijo samodejne **[posodobitve](Updating-sl)**

Nastavite ga na pas, v katerem je vaša **kosilnica**. To ni vedno pas telefona ali računalnika, s katerega trenutno gledate Toolkit, in ni pas stroja, na katerem teče — NAS ali strežnik je zelo pogosto nastavljen na UTC.

### Ure kosilnic *(v2.14.9)* ✅

Pod izbirnikom pasu **Ure kosilnic** navaja vsako povezano kosilnico z njeno vdelano programsko opremo in časovnim pasom, ki ga uporablja za svoje urnike, nočne luči in ure funkcije Polnjenje in nadaljevanje. To je **ena nastavitev, skupna z uradno aplikacijo Lymow**: izberite pas tukaj (ali dajte Lokaciji kosilnice njen lastni pas) in Toolkit ga zapiše v kosilnico, zato ga prikaže aplikacija; nastavite pas v aplikaciji in kosilnica ga ima, zato ga Toolkit prikaže in uporablja. **Nastavi zdaj** takoj zapiše pas, izbran tukaj. Vdelana programska oprema kosilnice **v2.1.51.2 in novejša** hrani pas po imenu in se sama prilagaja poletnemu času; starejša vdelana programska oprema hrani fiksni odmik od UTC, ki ga Toolkit popravi ob vsaki spremembi poletnega časa. Urniki, narejeni v uradni aplikaciji, so na [Koledarju](Calendar-and-Scheduling-sl) prikazani ob času, ko jih kosilnica dejansko izvede.

**Upoštevaj poletni čas** — pustite to **vklopljeno** in ura se premika z letnimi časi tako kot v vaši regiji, zato 20:00 ostane 20:00 poleti in pozimi. Če ga **izklopite**, Toolkit vse leto drži en sam odmik od UTC: New York ostane na UTC−05:00 tudi julija. Plošča pokaže odmik, ki trenutno velja, in vas opozori, kadar se je fiksni odmik za eno uro oddaljil od ure v vaši regiji.

## 🔋 Polnjenje in nadaljevanje ✅

Dve stikali, obe pravi nastavitvi kosilnice — tudi uradna aplikacija vidi vsako spremembo. Kosilnica upošteva ure Ne moti ne glede na to, ali je Samodejno polnjenje in nadaljevanje vklopljeno ali izklopljeno (uradna aplikacija naredi enako), zato je vsako stikalo neodvisno *(v2.12.1)*.

- **Samodejno polnjenje in nadaljevanje** (stikalo) — stikalo Polnjenje in nadaljevanje iz uradne aplikacije. Vklopljeno: kosilnica se pri vaši ravni za vrnitev vrne na postajo, da se napolni, in ko doseže vašo raven za nadaljevanje, gre spet ven dokončat košnjo, znotraj ur Ne moti. Izklopljeno: kosi, dokler baterija ni skoraj prazna, in ostane na postaji, Toolkit pa je tudi ne pošlje več ven.
- **Ne moti** (stikalo) — Ne moti iz uradne aplikacije. Vklopljeno: košnje se lahko začnejo samo med **Čas začetka** in **Čas konca** (v vašem lokalnem času; aplikacija prikazuje iste ure obrnjeno) — zunaj njih se ne začne nobena košnja, ne iz Toolkita, ne iz njegovih urnikov ne iz uradne aplikacije, kosilnica pa gre po polnjenju spet ven samo znotraj njih. Ure lahko prečkajo polnoč (06:00 do 23:00 pusti 23:00–06:00 mirno). Izklopljeno: košnje se lahko začnejo ob kateri koli uri — Toolkit v kosilnico zapiše enak Čas začetka in Čas konca, kot ga uradna aplikacija zapiše, ko je Ne moti izklopljeno.
- **Na postajo pri** / **Nadaljuj po polnjenju do** — 5–95 % v korakih po 5 %; nadaljevanje je vedno nad vrnitvijo.
- **Ure** *(v2.12.0)* — **Fiksni časi** = Čas začetka in Čas konca, kot ju nastavite. **Sonce in rosa (samodejno)** = Toolkit vsak dan iz položaja kosilnice izračuna ure in jih zapiše v kosilnico, zato veljajo tudi, ko je Toolkit zaprt. **Začni košnjo**: nastavljeno število **Minut po sončnem vzhodu** ali **Ko se je rosa posušila (vremenska napoved)**. **Ustavi košnjo**: **Ob sončnem zahodu** (minus **Minut pred sončnim zahodom**) ali **Ko pade rosa (vremenska napoved)** — kar je lahko ob suhem večeru precej po mraku. Izbira z napovedjo vas najprej prosi, da se strinjate z deljenjem **področja** kosilnice (njen položaj, zaokrožen na približno 11 km, nikoli natančno mesto) z brezplačno vremensko storitvijo Open-Meteo; napoved se zahteva šele, ko se strinjate, vsake 3 ure in vsak dan, **Ustavi deljenje** pa to konča. Če napovedi tisti dan ni mogoče dobiti, ure sledijo sončnemu vzhodu + vašim minutam in sončnemu zahodu, statusna vrstica pa to pove. Statusna vrstica prikazuje današnje ure, sončni vzhod in zahod, kdaj se rosa posuši in kdaj pade ter ali jih je kosilnica potrdila.

Plošča prikazuje, kar sporoča sama kosilnica. **Shrani** počaka, da kosilnica sporoči svojo trenutno nastavitev, pošlje celotno nastavitev in nato pove, ali jo je kosilnica potrdila. Toolkit se drži istih ur, ko kosilnico po polnjenju pošlje spet ven. Če so časi v aplikaciji Lymow kdaj videti zatemnjeni, jih nastavite še enkrat.

## 🌐 Jezik 🧰

Z možnostjo **Prikaži Toolkit v jeziku** izberete enega od 24 jezikov: angleščina (ZDA), angleščina (VB), nizozemščina, nemščina, francoščina, španščina, danščina, finščina, švedščina, češčina, slovaščina, madžarščina, estonščina, latvijščina, litovščina, italijanščina, portugalščina, poenostavljena kitajščina, poljščina, hrvaščina, slovenščina, norveščina, malajščina in tamilščina. Izbiri sledijo vsi zavihki, pomoč ob kazalcu, sporočila in povezave do wikija, datumi in časi pa so zapisani tako, kot jih zapisuje vaš jezik.

Izbira je **shranjena na strežniku**, zato velja za celotno namestitev — vsak brskalnik, telefon in plošča Home Assistant, ki odpre Toolkit, prikazuje isti jezik. Izberete ga lahko tudi na zaslonu za prijavo, preden se prijavite. Sprememba znova naloži stran.

Prevode pregledujejo lastniki iz skupnosti. Če se kakšna fraza bere narobe, na plošči Jezik uporabite **Predlagajte boljšo ubeseditev** — odpre vnaprej izpolnjeno prijavo z zadevnim besedilom.

## 📏 Enote ✅

**Imperialne ali metrične** za vse prikazano — natančnost v jardih ali metrih, površina, višina košnje in tako naprej.

## ⚙️ Možnosti košnje ✅

Prave nastavitve kosilnice, vsaka prikazuje, **na kaj je vaša kosilnica trenutno nastavljena**, da jih lahko primerjate z uradno aplikacijo.

| Nastavitev | Kaj naredi |
|---|---|
| **Košnja v dežju** | Ali bo kosilnica kosila v dežju. Ko je izklopljeno in je zaznan dež, se kosilnica vrne na postajo in prejmete obvestilo — urnik, ki se sproži med dežjem, pa ne začne košnje. |
| **Ročna zavora med polnjenjem** | Parkirna zavora za postajo: **Vklopljeno** zaklene kolesa kosilnice med polnjenjem, da se ne more odkotaliti ali biti potisnjena s polnilnih kontaktov. **Izklopljeno** jih pusti prosta. *(Pred v1.48.1 imenovano »Zaklep polnjenja«.)* |
| **Pot vrnitve na postajo** | Pot domov. **Neposredna pot** pelje naravnost nazaj čez trato; **Sledi obodu** gre namesto tega okoli roba območja — dlje, a se drži meje. *(Novo v v1.48.1.)* |
| **Med vožnjo prezri plevel in mladike** | Stikalo uradne aplikacije *(v2.12.0)*: ob vklopljenem pametnem izogibanju oviram **Vklopljeno** kosilnici omogoči, da med vožnjo z izklopljenimi rezili (v drugo območje ali nazaj na postajo) zapelje čez plevel in mladike, namesto da bi jih obvozila; **Izklopljeno** jih obvozi. Shranjeno na kosilnici; uporabno samo, ko je izogibanje oviram nastavljeno na Pametno, kosilnica pa mora za spremembo mirovati. |

Vse štiri so shranjene **na kosilnici**, zato veljajo tudi za načrtovane košnje in za košnje, začete iz uradne aplikacije. Ko eno spremenite, jo Toolkit prebere nazaj s kosilnice in jo sporoči kot shranjeno šele, ko jo kosilnica potrdi.

> **Popravljeno v v1.48.1:** vsaka od teh nastavitev, katere vrednost je »nič« — **Košnja v dežju → Izklopljeno**,
> **Ročna zavora med polnjenjem** in **Sledi obodu** — se je na poti do kosilnice izgubila, kosilnica pa je
> nato obdržala, kar je že imela. Izbira je bila videti uspešna, a ni spremenila ničesar. Zdaj se
> pravilno uporabijo.

Spustni seznami ne prikazujejo več »Izberite …« — vsak se začne na resnični nastavitvi vaše kosilnice. Dokler kosilnica nastavitve ne sporoči, kontrolnik počaka, namesto da bi prikazal vrednost, ki je ni potrdila.

## 📱 Dostop s telefona in obvestila 🧰

Brezplačna varna povezava za dostop do Toolkita od koder koli — **brez ustvarjanja računa, brez nastavljanja usmerjevalnika, brez posredovanja vrat** — ter **koda QR**, s katero ga dodate na začetni zaslon telefona kot aplikacijo.

Naslov je **trajen**: ostane enak po ponovnem zagonu kosilnice ali Toolkita in je **preverjeno, da se dejansko poveže, preden se prikaže koda QR**, zato nikoli ne skenirate mrtve povezave.

👉 **[Oddaljeni dostop in vaš telefon](Remote-Access-and-Phone-sl)** — vključno s tem, kaj to pomeni za varnost in kako ga izklopite.

**Potisna obvestila** so v istem razdelku: obvestila na zaklenjenem zaslonu brez aplikacije in brez Home Assistanta, prek lastnega brskalnika telefona, brezplačno. Vklopite jih s telefona: odprite Toolkit prek njegove povezave od zunaj (https), ga dodajte na začetni zaslon (en dotik v Androidu; dva dotika v iPhonu, prikazano na strani) in pritisnite **Vklopi za ta telefon**. Enaka sporočila in enak seznam **Katera obvestila** kot kanal Home Assistant; hkrati deluje en kanal. Celotna stran: **[Potisna obvestila](Push-Notifications-sl)**.

**Lastna obvestila Lymowa** *(v2.8.1)*: sporočila, ki jih prejme uradna aplikacija (košnja se je začela, dež, napake polnjenja), prispejo po istem kanalu, eno na dogodek. Tam prikazana **Raven obvestil** je lastna nastavitev uradne aplikacije za posamezno kosilnico; Toolkit jo drži na **Vse** in je zaklenjena, ker se Toolkit na ta sporočila tudi zbudi in ukrepa. Kaj pride na vaš telefon, se še vedno izbere v **Katera obvestila**.

**Ostani ves čas povezan** *(v2.8.1, pod Povezljivost)*: stikalo, privzeto izklopljeno. Ko kosilnica minuto miruje in ni ničesar za zajem, se Toolkit odklopi od oblaka Lymow, kot to stori uradna aplikacija, ko je zaprta, in se znova poveže v trenutku, ko Lymow sporoči, da je kosilnica začela, nadaljevala ali se ustavila zaradi napake, ko odprete stran, pošljete ukaz, pred urnikom Toolkita in za kamero. Vklopljeno = povezava neprekinjeno, kot prej. Glejte **[Napredni podatki](Advanced-Data-Tab-sl)** → Promet v oblaku.

**Prednost omrežja** *(v2.8.6, pod Povezljivost)*: lastna nastavitev kosilnice, enaka kot Nastavitve → Omrežje → Prednost omrežja v uradni aplikaciji, za vsako kosilnico. **Prednostno WiFi**: kosilnica uporablja WiFi, ko je na voljo, in sama preklopi na 4G, če WiFi izpade. **Prednostno 4G**: kadar je 4G na voljo, vedno uporablja mobilne podatke — lahko nastanejo stroški mobilnih podatkov. Toolkit vpraša, preden preklopi, in pove, ko kosilnica to potrdi.


## 🌱 Pragovi svežine 🧰

Koliko dni, preden se območje obarva oranžno, in koliko, preden se obarva rdeče. Opisano v **[Koledar in načrtovanje](Calendar-and-Scheduling-sl)**.

## 🛰 Omejitve natančnosti RTK in povezave 🧰

Kako natančen mora biti fiks GPS, preden Toolkit začasno ustavi kosilnico, in kaj naredi izpad radijske povezave — oboje nastavljivo **po območju ali kanalu**, ne le globalno, ter za vsako razdalja »preskoči blizu postaje«. Ti kontrolniki so v nastavitvah **Toplotna karta natančnosti (🛰)** in **Toplotna karta povezave (📡)** na zemljevidu, kjer lahko vidite in izberete območja.

👉 **[Toplotne karte RTK in povezave](RTK-and-Link-Heat-Maps-sl)**

## 🔑 Geslo nadzorne plošče — ni v Nastavitvah

Geslo, ki ščiti samo spletno stran — ločeno od vašega računa Lymow. Prav to preprečuje, da bi kdor koli drug v vašem omrežju (ali na internetu, če ste omogočili oddaljeno povezavo) vozil vašo kosilnico. Izberite močno geslo.

V Nastavitvah ni kontrolnika za geslo. Nastavite ga na prvem zaslonu Toolkita (**Ustvarite geslo aplikacije**, vsaj 4 znaki). Če ga želite spremeniti, na zaslonu za odklepanje uporabite **Ste pozabili geslo?**: geslo se izbriše, da lahko nastavite novo, zaradi varnosti pa se Toolkit odjavi tudi iz vašega računa Lymow,
zato se morate nato znova prijaviti v Lymow — dokler tega ne storite, se načrtovane košnje in varnostna varovala ustavijo. Vaši
zemljevidi, varnostne kopije in nastavitve se ohranijo. Glejte **[Prvi zagon in prijava](First-Run-and-Sign-In-sl)**.

Drugo zaklepanje istega zaslona, **Dvostopenjsko preverjanje**, je v razdelku **Varnost** —
glejte **[Dvostopenjsko preverjanje](Two-Factor-Authentication-sl)**.

## 🔔 Posodobitve — lasten zavihek

Posodobitve niso razdelek Nastavitev: od **v2.7.1** so lasten zavihek **Posodobitve**, za Nastavitvami. Preverjanje
posodobitev, samodejne namestitve, čas namestitve in **Različica za povrnitev** so vsi tam — glejte **[Posodabljanje](Updating-sl)**.

## Ne najdete nastavitve?

Nekatere stvari so tam, kjer jih uporabljate, in ne v Nastavitvah:

| Iščete | Tukaj je |
|---|---|
| Višina košnje, hitrost, vzorec, kot, razmik, vrstni red košnje | **Nastavitve košnje** na zemljevidu — **[Nastavitve košnje pojasnjene](Cutting-Settings-Explained-sl)** |
| Hitrost rezil po območjih, omejitve RTK po območjih | Nastavitve prekrivk zemljevida — **[Toplotne karte RTK](RTK-and-Link-Heat-Maps-sl)** |
| Barva in brisanje pobarvanega pokošenega | Vrstica prekrivk na zemljevidu — **[Pregled](Overview-Tab-sl)** |
| Izbira WiFi/4G za kamero | **[Zavihek Daljinsko](Remote-Tab-sl)** |
| Ravni signala kamere — raven ponovne povezave, najmanjši 4G, kdaj Samodejno preklopi stran in nazaj | Razdelek **Kamera** zgoraj |
| Urniki | **[Koledar](Calendar-and-Scheduling-sl)** |
