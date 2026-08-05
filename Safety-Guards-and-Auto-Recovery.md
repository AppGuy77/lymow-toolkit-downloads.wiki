# Safety Guards and Auto-Recovery

🧰 **Toolkit-only.** This runs in the background, watches both the mower's **status** and its
**error and warning codes**, and steps in automatically — pausing the mow when conditions go
bad, and clearing faults and resuming when they're the everyday false alarms.

Configure it all in **[Settings](Settings-Tab)**. Every option has a **?** hover explaining it
in plain English, and each part can be turned on or off independently.

> ### ⚠️ Read this before you rely on any of it
> - **It only works while the toolkit is running.** That's why the always-on background
>   service matters. Toolkit off = no guards.
> - **It is not a substitute for supervision.** Nothing here makes the mower safe to leave
>   around people, pets, or hands. See **[Safety and Disclaimer](Safety-and-Disclaimer)**.
> - **The mower's own firmware still has the final say.** It will refuse to move while a real
>   hazard — like being lifted or tilted — persists, no matter what the toolkit asks for. That
>   is exactly as it should be.

---

## Any fault → automatic recovery

When the mower stops on a fault — motor stop, camera signal lost, bumper, blade — the toolkit
waits your chosen delay, then **clears the error and resumes**. The same two steps you'd do by
hand, without you walking outside.

How it protects you from an infinite loop:

- Each **separate** stop during a mow gets a **fresh** set of retries.
- A fault that **bounces straight back** keeps counting toward your **Max restart tries** cap.
- Once the cap is hit, the toolkit **stops trying**, leaves the mower **paused**, and **alerts
  you**. That cap is your safety limit — set it deliberately.

Alerts name the **actual fault** — e.g. *"Camera signal lost (#32)"* — and tell you that
recovery is coming, so you're never guessing what it's doing.

**The resume is confirmed, not assumed** (v1.45.0). Sending the command and reporting success is
not the same thing as the mower moving — before v1.45.0 the Toolkit did the former, and after a
raised cutting deck only about one mower in four actually got going again. It now watches the
mower's own status and **keeps re-sending until the mower is really working**, then records the
outcome in the event log: **`resume_confirmed`** with the number of attempts it took, or
**`resume_not_confirmed`** with the state the mower is stuck in. If your mower does not restart,
that second entry is what to look for — and worth including if you report it.

## 🛟 Raise the deck to get unstuck

A mower bogged down in heavy grass usually reports a **blade jam**; one grounded out on terrain
reports **stuck** or a **wheel slip**. In both cases lifting the cutting deck is normally all it takes
to let it drive out.

With this on, recovery becomes: **clear the error → raise the deck to its highest setting → resume**.
It then returns to your normal height once the mower has been cutting **cleanly** for the time you
set — any new fault restarts that clock, so the deck is never lowered straight back into the patch
that jammed it.

| Setting | |
|---|---|
| **Raise the deck to get unstuck** | On/off — **off by default**, since it changes the cut height on your lawn |
| **Deck-raise attempts** | 1–5, default **2** |
| **Return to normal height after** | Seconds of clean mowing, default **90** |

- Used **only** for jam / stuck / slip faults. A bumper, battery, GPS or camera fault never raises the
  deck — a higher deck fixes none of those.
- **Capped on purpose.** Once your attempts are used up the toolkit stops, leaves the mower paused and
  alerts you. A blade that is genuinely jammed, or a mower truly stuck even at maximum height, must
  not be retried forever.
- The height is **always put back** — including if the mow ends, you cancel, or the toolkit restarts
  mid-rescue. It is never left raised.
- Every raise and return lands in the **Event log** with the heights and the attempt number.

## Blade resistance — jam, stuck, over-current, over-temperature

Catches a struggling or stopped blade **even when the mower still reports that it's "Mowing"**.
It pauses the mower and recovers on the same settings as above.

This is the one that saves a blade motor from cooking itself in wet, thick grass.

## Bumper jam (error 44 / "E44")

The most common **false alarm** on these machines. When enabled, the toolkit **clears it and
resumes**, retrying every few seconds — you set how many tries, or unlimited.

Since v1.45.0 it waits out **Wait before restart (seconds)** first, like every other fault. It
used to clear instantly whatever you had set there, which made the setting look broken.

## Stuck / resistance ("Escaping")

Pauses the mower when it's fighting to free itself, rather than letting it grind away.

## 🛰 RTK precision guard

Pauses the mow when **position quality degrades** — bad sky view, drifting fix — and resumes
when it recovers, so it isn't cutting while it's unsure where it is.

You choose the triggers:

- a **"worse than" precision** slider
- **pause on Float** fix
- **pause on No-fix**

Thresholds can be set **per zone or channel** — strict beside a road, loose in the open field —
with a **grace radius around the dock** where the check is skipped (the fix is normally poor
right at the dock, and without the grace the mower could never leave). See
**[RTK and Link Heat Maps](RTK-and-Link-Heat-Maps)**.

Every pause and resume is **logged with the location and the precision** at the time.

## 📡 RTK link guard

A **separate, independent** guard that pauses the mow the moment the **radio link between the
RTK base and the mower drops**.

This is the failure mode where a mower stops receiving corrections and **drifts out of bounds**,
and it's a different problem from a poor satellite fix — which is why it's a different guard.

- It **pauses in place**, waits, and **auto-resumes** once the link is stably back.
- It deliberately **won't auto-dock**, because docking needs the link too.
- Optional: *also pause when the link is only weak*, not just fully dropped.
- **Per zone and per channel:** LoRa dead spots follow the terrain, and in many of them the mower
  tracks fine on its camera — so each zone or channel can be set to **pause as normal**, **only on
  a full drop** (ignore a weak link there), or **never pause here**. Strictest wins where they
  overlap, and a per-zone setting can only ever be looser than your global one.
- **Skip near the dock:** a dock in a garage or barn is a permanent dead spot; you can tell the
  guard to leave the mower alone within a set distance of it, so it stops getting stranded in the
  one place it must be able to drive out of.

Both are set in the map's 📡 **Link heat ⚙️** — see
**[RTK and Link Heat Maps](RTK-and-Link-Heat-Maps)**.

Run it alongside the precision guard, either alone, or neither — they cooperate, so they never
fight each other over when to resume. Every pause and resume is logged with the location and
the link values.

## Low battery (#31) → return to dock

A low-battery error sends the mower to **charge and then auto-resume**, instead of stranding it
somewhere in the yard.

---

## 🏠 The mower's own "return to dock on an error"

Your mower has its **own** setting that sends it home the moment it hits any error. It is the same
setting as in the official Lymow app, and the Toolkit now shows and sets it (**Settings → Safety**)
so the two can never disagree.

**It overrides auto-resume, and it always wins.** The mower acts within seconds of an error, while
auto-resume deliberately waits (15 seconds by default) before clearing and resuming. So with this
on, the usual outcome is a mower found **charging on the dock with an unfinished mow** rather than
one that got itself going again.

- Leave it **on** if you would rather a mower in trouble parks itself safely at home.
- Turn it **off** if you want auto-resume to get it going again where it stopped.

Because the two cannot both work, **turning on Enable safety auto-pause turns this off on the
mower** — really sends it, and shows the toggle locked off with the reason. Before v1.45.0 the
Toolkit said it had done that but never sent anything, so the mower kept driving itself home while
the screen said otherwise.

Either way, the Toolkit records the hand-off in the event log, and if the task never finished it
**sends the mower back out once it has charged**.

## What gets logged

Every safety pause, auto-resume, and retry goes to the **Event log** in
**[Advanced Data](Advanced-Data-Tab)**, with a timestamp, the location, and the readings that
triggered it. Safety actions are **always** logged, even if you've turned the general
error/warning stream off.

**The log is kept on disk.** It survives restarts, updates, and closing the browser — so "what did
the Toolkit do at 3am?" is a question you can actually answer the next morning.

**📋 Copy** on that log is what to attach to a bug report.

## Suggested starting configuration

| Guard | Suggested |
|---|---|
| Bumper jam (E44) auto-clear | **On** — it's nearly always a false alarm |
| Any-fault auto-recovery | **On**, with a modest **Max restart tries** (a handful, not unlimited) |
| Blade resistance | **On** |
| RTK precision guard | **On**, loose globally, strict on zones near roads or drop-offs |
| RTK link guard | **On** if you've ever had the mower go offline mid-mow — then exempt the specific dead spots you've confirmed on the Link heat map |
| Low battery → dock | **On** |
| Raise the deck to get unstuck | **On** if you mow tall or uneven ground — 2 attempts, 90 s return |

Start conservative, then look at the **Event log** after a week. If a guard is pausing
constantly, the guard isn't the problem — it's telling you something real about that spot.

---

## ⚠️ Help make this better

Fault recovery needs **real-world feedback** — there are more error codes out there than any
one lawn will ever produce. If your mower throws a code and the toolkit handles it well, or
handles it badly, please say so:

- **What code** it was (the Event log names it)
- **What happened** — did it recover, loop, or give up?
- **What you expected**

Post it in the [Facebook group](https://www.facebook.com/share/g/1Jc7YfPStf/) or open an
[issue](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). This is
genuinely how the recovery logic gets better.
