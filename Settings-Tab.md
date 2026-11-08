🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Settings Tab

Everything you configure. Every control here has a **?** hover next to it explaining, in plain
English, exactly what it does — if a value can be changed, it has help.

> **Settings apply as you make them**, so the map preview updates while you drag. That means you
> don't hunt for a Save button — but it also means opening a window just to look would change
> things. Every settings window therefore has a **Cancel** button that puts everything back exactly
> as you found it, including map colors and overlay switches. **Done** keeps what you changed.

From **v1.44.0** Settings is split into **sections down the left** instead of one long scroll —
click a section to jump straight to it. On a phone the sections become a row of chips across the
top. The Toolkit remembers which one you were last in.

## 🚜 Copy settings to other mowers 🧰

Copies this mower's toolkit settings to **one other mower or all of them at once** — for running
several machines on the same map, so you set one up and copy it rather than repeating the work.

Tick what moves:

| | |
|---|---|
| **Zone & cut settings** | per-zone precision limits, link-guard modes, and cut settings (height, mowing speed, blade, pattern, spacing, perimeter), plus your global cut settings |
| **Safety, guards, heat bands & freshness** | the whole Warnings & errors panel (canceling mows the Toolkit didn't start included), plus heat-map band thresholds and freshness day thresholds — greyed out while **Same settings for all mowers** is on, because every mower already has the same |
| **Channel travel settings** | obstacle mode, channel deck height, wheel lift |
| **Satellite image alignment** | the imagery offset you dragged into place |

**Check what will copy** shows the plan before you commit. Nothing is sent to any mower — a mower
that isn't connected picks the settings up next time it connects. The dock, remote link, sign-in,
mow history and coverage are never copied, and neither is recorded heat or mowed paint: those are
what each machine actually measured.

Zone settings match by zone, so the mowers need to be on the same map.

## 🩹 Warnings & errors 🧰

The big one, and the reason a lot of people install the toolkit. It watches the mower's status
*and* its error codes in the background and steps in automatically — clearing faults, pausing
on bad GPS, resuming when things recover. It never changes what the mower *detects*; it decides
what happens next.

*(v1.46)* **Every fault has its own switch and its own number of restart attempts**, grouped by the
part of the machine it comes from. Open a category to see what each fault means and choose what the
toolkit does about it. A fault switched **off** is not ignored — the mower still stops and you are
still alerted; it is just not restarted for you.

**Some faults always need you** — lifted, tilted, unsafe drop, out of bounds. The toolkit sends the
mower nothing at all while one is active.

It only works while the toolkit is running, which is why the always-on service matters.

This is also where **🛟 Raise the deck to get unstuck** lives — on a blade jam, stuck mower or wheel
slip it lifts the deck, resumes, and returns to your height after a clean run, with a cap on attempts.

**🏠 Mower returns to dock on an error** is here too. That one is a setting **on the mower itself** —
the same one the official Lymow app has — shown and set here so both apps always agree. It overrides
auto-resume in practice: the mower heads home within seconds of an error, long before auto-resume's
wait is up. Turn it off if you would rather the toolkit got a stopped mower going again where it is.

**🚫 Cancel mows the Toolkit didn't start** *(v2.8.1, off by default)* ends a new mow that was started by hand
from the official app, with the mower's button or by another Toolkit — within seconds — and **After canceling**
sends the mower to the dock or leaves it where it stopped. A mow this Toolkit started, a resume after a charge,
and a mow started by a schedule made in the official app are never canceled.

**⚙️ Same settings for all mowers** *(v2.8.1)* sits at the top of this panel when your account has more than one
mower. **On:** one set of Warnings & errors for every mower — fault handling, auto-resume, deck rescue, canceling
mows the Toolkit didn't start, the mower's own return-to-dock-on-error, the RTK and link guards and heat maps
(Map tab ⚙️), the RTK sample and charging logs, Record events and the Freshness days — a mower added later
included. Turning it on asks first, and every mower takes the settings of the mower on screen. **Off:** each mower
has its own; the mowers show as a list — tap the ones you are changing, and **Save** applies what is shown to
each of them (the panel says when the picked mowers are set differently). Every save names the mowers it was
for, and each mower's event log records it. These are this Toolkit's settings: another install (the Home
Assistant add-on, another computer) keeps its own.

👉 Full detail, every option, and what it deliberately won't do:
**[Safety Guards and Auto-Recovery](Safety-Guards-and-Auto-Recovery)**

## 💾 Maps — back up and restore ✅

Back up your current map, **name** your backups, **restore** a saved map, and **copy a map
between two mowers** that share the same RTK base. Backups are cloud restore points, so you can
restore them to the same mower or another one you own.

👉 **[Maps, Zones and Backups](Maps-Zones-and-Backups)**

## 💾 Settings — back up & restore 🧰 *(v2.14.0)*

Move the Toolkit to another computer or platform (Windows, Mac, Linux, Docker or the Home Assistant add-on) without
setting it up again.

- **Download settings** saves one file with every setting you made — preferences, Warnings & errors, schedules,
  per-zone cut settings, the cut-angle offset, channel settings, locations, RTK base names, the satellite-imagery
  alignment and your Home Assistant choices — plus what the map shows: the mowed paint, the freshness record and the
  RTK and link heat maps. Your sign-in, passwords and tokens are never in it.
- On the new Toolkit, **sign in with the same method as before** (email, Google or Apple — your away address follows
  your account), then **Restore from file**. The Toolkit shows what the file will change and whether its mowers are on
  this account, keeps a copy of your current settings, writes the file's settings and checks every value afterwards.
- **Settings from before the restore** downloads that copy, so a restore can be undone by restoring it.
- Restore waits while a mower is mowing or a multi-pass or multi-map run is in progress.
- Shut the old Toolkit down first: two Toolkits on one account compete for the away address.

## 🛰 Multiple RTK 🧰 *(v2.7.1)*

For a yard with **more than one RTK base station**. Name each base and assign each saved map to the
base it was surveyed on, so restoring a map binds the right base before the mower mows and its
position and heat maps line up — only ever with the mower on its dock *(v2.8.0)*. Each base also gets
its own satellite-imagery alignment: press **Align imagery** on each base once per imagery provider
*(v2.8.0)*. A single-base yard never needs this.

👉 **[RTK and Link Heat Maps](RTK-and-Link-Heat-Maps)**

## 📷 Camera — signal levels 🧰

When the live camera loses its picture it reconnects by itself, and Auto switches between Wi-Fi and 4G
on its own. The levels that drive both are yours to set here, **per mower**, and they are saved on the
Toolkit itself, so every browser and device you sign in from uses the same levels and an update keeps
them. The defaults are exactly what the Toolkit did before these controls existed.

- **Wi-Fi only — reconnect when the Wi-Fi signal is at least** (default -70 dBm). Lower it toward
  -95 dBm if your mower works at a weak signal in part of the yard and the camera never came back on
  its own there.
- **Wait for a minimum 4G signal before each 4G retry** (off by default: a lost 4G picture is retried
  every 5 seconds). Switch it on to make each retry wait for the 4G level on the slider that appears.
- **Auto — leave Wi-Fi for 4G on**: **Dropped frames** (default, 5 per second against the picture's own
  normal rate) or **Wi-Fi signal (dBm)**. Each choice shows its own slider. A picture under 3 frames a
  second is always a reason to switch.
- **Auto — return to Wi-Fi when the Wi-Fi signal is at least** (default -70 dBm). It always stays at
  least 5 dBm above the leave level, so Auto cannot flip back and forth; the Toolkit says so when it
  moves one to keep the gap.

A live line above the sliders shows the mower's current Wi-Fi and 4G signal and, while an Auto Wi-Fi
picture runs, its frame rate and dropped frames, so you choose a level with the real number in front of
you. **Restore defaults** puts one mower back to the pre-2.1.5 behavior. dBm is signal strength: closer
to 0 is stronger, -65 dBm strong, -95 dBm very weak.

## 🌍 Account ✅

Sign in from **any region** — US, Europe, Sydney, Hong Kong, Singapore — and there's a **Log out** button
in the header: **Log out of this device** to switch region or account, or **Log out of all devices**
*(v2.8.0)* to end every session on your Lymow account at once — the official app on every phone, every
Toolkit and Home Assistant add-on. Everyone then signs in again with your password. If your mower doesn't appear in the list, the
region is almost always why. See **[First Run and Sign-In](First-Run-and-Sign-In)**.

## 💡 Lights 🧰

The **Lights** section (called *Night lights* before v2.7.2) controls two separate lights on the
mower: the **headlight** it drives with at night, and the red/green **indicator LEDs** on its body.

### 🌙 Drive at night

This is the mower's own **Headlight Mode** (the same setting as in the Lymow app), set from here.
The Toolkit writes the window **to the mower**, checks that the mower took it, and the mower then
runs it by itself — Toolkit open or not. *(v2.7)*

Pick a **Mode**:

- **Fixed times** — the From and To you set.
- **Sunset to sunrise** — computed every day from the mower's own position (its map origin or
  last GPS fix), because the mower has no daylight sensor. **Margin** adds minutes of darkness on
  each side: the window opens that many minutes before sunset and closes that many minutes after
  sunrise (20–30 covers dusk and dawn). The panel shows today's computed sunset, sunrise and window.

Either way the lights come on **only while the mower is actually mowing or driving** inside the
window — never while it waits, charges or sits on the dock. **Driving back to the dock counts as
driving**: the mower lights itself for the whole trip home, because that is when it needs to see
the dock's QR code, and the light goes off once it arrives.

The mower keeps its window on the UTC clock; the Toolkit converts from your Toolkit **time zone**
(next section) on the day it writes, and rewrites when daylight saving changes it. The line
**Stored on the mower** under the schedule shows what the mower actually holds, in your time, and
says when a write was not confirmed. Turning the schedule off clears only a window the Toolkit
wrote; a window you set in the Lymow app is left alone.

Tick **Include indicator LEDs** to have the body LEDs (below) come on during these same night-light
hours while the mower is working — the Toolkit does that, so it has to be running.

A **manual** tap of the headlight switches it now, on the camera or the **[Overview](Overview-Tab)**.

### 💡 Indicator LEDs *(v2.7.3)*

The mower's red and green **body status LEDs** — what the Lymow app calls **Vehicle LED**. The
toggle turns them **on or off**, and always shows the state the mower itself reports, so a change
here shows in the official app too. Off keeps them dark; on lights them. Use **Include indicator
LEDs** under *Drive at night* (above) if you want them on only during your night-light hours. In
**Fleet Mode**, pick the mower from the section's selector — each mower's LEDs are its own.

## 🕐 Time zone 🧰

**Set this early — it affects far more than it looks like it does.** One zone governs every time
the Toolkit *shows* you and every time it *acts on*:

- log and event timestamps
- the **[mow calendar](Calendar-and-Scheduling)** — including which day each mow lands on
- the times your **schedules** fire
- the night-light From/To window above
- the time automatic **[updates](Updating)** install

Set it to the zone your **mower** is in. That is not always the zone of the phone or computer
you happen to be looking at the Toolkit on, and it is not the zone of the machine running it —
a NAS or a server is very often set to UTC.

### Mower clocks *(v2.14.9)* ✅

Below the zone picker, **Mower clocks** lists every connected mower with its firmware and the time zone it keeps for
its own schedules, night lights and Recharge & Resume hours. It is **one setting shared with the official Lymow app**:
pick a zone here (or give the mower's Location its own zone) and the Toolkit writes it to the mower, so the app shows
it; set a zone in the app and the mower has it, so the Toolkit shows and uses it. **Set now** writes the zone picked here
right away. Mower firmware **v2.1.51.2 and newer** keeps the zone by name and adjusts for daylight saving by itself;
older firmware keeps a fixed offset from UTC, which the Toolkit corrects at each daylight-saving change. Schedules made
in the official app show on the [Calendar](Calendar-and-Scheduling) at the time the mower actually runs them.

**Adjust for daylight saving time** — leave this **on** and the clock moves with the seasons the
way your region does, so 8:00 PM stays 8:00 PM in summer and winter. Turn it **off** and the
Toolkit holds a single offset from UTC all year: New York stays on UTC−05:00 even in July. The
panel shows the offset it is on right now, and warns you when a fixed offset has drifted an hour
away from your region's clocks.

## 🔋 Recharge & Resume ✅

Two switches, both real mower settings — the official app sees every change too. The mower applies the Do Not Disturb
hours whether Auto Recharge & Resume is on or off (the official app does the same), so each switch is independent
*(v2.12.1)*.

- **Auto Recharge & Resume** (switch) — the official app's Recharge & Resume switch. On: the mower docks to charge at your
  return level and goes back out to finish the mow once it reaches your resume level, inside the Do Not Disturb hours.
  Off: it mows until the battery is low and stays docked, and the Toolkit never sends it back out either.
- **Do Not Disturb** (switch) — the official app's Do Not Disturb. On: mows may start only between **Start Time** and
  **End Time** (in your local time; the app shows the same hours the other way round) — no mow is started outside them,
  from the Toolkit, its schedules or the official app, and the mower only goes back out after a charge inside them. The
  hours can cross midnight (06:00 to 23:00 leaves 23:00–06:00 quiet). Off: mows may start at any hour — the Toolkit
  writes the same Start and End Time to the mower, which is what the official app writes for Do Not Disturb off.
- **Return to dock at** / **Resume after charging to** — 5–95% in 5% steps; resume is always above return.
- **Hours** *(v2.12.0)* — **Fixed times** = the Start Time and End Time as you set them. **Sun & dew (automatic)** = the
  Toolkit works the hours out every day from the mower's position and writes them to the mower, so they hold with the
  Toolkit closed. **Start mowing**: a set number of **Minutes after sunrise**, or **When the dew has dried** by the
  weather forecast. **Stop mowing**: **At sunset** (minus **Minutes before sunset**), or **When dew sets in** by the
  forecast — which can be well after dark on a dry evening. A forecast choice first asks you to agree to share your
  mower's **area** (its position rounded to about 11 km, never the exact spot) with the free Open-Meteo weather
  service; the forecast is asked only after you agree, every 3 hours and every day, and **Stop sharing** ends it. If
  the forecast cannot be had that day, the hours go by sunrise + your minutes and sunset, and the status line says so.
  The status line shows today's hours, sunrise and sunset, when the dew dries and sets in, and whether the mower
  confirmed them.

The panel shows what the mower itself reports. **Save** waits until the mower has reported its current setting,
sends the whole setting and then says whether the mower confirmed it. The Toolkit keeps to the same hours when it
sends the mower back out after a charge. If the times ever look grayed out in the Lymow app, set them once more.

## 🌐 Language 🧰

**Show the Toolkit in** one of 17 languages: English (US), English (UK), Dutch, German, French,
Spanish, Danish, Finnish, Swedish, Czech, Slovak, Hungarian, Estonian, Latvian, Lithuanian, Italian
and Portuguese. Every tab, help hover, message and the wiki links follow it, and dates and times are
written the way your language writes them.

The choice is **saved on the server**, so it is the standard for the whole installation — every
browser, phone and Home Assistant panel that opens the Toolkit shows the same language. You can
also pick it on the sign-in screen before you have signed in. Changing it reloads the page.

Translations are reviewed by owners in the community. If a phrase reads wrong, use **Suggest a
better wording** in the Language panel — it opens a prefilled report with the text in question.

## 📏 Units ✅

**Imperial or Metric** for everything displayed — precision in yards vs meters, area, cut
height, and so on.

## ⚙️ Mowing options ✅

Real mower settings, each showing **what your mower is currently set to** so you can compare
them against the official app.

| Setting | What it does |
|---|---|
| **Mow in rain** | Whether the mower will mow in the rain. When it's off and rain is detected, the mower returns to the dock and you get a notification — and a schedule that fires during rain won't start a mow. |
| **Charging Handbrake** | A parking brake for the dock: **On** locks the mower's wheels while it is charging so it cannot roll or be pushed off the charging contacts. **Off** leaves them free. *(Called "Charging lock" before v1.48.1.)* |
| **Return to dock path** | The route home. **Direct Route** drives straight back across the lawn; **Follow Perimeter** goes round the zone edge instead — longer, but it keeps to the border. *(New in v1.48.1.)* |
| **Ignore weeds & saplings during navigation** | The official app's switch *(v2.12.0)*: with Smart obstacle avoidance on, **On** lets the mower drive through weeds and thin saplings instead of steering around them; **Off** treats them as obstacles. Stored on the mower; only shown while obstacle avoidance is Smart. |

All three are stored **on the mower**, so they apply to scheduled mows and to mows started from the
official app too. When you change one, the Toolkit reads it back off the mower and only reports it
saved once the mower confirms it.

> **Fixed in v1.48.1:** any of these settings whose value is a "zero" — **Mow in rain → Off**, the
> **Charging Handbrake**, and **Follow Perimeter** — was being dropped on the way to the mower, which
> then kept whatever it already had. Choosing them appeared to work and changed nothing. They apply
> properly now.

The dropdowns no longer show "Select…" — each starts on your mower's real setting. Until the mower
has reported one, the control waits rather than showing a value it hasn't confirmed.

## 📱 Phone access & notifications 🧰

A free secure link to reach the toolkit from anywhere — **no account to create, no router
setup, no port forwarding** — plus a **QR code** to add it to your phone's home screen like
an app.

The address is **permanent**: it stays the same after the mower or the toolkit restarts, and
it's **verified to actually connect before the QR is shown**, so you never scan a dead link.

👉 **[Remote Access and Your Phone](Remote-Access-and-Phone)** — including what it means for
security, and how to turn it off.

**Push notifications** live in the same section: lock-screen notifications with no app and no Home
Assistant, through the phone's own browser, free. Turn it on from the phone: open the Toolkit from its
https away link, add it to the home screen (one tap on Android; two taps on iPhone, shown on the page),
and press **Turn on for this phone**. Same messages and the same **Which notifications** list as the
Home Assistant channel; one channel at a time. Full page: **[Push Notifications](Push-Notifications)**.

**Lymow's own notifications** *(v2.8.1)*: the messages the official app gets (mowing started, rain, charging
faults) arrive through the same channel, one per event. The **Notification level** shown there is the official
app's own per-mower setting; the Toolkit keeps it on **All** and it is locked, because the Toolkit also wakes up
and acts on those messages. What reaches your phone is still chosen in **Which notifications**.

**Stay connected all the time** *(v2.8.1, under Connectivity)*: a switch, off by default. When the mower has been
stopped for a minute with nothing to capture, the Toolkit disconnects from the Lymow cloud like the official app
does when it is closed, and connects again the moment Lymow says the mower started, resumed or stopped on an
error, when you open the page, send a command, before a Toolkit schedule, and for the camera. On = stay connected
around the clock, as before. See **[Advanced Data](Advanced-Data-Tab)** → Cloud traffic.

**Network priority** *(v2.8.6, under Connectivity)*: the mower's own setting, the same as the official app's
Settings → Network → Network Priority, for each mower. **WiFi preferred**: the mower uses Wi-Fi when it is available
and switches to 4G by itself if Wi-Fi drops. **4G preferred**: it always uses cellular data when 4G is available —
cellular data charges may apply. The Toolkit asks before switching and says when the mower has confirmed it.


## 🌱 Freshness thresholds 🧰

How many days before a zone turns orange, and how many before it turns red. Covered in
**[Calendar and Scheduling](Calendar-and-Scheduling)**.

## 🛰 RTK precision and link limits 🧰

How precise the GPS fix must be before the toolkit pauses the mower, and what a dropped radio link
does — both settable **per zone or channel**, not just globally, plus a "skip near the dock"
distance for each. These controls live in the map's **Precision heat (🛰)** and **Link heat (📡)**
settings, where you can see and select the zones.

👉 **[RTK and Link Heat Maps](RTK-and-Link-Heat-Maps)**

## 🔑 Dashboard password

The password protecting the web page itself — separate from your Lymow account. It's what
stops anyone else on your network (or on the internet, if you enabled the remote link) from
driving your mower. Pick a strong one.

## 🔔 Updates ✅

New in **v1.44.0**. Tells you when a new version is out and, on Windows, macOS and Linux, can
install it for you.

| Control | What it does |
|---|---|
| **Check for updates** | Look right now instead of waiting for the next scheduled check |
| **How often** | Hours, days, weekly, monthly — or never |
| **Install updates automatically** | Off by default. Installs at the time you set below |
| **Install at** | Time of day for automatic installs — pick one when the mower is normally docked |
| **Rollback Version** | Go back to an earlier version (v1.44.0 and newer only) |

It **never installs while a mower is working** — if **any** mower on the account is mowing, paused,
docking or returning, the update waits until they are all docked or idle rather than skipping the day
(every mower since v2.8.1, not only the one on screen).

**v2.8.1 switches automatic updates on once for every install** (at the time set here, when every mower is
idle), with a notice; turn it off here and it stays off. On Linux and macOS an update installs the new
version's packages before it swaps any file.

**Install at** runs on your **Time zone** section above, not on the
clock of the machine hosting it — a NAS or server is very often set to UTC. Fixed in v1.45.0.

On **Docker** and **Home Assistant** the Toolkit cannot replace itself, so its own automatic-install
controls are hidden there: Docker updates with `docker compose pull` (the Updates tab has step-by-step
**Turn on automatic updates** instructions with Watchtower, v2.8.1), and on Home Assistant the Toolkit
switches on Home Assistant's own **Auto update** and **Watchdog** for the add-on (v2.8.1) and shows both
switches here.

Only real releases are offered; test builds are never advertised. Checking asks GitHub's public
release page what the newest version is — nothing about you or your mower is sent, and you can
turn it off entirely.

Docker and Home Assistant show the notice but are updated their own way — see
**[Updating](Updating)**.

## Not finding a setting?

Some things live where you use them rather than in Settings:

| Looking for | It's here |
|---|---|
| Cut height, speed, pattern, angle, spacing, mow order | **Mowing settings** on the map — **[Cutting Settings](Cutting-Settings-Explained)** |
| Per-zone blade speed, per-zone RTK limits | Map overlay settings — **[RTK Heat Maps](RTK-and-Link-Heat-Maps)** |
| Mowed-paint color and clear | The overlay row on the map — **[Overview](Overview-Tab)** |
| Camera Wi-Fi/4G choice | **[Remote tab](Remote-Tab)** |
| Camera signal levels — reconnect level, minimum 4G, when Auto leaves and returns | **Camera** section above |
| Schedules | **[Calendar](Calendar-and-Scheduling)** |
