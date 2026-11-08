🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · [🇨🇳 简体中文](Updating-zh) · [🇵🇱 Polski](Updating-pl) · [🇭🇷 Hrvatski](Updating-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Updating-nb) · [🇲🇾 Bahasa Melayu](Updating-ms) · [🇮🇳 தமிழ்](Updating-ta)

# Posodabljanje

Od **v1.44.0** vam Toolkit sporoči, ko izide nova različica, v sistemih Windows, macOS in
Linux pa jo lahko namesti namesto vas. Docker in Home Assistant prikažeta obvestilo in se posodabljata
kot doslej.

**Vaši podatki vedno ostanejo.** Prijava, varnostne kopije zemljevidov, nastavitve, zgodovina, toplotne karte in
obarvanje pokošene površine preživijo vsako posodobitev na vsaki platformi. Nikoli se vam ni treba znova prijaviti ali
ponovno sestaviti urnikov.

Kaj se je spremenilo v posamezni različici, si oglejte v **[Zgodovina izdaj](Release-History)**.

## Prehod iz v2 Beta

v2.7.0 je zadnja različica na kanalu beta, ki se zapre dva tedna po njeni izdaji. Namestitev v sistemu Windows, Linux ali macOS,
ki je prejela posodobitev v2.7.0, od takrat naprej sama sledi uradnim izdajam — ničesar vam ni treba narediti. Dodatek Home
Assistant in Docker ne moreta preklopiti sama: vrstica »Preselite se v uradni repozitorij« pod
glavo ostane, dokler namestitev ne teče iz uradnega repozitorija ali slike. Oba koraka sta opisana v [Beta](Beta-sl).
Vaši podatki ostanejo v vsakem primeru.

## Obvestilo o posodobitvi

Ko je na voljo nova različica, se v glavi za **☕ Doniraj** prikaže utripajoči **⚠️**.
Kliknite ga, da vidite, kaj se je spremenilo, nato **Posodobi zdaj** (Windows, macOS, Linux).

Prikaže se tudi, ko je kosilnica brez povezave ali ni povezana nobena kosilnica *(v2.8.4)*: Toolkit preveri, ko se stran odpre,
ko se znova poveže in ko se vrnete nanjo (največ enkrat na uro), poleg urnika, ki ga izberete na zavihku Posodobitve.
Samo obvestilo ne namesti ničesar — odločite vi ali samodejne posodobitve, če ste jih vklopili.

Videli boste, kako se ustavi, namesti in vrne — ko je končano, se stran sama znova naloži. Traja
približno minuto.

**Nikoli se ne posodobi, medtem ko kosilnica dela.** Če **katera koli** kosilnica v računu kosi, je začasno ustavljena,
se vrača na postajo ali je na poti nazaj, posodobitev počaka, da so vse na postaji ali v mirovanju — od v2.8.1 vsaka kosilnica,
ne le tista na zaslonu. Samodejna posodobitev, ki bi stekla med košnjo, se odloži, ne
preskoči. V sistemih Linux in macOS posodobitev namesti pakete nove različice, preden zamenja katero koli datoteko
(v2.8.1); če to ne uspe, se ustavi z razlogom, stara različica pa teče naprej.

## Zavihek Posodobitve

Od **v2.7.1** so Posodobitve **samostojen zavihek** poleg zavihkov Pregled, Daljinsko in Nastavitve, namesto
razdelka v Nastavitvah — tako ga zlahka najdete. Vse spodaj je na tem zavihku.

| Nastavitev | Kaj naredi |
|---|---|
| **Preveri posodobitve** (spustni seznam) | Kako pogosto preverjati: vsake 4 ali 12 ur, dnevno, tedensko, mesečno — ali nikoli |
| **Preveri posodobitve** (gumb) | Preveri takoj, namesto da čaka na naslednje načrtovano preverjanje |
| **Samodejno namesti posodobitve** | Namešča ob času, ki ga izberete. **v2.8.1 to enkrat vklopi pri vsaki namestitvi**, z obvestilom — tu jo izklopite in ostane izklopljena |
| **Namesti ob** | Ura dneva za samodejne namestitve — izberite čas, ko je kosilnica običajno na postaji |
| **Različica za povrnitev** | Vrnitev na prejšnjo različico |

**»Namesti ob« uporablja vaš [Časovni pas Toolkita](Settings-Tab-sl), ne ure računalnika, na katerem
teče.** Pred v1.45.0 je uporabljal uro gostitelja, zato je »3:00« na NAS-u ali strežniku, nastavljenem na UTC, pomenilo
nekaj povsem drugega. Najprej nastavite časovni pas.

Ponujene so samo prave izdaje. Testne različice (različice `-inc`) se nikoli ne oglašajo.

## Povrnitev na prejšnjo različico

**Posodobitve → Različica za povrnitev** namesti prejšnjo različico.

**Povrnete se lahko samo na v1.44.0 in novejše.** Starejše izdaje nimajo vgrajenega posodabljalnika, zato
bi vam vrnitev nanje ne pustila nobene možnosti za ponovno posodobitev, razen ročnega ponovnega prenosa.
Izbirnik jih ne ponudi.

Seznam je prazen, dokler nimate različice, na katero bi se lahko vrnili — to je pri sveži namestitvi običajno,
stran pa to pove, namesto da bi možnost skrila.

Vračanje nazaj je bolj tvegano kot napredovanje: novejša različica zna prebrati starejše nastavitve,
starejša pa novejših še nikoli ni videla. Vrnite se samo, če vam je nova različica res povzročila
težavo.

## Windows

Uporabite **Posodobi zdaj** ali prenesite novejši **`.msi`** in ga zaženite. Namesti se neposredno čez
obstoječo — katera koli različica čez katero koli drugo — in za seboj počisti. Storitev se sama znova zažene,
ikona v sistemski vrstici pa se vrne.

Prehajate s stare namestitve **`.exe`**? Uporabite **Posodobi zdaj** ali zaženite `.msi` — ta prevzame isto storitev in
namestitveno mapo ter odstrani stari vnos `.exe` iz Dodaj/odstrani programe. Predhodna odstranitev ni potrebna.

**Prostor na disku.** Do v1.46.1 je vsaka naprava, ki se je kdaj posodobila, obdržala nazadnje uporabljeni namestitveni program —
približno **143 MB**, skupaj z dnevnikom namestitve — in nič ga ni nikoli odstranilo. Od v1.46.2 se oba
izbrišeta, ko je posodobitev končana, vse, kar je na vaši napravi že ostalo, pa se počisti ob
naslednjem zagonu. Neuspela posodobitev svoj namestitveni program in dnevnik obdrži teden dni, da je napako še mogoče
diagnosticirati. Tudi velikost, prikazana v **Dodaj ali odstrani programe**, je zdaj pravilna; prej je bila prikazana
precej večja od dejansko nameščenega.

## macOS

Uporabite **Posodobi zdaj**. Če želite posodobiti ročno, prenesite novejšo izdajo `lymow-mac` in zaženite:

```bash
sudo bash install.sh
```

`sudo` je obvezen od v1.44.0 — zakaj, preberite v **[Namestitev na macOS](Install-macOS-sl)**.

## Linux / Ubuntu / Raspberry Pi

Uporabite **Posodobi zdaj** ali prenesite novejšo izdajo `lymow-ubuntu`, jo razpakirajte in znova zaženite:

```bash
sudo bash install.sh
```

Postopek je idempotenten — znova uporabi vašo prijavo in varnostne kopije, posodobi aplikacijo in znova zažene storitev.

## Docker

Toolkit prikaže obvestilo, vsebnik pa ne more zamenjati samega sebe — za to bi potreboval dostop do
vtičnice Dockerja, kar na gostitelju pomeni root. **Za samodejne posodobitve** ima zavihek Posodobitve
**Vklopi samodejne posodobitve** z oštevilčenimi koraki in gumbi Kopiraj *(v2.8.1)*: blok compose za
vzdrževano različico Watchtowerja (`nickfedor/watchtower`), ki ob 3:00 v vašem časovnem pasu posodobi samo vsebnik `lymow-toolkit`.
Sicer ga posodobite na običajen način:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

`docker image prune -f` odstrani slike starih različic, ki jih nič več ne uporablja — mnoge namestitve Dockerja sicer obdržijo vsako
staro različico. Lastni dnevnik vsebnika datoteke compose omejijo na 3 × 10 MB *(v2.8.3)*.

### Posodobitev z različice, starejše od v1.44.0 — to naredite enkrat

Starejše namestitve **sliko gradijo na vašem računalniku**, namesto da bi prenesle že pripravljeno, zato
`docker compose pull` pri njih ne naredi ničesar in vsaka posodobitev gradi znova od začetka.

Svoj `docker-compose.yml` zamenjajte s tistim iz novega prenosa `lymow-docker` ali sami spremenite
vrstico build:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

Nato `docker compose pull && docker compose up -d`. Od takrat naprej so posodobitve le prenos.
Vaša mapa `./data` — prijava, nastavitve, varnostne kopije zemljevidov — ostane nedotaknjena.

**Za samodejne posodobitve** ob njem zaženite [Watchtower](https://hub.docker.com/r/nickfedor/watchtower) (vzdrževano različico, ki jo uporablja zavihek Posodobitve):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

Vaše mape `./data` nič od tega ne spremeni.

## Home Assistant

Home Assistant na strani dodatka prikaže gumb **Posodobi**, ko izide nova različica. Kliknite
ga — to je ves postopek.

**Za samodejne posodobitve** na isti strani dodatka vklopite **Samodejna posodobitev**. **Watchdog**
ob njem znova zažene dodatek, če se kdaj ustavi — vredno ga je imeti vklopljenega za kosilnico, ki jo nadzirate.
**v2.8.1 oba enkrat vklopi** za dodatek (Home Assistant to potrdi), zavihek Posodobitve v Toolkitu
pa prikaže obe stikali.

Posodobitve dodatkov so naloga Supervisorja, ki jih že zna izvesti varno, zato se Toolkit
ne poskuša posodobiti sam.

## Kako vem, katero različico imam?

Prikazana je v glavi nadzorne plošče. Če kdaj piše **0.0.0**, je šlo pri
namestitvi nekaj narobe — sporočite to v [prijavi napake](Reporting-Bugs-and-Security-sl).

## Ali naj posodobim?

Na splošno da — večina izdaj odpravlja napake, na katere so ljudje naleteli v praksi, in
[dnevnik sprememb](Release-History) je napisan v preprostem jeziku, tako da vidite, ali popravek zadeva
vas. Za prijave napak in varnostne popravke je podprta samo najnovejša različica.
