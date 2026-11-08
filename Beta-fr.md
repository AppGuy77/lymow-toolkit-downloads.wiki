🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · **🇫🇷 Français** · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · [🇨🇳 简体中文](Beta-zh) · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Bêta — terminée

**La Bêta v2 est terminée.** La v2.7.0 est le Lymow Toolkit officiel pour tout le monde, publié sur le dépôt officiel :
https://github.com/AppGuy77/lymow-toolkit-downloads — avec son propre wiki sur
https://github.com/AppGuy77/lymow-toolkit-downloads/wiki. La v2.7.0 est la dernière version du canal bêta, qui
ferme deux semaines après sa sortie ; plus rien de nouveau n'est publié ici ensuite.

## Que faire

- **Windows, Linux, macOS :** rien. Une fois que votre Toolkit a pris la mise à jour v2.7.0, il suit de lui-même les
  versions officielles. Si vous êtes encore sur une bêta plus ancienne, installez la v2.7.0 depuis
  https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — elle s'installe par-dessus la bêta et conserve votre
  connexion, vos réglages, vos cartes et votre historique.
- **Add-on Home Assistant :** un add-on vit dans le dépôt depuis lequel il a été installé, il ne peut donc pas changer de dépôt tout seul.
  Ajoutez le dépôt officiel `https://github.com/AppGuy77/lymow-toolkit-downloads` dans la boutique d'applications, installez
  **Lymow Toolkit** depuis celui-ci, connectez-vous une fois dedans, puis arrêtez et désinstallez l'add-on bêta. N'en faites tourner qu'un
  à la fois — les deux utilisent le réseau hôte sur le port 8787. Voir [Installer — Home Assistant](Install-Home-Assistant-fr).
- **Docker :** faites pointer votre fichier compose sur `ghcr.io/appguy77/lymow-toolkit:latest` (au lieu de
  `ghcr.io/appguy77/lymow-toolkit-v2-beta`), puis `docker compose pull && docker compose up -d`. Votre dossier `./data` n'est
  pas touché. Voir [Mise à jour](Updating-fr).

Tant que l'add-on ou le conteneur ne tourne pas depuis le dépôt ou l'image officiels, le Toolkit affiche une ligne
**Passer au dépôt officiel** sous son en-tête, avec le lien ; elle disparaît d'elle-même ensuite.

## Signaler un problème

Bugs : https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — ou le
[groupe Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/). Problèmes de sécurité : voir
[Signaler des bugs et la sécurité](Reporting-Bugs-and-Security-fr).
