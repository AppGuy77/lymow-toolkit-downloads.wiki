🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt) · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · [🇵🇱 Polski](Home-Assistant-Entities-pl) · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Vaše sekačka v Home Assistant

Název „Home Assistant“ tu sdílejí dvě různé věci a vyplatí se vědět, kterou z nich chcete:

| | Co to je |
|---|---|
| **[Aplikace (doplněk)](Install-Home-Assistant-cs)** | Celý dashboard Toolkitu běžící na vašem stroji s Home Assistant. |
| **Tato stránka** | Publikuje vaši sekačku **do** Home Assistant jako zařízení s entitami, na kterých můžete stavět automatizace. |

Fungují spolu a každou můžete provozovat i samostatně. Tato stránka je o té druhé.

---

> **Nemáte Home Assistant?** Stejná oznámení dorazí do vašeho telefonu bez aplikace a bez Home Assistantu:
> **[Push oznámení](Push-Notifications-cs)**. Vždy jen jeden kanál — zapnutím jednoho se druhý vypne.

## Co získáte

Zařízení s přibližně **70 entitami**: baterie, stav a chyby, fix RTK, přesnost, satelity a stáří
korekce, WiFi nebo 4G se sílou signálu, výška sekání, rychlost nožů a pojezdu, plocha, čas a průběh
aktuálního sekání, celkové součty, seznam map, firmware a sériová čísla.

**RTK fix** je verdikt Toolkitu, ne surový příznak: příznak polohování sekačky, zvýšený čerstvým vlastním údajem RTK přijímače, když hlásí Fixed nebo Float — stejná hodnota, kterou posuzuje hlídač přesnosti (v2.2.2). Surový příznak je dál k dispozici jako **Position quality**.

Dvě nejužitečnější jsou **Aktuální zóna** a **Aktuální průchod**. Sekačka nehlásí ani jednu — Toolkit
je odvozuje z její polohy vůči vaší mapě. Tam, kde se zóny překrývají, je Aktuální zóna ta, která se právě seká — zóna, kterou běžící sečení vybralo a ještě nedokončilo — ne kterýkoli polygon, v němž se sekačka zrovna nachází. Zapnutí entity **V průchodu ke stanici** je čistý spouštěč
pro garážová vrata, mnohem lepší než odhadovat jen ze stavu.

Zapnutí **Povolit Home Assistantu ovládat sekačku** přidá entitu sekačky (start, pauza, dokování), Do stanice (ponechat úlohu), Do stanice a zrušit úlohu, Zrušit úlohu, Vymazat chybu, Vlastní kontrola a přepínač Světla, aby vaše automatizace a tlačítka v oznámeních mohly na sekačku působit. Při zapnutí se zeptá, zda má sekačka zůstat připojená ke cloudu, nebo jen reagovat na příkazy *(v2.8.6)* — viz **Zůstat stále připojen** v **[Nastavení](Settings-Tab-cs)**. Dálkové řízení není entita Home Assistantu: je to vlastní dálkové zobrazení Toolkitu na přehledu. **Tovární nastavení se nikdy nezpřístupní.**

> Od v1.50.2 už neexistuje samostatná entita kamery ani přepínač Kamera — živá kamera je v
> kartě dálkového ovládání na panelu (vlastní karta Ovládání v Toolkitu, vložená níže). Pokud jste měli starou
> entitu kamery, aktualizace ji za vás odstraní.

---

## Názvy entit

Entity sekačky jsou pojmenované podle sekačky: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`,
`lawn_mower.johnny_5_mower` (mezery se mění na podtržítka). Nové entity dostanou tyto názvy samy. Entity, které
jste už měli, si ponechají staré názvy (například `sensor.device_3ee0c0ecf1e4_battery`), dokud je nepřejmenujete v
**Nastavení → Home Assistant → Názvy entit**:

| | |
|---|---|
| **Náhled** | Zobrazí starý a nový název každé entity, automatizace, skripty, scény a přehledy, které by se aktualizovaly, a vše, co je třeba změnit ručně. Nic nemění. |
| **Přejmenovat nyní** | Uloží zálohu, přejmenuje entity (jejich historie se přesune s nimi) a aktualizuje automatizace, skripty, scény a přehledy, které je používají. Položky uložené v souborech YAML se vypíšou s přesnou změnou, kterou je třeba provést ručně. |
| **Stáhnout** | Uloží tyto položky **tak, jak jsou nyní**, nebo **s ID podle názvu sekačky**, a pod nimi seznam všech starých a nových názvů pro hledání a nahrazení. |
| **Obnovit / Aktualizovat** | Vrátí stažený (nebo upravený) soubor zpět do Home Assistantu poté, co zazálohuje to, co nahrazuje. |

Vypnutí **Zapnout Home Assistant a automatizace** nejprve uloží stejnou zálohu; zapnutí pojmenuje
entity podle sekačky a aktualizuje to, co je používá.

## Zapnutí

**Nastavení → Home Assistant** má dva rámečky, každý s vlastním přepínačem. **Oznámení do telefonu** jsou nahoře a
nepotřebují nic dalšího. **Home Assistant a automatizace** jsou pod nimi: jeden přepínač, **Zapnout Home Assistant a automatizace**.

Home Assistant komunikuje s takovými zařízeními přes MQTT, takže potřebuje broker: doplněk **Mosquitto broker**.

- **Na doplňku Home Assistant:** pokud Mosquitto ještě není nainstalován, nad přepínačem je tlačítko **Nainstalovat Mosquitto**,
  které otevře stránku doplňku v novém okně; přepínač zůstává zašedlý, dokud Mosquitto neběží, a pak se sám
  aktivuje bez obnovení stránky. Jakmile je zapnutý, doplněk si vezme přihlášení k brokeru ze Supervisoru Home Assistantu
  a sám přidá integraci MQTT, oblast Lawn i přehled. Žádná adresa, žádné heslo, žádný přístupový token.
  Pokud se Mosquitto později zastaví, nastavení vám řekne, ať ho spustíte (nebo nainstalujete) v Nastavení → Doplňky →
  Mosquitto broker — Home Assistant nedovolí doplňku spouštět jiné doplňky *(v2.8.1)*.
- **Na Windows, Dockeru, Linuxu nebo macOS:** otevřete nad přepínačem **Adresa Home Assistantu a přístupový token (mimo doplněk povinné)** a nejprve
  je zadejte (token získáte ve svém profilu Home Assistantu → Zabezpečení → Dlouhodobé přístupové tokeny). Přepínač
  pak vše nastaví a tam, kde váš Home Assistant má doplňky, přes tento token Mosquitto nainstaluje a spustí.

**Než se zapne**, Toolkit vyhledá vše, co by se mohlo bít, a požádá vás o potvrzení: integraci Lymow-HA
(ta a Toolkit sdílejí jedno spojení s cloudem Lymow a navzájem se vyhazují), automatizace, které už
na Lymow odkazují, integraci MQTT směřující na jiný broker — a předchozí instalaci Toolkitu, jejíž zařízení
sekaček, přehledy a oblast Lawn se znovu použijí na místě a jejíž stará přihlášení k brokeru se odeberou.

**Opravuje se sám.** Při každém spuštění, jakmile je sekačka živá, Toolkit zkontroluje, že Home Assistant odpovídá, že
broker přijímá uložené přihlášení a že entity sekačky existují, a pokud něco nesedí, sám spustí nastavení
znovu. Jediné, co napravit neumí, je token, který Home Assistant odmítá: panel to řekne a požádá o
nový. Nikdy nemažete data a nezačínáte znovu.

## Panel, který vytvoří

Jeden přehled na sekačku, pojmenovaný podle ní: řádek s rychlým pohledem na baterii, stav a chyby a pod ním vlastní
**dálkové zobrazení** Toolkitu — živá kamera a joystick — vložené z Toolkitu. Nic víc: dálkové
řízení se přes entity Home Assistantu nedělá a nejsou tu žádná tlačítka jízdy, žádná karta „Kde je“ ani
„Ovládací prvky“. Každá entita je dál na stránce zařízení sekačky a v Přehledu pro vaše automatizace.

Na Windows, Dockeru, Linuxu a macOS je přehled v postranním panelu Home Assistantu s ikonou robota. Na doplňku
je položkou postranního panelu samotný Toolkit, takže se k přehledu dostanete z Přehledu nebo přes jeho adresu.

## Oznámení do telefonu

**Nastavení → Home Assistant → Oznámení do telefonu** — vlastní rámeček s vlastním přepínačem (v1.60.2). **Nepotřebuje**
Zapnout Home Assistant a automatizace, broker ani žádné nastavování: push jde přes samotný Home Assistant na
každý telefon, který má aplikaci Home Assistant Companion. Na doplňku není co nastavovat; na Windows,
Dockeru nebo Linuxu použije adresu Home Assistantu a přístupový token z rámečku Home Assistant a automatizace níže.

Zprávy jsou záměrně krátké — telefon ukáže jako titulek název sekačky a tělo říká, co dělá:

| Sekání | Dokování a nabíjení | Problémy | Akce Toolkitu |
|---|---|---|---|
| Sekání spuštěno: Přední, Zadní trávník | Vrací se do stanice k nabití — zbývá část úlohy | Chyba: Motor nožů se zastavil | Plán Všední dny selhal: … |
| Pokračování úlohy: Zadní trávník | Vrací se do stanice k nabití — úloha dokončena | NOUZOVÉ ZASTAVENÍ | Plán Všední dny přeskočen: … |
| Zóna dokončena: Zadní trávník | Plně nabito | Chyba vymazána | Toolkit aktualizován na 1.60.2 |
| Úloha dokončena: 3 zóny, 412 m², 58 min (41 %) | Zastaveno na zahradě | Zaseknuto v zóně Zadní trávník | Aktualizace Toolkitu selhala |
| Úloha zrušena / Úloha ukončena na 41 % — nedokončeno | | Zvednuto | Potřebuje vás: automatické pokračování to vzdalo |
| Pozastaveno v zóně Zadní trávník / Pozastaveno: slabé RTK | | Offline / Znovu online | PAUZA NEPOTVRZENA, stále Seká |
| | | Zámek geofence | Ochrana přesnost RTK selhala |
| | | Porucha nabíjení | Bezpečnostní zastavení: … |
| | | Zpráva sekačky č. 15 | Průjezd 1 z 2 hotov / Vícenásobné sekání zastaveno: … |
| | | | Znovu se přihlaste k Lymow |
| | | | Sekání zrušeno: nespustil ho Toolkit |

Příčina a následek jsou jedno oznámení: když Toolkit sekačku pozastaví kvůli přesnosti RTK nebo ztrátě spojení se základnou, řádek
Pozastaveno nese důvod a vlastní Pozastaveno sekačky o chvíli později se neopakuje; pokračování, které vyvolal Toolkit,
je součástí řádku Pokračování úlohy („Pokračování úlohy: Zadní trávník, RTK zpět“). **Pokračování úlohy** uvádí první zónu úlohy,
kterou sekačka ještě nedokončila — kam míří, i když vyjíždí z nabíjecí stanice. **Každá cesta do stanice je jedno
oznámení** *(v2.8.5)*, odeslané, jakmile je znám její výsledek: „Vrací se do stanice k nabití — zbývá část úlohy“ (nebo „zbývá část úlohy,
sama nebude pokračovat“, když je Nabít a pokračovat vypnuto, a „(déšť)“ při návratu kvůli dešti), „— úloha dokončena“, „— úloha
zrušena“ nebo „— úloha ukončena na 41 %“. Přestávka na dobití je toto oznámení a pak „Pokračování úlohy“; Plně nabito se u ní
neposílá. Cestu domů kvůli chybě ohlásí vlastní oznámení té chyby. Dokování, V dokovací stanici, Déšť a dokování při slabé baterii stále
spouštějí událost Home Assistantu, ale do telefonu se neposílají. „Chyba“ čeká deset sekund na název poruchy.

**Každé oznámení má vlastní přepínač.** **Vybrat oznámení…** otevře úplný seznam 31 zpráv — jeden řádek
na zprávu, každý s přepínačem, přesným textem, který telefon ukáže, a tlačítkem **Test**, které tu jednu
zprávu hned pošle na vaše telefony. Zapnout vše / Vypnout vše pro každou skupinu, Výchozí a vyhledávací pole; počet vedle tlačítka ukazuje,
kolik jich je zapnuto. Je to jeden seznam pro celý účet, uložený v Toolkitu, takže každý prohlížeč vidí totéž. Zpráva
se odešle, jen když je zapnuté Push oznámení do aplikace Home Assistant, je zapnutá její skupina a je zapnutý její vlastní přepínač; entita událostí se přesto spustí
pro každou událost. Zprávy i jejich tlačítka přicházejí v jazyce nastaveném v Nastavení. Tlačítka **Pozastavit, Pokračovat, Do stanice, Zastavit a do stanice, Zrušit
úlohu a Vymazat chybu** jsou součástí oznámení a používají stejnou příkazovou cestu jako tlačítka přehledu, takže
potřebují **Povolit Home Assistantu ovládat sekačku**. Každá událost také spustí **entitu událostí** Home Assistantu pro každou
sekačku, pro vaše vlastní automatizace a hlášení do reproduktorů.

Oznámení nezávisí na protokolu událostí: odesílají se, i když je „Zaznamenávat události“ vypnuto.

---

## Vypnutí

Vypněte **Zapnout Home Assistant a automatizace**. Publikování se zastaví a seznam vám umožní zvolit, co odebrat:
zařízení sekaček a jejich entity a přehledy s oblastí Lawn (obojí ve výchozím stavu zaškrtnuté). Integrace MQTT,
její přihlášení a broker Mosquitto se nabízejí jen tehdy, když nic jiného v Home Assistantu MQTT nepoužívá, a ve
výchozím stavu nejsou zaškrtnuté — cizí most Zigbee nebo senzory nikdy neodejdou s Toolkitem. Na doplňku se samotný
Mosquitto odebírá v Nastavení → Doplňky: Home Assistant nedovolí doplňku odebírat jiné doplňky, takže to seznam
uvádí *(v2.8.1)*. Vaše nastavení a token zůstávají, takže
opětovné zapnutí je jedno kliknutí. Vypnuto zůstává vypnuto, i na doplňku.

## Potíže?

**„Home Assistant už má integraci MQTT…“** — Home Assistant povoluje jen jednu integraci MQTT a
žádná z entit vaší sekačky nedorazila přes tu, kterou má, takže míří na jiný broker. Odeberte ji v
**Nastavení → Zařízení a služby → MQTT**, pak vypněte a znovu zapněte **Zapnout Home Assistant a automatizace** s nezaškrtnutými položkami k odebrání. Pokud jste přenos právě
zapnuli, nejprve pár sekund počkejte a zkuste to znovu.

**V Home Assistant se nic neobjeví** — zkontrolujte, že je **Zapnout Home Assistant a automatizace** zapnuté
a panel hlásí **Zapnuto.** s počtem entit. Obvyklými viníky jsou adresa brokeru, uživatelské jméno a heslo.

**Chybí tlačítka a přepínače** — **Povolit Home Assistantu ovládat sekačku** je vypnuté. S vypnutým
se vůbec nepublikují, takže v Home Assistant není co najít.

**„Home Assistant token odmítl“** — tokeny lze odvolat a některé obnovy nepřežijí. Vytvořte nový a
vložte ho znovu.

**„Tento Toolkit nepublikuje: broker nepotvrdil připojení.“** — obvykle bylo přihlášení k brokeru
v Home Assistantu smazáno. Vypněte a znovu zapněte **Zapnout Home Assistant a automatizace** s nezaškrtnutými položkami k odebrání: Toolkit zjistí, že přihlášení
už nefunguje, vytvoří nové a znovu se připojí. Vašeho vlastního brokeru se nikdy nedotkne.

Více v **[Řešení potíží](Troubleshooting-cs)**.
