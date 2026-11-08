🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — closed

**The v2 Beta is over.** v2.7.0 is the official Lymow Toolkit for everyone, published on the official repository:
https://github.com/AppGuy77/lymow-toolkit-downloads — with its own wiki at
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. v2.7.0 is the last build on the beta channel, which
closes two weeks after its release; nothing new is published here after it.

## What to do

- **Windows, Linux, macOS:** nothing. Once your Toolkit has taken the v2.7.0 update it follows the official
  releases by itself. If you are still on an older beta, install v2.7.0 from
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — it installs over the beta and keeps your
  sign-in, settings, maps and history.
- **Home Assistant add-on:** an add-on lives in the repository it was installed from, so it cannot move by itself.
  Add the official repository `https://github.com/AppGuy77/lymow-toolkit-downloads` in the app store, install
  **Lymow Toolkit** from it, sign in once inside it, then stop and uninstall the beta add-on. Run only one of the two
  at a time — both use the host network on port 8787. See [Install — Home Assistant](Install-Home-Assistant).
- **Docker:** point your compose file at `ghcr.io/appguy77/lymow-toolkit:latest` (was
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`), then `docker compose pull && docker compose up -d`. Your `./data` is
  untouched. See [Updating](Updating).

Until the add-on or container runs from the official repository or image, the Toolkit shows a
**Move to the official repository** line under its header with the link; it disappears by itself afterwards.

## Reporting a problem

Bugs: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — or the
[Facebook group](https://www.facebook.com/share/g/1Jc7YfPStf/). Security problems: see
[Reporting Bugs and Security](Reporting-Bugs-and-Security).
