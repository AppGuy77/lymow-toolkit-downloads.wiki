🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — chiusa

**La Beta v2 è finita.** La v2.7.0 è il Lymow Toolkit ufficiale per tutti, pubblicato sul repository ufficiale:
https://github.com/AppGuy77/lymow-toolkit-downloads — con la sua wiki su
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. La v2.7.0 è l'ultima build sul canale beta, che
chiude due settimane dopo la sua uscita; dopo di essa qui non viene pubblicato più nulla.

## Cosa fare

- **Windows, Linux, macOS:** niente. Una volta che il tuo Toolkit ha preso l'aggiornamento v2.7.0, segue da solo le
  versioni ufficiali. Se sei ancora su una beta più vecchia, installa la v2.7.0 da
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — si installa sopra la beta e conserva
  accesso, impostazioni, mappe e cronologia.
- **Componente aggiuntivo Home Assistant:** un componente aggiuntivo vive nel repository da cui è stato installato, quindi non può spostarsi da solo.
  Aggiungi il repository ufficiale `https://github.com/AppGuy77/lymow-toolkit-downloads` nello store, installa
  **Lymow Toolkit** da lì, accedi una volta al suo interno, poi arresta e disinstalla il componente aggiuntivo beta. Esegui solo uno dei due
  alla volta — entrambi usano la rete host sulla porta 8787. Vedi [Installazione — Home Assistant](Install-Home-Assistant-it).
- **Docker:** punta il tuo file compose a `ghcr.io/appguy77/lymow-toolkit:latest` (era
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`), poi `docker compose pull && docker compose up -d`. La tua cartella `./data` resta
  intatta. Vedi [Aggiornare](Updating-it).

Finché il componente aggiuntivo o il container non gira dal repository o dall'immagine ufficiali, il Toolkit mostra una riga
**Passa al repository ufficiale** sotto l'intestazione, con il link; dopo scompare da sola.

## Segnalare un problema

Bug: https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — oppure il
[gruppo Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/). Problemi di sicurezza: vedi
[Segnalare bug e sicurezza](Reporting-Bugs-and-Security-it).
