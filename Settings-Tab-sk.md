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
| **Bezpečnosť, ochrany, pásma teplotných máp a čerstvosť** | celý panel Bezpečnosť plus prahy pásiem teplotných máp a prahy dní čerstvosti |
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

*(v1.55)* Dva **nezávislé** systémy, každý s vlastným prepínačom:

- **Bezpečnostná automatická pauza** – zastaví kosačku, keď sa objaví porucha alebo odpor, kým ešte ide. Jej prepínač riadi len tieto dve pravidlá.
- **Automaticky vymazať poruchy a pokračovať** – vymaže chybu, počká, pokračuje, overí, že kosačka pracuje, a opakuje to až **Pokusy** krát. **Každá porucha, ktorú kosačka môže nahlásiť, sa reštartuje, ak ju nevylúčite** v zozname porúch, ktorý ich zobrazuje všetky zoskupené podľa časti stroja, z ktorej pochádzajú. Riadok môže mať vlastný počet pokusov namiesto globálneho. **Vypnutá** porucha nie je ignorovaná – kosačka stále zastaví a stále dostanete upozornenie; len sa za vás nereštartuje.

Vypnutie jedného systému nikdy nevypne druhý. Nastavenie, ktoré potrebuje iný prepínač, je sivé, kým ten prepínač nie je zapnutý – vždy na tej istej obrazovke – a inak ho Toolkit odmietne zapnúť.

**Niektoré poruchy vždy potrebujú vás** – zdvihnutá, naklonená, nebezpečný svah, mimo hraníc. Sú uvedené pod **Bezpečnostne kritické**, zamknuté: Toolkit kosačke neposiela vôbec nič, kým je niektorá aktívna.

Funguje to len počas behu Toolkitu, a preto je dôležitá vždy zapnutá služba.

Tu sídli aj **🛟 Zdvihnúť mechanizmus pri uviaznutí** — pri zaseknutí noža, uviaznutej kosačke alebo prešmykovaní
kolesa zdvihne mechanizmus, pokračuje a po čistom prejazde sa vráti na vašu výšku, s obmedzením počtu pokusov.

Aj **🏠 Kosačka sa pri chybe vráti do stanice** je tu. To je nastavenie **v samotnej kosačke** —
rovnaké, aké má oficiálna aplikácia Lymow — zobrazené a nastaviteľné tu, aby sa obe aplikácie vždy zhodovali. V praxi
prebíja automatické pokračovanie: kosačka zamieri domov v priebehu niekoľkých sekúnd od chyby, dávno pred uplynutím
čakania automatického pokračovania. Vypnite ho, ak by ste radšej, aby Toolkit znova rozbehol zastavenú kosačku na mieste.

👉 Úplné podrobnosti, každá možnosť a čo zámerne neurobí:
**[Bezpečnostné ochrany a automatické obnovenie](Safety-Guards-and-Auto-Recovery-sk)**

## 💾 Mapy — záloha a obnovenie ✅

Zálohujte si aktuálnu mapu, **pomenujte** svoje zálohy, **obnovte** uloženú mapu a **skopírujte mapu
medzi dvoma kosačkami**, ktoré zdieľajú tú istú základňovú stanicu RTK. **Stiahnuť všetky mapy do tohto PC** ich uloží
do priečinka Stiahnuté súbory vášho prehliadača ako `.zip` (len desktopové prehliadače).

👉 **[Mapy, zóny a zálohy](Maps-Zones-and-Backups-sk)**

## 🌍 Účet ✅

Prihláste sa z **ktoréhokoľvek regiónu** — USA, Európa, Sydney, Hongkong — a v hlavičke je tlačidlo **Odhlásiť sa**
na prepnutie regiónu alebo účtu. Ak sa vaša kosačka v zozname neobjaví, takmer vždy je za tým
región. Pozri **[Prvé spustenie a prihlásenie](First-Run-and-Sign-In-sk)**.

## 📶 Kamera — úrovne signálu 🧰

*(v1.56)* Kedy sa živá kamera znova pripojí a kedy **Automaticky** prepína medzi Wi-Fi a 4G, boli
doteraz pevné čísla vo vnútri Toolkitu. Teraz si ich nastavíte sami, **pre každú kosačku**, a
ukladajú sa priamo v Toolkite – takže každý prehliadač a telefón, z ktorého sa prihlásite, používa
rovnaké úrovne a aktualizácia ich zachová. Predvolené hodnoty sú presne to, čo Toolkit robil, kým
tieto ovládacie prvky existovali, takže sa nič nezmení, kým nepohnete posuvníkom.

| Ovládací prvok | Predvolené | Čo robí |
|---|---|---|
| **Iba Wi-Fi — znova pripojiť, keď je Wi-Fi signál aspoň** | -70 dBm | Po strate obrazu v režime iba Wi-Fi Toolkit počká, kým kosačka vo vašej sieti dvakrát po sebe odpovie s týmto signálom alebo lepším, a potom sa sama znova pripojí. Znížte ju (smerom k -95 dBm), ak vaša kosačka pracuje v časti záhrady so slabým signálom a kamera sa tam nikdy nevrátila. |
| **Pred každým pokusom 4G počkať na minimálny signál 4G** | Vypnuté | Vypnuté: stratený obraz 4G sa skúša znova každých 5 sekúnd bez ohľadu na signál. Zapnuté: každý pokus najprv počká, kým signál 4G kosačky dosiahne posuvník, ktorý sa potom zobrazí (predvolené -90 dBm). Kosačka, ktorá nehlási žiadnu hodnotu 4G, aj tak skúša načas. |
| **Automaticky — opustiť Wi-Fi v prospech 4G podľa** | Stratené snímky, 5 za sekundu | Čo prinúti Automaticky vzdať sa obrazu cez Wi-Fi. **Stratené snímky** posudzujú samotný obraz: dve sekundy po sebe, keď sa stratí viac snímok než číslo na posuvníku oproti bežnej frekvencii (obraz beží približne 10 snímok za sekundu, takže 5 je polovica), prepnú na 4G. **Wi-Fi signál (dBm)** posudzuje signál hlásený kosačkou: tri čítania po sebe na úrovni posuvníka alebo pod ňou prepnú a signál, ktorý je takto nízky už pri otvorení kamery, ide rovno na 4G. Obraz pod 3 snímky za sekundu je vždy dôvodom na prepnutie. |
| **Automaticky — vrátiť sa na Wi-Fi, keď je Wi-Fi signál aspoň** | -70 dBm | Keď je Automaticky na 4G, kontroluje každých 8 sekúnd; dve kontroly po sebe s týmto signálom alebo lepším vrátia obraz na Wi-Fi a prestanú používať mobilné dáta. Vždy sa drží aspoň 5 dBm nad úrovňou opustenia, aby Automaticky nemohlo preskakovať tam a späť – pohnete jedným posuvníkom a druhý ho nasleduje, a Toolkit vám to povie. |

**Práve teraz** ukazuje aktuálne hodnoty Wi-Fi a 4G kosačky (a počas bežiaceho obrazu Wi-Fi v
režime Automaticky aj jeho snímkovú frekvenciu a stratené snímky), takže úroveň nastavujete so
skutočným číslom pred očami. **Obnoviť predvolené** vráti túto kosačku na čísla vyššie.

dBm je sila signálu a je záporná: **bližšie k 0 je silnejší** – -65 dBm je silný, -95 dBm veľmi
slabý. Samotná živá kamera a voľba Automaticky / Wi-Fi / 4G sú na
**[karte Diaľkové ovládanie](Remote-Tab-sk)**.

## 🌙 Jazda v noci so svetlami 🧰

Toto je vlastný **Režim svetlometov** kosačky (to isté nastavenie ako v aplikácii Lymow), nastavovaný odtiaľto.
Toolkit zapíše okno **do kosačky**, overí, že ho kosačka prijala, a kosačka ho potom
vykonáva sama — či je Toolkit otvorený, alebo nie. *(v1.60)*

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

**Ručné** ťuknutie na svetlo ho prepne hneď, na kamere alebo na karte **[Prehľad](Overview-Tab-sk)**.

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

**Upraviť podľa letného času** — nechajte to **zapnuté** a hodiny sa budú posúvať so sezónami tak,
ako to robí váš región, takže 8:00 večer zostane 8:00 večer v lete aj v zime. Vypnite to a Toolkit
drží celý rok jeden pevný posun od UTC: New York zostane na UTC−05:00 aj v júli.
Panel zobrazuje posun, na ktorom je práve teraz, a upozorní vás, keď sa pevný posun odchýli o hodinu
od hodín vášho regiónu.

## 🔋 Automatické dobitie ✅

Zadokovanie pri nízkej batérii a potom pokračovanie v kosení po nabití. Je to skutočné nastavenie kosačky, takže ho
vidí aj oficiálna aplikácia.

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

Tri skutočné nastavenia kosačky, každé zobrazuje **na čo je vaša kosačka práve nastavená**, aby ste ich
mohli porovnať s oficiálnou aplikáciou.

| Nastavenie | Čo robí |
|---|---|
| **Kosenie v daždi** | Či bude kosačka kosiť v daždi. Keď je vypnuté a zistí sa dážď, kosačka sa vráti do stanice a dostanete upozornenie — a plán, ktorý sa spustí počas dažďa, kosenie nezačne. |
| **Parkovacia brzda pri nabíjaní** | Parkovacia brzda pre stanicu: **Zapnuté** zamkne kolesá kosačky, kým sa nabíja, aby sa nemohla rozkotúľať ani byť odtlačená z nabíjacích kontaktov. **Vypnuté** ich ponechá voľné. *(Pred v1.48.1 nazvané „Charging lock“.)* |
| **Trasa návratu do stanice** | Cesta domov. **Priama trasa** ide rovno naprieč trávnikom; **Po obvode** ide namiesto toho okolo okraja zóny — dlhšie, ale drží sa hranice. *(Nové vo v1.48.1.)* |

Všetky tri sú uložené **v kosačke**, takže platia aj pre plánované kosenia a pre kosenia spustené z
oficiálnej aplikácie. Keď niektoré zmeníte, Toolkit ho z kosačky načíta späť a nahlási ho ako uložený až
vtedy, keď to kosačka potvrdí.

> **Opravené vo v1.48.1:** ktorékoľvek z týchto nastavení, ktorého hodnota je „nula“ — **Kosenie v daždi → Vypnuté**,
> **Parkovacia brzda pri nabíjaní** a **Po obvode** — sa cestou do kosačky zahadzovalo, ktorá si
> potom ponechala to, čo už mala. Zdalo sa, že ich voľba funguje, a nič nezmenila. Teraz sa uplatňujú
> správne.

Rozbaľovacie ponuky už nezobrazujú „Select…“ — každá začína na skutočnom nastavení vašej kosačky. Kým kosačka
nejaké nenahlási, ovládací prvok počká, namiesto toho, aby zobrazil hodnotu, ktorú nepotvrdil.

## 📱 Telefón a vzdialený prístup 🧰

Bezplatný zabezpečený odkaz na dosiahnutie Toolkitu odkiaľkoľvek — **bez zakladania účtu, bez nastavovania
smerovača, bez presmerovania portov** — plus **QR kód** na pridanie na domovskú obrazovku telefónu ako
aplikáciu.

Adresa je **trvalá**: zostáva rovnaká aj po reštarte kosačky alebo Toolkitu a
**pred zobrazením QR kódu sa overí, že sa naozaj pripojí**, takže nikdy nenaskenujete mŕtvy odkaz.

👉 **[Vzdialený prístup a váš telefón](Remote-Access-and-Phone-sk)** — vrátane toho, čo to znamená pre
bezpečnosť a ako to vypnúť.

## 🌱 Prahy čerstvosti 🧰

Koľko dní, kým zóna zoranžovie, a koľko, kým sčervenie. Popísané v
**[Kalendár a plánovanie](Calendar-and-Scheduling-sk)**.

## 🛰 Presnosť RTK a limity spojenia 🧰

Aký presný musí byť GPS fix, kým Toolkit kosačku pozastaví, a čo urobí výpadok rádiového spojenia – oboje možno nastaviť **pre zónu alebo kanál**, nielen globálne, plus pre každé vzdialenosť „preskočiť pri stanici“. Tieto ovládacie prvky sú v nastaveniach mapy **Mapa presnosti (🛰)** a **Mapa spojenia (📡)**, kde zóny vidíte a vyberáte. *(v1.55)* Každý strážca beží na vlastnom prepínači – už nepotrebuje zapnutý hlavný prepínač vo Varovania a chyby.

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

**Nikdy neinštaluje, kým kosačka pracuje** — ak kosí, je pozastavená, dokuje alebo
sa vracia, aktualizácia počká, kým bude zadokovaná alebo nečinná, namiesto toho, aby vynechala celý deň.

**Inštalovať o** beží podľa vašej sekcie **Časové pásmo** vyššie, nie podľa
hodín stroja, na ktorom Toolkit beží — NAS alebo server je veľmi často nastavený na UTC. Opravené vo v1.45.0.

Na **Dockeri** a v **Home Assistante** sa Toolkit nedokáže nahradiť sám, takže ovládacie prvky automatickej inštalácie
sú tam skryté, namiesto toho, aby sa zobrazovali a nič nerobili: Docker sa aktualizuje pomocou
`docker compose pull` a doplnok sa aktualizuje z vlastnej stránky v Home Assistante.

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
| Plány | **[Kalendár](Calendar-and-Scheduling-sk)** |
