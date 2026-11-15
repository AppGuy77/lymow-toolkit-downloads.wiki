🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt) · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · [🇵🇱 Polski](Safety-Guards-and-Auto-Recovery-pl) · [🇭🇷 Hrvatski](Safety-Guards-and-Auto-Recovery-hr) · [🇸🇮 Slovenščina](Safety-Guards-and-Auto-Recovery-sl) · [🇳🇴 Norsk bokmål](Safety-Guards-and-Auto-Recovery-nb) · [🇲🇾 Bahasa Melayu](Safety-Guards-and-Auto-Recovery-ms) · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Bezpečnostné ochrany a automatické obnovenie

🧰 **Iba Toolkit.** Beží na pozadí, sleduje **stav** kosačky aj jej **kódy chýb a upozornení**
a automaticky zasiahne — pozastaví kosenie, keď sa podmienky zhoršia, a vymaže chyby a pokračuje,
keď ide o každodenné falošné poplachy.

Všetko sa nastavuje v **[Nastaveniach](Settings-Tab-sk)**. Každá možnosť má po prejdení myšou **?** vysvetlenie
v zrozumiteľnej reči a každú časť možno zapnúť alebo vypnúť samostatne. Pri viacerých kosačkách dá
**Rovnaké nastavenia pre všetky kosačky** v hornej časti Upozornení a chýb *(v2.8.1)* všetkým kosačkám jednu sadu
týchto nastavení; keď je to vypnuté, kosačky, ktoré meníte, si vyberiete zo zoznamu a každé uloženie ich pomenuje.

> ### ⚠️ Prečítajte si to skôr, než sa na čokoľvek z toho spoľahnete
> - **Funguje to len kým Toolkit beží.** Práve preto je dôležitá vždy zapnutá služba na
>   pozadí. Toolkit vypnutý = žiadne ochrany.
> - **Nie je to náhrada za dohľad.** Nič z tohto nerobí kosačku bezpečnou na ponechanie
>   v blízkosti ľudí, zvierat alebo rúk. Pozrite **[Bezpečnosť a vyhlásenie](Safety-and-Disclaimer-sk)**.
> - **Posledné slovo má stále vlastný firmvér kosačky.** Odmietne sa pohnúť, kým pretrváva
>   skutočné nebezpečenstvo — napríklad keď je zdvihnutá alebo naklonená — bez ohľadu na to, čo
>   Toolkit žiada. A tak to má presne byť.

---

## Každá chyba má vlastné nastavenie reštartu

*(v1.46)* V časti **Nastavenia → Upozornenia a chyby** sú chyby a upozornenia, ktoré kosačka môže
nahlásiť, zoskupené podľa časti stroja, z ktorej pochádzajú — **Nože a kosenie, Pohon a kolesá, Uviaznutie, preklz a
prekážky, Stanica, nabíjanie a batéria, Navigácia a trasa, RTK a polohovanie, Senzory a kamera, Vnútorné a
neznáme zastavenia**, **Iné poruchy** (každý ďalší kód, ktorý kosačka môže nahlásiť) a zamknutá skupina **Bezpečnostne kritické (nikdy sa nereštartujú)**.
Otvorte kategóriu, aby ste videli, čo jednotlivé chyby znamenajú, a vyberte dve veci: či Toolkit
kvôli nim reštartuje kosenie a **koľkokrát**.

To znamená, že náraz do nárazníka sa môže zopakovať aj tucetkrát, kým mŕtva kamera sa nezopakuje
vôbec. Pred verziou v1.46 pokrýval každú chybu naraz jeden vypínač a jedno políčko „max. počet
pokusov o reštart“.

**Chyba, ktorá je VYPNUTÁ, sa neignoruje.** Kosačka aj tak zastaví, aj tak dostanete upozornenie
a aj tak sa to zapíše do Denníka udalostí. Toolkit ju len za vás nereštartuje — čo je presne to,
ako sa kosačka správa bez nainštalovaného Toolkitu.

### Predvolene zapnuté

Väčšina porúch sa predvolene reštartuje — **vypnite** tie, na ktoré sa chcete radšej pozrieť sami. Na začiatku sú
**vypnuté**: **Zastavená, bez nahláseného kódu poruchy**, **Kód, ktorý Toolkit nepozná** *(v2.8.0)*, **Nadprúd
motora nožov (E#78)**, **Inicializácia opakovane zlyhala (E#85)**, **Nože zaseknuté v hustej tráve (E#89)**,
**Prehriatie motora nožov (E#90)** a kódy, ktoré Toolkit prvýkrát pomenoval vo verzii v2.8.6 — poruchy batérie, aktualizácie, WiFi,
Bluetooth, mapy, prechodu a senzorov v časti **Iné poruchy** — ktoré sa naďalej správajú ako nerozpoznaný
kód (reštartujú sa teda iba vtedy, ak ste zapli **Kód, ktorý Toolkit nepozná**). Každý riadok
ukazuje, či je zapnutý.

**Kód, ktorý Toolkit nepozná** zahŕňa akýkoľvek kód chyby, pre ktorý Toolkit nemá názov. Nikto nevie povedať, či je
reštart pri takom kóde bezpečný — dva z nich sa ukázali ako „mimo mapy“ a opakovane poslali kosačku do
garážovej brány — preto sa nechávajú na pokoji, pokiaľ tento riadok nezapnete.

### Chyby, ktoré vždy vyžadujú vás

**Zdvihnutá, zablokované zdvihnutie, nebezpečný pád, nadmerné naklonenie, mimo hraníc, mimo mapy (#86, #87) a plánovač
trasy, ktorý stratil polohu kosačky (#88)** *(posledné tri od v2.8.0)*. Kým je niektorá z týchto aktívna,
Toolkit neposiela kosačke **vôbec nič** — chybu nevymaže a kosačku nereštartuje.
Firmvér zastavil z nejakého dôvodu a zdvihnutá kosačka, ktorá sa reštartuje, znamená nože točiace sa tam,
kde sú ruky. Nie sú uvedené v kategóriách, pretože nie je čo nastavovať.

### Ako reštart funguje

Toolkit **vymaže chybu**, počká váš odpočet **Čakať pred reštartom**, odošle **Pokračovať**
a opakuje to až do vlastného počtu danej chyby, kým to nevzdá a neupozorní vás. Upozornenia
pomenúvajú konkrétnu chybu — napr. *„Strata signálu kamery (#32)“*.

Reštart nedokáže odstrániť skutočnú chybu nasilu. Ak je príčina stále prítomná, kosačka jednoducho
znova zastaví — a práve na to slúži počet opakovaní.

**Jeden incident, jedno počítadlo** *(v2.8.0)*. Tá istá chyba, ktorá sa vráti do 10 minút od posledného reštartu,
pokračuje v počítadle toho reštartu namiesto toho, aby začala nové, a počítadlo sa vynuluje až po 30
sekundách skutočného kosenia. Predtým ho vynulovalo akékoľvek pokračovanie, pri ktorom kosačka išla 3 sekundy, takže kosačku
bolo možné posielať do tej istej prekážky znova a znova.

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
| Automaticky vymazať zaseknutie nárazníka (E44) + Max. počet pokusov o vymazanie E44 | Riadok **Nárazník zaseknutý (E#44)** v časti Prekážky a nárazník |
| Max. počet pokusov o reštart (jeden strop pre všetko) | Vlastný počet každej chyby |
| Pri slabej batérii (#31) návrat do stanice | Riadok **Slabá batéria (E#31)** — vracia sa nabíjať, takže nemá počet opakovaní |

**Prehriatie motora (E#2)** a **Prehriatie motora nožov (W#11)** od verzie v1.46 čakali na vás; od verzie v1.55.0 sa
predvolene reštartujú ako ostatné pomenované poruchy — ak ich chcete radšej kontrolovať sami, vypnite ich riadky.

### Obnovenie po chybe RTK

Vlastné RTK a polohovacie **chyby** firmvéru sú teraz bežné riadky v zozname porúch pod **RTK a polohovanie**, reštartované, pokiaľ ich nevylúčite — na karte Mapa už nie je samostatný prepínač *(v1.55.0)*. Čo je na nich zvláštne, sa nemení: zlý fix je **stav, nie udalosť**, takže jeho vymazanie, keď je fix stále zlý, ho len znova vyvolá. Toolkit preto pred každým pokusom čaká, kým sa fix vráti a **zostane**, a zadržaný pokus nič nestojí. To je niečo iné než strážcovia presnosti a spojenia nižšie — tí sledujú nameranú kvalitu a čakajú, kým sa **obnoví**, bez počítania.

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
| **Zdvihnúť kosiaci mechanizmus pri uviaznutí** | Zap./vyp. — **predvolene vypnuté**, keďže mení výšku kosenia na vašom trávniku |
| **Pokusy o zdvihnutie kosiaceho mechanizmu** | 1–5, predvolene **2** |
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

## Nárazník zaseknutý (E#44)

Najbežnejší **falošný poplach** na týchto strojoch. Jeho riadok je **Nárazník zaseknutý (E#44)** v časti **Uviaznutie,
preklz a prekážky → Prekážky a nárazník**, predvolene zapnutý: Toolkit ho **vymaže a pokračuje**, až do počtu pokusov
nastaveného v tomto riadku (1–100; prázdne pole použije globálne **Pokusy**).

Od verzie v1.45.0 najprv vyčká **Čakať pred reštartom (sekundy)**, ako každá iná chyba. Predtým sa
vymazal okamžite bez ohľadu na to, čo ste tam nastavili, čo pôsobilo, akoby nastavenie nefungovalo.

## Uviaznutie / odpor („Vyslobodzuje sa“)

„Zaseknutá – uvoľňuje sa“ je **vlastný manéver** kosačky: do niečoho narazila, cúvne, otočí sa a skúsi to znova — zvyčajne je voľná do niekoľkých sekúnd. **Zastaviť kosačku, keď narazí na odpor** jej najprv dá **30 sekúnd**, aby sa uvoľnila sama, ako to robí oficiálna aplikácia, a pozastaví ju len vtedy, keď je potom stále zaseknutá. Každá verzia pred v2.2.3 ju pozastavila v okamihu, keď sa tento stav objavil. Kód zablokovania noža (zaseknutý nôž) sa stále rieši okamžite. Či sa potom reštartuje, rozhoduje riadok „Kosačka zaseknutá – snaží sa uvoľniť“ v časti Zaseknutie, preklz a prekážky.

Protokol udalostí zaznamená okamih, keď to začne: **Kosačka narazila na odpor — necháva sa uvoľniť sama**. Ak to vidíte niekoľkokrát denne na jednom mieste, je tam prekážka alebo hrana, o ktorú sa kosačka stále zachytáva.

## 🛰 Ochrana presnosti RTK — Pozastaviť pri strate RTK

Pozastaví kosenie, keď sa **stratí RTK** — žiadny fix alebo len prosté GPS — a pokračuje, keď sa obnoví, aby nekosila,
kým si nie je istá, kde je.

*(v2.14.9)* Jej prepínač **Pozastaviť pri strate RTK** (Mapa → Presnosť RTK) je **ten istý prepínač ako Pozastaviť pri strate RTK v
oficiálnej aplikácii Lymow**, uložený v kosačke: zapnite ho alebo vypnite v ktorejkoľvek z nich a druhá ho zobrazí. Keď je zapnutý, kosačka sa
navyše sama zastaví, ak RTK zostane stratené (najprv až 30 minút jazdí na kameru), a Toolkit pozastaví kosenie,
len čo sa RTK stratí, a pokračuje v ňom, keď je RTK opäť v poriadku. Riadok pod prepínačom uvádza, čo kosačka hlási.

Ochrana funguje sama o sebe: v Nastaveniach nemusí byť nič zapnuté. Spúšťače môžete pridať *(v2.14.11)*:

- **Pozastaviť aj pri nízkej presnosti** — predvolene vypnuté — s limitom **Pozastaviť, ak je presnosť horšia než**: pozastaví,
  keď kosačka ešte má RTK, ale jej odhad presnosti je horší než limit (kosačka s RTK Fixed môže pod stromami hlásiť
  ±0,40 m). Zostalo vám zapnuté, ak ste limit zmenili pred v2.14.11. Limit uložený pre zónu alebo
  prechod tam platí v každom prípade.
- **Pozastaviť aj pri fixe Float** (údaj Float z kosačky, zhruba 40 cm)
- **Pozastaviť aj bez fixu** (vôbec žiadny satelitný fix, alebo len prosté GPS s presnosťou na metre). Posudzuje sa z dvoch údajov: z príznaku polohovania kosačky a z vlastného stavu RTK prijímača, na ktorý sa strážca pýta každých pár sekúnd — čerstvý údaj Fixed alebo Float z prijímača sa počíta ako fix, pretože samotný príznak ukazuje Len GPS 5 až 30 sekúnd po každom odchode z nabíjacej stanice, kým prijímač zostáva na Fixed s centimetrovou presnosťou (v2.2.2)

Dve doplnkové pravidlá sú sivé, kým nie je zapnutá samotná ochrana — voľbu nikdy nemožno zapnúť bez prepínača,
ktorý potrebuje, a ťuknutie na sivú voľbu tento prepínač pomenuje. Okno naživo ukazuje, čo ochrana vidí a čo by
urobila, každá pauza je potvrdená vlastným stavom Pozastavené kosačky a pauza, ktorú ochrana zadržala (vnútri polomeru
výnimky pri stanici, pri dokovaní) alebo nemohla potvrdiť, sa zapíše do protokolu udalostí.

Prahy možno nastaviť **pre jednotlivé zóny alebo prechody** — prísne vedľa cesty, voľne na otvorenom poli. Pozrite
**[Teplotné mapy RTK a spojenia](RTK-and-Link-Heat-Maps-sk)**.

**Stanice v kôlni alebo garáži** *(v2.14.11)*: hneď pri stanici je fix zvyčajne slabý, takže ochrana nikdy nepozastaví
na **prechode k stanici** na mape ani pri výjazde zo stanice až do prvého dobrého fixu kosenia — netreba žiadne
nastavenie. **Preskočiť blízko stanice** pridá vašu vlastnú vzdialenosť (až 15 m). Limit, ktorý ste uložili pre prechod k stanici,
tam stále platí.

Každé pozastavenie a pokračovanie sa **zaznamená s miestom a presnosťou** v danom čase.

**Vždy vyhráte vy** *(v2.8.1)*: keď stlačíte **Zrušiť**, **Pozastaviť** alebo **Do stanice**, kým ochrana presnosti RTK alebo
ochrana spojenia drží vlastnú pauzu, ochrana ustúpi — keď sa signál vráti, kosačku už neskôr nepošle pokračovať.
Denník udalostí to uvádza („Automatické pokračovanie ochrany zrušené“).

**Vyhráva aj vaše pokračovanie** *(v2.14.11)*: spustite pokračovanie kosačky — z oficiálnej aplikácie, iného Toolkitu alebo z tohto — kým
ochrana RTK alebo spojenia drží pauzu alebo by pozastavila, a táto ochrana **ustúpi**, namiesto aby ju znova pozastavila. Znova
stráži, keď je jej signál niekoľko sekúnd dobrý alebo je kosačka späť v stanici. Denník udalostí uvádza „Ochrana
ustupuje“ a „Ochrana znova stráži“.

**Čo uvidíte na obrazovke** *(v2.14.11)*: pauza, ktorú ochrana odoslala a kosačka prijala, sa nikdy nezobrazí ako „Príkaz sa
nepodarilo odoslať“, ani keď cloud potvrdzuje pomaly (napríklad s oficiálnou aplikáciou otvorenou na rovnakom účte)
— odpoveďou je vlastný stav Pozastavené kosačky. Upozornenie, ktoré sa opakuje, sa zobrazí raz, s počtom (×3). Každá zmena
nastavení ochrany je v denníku udalostí so starou a novou hodnotou.

## 📡 Ochrana spojenia RTK

**Samostatná, nezávislá** ochrana, ktorá pozastaví kosenie v okamihu, keď **vypadne rádiové spojenie
medzi základňou RTK a kosačkou**.

Toto je porucha, pri ktorej kosačka prestane prijímať korekcie a **uplýva mimo hraníc**, a je to iný
problém než slabý satelitný fix — preto je to iná ochrana.

- **Pozastaví na mieste**, počká a **automaticky pokračuje**, len čo je spojenie stabilne späť.
- Zámerne sa **nevráti automaticky do stanice**, pretože dokovanie tiež potrebuje spojenie.
- Voliteľné: *pozastaviť aj vtedy, keď je spojenie len slabé*, nielen úplne vypadnuté.
- **Pre jednotlivé zóny a prechody:** hluché miesta LoRa kopírujú terén a v mnohých z nich sa kosačka
  dobre orientuje kamerou — takže každá zóna alebo prechod si môže ponechať vaše globálne nastavenie (bez prepísania, predvolené) alebo
  ju možno nastaviť na **Iba pri úplnom výpadku (ignorovať slabé)** alebo **Tu nikdy nepozastaviť**. Tam, kde
  sa prekrývajú, vyhráva najprísnejšie a nastavenie pre zónu môže byť vždy len voľnejšie než vaše
  globálne.
- **Preskočiť blízko stanice:** stanica v garáži alebo stodole je trvalé hluché miesto; ochrane môžete
  povedať, aby kosačku nechala na pokoji v nastavenej vzdialenosti od nej (až do 15 m), takže neuviazne na jedinom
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
a nastavuje (**Nastavenia → Upozornenia a chyby**), takže tieto dve sa nikdy nemôžu rozísť.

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
nedokončené kosenie po nabití obnoví len vtedy, keď je zapnuté **Dobitie a pokračovanie**
(**Nastavenia → Dobitie a pokračovanie**, uložené na kosačke) — vyjde na **vašej** úrovni „Pokračovať po
nabití na“ a pri zapnutom **Nerušiť** len v rámci Času začiatku až Času konca kosačky, rovnako ako samotná kosačka.
S vypnutým týmto nastavením zostane kosenie zaparkované, kým ho sami neobnovíte.

**Dokovanie je pokyn.** Ak pošlete kosačku domov tlačidlom Do stanice, zostane doma aj so zapnutým
Dobitím a pokračovaním — od verzie v2.7.4 aj po reštarte alebo aktualizácii Toolkitu a chybový
kód v stanici ju nikdy nevyvedie von cez „vymazanie a pokračovanie“. Von ju znova pošle len **Pokračovať** alebo spustenie nového
kosenia. Keď iný Toolkit alebo aplikácia naďalej používa rovnaký účet Lymow, Toolkit sám nič nereštartuje,
kým to neskončí (oznámi to pruh s upozornením). Pred verziou v1.46.2 mohol Toolkit vyviezť kosačku von sám, len čo sa nabila — vrátane
prípadu, keď ste ju zadokovali zámerne, aby ste ju dostali z dažďa.

## 📡 Slabý signál RTK (E#15)

Slabý signál RTK je **stav, nie jednorazová udalosť**. Vymazanie chyby, kým je signál stále slabý,
ju jednoducho vyvolá znova, takže od verzie v1.46.2 obnovenie **čaká, kým sa fix vráti a zostane**,
než ju vymaže. Pokusy zadržané počas čakania sa **nepočítajú do vášho limitu opakovaní**, takže
kosačka, ktorá pod stromom na pár minút stratí fix, nie je odpísaná po troch pokusoch.

Od verzie v1.55.0 sú jej vypínač a počet opakovaní bežným riadkom **Slabý signál RTK (E#15)** v časti **RTK a
polohovanie** v **Nastavenia → Upozornenia a chyby**.

## 🚫 Zrušiť kosenia, ktoré Toolkit nespustil *(v2.8.1)*

Predvolene vypnuté, v časti Upozornenia a chyby. Keď je to zapnuté, **nové** kosenie spustené ručne z oficiálnej aplikácie,
vlastným tlačidlom kosačky alebo iným Toolkitom na tomto účte sa do niekoľkých sekúnd ukončí a **Po zrušení**
určuje, čo kosačka urobí: **Poslať ju do stanice** (úloha sa opustí, takže ju Dobitie a pokračovanie nemôže znova
vyviesť von) alebo **Nechať ju tam, kde zastala**. O spustení sa Toolkit dozvie z vlastnej správy Lymow „Kosenie
spustené“, aj keď je odpojený, aby šetril komunikáciu s cloudom.

Kosenie sa **nikdy** nezruší, keď:
- ho spustil tento Toolkit (tlačidlá, jeho vlastné plány, režim flotily, kosenie cez viac máp, Home Assistant cez tento Toolkit);
- kosačka pokračuje po nabití (Dobitie a pokračovanie) alebo po pauze;
- ho spustil **plán vytvorený v oficiálnej aplikácii** — Toolkit tieto plány číta z kosačky a zároveň
  sleduje správu Lymow „Plánované kosenie spustené“, pred akýmkoľvek zrušením znova prečíta zoznam plánov
  a ak ho nedokáže prečítať, nezruší vôbec nič.

Denník udalostí uvádza, čo sa stalo („🚫 Kosenie zrušené — nespustil ho Toolkit“ a potom, či to kosačka
potvrdila), a zoznam upozornení má vlastný riadok **Kosenie zrušené**. Nechajte to vypnuté, ak spúšťate kosenia ručne
z oficiálnej aplikácie alebo zdieľate účet s druhým Toolkitom či doplnkom Home Assistant.

**Automatické obnovenie nikdy nereštartuje kosačku v stanici** *(v2.8.1)*: poruchu, ktorú kosačka nahlási, keď je
v stanici, nechá na vás, aj pri plnej batérii. *(v2.8.6)* **Nabíjanie nezistené (#51)** sa počíta ako pobyt v stanici —
denník udalostí vás vyzve skontrolovať nabíjacie kontakty — a pri poruche na ceste domov kosačka pokračuje v ceste domov,
nikdy sa nevráti kosiť; pri poruche uprostred kosenia sa kosenie naďalej obnoví.

## Čo sa zaznamenáva

Každé bezpečnostné pozastavenie, automatické pokračovanie a opakovanie ide do **Denníka udalostí**
v **[Rozšírených údajoch](Advanced-Data-Tab-sk)**, s dátumom a časom, miestom a hodnotami, ktoré ho
spustili — a pri každom spustení, pozastavení a pokračovaní je uvedené, kto ho spôsobil. Vypnutý prepínač **Zaznamenávať udalosti** skryje iba
kódy chýb a varovaní kosačky; všetko ostatné sa zaznamenáva **vždy**.

**Denník sa uchováva na disku.** Prežije reštarty, aktualizácie aj zatvorenie prehliadača — takže
„čo Toolkit robil o 3:00 ráno?“ je otázka, na ktorú naozaj viete nasledujúce ráno odpovedať.

**⬇️ Stiahnuť (.txt)** v tomto denníku je to, čo treba priložiť k hláseniu chyby.

## Odporúčaná úvodná konfigurácia

| Ochrana | Odporúčané |
|---|---|
| Riadok **Nárazník zaseknutý (E#44)** | **Zapnuté** (predvolené) — takmer vždy je to falošný poplach |
| Reštarty porúch | Všetko sa teraz predvolene reštartuje — vypnite poruchy, na ktoré sa radšej pozriete sami, a udržujte globálne **Pokusy** mierne (hrsť, nie desiatky) |
| Odpor nožov (**Zastaviť kosačku, keď sa počas kosenia objaví porucha** / **…keď narazí na odpor**) | **Zapnuté** |
| Ochrana presnosti RTK | **Zapnuté**, globálne voľne, prísne v zónach pri cestách alebo zrázoch |
| Ochrana spojenia RTK | **Zapnuté**, ak sa vám niekedy stalo, že kosačka počas kosenia prešla do offline — potom vyňmite konkrétne hluché miesta, ktoré ste potvrdili na Teplotnej mape spojenia |
| Riadok **Slabá batéria (E#31)** — návrat do stanice | **Zapnuté** |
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
