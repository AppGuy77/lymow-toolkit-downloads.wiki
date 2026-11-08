🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Remote-Tab-nl) · [🇩🇪 Deutsch](Remote-Tab-de) · [🇫🇷 Français](Remote-Tab-fr) · [🇪🇸 Español](Remote-Tab-es) · [🇩🇰 Dansk](Remote-Tab-da) · [🇫🇮 Suomi](Remote-Tab-fi) · [🇸🇪 Svenska](Remote-Tab-sv) · [🇨🇿 Čeština](Remote-Tab-cs) · [🇸🇰 Slovenčina](Remote-Tab-sk) · [🇭🇺 Magyar](Remote-Tab-hu) · [🇪🇪 Eesti](Remote-Tab-et) · [🇱🇻 Latviešu](Remote-Tab-lv) · [🇱🇹 Lietuvių](Remote-Tab-lt) · [🇮🇹 Italiano](Remote-Tab-it) · [🇵🇹 Português](Remote-Tab-pt) · [🇨🇳 简体中文](Remote-Tab-zh) · [🇵🇱 Polski](Remote-Tab-pl) · [🇭🇷 Hrvatski](Remote-Tab-hr) · [🇸🇮 Slovenščina](Remote-Tab-sl) · [🇳🇴 Norsk bokmål](Remote-Tab-nb) · [🇲🇾 Bahasa Melayu](Remote-Tab-ms) · [🇮🇳 தமிழ்](Remote-Tab-ta)

# 📷 Remote Tab

Watch through the mower's camera and drive it yourself.

> ⚠️ **Blades.** Manual blade spin turns real blades. Keep people, pets, and hands clear, and
> never do it with the mower upside down or lifted. See
> **[Safety and Disclaimer](Safety-and-Disclaimer)**.

## Live camera and driving 🧰

Watch the live camera and drive with an on-screen joystick. The **arrows only unlock once the
camera is actually live**, so you can always see where you're sending it. Rotate your phone —
or click the **⛶** button on the picture on a computer — for a fullscreen view with a position
mini-map.

- **On a phone** this is the phone's **true fullscreen** (the browser's bars disappear; an iPhone uses the page's own
  full-screen layout). Held upright, the view is laid out sideways, ready for you to turn the phone. If the phone
  drops fullscreen — keyboard, notification, an accidental swipe — a **⛶** button beside **✕ Exit** brings you
  straight back. On a phone **✕ Exit** also turns the camera off *(v2.8.3)*.
- **On a computer** the **⛶** button puts the browser in **real fullscreen**; a camera that filled the window by
  itself goes real fullscreen at your first click. **Esc** leaves fullscreen and stays out; **✕ Exit** leaves too
  *(v2.8.3)*.
- **Nothing in the way** *(v2.8.3)*: no button sits in the middle of the picture, and on a phone no control sits
  under the camera cutout, the rounded corners or the home bar.

**Controls: one joystick or two** *(v2.8.3)*. With **Two joysticks** — the default on phones and tablets — the left
stick drives forward and back and the right stick turns; hold both to drive an arc. Letting go of one keeps the other
driving; letting go of both stops the mower at once. **One joystick** is the round stick (the default with a mouse).
Both **Controls** and **Controller size** are saved for each kind of device, so a change on the phone never changes
the computer.

**Arrow keys** *(v2.9)*. On a computer the keyboard drives like the joystick: **↑** forward, **↓** back, **←** and **→**
turn, two keys together drive an arc, and letting go stops the mower. Speed = **Max drive speed**. Like the joystick they
work only with a live picture, and never while you type in a text field, have a dialog open or hold Ctrl / Alt / ⌘. With
the camera on, the arrows **only drive** *(v2.10.4)*: a focused drop-down, slider, number box or the map never takes them,
and without a live picture they do nothing at all. Switching windows or tabs while a key is held stops the mower.
In the **camera window** *(v2.10.4, the 📷 on the map or the Overview)* the arrows drive **that window's mower**: the first
press asks the Arrow responsiveness inside the window, and closing the window or switching its mower while a key is held
stops that mower at once.
**Arrow responsiveness** *(v2.9.2, Remote → Remote options)*: how far the keys push the joystick — **1 Light** (a third
of the way), **2 Middle** (half) or **3 Full** (all the way). The first arrow press after you start the camera asks which (click, or press **1**, **2** or **3**) — a reconnect or a WiFi/4G switch does not ask again; while you drive, the
same keys change it, and so does this setting.

**Drive with a game controller** *(v2.10.0)*. Pair an Xbox, PlayStation or MFi controller to your phone, tablet
or computer and drive from the Remote tab. The **left stick** steers — how far you push it is how fast it goes — and the
buttons handle blade speed, deck height, drive speed, stop and more. On the Remote tab, **using the controller starts the
camera at fullscreen** by itself, so on a phone you don't switch between the two; the **Start** button turns the camera and
the controls on and off. **Set up controller** (Remote → Remote options) walks you through it once per kind of device —
find it, choose up / down / left / right, assign the buttons — and a ✓ shows when a kind of device is set up. The analog
stick is proportional; the **D-pad** drives at the Arrow responsiveness. On-screen prompts (like "Turn on the mower blades?")
can be answered from the controller. It drives only while the live camera picture is up, the same as the joystick. Most
Xbox, PlayStation and MFi controllers work with no setup.

**Which controller** *(v2.12.2)*. Some Bluetooth headsets show up to the browser as a game controller. The controller
you press a button on in **Set up controller** is the one the Remote reads, and it is remembered for this kind of device;
hover **Connected** or **None** on the Remote tab to see which controller the Toolkit is listening to. If the remembered
controller is off, the Remote shows None even while the headset is on.

**The WiFi picture stays ready** *(v2.9.2)*: after you leave the Remote or close a camera view, the WiFi picture stays
ready for 5 minutes on your home network, so it reopens at once. **Stop camera** ends it right away. It uses no cloud
or cellular data.

**Out of reach** *(v2.9.2)*: a joystick move is not sent to a mower that has stopped answering, and driving needs a
camera picture from the last 1.5 seconds. A stop always goes through.

**A dropped picture lets go** *(v2.9)*. When a direct-WiFi or 4G picture drops, the joystick and the keys let go at once
and the mower gets one stop.

**A late picture pauses driving** *(v2.8.3)*. If the camera picture falls more than a second behind, driving and the
blades wait until it catches up, and the screen says so — you never drive on an old picture. Since v2.10.4 this covers
every picture: WiFi through the Toolkit, WiFi direct and 4G, in the Remote tab and in the camera window. Driving resumes
once the picture has been back under a second for a full second *(v2.10.6)*.

**Keep camera on** *(v2.8.4)*. Normally the camera stops — and the mower leaves remote control — when the window is not
in front (after 15 seconds) or is hidden (after 4 seconds), to save 4G data. Switch on **Keep camera on** (below
**Camera link**) and the camera keeps running when the window is not in front, is minimized or your phone is locked.
Turning it on asks you to confirm: **you must stop the camera to end the session, or the mower stays in remote
control.** If the page that switched it on is closed (not just hidden), the session ends about 5 minutes later
*(v2.10.4)*. The blades keep spinning only while the live picture keeps arriving — a locked phone shows no picture, so the
blades stop there. On 4G it uses cellular data the whole time.

**On a phone, touch the picture to start the camera** *(v2.7.1)*. Instead of scrolling to a button,
tap the camera area — it reads **touch to start camera** — and it starts and goes full-screen in
landscape by itself. The joystick always sits on top of everything else. The position **mini-map is
sized to your screen**, closes with a tap and reopens from the **map** button in the corner, so it
never covers the joystick or the blade buttons.

**Max drive speed** is adjustable right there in the Remote tab.

> **Note on "moving speed":** the mower's *mowing* speed is set at the start of a mow, not
> live. There is no cloud command to change how fast it drives mid-mow — that one is
> Bluetooth-only in the official app — so the toolkit doesn't pretend to offer it. The Remote
> tab's drive speed controls manual driving, and mowing speed lives in
> **[Cutting Settings](Cutting-Settings-Explained)**.

### Remote control safety *(v2.8.2)*

- **Switching mowers** — in the header, the Remote's own picker, or a Fleet location that no longer holds
  the mower — first stops the camera and the blades and takes the first mower out of remote control, so
  the joystick can never drive one mower on another mower's picture.
- **A page that disappears mid-drive** (tab closed, phone locked, network lost) cannot send its stop, so
  the Toolkit sends it: the mower is stopped within a second, and the event log says **🛑 Remote control: the
  mower was stopped** (… the controlling page went quiet mid-drive).
- **A mower left in remote control** by the Toolkit — blades off, nobody driving it or watching its
  camera — is taken out of it after about a minute; a running mow is paused, never canceled. Remote control
  started from the official app is never touched. With **Keep camera on** switched on *(v2.8.4)*, only **Stop
  camera** ends the session.
- **A refused move is said** in the middle of the screen with the reason (no live picture, or the cloud
  link not responding) — also in fullscreen. A refused **stop** is worded as one: the mower may still be
  moving.
- On the **Home Assistant remote card** and panel, closing the page stops the blades at once.

## Wi-Fi vs 4G — and your data bill

The camera streams whether the mower is on your home **Wi-Fi** or out on **4G/cellular**.

- It **uses Wi-Fi first** (no cellular data) and falls back to 4G on its own, switching back
  to Wi-Fi the moment the mower is reachable there again. *(v2.8.6)* Both Wi-Fi ways are tried — **through the
  Toolkit** (the way VLC opens the mower's camera) and the mower's **direct link** to your browser — each until a
  picture arrives, and the way that worked last time goes first. It connects once and stays: opening the same
  mower's camera on another screen takes it over, and the first screen says **On another screen · tap to take back**.
- **4G only when Wi-Fi is really down** *(v2.8.6)*: on **Auto** the camera uses 4G when the mower's Wi-Fi is down (it
  reports 4G and has no Wi-Fi address — **WiFi off** or **WiFi: no IP** under the picture), when its signal is below
  your level, or when no Wi-Fi way gives a picture. **WiFi only** never uses 4G. **WiFi: IP unreachable** means the
  address does not answer the Toolkit; the direct link is still tried. **Settings → Camera — signal levels** shows each
  mower's network: the Wi-Fi it joined, its address, and whether it answers.
- The status **always tells you which one you're on**, so you know when you're spending
  cellular data. On a phone it is short — **🛜** for Wi-Fi, **4G** for cellular — instead of a long
  line that used to run off the edge of the screen *(v2.7.1)*.
- **Away from home, or when the direct link does not form, the picture comes "WiFi through the Toolkit"** (v2.1.8): the
  Toolkit fetches the mower's camera over your home network and relays it to you over its own signed-in
  connection — through the away link, Home Assistant and Nabu Casa. When the relay cannot show a picture the status
  says exactly why.
- **On a plain `http://` page** — Home Assistant on your network, or `http://<address>:8787` — *(v2.9)* a Windows
  browser and an iPhone or iPad decode the Toolkit's Wi-Fi picture with the Toolkit's own decoder, which runs inside
  the page. Windows should show it without the green picture its graphics chip makes, and the iPhone should show it
  live instead of seconds behind. Other browsers there play it as before.
- **The Remote's Wi-Fi picture should stay clean in fast motion** *(v2.9)*. It starts through the Toolkit, which is
  fast, then switches to the mower's own **direct Wi-Fi link** as soon as that connects — with the same delay, never
  through the cloud. If the direct link can't connect, the picture stays as it was, the **Event log** says why, and it
  isn't tried again on that browser for 30 minutes.
- A **Camera link** control (**Auto / WiFi / 4G**) lets you force it. Leave it on **Auto**,
  or pick **4G** if your mower only ever runs on cellular. It's on both camera views, in
  fullscreen and on every grid camera — one setting per mower, saved on the server, so it is
  the same on every device you sign in from and always comes back to your last choice. A
  mower you never set uses Auto.
- **The signal levels are yours** (v2.1.5). By default the picture reconnects once the mower's
  Wi-Fi reads -70 dBm or better, and Auto leaves Wi-Fi when the picture loses about half its frames.
  If your mower works at a weaker signal in part of the yard, open **Settings → Camera** and move
  the sliders: the Wi-Fi reconnect level (-95 to -65 dBm), an optional minimum 4G signal before each
  4G retry, the rule Auto uses to leave Wi-Fi (dropped frames per second, or a Wi-Fi signal level)
  and the level at which Auto returns. Set per mower and saved on the Toolkit, so every device you
  sign in from uses the same levels and an update keeps them. A live line shows the mower's current
  signal while you choose. *(v2.8.5)* Auto follows these levels on every Wi-Fi picture — the Remote, the
  camera window and every grid tile — and a grid tile on 4G comes back to Wi-Fi at your return level.

> ### 📍 Where you install the toolkit matters — for the camera only
> Everything else runs through the cloud, so the toolkit can live on **any always-on computer
> with internet**. The one exception is the **free Wi-Fi camera path**, which only works when
> the toolkit is on the **same network as the mower**. Install it elsewhere and the camera
> will **always use 4G — that's cellular data on your mower's SIM**. For most people, running
> it at home alongside the mower is best: free Wi-Fi camera at home, 4G only when the mower
> roams out of Wi-Fi range.

### If the camera won't start

- **The line under the picture says WiFi: no IP or WiFi: IP unreachable?** The mower joined your Wi-Fi but has no
  working address on it — often a range extender handing out its own addresses. Reconnect the mower's Wi-Fi in the
  official app (or restart the extender); **Settings → Camera — signal levels** shows the address it got.
- **Wi-Fi camera always falls back to 4G? Check your router's multicast settings first.** The
  Wi-Fi picture's direct link connects your phone/PC and the mower, and they find each other
  using multicast. Turn ON **multicast routing** (LAN → IPTV) *and* **IGMP Snooping**
  (Wireless → Professional). With either one off, the Wi-Fi camera can never connect — in the
  Toolkit *or* the official Lymow app — while 4G keeps working. See
  **[Troubleshooting](Troubleshooting)** for a known-good example.
- The mower has to be **awake**. A camera that reports "starting…" and never arrives is most
  often a mower that's asleep or docked with the camera unpowered — wake it, and try with the
  mower off the dock.
- 4G start-up is watched: if no video arrives, it retries **once** automatically and then
  tells you plainly that it couldn't start, instead of spinning forever.
- A feed that drops mid-stream says **"Link lost · waiting…"** rather than looking like it's still
  starting.

More in **[Troubleshooting](Troubleshooting)**.

## You can still see what the mower is doing 🧰

The mower reports only **one** status at a time, so the moment you take remote control it reports
"Remote control" and nothing else — that used to hide whether it was charging, or whether a mow was
sitting on hold waiting for you.

The Toolkit now shows the **real** state while you drive:

- **Charging** or **Charged** when it's sitting on the dock drawing power.
- **Returning to dock** when it's heading home to recharge.
- **Mow on hold** when there's an unfinished mow underneath — with **Resume** still available.
- **Waiting** when there's genuinely nothing else going on.

The raw status code is still shown underneath, so nothing is hidden from you.

A **⚡ charging bolt** also sits next to the battery wherever the battery appears. The mower reports
charging separately from its status, so the bolt stays correct in remote control, on the way to the
dock, and part-way through a mow — it can't be masked by whatever mode you're in.

---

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

**Blade speed is four buttons** — Eco, Standard, Power, Turbo. Pick one, then press **Apply settings**.

**What you see is what the blades are doing.** While the blades spin, the lit button is the speed
they are actually running at, not the one you picked — pressing Turbo and not pressing Apply does
not claim the blades are at Turbo. Where the speed genuinely cannot be known while the blades are
running manually, the toolkit **stops them** rather than showing you an unknown.

### Controls on the fullscreen camera (Remote tab only)

Driving by hand no longer means leaving the picture. In this tab's fullscreen view you get:

- **Blade speed buttons** — Eco, Std, Pwr, Turbo, and **Off**. From **v2.7.1** they are a tight row
  **centered just under the status bar**, so they no longer cover the map button in the corner. If the
  blades are already spinning, tapping a speed changes it straight away. If they are off, tapping one
  **starts them**, so it asks first and still needs the live camera.
- **Drive** (drive speed) and **Deck** (cut height) along the bottom. Drive speed applies instantly (nothing is
  sent to the mower until you actually steer); cut height is sent when you let go of the slider.
- **Task buttons** — **Start mow / Pause / Resume**, **Dock** and **Cancel Task** — so you can stop, dock or
  resume the mower without leaving the video. If the mower has stopped on a fault, a banner tells you
  why and the Dock button becomes **⚠ Clear Fault**. These same buttons are also on the Overview
  page's pop-up camera, which is no longer view-only.

**Remote control clears a fault for you.** A mower stopped on an error will not move when you push the
joystick until the error is cleared. From **v1.53.0**, opening the camera to drive the mower by hand
clears a fault that had stopped it automatically, so it moves as soon as you steer — you get a message
saying it happened.

From **v1.50.2** the cut height slider **follows the mower's state** — it shows the mow, channel or
docked height the mower is actually using, and is set on the mower when the remote camera starts. An
optional **Save my settings** switch uses the height you last applied here instead. The
deck is never moved while a mow is actively running.

**Off** stops the blades and steps out of remote control — the camera keeps streaming and the
joystick stays live, so moving it puts you straight back in.

### Show on camera *(v2.9)*

**Remote → Remote options → Show on camera**: untick what you don't want on the picture — the map toggles,
**Start · Dock · Cancel**, the task line, the mini map, the camera link buttons, the light button.
It **stays hidden**; a tap on the picture doesn't bring it back. What stays ticked still fades as described below. The
**readings bar, blade buttons, ✕ Exit and fault messages always show** — *(v2.14.9)* the readings (battery, signal,
position quality) are on every mower camera in every state: the Remote, a mower's camera window and every grid tile,
whether the camera is off, starting, live or fullscreen, and they never fade; before any reading arrives the bar says
"No readings yet". Phones and computers each keep their own choice.

The camera controls are **smaller on big screens** *(v2.9)* — about a third smaller on a computer's fullscreen camera;
phones are unchanged.

### Getting the controls out of the way *(v1.49)*

After a few seconds without a touch, the map switches and the Drive/Deck bar **fade out**, so you see
nothing but the camera. **Using the joystick clears them immediately** — that is when you most need to
see where you are going. A tap on the picture brings them straight back, and **Keep controls visible**
(with the map switches) turns the fading off for good. From **v2.7.1** the **blade-speed row fades with
them** while you drive and returns on a touch, so it never sits over the map button.

**Exit and the live status line never fade**, and the **joystick stays on top of everything.** The
blades still only spin while a live camera picture is arriving (enforced by the Toolkit, not the
browser), so letting go of the picture is never how blades are left running unwatched.

Where the video does not fill the screen, the map switches sit in the black bar beside it rather than
over the grass, and the Drive/Deck bar sits at the very bottom edge, where the mower's own deck
already blocks the view.

**Max drive speed** lives with the other mower settings, and is the speed the mower drives at when
you push the joystick. It is not the mowing speed — that is set per zone in
**[Cutting Settings](Cutting-Settings-Explained)**.

## Edit the map without Bluetooth 🧰 *(v2.11.0)*

You can change the mower's map over the cloud — no phone on Bluetooth and no standing next to it. From the Remote tab
you can **rename, delete, merge and split zones**. The **Edit Map** button on the camera (turn it on or off with
**Show on camera**), and the same entry in **Remote options**, also lets you **create a new zone, no-go area or
channel** and **redraw a boundary** by driving the mower with the live picture and the joystick:

- Pick what to make, then drive. A new area **saves itself when its shape closes**; a **channel** saves when it reaches
  the next zone or the dock; a **boundary** edit finishes with **Done**. A trail draws on the mini-map as you go.
- **Every step is the mower's own answer** *(v2.13.1)*. Start waits for the mower to accept the recording. Done says
  whether the mower **saved** the shape or **refused** it, in the Lymow app's words — for example "this change would
  make the connected channel invalid" when the edge you redrew carries a channel — and a refused shape **stays open**
  so you can drive on and press Done again, or Cancel. The event log keeps the same lines.
- **A boundary edit is two steps** *(v2.13.1)*: pick the zone, **drive the mower onto the existing boundary**, press
  **Start**, redraw the edge, finish back on the old boundary, press **Done**. The mower measures where your drive
  starts and ends against the old boundary, so start and finish close to it.
- **A channel that leads to the dock saves itself** when the mower reaches and reads the dock *(v2.13.1)*; the
  Toolkit notices and closes the recording for you.
- The mower must be **docked or waiting**. The map is **backed up first**, so you can restore it from
  **[Maps, Zones and Backups](Maps-Zones-and-Backups)**.
- **Renaming shows the same name in the official Lymow app.** A zone you had renamed in an older Toolkit shows its new
  name in the app once you rename it one more time.
- **Splitting a zone keeps its cutting settings** on both halves; **merging** two zones resets the result to your
  global settings.

In fullscreen the Edit Map button sits **next to ✕ Exit**, with one joystick or two *(v2.14.4)*. It fades with the other
controls when the fullscreen camera is idle, and steps aside while you drive. While
a recording is open, the Remote options entry reads **Editing… (Done / Cancel)** and opens them; a page that reloads picks
the recording back up *(v2.13.1)*.

## Connectivity ✅

Also in the official app, so these are real mower settings:

- **Network priority** — in **Settings → Connectivity** (there is no 4G on/off switch): **WiFi preferred** — the
  mower uses Wi-Fi when it is available and switches to 4G by itself if Wi-Fi drops — or **4G preferred** — it always
  uses cellular data when 4G is available, and cellular data charges may apply. It is the same setting as the official
  app's Settings → Network → Network Priority. Which link the *camera* uses is the **Camera link** choice above.
- **Light** — the round 💡 button on the camera turns the lights on or off. It shows what the
  **mower itself** reports: your tap is held until the mower's own later report agrees, and if the
  mower drops the command the Toolkit re-sends it, up to three times, before showing the mower's
  state and saying so in the event log. Quick taps end where your last tap left it, and the button
  pulses while a command is on its way. A dashed button means the mower has not reported its light
  yet and is being asked. **While the mower is charging on the dock it keeps its own light off**, so a
  tap then answers "Lights stay off during charging" instead of sending the command; on Waiting, while
  mowing and in remote control the light works. The mower lights itself on every trip back to the
  dock; the Toolkit never turns that off — the mower needs it to see the dock. *(v2.7)*
  *(v2.8.5)* The mower reports its light as a brightness — low, medium or high are all **on** (hover the 💡 to see
  which). At night, inside its **Drive at night with lights** window, the mower turns its light on by itself in remote
  control and off again when it leaves remote control; the 💡 follows it, and once the mower has taken your tap,
  what it does with the light afterwards is never sent back against it.

The same button sits next to the mower's status on the **[Overview](Overview-Tab)**. For lights
on a timer, see **Drive at night with lights** in **[Settings](Settings-Tab)** — that schedule is
stored on the mower itself.
