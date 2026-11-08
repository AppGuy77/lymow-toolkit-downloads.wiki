🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt) · [🇨🇳 简体中文](First-Run-and-Sign-In-zh) · [🇵🇱 Polski](First-Run-and-Sign-In-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](First-Run-and-Sign-In-sl) · [🇳🇴 Norsk bokmål](First-Run-and-Sign-In-nb) · [🇲🇾 Bahasa Melayu](First-Run-and-Sign-In-ms) · [🇮🇳 தமிழ்](First-Run-and-Sign-In-ta)

# Prvo pokretanje i prijava

Postoje **dvije odvojene prijave**, a njihovo miješanje najčešća je zabuna pri prvom pokretanju:

1. **Lozinka nadzorne ploče** — nju sami smislite pri prvom pokretanju. Štiti vlastitu
   web stranicu Toolkita jer je stranica dostupna iz vaše mreže.
2. **Vaš Lymow račun** — ista e-pošta i lozinka (ili Google ili Apple račun) koje koristite u
   službenoj Lymow aplikaciji. To je ono što Toolkitu omogućuje da vidi vašu kosilicu i upravlja njome.

## Korak 1 — Otvorite nadzornu ploču

| Gdje ste ga instalirali | Adresa |
|---|---|
| Windows | `http://localhost:8787` (ili prečac na radnoj površini) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787` ili poveznica koju je ispisao `install.sh` |
| Docker | `http://localhost:8787` |
| Home Assistant | **Open Web UI** na stranici dodatka |

S telefona ili drugog računala upotrijebite `http://<that-computer's-IP>:8787`.

*(v2.9)* Ako neki drugi program već koristi 8787, Toolkit uzima sljedeći slobodni priključak (8788, 8789, zatim 8792–8799) i
od tada ga zadržava; prečaci, ikona u traci sustava, QR kod za telefon i **Postavke → Pristup s telefona i obavijesti** prikazuju stvarnu
poveznicu.

## Korak 2 — Postavite lozinku nadzorne ploče

Pri prvom pokretanju traži vas da stvorite lozinku. Odaberite **jaku** — to je jedino
što stoji između vaše kosilice i bilo koga drugoga tko može doći do te adrese, a ujedno
štiti i vezu izvan doma ako je kasnije uključite.

Nakon toga ostajete prijavljeni u tom pregledniku; ne morate je stalno upisivati.

**Kako se sprema.** Vaša se lozinka nikad ne sprema kao tekst. Provodi se kroz 600.000 krugova
PBKDF2-HMAC-SHA256 s nasumičnom soli i čuva se samo taj rezultat — na vašem vlastitom stroju, u datoteci
koju instalacijski program nikad ne isporučuje. Nadogradnja sa starije verzije zadržava vašu postojeću lozinku; ona se
automatski ponovno osigurava sljedeći put kad se prijavite.

**Zaključavanje zbog pogrešne lozinke.** Pet neuspjelih pokušaja zaključava taj uređaj na 15 minuta, a zaslon
za prijavu odbrojava preostale pokušaje. Zaključavanje je **po uređaju**, namjerno: ako netko počne
pogađati lozinku na vašoj vezi izvan doma, on biva zaključan, dok se vi i dalje normalno prijavljujete
kod kuće. Zaključavanje preživljava ponovno pokretanje Toolkita, pa se ne može poništiti isključivanjem i uključivanjem.

**Zaboravili ste je?** Upotrijebite *Zaboravili ste lozinku?* na zaslonu za prijavu — pogledajte [Rješavanje problema](Troubleshooting-hr).
To briše lozinku nadzorne ploče i odjavljuje Toolkit iz vašeg Lymow računa, tako da neznanac ne može
doći do vaše kosilice samo s novom lozinkom.

## Korak 3 — Prijavite se svojim Lymow računom

Odaberite svoju **regiju** i prijavite se. Regija mora odgovarati onoj u kojoj je vaš Lymow račun
stvoren:

- **Istok SAD-a (Ohio) — Amerike**
- **Europa (Irska)**
- **Azija i Pacifik (Sydney)**
- **Azija i Pacifik (Hong Kong)**
- **Azija i Pacifik (Singapur)**

> **Kosilica se ne prikazuje?** U devet od deset slučajeva riječ je o pogrešnoj regiji. Upotrijebite **Odjava** →
> **Odjava s ovog uređaja** u zaglavlju i ponovno se prijavite s drugom regijom.

### E-pošta i lozinka

Radi svugdje bez dodatnih koraka. Najjednostavnija mogućnost, osobito na poslužitelju bez zaslona.

### Prijava putem Googlea

Podržano na sustavima Windows, macOS, Linux, Docker i u dodatku za Home Assistant. Kako se prijava dovršava,
ovisi o tome gdje se nalazite:

- **Za računalom na kojem radi Toolkit** — otvara se prozor za prijavu, odaberete svoj Google
  račun i prijava se dovrši sama. Prozor se može **sam zatvoriti** čim Google
  vrati kontrolu; to je normalno. Vratite se na karticu Toolkita i prijavljeni ste.
- **Kad gledate s telefona ili drugog računala** — preglednik za prijavu radi **na računalu s
  Toolkitom** i prenosi se u nadzornu ploču. Očekujte dvije stvari:
  - **Upravitelj lozinki** vašeg telefona **neće automatski ispuniti** lozinku jer preglednik nije na vašem
    telefonu. Pripremite Google lozinku da je jednom upišete.
  - Sve ostalo dovršava se samo — ništa ne treba kopirati ni lijepiti.

### Prijava putem Applea *(v2.5)*

Za račune Lymow aplikacije koji su Apple računi. Radi svugdje gdje radi prijava putem Googlea — Windows,
macOS, Linux, Docker i dodatak za Home Assistant — i dovršava se na isti način:

- **Za računalom na kojem radi Toolkit** — Appleova stranica za prijavu otvara se u vašem vlastitom pregledniku. Unesite
  e-poštu i lozinku svojeg Apple računa, a zatim 6-znamenkasti kod koji Apple prikaže na vašem iPhoneu, iPadu ili
  Macu. Ovdje je dostupna i Appleova mogućnost **Prijava s iPhoneom**.
- **Kad gledate s telefona ili drugog računala** — stranica za prijavu radi **na računalu s
  Toolkitom** i prenosi se u nadzornu ploču. Prijavite se e-poštom i lozinkom svojeg Apple računa
  te 6-znamenkastim kodom; **Prijava s iPhoneom ondje se ne nudi** jer ta mogućnost zahtijeva da
  preglednik bude uređaj pokraj vašeg iPhonea, a ovaj to nije. Ni upravitelj lozinki vašeg telefona
  neće automatski ispuniti lozinku — pripremite je da je jednom upišete.

### Ostani prijavljen *(v1.49)*

Vaša Lymow prijava ima trajanje koje određuje Lymowov vlastiti oblak — otprilike mjesec dana — i ništa u
Toolkitu ga ne može produljiti. Kad istekne, Toolkit javlja **„Vaš je token istekao, prijavite se ponovno.”** i
ponovno prikazuje ovaj zaslon, s već ispunjenom e-poštom i regijom. Vaša kosilica,
njezina karta, vaše zone i sve postavke ostaju netaknuti, a vaša spremljena veza izvan doma i dalje
radi, pa se možete prijaviti gdje god bili.

Da se to uopće ne događa, označite **Ostani prijavljen** prije prijave. Toolkit se tada ubuduće
sam ponovno prijavljuje. Za to sprema vašu Lymow lozinku na tom računalu, pa vas najprije traži
da potvrdite i kaže vam što je ondje štiti:

- **Windows i macOS** predaju je zaštiti samog operacijskog sustava.
- **Sve ostalo, uključujući svaki Raspberry Pi**, veže je uz hardver tog stroja — kopirana
  SD kartica, kopirana mapa ili sigurnosna kopija ne otvaraju ništa na drugom stroju.

Prema zadanim postavkama je isključeno. Uklonite oznaku sljedeći put kad se prijavite ili upotrijebite **Odjava** → **Odjava s ovog uređaja** kako biste uklonili spremljenu
lozinku. **Google i Apple računi to ne mogu koristiti** — nema lozinke koja bi se spremila, pa Google i
Apple ponovno pitaju otprilike jednom mjesečno.

Sve što može pročitati bilo tko s potpunim pristupom tom računalu, može pročitati dok ono radi; to
vrijedi za svaku aplikaciju koja se sama prijavljuje, uključujući službenu Lymow aplikaciju. Ovo sprječava da
kopija vaših datoteka bude upotrebljiva negdje drugdje.

Pojedinosti za pojedine platforme nalaze se u svakom vodiču za instalaciju: **[Windows](Install-Windows-hr)** ·
**[macOS](Install-macOS-hr)** · **[Linux](Install-Linux-hr)** · **[Docker](Install-Docker-hr)** ·
**[Home Assistant](Install-Home-Assistant-hr)**.

## Korak 4 — Odaberite kosilicu

Ako vaš račun ima samo **jednu** kosilicu, Toolkit se s njom povezuje automatski. Ako ih ima više,
odaberite je u zaglavlju — a sljedeći put otvara se na **kosilici koju ste zadnju koristili**.

> **Sigurnost s više kosilica:** kad promijenite kosilicu, Toolkit prikazuje *„Učitavanje trenutne karte
> ove kosilice…”* dok ne stigne vlastita karta uživo te kosilice. To je namjerno — tako je
> nemoguće poslati naredbu prema karti pogrešne kosilice, zbog čega bi robot mogao izgubiti
> svoj položaj.

## Korak 5 — Pričekajte da se zagrije

**Kalendar** i karta **Svježina** čitaju vašu *stvarnu* povijest košnje iz Lymow oblaka, stranicu
po stranicu, uz pojedinosti svake košnje. Toolkit počinje pripremati oboje čim se
povežete, pa su obično spremni dok ih otvorite — ali pri prvom otvaranju ili preko
spore veze očekujte kratko učitavanje. Nakon toga sve je u predmemoriji, a ako Toolkit ostane
pokrenut, podaci ostaju pripremljeni.

## Korak 6 — Postavite ga za stvarnu upotrebu

Razuman prvi prolaz:

1. **[Postavke](Settings-Tab-hr)** → postavite jedinice (imperijalne/metričke), zatim **Vremenska zona** (zaseban
   odjeljak) — postavite je na zonu u kojoj se nalazi **kosilica**. Ona određuje svako vrijeme koje Toolkit prikazuje i
   svako vrijeme prema kojem djeluje: zapisnike, kalendar košnje, rasporede, noćna svjetla i automatska ažuriranja.
2. **[Postavke](Settings-Tab-hr)** → uključite **[sigurnosne zaštite](Safety-Guards-and-Auto-Recovery-hr)**
   koje želite. To je značajka zbog koje većina ljudi instalira Toolkit.
3. **[Pregled](Overview-Tab-hr)** → otvorite **Postavke košnje** i provjerite svoje
   **[postavke košnje](Cutting-Settings-Explained-hr)**.
4. **[Kalendar](Calendar-and-Scheduling-hr)** → postavite raspored.
5. **[Udaljeni pristup i vaš telefon](Remote-Access-and-Phone-hr)** → skenirajte QR kod i dodajte ga na
   početni zaslon.

## Jedino pravilo koje treba zapamtiti

**Toolkit radi samo dok je pokrenut.** Raspored, sigurnosno automatsko pauziranje i oporavak
od pogrešaka, toplinske karte i bilježenje povijesti odvijaju se na *vašem računalu*, a ne na kosilici.
Kartica preglednika **ne** mora biti otvorena — ali program mora biti pokrenut. Na
Windowsu i Linuxu instalacijski programi to postavljaju kao stalno aktivan pozadinski servis; na macOS-u
ostavite `./lymow` pokrenut; kod Dockera i Home Assistanta za to se brine spremnik.

## Zapeli ste?

**[Rješavanje problema](Troubleshooting-hr)** pokriva nedostupnu stranicu, pogrešnu regiju, kosilicu koja nije
na popisu i poruku „druga aplikacija koristi ovaj račun”.


## Dvofaktorska autentifikacija pri prvom pokretanju

Zaslon **Stvorite lozinku aplikacije** ima prekidač **Omogući dvofaktorsku autentifikaciju** (v1.51.0). Uključite ga i postavljanje QR koda za vašu aplikaciju za autentifikaciju pokreće se odmah nakon što postavite lozinku — pogledajte **[Dvofaktorska autentifikacija](Two-Factor-Authentication-hr)** za cijeli vodič, uključujući kodove za oporavak.
