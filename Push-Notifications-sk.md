🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Push upozornenia 🔔

Upozornenia na uzamknutej obrazovke vášho telefónu — **Kosenie spustené**, **Zóna dokončená: Predná záhrada**, **Vracia sa do stanice nabiť — úloha čaká na dokončenie**,
**Chyba: …** — **bez inštalácie aplikácie a bez Home Assistant**. Idú cez vlastný prehliadač vášho
telefónu, čo je zadarmo. *(v2.7.0)*

Toolkit posiela každú správu push službe zabudovanej vo vašom telefóne (prevádzkuje ju Google pre Android,
Apple pre iPhone, Mozilla pre Firefox), zašifrovanú tak, aby ju dokázal prečítať iba váš telefón. Nie je pri tom žiadny
účet u nikoho ani žiadna naša služba tretej strany medzi tým.

## Zapnutie — z telefónu

Otvorte **Nastavenia → Prístup z telefónu a upozornenia** *na telefóne* a prejdite na **Push upozornenia**. Stránka skontroluje štyri veci a pri každej zobrazí ✅ alebo
❌ s tým, čo treba urobiť:

1. **Zabezpečená adresa (https).** Prehliadače povoľujú push iba na stránke https, takže otvorte Toolkit z jeho
   **vzdialeného odkazu** (adresa `mower-xxxx.lymowtk.cc` — pozrite **[Vzdialený prístup a váš telefón](Remote-Access-and-Phone-sk)**),
   nie z domácej adresy `http://192.168…`. VPN na tom nič nemení: aj tak skončíte na http.
2. **Otvorené z ikony na ploche.** Telefóny musia spúšťať Toolkit z jeho ikony.
   - **Android:** ťuknite na **Nainštalovať na tento telefón** — jedno ťuknutie, telefón sa spýta, či nainštalovať.
   - **iPhone:** Apple nemá tlačidlo na inštaláciu. Ťuknite na **Ukázať, ako pridať ikonu** pre tie dve ťuknutia
     (Zdieľať ⬆️ → **Pridať na plochu**) a potom otvorte Toolkit z novej ikony. Prepínač
     sa odomkne sám.
3. **Tento prehliadač podporuje push.** iPhone potrebuje iOS 16.4 alebo novší.
4. **Nie vnútri Home Assistant.** Z doplnku otvorte radšej vzdialený odkaz.

Stránka zobrazuje iba to, čo sa hodí na zariadenie, na ktorom ste: telefón vidí vlastnú kartu na zapnutie a
zoznam telefónov; počítač vidí **QR kód na nastavenie telefónu**, adresu a vlastnú kartu **Tento počítač**.

Keď sú všetky štyri ✅, ťuknite na **Zapnúť pre tento telefón**. Telefón sa raz spýta, či smie Toolkit
zobrazovať upozornenia; odpovedzte Povoliť. Tento telefón sa teraz objaví v zozname **Telefóny, ktoré dostávajú upozornenia** a
kanál sa zapne.

## Čo dostanete a kde si to vyberiete

**Rovnaké krátke správy** ako kanál Home Assistant, z toho istého zoznamu: **Ktoré upozornenia → Vybrať…**
otvorí každú správu s vlastným prepínačom zapnuté/vypnuté a tlačidlom **Test**. **Poslať test** na stránke
pošle jednu skúšobnú správu do každého telefónu v zozname a oznámi, čo ktorý odpovedal.

**Sada upozornení** *(v2.8.5)*: **Kosenie spustené** (so zónami, ktoré kosí), **Zóna dokončená** (s názvom zóny),
**jedna správa za každú cestu do stanice**, keď je známy jej výsledok — *Vracia sa do stanice nabiť — úloha čaká na dokončenie*
(prestávka na dobitie; „sama nebude pokračovať“, keď sa kosačka sama späť nevydá), *— úloha dokončená*, *— úloha zrušená*
alebo *— úloha ukončená na N %* — **Pokračovanie úlohy**, chyby a varovania, potrebný ručný zásah a **Plne nabitá**.
**Úloha dokončená** iba vtedy, keď je úloha naozaj dokončená (vlastný postup kosačky dosiahol koniec); inak **Úloha
ukončená na N % — nedokončená**. Vlastné správy Lymow o tých istých udalostiach sa neopakujú. **Pozastavené**,
**Zastavená na záhrade**, **Chyba vymazaná**, **Toolkit aktualizovaný** a **Viacnásobné kosenie** sa vo v2.8.5
raz vypli — ktorékoľvek z nich znova zapnete v **Ktoré upozornenia**.

## Vlastné správy Lymow *(v2.8.1)*

Správy, ktoré dostáva oficiálna aplikácia Lymow — **kosenie spustené**, **dážď**, **poruchy nabíjania** a ďalšie —
prichádzajú aj sem, cez ten kanál, ktorý je zapnutý, s názvom kosačky v nadpise a vlastnými slovami Lymow. Každá
udalosť je **jedno** upozornenie: keď Lymow o niečom pošle správu, vlastná správa Toolkitu o tej istej udalosti sa
už neposiela. Samostatný prepínač neexistuje — upozornenia sú buď zapnuté, alebo vypnuté.

Toolkit preto udržiava **Úroveň upozornení** vašej kosačky na hodnote **Všetko** (Nastavenia → Prístup z telefónu
a upozornenia → **Vlastné upozornenia Lymow**). Je to rovnaké nastavenie ako v oficiálnej aplikácii, takže obe vždy
ukazujú rovnakú hodnotu, a je tam uzamknuté, pretože Toolkit tieto správy používa aj na to, aby sa prebudil a konal
(pozrite **[Rozšírené údaje](Advanced-Data-Tab-sk)** → Komunikácia s cloudom). Čo príde do vášho telefónu, sa stále
vyberá v **Ktoré upozornenia**.

## Pravidlá

- **Naraz len jeden kanál.** Zapnutie tohto vypne **Upozornenia do telefónu cez Home Assistant**
  a ich zapnutie vypne toto. Stránka hovorí, ktorý je aktívny.
- **Každý telefón v zozname dostáva každú správu**, kým pri ňom nestlačíte **Odstrániť**. Zámerom sú dva či tri
  telefóny v domácnosti.
- **Telefón, ktorý vymaže údaje prehliadača alebo odstráni ikonu**, sa zo zoznamu vyradí sám, len čo sa
  k nemu prvýkrát nepodarí doručiť správu, a zoznam uvedie prečo. Zapnite ho znova z toho telefónu.
- **Aj počítače.** Chrome, Edge alebo Firefox na PC ich môžu dostávať bez inštalácie: na tom počítači
  stlačte **Zapnúť pre tento počítač**. Od **v2.8.1** už neexistuje samostatný prepínač pre prehliadače
  na počítači. Prehliadač, ktorý blokuje push (napríklad Brave), to povie spolu s tým, čo treba zmeniť, namiesto
  toho, aby potichu zlyhal.
- **Adresa pre telefóny.** Vzdialený odkaz, alebo **Vlastná adresa https**, ak pred Toolkitom prevádzkujete
  vlastné https (reverznú proxy so skutočným certifikátom). Obyčajná adresa http sa odmietne —
  telefón by ju odmietol tiež.

## Riešenie problémov

- **Tlačidlo zostáva sivé.** Prečítajte si riadok ❌ nad ním: pomenúva tú jednu vec, ktorú treba napraviť.
- **„Upozornenia sú pre túto stránku blokované v nastaveniach prehliadača — povoľte ich a skúste to znova“.** Raz ste odpovedali Nepovoliť. Povoľte ich v
  nastaveniach prehliadača telefónu pre adresu Toolkitu a potom sa vráťte.
- **Telefón prestal dostávať správy.** Pozrite sa na jeho riadok: správa, ktorú sa nepodarilo doručiť, tam ukazuje
  dôvod. Ak služba push odmietla odber telefónu (Apple hlási
  *VapidPkHashMismatch*), telefón ho sám obnoví, keď nabudúce otvoríte Toolkit z jeho
  ikony *(v2.8.1)*. Ak riadok zmizol, telefón zahodil svoj odber — zapnite ho znova z toho
  telefónu.
- **iPhone nič nezobrazuje.** Uistite sa, že ste Toolkit otvorili z ikony na ploche a že
  ikona bola pridaná zo vzdialeného odkazu https (ikona pridaná z domácej adresy http nemôže prijímať
  push).
