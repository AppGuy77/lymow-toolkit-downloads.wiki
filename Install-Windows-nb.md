🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt) · [🇨🇳 简体中文](Install-Windows-zh) · [🇵🇱 Polski](Install-Windows-pl) · [🇭🇷 Hrvatski](Install-Windows-hr) · [🇸🇮 Slovenščina](Install-Windows-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Install-Windows-ms) · [🇮🇳 தமிழ்](Install-Windows-ta)

# Installer på Windows

Windows 10 eller 11, 64-bit. Dette er den enkleste installasjonen — én fil, og den setter seg selv opp som en
bakgrunnstjeneste som alltid er på.

## 1. Last ned

Fra **[den nyeste versjonen](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
laster du ned:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi`

`.msi` er installasjonsprogrammet for Windows — det eneste som publiseres. Windows Defender lar det være i fred.
Det eldre `.exe`-installasjonsprogrammet utgis ikke lenger; en eksisterende `.exe`-installasjon går over til `.msi` av
seg selv (se **Oppdatering** nedenfor).

## 2. Installer

Dobbeltklikk på `.msi` og følg instruksjonene. Den trenger administratorrettigheter, fordi den
installerer en Windows-tjeneste.

Dette er hva den faktisk gjør:

| Hva | Hvor |
|---|---|
| Programfiler | `C:\Program Files\Lymow Toolkit` |
| Dataene dine (innlogging, kart, sikkerhetskopier, innstillinger) | `C:\ProgramData\Lymow` |
| Tjenestelogg | `C:\ProgramData\Lymow\logs\service.log` |
| Windows-tjeneste | **`LymowToolkit`** — starter automatisk ved oppstart |
| Brannmur | Innkommende regler for **TCP 8787-8789 og 8792-8799** (dashbordet: 8787, eller neste ledige port) og **UDP + TCP 18788-18799** (WiFi-kamerabildet for nettlesere på andre PC-er i nettverket ditt), slik at telefoner og andre PC-er på WiFi-nettet ditt kan nå det *(v2.9)* |
| Snarveier | Skrivebord: **Lymow Toolkit** (åpner dashbordet). Start-menyen: **Lymow Toolkit** og **Lymow Toolkit — Read Me**. Oppstart-mappen: **Lymow Tray**, så Tray starter når du logger på Windows |

Den har med sin egen Python, `go2rtc` (live kamera) og `cloudflared` — du trenger ikke installere noe annet.

## 3. Åpne det

Dobbeltklikk på snarveien **Lymow Toolkit**, eller gå til:

```
http://localhost:8787
```

Følg deretter **[Første oppstart og innlogging](First-Run-and-Sign-In-nb)**.

Fra **telefonen eller en annen PC** på samme WiFi bruker du i stedet datamaskinens LAN-adresse —
kjør `ipconfig` i PowerShell og bruk **IPv4-adresse**, f.eks. `http://192.168.1.50:8787`.
Se **[Fjerntilgang og telefonen din](Remote-Access-and-Phone-nb)**.

## Ikonet i systemstatusfeltet

**Lymow Tray** er en liten styring i systemstatusfeltet — den starter når du logger på Windows, og lar deg starte,
stoppe og starte tjenesten på nytt, og åpne dashbordet, uten å røre Tjenester-konsollen.
Den er bare et kontrollpanel: **Toolkit fortsetter å kjøre enten Tray er åpen eller ikke**,
fordi selve arbeidet gjøres av tjenesten `LymowToolkit`.

## Hold det i gang

Planlagte klipp, sikkerhetsvaktene og historikkinnsamlingen kjører alle fra denne datamaskinen.
Tjenesten tar seg av det automatisk — den starter ved oppstart og fortsetter å kjøre med **ingen vinduer
åpne og ingen nettleserfaner åpne**. Bare ikke slå av datamaskinen på et tidspunkt du har planlagt
et klipp, og ikke sett den i hvilemodus. (En maskin som sover, starter ikke en tidsplan.)

## Styre tjenesten for hånd

Hvis du noen gang trenger det, i et PowerShell-vindu **med administratorrettigheter**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Loggene ligger i `C:\ProgramData\Lymow\logs\service.log`.

## Oppdatering

Last ned den nyere `.msi` og kjør den — installer rett over den gamle, hvilken som helst versjon over hvilken som helst
annen. Innloggingen, kartene og innstillingene dine i `C:\ProgramData\Lymow` beholdes. Se
**[Oppdatering](Updating-nb)**.

> **Kommer du fra en gammel `.exe`-versjon?** Bare kjør `.msi` (eller trykk **Oppdater nå**, som laster den ned). Den
> tar over den samme `LymowToolkit`-tjenesten og installasjonsmappen og fjerner den gamle `.exe`-oppføringen fra
> Legg til eller fjern programmer; dataene dine beholdes. Du trenger ikke avinstallere først.

## Avinstallering

Innstillinger → Apper → **Lymow Toolkit** → Avinstaller. Se **[Avinstallering](Uninstalling-nb)** —
også hvordan du sletter de lagrede dataene dine, som avinstalleringsprogrammet med vilje lar være i fred.

## Problemer?

- **Siden laster ikke / «kan ikke nå dette nettstedet»** → tjenesten kjører kanskje ikke. Sjekk
  `Get-Service LymowToolkit`, og se **[Feilsøking](Troubleshooting-nb)**.
- **Virker på denne PC-en, men ikke fra telefonen** → brannmur eller feil IP-adresse.
  **[Feilsøking](Troubleshooting-nb)** går gjennom begge.
