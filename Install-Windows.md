🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt) · [🇨🇳 简体中文](Install-Windows-zh) · [🇵🇱 Polski](Install-Windows-pl) · [🇭🇷 Hrvatski](Install-Windows-hr) · [🇸🇮 Slovenščina](Install-Windows-sl) · [🇳🇴 Norsk bokmål](Install-Windows-nb) · [🇲🇾 Bahasa Melayu](Install-Windows-ms) · [🇮🇳 தமிழ்](Install-Windows-ta)

# Install on Windows

Windows 10 or 11, 64-bit. This is the easiest install — one file, and it sets itself up as an
always-on background service.

## 1. Download

From the **[latest release](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**,
grab:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi`

The `.msi` is the Windows installer — the only one published. Windows Defender leaves it alone.
The older `.exe` installer is no longer released; an existing `.exe` install moves to the `.msi` on its
own (see **Updating** below).

## 2. Install

Double-click the `.msi` and follow the prompts. It needs administrator rights, because it
installs a Windows service.

Here's what it actually does:

| Thing | Where |
|---|---|
| Program files | `C:\Program Files\Lymow Toolkit` |
| Your data (login, maps, backups, settings) | `C:\ProgramData\Lymow` |
| Service log | `C:\ProgramData\Lymow\logs\service.log` |
| Windows service | **`LymowToolkit`** — starts automatically at boot |
| Firewall | Inbound rules for **TCP 8787-8789 and 8792-8799** (the dashboard: 8787, or the next free port) and **UDP + TCP 18788-18799** (the WiFi camera picture for browsers on other PCs of your network), so phones and other PCs on your Wi-Fi can reach it *(v2.9)* |
| Shortcuts | Desktop: **Lymow Toolkit** (opens the dashboard). Start Menu: **Lymow Toolkit** and **Lymow Toolkit — Read Me**. Startup folder: **Lymow Tray**, so the tray starts when you sign in to Windows |

It bundles its own Python, `go2rtc` (the live camera), and `cloudflared` — you don't install anything else.

## 3. Open it

Double-click the **Lymow Toolkit** shortcut, or browse to:

```
http://localhost:8787
```

Then follow **[First Run and Sign-In](First-Run-and-Sign-In)**.

From your **phone or another PC** on the same Wi-Fi, use the computer's LAN address instead —
run `ipconfig` in PowerShell and use the **IPv4 Address**, e.g. `http://192.168.1.50:8787`.
See **[Remote Access and Your Phone](Remote-Access-and-Phone)**.

## The tray icon

**Lymow Tray** is a small system-tray manager — it starts when you sign in to Windows and lets you start,
stop, and restart the service, and open the dashboard, without touching the Services console.
It's just a control panel: **the toolkit keeps running whether or not the tray is open**,
because the actual work is done by the `LymowToolkit` service.

## Keep it running

Scheduled mows, the safety guards, and history capture all run from this computer. The
service handles that automatically — it starts at boot and stays running with **no window
open and no browser tab open**. Just don't shut the computer down at a time you've scheduled
a mow, and don't put it to sleep. (A machine that sleeps won't fire a schedule.)

## Managing the service by hand

If you ever need to, in an **elevated** PowerShell:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Logs live in `C:\ProgramData\Lymow\logs\service.log`.

## Updating

Download the newer `.msi` and run it — install straight over the top, any version over any
other. Your login, maps, and settings in `C:\ProgramData\Lymow` are kept. See
**[Updating](Updating)**.

> **Coming from an old `.exe` build?** Just run the `.msi` (or press **Update Now**, which downloads it). It
> takes over the same `LymowToolkit` service and install folder and removes the old `.exe` entry from
> Add/Remove Programs; your data is kept. No need to uninstall first.

## Uninstalling

Settings → Apps → **Lymow Toolkit** → Uninstall. See **[Uninstalling](Uninstalling)** —
including how to delete your saved data, which the uninstaller intentionally leaves alone.

## Trouble?

- **Page won't load / "can't reach this site"** → the service may not be running. Check
  `Get-Service LymowToolkit`, and see **[Troubleshooting](Troubleshooting)**.
- **Works on this PC but not from your phone** → firewall or wrong IP address.
  **[Troubleshooting](Troubleshooting)** walks through both.
