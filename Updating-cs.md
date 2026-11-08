🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · [🇨🇳 简体中文](Updating-zh) · [🇵🇱 Polski](Updating-pl) · [🇭🇷 Hrvatski](Updating-hr) · [🇸🇮 Slovenščina](Updating-sl) · [🇳🇴 Norsk bokmål](Updating-nb) · [🇲🇾 Bahasa Melayu](Updating-ms) · [🇮🇳 தமிழ்](Updating-ta)

# Aktualizace

Od verze **v1.44.0** vám Toolkit oznámí, že vyšla nová verze, a na Windows, macOS a
Linuxu ji umí za vás nainstalovat. Docker a Home Assistant oznámení zobrazí a aktualizují se
tak, jako vždy.

**Vaše data zůstávají vždy zachována.** Přihlášení, zálohy map, nastavení, historie, teplotní mapy i
vybarvení posekané plochy přežijí každou aktualizaci na každé platformě. Nikdy se nemusíte znovu přihlašovat ani
znovu vytvářet plány.

Co se v jednotlivých verzích změnilo, najdete v **[Historii vydání](Release-History)**.

## Přechod z bety v2

v2.7.0 je poslední sestavení na beta kanálu, který se uzavírá dva týdny po jeho vydání. Instalace na Windows, Linuxu
nebo macOS, která převzala aktualizaci v2.7.0, od té chvíle sleduje oficiální vydání sama — není co dělat. Doplněk
Home Assistant a Docker se samy přepnout nemohou: pod záhlavím zůstává řádek „Přejít na oficiální repozitář“,
dokud instalace neběží z oficiálního repozitáře nebo image. Oba kroky najdete v [Beta](Beta-cs).
Vaše data zůstávají v každém případě zachována.

## Oznámení o aktualizaci

Když je k dispozici nová verze, v záhlaví za **☕ Přispět** se objeví blikající **⚠️**.
Kliknutím zobrazíte, co se změnilo, a poté **Aktualizovat nyní** (Windows, macOS, Linux).

Zobrazí se, i když je sekačka offline nebo není připojena žádná sekačka *(v2.8.4)*: Toolkit kontroluje aktualizace při otevření stránky,
při opětovném připojení a když se na stránku vrátíte (nejvýše jednou za hodinu), a to navíc k plánu, který si zvolíte na kartě
Aktualizace. Samotné zobrazení nic nenainstaluje — rozhodujete vy, nebo automatické aktualizace, pokud jste je zapnuli.

Uvidíte, jak se zastaví, nainstaluje a vrátí — stránka se po dokončení sama znovu načte. Trvá to
zhruba minutu.

**Nikdy neaktualizuje, když sekačka pracuje.** Pokud **kterákoli** sekačka na účtu seká, je pozastavená,
dokuje nebo se vrací, aktualizace počká, dokud nejsou všechny ve stanici nebo nečinné — od v2.8.1 platí pro každou sekačku,
nejen pro tu na obrazovce. Automatická aktualizace, která by proběhla během sekání, se odloží, nikoli
přeskočí. Na Linuxu a macOS aktualizace nainstaluje balíčky nové verze dřív, než vymění jakýkoli soubor
(v2.8.1); pokud to selže, zastaví se s uvedením důvodu a stará verze běží dál.

## Karta Aktualizace

Od verze **v2.7.1** je Aktualizace **samostatná karta**, vedle Přehledu, Ovládání a Nastavení, místo sekce uvnitř Nastavení — takže se snadno najde. Vše níže je na této kartě.

| Nastavení | Co dělá |
|---|---|
| **Zkontrolovat aktualizace** (rozbalovací seznam) | Jak často hledat: každé 4 nebo 12 hodin, denně, týdně, měsíčně — nebo nikdy |
| **Zkontrolovat aktualizace** (tlačítko) | Podívá se hned teď, místo čekání na příští naplánovanou kontrolu |
| **Instalovat aktualizace automaticky** | Instaluje v čase, který si zvolíte. **Verze v2.8.1 tuto volbu jednou zapne u každé instalace**, s upozorněním — když ji zde vypnete, zůstane vypnutá |
| **Instalovat v** | Denní doba pro automatické instalace — zvolte takovou, kdy je sekačka obvykle ve stanici |
| **Verze pro návrat** | Návrat na dřívější verzi |

**„Instalovat v“ používá vaše [časové pásmo Toolkitu](Settings-Tab-cs), ne hodiny stroje, na kterém
běží.** Před verzí v1.45.0 používal hodiny hostitele, takže „3:00“ na NAS nebo serveru nastaveném na UTC znamenalo
něco úplně jiného. Nejprve nastavte pásmo.

Nabízejí se jen skutečná vydání. Testovací sestavení (verze `-inc`) se nikdy nenabízejí.

## Návrat na starší verzi

**Aktualizace → Verze pro návrat** nainstaluje dřívější verzi.

**Vrátit se lze pouze na v1.44.0 a novější.** Dřívější vydání v sobě nemají aktualizační mechanismus, takže
návrat na ně by vás připravil o možnost znovu aktualizovat jinak než ručním stažením.
Výběr je nenabídne.

Seznam je prázdný, dokud nemáte verzi, na kterou se vrátit — na čerstvé instalaci je to normální a
stránka to říká, místo aby možnost skrývala.

Návrat zpět je riskantnější než postup vpřed: novější verze umí číst starší nastavení, ale
starší verze nikdy neviděla nic novějšího. Vracejte se jen tehdy, když vám nová verze skutečně způsobila
problém.

## Windows

Použijte **Aktualizovat nyní**, nebo stáhněte novější **`.msi`** a spusťte ho. Instaluje se přímo přes
stávající verzi — jakákoli verze přes jakoukoli jinou — a po sobě uklidí. Služba se sama restartuje
a ikona v oznamovací oblasti se vrátí.

Přecházíte ze staré instalace **`.exe`**? Použijte **Aktualizovat nyní** nebo spusťte `.msi` — převezme stejnou službu i
instalační složku a odstraní starou položku `.exe` z Přidat nebo odebrat programy. Nejprve nic odinstalovávat nemusíte.

**Místo na disku.** Až do v1.46.1 si každý stroj, který kdy aktualizoval, ponechával naposledy použitý instalátor —
zhruba **143 MB**, spolu s instalačním protokolem — a nikdy je nic neodstranilo. Od v1.46.2 se oboje
po dokončení aktualizace smaže a cokoli, co už na vašem stroji zůstalo, se uklidí při
příštím spuštění. Neúspěšná aktualizace si instalátor i protokol ponechá týden, aby se selhání dalo
diagnostikovat. Velikost zobrazená v **Přidat nebo odebrat programy** je teď také správná; dříve se hlásila
výrazně vyšší, než kolik je skutečně nainstalováno.

## macOS

Použijte **Aktualizovat nyní**. Chcete-li aktualizovat ručně, stáhněte novější vydání `lymow-mac` a spusťte:

```bash
sudo bash install.sh
```

Od v1.44.0 je vyžadováno `sudo` — proč, vysvětluje **[Instalace na macOS](Install-macOS-cs)**.

## Linux / Ubuntu / Raspberry Pi

Použijte **Aktualizovat nyní**, nebo stáhněte novější vydání `lymow-ubuntu`, rozbalte ho a znovu spusťte:

```bash
sudo bash install.sh
```

Je idempotentní — zachová přihlášení i zálohy, aktualizuje aplikaci a restartuje službu.

## Docker

Toolkit oznámení zobrazí, ale kontejner sám sebe nahradit nemůže — potřeboval by přístup
k soketu Dockeru, což je na hostiteli root. **Pro automatické aktualizace** nabízí karta Aktualizace
**Zapnout automatické aktualizace** s očíslovanými kroky a tlačítky Kopírovat *(v2.8.1)*: blok compose pro
udržovaný fork Watchtoweru (`nickfedor/watchtower`), který ve 3:00 ve vašem časovém pásmu aktualizuje jen kontejner
`lymow-toolkit`. Jinak ho aktualizujte běžným způsobem:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

`docker image prune -f` odstraní image starých verzí, které už nic nepoužívá — mnoho instalací Dockeru si jinak ponechává každou
starou verzi. Vlastní protokol kontejneru je soubory compose omezen na 3 × 10 MB *(v2.8.3)*.

### Aktualizace z verze starší než v1.44.0 — udělejte to jednou

Starší instalace **sestavují image na vašem vlastním stroji**, místo aby stáhly předpřipravený, takže
`docker compose pull` pro ně nic nedělá a každá aktualizace se sestavuje od začátku.

Nahraďte svůj `docker-compose.yml` tím ze stažení nového `lymow-docker`, nebo řádek
build změňte sami:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

Poté `docker compose pull && docker compose up -d`. Od té chvíle je aktualizace jen stažení.
Váš adresář `./data` — přihlášení, nastavení, zálohy map — zůstává nedotčen.

**Pro automatickou aktualizaci** spusťte vedle něj [Watchtower](https://hub.docker.com/r/nickfedor/watchtower) (udržovanou odnož, kterou používá karta Aktualizace):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

Vaší složky `./data` se nic z toho nedotkne.

## Home Assistant

Když vyjde nová verze, Home Assistant zobrazí na stránce doplňku tlačítko **Update**. Klikněte
na něj — to je celý postup.

**Pro automatickou aktualizaci** zapněte na téže stránce doplňku **Auto update**. **Watchdog**
vedle něj doplněk restartuje, kdyby se kdy zastavil — u hlídané sekačky se to vyplatí mít zapnuté.
**Verze v2.8.1 obojí jednou zapne** pro doplněk (Home Assistant to potvrdí) a karta Aktualizace v Toolkitu
zobrazuje oba přepínače.

Aktualizace doplňků patří Supervisoru, který už umí, jak je provést bezpečně, takže se o to Toolkit
sám nepokouší.

## Jak zjistím, jakou verzi mám?

Zobrazuje se v záhlaví dashboardu. Pokud někdy ukazuje **0.0.0**, něco se při instalaci pokazilo
— uveďte to v [hlášení chyby](Reporting-Bugs-and-Security-cs).

## Mám aktualizovat?

Obecně ano — většina vydání jsou opravy chyb, na které lidé narazili v praxi, a
[seznam změn](Release-History) je psaný srozumitelně, takže vidíte, zda se vás oprava
týká. Hlášení chyb a bezpečnostní opravy jsou podporovány jen pro nejnovější verzi.
