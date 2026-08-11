# 📜 Advanced Data Tab

Everything advanced in one place, in collapsible sections. Nothing here is required for
day-to-day mowing — but this is where you look when something went wrong, and it's what makes
a good bug report.

## Mow history and lifetime totals 🧰

Your completed mows and the running totals: area cut, time spent, mows completed.

## Live diagnostics 🧰

- **Motor and blade** — drive and blade problems the mower reports, in plain English:
  overheat, jam/resistance, over-current, stuck, lift/tilt. Motor temperature and current draw
  are here too; high current means the motor is fighting something.
- **RTK / GPS** — fix quality (No fix / Float / RTK fixed), horizontal precision in meters,
  satellites tracked per band, signal-to-noise, and the age of the correction data from the
  base (lower is fresher and better).
- **Network / cellular** — which link the mower is on, Wi-Fi name and signal, LTE signal, SIM
  status.
- **"Everything"** — every value the mower sends, raw. Useful when someone asks you to check
  something specific.

Hover the **?** next to any value for a plain-English explanation of what it means.

## 🔋 Battery & charging *(v1.46)*

A docked Lymow does not charge to full and stop. It drifts down a few percent, tops itself back up,
and repeats — often dozens of times a day. Each reconnection is a chance for a charging fault, and
none of that used to be visible anywhere.

This log records every time the mower **connected to or left the charger**: how much charge it
gained, how long that took, and how fast it **drains while parked**. Any fault the mower reported at
that moment is shown on the row — which is what turns *"error 51 again"* into *"error 51 after it had
been charging for forty minutes"*.

It opens with a plain-English summary of the last day, for example:

> It connected to the charger 38 times, gaining about 4% each time over roughly 8 minutes. Between
> charges it loses about 8% an hour sitting on the dock. A fault was reported twice while charging:
> Charging not detected.

One row per **change** of charging state, never one per reading, so a mower parked for a week does not
fill the file. Recording is on by default: it reads data the mower is already sending, so it adds no
cloud usage. There is a switch to stop new rows and a 🗑 to clear the history.

## Event log 🧰

A timestamped history of everything that mattered:

- Every **safety pause, auto-resume, and retry** — with the location and the readings that
  triggered it.
- Every **error and warning the mower reports, translated into plain English** — "Blade
  Over-Current", "Mower Stuck", "Weak RTK Signal", and so on.
- **Connection events** — link drops, reconnects, and account contention ("another app is
  using this account").

**It is kept on disk**, so it survives a restart, an update, or simply closing the browser — the
log you read in the morning still has last night in it.

You can turn the error/warning stream on or off; **safety actions are always logged**.
Transient codes that flap during start-up (like "Location service init timeout") are logged
sparingly so they don't flood the list.

**📋 Copy** grabs the whole log in one tap — that's the single most useful thing to attach to
a [bug report](Reporting-Bugs-and-Security).

## RTK logs 🧰

For tracking down LoRa radio or GPS navigation problems.

- A live **bits-per-second** and **precision** readout in the header.
- An optional **recorder** that logs GPS and LoRa data together, **one row per heartbeat**. It
  keeps recording **with no browser open**.
- Since **v1.48.2**, while recording is on the Toolkit asks the mower **about every 2 seconds**
  instead of the usual 30 with nobody watching — as fast as the mower will answer. That matters:
  before, the log showed how often *the Toolkit* was asking rather than how often *your mower* was
  reporting, so a mower reporting quickly looked identical to one reporting slowly. **It uses
  noticeably more data while it is switched on — turn it off when you have finished capturing.**
- Sort it, filter by GPS or LoRa, **📋 copy** it, or **export to CSV or TXT** — the download matches
  whichever tab you're on.
- Every row starts with **Mower** — which machine produced it, so logs from several machines stay
  identifiable — followed by **Status**: what that mower was doing at that moment (Mowing, Paused,
  Docking, Charging, Remote control and so on). Status is the context the rest of the row needs. A
  weak fix while the mower sits on the dock under the eaves is normal; the same numbers during
  **Mowing** are the fault you're chasing. Both columns are in the CSV and TXT downloads too, with
  the status written out in words.
- Then the sample time, and the readings: fix quality and precision, correction age, LoRa throughput
  per channel, base status and error rate, **total satellites and counts per band (L1/L2/L5)**,
  **signal-to-noise per band**, **radio interference (CW)** and **receiver gain (PAG)** per channel,
  and position.
- Logs you recorded **before v1.41.1** show both columns as well — the status was always being
  recorded, it just wasn't displayed. Nothing needs re-recording.

> Not sure what a column means? The **📖 glossary** (beside the version in the header) defines every
> one of them, spells out every abbreviation, and explains all 113 mower error and warning codes.

If your mower randomly drops its RTK link and wanders, turn the recorder on and let it run —
then export the window around the incident. Also see the automatic **drop log** in
**[RTK and Link Heat Maps](RTK-and-Link-Heat-Maps)**, which captures drops on its own without
you watching.

## Telemetry history and field scanners 🧰

A rolling history of the mower's data, plus research tools that scan the live data for new or
unknown fields — this is how the toolkit keeps growing as the mower's firmware changes.
**📋 Copy** grabs the full scan output.

These are read-only observation tools. They're safe to run and they don't change anything on
the mower.

## What to send with a bug report

1. Your **version** (shown in the header).
2. The **Event log** copy, covering the time it went wrong.
3. What you expected vs what happened, and the time it happened.
4. If it's RTK/link related: an **RTK log export**.

> ⚠️ **Before pasting anywhere public:** these exports can contain your **GPS coordinates**,
> which are your property's location. Don't paste raw map or position data into a public
> issue. See **[Reporting Bugs and Security Issues](Reporting-Bugs-and-Security)**.
