🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt) · [🇨🇳 简体中文](Install-Windows-zh) · [🇵🇱 Polski](Install-Windows-pl) · [🇭🇷 Hrvatski](Install-Windows-hr) · [🇸🇮 Slovenščina](Install-Windows-sl) · [🇳🇴 Norsk bokmål](Install-Windows-nb) · [🇲🇾 Bahasa Melayu](Install-Windows-ms) · [🇮🇳 தமிழ்](Install-Windows-ta)

# Telepítés Windowsra

Windows 10 vagy 11, 64 bites. Ez a legegyszerűbb telepítés – egyetlen fájl, és magától beállítja magát
folyamatosan futó háttérszolgáltatásként.

## 1. Letöltés

A **[legújabb kiadásból](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**
töltse le:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi`

Az `.msi` a Windows-telepítő — az egyetlen, amelyet kiadunk. A Windows Defender nem jelöli meg.
A régebbi `.exe` telepítő már nem jelenik meg; egy meglévő `.exe` telepítés magától átvált az `.msi`-re
(lásd lent a **Frissítés** részt).

## 2. Telepítés

Kattintson duplán az `.msi` fájlra, és kövesse az utasításokat. Rendszergazdai jogosultság kell hozzá, mert
Windows-szolgáltatást telepít.

Ezt teszi valójában:

| Mi | Hol |
|---|---|
| Programfájlok | `C:\Program Files\Lymow Toolkit` |
| Az adatok (bejelentkezés, térképek, mentések, beállítások) | `C:\ProgramData\Lymow` |
| Szolgáltatásnapló | `C:\ProgramData\Lymow\logs\service.log` |
| Windows-szolgáltatás | **`LymowToolkit`** – rendszerindításkor automatikusan indul |
| Tűzfal | Bejövő szabályok a **TCP 8787-8789 és 8792-8799** portokhoz (az irányítópult: 8787, vagy a következő szabad port) és az **UDP + TCP 18788-18799** portokhoz (a WiFi-kamera képe a hálózat többi PC-jén futó böngészőknek), hogy a WiFi-n lévő telefonok és más PC-k elérjék *(v2.9)* |
| Parancsikonok | Asztal: **Lymow Toolkit** (megnyitja az irányítópultot). Start menü: **Lymow Toolkit** és **Lymow Toolkit — Read Me**. Indítópult mappa: **Lymow Tray**, így a tálcaikon a Windowsba való bejelentkezéskor elindul |

Saját Pythont, `go2rtc`-t (az élő kamerához) és `cloudflared`-et tartalmaz – semmi mást nem kell telepíteni.

## 3. Megnyitás

Kattintson duplán a **Lymow Toolkit** parancsikonra, vagy nyissa meg a böngészőben:

```
http://localhost:8787
```

Ezután kövesse az **[Első indítás és bejelentkezés](First-Run-and-Sign-In-hu)** oldalt.

**Telefonról vagy másik PC-ről** ugyanazon a WiFi-n a számítógép helyi hálózati címét használja –
futtassa az `ipconfig` parancsot PowerShellben, és használja az **IPv4 Address** értéket, pl.
`http://192.168.1.50:8787`. Lásd: **[Távoli elérés és a telefon](Remote-Access-and-Phone-hu)**.

## A tálcaikon

A **Lymow Tray** egy kis rendszertálca-kezelő – a Windowsba való bejelentkezéskor indul, és lehetővé teszi a szolgáltatás
indítását, leállítását és újraindítását, valamint az irányítópult megnyitását a Szolgáltatások konzol
érintése nélkül. Csupán egy vezérlőpult: **a Toolkit attól függetlenül fut, hogy a tálcaikon nyitva van-e**,
mert a tényleges munkát a `LymowToolkit` szolgáltatás végzi.

## Hagyja futni

Az ütemezett nyírások, a biztonsági védelmek és az előzmények rögzítése mind erről a számítógépről fut.
A szolgáltatás ezt automatikusan kezeli – rendszerindításkor elindul, és **nyitott ablak és nyitott
böngészőlap nélkül** fut tovább. Csak ne kapcsolja ki a számítógépet olyankor, amikorra nyírást ütemezett,
és ne altassa el. (Az alvó gép nem indít el ütemezést.)

## A szolgáltatás kézi kezelése

Ha valaha szükség lenne rá, **rendszergazdaként futtatott** PowerShellben:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

A naplók itt találhatók: `C:\ProgramData\Lymow\logs\service.log`.

## Frissítés

Töltse le az újabb `.msi`-t, és futtassa – egyszerűen a meglévőre telepíthető, bármelyik verzió bármelyik
másikra. A `C:\ProgramData\Lymow` mappában lévő bejelentkezés, térképek és beállítások megmaradnak. Lásd:
**[Frissítés](Updating-hu)**.

> **Régi `.exe` buildről vált?** Egyszerűen futtassa az `.msi`-t (vagy nyomja meg a **Frissítés most** gombot, amely letölti). Az
> átveszi ugyanazt a `LymowToolkit` szolgáltatást és telepítési mappát, és eltávolítja a régi `.exe` bejegyzést a
> Programok telepítése és törlése listából; az adatai megmaradnak. Előtte nem kell eltávolítani semmit.

## Eltávolítás

Beállítások → Alkalmazások → **Lymow Toolkit** → Eltávolítás. Lásd: **[Eltávolítás](Uninstalling-hu)** –
benne az is, hogyan törölhetők a mentett adatok, amelyeket az eltávolító szándékosan érintetlenül hagy.

## Gond van?

- **Nem töltődik be az oldal / „a webhely nem érhető el”** → lehet, hogy nem fut a szolgáltatás. Ellenőrizze
  a `Get-Service LymowToolkit` paranccsal, és lásd: **[Hibaelhárítás](Troubleshooting-hu)**.
- **Ezen a PC-n működik, de telefonról nem** → tűzfal vagy rossz IP-cím.
  A **[Hibaelhárítás](Troubleshooting-hu)** mindkettőt végigveszi.
