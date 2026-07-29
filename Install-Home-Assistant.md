# Install the Home Assistant Add-on

The full toolkit dashboard, running as a Home Assistant add-on. This is a great home for it:
Home Assistant is always on, so scheduling, the safety guards, and history capture keep
working around the clock.

> **You need Home Assistant OS or Supervised.** Add-ons don't exist on **HA Container** or
> **HA Core** — on those, use the **[Docker](Install-Docker)** bundle instead. It's the same
> application.

## 1. Add the repository

1. In Home Assistant, go to **Settings → Add-ons → Add-on Store**.
2. Open the **⋮** menu (top right) → **Repositories**.
3. Paste this URL and click **Add**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-downloads
   ```

## 2. Install

Find **Lymow Toolkit** in the store list — refresh the page if it doesn't show up right away —
and click **Install**.

The add-on **builds on your machine**, so the first install takes a few minutes (longer on a
Raspberry Pi). Later updates are much faster. Supported architectures: `amd64`, `aarch64`,
`armv7`.

## 3. Start and open it

Click **Start**, then **Open Web UI**, and sign in with your Lymow account.

**"Sign in with Google"** works here with no extra setup — it opens an on-box browser right
inside the dashboard (the add-on bundles Chromium for this), you sign in to Google there, and
it finishes on its own. No copy/paste. Then see **[First Run and Sign-In](First-Run-and-Sign-In)**.

## Notes worth knowing

- **Port 8787.** The add-on runs on the Home Assistant host's own network, so anything on your
  LAN can reach `http://<home-assistant-ip>:8787` directly — which is what makes phone access
  work out of the box. You can change the port on the add-on's **Configuration** tab.
- **Leave it started.** *Start on boot* is on by default. Scheduled mows and fault
  auto-recovery run from the add-on, so if it's stopped, they don't happen.
- **Your data persists.** Login, settings, and map backups live in the add-on's persistent
  data folder and survive every update and rebuild.
- **This is a dashboard, not an HA integration.** It doesn't create Home Assistant entities
  for the mower. If entities are what you want, look at
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — the two happily
  coexist, with one caveat below.

> ### ⚠️ One connection per Lymow account
> The Lymow cloud allows **one connection per account**. If the official phone app, a second
> toolkit install (say a NAS *and* this add-on), or another integration is signed in at the
> same time, they take turns kicking each other offline. The toolkit detects this and says so
> plainly in the header ("another app is using this account") rather than fighting for the
> connection — but the fix is to run **one** toolkit and close the official app when you're
> not using it. See **[Troubleshooting](Troubleshooting)**.

## Updating

When a new toolkit version is released, Home Assistant shows an **Update** button on the
add-on page. Click it — your login, settings, and backups are preserved.

## Uninstalling

Add-on page → **Uninstall**. That removes the add-on and its data. To also stop tracking the
repository: **⋮ → Repositories** → remove the URL.

## Trouble?

- **Add-on doesn't appear in the store** → refresh the page, then reload the browser. Confirm
  the repository URL was added exactly as above.
- **Install fails while building** → it's downloading and building on your device; a slow or
  interrupted connection is the usual cause. Retry, and check the add-on's log for the actual
  error.
- **Web UI won't open** → make sure the add-on is **Started**, then check its **Log** tab.

More in **[Troubleshooting](Troubleshooting)**.
