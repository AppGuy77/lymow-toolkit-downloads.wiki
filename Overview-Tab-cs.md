🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt) · [🇨🇳 简体中文](Overview-Tab-zh) · [🇵🇱 Polski](Overview-Tab-pl) · [🇭🇷 Hrvatski](Overview-Tab-hr) · [🇸🇮 Slovenščina](Overview-Tab-sl) · [🇳🇴 Norsk bokmål](Overview-Tab-nb) · [🇲🇾 Bahasa Melayu](Overview-Tab-ms) · [🇮🇳 தமிழ்](Overview-Tab-ta)

# 📊 Karta Přehled

Vaše hlavní obrazovka: živý stav, mapa a ovládací prvky, které sekačkou skutečně pohybují.

> **Dvě značky používané v celé této wiki**
> ✅ **Také v oficiální aplikaci** — mění to skutečné nastavení sekačky nebo vašeho účtu, takže
> to vidí i oficiální aplikace Lymow.
> 🧰 **Pouze Toolkit** — oficiální aplikace tohle neumí. Přesto to působí na vaši skutečnou sekačku, ale
> jen dokud Toolkit běží.

## Uspořádání stránky 🧩 🧰 *(v2.9)*

**🔒 Rozvržení** na pravém konci řádku karet odemkne kartu Přehled (a na její vlastní kartě také kartu Ovládání), abyste ji
mohli uspořádat. Po každém načtení stránky je vše zamčené, takže se nic omylem nepohne, a když stránku opustíte, znovu se zamkne.

- Sekci přetáhněte za její úchyt **⠿**. Ukazatel ukáže, kam se sekce přesune:
  - **modrá čára přes celý řádek** — *Nový řádek*: sekce tam dostane vlastní řádek;
  - **oranžová čára na sekci** — *Stejný sloupec*: sekce se zařadí do sloupce dané sekce, nad ni nebo pod ni;
  - **oranžový obrys** s čárou na jedné straně — *Vedle*: nový sloupec hned vedle ní, na té straně (nejvýše tři
    sloupce v řádku).
- Přetažením **hranice mezi dvěma sloupci** nastavíte jejich šířku a přetažením **spodního okraje** sekce její výšku
  (dvojklikem na tento okraj změnu vrátíte).
- **Položky stavové lišty** *(v2.9.2)*: když je rozvržení odemčené, stavová lišta mapy ukazuje každou položku jako štítek — klepnutím ji
  zobrazíte (✓) nebo skryjete (+): GPS / RTK, Baterie, WiFi, 4G, Stav, Průběh sekání, Poloha, Poslední dokončené sekání. Karta Ovládání
  si pro své pohledy kamery uchovává vlastní výběr; telefon a počítač si každý uchovávají svůj.
- Rozvržení se ukládá v Toolkitu, takže každý prohlížeč ukazuje stejnou stránku. Telefon ukazuje jeden sloupec ve stejném
  pořadí; otočený na šířku využije celou svou šířku.
- **Resetovat rozvržení** (zobrazené, dokud je stránka odemčená) vrátí stránku do původní podoby.

**Na telefonu** *(v2.9.2)*, na výšku i na šířku, jsou záhlaví a karty v nabídce **☰** v pravém horním
rohu — výběr sekačky a její připojení, karty, 🔒 Rozvržení, tlačítka nápovědy a účtu a odkaz pro tuto síť —
takže stránka začíná úplně nahoře.

## Stavová lišta 🧰

Kompaktní lišta přes celý horní okraj, která se překrývá i s kamerou na celou obrazovku a s mapou:

- **Špendlík přesnosti RTK** — zelená = Fixed (centimetrová přesnost), oranžová = Float (přibližná), červená = bez fixu — s aktuální hodnotou, např. ±0,02 m. Barva je verdikt Toolkitu ze dvou údajů, příznaku polohování sekačky a čerstvého vlastního stavu RTK přijímače; když se neshodnou, popisek špendlíku říká, který rozhodl.
- Ukazatel **baterie** a procenta.
- **Stavové** slovo — Seká, Pozastaveno, Vrací se do stanice, Nabíjí se, Chyba a tak dále.
- Ikony **WiFi** a **4G** — které spojení sekačka právě používá.

- **% postupu** aktuálního sekání.
- **📡 rychlost spojení** — živý počet bitů za sekundu na rádiovém spoji RTK.

## Nástěnka 🧰

Dlaždice **nad mapou** ukazují totéž v plném rozsahu: **Baterie**, **Stav**, **GPS / RTK**,
**WiFi / 4G** (nejdřív řádek WiFi, pod ním 4G), **Poloha**, **Průběh sekání** a **Poslední dokončené
sekání**. Vedle nadpisu Nástěnka jsou tři tlačítka: kulaté 💡 **světlo** — stejné jako na
kameře (svítí = zapnuto, tmavé = vypnuto, čárkované = sekačka své světlo zatím nenahlásila); klepnutím světlo
přepnete a v **[kartě Ovládání](Remote-Tab-cs)** se dozvíte, jak si to Toolkit nechá sekačkou potvrdit —
📷 **kamera**, která otevře vlastní okno živé kamery této sekačky (i v režimu flotily: jen tato sekačka, nikdy
mřížka), a 🎯 **vycentrovat**, které skočí mapou na tuto sekačku. V režimu flotily má každý řádek svá vlastní tři.

- **▾ / ▸ rozbalí nebo sbalí** nástěnku. Rozbalená ukazuje každou dlaždici; sbalená ukazuje jen
  dlaždice, které jste ponechali, jako jeden kompaktní pruh s počtem — nebo jen řádek s názvem, když není ponechána žádná.
- **Klepnutím na dlaždici ji ponecháte.** Když je přehled rozbalený, klepnutí dlaždici ponechá pro sbalené zobrazení a
  dá jí zelený rámeček; dalším klepnutím ji uvolníte. Žádná zaškrtávací políčka. Baterie, Stav a GPS / RTK jsou
  zpočátku ponechány; uvolněte je všechny a nic se samo nevrátí.
- **Co se pamatuje kde.** Otevřeno či zavřeno je volba zobrazení, takže se pamatuje na tomto zařízení —
  na počítači otevřeno, na telefonu sbaleno, dokud nerozhodnete jinak. Ponechané dlaždice se pro danou sekačku
  ukládají na serveru, takže každý prohlížeč i telefon ukazuje stejný pruh.
- **V režimu flotily** je nástěnka strom: jeden řádek na sekačku, každý s vlastním ▾ / ▸, barvou
  rámečku, 💡 světlem a dlaždicemi. Tlačítko Nástěnka sbalí celý strom do jednoho řádku (kolik
  sekaček); tlačítko řádku sbalí danou sekačku na její ponechané dlaždice.
- **Dlaždice vyplňují celou šířku** *(v2.9)* a dlaždice, která toho má víc co říct, dostane víc místa.
- **Minimální** *(v2.9)*, přepínač v záhlaví Nástěnky, ukazuje u každé dlaždice jen její název a hodnotu, na jednom řádku, pokud se vejdou; podrobnosti
  dlaždice najdete v její nápovědě. Telefony začínají v režimu Minimální a telefon i počítač si každý pamatuje vlastní volbu.

Pokud spojení s cloudem Lymow není v pořádku, záhlaví to poctivě řekne —
„znovu se připojuje…“ nebo „tento účet používá jiná aplikace“, když jediné povolené spojení
vašeho účtu obsadilo něco jiného (viz **[Řešení potíží](Troubleshooting-cs)**).

## Mapa 🧰

Vaše skutečné RTK zóny, vykreslené nad satelitními nebo uličními snímky.

- **Satelitní** a **Uliční mapa** se přepínají nezávisle. Vypněte **obě** a podklad se úplně
  skryje — uvidíte jen své zóny, zcela offline a mnohem přehledněji na pomalém připojení.
  Stejná volba platí i pro minimapu v pohledech kamery.
- **🔓 Odemknout snímky** / **🔒 Zamknout snímky** — satelitní snímky bývají o něco málo posunuté. Odemkněte,
  **přetáhněte snímek**, dokud nesedí na vaše skutečné zóny, a pak ho znovu zamkněte. **Vaše zóny se nikdy
  nepohnou — jen obrázek na pozadí**. Zarovnání je **jedno nastavení na lokalitu a
  poskytovatele snímků**: všechny sekačky na tom pozemku, každý prohlížeč, minimapy kamer i odkaz pro telefon používají
  totéž (sekačka nepřiřazená k žádné lokalitě sdílí jedno zarovnání pro celý účet). Při
  **dvou a více základnách RTK** má každá základna vlastní zarovnání *(v2.8.0)* — viz
  **[Více základen RTK](RTK-and-Link-Heat-Maps-cs)**; popisek vedle zámku pak říká, pro kterou základnu je snímek
  zarovnán.
- Sekačka, nabíjecí stanice a základna RTK jsou vykresleny ve **skutečné reálné velikosti** (sekačka je
  56 cm široká) a při přiblížení zůstávají správně velké. Sekačka mezi aktualizacemi GPS plynule klouže
  místo poskakování.
- **📷 Ikona kamery** (vpravo nahoře) otevře živé zobrazení, aniž byste opustili mapu. Kamera už není jen ke sledování: přímo na obraze jsou **Spustit sekání / Pozastavit / Pokračovat**, **Do stanice** (které se při poruše změní na **⚠ Vymazat poruchu**) a **Zrušit úlohu**, takže můžete jednat podle toho, co vidíte — vymazat poruchu, poslat do stanice, zrušit — aniž byste kameru zavírali. Banner vám oznámí, pokud se sekačka zastavila kvůli poruše. Přepínač **Ponechat kameru zapnutou** (v okně i v jeho celoobrazovkovém režimu) udrží živé zobrazení v chodu, když kliknete do jiného okna nebo okno minimalizujete, místo aby se kvůli úspoře dat zastavilo — týká se jen této kamery, nikdy dálkového ovládání, a na 4G nadále používá mobilní data, dokud je okno skryté.
- **🎯 Vycentrovat na sekačku** (hned pod ikonou kamery) přesune mapu na sekačku a přiblíží se
  k ní — pro případy, kdy jste odjeli pohledem přes celý pozemek nebo jste přiblížení v zóně
  a stroj nemůžete najít. V režimu flotily, když je na jedné mapě několik sekaček, otevře výběr, abyste vybrali, na kterou sekačku vycentrovat; sekačka, která zatím nenahlásila živou polohu, se zobrazí, ale zašedle. Pohne to jen mapou: sekačky se to nedotkne a vaše překryvy a
  zarovnání snímků zůstanou tak, jak byly. Přibližuje pouze **dovnitř**, takže když na to klepnete, když už jste
  blízko, jen se znovu vycentruje, aniž by vás to vytrhlo zpět ven, a poté nepokračuje ve sledování.

### Nastavení mapy se dá sbalit

Každý ovládací prvek mapy je v jednom rámečku **Nastavení mapy** nad mapou — pozadí a
snímky (Satelitní, Uliční mapa, poskytovatel, zámek snímků, další mapy, znovu načíst) a překryvy
(Posekáno, Teplotní mapa přesnosti, Teplotní mapa spojení, Čerstvost, Označit při chybě). Pomocí ▸ vedle názvu
se sbalí na řádek s názvem. Sbalení skryje ovládací prvky, ne kresbu: překryv, který jste zapnuli, na mapě
zůstane. *(v2.9.2)* Zda je otevřený, nebo zavřený, se ukládá společně pro všechny telefony a zvlášť pro všechny počítače, takže
všechny vaše telefony ukazují totéž; na telefonu je zpočátku zavřený. Na celé obrazovce mapa vyplní obrazovku a tyto
přepínače jsou pod stavovou lištou.

### Překryvy mapy

### Výběr sekačky

Rozbalovací nabídka nahoře volí, kterou sekačku Toolkit ovládá — řídí se jí každá karta. Slovo za
názvem udává dostupnost dané sekačky. Od verze **v1.48.2** se znovu kontroluje během používání
Toolkitu, a dokud jste připojeni, vychází z dat, která od dané sekačky skutečně přicházejí; předtím
se načetlo jednou při spuštění a už nikdy, takže sekačka, která v tu chvíli spala, mohla ukazovat
**(offline)** po celou dobu běhu Toolkitu, přestože měla na obrazovce živá data. Pokud stav nelze
potvrdit, zobrazí se název samotný, a ne slovo, za kterým si nelze stát.

Řada přepínačů určuje, co se navrch vykreslí. Každý si pamatuje, zda jste ho nechali zapnutý.

| Překryv | Co ukazuje |
|---|---|
| **Posekáno** | Skutečně posekaná plocha, jak ji hlásí sama sekačka — včetně vynechaných míst |
| **🛰 Teplotní mapa přesnosti** | Jak dobrý je fix GPS/RTK po celém vašem pozemku |
| **📡 Teplotní mapa spojení** | Jak zdravý je rádiový spoj mezi základnou RTK ↔ sekačkou v jednotlivých místech |
| **Čerstvost** | Každá zóna obarvená podle toho, jak dlouho je od jejího posledního úplného posekání |
| **📍 Označit při chybě** | Umístí značku tam, kde sekačka narazila na vámi zvolený kód závady — v rámci celé flotily |

**Teplotní mapa přesnosti** a **Teplotní mapa spojení** mají vlastní stránku:
**[Teplotní mapy RTK a spojení](RTK-and-Link-Heat-Maps-cs)**. **Čerstvost** je popsána v
**[Kalendář a plánování](Calendar-and-Scheduling-cs)**.

### Překryv Posekáno podrobně

Tenhle vám ukáže **vynechané pruhy a překryvy**.

- Vybarvuje **plochu, kterou sekačka hlásí jako posekanou** — není to odhad ani tenká stopa
  navzorkovaných bodů. Používá vlastní záznam sekačky o posekané ploše, totéž co kreslí aplikace
  Lymow, a to zahrnuje i **neposekaná místa uvnitř zóny**, která prosvítají,
  takže přesně vidíte, co se vynechalo.
- **Stíhá to i během probíhajícího sekání**, takže můžete sledovat, jak se trávník vyplňuje, místo abyste
  čekali na konec sekání.
- Jen tam, kde sekačka opravdu seká (uvnitř vašich zón), **modře** tam, kde projíždí
  průchodem, a **nikdy** uvnitř zakázaných zón ani přes volný terén.
- **Vybarvení ukazuje jen to, co vaše sekačka nahlásila jako posekané.** Až do v1.48.1 se zóna vyplnila
  celá, jakmile sekačka řekla, že ji dokončila — což pokrylo i plochu, kam se sekačka nikdy nedostala:
  kolem překážek, pruhy, které přeskočila, rohy, do kterých nedosáhla. Od verze **v1.48.2** je
  toto vyplnění celé zóny pryč, takže dokončená zóna může vykazovat skutečné mezery. Je to záměr:
  mezera na mapě je mezera na trávníku. Platí to stejně pro běžné i křížové sekání.
- Ukazuje **aktuální relaci sekání** a přečká pauzy i dobíjení uprostřed sekání.
- **Od verze v1.47 nové sekání smaže vybarvení jen u zón, které to sekání skutečně poseká** —
  ať už přišlo z Toolkitu, z oficiální aplikace, nebo z plánu. Posekejte přední část a zadní
  zůstane přesně tak, jak jste ji nechali. Před v1.47 jakékoli sekání smazalo celou mapu pro danou sekačku.
- **Křížový přejezd u křížového sekání se vybarvuje vlastní barvou** (ve výchozím nastavení oranžovou), přes
  první přejezd, takže pruh, ke kterému ještě nedojela, se pod ním stále zobrazuje jako posekaný a vyniká.
  Barva a její průhlednost se nastavují vedle zaškrtávacího políčka **Křížové sekání** — viz
  [Nastavení sekání](Cutting-Settings-Explained-cs). Obě barvy zůstanou na mapě i po sekání,
  včetně po zrušení a návratu do stanice.
- **Barevný čtvereček** vedle přepínače je živý čtverec ukazující vámi zvolenou barvu vybarvení;
  klepnutím na něj ji změníte. Vaše volba se ukládá napříč prohlížeči.
- **Tlačítko 🗑️** vymaže vybarvení ručně. Toto vymazání je **trvalé** — už se
  později neobjeví a přečká restarty — dokud znovu neposekáte.
- Vypnutí přepínače vybarvení **jen skryje**. Záznam běží dál na pozadí.
- Uchovává se **pro každou sekačku zvlášť** a přečká posouvání, přibližování, opětovná připojení, restarty
  aplikace i přepínání sekaček.

**Sekání spuštěná z oficiální aplikace Lymow.** Když se sekání spustí z oficiální aplikace — nebo
plánem nastaveným v ní — sekačka nikdy Toolkitu neřekne, které zóny to sekání pokryje; hlásí
zóny až tak, jak je dokončuje. Sekání spuštěná z Toolkitu to nijak neovlivní. V praxi: pokud se
sekání spuštěné z aplikace zruší v půlce, Toolkit nedokáže poznat, ke které zóně to částečné
vybarvení patří, takže se při spuštění dalšího sekání smaže, místo aby se uchovalo. Zóny, které se
dokončí, se v obou případech zaznamenají správně.

### Označit při chybě podrobně 🧰

Přepínač **📍 Označit při chybě** umístí barevnou, klepnutelnou **značku na mapu přesně na místo, kde sekačka narazila na závadu** — můžete tak jít rovnou k problémovému místu na trávníku, místo abyste hádali, kde k chybě došlo.

- Otevřete jeho **⚙️** a vyberte **kódy chyb nebo varování**, které vás zajímají (například *E#44 — Nárazník zablokován*). Seznam je stejný katalog závad, který sekačka hlásí, takže se nikdy nerozejde. Stisknutím **＋** přidáte kód, **✕** jej odeberete, poté **Uložit**.
- Kódy a barva značky jsou **globální — platí pro každou sekačku**. To je režim flotily: závady každé sekačky se objevují **živě** na jedné sdílené mapě a každá značka je **označena sekačkou**, která ji vyvolala (najeďte na značku nebo na ni klepněte, abyste viděli, o kterou jde), takže překrývající se značky nejsou nikdy nejednoznačné.
- Každá závada se označí **tam, kde sekačka byla**, když k ní došlo — na stejném místě jako její ikona na mapě *(v2.9)*. Když
  ten okamžik nenesl žádnou polohu, značka použije **poslední známou polohu** sekačky a je označena jako **přibližná**
  (přerušovaný obrys a `~` na popisku). Nikdy si polohu nevymýšlí.
- **Označí se každý výskyt** *(v2.9)*. Stejný kód na stejném místě se spojí do jedné značky (**E16 ×3**, ve vyskakovacím okně
  všechny časy); jiné místo dostane vlastní značku.
- Závady se označují od okamžiku, kdy **překryv zapnete**; starší závady se zpětně nedoplňují. Značky
  **zůstávají i po opětovném načtení a restartu**, a to i u sekaček, které nejsou připojené.
- V režimu flotily se dvěma a více základnami RTK se značky posouvají spolu se zónami své sekačky. Mapa bez polohy GPS
  řekne, proč značky umístit nemůže, a když selže načítání závad, také to oznámí.
- Jedna **barva značky** pro všechny závady, nastavená v ⚙️ stejně jako ostatní barvy mapy a uložená napříč prohlížeči. Klepnutím na značku zobrazíte sekačku, kód, čas a přesnou polohu.

### Mapa si pamatuje, kde jste ji nechali *(v1.47)*

Vaše posunutí a přiblížení se uchovává **pro každou sekačku zvlášť**, takže otevření Toolkitu vás vrátí tam, kde jste byli,
místo aby vás to vyhodilo na celý pozemek. **Tlačítko 🔄️**, přímo pod tlačítkem
celé obrazovky, vrátí pohled zpět na celý pozemek.

### Náhled úhlu sekání ✔️

Když vyberete několik zón najednou, náhledy úhlu sekání a křížového sekání vykreslí **vlastní úhel
každé zóny**, místo aby jim všem vnucovaly jeden společný úhel — takže vícezónový
šachovnicový náhled je opravdu přesný.

### Výběr zón k posekání ✅

Klepnutím na zóny na mapě je vyberete.

- **Žádná umělá omezení.** Toolkit vám umožní vybrat a posekat **jakoukoli** zónu — včetně zón
  napříč více mapami a zón, které jste právě sloučili v oficiální aplikaci a ještě nemají
  název. Nezešedne ani neblokuje zóny jako „nedostupné“. Zóna je posekatelná vždy, když ji má
  **sekačka** povolenou, což je stejné pravidlo, jaké používá oficiální aplikace. Pokud se sekačka
  někam opravdu nedostane, nahlásí to *ona* jako „Zóna není dostupná“ — to rozhodnutí patří
  firmwaru Lymow, ne Toolkitu.
- **Přejmenování zóny — bez Bluetooth.** Vyberte jednu zónu a stiskněte **Přejmenovat zónu**. Nový název
  jde do sekačky přes cloud (stejný kanál, jaký používá oficiální aplikace) a Toolkit
  **zpětně načte mapu**, aby potvrdil, že se to použilo, než ohlásí hotovo. Šikovné pro pojmenování čerstvě
  sloučené zóny. Přejmenování se ukáže i v oficiální aplikaci.

Více: **[Mapy, zóny a zálohy](Maps-Zones-and-Backups-cs)**.

## Plovoucí ovládací lišta 🧰 — tohle pohne skutečnou sekačkou

Tři velká tlačítka připnutá k dolnímu okraji obrazovky, takže zůstávají na místě, i když posouváte:

- **Spustit sekání / Pozastavit / Pokračovat** — jedno tlačítko, které se řídí stavem sekačky. Pokud se sekání
  **přerušilo v půlce** — vrátilo se nabít, nebo ho jeho vlastní návrat při chybě odvezl domů — ukazuje se
  **Pokračovat**, ne Spustit sekání, protože úloha není dokončená. (Spustit sekání by tam začalo
  úplně nové sekání a zbytek posekání zahodilo.) Zatímco sekačka **jede do stanice**,
  jedinou možností je **Pozastavit**.
- **🏠 Do stanice** — pošle ji domů a nabídne *Do stanice — dobít a pokračovat* nebo *Do stanice a zrušit — jet domů, opustit sekání*.
  Automaticky se změní na **⚠ Vymazat poruchu**, když má sekačka chybu, takže ji můžete vymazat
  z téhož místa.
- **Zrušit úlohu** — zastaví sekání tam, kde je, bez návratu do stanice. Zůstává dostupné i pro
  nedokončené sekání stojící ve stanici, takže ho můžete zahodit místo pokračování.

Nedokončené sekání se také zobrazí jako **Sekání pozastaveno** s tím, jak daleko se dostalo, místo výsledku
předchozího sekání.

**Upozornění na této stránce jsou jen pro chyby** — chyby a varování ze sekačky a pokusy Toolkitu
je vymazat a pokračovat po nich. Běžné události (sekání spuštěno, zadokováno, zapsáno nastavení) jdou
do **[Protokolu událostí](Advanced-Data-Tab-cs)**, aniž by vás vyrušovaly.

Každá akce, na které záleží (Sekat, Zrušit, Do stanice), si nejprve vyžádá rychlé potvrzení a
potvrzení se objevují **uprostřed obrazovky**, takže se za nic nemohou schovat.

## Nastavení sekačky — vedle mapy ✂️

Čtyři nastavení, se kterými se seká každé sekání, mají vlastní sloupec **napravo od mapy** na
široké obrazovce (na telefonu pod ní): **Výška sekání**, **Rychlost nožů** (Eco / Standard / Power / Turbo
jako čtyři tlačítka), **Rychlost sekání** a **Rozestup drah**. **Uložit** se zeptá **Vybrané zóny** nebo **Všechny zóny**,
když jsou zóny vybrané; když není vybráno nic, uloží do všech zón *(v2.10.3)*. Před tím, než řekne, že se hodnoty
uplatnily, je načte zpět ze sekačky. Když se zobrazuje zobrazení **Tabulka** Nastavení sekání *(v2.14.5)*, tento sloupec
je skrytý — jeho čtyři nastavení jsou prvními sloupci tabulky — a mapa s tabulkou zaberou celou šířku; během
sekání zůstane jen **Jen toto sekání**. Sloupec se vrátí, jakmile přepnete na Formulář nebo panel zavřete.

### Jen toto sekání *(v2.13.1)* ✅

Dokud probíhá sekání, je nahoře v Nastavení sekačky panel **Jen toto sekání**: **Výška sekání**, **Rychlost nožů**
a **Rychlost sekání** pro právě běžící sekání — pro každou zónu v něm — aniž by se sáhlo na vaše uložená nastavení zón. Jsou to
nastavení „probíhající úlohy“ z oficiální aplikace. Stiskněte **Použít pro toto sekání**: pokud sekačka seká, Toolkit
**ji pozastaví, provede změnu a pokračuje**; pokud je už pozastavená, změna se použije a sekačka **zůstane pozastavená**, dokud
ji sami nenecháte pokračovat, až budete připraveni. Panel řekne, zda sekačka změnu **přijala, nebo odmítla** — rozhoduje sekačka,
Toolkit nikdy neřekne jen „odesláno“. U sekačky zastavené kvůli poruše je třeba poruchu nejprve vymazat.

## Nastavení sekání ✂️

Rámeček **Sekání a plánování** — pod mapou na širokém displeji, na telefonu za Nastavením sekačky —
obsahuje tlačítko **Parametry sekání**, **Naplánovat sekání**, **Vícenásobné sekání (dohánění)** a **Upravovat posun úhlu
sekání**. Parametry sekání otevřou vše ostatní o tom, *jak* seká, ve čtyřech skupinách, které se rozbalují
a sbalují pomocí ▸ vedle jejich názvů — **Vzor sekání** (vzor, úhel,
pořadí sekání, živý náhled pruhů), **Překážky**, **Obvod** (okrajová kola a směr) a
**Nastavení průchodů**. Každá skupina si na tomto zařízení pamatuje, zda jste ji nechali otevřenou. Jedno
tlačítko **Uložit** ponechá, co jste změnili, a sekačka to použije od příštího sekání.

**Formulář nebo Tabulka** *(v2.13)*: přepínač v horní části Nastavení sekání. **Formulář** je panel popsaný výše.
**Tabulka** zobrazuje každou zónu jako řádek a každé nastavení sekání jako sloupec, s řádkem **Všechny zóny** nahoře, takže
můžete zóny porovnat a změnit několik najednou — stiskněte Uložit a každá změněná buňka jde do své zóny, změna v
řádku Všechny zóny do každé zóny. Vlastní hodnota zóny je označena zeleně, neuložená buňka oranžově (počet vedle
přepínače říká kolik) a úhel křížového sekání se zobrazuje jen na řádku se Šachovnicí. Klepnutím na název sloupce (na telefonu na
název nastavení) podle něj zóny **seřadíte** a dalším klepnutím pořadí obrátíte *(v2.14.5)*; nebo zónu přetáhněte za její úchyt **⇅** tam,
kam chcete. Pořadí se pamatuje pro každý prohlížeč a telefon a nemění pořadí, ve kterém sekačka
seká. Najeďte myší na název zóny nebo na něj klepněte a uvidíte **její linie sekání** v úhlu, který tabulka ukazuje; zatímco měníte její Úhel
pruhů, Vzor nebo Úhel křížového sekání, obrázek je vedle pole a sleduje, co píšete — na telefonu nad
klávesnicí *(v2.14.5)*. Na telefonu se mřížka otočí na šířku s připnutými názvy nastavení; v režimu flotily dostane každá
sekačka vlastní tabulku. Volba se pamatuje.

Existuje jedno pravidlo, které rozhoduje, zda se nastavení uloží pro konkrétní zóny, nebo pro vše,
a než cokoli změníte, vyplatí se mu porozumět:

👉 **[Nastavení sekání vysvětleno](Cutting-Settings-Explained-cs)**

## Vícenásobné sekání (dohánění) ⧉ 🧰

Pro vysokou nebo přerostlou trávu: posekejte vybrané zóny **několikrát v jednom běhu**, každý průjezd v jeho
**vlastní výšce sekání**, takže trávu srazíte postupně, místo abyste ji seřízli až na kořínek.

- Zapněte **⧉ Vícenásobné sekání (dohánění)** pod ovládáním mapy.
- Přetáhněte **Počet průjezdů** (1–9) — objeví se tolik pruhů výšky sekání, jeden na každý průjezd.
- Volitelně zaškrtněte **Každý průjezd sekat pod jiným úhlem** pro čistší křížové provedení.
- **Obvod (okraj)** určuje, kdy se poseká okraj: **Každý průjezd (doporučeno)** (výchozí),
  **Pouze první průjezd**, nebo **Pouze poslední průjezd**.
- Každý průjezd může nést i vlastní **rozestup drah**, **rychlost sekání**, **rychlost nožů** a
  **vzor** — nejen výšku. Každý průjezd se na sekačce nastaví a potvrdí, než začne
  sekat, a pokud nějaký průjezd nelze nastavit, běh se **zastaví a řekne vám, které nastavení selhalo**,
  místo aby ho posekal s nastavením předchozího průjezdu.
- Stiskněte **Spustit sekání**. Běží **na vašem počítači** — stránku můžete zavřít. Karta postupu
  ukazuje **Průjezd X/N** a celkové procento.
- **Mezi průjezdy nejezdí domů.** Sekačka se normálně vrací do stanice v okamžiku, kdy sekání
  skončí; mezi průjezdy by ta cesta nic neposekala, takže Toolkit navazuje dalším průjezdem tam, kde
  sekačka stojí. Pokud je baterie opravdu slabá, smí jet nabít jako obvykle.
- Vaše uložená výška a úhel sekání se po dokončení nebo zrušení běhu **automaticky vrátí zpět**.
- **Hodiny Nerušit** *(v2.13)*: pokud začnou uprostřed běhu, vlastní úloha sekačky zůstane nedotčena (sekačka na
  tyto hodiny zaparkuje), další průjezd počká, až skončí, a pokud sekačka pár minut po jejich skončení sama
  nepokračovala, Toolkit ji pošle zpět, aby dokončila. Protokol událostí říká, kdy hodiny začaly.

## Použít více map 🧩 🧰

Položte zóny z jiné uložené mapy přes tu aktuální, klepněte na zóny napříč **oběma** mapami v
pořadí, v jakém chcete, a posekejte je všechny v jednom běhu. Obě mapy musí používat stejnou
nabíjecí stanici a základnu RTK, aby seděly. Oficiální aplikace neumí sekat napříč mapami vůbec.
Viz **[Mapy, zóny a zálohy](Maps-Zones-and-Backups-cs)**.

## Bezpečnost při více sekačkách 🔒 🧰

Pokud máte více než jednu sekačku, mapa každé sekačky se drží izolovaně. Přepnutí sekaček zobrazí
**„Načítá se aktuální mapa této sekačky…“**, dokud nedorazí vlastní živá mapa dané sekačky, takže
příkaz nikdy nemůže být odeslán proti mapě jiné sekačky — což by mohlo způsobit, že robot ztratí
svou polohu.

## Dokončení, historie a oznámení 🧰

- **Přesné dokončení.** Když sekání skončí, Toolkit načte **vlastní závěrečný report sekačky**
  o úloze — takže dostanete přesné procento dokončení a to, zda **Dokončeno** nebo **Zrušeno**,
  ne odhad. Každé dokončené sekání (procento, plocha, doba běhu) se ukládá do
  vaší historie.
- **Oznámení** v okamžiku, kdy sekačka začne sekat, pozastaví se, pokračuje, zamíří zpět do
  stanice nebo začne nabíjet — plus vlastní upozornění sekačky, jako zjištěn déšť → návrat do
  stanice, potíže s nabíjením a dostupný nový firmware.

## Živá diagnostika 🧰

Pod mapou: **stav motoru a nožů** (přehřátí, zaseknutí/odpor, nadproud, uvíznutí,
zdvih/náklon) srozumitelně, plus údaje **RTK/GPS** a **síť/mobilní síť**. Celá sada
je v **[Pokročilá data](Advanced-Data-Tab-cs)**.
