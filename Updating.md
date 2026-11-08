🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · [🇨🇳 简体中文](Updating-zh) · [🇵🇱 Polski](Updating-pl) · [🇭🇷 Hrvatski](Updating-hr) · [🇸🇮 Slovenščina](Updating-sl) · [🇳🇴 Norsk bokmål](Updating-nb) · [🇲🇾 Bahasa Melayu](Updating-ms) · [🇮🇳 தமிழ்](Updating-ta)

# Updating

From **v1.44.0** the Toolkit tells you when a new version is out, and on Windows, macOS and
Linux it can install it for you. Docker and Home Assistant show the notice and are updated the
way they always were.

**Your data is always kept.** Login, map backups, settings, history, heat maps and the
mowed-area paint survive every update on every platform. You never have to sign in again or
rebuild your schedules.

See **[Release History](Release-History)** for what changed in each version.

## Coming from the v2 Beta

v2.7.0 is the last build on the beta channel, which closes two weeks after its release. A Windows, Linux or macOS
install that took the v2.7.0 update follows the official releases by itself from then on — nothing to do. The Home
Assistant add-on and Docker cannot switch by themselves: a "Move to the official repository" line under the
header stays until the install runs from the official repository or image. See [Beta](Beta) for the two steps.
Your data is kept either way.

## The update notice

A blinking **⚠️** appears in the header, after **☕ Donate**, when a new version is available.
Click it to see what changed, then **Update Now** (Windows, macOS, Linux).

It shows even when the mower is offline or no mower is connected *(v2.8.4)*: the Toolkit looks when the page opens,
when it reconnects and when you come back to it (at most once an hour), besides the schedule you pick on the Updates
tab. Seeing it installs nothing — you choose, or automatic updates do if you turned them on.

You'll see it stop, install and come back — the page reloads itself when it's done. It takes
about a minute.

**It never updates while a mower is working.** If **any** mower on the account is mowing, paused,
docking or returning, the update waits until they are all docked or idle — every mower since v2.8.1,
not only the one on screen. An automatic update that would have run during a mow is deferred, not
skipped. On Linux and macOS the update installs the new version's packages before it swaps any file
(v2.8.1); if that fails, it stops with the reason and the old version keeps running.

## The Updates tab

From **v2.7.1** Updates is **its own tab**, beside Overview, Remote and Settings, rather than a
section inside Settings — so it is easy to find. Everything below is on that tab.

| Setting | What it does |
|---|---|
| **Check for updates** (drop-down) | How often to look: every 4 or 12 hours, daily, weekly, monthly — or never |
| **Check for updates** (button) | Look right now, instead of waiting for the next scheduled check |
| **Install updates automatically** | Installs at a time you choose. **v2.8.1 switches it on once for every install**, with a notice — turn it off here and it stays off |
| **Install at** | The time of day for automatic installs — pick one when the mower is normally docked |
| **Rollback Version** | Go back to an earlier version |

**"Install at" uses your [Toolkit time zone](Settings-Tab), not the clock of the machine running
it.** Before v1.45.0 it used the host's clock, so "3:00 AM" on a NAS or server set to UTC meant
something else entirely. Set the zone first.

Only real releases are ever offered. Test builds (`-inc` versions) are never advertised.

## Rolling back

**Updates → Rollback Version** installs an earlier version.

**Only v1.44.0 and newer can be rolled back to.** Earlier releases have no updater in them, so
going back to one would leave you with no way to update again except by re-downloading by hand.
The picker will not offer them.

The list is empty until you have a version to go back to — that's normal on a fresh install, and
the page says so rather than hiding the option.

Going backwards is riskier than going forwards: a newer version can read older settings, but an
older version has never seen anything newer. Only go back if a new version has actually caused
you a problem.

## Windows

Use **Update Now**, or download the newer **`.msi`** and run it. It installs straight over the
top — any version over any other — and cleans up after itself. The service restarts on its own,
and your tray icon comes back.

Coming from an old **`.exe`** install? Use **Update Now** or run the `.msi` — it takes over the same service and
install folder and removes the old `.exe` entry from Add/Remove Programs. No need to uninstall first.

**Disk space.** Up to v1.46.1 every machine that had ever updated kept the installer it last used —
about **143 MB**, with the installation log — and nothing ever removed it. From v1.46.2 both are
deleted once the update has landed, and anything already left behind on your machine is cleaned up on
the next start. A failed update keeps its installer and log for a week so the failure can still be
diagnosed. The size shown in **Add or remove programs** is also correct now; it used to be reported
well above what is actually installed.

## macOS

Use **Update Now**. To update by hand instead, download the newer `lymow-mac` release and run:

```bash
sudo bash install.sh
```

`sudo` is required from v1.44.0 — see **[Install on macOS](Install-macOS)** for why.

## Linux / Ubuntu / Raspberry Pi

Use **Update Now**, or download the newer `lymow-ubuntu` release, unpack it and re-run:

```bash
sudo bash install.sh
```

It's idempotent — it reuses your login and backups, updates the app and restarts the service.

## Docker

The Toolkit shows the notice but a container can't replace itself — that would need access to
the Docker socket, which is root on the host. **For automatic updates**, the Updates tab has
**Turn on automatic updates** with numbered steps and Copy buttons *(v2.8.1)*: a compose block for the
maintained Watchtower fork (`nickfedor/watchtower`) that updates only the `lymow-toolkit` container at 3:00 AM
in your time zone. Otherwise update it the normal way:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

`docker image prune -f` removes the old versions' images that nothing uses any more — many Docker setups keep every
old version otherwise. The container's own log is capped at 3 × 10 MB by the compose files *(v2.8.3)*.

### Updating from a version older than v1.44.0 — do this once

Older installs **build the image on your own machine** instead of pulling a prebuilt one, so
`docker compose pull` does nothing for them and every update rebuilds from scratch.

Replace your `docker-compose.yml` with the one in the new `lymow-docker` download, or change the
build line yourself:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

Then `docker compose pull && docker compose up -d`. From then on updates are a download.
Your `./data` — login, settings, map backups — is untouched.

**To update automatically**, run [Watchtower](https://hub.docker.com/r/nickfedor/watchtower) (the maintained fork the Updates tab uses) alongside it:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

Your `./data` folder is untouched by any of this.

## Home Assistant

Home Assistant shows an **Update** button on the add-on page when a new version is out. Click
it — that's the whole process.

**To update automatically**, turn on **Auto update** on that same add-on page. **Watchdog**,
beside it, restarts the add-on if it ever stops — worth having on for a mower being monitored.
**v2.8.1 switches both on once** for the add-on (Home Assistant confirms it), and the Toolkit's Updates tab
shows both switches.

Add-on updates belong to Supervisor, which already knows how to do them safely, so the Toolkit
does not try to do it itself.

## How do I know which version I'm on?

It's shown in the dashboard header. If it ever reads **0.0.0**, something went wrong with the
install — say so in a [bug report](Reporting-Bugs-and-Security).

## Should I update?

Yes, generally — most releases are bug fixes for things people hit in the field, and the
[changelog](Release-History) is written in plain English so you can see whether a fix affects
you. Only the latest version is supported for bug reports and security fixes.
