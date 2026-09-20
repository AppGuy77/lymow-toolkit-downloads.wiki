🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Karta Nastavení

Vše, co si můžete nastavit. U každého ovládacího prvku je vedle něj nápověda **?**, která
jednoduše vysvětluje, co přesně dělá — pokud lze nějakou hodnotu změnit, má i nápovědu.

> **Nastavení se projeví hned, jak je provedete**, takže náhled mapy se aktualizuje už při přetahování. To znamená,
> že nemusíte hledat tlačítko Uložit — ale zároveň to znamená, že pouhé otevření okna, jen abyste se podívali, by
> něco změnilo. Každé okno nastavení proto má tlačítko **Zrušit**, které vše vrátí přesně
> do stavu, v jakém jste ho našli, včetně barev mapy a přepínačů překryvných vrstev. **Hotovo** ponechá to, co jste změnili.

Od **v1.44.0** je Nastavení rozdělené do **sekcí na levé straně** místo jednoho dlouhého
rolování — kliknutím na sekci na ni skočíte rovnou. Na telefonu se ze sekcí stane řádek čipů podél
horního okraje. Toolkit si pamatuje, ve které jste byli naposledy.

## 🚜 Kopírovat nastavení na jiné sekačky 🧰

Zkopíruje nastavení Toolkitu z této sekačky na **jednu jinou sekačku nebo na všechny najednou** —
pro provoz několika strojů na stejné mapě, takže jednu nastavíte a zkopírujete místo opakování práce.

Zaškrtněte, co se přenese:

| | |
|---|---|
| **Nastavení zón a sekání** | limity přesnosti jednotlivých zón, režimy pojistky spojení a nastavení sekání (výška, rychlost sekání, nože, vzor, rozestup, obvod), plus vaše globální nastavení sekání |
| **Bezpečnost, pojistky, pásma teplotní mapy a čerstvost** | celý panel Bezpečnost, plus prahy pásem teplotní mapy a prahy čerstvosti ve dnech |
| **Nastavení průjezdu průchody** | režim překážek, výška žacího ústrojí v průchodu, zvednutí kol |
| **Zarovnání satelitního snímku** | posun snímku, který jste přetáhli na místo |

**Zkontrolovat, co se zkopíruje** ukáže plán dřív, než ho potvrdíte. Na žádnou sekačku se nic
neodesílá — sekačka, která není připojená, si nastavení převezme při příštím připojení. Nabíjecí
stanice, vzdálené spojení, přihlášení, historie sekání a pokrytí se nikdy nekopírují a stejně tak ani
zaznamenaná teplotní data či nasekaný nátěr: to je to, co každý stroj skutečně naměřil.

Nastavení zón se páruje podle zóny, takže sekačky musí být na stejné mapě.

## 🩹 Varování a chyby 🧰

Ta velká funkce, a důvod, proč si spousta lidí Toolkit vůbec instaluje. Na pozadí sleduje stav
sekačky *i* její chybové kódy a automaticky zasáhne — maže poruchy, pozastavuje při špatné GPS,
pokračuje, jakmile se situace zlepší. Nikdy nemění to, co sekačka *detekuje*; rozhoduje jen o tom,
co se stane dál.

*(v1.55)* Dva **nezávislé** systémy, každý s vlastním přepínačem:

- **Bezpečnostní automatická pauza** – zastaví sekačku, když se objeví porucha nebo odpor, zatímco ještě jede. Její přepínač řídí jen tato dvě pravidla.
- **Automaticky smazat poruchy a pokračovat** – smaže chybu, počká, pokračuje, ověří, že sekačka pracuje, a opakuje to až **Pokusy** krát. **Každá porucha, kterou sekačka může nahlásit, se restartuje, pokud ji nevyloučíte** v seznamu poruch, který je zobrazuje všechny seskupené podle části stroje, ze které pocházejí. Řádek může mít vlastní počet pokusů místo globálního. **Vypnutá** porucha není ignorována – sekačka stále zastaví a stále dostanete upozornění; jen se za vás nerestartuje.

Vypnutí jednoho systému nikdy nevypne druhý. Nastavení, které potřebuje jiný přepínač, je šedé, dokud ten přepínač není zapnutý – vždy na stejné obrazovce – a jinak ho Toolkit odmítne zapnout.

**Některé poruchy vždy potřebují vás** – zvednuto, nakloněno, nebezpečný svah, mimo hranice. Jsou uvedeny pod **Bezpečnostně kritické**, zamčené: Toolkit sekačce neposílá vůbec nic, dokud je některá aktivní.

Funguje jen, dokud Toolkit běží, a proto je důležitá stále běžící služba.

Tady také najdete **🛟 Zvednout žací ústrojí pro vyproštění** — při zaseknutí nožů, uvíznuté sekačce
nebo prokluzu kol zvedne žací ústrojí, pokračuje a po čistém průjezdu se vrátí na vaši výšku, s omezením počtu pokusů.

**🏠 Při chybě se sekačka vrací do stanice** je také tady. To je nastavení **v samotné sekačce** —
stejné, jaké má oficiální aplikace Lymow — zobrazené a nastavitelné zde, aby se obě aplikace vždy
shodovaly. V praxi má přednost před automatickým pokračováním: sekačka zamíří domů během několika
sekund od chyby, dávno předtím, než uplyne čekání automatického pokračování. Vypněte ho, pokud byste
radši, aby Toolkit rozjel zastavenou sekačku znovu na místě.

👉 Veškeré podrobnosti, všechny možnosti a to, co záměrně neudělá:
**[Bezpečnostní pojistky a automatické obnovení](Safety-Guards-and-Auto-Recovery-cs)**

## 💾 Mapy — zálohování a obnova ✅

Zálohujte svou aktuální mapu, **pojmenujte** své zálohy, **obnovte** uloženou mapu a **zkopírujte
mapu mezi dvěma sekačkami**, které sdílejí stejnou základnovou stanici RTK. **Stáhnout vše do tohoto
počítače** je uloží do složky Stažené soubory vašeho prohlížeče jako `.zip` (jen v prohlížečích na počítači).

👉 **[Mapy, zóny a zálohy](Maps-Zones-and-Backups-cs)**

## 🌍 Účet ✅

Přihlaste se z **kterékoli oblasti** — USA, Evropa, Sydney, Hongkong — a v záhlaví je tlačítko
**Odhlásit se** pro přepnutí oblasti nebo účtu. Pokud se vaše sekačka v seznamu neobjeví, téměř vždy
je na vině oblast. Viz **[První spuštění a přihlášení](First-Run-and-Sign-In-cs)**.

## 📶 Kamera — úrovně signálu 🧰

*(v1.56)* Kdy se živá kamera znovu připojí a kdy **Auto** přepíná mezi Wi-Fi a 4G, byla dosud
pevná čísla uvnitř Toolkitu. Teď si je nastavíte sami, **pro každou sekačku**, a ukládají se přímo v
Toolkitu — takže každý prohlížeč a telefon, ze kterého se přihlásíte, používá stejné úrovně a
aktualizace je zachová. Výchozí hodnoty jsou přesně to, co Toolkit dělal, než tyto ovládací prvky
existovaly, takže se nic nezmění, dokud nepohnete posuvníkem.

| Ovládací prvek | Výchozí | Co dělá |
|---|---|---|
| **Pouze Wi-Fi — znovu připojit, když je Wi-Fi signál alespoň** | -70 dBm | Po ztrátě obrazu v režimu pouze Wi-Fi Toolkit počká, až sekačka ve vaší síti dvakrát po sobě odpoví s tímto signálem nebo lepším, a pak se sama znovu připojí. Snižte ji (směrem k -95 dBm), pokud vaše sekačka pracuje v části zahrady se slabým signálem a kamera se tam nikdy nevrátila. |
| **Před každým pokusem 4G počkat na minimální signál 4G** | Vypnuto | Vypnuto: ztracený obraz 4G se zkouší znovu každých 5 sekund bez ohledu na signál. Zapnuto: každý pokus nejprve počká, až signál 4G sekačky dosáhne posuvníku, který se poté zobrazí (výchozí -90 dBm). Sekačka, která nehlásí žádnou hodnotu 4G, přesto zkouší včas. |
| **Auto — opustit Wi-Fi ve prospěch 4G podle** | Ztracené snímky, 5 za sekundu | Co přiměje Auto vzdát se obrazu přes Wi-Fi. **Ztracené snímky** posuzují samotný obraz: dvě sekundy po sobě, kdy se ztratí víc snímků než číslo na posuvníku oproti běžné frekvenci (obraz běží zhruba 10 snímků za sekundu, takže 5 je polovina), přepnou na 4G. **Wi-Fi signál (dBm)** posuzuje signál hlášený sekačkou: tři čtení po sobě na úrovni posuvníku nebo pod ní přepnou a signál, který je takto nízký už při otevření kamery, jde rovnou na 4G. Obraz pod 3 snímky za sekundu je vždy důvodem k přepnutí. |
| **Auto — vrátit se na Wi-Fi, když je Wi-Fi signál alespoň** | -70 dBm | Když je Auto na 4G, kontroluje každých 8 sekund; dvě kontroly po sobě s tímto signálem nebo lepším vrátí obraz na Wi-Fi a přestanou používat mobilní data. Vždy se drží alespoň 5 dBm nad úrovní opuštění, aby Auto nemohlo přeskakovat tam a zpět — pohnete jedním posuvníkem a druhý ho následuje, a Toolkit vám to řekne. |

**Právě teď** ukazuje aktuální hodnoty Wi-Fi a 4G sekačky (a během běžícího obrazu Wi-Fi v režimu
Auto i jeho snímkovou frekvenci a ztracené snímky), takže úroveň nastavujete se skutečným číslem
před očima. **Obnovit výchozí** vrátí tuto sekačku na čísla výše.

dBm je síla signálu a je záporná: **blíže k 0 je silnější** — -65 dBm je silný, -95 dBm velmi
slabý. Samotná živá kamera a volba Auto / Wi-Fi / 4G jsou na
**[kartě Dálkové ovládání](Remote-Tab-cs)**.

## 🌙 Jízda v noci se světly 🧰

Je to vlastní **Headlight Mode** (režim světlometů) sekačky — stejné nastavení jako v aplikaci Lymow — nastavovaný odsud.
Toolkit zapíše okno **do sekačky**, ověří, že ho sekačka převzala, a sekačka ho pak dodržuje
sama — ať je Toolkit otevřený, nebo ne. *(v1.60)*

Zvolte **Režim**:

- **Pevné časy** — časy Od a Do, které nastavíte.
- **Západ až východ slunce** — počítá se každý den z vlastní polohy sekačky (počátek její mapy nebo
  poslední GPS fix), protože sekačka nemá senzor denního světla. **Rezerva** přidává minuty tmy na
  obou stranách: okno se otevře tolik minut před západem slunce a zavře tolik minut po východu
  slunce (20–30 pokryje soumrak i svítání). Panel ukazuje dnešní vypočítaný západ slunce, východ slunce a okno.

V obou případech se světla rozsvítí **jen tehdy, když sekačka uvnitř okna skutečně seká nebo jede** —
nikdy když čeká, nabíjí se nebo stojí v nabíjecí stanici. **Jízda zpět do stanice se počítá jako
jízda**: sekačka si svítí po celou cestu domů, protože právě tehdy potřebuje vidět QR kód na
stanici, a světlo zhasne, jakmile dorazí.

Sekačka si okno drží v čase UTC; Toolkit ho v den zápisu převádí z vašeho **časového pásma** v Toolkitu
(další sekce) a znovu ho zapíše, když ho změní letní čas. Řádek
**Uloženo v sekačce** pod plánem ukazuje, co sekačka skutečně drží, ve vašem čase, a
uvede, když zápis nebyl potvrzen. Vypnutí plánu vymaže jen okno, které zapsal Toolkit;
okno nastavené v aplikaci Lymow zůstane beze změny.

**Ruční** klepnutí na světlo ho přepne hned, na kameře nebo v **[Přehledu](Overview-Tab-cs)**.

## 🕐 Časové pásmo 🧰

**Nastavte ho brzy — ovlivňuje mnohem víc, než se zdá.** Jedno pásmo řídí každý čas, který vám
Toolkit *ukazuje*, i každý čas, podle kterého *jedná*:

- časové značky v protokolu a událostech
- **[kalendář sekání](Calendar-and-Scheduling-cs)** — včetně toho, na který den každé sekání připadne
- časy, kdy se spustí vaše **plány**
- okno Od/Do nočního světla výše
- čas, kdy se instalují automatické **[aktualizace](Updating-cs)**

Nastavte ho na pásmo, ve kterém je vaše **sekačka**. To nemusí být vždy pásmo telefonu nebo
počítače, na kterém se zrovna na Toolkit díváte, a není to ani pásmo stroje, který ho provozuje —
NAS nebo server je velmi často nastavený na UTC.

**Zohlednit letní čas** — nechte toto **zapnuté** a hodiny se posunou s ročním obdobím tak, jak to
dělá vaše oblast, takže 8:00 večer zůstane 8:00 večer v létě i v zimě. Vypněte to a Toolkit drží po
celý rok jediný posun oproti UTC: New York zůstane na UTC−05:00 i v červenci. Panel ukazuje posun, na
kterém je právě teď, a upozorní vás, když se pevný posun o hodinu rozejde s hodinami vaší oblasti.

## 🔋 Automatické dobíjení ✅

Zadokovat při slabé baterii a po nabití v sekání pokračovat. Toto je skutečné nastavení sekačky,
takže ho vidí i oficiální aplikace.

## 🌐 Jazyk 🧰

**Zobrazit Toolkit v** jednom ze 17 jazyků: angličtina (US), angličtina (UK), nizozemština,
němčina, francouzština, španělština, dánština, finština, švédština, čeština, slovenština,
maďarština, estonština, lotyština, litevština, italština a portugalština. Každá karta, nápověda,
zpráva i odkazy na wiki se jím řídí a data a časy se píšou tak, jak je píše váš jazyk.

Volba se **uloží na server**, takže je standardem pro celou instalaci — každý prohlížeč, telefon i
panel Home Assistant, který Toolkit otevře, zobrazí stejný jazyk. Můžete ho zvolit i na přihlašovací
obrazovce, ještě než se přihlásíte. Změna jazyka znovu načte stránku.

Překlady kontrolují majitelé z komunity. Pokud nějaký text zní špatně, použijte **Navrhnout lepší
formulaci** v panelu Jazyk — otevře se předvyplněné hlášení s dotčeným textem.

## 📏 Jednotky ✅

**Imperiální nebo metrické** pro všechno zobrazené — přesnost v yardech vs. metrech, plocha, výška
sekání a tak dále.

## ⚙️ Možnosti sekání ✅

Tři skutečná nastavení sekačky, každé ukazuje, **na co je vaše sekačka právě nastavená**, abyste je
mohli porovnat s oficiální aplikací.

| Nastavení | Co dělá |
|---|---|
| **Sekání v dešti** | Jestli bude sekačka sekat v dešti. Když je vypnuté a je detekován déšť, sekačka se vrátí do stanice a vy dostanete upozornění — a plán, který se spustí za deště, sekání nezahájí. |
| **Parkovací brzda při nabíjení** | Parkovací brzda pro stanici: **Zapnuto** při nabíjení zablokuje kola sekačky, aby se nemohla rozjet ani být stlačena z nabíjecích kontaktů. **Vypnuto** je nechá volná. *(Před v1.48.1 se jmenovala „Charging lock“.)* |
| **Cesta návratu do stanice** | Trasa domů. **Přímá cesta** jede rovnou přes trávník; **Po obvodu** jede místo toho podél okraje zóny — delší, ale drží se hranice. *(Nové ve v1.48.1.)* |

Všechna tři jsou uložená **v sekačce**, takže platí i pro naplánovaná sekání a pro sekání spuštěná z
oficiální aplikace. Když některé změníte, Toolkit ho ze sekačky zpětně načte a nahlásí ho jako
uložené teprve poté, co ho sekačka potvrdí.

> **Opraveno ve v1.48.1:** kterékoli z těchto nastavení, jehož hodnotou je „nula“ — **Sekání v dešti → Vypnuto**,
> **Parkovací brzda při nabíjení** a **Po obvodu** — se cestou k sekačce zahazovalo, takže sekačka
> si pak ponechala to, co už měla. Jejich zvolení vypadalo, že funguje, a přitom nic nezměnilo. Nyní se použijí
> správně.

Rozevírací nabídky už neukazují „Select…“ — každá začíná na skutečném nastavení vaší sekačky. Dokud
sekačka nějaké nenahlásí, ovládací prvek čeká, místo aby ukázal hodnotu, kterou nepotvrdil.

## 📱 Telefon a vzdálený přístup 🧰

Bezplatný zabezpečený odkaz pro přístup k Toolkitu odkudkoli — **žádný účet k vytvoření, žádné
nastavování routeru, žádné přesměrování portů** — plus **QR kód** pro přidání na domovskou obrazovku
telefonu jako aplikaci.

Adresa je **trvalá**: zůstává stejná po restartu sekačky i Toolkitu a je **ověřeno, že skutečně
funguje, ještě než se QR kód zobrazí**, takže nikdy nenaskenujete mrtvý odkaz.

👉 **[Vzdálený přístup a váš telefon](Remote-Access-and-Phone-cs)** — včetně toho, co to znamená pro
bezpečnost a jak to vypnout.

## 🌱 Prahy čerstvosti 🧰

Kolik dní, než zóna zoranžoví, a kolik, než zčervená. Popsáno v
**[Kalendář a plánování](Calendar-and-Scheduling-cs)**.

## 🛰 Přesnost RTK a limity spojení 🧰

Jak přesný musí být GPS fix, než Toolkit sekačku pozastaví, a co udělá výpadek rádiového spojení – obojí lze nastavit **pro zónu nebo kanál**, nejen globálně, plus pro každé vzdálenost „přeskočit u stanice“. Tyto ovládací prvky jsou v nastavení mapy **Mapa přesnosti (🛰)** a **Mapa spojení (📡)**, kde zóny vidíte a vybíráte. *(v1.55)* Každý hlídač běží na vlastním přepínači – už nepotřebuje zapnutý hlavní přepínač ve Varování a chyby.

👉 **[Teplotní mapy RTK a spojení](RTK-and-Link-Heat-Maps-cs)**

## 🔑 Heslo k dashboardu

Heslo chránící samotnou webovou stránku — oddělené od vašeho účtu Lymow. Je to to, co brání komukoli
jinému ve vaší síti (nebo na internetu, pokud jste zapnuli vzdálený odkaz) řídit vaši sekačku.
Zvolte silné.

## 🔔 Aktualizace ✅

Novinka ve **v1.44.0**. Řekne vám, když vyjde nová verze, a na Windows, macOS a Linuxu ji za vás umí
nainstalovat.

| Ovládací prvek | Co dělá |
|---|---|
| **Zkontrolovat aktualizace** | Podívat se hned místo čekání na příští naplánovanou kontrolu |
| **Jak často** | Hodiny, dny, týdně, měsíčně — nebo nikdy |
| **Instalovat aktualizace automaticky** | Ve výchozím stavu vypnuto. Instaluje v čase, který nastavíte níže |
| **Instalovat v** | Denní čas pro automatické instalace — zvolte dobu, kdy je sekačka obvykle zadokovaná |
| **Verze pro návrat** | Vrátit se na starší verzi (jen v1.44.0 a novější) |

**Nikdy neinstaluje, když sekačka pracuje** — pokud seká, je pozastavená, doká nebo se vrací,
aktualizace počká, až bude zadokovaná nebo nečinná, místo aby daný den vynechala.

**Instalovat v** běží podle vaší sekce **Časové pásmo** výše, ne podle hodin stroje, který Toolkit
hostuje — NAS nebo server je velmi často nastavený na UTC. Opraveno ve v1.45.0.

Na **Dockeru** a **Home Assistantu** se Toolkit nemůže sám nahradit, takže ovládací prvky
automatické instalace jsou tam skryté, místo aby se ukazovaly bez funkce: Docker se aktualizuje přes
`docker compose pull` a doplněk se aktualizuje ze své vlastní stránky v Home Assistantu.

Nabízejí se jen skutečná vydání; testovací sestavení se nikdy neinzerují. Kontrola se ptá veřejné
stránky vydání na GitHubu, jaká je nejnovější verze — nic o vás ani o vaší sekačce se neodesílá a
můžete ji úplně vypnout.

Docker a Home Assistant upozornění zobrazí, ale aktualizují se svým vlastním způsobem — viz
**[Aktualizace](Updating-cs)**.

## Nemůžete najít nějaké nastavení?

Některé věci sídlí tam, kde je používáte, spíš než v Nastavení:

| Hledáte | Je tady |
|---|---|
| Výška sekání, rychlost, vzor, úhel, rozestup, pořadí sekání | **Nastavení sekání** na mapě — **[Nastavení sekání](Cutting-Settings-Explained-cs)** |
| Rychlost nožů podle zóny, limity RTK podle zóny | Nastavení překryvných vrstev mapy — **[Teplotní mapy RTK](RTK-and-Link-Heat-Maps-cs)** |
| Barva nasekaného nátěru a jeho vymazání | Řádek překryvných vrstev na mapě — **[Přehled](Overview-Tab-cs)** |
| Volba kamery Wi-Fi/4G | **[Karta Ovládání](Remote-Tab-cs)** |
| Plány | **[Kalendář](Calendar-and-Scheduling-cs)** |
