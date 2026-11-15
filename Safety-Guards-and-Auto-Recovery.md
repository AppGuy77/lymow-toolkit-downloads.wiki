🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt) · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · [🇵🇱 Polski](Safety-Guards-and-Auto-Recovery-pl) · [🇭🇷 Hrvatski](Safety-Guards-and-Auto-Recovery-hr) · [🇸🇮 Slovenščina](Safety-Guards-and-Auto-Recovery-sl) · [🇳🇴 Norsk bokmål](Safety-Guards-and-Auto-Recovery-nb) · [🇲🇾 Bahasa Melayu](Safety-Guards-and-Auto-Recovery-ms) · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Safety Guards and Auto-Recovery

🧰 **Toolkit-only.** This runs in the background, watches both the mower's **status** and its
**error and warning codes**, and steps in automatically — pausing the mow when conditions go
bad, and clearing faults and resuming when they're the everyday false alarms.

Configure it all in **[Settings](Settings-Tab)**. Every option has a **?** hover explaining it
in plain English, and each part can be turned on or off independently. With more than one mower,
**Same settings for all mowers** at the top of Warnings & errors *(v2.8.1)* gives every mower one set of
these settings; turned off, you pick the mowers you are changing from a list, and every save names them.

> ### ⚠️ Read this before you rely on any of it
> - **It only works while the toolkit is running.** That's why the always-on background
>   service matters. Toolkit off = no guards.
> - **It is not a substitute for supervision.** Nothing here makes the mower safe to leave
>   around people, pets, or hands. See **[Safety and Disclaimer](Safety-and-Disclaimer)**.
> - **The mower's own firmware still has the final say.** It will refuse to move while a real
>   hazard — like being lifted or tilted — persists, no matter what the toolkit asks for. That
>   is exactly as it should be.

---

## Every fault has its own restart setting

*(v1.46)* Under **Settings → Warnings & errors**, the errors and warnings the mower can report are
grouped by the part of the machine they come from — **Blade & cutting, Drive & wheels, Stuck, slipping &
obstacles, Docking, charging & battery, Navigation & path, RTK & positioning, Sensors & camera, Internal &
unknown stops**, **Other faults** (every remaining code the mower can report), and a locked **Safety-critical
(never restarted)** group.
Open a category to see what each fault means and choose two things: whether the toolkit restarts the
mow for it, and **how many times**.

That means a bumper knock can retry a dozen times while a dead camera does not retry at all. Before
v1.46 a single switch and a single "max restart tries" box covered every fault at once.

**A fault that is switched OFF is not ignored.** The mower still stops, you are still alerted, and it
still goes in the Event log. The toolkit simply does not restart it for you — which is exactly how the
mower behaves without the toolkit installed.

### On by default

Most faults restart by default — switch **off** the ones you would rather look at yourself. These start
**off**: **Stopped, no fault code reported**, **A code the Toolkit doesn't recognize** *(v2.8.0)*, **Blade
over-current (E#78)**, **Initialization failed repeatedly (E#85)**, **Blade stuck in thick grass (E#89)**,
**Blade over-temperature (E#90)**, and the codes the Toolkit first named in v2.8.6 — battery, update, WiFi,
Bluetooth, map, channel and sensor faults under **Other faults** — which keep behaving like an unrecognized
code (so they are restarted only if you had switched **A code the Toolkit doesn't recognize** on). Each row
shows whether it is on.

**A code the Toolkit doesn't recognize** covers any fault code it has no name for. Nobody can say whether
restarting on such a code is safe — two of them turned out to mean "outside the map" and drove a mower into a
garage door again and again — so it is left alone unless you switch the row on.

### Faults that always need you

**Lifted, lift blocked, unsafe drop, excessive tilt, out of bounds, outside the map (#86, #87) and the route
planner losing the mower's position (#88)** *(the last three from v2.8.0)*. While one of these is active
the toolkit sends the mower **nothing at all** — it will not clear the error and will not restart it.
The firmware stopped for a reason, and a lifted mower restarting means blades spinning where hands
are. They are not listed in the categories, because there is nothing to configure.

### How a restart works

The toolkit **clears the error**, waits your **Wait before restart** countdown, sends **Resume**, and
repeats up to that fault's own count before giving up and alerting you. Alerts name the actual fault —
e.g. *"Camera signal lost (#32)"*.

A restart cannot force a real fault away. If the cause is still there the mower simply stops again,
which is what the retry count is for.

**One incident, one count** *(v2.8.0)*. The same fault coming back within 10 minutes of its last restart
continues that restart's count instead of starting a new one, and the count only starts over after 30
seconds of real mowing. Before, any resume that drove for 3 seconds reset it, so a mower could be sent back
into the same obstacle again and again.

**The resume is confirmed, not assumed** (v1.45.0). Sending the command and reporting success is
not the same thing as the mower moving — before v1.45.0 the Toolkit did the former, and after a
raised cutting deck only about one mower in four actually got going again. It now watches the
mower's own status and **keeps re-sending until the mower is really working**, then records the
outcome in the event log: **`resume_confirmed`** with the number of attempts it took, or
**`resume_not_confirmed`** with the state the mower is stuck in. If your mower does not restart,
that second entry is what to look for — and worth including if you report it.

### What moved in v1.46

These had their own boxes and are now the setting on their own fault's row. Your existing choices
carried over.

| Was | Now |
|---|---|
| Include blade warnings in monitoring | The W#11 / W#12 / W#13 / W#32 rows under **Blade & cutting** |
| Auto-clear bumper jam (E44) + Max E44 clear tries | The **Bumper jammed (E#44)** row under Obstacles & bumper |
| Max restart tries (one cap for everything) | Each fault's own count |
| On low battery (#31), return to dock | The **Battery low (E#31)** row — it returns to charge, so it has no retry count |

**Motor overheat (E#2)** and **Blade over-temperature (W#11)** waited for you from v1.46; since v1.55.0 they
restart by default like the other named faults — switch their rows off if you would rather check them yourself.

### RTK fault recovery

The firmware's own RTK and positioning **errors** are ordinary rows in the fault list now, under **RTK &
positioning**, recovered unless you exclude them — there is no longer a separate switch on the Map tab
*(v1.55.0)*.
What is special about them is unchanged: a bad fix is a **condition, not an event**, so clearing one while
the fix is still bad only re-raises it. The Toolkit therefore waits for the fix to come back and **stay
back** before each attempt, and a held attempt costs nothing. That is a different thing from the precision
and link guards below — those watch measured quality and wait for it to **recover**, with no counting.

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

## Bumper jammed (E#44)

The most common **false alarm** on these machines. Its row is **Bumper jammed (E#44)** under **Stuck,
slipping & obstacles → Obstacles & bumper**, on by default: the toolkit **clears it and resumes**, up to that
row's number of attempts (1–100; blank uses the global **Attempts**).

Since v1.45.0 it waits out **Wait before restart (seconds)** first, like every other fault. It
used to clear instantly whatever you had set there, which made the setting look broken.

## Stuck / resistance ("Escaping")

"Stuck — escaping" is the mower's **own maneuver**: it has run into something, and it backs up, turns
and tries again — usually free within seconds. **Stop the mower when it hits resistance** gives it
**30 seconds** to work itself free first, the way the official app does, and pauses only if it is
still stuck after that. Every version before v2.2.3 paused it the instant that state appeared. A
blade-stall code (a jammed cutter) is still acted on at once. Whether it is restarted afterwards is
the "Mower stuck — trying to free itself" row under Stuck, slipping & obstacles.

The event log records the moment it starts: **Mower hit resistance — letting it free itself**. If you
see that several times a day in one spot, that spot has an obstacle or a lip the mower keeps catching.

## 🛰 RTK precision guard — Pause on RTK loss

Pauses the mow when **RTK is lost** — no fix, or only plain GPS — and resumes when it recovers, so it isn't cutting
while it's unsure where it is.

*(v2.14.9)* Its switch, **Pause on RTK loss** (Map → RTK precision), is the **same switch as Pause on RTK loss in the
official Lymow app**, kept by the mower: turn it on or off in either and the other shows it. With it on, the mower also
stops by itself if RTK stays lost (it first drives on its camera for up to 30 minutes), and the Toolkit pauses the mow
as soon as RTK is lost and resumes it when RTK is good again. The line under the switch says what the mower reports.

The guard works on its own: nothing in Settings needs to be on for it. You can add triggers *(v2.14.11)*:

- **Also pause on poor precision** — off by default — with its **Pause if precision worse than** limit: pause while
  the mower still has RTK but its precision estimate is worse than the limit (a mower with RTK Fixed can report
  ±0.40 m under trees). It stayed on for you if you had changed the limit before v2.14.11. A limit saved to a zone or
  channel applies there either way.
- **Also pause on Float fix** (the mower's Float reading, roughly 40 cm)
- **Also pause on No fix** (no satellite fix at all, or only plain GPS accurate to meters). Judged from
  two readings: the mower's positioning flag and the RTK receiver's own status, which the guard asks
  for every few seconds — a fresh Fixed or Float reading from the receiver counts as a fix, because
  the flag alone reads GPS only for 5 to 30 seconds after every dock departure while the receiver
  stays Fixed at centimeter precision (v2.2.2)

The two extra rules are grayed until the guard itself is on — an option is never switchable without
the switch it needs, and a tap on a grayed option names that switch. The window shows live what the
guard sees and would do, every pause is confirmed by the mower's own Paused state, and a pause the
guard held back (inside the dock skip, while docking) or could not confirm is written to the event log.

Thresholds can be set **per zone or channel** — strict beside a road, loose in the open field. See
**[RTK and Link Heat Maps](RTK-and-Link-Heat-Maps)**.

**Docks in a shed or garage** *(v2.14.11)*: the fix is normally poor right at the dock, so the guard never pauses on
the map's **docking channel**, nor on the drive out from the dock until the first good fix of the mow — no setting
needed. **Skip near the dock** adds a distance of your own (up to 15 m). A limit you saved on the docking channel
still applies there.

Every pause and resume is **logged with the location and the precision** at the time.

**You always win** *(v2.8.1)*: when you press **Cancel**, **Pause** or **Dock** while the RTK or link guard is
holding its own pause, the guard lets go — it will not resume the mower later when the signal comes back. The
event log says so ("Guard's automatic resume dropped").

**Your Resume wins too** *(v2.14.11)*: resume the mower — from the official app, another Toolkit or this one — while
the RTK or link guard holds or would pause, and that guard **stands down** instead of pausing it again. It watches
again once its signal has been good for a few seconds, or the mower is back on its dock. The event log says "Guard
standing down" and "Guard watching again".

**What you see on screen** *(v2.14.11)*: a pause the guard sent and the mower took is never shown as "A command could
not be sent", even when the cloud is slow to confirm it (for example with the official app open on the same account)
— the mower's own Paused state is the answer. An alert that repeats shows once, with a count (×3). Every change to a
guard's settings is in the event log with its old and new value.

## 📡 RTK link guard

A **separate, independent** guard that pauses the mow the moment the **radio link between the
RTK base and the mower drops**.

This is the failure mode where a mower stops receiving corrections and **drifts out of bounds**,
and it's a different problem from a poor satellite fix — which is why it's a different guard.

- It **pauses in place**, waits, and **auto-resumes** once the link is stably back.
- It deliberately **won't auto-dock**, because docking needs the link too.
- Optional: *also pause when the link is only weak*, not just fully dropped.
- **Per zone and per channel:** LoRa dead spots follow the terrain, and in many of them the mower
  tracks fine on its camera — so each zone or channel can keep your global setting (no override, the default) or
  be set to **Only on a full drop (ignore weak)** or **Never pause here**. Strictest wins where they
  overlap, and a per-zone setting can only ever be looser than your global one.
- **Skip near the dock:** a dock in a garage or barn is a permanent dead spot; you can tell the
  guard to leave the mower alone within a set distance of it (up to 15 m), so it stops getting stranded in the
  one place it must be able to drive out of.

Both are set in the map's 📡 **Link heat ⚙️** — see
**[RTK and Link Heat Maps](RTK-and-Link-Heat-Maps)**.

Run it alongside the precision guard, either alone, or neither — they cooperate, so they never
fight each other over when to resume. Every pause and resume is logged with the location and
the link values.

## Battery low (#31) → return to dock

A low-battery error sends the mower to **charge and then auto-resume**, instead of stranding it
somewhere in the yard.

---

## 🏠 The mower's own "return to dock on an error"

Your mower has its **own** setting that sends it home the moment it hits any error. It is the same
setting as in the official Lymow app, and the Toolkit now shows and sets it (**Settings → Warnings & errors**)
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

Either way, the Toolkit records the hand-off in the event log.

**Whether it then sends the mower back out is your decision, not the Toolkit's.** From v1.46.2, an
unfinished mow is only resumed after charging when **Recharge & Resume** is switched on
(**Settings → Recharge & Resume**, stored on the mower) — it goes out at **your** "Resume after
charging to" level, and with **Do Not Disturb** on only inside the mower's Start Time to End Time, like the mower itself.
With that setting off, the mow stays parked until you resume it yourself.

**Docking is an instruction.** If you send the mower home with the Dock button, it stays home even
with Recharge & Resume switched on — from v2.7.4 also after the Toolkit restarts or updates, and a fault
code on the dock is never "cleared and resumed" out of it. Only **Resume**, or starting a new mow, sends it
out again. When another Toolkit or app keeps using the same Lymow account, the Toolkit restarts nothing on
its own until that ends (a banner says so). Before v1.46.2 the Toolkit could bring it back out on its own once it had charged — including
when you had docked it deliberately, to get it out of the rain.

## 📡 Weak RTK signal (E#15)

Weak RTK signal is a **condition, not a one-off event**. Clearing the fault while the signal is still
weak simply raises it again, so from v1.46.2 recovery **waits for the fix to come back and stay
back** before clearing. Attempts held while waiting **do not count against your retry limit**, so a
mower that loses its fix under a tree for a few minutes is not written off after three tries.

Since v1.55.0 its switch and retry count are an ordinary row, **Weak RTK signal (E#15)**, under **RTK &
positioning** in **Settings → Warnings & errors**.

## 🚫 Cancel mows the Toolkit didn't start *(v2.8.1)*

Off by default, in Warnings & errors. When it is on, a **new** mow started by hand from the official app, with
the mower's own button, or by another Toolkit on the account is ended within seconds, and **After canceling**
decides what the mower does: **Send it to the dock** (the job is abandoned, so Recharge & Resume cannot bring it
back out) or **Leave it where it stopped**. The Toolkit hears of the start from Lymow's own "mowing started"
message, even while it is disconnected to save cloud traffic.

It is **never** canceled when:
- this Toolkit started it (buttons, its own schedules, Fleet, multi-map, Home Assistant through this Toolkit);
- the mower carries on after a charge (Recharge & Resume) or from a pause;
- a **schedule made in the official app** started it — the Toolkit reads those schedules from the mower and also
  listens for Lymow's "Scheduled mow started" message, reads the schedule list again before it cancels anything,
  and does not cancel at all if it cannot read it.

The event log says what happened ("🚫 Mow canceled — the Toolkit didn't start it", then whether the mower
confirmed it), and the notification list has its own **Mow canceled** row. Leave it off if you start mows by hand
from the official app or share the account with a second Toolkit or the Home Assistant add-on.

**Auto-recover never restarts a mower on its dock** *(v2.8.1)*: a fault the mower reports while docked is left
for you, even at a full battery. *(v2.8.6)* **Charging not detected (#51)** counts as on the dock — the event log says
to check the charging contacts — and a fault on the way home is resumed on the way home, never back out to mow; a
fault mid-mow still resumes the mow.

## What gets logged

Every safety pause, auto-resume, and retry goes to the **Event log** in
**[Advanced Data](Advanced-Data-Tab)**, with its date and time, the location, and the readings that
triggered it — and every start, pause and resume says who caused it. **Record events** off hides only the
mower's error and warning codes; everything else is **always** logged.

**The log is kept on disk.** It survives restarts, updates, and closing the browser — so "what did
the Toolkit do at 3am?" is a question you can actually answer the next morning.

**⬇️ Download (.txt)** on that log is what to attach to a bug report.

## Suggested starting configuration

| Guard | Suggested |
|---|---|
| **Bumper jammed (E#44)** row | **On** (the default) — it's nearly always a false alarm |
| Fault restarts | Everything restarts by default now — switch **off** the faults you would rather look at yourself, and keep the global **Attempts** modest (a handful, not dozens) |
| Blade resistance (**Stop the mower when a fault appears mid-mow** / **…when it hits resistance**) | **On** |
| RTK precision guard | **On**, loose globally, strict on zones near roads or drop-offs |
| RTK link guard | **On** if you've ever had the mower go offline mid-mow — then exempt the specific dead spots you've confirmed on the Link heat map |
| **Battery low (E#31)** row — return to dock | **On** |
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
