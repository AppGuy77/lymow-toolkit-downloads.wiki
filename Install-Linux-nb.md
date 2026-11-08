🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt) · [🇨🇳 简体中文](Install-Linux-zh) · [🇵🇱 Polski](Install-Linux-pl) · [🇭🇷 Hrvatski](Install-Linux-hr) · [🇸🇮 Slovenščina](Install-Linux-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Install-Linux-ms) · [🇮🇳 தமிழ்](Install-Linux-ta)

# Installer på Linux / Ubuntu / Raspberry Pi

Installeres som en **bakgrunnstjeneste døgnet rundt** på Ubuntu, Debian, Raspberry Pi OS og lignende.
Virker på Intel/AMD- og ARM-maskiner. Dette er det beste oppsettet for planlegging, fordi
maskinen vanligvis alltid er på.

Foretrekker du en container? Bruk **[Docker](Install-Docker-nb)** i stedet — samme program.

## 1. Last ned og pakk ut

Fra **[den nyeste versjonen](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Installer

```bash
sudo bash install.sh
```

Det er hele installasjonen. Den setter opp et lokalt Python-miljø, installerer den lille kamerahjelperen **go2rtc** (som trengs for
live WiFi-kamera), installerer bakgrunnstjenesten, åpner brannmuren, henter eventuelt
hjelperen for fjerntilgang, og skriver deretter ut **den lokale lenken og en QR-kode**.

Hvert trinn melder hva som faktisk skjedde — hvis noe ikke kunne installeres, sier det fra, og
viser den virkelige feilen i stedet for en generell melding. Lenken den skriver ut, blir sjekket før den
vises.

Hjelperen for fjerntilgang lastes ned i bakgrunnen, så den aldri kan holde igjen installasjonen, og hva
den gjorde, skrives til `vendor/cloudflared/install.log`. Hvis den nedlastingen ikke blir ferdig, installerer Toolkit
hjelperen selv neste gang den starter (v1.46.3 og nyere) — du trenger ikke installere på nytt.

Det er trygt å kjøre den på nytt — den er idempotent, og å kjøre den på nytt er nettopp slik du oppdaterer.

## 3. Åpne det

- På denne maskinen: **http://127.0.0.1:8787**
- Fra en telefon eller en annen enhet på samme WiFi: lenken `http://<this-ip>:8787` som
  `install.sh` skrev ut.

På telefonen bruker du **Legg til på Hjem-skjermen** for å ha den som en appknapp. Følg deretter
**[Første oppstart og innlogging](First-Run-and-Sign-In-nb)**.

## Logge inn med Google — skrivebord *og* server uten skjerm

Innlogging med e-post/passord virker likt overalt, uten ekstra trinn. **«Logg inn med
Google»** trenger en ekte nettleser for å fange opp svaret fra Google, og `install.sh` setter opp det
tilfellet som gjelder deg:

- **Ubuntu-skrivebord** (denne maskinen har et grafisk skrivebord): den registrerer en innloggingsbehandler,
  så Google-innloggingen blir ferdig av seg selv — klikk, velg kontoen din, ferdig. Du ser
  `[2b] Desktop detected — Google sign-in handler registered`.
  Å åpne dashbordet fra **telefonen eller en annen PC** virker også: Toolkit merker at
  den som ser på, ikke er på denne maskinen, og viser innloggingsnettleseren rett inne i dashbordet.
- **Server uten skjerm** (Ubuntu Server, en Pi uten skrivebord): det finnes ingen lokal nettleser som kan
  fange opp svaret, så `install.sh` installerer en liten nettleser på maskinen (Chromium), og «Logg inn
  med Google» åpnes **rett inne i dashbordet** — du logger inn der, og det blir ferdig av
  seg selv, ingenting å kopiere eller lime inn. Du ser
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  Hvis Chromium ikke kan installeres, faller den tilbake til å lime inn adressen som kommer tilbake — og
  **innlogging med e-post/passord unngår alt dette** på en server.

## Tjenesten

Installasjonsprogrammet oppretter en systemd-tjeneste som starter ved oppstart og startes på nytt ved feil:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**La det kjøre.** Planlagte klipp, sikkerhetsvaktene og historikkinnsamlingen starter alle fra
denne maskinen — nettleserfanen trenger ikke være åpen, men tjenesten må kjøre.

## Valg

| Variabel | Virkning |
|---|---|
| `LYMOW_PORT=8791` | Endrer porten den lytter på — brannmurregelen, den utskrevne lenken og tjenesten følger alle med |
| `LYMOW_NO_REMOTE=1` | Hopper over nedlastingen av hjelperen for fjerntilgang under installasjonen |

For eksempel: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Oppdatering

Fra **v1.44.0** sier Toolkit fra når en ny versjon er ute, og kan installere den for deg —
fanen **Oppdateringer**, eller ⚠️ i toppfeltet. Vil du heller oppdatere for hånd, laster du ned den nyere
versjonen, pakker den ut over/ved siden av den gamle mappen og kjører `sudo bash install.sh` igjen. Den gjenbruker
innloggingen og sikkerhetskopiene dine. Se **[Oppdatering](Updating-nb)**.

## Stoppe det

Bruk knappen **Slå av** i Toolkit, ved siden av Logg ut. Den spør først, fordi mens
Toolkit er av, er det ingenting som passer på klipperen.

På en server uten skjerm må du huske at du trenger terminal- eller SSH-tilgang for å starte den igjen:

```bash
sudo systemctl start lymow
```

Å starte maskinen på nytt starter den også igjen — å slå av deaktiverer ikke tjenesten.

## Avinstallering

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Se **[Avinstallering](Uninstalling-nb)**.

## Problemer?

- **Kan nås på `localhost`, men avvises fra andre enheter** → brannmur. Sjekk
  `sudo ufw status verbose`; hvis 8787 ikke er tillatt:
  ```bash
  sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload
  ```
  (*v2.9:* dashbordet er på 8787, eller neste ledige port hvis 8787 er opptatt — 8790 og 8791 holdes av til Lymow Remote;
  18788-18799, UDP + TCP, fører WiFi-kamerabildet til nettlesere på andre PC-er i nettverket ditt. Installasjonsprogrammet åpner
  disse for deg.)
- **Kan ikke nås i det hele tatt** → sjekk `sudo systemctl status lymow` og
  `sudo journalctl -u lymow -n 50`.

Mer i **[Feilsøking](Troubleshooting-nb)**.
