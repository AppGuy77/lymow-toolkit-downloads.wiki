# Install on macOS

Works on both **Apple Silicon** (M-series / A-series) and **Intel** Macs.

## 1. Download and unpack

From the **[latest release](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**,
download **`lymow-mac-vX.Y.Z.tar.gz`** and unpack it (double-click, or `tar xzf` it). You'll
get a `lymow-mac` folder.

## 2. Install

Open **Terminal**, `cd` into that folder, and run:

```bash
bash install.sh
```

This sets up a local Python environment inside the folder and prints your **link and a QR
code**. It doesn't scatter files around your Mac — everything lives in this one folder.

## 3. Run it

```bash
./lymow
```

Your browser opens **http://127.0.0.1:8787**. Then follow
**[First Run and Sign-In](First-Run-and-Sign-In)**.

From your **iPhone/iPad** on the same Wi-Fi, use the `http://<your-Mac's-IP>:8787` link that
`install.sh` printed, then use the in-app QR → **Add to Home Screen** to keep it as an app
button. (Find the IP under  → System Settings → Wi-Fi → Details.) If macOS asks to allow
incoming connections, click **Allow**.

## Signing in with Google

Email and password sign-in just works. **"Sign in with Google"** needs a browser to catch
Google's reply, and `install.sh` sets that up for you:

- It builds a small helper app — **"Lymow Sign-In.app"**, created right on your Mac during
  install — that catches the response. The first time, your browser asks permission to open
  **"Lymow Sign-In"**: allow it, and tick **Always allow** so it never asks again.
  `install.sh` prints `[2b] macOS — Google sign-in handler registered`.
- Opening the dashboard **from your phone or another computer** works too: the toolkit
  notices you're not on the Mac itself and shows the sign-in browser right inside the
  dashboard instead.

More detail: **[First Run and Sign-In](First-Run-and-Sign-In)**.

## Optional: a clickable app icon

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Open the `.dmg` and drag the app into Applications.

## Keeping it running

macOS doesn't get the automatic background service the Windows and Linux installers set up —
`./lymow` runs in the Terminal window. That matters, because **scheduled mows and the safety
guards only work while the toolkit is running**. Options:

- Leave the Terminal window (or the `.app`) running — the browser tab can be closed, only the
  program needs to be alive.
- Or run it on an always-on machine instead: a Raspberry Pi, a NAS, or Home Assistant. See
  **[Install with Docker](Install-Docker)** and
  **[Install the HA App (Add-on)](Install-Home-Assistant)**.

Note that the toolkit no longer has to be on the same network as the mower — everything except
the free Wi-Fi camera path runs through the cloud. See **[Remote Tab](Remote-Tab)** for what
that means for camera data usage.

## Requirements

macOS with its built-in Python 3, or Python 3.10+ from python.org. `install.sh` handles the
rest. Prefer a container? Use the **[Docker](Install-Docker)** download instead.

## Updating

Download the newer `lymow-mac` release, replace the folder, and run `bash install.sh` again —
it reuses your login and backups. See **[Updating](Updating)**.

## Uninstalling

```bash
bash uninstall.sh              # add --purge to also delete your login and map backups
```

See **[Uninstalling](Uninstalling)**.
