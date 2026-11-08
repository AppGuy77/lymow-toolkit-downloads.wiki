🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · [🇨🇳 简体中文](Updating-zh) · [🇵🇱 Polski](Updating-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Updating-sl) · [🇳🇴 Norsk bokmål](Updating-nb) · [🇲🇾 Bahasa Melayu](Updating-ms) · [🇮🇳 தமிழ்](Updating-ta)

# Ažuriranje

Od **v1.44.0** Toolkit vam javlja kad izađe nova verzija, a na Windowsima, macOS-u i
Linuxu može je instalirati umjesto vas. Docker i Home Assistant prikazuju obavijest i ažuriraju se
kao i dosad.

**Vaši se podaci uvijek čuvaju.** Prijava, sigurnosne kopije karata, postavke, povijest, toplinske karte i
oznaka pokošene površine preživljavaju svako ažuriranje na svakoj platformi. Nikad se ne morate ponovno prijavljivati niti
ponovno izrađivati rasporede.

Pogledajte **[Povijest izdanja](Release-History)** da biste vidjeli što se promijenilo u svakoj verziji.

## Prelazak s v2 Beta

v2.7.0 je posljednja verzija na beta kanalu, koji se zatvara dva tjedna nakon njezina izdavanja. Instalacija na Windowsima, Linuxu ili macOS-u
koja je preuzela ažuriranje v2.7.0 od tada sama prati službena izdanja — ne morate ništa raditi. Dodatak za Home
Assistant i Docker ne mogu se sami prebaciti: redak „Prijeđite na službeni repozitorij” ispod
zaglavlja ostaje dok se instalacija ne pokreće iz službenog repozitorija ili slike. Pogledajte [Beta](Beta-hr) za ta dva koraka.
Vaši se podaci čuvaju u oba slučaja.

## Obavijest o ažuriranju

Kad je dostupna nova verzija, u zaglavlju nakon **☕ Doniraj** pojavljuje se trepćući **⚠️**.
Kliknite ga da biste vidjeli što se promijenilo, a zatim **Ažuriraj sada** (Windows, macOS, Linux).

Prikazuje se čak i kad je kosilica izvan mreže ili nijedna kosilica nije povezana *(v2.8.4)*: Toolkit provjerava kad se stranica otvori,
kad se ponovno poveže i kad joj se vratite (najviše jednom na sat), uz raspored koji odaberete na kartici
Ažuriranja. Prikaz obavijesti ništa ne instalira — odlučujete vi, ili automatska ažuriranja ako ste ih uključili.

Vidjet ćete kako se zaustavlja, instalira i ponovno pokreće — stranica se sama ponovno učita kad završi. Traje
otprilike minutu.

**Nikad se ne ažurira dok kosilica radi.** Ako **bilo koja** kosilica na računu kosi, pauzirana je,
pristaje na stanicu ili se vraća na nju, ažuriranje čeka dok sve ne budu na stanici ili u mirovanju — od v2.8.1 to vrijedi za svaku kosilicu,
ne samo za onu na zaslonu. Automatsko ažuriranje koje bi se izvelo tijekom košnje odgađa se, a ne
preskače. Na Linuxu i macOS-u ažuriranje instalira pakete nove verzije prije nego što zamijeni ijednu datoteku
(v2.8.1); ako to ne uspije, zaustavlja se uz navedeni razlog, a stara verzija nastavlja raditi.

## Kartica Ažuriranja

Od **v2.7.1** Ažuriranja su **zasebna kartica**, pokraj kartica Pregled, Daljinski i Postavke, umjesto
odjeljka unutar Postavki — pa ih je lako pronaći. Sve u nastavku nalazi se na toj kartici.

| Postavka | Što radi |
|---|---|
| **Provjeri ažuriranja** (padajući izbornik) | Koliko često provjeravati: svaka 4 ili 12 sati, dnevno, tjedno, mjesečno — ili nikad |
| **Provjeri ažuriranja** (gumb) | Provjerava odmah, umjesto čekanja sljedeće zakazane provjere |
| **Automatski instaliraj ažuriranja** | Instalira u vrijeme koje odaberete. **v2.8.1 ga jednom uključuje za svaku instalaciju**, uz obavijest — isključite ga ovdje i ostaje isključen |
| **Instaliraj u** | Doba dana za automatske instalacije — odaberite vrijeme kad je kosilica obično na stanici |
| **Verzija za vraćanje** | Vraćanje na raniju verziju |

**„Instaliraj u” koristi [vremensku zonu Toolkita](Settings-Tab-hr), a ne sat računala na kojem
radi.** Prije v1.45.0 koristio je sat domaćina, pa je „3:00” na NAS-u ili poslužitelju postavljenom na UTC značilo
nešto sasvim drugo. Najprije postavite zonu.

Nude se samo prava izdanja. Testne verzije (verzije `-inc`) nikad se ne oglašavaju.

## Vraćanje prethodne verzije

**Ažuriranja → Verzija za vraćanje** instalira raniju verziju.

**Vratiti se može samo na v1.44.0 i novije.** Ranija izdanja nemaju ugrađen program za ažuriranje, pa
bi vas povratak na neko od njih ostavio bez načina da ponovno ažurirate osim ručnim ponovnim preuzimanjem.
Birač ih neće ponuditi.

Popis je prazan dok nemate verziju na koju se možete vratiti — to je normalno na novoj instalaciji, a
stranica to i kaže umjesto da sakrije opciju.

Vraćanje unatrag rizičnije je od ažuriranja unaprijed: novija verzija može pročitati starije postavke, ali
starija verzija nikad nije vidjela ništa novije. Vratite se samo ako vam je nova verzija doista
stvorila problem.

## Windows

Upotrijebite **Ažuriraj sada** ili preuzmite noviji **`.msi`** i pokrenite ga. Instalira se izravno preko
postojeće — bilo koja verzija preko bilo koje druge — i sam za sobom počisti. Usluga se sama ponovno pokreće,
a ikona u traci vraća se.

Prelazite sa stare **`.exe`** instalacije? Upotrijebite **Ažuriraj sada** ili pokrenite `.msi` — preuzima istu uslugu i
instalacijsku mapu te uklanja stari `.exe` unos iz Dodaj/ukloni programe. Nije potrebno najprije deinstalirati.

**Prostor na disku.** Do v1.46.1 svako računalo koje se ikad ažuriralo čuvalo je instalacijski program koji je zadnji put koristilo —
oko **143 MB**, zajedno sa zapisnikom instalacije — i ništa ga nikad nije uklonilo. Od v1.46.2 oba se
brišu čim ažuriranje završi, a sve što je već ostalo na vašem računalu počisti se pri
sljedećem pokretanju. Neuspjelo ažuriranje čuva svoj instalacijski program i zapisnik tjedan dana kako bi se kvar još uvijek mogao
dijagnosticirati. Veličina prikazana u **Dodaj ili ukloni programe** sada je također točna; prije je bila prikazivana
znatno većom od stvarno instaliranog.

## macOS

Upotrijebite **Ažuriraj sada**. Da biste umjesto toga ažurirali ručno, preuzmite noviju verziju `lymow-mac` i pokrenite:

```bash
sudo bash install.sh
```

`sudo` je potreban od v1.44.0 — zašto, pogledajte u **[Instalacija na macOS](Install-macOS-hr)**.

## Linux / Ubuntu / Raspberry Pi

Upotrijebite **Ažuriraj sada** ili preuzmite noviju verziju `lymow-ubuntu`, raspakirajte je i ponovno pokrenite:

```bash
sudo bash install.sh
```

Postupak je idempotentan — ponovno koristi vašu prijavu i sigurnosne kopije, ažurira aplikaciju i ponovno pokreće uslugu.

## Docker

Toolkit prikazuje obavijest, ali spremnik ne može sam sebe zamijeniti — za to bi trebao pristup
Docker socketu, što na domaćinu znači root. **Za automatska ažuriranja** kartica Ažuriranja ima
**Uključi automatska ažuriranja** s numeriranim koracima i gumbima Kopiraj *(v2.8.1)*: blok za compose za
održavani fork Watchtowera (`nickfedor/watchtower`) koji ažurira samo spremnik `lymow-toolkit` u 3:00
po vašoj vremenskoj zoni. Inače ga ažurirajte na uobičajen način:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

`docker image prune -f` uklanja slike starih verzija koje više ništa ne koristi — mnoge Docker instalacije inače čuvaju svaku
staru verziju. Zapisnik samog spremnika compose datoteke ograničavaju na 3 × 10 MB *(v2.8.3)*.

### Ažuriranje s verzije starije od v1.44.0 — napravite to jednom

Starije instalacije **grade sliku na vašem računalu** umjesto da preuzmu gotovu, pa
`docker compose pull` za njih ne radi ništa, a svako se ažuriranje gradi ispočetka.

Zamijenite svoj `docker-compose.yml` onim iz novog preuzimanja `lymow-docker` ili sami promijenite
redak za izgradnju:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

Zatim `docker compose pull && docker compose up -d`. Od tada su ažuriranja samo preuzimanje.
Vaša mapa `./data` — prijava, postavke, sigurnosne kopije karata — ostaje netaknuta.

**Za automatsko ažuriranje** pokrenite uz njega [Watchtower](https://hub.docker.com/r/nickfedor/watchtower) (održavani fork koji koristi kartica Ažuriranja):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

Ništa od ovoga ne dira vašu mapu `./data`.

## Home Assistant

Home Assistant prikazuje gumb **Ažuriraj** na stranici dodatka kad izađe nova verzija. Kliknite
ga — to je cijeli postupak.

**Za automatsko ažuriranje** uključite **Automatsko ažuriranje** (Auto update) na istoj stranici dodatka. **Watchdog**,
pokraj njega, ponovno pokreće dodatak ako se ikad zaustavi — vrijedi ga imati uključenog za kosilicu koju nadzirete.
**v2.8.1 jednom uključuje oba** za dodatak (Home Assistant to potvrđuje), a kartica Ažuriranja u Toolkitu
prikazuje oba prekidača.

Ažuriranjima dodataka upravlja Supervisor, koji ih već zna sigurno izvesti, pa ih Toolkit
ne pokušava izvesti sam.

## Kako znam koju verziju imam?

Prikazana je u zaglavlju nadzorne ploče. Ako ikad piše **0.0.0**, nešto je pošlo po zlu s
instalacijom — javite to u [prijavi pogreške](Reporting-Bugs-and-Security-hr).

## Trebam li ažurirati?

Općenito da — većina izdanja ispravlja pogreške na koje su ljudi naišli u praksi, a
[popis promjena](Release-History) napisan je jednostavnim jezikom pa možete vidjeti tiče li se ispravak
vas. Za prijave pogrešaka i sigurnosne ispravke podržana je samo najnovija verzija.
