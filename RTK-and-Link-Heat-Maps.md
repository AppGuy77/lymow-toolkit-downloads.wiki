# RTK and Link Heat Maps

Two independent heat overlays on the map, each with its own ⚙️ settings. Show either, both, or
neither. They're 🧰 toolkit-only, they're built from **every mow you do**, and they add **no
extra cloud usage** — the data is already flowing.

They answer two different questions, and knowing which is which saves a lot of guessing.

## First, the two things that can go wrong

Your mower positions itself with **RTK GPS**: it gets satellite signals *and* a correction
stream from your **RTK base station**, sent over a **LoRa radio link**. Both have to work.

| Overlay | Question it answers | Typical cause of a bad patch |
|---|---|---|
| 🛰 **Accuracy heat** | *Can the mower see the sky well enough here?* | Trees, buildings, fences, signal bouncing off walls |
| 📡 **Link heat** | *Can the mower still hear the base station here?* | Distance, terrain, a wall or slope between base and mower |

**A mower that wanders out of bounds is usually a Link problem, not an Accuracy problem.** When
the radio link drops, corrections stop arriving and the position drifts.

## 🛰 Accuracy heat

A colored grid showing how good the **satellite (RTK) position fix** is across your property —
sharp / degraded / poor.

Use it to:

- **Site your RTK base.** Move it, mow, compare. This is the fastest way to find a genuinely
  better spot rather than guessing.
- **Find problem corners** — that one bed under the trees where it always gets twitchy.
- **Decide where to loosen or tighten limits** (below).

## 📡 Link heat

How healthy the **base ↔ mower radio link** is at each spot. This is the one that finds
**dead-comm zones** and the real **range and terrain limits** of your setup.

If a far corner is consistently red here, no amount of GPS tuning helps — the mower can't hear
its base there. Move the base higher or more central, or accept that corner needs a different
approach.

## How to read them

- Both weight **recent passes more heavily**, so a **persistent** dead zone stands out clearly
  while a one-off blip fades away. That's deliberate — it stops one bad afternoon from
  permanently staining the map.
- **Hover anywhere** to read the exact numbers for that spot.
- **Pick your own colors** for every band from a palette — no typing hex codes.
- They only paint **where the mower has actually driven**. Blank areas mean no data yet, not
  good data.

## 📡 Automatic drop log 🧰

If your mower **randomly loses the RTK link and goes offline** — then comes back minutes later,
sometimes after wandering out of bounds — this catches it for you.

The toolkit records **every drop and recovery on its own**, with:

- a **timestamp**
- the **location** it happened
- the **link values** at the time

So an infrequent, random dropout gets captured **without you sitting and watching a diagnostics
screen waiting for it**. Read it in the **Link heat ⚙️**.

This is the single most useful thing to attach when reporting a "my mower keeps going offline"
problem.

## 🛰 Per-zone RTK accuracy limits 🧰

You can set **how precise the GPS fix must be before the toolkit pauses the mower** — and set it
**separately for each zone or channel**.

Why that matters: one global threshold forces an impossible choice if your property is mixed.
Strict enough for the strip beside the road means the mower stops constantly in the open field;
loose enough for the field means no real protection where it counts.

So:

- **Looser** in wide-open areas where a moment of drift is harmless.
- **Stricter** near a road, a drop-off, a pond, or a flower bed.
- Where zones **overlap**, the **strictest** limit applies.
- There's a **radius around the dock where the check is skipped**, because the fix is normally
  poor right at the dock — without that grace zone, the guard would stop the mower from ever
  leaving.

These controls live in the map's **Accuracy heat (🛰)** and **Link heat (📡)** settings, where
you can see and select the zones you're setting them for.

The guards that act on these limits — pausing and resuming the mow — are on the
**[Safety Guards and Auto-Recovery](Safety-Guards-and-Auto-Recovery)** page.

## A practical workflow

1. **Mow normally for a week or two.** Let both heat maps fill in.
2. **Look at Link heat first.** Any consistently bad area is a base-placement or terrain
   problem — fix that before tuning anything else.
3. **Then look at Accuracy heat.** Persistent poor patches under trees or beside the house are
   physics; plan around them.
4. **Set per-zone limits** — strict where a mistake is expensive, loose where it isn't.
5. **Turn on the guards** in **[Settings](Settings-Tab)** so the mower actually pauses instead
   of cutting blind.
6. **Check the drop log** after any "it went offline again" incident.

## Related

- Live numbers and the RTK recorder: **[Advanced Data](Advanced-Data-Tab)**
- What pauses and resumes the mow: **[Safety Guards](Safety-Guards-and-Auto-Recovery)**
