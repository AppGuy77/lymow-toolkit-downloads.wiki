# Your Mower in Home Assistant

Two different things share the name "Home Assistant" here, and it's worth knowing which one
you want:

| | What it is |
|---|---|
| **[The app (add-on)](Install-Home-Assistant)** | The whole Toolkit dashboard, running on your Home Assistant machine. |
| **This page** | Publishes your mower **into** Home Assistant as a device with entities you can automate on. |

They work together, and you can run either on its own. This page is about the second one.

---

## What you get

A device with around **70 entities**: battery, status and errors, RTK fix, precision, satellites
and correction age, WiFi or 4G with signal strength, cut height, blade and travel speed, session
area, time and progress, lifetime totals, map inventory, firmware and serial numbers.

The two most useful are **Current zone** and **Current channel**. The mower reports neither — the
Toolkit works them out from its position against your map. **In dock channel** turning on is a
clean garage-door trigger, far better than guessing from status alone.

Turning **control** on (off by default) adds: Dock, Dock & cancel task, Cancel task, Clear error,
Self-check, a WiFi/4G switch, a Lights switch, a Camera switch, a Cut height control and drive
buttons. **Factory reset is never exposed.**

---

## You need an MQTT broker

Home Assistant talks to devices like this over MQTT, so you need a broker. The usual choice is the
**Mosquitto broker** app, installed from the Home Assistant store the same way as any other app.
Note the username and password you give it.

---

## Setting it up

**Settings → Home Assistant** in the Toolkit.

1. Turn on **Publish to Home Assistant**.
2. Fill in your broker's address, port, username and password.
3. Optionally tick **Allow Home Assistant to control the mower**. Leave it off if you only want
   readings — with it off, the buttons and switches are not published at all.
4. Press **Save**.

That alone gets you the device and its entities: Home Assistant discovers them by itself, and
there is no YAML to write.

### Let the Toolkit do the rest

At the top of the same panel is **Set up Home Assistant for me**. Give it your Home Assistant
address and an access token, press the button, and it will:

- add the **MQTT integration** to Home Assistant, using the broker details you just saved
- create the **live camera**
- file the mower under a **Lawn** area
- build the mower a **dashboard**

**Getting a token:** in Home Assistant, click your user name at the bottom of the sidebar, open
the **Security** tab, scroll to **Long-lived access tokens**, and click **Create Token**. Copy it
and paste it into the Toolkit. It is stored on your machine only.

**The address** defaults to `homeassistant.local` on port `8123`. Type an IP address instead if
that name doesn't resolve on your network. You do not need to work out whether it uses HTTPS —
the Toolkit tries both and keeps whichever answers.

Press the button again whenever you like. It **updates** what is already there rather than making
copies, so it is safe to re-run after an upgrade — and if you have several mowers, each one gets
its own camera and its own dashboard, named after the mower.

---

## The dashboard it builds

Sensors, controls, and — at the top — the Toolkit's **Remote tab itself**: the live camera with
the joystick on top of it, the telemetry that matters while you drive, the lights, and the same
cut height and blade controls you get in the Toolkit. Dock and Cancel work while you are driving,
and **Stop** steps out of remote control rather than leaving the mower in it.

> ### ⚠️ Blades and the camera
> As in the Toolkit, remote driving is only unlocked while the live camera picture is arriving,
> and the blades stop by themselves if it stops. See
> **[Safety and Disclaimer](Safety-and-Disclaimer)**.

### If you reach Home Assistant over HTTPS

A browser will not show an `http` page inside an `https` one — there's no way around that, and no
setting that changes it. So when your Home Assistant is published over `https` (a DDNS name, a
reverse proxy, Nabu Casa), the remote-control card uses your **away-from-home link**, which is
`https`. The Toolkit works this out for itself by asking Home Assistant how it is reached.

If **Away access** is switched off there is no `https` address to use, so the card is left out
and the setup report tells you why. Everything else — sensors, buttons, camera, cut height —
carries on working. Turn Away access back on and the card returns by itself.

---

## Trouble?

**"Home Assistant already has an MQTT integration…"** — Home Assistant allows only one MQTT
integration, and none of your mower's entities arrived through the one it has, so it points at a
different broker. Remove it under **Settings → Devices & Services → MQTT** and press Set up again.
If you only just turned the feed on, wait a few seconds and retry first.

**Nothing appears in Home Assistant** — check **Publish to Home Assistant** is on and the panel
says connected. Broker address, username and password are the usual culprits.

**The buttons and switches are missing** — **Allow Home Assistant to control the mower** is off.
With it off they are not published at all, so there is nothing in Home Assistant to find.

**"Home Assistant rejected the token"** — tokens can be revoked and do not survive some restores.
Create a new one and paste it again.

More in **[Troubleshooting](Troubleshooting)**.
