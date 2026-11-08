🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · **🇫🇷 Français** · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · [🇨🇳 简体中文](Updating-zh) · [🇵🇱 Polski](Updating-pl) · [🇭🇷 Hrvatski](Updating-hr) · [🇸🇮 Slovenščina](Updating-sl) · [🇳🇴 Norsk bokmål](Updating-nb) · [🇲🇾 Bahasa Melayu](Updating-ms) · [🇮🇳 தமிழ்](Updating-ta)

# Mise à jour

Depuis la **v1.44.0**, le Toolkit vous prévient quand une nouvelle version est disponible et, sous Windows,
macOS et Linux, il peut l'installer pour vous. Docker et Home Assistant affichent l'avis et se mettent à
jour comme ils l'ont toujours fait.

**Vos données sont toujours conservées.** Connexion, sauvegardes de carte, réglages, historique, cartes de
chaleur et peinture des zones tondues survivent à chaque mise à jour sur toutes les plateformes. Vous n'avez
jamais à vous reconnecter ni à refaire vos programmations.

Consultez l'**[Historique des versions](Release-History)** pour savoir ce qui a changé dans chaque version.

## Vous venez de la Bêta v2

La v2.7.0 est la dernière version du canal bêta, qui ferme deux semaines après sa sortie. Une installation Windows, Linux ou macOS
qui a pris la mise à jour v2.7.0 suit ensuite d'elle-même les versions officielles — rien à faire. Le module complémentaire
Home Assistant et Docker ne peuvent pas basculer tout seuls : une ligne « Passer au dépôt officiel » sous l'en-tête
reste affichée tant que l'installation ne tourne pas depuis le dépôt ou l'image officiels. Voir [Bêta](Beta-fr) pour les deux étapes.
Vos données sont conservées dans tous les cas.

## L'avis de mise à jour

Un **⚠️** clignotant apparaît dans l'en-tête, après **☕ Faire un don**, quand une nouvelle version est disponible.
Cliquez dessus pour voir ce qui a changé, puis sur **Mettre à jour maintenant** (Windows, macOS, Linux).

Il s'affiche même lorsque la tondeuse est hors ligne ou qu'aucune tondeuse n'est connectée *(v2.8.4)* : le Toolkit vérifie à l'ouverture de la page,
lorsqu'il se reconnecte et quand vous y revenez (au plus une fois par heure), en plus de la fréquence que vous choisissez dans l'onglet
Mises à jour. Le voir n'installe rien — c'est vous qui décidez, ou les mises à jour automatiques si vous les avez activées.

Vous le verrez s'arrêter, s'installer et revenir — la page se recharge toute seule une fois terminé. Cela
prend environ une minute.

**Il ne se met jamais à jour pendant qu'une tondeuse travaille.** Si **l'une** des tondeuses du compte est en tonte, en pause,
en accostage ou en retour à la station, la mise à jour attend qu'elles soient toutes à la station ou en veille — toutes les tondeuses
depuis la v2.8.1, pas seulement celle affichée à l'écran. Une mise à jour automatique qui aurait dû s'exécuter pendant une tonte est
reportée, pas ignorée. Sous Linux et macOS, la mise à jour installe les paquets de la nouvelle version avant de remplacer le moindre
fichier (v2.8.1) ; si cela échoue, elle s'arrête en indiquant la raison et l'ancienne version continue de fonctionner.

## L'onglet Mises à jour

À partir de la **v2.7.1**, Mises à jour est **son propre onglet**, à côté d'Aperçu, Télécommande et Réglages, plutôt qu'une
section à l'intérieur des Réglages — pour qu'il soit facile à trouver. Tout ce qui suit se trouve sur cet onglet.

| Réglage | Ce qu'il fait |
|---|---|
| **Rechercher des mises à jour** (liste déroulante) | La fréquence de vérification : toutes les 4 ou 12 heures, tous les jours, toutes les semaines, tous les mois — ou jamais |
| **Rechercher des mises à jour** (bouton) | Vérifie tout de suite, au lieu d'attendre la prochaine vérification programmée |
| **Installer les mises à jour automatiquement** | Installe à l'heure que vous choisissez. **La v2.8.1 l'active une fois pour chaque installation**, avec un avis — désactivez-le ici et il reste désactivé |
| **Installer à** | L'heure de la journée pour les installations automatiques — choisissez un moment où la tondeuse est normalement à la station |
| **Version de retour** | Revenir à une version antérieure |

**« Installer à » utilise le [fuseau horaire du Toolkit](Settings-Tab-fr), pas l'horloge de la machine qui
l'exécute.** Avant la v1.45.0, il utilisait l'horloge de l'hôte, si bien que « 3:00 » sur un NAS ou un serveur
réglé en UTC voulait dire tout autre chose. Réglez d'abord le fuseau horaire.

Seules les vraies versions publiées sont proposées. Les versions de test (versions `-inc`) ne sont jamais annoncées.

## Revenir en arrière

**Mises à jour → Version de retour** installe une version antérieure.

**Seules les versions v1.44.0 et plus récentes permettent un retour en arrière.** Les versions antérieures
n'intègrent pas de système de mise à jour : revenir à l'une d'elles vous laisserait sans aucun moyen de mettre
à jour à nouveau, sauf en retéléchargeant à la main. Le sélecteur ne les propose pas.

La liste reste vide tant que vous n'avez pas de version vers laquelle revenir — c'est normal sur une
installation neuve, et la page le dit plutôt que de masquer l'option.

Revenir en arrière est plus risqué qu'avancer : une version plus récente sait lire des réglages plus anciens,
mais une version plus ancienne n'a jamais rien vu de plus récent. Ne revenez en arrière que si une nouvelle
version vous a réellement causé un problème.

## Windows

Utilisez **Mettre à jour maintenant**, ou téléchargez le nouveau **`.msi`** et lancez-le. Il s'installe
directement par-dessus — n'importe quelle version par-dessus n'importe quelle autre — et fait le ménage
derrière lui. Le service redémarre tout seul, et votre icône de la barre des tâches revient.

Vous venez d'une ancienne installation **`.exe`** ? Utilisez **Mettre à jour maintenant** ou lancez le `.msi` — il reprend le même service et le même
dossier d'installation, et retire l'ancienne entrée `.exe` de Ajouter/Supprimer des programmes. Inutile de désinstaller d'abord.

**Espace disque.** Jusqu'à la v1.46.1, chaque machine ayant déjà fait une mise à jour conservait le dernier
installeur utilisé — environ **143 MB**, avec le journal d'installation — et rien ne le supprimait jamais. Depuis
la v1.46.2, les deux sont supprimés une fois la mise à jour terminée, et tout ce qui traînait déjà sur votre
machine est nettoyé au démarrage suivant. Une mise à jour échouée conserve son installeur et son journal
pendant une semaine pour que l'échec puisse encore être diagnostiqué. La taille affichée dans **Ajouter ou
supprimer des programmes** est également correcte maintenant ; elle était auparavant annoncée bien au-dessus
de ce qui est réellement installé.

## macOS

Utilisez **Mettre à jour maintenant**. Pour mettre à jour à la main, téléchargez la nouvelle version
`lymow-mac` et lancez :

```bash
sudo bash install.sh
```

`sudo` est obligatoire depuis la v1.44.0 — voir **[Installation sur macOS](Install-macOS-fr)** pour comprendre pourquoi.

## Linux / Ubuntu / Raspberry Pi

Utilisez **Mettre à jour maintenant**, ou téléchargez la nouvelle version `lymow-ubuntu`, décompressez-la et
relancez :

```bash
sudo bash install.sh
```

C'est idempotent — il réutilise votre connexion et vos sauvegardes, met à jour l'application et redémarre le service.

## Docker

Le Toolkit affiche l'avis, mais un conteneur ne peut pas se remplacer lui-même — il faudrait pour cela accéder
au socket Docker, ce qui équivaut à root sur l'hôte. **Pour les mises à jour automatiques**, l'onglet Mises à jour propose
**Activer les mises à jour automatiques** avec des étapes numérotées et des boutons Copier *(v2.8.1)* : un bloc compose pour la
variante maintenue de Watchtower (`nickfedor/watchtower`) qui met à jour uniquement le conteneur `lymow-toolkit` à 3 h du matin
dans votre fuseau horaire. Sinon, mettez-le à jour de la manière habituelle :

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

`docker image prune -f` supprime les images des anciennes versions que plus rien n'utilise — sans cela, de nombreuses installations Docker
conservent chaque ancienne version. Le journal du conteneur lui-même est limité à 3 × 10 MB par les fichiers compose *(v2.8.3)*.

### Mise à jour depuis une version antérieure à la v1.44.0 — à faire une seule fois

Les anciennes installations **construisent l'image sur votre propre machine** au lieu de télécharger une image
prête à l'emploi : `docker compose pull` ne fait donc rien pour elles, et chaque mise à jour reconstruit tout
depuis zéro.

Remplacez votre `docker-compose.yml` par celui du nouveau téléchargement `lymow-docker`, ou modifiez vous-même
la ligne build :

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

Puis `docker compose pull && docker compose up -d`. À partir de là, une mise à jour n'est plus qu'un
téléchargement. Votre dossier `./data` — connexion, réglages, sauvegardes de carte — reste intact.

**Pour mettre à jour automatiquement**, faites tourner [Watchtower](https://hub.docker.com/r/nickfedor/watchtower) (le fork maintenu qu'utilise l'onglet Mises à jour) à côté :

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

Votre dossier `./data` n'est touché par rien de tout cela.

## Home Assistant

Home Assistant affiche un bouton **Mettre à jour** sur la page du module complémentaire quand une nouvelle
version est disponible. Cliquez dessus — c'est tout.

**Pour mettre à jour automatiquement**, activez **Mise à jour automatique** sur cette même page du module
complémentaire. **Chien de garde**, juste à côté, redémarre le module s'il s'arrête un jour — utile à activer
pour une tondeuse sous surveillance. **La v2.8.1 active les deux une fois** pour le module complémentaire (Home Assistant
le confirme), et l'onglet Mises à jour du Toolkit affiche les deux interrupteurs.

Les mises à jour des modules complémentaires relèvent du Supervisor, qui sait déjà les faire en toute sécurité :
le Toolkit n'essaie donc pas de s'en charger lui-même.

## Comment savoir quelle version j'utilise ?

Elle est affichée dans l'en-tête du tableau de bord. Si elle indique un jour **0.0.0**, quelque chose s'est mal
passé à l'installation — signalez-le dans un [rapport de bug](Reporting-Bugs-and-Security-fr).

## Dois-je mettre à jour ?

Oui, en général — la plupart des versions corrigent des bugs rencontrés sur le terrain, et le
[journal des modifications](Release-History) est rédigé en langage clair pour que vous puissiez voir si un
correctif vous concerne. Seule la dernière version est prise en charge pour les rapports de bug et les
correctifs de sécurité.
