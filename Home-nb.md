🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt) · [🇨🇳 简体中文](Home-zh) · [🇵🇱 Polski](Home-pl) · [🇭🇷 Hrvatski](Home-hr) · [🇸🇮 Slovenščina](Home-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Home-ms) · [🇮🇳 தமிழ்](Home-ta)

# Lymow Toolkit-wiki

Et gratis tilleggsdashbord for robotklipperen **Lymow One**. Du kjører det på din egen
datamaskin, logger inn med **din egen Lymow-konto**, og det styrer den ekte klipperen din — og i tillegg
gjør det en hel haug ting den offisielle appen ikke kan: en ekte planlegger, en kalender over klippehistorikken, et
friskhetskart per sone, varmekart for RTK og radioforbindelsen, og sikkerhetsvakter som pauser og
gjenoppretter klipperen av seg selv.

> **Uavhengig fellesskapsprosjekt — ikke tilknyttet, godkjent eller støttet av Lymow.**
> «Lymow» og «Lymow One» brukes bare for å beskrive hva det virker sammen med.

**[⬇️ Last ned den nyeste versjonen](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**

---

## ⚠️ Før du begynner

Denne programvaren styrer en **ekte maskin med roterende kniver**, og den leveres **uten
noen garanti**. Les **[Sikkerhet og ansvarsfraskrivelse](Safety-and-Disclaimer-nb)** — den er kort.

---

## Kom i gang på 5 minutter

1. **Installer det** — velg plattformen din nedenfor.
2. **Åpne dashbordet** i en nettleser, vanligvis `http://localhost:8787` (eller
   `http://<that-computer's-IP>:8787` fra telefonen).
3. **Angi et dashbordpassord**, og **logg deretter inn med Lymow-kontoen din** — samme e-post og
   passord (eller Google-konto) som du bruker i den offisielle Lymow-appen.
4. **La det kjøre.** Planlegging, sikkerhetsvaktene og historikkinnsamlingen kjører alle *fra datamaskinen
   din*. Nettleserfanen trenger **ikke** å være åpen — men programmet må
   kjøre. Alle installasjonsprogrammene kan sette det opp som en bakgrunnstjeneste som alltid er på.

Full gjennomgang: **[Første oppstart og innlogging](First-Run-and-Sign-In-nb)**

---

## Installasjonsveiledninger

| Plattform | Veiledning | Det du laster ned |
|---|---|---|
| 🪟 **Windows 10/11** | **[Installer på Windows](Install-Windows-nb)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel eller Apple Silicon) | **[Installer på macOS](Install-macOS-nb)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Installer på Linux](Install-Linux-nb)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (alle OS, NAS, Pi) | **[Installer med Docker](Install-Docker-nb)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[Installer HA-appen (tillegget)](Install-Home-Assistant-nb)** | Repository i appbutikken |
| 🌐 **På nett** (ingen datamaskin som står på) | **[Kjør Toolkit på nett (Northflank)](Install-Northflank-nb)** | Northflank-mal |

Også: **[Oppdatering](Updating-nb)** · **[Avinstallering](Uninstalling-nb)**

---

## Flåtemodus (v2)

Kjør to eller flere klippere som én: **[Flåtemodus](Fleet-Mode-nb)** — steder, flåtekartet, flåtekontrollene,
faner per klipper, flåtekalenderen, kamerarutenettet og innstillinger som sendes til alle.

## Slik bruker du det — de seks fanene

Dashbordet har seks faner. Hver har sin egen side her:

| Fane | Hva den inneholder |
|---|---|
| 📊 **[Oversikt](Overview-Tab-nb)** | Live status, kartet, overlegg og kontrollene Klipp / Pause / Til ladestasjon |
| 📷 **[Fjernstyring](Remote-Tab-nb)** | Live kamera, kjør den selv, knivrotasjon, lys, kamerakobling via WiFi / 4G, Rediger kart |
| 🗓️ **[Kalender og planlegging](Calendar-and-Scheduling-nb)** | Kalender over klippehistorikken, friskhet og planleggeren |
| 📜 **[Avanserte data](Advanced-Data-Tab-nb)** | Hendelseslogg, diagnostikk, RTK-logger, eksport |
| ⚙️ **[Innstillinger](Settings-Tab-nb)** | Sikkerhetsvakter, kartsikkerhetskopier, konto, nattlys, **tidssone**, enheter, fjerntilgang |
| ⬆️ **[Oppdateringer](Updating-nb)** | Se etter oppdateringer, automatiske oppdateringer, rull tilbake |

## Gå dypere

- **[Klippeinnstillinger forklart](Cutting-Settings-Explained-nb)** — høyde, hastighet, mønster, klipperekkefølge,
  avstand, og den ene regelen som avgjør om en innstilling gjelder per sone eller globalt.
- **[Kart, soner og sikkerhetskopier](Maps-Zones-and-Backups-nb)** — gi soner nye navn, klipp på tvers av to kart,
  ta sikkerhetskopi og gjenopprett, kopier et kart til en annen klipper.
- **[RTK- og forbindelsesvarmekart](RTK-and-Link-Heat-Maps-nb)** — finn døde soner, plasser RTK-basen din,
  og fang opp tilfeldige brudd automatisk.
- **[Sikkerhetsvakter og automatisk gjenoppretting](Safety-Guards-and-Auto-Recovery-nb)** — hva som pauser
  klipperen, hva som fjerner feil for deg, og hva den med vilje ikke gjør.
- **[Fjerntilgang og telefonen din](Remote-Access-and-Phone-nb)** — den permanente lenken, QR-koden,
  og hvordan du legger den til på Hjem-skjermen som en app.

## 📖 Innebygd ordliste

Hvert begrep i appen er forklart **inne i appen** — trykk på **📖** ved siden av versjonsnummeret. Den er gruppert etter
fane, søkbar, skriver ut hver forkortelse, forklarer hva valgene i hver innstilling gjør, og dekker
alle 152 feil- og advarselskoder fra klipperen. Den åpnes på den fanen du allerede ser på.

## Når noe er galt

- **[Push-varsler](Push-Notifications-nb)** — varsler på låseskjermen uten app og uten Home Assistant, gjennom telefonens egen nettleser
- **[Feilsøking](Troubleshooting-nb)** — start her.
- **[FAQ](FAQ-nb)** — spørsmålene som dukker opp oftest.
- **[Melde feil og sikkerhetsproblemer](Reporting-Bugs-and-Security-nb)** — hvordan du rapporterer, og
  hva du aldri skal lime inn offentlig.
- **[Versjonshistorikk](Release-History)** — hva som er endret, nyeste først.

---

## ☕ Donasjoner

Hvis Toolkit er nyttig for deg, kan du støtte utviklingen på
**<https://ko-fi.com/lymow_toolkit>**.

Det er gratis og vil alltid være det — donasjoner settes pris på, men forventes aldri.

## Fellesskap

👉 **Facebook-gruppe:** https://www.facebook.com/share/g/1Jc7YfPStf/

Spørsmål, idéer til funksjoner og «har dette skjedd med deg også?» hører alle hjemme der. Feilrapporter er
bedre som [issues](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose).

## Takk

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — Home Assistant-integrasjonen
for Lymow One, som hjalp dette prosjektet i gang. En stor takk til det prosjektet og forfatterne bak det.
