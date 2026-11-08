🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt) · [🇨🇳 简体中文](Calendar-and-Scheduling-zh) · [🇵🇱 Polski](Calendar-and-Scheduling-pl) · [🇭🇷 Hrvatski](Calendar-and-Scheduling-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Calendar-and-Scheduling-nb) · [🇲🇾 Bahasa Melayu](Calendar-and-Scheduling-ms) · [🇮🇳 தமிழ்](Calendar-and-Scheduling-ta)

# 🗓️ Koledar in načrtovanje

Zavihek, ki ga uradna aplikacija nima: pravi koledar zgodovine košnje, karta svežine, ki vam pove, kaj je na vrsti,
in načrtovalnik s pravili, ki jih kosilnica sama ne zmore.

> ### 🖥️ Urniki se sprožijo z *vašega računalnika*
> Ta napredna pravila — zaporedne košnje istega dne, sodi/lihi dnevi, nastavitve po opravilih, več zemljevidov,
> vrtenje kota — na kosilnici ne obstajajo, zato Toolkit vsako košnjo sproži ob pravem času
> z računalnika, na katerem je nameščen. **Ni nujno, da je spletna stran odprta**, vendar
> program mora teči. Če je Toolkit ob načrtovanem času izklopljen (ali računalnik spi),
> se ta košnja ne bo začela. Na Windows in Linux ga namestitveni program nastavi kot
> vedno vklopljeno storitev v ozadju; Docker in Home Assistant za to poskrbita z izvajanjem vsebnika.

## Koledar zgodovine košnje 🧰

Koledar **Dan / Teden / Mesec** vaših **dokončanih košenj**, povzet iz prave zgodovine košnje vašega računa
Lymow — istih podatkov, ki jih uporablja uradna aplikacija.

Vsak dan pokaže, katera območja so bila pokošena. Tapnite enega in videli boste:

- **odstotek dokončanja**, **površino**, **čas delovanja** in **porabo baterije**
- **sličico natančne poti, ki jo je prevozila kosilnica**, z vrisanim pravim **kotom košnje**
  vsakega območja

**Vse se spremlja po območjih.** Vsako območje v košnji dobi svojo zeleno/oranžno/rdečo barvo
svežine — dnevi od zadnje košnje *tega* območja, na današnji dan — skupna barva vnosa pa sledi
njegovemu **najbolj zapoznelemu območju**. Območje, ki je bilo včeraj znova pokošeno, je tako lahko zeleno znotraj košnje prejšnjega tedna.

Košnje so označene kot **Končano** ali **Prekinjeno** in **v svežino ter zgodovino se štejejo samo res
dokončane košnje**.

## 🌱 Prikaz svežine

Na zemljevidu stikalo **Svežina** obarva vsako območje glede na to, **koliko časa je minilo od zadnje popolne
košnje**:

- 🟢 **zeleno** — nedavno pokošeno
- 🟠 **oranžno** — bliža se čas košnje
- 🔴 **rdeče** — zapoznelo ali še nikoli pokošeno

Meje v dnevih določite sami. To je najhitrejši način, da vidite, kaj je treba pokositi naslednje. Z miško pojdite nad območje
za datum 🗓 **»Nazadnje pokošeno«**.

Vklopite **Napredno**, da vključite **vse kosilnice v vašem računu**, tako da skupno območje šteje
ne glede na to, katera kosilnica ga je pokosila zadnja.

> **Nikoli ne ugiba.** Svežina upošteva samo območja, za katera je **dokončana** košnja dejansko
> sporočila, da jih je pokosila. Košnja, ki ni sporočila seznama območij, ne obarva *ničesar* — Toolkit ne bo
> predpostavljal, da »je verjetno naredila vse«. Zato lahko območje ostane rdeče, dokler ga košnja res
> ne pokrije.

Vaša izbira vklopa/izklopa se zapomni in znova preveri vsakič, ko se povežete ali zamenjate kosilnico.

> ### ⏳ Zakaj prvo nalaganje traja nekaj trenutkov
> Koledar in Svežina nista ponarejena — bereta vašo **pravo zgodovino košnje iz oblaka
> Lymow**, stran za stranjo, in podrobnosti vsake košnje. Toolkit to naredi tako hitro,
> kot zmore (ena ponovno uporabljena povezava, predpomnjenje, vzporedno nalaganje) in **oba pripravi takoj, ko
> se povežete**, zato sta navadno pripravljena, preden ju odprete. Pravkar končana košnja se prikaže
> takoj. Ob prvem odprtju ali pri počasni internetni povezavi pa pričakujte kratko vrtavko. Če
> Toolkit pustite teči, ostaneta pripravljena.

## 📅 Načrtovalnik

Začnite z **Načrtuj košnjo** na zavihku Pregled ali Koledar.

**Kdaj se začne** *(v2.9.2)*: načrtovana košnja počaka, da baterija doseže raven nadaljevanja **Polnjenje in nadaljevanje**
(**80 %**, ko je Samodejno polnjenje in nadaljevanje izklopljeno), in se ob vklopljenem **Ne moti** začne samo znotraj ur **Čas začetka – Čas konca**
— ne glede na to, ali je Samodejno polnjenje in nadaljevanje vklopljeno ali izklopljeno *(v2.12)*. Ko je Ne moti izklopljeno, se lahko začne ob kateri koli uri.
Če teh ur za tisti dan zmanjka, se košnja **preskoči** in o tem ste obveščeni (dnevnik dogodkov in obvestilo na telefon).
Začetek, na katerega se kosilnica ne odzove, se poskusi znova.

**Vrstni red območij** *(v2.9.2)*: **Izberite območja…** našteje vaša območja v **Vrstni red košnje**, v katerem jih označite; območje povlecite, da ga premaknete.
Območja na drugih shranjenih zemljevidih se kosijo zemljevid za zemljevidom, v vrstnem redu, v katerem se posamezni zemljevid prvič pojavi.

### Pravila ponavljanja

- **Enkrat (datum)**, **Tedensko (dnevi)** ali **Sodi dnevi** / **Lihi dnevi**.
- **Več košenj istega dne**, ki tečejo **ena za drugo** — naslednja se začne, ko se
  prejšnja konča. (Dolžine košnje ni mogoče vnaprej vedeti, zato je veriženje edini
  pravilen način za to.)

### Nastavitve po opravilih

Vsako načrtovano opravilo ima lahko svojo višino košnje, hitrost košnje, hitrost rezil, vzorec, razmik,
kroge po obodu in smer, nastavitve ovir in kanalov, kot košnje ter nastavitve
šahovnice — ali pa preprosto uporabi vaše shranjene nastavitve. Glejte
**[Razlaga nastavitev košnje](Cutting-Settings-Explained-sl)**.

> ⚠️ **Preverite hitrost rezil pri urnikih, ustvarjenih pred v1.45.2.** Seznam hitrosti rezil je tu uporabljal
> starejše številčenje, zato je izbira **Moč** dejansko načrtovala **Eko**, **Turbo** pa
> **Standardno**. To je popravljeno — vendar urnika, shranjenega s starim seznamom, ni mogoče ločiti od
> pravilnega, zato kaže Eko ali Standardno, dokler opravila ne odprete in hitrosti znova ne izberete.

### Prijetne podrobnosti

- **Ob vsaki košnji zavrtite kot košnje** za vrednost, ki jo izberete (1–179°, prej fiksno 30°), da
  ne nastanejo vsakič povsem enaki pasovi — bolje za trato in manj opazna obraba.
- **Načrtujte na več zemljevidih** v enem samem opravilu.
- **Preskoči** posamezno ponovitev ali **Izbriši** celotno serijo.
- Načrtovano košnjo, ki teče, je mogoče **varno ustaviti** — najprej se vrne na postajo, kadar je to
  pravilno.

### Pozna tudi vaše urnike iz uradne aplikacije

Toolkit **prebere urnike, ki ste jih ustvarili v uradni aplikaciji Lymow**, jih prikaže v
koledarju, **vas opozori, ko se kateri prekriva s košnjo Toolkita**, in lahko urnik uradne aplikacije
za vas **izbriše**. Tako se izognete klasični težavi, ko se dva načrtovalnika borita za isto
kosilnico.

*(v2.9.2)* Tečejo na sami kosilnici, zato pravila Toolkita (polnjenje, ure) zanje ne veljajo — koledar to
pove. Odprite enega in pritisnite **✎ Uredi v Toolkitu**: ko shranite, postane urnik Toolkita in se odstrani iz
aplikacije Lymow. Toolkit pri kosilnici preveri, da je bil odstranjen, zato nikoli ne teče dvakrat; če kosilnica tega ne potrdi,
ostane vaša kopija v Toolkitu izklopljena in o tem ste obveščeni. Vsako območje se kosi s svojimi shranjenimi nastavitvami košnje.

*(v2.8.1)* Ob odprtju koledarja jih znova prebere s kosilnice, vrstica pod koledarjem pa pove, kdaj so bili
nazadnje prebrani (**📱 Urniki uradne aplikacije: prebrani s kosilnice pred 2 min**). **Prekliči košnje, ki jih ni začel
Toolkit** (Opozorila in napake) nikoli ne prekliče košnje, ki jo je začel kateri od teh urnikov — glejte
**[Varnostna varovala](Safety-Guards-and-Auto-Recovery-sl)**.

## 🔁 Kosi znova

Pri kateri koli košnji v koledarju **Kosi znova** ista območja ponovno pokosi **takoj** ali pa
odpre načrtovalnik, **vnaprej izpolnjen** z območji in nastavitvami te košnje.

## Odpravljanje težav z urniki

**Načrtovana košnja se ni izvedla.** Po verjetnosti:

1. **Toolkit takrat ni tekel** — računalnik izklopljen, v stanju spanja, storitev ustavljena ali
   vsebnik ne teče. To je daleč najpogostejši vzrok.
2. **Časovni pas.** Urniki se sprožijo ob **lokalnem** času, nastavljenem v **Nastavitve → Časovni pas** — od v1.45.0
   v svojem razdelku, ki ga je vredno preveriti najprej. Ta pas določa tudi, **pod kateri dan** je vsaka
   košnja vpisana v tem koledarju; pred v1.45.0 je uporabljal pas brskalnika, zato se je
   pozna večerna košnja lahko prikazala na napačen dan.
3. **Kosilnica se ni mogla začeti** — na postaji z napako, prazna baterija ali izklopljena »Košnja v dežju«
   med dežjem. Preverite **Dnevnik dogodkov** v **[Napredni podatki](Advanced-Data-Tab-sl)**.
4. **Prejšnje opravilo istega dne se še ni končalo** — verižena opravila počakajo na prejšnje.
5. **Spor za povezavo** — če je uradna aplikacija ali druga namestitev Toolkita zasedala
   edino dovoljeno povezavo vašega računa. Glejte **[Odpravljanje težav](Troubleshooting-sl)**.

**Dnevnik dogodkov** v preprostem jeziku zabeleži, kaj se je zgodilo, in je pravo mesto, kjer najprej
pogledate.
