# 📷 Remote Tab

Watch through the mower's camera and drive it yourself.

> ⚠️ **Blades.** Manual blade spin turns real blades. Keep people, pets, and hands clear, and
> never do it with the mower upside down or lifted. See
> **[Safety and Disclaimer](Safety-and-Disclaimer)**.

## Live camera and driving 🧰

Watch the live camera and drive with an on-screen joystick. The **arrows only unlock once the
camera is actually live**, so you can always see where you're sending it. Rotate your phone
for a fullscreen view with a position mini-map.

**Drive speed** is adjustable right there in the Remote tab.

> **Note on "moving speed":** the mower's *mowing* speed is set at the start of a mow, not
> live. There is no cloud command to change how fast it drives mid-mow — that one is
> Bluetooth-only in the official app — so the toolkit doesn't pretend to offer it. The Remote
> tab's drive speed controls manual driving, and mowing speed lives in
> **[Cutting Settings](Cutting-Settings-Explained)**.

## Wi-Fi vs 4G — and your data bill

The camera streams whether the mower is on your home **Wi-Fi** or out on **4G/cellular**.

- It **uses Wi-Fi first** (no cellular data) and falls back to 4G on its own, switching back
  to Wi-Fi the moment the mower is reachable there again.
- The status **always tells you which one you're on**, so you know when you're spending
  cellular data.
- A **Camera link** control (**Auto / Wi-Fi / 4G**) lets you force it. Leave it on **Auto**,
  or pick **4G** if your mower only ever runs on cellular. It's on both camera views and in
  fullscreen.

> ### 📍 Where you install the toolkit matters — for the camera only
> Everything else runs through the cloud, so the toolkit can live on **any always-on computer
> with internet**. The one exception is the **free Wi-Fi camera path**, which only works when
> the toolkit is on the **same network as the mower**. Install it elsewhere and the camera
> will **always use 4G — that's cellular data on your mower's SIM**. For most people, running
> it at home alongside the mower is best: free Wi-Fi camera at home, 4G only when the mower
> roams out of Wi-Fi range.

### If the camera won't start

- The mower has to be **awake**. A camera that reports "starting…" and never arrives is most
  often a mower that's asleep or docked with the camera unpowered — wake it, and try with the
  mower off the dock.
- 4G start-up is watched: if no video arrives, it retries **once** automatically and then
  tells you plainly that it couldn't start, instead of spinning forever.
- A feed that drops mid-stream says **"connection lost"** rather than looking like it's still
  starting.

More in **[Troubleshooting](Troubleshooting)**.

## Manual blade spin 🧰

Spin the blades on demand at a chosen speed — **Eco, Standard, Power, Turbo** — which is handy
for testing that the blade motor is healthy.

> ### 🛟 Built-in safety rule
> **In the Remote tab, the blades only spin while a live camera picture is arriving.** If the
> video stops — dropped connection, closed page, camera failure — the blades stop. This is
> enforced by the toolkit itself, not by the browser, so closing your laptop or losing Wi-Fi
> can't leave blades spinning on a machine nobody is watching.
>
> This applies to **manual** blade spin only. Normal autonomous mowing is untouched.

**Blade speed is a level, not an RPM number.** The mower accepts four levels — Eco, Standard,
Power, Turbo — so the toolkit shows names rather than made-up RPM values. (The *measured*
RPM the blade is really turning at is visible in
**[Advanced Data](Advanced-Data-Tab)** diagnostics.)

## Connectivity ✅

Also in the official app, so these are real mower settings:

- **4G / cellular backup link** — turn the mower's cellular link on or off.
- **LED night light** — turn the lights on or off. The toggle always reflects what the **mower
  itself** reports, and each command is confirmed with the mower before the toggle settles —
  so it won't flash on and then quietly revert.

For lights on a timer, see **Drive at night with lights** in **[Settings](Settings-Tab)**. A
manual tap wins over the schedule for 15 minutes, so the automation can't immediately undo
what you just did.
