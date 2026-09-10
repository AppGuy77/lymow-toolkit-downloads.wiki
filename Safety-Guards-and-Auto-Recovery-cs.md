🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt)

# Bezpečnostní pojistky a automatické obnovení

🧰 **Pouze Toolkit.** Běží na pozadí, sleduje jak **stav** sekačky, tak její
**kódy chyb a varování**, a automaticky zasáhne — pozastaví sekání, když se podmínky zhorší,
a vymaže poruchy a pokračuje, když jde o běžné plané poplachy.

Vše nastavíte v **[Nastavení](Settings-Tab-cs)**. Každá volba má nápovědu po najetí **?**, která ji
srozumitelně vysvětlí, a každou část lze zapnout či vypnout nezávisle.

> ### ⚠️ Přečtěte si to, než se na cokoli z toho spolehnete
> - **Funguje to jen, dokud Toolkit běží.** Proto je důležitá vždy zapnutá služba na
>   pozadí. Toolkit vypnutý = žádné pojistky.
> - **Není to náhrada za dohled.** Nic z toho neudělá sekačku bezpečnou k ponechání
>   poblíž lidí, zvířat nebo rukou. Viz **[Bezpečnost a vyloučení odpovědnosti](Safety-and-Disclaimer-cs)**.
> - **Vlastní firmware sekačky má stále poslední slovo.** Odmítne se pohnout, dokud trvá skutečné
>   nebezpečí — jako je zvednutí nebo naklonění — ať už Toolkit žádá cokoli. A tak
>   to má být.

---

## Každý bezpečnostní systém stojí na vlastním přepínači

*(v1.55)* Existují tři nezávislé systémy a vypnutí jednoho nikdy nevypne jiný:

| Systém | Kde | Co dělá |
|---|---|---|
| **Bezpečnostní automatická pauza** | Nastavení → Varování a chyby | Zastaví sekačku, když se objeví porucha nebo odpor, zatímco ještě jede |
| **Automaticky smazat poruchy a pokračovat** | Nastavení → Varování a chyby | Smaže chybu, počká, pokračuje, ověří, až **Pokusy** krát |
| **Hlídač přesnosti RTK** a **hlídač spojení RTK** | Karta Mapa | Pozastaví, když se fix nebo rádiové spojení zhorší, pokračují, když se obnoví |

Nastavení, které potřebuje jiný přepínač, je **šedé, dokud ten přepínač není zapnutý, na stejné obrazovce**, a jinak ho Toolkit odmítne zapnout. Před v1.55 hlavní přepínač ve Varování a chyby potichu vypínal všechny ostatní, když byl vypnutý.

## Každá porucha se restartuje, pokud ji nevyloučíte

*(v1.55)* V **Nastavení → Varování a chyby** pokrývají každou poruchu jeden přepínač (**Automaticky smazat poruchy a pokračovat**), jedno číslo **Pokusy** (1 až 100 – žádné „navždy“ neexistuje) a jedno **Čekat před restartem**. Seznam poruch zobrazuje **každý kód, který sekačka může nahlásit**, seskupený podle části stroje, ze které pochází – **Nůž a sekání, Pohon a kola, Uvíznutí / prokluz / překážky, Stanice / nabíjení / baterie, Navigace a trasa, RTK a polohování, Senzory a kamera, Interní, Ostatní** – a každý se restartuje, pokud ho tam nevypnete. Řádek může mít vlastní počet pokusů místo globálního, takže náraz nárazníku může zkusit tucetkrát, zatímco mrtvá kamera dostane jeden.

**Porucha, která je VYPNUTÁ, se neignoruje.** Sekačka se stejně zastaví, stejně dostanete upozornění a
porucha se stejně zapíše do Protokolu událostí. Toolkit ji za vás jen nerestartuje — což je přesně tak, jak se
sekačka chová bez nainstalovaného Toolkitu.

### Zapnuto ve výchozím nastavení

*(v1.55)* **Vše**, kromě zastavení, které nehlásí vůbec žádný kód poruchy („Zastaveno, žádný kód poruchy nenahlášen“ pod Interní), které začíná vyloučené, protože není co dohledat. Pokud jste před v1.55 nastavili jednotlivé poruchy, vaše počty pokusů se přenesly jako přepsání pro řádek.

### Poruchy, které vždy potřebují vás

**Zvednuto, zvednutí blokováno, nebezpečný svah, nadměrný náklon, mimo hranice a dvě bezpečnostní varování nožů.** Dokud je některá z nich aktivní, Toolkit sekačce neposílá **vůbec nic** – nesmaže chybu, nerestartuje ji, ani ji nepozastaví. Firmware zastavil z dobrého důvodu a zvednutá sekačka, která se restartuje, znamená točící se nože tam, kde jsou ruce. Jsou uvedeny pod **Bezpečnostně kritické**, zamčené, abyste přesně viděli, které poruchy jsou vaše.

### Jak restart funguje

Toolkit **vymaže chybu**, počká vaše odpočítávání **Čekat před restartem**, odešle **Pokračovat** a
opakuje to až do počtu vlastního pro danou poruchu, než to vzdá a upozorní vás. Upozornění pojmenují
skutečnou poruchu — např. *„Ztráta signálu kamery (#32)“*.

Restart nedokáže skutečnou poruchu vynutit pryč. Pokud příčina stále trvá, sekačka se prostě zase
zastaví, a přesně k tomu slouží počet pokusů.

**Pokračování je potvrzené, ne předpokládané** (v1.45.0). Odeslat příkaz a ohlásit úspěch není
totéž co rozjetá sekačka — před v1.45.0 dělal Toolkit to první, a po zvednutém žacím ústrojí
se skutečně znovu rozjela zhruba jen každá čtvrtá sekačka. Nyní sleduje vlastní stav
sekačky a **posílá příkaz znovu a znovu, dokud sekačka opravdu nepracuje**, a pak zaznamená
výsledek do protokolu událostí: **`resume_confirmed`** s počtem pokusů, které to zabralo, nebo
**`resume_not_confirmed`** se stavem, ve kterém sekačka uvízla. Pokud se vaše sekačka nerestartuje,
je to ten druhý záznam, který hledat — a stojí za to ho přiložit, pokud to nahlásíte.

### Co se přesunulo ve v1.46

Tyto měly vlastní políčka a nyní jsou nastavením na řádku vlastní poruchy. Vaše stávající volby
se přenesly.

| Bylo | Nyní |
|---|---|
| Zahrnout varování nožů do sledování | Řádky W#11 / W#12 / W#13 / W#32 v části **Nože a sekání** |
| Automatické vymazání zaseknutí nárazníku (E44) + Max. počet pokusů o vymazání E44 | Řádek **Zaseknutý nárazník (#44)** v části Překážky a nárazník |
| Max. počet pokusů o restart (jeden strop pro vše) | Vlastní počet každé poruchy |
| Při slabé baterii (#31) se vrátit do stanice | Řádek **Slabá baterie (#31)** — vrací se nabít, takže nemá počet pokusů |

**Přehřátí motoru (#2)** a **Přehřátí nožů (W#11)** se před v1.46 restartovaly jako cokoli jiného
a nyní čekají na vás, pokud je nezapnete.

### Obnovení po poruše RTK

*(v1.55)* Vlastní **chyby** RTK a polohování firmwaru jsou řádky pod **RTK a polohování** v seznamu poruch, restartované, pokud nejsou vyloučeny, jako vše ostatní. Co je na nich zvláštní, se nemění: špatný fix je stav, ne událost, takže Toolkit před každým pokusem čeká, až se fix vrátí a **zůstane**, a zadržený pokus nic nestojí. To je něco jiného než hlídače přesnosti a spojení níže – ty sledují měřenou kvalitu a pozastaví, dokud se **neobnoví**, bez jakéhokoli počítání.

## 🛟 Zvednout žací ústrojí pro vyproštění

Sekačka zabořená v husté trávě obvykle hlásí **zaseknutí nožů**; sekačka zaseknutá na terénu
hlásí **uvíznutí** nebo **prokluz kol**. V obou případech obvykle stačí zvednout žací ústrojí,
aby mohla vyjet.

Když je tohle zapnuté, obnovení vypadá takto: **vymazat chybu → zvednout žací ústrojí do nejvyšší polohy → pokračovat**.
Poté se vrátí na vaši běžnou výšku, jakmile sekačka seká **čistě** po dobu, kterou
nastavíte — každá nová porucha ty hodiny restartuje, takže žací ústrojí se nikdy nesníží rovnou zpět do místa,
které ho zaseklo.

| Nastavení | |
|---|---|
| **Zvednout žací ústrojí pro vyproštění** | Zap/vyp — **ve výchozím nastavení vypnuto**, protože to mění výšku sekání na vašem trávníku |
| **Pokusy o zvednutí ústrojí** | 1–5, výchozí **2** |
| **Vrátit na běžnou výšku po** | Sekundy čistého sekání, výchozí **90** |

- Používá se **jen** pro poruchy zaseknutí / uvíznutí / prokluzu. Porucha nárazníku, baterie, GPS ani kamery žací ústrojí
  nikdy nezvedne — vyšší žací ústrojí žádnou z nich neopraví.
- **Omezeno záměrně.** Jakmile jsou vaše pokusy vyčerpány, Toolkit se zastaví, nechá sekačku pozastavenou a
  upozorní vás. Nůž, který je opravdu zaseknutý, nebo sekačka skutečně uvízlá i v maximální výšce se nesmí
  zkoušet donekonečna.
- Výška se **vždy vrátí zpět** — včetně případu, kdy sekání skončí, zrušíte ho, nebo se Toolkit restartuje
  uprostřed záchrany. Nikdy se nenechá zvednutá.
- Každé zvednutí a vrácení skončí v **Protokolu událostí** s výškami a číslem pokusu.

## Odpor nožů — zaseknutí, uvíznutí, nadproud, přehřátí

Zachytí trápící se nebo zastavený nůž **i když sekačka stále hlásí, že „Seká“**.
Pozastaví sekačku a obnoví běh na stejných nastaveních jako výše.

Tohle je ta pojistka, která zachrání motor nože před uvařením v mokré, husté trávě.

## Zaseknutí nárazníku (chyba 44 / „E44“)

Nejčastější **planý poplach** na těchto strojích. Když je zapnutá, Toolkit ji **vymaže a
pokračuje**, opakuje to každých pár sekund — nastavíte kolik pokusů, nebo neomezeně.

Od verze v1.45.0 nejdřív vyčká **Čekat před restartem (sekundy)**, jako každá jiná porucha. Dřív
vymazávala okamžitě, ať jste tam nastavili cokoli, což to nastavení dělalo zdánlivě nefunkční.

## Uvíznutí / odpor („Vyprošťování“)

Pozastaví sekačku, když se pere o vlastní vyproštění, místo aby ji nechala se dál trápit.

*(v1.56.4)* **„Escaping" je vlastní manévr sekačky**, takže ji Toolkit už nepozastaví ve chvíli, kdy začne. Když sekačka do něčeho narazí a couvne, aby se vyprostila, dostane **30 sekund** na to, aby se dostala ven sama, než ji pravidlo odporu pozastaví — stejně jako to dělá oficiální aplikace. Sekačka, která je i poté stále uvízlá, nebo která hlásí skutečný kód uvíznutí či zaseknutí, se pozastaví okamžitě jako dříve. Právě to stálo za „náhodnými pauzami, které si neumím vysvětlit", nejčastěji tam, kde je RTK signál slabý a sekačka se více odchyluje a prokluzuje: přerušit tento manévr hned na začátku mohlo nechat sekačku stát bez zobrazené chyby a bez oznámení z aplikace Lymow. Protokol událostí zaznamenává každý manévr — „vyprošťuje se", pak buď sekačku, která se uvolní, nebo pauzu — a u každé pauzy, kterou Toolkit odešle, pojmenuje, co sekačku pozastavilo (pauza bez důvodu Toolkitu je pojmenována jako oficiální aplikace, Home Assistant nebo druhý Toolkit na stejném účtu). Opuštění dálkového ovládání už nepozastaví sekání, které nikdy pod dálkovým ovládáním nebylo.

## 🛰 Pojistka přesnosti RTK

Pozastaví sekání, když se **zhorší kvalita polohy** — špatný výhled na oblohu, ujíždějící fix — a pokračuje,
když se obnoví, takže neseká, dokud si není jistá, kde je.

Spouštěče si volíte vy:

- posuvník **„horší než“ přesnost**
- **pozastavit při fixu Float**
- **pauza při Bez fixu** (vůbec žádný satelitní fix, nebo jen prosté GPS s přesností na metry). Posuzuje se ze dvou údajů: z příznaku polohování sekačky a z vlastního stavu RTK přijímače, na který se hlídač ptá každých pár sekund — čerstvý údaj Fixed nebo Float z přijímače se počítá jako fix, protože samotný příznak ukazuje Jednobodová 5 až 30 sekund po každém odjezdu z nabíjecí stanice, zatímco přijímač zůstává na Fixed s centimetrovou přesností (v1.56.3)

*(v1.55)* **Pauza při Float funguje podle skutečných hodnot kvality fixu sekačky.** Dřívější verze četly Float fix jako „RTK fixed“ (sekačka hlásí 0 = bez signálu, 1 = jednobodový, 2 = RTK Float, 3 = RTK Fixed), takže pravidlo pro Float se nikdy nemohlo spustit a každá obrazovka zobrazovala Float fix zeleně. Float fix se nyní všude zobrazuje jako Float, oranžově. Hlídač také hlásí, co udělal: pauza, kterou sekačka ignoruje, se zapíše jako `rtk_pause_unconfirmed`, a Float nebo Bez fixu uvnitř tolerančního poloměru stanice jako `rtk_guard_blocked` s důvodem. Dokud je hlídač aktivní, sekačka se sleduje každých 5 sekund.

Prahy lze nastavit **pro každou zónu nebo průchod** — přísně u silnice, volně na otevřeném poli —
s **tolerančním poloměrem kolem nabíjecí stanice**, kde se kontrola přeskočí (fix je přímo u stanice
obvykle špatný a bez tolerance by sekačka nikdy nemohla vyjet). Viz
**[Teplotní mapy RTK a spojení](RTK-and-Link-Heat-Maps-cs)**.

Každá pauza a pokračování se **zaznamená s polohou a přesností** v daném čase.

## 📡 Pojistka spojení RTK

**Samostatná, nezávislá** pojistka, která pozastaví sekání v okamžiku, kdy **vypadne rádiový spoj
mezi základnou RTK a sekačkou**.

Tohle je ten způsob selhání, kdy sekačka přestane dostávat korekce a **ujede mimo hranice**,
a je to jiný problém než špatný satelitní fix — proto je to jiná pojistka.

- **Pozastaví na místě**, počká a **automaticky pokračuje**, jakmile je spojení stabilně zpět.
- Záměrně **nezadokuje sama**, protože dokování potřebuje spojení také.
- Volitelně: *pozastavit i když je spojení jen slabé*, ne jen zcela vypadlé.
- **Pro každou zónu a každý průchod:** mrtvá místa LoRa kopírují terén a v mnohých z nich sekačka
  v pořádku navádí podle kamery — takže každou zónu nebo průchod lze nastavit na **pozastavit jako obvykle**, **jen při
  úplném výpadku** (tam slabé spojení ignorovat) nebo **zde nikdy nepozastavovat**. Kde se překrývají, vyhrává
  nejpřísnější, a nastavení pro zónu může být vždy jen volnější než vaše globální.
- **Přeskočit poblíž nabíjecí stanice:** stanice v garáži nebo stodole je trvalé mrtvé místo; můžete
  pojistce říct, ať sekačku nechá být do nastavené vzdálenosti od ní, aby nezůstávala uvězněná na
  jediném místě, ze kterého musí být schopná vyjet.

Obojí se nastavuje v mapě v 📡 **Teplotní mapa spojení ⚙️** — viz
**[Teplotní mapy RTK a spojení](RTK-and-Link-Heat-Maps-cs)**.

Spusťte ji vedle pojistky přesnosti, samotnou, nebo ani jednu — spolupracují, takže se nikdy neperou
o to, kdy pokračovat. Každá pauza a pokračování se zaznamená s polohou a
hodnotami spojení.

## Slabá baterie (#31) → návrat do stanice

Chyba slabé baterie pošle sekačku **nabít a poté automaticky pokračovat**, místo aby ji nechala
trčet někde na pozemku.

---

## 🏠 Vlastní „návrat do stanice při chybě“ sekačky

Vaše sekačka má **vlastní** nastavení, které ji pošle domů v okamžiku, kdy narazí na jakoukoli chybu. Je to
stejné nastavení jako v oficiální aplikaci Lymow a Toolkit ho nyní zobrazuje a nastavuje (**Nastavení → Bezpečnost**),
takže si ty dvě nemohou nikdy odporovat.

**Přebíjí automatické pokračování a vždy vyhrává.** Sekačka jedná během sekund od chyby, zatímco
automatické pokračování záměrně vyčkává (ve výchozím nastavení 15 sekund), než vymaže a pokračuje. Takže se zapnutým
tímto je obvyklým výsledkem sekačka nalezená **nabíjející se ve stanici s nedokončeným sekáním**, a ne
taková, která se sama znovu rozjela.

- Nechte to **zapnuté**, pokud byste raději, aby se sekačka v nesnázích sama bezpečně zaparkovala doma.
- **Vypněte to**, pokud chcete, aby ji automatické pokračování znovu rozjelo tam, kde se zastavila.

Protože obojí nemůže fungovat současně, **zapnutí volby Zapnout bezpečnostní automatickou pauzu tohle na
sekačce vypne** — opravdu to odešle a přepínač zobrazí uzamčený vypnutý s uvedeným důvodem. Před v1.45.0
Toolkit říkal, že to udělal, ale nic neodeslal, takže sekačka dál jezdila sama domů, zatímco
obrazovka tvrdila opak.

Tak či onak Toolkit předání zaznamená do protokolu událostí.

**Zda pak sekačku pošle znovu ven, je vaše rozhodnutí, ne Toolkitu.** Od v1.46.2 se nedokončené
sekání po nabití obnoví jen tehdy, když je zapnuté **Zapnout automatické dobití a pokračování**
(**Nastavení → Automatické dobití**, uloženo na sekačce) — a vyjede na **vaši** úroveň „Pokračovat po
nabití na“. S tímto nastavením vypnutým sekání zůstane zaparkované, dokud ho neobnovíte sami.

**Dokování je pokyn.** Pokud sekačku pošlete domů tlačítkem Do stanice, zůstane doma i se zapnutým
automatickým dobitím a pokračováním. Ven ji znovu pošle jen **Pokračovat** nebo spuštění nového sekání.
Před v1.46.2 ji Toolkit mohl přivézt zpět ven sám, jakmile se nabila — včetně případu, kdy jste ji
zadokovali záměrně, abyste ji dostali z deště.

## 📡 Slabý signál RTK (#15)

Slabý signál RTK je **stav, ne jednorázová událost**. Vymazání poruchy, dokud je signál stále
slabý, ji prostě znovu vyvolá, takže od v1.46.2 obnovení **čeká, až se fix vrátí a zůstane
zpět**, než vymaže. Pokusy zadržené během čekání se **nepočítají do vašeho limitu pokusů**, takže
sekačka, která ztratí fix pod stromem na pár minut, není odepsána po třech pokusech.

Její přepínač a počet pokusů jsou u ostatních ovládacích prvků RTK, v **Teplotní mapě přesnosti** na mapě — ne
v seznamu Varování a chyby.

## Co se zaznamenává

Každá bezpečnostní pauza, automatické pokračování a pokus jde do **Protokolu událostí** v
**[Pokročilá data](Advanced-Data-Tab-cs)**, s časovým razítkem, polohou a hodnotami, které to
spustily. Bezpečnostní akce se zaznamenávají **vždy**, i když jste vypnuli obecný
proud chyb/varování.

**Protokol se uchovává na disku.** Přečká restarty, aktualizace i zavření prohlížeče — takže „co dělal
Toolkit ve 3 ráno?“ je otázka, na kterou si druhý den ráno opravdu můžete odpovědět.

**📋 Kopírovat** u toho protokolu je to, co přiložit k hlášení chyby.

## Doporučená výchozí konfigurace

| Pojistka | Doporučení |
|---|---|
| Automaticky smazat poruchy a pokračovat | **Zapnuto**, **Pokusy** kolem 5; vylučte každou poruchu, na kterou se raději nejdřív podíváte sami |
| Odpor nožů | **Zapnuto** |
| Pojistka přesnosti RTK | **Zapnuto**, globálně volně, přísně u zón poblíž silnic nebo srázů |
| Pojistka spojení RTK | **Zapnuto**, pokud vám sekačka někdy během sekání spadla offline — pak vyjměte konkrétní mrtvá místa, která jste potvrdili na teplotní mapě spojení |
| Slabá baterie → do stanice | **Zapnuto** |
| Zvednout žací ústrojí pro vyproštění | **Zapnuto**, pokud sekáte vysokou nebo nerovnou plochu — 2 pokusy, návrat po 90 s |

Začněte konzervativně, pak se po týdnu podívejte na **Protokol událostí**. Pokud nějaká pojistka
pozastavuje neustále, problém není v pojistce — říká vám o daném místě něco skutečného.

---

## ⚠️ Pomozte to zlepšit

Obnovení po poruchách potřebuje **zpětnou vazbu ze skutečného světa** — chybových kódů je tam venku víc, než jich
jeden trávník kdy vyprodukuje. Pokud vaše sekačka vyhodí kód a Toolkit si s ním poradí dobře, nebo
si s ním poradí špatně, dejte prosím vědět:

- **Jaký kód** to byl (Protokol událostí ho pojmenuje)
- **Co se stalo** — obnovila se, zacyklila se, nebo to vzdala?
- **Co jste čekali**

Napište to do [skupiny na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/) nebo otevřete
[issue](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). Přesně takhle se
logika obnovení opravdu zlepšuje.
