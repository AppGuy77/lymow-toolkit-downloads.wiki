🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt) · [🇨🇳 简体中文](Advanced-Data-Tab-zh) · [🇵🇱 Polski](Advanced-Data-Tab-pl) · [🇭🇷 Hrvatski](Advanced-Data-Tab-hr) · [🇸🇮 Slovenščina](Advanced-Data-Tab-sl) · [🇳🇴 Norsk bokmål](Advanced-Data-Tab-nb) · [🇲🇾 Bahasa Melayu](Advanced-Data-Tab-ms) · [🇮🇳 தமிழ்](Advanced-Data-Tab-ta)

# 📜 Advanced Data Tab

Everything advanced in one place, in collapsible sections. Nothing here is required for
day-to-day mowing — but this is where you look when something went wrong, and it's what makes
a good bug report.

## Mow history and lifetime totals 🧰

Your completed mows and the running totals: area cut, time spent, mows completed.

**Download it.** The Mowing history section has an **Export range** — Today, This week, Last 30 days,
All, or a custom from/to — with **📋 Copy · ⬇ CSV · ⬇ TXT**. The file is organized into three parts:
your **lifetime totals**, **every mow** in the range (date, zones, area, %, time and battery used), and
a **per-zone breakdown**. The per-zone settings are your **current** map settings, because the mower
stores which zones each mow cut and its area/time/%, but not the settings it used at the time. A big
**All** export reads the whole cloud history, so it can take a moment — the buttons show a spinner and
stay disabled until the file is ready, so one tap is enough.

## Live diagnostics 🧰

- **Motor & blade status** — drive and blade problems the mower reports, in plain English:
  overheat, jam/resistance, over-current, stuck, lift/tilt. Motor temperature and current draw
  are here too; high current means the motor is fighting something.
- **Toolkit computer** — free space on the drive the Toolkit's data lives on, live. Turns red
  under 2 GB: on Home Assistant that is the point at which add-on updates stop being offered and
  the database can fail. This panel still opens when Home Assistant's own Storage page will not.
  It also says when the drive is **read-only** (Linux does that after a disk error — the drive may be
  failing): nothing can be saved then, and mower commands still go out but report that no backup was kept.
- **RTK / GPS** — fix quality (No fix / Float / RTK fixed) as the Toolkit's verdict from the mower's
  positioning flag and the RTK receiver's own fresh reading (a note says which decided when they
  disagree), horizontal precision in meters,
  satellites tracked per band, signal-to-noise, and the age of the correction data from the
  base (lower is fresher and better).
- **Network / cellular** — which link the mower is on, Wi-Fi name and signal, LTE signal, SIM
  status.
- **Everything (all decoded fields)** — every value the mower sends, raw. Useful when someone asks you to check
  something specific.

Hover the **?** next to any value for a plain-English explanation of what it means.

## 🔋 Battery & charging *(v1.46, rebuilt in v1.49)*

A battery does three different things, and until v1.49 this log could only see one of them. It knew
whether the mower was charging, so **everything else was recorded as sitting on the dock** — including
finished mows. A run that used 63% of the battery over two hours appeared as *"On the dock, not
charging — 99% → 36%"*, and it dragged the parked-drain figure along with it.

Mowing, recharging and sitting on the dock are now three separate things.

**Mowing** — one trip away from the dock, from leaving it to coming back, including the drive home
and any remote driving. It shows what that trip cost: battery used per hour, and **how much lawn that
bought**, in your own units. That last number is the one to watch over a season — lawn cut per percent
of battery falling off is how blunt blades, thick growth or an aging pack show up before they surprise
you.

**Recharge** — one refill, from the percentage the mower docked at up to full, on a single line. A
docked Lymow does not charge to full and stop: it drifts down a few percent, tops itself back up, and
repeats, often dozens of times a day. A real refill is spread across many of those cycles, so they are
put back together — gaps included, because that time is part of how long it took. A small top-up on an
already-full pack is not counted as a recharge.

**On the dock** — the slow drain while parked, measured only from time genuinely spent parked.

Under those, the full connect-and-disconnect history is kept exactly as before, because that is what
makes a charging fault readable: any fault the mower reported at that moment is shown on its row,
which turns *"error 51 again"* into *"error 51 after it had been charging for forty minutes"*.

It opens with a plain-English summary of the last day, for example:

> Mowing used about 27% of the battery an hour over 2 runs. Recharging took about 1.2 hours to put
> back 63%. Parked on the dock it loses about 3% an hour. A fault was reported twice while charging:
> Charging not detected.

Rows recorded **before v1.49** are left as they are and counted toward neither figure — they cannot
say which of the two they were, and guessing would put mowing back into the dock number. Turning
**Record charging** off and on again starts a clean log.

One row per **change** of charging state, never one per reading, so a mower parked for a week does not
fill the file. Recording is on by default: it reads data the mower is already sending, so it adds no
cloud usage. There is a switch to stop new rows and a 🗑 to clear the history.

## ☁️ Cloud traffic 🧰 *(v2.8.1)*

How much the Toolkit talks to this mower through the Lymow cloud:

- **Messages sent in the last hour.**
- **Mode** — what it is doing right now, in one line:
  - **Asleep** — disconnected, nothing sent, like the official app when it is closed; Lymow's next message wakes it.
  - **Stopped** — nothing to capture, nothing sent; asleep within a minute.
  - **Charging** — the battery is read every 5 minutes for your *Fully charged* notification.
  - **Mowing** — one message every 30 seconds (the mower reports its position and status on its own); with a heat
    map on, every RTK reading the mower's board makes; with only a guard on, one every 15 seconds.
  - **This page is open** — status every 3 seconds, and the mowed-area painting every 3 seconds while it mows.
  - **Not answering** — the mower does not answer (switched off, no signal): one message a minute, asleep after
    5 minutes unless someone is looking.
- **Last answer from the mower** and **Connection** — connected, or asleep, and why it is kept connected ("a
  Toolkit schedule is due", "a guard is waiting to resume the mow", …).

When the mower is stopped with nothing to capture, the Toolkit disconnects a minute later and connects again the
moment Lymow says the mower started, resumed or stopped on an error, when you open the page or send a command,
before a Toolkit schedule and for the camera. **Stay connected all the time** (Settings → Connectivity)
keeps it connected, as before. Asleep is not "offline" to Home Assistant, which keeps the last values.

## Event log 🧰

**Keep for (days)** *(v2.9.2)*: the Event log, Telemetry history, Battery & charging and the RTK log each have a
**Keep for** box beside their switch. Each keeps its last 1–365 days (30 unless you change it); older entries are
removed every hour.

A dated history of everything that mattered. In Fleet Mode, **Show** picks **This tab's mower** or **All mowers** — every
mower's events in one list by time, each line starting with the mower's name *(v2.15.0)*; a downloaded log is named for
the mower whose events it holds.

- Every **change in what the mower is doing** — started, resumed, paused, heading home, docked,
  charging, fully charged, waiting, remote control, updating — and **who caused it**: the part of the
  Toolkit that sent the command (which button, rule or guard), or **not commanded by the Toolkit** when
  the official app, another Toolkit on the same account, or the mower itself did it. A start made by the
  mower's own schedule is named as such when the mower reports it. *(v2.8.0)*
- Start, resume and end lines **name the zones** — "2 of 5 zones", "all 5 zones", or "zones not reported
  yet" followed by a line naming them once the mower does — and colored markers make them easy to find:
  🟢 started, 🟡 paused, 🟣 resumed.
- Every **safety pause, auto-resume, and retry** — with the location and the readings that
  triggered it.
- Every **error and warning the mower reports, translated into plain English** — "Blade
  over-current", "Mower stuck", "Weak RTK signal", and so on.
- **Connection events** — link drops, reconnects, and account contention ("Another app is using this Lymow account's connection").
- **RTK base changes**, with the last 4 characters of each serial and who switched it.
- *(v2.8.1)* **📤 Sent to the mower** — every command the Toolkit sends, with what sent it, so "not
  commanded by the Toolkit" can be checked against the list. Every change in what the mower is doing is now
  recorded as it happens (not only the ones a regular check caught), driving the mower from the Remote tab is
  credited to the Toolkit, a mow the mower's own schedule started is named every time, and a start the mower
  announces a moment later gets a follow-up line.
- *(v2.8.1)* **Lymow's own messages** (📲 "Mowing has started…"), **Warnings & errors saved** and **Cancel
  mows the Toolkit didn't start: on/off** lines, and **😴 Disconnected from the cloud until it is needed / ⏰ Reconnected to the cloud** lines with the reason.

Every line carries its **date** as well as its time.

**It is kept on disk**, so it survives a restart, an update, or simply closing the browser — the
log you read in the morning still has last night in it.

**Record events** turns the mower's error and warning codes on or off; **everything else is always
logged** — starts, stops, docking, the Toolkit's own commands and safety actions. v2.8.0 switched it on
once for everyone.
Transient codes that flap during start-up (like "Location service init timeout") are logged
sparingly so they don't flood the list.

**📋 Copy** grabs what is on screen; **⬇️ Download (.txt)** saves the whole recorded log as a text file —
that's the single most useful thing to attach to a [bug report](Reporting-Bugs-and-Security).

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
- Sort it, filter by GNSS or LoRa, **📋 copy** it, or **export to CSV or TXT** — the download matches
  whichever tab you're on.
- Every row starts with **Mower** — which machine produced it, so logs from several machines stay
  identifiable — followed by **Status**: what that mower was doing at that moment (Mowing, Paused,
  Docking, Charging, Remote control and so on). Status is the context the rest of the row needs. A
  weak fix while the mower sits on the dock under the eaves is normal; the same numbers during
  **Mowing** are the fault you're chasing. Both columns are in the CSV and TXT downloads too, with
  the status written out in words.
- Then the sample time, and the readings: fix quality as the mower's own flag (**Fix q**) and the
  Toolkit's verdict (**Fix** — the flag raised by a fresh reading from the RTK receiver, the value the
  precision guard judges on) side by side, precision, correction age, LoRa throughput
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
2. The **Event log** — **⬇️ Download (.txt)** — covering the time it went wrong.
3. What you expected vs what happened, and the time it happened.
4. If it's RTK/link related: an **RTK log export**.

> ⚠️ **Before pasting anywhere public:** these exports can contain your **GPS coordinates**,
> which are your property's location. Don't paste raw map or position data into a public
> issue. See **[Reporting Bugs and Security Issues](Reporting-Bugs-and-Security)**.
