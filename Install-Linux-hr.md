🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt) · [🇨🇳 简体中文](Install-Linux-zh) · [🇵🇱 Polski](Install-Linux-pl) · **🇭🇷 Hrvatski** · [🇸🇮 Slovenščina](Install-Linux-sl) · [🇳🇴 Norsk bokmål](Install-Linux-nb) · [🇲🇾 Bahasa Melayu](Install-Linux-ms) · [🇮🇳 தமிழ்](Install-Linux-ta)

# Instalacija na Linux / Ubuntu / Raspberry Pi

Instalira se kao **pozadinska usluga koja radi 24/7** na Ubuntuu, Debianu, Raspberry Pi OS-u i sličnima.
Radi na Intel/AMD i ARM računalima. Ovo je najbolja postavka za raspoređivanje jer je
takvo računalo obično stalno uključeno.

Više volite spremnik? Umjesto toga koristite **[Docker](Install-Docker-hr)** — ista aplikacija.

## 1. Preuzimanje i raspakiranje

S **[najnovijeg izdanja](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Instalacija

```bash
sudo bash install.sh
```

To je cijela instalacija. Postavlja lokalno Python okruženje, instalira mali pomoćni program za kameru **go2rtc** (potreban za
Wi-Fi kameru uživo), instalira pozadinsku uslugu, otvara vatrozid, po želji preuzima
pomoćni program za udaljeni pristup, a zatim ispisuje vašu **lokalnu poveznicu i QR kod**.

Svaki korak izvješćuje što se stvarno dogodilo — ako se nešto nije moglo instalirati, to i kaže te
prikazuje stvarnu pogrešku umjesto općenite poruke. Poveznica koju ispiše provjerava se prije nego što se
prikaže.

Pomoćni program za udaljeni pristup preuzima se u pozadini kako nikad ne bi mogao zadržati instalaciju, a ono što
je učinio zapisuje se u `vendor/cloudflared/install.log`. Ako to preuzimanje ne završi, Toolkit
sam instalira pomoćni program pri sljedećem pokretanju (v1.46.3 i novije) — ne morate ponovno instalirati.

Sigurno ga je ponovno pokrenuti — idempotentan je, a ponovno pokretanje upravo je način ažuriranja.

## 3. Otvaranje

- Na ovom računalu: **http://127.0.0.1:8787**
- S telefona ili drugog uređaja na istoj Wi-Fi mreži: poveznica `http://<this-ip>:8787` koju je
  `install.sh` ispisao.

Na telefonu upotrijebite **Dodaj na početni zaslon** kako biste je zadržali kao gumb aplikacije. Zatim slijedite
**[Prvo pokretanje i prijava](First-Run-and-Sign-In-hr)**.

## Prijava putem Googlea — računalo s radnom površinom *i* poslužitelj bez zaslona

Prijava e-poštom i lozinkom svugdje radi jednako, bez dodatnih koraka. **„Prijava putem
Googlea“** treba pravi preglednik koji će uhvatiti Googleov odgovor, a `install.sh` postavlja ono što
odgovara vašem slučaju:

- **Ubuntu s radnom površinom** (ovo računalo ima grafičku radnu površinu): registrira rukovatelj prijavom,
  pa se prijava putem Googlea sama dovršava — kliknite, odaberite račun, gotovo. Vidjet ćete
  `[2b] Desktop detected — Google sign-in handler registered`.
  Otvaranje nadzorne ploče s **telefona ili drugog računala** također radi: Toolkit primjećuje da
  gledatelj nije na ovom računalu i prikazuje preglednik za prijavu izravno u nadzornoj ploči.
- **Poslužitelj bez zaslona** (Ubuntu Server, Pi bez radne površine): nema lokalnog preglednika koji bi
  uhvatio odgovor, pa `install.sh` instalira mali preglednik na samom računalu (Chromium), a „Prijava putem
  Googlea“ otvara se **izravno u nadzornoj ploči** — ondje se prijavite i prijava se sama
  dovršava, ništa ne treba kopirati ni lijepiti. Vidjet ćete
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  Ako se Chromium ne može instalirati, vraća se na lijepljenje vraćene adrese — a
  **prijava e-poštom i lozinkom sve to zaobilazi** na poslužitelju.

## Usluga

Instalacijski program izrađuje systemd uslugu koja se pokreće pri pokretanju sustava i ponovno pokreće nakon pada:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Ostavite je da radi.** Zakazane košnje, sigurnosne zaštite i bilježenje povijesti pokreću se s
ovog računala — kartica preglednika ne mora biti otvorena, ali usluga mora raditi.

## Mogućnosti

| Varijabla | Učinak |
|---|---|
| `LYMOW_PORT=8791` | Mijenja port na kojem sluša — pravilo vatrozida, ispisana poveznica i usluga to prate |
| `LYMOW_NO_REMOTE=1` | Preskače preuzimanje pomoćnog programa za udaljeni pristup tijekom instalacije |

Na primjer: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Ažuriranje

Od **v1.44.0** Toolkit vam javlja kad izađe nova inačica i može je instalirati umjesto vas —
kartica **Ažuriranja** ili ⚠️ u zaglavlju. Za ručno ažuriranje preuzmite novije
izdanje, raspakirajte ga preko stare mape ili pokraj nje i ponovno pokrenite `sudo bash install.sh`. Zadržava
vašu prijavu i sigurnosne kopije. Pogledajte **[Ažuriranje](Updating-hr)**.

## Zaustavljanje

Koristite gumb **Isključi** u Toolkitu, pokraj Odjava. Najprije pita, jer dok je
Toolkit isključen, ništa ne nadzire kosilicu.

Na poslužitelju bez zaslona imajte na umu da će vam za ponovno pokretanje trebati pristup terminalu ili SSH-u:

```bash
sudo systemctl start lymow
```

Ponovno pokretanje računala također ga pokreće — isključivanje ne onemogućuje uslugu.

## Deinstalacija

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Pogledajte **[Deinstalacija](Uninstalling-hr)**.

## Problemi?

- **Dostupno na `localhost`, ali odbijeno s drugih uređaja** → vatrozid. Provjerite
  `sudo ufw status verbose`; ako 8787 nije dopušten:
  ```bash
  sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload
  ```
  (*v2.9:* nadzorna ploča je na 8787 ili na sljedećem slobodnom portu ako je 8787 zauzet — 8790 i 8791 ostavljeni su za Lymow Remote;
  18788-18799, UDP + TCP, prenosi sliku WiFi kamere preglednicima na drugim računalima vaše mreže. Instalacijski program
  ih otvara za vas.)
- **Uopće nije dostupno** → provjerite `sudo systemctl status lymow` i
  `sudo journalctl -u lymow -n 50`.

Više u vodiču **[Rješavanje problema](Troubleshooting-hr)**.
