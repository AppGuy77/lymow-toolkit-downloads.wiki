# Cutting Settings Explained

Open **Cutting parameters** from the map on the **[Overview tab](Overview-Tab)**. Everything is
sliders (easy on a phone), with a **live cut-angle preview** drawing the mowing stripes on your
zones as you drag.

One **Save all settings** button saves **both** groups below together, and your choices are
**remembered** — they don't bounce back to old values, and they survive a fresh browser.

---

## 🔑 The one rule that decides where a setting goes

> **Zones selected on the map → every setting in the panel saves to THOSE ZONES.**
> **Nothing selected → the setting is GLOBAL, for all zones.**

That's it. It covers height, speed, angle, pattern, cross-cut, spacing, perimeter, and
obstacle settings.

Zones with different settings **mow together in one run** — each zone carries its own settings
on the mower, so the run doesn't have to be split up.

Per-zone settings are ✅ **stored on the mower**: path spacing, pattern, cross-cut angle, mow
order, perimeter laps and direction, no-go laps, obstacle detection, edge following, outer
discharge, cut height, mowing speed and blade speed all save to the zone you selected. Zones you
haven't customized follow your global settings and change with them. **Map config scan**
(Settings → Advanced) lists, for every zone, what it stores on its own and what it will mow with.

---

## Group 1 — Live settings ✅ *(apply instantly, even mid-mow)*

These are real mower settings, so the official Lymow app sees them too.

| Setting | Notes |
|---|---|
| **Cut height** | The deck height. Changes apply immediately, even while mowing. |
| **Mowing speed** | How fast it drives while cutting. Applied at the **start of a mow** — see the note below. |
| **Blade speed** | **Eco · Standard · Power · Turbo** — see below. |
| **Channel-crossing height** | Deck height used while traveling through a channel. |
| **Channel obstacle mode** | Obstacle behavior in channels; default **Smart**. |

The **channel-travel settings** (obstacle detection, deck height, wheel-lift) are saved by the
toolkit and **re-applied at every mow start**, so they can't quietly revert to the mower's
defaults.

> **About mowing speed:** there is no cloud command that changes drive speed *during* a mow —
> in the official app that's a Bluetooth-only control. So mowing speed takes effect at the
> **start** of each mow. The toolkit doesn't show a live slider that would do nothing.

### Blade speed is a level, not an RPM

The mower accepts **four blade levels**:

| Level | |
|---|---|
| 1 | **Eco** |
| 2 | **Standard** |
| 3 | **Power** |
| 4 | **Turbo** |

The toolkit shows the names only, on purpose. Earlier versions offered an RPM number (3000–6000),
which the mower clamped to its maximum — meaning the blade ran at **Turbo all the time**
regardless of what you set. That's fixed; if you set an RPM in an old version, it's migrated to
the matching level.

(The **measured** RPM the blade is actually turning at is a separate, real reading — it's in
**[Advanced Data](Advanced-Data-Tab)** diagnostics.)

### Per-zone blade speed ✅

You can set a blade level **per zone**, and it is stored on the mower with that zone's other
settings. The toolkit also switches the level live as the mower enters a zone, so a level you
change mid-mow takes effect straight away.

---

## Group 2 — Map settings ✅ *(saved into the map when no zones are selected)*

These are written into the map itself, the same careful way the official app does it:

> **The mower must be idle**, and **only what you changed is written** (read-merge-write) — so
> saving one setting can't accidentally reset the others.

| Setting | Options |
|---|---|
| **Cut angle** | **Optimized**, or a fixed angle 0–180° |
| **Cross-cut angle** | The crossing angle used by Chess Board |
| **Cross-cut paint color** | The color the map paints the crossing sweep (v1.47) |
| **Cross-cut transparency** | How see-through that color is, so you can compare the two sweeps (v1.47) |
| **Path spacing** | **25 / 30 / 35 cm** (the values the mower accepts) |
| **Mow order** | **Interior first**, **Perimeter first**, or **Interior only** |
| **Perimeter laps** | How many edge laps |
| **Perimeter direction** | **Clockwise**, **Counter-clockwise**, or **Random** |
| **No-go border laps** | Laps around no-go areas |
| **Obstacle avoidance** | On/off |
| **Perimeter obstacle detection** | On/off |
| **Edge following** | **Precise** or **Offset** |
| **Outer discharge** | On/off |

**Every one of these is confirmed on the mower after it's written** — including settings set to
their "off" or zero value. That matters: those used to be silently dropped on the way to the
mower, so choosing "Perimeter first" (or turning something off) appeared to save but never
actually applied. If a write doesn't confirm, the toolkit tells you instead of claiming success.

---

## 🎨 Mow pattern ✅

| Pattern | What it does |
|---|---|
| **Zigzag** | The standard back-and-forth. |
| **Chess Board** | Cross-cut / checkered — two crossing passes, at your chosen crossing angle. |
| **Adaptive Zigzag** | Zigzag that adapts to the zone shape. |

The checkered pattern is sent with the exact combination of settings the mower needs to lay
down both crossing passes correctly — verified on a real machine. If Chess Board never seemed
to work for you before, this is why.

### Seeing what the crossing sweep covered *(v1.47)*

A cross-cut mows the same zone **twice, in two directions**. Both used to be painted the same
green, so there was no way to tell whether the second sweep had missed a strip.

The crossing sweep is now painted in **its own color** — orange by default — on top of the first.
Anywhere it has not reached yet still shows as mowed underneath, so a miss stands out while it is
still worth doing something about.

Both the color and **how see-through it is** sit right next to the **Cross-cut** checkbox, here and
in the multi-pass panel. It is one setting: change it in either place and the other follows. Turn
the transparency down to see the first sweep through the second and compare them.

Both colors stay on the map after the mow — through a completed mow, a cancelled one, and a return
to the dock. Starting a new mow clears the paint **only for the zones that mow will actually cut**;
everything else stays as you left it. The 🗑️ button still clears everything for that mower.

---

## ⧉ Multi-pass (catch-up) mow 🧰

For tall or overgrown grass — mow the same zones several times in one run, bringing the grass down
gradually instead of scalping it. Full detail on the **[Overview tab](Overview-Tab)** page.

**Each pass carries its own three settings:**

| Per pass | |
|---|---|
| **Cut height** | how low that pass goes |
| **Mowing speed** | slower cuts better in thick grass and is gentler on the blade motor |
| **Blade speed** | Eco / Standard / Power / Turbo for that pass |
| **Path spacing** | how far apart that pass lays its lines (25/30/35 cm) — run wider early to clear the bulk, tighter on the finish |

So a two-pass run can crawl through the first pass at Turbo and 4", then finish quicker and quieter
at 2". Your normal settings are put back automatically when the run ends.

### Cross-cut a pass

Set it **in the multi-pass panel itself**, under Perimeter (edge) — tick **Add a cross-cut
(checkered) pass** and choose:

- **Last pass only** — the usual choice. Regular passes bring the grass down; the finish pass is
  cross-cut at your final height.
- **First pass only**
- **Every pass**

The crossing angle is set right there too. A cross-cut pass is switched to the **Optimized** cut
angle automatically, because the checkered pattern needs it on this mower — a fixed angle makes it
mow one pass and dock. Your normal pattern is restored when the run finishes.

**Regular-pass cut angle** lets the non-cross passes use a fixed angle even while you're
cross-cutting, and **Cut each pass at a different angle** fans the passes out *from* your angle (not
from 0°). That box is unavailable only when there's nothing to rotate from — an Optimized angle with
no cross-cut pass.

## Practical recipes

**"My grass got away from me."**
Multi-pass, 3 passes, heights stepping down (e.g. high → middle → your normal height), tick
*Cut each pass at a different angle*, Perimeter = *Last pass only*.

**"I want stripes that don't wear a pattern into the lawn."**
Set a fixed cut angle, then in the **[scheduler](Calendar-and-Scheduling)** turn on **Rotate
the cut angle +30° each run**.

**"One zone is rough and one is a showpiece."**
Select the rough zone → set a higher cut height, Power blade, wider spacing → Save. Select
nothing → set your normal settings as the global default → Save. The toolkit sequences them at
mow time.

**"It scalps near the edge."**
Try **Edge following: Offset** and fewer perimeter laps, and check the cut height in that zone
specifically.

**"The checkered look isn't showing."**
Pattern = **Chess Board**, and set a **cross-cut angle** clearly different from the main cut
angle (45–90° apart reads best).
