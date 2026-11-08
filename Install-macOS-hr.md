🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt) · [🇨🇳 简体中文](Install-macOS-zh) · [🇵🇱 Polski](Install-macOS-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Install-macOS-sl) · [🇳🇴 Norsk bokmål](Install-macOS-nb) · [🇲🇾 Bahasa Melayu](Install-macOS-ms) · [🇮🇳 தமிழ்](Install-macOS-ta)

# Instalacija na macOS

Radi na Macovima s **Apple Silicon** (serije M / A) i **Intel** procesorom.

## 1. Preuzimanje i raspakiranje

S **[najnovijeg izdanja](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
preuzmite **`lymow-mac-vX.Y.Z.tar.gz`** i raspakirajte ga (dvoklikom ili s `tar xzf`). Dobit ćete
mapu `lymow-mac`.

## 2. Instalacija

Otvorite **Terminal**, uđite u tu mapu naredbom `cd` i pokrenite:

```bash
sudo bash install.sh
```

### Zašto je za ovo potreban `sudo`

Nitko ne bi trebao davati administratorska prava bez razloga, pa evo točnog razloga.

macOS ima značajku privatnosti koja se zove **Pristup lokalnoj mreži** i koja aplikacijama ne dopušta komunikaciju s drugim
uređajima na vašoj mreži osim ako ih ne odobrite. Kamera uživo vaše kosilice upravo je to:
izravna veza s ovog Maca prema kosilici na vašoj Wi-Fi mreži.

macOS za to odobrenje *pita* samo kod određenih vrsta veza, a kamera nije
jedna od njih. Kad je Toolkit instaliran kao obična pozadinska aplikacija, sustav njegovu vezu s kosilicom
odbija prije nego što napusti Mac — uz poruku **„No route to host“** — i u Postavkama sustava nema
ničega što biste mogli uključiti. Kamera tada zauvijek ne radi na mreži koja radi
savršeno.

Pozadinske usluge instalirane sa `sudo` ne podliježu tom ograničenju. To je cijeli
razlog.

`sudo` se koristi **samo** za instalaciju Toolkita i njegove pozadinske usluge (u `/Library/LaunchDaemons`) te
aplikacije na radnoj površini. Ručno pokretanje Toolkita iz Terminala također zahtijeva `sudo` *(v2.10.4)*. Ništa se nikamo ne šalje, nikakav drugi softver ne instalira se za cijeli sustav, a
`sudo bash uninstall.sh` uklanja sve.

### Može se sam premjestiti, i to je namjerno

Ako ste ga raspakirali u **Preuzimanja**, **Radnu površinu** ili **Dokumente** — ili, od v2.10.4, bilo gdje drugdje u svojoj početnoj
mapi — instalacijski program kopira se u `/usr/local/lymow-toolkit` i nastavlja odande; vaša prijava, postavke i
karte idu s njim. macOS pozadinskim uslugama ne dopušta
čitanje tih mapa — čak ni kao root — pa se Toolkit instaliran u nekoj od njih nikad ne bi mogao pokrenuti. Kad se premješta,
to vam i kaže. Nakon toga stvarna instalacija nalazi se ondje, a kopiju koju ste raspakirali možete
izbrisati.

Instalacijski program također preuzima mali pomoćni program za kameru **go2rtc** (potreban za Wi-Fi kameru uživo) i podržani
**Python** ako ga vaš Mac nema. Ništa drugo ne instalira se za cijeli sustav.

## 3. Otvaranje

Toolkit **već radi** — pokreće se pri pokretanju sustava i sam se ponovno pokreće ako stane, isto
kao inačice za Windows i Linux.

Dvaput kliknite **Lymow Toolkit** na radnoj površini. Otvara **http://127.0.0.1:8787** i najprije pokreće
uslugu ako je zaustavljena. Zatim slijedite
**[Prvo pokretanje i prijava](First-Run-and-Sign-In-hr)**.

S **iPhonea/iPada** na istoj Wi-Fi mreži koristite poveznicu `http://<your-Mac's-IP>:8787` koju je
`install.sh` ispisao, a zatim QR u aplikaciji → **Dodaj na početni zaslon** kako biste je zadržali kao gumb
aplikacije. (IP adresu pronađite pod izbornik Apple → Postavke sustava → Wi-Fi → Detalji.) Ako macOS zatraži dopuštenje za
dolazne veze, kliknite **Dopusti**.

## Zaustavljanje

Koristite gumb **Isključi** u Toolkitu, pokraj Odjava. Najprije pita, jer dok je
Toolkit isključen, ništa ne nadzire kosilicu — nema upozorenja, nema auto-nastavka, nema sigurnosne auto-pauze.

Ponovno ga pokrenite aplikacijom **Lymow Toolkit** na radnoj površini. Ponovno pokretanje Maca također ga
pokreće; isključivanje ga ne onemogućuje.

## Prijava putem Googlea ili Applea

Prijava e-poštom i lozinkom jednostavno radi. **„Prijava putem Googlea“** i **„Prijava putem Applea“** trebaju
preglednik koji će uhvatiti odgovor na prijavu, a `install.sh` to postavlja za vas:

- Izrađuje malu pomoćnu aplikaciju — **„Lymow Sign-In.app“**, koja se izrađuje izravno na vašem Macu tijekom
  instalacije — koja hvata odgovor. Prvi put preglednik traži dopuštenje za otvaranje
  **„Lymow Sign-In“**: dopustite to i označite **Uvijek dopusti** kako vas više nikad ne bi pitao.
  `install.sh` ispisuje `[2b] macOS — Google/Apple sign-in handler registered`.
- Otvaranje nadzorne ploče **s telefona ili drugog računala** također radi: Toolkit
  primjećuje da niste na samom Macu i umjesto toga prikazuje preglednik za prijavu izravno u
  nadzornoj ploči.

Više pojedinosti: **[Prvo pokretanje i prijava](First-Run-and-Sign-In-hr)**.

## Neobavezno: ikona aplikacije za klik

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Otvorite `.dmg` i povucite aplikaciju u Aplikacije.

## Održavanje u radu

Od **v1.44.0** macOS radi kao pozadinska usluga, isto kao Windows i Linux. Pokreće se pri
pokretanju sustava, sam se ponovno pokreće ako stane i ne treba otvoreni prozor Terminala. To je važno
jer **zakazane košnje i sigurnosne zaštite rade samo dok Toolkit radi**.

Prije v1.44.0 radio je samo dok je prozor Terminala bio otvoren i nikad se nije vratio nakon
ponovnog pokretanja, pa je nadzor prestajao bez upozorenja. Ako imate stariju inačicu, ažuriranje to
rješava.

Mac mora ostati budan da bi nastavio nadzirati. Ako vaš prelazi u stanje mirovanja, razmislite o pokretanju na
uvijek uključenom uređaju: Raspberry Pi, NAS ili Home Assistant. Pogledajte
**[Instalacija s Dockerom](Install-Docker-hr)** i
**[Instalacija HA aplikacije (dodatka)](Install-Home-Assistant-hr)**.

Imajte na umu da Toolkit više ne mora biti na istoj mreži kao kosilica — sve osim
besplatnog puta Wi-Fi kamere ide preko oblaka. Pogledajte **[Kartica Daljinski](Remote-Tab-hr)** o tome što
to znači za potrošnju podataka kamere.

## Zahtjevi

Samo macOS i internetska veza. Toolkit treba **Python 3.10 ili noviji** i pomoćni program za kameru **go2rtc**;
`install.sh` ih pronalazi ako ih imate i preuzima ako ih nemate — ništa se ne instalira
za cijeli sustav i nikad se od vas ne traži da išta sami nabavite.

(Apple isporučuje Python 3.9, koji je prestar. Instalacijski program to primjećuje i preuzima podržanu inačicu
u vlastitu mapu umjesto da dira vaš sustav.)

Veza izvan doma treba mali pomoćni program, koji se preuzima na isti način — u pozadini,
a ono što je učinio zapisuje se u `vendor/cloudflared/install.log`. Ako to preuzimanje ne završi,
Toolkit ga sam instalira pri sljedećem pokretanju (v1.46.3 i novije), pa pristup izvan doma nikad nije
nešto zbog čega morate ponovno instalirati. Pogledajte **[Udaljeni pristup i telefon](Remote-Access-and-Phone-hr)**.

Više volite spremnik? Umjesto toga koristite preuzimanje za **[Docker](Install-Docker-hr)**.

## Ažuriranje

Od v1.44.0 Toolkit vam javlja kad izađe nova inačica i može je instalirati za vas —
kartica **Ažuriranja** ili ⚠️ u zaglavlju. Za ručno ažuriranje preuzmite noviju
inačicu `lymow-mac` i ponovno pokrenite `sudo bash install.sh`; ona ponovno koristi vašu prijavu i sigurnosne kopije.
Pogledajte **[Ažuriranje](Updating-hr)**.

## Deinstalacija

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Pokrenite ga iz stvarne instalacijske mape — `/usr/local/lymow-toolkit` ako se instalacijski program premjestio
ondje. Uz datoteke uklanja i pozadinsku uslugu i aplikaciju na radnoj površini.

Pogledajte **[Deinstalacija](Uninstalling-hr)**.
