🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · **🇳🇴 Norsk bokmål** · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — avsluttet

**v2 Beta er over.** v2.7.0 er den offisielle Lymow Toolkit for alle, publisert i det offisielle depotet:
https://github.com/AppGuy77/lymow-toolkit-downloads — med sin egen wiki på
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. v2.7.0 er den siste versjonen på betakanalen, som
stenges to uker etter utgivelsen; ingenting nytt publiseres her etter den.

## Hva du skal gjøre

- **Windows, Linux, macOS:** ingenting. Når Toolkit har tatt imot oppdateringen til v2.7.0, følger den de offisielle
  utgivelsene av seg selv. Er du fortsatt på en eldre beta, installerer du v2.7.0 fra
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — den installeres over betaen og beholder
  innloggingen, innstillingene, kartene og historikken din.
- **Home Assistant-tillegg:** et tillegg hører til depotet det ble installert fra, så det kan ikke flytte seg selv.
  Legg til det offisielle depotet `https://github.com/AppGuy77/lymow-toolkit-downloads` i appbutikken, installer
  **Lymow Toolkit** derfra, logg inn én gang i det, og stopp og avinstaller deretter beta-tillegget. Kjør bare ett av de to
  om gangen — begge bruker vertsnettverket på port 8787. Se [Installasjon — Home Assistant](Install-Home-Assistant-nb).
- **Docker:** pek compose-filen din på `ghcr.io/appguy77/lymow-toolkit:latest` (var
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`), og kjør deretter `docker compose pull && docker compose up -d`. `./data` blir
  ikke rørt. Se [Oppdatering](Updating-nb).

Til tillegget eller containeren kjører fra det offisielle depotet eller bildet, viser Toolkit en
**Flytt til det offisielle depotet**-linje under toppfeltet med lenken; den forsvinner av seg selv etterpå.

## Melde fra om et problem

Feil: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — eller
[Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/). Sikkerhetsproblemer: se
[Melde feil og sikkerhetsproblemer](Reporting-Bugs-and-Security-nb).
