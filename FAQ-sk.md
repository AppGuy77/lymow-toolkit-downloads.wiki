🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt) · [🇨🇳 简体中文](FAQ-zh) · [🇵🇱 Polski](FAQ-pl) · [🇭🇷 Hrvatski](FAQ-hr) · [🇸🇮 Slovenščina](FAQ-sl) · [🇳🇴 Norsk bokmål](FAQ-nb) · [🇲🇾 Bahasa Melayu](FAQ-ms) · [🇮🇳 தமிழ்](FAQ-ta)

# Často kladené otázky

## Základy

**Čo to je?**
Bezplatný doplnkový panel pre kosačku Lymow One. Spustíte ho na vlastnom počítači; prihlási sa
vaším účtom Lymow a ovláda vašu skutočnú kosačku — a navyše pridáva plánovač, kalendár histórie
kosenia, mapu čerstvosti, teplotné mapy RTK a rádiového spojenia a automatické bezpečnostné ochrany.

**Vyrába ho Lymow?**
Nie. Je to nezávislý komunitný projekt — **nie je prepojený s Lymow, nie je ňou schválený ani
podporovaný**. Nepýtajte sa naň podpory Lymow.

**Stojí niečo?**
Nie. Je bezplatný a s otvoreným zdrojovým kódom (GNU AGPL v3).

**Nahrádza oficiálnu aplikáciu?**
Nie — dopĺňa ju. Niektoré veci, napríklad aktualizácie firmvéru, sa stále robia v oficiálnej aplikácii. Úpravy
mapy fungujú v oboch: od verzie v2.11.0 karta **[Ovládanie](Remote-Tab-sk)** v Toolkite premenúva, odstraňuje, spája a rozdeľuje
zóny a pomocou **✏️ Upraviť mapu** vytvára zóny, zakázané oblasti a prechody jazdou kosačky.

**Prídem o záruku?**
S kosačkou komunikuje rovnako ako oficiálna aplikácia, cez váš vlastný účet. Za dodržiavanie
záručných podmienok a miestnych zákonov však zodpovedáte vy. Pozrite
**[Bezpečnosť a vylúčenie zodpovednosti](Safety-and-Disclaimer-sk)**.

---

### Môžem Toolkit používať vo svojom jazyku?

Áno. Nastavenia → **Jazyk** ponúka 24 jazykov a rovnaký výber má aj prihlasovacia obrazovka.
Voľba sa ukladá na serveri, takže sa ňou riadi každé zariadenie, ktoré Toolkit otvorí. Stránky wiki,
ktoré vo vašom jazyku existujú, sa z tlačidla 📚 otvárajú vo vašom jazyku; ešte nepreložené stránky
sa otvoria v angličtine. Pozrite [Nastavenia](Settings-Tab-sk#-jazyk-).

## Prevádzka

**Musí môj počítač zostať zapnutý?**
**Áno, pre čokoľvek automatické.** Plánovanie, bezpečnostné ochrany, teplotné mapy aj zaznamenávanie
histórie bežia z vášho počítača. **Karta prehliadača nemusí byť otvorená** — program však
musí bežať.

**Na akom počítači ho najlepšie spustiť?**
Na niečom stále zapnutom a tichom: Raspberry Pi, NAS alebo Home Assistant. Stolný počítač funguje
dobre, ak ho neuspávate.

**Musí byť v rovnakej sieti ako kosačka?**
**Nie** — všetko beží cez cloud. **Jedinou** výnimkou je bezplatná cesta kamery cez Wi-Fi.
Ak ho nainštalujete inde, kamera vždy používa **4G/mobilné dáta**. Pozrite
**[Karta Ovládanie](Remote-Tab-sk)**.

**Môžem ho spustiť na dvoch počítačoch naraz?**
V podstate nie — cloud Lymow povoľuje **jedno pripojenie na účet**, takže dve inštancie (alebo jedna
inštancia plus oficiálna aplikácia) sa budú striedavo vyhadzovať offline. Vyberte si jednu.

**Funguje s viacerými kosačkami?**
Áno. Kosačku vyberte v hlavičke. Mapa každej kosačky je prísne oddelená, takže príkaz nikdy
nemôže zasiahnuť tú nesprávnu.

**Ktoré regióny sú podporované?**
USA – východ (Ohio) — Amerika, Európa (Írsko), Ázia a Tichomorie (Sydney), Ázia a Tichomorie (Hongkong) a Ázia a Tichomorie (Singapur) — vyberte ten, do ktorého patrí váš účet Lymow.

---

## Bezpečnosť a ovládanie

**Môže kosiť, keď nie som doma?**
Áno — na to slúži plánovanie. Prečítajte si však
**[Bezpečnosť a vylúčenie zodpovednosti](Safety-and-Disclaimer-sk)**: robot s bežiacimi nožmi bez dozoru je
vaše rozhodnutie a vaša zodpovednosť.

**Čo sa stane, keď mi počas kosenia vypadne internet?**
Kosačka kosí ďalej — je autonómna. Prestane fungovať *dohľad* Toolkitu: ochrany ju
nemôžu pozastaviť a vy ju nevidíte. Keď sa pripojenie vráti, Toolkit sa znova pripojí a
doplní históriu.

**Roztočia sa nože, keď počas diaľkového ovládania vypadne kamera?**
Nie. Ručné roztočenie nožov na karte Ovládanie je povolené iba **kým prichádza živý obraz z kamery**,
čo vynucuje samotný Toolkit. Keď sa video stratí, nože sa zastavia. Bežné
autonómne kosenie to neovplyvňuje.

**Dokáže zastaviť kosačku, keď sa pokazí GPS?**
Áno — to je **ochrana presnosti RTK** a samostatná **ochrana spojenia** pre prípad, že vypadne rádiové
spojenie so základňovou stanicou. Pozrite
**[Bezpečnostné ochrany](Safety-Guards-and-Auto-Recovery-sk)**.

---

## Funkcie

**Prečo sa rýchlosť nožov zobrazuje ako Eco/Standard/Power/Turbo namiesto otáčok?**
Pretože presne toto kosačka skutočne prijíma — štyri úrovne. Staršie verzie ponúkali číslo otáčok,
ktoré kosačka orezala na maximum, takže nože bežali **stále na Turbo**.
Zobrazovať názvy je poctivé. *Namerané* otáčky nájdete v diagnostike
**[Rozšírené údaje](Advanced-Data-Tab-sk)**.

**Môžem zmeniť rýchlosť kosenia počas kosenia?**
Áno, od verzie v2.13: kým kosenie beží, **Nastavenia kosačky** zobrazia panel **Len toto kosenie** — výška kosenia,
rýchlosť kosenia a rýchlosť nožov pre aktuálne kosenie, bez zásahu do uložených nastavení zón. Ak zmenu použijete, kým
kosačka kosí, kosačka sa pozastaví, zmenu vykoná a pokračuje; panel vám povie, či ju kosačka prijala.

**Prečo sa hovorí o „presnosti“ (precision), a nie o „správnosti“ (accuracy)?**
Pretože sú to dve rôzne veci a číslo, ktoré kosačka hlási, je tá prvá. **Presnosť**
vyjadruje, ako tesne kosačka verí, že pozná svoju polohu — hodnota ±0,02 m. **Správnosť** vyjadruje, ako
blízko je táto poloha k miestu, kde stroj skutočne je. Môžete byť mimoriadne presní a
úplne vedľa: sebaistý fix posunutý o necelý meter je presný a nesprávny. Toolkit vidí vždy
iba vlastný odhad presnosti kosačky, a preto to tak nazýva.

**Môžem nastaviť ochrany v rôznych častiach záhrady rôzne?**
Áno — obe, pre každú zónu aj pre každý prechod. Limity presnosti môžu byť na otvorenom priestranstve voľnejšie a
pri ceste prísnejšie; ochrane spojenia možno prikázať, aby slabé spojenie ignorovala alebo vôbec nepozastavovala
na overenom hluchom mieste LoRa, kde sa kosačka spoľahlivo orientuje kamerou. Tam, kde sa zóny prekrývajú,
víťazí najprísnejšie nastavenie. Pozrite **[Teplotné mapy RTK a spojenia](RTK-and-Link-Heat-Maps-sk)**.

**Moja stanica je v garáži a kosačka nevyjde. Čo mám nastaviť?**
Od v2.14.11 ju ochrana presnosti sama nechá na pokoji na prechode k stanici a pri výjazde zo stanice
až do prvého dobrého fixu. Ak sa aj tak zastavuje, zvýšte **Preskočiť blízko stanice** — je k dispozícii pre ochranu presnosti
aj ochranu spojenia, až do 15 m. Vnútri tohto polomeru ochrany mlčia, a to je správne: vlastné dokovanie a
výjazd Lymow používajú kameru, nie satelitný fix.

**Otvoril som okno nastavení, len aby som sa pozrel, a teraz sa mi nastavenia zmenili.**
Použite **Zrušiť** namiesto Hotovo — každé okno nastavení ho má a vráti všetko presne
do stavu, v akom ste ho našli, vrátane farieb mapy a prepínačov prekrytí. (Tieto okná aplikujú zmeny naživo,
aby sa náhľad mapy aktualizoval počas ťahania, a práve preto tlačidlo Zrušiť existuje.)

**Prečo zóna v Čerstvosti zostáva červená, hoci som ju pokosil?**
Čerstvosť započíta iba zóny, ktoré **dokončené** kosenie skutočne nahlásilo ako pokosené. Nikdy
nič neháda. Prerušené kosenie sa nepočíta.

**Prečo je satelitná snímka posunutá oproti mojim zónam?**
Satelitné snímky bývajú posunuté o pár metrov. Použite **🔓 Odomknúť snímky** a potiahnite
*snímku* na správne miesto — **vaše zóny sa nikdy nehýbu**. Zarovnanie je jedno nastavenie na lokalitu a poskytovateľa
snímok, spoločné pre všetky kosačky v nej, každý prehliadač aj minimapy kamier. Pri dvoch alebo viacerých
základniach RTK má každá základňa vlastné: **Nastavenia → Multiple RTK → Zarovnať snímky** *(v2.8.0)*.

**Môžem v jednom behu pokosiť zóny z dvoch rôznych máp?**
Áno — **Použiť viac máp**. Obe mapy musia zdieľať tú istú stanicu a základňu RTK. Oficiálna aplikácia
to nedokáže vôbec.

**Môžem premenovať zónu bez Bluetooth?**
Áno, cez cloud, a Toolkit načíta mapu späť, aby potvrdil, že sa zmena uplatnila. Premenovanie
sa zobrazí aj v oficiálnej aplikácii. Od verzie v2.11.0 karta **[Ovládanie](Remote-Tab-sk)** aj odstraňuje, spája a rozdeľuje
zóny a **✏️ Upraviť mapu** vytvára nové zóny, zakázané oblasti a prechody a prekresľuje hranice jazdou
kosačky so živým obrazom — všetko bez Bluetooth.

**Podporuje kosenie iba obvodu alebo iba vnútra?**
Poradie kosenia ponúka **Najprv vnútro**, **Najprv okraj** a **Iba vnútro**. Pozrite
**[Nastavenia kosenia](Cutting-Settings-Explained-sk)**.

**Môžem exportovať svoje údaje?**
Áno — denníky RTK sa exportujú do CSV/TXT, Denník udalostí má **📋 Kopírovať** a **⬇️ Stiahnuť (.txt)** a **Nastavenia → Zálohovanie
a obnovenie → Stiahnuť nastavenia** uloží do jedného súboru všetky nastavenia spolu s vyfarbením pokosených plôch, záznamom čerstvosti a teplotnými mapami.
Zálohy máp sú body obnovenia uložené vo vašom účte Lymow (**Nastavenia → Mapy**).

---

### Prečo sa moja Wi-Fi kamera vždy prepne na 4G?

Takmer vždy ide o **nastavenia multicastu vo vašom routeri**. Obraz cez Wi-Fi ide priamo z vášho
telefónu/PC do kosačky a obe strany sa nájdu pomocou multicastu — ak ho router blokuje,
nikdy sa nestretnú a kamera prejde na 4G (ktoré ide namiesto toho cez cloud).

Zapnite **obe** tieto možnosti: **multicast routing** (zvyčajne LAN → IPTV) a **IGMP Snooping**
(zvyčajne Wireless → Professional). Vypnutie IGMP Snooping Wi-Fi kameru rozbije.

Že je príčina práve v tomto, spoznáte podľa toho, že **zlyháva aj Wi-Fi kamera v oficiálnej aplikácii Lymow** — potrebuje
to isté. Podrobnosti a overený funkčný príklad: **[Riešenie problémov](Troubleshooting-sk)**.

Od verzie v2.1.8 Toolkit najprv skúša vlastné relé („WiFi cez Toolkit“: Toolkit načíta kameru cez vašu
domácu sieť a pošle vám ju ďalej), takže aj router, ktorý blokuje multicast, obvykle obraz cez WiFi
dostane — 4G je až posledná možnosť.

## Súkromie a bezpečnosť

**Kam idú moje prihlasovacie údaje?**
Do cloudu Lymow, rovnako ako z oficiálnej aplikácie. Ukladajú sa na **vašom** počítači. Nikto
iný ich nedostane.

**Posielajú sa moje údaje niekam?**
Žiadna analytika tretích strán, žiadna telemetria do projektu. Vaša mapa, história a nastavenia zostávajú
v dátovom priečinku Toolkitu na vašom počítači.

**Je vzdialený odkaz bezpečný?**
Sprístupňuje váš panel na internete, chránený vaším heslom panela. Používajte silné,
jedinečné heslo, alebo zostaňte pri prístupe cez LAN/VPN. Predvolene je zapnutý; vypnite **Prístup mimo domova** (v lište hore na
paneli) a odkaz sa vypne, nielen skryje. Pozrite
**[Vzdialený prístup](Remote-Access-and-Phone-sk)**.

**Prečo Windows Defender označil súbor .exe?**
Falošný poplach pri nepodpísanom inštalátore. Súbor `.exe` sa už nezverejňuje — inštalátor pre Windows je **`.msi`**
a Defender ho nechá na pokoji. Podrobnosti v **[Inštalácia na Windows](Install-Windows-sk)**.

---

## Aktualizácie a podpora

**Ako aktualizujem?**
Znova si stiahnite [najnovšie vydanie](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)
a nainštalujte ho cez existujúcu verziu. Vaše údaje zostanú zachované. Pozrite **[Aktualizácia](Updating-sk)**.

**Ako zistím, čo sa zmenilo?**
**[História vydaní](Release-History)** — napísaná zrozumiteľnou angličtinou.

**Kde získam pomoc?**
[Skupina na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/) na otázky,
[issues](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose) na chyby a
[súkromné bezpečnostné hlásenie](https://github.com/AppGuy77/lymow-toolkit-downloads/security/advisories/new)
na bezpečnostné problémy. Pozrite **[Hlásenie chýb](Reporting-Bugs-and-Security-sk)**.

**Môžem prispieť alebo požiadať o funkciu?**
Áno — otvorte
[žiadosť o funkciu](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose).
Obzvlášť cenná je spätná väzba z praxe o **obnovení po chybe**: ktorý kód chyby a čo sa
stalo.
