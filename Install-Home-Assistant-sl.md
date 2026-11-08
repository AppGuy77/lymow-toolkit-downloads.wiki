🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt) · [🇨🇳 简体中文](Install-Home-Assistant-zh) · [🇵🇱 Polski](Install-Home-Assistant-pl) · [🇭🇷 Hrvatski](Install-Home-Assistant-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Install-Home-Assistant-nb) · [🇲🇾 Bahasa Melayu](Install-Home-Assistant-ms) · [🇮🇳 தமிழ்](Install-Home-Assistant-ta)

# Namestitev aplikacije (dodatka) Home Assistant

Celotna nadzorna plošča Toolkita, ki teče kot aplikacija Home Assistant. To je zanj odličen dom:
Home Assistant je vedno vklopljen, zato načrtovanje, varnostna varovala in beleženje zgodovine
delujejo neprekinjeno, noč in dan.

> **Potrebujete Home Assistant OS ali Supervised.** Aplikacij (dodatkov) v **HA Container**
> ali **HA Core** ni — tam namesto tega uporabite paket **[Docker](Install-Docker-sl)**. Gre za isto
> aplikacijo.

> ### 📛 »Dodatki« se zdaj imenujejo »Aplikacije«
> Home Assistant **2026.2** (februar 2026) je **Dodatke** povsod v vmesniku preimenoval v **Aplikacije**.
> Pri njihovem delovanju se ni spremenilo nič — samo oznake. Ta stran uporablja nova
> imena, stara pa so v oklepajih. Če je vaš Home Assistant starejši od 2026.2, poiščite
> **Dodatki** in **Trgovina z dodatki** povsod, kjer spodaj piše **Aplikacije** in **Trgovina z aplikacijami**.


> **Prehajate z dodatka v2 Beta?** Repozitorij beta se zapira. Dodajte spodnji uradni repozitorij, iz njega namestite
> **Lymow Toolkit**, nato dodatek beta ustavite in odstranite. To je ločen dodatek z lastnimi podatki, zato
> se v uradnem enkrat prijavite — hkrati poganjajte samo enega od obeh (oba uporabljata omrežje gostitelja).

## 1. Dodajte repozitorij

1. V Home Assistantu odprite **Nastavitve → Aplikacije** in izberite **Namesti aplikacijo**.
   *(Pred 2026.2: **Nastavitve → Dodatki → Trgovina z dodatki**.)*
2. Odprite meni **⋮** (zgoraj desno) → **Repozitoriji**.
3. Prilepite ta URL in kliknite **Dodaj**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-downloads
   ```

**Bližnjica:** [**odprite trgovino z aplikacijami v svojem Home Assistantu**](https://my.home-assistant.io/redirect/supervisor_store/)
— ta povezava sama ugotovi naslov vašega Home Assistanta, zato vam ni treba vnašati nobenega naslova. Deluje
tudi, ko Home Assistant stvari premesti, kar se je zgodilo prav v 2026.2. Nato nadaljujte
od zgornjega 2. koraka.

## 2. Namestite

Na seznamu v trgovini poiščite **Lymow Toolkit** — če se ne prikaže takoj, osvežite stran —
in kliknite **Namesti**.

Aplikacija se **prenese že pripravljena za vaš računalnik** (od v2.1.7 se ne gradi več na
napravi), zato prva namestitev ob dobri povezavi traja minuto ali dve. Home Assistant ob vsaki posodobitvi odstrani
sliko prejšnje različice. Podprte arhitekture: `amd64`, `aarch64`, `armv7`.

## 3. Zaženite in odprite

Kliknite **Zaženi**, nato **Odpri spletni vmesnik** in se prijavite s svojim računom Lymow.

**»Prijava z Googlom«** in **»Prijava z Applom«** tu delujeta brez dodatnih nastavitev — odpreta
brskalnik na napravi kar znotraj nadzorne plošče (aplikacija ima za to priložen Chromium), tam se prijavite v Google
ali Apple in prijava se zaključi sama. Brez kopiranja in lepljenja. Za Apple uporabite e-poštni naslov in geslo računa Apple
ter 6-mestno kodo. Nato si oglejte **[Prvi zagon in prijava](First-Run-and-Sign-In-sl)**.

> **V šibkejšem sistemu Home Assistant** (starejši Raspberry Pi, majhen virtualni stroj) je prijava z Googlom ali Applom
> lahko **počasna ali težavna** — na napravi poganja pravi brskalnik, malo pomnilnika ali počasen disk
> pa mu lahko otežita delo. Računalnik, Mac ali hitrejša naprava to zlahka zmore. Če se prijava z Googlom
> na majhni napravi ne odpre, se namesto tega **prijavite z e-poštnim naslovom in geslom** — ta ne potrebuje
> tega brskalnika.

> **Prva nastavitev po posodobitvi na v1.50.0** (izdaja, ki je dodala ploščo v stranski vrstici): če
> plošča ali entitete vaše kosilnice takoj po posodobitvi niso videti prav, odprite **Nastavitve → Home
> Assistant → Home Assistant in avtomatizacije**, izklopite **Omogoči Home Assistant in avtomatizacije** z obkljukanima **naprave kosilnic in njihove entitete** in **nadzorne plošče in področje Lawn**, nato ga znova vklopite — in **to po potrebi
> nekajkrat ponovite**, dokler se ne prikaže čisto. Gre za enkratno umiritev po spremembi ingressa,
> ne za napako vaše kosilnice.

## Kaj je dobro vedeti

- **Dva vhoda, oba delujeta.** Od **v1.50.0** je Toolkit v stranski vrstici Home Assistanta
  (ingress): kliknite ga in odpre se znotraj HA z vašo prijavo v Home Assistant — brez vrat, brez drugega
  gesla, deluje pa tudi prek oddaljenega dostopa Nabu Casa. Spodnji neposredni naslov deluje naprej
  povsem enako kot prej in še vedno ga potrebujete za eno stvar: povezavo QR za telefon (telefon, ki jo skenira,
  ni znotraj Home Assistanta). Stara ločena entiteta kamere je od v1.50.2 upokojena — kamera v živo
  je v plošči Toolkita, posodobitev pa staro entiteto odstrani namesto vas.

- **Vrata 8787.** Aplikacija teče na lastnem omrežju gostitelja Home Assistant, zato lahko karkoli v vašem
  lokalnem omrežju neposredno doseže `http://<home-assistant-ip>:8787` — zato dostop s telefonom deluje
  takoj. Če vrata 8787 že uporablja druga aplikacija, Toolkit vzame naslednja prosta vrata in jih obdrži, njegove
  povezave pa kažejo prava *(v2.9)*. Plošča Home Assistant dobi lastna vrata od Supervisorja. Slika kamere prek WiFi
  za brskalnik na navadni strani `http://` gre po istem omrežju prek vrat **18788-18799** (UDP + TCP);
  v Home Assistant OS ni treba odpreti ničesar.
- **Pustite jo zagnano.** *Zaženi ob zagonu* je privzeto vklopljeno. Načrtovane košnje in samodejna
  obnovitev ob napakah tečejo iz aplikacije, zato se ne zgodijo, če je ustavljena.
- **Vaši podatki ostanejo.** Prijava, nastavitve in varnostne kopije zemljevidov so v trajni
  podatkovni mapi aplikacije in preživijo vsako posodobitev in ponovno gradnjo.
- **Želite tudi entitete?** Ta aplikacija je nadzorna plošča Toolkita. Toolkit lahko vašo kosilnico *tudi* objavi
  v Home Assistantu kot napravo s približno 70 entitetami in gumbi ter vam zanjo zgradi
  nadzorno ploščo — glejte **[Vaša kosilnica v Home Assistantu](Home-Assistant-Entities-sl)**. To
  deluje ne glede na to, ali Toolkit teče kot ta aplikacija ali na kateri koli drugi napravi.
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** je še ena pot do
  entitet; vse to lahko obstaja hkrati, z enim pridržkom spodaj.

> ### ⚠️ Ena povezava na račun Lymow
> Oblak Lymow dovoli **eno povezavo na račun**. Če so hkrati prijavljeni uradna aplikacija za telefon, druga
> namestitev Toolkita (recimo na NAS-u *in* ta aplikacija) ali druga integracija, se
> izmenično odklapljajo. Toolkit to zazna in v glavi jasno pove
> (»ta račun uporablja druga aplikacija«), namesto da bi se boril za
> povezavo — rešitev pa je, da poganjate **en** Toolkit in uradno aplikacijo zaprete, ko je
> ne uporabljate. Glejte **[Odpravljanje težav](Troubleshooting-sl)**.

## Samodejne posodobitve

Home Assistant na strani dodatka prikaže gumb **Posodobi**, ko izide nova različica,
Toolkit pa v svoji glavi prikaže ⚠️.

Če želite posodabljati brez pritiskanja, na strani dodatka vklopite **Samodejna posodobitev**. **Watchdog**
ob njem znova zažene dodatek, če se kdaj ustavi — vredno ga je imeti vklopljenega za kosilnico, ki jo nadzirate.
**v2.8.1 oba enkrat vklopi** namesto vas (Home Assistant spremembo potrdi), zavihek Posodobitve
v Toolkitu pa prikaže obe stikali, da ju lahko znova izklopite.

Posodobitve dodatkov so naloga Supervisorja, ki jih že zna izvesti varno, zato se Toolkit
tu ne poskuša posodobiti sam.

## Posodabljanje

Ko izide nova različica Toolkita, Home Assistant na strani aplikacije prikaže gumb **Posodobi**.
Kliknite ga — vaša prijava, nastavitve in varnostne kopije ostanejo.

## Odstranjevanje

Stran aplikacije → **Odstrani**. To odstrani aplikacijo in njene podatke. Če želite prenehati spremljati tudi
repozitorij: **⋮ → Repozitoriji** → odstranite URL.

## Težave?

- **Toolkita ni v trgovini** → osvežite stran, nato znova naložite brskalnik. Preverite,
  ali je bil URL repozitorija dodan natanko tako kot zgoraj.
- **Namestitev ali posodobitev ne uspe med prenosom** → običajni vzrok je počasna ali prekinjena povezava.
  Poskusite znova in v dnevniku aplikacije poiščite dejansko napako.
- **Preveri posodobitve ne pokaže ničesar, strani Shramba ali Dnevniki v Home Assistantu pa se ne odprejo**
  → disk Home Assistanta je verjetno poln: Home Assistant pri manj kot 2 GB prostora zavrne posodobitve dodatkov.
  Odprite Toolkit in poglejte **Napredni podatki → Računalnik s Toolkitom**, kjer je prikazan prosti prostor na
  tem disku. Različice pred v2.1.7 so ob vsaki posodobitvi pustile eno sliko; enkrat jih počistite v
  konzoli Home Assistanta (`login`, nato `docker image prune -a -f`), nato znova zaženite Home Assistant.
- **Spletni vmesnik se ne odpre** → preverite, ali je aplikacija **zagnana**, nato poglejte njen zavihek **Dnevnik**.

Več v **[Odpravljanje težav](Troubleshooting-sl)**.
