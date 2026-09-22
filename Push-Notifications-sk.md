🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt)

# Push upozornenia 🔔

Upozornenia na uzamknutej obrazovke vášho telefónu — **Úloha spustená**, **Predná záhrada hotovo**, **V dokovacej stanici, nabíja sa**,
**Chyba: …** — **bez inštalácie aplikácie a bez Home Assistant**. Idú cez vlastný prehliadač vášho
telefónu, čo je zadarmo. *(v2.7.0)*

Toolkit posiela každú správu push službe zabudovanej vo vašom telefóne (prevádzkuje ju Google pre Android,
Apple pre iPhone, Mozilla pre Firefox), zašifrovanú tak, aby ju dokázal prečítať iba váš telefón. Nie je pri tom žiadny
účet u nikoho ani žiadna naša služba tretej strany medzi tým.

## Zapnutie — z telefónu

Otvorte **Nastavenia → Prístup z telefónu a upozornenia** *na telefóne* a prejdite na **Push upozornenia**. Stránka skontroluje štyri veci a pri každej zobrazí ✅ alebo
❌ s tým, čo treba urobiť:

1. **Zabezpečená adresa (https).** Prehliadače povoľujú push iba na stránke https, takže otvorte Toolkit z jeho
   **vzdialeného odkazu** (adresa `mower-xxxx.lymowtk.cc` — pozri **[Vzdialený prístup a váš telefón](Remote-Access-and-Phone-sk)**),
   nie z domácej adresy `http://192.168…`. VPN na tom nič nemení: aj tak skončíte na http.
2. **Nainštalované na ploche.** Telefóny musia spúšťať Toolkit z jeho ikony.
   - **Android:** ťuknite na **Nainštalovať na tento telefón** — jedno ťuknutie, telefón sa spýta, či nainštalovať.
   - **iPhone:** Apple nemá tlačidlo na inštaláciu. Ťuknite na **Ukázať, ako pridať ikonu** pre tie dve ťuknutia
     (Zdieľať ⬆️ → **Pridať na plochu**) a potom otvorte Toolkit z novej ikony. Prepínač
     sa odomkne sám.
3. **Prehliadač, ktorý podporuje push.** iPhone potrebuje iOS 16.4 alebo novší.
4. **Nie vnútri Home Assistant.** Z doplnku otvorte radšej vzdialený odkaz.

Stránka zobrazuje iba to, čo sa hodí na zariadenie, na ktorom ste: telefón vidí vlastnú kartu na zapnutie a
zoznam telefónov; počítač vidí **QR kód na nastavenie telefónu**, adresu, prepínač pre počítače a —
iba kým sú prehliadače na počítači povolené — vlastnú kartu **Tento počítač**.

Keď sú všetky štyri ✅, ťuknite na **Zapnúť pre tento telefón**. Telefón sa raz spýta, či smie Toolkit
zobrazovať upozornenia; odpovedzte Povoliť. Tento telefón sa teraz objaví v zozname **Telefóny, ktoré dostávajú upozornenia** a
kanál sa zapne.

## Čo dostanete a kde si to vyberiete

**Rovnakých 31 krátkych správ** ako kanál Home Assistant, z toho istého zoznamu: **Ktoré
upozornenia → Vybrať…** otvorí každú správu s vlastným prepínačom zapnuté/vypnuté a tlačidlom **Test**. **Poslať
test** na stránke pošle jednu skúšobnú správu do každého telefónu v zozname a oznámi, čo ktorý odpovedal.

## Pravidlá

- **Naraz len jeden kanál.** Zapnutie tohto vypne **Upozornenia do telefónu cez Home Assistant**
  a ich zapnutie vypne toto. Stránka hovorí, ktorý je aktívny.
- **Každý telefón v zozname dostáva každú správu**, kým pri ňom nestlačíte **Odstrániť**. Zámerom sú dva či tri
  telefóny v domácnosti.
- **Telefón, ktorý vymaže údaje prehliadača alebo odstráni ikonu**, sa zo zoznamu vyradí sám, len čo sa
  k nemu prvýkrát nepodarí doručiť správu, a zoznam uvedie prečo. Zapnite ho znova z toho telefónu.
- **Povoliť prehliadače na počítači** umožní, aby ich dostával aj Chrome, Edge alebo Firefox na PC, bez inštalácie. Predvolene vypnuté; PC, ktoré už sú v zozname, sa preskakujú, kým je to vypnuté. Od **v2.7.1** sa prepínač prejaví hneď, ako ho zapnete — zapnite ho a potom stlačte **Zapnúť pre tento počítač** — a prehliadač, ktorý blokuje push (napríklad Brave), to povie spolu s tým, čo zmeniť, namiesto toho, aby potichu zlyhal.
- **Adresa pre telefóny.** Vzdialený odkaz, alebo **Vlastná adresa https**, ak pred Toolkitom prevádzkujete
  vlastné https (reverznú proxy so skutočným certifikátom). Obyčajná adresa http sa odmietne —
  telefón by ju odmietol tiež.

## Riešenie problémov

- **Tlačidlo zostáva sivé.** Prečítajte si riadok ❌ nad ním: pomenúva tú jednu vec, ktorú treba napraviť.
- **„Upozornenia sú pre túto stránku blokované“.** Raz ste odpovedali Nepovoliť. Povoľte ich v
  nastaveniach prehliadača telefónu pre adresu Toolkitu a potom sa vráťte.
- **Telefón prestal dostávať správy.** Pozrite sa na jeho riadok: správa, ktorú sa nepodarilo doručiť, tam ukazuje
  dôvod. Ak riadok zmizol, telefón zahodil svoj odber — zapnite ho znova z toho
  telefónu.
- **iPhone nič nezobrazuje.** Uistite sa, že ste Toolkit otvorili z ikony na ploche a že
  ikona bola pridaná zo vzdialeného odkazu https (ikona pridaná z domácej adresy http nemôže prijímať
  push).
