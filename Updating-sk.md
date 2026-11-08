🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · [🇨🇳 简体中文](Updating-zh) · [🇵🇱 Polski](Updating-pl) · [🇭🇷 Hrvatski](Updating-hr) · [🇸🇮 Slovenščina](Updating-sl) · [🇳🇴 Norsk bokmål](Updating-nb) · [🇲🇾 Bahasa Melayu](Updating-ms) · [🇮🇳 தமிழ்](Updating-ta)

# Aktualizácia

Od verzie **v1.44.0** vám Toolkit oznámi, keď vyjde nová verzia, a na Windows, macOS a Linuxe
ju dokáže nainštalovať za vás. Docker a Home Assistant zobrazia upozornenie a aktualizujú sa tak,
ako vždy.

**Vaše údaje sa vždy zachovajú.** Prihlásenie, zálohy máp, nastavenia, história, teplotné mapy aj
vyfarbenie pokosenej plochy prežijú každú aktualizáciu na každej platforme. Nikdy sa nemusíte znova
prihlasovať ani nanovo vytvárať plány.

Čo sa zmenilo v jednotlivých verziách, nájdete v **[Histórii vydaní](Release-History)**.

## Prechod z bety v2

v2.7.0 je posledné zostavenie na beta kanáli, ktorý sa uzavrie dva týždne po jeho vydaní. Inštalácia na Windows, Linux
alebo macOS, ktorá prijala aktualizáciu v2.7.0, odvtedy sama sleduje oficiálne vydania — netreba nič robiť. Doplnok Home
Assistant a Docker sa samy prepnúť nemôžu: riadok „Prejsť na oficiálny repozitár“ pod hlavičkou zostáva, kým
inštalácia nebeží z oficiálneho repozitára alebo image. Oba kroky nájdete na stránke [Beta](Beta-sk).
Vaše dáta zostávajú v každom prípade zachované.

## Upozornenie na aktualizáciu

Keď je k dispozícii nová verzia, v hlavičke sa za **☕ Prispieť** objaví blikajúce **⚠️**. Kliknutím
zobrazíte, čo sa zmenilo, a potom **Aktualizovať teraz** (Windows, macOS, Linux).

Upozornenie sa zobrazí, aj keď je kosačka offline alebo nie je pripojená žiadna kosačka *(v2.8.4)*: Toolkit aktualizácie
zisťuje pri otvorení stránky, pri opätovnom pripojení a vždy, keď sa na stránku vrátite (najviac raz za hodinu), a to popri
pláne, ktorý si zvolíte na karte Aktualizácie. Samotné upozornenie nič nenainštaluje — rozhodnete vy, prípadne automatické
aktualizácie, ak ste ich zapli.

Uvidíte, ako sa zastaví, nainštaluje a vráti späť — po dokončení sa stránka sama znova načíta.
Trvá to približne minútu.

**Nikdy neaktualizuje, kým kosačka pracuje.** Ak **ktorákoľvek** kosačka na účte kosí, je pozastavená,
dokuje alebo sa vracia, aktualizácia počká, kým nebudú všetky v stanici alebo nečinné — od v2.8.1 platí pre každú kosačku,
nie iba pre tú na obrazovke. Automatická aktualizácia, ktorá by prebehla počas kosenia, sa odloží, nie
vynechá. Na Linuxe a macOS aktualizácia nainštaluje balíky novej verzie skôr, než vymení akýkoľvek súbor
(v2.8.1); ak to zlyhá, zastaví sa s uvedením dôvodu a stará verzia beží ďalej.

## Karta Aktualizácie

Od **v2.7.1** sú Aktualizácie **samostatnou kartou** vedľa kariet Prehľad, Ovládanie a Nastavenia, a nie sekciou vnútri Nastavení — takže sa ľahko nájdu. Všetko nižšie je na tejto karte.

| Nastavenie | Čo robí |
|---|---|
| **Skontrolovať aktualizácie** (rozbaľovací zoznam) | Ako často kontrolovať: každé 4 alebo 12 hodín, denne, týždenne, mesačne — alebo nikdy |
| **Skontrolovať aktualizácie** (tlačidlo) | Skontroluje hneď teraz, namiesto čakania na ďalšiu plánovanú kontrolu |
| **Inštalovať aktualizácie automaticky** | Inštaluje v čase, ktorý si zvolíte. **v2.8.1 túto možnosť raz zapne v každej inštalácii**, s oznámením — ak ju tu vypnete, zostane vypnutá |
| **Inštalovať o** | Denný čas automatických inštalácií — zvoľte taký, keď je kosačka bežne v stanici |
| **Verzia na vrátenie** | Návrat na staršiu verziu |

**„Inštalovať o“ používa vaše [časové pásmo Toolkitu](Settings-Tab-sk), nie hodiny počítača, na ktorom
beží.** Pred verziou v1.45.0 používalo hodiny hostiteľa, takže „3:00“ na NAS alebo serveri
nastavenom na UTC znamenalo niečo úplne iné. Najprv nastavte časové pásmo.

Ponúkajú sa iba skutočné vydania. Testovacie zostavenia (verzie `-inc`) sa nikdy neponúkajú.

## Návrat na staršiu verziu

**Aktualizácie → Verzia na vrátenie** nainštaluje staršiu verziu.

**Vrátiť sa dá iba na v1.44.0 a novšie.** Staršie vydania v sebe nemajú aktualizátor, takže návrat
na ne by vás pripravil o možnosť znova aktualizovať inak než ručným stiahnutím. Výber ich
neponúkne.

Zoznam je prázdny, kým nemáte verziu, na ktorú sa dá vrátiť — na čerstvej inštalácii je to
normálne a stránka to uvedie, namiesto toho, aby možnosť skrývala.

Návrat späť je riskantnejší než postup vpred: novšia verzia dokáže čítať staršie nastavenia, ale
staršia verzia nikdy nevidela nič novšie. Vracajte sa iba vtedy, ak vám nová verzia skutočne
spôsobila problém.

## Windows

Použite **Aktualizovať teraz** alebo stiahnite novší **`.msi`** a spustite ho. Nainštaluje sa priamo
cez existujúcu verziu — akákoľvek verzia cez akúkoľvek inú — a po sebe upratá. Služba sa reštartuje
sama a ikona v oblasti oznámení sa vráti.

Prechádzate zo starej inštalácie **`.exe`**? Použite **Aktualizovať teraz** alebo spustite `.msi` — prevezme rovnakú službu aj
inštalačný priečinok a odstráni starú položku `.exe` z Pridať alebo odstrániť programy. Najprv nič odinštalovať netreba.

**Miesto na disku.** Až do verzie v1.46.1 si každý počítač, ktorý sa niekedy aktualizoval, ponechal
posledný použitý inštalátor — približne **143 MB**, spolu s inštalačným denníkom — a nič ho nikdy
neodstránilo. Od verzie v1.46.2 sa oboje po dokončení aktualizácie vymaže a čokoľvek, čo už na vašom
počítači zostalo, sa uprace pri ďalšom spustení. Neúspešná aktualizácia si inštalátor a denník ponechá
týždeň, aby sa zlyhanie dalo ešte diagnostikovať. Veľkosť zobrazená v **Pridať alebo odstrániť programy**
je teraz tiež správna; predtým sa hlásila výrazne vyššia, než koľko je skutočne nainštalované.

## macOS

Použite **Aktualizovať teraz**. Ak chcete radšej aktualizovať ručne, stiahnite novšie vydanie `lymow-mac` a spustite:

```bash
sudo bash install.sh
```

Od verzie v1.44.0 je potrebné `sudo` — prečo, nájdete v **[Inštalácii na macOS](Install-macOS-sk)**.

## Linux / Ubuntu / Raspberry Pi

Použite **Aktualizovať teraz** alebo stiahnite novšie vydanie `lymow-ubuntu`, rozbaľte ho a znova spustite:

```bash
sudo bash install.sh
```

Je idempotentný — použije vaše prihlásenie a zálohy, aktualizuje aplikáciu a reštartuje službu.

## Docker

Toolkit zobrazí oznámenie, ale kontajner sa nedokáže nahradiť sám — potreboval by na to prístup k
soketu Dockeru, čo znamená práva root na hostiteľovi. **Na automatické aktualizácie** má karta Aktualizácie
**Zapnúť automatické aktualizácie** s očíslovanými krokmi a tlačidlami Kopírovať *(v2.8.1)*: blok compose pre
udržiavaný fork Watchtower (`nickfedor/watchtower`), ktorý aktualizuje iba kontajner `lymow-toolkit`, a to o 3:00
vo vašom časovom pásme. Inak ho aktualizujte obvyklým spôsobom:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

`docker image prune -f` odstráni obrazy starých verzií, ktoré už nič nepoužíva — mnohé inštalácie Dockeru si inak ponechávajú každú
starú verziu. Vlastný protokol kontajnera obmedzujú súbory compose na 3 × 10 MB *(v2.8.3)*.

### Aktualizácia z verzie staršej než v1.44.0 — urobte to raz

Staršie inštalácie **zostavujú obraz na vašom vlastnom počítači** namiesto stiahnutia hotového, takže
`docker compose pull` pre ne nič neurobí a každá aktualizácia sa zostavuje od začiatku.

Nahraďte svoj `docker-compose.yml` tým z nového balíka `lymow-docker`, alebo si riadok build
zmeňte sami:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

Potom `docker compose pull && docker compose up -d`. Odvtedy sú aktualizácie len stiahnutím.
Váš priečinok `./data` — prihlásenie, nastavenia, zálohy máp — zostane nedotknutý.

**Na automatické aktualizácie** spustite popri ňom [Watchtower](https://hub.docker.com/r/nickfedor/watchtower) (udržiavanú odnož, ktorú používa karta Aktualizácie):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

Ničím z toho sa váš priečinok `./data` nedotkne.

## Home Assistant

Keď vyjde nová verzia, Home Assistant zobrazí na stránke doplnku tlačidlo **Update**. Kliknite naň —
to je celý postup.

**Na automatické aktualizácie** zapnite na tej istej stránke doplnku **Automatická aktualizácia**. **Watchdog**
vedľa nej reštartuje doplnok, ak sa niekedy zastaví — pri sledovanej kosačke sa oplatí mať ho zapnutý.
**v2.8.1 oba prepínače raz zapne** pre doplnok (Home Assistant to potvrdí) a karta Aktualizácie v Toolkite
zobrazuje oba prepínače.

Aktualizácie doplnkov patria Supervisoru, ktorý už vie, ako ich bezpečne vykonať, takže Toolkit sa
o to sám nepokúša.

## Ako zistím, ktorú verziu mám?

Zobrazuje sa v hlavičke panela. Ak niekedy ukazuje **0.0.0**, s inštaláciou sa niečo pokazilo —
uveďte to v [hlásení chyby](Reporting-Bugs-and-Security-sk).

## Mám aktualizovať?

Vo všeobecnosti áno — väčšina vydaní sú opravy chýb, na ktoré ľudia narazili v praxi, a
[zoznam zmien](Release-History) je napísaný zrozumiteľne, takže vidíte, či sa vás oprava týka.
Hlásenia chýb a bezpečnostné opravy sú podporované iba pre najnovšiu verziu.
