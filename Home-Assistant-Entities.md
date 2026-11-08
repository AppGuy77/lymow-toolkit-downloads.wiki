🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt) · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · [🇵🇱 Polski](Home-Assistant-Entities-pl) · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Your Mower in Home Assistant

Two different things share the name "Home Assistant" here, and it's worth knowing which one
you want:

| | What it is |
|---|---|
| **[The app (add-on)](Install-Home-Assistant)** | The whole Toolkit dashboard, running on your Home Assistant machine. |
| **This page** | Publishes your mower **into** Home Assistant as a device with entities you can automate on. |

They work together, and you can run either on its own. This page is about the second one.

---

> **No Home Assistant?** The same notifications reach your phone with no app and no Home Assistant:
> **[Push Notifications](Push-Notifications)**. One channel at a time — turning one on turns the other off.

## What you get

A device with around **70 entities**: battery, status and errors, RTK fix, precision, satellites
and correction age, WiFi or 4G with signal strength, cut height, blade and travel speed, session
area, time and progress, lifetime totals, map inventory, firmware and serial numbers.

**RTK fix** is the Toolkit's verdict, not the raw flag: the mower's positioning flag, raised by the RTK
receiver's own fresh reading when it says Fixed or Float — the same value the precision guard judges on
(v2.2.2). The raw flag is still there as **Position quality**.

The two most useful are **Current zone** and **Current channel**. The mower reports neither — the
Toolkit works them out from its position against your map. Where zones overlap, Current zone is the
zone being mowed — the zone the running mow selected and has not finished — not whichever polygon
happens to contain the mower. **In dock channel** turning on is a clean garage-door trigger, far better
than guessing from status alone.

Turning **Allow Home Assistant to control the mower** on adds the mower entity (start, pause, dock), Dock (keep task), Dock & cancel task, Cancel task, Clear error, Self-check and a Lights switch, so your automations and the notification buttons can act on the mower. Switching it on asks whether the mower should stay connected to the cloud or just respond to commands *(v2.8.6)* — see **Stay connected all the time** in **[Settings](Settings-Tab)**. Remote driving is not a Home Assistant entity: it is the Toolkit's own remote view on the dashboard. **Factory reset is never exposed.**

> From v1.50.2 there is no separate camera entity or Camera switch — the live camera lives in the
> dashboard's remote-control card (the Toolkit's own Remote tab, embedded below). If you had the old
> camera entity, updating removes it for you.

---

## Entity names

The mower's entities are named after the mower: **`sensor.johnny_5_battery`**, `switch.johnny_5_led`,
`lawn_mower.johnny_5_mower` (spaces become underscores). New entities get these names by themselves. Entities you
already had keep their old names (like `sensor.device_3ee0c0ecf1e4_battery`) until you rename them in
**Settings → Home Assistant → Entity names**:

| | |
|---|---|
| **Preview** | Shows every entity's old and new name, the automations, scripts, scenes and dashboards that would be updated, and anything that must be changed by hand. Changes nothing. |
| **Rename now** | Saves a backup, renames the entities (their history moves with them) and updates the automations, scripts, scenes and dashboards that use them. Items kept in YAML files are listed with the exact change to make by hand. |
| **Download** | Saves those items **as they are now** or **with the mower-name ids**, with a list of every old and new name underneath for search and replace. |
| **Restore / Update** | Puts a downloaded (or edited) file back into Home Assistant, after backing up what it replaces. |

Switching **Enable Home Assistant & automations** off saves the same backup first; switching it on names the
entities after the mower and updates what uses them.

## Switching it on

**Settings → Home Assistant** has two containers, each with its own switch. **Phone notifications** is on top and
needs nothing else. **Home Assistant & automations** is below it: one switch, **Enable Home Assistant & automations**.

Home Assistant talks to devices like this over MQTT, so it needs a broker: the **Mosquitto broker** add-on.

- **On the Home Assistant add-on:** if Mosquitto is not installed yet, an **Install Mosquitto** button sits above the
  switch and opens the add-on's page in a new window; the switch stays grayed until Mosquitto is running, then comes
  alive by itself with no refresh. Once it is on, the add-on takes the broker login from Home Assistant's Supervisor,
  adds the MQTT integration, the Lawn area and the dashboard by itself. No address, no password, no access token.
  If Mosquitto stops later, setup says to start (or install) it in Settings → Add-ons → Mosquitto broker — Home
  Assistant does not let an add-on start other add-ons *(v2.8.1)*.
- **On Windows, Docker, Linux or macOS:** open **Home Assistant address & access token (required off the add-on)** above the switch and enter
  them first (the token comes from your Home Assistant profile → Security → Long-lived access tokens). The switch
  then sets everything up, installing and starting Mosquitto through that token when your Home Assistant has add-ons.

**Before it switches on** the Toolkit looks for anything that could clash and asks you to confirm: the Lymow-HA
integration (it and the Toolkit share the one Lymow cloud connection and kick each other off), automations that
already reference Lymow, an MQTT integration pointed at another broker — and a previous Toolkit install, whose mower
devices, dashboards and Lawn area are reused in place and whose old broker logins are removed.

**It repairs itself.** At every start, once a mower is live, the Toolkit checks that Home Assistant answers, that the
broker accepts the saved login and that the mower's entities are present, and runs the setup again by itself if
anything is off. The one thing it cannot mend is a token Home Assistant rejects: the panel says so and asks for a new
one. You never clear data and start over.

## The dashboard it builds

One dashboard per mower, named after the mower: a glance line with battery, status and errors, and below it the
Toolkit's own **remote view** — the live camera and the joystick — embedded from the Toolkit. Nothing else: remote
driving is not done through Home Assistant entities, and there are no drive buttons, no "Where it is" and no
"Controls" cards. Every entity is still on the mower's device page and in Overview for your automations.

On Windows, Docker, Linux and macOS the dashboard is in Home Assistant's sidebar with the robot icon. On the add-on
the sidebar entry is the Toolkit itself, so the dashboard is reached from Overview or by its address.

## Phone notifications

**Settings → Home Assistant → Phone notifications** — its own container with its own switch (v1.60.2). It does
**not** need Enable Home Assistant & automations, a broker or any setup: the pushes go through Home Assistant itself, to
every phone that has the Home Assistant Companion app. On the add-on there is nothing to set up at all; on Windows,
Docker or Linux it uses the Home Assistant address and access token from the Home Assistant & automations container below.

The messages are short on purpose — the phone shows the mower's name as the title, the body says what it is doing:

| Mowing | Docking & charging | Problems | Toolkit actions |
|---|---|---|---|
| Mowing started: Front, Back Lawn | Returning to dock to charge — job remaining | Error: Blade motor stalled | Schedule Weekdays failed: … |
| Resuming job: Back Lawn | Returning to dock to charge — job complete | EMERGENCY STOP | Schedule Weekdays skipped: … |
| Zone complete: Back Lawn | Fully charged | Error cleared | Toolkit updated to 1.60.2 |
| Job complete: 3 zones, 412 m², 58 min (41%) | Stopped in the yard | Stuck in Back Lawn | Toolkit update failed |
| Job canceled / Job ended at 41% — unfinished | | Lifted | Needs you: auto-resume gave up |
| Paused in Back Lawn / Paused: RTK low | | Offline / Back online | PAUSE NOT CONFIRMED, still Mowing |
| | | Geo-fence lock | Safety guard RTK precision failed |
| | | Charging fault | Safety stop: … |
| | | Mower message #15 | Pass 1 of 2 done / Multi-pass stopped: … |
| | | | Sign in to Lymow again |
| | | | Mow canceled: not started by the Toolkit |

Cause and effect are one push: when the Toolkit pauses the mower for RTK precision or a lost base link, the Paused
line carries the reason and the mower's own Paused a moment later is not repeated; a resume the Toolkit made rides
in the Resuming job line ("Resuming job: Back Lawn, RTK back"). **Resuming job** names the first zone of the job the
mower has not finished — where it is heading, even when it sets off from the dock. **Each trip to the dock is one
push** *(v2.8.5)*, sent once its outcome is known: "Returning to dock to charge — job remaining" (or "job remaining,
won't resume on its own" with Recharge & Resume off, plus "(rain)" for a rain return), "— job complete", "— job
canceled" or "— job ended at 41%". A recharge break is that push and then "Resuming job"; Fully charged is not sent
for it. An error's drive home is told by the error's own push. Docking, Docked, Rain and low-battery docking still
fire the Home Assistant event, but are not pushed to the phone. "Error" waits ten seconds for the fault's name.

**Every notification has its own switch.** **Choose notifications…** opens the full list of the 31 messages — one row
per message, each with an on/off switch, the exact text the phone will show, and a **Test** button that sends that one
message to your phones now. All on / All off per group, Defaults, and a search box; the count beside the button shows
how many are on. It is one list for the whole account, saved on the Toolkit, so every browser sees the same. A message
is pushed only when Push notifications to the Home Assistant app is on, its group is on and its own switch is on; the event entity still fires
for every event. The messages and their buttons arrive in the language set in Settings. **Pause, Resume, Dock, Stop and
dock, Cancel task and Clear error** buttons ride on the notification and use the same command path as the dashboard's buttons, so
they need **Allow Home Assistant to control the mower**. Each event also fires a Home Assistant **event entity** per
mower, for your own automations and speaker announcements.

Notifications do not depend on the event log: they are sent even with Record events switched off.

---

## Switching it off

Turn **Enable Home Assistant & automations** off. Publishing stops and a list lets you choose what to remove: the
mower devices and their entities, and the dashboards and the Lawn area (both ticked by default). The MQTT integration,
its login and the Mosquitto broker are offered only when nothing else in Home Assistant uses MQTT, and are unticked
by default — someone else's Zigbee bridge or sensors never go with the Toolkit. On the add-on, Mosquitto itself is
removed from Settings → Add-ons: Home Assistant does not let an add-on remove other add-ons, so the list says so
*(v2.8.1)*. Your settings and token are kept, so
switching on again is one click. Off stays off, on the add-on too.

## Trouble?

**"Home Assistant already has an MQTT integration…"** — Home Assistant allows only one MQTT
integration, and none of your mower's entities arrived through the one it has, so it points at a
different broker. Remove it under **Settings → Devices & Services → MQTT**, then switch **Enable Home Assistant & automations** off and back on, with the removals unticked.
If you only just turned the feed on, wait a few seconds and retry first.

**Nothing appears in Home Assistant** — check **Enable Home Assistant & automations** is on and the panel
says **On.** with a number of entities. Broker address, username and password are the usual culprits.

**The buttons and switches are missing** — **Allow Home Assistant to control the mower** is off.
With it off they are not published at all, so there is nothing in Home Assistant to find.

**"Home Assistant rejected the token"** — tokens can be revoked and do not survive some restores.
Create a new one and paste it again.

**"This Toolkit is not publishing: broker did not acknowledge the connection."** — usually the broker login has
been deleted in Home Assistant. Switch **Enable Home Assistant & automations** off and back on, with the removals unticked: it notices the login no longer
works, creates a new one and reconnects. A broker of your own is never touched.

More in **[Troubleshooting](Troubleshooting)**.
