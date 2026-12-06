🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt) · [🇨🇳 简体中文](Advanced-Data-Tab-zh) · [🇵🇱 Polski](Advanced-Data-Tab-pl) · [🇭🇷 Hrvatski](Advanced-Data-Tab-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Advanced-Data-Tab-nb) · [🇲🇾 Bahasa Melayu](Advanced-Data-Tab-ms) · [🇮🇳 தமிழ்](Advanced-Data-Tab-ta)

# 📜 Zavihek Napredni podatki

Vse napredno na enem mestu, v zložljivih razdelkih. Nič od tega ni potrebno za vsakdanjo košnjo — a sem pogledate, ko je šlo kaj narobe, in prav to naredi prijavo napake dobro.

## Zgodovina košenj in skupno od začetka 🧰

Vaše dokončane košnje in tekoči seštevki: pokošena površina, porabljen čas, dokončane košnje.

**Prenesite jo.** Razdelek Zgodovina košenj ima **Izvozi obdobje** — Danes, Ta teden, Zadnjih 30 dni, Vse ali obdobje po meri od/do — z **📋 Kopiraj · ⬇ CSV · ⬇ TXT**. Datoteka je razdeljena na tri dele: vaše **skupne vrednosti od začetka**, **vsaka košnja** v obdobju (datum, območja, površina, %, porabljen čas in baterija) in **razčlenitev po območjih**. Nastavitve po območjih so vaše **trenutne** nastavitve zemljevida, ker kosilnica shrani, katera območja je posamezna košnja pokosila ter njeno površino/čas/%, ne pa tudi nastavitev, ki jih je takrat uporabila. Velik izvoz **Vse** prebere celotno zgodovino v oblaku, zato lahko traja trenutek — gumbi prikažejo vrtavko in ostanejo onemogočeni, dokler datoteka ni pripravljena, zato zadošča en tap.

## Diagnostika v živo 🧰

- **Stanje motorja in rezil** — težave s pogonom in rezili, ki jih sporoča kosilnica, v preprostem jeziku: pregretje, zagozditev/upor, prevelik tok, obtičanje, dvig/nagib. Tu sta tudi temperatura motorja in poraba toka; visok tok pomeni, da se motor z nečim bori.
- **Računalnik s Toolkitom** — prosti prostor na disku, na katerem so podatki Toolkita, v živo. Pod 2 GB se obarva rdeče: na Home Assistantu je to meja, pod katero se posodobitve dodatkov ne ponujajo več in lahko baza podatkov odpove. Ta plošča se odpre tudi takrat, ko se lastna stran Shramba v Home Assistantu ne. Pove tudi, kdaj je disk **samo za branje** (Linux to naredi po napaki diska — disk morda odpoveduje): takrat ni mogoče shraniti ničesar, ukazi kosilnici pa se še vedno pošljejo, vendar sporočijo, da varnostna kopija ni bila shranjena.
- **RTK / GPS** — kakovost fiksa (Brez fiksa / Plavajoče / RTK fiksno) kot ocena Toolkita iz zastavice položaja kosilnice in svežega lastnega branja sprejemnika RTK (opomba pove, kaj je odločilo, ko se ne ujemata), vodoravna natančnost v metrih, sledeni sateliti po pasovih, razmerje signal/šum in starost podatkov popravkov iz baze (nižja pomeni bolj sveže in boljše).
- **Omrežje / mobilno** — na kateri povezavi je kosilnica, ime in signal WiFi, signal LTE, stanje kartice SIM.
- **Vse (vsa dekodirana polja)** — vsaka vrednost, ki jo kosilnica pošlje, neobdelana. Uporabno, ko vas kdo prosi, da preverite nekaj določenega.

Postavite kazalec na **?** ob kateri koli vrednosti za razlago v preprostem jeziku, kaj pomeni.

## 🔋 Baterija in polnjenje *(v1.46, prenovljeno v v1.49)*

Baterija počne tri različne stvari in do v1.49 je ta dnevnik videl samo eno od njih. Vedel je, ali se kosilnica polni, zato je bilo **vse drugo zabeleženo kot čakanje na postaji** — tudi dokončane košnje. Vožnja, ki je v dveh urah porabila 63 % baterije, je bila prikazana kot *»Na postaji, se ne polni — 99 % → 36 %«*, s seboj pa je potegnila tudi številko praznjenja med parkiranjem.

Košnja, polnjenje in čakanje na postaji so zdaj tri ločene stvari.

**Košnja** — ena pot stran od postaje, od odhoda do vrnitve, vključno z vožnjo domov in vsakim daljinskim upravljanjem. Prikaže, koliko je ta pot stala: porabo baterije na uro in **koliko trate ste s tem dobili**, v vaših enotah. Zadnjo številko spremljajte skozi sezono — pokošena trata na odstotek baterije, ki pada, je način, kako se topa rezila, gosta rast ali starajoča se baterija pokažejo, preden vas presenetijo.

**Polnjenje** — eno polnjenje, od odstotka, pri katerem se je kosilnica priklopila na postajo, do polne baterije, v eni vrstici. Kosilnica Lymow na postaji se ne napolni do konca in obstane: zdrsne nekaj odstotkov navzdol, se spet dopolni in to ponavlja, pogosto več desetkrat na dan. Pravo polnjenje je razporejeno čez veliko takih ciklov, zato se ti spet sestavijo v celoto — vključno s presledki, ker je ta čas del tega, koliko je polnjenje trajalo. Majhno dopolnjevanje že polne baterije se ne šteje kot polnjenje.

**Na postaji** — počasno praznjenje med parkiranjem, merjeno samo iz časa, ki je bil res preživet parkiran.

Pod tem je celotna zgodovina priklopov in odklopov ohranjena natanko kot prej, ker prav ta naredi napako pri polnjenju berljivo: vsaka napaka, ki jo je kosilnica sporočila v tistem trenutku, je prikazana v njeni vrstici, kar *»spet napaka 51«* spremeni v *»napaka 51, potem ko se je polnila štirideset minut«*.

Začne se s povzetkom zadnjega dne v preprostem jeziku, na primer:

> Košnja je v 2 vožnjah porabila približno 27 % baterije na uro. Polnjenje je za vrnitev
> 63 % trajalo približno 1,2 ure. Parkirana na postaji izgubi približno 3 % na uro. Med polnjenjem je bila dvakrat sporočena napaka:
> Polnjenje ni zaznano.

Vrstice, zabeležene **pred v1.49**, ostanejo, kakršne so, in se ne štejejo k nobeni od številk — ne morejo povedati, katera od obeh stvari so bile, ugibanje pa bi košnjo spet pomešalo v številko za postajo. Če **Beleži polnjenje** izklopite in znova vklopite, se začne čist dnevnik.

Ena vrstica na vsako **spremembo** stanja polnjenja, nikoli ena na vsako branje, zato kosilnica, ki je parkirana en teden, ne napolni datoteke. Beleženje je privzeto vklopljeno: bere podatke, ki jih kosilnica že pošilja, zato ne doda nobenega prometa v oblaku. Na voljo je stikalo za ustavitev novih vrstic in 🗑 za brisanje zgodovine.

## ☁️ Promet v oblaku 🧰 *(v2.8.1)*

Koliko se Toolkit s to kosilnico pogovarja prek oblaka Lymow:

- **Sporočila, poslana v zadnji uri.**
- **Način** — kaj počne prav zdaj, v eni vrstici:
  - **Spi** — odklopljeno, nič poslano, kot uradna aplikacija, ko je zaprta; naslednje sporočilo Lymowa jo zbudi.
  - **Ustavljena** — ni kaj zajeti, nič poslano; v minuti zaspi.
  - **Polnjenje** — baterija se prebere vsakih 5 minut za vaše obvestilo *Povsem napolnjena*.
  - **Košnja** — eno sporočilo vsakih 30 sekund (kosilnica svoj položaj in stanje sporoča sama); z vklopljeno toplotno karto vsako branje RTK, ki ga naredi plošča kosilnice; samo z vklopljenim varovalom eno vsakih 15 sekund.
  - **Ta stran je odprta** — stanje vsake 3 sekunde in risanje pokošene površine vsake 3 sekunde, medtem ko kosi.
  - **Ne odgovarja** — kosilnica se ne odziva (izklopljena, brez signala): eno sporočilo na minuto, po 5 minutah zaspi, razen če kdo gleda.
- **Zadnji odgovor kosilnice** in **Povezava** — povezano ali spi in zakaj ostaja povezana (»na vrsti je urnik Toolkita«, »varovalo čaka, da nadaljuje košnjo«, …).

Ko je kosilnica ustavljena in ni ničesar za zajeti, se Toolkit minuto pozneje odklopi in se znova poveže v trenutku, ko Lymow sporoči, da je kosilnica začela, nadaljevala ali se ustavila zaradi napake, ko odprete stran ali pošljete ukaz, pred urnikom Toolkita in za kamero. **Ostani ves čas povezan** (Nastavitve → Povezljivost) jo ohrani povezano, kot prej. Spanje za Home Assistant ni »brez povezave«; ta obdrži zadnje vrednosti.

## Dnevnik dogodkov 🧰

**Hrani (dni)** *(v2.9.2)*: Dnevnik dogodkov, Zgodovina telemetrije, Baterija in polnjenje ter dnevnik RTK imajo vsak polje **Hrani** ob svojem stikalu. Vsak hrani zadnjih 1–365 dni (30, če tega ne spremenite); starejši vnosi se odstranijo vsako uro.

Zgodovina z datumi vsega, kar je bilo pomembno. V Načinu flote **Pokaži** izbere **Kosilnica tega zavihka** ali **Vse kosilnice** — dogodki
vseh kosilnic na enem seznamu po času, vsaka vrstica se začne z imenom kosilnice *(v2.15.0)*; preneseni dnevnik je poimenovan po
kosilnici, katere dogodke vsebuje.

- Vsaka **sprememba tega, kar kosilnica počne** — začela, nadaljevala, začasno ustavljena, na poti domov, na postaji, polnjenje, povsem napolnjena, čakanje, daljinsko upravljanje, posodabljanje — in **kdo jo je povzročil**: del Toolkita, ki je poslal ukaz (kateri gumb, pravilo ali varovalo), ali **NI ukazal Toolkit**, ko je to naredila uradna aplikacija, drug Toolkit v istem računu ali kosilnica sama. Začetek, ki ga je sprožil lastni urnik kosilnice, je tako tudi označen, ko ga kosilnica sporoči. *(v2.8.0)*
- Vrstice za začetek, nadaljevanje in konec **navedejo območja** — »2 od 5 območij«, »vseh 5 območij« ali »območja še niso sporočena«, ki ji sledi vrstica z njihovimi imeni, ko jih kosilnica sporoči — barvne oznake pa jih naredijo lahko opazne: 🟢 začela, 🟡 začasno ustavljena, 🟣 nadaljevala.
- Vsak **varnostni premor, samodejno nadaljevanje in ponovni poskus** — z lokacijo in branji, ki so ga sprožila.
- Vsaka **napaka in opozorilo, ki ju sporoči kosilnica, prevedena v preprost jezik** — »Prevelik tok rezil«, »Kosilnica obtičala«, »Šibek signal RTK« in tako naprej.
- **Dogodki povezave** — izpadi povezave, ponovne povezave in tekmovanje za račun (»Povezavo tega računa Lymow uporablja druga aplikacija«).
- **Spremembe baze RTK**, z zadnjimi 4 znaki vsake serijske številke in tem, kdo jo je preklopil.
- *(v2.8.1)* **📤 Poslano kosilnici** — vsak ukaz, ki ga Toolkit pošlje, s tem, kaj ga je poslalo, tako da je »NI ukazal Toolkit« mogoče preveriti s seznamom. Vsaka sprememba tega, kar kosilnica počne, se zdaj zabeleži takoj, ko se zgodi (ne samo tiste, ki jih je ujelo redno preverjanje), vožnja kosilnice z zavihka Daljinsko se pripiše Toolkitu, košnja, ki jo je začel lastni urnik kosilnice, je vsakič tako označena, za začetek, ki ga kosilnica sporoči trenutek pozneje, pa dobi dodatno vrstico.
- *(v2.8.1)* **Lymowova lastna sporočila** (📲 »Košnja se je začela …«), vrstice **Opozorila in napake: shranjeno** in **Prekliči košnje, ki jih ni začel Toolkit: vklop/izklop** ter vrstice **😴 Odklopljeno od oblaka, dokler ne bo potrebno / ⏰ Znova povezano z oblakom** z razlogom.

Vsaka vrstica nosi poleg časa tudi **datum**.

**Shranjen je na disku**, zato preživi ponovni zagon, posodobitev ali preprosto zaprtje brskalnika — dnevnik, ki ga berete zjutraj, še vedno vsebuje pretekli večer.

**Beleži dogodke** vklopi ali izklopi kode napak in opozoril kosilnice; **vse drugo se beleži vedno** — začetki, ustavitve, vračanje na postajo, lastni ukazi Toolkita in varnostni ukrepi. v2.8.0 ga je enkrat vklopil za vse. Prehodne kode, ki se med zagonom vklapljajo in izklapljajo (na primer »Zagon storitve lokacije je potekel«), se beležijo zmerno, da ne zasujejo seznama.

**📋 Kopiraj** zajame, kar je na zaslonu; **⬇️ Prenesi (.txt)** shrani celoten zabeleženi dnevnik kot besedilno datoteko — to je najbolj uporabna stvar, ki jo lahko priložite [prijavi napake](Reporting-Bugs-and-Security-sl).

## Dnevniki RTK 🧰

Za iskanje težav z radiem LoRa ali navigacijo GPS.

- Prikaz **bitov na sekundo** in **natančnosti** v živo v glavi.
- Izbirni **snemalnik**, ki podatke GPS in LoRa beleži skupaj, **eno vrstico na utrip**. Beleži tudi, ko **ni odprtega brskalnika**.
- Od **v1.48.2** Toolkit med vklopljenim beleženjem kosilnico vpraša **približno vsaki 2 sekundi** namesto običajnih 30, ko nihče ne gleda — tako hitro, kot kosilnica odgovarja. To je pomembno: prej je dnevnik kazal, kako pogosto je spraševal *Toolkit*, ne pa, kako pogosto je poročala *vaša kosilnica*, zato je bila kosilnica, ki poroča hitro, videti enako kot tista, ki poroča počasi. **Med vklopom porabi opazno več podatkov — izklopite ga, ko končate z zajemom.**
- Razvrstite ga, filtrirajte po GNSS ali LoRa, ga **📋 kopirajte** ali **izvozite v CSV ali TXT** — prenos ustreza zavihku, na katerem ste.
- Vsaka vrstica se začne s stolpcem **Kosilnica** — katera naprava jo je ustvarila, tako da dnevnike več naprav še vedno ločite — nato sledi **Stanje**: kaj je ta kosilnica v tistem trenutku počela (Košnja, Začasno ustavljeno, Vračanje na postajo, Polnjenje, Daljinsko upravljanje in tako naprej). Stanje je kontekst, ki ga preostanek vrstice potrebuje. Šibek fiks, ko kosilnica stoji na postaji pod napuščem, je normalen; enake številke med **Košnjo** pa so napaka, ki jo iščete. Oba stolpca sta tudi v prenosih CSV in TXT, stanje pa je izpisano z besedami.
- Nato čas vzorca in branja: kakovost fiksa kot lastna zastavica kosilnice (**Kak. fiksa**) in ocena Toolkita (**Fiks** — zastavica, ki jo dvigne sveže branje iz sprejemnika RTK, vrednost, po kateri presoja varovalo natančnosti) drug ob drugem, natančnost, starost popravkov, prepustnost LoRa po kanalih, stanje baze in stopnja napak, **skupno število satelitov in število po pasovih (L1/L2/L5)**, **razmerje signal/šum po pasovih**, **radijske motnje (CW)** in **ojačanje sprejemnika (PAG)** po kanalih ter položaj.
- Dnevniki, ki ste jih posneli **pred v1.41.1**, prav tako prikažejo oba stolpca — stanje se je vedno beležilo, le prikazano ni bilo. Ničesar ni treba posneti znova.

> Niste prepričani, kaj pomeni stolpec? **📖 Slovar** (ob različici v glavi) opredeli vsakega
> od njih, razpiše vsako okrajšavo in razloži vseh 113 kod napak in opozoril kosilnice.

Če vaša kosilnica naključno izgubi povezavo RTK in tava, vklopite snemalnik in ga pustite teči — nato izvozite časovno okno okoli dogodka. Oglejte si tudi samodejni **dnevnik izpadov** v **[Toplotne karte RTK in povezave](RTK-and-Link-Heat-Maps-sl)**, ki izpade zajame sam, ne da bi vi gledali.

## Zgodovina telemetrije in pregledovalniki polj 🧰

Tekoča zgodovina podatkov kosilnice ter raziskovalna orodja, ki v podatkih v živo iščejo nova ali neznana polja — tako Toolkit raste, ko se firmware kosilnice spreminja. **📋 Kopiraj** zajame celoten izpis pregleda.

To so orodja samo za opazovanje (samo za branje). Njihova uporaba je varna in na kosilnici ne spremenijo ničesar.

## Kaj poslati s prijavo napake

1. Vašo **različico** (prikazana je v glavi).
2. **Dnevnik dogodkov** — **⬇️ Prenesi (.txt)** — ki zajema čas, ko je šlo kaj narobe.
3. Kaj ste pričakovali in kaj se je zgodilo ter kdaj se je zgodilo.
4. Če gre za težavo z RTK/povezavo: **izvoz dnevnika RTK**.

> ⚠️ **Preden kar koli prilepite javno:** ti izvozi lahko vsebujejo vaše **koordinate GPS**,
> ki so lokacija vaše posesti. V javno prijavo ne lepite neobdelanih podatkov zemljevida ali položaja.
> Oglejte si **[Prijava napak in varnostnih težav](Reporting-Bugs-and-Security-sl)**.
