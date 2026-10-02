🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt)

# Vaša kosačka v Home Assistant

Názov „Home Assistant" tu zdieľajú dve rôzne veci a oplatí sa vedieť, ktorú
chcete:

| | Čo to je |
|---|---|
| **[Aplikácia (doplnok)](Install-Home-Assistant-sk)** | Celý panel Toolkitu bežiaci na vašom počítači s Home Assistant. |
| **Táto stránka** | Publikuje vašu kosačku **do** Home Assistant ako zariadenie s entitami, na ktoré môžete stavať automatizácie. |

Fungujú spolu a každú z nich môžete používať aj samostatne. Táto stránka je o tej druhej.

---

> **Nemáte Home Assistant?** Rovnaké upozornenia prídu do vášho telefónu bez aplikácie a bez Home Assistant:
> **[Push upozornenia](Push-Notifications-sk)**. Naraz len jeden kanál — zapnutie jedného vypne druhý.

## Čo získate

Zariadenie s približne **70 entitami**: batéria, stav a chyby, RTK fix, presnosť, satelity
a vek korekcií, WiFi alebo 4G so silou signálu, výška kosenia, rýchlosť nožov a jazdy, plocha
relácie, čas a priebeh, celoživotné súčty, inventár máp, firmvér a sériové čísla.

**RTK fix** je verdikt Toolkitu, nie surový príznak: príznak polohovania kosačky, zvýšený čerstvým vlastným údajom RTK prijímača, keď hlási Fixed alebo Float — tá istá hodnota, ktorú posudzuje strážca presnosti (v2.2.2). Surový príznak je ďalej k dispozícii ako **Position quality**.

Dve najužitočnejšie sú **Current zone** a **Current channel**. Kosačka nehlási ani jednu — Toolkit
ich odvodí z jej polohy oproti vašej mape. Tam, kde sa zóny prekrývajú, je Current zone tá zóna, ktorá sa práve kosí — zóna, ktorú bežiace kosenie vybralo a ešte nedokončilo — nie ktorýkoľvek polygón, v ktorom sa kosačka práve nachádza. Zapnutie **In dock channel** je čistý spúšťač pre garážovú
bránu, oveľa lepší než odhadovanie zo samotného stavu.

Zapnutie **ovládania** pridá entitu kosačky (štart, pauza, do stanice), Dock, Dock & cancel task, Cancel task, Clear error, Self-check a prepínač svetiel, aby vaše automatizácie a tlačidlá v upozorneniach mohli kosačku ovládať. Pri zapnutí sa zobrazí otázka, či má kosačka zostať pripojená ku cloudu, alebo len reagovať na príkazy *(v2.8.6)* — pozrite **Zostať neustále pripojený** v časti **[Nastavenia](Settings-Tab-sk)**. Diaľková jazda nie je entita Home Assistant: je to vlastná karta Ovládanie Toolkitu na paneli. **Obnovenie do továrenských nastavení nie je nikdy sprístupnené.**

> Od v1.50.2 už neexistuje samostatná entita kamery ani prepínač kamery — živá kamera žije v
> karte diaľkového ovládania na paneli (vlastná karta Ovládanie v Toolkite, vložená nižšie). Ak ste mali starú
> entitu kamery, aktualizácia ju za vás odstráni.

---

## Názvy entít

Entity kosačky sú pomenované podľa kosačky: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`,
`lawn_mower.johnny_5_mower` (medzery sa menia na podčiarkovníky). Nové entity dostanú tieto názvy samy. Entity, ktoré
ste už mali, si ponechajú staré názvy (napríklad `sensor.device_3ee0c0ecf1e4_battery`), kým ich nepremenujete v časti
**Nastavenia → Home Assistant → Názvy entít**:

| | |
|---|---|
| **Náhľad** | Ukáže starý a nový názov každej entity, automatizácie, skripty, scény a panely, ktoré by sa aktualizovali, a všetko, čo treba zmeniť ručne. Nič nemení. |
| **Premenovať teraz** | Uloží zálohu, premenuje entity (ich história sa presunie s nimi) a aktualizuje automatizácie, skripty, scény a panely, ktoré ich používajú. Položky uložené v súboroch YAML sa vypíšu aj s presnou zmenou, ktorú treba urobiť ručne. |
| **Stiahnuť** | Uloží tieto položky **ako sú teraz** alebo **s ID podľa názvu kosačky**, s nižšie pripojeným zoznamom všetkých starých a nových názvov na vyhľadanie a nahradenie. |
| **Obnoviť / Aktualizovať** | Vráti stiahnutý (alebo upravený) súbor späť do Home Assistant, po zálohovaní toho, čo nahrádza. |

Vypnutie možnosti **Zapnúť Home Assistant a automatizácie** najprv uloží rovnakú zálohu; jej zapnutie pomenuje
entity podľa kosačky a aktualizuje to, čo ich používa.

## Zapnutie

**Nastavenia → Home Assistant** má dva kontajnery, každý s vlastným prepínačom. **Upozornenia do telefónu** sú navrchu a
nepotrebujú nič iné. **Home Assistant a automatizácie** je pod nimi: jeden prepínač, **Zapnúť Home Assistant a automatizácie**.

Home Assistant komunikuje so zariadeniami ako toto cez MQTT, takže potrebuje broker: doplnok **Mosquitto broker**.

- **V doplnku Home Assistant:** ak Mosquitto ešte nie je nainštalovaný, nad prepínačom je tlačidlo **Nainštalovať Mosquitto**,
  ktoré otvorí stránku doplnku v novom okne; prepínač zostáva sivý, kým Mosquitto nebeží, a potom sám ožije
  bez obnovenia stránky. Po zapnutí si doplnok vezme prihlásenie k brokeru zo Supervisora Home Assistant a sám
  pridá integráciu MQTT, oblasť Lawn aj panel. Žiadna adresa, žiadne heslo, žiadny prístupový token.
  Ak sa Mosquitto neskôr zastaví, nastavenie vás vyzve, aby ste ho spustili (alebo nainštalovali) v Nastavenia → Doplnky →
  Mosquitto broker — Home Assistant nedovolí doplnku spúšťať iné doplnky *(v2.8.1)*.
- **Na Windows, Docker, Linux alebo macOS:** otvorte nad prepínačom **Adresa Home Assistant a prístupový token** a najprv ich
  zadajte (token získate vo svojom profile Home Assistant → Security → Long-lived access tokens). Prepínač
  potom všetko nastaví a keď má váš Home Assistant doplnky, cez tento token nainštaluje a spustí Mosquitto.

**Skôr než sa zapne**, Toolkit vyhľadá všetko, čo by mohlo kolidovať, a požiada vás o potvrdenie: integráciu Lymow-HA
(ona aj Toolkit zdieľajú jedno cloudové pripojenie Lymow a navzájom sa odpájajú), automatizácie, ktoré
už odkazujú na Lymow, integráciu MQTT nasmerovanú na iný broker — a predchádzajúcu inštaláciu Toolkitu, ktorej zariadenia
kosačiek, panely a oblasť Lawn sa použijú na mieste a ktorej staré prihlásenia k brokeru sa odstránia.

**Opravuje sa sám.** Pri každom spustení, len čo je kosačka živá, Toolkit skontroluje, či Home Assistant odpovedá, či
broker prijíma uložené prihlásenie a či sú entity kosačky prítomné, a ak niečo nesedí, sám znova spustí nastavenie.
Jediné, čo napraviť nedokáže, je token, ktorý Home Assistant odmietne: panel to oznámi a požiada o nový.
Nikdy nemusíte mazať údaje a začínať odznova.

## Panel, ktorý vytvorí

Jeden panel na kosačku, pomenovaný podľa kosačky: riadok s prehľadom s batériou, stavom a chybami a pod ním
vlastná **karta Ovládanie** Toolkitu — živá kamera a joystick — vložená z Toolkitu. Nič iné: diaľková
jazda sa nerobí cez entity Home Assistant a nie sú tam žiadne tlačidlá jazdy, žiadna karta „Kde je“ ani
karta „Ovládacie prvky“. Každá entita zostáva na stránke zariadenia kosačky a v Prehľade pre vaše automatizácie.

Na Windows, Docker, Linux a macOS je panel v bočnom paneli Home Assistant s ikonou robota. V doplnku
je položkou bočného panela samotný Toolkit, takže sa k panelu dostanete z Prehľadu alebo cez jeho adresu.

## Upozornenia do telefónu

**Nastavenia → Home Assistant → Upozornenia do telefónu** — vlastný kontajner s vlastným prepínačom (v1.60.2). **Nepotrebuje**
Publikovať do Home Assistant, broker ani žiadne nastavovanie: push správy idú cez samotný Home Assistant do
každého telefónu s aplikáciou Home Assistant Companion. V doplnku netreba nastavovať vôbec nič; na Windows,
Docker alebo Linux používa adresu Home Assistant a prístupový token z kontajnera Entity a panel nižšie.

Správy sú zámerne krátke — telefón zobrazí názov kosačky ako nadpis a text hovorí, čo práve robí:

| Kosenie | Dokovanie a nabíjanie | Problémy | Akcie Toolkitu |
|---|---|---|---|
| Úloha spustená (s názvom plánu) | Dokuje (41 %) | Chyba: Motor nožov sa zasekol | Plán Pracovné dni zlyhal: … |
| Pokračovanie úlohy: Zadná záhrada | Dokuje kvôli dobitiu (18 %) | NÚDZOVÉ ZASTAVENIE | Toolkit aktualizovaný na 1.60.2 |
| Zadná záhrada hotovo | V dokovacej stanici, nabíja sa (41 %) | Chyba vymazaná | Aktualizácia Toolkitu zlyhala |
| Úloha dokončená: 3 zóny, 412 m², 58 min (41 %) | Plne nabitá | Zaseknutá v zóne Zadná záhrada | Potrebuje vás: automatické pokračovanie to vzdalo |
| Pozastavené v zóne Zadná záhrada / Pozastavená: slabé RTK | Zastavená na záhrade | Zdvihnutá | PAUZA NEPOTVRDENÁ, stále Kosí |
| | Dážď, dokuje | Offline / Znovu online | Ochrana Presnosť RTK zlyhala |
| | | Zámok geofence | Dokuje, batéria 15 % |
| | | Porucha nabíjania | Bezpečnostné zastavenie: … |
| | | Správa kosačky č. 14 | Prechod 1 z 2 hotový / Viacnásobné kosenie zastavené: … |
| | | | Znova sa prihláste do Lymow |

Príčina a následok sú jedna push správa: keď Toolkit pozastaví kosačku kvôli presnosti RTK alebo stratenému spojeniu so základňou, riadok
Pozastavené nesie dôvod a vlastné Pozastavené kosačky o chvíľu neskôr sa už neopakuje; pokračovanie, ktoré vyvolal Toolkit,
je súčasťou riadka Pokračovanie úlohy („Pokračovanie úlohy: Zadná záhrada, RTK je späť“). **Pokračovanie úlohy** uvádza prvú zónu úlohy, ktorú
kosačka ešte nedokončila — kam smeruje, aj keď vyráža zo stanice. Prestávka na dobitie uprostred úlohy sú dve
push správy, „Dokuje kvôli dobitiu“ a „Pokračovanie úlohy“; V dokovacej stanici a Plne nabitá sa pri nej neopakujú. Keď je každá zóna
úlohy hotová, cesta späť je „Úloha dokončená“ so súhrnmi. „Chyba“ čaká desať sekúnd na názov poruchy.

**Každé upozornenie má vlastný prepínač.** **Vybrať upozornenia…** otvorí úplný zoznam 31 správ — jeden riadok
pre každú správu, každý s prepínačom zapnuté/vypnuté, s presným textom, ktorý sa zobrazí v telefóne, a s tlačidlom **Test**, ktoré tú jednu
správu hneď odošle do vašich telefónov. Pre každú skupinu Všetko zapnúť / Všetko vypnúť, ďalej Predvolené a vyhľadávacie pole; počet vedľa tlačidla ukazuje,
koľko ich je zapnutých. Je to jeden zoznam pre celý účet, uložený v Toolkite, takže každý prehliadač vidí to isté. Správa
sa odošle len vtedy, keď sú zapnuté Push upozornenia, je zapnutá jej skupina a je zapnutý aj jej vlastný prepínač; entita udalosti sa aj tak spúšťa
pri každej udalosti. Správy a ich tlačidlá prichádzajú v jazyku nastavenom v Nastaveniach. Tlačidlá **Pozastaviť, Pokračovať, Do stanice, Zrušiť
úlohu a Vymazať chybu** sú priamo v upozornení a používajú rovnakú cestu príkazov ako tlačidlá na paneli, takže
vyžadujú **Povoliť Home Assistantu ovládať kosačku**. Každá udalosť tiež spustí pre každú kosačku **entitu udalosti** Home Assistantu
pre vaše vlastné automatizácie a hlásenia z reproduktorov.

Upozornenia nezávisia od protokolu udalostí: odosielajú sa, aj keď je „Zaznamenávať udalosti“ vypnuté.

---

## Vypnutie

Vypnite **Zapnúť Home Assistant a automatizácie**. Publikovanie sa zastaví a zoznam vám dá vybrať, čo odstrániť:
zariadenia kosačiek a ich entity a panely a oblasť Lawn (obe predvolene zaškrtnuté). Integrácia MQTT, jej prihlásenie
a Mosquitto broker sa ponúknu iba vtedy, keď nič iné v Home Assistant MQTT nepoužíva, a predvolene sú nezaškrtnuté —
cudzí Zigbee most alebo senzory nikdy neodídu spolu s Toolkitom. V doplnku sa samotný Mosquitto odstraňuje
v Nastavenia → Doplnky: Home Assistant nedovolí doplnku odstraňovať iné doplnky, takže to zoznam uvádza
*(v2.8.1)*. Vaše nastavenia a token zostávajú, takže opätovné zapnutie je jedno kliknutie. Vypnuté zostáva
vypnuté, aj v doplnku.

## Problémy?

**„Home Assistant already has an MQTT integration…"** — Home Assistant povoľuje iba jednu integráciu
MQTT a žiadna z entít vašej kosačky neprišla cez tú, ktorú má, takže smeruje na
iný broker. Odstráňte ju v **Settings → Devices & Services → MQTT** a stlačte Nastaviť znova.
Ak ste práve zapli tok, najprv počkajte pár sekúnd a skúste znova.

**V Home Assistant sa nič neobjaví** — skontrolujte, či je **Publikovať do Home Assistant** zapnuté a či panel
hovorí, že je pripojený. Zvyčajnými vinníkmi sú adresa brokera, používateľské meno a heslo.

**Tlačidlá a prepínače chýbajú** — **Povoliť Home Assistantu ovládať kosačku** je vypnuté.
Pri vypnutí sa vôbec nepublikujú, takže v Home Assistant niet čo nájsť.

**„Home Assistant rejected the token"** — tokeny sa dajú zrušiť a niektoré obnovy neprežijú.
Vytvorte nový a vložte ho znova.

**„Not connected. Check the address, port, username and password."** — zvyčajne bolo prihlásenie brokera
v Home Assistant vymazané. Stlačte **Nastaviť Home Assistant** znova: všimne si, že prihlásenie už
nefunguje, vytvorí nové a znova sa pripojí. Vlastného brokera sa to nikdy nedotkne.

Viac v **[Riešení problémov](Troubleshooting-sk)**.
