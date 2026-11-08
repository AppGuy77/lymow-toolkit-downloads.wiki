🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt) · [🇨🇳 简体中文](Cutting-Settings-Explained-zh) · [🇵🇱 Polski](Cutting-Settings-Explained-pl) · [🇭🇷 Hrvatski](Cutting-Settings-Explained-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Cutting-Settings-Explained-nb) · [🇲🇾 Bahasa Melayu](Cutting-Settings-Explained-ms) · [🇮🇳 தமிழ்](Cutting-Settings-Explained-ta)

# Razlaga nastavitev košnje

Odprite **Nastavitve košnje** z zemljevida na **[zavihku Pregled](Overview-Tab-sl)**. Vse so drsniki (enostavno na telefonu), s **predogledom kota košnje v živo**, ki med vlečenjem riše proge košnje na vaših območjih.

En gumb **Shrani** shrani, kar ste spremenili, vaše izbire pa so **zapomnjene** — ne skočijo nazaj na stare vrednosti in preživijo tudi nov brskalnik.

**Pogled tabele** *(v2.13)*: stikalo **Obrazec / Tabela** na vrhu prikaže vsako območje kot vrstico in vsako nastavitev kot stolpec, z vrstico **Vsa območja** na vrhu. Spremenite celice, ki jih želite, in pritisnite Shrani — vsaka spremenjena celica gre v svoje območje, sprememba v vrstici Vsa območja pa v vsa območja. Lastna vrednost območja je označena zeleno, neshranjena celica oranžno. Tapnite ime stolpca (na telefonu ime nastavitve), da območja razvrstite po njem, ali povlecite območje za ročico **⇅** (vrstni red prikaza; ne spremeni vrstnega reda, v katerem kosilnica kosi). Postavite kazalec na ime območja ali ga tapnite, da vidite njegove linije košnje; med tipkanjem kota mu sledijo *(v2.14.5)*.

> **Nič od tega ne spremeni košnje, ki že poteka.** *(v1.47.1)* Kosilnica te nastavitve shrani
> in jih uporabi od **naslednje** košnje — tako deluje naprava, to ni omejitev
> Toolkita. Če želite drugačno nastavitev preizkusiti na travi, ki jo kosite zdaj: ustavite košnjo, shranite in
> jo znova začnite. Prejšnje različice so imele gumb **Uporabi na kosilnici**, ki je namigoval drugače; ta je bil
> odstranjen, skupaj z delitvijo na nastavitve »v živo« in »zemljevida«.

---

## 🔑 Edino pravilo, ki odloča, kam gre nastavitev

> **Nič ni izbrano → nastavitve so GLOBALNE, za vsa območja.**
> **Območja so izbrana na zemljevidu → samo vrednosti, ki se RAZLIKUJEJO od globalnih, postanejo nastavitve po meri
> teh območij.** Vse drugo še naprej sledi globalnim.

To je isto pravilo, kot ga uporablja uradna aplikacija. Velja za višino, hitrost, kot, vzorec, križno košnjo, razmik, obod in nastavitve ovir.

**Izbranih je več območij — vsako obdrži svoje** *(v2.8.5)*: pri vsaki nastavitvi piše **Po meri** (lastna nastavitev območja, shranjena na kosilnici), **Globalno** (območje sledi globalni) ali **Mešano** (izbrana območja se razlikujejo — vsako obdrži svojo, dokler te nastavitve ne spremenite). **↺ Uporabi globalno** eno nastavitev izbranih območij vrne na globalno; prej vpraša.

**Shrani vpraša eno stvar** *(v2.10.3)*: ko so izbrana območja — **Izbrana območja** (nastavitve dobijo samo ta območja) ali **Vsa območja** (vsako območje dobi nastavitve, ki ste jih spremenili, tudi območje, ki je imelo za katero od njih svojo vrednost; njegove druge lastne nastavitve ostanejo). Ko ni izbrano nič, Shrani brez vprašanja gre v vsa območja. Zapišejo se samo nastavitve, ki ste jih spremenili, odgovor kosilnice pa se prebere nazaj.

**Kar spremenite, ostane, kot ste nastavili** *(v2.12.1)*: plošča se pogosto osveži — novo poročilo kosilnice, nova izbira — in nikoli ne prepiše kontrolnika, ki ga urejate; drugi kontrolniki še naprej sledijo kosilnici. Vašo spremembo opusti samo Shrani ali ponovno nalaganje strani. Shranjevanje **Vsa območja** se s kosilnico potrdi območje za območjem, plošča pa novo vrednost prikaže takoj.

**Košnja s spremembami, ki jih niste shranili** *(v2.10.3)* vpraša **Kosi s spremembami** (samo ta košnja — vaše shranjene nastavitve se po njej vrnejo), **Kosi po shranjenem** (vaše spremembe ostanejo neshranjene), **Shrani v izbrana območja in kosi** (samo ko so izbrana območja) ali **Shrani v vsa območja in kosi**, zadnja vrstica pa navede območja, ki jih bo pokosila. Shranjevanje nikoli ne spremeni, katera območja se kosijo: vsa območja se kosijo samo, ko ni izbrano nobeno. Ko ni nič neshranjenega, Kosi preprosto vpraša **Začnem košnjo?** in vsako območje kosi s svojimi shranjenimi nastavitvami.

**Nastavitve območij na kosilnici so resnica** *(v2.8.5)*. Toolkit in uradna aplikacija bereta in pišeta isto globalno konfiguracijo in konfiguracije po območjih na kosilnici. Sprememba v uradni aplikaciji se v Toolkitu prikaže sama, ko kosilnica naslednjič pošlje svoj zemljevid — opozorila o »neujemanju« ni več. Sprememba, ki čaka na zasedeno kosilnico, se hrani, dokler je kosilnica ne sprejme. **Hitrost rezil** se na kosilnici shrani za vsako območje posebej in se med košnjo ne spreminja.

Območja z različnimi nastavitvami se **pokosijo skupaj v eni vožnji** — vsako območje nosi svoje nastavitve na kosilnici, zato vožnje ni treba deliti.

Nastavitve po območjih so ✅ **shranjene na kosilnici**: razmik poti, vzorec, kot križne košnje, vrstni red košnje, krogi in smer oboda, krogi ob prepovedanih območjih, zaznavanje ovir, sledenje robu, zunanje praznjenje, višina košnje, hitrost košnje in hitrost rezil se vse shranijo v območje, ki ste ga izbrali. Območja, ki jih niste prilagodili, sledijo vašim globalnim nastavitvam in se spreminjajo z njimi. **Preglej konfiguracijo zemljevida (razmik poti itd.)** (Napredni podatki → Pregled polj firmwara) za vsako območje navede, kaj hrani samo in s čim bo kosilo.

---

## Nastavitve košnje ✅

To so prave nastavitve kosilnice, zato jih vidi tudi uradna aplikacija Lymow. Vse se uporabijo od vaše naslednje košnje.

| Nastavitev | Opombe |
|---|---|
| **Višina košnje** | Višina rezalnega sklopa. |
| **Hitrost košnje** | Kako hitro vozi med košnjo. |
| **Razmik poti** | **25 / 30 / 35 cm** — vrednosti, ki jih kosilnica sprejme. |
| **Hitrost rezil** | **Eko · Standardno · Moč · Turbo**, prikazano kot štirje gumbi z označeno vašo nastavitvijo *(v1.47.1)* — glejte spodaj. |

**Vožnja po kanalu** je na dnu plošče pod lastnim naslovom: **Višina sklopa v kanalu**, **Zaznavanje ovir v kanalu** (privzeto **Pametno**) in **Dvigni vsesmerna kolesa na kanalih**. Te nastavitve določajo same kanale, zato veljajo za celotno napravo — uporabijo se ne glede na to, ali imate izbrana območja ali ne. Toolkit jih shrani in **znova uporabi ob vsakem začetku košnje**, zato se ne morejo neopazno vrniti na privzete vrednosti kosilnice.

### Hitrost rezil je stopnja, ne število vrtljajev

Kosilnica sprejme **štiri stopnje rezil** — **Eko**, **Standardno**, **Moč** in **Turbo**. Od v1.47.1 so to štirje gumbi čez ploščo, pri čemer je označen tisti, ki ga imate nastavljenega, tako da hitrost rezil vidite, ne da bi kar koli odprli.

Toolkit namenoma prikazuje samo imena. Prejšnje različice so ponujale število vrtljajev (3000–6000), ki ga je kosilnica omejila na svoj največji — kar je pomenilo, da so rezila **ves čas tekla na Turbo**, ne glede na to, kaj ste nastavili. To je popravljeno; če ste v stari različici nastavili število vrtljajev, se pretvori v ustrezno stopnjo.

(**Izmerjeni** vrtljaji, s katerimi se rezilo dejansko vrti, so ločeno, pravo branje — najdete jih v diagnostiki zavihka **[Napredni podatki](Advanced-Data-Tab-sl)**.)

### Hitrost rezil po območjih ✅

Stopnjo rezil lahko nastavite **za vsako območje**, ki se shrani na kosilnici skupaj z drugimi nastavitvami tega območja, pripravljena za naslednjo košnjo tega območja.

---

## Nastavitve zemljevida ✅ *(shranjene v zemljevid, ko ni izbrano nobeno območje)*

Te se zapišejo v sam zemljevid, na enako previden način, kot to naredi uradna aplikacija:

> **Kosilnica mora mirovati** in **zapiše se samo to, kar ste spremenili** (preberi-združi-zapiši) — zato
> shranjevanje ene nastavitve ne more po nesreči ponastaviti drugih.

| Nastavitev | Možnosti |
|---|---|
| **Kot košnje** | **Optimizirano** ali stalen kot 0–180° — tudi z vklopljeno križno košnjo (v2.12.0) |
| **Kot križne košnje** | Kot križanja, ki ga uporablja Šahovnica, glede na prvi prehod |
| **Barva križne košnje** | Barva, s katero zemljevid pobarva križni prehod (v1.47) |
| **Prosojnost barve** | Kako prosojna je ta barva (20–100 %), da lahko primerjate oba prehoda (v1.47) |
| **Razmik poti** | **25 / 30 / 35 cm** (vrednosti, ki jih kosilnica sprejme) |
| **Vrstni red košnje** | **Najprej notranjost**, **Najprej obod** ali **Samo notranjost** |
| **Krogi po obodu** | Koliko krogov ob robu |
| **Smer oboda** | **V smeri urinega kazalca**, **V nasprotni smeri urinega kazalca** ali **Naključno** |
| **Krogi ob meji prepovedanega** | Krogi okoli prepovedanih območij |
| **Izogibanje oviram** | **Brez**, **Samo dotik**, **Pametno** ali **Pametno (med vožnjo se izogiba plevelu)** |
| **Zaznavanje ovir na obodu** | **Brez**, **Samo dotik** ali **Pametno** |
| **Natančno sledenje robu** | Vklop/izklop |
| **Onemogoči zunanje praznjenje** | Vklop/izklop |

**Vsaka od teh nastavitev se po zapisu potrdi na kosilnici** — tudi nastavitve, nastavljene na »izklopljeno« ali ničelno vrednost. To je pomembno: te so se prej na poti do kosilnice tiho izgubile, zato je bilo videti, da se je izbira »Najprej obod« (ali izklop česa) shranila, a se dejansko nikoli ni uporabila. Če zapis ni potrjen, vam Toolkit to pove, namesto da bi trdil, da je uspelo.

---

## 🎨 Vzorec košnje ✅

| Vzorec | Kaj naredi |
|---|---|
| **Cikcak** | Običajna vožnja sem in tja. |
| **Šahovnica (križna košnja)** | Križna košnja / šahovnica — dva prehoda, ki se križata pod izbranim kotom križanja. |
| **Prilagodljivi cikcak** | Cikcak, ki se prilagodi obliki območja. |

Vzorec šahovnice se pošlje z natanko tisto kombinacijo nastavitev, ki jo kosilnica potrebuje, da pravilno opravi oba prehoda, ki se križata — preverjeno na pravi napravi. Če vam Šahovnica prej nikoli ni delovala, je to razlog.

### Kaj je pokril križni prehod *(v1.47)*

Križna košnja pokosi isto območje **dvakrat, v dveh smereh**. Oba prehoda sta bila prej pobarvana z isto zeleno, zato ni bilo mogoče ugotoviti, ali je drugi prehod izpustil kakšen pas.

Križni prehod je zdaj pobarvan s **svojo barvo** — privzeto oranžno — čez prvega. Kjer ga še ni dosegel, je spodaj še vedno prikazano kot pokošeno, zato izpuščeno mesto izstopa, dokler je še vredno kaj ukreniti.

Barva in **Prosojnost barve** (kako prosojna je) sta tik ob potrditvenem polju **Križna košnja**, tukaj in na plošči večkratne košnje. To je ena nastavitev: spremenite jo na enem mestu in drugo ji sledi. Zmanjšajte **Prosojnost barve**, da skozi drugi prehod vidite prvega in ju primerjate.

Obe barvi ostaneta na zemljevidu tudi po košnji — po dokončani košnji, preklicani košnji in vrnitvi na postajo. Začetek nove košnje počisti barvo **samo za območja, ki jih bo ta košnja dejansko pokosila**; vse drugo ostane, kot ste pustili. Gumb 🗑️ še vedno počisti vse za to kosilnico.

> **Popravljeno v v1.47.1:** v v1.47.0 se je ta barva lahko pojavila pri košnji, ki **ni** bila križna košnja —
> zemljevid je med košnjo barval zeleno, nato pa del za napravo prebarval oranžno. Navadno
> mejo med prehodoma (iz notranjosti na kroge po obodu ali premik na naslednje
> območje) je obravnaval kot začetek križnega prehoda. Barva križanja se zdaj uporablja samo tam, kjer je območje
> dejansko nastavljeno na križno košnjo. Če imate zaradi tega oranžno barvo, se počisti sama, ko posodobite — vaša
> pokritost ni prizadeta.

---

## ⧉ Večkratna košnja (nadoknadna) 🧰

Za visoko ali preraslo travo — ista območja pokosite večkrat v eni vožnji in travo znižujete postopoma, namesto da bi jo posneli do tal. Vse podrobnosti so na strani **[zavihka Pregled](Overview-Tab-sl)**.

**Vsak prehod ima svoje tri nastavitve:**

| Na prehod | |
|---|---|
| **Višina košnje** | kako nizko gre ta prehod |
| **Hitrost košnje** | počasneje bolje kosi gosto travo in je nežnejše do motorja rezil |
| **Hitrost rezil** | Eko / Standardno / Moč / Turbo za ta prehod |
| **Razmik poti** | kako narazen ta prehod polaga svoje linije (25/30/35 cm) — na začetku širše, da odstranite večino, na koncu tesneje |

Tako lahko vožnja z dvema prehodoma prvi prehod počasi opravi na Turbo in 4" (približno 10 cm), nato pa konča hitreje in tiše na 2" (približno 5 cm). Vaše običajne nastavitve se samodejno vrnejo, ko se vožnja konča.

**Območja, večja od enega polnjenja, delujejo.** Če se baterija izprazni sredi prehoda, se kosilnica vrne na postajo, se napolni in ta prehod dokonča sama (njeno vedenje Polnjenje in nadaljevanje) — vožnja se zadrži, naslednji prehod pa se pošlje šele, ko se trenutni prehod res konča. Pregled med čakanjem prikazuje »Večkratna košnja · prehod 1/2 zadržan«. Če je Polnjenje in nadaljevanje na kosilnici izklopljeno, vožnja čaka na postaji, dokler nedokončanega prehoda ne nadaljujete sami.

**Tudi ure Ne moti delujejo** *(v2.13)*. Če se začnejo sredi vožnje, kosilnica zaradi njih parkira z nedokončano košnjo; Toolkit tega opravila ne spreminja, naslednji prehod zadrži do konca teh ur in, če kosilnica nekaj minut po njihovem koncu ne nadaljuje sama, jo pošlje nazaj ven, da dokonča. Dnevnik dogodkov zabeleži, kdaj so se ure začele.

### Križna košnja v prehodu

Nastavite jo **kar na plošči večkratne košnje**, pod Obod (rob) — označite **Dodaj prehod križne košnje (šahovnica)** in izberite:

- **Samo zadnji prehod** — običajna izbira. Redni prehodi travo znižajo; zaključni prehod je križna košnja na vaši končni višini.
- **Samo prvi prehod**
- **Vsak prehod**

Tam nastavite tudi kot križanja. Od v2.12.0 prehod križne košnje obdrži kot prog, ki ste ga izbrali (Optimizirano ali svojega) — kot križanja je glede na ta prvi prehod, tako kot to naredi uradna aplikacija 3.0.10. Vaš običajni vzorec se obnovi, ko se vožnja konča.

**Kot košnje** omogoča, da nekrižni prehodi uporabljajo stalen kot tudi med križno košnjo, **Vsak prehod kosi pod drugim kotom** pa prehode razpre pahljačasto *od* vašega kota (ne od 0°). To polje ni na voljo samo, ko ni ničesar, od česar bi se zasukalo — kot Optimizirano brez prehoda križne košnje.

## 🔄 Prilagodi odmik kota košnje — nikoli dvakrat enakih prog 🧰

Ob **Večkratna košnja** na zavihku Zemljevid je **Prilagodi odmik kota košnje**. Vklopite ga in kosilnica **po vsaki dokončani košnji malo zasuka svoj kot košnje**, tako da nikoli dvakrat zapored ne kosi v isti smeri — rezultat je bolj enakomeren in kolesnice so manj verjetne.

Deluje **po območjih, natanko kot vsaka druga nastavitev košnje**: **izberite območja** na zemljevidu, da ga nastavite samo za ta območja, ali **ne izberite ničesar**, da nastavite **privzeto vrednost za vsa druga območja**. Območje, ki ste ga prilagodili, ima vedno prednost pred privzeto vrednostjo.

- **Zasukaj vsako košnjo za** — za koliko stopinj se zasuka vsaka košnja (**1–179°**). Kot se pri 180° začne znova.
- Območje, nastavljeno na **Optimizirano**, se zasuka od smeri, ki bi jo izbrala kosilnica, tako da se spreminjajo tudi območja s samodejnim kotom.
- Območja s **Šahovnico** in **Prilagodljivim cikcakom** ostanejo nespremenjena — ti vzorci sami izberejo svojo smer.
- **Ponastavi vrtenje** vrne vsako prizadeto območje na njegov prvotni kot; vrtenje se nato nadaljuje od tam.

Deluje **namesto** nadoknadne večkratne košnje, ne skupaj z njo. **[Načrtovalnik](Calendar-and-Scheduling-sl)** ima isto zamisel za ponavljajoče se košnje: **Zasukaj kot košnje ob vsakem zagonu** vam zdaj omogoča, da zasuk izberete za vsako vožnjo (1–179°) namesto stalnih 30°.

## Praktični recepti

**»Trava mi je ušla izpod nadzora.«** Večkratna košnja, 3 prehodi, višine se stopničasto znižujejo (npr. visoko → srednje → vaša običajna višina), označite *Vsak prehod kosi pod drugim kotom*, Obod = *Samo zadnji prehod*.

**»Želim proge, ki v trato ne vtisnejo vzorca.«** Vklopite **Prilagodi odmik kota košnje** na zavihku Zemljevid in izberite, za koliko stopinj naj se zasuka vsaka košnja; za načrtovane košnje pa v **[načrtovalniku](Calendar-and-Scheduling-sl)** uporabite **Zasukaj kot košnje ob vsakem zagonu** z želenim zasukom.

**»Eno območje je grobo, drugo je za razstavo.«** Izberite grobo območje → nastavite višjo višino košnje, rezila na Moč, širši razmik → Shrani → **Izbrana območja**. Izberite drugo območje → nastavite svoje običajne nastavitve → Shrani → **Izbrana območja**. Obe območji se pokosita v eni vožnji, vsako s svojimi nastavitvami.

**»Ob robu posname travo do tal.«** Poskusite izklopiti **Natančno sledenje robu** in manj krogov po obodu ter preverite višino košnje prav v tem območju.

**»Videz šahovnice se ne pokaže.«** **Vzorec košnje** = **Šahovnica (križna košnja)** in nastavite **kot križne košnje**, ki se jasno razlikuje od glavnega kota košnje (najbolje je videti pri razliki 45–90°).


## V predogledih se pokaže vzorec, ki ga nikoli niste izbrali?

Kosilnica obdrži svoje nastavitve, dokler jih nekaj ne prepiše — zato je križna košnja, ki ste jo nastavili davno (v Toolkitu ali uradni aplikaciji), lahko še vedno SHRANJENA na kosilnici, čeprav je v Toolkitu nič ne izbira. Od v1.51.1 predogledi in polje vzorca to shranjeno stanje pošteno prikažejo. Da ga počistite: odznačite vsa območja, odprite Parametri košnje, izberite **Cikcak**, **Shrani** — kosilnica se prepiše in vsak predogled postane čist, trajno.
