# Uninstalling

Every platform separates **removing the program** from **deleting your data** (login, map
backups, settings, history). Removing the program leaves your data alone on purpose, so a
reinstall picks up where you left off. Deleting the data is a deliberate, separate step — and
it's **irreversible**.

> **Uninstalling the toolkit doesn't touch your mower.** Your maps, zones, and the mower's own
> settings live on the mower and in your Lymow account. Schedules you created *in the toolkit*
> stop firing, because they run from your computer — but any schedule you made in the official
> Lymow app is unaffected.

## Windows

1. Settings → **Apps** → **Lymow Toolkit** → **Uninstall**.

That stops and removes the `LymowToolkit` service, the program files, the shortcuts, and the
firewall rule.

2. To also delete your data — **irreversible**:

```
C:\ProgramData\Lymow
```

Delete that folder. The uninstaller intentionally preserves it.

## macOS

```bash
bash uninstall.sh                 # removes the app setup
bash uninstall.sh --purge         # ALSO deletes your login and map backups
```

Then delete the `lymow-mac` folder itself. If you built the optional app, drag
**LymowToolkit** out of Applications to the Trash.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Then remove the `lymow-ubuntu` folder if you want it gone entirely.

## Docker

Stop and remove the container plus the images it built:

```bash
docker compose down --rmi all
```

Your **`./data`** folder is untouched by that. To also delete your saved login, maps, and
settings — **irreversible**, and `docker compose down` deliberately does *not* do it for you:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

For a completely clean slate, also clear cached build layers:

```bash
docker builder prune
```

## Home Assistant

On the Lymow Toolkit app page, click **Uninstall**. That removes the app and its data together.

To also stop tracking the repository: **Settings → Apps → Install app → ⋮ → Repositories** →
remove `https://github.com/AppGuy77/lymow-toolkit-downloads`.

*(Home Assistant 2026.2 renamed **Add-ons** to **Apps**. On an older version that menu is
**Settings → Add-ons → Add-on Store → ⋮ → Repositories**.)*

## Backing up first

If there's any chance you'll come back, the thing worth saving is your **map backups**. In
**[Settings](Settings-Tab)** → Maps, use **Download all your maps to this PC** to save them as
a `.zip` to your browser's Downloads folder (desktop browsers only) before you delete
anything. See **[Maps, Zones and Backups](Maps-Zones-and-Backups)**.
