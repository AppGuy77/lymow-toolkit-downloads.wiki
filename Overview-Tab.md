🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt) · [🇨🇳 简体中文](Overview-Tab-zh) · [🇵🇱 Polski](Overview-Tab-pl) · [🇭🇷 Hrvatski](Overview-Tab-hr) · [🇸🇮 Slovenščina](Overview-Tab-sl) · [🇳🇴 Norsk bokmål](Overview-Tab-nb) · [🇲🇾 Bahasa Melayu](Overview-Tab-ms) · [🇮🇳 தமிழ்](Overview-Tab-ta)

# 📊 Overview Tab

Your main screen: live status, the map, and the controls that actually move the mower.

> **Two tags used throughout this wiki**
> ✅ **Also in the official app** — it changes a real setting on the mower or your account, so
> the official Lymow app sees it too.
> 🧰 **Toolkit-only** — the official app can't do this. It still acts on your real mower, but
> only while the toolkit is running.

## Arrange the page 🧩 🧰 *(v2.9)*

**🔒 Layout**, at the right end of the tab row, unlocks the Overview (and, on its own tab, the Remote) so you can
arrange it. Every page load starts locked, so nothing moves by mistake, and leaving the page locks it again.

- Drag a section by its **⠿** handle. The marker says where it will land:
  - a **blue line across the row** — *New row*: it gets a row of its own there;
  - an **orange line on a section** — *Same column*: it stacks in that section's column, above or below it;
  - an **orange outline** with a line on one side — *Beside*: a new column next to it, on that side (up to three
    columns in a row).
- Drag the **edge between two columns** to set their widths, and a section's **bottom edge** to set its height
  (double-click that edge to undo).
- **The status bar's items** *(v2.9.2)*: while unlocked, the map's status bar shows every item as a chip — tap one to
  show (✓) or hide (+) it: GPS / RTK, Battery, WiFi, 4G, Status, Mowing progress, Position, Last finished mow. The Remote
  keeps its own choice for its camera views; a phone and a computer each keep theirs.
- The layout is saved on the Toolkit, so every browser shows the same page. A phone shows one column, in the same
  order; turned sideways it uses its width.
- **Reset layout** (shown while unlocked) puts the page back the way it came.

**On a phone** *(v2.9.2)*, upright or sideways, the header and the tabs are in the **☰** menu in the upper-right
corner — the mower picker and its connection, the tabs, 🔒 Layout, the help and account buttons, and this network's
link — so the page starts at the top.

## Status bar 🧰

A compact bar across the top, which also overlays the fullscreen camera and the map:

- **RTK precision pin** — green = Fixed (centimeter precision), orange = Float (approximate),
  red = no fix — with the live number, e.g. ±0.02 m. The color is the Toolkit's verdict from two
  readings, the mower's positioning flag and the RTK receiver's own fresh status; when they
  disagree, the pin's hover says which one decided.
- **Battery** gauge and percentage.
- **Status** word — Mowing, Paused, Returning to dock, Charging, Error, and so on.
- **WiFi** and **4G** icons — which link the mower is actually using.

- **Progress %** of the current mow.
- **📡 link rate** — live bits-per-second on the RTK radio link.

## Dashboard 🧰

The tiles **above the map** show the same things in full: **Battery**, **Status**, **GPS / RTK**,
**WiFi / 4G** (WiFi line first, 4G under it), **Position**, **Mowing progress** and **Last finished
mow**. Three buttons sit beside the Dashboard heading: the round 💡 **light** — the same one as on
the camera (lit = on, dark = off, dashed = the mower has not reported its light yet); tap it to switch
the light, and see **[Remote tab](Remote-Tab)** for how the Toolkit confirms it with the mower — the
📷 **camera**, which opens this mower's own live camera popup (in Fleet Mode too: this mower only, never
the grid), and 🎯 **center**, which jumps the map to this mower. In Fleet Mode every row has its own three.

- **▾ / ▸ expands or collapses** the dashboard. Expanded shows every tile; collapsed shows only the
  tiles you kept, as one compact strip with a count — or just the title line when none are kept.
- **Tap a tile to keep it.** While expanded, a tap keeps a tile for the collapsed view and gives it a
  green outline; tap again to drop it. No checkboxes. Battery, Status and GPS / RTK are kept to begin
  with; drop them all and nothing comes back on its own.
- **What is remembered where.** Open or closed is a viewing choice, so it is kept on this device —
  open on a desktop, collapsed on a phone until you decide otherwise. The kept tiles are saved for
  that mower on the server, so every browser and phone shows the same strip.
- **In Fleet Mode** the dashboard is a tree: one row per mower, each with its own ▾ / ▸, outline
  color, 💡 light and tiles. The Dashboard button collapses the whole tree to one line (how many
  mowers); a row's button collapses that mower to its kept tiles.
- **The tiles fill the width** *(v2.9)*, and a tile with more to say gets more room.
- **Minimal** *(v2.9)*, the switch in the dashboard header, shows each tile's title and value only, on one line where
  they fit; a tile's details are in its tip. Phones start Minimal, and a phone and a computer each keep their own choice.

If the connection to the Lymow cloud is unhappy, the header says so honestly —
"reconnecting…", or "another app is using this account" when something else has taken the
single connection your account is allowed (see **[Troubleshooting](Troubleshooting)**).

## The map 🧰

Your real RTK zones, drawn over satellite or street imagery.

- **Satellite** and **Street map** toggle independently. Turn **both off** to hide the
  background entirely and show just your zones — fully offline, and much cleaner on a slow
  connection. The same choice applies to the mini-map in the camera views.
- **🔓 Unlock imagery** / **🔒 Lock imagery** — satellite photos are usually a few feet out of place. Unlock,
  **drag the photo** until it lines up with your real zones, then lock it again. **Your zones
  never move — only the background image does**. The alignment is **one setting per location and
  imagery provider**: every mower in that yard, every browser, the camera mini-maps and the phone link use
  the same one (a mower not assigned to a location shares one alignment for the whole account). With
  **two or more RTK bases**, each base gets its own alignment *(v2.8.0)* — see
  **[Multiple RTK bases](RTK-and-Link-Heat-Maps)**; the label beside the lock then says which base it is
  aligned for.
- The mower, dock, and RTK base are drawn at **true real-world size** (the mower is 22 inches
  wide) and stay correctly sized as you zoom. The mower glides smoothly between GPS updates
  instead of jumping.
- **📷 Camera icon** (upper right) opens the live view without leaving the map. The camera is no
  longer view-only: **Start mow / Pause / Resume**, **Dock** (which becomes **⚠ Clear Fault** on a fault) and
  **Cancel Task** sit right on the picture, so you can act on what you see — clear a fault, dock,
  cancel — without closing the camera. A banner tells you if the mower has stopped on a fault. A
  **Keep camera on** switch (in the pop-up and its fullscreen) keeps the live view running when you
  click into another window or minimize, instead of stopping to save data — it only affects this
  camera, never remote control, and on 4G it keeps using cellular data while the window is hidden.
- **🎯 Center on the mower** (just below the camera icon) jumps the map to the mower and zooms in
  on it — for when you've panned off looking at the whole property, or you're zoomed into a zone
  and can't find the machine. In Fleet Mode, with several mowers on the one map, it opens a picker
  so you choose which mower to center on; a mower that hasn't reported a live position yet is shown
  but grayed out. It only moves the map: the mower isn't touched, and your overlays and
  imagery alignment stay as they were. It zooms **in** only, so tapping it while you're already
  close re-centers without yanking you back out, and it doesn't keep following afterward.

### Map settings fold away

Every map control sits in one **Map settings** container above the map — the background and
imagery (Satellite, Street map, provider, imagery lock, extra maps, reload) and the overlays
(Mowed, Precision heat, Link heat, Freshness, Plot on Error). It folds to its title line with the ▸
beside its name. Folding hides the controls, not the paint: an overlay you switched on stays on the
map. *(v2.9.2)* Open or closed is saved for every phone or every computer, so all your phones show the same; closed on a
phone to begin with. In fullscreen the map fills the screen and these toggles sit below the status bar.

### Map overlays

### The mower selector

The dropdown at the top chooses which mower the Toolkit is controlling — every tab follows it. The
word after the name is that mower's reachability. Since **v1.48.2** it is re-checked as you use the
Toolkit, and while you are connected it comes from data actually arriving from that mower; before
that it was read once at startup and never again, so a mower that was asleep at that moment could
read **(offline)** for as long as the Toolkit ran, with its live data on the screen. If the state
cannot be confirmed, the name is shown on its own rather than a word that cannot be stood behind.

A row of toggles controls what's painted on top. Each one remembers whether you left it on.

| Overlay | What it shows |
|---|---|
| **Mowed** | The area actually cut, as the mower itself reports it — missed patches included |
| **🛰 Precision heat** | How good the GPS/RTK fix is across your property |
| **📡 Link heat** | How healthy the RTK base ↔ mower radio link is at each spot |
| **Freshness** | Each zone colored by how long since it was last fully mowed |
| **📍 Plot on Error** | Drops a marker where a mower hit a fault code you chose — across the whole fleet |

**Precision heat** and **Link heat** get their own page:
**[RTK and Link Heat Maps](RTK-and-Link-Heat-Maps)**. **Freshness** is covered in
**[Calendar and Scheduling](Calendar-and-Scheduling)**.

### The Mowed overlay in detail

This is the one that shows you **missed strips and overlap**.

- It paints **the ground the mower reports having cut** — not a guess, and not a thin trail of
  sampled points. It uses the mower's own account of the mowed area, the same thing the Lymow
  app draws, and that includes the **unmowed patches left inside a zone**, which show through
  so you can see exactly what got missed.
- It **keeps up while the mow is still running**, so you can watch the lawn fill in rather than
  waiting for the mow to end.
- Only where the mower really mows (inside your zones), **blue** where it's traveling through a
  channel, and **never** inside no-go areas or across open ground.
- **The paint shows only what your mower reported cutting.** Up to v1.48.1 a zone was filled in
  solid the moment the mower said it had finished it — which covered ground the mower never reached:
  around obstacles, strips it skipped, corners it could not get into. Since **v1.48.2** that
  whole-zone fill is gone, so a finished zone can show real gaps. That is deliberate: a gap on the
  map is a gap on the lawn. It applies to ordinary and cross-cut mows alike.
- It shows the **current mow session**, and survives pauses and mid-mow recharges.
- **Since v1.47 a new mow clears the paint only for the zones that mow will actually cut** —
  whether it came from the Toolkit, the official app, or a schedule. Mow the front and the back
  stays exactly as you left it. Before v1.47, any mow cleared the whole map for that mower.
- **A cross-cut's crossing sweep is painted in its own color** (orange by default), on top of the
  first sweep, so a strip it has not reached yet still shows as mowed underneath and stands out.
  The color and its transparency are set next to the **Cross-cut** checkbox — see
  [Cutting Settings](Cutting-Settings-Explained). Both colors stay on the map after the mow,
  including after a cancel and a return to the dock.
- The **color swatch** beside the toggle is the live square showing your chosen paint color;
  click it to change it. Your choice is saved across browsers.
- The **🗑️ button** erases the paint by hand. That erase is **permanent** — it won't
  reappear later, and it survives restarts — until you mow again.
- Turning the toggle **off only hides** the paint. Recording carries on in the background.
- Kept **per mower**, and survives panning, zooming, reconnects, app restarts, and switching
  mowers.

**Mows started from the official Lymow app.** When a mow is started from the official app — or by a
schedule set inside it — the mower never tells the Toolkit which zones that mow will cover; it only
reports zones as it finishes them. Mows started from the Toolkit are unaffected. In practice: if an
app-started mow is canceled part-way, the Toolkit cannot tell which zone that partial paint belongs
to, so it is cleared when the next mow starts rather than kept. Zones that finish are recorded
correctly either way.

### Plot on Error in detail 🧰

The **📍 Plot on Error** toggle drops a colored, tappable **marker on the map at the exact spot a mower
hit a fault** — so you can walk straight to the trouble spot on your lawn instead of guessing where an
error happened.

- Open its **⚙️** and pick the **error or warning codes** you care about (for example *E#44 — Bumper
  jammed*). The list is the same fault catalog the mower reports, so it never drifts. Press **＋** to add
  a code, **✕** to remove one, then **Save**.
- The codes and the marker color are **global — they apply to every mower**. This is Fleet Mode: each
  mower's faults appear on the one shared map, **live**, and every pin is **labeled with the mower** that
  raised it (hover a pin, or tap it, to see which one) so overlapping pins are never ambiguous.
- Each fault is pinned **where the mower was** when it happened — the same position as its map icon *(v2.9)*. When
  that moment carried no position, the pin uses the mower's **last known position** and is marked **approximate**
  (a dashed outline and a `~` on the label). It never invents a position.
- **Every occurrence is plotted** *(v2.9)*. The same code at the same spot joins one pin (**E16 ×3**, every time in its
  popup); another spot gets its own pin.
- Faults are plotted from the moment you **turn the overlay on**; there is no back-plotting of older faults. The pins
  **stay through reloads and restarts**, for mowers that are not connected too.
- In Fleet Mode with two or more RTK bases, the pins move with their mower's zones. A map with no GPS position says why
  it cannot plot, and a fault feed that fails says so.
- One **marker color** for all faults, set in the ⚙️ like the other map colors, and saved across
  browsers. Tap a marker for the mower, the code, the time, and the exact position.

### The map remembers where you left it *(v1.47)*

Your pan and zoom are kept **per mower**, so opening the Toolkit puts you back where you were
instead of snapping out to the whole yard. The **🔄️ button**, directly under the fullscreen
button, resets the view to the whole yard again.

### Cut-angle preview ✔️

When you select several zones at once, the cut-angle and cross-cut previews draw **each
zone's own angle** rather than forcing one shared angle across all of them — so a multi-zone
checkered preview is actually accurate.

### Selecting zones to mow ✅

Tap zones on the map to select them.

- **No artificial limits.** The toolkit lets you select and mow **any** zone — including zones
  across more than one map, and zones you just merged in the official app that don't have a
  name yet. It does not gray out or block zones as "unreachable." A zone is mowable whenever
  the **mower** has it enabled, which is the same rule the official app uses. If the mower
  genuinely can't get somewhere, *it* reports "Zone not reachable" — that call belongs to the
  Lymow firmware, not the toolkit.
- **Rename a zone — no Bluetooth needed.** Select one zone and press **Rename zone**. The new name
  goes to the mower over the cloud (the same channel the official app uses), and the toolkit
  **reads the map back** to confirm it applied before saying done. Handy for naming a freshly
  merged zone. The rename shows in the official app too.

More: **[Maps, Zones and Backups](Maps-Zones-and-Backups)**.

## Floating control bar 🧰 — this moves the real mower

Three big buttons pinned to the bottom of the screen, so they stay put while you scroll:

- **Start mow / Pause / Resume** — one button that follows the mower's state. If a mow **broke off
  part-way** — it went back to charge, or its own return-on-error took it home — this reads
  **Resume**, not Start mow, because the task is not finished. (Start mow there would begin a
  brand-new mow and throw away the rest of the cut.) While the mower is **driving to the dock**
  the only choice is **Pause**.
- **🏠 Dock** — sends it home, offering *Dock — recharge & resume* or *Dock & cancel — go home, abandon*. It
  automatically becomes **⚠ Clear Fault** when the mower has an error, so you can clear it
  from the same spot.
- **Cancel Task** — stops the mow where it is, without docking. It stays available for an
  unfinished mow sitting on the dock, so you can throw it away rather than resume it.

An unfinished mow also shows as **Mow on hold** with how far it got, instead of the previous mow's
result.

**Alerts on this page are for errors only** — errors and warnings from the mower, and the Toolkit's
attempts to clear and resume from them. Routine events (mow started, docked, settings written) go
to the **[Event log](Advanced-Data-Tab)** without interrupting you.

Every action that matters (Start, Cancel, Dock) asks for a quick confirmation first, and
confirmations appear in the **center of the screen** so they can't hide behind anything.

## Mower settings — beside the map ✂️

The four settings every mow is cut with sit in their own column **to the right of the map** on a
wide screen (under it on a phone): **Cut height**, **Blade speed** (Eco / Standard / Power / Turbo
as four buttons), **Mowing speed** and **Path spacing**. **Save** asks **Selected zones** or **All zones**
when zones are selected; with nothing selected it saves to all zones *(v2.10.3)*. It reads the values back from
the mower before it says they took. While the **Table** view of Mowing settings is showing *(v2.14.5)*, this column
is hidden — its four settings are the table's first columns — and the map and the table take the full width; during
a mow only **This mow only** stays. It comes back when you switch to Form or close the panel.

### This mow only *(v2.13.1)* ✅

While a mow is in progress, a **This mow only** panel sits at the top of Mower settings: **Cut height**, **Blade speed**
and **Mowing speed** for the mow that is running — every zone in it — without touching your saved zone settings. It is
the official app's "task in progress" settings. Press **Apply to this mow**: if the mower is cutting, the Toolkit
**pauses it, makes the change, and resumes**; if it is already paused, the change applies and it **stays paused** for you
to resume when you are ready. The panel says whether the mower **accepted or refused** the change — the mower decides,
the Toolkit never just says "sent". A mower stopped on a fault must be cleared first.

## Mowing settings ✂️

The **Cutting & scheduling** box — under the map on a wide screen, after Mower settings on a phone —
holds the **Cutting parameters** button, **Schedule a mow**, **Multi-pass (catch-up)** and **Adjust cut
angle offset**. Cutting parameters opens everything else about *how* it cuts, in four groups that fold
open or closed with the ▸ beside their names — **Cut pattern** (pattern, angle,
mow order, live stripe preview), **Obstacles**, **Perimeter** (edge laps and direction) and
**Channel settings**. Each group remembers whether you left it open, on this device. One
**Save** button keeps what you changed, and the mower uses it from your next mow.

**Form or Table** *(v2.13)*: the switch at the top of Mowing settings. **Form** is the panel described above.
**Table** shows every zone as a row and every cutting setting as a column, with an **All zones** row on top, so
you can compare zones and change several at once — press Save and each changed cell goes to its zone, a change in
the All zones row to every zone. A zone's own value is marked green, an unsaved cell orange (a count beside the
switch says how many), and the cross-cut angle shows only on a Chess Board row. Tap a column's name (on a phone, a
setting's name) to **sort** the zones by it, and tap again to reverse *(v2.14.5)*; or drag a zone by its **⇅** handle to
put it where you want. The order is remembered for every browser and phone and does not change the order the mower
mows in. Hover or tap a zone's name to see **its cut lines** at the angle the table shows; while you change its Strip
angle, Pattern or Cross-cut angle the picture sits next to the box and follows what you type — on a phone, above the
keypad *(v2.14.5)*. On a phone the grid turns sideways with the setting names pinned; in Fleet Mode each
mower gets its own table. The choice is remembered.

There's one rule that decides whether a setting saves to specific zones or to everything, and
it's worth understanding before you change anything:

👉 **[Cutting Settings Explained](Cutting-Settings-Explained)**

## Multi-pass (catch-up) mow ⧉ 🧰

For tall or overgrown grass: mow the selected zones **several times in one run**, each pass at
its **own cut height**, so you bring the grass down gradually instead of scalping it.

- Turn on **⧉ Multi-pass (catch-up)** under the map controls.
- Drag **Number of passes** (1–9) — that many cut-height bars appear, one per pass.
- Optionally tick **Cut each pass at a different angle** for a cleaner cross-hatched finish.
- **Perimeter (edge)** controls when the edge gets mowed: **Every pass (recommended)** (default),
  **First pass only**, or **Last pass only**.
- Each pass can also carry its own **path spacing**, **mowing speed**, **blade speed** and
  **pattern** — not just height. Every pass is set up on the mower and confirmed before it starts
  cutting, and if a pass cannot be set up the run **stops and tells you which setting failed**
  rather than mowing it at the previous pass's settings.
- Press **Start mow**. It runs **on your computer** — you can close the page. The progress
  card shows **Pass X/N** and the overall percentage.
- **It does not drive home between passes.** The mower normally returns to the dock the moment a mow
  finishes; between passes that trip cuts nothing, so the Toolkit picks the next pass up from where
  the mower stands. If the battery is genuinely low it is allowed to go and charge as usual.
- Your saved cut height and angle are **put back automatically** when the run finishes or is
  canceled.
- **Do Not Disturb hours** *(v2.13)*: if they begin mid-run, the mower's own task is left alone (the mower parks
  for the hours), the next pass waits until they end, and if the mower has not carried on by itself a few minutes
  after they end, the Toolkit sends it back out to finish. The Event log says when the hours began.

## Use Multiple Maps 🧩 🧰

Lay another saved map's zones over the current one, tap zones across **both** maps in the
order you want, and mow them all in one run. Both maps must use the same dock and RTK base so
they line up. The official app can't mow across maps at all.
See **[Maps, Zones and Backups](Maps-Zones-and-Backups)**.

## Multi-mower safety 🔒 🧰

If you have more than one mower, each mower's map is kept isolated. Switching mowers shows
**"Loading this mower's current map…"** until that mower's own live map has arrived, so a
command can never be sent against another mower's map — which could make a robot lose its
position.

## Completion, history, and notifications 🧰

- **Accurate completion.** When a mow ends, the toolkit reads the mower's **own end-of-task
  report** — so you get the exact completion percentage and whether it **Completed** or was
  **Canceled**, not an estimate. Each finished mow (percentage, area, run time) is saved to
  your history.
- **Notifications** the moment the mower starts mowing, pauses, resumes, heads back to the
  dock, or starts charging — plus the mower's own alerts, like rain detected → returning to
  dock, charging trouble, and new firmware available.

## Live diagnostics 🧰

Below the map: **motor and blade status** (overheat, jam/resistance, over-current, stuck,
lift/tilt) in plain English, plus **RTK/GPS** and **network/cellular** read-outs. The full set
lives in **[Advanced Data](Advanced-Data-Tab)**.
