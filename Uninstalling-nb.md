🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt) · [🇨🇳 简体中文](Uninstalling-zh) · [🇵🇱 Polski](Uninstalling-pl) · [🇭🇷 Hrvatski](Uninstalling-hr) · [🇸🇮 Slovenščina](Uninstalling-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Uninstalling-ms) · [🇮🇳 தமிழ்](Uninstalling-ta)

# Avinstallering

Alle plattformer skiller mellom **å fjerne programmet** og **å slette dataene dine** (innlogging,
kartsikkerhetskopier, innstillinger, historikk). Å fjerne programmet lar dataene dine være i fred med vilje, slik at en
ny installasjon fortsetter der du slapp. Å slette dataene er et bevisst, eget steg — og
det kan **ikke angres**.

> **Å avinstallere Toolkit rører ikke klipperen din.** Kartene, sonene og klipperens egne
> innstillinger ligger på klipperen og i Lymow-kontoen din. Tidsplaner du har laget *i Toolkit*
> slutter å starte, fordi de kjører fra datamaskinen din — men tidsplaner du har laget i den offisielle
> Lymow-appen påvirkes ikke.

## Windows

1. Innstillinger → **Apper** → **Lymow Toolkit** → **Avinstaller**.

Det stopper og fjerner `LymowToolkit`-tjenesten, programfilene, snarveiene og
brannmurregelen.

2. For også å slette dataene dine — **kan ikke angres**:

```
C:\ProgramData\Lymow
```

Slett den mappen. Avinstalleringsprogrammet beholder den med vilje.

## macOS

Fra **v1.44.0** installerer macOS en bakgrunnstjeneste og en skrivebordsapp, så avinstallering krever
`sudo` — og må kjøres fra den **ekte installasjonsmappen**, som er `/usr/local/lymow-toolkit` hvis
installasjonsprogrammet flyttet seg dit under installasjonen.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Slett deretter selve installasjonsmappen.

Hopper du over `uninstall.sh`, blir bakgrunnstjenesten liggende: den er satt opp til å starte seg selv på nytt, så
den ville fortsette å starte ved hver oppstart fra en mappe du har slettet.

På **eldre versjoner** (før v1.44.0) fantes det ingen tjeneste — `bash uninstall.sh` uten `sudo`
var nok, og du slettet bare `lymow-mac`-mappen.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Fjern deretter `lymow-ubuntu`-mappen hvis du vil ha den helt bort.

## Docker

Stopp og fjern containeren og bildene den bygde:

```bash
docker compose down --rmi all
```

**`./data`**-mappen din blir ikke rørt av det. For også å slette lagret innlogging, kart og
innstillinger — **kan ikke angres**, og `docker compose down` gjør det med vilje *ikke* for deg:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

For helt blanke ark kan du også tømme hurtigbufrede byggelag:

```bash
docker builder prune
```

## Home Assistant

På appsiden for Lymow Toolkit klikker du **Avinstaller**. Det fjerner appen og dataene dens samtidig.

For også å slutte å følge depotet: **Innstillinger → Apper → Installer app → ⋮ → Depoter** →
fjern `https://github.com/AppGuy77/lymow-toolkit-downloads`.

*(Home Assistant 2026.2 ga **Tillegg** det nye navnet **Apper**. På en eldre versjon heter den menyen
**Innstillinger → Tillegg → Tilleggsbutikk → ⋮ → Depoter**.)*

## Ta sikkerhetskopi først

Er det noen sjanse for at du kommer tilbake, er det **kartsikkerhetskopiene** dine som er verdt å ta vare på. I
**[Innstillinger](Settings-Tab-nb)** → Kart bruker du **Sikkerhetskopier tilkoblet klipper** til å lagre et gjenopprettingspunkt i skyen
for hvert kart før du sletter noe — de blir liggende på kontoen din og kan gjenopprettes senere,
også til en ny installasjon. Se **[Kart, soner og sikkerhetskopier](Maps-Zones-and-Backups-nb)**.
