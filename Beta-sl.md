🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · **🇸🇮 Slovenščina** · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — zaprto

**Beta različica v2 je končana.** v2.7.0 je uradni Lymow Toolkit za vse, objavljen v uradnem repozitoriju:
https://github.com/AppGuy77/lymow-toolkit-downloads — z lastnim wikijem na
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. v2.7.0 je zadnja različica na kanalu beta, ki se
zapre dva tedna po njeni izdaji; po njej tukaj ne bo objavljeno nič novega.

## Kaj storiti

- **Windows, Linux, macOS:** nič. Ko vaš Toolkit namesti posodobitev v2.7.0, sam sledi uradnim
  izdajam. Če še uporabljate starejšo beta različico, namestite v2.7.0 s strani
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — namesti se čez beta različico in ohrani vašo
  prijavo, nastavitve, zemljevide in zgodovino.
- **Dodatek za Home Assistant:** dodatek ostane v repozitoriju, iz katerega je bil nameščen, zato se ne more sam preseliti.
  V trgovini z aplikacijami dodajte uradni repozitorij `https://github.com/AppGuy77/lymow-toolkit-downloads`, iz njega namestite
  **Lymow Toolkit**, se v njem enkrat prijavite, nato pa ustavite in odstranite beta dodatek. Hkrati naj teče samo eden od
  obeh — oba uporabljata omrežje gostitelja na vratih 8787. Glejte [Namestitev — Home Assistant](Install-Home-Assistant-sl).
- **Docker:** v datoteki compose nastavite `ghcr.io/appguy77/lymow-toolkit:latest` (prej
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`), nato zaženite `docker compose pull && docker compose up -d`. Vaša mapa `./data` ostane
  nedotaknjena. Glejte [Posodabljanje](Updating-sl).

Dokler dodatek ali vsebnik ne teče iz uradnega repozitorija oziroma slike, Toolkit pod glavo prikazuje
vrstico **Preselite se v uradni repozitorij** s povezavo; nato sama izgine.

## Prijava težave

Napake: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — ali
[skupina na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/). Varnostne težave: glejte
[Prijava napak in varnostnih težav](Reporting-Bugs-and-Security-sl).
