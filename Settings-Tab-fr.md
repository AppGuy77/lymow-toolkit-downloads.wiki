🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · **🇫🇷 Français** · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Onglet Réglages

Tout ce que vous configurez. Chaque commande ici est accompagnée d'un **?** au survol qui explique, en langage
clair, exactement ce qu'elle fait — si une valeur peut être modifiée, elle a son aide.

> **Les réglages s'appliquent au fur et à mesure**, de sorte que l'aperçu de la carte se met à jour pendant que vous faites glisser. Cela signifie que vous
> n'avez pas à chercher un bouton Enregistrer — mais aussi qu'ouvrir une fenêtre juste pour regarder changerait
> des choses. Chaque fenêtre de réglages dispose donc d'un bouton **Annuler** qui remet tout exactement
> dans l'état où vous l'avez trouvé, y compris les couleurs de la carte et les interrupteurs des calques. **Terminé** conserve ce que vous avez modifié.

À partir de la **v1.44.0**, les Réglages sont découpés en **sections sur la gauche** au lieu d'un long défilement —
cliquez sur une section pour y aller directement. Sur un téléphone, les sections deviennent une rangée de puces en
haut. Le Toolkit se souvient de la dernière section où vous étiez.

## 🚜 Copier les réglages sur d'autres tondeuses 🧰

Copie les réglages du Toolkit de cette tondeuse vers **une autre tondeuse ou toutes à la fois** — pour faire
tourner plusieurs machines sur la même carte : vous en configurez une et vous copiez, au lieu de tout refaire.

Cochez ce qui est copié :

| | |
|---|---|
| **Réglages de zone et de coupe** | limites de précision par zone, modes de protection de liaison et réglages de coupe (hauteur, vitesse de tonte, lames, motif, espacement, périmètre), plus vos réglages de coupe globaux |
| **Sécurité, protections, bandes de chaleur et fraîcheur** | tout le panneau Sécurité, plus les seuils des bandes de la carte de chaleur et les seuils de jours de fraîcheur |
| **Réglages de déplacement dans les passages** | mode obstacle, hauteur du plateau dans les passages, soulèvement des roues |
| **Alignement de l'image satellite** | le décalage d'imagerie que vous avez ajusté en le faisant glisser |

**Vérifier ce qui sera copié** affiche le plan avant de valider. Rien n'est envoyé à une tondeuse — une tondeuse
qui n'est pas connectée récupère les réglages à sa prochaine connexion. La station, le lien à distance, la connexion,
l'historique des tontes et la couverture ne sont jamais copiés, pas plus que la chaleur enregistrée ou la peinture des
zones tondues : ce sont les mesures réelles de chaque machine.

Les réglages de zone sont associés par zone, les tondeuses doivent donc être sur la même carte.

## 🩹 Avertissements et erreurs 🧰

Le gros morceau, et la raison pour laquelle beaucoup de gens installent le Toolkit. Il surveille en arrière-plan l'état
de la tondeuse *et* ses codes d'erreur, et intervient automatiquement — effacement des erreurs, pause en cas
de mauvais GPS, reprise quand la situation se rétablit. Il ne change jamais ce que la tondeuse *détecte* ; il décide
de ce qui se passe ensuite.

*(v1.55)* Deux systèmes **indépendants**, chacun avec son propre interrupteur :

- **Pause de sécurité automatique** – arrêter la tondeuse quand un défaut ou une résistance apparaît alors qu'elle roule encore. Son interrupteur ne régit que ces deux règles.
- **Effacer les défauts et reprendre automatiquement** – efface l'erreur, attend, reprend, confirme que la tondeuse travaille, et recommence jusqu'à **Tentatives** fois. **Chaque défaut que la tondeuse peut signaler est redémarré sauf si vous l'excluez** dans la liste des défauts, qui les montre tous regroupés par la partie de la machine dont ils proviennent. Une ligne peut avoir son propre nombre de tentatives au lieu du nombre global. Un défaut **désactivé** n'est pas ignoré – la tondeuse s'arrête toujours et vous êtes toujours alerté ; elle n'est simplement pas redémarrée pour vous.

Désactiver un système ne désactive jamais l'autre. Un réglage qui a besoin d'un autre interrupteur est grisé jusqu'à ce que celui-ci soit activé – toujours sur le même écran – et le Toolkit refuse de l'activer sinon.

**Certains défauts ont toujours besoin de vous** – soulevée, inclinée, pente dangereuse, hors limites. Ils sont listés sous **Critique pour la sécurité**, verrouillés : le Toolkit n'envoie rien du tout à la tondeuse tant que l'un d'eux est actif.

Cela ne fonctionne que pendant que le Toolkit tourne, d'où l'importance du service permanent.

C'est aussi ici que se trouve **🛟 Relever le plateau pour se dégager** — en cas de bourrage des lames, de tondeuse bloquée ou de
patinage des roues, il relève le plateau, reprend, et revient à votre hauteur après un passage réussi, avec un plafond de tentatives.

**🏠 La tondeuse rentre à la station en cas d'erreur** se trouve ici aussi. Celui-là est un réglage **de la tondeuse elle-même** —
le même que dans l'application Lymow officielle — affiché et réglé ici pour que les deux applications soient toujours d'accord. En pratique,
il prend le pas sur la reprise automatique : la tondeuse rentre quelques secondes après une erreur, bien avant la fin du
délai d'attente de la reprise automatique. Désactivez-le si vous préférez que le Toolkit remette une tondeuse arrêtée en route sur place.

👉 Tous les détails, chaque option et ce qu'il refuse délibérément de faire :
**[Protections de sécurité et récupération automatique](Safety-Guards-and-Auto-Recovery-fr)**

## 💾 Cartes — sauvegarder et restaurer ✅

Sauvegardez votre carte actuelle, **nommez** vos sauvegardes, **restaurez** une carte enregistrée et **copiez une carte
d'une tondeuse à une autre** partageant la même base RTK. **Télécharger toutes vos cartes sur ce PC** les enregistre
dans le dossier Téléchargements de votre navigateur sous forme de `.zip` (navigateurs de bureau uniquement).

👉 **[Cartes, zones et sauvegardes](Maps-Zones-and-Backups-fr)**

## 🌍 Compte ✅

Connectez-vous depuis **n'importe quelle région** — États-Unis, Europe, Sydney, Hong Kong — et un bouton **Se déconnecter**
dans l'en-tête permet de changer de région ou de compte. Si votre tondeuse n'apparaît pas dans la liste, la
région en est presque toujours la cause. Voir **[Premier démarrage et connexion](First-Run-and-Sign-In-fr)**.

## 📶 Caméra — niveaux de signal 🧰

*(v1.56)* Le moment où la caméra en direct se reconnecte, et celui où **Auto** bascule entre Wi-Fi
et 4G, étaient jusqu'ici des chiffres fixes dans le Toolkit. Ils se règlent désormais vous-même,
**par tondeuse**, et sont enregistrés sur le Toolkit lui-même — chaque navigateur et téléphone avec
lequel vous vous connectez utilise donc les mêmes niveaux, et une mise à jour les conserve. Les
valeurs par défaut sont exactement ce que faisait le Toolkit avant ces réglages : rien ne change
tant que vous ne bougez pas un curseur.

| Réglage | Par défaut | Ce qu'il fait |
|---|---|---|
| **Wi-Fi seul — reconnecter quand le signal Wi-Fi est d'au moins** | -70 dBm | Après une image perdue en mode Wi-Fi seul, le Toolkit attend que la tondeuse réponde sur votre réseau à ce signal ou mieux, deux fois de suite, puis se reconnecte tout seul. Baissez-le (vers -95 dBm) si votre tondeuse travaille avec un signal faible dans une partie du jardin et que la caméra n'y est jamais revenue. |
| **Attendre un signal 4G minimal avant chaque nouvel essai 4G** | Désactivé | Désactivé : une image 4G perdue est réessayée toutes les 5 secondes quel que soit le signal. Activé : chaque essai attend d'abord que le signal 4G de la tondeuse atteigne le curseur qui apparaît alors (-90 dBm par défaut). Une tondeuse qui ne signale aucune valeur 4G réessaie quand même à l'heure. |
| **Auto — quitter le Wi-Fi pour la 4G sur** | Images perdues, 5 par seconde | Ce qui pousse Auto à abandonner l'image Wi-Fi. **Images perdues** juge l'image elle-même : deux secondes de suite à perdre plus que le nombre du curseur par rapport à sa cadence normale (l'image tourne à environ 10 images par seconde, 5 en est donc la moitié) font passer en 4G. **Signal Wi-Fi (dBm)** juge le signal rapporté par la tondeuse : trois mesures de suite au niveau du curseur ou en dessous font basculer, et un signal déjà aussi bas à l'ouverture de la caméra va directement en 4G. Une image sous 3 images par seconde est toujours une raison de basculer. |
| **Auto — revenir au Wi-Fi quand le signal Wi-Fi est d'au moins** | -70 dBm | Pendant qu'Auto est en 4G, il vérifie toutes les 8 secondes ; deux vérifications de suite à ce signal ou mieux ramènent l'image sur le Wi-Fi et arrêtent la consommation de données cellulaires. Toujours maintenu au moins 5 dBm au-dessus du niveau de départ pour qu'Auto ne puisse pas basculer sans arrêt — déplacez un curseur et l'autre suit, et le Toolkit vous le dit. |

**En ce moment** affiche les mesures Wi-Fi et 4G actuelles de la tondeuse (et, pendant qu'une image
Wi-Fi Auto tourne, sa cadence et ses images perdues), pour régler un niveau avec le vrai chiffre sous
les yeux. **Restaurer les valeurs par défaut** ramène cette tondeuse aux chiffres ci-dessus.

Le dBm est la force du signal, et il est négatif : **plus proche de 0 = plus fort** — -65 dBm est
fort, -95 dBm très faible. La caméra en direct elle-même, et le choix Auto / Wi-Fi / 4G, sont sur
l'**[onglet Télécommande](Remote-Tab-fr)**.

## 🌙 Rouler de nuit avec les feux 🧰

C'est le **mode Phares** propre à la tondeuse (le même réglage que dans l'application Lymow), réglé d'ici.
Le Toolkit écrit la plage **sur la tondeuse**, vérifie que la tondeuse l'a bien prise, et la tondeuse
l'applique ensuite d'elle-même — Toolkit ouvert ou non. *(v1.60)*

Choisissez un **Mode** :

- **Heures fixes** — les heures De et À que vous réglez.
- **Du coucher au lever du soleil** — calculée chaque jour à partir de la position de la tondeuse elle-même (l'origine de sa carte ou
  sa dernière position GPS), car la tondeuse n'a pas de capteur de lumière du jour. **Marge** ajoute des minutes d'obscurité de
  chaque côté : la plage s'ouvre autant de minutes avant le coucher du soleil et se ferme autant de minutes après le
  lever du soleil (20–30 couvre le crépuscule et l'aube). Le panneau affiche le coucher, le lever du soleil et la plage calculés pour aujourd'hui.

Dans les deux cas, les feux ne s'allument **que pendant que la tondeuse tond ou roule réellement** dans la
plage — jamais pendant qu'elle attend, charge ou reste sur la station. **Le retour vers la station compte comme un
déplacement** : la tondeuse s'éclaire d'elle-même pendant tout le trajet de retour, car c'est le moment où elle a besoin de voir
le code QR de la station, et l'éclairage s'éteint une fois arrivée.

La tondeuse garde sa plage en heure UTC ; le Toolkit la convertit depuis le **fuseau horaire** de votre Toolkit
(section suivante) le jour où il l'écrit, et la réécrit quand l'heure d'été ou d'hiver la change. La ligne
**Stockée sur la tondeuse** sous la programmation affiche ce que la tondeuse détient réellement, dans votre heure, et
indique quand une écriture n'a pas été confirmée. Désactiver la programmation n'efface qu'une plage écrite par le
Toolkit ; une plage que vous avez réglée dans l'application Lymow n'est pas touchée.

Un appui **manuel** sur l'éclairage l'allume ou l'éteint immédiatement, sur la caméra ou dans l'**[Aperçu](Overview-Tab-fr)**.

## 🕐 Fuseau horaire 🧰

**Réglez-le tôt — il influence bien plus de choses qu'il n'y paraît.** Un seul fuseau régit chaque heure
que le Toolkit vous *affiche* et chaque heure à laquelle il *agit* :

- les horodatages des journaux et des événements
- le **[calendrier des tontes](Calendar-and-Scheduling-fr)** — y compris le jour sur lequel chaque tonte est rangée
- les heures de déclenchement de vos **programmations**
- la plage De/À de l'éclairage de nuit ci-dessus
- l'heure d'installation des **[mises à jour](Updating-fr)** automatiques

Réglez-le sur le fuseau dans lequel se trouve votre **tondeuse**. Ce n'est pas toujours celui du téléphone ou de l'ordinateur
sur lequel vous consultez le Toolkit, et ce n'est pas celui de la machine qui le fait tourner —
un NAS ou un serveur est très souvent réglé sur UTC.

**Tenir compte de l'heure d'été** — laissez-le **activé** et l'horloge suit les saisons comme le fait votre
région, de sorte que 20:00 reste 20:00 été comme hiver. **Désactivez**-le et le
Toolkit garde un seul décalage par rapport à UTC toute l'année : New York reste sur UTC−05:00 même en juillet. Le
panneau affiche le décalage en vigueur en ce moment et vous prévient lorsqu'un décalage fixe s'est écarté d'une heure
des horloges de votre région.

## 🔋 Recharge automatique ✅

Rentrer à la station quand la batterie est faible, puis reprendre la tonte une fois chargée. C'est un vrai réglage de la tondeuse, donc
l'application officielle le voit aussi.

## 🌐 Langue 🧰

**Afficher le Toolkit en** l'une des 17 langues : anglais (US), anglais (UK), néerlandais, allemand, français,
espagnol, danois, finnois, suédois, tchèque, slovaque, hongrois, estonien, letton, lituanien, italien
et portugais. Chaque onglet, aide au survol, message et lien vers le wiki la suit, et les dates et heures sont
écrites comme votre langue les écrit.

Le choix est **enregistré sur le serveur**, il fait donc référence pour toute l'installation — chaque
navigateur, téléphone et panneau Home Assistant qui ouvre le Toolkit affiche la même langue. Vous pouvez
aussi la choisir sur l'écran de connexion avant même de vous connecter. La changer recharge la page.

Les traductions sont relues par des propriétaires de la communauté. Si une formulation sonne faux, utilisez **Suggérer une
meilleure formulation** dans le panneau Langue — cela ouvre un rapport prérempli avec le texte concerné.

## 📏 Unités ✅

**Impérial ou Métrique** pour tout ce qui est affiché — précision en yards ou en mètres, surface, hauteur de
coupe, etc.

## ⚙️ Options de tonte ✅

Trois vrais réglages de la tondeuse, chacun affichant **le réglage actuel de votre tondeuse** pour que vous puissiez les comparer
avec l'application officielle.

| Réglage | Ce qu'il fait |
|---|---|
| **Tondre sous la pluie** | Si la tondeuse tond sous la pluie. Lorsqu'il est désactivé et que de la pluie est détectée, la tondeuse rentre à la station et vous recevez une notification — et une programmation qui se déclenche pendant la pluie ne démarre pas de tonte. |
| **Frein de stationnement en charge** | Un frein de parking pour la station : **Activé** verrouille les roues de la tondeuse pendant la charge pour qu'elle ne puisse pas rouler ni être poussée hors des contacts de charge. **Désactivé** les laisse libres. *(Appelé « Verrouillage en charge » avant la v1.48.1.)* |
| **Chemin de retour à la station** | L'itinéraire de retour. **Trajet direct** rentre tout droit à travers la pelouse ; **Suivre le périmètre** longe plutôt la bordure de la zone — plus long, mais il reste le long de la limite. *(Nouveau dans la v1.48.1.)* |

Tous trois sont stockés **sur la tondeuse**, ils s'appliquent donc aussi aux tontes programmées et à celles lancées depuis
l'application officielle. Lorsque vous en modifiez un, le Toolkit le relit sur la tondeuse et ne le déclare
enregistré qu'une fois la tondeuse l'a confirmé.

> **Corrigé dans la v1.48.1 :** chacun de ces réglages dont la valeur est un « zéro » — **Tondre sous la pluie → Désactivé**, le
> **Frein de stationnement en charge** et **Suivre le périmètre** — se perdait en route vers la tondeuse, qui
> conservait alors ce qu'elle avait déjà. Les choisir semblait fonctionner et ne changeait rien. Ils s'appliquent
> correctement maintenant.

Les listes déroulantes n'affichent plus « Sélectionner… » — chacune démarre sur le réglage réel de votre tondeuse. Tant que la tondeuse
n'en a pas signalé un, la commande attend plutôt que d'afficher une valeur qu'elle n'a pas confirmée.

## 📱 Téléphone et accès à distance 🧰

Un lien sécurisé gratuit pour atteindre le Toolkit depuis n'importe où — **aucun compte à créer, aucune configuration
de routeur, aucune redirection de port** — plus un **code QR** pour l'ajouter à l'écran d'accueil de votre téléphone comme
une application.

L'adresse est **permanente** : elle reste la même après un redémarrage de la tondeuse ou du Toolkit, et
elle est **vérifiée comme réellement joignable avant que le QR ne soit affiché**, pour que vous ne scanniez jamais un lien mort.

👉 **[Accès à distance et votre téléphone](Remote-Access-and-Phone-fr)** — y compris ce que cela implique pour la
sécurité, et comment le désactiver.

## 🌱 Seuils de fraîcheur 🧰

Au bout de combien de jours une zone passe à l'orange, et au bout de combien elle passe au rouge. Expliqué dans
**[Calendrier et programmation](Calendar-and-Scheduling-fr)**.

## 🛰 Précision RTK et limites de liaison 🧰

La précision que doit avoir le fix GPS avant que le Toolkit ne mette la tondeuse en pause, et ce que fait une liaison radio coupée – tous deux réglables **par zone ou canal**, pas seulement globalement, plus une distance « ignorer près de la station » pour chacun. Ces commandes se trouvent dans les réglages **Carte de précision (🛰)** et **Carte de liaison (📡)** de la carte, où vous pouvez voir et sélectionner les zones. *(v1.55)* Chaque garde fonctionne sur son propre interrupteur – elle n'a plus besoin que l'interrupteur principal d'Avertissements & erreurs soit activé.

👉 **[Cartes de chaleur RTK et de liaison](RTK-and-Link-Heat-Maps-fr)**

## 🔑 Mot de passe du tableau de bord

Le mot de passe qui protège la page web elle-même — distinct de votre compte Lymow. C'est lui qui
empêche quiconque sur votre réseau (ou sur Internet, si vous avez activé le lien à distance) de
piloter votre tondeuse. Choisissez-en un solide.

## 🔔 Mises à jour ✅

Nouveau dans la **v1.44.0**. Vous prévient quand une nouvelle version est disponible et, sur Windows, macOS et Linux, peut
l'installer pour vous.

| Commande | Ce qu'elle fait |
|---|---|
| **Rechercher des mises à jour** | Vérifier tout de suite au lieu d'attendre la prochaine vérification programmée |
| **Fréquence** | Heures, jours, chaque semaine, chaque mois — ou jamais |
| **Installer les mises à jour automatiquement** | Désactivé par défaut. Installe à l'heure que vous définissez ci-dessous |
| **Installer à** | Heure de la journée pour les installations automatiques — choisissez un moment où la tondeuse est normalement à la station |
| **Version de retour** | Revenir à une version antérieure (v1.44.0 et plus récentes uniquement) |

Il **n'installe jamais pendant que la tondeuse travaille** — si elle tond, est en pause, rentre ou revient à la
station, la mise à jour attend qu'elle soit à la station ou en veille au lieu de sauter la journée.

**Installer à** se base sur votre section **Fuseau horaire** ci-dessus, pas sur
l'horloge de la machine qui l'héberge — un NAS ou un serveur est très souvent réglé sur UTC. Corrigé dans la v1.45.0.

Sur **Docker** et **Home Assistant**, le Toolkit ne peut pas se remplacer lui-même, les commandes d'installation
automatique y sont donc masquées plutôt qu'affichées sans effet : Docker se met à jour avec
`docker compose pull`, et le module complémentaire se met à jour depuis sa propre page dans Home Assistant.

Seules les vraies versions sont proposées ; les builds de test ne sont jamais annoncés. La vérification demande à la page publique
des versions sur GitHub quelle est la plus récente — rien vous concernant ni concernant votre tondeuse n'est envoyé, et vous pouvez
la désactiver complètement.

Docker et Home Assistant affichent l'avis mais se mettent à jour à leur manière — voir
**[Mise à jour](Updating-fr)**.

## Vous ne trouvez pas un réglage ?

Certaines choses se trouvent là où vous les utilisez plutôt que dans les Réglages :

| Vous cherchez | C'est ici |
|---|---|
| Hauteur de coupe, vitesse, motif, angle, espacement, ordre de tonte | **Réglages de tonte** sur la carte — **[Réglages de coupe](Cutting-Settings-Explained-fr)** |
| Vitesse des lames par zone, limites RTK par zone | Réglages des calques de la carte — **[Cartes de chaleur RTK](RTK-and-Link-Heat-Maps-fr)** |
| Couleur de la peinture des zones tondues et effacement | La rangée des calques sur la carte — **[Aperçu](Overview-Tab-fr)** |
| Choix Wi-Fi/4G de la caméra | **[Onglet Télécommande](Remote-Tab-fr)** |
| Programmations | **[Calendrier](Calendar-and-Scheduling-fr)** |
