🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt) · [🇨🇳 简体中文](Install-Windows-zh) · [🇵🇱 Polski](Install-Windows-pl) · [🇭🇷 Hrvatski](Install-Windows-hr) · [🇸🇮 Slovenščina](Install-Windows-sl) · [🇳🇴 Norsk bokmål](Install-Windows-nb) · [🇲🇾 Bahasa Melayu](Install-Windows-ms) · [🇮🇳 தமிழ்](Install-Windows-ta)

# Inštalácia na Windows

Windows 10 alebo 11, 64-bitový. Toto je najjednoduchšia inštalácia — jeden súbor, ktorý sa sám nastaví ako
stále bežiaca služba na pozadí.

## 1. Stiahnutie

Z **[najnovšieho vydania](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
si stiahnite:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi`

Súbor `.msi` je inštalátor pre Windows — jediný, ktorý sa zverejňuje. Windows Defender ho nechá na pokoji.
Starší inštalátor `.exe` sa už nevydáva; existujúca inštalácia `.exe` prejde na `.msi` sama
(pozrite **Aktualizácia** nižšie).

## 2. Inštalácia

Dvakrát kliknite na súbor `.msi` a postupujte podľa pokynov. Vyžaduje práva správcu, pretože
inštaluje službu systému Windows.

Toto sa pri tom v skutočnosti deje:

| Čo | Kde |
|---|---|
| Programové súbory | `C:\Program Files\Lymow Toolkit` |
| Vaše údaje (prihlásenie, mapy, zálohy, nastavenia) | `C:\ProgramData\Lymow` |
| Denník služby | `C:\ProgramData\Lymow\logs\service.log` |
| Služba systému Windows | **`LymowToolkit`** — spúšťa sa automaticky pri štarte počítača |
| Firewall | Pravidlá pre prichádzajúce spojenia na **TCP 8787-8789 a 8792-8799** (panel: 8787 alebo nasledujúci voľný port) a **UDP + TCP 18788-18799** (obraz kamery cez WiFi pre prehliadače na iných počítačoch vo vašej sieti), aby sa k nemu dostali telefóny a iné počítače vo vašej Wi-Fi *(v2.9)* |
| Odkazy | Pracovná plocha: **Lymow Toolkit** (otvorí panel). Ponuka Štart: **Lymow Toolkit** a **Lymow Toolkit — Read Me**. Priečinok Po spustení: **Lymow Tray**, takže sa Lymow Tray spustí, keď sa prihlásite do Windows |

Obsahuje vlastný Python, `go2rtc` (živá kamera) a `cloudflared` — nič ďalšie neinštalujete.

## 3. Otvorenie

Dvakrát kliknite na odkaz **Lymow Toolkit** alebo v prehliadači otvorte:

```
http://localhost:8787
```

Potom pokračujte podľa **[Prvé spustenie a prihlásenie](First-Run-and-Sign-In-sk)**.

Z **telefónu alebo iného počítača** v rovnakej Wi-Fi použite namiesto toho adresu počítača v lokálnej sieti —
v PowerShelli spustite `ipconfig` a použite **IPv4 Address**, napr. `http://192.168.1.50:8787`.
Pozrite **[Vzdialený prístup a váš telefón](Remote-Access-and-Phone-sk)**.

## Ikona v oznamovacej oblasti

**Lymow Tray** je malý správca v oznamovacej oblasti — spúšťa sa, keď sa prihlásite do Windows, a umožňuje vám spustiť,
zastaviť a reštartovať službu a otvoriť panel bez toho, aby ste museli otvárať konzolu Služby.
Je to len ovládací panel: **Toolkit beží bez ohľadu na to, či je Lymow Tray otvorený**,
pretože skutočnú prácu vykonáva služba `LymowToolkit`.

## Nechajte ho bežať

Plánované kosenia, bezpečnostné ochrany aj zaznamenávanie histórie bežia z tohto počítača.
Služba sa o to stará automaticky — spustí sa pri štarte počítača a beží ďalej **bez otvoreného
okna aj bez otvorenej karty prehliadača**. Len počítač nevypínajte v čase, na ktorý máte naplánované
kosenie, a neuspávajte ho. (Uspatý počítač plán nespustí.)

## Ručná správa služby

Ak to niekedy budete potrebovať, v PowerShelli spustenom **ako správca**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Denníky nájdete v `C:\ProgramData\Lymow\logs\service.log`.

## Aktualizácia

Stiahnite novší súbor `.msi` a spustite ho — inštaluje sa priamo cez existujúcu verziu, ľubovoľná verzia cez
ľubovoľnú inú. Vaše prihlásenie, mapy a nastavenia v `C:\ProgramData\Lymow` zostanú zachované. Pozrite
**[Aktualizácia](Updating-sk)**.

> **Prechádzate zo starej verzie `.exe`?** Stačí spustiť `.msi` (alebo stlačiť **Aktualizovať teraz**, čo ho stiahne). Prevezme
> rovnakú službu `LymowToolkit` aj inštalačný priečinok a odstráni starú položku `.exe` z
> Pridať alebo odstrániť programy; vaše údaje zostanú zachované. Najprv nič odinštalovať netreba.

## Odinštalovanie

Nastavenia → Aplikácie → **Lymow Toolkit** → Odinštalovať. Pozrite **[Odinštalovanie](Uninstalling-sk)** —
vrátane toho, ako odstrániť uložené údaje, ktoré odinštalátor zámerne ponecháva.

## Problémy?

- **Stránka sa nenačíta / „can't reach this site“** → služba pravdepodobne nebeží. Skontrolujte
  `Get-Service LymowToolkit` a pozrite **[Riešenie problémov](Troubleshooting-sk)**.
- **Funguje na tomto počítači, ale nie z telefónu** → firewall alebo nesprávna IP adresa.
  **[Riešenie problémov](Troubleshooting-sk)** prevedie oboma.
