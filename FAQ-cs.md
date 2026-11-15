🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt) · [🇨🇳 简体中文](FAQ-zh) · [🇵🇱 Polski](FAQ-pl) · [🇭🇷 Hrvatski](FAQ-hr) · [🇸🇮 Slovenščina](FAQ-sl) · [🇳🇴 Norsk bokmål](FAQ-nb) · [🇲🇾 Bahasa Melayu](FAQ-ms) · [🇮🇳 தமிழ்](FAQ-ta)

# Časté dotazy

## Základy

**Co to je?**
Bezplatný doplňkový panel pro sekačku Lymow One. Spouštíte ho na vlastním počítači; přihlásí se
vaším účtem Lymow a ovládá vaši skutečnou sekačku — a navíc přidává plánovač, kalendář s historií
sekání, mapu čerstvosti zón, teplotní mapy RTK a rádiového spojení a automatické bezpečnostní pojistky.

**Vyrábí ho Lymow?**
Ne. Jde o nezávislý komunitní projekt — **není spojen s Lymow, není jím schválen ani podporován**.
Neobracejte se s ním na podporu Lymow.

**Stojí to něco?**
Ne. Je zdarma a s otevřeným zdrojovým kódem (GNU AGPL v3).

**Nahrazuje oficiální aplikaci?**
Ne — doplňuje ji. Některé věci, například aktualizace firmwaru, se stále dělají v oficiální aplikaci. Úpravy
mapy fungují v obou: od v2.11.0 karta **[Ovládání](Remote-Tab-cs)** v Toolkitu přejmenovává, maže, slučuje a rozděluje
zóny a s **✏️ Upravit mapu** vytváří zóny, zakázané oblasti a průchody jízdou sekačky.

**Přijdu o záruku?**
Se sekačkou komunikuje stejným způsobem jako oficiální aplikace, přes váš vlastní účet. Za dodržení
záručních podmínek a místních zákonů ale odpovídáte vy. Viz
**[Bezpečnost a prohlášení](Safety-and-Disclaimer-cs)**.

---

### Můžu Toolkit používat ve svém jazyce?

Ano. Nastavení → **Jazyk** nabízí 24 jazyků a stejný výběr má i přihlašovací obrazovka.
Volba se ukládá na serveru, takže se jí řídí každé zařízení, které Toolkit otevře. Stránky wiki, které
ve vašem jazyce existují, jsou z tlačítka 📚 odkazovány ve vašem jazyce; dosud nepřeložené stránky
se otevřou anglicky. Viz [Nastavení](Settings-Tab-cs#-jazyk-).

## Provoz

**Musí můj počítač zůstat zapnutý?**
**Ano, pro cokoli automatického.** Plánování, bezpečnostní pojistky, teplotní mapy i záznam
historie běží z vašeho počítače. **Karta prohlížeče otevřená být nemusí** — program ale
běžet musí.

**Na jakém stroji ho spouštět nejlépe?**
Na něčem, co je stále zapnuté a tiché: Raspberry Pi, NAS nebo Home Assistant. Stolní počítač
poslouží také, pokud ho neuspáváte.

**Musí být ve stejné síti jako sekačka?**
**Ne** — všechno běží přes cloud. **Jedinou** výjimkou je bezplatná cesta kamery přes Wi-Fi.
Když ho nainstalujete jinde, kamera vždy použije **4G / mobilní data**. Viz
**[Karta Ovládání](Remote-Tab-cs)**.

**Můžu ho spustit na dvou počítačích najednou?**
Prakticky ne — cloud Lymow povoluje **jedno připojení na účet**, takže dvě instance (nebo jedna
instance plus oficiální aplikace) se budou střídavě vyhazovat offline. Vyberte si jednu.

**Funguje s více sekačkami?**
Ano. Sekačku vyberete v záhlaví. Mapa každé sekačky je přísně oddělená, takže příkaz nikdy
nemůže zasáhnout tu nesprávnou.

**Které oblasti jsou podporované?**
USA – východ (Ohio) — Amerika, Evropa (Irsko), Asie a Tichomoří (Sydney), Asie a Tichomoří (Hongkong) a Asie a Tichomoří (Singapur) — vyberte tu, ke které patří váš účet Lymow.

---

## Bezpečnost a ovládání

**Může sekat, když jsem pryč?**
Ano — právě k tomu slouží plánování. Přečtěte si ale prosím
**[Bezpečnost a prohlášení](Safety-and-Disclaimer-cs)**: robot s běžícími noži bez dozoru je
vaše rozhodnutí a vaše odpovědnost.

**Co se stane, když mi uprostřed sekání vypadne internet?**
Sekačka seká dál — je autonomní. Co se zastaví, je *dohled* Toolkitu: pojistky ji nemohou
pozastavit a vy ji nevidíte. Jakmile se připojení vrátí, Toolkit se znovu připojí a
historii dohledá.

**Roztočí se nože, když při dálkovém ovládání vypadne kamera?**
Ne. Ruční roztočení nožů na kartě Ovládání je povoleno **jen dokud přichází obraz z živé
kamery**, což vynucuje samotný Toolkit. Když video vypadne, nože se zastaví. Běžné
autonomní sekání to neovlivňuje.

**Dokáže sekačku zastavit, když se zhorší GPS?**
Ano — k tomu slouží **pojistka přesnosti RTK** a samostatná **pojistka spojení** pro případ, že
vypadne rádiové spojení se základnovou stanicí. Viz
**[Bezpečnostní pojistky](Safety-Guards-and-Auto-Recovery-cs)**.

---

## Funkce

**Proč se rychlost nožů zobrazuje jako Eco/Standard/Power/Turbo místo otáček?**
Protože přesně to sekačka ve skutečnosti přijímá — čtyři úrovně. Dřívější verze nabízely číslo
v otáčkách, které sekačka ořízla na maximum, takže nože běžely **pořád na Turbo**.
Zobrazovat názvy je poctivé. *Naměřené* otáčky najdete v diagnostice na kartě
**[Pokročilá data](Advanced-Data-Tab-cs)**.

**Můžu během sekání změnit rychlost sekání?**
Ano, od v2.13: během sekání **Nastavení sekačky** zobrazuje panel **Jen toto sekání** — výšku sekání,
rychlost sekání a rychlost nožů pro aktuální sekání, aniž by se změnila uložená nastavení zón. Použijete-li změnu, zatímco
sekačka seče, pozastaví se, změnu provede a pokračuje; panel uvádí, zda ji sekačka přijala.

**Proč se píše „přesnost“ (precision), a ne „správnost“ (accuracy)?**
Protože jde o dvě různé věci a číslo, které sekačka hlásí, je ta první. **Přesnost** říká, jak
těsně sekačka věří, že zná svou polohu — údaj ±0,02 m. **Správnost** říká, jak blízko je tato
poloha místu, kde stroj skutečně je. Můžete být mimořádně přesní a úplně vedle: sebejistý fix
posunutý o metr je přesný a nesprávný. Toolkit vidí jen vlastní odhad přesnosti sekačky, a tak ho
tak i nazývá.

**Můžu pojistky nastavit jinak v různých částech zahrady?**
Ano — obě, pro každou zónu i každý průchod. Limity přesnosti mohou být volnější na otevřeném
prostranství a přísnější u silnice; pojistce spojení lze říct, aby slabé spojení ignorovala nebo
vůbec nepozastavovala v ověřeném hluchém místě LoRa, kde sekačka dobře jede po kameře. Tam, kde se
zóny překrývají, vítězí nejpřísnější nastavení. Viz **[Teplotní mapy RTK a spojení](RTK-and-Link-Heat-Maps-cs)**.

**Moje stanice je v garáži a sekačka nevyjede. Co mám nastavit?**
Od v2.14.11 ji pojistka přesnosti sama nechá na pokoji v průchodu ke stanici a při výjezdu ze stanice
až do prvního dobrého fixu. Pokud se přesto zastavuje, zvyšte **Přeskočit u stanice** — je k dispozici pro pojistku přesnosti
i pojistku spojení, až do 15 m. Uvnitř tohoto poloměru pojistky mlčí, a to je správně: vlastní dokování a
výjezd Lymow používají kameru, ne satelitní fix.

**Otevřel(a) jsem okno nastavení jen pro nahlédnutí a teď se mi nastavení změnilo.**
Použijte **Zrušit** místo Hotovo — má ho každé okno nastavení a vrátí všechno přesně do stavu,
v jakém jste to našli, včetně barev mapy a přepínačů překryvných vrstev. (Tato okna používají změny
živě, aby se náhled mapy aktualizoval při tažení, a právě proto Zrušit existuje.)

**Proč zóna v Čerstvosti zůstává červená, i když jsem ji posekal(a)?**
Čerstvost započítá jen zóny, které **dokončené** sekání skutečně nahlásilo jako posekané. Nikdy
nehádá. Přerušené sekání se nepočítá.

**Proč je satelitní snímek posunutý oproti mým zónám?**
Satelitní snímky bývají o něco málo posunuté. Použijte **🔓 Odemknout snímky** a přetáhněte
*snímek* na správné místo — **vaše zóny se nikdy nepohnou**. Zarovnání je jedno nastavení na lokalitu a poskytovatele
snímků, společné pro všechny sekačky v té lokalitě, každý prohlížeč i minimapy kamer. Při dvou a více základnách RTK
má každá základna vlastní: **Nastavení → Multiple RTK → Zarovnat snímky** *(v2.8.0)*.

**Můžu v jednom běhu posekat zóny ze dvou různých map?**
Ano — **Použít více map**. Obě mapy musí sdílet stejnou nabíjecí stanici a základnovou stanici RTK.
Oficiální aplikace to neumí vůbec.

**Můžu přejmenovat zónu bez Bluetooth?**
Ano, přes cloud, a Toolkit mapu zpětně načte, aby ověřil, že se změna uplatnila. Nový název
se zobrazí i v oficiální aplikaci. Od v2.11.0 karta **[Ovládání](Remote-Tab-cs)** také maže, slučuje a rozděluje
zóny a **✏️ Upravit mapu** vytváří nové zóny, zakázané oblasti a průchody a překresluje hranice jízdou
sekačky s živým obrazem — vše bez Bluetooth.

**Podporuje sekání pouze obvodu nebo pouze vnitřku?**
Pořadí sekání nabízí **Nejprve vnitřek**, **Nejprve obvod** a **Pouze vnitřek**. Viz
**[Nastavení sekání](Cutting-Settings-Explained-cs)**.

**Můžu si exportovat data?**
Ano — protokoly RTK se exportují do CSV/TXT, Protokol událostí má **📋 Kopírovat** a **⬇️ Stáhnout (.txt)** a **Nastavení → Zálohování
a obnovení → Stáhnout nastavení** uloží do jednoho souboru všechna nastavení i posekané plochy, záznam čerstvosti a teplotní mapy.
Zálohy map jsou body obnovení uložené ve vašem účtu Lymow (**Nastavení → Mapy**).

---

### Proč se moje kamera přes Wi-Fi vždy přepne na 4G?

Téměř vždy za to může **nastavení multicastu ve vašem routeru**. Obraz přes Wi-Fi jde přímo
z vašeho telefonu/PC do sekačky a obě strany se navzájem najdou pomocí multicastu — pokud ho tedy
router blokuje, nikdy se nepotkají a kamera se přepne na 4G (které místo toho jde přes cloud).

Zapněte **obojí**: **multicast routing** (obvykle LAN → IPTV) a **IGMP Snooping**
(obvykle Wireless → Professional). Vypnutí IGMP Snooping kameru přes Wi-Fi rozbije.

Že je příčina právě tady, poznáte podle toho, že **selhává i kamera přes Wi-Fi v oficiální
aplikaci Lymow** — potřebuje totéž. Podrobnosti a ověřený funkční příklad: **[Řešení potíží](Troubleshooting-cs)**.

Od verze v2.1.8 zkouší Toolkit nejdřív vlastní relé („WiFi přes Toolkit“: Toolkit si vyzvedne obraz z kamery
přes vaši domácí síť a předá vám ho), takže i router, který blokuje multicast, obvykle WiFi obraz dostane —
4G je až poslední možnost.

## Soukromí a zabezpečení

**Kam putují moje přihlašovací údaje?**
Do cloudu Lymow, stejně jako z oficiální aplikace. Uložené jsou na **vašem** počítači. Nikdo
jiný je nedostane.

**Odesílají se moje data někam?**
Žádná analytika třetích stran, žádná telemetrie do projektu. Vaše mapa, historie a nastavení
zůstávají v datové složce Toolkitu na vašem počítači.

**Je vzdálený odkaz bezpečný?**
Vystavuje váš panel do internetu, chráněný heslem k panelu. Použijte silné a jedinečné heslo,
nebo zůstaňte u přístupu přes LAN/VPN. Ve výchozím stavu je zapnutý; vypněte **Vzdálený přístup** (v liště nahoře
na panelu) a odkaz se ukončí, ne jen skryje. Viz
**[Vzdálený přístup](Remote-Access-and-Phone-cs)**.

**Proč Windows Defender označoval soubor .exe?**
Falešný poplach kvůli nepodepsanému instalátoru. Soubor `.exe` se už nevydává — instalátorem pro Windows je **`.msi`**
a Defender ho nechává na pokoji. Podrobnosti v **[Instalace na Windows](Install-Windows-cs)**.

---

## Aktualizace a podpora

**Jak aktualizuji?**
Znovu si stáhněte [nejnovější vydání](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)
a nainstalujte ho přes stávající verzi. Vaše data zůstanou zachována. Viz **[Aktualizace](Updating-cs)**.

**Jak zjistím, co se změnilo?**
**[Historie vydání](Release-History)** — psaná srozumitelnou angličtinou.

**Kde získám pomoc?**
[Skupina na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/) pro dotazy,
[issues](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose) pro chyby a
[soukromé hlášení](https://github.com/AppGuy77/lymow-toolkit-downloads/security/advisories/new)
pro bezpečnostní problémy. Viz **[Hlášení chyb](Reporting-Bugs-and-Security-cs)**.

**Můžu přispět nebo požádat o funkci?**
Ano — otevřete
[požadavek na funkci](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose).
Obzvlášť cenná je zpětná vazba z praxe o **zotavení z poruch**: který kód chyby a co se stalo.
