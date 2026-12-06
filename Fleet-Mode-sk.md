🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt) · [🇨🇳 简体中文](Fleet-Mode-zh) · [🇵🇱 Polski](Fleet-Mode-pl) · [🇭🇷 Hrvatski](Fleet-Mode-hr) · [🇸🇮 Slovenščina](Fleet-Mode-sl) · [🇳🇴 Norsk bokmål](Fleet-Mode-nb) · [🇲🇾 Bahasa Melayu](Fleet-Mode-ms) · [🇮🇳 தமிழ்](Fleet-Mode-ta)

# Režim flotily

Režim flotily prevádzkuje **dve a viac kosačiek ako jednu**. Je dôvodom, prečo v2 existuje. Všetko tu vyžaduje prepínač 🚜 v hlavičke, ktorý sa zobrazí, len keď má váš účet Lymow viac ako jednu kosačku.

## Prepínač

🚜 v hlavičke. **Zapnuté:** každá kosačka vo zvolenej lokalite je na jednej mape a ovládanie kosenia pôsobí na flotilu. **Vypnuté:** Toolkit pre jednu kosačku presne ako predtým, s výberom kosačky v hlavičke. Voľba sa pamätá na serveri, takže prežije reštarty, iné prehliadače aj aktualizácie.

## Lokality

**Nastavenia → Lokality.** Vytvorte pomenované miesta ("Doma", "Chata") a priraďte každú kosačku k jednému. Výber kosačky v hlavičke sa v režime flotily stane **výberom lokality**: mapa, kamery, výbery flotily aj každý výber kosačky zobrazujú len kosačky tejto lokality. "Všetky lokality" zobrazí každú kosačku. Nepriradená kosačka sa ukáže len pod "Všetky lokality".

**Nastavenia → Časové pásmo → Časové pásma lokalít:** každá lokalita môže mať vlastné pásmo. Naplánované kosenia, nočné svetlo a plány oficiálnej aplikácie kosačiek v tejto lokalite sa ním riadia. Ponechajte lokalitu na "Časové pásmo Toolkitu", ak chcete použiť pásmo vyššie; bez lokalít toto jedno pásmo platí pre každú kosačku.

## Mapa flotily

Zóny každej kosačky na jednej mape, obrys každej kosačky vo **vlastnej farbe**, plus jej živá poloha pri kosení alebo dok v pokoji. Mapa sa pri otvorení priblíži na lokalitu. Prekrytia, ktoré zapnete — pokosená plocha, čerstvosť, teplotná mapa presnosti, teplotná mapa spojenia — sa kreslia pre každú kosačku. Pokosená plocha a čerstvosť pochádzajú z vlastnej cloudovej histórie každej kosačky, takže každá inštalácia ukazuje rovnaký obraz.

**Farby kosačiek:** bodka vedľa názvu kosačky v prehľade je výber farby. Farba, ktorú už používa iná kosačka, je odmietnutá. Farba sa ukladá na serveri a používa sa na mape, v legende, v kalendári a v mriežke kamier.

**Stavová pilulka** nad mapou počíta flotilu: "1 Kosí · 1 Nabíja sa · 0 Pozastavené", plus Čaká, Dokuje, Porucha alebo Diaľkové ovládanie, keď je niektorá kosačka v tomto stave.

## Ovládanie kosenia v režime flotily

Plávajúca lišta zostáva. Mení sa to, kam príkaz smeruje:

- **Spustiť kosenie:** tlačidlo Spustiť kosenie je vždy v lište, aj keď je iná kosačka vonku alebo pozastavená, takže môžete kosačky posielať von jednu po druhej. Vyberte zóny na mape flotily — od ktorejkoľvek kosačky — a každá zóna sa pošle kosačke, ktorej patrí. Nič nevybrané = vyberiete, ktoré kosačky pokosia všetky svoje zóny. Tak či tak ponúkne výber len kosačky, ktoré môžu práve teraz začať — tá, ktorá už kosí, ide do stanice alebo má nedokončené kosenie na pokračovanie, sa neuvádza.
- **Kto kosí čo** *(v2.15.0)*: keď vybrané zóny ležia na mape viacerých kosačiek, Spustiť kosenie otvorí **Spustiť kosenie — kto
  kosí čo**: jeden riadok pre každú časť trávnika s kosačkou, ktorá ju pokosí (jej vlastná kosačka, ak je voľná; zaneprázdnenú kosačku
  nemožno vybrať) a **Potom**, voliteľný **druhý prejazd** inou kosačkou nad tou istou plochou — napríklad najprv Lymow One,
  potom Lymow One Plus. Druhý prejazd sa spustí v okamihu, keď prvá kosačka nahlási túto zónu ako dokončenú; čaká,
  kým je táto kosačka zaneprázdnená alebo má hodiny Nerušiť, a zruší sa — so záznamom v denníku udalostí —, ak prvé
  kosenie skončí pred dokončením zóny alebo po jednom dni.
- **Pozastaviť, Pokračovať, Dok, Zrušiť úlohu, Vymazať poruchu:** otvorí sa výber s **len tými kosačkami, na ktoré sa akcia práve vzťahuje** — kosiace pre Pozastaviť, pozastavené pre Pokračovať, s poruchou pre Vymazať poruchu. Ťuknutím vyberte, potvrďte. Pozastavená kosačka má vždy tlačidlo **Pokračovať**, na každej stránke, aj keď iná kosačka kosí.
- Nabíjajúcej sa kosačke s **nedokončeným kosením** sa ponúkne **Pokračovať**, nikdy Spustiť kosenie (Spustenie by zvyšok kosenia zahodilo). Dok je skrytý, kým kosačka dokuje, nabíja sa alebo je nabitá.
- **Viacnásobné kosenie** v režime flotily: vyberte zóny, nastavte prejazdy, Spustiť — každá kosačka vykoná vlastné viacnásobné kosenie so svojimi zónami.

Každý príkaz, ktorý flotila pošle, sa zapíše do denníka udalostí danej kosačky: „🧹 Vymazanie chyby odoslané — odoslal: Výber flotily“.

## Karty pre jednotlivé kosačky

V režime flotily získajú **Ovládanie**, **Rozšírené údaje** a **Nastavenia** hore výber **Kosačka** s kosačkami vo zvolenej lokalite. Vyberte kosačku a všetko na karte sa pre ňu znova načíta: Ovládanie znova pripojí socket a kameru, Rozšírené údaje znova načítajú každý denník a panel, Nastavenia znova načítajú svoje sekcie pre danú kosačku (Upozornenia a chyby, Dobitie a pokračovanie, Možnosti kosenia, Mapy). Zmena lokality v hlavičke znova naplní výbery a prepne každú kartu na kosačku z tejto lokality.

## Kalendár

Kalendár uvádza zóny každej kosačky. Vyberte zóny ktorejkoľvek kosačky — každá kosí svoje vlastné — alebo naplánujte „všetky zóny“ pre každú kosačku v lokalite. Plán sa ukladá pre každú kosačku (jedna kópia pre každú, zviazané dohromady), takže Zapnúť / vypnúť, ▶ Teraz, Preskočiť a Odstrániť pôsobia na kópiu každej kosačky. Výbery cez viac máp sa tiež zoskupujú podľa kosačiek.

## Kamery

- **Výber kamery:** kamera na mape má rozbaľovací zoznam kosačiek — namierte ju na ktorúkoľvek kosačku.
- **Mriežka kamier:** 📷 na mape v režime flotily otvorí kamery všetkých kosačiek naraz. Ťuknutím na obraz uvidíte len túto kameru na celej obrazovke (ostatné prenosy sa zastavia); ⊞ Mriežka vráti mriežku a znova ich spustí. Každá dlaždica má vlastné spojenie **Auto / WiFi / 4G** (jedno nastavenie pre každú kosačku, spoločné s kartou Ovládanie a kamerou Prehľadu, uložené na serveri), červené **✕** na odobratie prenosu, prepínač **Ponechať zapnuté** (táto kamera zostane naživo, keď je stránka na pozadí; ostatné sa zastavia a po návrate znova spustia), tlačidlo svetla, telemetrickú pilulku a vlastné tlačidlá úloh kosačky.
- **Mimo domova** (odkaz mimo domova, Nabu Casa) každá dlaždica hneď použije relé Toolkitu namiesto toho, aby
  skúšala priame spojenie, ktoré cez tunel neprejde (v2.1.8) — obrazy sa zobrazia v priebehu sekúnd, nie až po pol minúte.
- **Telefóny:** mriežka je na výšku v jednom stĺpci a na šírku v dvoch; zvyšok posúvajte. Celá obrazovka je **len na šírku**: ťuknite na ⛶ na výšku a obraz sa zobrazí bokom, kým telefón neotočíte; otočte späť na výšku a celá obrazovka skončí.
- Prenosy cez 4G využívajú vlastný dátový paušál kosačky. Na strane Toolkitu žiadny limit nie je — každá dlaždica rozhoduje sama.

## Ukladanie a odosielanie nastavení kosenia

V režime flotily **Uložiť** bez výberu zapíše do **všetkých zón každej kosačky na mape**; pri vybraných zónach
sa opýta **Vybrané zóny** alebo **VŠETKY zóny** a nastavenia každej zóny pôjdu kosačke, ktorá ju vlastní *(v2.10.3)*.
**Nastavenia → Odoslať iným kosačkám** jedným tlačidlom, **Odoslať do všetkých zón**, pošle nastavenia kosenia zobrazené v Prehľade
do všetkých zón kosačiek, ktoré vyberiete (na začiatku je vybraná každá kosačka). Zápis do každej kosačky sa načíta späť a
potvrdí v jej denníku udalostí. **Spustiť kosenie** bez výberu sa stále najprv opýta, ktoré kosačky, takže môžete kosiť všetky zóny
len jednej z nich.

## Varovania a chyby (pre každú kosačku)

**Automaticky pokračovať po zastavení** teraz funguje samostatne. Porucha kosačku zastaví, Toolkit počká vaše oneskorenie, vymaže poruchu a pošle Pokračovať, až **Pokusy**-krát. V zozname porúch **poruchu vypnete** (kosačka potom na vás čaká) alebo jej dáte vlastný počet pokusov. **Povoliť bezpečnostné automatické pozastavenie** určuje len to, či Toolkit kosačku sám zastaví, keď sa uprostred kosenia objaví porucha alebo odpor. Každá porucha sa zaznamená menom bez ohľadu na prepínače, spolu s tým, čo Toolkit urobil.
