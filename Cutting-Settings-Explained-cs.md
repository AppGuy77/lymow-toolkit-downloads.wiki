🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt) · [🇨🇳 简体中文](Cutting-Settings-Explained-zh) · [🇵🇱 Polski](Cutting-Settings-Explained-pl) · [🇭🇷 Hrvatski](Cutting-Settings-Explained-hr) · [🇸🇮 Slovenščina](Cutting-Settings-Explained-sl) · [🇳🇴 Norsk bokmål](Cutting-Settings-Explained-nb) · [🇲🇾 Bahasa Melayu](Cutting-Settings-Explained-ms) · [🇮🇳 தமிழ்](Cutting-Settings-Explained-ta)

# Nastavení sekání podrobně

Otevřete **Nastavení sekání** z mapy na **[kartě Přehled](Overview-Tab-cs)**. Vše ovládáte posuvníky
(pohodlné na telefonu), s **živým náhledem úhlu sekání**, který na vaše zóny při přetahování
vykresluje pruhy sekání.

Jedno tlačítko **Uložit** uloží, co jste změnili, a vaše volby se **pamatují** —
nevracejí se ke starým hodnotám a přežijí i nový prohlížeč.

**Zobrazení Tabulka** *(v2.13)*: přepínač **Formulář / Tabulka** nahoře zobrazí každou zónu jako řádek a každé nastavení jako
sloupec, s řádkem **Všechny zóny** nahoře. Změňte buňky, které chcete, a stiskněte Uložit — každá změněná buňka jde do své
zóny, změna v řádku Všechny zóny do každé zóny. Vlastní hodnota zóny je označena zeleně, neuložená buňka oranžově. Klepnutím na
název sloupce (na telefonu na název nastavení) podle něj zóny seřadíte, nebo zónu přetáhněte za její úchyt **⇅** (jde o pořadí
zobrazení; nemění pořadí, ve kterém sekačka seká). Najeďte myší na název zóny nebo na něj klepněte a uvidíte její linie sekání; sledují
úhel, zatímco ho píšete *(v2.14.5)*.

> **Nic zde nemění sekání, které už běží.** *(v1.47.1)* Sekačka si tato nastavení
> uloží a použije je od **příštího** sekání — tak stroj funguje, není to omezení
> Toolkitu. Chcete-li vyzkoušet jiné nastavení na trávě, kterou sečete teď: zastavte sekání, uložte a
> spusťte ho znovu. Dřívější verze měly tlačítko **Apply to mower**, které naznačovalo opak; bylo
> odstraněno, spolu s rozdělením na „živá“ a „mapová“ nastavení.

---

## 🔑 Jedno pravidlo, které rozhoduje, kam nastavení půjde

> **Nic nevybráno → nastavení je GLOBÁLNÍ, pro všechny zóny.**
> **Zóny vybrané na mapě → jen ty hodnoty, které se LIŠÍ od globálních, se stanou vlastními
> nastaveními těchto zón.** Všechno ostatní se dál řídí globálním.

Je to stejné pravidlo, jaké používá oficiální aplikace. Týká se výšky, rychlosti, úhlu, vzoru,
křížového sekání, rozestupu, obvodu a nastavení překážek.

**Vybráno několik zón — každá si ponechá své** *(v2.8.5)*: u každého nastavení stojí **Vlastní** (vlastní nastavení
zóny, uložené v sekačce), **Globální** (zóna se řídí globálním) nebo **Různé** (vybrané zóny se liší — každá si ponechá
své, dokud to nastavení nezměníte). **↺ Použít globální** vrátí jedno nastavení vybraných zón na globální; nejprve se zeptá.

**Uložit se ptá na jedinou věc** *(v2.10.3)*: s vybranými zónami — **Vybrané zóny** (nastavení dostanou jen tyto zóny) nebo
**Všechny zóny** (nastavení, která jste změnili, dostane každá zóna, včetně zóny, která měla pro některé z nich vlastní hodnotu; její
ostatní vlastní nastavení zůstanou). Bez výběru se Uložit odešle do všech zón bez dotazu. Zapíšou se jen nastavení, která jste změnili,
a odpověď sekačky se přečte zpět.

**Co změníte, zůstane tak, jak jste to nastavili** *(v2.12.1)*: panel se často obnovuje — nové hlášení ze sekačky, nový
výběr — a nikdy nepřepíše ovládací prvek, který právě upravujete; ostatní ovládací prvky dál sledují sekačku. Vaší úpravy se
vzdá jen Uložit nebo nové načtení stránky. Uložení volbou **Všechny zóny** se potvrdí se sekačkou zónu po zóně a panel
hned ukáže novou hodnotu.

**Sekání s neuloženými změnami** *(v2.10.3)* se zeptá na **Sekat se změnami** (jen toto sekání — vaše uložená nastavení
se po něm vrátí), **Sekat podle uloženého** (vaše změny zůstanou neuložené), **Uložit do vybraných zón a sekat** (jen s vybranými
zónami) nebo **Uložit do všech zón a sekat** a poslední řádek uvádí zóny, které se budou sekat. Uložení nikdy nemění, které
zóny se sekají: všechny zóny se sekají, jen když není žádná vybraná. Když není nic neuloženo, Sekat se jen zeptá
**Spustit sekání?** a každá zóna se seká s uloženým nastavením.

**Pravdou je nastavení zón v sekačce** *(v2.8.5)*. Toolkit i oficiální aplikace čtou a zapisují stejnou globální
konfiguraci a konfigurace jednotlivých zón v sekačce. Změna provedená v oficiální aplikaci se v Toolkitu ukáže sama,
jakmile sekačka příště pošle svou mapu — žádné varování o „nesouladu“ už není. Změna, která čeká na zaneprázdněnou
sekačku, se uchová, dokud ji sekačka nepřijme. **Rychlost nožů** se ukládá v sekačce pro každou zónu a během sekání se
nemění.

Zóny s různým nastavením se **sečou společně v jednom běhu** — každá zóna si své nastavení nese v
sekačce, takže se běh nemusí rozdělovat.

Nastavení jednotlivých zón se ✅ **ukládá v sekačce**: rozestup drah, vzor, úhel křížového sekání,
pořadí sekání, objezdy a směr obvodu, objezdy zakázaných zón, detekce překážek, sledování okraje,
vnější výhoz, výška sekání, rychlost sekání a rychlost nožů — to vše se uloží k vybrané zóně.
Zóny, které jste nepřizpůsobili, se řídí vašimi globálními nastaveními a mění se s nimi.
**Skenovat konfiguraci mapy (rozestup drah atd.)** (Pokročilá data → Sken polí firmwaru) u každé zóny vypíše, co si ukládá sama a čím
bude sekat.

---

## Nastavení sekání ✅

Toto jsou skutečná nastavení sekačky, takže je vidí i oficiální aplikace Lymow. Všechna se používají
od vašeho příštího sekání.

| Nastavení | Poznámky |
|---|---|
| **Výška sekání** | Výška žacího ústrojí. |
| **Rychlost sekání** | Jak rychle jede při sekání. |
| **Rozestup drah** | **25 / 30 / 35 cm** — hodnoty, které sekačka přijímá. |
| **Rychlost nožů** | **Eco · Standard · Power · Turbo**, zobrazené jako čtyři tlačítka se zvýrazněným vaším nastavením *(v1.47.1)* — viz níže. |

**Průjezd průchodem** je dole v panelu pod vlastním nadpisem: **Výška žacího ústrojí v průchodu**,
**Detekce překážek v průchodu** (výchozí **Chytrý**) a **Zvednout všesměrová kola v průchodech**. Tyto nastavují
samotné průchody, takže platí pro celý stroj — použijí se, ať máte vybrané zóny, nebo ne. Ukládá je
Toolkit a **znovu se použijí při každém spuštění sekání**, takže se nemohou potichu vrátit na výchozí
hodnoty sekačky.

### Rychlost nožů je úroveň, ne RPM

Sekačka přijímá **čtyři úrovně nožů** — **Eco**, **Standard**, **Power** a **Turbo**. Od v1.47.1 jsou
to čtyři tlačítka napříč panelem, se zvýrazněným tím, na které jste nastaveni, takže rychlost nožů
vidíte, aniž byste cokoli otevírali.

Toolkit záměrně ukazuje jen názvy. Dřívější verze nabízely číslo RPM (3000–6000), které sekačka
ořízla na své maximum — což znamenalo, že nože běžely **pořád na Turbo** bez ohledu na to, co jste
nastavili. To je opraveno; pokud jste ve staré verzi nastavili RPM, převede se na odpovídající úroveň.

(**Naměřené** RPM, na kterých se nůž skutečně točí, jsou samostatná, reálná hodnota — jsou v
diagnostice **[Pokročilá data](Advanced-Data-Tab-cs)**.)

### Rychlost nožů podle zóny ✅

Úroveň nožů můžete nastavit **pro každou zónu** a ukládá se v sekačce spolu s ostatními nastaveními
toho zóny, připravená pro příští sekání této zóny.

---

## Nastavení mapy ✅ *(uloží se do mapy, když nejsou vybrané žádné zóny)*

Tato se zapisují do samotné mapy, stejně opatrně, jak to dělá oficiální aplikace:

> **Sekačka musí být nečinná** a **zapíše se jen to, co jste změnili** (čtení-sloučení-zápis) — takže
> uložení jednoho nastavení nemůže omylem resetovat ostatní.

| Nastavení | Možnosti |
|---|---|
| **Úhel sekání** | **Optimalizovaný**, nebo pevný úhel 0–180° — také se zapnutým křížovým sekáním (v2.12.0) |
| **Úhel křížového sekání** | Křížový úhel používaný Šachovnicí, vztažený k prvnímu průjezdu |
| **Barva křížového sekání** | Barva, kterou mapa vykresluje křížový průjezd (v1.47) |
| **Krytí barvy** | Jak průhledná ta barva je (20–100 %), abyste mohli oba průjezdy porovnat (v1.47) |
| **Rozestup drah** | **25 / 30 / 35 cm** (hodnoty, které sekačka přijímá) |
| **Pořadí sekání** | **Nejprve vnitřek**, **Nejprve obvod**, nebo **Pouze vnitřek** |
| **Objezdy obvodu** | Kolik okrajových objezdů |
| **Směr objezdu obvodu** | **Po směru hodin**, **Proti směru hodin**, nebo **Náhodný** |
| **Objezdy okolo zakázaných zón** | Objezdy kolem zakázaných zón |
| **Vyhýbání překážkám** | **Žádné**, **Pouze dotyk**, **Chytrý** nebo **Chytrý (vyhýbat se plevelu při přejezdu)** |
| **Detekce překážek na obvodu** | **Žádné**, **Pouze dotyk** nebo **Chytrý** |
| **Přesné sledování okraje** | Zapnuto/vypnuto |
| **Vypnout vnější výhoz** | Zapnuto/vypnuto |

**Každé z těchto se v sekačce po zápisu potvrdí** — včetně nastavení nastavených na „vypnuto“ nebo
nulovou hodnotu. To je důležité: ta se dříve cestou k sekačce potichu zahazovala, takže volba
„Nejprve obvod“ (nebo vypnutí něčeho) vypadala, že se uložila, ale nikdy se ve skutečnosti
nepoužila. Pokud se zápis nepotvrdí, Toolkit vám to řekne, místo aby tvrdil, že uspěl.

---

## 🎨 Vzor sekání ✅

| Vzor | Co dělá |
|---|---|
| **Cikcak** | Standardní tam a zpět. |
| **Šachovnice (křížové sekání)** | Křížové / šachovnicové — dva křížící se průjezdy, pod vámi zvoleným křížovým úhlem. |
| **Adaptivní cikcak** | Cikcak, který se přizpůsobí tvaru zóny. |

Šachovnicový vzor se odesílá s přesnou kombinací nastavení, kterou sekačka potřebuje, aby oba
křížící se průjezdy položila správně — ověřeno na skutečném stroji. Pokud vám Šachovnice dřív nikdy
nefungovala, tohle je proč.

### Zobrazení toho, co křížový průjezd pokryl *(v1.47)*

Křížové sekání seká stejnou zónu **dvakrát, ve dvou směrech**. Oba se dřív vykreslovaly stejně
zeleně, takže nebylo jak poznat, jestli druhý průjezd nevynechal pruh.

Křížový průjezd se teď vykresluje **vlastní barvou** — ve výchozím stavu oranžovou — přes ten první.
Kdekoli, kam ještě nedosáhl, se pod ním stále ukazuje jako posekáno, takže vynechané místo vynikne,
dokud s ním má ještě smysl něco dělat.

Jak barva, tak **Krytí barvy** (jak průhledná je) sedí hned vedle zaškrtávátka **Křížové sekání**, zde i v panelu
vícenásobného sekání. Je to jedno nastavení: změňte ho na jednom místě a druhé ho následuje. Snižte
**Krytí barvy**, abyste přes druhý průjezd viděli ten první a porovnali je.

Obě barvy zůstanou na mapě i po sekání — po dokončeném sekání, po zrušeném i po návratu do stanice.
Spuštění nového sekání vymaže nátěr **jen pro zóny, které to sekání skutečně poseká**; všechno
ostatní zůstane, jak jste to nechali. Tlačítko 🗑️ stále vymaže vše pro danou sekačku.

> **Opraveno ve v1.47.1:** na v1.47.0 se tato barva mohla objevit u sekání, které **nebylo** křížové —
> mapa při sekání vykreslovala zeleně, pak za strojem část přebarvila oranžově. Zacházela
> s běžnou hranicí průjezdu (přechod z vnitřku na objezdy obvodu, nebo přesun na další
> zónu) jako se začátkem křížového průjezdu. Křížová barva se teď používá jen tam, kde je zóna
> skutečně nastavená na křížové sekání. Pokud z toho máte oranžovou, po aktualizaci se sama vymaže — vaše
> pokrytí to neovlivní.

---

## ⧉ Vícenásobné (dohánějící) sekání 🧰

Pro vysokou nebo přerostlou trávu — sečte stejné zóny v jednom běhu několikrát a snižujte trávu
postupně, místo abyste ji seřezali. Veškeré podrobnosti na stránce **[karty Přehled](Overview-Tab-cs)**.

**Každý průjezd nese svá vlastní tři nastavení:**

| Na průjezd | |
|---|---|
| **Výška sekání** | jak nízko ten průjezd jde |
| **Rychlost sekání** | pomalejší seká líp v husté trávě a je šetrnější k motoru nožů |
| **Rychlost nožů** | Eco / Standard / Power / Turbo pro ten průjezd |
| **Rozestup drah** | jak daleko od sebe ten průjezd klade své dráhy (25/30/35 cm) — jeďte zpočátku šířeji, ať uberete objem, a na dokončení hustěji |

Takže dvouprůjezdový běh se může prvním průjezdem plazit na Turbo a 4" a pak dokončit rychleji a
tišeji na 2". Vaše běžná nastavení se po skončení běhu automaticky vrátí zpět.

**Zóny větší než jedno nabití fungují.** Pokud baterie během průjezdu klesne, sekačka zadokuje,
dobije a ten průjezd si dokončí sama (chování její funkce Nabít a pokračovat) — běh vydrží a
další průjezd se odešle až tehdy, když ten aktuální opravdu skončí. Přehled během čekání ukazuje
„Vícenásobné sekání · Průjezd 1/2 pozastaven“. Pokud je funkce Nabít a pokračovat na sekačce
vypnutá, běh čeká u stanice, dokud nedokončený průjezd neobnovíte sami.

**Hodiny Nerušit fungují také** *(v2.13)*. Pokud začnou uprostřed běhu, sekačka na ně zaparkuje s nedokončeným
sekáním; Toolkit tuto úlohu nechá být, další průjezd podrží, dokud hodiny neskončí, a pokud sekačka pár minut po
jejich skončení sama nepokračovala, pošle ji zpět, aby dokončila. Protokol událostí říká, kdy hodiny
začaly.

### Křížové sekání u průjezdu

Nastavte ho **přímo v panelu vícenásobného sekání**, pod položkou Obvod (okraj) — zaškrtněte **Přidat
křížový (šachovnicový) průjezd** a zvolte:

- **Pouze poslední průjezd** — obvyklá volba. Běžné průjezdy trávu snižují; dokončovací průjezd je
  křížové sekání na vaší konečné výšce.
- **Pouze první průjezd**
- **Každý průjezd**

Křížový úhel se nastavuje také přímo tam. Od v2.12.0 si křížový průjezd zachová úhel pruhů, který jste
zvolili (Optimalizovaný nebo vlastní) — křížový úhel je vztažený k tomuto prvnímu průjezdu, stejně jako to dělá oficiální
aplikace 3.0.10. Po skončení běhu se obnoví váš běžný vzor.

**Úhel sekání** umožní nekřížovým průjezdům používat pevný úhel i během křížového
sekání a **Každý průjezd sekat pod jiným úhlem** rozvějíří průjezdy *z* vašeho úhlu (ne z 0°). Toto
políčko je nedostupné jen tehdy, když není z čeho otáčet — Optimalizovaný úhel bez křížového průjezdu.

## 🔄 Upravovat posun úhlu sekání — nikdy neklaďte stejné pruhy dvakrát 🧰

Vedle **Vícenásobného sekání** na kartě Mapa je **Upravovat posun úhlu sekání**. Zapněte ho a sekačka
**po každém dokončeném sekání trochu posune úhel sekání**, takže nikdy neseče dvakrát po sobě stejným
směrem — výsledek se vyrovná a vyjeté koleje jsou méně pravděpodobné.

Funguje **pro každou zónu, přesně jako každé jiné nastavení sekání**: **vyberte zóny** na mapě,
chcete-li ho nastavit jen pro tyto zóny, nebo **nevybírejte nic** a nastavte **výchozí hodnotu pro
všechny ostatní zóny**. Zóna, kterou jste si přizpůsobili, má vždy přednost před výchozím nastavením.

- **Otočit každé sekání o** — o kolik stupňů se každé sekání posune (**1–179°**). Úhel se při 180° překlápí.
- Zóna nastavená na **Optimalizovaný** se otáčí od směru, který by sekačka zvolila, takže se mění
  i zóny s automatickým úhlem.
- Zóny se vzorem **Šachovnice** a **Adaptivní cikcak** zůstávají beze změny — tyto vzory si volí
  směr samy.
- **Vynulovat otáčení** vrátí každou dotčenou zónu na její původní úhel; otáčení pak pokračuje odtud.

Spouští se **místo** dohánějícího vícenásobného sekání, ne souběžně s ním.
**[Plánovač](Calendar-and-Scheduling-cs)** má stejnou myšlenku pro opakovaná sekání: **Otáčet úhel sekání
každý běh** teď umožňuje zvolit otočení pro každý běh (1–179°) místo pevných 30°.

## Praktické recepty

**„Tráva mi přerostla.“**
Vícenásobné sekání, 3 průjezdy, výšky klesající po krocích (např. vysoko → středně → vaše běžná
výška), zaškrtněte *Každý průjezd sekat pod jiným úhlem*, Obvod = *Pouze poslední průjezd*.

**„Chci pruhy, které do trávníku nevyšlapou vzor.“**
Na kartě Mapa zapněte **Upravovat posun úhlu sekání** a zvolte, o kolik stupňů posunout každé sekání;
nebo pro naplánovaná sekání použijte v **[plánovači](Calendar-and-Scheduling-cs)** volbu **Otáčet úhel
sekání každý běh** s otočením, které chcete.

**„Jedna zóna je hrubá a jedna je výstavní.“**
Vyberte hrubou zónu → nastavte vyšší výšku sekání, nože na Power, širší rozestup → Uložit → **Vybrané zóny**.
Vyberte druhou zónu → nastavte své běžné hodnoty → Uložit → **Vybrané zóny**. Obě zóny se sekají v jednom průjezdu, každá
s vlastním nastavením.

**„Seřezává to poblíž okraje.“**
Zkuste vypnout **Přesné sledování okraje** a méně objezdů obvodu a zkontrolujte výšku sekání konkrétně v té zóně.

**„Šachovnicový vzhled se neukazuje.“**
**Vzor sekání** = **Šachovnice (křížové sekání)**, a nastavte **úhel křížového sekání** zřetelně odlišný od hlavního úhlu sekání
(nejlépe vypadá rozdíl 45–90°).


## V náhledech se ukazuje vzor, který jste nikdy nevybrali?

Sekačka si své nastavení drží, dokud ho něco nepřepíše — takže křížové sekání, které jste kdysi dávno
nastavili (v Toolkitu nebo v oficiální aplikaci), může být v sekačce stále ULOŽENÉ, i když ho nic v
Toolkitu nevybírá. Od v1.51.1 náhledy a políčko vzoru tento uložený stav ukazují poctivě. Jak ho
vymazat: zrušte výběr všech zón, otevřete Parametry sekání, zvolte **Cikcak**, **Uložit** — sekačka
se přepíše a každý náhled se natrvalo vyčistí.
