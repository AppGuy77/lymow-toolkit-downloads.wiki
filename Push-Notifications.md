🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · [🇫🇷 Français](Push-Notifications-fr) · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Push Notifications 🔔

Notifications on your phone's lock screen — **Mowing started**, **Zone complete: Front lawn**, **Returning to dock to charge — job remaining**,
**Error: …** — with **no app to install and no Home Assistant**. They go through your phone's own
browser, which is free. *(v2.7.0)*

The Toolkit sends each message to the push service built into your phone (run by Google for Android,
Apple for iPhone, Mozilla for Firefox), encrypted so that only your phone can read it. There is no
account with anyone and no third-party service of ours in between.

## Turning it on — from the phone

Open **Settings → Phone Access & Notifications** *on the phone* and scroll to **Push notifications**. The page checks four things and shows a ✅ or
a ❌ with what to do for each:

1. **Secure address (https).** Browsers only allow push on an https page, so open the Toolkit from
   its **away link** (the `mower-xxxx.lymowtk.cc` address — see **[Remote Access and Your Phone](Remote-Access-and-Phone)**),
   not the `http://192.168…` home address. A VPN does not change this: it still lands you on http.
2. **Opened from the home-screen icon.** Phones must run the Toolkit from its icon.
   - **Android:** tap **Install on this phone** — one tap, the phone asks to install.
   - **iPhone:** Apple has no install button. Tap **Show me how to add the icon** for the two taps
     (Share ⬆️ → **Add to Home Screen**), then open the Toolkit from the new icon. The switch
     unlocks by itself.
3. **This browser supports push.** iPhone needs iOS 16.4 or newer.
4. **Not inside Home Assistant.** From the add-on, open the away link instead.

The page shows only what fits the device you are on: a phone sees its own switch-on card and the
list of phones; a computer sees the **QR to set a phone up**, the address and its own **This computer**
card.

When all four are ✅, tap **Turn on for this phone**. The phone asks once whether the Toolkit may
show notifications; answer Allow. That phone now appears under **Phones getting notifications**, and
the channel switches on.

## What you get, and where to choose it

The **same short messages** as the Home Assistant channel, from the same list: **Which
notifications → Choose…** opens every message with its own on/off switch and a **Test** button. **Send
test** on the page sends one test to every phone in the list and reports what each answered.

**The set** *(v2.8.5)*: **Mowing started** (with the zones it is mowing), **Zone complete** (with the zone's name),
**one message per trip to the dock** once its outcome is known — *Returning to dock to charge — job remaining* (a
recharge break; "won't resume on its own" when it will not go back out by itself), *— job complete*, *— job canceled* or
*— job ended at N%* — **Resuming job**, errors and warnings, manual action required, and **Fully charged**.
**Job complete** only when the job is really complete (the mower's own progress reached the end); otherwise **Job
ended at N% — unfinished**. Lymow's own messages for the same events are not repeated. **Paused**, **Stopped in the
yard**, **Error cleared**, **Toolkit updated** and **Multi-pass** were turned off once in v2.8.5 — switch any back
on in **Which notifications**.

## Lymow's own messages *(v2.8.1)*

The messages the official Lymow app gets — **mowing started**, **rain**, **charging faults** and the rest — also
arrive here, on whichever channel is on, titled with the mower's name and in Lymow's own words. Each event is
**one** notification: when Lymow sends a message about something, the Toolkit's own message for the same event is
not sent as well. There is no separate switch — notifications are on or off.

For this the Toolkit keeps your mower's **Notification level** on **All** (Settings → Phone Access &
Notifications → **Lymow's own notifications**). It is the same setting as in the official app, so both always show
the same value, and it is locked there because the Toolkit also uses these messages to wake up and act (see
**[Advanced Data](Advanced-Data-Tab)** → Cloud traffic). What reaches your phone is still chosen in **Which
notifications**.

## The rules

- **One channel at a time.** Turning this on turns the **Home Assistant phone notifications** off,
  and turning those on turns this off. The page says which one is active.
- **Every phone in the list gets every message** until you press **Remove** on it. Two or three
  phones in a household is the idea.
- **A phone that clears its browser data or deletes the icon** is dropped from the list by itself the
  first time a message cannot reach it, and the list says why. Turn it on again from that phone.
- **Computers too.** A PC's Chrome, Edge or Firefox can receive them with no install step: press
  **Turn on for this computer** on that computer. Since **v2.8.1** there is no separate switch for
  desktop browsers. A browser that blocks push (Brave, for one) says so with what to change instead of
  failing quietly.
- **Address for phones.** The away link, or **My own https address** if you run your own https in
  front of the Toolkit (a reverse proxy with a real certificate). A plain http address is refused —
  the phone would refuse it too.

## Troubleshooting

- **The button stays gray.** Read the ❌ line above it: it names the one thing to fix.
- **"Notifications are blocked for this site in the browser's settings — allow them, then try again".** You answered Don't allow once. Allow them in the
  phone's browser settings for the Toolkit's address, then come back.
- **A phone stopped getting messages.** Look at its row: a message that could not be delivered shows
  the reason there. If the push service refused the phone's subscription (Apple says
  *VapidPkHashMismatch*), the phone renews it by itself the next time you open the Toolkit from its
  icon *(v2.8.1)*. If the row is gone, the phone dropped its subscription — turn it on again from that
  phone.
- **iPhone shows nothing.** Make sure you opened the Toolkit from the home-screen icon, and that the
  icon was added from the https away link (an icon added from the http home address cannot receive
  push).
