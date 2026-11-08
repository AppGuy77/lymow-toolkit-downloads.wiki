🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt) · [🇨🇳 简体中文](Install-macOS-zh) · [🇵🇱 Polski](Install-macOS-pl) · [🇭🇷 Hrvatski](Install-macOS-hr) · [🇸🇮 Slovenščina](Install-macOS-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Install-macOS-ms) · [🇮🇳 தமிழ்](Install-macOS-ta)

# Installer på macOS

Fungerer på både **Apple Silicon** (M-serien / A-serien) og **Intel**-Macer.

## 1. Last ned og pakk ut

Fra **[nyeste utgivelse](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
laster du ned **`lymow-mac-vX.Y.Z.tar.gz`** og pakker den ut (dobbeltklikk, eller kjør `tar xzf` på den). Du
får en `lymow-mac`-mappe.

## 2. Installer

Åpne **Terminal**, gå inn i mappen med `cd`, og kjør:

```bash
sudo bash install.sh
```

### Hvorfor dette trenger `sudo`

Ingen bør gi fra seg administratorrettigheter uten grunn, så her er den nøyaktige grunnen.

macOS har en personvernfunksjon kalt **Lokalt nettverk**-tilgang som hindrer apper i å snakke med andre
enheter på ditt eget nettverk med mindre du godkjenner dem. Klipperens live-kamera er nettopp det:
en direkte forbindelse fra denne Macen til klipperen på Wi-Fi-nettet ditt.

macOS *ber* bare om den godkjenningen for visse typer tilkoblinger, og kameraet er ikke en
av dem. Installert som en vanlig bakgrunnsapp blir Toolkits tilkobling til klipperen
avvist av systemet før den forlater Macen — rapportert som **«No route to host»** — og det
finnes ingenting i Systeminnstillinger å slå på. Kameraet feiler da for alltid på et nettverk som
fungerer helt fint.

Bakgrunnstjenester som installeres med `sudo`, er ikke underlagt den begrensningen. Det er hele
grunnen.

`sudo` brukes **bare** til å installere Toolkit og bakgrunnstjenesten (i `/Library/LaunchDaemons`) og
skrivebordsappen. Å starte Toolkit manuelt fra Terminal krever også `sudo` *(v2.10.4)*. Ingenting sendes noe sted, ingen annen programvare installeres for hele systemet, og
`sudo bash uninstall.sh` fjerner alt sammen.

### Det kan flytte seg selv, og det er med vilje

Hvis du pakket det ut i **Nedlastinger**, **Skrivebord** eller **Dokumenter** — eller, siden v2.10.4, et annet sted i
hjemmemappen din — kopierer installasjonsprogrammet seg selv til `/usr/local/lymow-toolkit` og fortsetter derfra; innloggingen, innstillingene og
kartene dine blir med. macOS hindrer bakgrunnstjenester i å
lese de mappene — selv som root — så et Toolkit installert i en av dem kunne aldri starte. Det sier
fra når det flytter seg. Etterpå ligger den egentlige installasjonen der, og kopien du pakket ut, kan
slettes.

Installasjonsprogrammet laster også ned den lille kamerahjelperen **go2rtc** (trengs for live-kameraet over Wi-Fi) og en støttet
**Python** hvis Macen din ikke har en. Ingenting annet installeres for hele systemet.

## 3. Åpne det

Toolkit **kjører allerede** — det starter ved oppstart og starter seg selv på nytt hvis det stopper, akkurat
som Windows- og Linux-versjonene.

Dobbeltklikk på **Lymow Toolkit** på skrivebordet. Det åpner **http://127.0.0.1:8787**, og starter
tjenesten først hvis den er stoppet. Følg deretter
**[Første oppstart og innlogging](First-Run-and-Sign-In-nb)**.

Fra **iPhone/iPad** på samme Wi-Fi bruker du lenken `http://<your-Mac's-IP>:8787` som
`install.sh` skrev ut, og deretter QR-koden i appen → **Legg til på Hjem-skjermen** for å beholde den som en
appknapp. (Du finner IP-adressen under Apple-menyen → Systeminnstillinger → Wi-Fi → Detaljer.) Hvis macOS spør om å tillate
innkommende tilkoblinger, klikker du **Tillat**.

## Stoppe det

Bruk **Slå av**-knappen i Toolkit, ved siden av Logg ut. Den spør først, fordi mens
Toolkit er av, er det ingenting som passer på klipperen — ingen varsler, ingen autogjenopptak, ingen automatisk sikkerhetspause.

Start det igjen fra **Lymow Toolkit**-appen på skrivebordet. En omstart av Macen starter det også
igjen; å slå det av deaktiverer det ikke.

## Logge inn med Google eller Apple

Innlogging med e-post og passord fungerer uten videre. **«Logg inn med Google»** og **«Logg inn med Apple»** trenger en
nettleser som fanger opp svaret fra innloggingen, og `install.sh` setter det opp for deg:

- Det bygger en liten hjelpeapp — **«Lymow Sign-In.app»**, laget rett på Macen din under
  installasjonen — som fanger opp svaret. Første gang ber nettleseren om tillatelse til å åpne
  **«Lymow Sign-In»**: tillat det, og huk av for **Tillat alltid** så den aldri spør igjen.
  `install.sh` skriver ut `[2b] macOS — Google/Apple sign-in handler registered`.
- Åpner du dashbordet **fra telefonen eller en annen datamaskin**, fungerer det også: Toolkit
  merker at du ikke er på selve Macen og viser innloggingsnettleseren rett inne i
  dashbordet i stedet.

Flere detaljer: **[Første oppstart og innlogging](First-Run-and-Sign-In-nb)**.

## Valgfritt: et klikkbart appikon

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Åpne `.dmg`-filen og dra appen til Programmer.

## Holde det i gang

Fra og med **v1.44.0** kjører Toolkit på macOS som en bakgrunnstjeneste, akkurat som på Windows og Linux. Det starter ved
oppstart, starter seg selv på nytt hvis det stopper, og trenger ikke et åpent Terminal-vindu. Dette er viktig,
fordi **planlagte klipp og sikkerhetsvaktene bare virker mens Toolkit kjører**.

Før v1.44.0 kjørte det bare mens et Terminal-vindu var åpent, og kom aldri tilbake etter en
omstart, så overvåkingen stoppet uten forvarsel. Hvis du er på en eldre versjon, løser en oppdatering
det.

Macen må holde seg våken for å fortsette å passe på. Hvis din går i dvale, bør du vurdere å kjøre det på en
maskin som alltid er på i stedet: en Raspberry Pi, en NAS eller Home Assistant. Se
**[Installer med Docker](Install-Docker-nb)** og
**[Installer HA-appen (tillegget)](Install-Home-Assistant-nb)**.

Merk at Toolkit ikke lenger trenger å være på samme nettverk som klipperen — alt unntatt
den gratis kameraveien over Wi-Fi går gjennom skyen. Se **[Fjernstyring-fanen](Remote-Tab-nb)** for hva
det betyr for kameraets databruk.

## Krav

Bare macOS og en internettforbindelse. Toolkit trenger **Python 3.10 eller nyere** og kamerahjelperen **go2rtc**;
`install.sh` finner dem hvis du har dem, og laster dem ned hvis du ikke har det — ingenting installeres
for hele systemet, og du blir aldri bedt om å gå og hente noe.

(Apple leverer Python 3.9, som er for gammel. Installasjonsprogrammet merker det og laster ned en støttet versjon
til sin egen mappe i stedet for å røre systemet ditt.)

Lenken utenfra trenger en liten hjelper, som lastes ned på samme måte — i bakgrunnen,
med hva den gjorde skrevet til `vendor/cloudflared/install.log`. Hvis den nedlastingen ikke blir ferdig, installerer
Toolkit den selv neste gang det starter (v1.46.3 og nyere), så tilgang utenfra er aldri
noe du må installere på nytt for. Se **[Fjerntilgang og telefonen din](Remote-Access-and-Phone-nb)**.

Foretrekker du en container? Bruk **[Docker](Install-Docker-nb)**-nedlastingen i stedet.

## Oppdatering

Fra og med v1.44.0 sier Toolkit fra når en ny versjon er ute, og kan installere den for deg —
fanen **Oppdateringer**, eller ⚠️ i toppfeltet. For å oppdatere manuelt i stedet laster du ned den nyere
`lymow-mac`-utgivelsen og kjører `sudo bash install.sh` på nytt; den gjenbruker innloggingen og sikkerhetskopiene dine.
Se **[Oppdatering](Updating-nb)**.

## Avinstallering

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Kjør det fra den egentlige installasjonsmappen — `/usr/local/lymow-toolkit` hvis installasjonsprogrammet flyttet seg
dit. Det fjerner bakgrunnstjenesten og skrivebordsappen i tillegg til filene.

Se **[Avinstallering](Uninstalling-nb)**.
