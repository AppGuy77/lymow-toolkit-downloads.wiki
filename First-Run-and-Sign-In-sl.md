🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt) · [🇨🇳 简体中文](First-Run-and-Sign-In-zh) · [🇵🇱 Polski](First-Run-and-Sign-In-pl) · [🇭🇷 Hrvatski](First-Run-and-Sign-In-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](First-Run-and-Sign-In-nb) · [🇲🇾 Bahasa Melayu](First-Run-and-Sign-In-ms) · [🇮🇳 தமிழ்](First-Run-and-Sign-In-ta)

# Prvi zagon in prijava

Obstajata **dve ločeni prijavi** in njuno mešanje je najpogostejša zmeda ob prvem zagonu:

1. **Geslo nadzorne plošče** — izmislite si ga ob prvem zagonu. Ščiti lastno spletno stran
   Toolkita, ker je ta stran dosegljiva iz vašega omrežja.
2. **Vaš račun Lymow** — isti e-poštni naslov in geslo (ali račun Google ali Apple), ki ju uporabljate v
   uradni aplikaciji Lymow. Prav to Toolkitu omogoča, da vidi in upravlja vašo kosilnico.

## 1. korak — Odprite nadzorno ploščo

| Kje ste ga namestili | Naslov |
|---|---|
| Windows | `http://localhost:8787` (ali bližnjica na namizju) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787` ali povezava, ki jo je izpisal `install.sh` |
| Docker | `http://localhost:8787` |
| Home Assistant | **Open Web UI** (Odpri spletni vmesnik) na strani dodatka |

S telefona ali drugega računalnika uporabite `http://<that-computer's-IP>:8787`.

*(v2.9)* Če vrata 8787 že uporablja drug program, Toolkit vzame naslednja prosta vrata (8788, 8789, nato 8792–8799) in
jih odslej obdrži; bližnjice, ikona v sistemski vrstici, koda QR za telefon in **Nastavitve → Dostop s telefona in obvestila** prikazujejo
pravo povezavo.

## 2. korak — Nastavite geslo nadzorne plošče

Ob prvem zagonu vas prosi, da ustvarite geslo. Izberite **močno** — to je edino, kar stoji
med vašo kosilnico in kogarkoli drugim, ki lahko doseže ta naslov, prav to pa ščiti tudi
povezavo od zunaj, če jo pozneje vklopite.

Nato v tem brskalniku ostanete prijavljeni; gesla ni treba ves čas vnašati.

**Kako je shranjeno.** Vaše geslo se nikoli ne shrani kot besedilo. Gre skozi 600.000 krogov
PBKDF2-HMAC-SHA256 z naključno soljo in shrani se samo ta rezultat — na vašem lastnem računalniku, v datoteki,
ki je namestitveni program nikoli ne vsebuje. Pri nadgradnji s starejše različice vaše obstoječe geslo deluje
naprej; ob naslednji prijavi se samodejno znova zavaruje.

**Zaklep po napačnem geslu.** Pet neuspelih poskusov to napravo zaklene za 15 minut, zaslon za prijavo
pa odšteva poskuse, ki so vam še ostali. Zaklep velja **za vsako napravo posebej**, namenoma: če nekdo začne
ugibati na vaši povezavi od zunaj, bo zaklenjen on, vi pa se lahko od doma še vedno normalno prijavite.
Zaklep preživi ponovni zagon Toolkita, zato ga ni mogoče počistiti z izklopom in ponovnim vklopom.

**Ste ga pozabili?** Na zaslonu za prijavo uporabite *Ste pozabili geslo?* — glejte [Odpravljanje težav](Troubleshooting-sl).
To počisti geslo nadzorne plošče in Toolkit odjavi iz vašega računa Lymow, tako da tujec ne more
do vaše kosilnice samo z novim geslom.

## 3. korak — Prijavite se z računom Lymow

Izberite svojo **regijo** in se prijavite. Regija se mora ujemati s tisto, v kateri je bil
ustvarjen vaš račun Lymow:

- **ZDA vzhod (Ohio) — Amerike**
- **Evropa (Irska)**
- **Azija in Pacifik (Sydney)**
- **Azija in Pacifik (Hongkong)**
- **Azija in Pacifik (Singapur)**

> **Kosilnica se ne prikaže?** V devetih primerih od desetih gre za napačno regijo. V glavi uporabite **Odjava** →
> **Odjava iz te naprave** in se znova prijavite z drugo regijo.

### E-pošta in geslo

Deluje povsod brez dodatnih korakov. Najpreprostejša možnost, zlasti na strežniku brez zaslona.

### Prijava z Googlom

Podprto v sistemih Windows, macOS, Linux, Docker in v dodatku za Home Assistant. Kako se prijava
dokonča, je odvisno od tega, kje sedite:

- **Za računalnikom, na katerem teče Toolkit** — odpre se okno za prijavo, izberete svoj račun
  Google in prijava se dokonča sama. Okno se lahko **samo zapre** v trenutku, ko Google vrne
  nadzor; to je normalno. Vrnite se na zavihek Toolkita in prijavljeni ste.
- **Ko gledate s telefona ali drugega računalnika** — brskalnik za prijavo teče **na računalniku
  s Toolkitom** in se pretaka v nadzorno ploščo. Pričakujte dve stvari:
  - **Upravitelj gesel na vašem telefonu ne bo samodejno izpolnil gesla**, ker brskalnik ni na vašem
    telefonu. Imejte geslo za Google pripravljeno, da ga enkrat vtipkate.
  - Vse drugo se dokonča samo — ničesar ni treba kopirati ali lepiti.

### Prijava z Applom *(v2.5)*

Za račune aplikacije Lymow, ki so računi Apple. Deluje povsod, kjer deluje prijava z Googlom — Windows,
macOS, Linux, Docker in dodatek za Home Assistant — in se dokonča na enak način:

- **Za računalnikom, na katerem teče Toolkit** — Applova stran za prijavo se odpre v vašem lastnem brskalniku. Vnesite
  e-poštni naslov in geslo računa Apple, nato 6-mestno kodo, ki jo Apple prikaže na vašem iPhonu, iPadu ali
  Macu. Tukaj je na voljo tudi Applova možnost **Prijava z iPhonom**.
- **Ko gledate s telefona ali drugega računalnika** — stran za prijavo teče **na računalniku
  s Toolkitom** in se pretaka v nadzorno ploščo. Prijavite se z e-poštnim naslovom in geslom računa Apple
  ter 6-mestno kodo; **Prijava z iPhonom tam ni na voljo**, ker ta možnost zahteva, da je brskalnik
  naprava ob vašem iPhonu, ta pa ni. Tudi upravitelj gesel na vašem telefonu ne bo samodejno izpolnil
  gesla — imejte geslo pripravljeno, da ga enkrat vtipkate.

### Ostani prijavljen *(v1.49)*

Vaša prijava v Lymow ima življenjsko dobo, ki jo določa Lymowov lastni oblak — približno mesec — in nič v
Toolkitu je ne more podaljšati. Ko poteče, Toolkit izpiše **»Vaš žeton je potekel, prosimo, prijavite se
znova.«** in znova prikaže ta zaslon z že izpolnjenim e-poštnim naslovom in regijo. Vaša kosilnica,
njen zemljevid, vaša območja in vse nastavitve ostanejo nedotaknjeni, vaša shranjena povezava od zunaj pa
deluje naprej, tako da se lahko prijavite od koder koli.

Da se to sploh ne zgodi, pred prijavo označite **Ostani prijavljen**. Toolkit se nato odslej
sam znova prijavlja. Za to na tem računalniku shrani vaše geslo za Lymow, zato vas najprej prosi
za potrditev in vam pove, kaj ga tam ščiti:

- **Windows in macOS** ga predata lastni zaščiti operacijskega sistema.
- **Vse drugo, vključno z vsakim Raspberry Pi**, ga veže na strojno opremo tega računalnika — kopirana
  kartica SD, kopirana mapa ali varnostna kopija na drugem računalniku ne odpre ničesar.

Privzeto je izklopljeno. Ob naslednji prijavi polje odznačite ali uporabite **Odjava** → **Odjava iz te naprave**, da odstranite shranjeno
geslo. **Računi Google in Apple tega ne morejo uporabljati** — ni gesla, ki bi ga bilo mogoče shraniti, zato Google in
Apple znova vprašata približno enkrat na mesec.

Kar lahko prebere kdor koli s polnim dostopom do tega računalnika, lahko prebere tudi, dokler ta teče; to
velja za vsako aplikacijo, ki se sama prijavlja, vključno z uradno aplikacijo Lymow. To prepreči, da bi bila kopija
vaših datotek uporabna kje drugje.

Posebnosti posameznih platform so v vsakem vodniku za namestitev: **[Windows](Install-Windows-sl)** ·
**[macOS](Install-macOS-sl)** · **[Linux](Install-Linux-sl)** · **[Docker](Install-Docker-sl)** ·
**[Home Assistant](Install-Home-Assistant-sl)**.

## 4. korak — Izberite kosilnico

Če ima vaš račun samo **eno** kosilnico, se Toolkit z njo poveže samodejno. Če jih je več,
jo izberite v glavi — naslednjič pa se odpre na **kosilnici, ki ste jo nazadnje uporabljali**.

> **Varnost pri več kosilnicah:** ko zamenjate kosilnico, Toolkit prikazuje *»Nalaganje trenutnega
> zemljevida te kosilnice…«*, dokler ne prispe lastni zemljevid v živo te kosilnice. To je namerno — tako
> ni mogoče poslati ukaza na zemljevid napačne kosilnice, zaradi česar bi robot lahko izgubil
> svoj položaj.

## 5. korak — Pustite, da se ogreje

**Koledar** in zemljevid **Svežina** bereta vašo *resnično* zgodovino košenj iz oblaka Lymow, stran
za stranjo, poleg podrobnosti vsake posamezne košnje. Toolkit ju začne ogrevati v trenutku, ko se
povežete, zato sta običajno pripravljena, ko ju odprete — ob prvem odpiranju ali pri počasni povezavi pa
pričakujte kratek indikator nalaganja. Nato je vse v predpomnilniku, in če Toolkit pustite teči,
ostane ogreto.

## 6. korak — Nastavite ga za resnično uporabo

Smiseln prvi krog:

1. **[Nastavitve](Settings-Tab-sl)** → nastavite enote (imperialne/metrične), nato **Časovni pas** (ima svoj
   razdelek) — nastavite ga na pas, v katerem je **kosilnica**. Določa vsak čas, ki ga Toolkit prikaže, in
   vsak čas, ob katerem nekaj naredi: dnevnike, koledar košenj, urnike, nočne luči in samodejne posodobitve.
2. **[Nastavitve](Settings-Tab-sl)** → vklopite **[varnostna varovala](Safety-Guards-and-Auto-Recovery-sl)**,
   ki jih želite. To je funkcija, zaradi katere večina ljudi namesti Toolkit.
3. **[Pregled](Overview-Tab-sl)** → odprite **Nastavitve košnje** in preverite svoje
   **[nastavitve rezanja](Cutting-Settings-Explained-sl)**.
4. **[Koledar](Calendar-and-Scheduling-sl)** → nastavite urnik.
5. **[Oddaljeni dostop in vaš telefon](Remote-Access-and-Phone-sl)** → skenirajte kodo QR in Toolkit dodajte
   na začetni zaslon.

## Edino pravilo, ki si ga morate zapomniti

**Toolkit deluje samo, dokler teče.** Načrtovanje, samodejni varnostni premor in obnovitev po
napakah, toplotne karte in beleženje zgodovine potekajo na *vašem računalniku*, ne na kosilnici.
Zavihka brskalnika **ni** treba imeti odprtega — program pa mora teči. V sistemih
Windows in Linux ga namestitveni programi nastavijo kot vedno vklopljeno storitev v ozadju; v macOS
pustite teči `./lymow`; pri Dockerju in Home Assistantu za to poskrbi vsebnik.

## Ste obtičali?

**[Odpravljanje težav](Troubleshooting-sl)** pokriva nedosegljivo stran, napačno regijo, kosilnico, ki je ni
na seznamu, in sporočilo »ta račun uporablja druga aplikacija«.


## Dvostopenjsko preverjanje ob prvem zagonu

Zaslon **Ustvarite geslo aplikacije** ima stikalo **Omogoči dvostopenjsko preverjanje** (v1.51.0). Vklopite ga in nastavitev s kodo QR za vašo aplikacijo za preverjanje pristnosti se zažene takoj, ko nastavite geslo — za celoten vodnik, vključno z obnovitvenimi kodami, glejte **[Dvostopenjsko preverjanje](Two-Factor-Authentication-sl)**.
