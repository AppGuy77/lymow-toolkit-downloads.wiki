🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt)

# Bezpečnostné ochrany a automatické obnovenie

🧰 **Iba Toolkit.** Beží na pozadí, sleduje **stav** kosačky aj jej **kódy chýb a upozornení**
a automaticky zasiahne — pozastaví kosenie, keď sa podmienky zhoršia, a vymaže chyby a pokračuje,
keď ide o každodenné falošné poplachy.

Všetko sa nastavuje v **[Nastaveniach](Settings-Tab-sk)**. Každá možnosť má po prejdení myšou **?**
vysvetlenie v zrozumiteľnej reči a každú časť možno zapnúť alebo vypnúť samostatne.

> ### ⚠️ Prečítajte si to skôr, než sa na čokoľvek z toho spoľahnete
> - **Funguje to len kým Toolkit beží.** Práve preto je dôležitá vždy zapnutá služba na
>   pozadí. Toolkit vypnutý = žiadne ochrany.
> - **Nie je to náhrada za dohľad.** Nič z tohto nerobí kosačku bezpečnou na ponechanie
>   v blízkosti ľudí, zvierat alebo rúk. Pozrite **[Bezpečnosť a vyhlásenie](Safety-and-Disclaimer-sk)**.
> - **Posledné slovo má stále vlastný firmvér kosačky.** Odmietne sa pohnúť, kým pretrváva
>   skutočné nebezpečenstvo — napríklad keď je zdvihnutá alebo naklonená — bez ohľadu na to, čo
>   Toolkit žiada. A tak to má presne byť.

---

## Každý bezpečnostný systém stojí na vlastnom prepínači

*(v1.55)* Existujú tri nezávislé systémy a vypnutie jedného nikdy nevypne iný:

| Systém | Kde | Čo robí |
|---|---|---|
| **Bezpečnostná automatická pauza** | Nastavenia → Varovania a chyby | Zastaví kosačku, keď sa objaví porucha alebo odpor, kým ešte ide |
| **Automaticky vymazať poruchy a pokračovať** | Nastavenia → Varovania a chyby | Vymaže chybu, počká, pokračuje, overí, až **Pokusy** krát |
| **Strážca presnosti RTK** a **strážca spojenia RTK** | Karta Mapa | Pozastavia, keď sa fix alebo rádiové spojenie zhorší, pokračujú, keď sa obnoví |

Nastavenie, ktoré potrebuje iný prepínač, je **sivé, kým ten prepínač nie je zapnutý, na tej istej obrazovke**, a inak ho Toolkit odmietne zapnúť. Pred v1.55 hlavný prepínač vo Varovania a chyby potichu vypínal všetky ostatné, keď bol vypnutý.

## Každá porucha sa reštartuje, ak ju nevylúčite

*(v1.55)* V **Nastavenia → Varovania a chyby** pokrývajú každú poruchu jeden prepínač (**Automaticky vymazať poruchy a pokračovať**), jedno číslo **Pokusy** (1 až 100 – žiadne „navždy“ neexistuje) a jedno **Čakať pred reštartom**. Zoznam porúch zobrazuje **každý kód, ktorý kosačka môže nahlásiť**, zoskupený podľa časti stroja, z ktorej pochádza – **Nôž a kosenie, Pohon a kolesá, Uviaznutie / prešmyk / prekážky, Stanica / nabíjanie / batéria, Navigácia a trasa, RTK a polohovanie, Senzory a kamera, Interné, Ostatné** – a každý sa reštartuje, ak ho tam nevypnete. Riadok môže mať vlastný počet pokusov namiesto globálneho, takže náraz nárazníka môže skúsiť tucetkrát, kým mŕtva kamera dostane jeden.

**Chyba, ktorá je VYPNUTÁ, sa neignoruje.** Kosačka aj tak zastaví, aj tak dostanete upozornenie
a aj tak sa to zapíše do Denníka udalostí. Toolkit ju len za vás nereštartuje — čo je presne to,
ako sa kosačka správa bez nainštalovaného Toolkitu.

### Predvolene zapnuté

*(v1.55)* **Všetko**, okrem zastavenia, ktoré nehlási vôbec žiadny kód poruchy („Zastavené, žiadny kód poruchy nenahlásený“ pod Interné), ktoré začína vylúčené, lebo nie je čo dohľadať. Ak ste pred v1.55 nastavili jednotlivé poruchy, vaše počty pokusov sa preniesli ako prepísania pre riadok.

### Chyby, ktoré vždy vyžadujú vás

**Zdvihnutá, zdvihnutie blokované, nebezpečný svah, nadmerný náklon, mimo hraníc a dve bezpečnostné varovania nožov.** Kým je niektorá z nich aktívna, Toolkit kosačke neposiela **vôbec nič** – nevymaže chybu, nereštartuje ju, ani ju nepozastaví. Firmvér zastavil z dobrého dôvodu a zdvihnutá kosačka, ktorá sa reštartuje, znamená točiace sa nože tam, kde sú ruky. Sú uvedené pod **Bezpečnostne kritické**, zamknuté, aby ste presne videli, ktoré poruchy sú vaše.

### Ako reštart funguje

Toolkit **vymaže chybu**, počká váš odpočet **Čakať pred reštartom**, odošle **Pokračovať**
a opakuje to až do vlastného počtu danej chyby, kým to nevzdá a neupozorní vás. Upozornenia
pomenúvajú konkrétnu chybu — napr. *„Strata signálu kamery (#32)“*.

Reštart nedokáže odstrániť skutočnú chybu nasilu. Ak je príčina stále prítomná, kosačka jednoducho
znova zastaví — a práve na to slúži počet opakovaní.

**Pokračovanie sa potvrdzuje, nepredpokladá** (v1.45.0). Odoslať príkaz a nahlásiť úspech nie je
to isté ako pohyb kosačky — pred verziou v1.45.0 Toolkit robil to prvé a po zdvihnutom kosiacom
mechanizme sa naozaj znova rozbehla len asi jedna kosačka zo štyroch. Teraz sleduje vlastný stav
kosačky a **posiela príkaz znova, kým kosačka naozaj nepracuje**, a potom zaznamená výsledok do
denníka udalostí: **`resume_confirmed`** s počtom pokusov, ktoré si to vyžiadalo, alebo
**`resume_not_confirmed`** so stavom, v ktorom kosačka uviazla. Ak sa vaša kosačka nereštartuje,
práve túto druhú položku treba hľadať — a oplatí sa ju priložiť, ak to nahlasujete.

### Čo sa presunulo vo verzii v1.46

Tieto mali vlastné políčka a teraz sú nastavením v riadku vlastnej chyby. Vaše doterajšie voľby sa
preniesli.

| Bolo | Teraz |
|---|---|
| Zahrnúť upozornenia nožov do sledovania | Riadky W#11 / W#12 / W#13 / W#32 v časti **Nože a kosenie** |
| Automaticky vymazať zaseknutie nárazníka (E44) + Max. počet pokusov o vymazanie E44 | Riadok **Nárazník zaseknutý (#44)** v časti Prekážky a nárazník |
| Max. počet pokusov o reštart (jeden strop pre všetko) | Vlastný počet každej chyby |
| Pri slabej batérii (#31) návrat do stanice | Riadok **Slabá batéria (#31)** — vracia sa nabíjať, takže nemá počet opakovaní |

**Prehriatie motora (#2)** a **Prehriatie nožov (W#11)** sa pred verziou v1.46 opakovali ako
čokoľvek iné a teraz čakajú na vás, kým ich nezapnete.

### Obnovenie po chybe RTK

*(v1.55)* Vlastné **chyby** RTK a polohovania firmvéru sú riadky pod **RTK a polohovanie** v zozname porúch, reštartované, ak nie sú vylúčené, ako všetko ostatné. Čo je na nich zvláštne, sa nemení: zlý fix je stav, nie udalosť, takže Toolkit pred každým pokusom čaká, kým sa fix vráti a **zostane**, a zadržaný pokus nič nestojí. To je niečo iné ako strážcovia presnosti a spojenia nižšie – tí sledujú meranú kvalitu a pozastavia, kým sa **neobnoví**, bez akéhokoľvek počítania.

## 🛟 Zdvihnutie mechanizmu na vyslobodenie

Kosačka zaborená v hustej tráve zvyčajne hlási **zablokovanie nožov**; kosačka uviaznutá na teréne
hlási **uviaznutie** alebo **preklz kolesa**. V oboch prípadoch zvyčajne stačí na vyslobodenie
zdvihnúť kosiaci mechanizmus.

So zapnutou možnosťou sa obnovenie zmení na: **vymazať chybu → zdvihnúť mechanizmus na najvyššie
nastavenie → pokračovať**. Potom sa vráti na vašu bežnú výšku, len čo kosačka kosila **čisto** po
vami nastavený čas — každá nová chyba tento čas reštartuje, takže sa mechanizmus nikdy nespustí
rovno späť do miesta, ktoré ho zablokovalo.

| Nastavenie | |
|---|---|
| **Zdvihnúť mechanizmus pri uviaznutí** | Zap./vyp. — **predvolene vypnuté**, keďže mení výšku kosenia na vašom trávniku |
| **Pokusy o zdvihnutie mechanizmu** | 1–5, predvolene **2** |
| **Návrat na bežnú výšku po** | Sekundy čistého kosenia, predvolene **90** |

- Používa sa **len** pri chybách zablokovania / uviaznutia / preklzu. Chyba nárazníka, batérie, GPS
  alebo kamery mechanizmus nikdy nezdvihne — vyššie nastavený mechanizmus žiadnu z nich neopraví.
- **Obmedzené zámerne.** Keď sa vaše pokusy vyčerpajú, Toolkit sa zastaví, kosačku nechá pozastavenú
  a upozorní vás. Nôž, ktorý je naozaj zablokovaný, alebo kosačka naozaj uviaznutá aj pri maximálnej
  výške, sa nesmú opakovať donekonečna.
- Výška sa **vždy vráti späť** — vrátane prípadu, keď sa kosenie skončí, keď ho zrušíte alebo keď sa
  Toolkit reštartuje uprostred záchrany. Nikdy nezostane zdvihnutá.
- Každé zdvihnutie a návrat sa zapíšu do **Denníka udalostí** s výškami a číslom pokusu.

## Odpor nožov — zablokovanie, uviaznutie, nadprúd, prehriatie

Zachytí zápasiaci alebo zastavený nôž **aj keď kosačka stále hlási, že „Kosí“**. Kosačku pozastaví
a obnoví ju s rovnakými nastaveniami ako vyššie.

Práve toto zachráni motor nožov pred uvarením v mokrej, hustej tráve.

## Zaseknutie nárazníka (chyba 44 / „E44“)

Najbežnejší **falošný poplach** na týchto strojoch. Keď je zapnuté, Toolkit ho **vymaže a pokračuje**
a opakuje to každých pár sekúnd — nastavíte si počet pokusov, alebo neobmedzene.

Od verzie v1.45.0 najprv vyčká **Čakať pred reštartom (sekundy)**, ako každá iná chyba. Predtým sa
vymazal okamžite bez ohľadu na to, čo ste tam nastavili, čo pôsobilo, akoby nastavenie nefungovalo.

## Uviaznutie / odpor („Vyslobodzuje sa“)

Pozastaví kosačku, keď zápasí o vlastné vyslobodenie, namiesto toho, aby ju nechala drieť ďalej.

*(v1.56.4)* **„Escaping" je vlastný manéver kosačky**, takže ju Toolkit už nepozastaví vo chvíli, keď sa začne. Keď kosačka do niečoho narazí a cúvne, aby sa vyslobodila, dostane **30 sekúnd** na to, aby sa dostala von sama, než ju pravidlo odporu pozastaví — rovnako, ako to robí oficiálna aplikácia. Kosačka, ktorá je aj potom stále uviaznutá, alebo ktorá hlási skutočný kód uviaznutia či zaseknutia, sa pozastaví okamžite ako predtým. Práve to stálo za „náhodnými pauzami, ktoré si neviem vysvetliť", najčastejšie tam, kde je RTK signál slabý a kosačka sa viac odchyľuje a prešmykuje: prerušiť tento manéver hneď na začiatku mohlo nechať kosačku stáť bez zobrazenej chyby a bez oznámenia z aplikácie Lymow. Protokol udalostí zaznamenáva každý manéver — „vyslobodzuje sa", potom buď kosačku, ktorá sa uvoľní, alebo pauzu — a pri každej pauze, ktorú Toolkit odošle, pomenuje, čo kosačku pozastavilo (pauza bez dôvodu Toolkitu je pomenovaná ako oficiálna aplikácia, Home Assistant alebo druhý Toolkit na tom istom účte). Opustenie diaľkového ovládania už nepozastaví kosenie, ktoré nikdy pod diaľkovým ovládaním nebolo.

## 🛰 Ochrana presnosti RTK

Pozastaví kosenie, keď sa **zhorší kvalita polohy** — zlý výhľad na oblohu, uplávaný fix — a pokračuje,
keď sa zotaví, aby nekosila, kým si nie je istá, kde je.

Vyberáte si spúšťače:

- posúvač **„horšie ako“ presnosť**
- **pozastaviť pri fixe Float**
- **pauza pri Bez fixu** (vôbec žiadny satelitný fix, alebo len prosté GPS s presnosťou na metre). Posudzuje sa z dvoch údajov: z príznaku polohovania kosačky a z vlastného stavu RTK prijímača, na ktorý sa strážca pýta každých pár sekúnd — čerstvý údaj Fixed alebo Float z prijímača sa počíta ako fix, pretože samotný príznak ukazuje Jednobodová 5 až 30 sekúnd po každom odchode z nabíjacej stanice, kým prijímač zostáva na Fixed s centimetrovou presnosťou (v1.56.3)

*(v1.55)* **Pauza pri Float funguje podľa skutočných hodnôt kvality fixu kosačky.** Skoršie verzie čítali Float fix ako „RTK fixed“ (kosačka hlási 0 = bez signálu, 1 = jednobodový, 2 = RTK Float, 3 = RTK Fixed), takže pravidlo pre Float sa nikdy nemohlo spustiť a každá obrazovka zobrazovala Float fix zelenou. Float fix sa teraz všade zobrazuje ako Float, oranžovou. Strážca tiež hlási, čo urobil: pauza, ktorú kosačka ignoruje, sa zapíše ako `rtk_pause_unconfirmed`, a Float alebo Bez fixu vnútri tolerančného polomeru stanice ako `rtk_guard_blocked` s dôvodom. Kým je strážca aktívny, kosačka sa sleduje každých 5 sekúnd.

Prahy možno nastaviť **pre jednotlivé zóny alebo prechody** — prísne vedľa cesty, voľne na otvorenom
poli — s **tolerančným polomerom okolo stanice**, kde sa kontrola preskočí (fix je hneď pri stanici
zvyčajne slabý a bez tolerancie by kosačka nikdy nemohla odísť). Pozrite
**[Teplotné mapy RTK a spojenia](RTK-and-Link-Heat-Maps-sk)**.

Každé pozastavenie a pokračovanie sa **zaznamená s miestom a presnosťou** v danom čase.

## 📡 Ochrana spojenia RTK

**Samostatná, nezávislá** ochrana, ktorá pozastaví kosenie v okamihu, keď **vypadne rádiové spojenie
medzi základňou RTK a kosačkou**.

Toto je porucha, pri ktorej kosačka prestane prijímať korekcie a **uplýva mimo hraníc**, a je to iný
problém než slabý satelitný fix — preto je to iná ochrana.

- **Pozastaví na mieste**, počká a **automaticky pokračuje**, len čo je spojenie stabilne späť.
- Zámerne sa **nevráti automaticky do stanice**, pretože dokovanie tiež potrebuje spojenie.
- Voliteľné: *pozastaviť aj vtedy, keď je spojenie len slabé*, nielen úplne vypadnuté.
- **Pre jednotlivé zóny a prechody:** hluché miesta LoRa kopírujú terén a v mnohých z nich sa kosačka
  dobre orientuje kamerou — takže každú zónu alebo prechod možno nastaviť na **pozastaviť ako obvykle**,
  **iba pri úplnom výpadku** (slabé spojenie tam ignorovať) alebo **tu nikdy nepozastavovať**. Tam, kde
  sa prekrývajú, vyhráva najprísnejšie a nastavenie pre zónu môže byť vždy len voľnejšie než vaše
  globálne.
- **Preskočiť pri stanici:** stanica v garáži alebo stodole je trvalé hluché miesto; ochrane môžete
  povedať, aby kosačku nechala na pokoji v nastavenej vzdialenosti od nej, takže neuviazne na jedinom
  mieste, z ktorého musí byť schopná odísť.

Oboje sa nastavuje v 📡 **Teplotná mapa spojenia ⚙️** na mape — pozrite
**[Teplotné mapy RTK a spojenia](RTK-and-Link-Heat-Maps-sk)**.

Používajte ju popri ochrane presnosti, buď samostatne, alebo ani jednu — spolupracujú, takže sa
nikdy nehádajú o to, kedy pokračovať. Každé pozastavenie a pokračovanie sa zaznamená s miestom
a hodnotami spojenia.

## Slabá batéria (#31) → návrat do stanice

Chyba slabej batérie pošle kosačku **nabiť a potom automaticky pokračovať**, namiesto toho, aby ju
nechala uviaznutú niekde na dvore.

---

## 🏠 Vlastný „návrat do stanice pri chybe“ kosačky

Vaša kosačka má **vlastné** nastavenie, ktoré ju pošle domov v okamihu, keď narazí na akúkoľvek
chybu. Je to rovnaké nastavenie ako v oficiálnej aplikácii Lymow a Toolkit ho teraz zobrazuje
a nastavuje (**Nastavenia → Bezpečnosť**), takže tieto dve sa nikdy nemôžu rozísť.

**Má prednosť pred automatickým pokračovaním a vždy vyhráva.** Kosačka koná v priebehu sekúnd od
chyby, kým automatické pokračovanie zámerne čaká (predvolene 15 sekúnd), než vymaže chybu
a pokračuje. Takže so zapnutým týmto je obvyklým výsledkom kosačka nájdená **nabíjajúca sa v stanici
s nedokončeným kosením**, a nie kosačka, ktorá sa sama znova rozbehla.

- Nechajte ho **zapnutý**, ak by ste radšej, aby sa kosačka v ťažkostiach bezpečne zaparkovala doma.
- **Vypnite** ho, ak chcete, aby ju automatické pokračovanie znova rozbehlo tam, kde zastala.

Keďže obe nemôžu fungovať naraz, **zapnutie možnosti Povoliť bezpečnostné automatické pozastavenie
toto na kosačke vypne** — naozaj to odošle a prepínač zobrazí uzamknutý vo vypnutej polohe s dôvodom.
Pred verziou v1.45.0 Toolkit tvrdil, že to urobil, ale v skutočnosti nič neodoslal, takže kosačka sa
naďalej sama vozila domov, hoci obrazovka hovorila opak.

Tak či onak, Toolkit zaznamená toto odovzdanie do denníka udalostí.

**Či potom kosačku znova pošle von, je vaše rozhodnutie, nie Toolkitu.** Od verzie v1.46.2 sa
nedokončené kosenie po nabití obnoví len vtedy, keď je zapnutá možnosť **Povoliť automatické dobitie
a pokračovanie** (**Nastavenia → Automatické dobitie**, uložené na kosačke) — a vyjde na **vašej**
úrovni „Pokračovať po nabití na“. S vypnutým týmto nastavením zostane kosenie zaparkované, kým ho
sami neobnovíte.

**Dokovanie je pokyn.** Ak pošlete kosačku domov tlačidlom Do stanice, zostane doma aj so zapnutým
automatickým dobitím a pokračovaním. Von ju znova pošle len **Pokračovať** alebo spustenie nového
kosenia. Pred verziou v1.46.2 mohol Toolkit vyviezť kosačku von sám, len čo sa nabila — vrátane
prípadu, keď ste ju zadokovali zámerne, aby ste ju dostali z dažďa.

## 📡 Slabý signál RTK (#15)

Slabý signál RTK je **stav, nie jednorazová udalosť**. Vymazanie chyby, kým je signál stále slabý,
ju jednoducho vyvolá znova, takže od verzie v1.46.2 obnovenie **čaká, kým sa fix vráti a zostane**,
než ju vymaže. Pokusy zadržané počas čakania sa **nepočítajú do vášho limitu opakovaní**, takže
kosačka, ktorá pod stromom na pár minút stratí fix, nie je odpísaná po troch pokusoch.

Jej vypínač a počet opakovaní sú spolu s ostatnými ovládacími prvkami RTK v **Teplotnej mape
presnosti** na mape — nie v zozname Upozornenia a chyby.

## Čo sa zaznamenáva

Každé bezpečnostné pozastavenie, automatické pokračovanie a opakovanie ide do **Denníka udalostí**
v **[Rozšírených údajoch](Advanced-Data-Tab-sk)**, s časovou značkou, miestom a hodnotami, ktoré to
spustili. Bezpečnostné akcie sa zaznamenávajú **vždy**, aj keď ste všeobecný tok chýb/upozornení
vypli.

**Denník sa uchováva na disku.** Prežije reštarty, aktualizácie aj zatvorenie prehliadača — takže
„čo Toolkit robil o 3:00 ráno?“ je otázka, na ktorú naozaj viete nasledujúce ráno odpovedať.

**📋 Kopírovať** v tomto denníku je to, čo priložiť k hláseniu chyby.

## Odporúčaná úvodná konfigurácia

| Ochrana | Odporúčané |
|---|---|
| Automaticky vymazať poruchy a pokračovať | **Zapnuté**, **Pokusy** okolo 5; vylúčte každú poruchu, na ktorú sa radšej najprv pozriete sami |
| Odpor nožov | **Zapnuté** |
| Ochrana presnosti RTK | **Zapnuté**, globálne voľne, prísne v zónach pri cestách alebo zrázoch |
| Ochrana spojenia RTK | **Zapnuté**, ak sa vám niekedy stalo, že kosačka počas kosenia prešla do offline — potom vyňmite konkrétne hluché miesta, ktoré ste potvrdili na Teplotnej mape spojenia |
| Slabá batéria → stanica | **Zapnuté** |
| Zdvihnúť mechanizmus pri uviaznutí | **Zapnuté**, ak kosíte vysoký alebo nerovný terén — 2 pokusy, návrat po 90 s |

Začnite konzervatívne a po týždni sa pozrite do **Denníka udalostí**. Ak niektorá ochrana pozastavuje
neustále, problémom nie je ochrana — hovorí vám niečo skutočné o danom mieste.

---

## ⚠️ Pomôžte to zlepšiť

Obnovenie po chybách potrebuje **spätnú väzbu z reálneho sveta** — chybových kódov je vonku viac,
než ich kedy jeden trávnik dokáže vyprodukovať. Ak vaša kosačka vyhodí kód a Toolkit ho zvládne
dobre, alebo zle, dajte to prosím vedieť:

- **Aký kód** to bol (Denník udalostí ho pomenúva)
- **Čo sa stalo** — zotavila sa, zacyklila sa, alebo to vzdala?
- **Čo ste očakávali**

Napíšte to do [skupiny na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/) alebo otvorte
[issue](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). Práve takto sa
logika obnovenia naozaj zlepšuje.
