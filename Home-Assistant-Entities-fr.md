🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · **🇫🇷 Français** · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt) · [🇨🇳 简体中文](Home-Assistant-Entities-zh) · [🇵🇱 Polski](Home-Assistant-Entities-pl) · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Votre tondeuse dans Home Assistant

Deux choses différentes portent ici le nom « Home Assistant », et il vaut mieux savoir laquelle
vous voulez :

| | Ce que c'est |
|---|---|
| **[L'application (module complémentaire)](Install-Home-Assistant-fr)** | Tout le tableau de bord du Toolkit, exécuté sur votre machine Home Assistant. |
| **Cette page** | Publie votre tondeuse **dans** Home Assistant sous forme d'appareil avec des entités sur lesquelles vous pouvez bâtir des automatisations. |

Les deux fonctionnent ensemble, et vous pouvez utiliser l'un ou l'autre seul. Cette page concerne le second.

---

> **Pas de Home Assistant ?** Les mêmes notifications arrivent sur votre téléphone sans application et sans Home Assistant :
> **[Notifications push](Push-Notifications-fr)**. Un seul canal à la fois — activer l'un désactive l'autre.

## Ce que vous obtenez

Un appareil avec environ **70 entités** : batterie, état et erreurs, position RTK, précision, satellites
et âge des corrections, WiFi ou 4G avec la force du signal, hauteur de coupe, vitesse des lames et de déplacement, surface,
durée et progression de la session, totaux cumulés, inventaire des cartes, firmware et numéros de série.

**RTK fix** est le verdict du Toolkit, pas l'indicateur brut : l'indicateur de positionnement de la tondeuse, relevé par la lecture récente du récepteur RTK lui-même quand il dit Fixe ou Flottante — la même valeur que juge la protection de précision (v2.2.2). L'indicateur brut est toujours là sous **Position quality**.

Les deux plus utiles sont **Zone actuelle** et **Passage actuel**. La tondeuse ne signale ni l'une ni l'autre — le
Toolkit les déduit de sa position par rapport à votre carte. Là où des zones se chevauchent, Zone actuelle est la zone en cours de tonte — la zone que la tonte en cours a sélectionnée et n'a pas encore terminée — et non n'importe quel polygone qui contient la tondeuse par hasard. Le passage à l'état actif de **Dans le passage d'accostage** est un
déclencheur propre pour une porte de garage, bien meilleur qu'une supposition à partir du seul état.

Activer **Autoriser Home Assistant à contrôler la tondeuse** ajoute l'entité tondeuse (démarrer, pause, station), Station (garder la tâche), Rentrer et annuler la tâche, Annuler la tâche, Effacer l'erreur, Autocontrôle et un interrupteur Éclairage, pour que vos automatisations et les boutons des notifications puissent agir sur la tondeuse. L'activer demande si la tondeuse doit rester connectée au cloud ou simplement répondre aux commandes *(v2.8.6)* — voir **Rester connecté en permanence** dans **[Réglages](Settings-Tab-fr)**. La conduite à distance n'est pas une entité Home Assistant : c'est la vue télécommande du Toolkit lui-même sur le tableau de bord. **La réinitialisation d'usine n'est jamais exposée.**

> Depuis la v1.50.2, il n'y a plus d'entité caméra ni d'interrupteur Caméra séparés — la caméra en direct vit dans la
> carte de télécommande du tableau de bord (l'onglet Télécommande du Toolkit lui-même, intégré ci-dessous). Si vous aviez l'ancienne
> entité caméra, la mise à jour la supprime pour vous.

---

## Noms des entités

Les entités de la tondeuse portent le nom de la tondeuse : **`sensor.johnny_5_battery`**, `switch.johnny_5_led`,
`lawn_mower.johnny_5_mower` (les espaces deviennent des tirets bas). Les nouvelles entités reçoivent ces noms d'elles-mêmes. Les entités que vous
aviez déjà gardent leurs anciens noms (comme `sensor.device_3ee0c0ecf1e4_battery`) jusqu'à ce que vous les renommiez dans
**Réglages → Home Assistant → Noms des entités** :

| | |
|---|---|
| **Prévisualiser** | Affiche l'ancien et le nouveau nom de chaque entité, les automatisations, scripts, scènes et tableaux de bord qui seraient mis à jour, et tout ce qui doit être modifié à la main. Ne change rien. |
| **Renommer maintenant** | Enregistre une sauvegarde, renomme les entités (leur historique les suit) et met à jour les automatisations, scripts, scènes et tableaux de bord qui les utilisent. Les éléments conservés dans des fichiers YAML sont listés avec la modification exacte à faire à la main. |
| **Télécharger** | Enregistre ces éléments **en l'état** ou **avec les identifiants au nom de la tondeuse**, avec en dessous la liste de chaque ancien et nouveau nom pour un rechercher-remplacer. |
| **Restaurer / Mettre à jour** | Remet un fichier téléchargé (ou modifié) dans Home Assistant, après avoir sauvegardé ce qu'il remplace. |

Désactiver **Activer Home Assistant et les automatisations** enregistre d'abord la même sauvegarde ; l'activer donne aux
entités le nom de la tondeuse et met à jour ce qui les utilise.

## Activation

**Réglages → Home Assistant** comporte deux cadres, chacun avec son propre interrupteur. **Notifications sur téléphone** est en haut et
n'a besoin de rien d'autre. **Home Assistant et automatisations** est en dessous : un seul interrupteur, **Activer Home Assistant et les automatisations**.

Home Assistant communique avec ce type d'appareils via MQTT, il lui faut donc un broker : le module complémentaire **Mosquitto broker**.

- **Sur le module complémentaire Home Assistant :** si Mosquitto n'est pas encore installé, un bouton **Installer Mosquitto** se trouve au-dessus de
  l'interrupteur et ouvre la page du module complémentaire dans une nouvelle fenêtre ; l'interrupteur reste grisé tant que Mosquitto ne tourne pas, puis
  s'active de lui-même sans rechargement. Une fois activé, le module complémentaire récupère l'identifiant du broker auprès du Supervisor de Home Assistant,
  et ajoute tout seul l'intégration MQTT, la pièce Lawn et le tableau de bord. Ni adresse, ni mot de passe, ni jeton d'accès.
  Si Mosquitto s'arrête plus tard, la configuration indique de le démarrer (ou de l'installer) dans Paramètres → Modules complémentaires → Mosquitto broker —
  Home Assistant ne permet pas à un module complémentaire de démarrer d'autres modules complémentaires *(v2.8.1)*.
- **Sur Windows, Docker, Linux ou macOS :** ouvrez **Adresse Home Assistant et jeton d'accès (requis hors du module complémentaire)** au-dessus de l'interrupteur et renseignez-les
  d'abord (le jeton vient de votre profil Home Assistant → Sécurité → Jetons d'accès de longue durée). L'interrupteur
  configure ensuite tout, en installant et démarrant Mosquitto grâce à ce jeton quand votre Home Assistant a des modules complémentaires.

**Avant de s'activer**, le Toolkit cherche tout ce qui pourrait entrer en conflit et vous demande confirmation : l'intégration Lymow-HA
(elle et le Toolkit se partagent l'unique connexion au cloud Lymow et s'éjectent mutuellement), des automatisations qui
font déjà référence à Lymow, une intégration MQTT pointant vers un autre broker — et une installation précédente du Toolkit, dont les appareils
tondeuse, les tableaux de bord et la pièce Lawn sont réutilisés tels quels et dont les anciens identifiants de broker sont supprimés.

**Il se répare tout seul.** À chaque démarrage, dès qu'une tondeuse est en ligne, le Toolkit vérifie que Home Assistant répond, que le
broker accepte l'identifiant enregistré et que les entités de la tondeuse sont présentes, et relance la configuration de lui-même si
quelque chose cloche. La seule chose qu'il ne peut pas réparer, c'est un jeton que Home Assistant rejette : le panneau le dit et en demande un
nouveau. Vous n'avez jamais à effacer les données et à repartir de zéro.

## Le tableau de bord qu'il construit

Un tableau de bord par tondeuse, portant le nom de la tondeuse : une ligne de synthèse avec la batterie, l'état et les erreurs, et en dessous la
**vue télécommande** propre au Toolkit — la caméra en direct et le joystick — intégrée depuis le Toolkit. Rien d'autre : la conduite
à distance ne passe pas par des entités Home Assistant, et il n'y a ni boutons de pilotage, ni carte « Où elle est », ni
carte « Commandes ». Chaque entité reste sur la page d'appareil de la tondeuse et dans l'Aperçu pour vos automatisations.

Sur Windows, Docker, Linux et macOS, le tableau de bord est dans la barre latérale de Home Assistant avec l'icône de robot. Sur le module
complémentaire, l'entrée de la barre latérale est le Toolkit lui-même, le tableau de bord se rejoint donc depuis l'Aperçu ou par son adresse.

## Notifications sur téléphone

**Réglages → Home Assistant → Notifications sur téléphone** — son propre cadre avec son propre interrupteur (v1.60.2). Il n'a
**pas** besoin de Activer Home Assistant et les automatisations, d'un broker ni d'aucune configuration : les notifications push passent par Home Assistant lui-même, vers
chaque téléphone qui a l'application Home Assistant Companion. Sur le module complémentaire, il n'y a rien à configurer du tout ; sur Windows,
Docker ou Linux, il utilise l'adresse Home Assistant et le jeton d'accès du cadre Home Assistant et automatisations en dessous.

Les messages sont courts à dessein — le téléphone affiche le nom de la tondeuse en titre, le corps dit ce qu'elle fait :

| Tonte | Retour à la station & charge | Problèmes | Actions du Toolkit |
|---|---|---|---|
| Tonte démarrée : Avant, Pelouse arrière | Retour à la station pour charger — tâche restante | Erreur : Moteur de lames bloqué | Le programme Jours de semaine a échoué : … |
| Reprise de la tâche : Pelouse arrière | Retour à la station pour charger — tâche terminée | ARRÊT D'URGENCE | Programmation Jours de semaine sautée : … |
| Zone terminée : Pelouse arrière | Charge complète | Erreur effacée | Toolkit mis à jour en 1.60.2 |
| Tâche terminée : 3 zones, 412 m², 58 min (41 %) | Arrêtée dans le jardin | Bloquée dans Pelouse arrière | Échec de la mise à jour du Toolkit |
| Tâche annulée / Fin de la tâche à 41 % — inachevée | | Soulevée | A besoin de vous : la reprise automatique a abandonné |
| En pause dans Pelouse arrière / En pause : RTK faible | | Hors ligne / De nouveau en ligne | PAUSE NON CONFIRMÉE, toujours En tonte |
| | | Verrouillage géo-clôture | Échec de la protection précision RTK |
| | | Défaut de charge | Arrêt de sécurité : … |
| | | Message de la tondeuse n° 15 | Passe 1 sur 2 terminée / Multi-passes arrêté : … |
| | | | Reconnectez-vous à Lymow |
| | | | Tonte annulée : non lancée par le Toolkit |

Cause et effet ne font qu'une notification : quand le Toolkit met la tondeuse en pause pour la précision RTK ou une liaison avec la base perdue, la ligne
En pause porte la raison, et le propre « En pause » de la tondeuse un instant plus tard n'est pas répété ; une reprise faite par le Toolkit
voyage dans la ligne Reprise de la tâche (« Reprise de la tâche : Pelouse arrière, RTK revenu »). **Reprise de la tâche** nomme la première zone de la tâche que la
tondeuse n'a pas terminée — là où elle se dirige, même quand elle part de la station. **Chaque trajet vers la station fait une seule
notification** *(v2.8.5)*, envoyée dès que son issue est connue : « Retour à la station pour charger — tâche restante » (ou « tâche restante,
ne reprendra pas d'elle-même » avec Recharger et reprendre désactivé, plus « (pluie) » pour un retour à cause de la pluie), « — tâche terminée », « — tâche
annulée » ou « — fin de la tâche à 41 % ». Une pause de recharge, c'est cette notification puis « Reprise de la tâche » ; Charge complète n'est pas envoyé
pour elle. Le retour à la station après une erreur est annoncé par la notification de l'erreur elle-même. Retour à la station, À la station, Pluie et retour sur batterie faible déclenchent toujours
l'événement Home Assistant, mais ne sont pas envoyés au téléphone. « Erreur » attend dix secondes le nom du défaut.

**Chaque notification a son propre interrupteur.** **Choisir les notifications…** ouvre la liste complète des 31 messages — une ligne
par message, chacune avec un interrupteur, le texte exact que le téléphone affichera, et un bouton **Tester** qui envoie ce seul
message à vos téléphones tout de suite. Tout activer / Tout désactiver par groupe, Valeurs par défaut, et un champ de recherche ; le compteur à côté du bouton indique
combien sont activées. C'est une seule liste pour tout le compte, enregistrée sur le Toolkit, chaque navigateur voit donc la même. Un message
n'est envoyé que si Notifications push vers l’application Home Assistant est activé, si son groupe est activé et si son propre interrupteur est activé ; l'entité événement se déclenche quand même
pour chaque événement. Les messages et leurs boutons arrivent dans la langue définie dans les Réglages. Les boutons **Pause, Reprendre, Station, Arrêter et
rentrer, Annuler la tâche et Effacer l'erreur** accompagnent la notification et empruntent le même chemin de commande que les boutons du tableau de bord, ils
ont donc besoin de **Autoriser Home Assistant à contrôler la tondeuse**. Chaque événement déclenche aussi une **entité événement** Home Assistant par
tondeuse, pour vos propres automatisations et annonces sur enceinte.

Les notifications ne dépendent pas du journal des événements : elles sont envoyées même quand « Enregistrer les événements » est désactivé.

---

## Désactivation

Désactivez **Activer Home Assistant et les automatisations**. La publication s'arrête et une liste vous laisse choisir ce qu'il faut retirer : les
appareils tondeuse et leurs entités, ainsi que les tableaux de bord et la pièce Lawn (les deux cochés par défaut). L'intégration MQTT,
son identifiant et le broker Mosquitto ne sont proposés que si rien d'autre dans Home Assistant n'utilise MQTT, et sont décochés
par défaut — la passerelle Zigbee ou les capteurs de quelqu'un d'autre ne partent jamais avec le Toolkit. Sur le module complémentaire, Mosquitto
lui-même se supprime dans Paramètres → Modules complémentaires : Home Assistant ne permet pas à un module complémentaire de supprimer d'autres
modules complémentaires, la liste l'indique donc *(v2.8.1)*. Vos réglages et votre jeton sont conservés, donc
réactiver se fait en un clic. Désactivé reste désactivé, sur le module complémentaire aussi.

## Un problème ?

**« Home Assistant already has an MQTT integration… »** — Home Assistant n'autorise qu'une seule intégration
MQTT, et aucune des entités de votre tondeuse n'est arrivée par celle qu'il a, elle pointe donc vers un
autre broker. Supprimez-la sous **Paramètres → Appareils et services → MQTT**, puis désactivez et réactivez **Activer Home Assistant et les automatisations**, en laissant les suppressions décochées.
Si vous venez tout juste d'activer la publication, attendez quelques secondes et réessayez d'abord.

**Rien n'apparaît dans Home Assistant** — vérifiez que **Activer Home Assistant et les automatisations** est activé et que le panneau
indique **Activé.** avec un nombre d'entités. L'adresse du broker, le nom d'utilisateur et le mot de passe sont les coupables habituels.

**Les boutons et interrupteurs manquent** — **Autoriser Home Assistant à contrôler la tondeuse** est désactivé.
Désactivé, ils ne sont pas publiés du tout, il n'y a donc rien à trouver dans Home Assistant.

**« Home Assistant rejected the token »** — les jetons peuvent être révoqués et ne survivent pas à certaines restaurations.
Créez-en un nouveau et collez-le de nouveau.

**« Ce Toolkit ne publie pas : le broker n'a pas confirmé la connexion. »** — en général, l'identifiant du broker a
été supprimé dans Home Assistant. Désactivez puis réactivez **Activer Home Assistant et les automatisations**, en laissant les suppressions décochées : il remarque que l'identifiant ne
fonctionne plus, en crée un nouveau et se reconnecte. Un broker qui vous appartient n'est jamais touché.

Plus d'informations dans **[Dépannage](Troubleshooting-fr)**.
