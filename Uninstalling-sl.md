🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt) · [🇨🇳 简体中文](Uninstalling-zh) · [🇵🇱 Polski](Uninstalling-pl) · [🇭🇷 Hrvatski](Uninstalling-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Uninstalling-nb) · [🇲🇾 Bahasa Melayu](Uninstalling-ms) · [🇮🇳 தமிழ்](Uninstalling-ta)

# Odstranjevanje

Vsaka platforma loči **odstranitev programa** od **brisanja vaših podatkov** (prijava, varnostne kopije
zemljevidov, nastavitve, zgodovina). Odstranitev programa vaše podatke namenoma pusti pri miru, zato
ponovna namestitev nadaljuje tam, kjer ste ostali. Brisanje podatkov je premišljen, ločen korak — in
je **nepovratno**.

> **Odstranitev Toolkita se vaše kosilnice ne dotakne.** Vaši zemljevidi, območja in lastne
> nastavitve kosilnice so shranjeni na kosilnici in v vašem računu Lymow. Urniki, ki ste jih ustvarili *v Toolkitu*,
> se prenehajo sprožati, ker tečejo na vašem računalniku — vsak urnik, ki ste ga naredili v uradni
> aplikaciji Lymow, pa ostane nespremenjen.

## Windows

1. Nastavitve → **Aplikacije** → **Lymow Toolkit** → **Odstrani**.

To ustavi in odstrani storitev `LymowToolkit`, programske datoteke, bližnjice in
pravilo požarnega zidu.

2. Če želite izbrisati tudi svoje podatke — **nepovratno**:

```
C:\ProgramData\Lymow
```

Izbrišite to mapo. Program za odstranitev jo namenoma ohrani.

## macOS

Od **v1.44.0** macOS namesti storitev v ozadju in aplikacijo na namizju, zato odstranitev potrebuje
`sudo` — zagnati pa jo je treba iz **dejanske namestitvene mape**, ki je `/usr/local/lymow-toolkit`, če
se je namestitveni program med namestitvijo sam premaknil tja.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Nato izbrišite še samo namestitveno mapo.

Če preskočite `uninstall.sh`, storitev v ozadju ostane: nastavljena je tako, da se sama znova zažene, zato
bi se ob vsakem zagonu sistema še naprej zaganjala iz mape, ki ste jo izbrisali.

V **starejših različicah** (pred v1.44.0) storitve ni bilo — `bash uninstall.sh` brez `sudo`
je zadostoval, nato pa ste preprosto izbrisali mapo `lymow-mac`.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Nato odstranite mapo `lymow-ubuntu`, če želite, da povsem izgine.

## Docker

Ustavite in odstranite vsebnik ter slike, ki jih je zgradil:

```bash
docker compose down --rmi all
```

Vaša mapa **`./data`** pri tem ostane nedotaknjena. Če želite izbrisati tudi shranjeno prijavo, zemljevide in
nastavitve — **nepovratno**, `docker compose down` pa tega namenoma *ne* naredi namesto vas:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

Za povsem čisto izhodišče počistite še predpomnjene sloje gradnje:

```bash
docker builder prune
```

## Home Assistant

Na strani aplikacije Lymow Toolkit kliknite **Odstrani**. S tem se aplikacija in njeni podatki odstranijo skupaj.

Če želite prenehati spremljati tudi repozitorij: **Nastavitve → Aplikacije → Namesti aplikacijo → ⋮ → Repozitoriji** →
odstranite `https://github.com/AppGuy77/lymow-toolkit-downloads`.

*(Home Assistant 2026.2 je **Dodatke** preimenoval v **Aplikacije**. V starejši različici je ta meni
**Nastavitve → Dodatki → Trgovina z dodatki → ⋮ → Repozitoriji**.)*

## Najprej varnostna kopija

Če obstaja kakršnakoli možnost, da se vrnete, je vredno shraniti vaše **varnostne kopije zemljevidov**. V
**[Nastavitve](Settings-Tab-sl)** → Zemljevidi z gumbom **Varnostno kopiraj povezano kosilnico** shranite obnovitveno točko v oblaku
za vsak zemljevid, preden karkoli izbrišete — ostanejo v vašem računu in jih je mogoče pozneje obnoviti,
tudi v novo namestitev. Glejte **[Zemljevidi, območja in varnostne kopije](Maps-Zones-and-Backups-sl)**.
