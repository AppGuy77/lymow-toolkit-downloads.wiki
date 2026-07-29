# Updating

New versions arrive at the same place: the
**[latest release](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**.
There's no auto-updater — you re-download when you see a new version. See
**[Release History](Release-History)** for what changed.

**Your data is always kept.** Login, map backups, settings, history, heat maps, and the
mowed-area paint survive every update on every platform. You never have to sign in again or
rebuild your schedules.

## Windows

Download the newer **`.msi`** and run it. It installs straight over the top — any version over
any other — and cleans up after itself (no duplicate entries in Add/Remove Programs). The
service restarts on its own.

Coming from an old **`.exe`** install? Uninstall that first in Settings → Apps, then install
the `.msi`.

## macOS

Download the newer `lymow-mac` release, replace the folder, and:

```bash
bash install.sh
./lymow
```

## Linux / Ubuntu / Raspberry Pi

Download the newer `lymow-ubuntu` release, unpack it, and re-run the installer:

```bash
sudo bash install.sh
```

It's idempotent — it reuses your login and backups and just updates the app, then restarts the
service.

## Docker

Download the newer `lymow-docker` release, unpack it over your existing folder (**keep your
`./data` folder** — that's your login and backups), then rebuild:

```bash
docker compose up -d --build                                  # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d --build    # macOS / Windows
```

## Home Assistant

Home Assistant shows an **Update** button on the add-on page when a new version is out. Click
it — that's the whole process.

## How do I know which version I'm on?

It's shown in the dashboard header. If it ever reads **0.0.0**, something went wrong with the
install — say so in a [bug report](Reporting-Bugs-and-Security).

## Should I update?

Yes, generally — most releases are bug fixes for things people hit in the field, and the
[changelog](Release-History) is written in plain English so you can see whether a fix affects
you. Only the latest version is supported for bug reports and security fixes.
