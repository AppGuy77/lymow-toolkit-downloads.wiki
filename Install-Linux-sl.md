🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt) · [🇨🇳 简体中文](Install-Linux-zh) · [🇵🇱 Polski](Install-Linux-pl) · [🇭🇷 Hrvatski](Install-Linux-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Install-Linux-nb) · [🇲🇾 Bahasa Melayu](Install-Linux-ms) · [🇮🇳 தமிழ்](Install-Linux-ta)

# Namestitev na Linux / Ubuntu / Raspberry Pi

Namesti se kot **storitev v ozadju, ki teče 24/7**, na Ubuntu, Debian, Raspberry Pi OS in podobnih sistemih.
Deluje na računalnikih Intel/AMD in ARM. To je najboljša postavitev za načrtovanje, ker je
računalnik običajno vedno prižgan.

Imate raje vsebnik? Namesto tega uporabite **[Docker](Install-Docker-sl)** — ista aplikacija.

## 1. Prenesite in razpakirajte

Iz **[najnovejše izdaje](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Namestitev

```bash
sudo bash install.sh
```

To je vsa namestitev. Pripravi lokalno okolje Python, namesti majhen pomočnik za kamero **go2rtc** (potreben za
kamero v živo prek Wi-Fi), namesti storitev v ozadju, odpre požarni zid, po želji prenese
pomočnik za oddaljeni dostop in nato izpiše vašo **lokalno povezavo in kodo QR**.

Vsak korak sporoči, kaj se je dejansko zgodilo — če česa ni bilo mogoče namestiti, to pove in
prikaže pravo napako namesto splošnega sporočila. Izpisana povezava je preverjena, preden je
prikazana.

Pomočnik za oddaljeni dostop se prenaša v ozadju, zato nikoli ne more zadržati namestitve, kaj je
naredil, pa je zapisano v `vendor/cloudflared/install.log`. Če se ta prenos ne konča, Toolkit
pomočnika namesti sam ob naslednjem zagonu (v1.46.3 in novejše) — ponovna namestitev ni potrebna.

Ponovni zagon je varen — je idempotenten, in prav s ponovnim zagonom posodobite.

## 3. Odprite ga

- Na tem računalniku: **http://127.0.0.1:8787**
- S telefona ali druge naprave v istem Wi-Fi: povezava `http://<this-ip>:8787`, ki jo je
  izpisal `install.sh`.

Na telefonu uporabite **Dodaj na začetni zaslon**, da ga ohranite kot gumb aplikacije. Nato sledite navodilom
**[Prvi zagon in prijava](First-Run-and-Sign-In-sl)**.

## Prijava z Googlom — namizje *in* strežnik brez zaslona

Prijava z e-pošto/geslom deluje povsod enako, brez dodatnih korakov. **»Prijava z
Googlom«** potrebuje pravi brskalnik, ki ujame Googlov odgovor, in `install.sh` pripravi tisto,
kar velja za vas:

- **Namizje Ubuntu** (ta računalnik ima grafično namizje): registrira obravnavo prijave,
  zato se prijava z Googlom zaključi sama — kliknite, izberite račun, končano. Videli boste
  `[2b] Desktop detected — Google sign-in handler registered`.
  Odpiranje nadzorne plošče s **telefona ali drugega računalnika** prav tako deluje: Toolkit opazi, da
  gledalec ni na tem računalniku, in prikaže brskalnik za prijavo kar v nadzorni plošči.
- **Strežnik brez zaslona** (Ubuntu Server, Pi brez namizja): ni lokalnega brskalnika, ki bi
  ujel odgovor, zato `install.sh` namesti majhen brskalnik na samem računalniku (Chromium) in »Prijava
  z Googlom« se odpre **kar v nadzorni plošči** — tam se prijavite in se zaključi
  sama, ničesar ni treba kopirati ali lepiti. Videli boste
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  Če Chromiuma ni mogoče namestiti, se vrne k lepljenju vrnjenega naslova — in
  **prijava z e-pošto/geslom se na strežniku vsemu temu izogne**.

## Storitev

Namestitveni program ustvari storitev systemd, ki se zažene ob zagonu sistema in se ob napaki znova zažene:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Pustite ga delovati.** Načrtovane košnje, varovala in beleženje zgodovine se sprožajo s
tega računalnika — zavihek brskalnika ne rabi biti odprt, storitev pa mora teči.

## Možnosti

| Spremenljivka | Učinek |
|---|---|
| `LYMOW_PORT=8791` | Spremeni vrata, na katerih posluša — pravilo požarnega zidu, izpisana povezava in storitev se vsi prilagodijo |
| `LYMOW_NO_REMOTE=1` | Med namestitvijo preskoči prenos pomočnika za oddaljeni dostop |

Na primer: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Posodabljanje

Od **v1.44.0** vam Toolkit sporoči, ko izide nova različica, in jo lahko namesti namesto vas —
zavihek **Posodobitve** ali ⚠️ v glavi. Če želite posodobiti ročno, prenesite novejšo
izdajo, jo razpakirajte čez staro mapo ali poleg nje in znova zaženite `sudo bash install.sh`. Ponovno uporabi
vašo prijavo in varnostne kopije. Glejte **[Posodabljanje](Updating-sl)**.

## Zaustavitev

Uporabite gumb **Zaustavi** v Toolkitu, poleg gumba Odjava. Najprej vas vpraša, ker medtem ko je
Toolkit izklopljen, kosilnice nič ne nadzoruje.

Na strežniku brez zaslona ne pozabite, da boste za ponovni zagon potrebovali terminal ali dostop SSH:

```bash
sudo systemctl start lymow
```

Tudi ponovni zagon računalnika ga znova zažene — zaustavitev storitve ne onemogoči.

## Odstranjevanje

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Glejte **[Odstranjevanje](Uninstalling-sl)**.

## Težave?

- **Dosegljiv na `localhost`, z drugih naprav pa zavrnjen** → požarni zid. Preverite
  `sudo ufw status verbose`; če 8787 ni dovoljen:
  ```bash
  sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload
  ```
  (*v2.9:* nadzorna plošča je na 8787 ali na naslednjih prostih vratih, če je 8787 zaseden — 8790 in 8791 sta pridržana za Lymow Remote;
  18788-18799, UDP + TCP, prenaša sliko kamere prek WiFi do brskalnikov na drugih računalnikih v vašem omrežju. Namestitveni program
  jih odpre namesto vas.)
- **Sploh ni dosegljiv** → preverite `sudo systemctl status lymow` in
  `sudo journalctl -u lymow -n 50`.

Več v **[Odpravljanje težav](Troubleshooting-sl)**.
