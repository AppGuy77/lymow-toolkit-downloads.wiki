🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Karta Nastavenia

Všetko, čo si nastavíte. Každý ovládací prvok tu má vedľa seba **?** s nápovedou, ktorá jednoducho
vysvetľuje, čo presne robí — ak sa dá nejaká hodnota zmeniť, má nápovedu.

> **Nastavenia sa uplatnia hneď, ako ich urobíte**, takže náhľad mapy sa aktualizuje počas ťahania. To znamená, že
> nehľadáte tlačidlo Uložiť — ale zároveň to znamená, že samotné otvorenie okna len na pozretie by
> veci zmenilo. Každé okno nastavení má preto tlačidlo **Zrušiť**, ktoré všetko vráti presne tak,
> ako ste to našli, vrátane farieb mapy a prepínačov prekryvov. **Hotovo** ponechá to, čo ste zmenili.

Od verzie **v1.44.0** sú Nastavenia rozdelené na **sekcie vľavo** namiesto jedného dlhého posúvania —
kliknutím na sekciu skočíte rovno na ňu. Na telefóne sa sekcie zmenia na rad štítkov navrchu.
Toolkit si pamätá, v ktorej ste boli naposledy.

## 🚜 Kopírovať nastavenia do iných kosačiek 🧰

Skopíruje nastavenia tejto kosačky z Toolkitu do **jednej inej kosačky alebo do všetkých naraz** — pri prevádzke
viacerých strojov na tej istej mape, aby ste jednu nastavili a skopírovali ju namiesto opakovania celej práce.

Zaškrtnite, čo sa prenesie:

| | |
|---|---|
| **Nastavenia zón a kosenia** | limity presnosti pre jednotlivé zóny, režimy ochrany spojenia a nastavenia kosenia (výška, rýchlosť kosenia, nôž, vzor, rozostup, obvod) plus vaše globálne nastavenia kosenia |
| **Bezpečnosť, ochrany, pásma teplotných máp a čerstvosť** | celý panel Upozornenia a chyby (vrátane rušenia kosení, ktoré Toolkit nespustil) plus prahy pásiem teplotných máp a prahy dní čerstvosti — neaktívne (sivé), kým je zapnuté **Rovnaké nastavenia pre všetky kosačky**, pretože všetky kosačky už majú rovnaké |
| **Nastavenia prejazdu prechodmi** | režim prekážok, výška mechanizmu v prechode, zdvihnutie kolesa |
| **Zarovnanie satelitnej snímky** | posun snímky, ktorý ste pretiahli na miesto |

**Zobraziť, čo sa skopíruje** ukáže plán skôr, než ho potvrdíte. Do žiadnej kosačky sa nič neodošle — kosačka,
ktorá nie je pripojená, si nastavenia prevezme pri najbližšom pripojení. Stanica, vzdialené spojenie, prihlásenie,
história kosenia a pokrytie sa nikdy nekopírujú a rovnako ani zaznamenané teplo či pokosená farba: to je to,
čo každý stroj skutočne nameral.

Nastavenia zón sa priraďujú podľa zóny, takže kosačky musia byť na tej istej mape.

## 🩹 Upozornenia a chyby 🧰

Tá najdôležitejšia a dôvod, prečo si veľa ľudí Toolkit inštaluje. Na pozadí sleduje stav kosačky
*aj* jej chybové kódy a automaticky zasiahne — vymaže chyby, pozastaví pri zlom GPS,
pokračuje, keď sa veci upravia. Nikdy nemení to, čo kosačka *zistí*; rozhoduje o tom,
čo sa stane ďalej.

*(v1.46)* **Každá chyba má vlastný prepínač a vlastný počet pokusov o reštart**, zoskupené podľa
časti stroja, z ktorej pochádza. Otvorte kategóriu a pozrite si, čo jednotlivé chyby znamenajú, a zvoľte, čo s nimi
Toolkit urobí. Chyba prepnutá na **vypnuté** sa neignoruje — kosačka aj tak zastane a aj tak dostanete
upozornenie; len ju za vás nereštartujeme.

**Niektoré chyby si vždy vyžadujú vás** — zdvihnutá, naklonená, nebezpečný zráz, mimo hraníc. Toolkit vtedy kosačke
neposiela vôbec nič, kým je taká chyba aktívna.

Funguje to len počas behu Toolkitu, a preto je dôležitá vždy zapnutá služba.

Tu sídli aj **🛟 Zdvihnúť mechanizmus pri uviaznutí** — pri zaseknutí noža, uviaznutej kosačke alebo prešmykovaní
kolesa zdvihne mechanizmus, pokračuje a po čistom prejazde sa vráti na vašu výšku, s obmedzením počtu pokusov.

Aj **🏠 Kosačka sa pri chybe vráti do stanice** je tu. To je nastavenie **v samotnej kosačke** —
rovnaké, aké má oficiálna aplikácia Lymow — zobrazené a nastaviteľné tu, aby sa obe aplikácie vždy zhodovali. V praxi
prebíja automatické pokračovanie: kosačka zamieri domov v priebehu niekoľkých sekúnd od chyby, dávno pred uplynutím
čakania automatického pokračovania. Vypnite ho, ak by ste radšej, aby Toolkit znova rozbehol zastavenú kosačku na mieste.

**🚫 Zrušiť kosenia, ktoré Toolkit nespustil** *(v2.8.1, predvolene vypnuté)* ukončí nové kosenie spustené ručne
z oficiálnej aplikácie, tlačidlom na kosačke alebo iným Toolkitom — v priebehu niekoľkých sekúnd — a **Po zrušení**
pošle kosačku do stanice alebo ju nechá tam, kde zastala. Kosenie, ktoré spustil tento Toolkit, pokračovanie po nabití
a kosenie spustené plánom vytvoreným v oficiálnej aplikácii sa nikdy nezrušia.

**⚙️ Rovnaké nastavenia pre všetky kosačky** *(v2.8.1)* je úplne hore v tomto paneli, keď má váš účet viac ako jednu
kosačku. **Zapnuté:** jedna spoločná sada nastavení Upozornenia a chyby pre všetky kosačky — spracovanie porúch, automatické
pokračovanie, zdvihnutie mechanizmu pri uviaznutí, rušenie kosení, ktoré Toolkit nespustil, vlastný návrat kosačky do stanice
pri chybe, ochrany RTK a spojenia a teplotné mapy (karta Mapa ⚙️), denník RTK a denník nabíjania, Zaznamenávať udalosti
a dni Čerstvosti — vrátane kosačky pridanej neskôr. Zapnutie sa najprv opýta a každá kosačka prevezme nastavenia kosačky
zobrazenej na obrazovke. **Vypnuté:** každá kosačka má vlastné; kosačky sa zobrazia ako zoznam — ťuknite na tie, ktoré meníte,
a **Uložiť** použije zobrazené nastavenia na každú z nich (panel upozorní, keď majú vybrané kosačky rozdielne nastavenia).
Každé uloženie uvedie kosačky, pre ktoré bolo, a zaznamená sa v denníku udalostí každej kosačky. Sú to nastavenia
tohto Toolkitu: iná inštalácia (doplnok Home Assistant, iný počítač) má vlastné.

👉 Úplné podrobnosti, každá možnosť a čo zámerne neurobí:
**[Bezpečnostné ochrany a automatické obnovenie](Safety-Guards-and-Auto-Recovery-sk)**

## 💾 Mapy — záloha a obnovenie ✅

Zálohujte si aktuálnu mapu, **pomenujte** svoje zálohy, **obnovte** uloženú mapu a **skopírujte mapu
medzi dvoma kosačkami**, ktoré zdieľajú tú istú základňovú stanicu RTK. Zálohy sú body obnovy v cloude,
takže ich môžete obnoviť na tú istú kosačku alebo na inú, ktorú vlastníte.

👉 **[Mapy, zóny a zálohy](Maps-Zones-and-Backups-sk)**

## 💾 Nastavenia — zálohovanie a obnovenie 🧰 *(v2.14.0)*

Presuňte Toolkit na iný počítač alebo platformu (Windows, Mac, Linux, Docker alebo doplnok Home Assistant) bez
toho, aby ste ho museli znova nastavovať.

- **Stiahnuť nastavenia** uloží jeden súbor so všetkými nastaveniami, ktoré ste urobili — predvoľby, Upozornenia a chyby, plány,
  nastavenia kosenia pre jednotlivé zóny, posun uhla kosenia, nastavenia prejazdov, lokality, názvy základní RTK, zarovnanie
  satelitných snímok a vaše voľby pre Home Assistant — plus to, čo ukazuje mapa: pokosenú plochu, záznam čerstvosti a
  teplotné mapy RTK a spojenia. Vaše prihlásenie, heslá a tokeny v ňom nikdy nie sú.
- V novom Toolkite sa **prihláste rovnakým spôsobom ako predtým** (e-mail, Google alebo Apple — vaša vzdialená adresa
  ide s vaším účtom), potom zvoľte **Obnoviť zo súboru**. Toolkit ukáže, čo súbor zmení a či sú jeho kosačky na
  tomto účte, uloží si kópiu vašich aktuálnych nastavení, zapíše nastavenia zo súboru a potom skontroluje každú hodnotu.
- **Nastavenia spred obnovenia** stiahne túto kópiu, takže obnovenie sa dá vrátiť späť jej obnovením.
- Obnovenie počká, kým kosačka kosí alebo kým prebieha viacnásobné kosenie či kosenie na viacerých mapách.
- Starý Toolkit najprv vypnite: dva Toolkity na jednom účte si konkurujú o vzdialenú adresu.

## 🛰 Multiple RTK 🧰 *(v2.7.1)*

Pre pozemok s **viac ako jednou základňovou stanicou RTK**. Pomenujte každú základňu a priraďte každú uloženú mapu k tej
základni, na ktorej bola zameraná, takže obnovenie mapy naviaže správnu základňu skôr, než kosačka začne kosiť, a jej
poloha a teplotné mapy sedia — vždy len vtedy, keď je kosačka vo svojej stanici *(v2.8.0)*. Každá základňa má tiež
vlastné zarovnanie satelitných snímok: stlačte **Zarovnať snímky** pri každej základni raz pre každého poskytovateľa snímok
*(v2.8.0)*. Pozemok s jednou základňou toto nikdy nepotrebuje.

👉 **[Teplotné mapy RTK a spojenia](RTK-and-Link-Heat-Maps-sk)**

## 📷 Kamera — úrovne signálu 🧰

Keď živá kamera stratí obraz, znova sa pripojí sama a Auto samo prepína medzi WiFi a 4G. Úrovne, ktoré oboje riadia, nastavíte tu, **pre každú kosačku**, a ukladajú sa priamo v Toolkite, takže každý prehliadač aj zariadenie, z ktorého sa prihlásite, používa rovnaké úrovne a aktualizácia ich zachová. Predvolené hodnoty sú presne to, čo Toolkit robil pred týmito ovládačmi.

- **Iba WiFi — znova pripojiť, keď je signál WiFi aspoň** (predvolené -70 dBm). Znížte ju smerom k -95 dBm, ak vaša kosačka v časti záhrady pracuje so slabým signálom a kamera sa tam nikdy sama nevrátila.
- **Pred každým pokusom 4G čakať na minimálny signál 4G** (predvolene vypnuté: stratený obraz 4G sa skúša znova každých 5 sekúnd). Zapnite, aby každý pokus počkal na úroveň 4G na posúvači, ktorý sa objaví.
- **Auto — opustiť WiFi pre 4G podľa**: **Stratené snímky** (predvolené, 5 za sekundu oproti normálnej rýchlosti obrazu) alebo **Signál WiFi (dBm)**. Každá voľba ukáže svoj posúvač. Obraz pod 3 snímky za sekundu je vždy dôvodom na prepnutie.
- **Auto — vrátiť sa na WiFi, keď je signál WiFi aspoň** (predvolené -70 dBm). Vždy zostáva aspoň 5 dBm nad úrovňou odchodu, aby Auto nemohlo preskakovať sem a tam; Toolkit to povie, keď jednu z nich posunie, aby odstup zachoval.

Živý riadok nad posúvačmi ukazuje aktuálny signál WiFi a 4G kosačky a, kým beží obraz Auto cez WiFi, jeho snímkovú frekvenciu a stratené snímky, takže úroveň volíte so skutočným číslom pred očami. **Obnoviť predvolené** vráti jednu kosačku k správaniu pred 2.1.5. dBm je sila signálu: bližšie k 0 je silnejší, -65 dBm silný, -95 dBm veľmi slabý.

## 🌍 Účet ✅

Prihláste sa z **ktoréhokoľvek regiónu** — USA, Európa, Sydney, Hongkong, Singapur — a v hlavičke je tlačidlo **Odhlásiť sa**:
**Odhlásiť sa z tohto zariadenia** na prepnutie regiónu alebo účtu, alebo **Odhlásiť sa zo všetkých zariadení**
*(v2.8.0)* na ukončenie všetkých relácií vo vašom účte Lymow naraz — oficiálnej aplikácie v každom telefóne, každého
Toolkitu aj doplnku pre Home Assistant. Všetci sa potom znova prihlásia vaším heslom. Ak sa vaša kosačka v zozname neobjaví, takmer vždy je za tým
región. Pozri **[Prvé spustenie a prihlásenie](First-Run-and-Sign-In-sk)**.

## 💡 Svetlá 🧰

Sekcia **Svetlá** (pred v2.7.2 nazývaná *Nočné svetlá*) ovláda dve samostatné svetlá na kosačke: **svetlomet**, s ktorým jazdí v noci, a červené/zelené **indikačné LED** na jej tele.

### 🌙 Jazda v noci

Toto je vlastný **Režim svetlometov** kosačky (to isté nastavenie ako v aplikácii Lymow), nastavovaný odtiaľto.
Toolkit zapíše okno **do kosačky**, overí, že ho kosačka prijala, a kosačka ho potom
vykonáva sama — či je Toolkit otvorený, alebo nie. *(v2.7)*

Vyberte **Režim**:

- **Pevné časy** — časy Od a Do, ktoré nastavíte.
- **Od západu do východu slnka** — počíta sa každý deň z vlastnej polohy kosačky (počiatok jej mapy alebo
  posledný fix GPS), pretože kosačka nemá senzor denného svetla. **Rezerva** pridá minúty tmy na
  každej strane: okno sa otvorí o toľko minút pred západom slnka a zavrie o toľko minút po východe
  slnka (20–30 pokryje súmrak a svitanie). Panel zobrazuje dnešný vypočítaný západ slnka, východ slnka a okno.

V oboch prípadoch sa svetlá zapnú **iba vtedy, keď kosačka skutočne kosí alebo jazdí** v rámci
okna — nikdy nie keď čaká, nabíja sa alebo stojí v stanici. **Jazda späť do stanice sa počíta ako
jazda**: kosačka si svieti počas celej cesty domov, pretože práve vtedy potrebuje vidieť
QR kód stanice, a svetlo zhasne, keď dorazí.

Kosačka uchováva svoje okno v čase UTC; Toolkit ho prevedie z vášho **časového pásma** Toolkitu
(ďalšia sekcia) v deň zápisu a zapíše ho znova, keď ho zmení letný čas. Riadok
**Uložené v kosačke** pod plánom ukazuje, čo kosačka skutočne drží, vo vašom čase, a
uvedie, keď zápis nebol potvrdený. Vypnutie plánu vymaže iba okno, ktoré zapísal
Toolkit; okno nastavené v aplikácii Lymow sa nechá tak.

Zaškrtnite **Zahrnúť indikačné LED**, aby sa LED na tele (nižšie) rozsvietili počas tých istých hodín nočného svetla, kým kosačka pracuje — robí to Toolkit, takže musí byť spustený.

**Ručné** ťuknutie na svetlomet ho prepne hneď, na kamere alebo na karte **[Prehľad](Overview-Tab-sk)**.

### 💡 Indikačné LED *(v2.7.3)*

Červené a zelené **stavové LED na tele kosačky** — to, čo aplikácia Lymow nazýva **Vehicle LED**. Prepínač ich **zapne alebo vypne** a vždy zobrazuje stav, ktorý hlási samotná kosačka, takže zmena tu sa prejaví aj v oficiálnej aplikácii. Vypnuté ich necháva zhasnuté; zapnuté ich rozsvieti. Ak chcete, aby svietili iba počas hodín vášho nočného svetla, použite **Zahrnúť indikačné LED** v sekcii *Jazda v noci* (vyššie). V **Režime flotily** vyberte kosačku vo výbere tejto sekcie — LED každej kosačky sú jej vlastné.

## 🕐 Časové pásmo 🧰

**Nastavte ho čo najskôr — ovplyvňuje oveľa viac, než sa zdá.** Jedno pásmo riadi každý čas,
ktorý vám Toolkit *zobrazí*, a každý čas, podľa ktorého *koná*:

- časové značky denníkov a udalostí
- **[kalendár kosenia](Calendar-and-Scheduling-sk)** — vrátane toho, na ktorý deň jednotlivé kosenie pripadne
- časy, kedy sa spustia vaše **plány**
- okno Od/Do pre nočné svetlo vyššie
- čas, kedy sa nainštalujú automatické **[aktualizácie](Updating-sk)**

Nastavte ho na pásmo, v ktorom je vaša **kosačka**. To nie je vždy pásmo telefónu alebo počítača,
na ktorom si Toolkit práve pozeráte, a nie je to ani pásmo stroja, na ktorom Toolkit beží —
NAS alebo server je veľmi často nastavený na UTC.

### Hodiny kosačiek *(v2.14.9)* ✅

Pod výberom pásma sú **Hodiny kosačiek** — zoznam všetkých pripojených kosačiek s ich firmvérom a časovým pásmom, ktoré si každá drží pre
svoje vlastné plány, nočné svetlá a hodiny Dobitia a pokračovania. Je to **jedno nastavenie zdieľané s oficiálnou aplikáciou Lymow**:
vyberte pásmo tu (alebo dajte Lokalite kosačky vlastné pásmo) a Toolkit ho zapíše do kosačky, takže ho aplikácia zobrazí;
nastavte pásmo v aplikácii a kosačka ho má, takže ho Toolkit zobrazí a používa. **Nastaviť teraz** zapíše tu vybrané pásmo
ihneď. Firmvér kosačky **v2.1.51.2 a novší** si pásmo drží podľa názvu a letný čas zohľadňuje sám;
starší firmvér si drží pevný posun od UTC, ktorý Toolkit opraví pri každej zmene letného času. Plány vytvorené
v oficiálnej aplikácii sa v [Kalendári](Calendar-and-Scheduling-sk) zobrazujú v čase, keď ich kosačka skutočne spúšťa.

**Upraviť podľa letného času** — nechajte to **zapnuté** a hodiny sa budú posúvať so sezónami tak,
ako to robí váš región, takže 8:00 večer zostane 8:00 večer v lete aj v zime. Vypnite to a Toolkit
drží celý rok jeden pevný posun od UTC: New York zostane na UTC−05:00 aj v júli.
Panel zobrazuje posun, na ktorom je práve teraz, a upozorní vás, keď sa pevný posun odchýli o hodinu
od hodín vášho regiónu.

## 🔋 Dobitie a pokračovanie ✅

Dva prepínače, oba skutočné nastavenia kosačky — každú zmenu vidí aj oficiálna aplikácia. Kosačka uplatňuje hodiny Nerušiť
bez ohľadu na to, či je Automatické dobitie a pokračovanie zapnuté alebo vypnuté (oficiálna aplikácia to robí rovnako), takže každý prepínač je nezávislý
*(v2.12.1)*.

- **Automatické dobitie a pokračovanie** (prepínač) — prepínač Dobitie a pokračovanie oficiálnej aplikácie. Zapnuté: kosačka pri vašej
  úrovni návratu zadokuje na nabitie a po dosiahnutí vašej úrovne pokračovania znova vyjde dokončiť kosenie, v rámci hodín Nerušiť.
  Vypnuté: kosí, kým nie je batéria slabá, a zostane v stanici — ani Toolkit ju znova von nepošle.
- **Nerušiť** (prepínač) — Nerušiť z oficiálnej aplikácie. Zapnuté: kosenia sa môžu spustiť iba medzi **Časom začiatku** a
  **Časom konca** (vo vašom miestnom čase; aplikácia zobrazuje tie isté hodiny naopak) — mimo nich sa nespustí žiadne kosenie,
  ani z Toolkitu, ani z jeho plánov, ani z oficiálnej aplikácie, a kosačka po dobití vyjde znova von len v rámci nich. Hodiny
  môžu prechádzať cez polnoc (06:00 až 23:00 ponechá 23:00–06:00 ako tichý čas). Vypnuté: kosenia sa môžu spustiť v ktorúkoľvek hodinu — Toolkit
  zapíše do kosačky rovnaký Čas začiatku a Čas konca, aký zapisuje oficiálna aplikácia pri vypnutom Nerušiť.
- **Návrat do stanice pri** / **Pokračovať po nabití na** — 5–95 % v krokoch po 5 %; úroveň pokračovania je vždy vyššia ako úroveň návratu.
- **Hodiny** *(v2.12.0)* — **Pevné časy** = Čas začiatku a Čas konca, ako ich nastavíte. **Slnko a rosa (automaticky)** =
  Toolkit vypočíta hodiny každý deň z polohy kosačky a zapíše ich do kosačky, takže platia aj pri zatvorenom
  Toolkite. **Spustiť kosenie**: nastavený počet **Minút po východe slnka**, alebo **Keď rosa oschne** podľa
  predpovede počasia. **Zastaviť kosenie**: **Pri západe slnka** (mínus **Minúty pred západom slnka**), alebo **Keď sa začne tvoriť rosa** podľa
  predpovede — čo môže byť za suchého večera aj dlho po zotmení. Voľba s predpoveďou vás najprv požiada o súhlas so zdieľaním
  **oblasti** vašej kosačky (jej polohy zaokrúhlenej približne na 11 km, nikdy nie presného miesta) s bezplatnou službou predpovede
  počasia Open-Meteo; predpoveď sa vyžiada až po vašom súhlase, každé 3 hodiny a každý deň, a **Zastaviť zdieľanie** to ukončí. Ak
  predpoveď v daný deň nemožno získať, hodiny sa riadia východom slnka + vašimi minútami a západom slnka a stavový riadok to uvedie.
  Stavový riadok zobrazuje dnešné hodiny, východ a západ slnka, kedy rosa oschne a kedy sa začne tvoriť, a či ich kosačka
  potvrdila.

Panel ukazuje, čo hlási samotná kosačka. **Uložiť** počká, kým kosačka nenahlási svoje aktuálne nastavenie,
odošle celé nastavenie a potom oznámi, či ho kosačka potvrdila. Toolkit dodržiava rovnaké hodiny, keď
posiela kosačku po nabití znova von. Ak sa časy v aplikácii Lymow niekedy zobrazia sivé, nastavte ich ešte raz.

## 🌐 Jazyk 🧰

**Zobraziť Toolkit v** jednom zo 17 jazykov: angličtina (US), angličtina (UK), holandčina, nemčina, francúzština,
španielčina, dánčina, fínčina, švédčina, čeština, slovenčina, maďarčina, estónčina, lotyština, litovčina, taliančina
a portugalčina. Každá karta, nápoveda, správa aj odkazy na wiki sa riadia týmto výberom a dátumy a časy sa
píšu tak, ako ich píše váš jazyk.

Voľba sa **ukladá na server**, takže je štandardom pre celú inštaláciu — každý
prehliadač, telefón a panel Home Assistant, ktorý Toolkit otvorí, zobrazuje ten istý jazyk. Vybrať ho môžete
aj na prihlasovacej obrazovke, ešte pred prihlásením. Zmena jazyka znova načíta stránku.

Preklady kontrolujú vlastníci v komunite. Ak nejaká fráza znie zle, použite **Navrhnúť lepšie
znenie** v paneli Jazyk — otvorí to predvyplnené hlásenie s daným textom.

## 📏 Jednotky ✅

**Imperiálne alebo metrické** pre všetko zobrazené — presnosť v yardoch verzus metroch, plocha, výška
kosenia a tak ďalej.

## ⚙️ Možnosti kosenia ✅

Skutočné nastavenia kosačky, každé zobrazuje **na čo je vaša kosačka práve nastavená**, aby ste ich
mohli porovnať s oficiálnou aplikáciou.

| Nastavenie | Čo robí |
|---|---|
| **Kosenie v daždi** | Či bude kosačka kosiť v daždi. Keď je vypnuté a zistí sa dážď, kosačka sa vráti do stanice a dostanete upozornenie — a plán, ktorý sa spustí počas dažďa, kosenie nezačne. |
| **Parkovacia brzda pri nabíjaní** | Parkovacia brzda pre stanicu: **Zapnuté** zamkne kolesá kosačky, kým sa nabíja, aby sa nemohla rozkotúľať ani byť odtlačená z nabíjacích kontaktov. **Vypnuté** ich ponechá voľné. *(Pred v1.48.1 nazvané „Charging lock“.)* |
| **Trasa návratu do stanice** | Cesta domov. **Priama trasa** ide rovno naprieč trávnikom; **Po obvode** ide namiesto toho okolo okraja zóny — dlhšie, ale drží sa hranice. *(Nové vo v1.48.1.)* |
| **Ignorovať burinu a mladé stromčeky počas presunu** | Prepínač z oficiálnej aplikácie *(v2.12.0)*: pri zapnutom inteligentnom vyhýbaní sa prekážkam **Zapnuté** nechá kosačku prechádzať cez burinu a tenké mladé stromčeky namiesto toho, aby ich obchádzala; **Vypnuté** s nimi zaobchádza ako s prekážkami. Uložené v kosačke; zobrazuje sa, iba kým je vyhýbanie sa prekážkam nastavené na Inteligentná. |

Všetky tri sú uložené **v kosačke**, takže platia aj pre plánované kosenia a pre kosenia spustené z
oficiálnej aplikácie. Keď niektoré zmeníte, Toolkit ho z kosačky načíta späť a nahlási ho ako uložený až
vtedy, keď to kosačka potvrdí.

> **Opravené vo v1.48.1:** ktorékoľvek z týchto nastavení, ktorého hodnota je „nula“ — **Kosenie v daždi → Vypnuté**,
> **Parkovacia brzda pri nabíjaní** a **Po obvode** — sa cestou do kosačky zahadzovalo, ktorá si
> potom ponechala to, čo už mala. Zdalo sa, že ich voľba funguje, a nič nezmenila. Teraz sa uplatňujú
> správne.

Rozbaľovacie ponuky už nezobrazujú „Select…“ — každá začína na skutočnom nastavení vašej kosačky. Kým kosačka
nejaké nenahlási, ovládací prvok počká, namiesto toho, aby zobrazil hodnotu, ktorú nepotvrdil.

## 📱 Prístup z telefónu a upozornenia 🧰

Bezplatný zabezpečený odkaz na dosiahnutie Toolkitu odkiaľkoľvek — **bez zakladania účtu, bez nastavovania
smerovača, bez presmerovania portov** — plus **QR kód** na pridanie na domovskú obrazovku telefónu ako
aplikáciu.

Adresa je **trvalá**: zostáva rovnaká aj po reštarte kosačky alebo Toolkitu a
**pred zobrazením QR kódu sa overí, že sa naozaj pripojí**, takže nikdy nenaskenujete mŕtvy odkaz.

👉 **[Vzdialený prístup a váš telefón](Remote-Access-and-Phone-sk)** — vrátane toho, čo to znamená pre
bezpečnosť a ako to vypnúť.

**Push upozornenia** sú v tej istej sekcii: upozornenia na uzamknutej obrazovke bez aplikácie a bez Home
Assistant, cez vlastný prehliadač telefónu, zadarmo. Zapnite ich z telefónu: otvorte Toolkit z jeho
vzdialeného odkazu https, pridajte ho na plochu (jedno ťuknutie na Androide; dve ťuknutia na iPhone, zobrazené na stránke)
a stlačte **Zapnúť pre tento telefón**. Rovnaké správy a rovnaký zoznam **Ktoré upozornenia** ako
kanál Home Assistant; naraz len jeden kanál. Celá stránka: **[Push upozornenia](Push-Notifications-sk)**.

**Vlastné upozornenia Lymow** *(v2.8.1)*: správy, ktoré dostáva oficiálna aplikácia (spustenie kosenia, dážď, poruchy
nabíjania), prichádzajú rovnakým kanálom, jedna pri každej udalosti. **Úroveň upozornení** zobrazená pri nich je vlastné
nastavenie oficiálnej aplikácie pre každú kosačku; Toolkit ju drží na **Všetko** a je uzamknutá, pretože Toolkit sa
na tieto správy aj prebúdza a reaguje na ne. Čo príde do vášho telefónu, sa stále vyberá v **Ktoré upozornenia**.

**Zostať neustále pripojený** *(v2.8.1, v časti Pripojenie)*: prepínač, predvolene vypnutý. Keď kosačka
minútu stojí a nie je čo zaznamenávať, Toolkit sa odpojí od cloudu Lymow, ako to robí zatvorená oficiálna aplikácia,
a znova sa pripojí v okamihu, keď Lymow oznámi, že sa kosačka spustila, pokračovala alebo zastavila pre chybu,
keď otvoríte stránku, pošlete príkaz, pred plánom Toolkitu a pre kameru. Zapnuté = zostať pripojený
nepretržite, ako predtým. Pozrite **[Rozšírené údaje](Advanced-Data-Tab-sk)** → Komunikácia s cloudom.

**Priorita siete** *(v2.8.6, v časti Pripojenie)*: vlastné nastavenie kosačky, rovnaké ako v oficiálnej aplikácii
v Settings → Network → Network Priority, pre každú kosačku zvlášť. **Uprednostniť WiFi**: kosačka používa Wi-Fi, keď je
k dispozícii, a ak Wi-Fi vypadne, sama prejde na 4G. **Uprednostniť 4G**: keď je k dispozícii 4G, vždy používa mobilné
dáta — môžu sa účtovať poplatky za mobilné dáta. Toolkit sa pred prepnutím opýta a oznámi, keď kosačka zmenu potvrdí.


## 🌱 Prahy čerstvosti 🧰

Koľko dní, kým zóna zoranžovie, a koľko, kým sčervenie. Popísané v
**[Kalendár a plánovanie](Calendar-and-Scheduling-sk)**.

## 🛰 Presnosť RTK a limity spojenia 🧰

Aký presný musí byť GPS fix, kým Toolkit kosačku pozastaví, a čo sa stane pri prerušenom rádiovom spojení —
oboje nastaviteľné **pre jednotlivé zóny alebo prechody**, nielen globálne, plus vzdialenosť „preskočiť blízko stanice“
pre každú z nich. Tieto ovládacie prvky sídlia v nastaveniach mapy **Teplotná mapa presnosti (🛰)** a **Teplotná mapa spojenia (📡)**,
kde môžete zóny vidieť a vybrať.

👉 **[Teplotné mapy RTK a spojenia](RTK-and-Link-Heat-Maps-sk)**

## 🔑 Heslo panela

Heslo chrániace samotnú webovú stránku — oddelené od vášho účtu Lymow. Je to to, čo
zabráni komukoľvek inému vo vašej sieti (alebo na internete, ak ste zapli vzdialené spojenie) v
riadení vašej kosačky. Zvoľte si silné.

## 🔔 Aktualizácie ✅

Novinka vo **v1.44.0**. Oznámi vám, keď je vonku nová verzia, a na Windows, macOS a Linuxe ju za vás dokáže
nainštalovať.

| Ovládací prvok | Čo robí |
|---|---|
| **Skontrolovať aktualizácie** | Pozrieť sa práve teraz namiesto čakania na nasledujúcu naplánovanú kontrolu |
| **Ako často** | Hodiny, dni, týždenne, mesačne — alebo nikdy |
| **Inštalovať aktualizácie automaticky** | Predvolene vypnuté. Inštaluje v čase, ktorý nastavíte nižšie |
| **Inštalovať o** | Čas dňa pre automatické inštalácie — vyberte taký, keď je kosačka zvyčajne zadokovaná |
| **Verzia na vrátenie** | Vrátiť sa na staršiu verziu (len v1.44.0 a novšie) |

**Nikdy sa neinštaluje, kým kosačka pracuje** — ak **ktorákoľvek** kosačka na účte kosí, je pozastavená,
dokuje alebo sa vracia, aktualizácia počká, kým budú všetky zadokované alebo nečinné, namiesto toho, aby vynechala celý deň
(od v2.8.1 platí pre každú kosačku, nie iba pre tú na obrazovke).

**v2.8.1 raz zapne automatické aktualizácie v každej inštalácii** (v čase nastavenom tu, keď sú všetky kosačky
nečinné), s oznámením; ak ich tu vypnete, zostanú vypnuté. Na Linuxe a macOS aktualizácia nainštaluje balíky novej
verzie skôr, než vymení akýkoľvek súbor.

**Inštalovať o** beží podľa vašej sekcie **Časové pásmo** vyššie, nie podľa
hodín stroja, na ktorom Toolkit beží — NAS alebo server je veľmi často nastavený na UTC. Opravené vo v1.45.0.

Na **Dockeri** a v **Home Assistante** sa Toolkit nedokáže nahradiť sám, takže jeho vlastné ovládacie prvky automatickej
inštalácie sú tam skryté: Docker sa aktualizuje pomocou `docker compose pull` (karta Aktualizácie má podrobný postup
**Zapnúť automatické aktualizácie** s Watchtower, v2.8.1) a v Home Assistante Toolkit pre doplnok zapne vlastné
prepínače Home Assistantu **Automatická aktualizácia** a **Watchdog** (v2.8.1) a oba prepínače tu zobrazuje.

Ponúkajú sa len skutočné vydania; testovacie zostavy sa nikdy neinzerujú. Kontrola sa verejnej stránky vydaní na
GitHube spýta, aká je najnovšia verzia — nič o vás ani o vašej kosačke sa neodosiela a môžete to
úplne vypnúť.

Docker a Home Assistant zobrazujú oznámenie, ale aktualizujú sa vlastným spôsobom — pozri
**[Aktualizácia](Updating-sk)**.

## Nenachádzate nejaké nastavenie?

Niektoré veci sídlia tam, kde ich používate, a nie v Nastaveniach:

| Hľadáte | Nájdete tu |
|---|---|
| Výška kosenia, rýchlosť, vzor, uhol, rozostup, poradie kosenia | **Nastavenia kosenia** na mape — **[Nastavenia kosenia](Cutting-Settings-Explained-sk)** |
| Rýchlosť nožov pre jednotlivé zóny, limity RTK pre jednotlivé zóny | Nastavenia prekryvov mapy — **[Teplotné mapy RTK](RTK-and-Link-Heat-Maps-sk)** |
| Farba pokosenej plochy a jej vymazanie | Rad prekryvov na mape — **[Prehľad](Overview-Tab-sk)** |
| Voľba Wi-Fi/4G kamery | **[karta Ovládanie](Remote-Tab-sk)** |
| Úrovne signálu kamery — úroveň znovupripojenia, minimum 4G, kedy Auto odchádza a vracia sa | Sekcia **Kamera** vyššie |
| Plány | **[Kalendár](Calendar-and-Scheduling-sk)** |
