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
| **Sécurité, protections, bandes de chaleur et fraîcheur** | tout le panneau Avertissements et erreurs (y compris l'annulation des tontes non lancées par le Toolkit), plus les seuils des bandes de la carte de chaleur et les seuils de jours de fraîcheur — grisé tant que **Mêmes réglages pour toutes les tondeuses** est activé, car toutes les tondeuses ont déjà les mêmes |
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

*(v1.46)* **Chaque erreur a son propre interrupteur et son propre nombre de tentatives de redémarrage**, regroupés par
partie de la machine dont elle provient. Ouvrez une catégorie pour voir ce que signifie chaque erreur et choisir ce que
le Toolkit en fait. Une erreur **désactivée** n'est pas ignorée — la tondeuse s'arrête quand même et vous êtes
quand même alerté ; elle n'est simplement pas redémarrée pour vous.

**Certaines erreurs exigent toujours votre intervention** — soulèvement, inclinaison, chute dangereuse, sortie des limites. Le Toolkit
n'envoie strictement rien à la tondeuse tant que l'une d'elles est active.

Cela ne fonctionne que pendant que le Toolkit tourne, d'où l'importance du service permanent.

C'est aussi ici que se trouve **🛟 Relever le plateau pour se dégager** — en cas de bourrage des lames, de tondeuse bloquée ou de
patinage des roues, il relève le plateau, reprend, et revient à votre hauteur après un passage réussi, avec un plafond de tentatives.

**🏠 La tondeuse rentre à la station en cas d'erreur** se trouve ici aussi. Celui-là est un réglage **de la tondeuse elle-même** —
le même que dans l'application Lymow officielle — affiché et réglé ici pour que les deux applications soient toujours d'accord. En pratique,
il prend le pas sur la reprise automatique : la tondeuse rentre quelques secondes après une erreur, bien avant la fin du
délai d'attente de la reprise automatique. Désactivez-le si vous préférez que le Toolkit remette une tondeuse arrêtée en route sur place.

**🚫 Annuler les tontes non lancées par le Toolkit** *(v2.8.1, désactivé par défaut)* arrête en quelques secondes une nouvelle
tonte lancée à la main depuis l'application officielle, avec le bouton de la tondeuse ou par un autre Toolkit, et **Après l'annulation**
renvoie la tondeuse à la station ou la laisse là où elle s'est arrêtée. Une tonte lancée par ce Toolkit, une reprise après une
charge et une tonte lancée par un planning créé dans l'application officielle ne sont jamais annulées.

**⚙️ Mêmes réglages pour toutes les tondeuses** *(v2.8.1)* se trouve en haut de ce panneau lorsque votre compte a plus d'une
tondeuse. **Activé :** un seul jeu de réglages Avertissements et erreurs pour toutes les tondeuses — gestion des défauts, reprise
automatique, relevage du plateau pour se dégager, annulation des tontes non lancées par le Toolkit, le retour à la station sur erreur
propre à la tondeuse, les protections RTK et de liaison et les cartes de chaleur (onglet Carte ⚙️), les journaux d'échantillons RTK et
de charge, Enregistrer les événements et les jours de Fraîcheur — y compris une tondeuse ajoutée plus tard. L'activer demande d'abord
confirmation, et chaque tondeuse reçoit les réglages de la tondeuse affichée à l'écran. **Désactivé :** chaque tondeuse a les siens ;
les tondeuses s'affichent sous forme de liste — touchez celles que vous modifiez, et **Enregistrer** applique ce qui est affiché à
chacune d'elles (le panneau indique quand les tondeuses choisies sont réglées différemment). Chaque enregistrement indique pour quelles
tondeuses il a été fait, et le journal des événements de chaque tondeuse le consigne. Ce sont les réglages de ce Toolkit : une autre
installation (le module complémentaire Home Assistant, un autre ordinateur) garde les siens.

👉 Tous les détails, chaque option et ce qu'il refuse délibérément de faire :
**[Protections de sécurité et récupération automatique](Safety-Guards-and-Auto-Recovery-fr)**

## 💾 Cartes — sauvegarder et restaurer ✅

Sauvegardez votre carte actuelle, **nommez** vos sauvegardes, **restaurez** une carte enregistrée et **copiez une carte
entre deux tondeuses** partageant la même base RTK. Les sauvegardes sont des points de restauration cloud, vous pouvez donc
les restaurer sur la même tondeuse ou sur une autre vous appartenant.

👉 **[Cartes, zones et sauvegardes](Maps-Zones-and-Backups-fr)**

## 💾 Réglages — sauvegarde et restauration 🧰 *(v2.14.0)*

Déplacez le Toolkit vers un autre ordinateur ou une autre plateforme (Windows, Mac, Linux, Docker ou l'add-on Home Assistant) sans
avoir à le reconfigurer.

- **Télécharger les réglages** enregistre un seul fichier avec tous les réglages que vous avez faits — préférences, Avertissements et erreurs, programmations,
  réglages de coupe par zone, le décalage de l'angle de coupe, réglages des passages, emplacements, noms des bases RTK, l'alignement de l'image
  satellite et vos choix Home Assistant — plus ce que montre la carte : la peinture des zones tondues, l'historique de fraîcheur et les
  cartes de chaleur RTK et de liaison. Votre connexion, vos mots de passe et vos jetons n'y figurent jamais.
- Sur le nouveau Toolkit, **connectez-vous avec la même méthode qu'avant** (e-mail, Google ou Apple — votre adresse à distance suit
  votre compte), puis **Restaurer depuis un fichier**. Le Toolkit montre ce que le fichier va changer et si ses tondeuses sont sur
  ce compte, garde une copie de vos réglages actuels, écrit les réglages du fichier et vérifie chaque valeur ensuite.
- **Réglages d'avant la restauration** télécharge cette copie : une restauration peut donc être annulée en restaurant cette copie.
- La restauration attend tant qu'une tondeuse tond ou qu'une tonte multi-passes ou multi-cartes est en cours.
- Arrêtez d'abord l'ancien Toolkit : deux Toolkits sur un même compte se disputent l'adresse à distance.

## 🛰 Multiple RTK 🧰 *(v2.7.1)*

Pour un jardin doté de **plus d'une station de base RTK**. Nommez chaque base et attribuez chaque carte enregistrée à la
base sur laquelle elle a été relevée, pour que la restauration d'une carte lie la bonne base avant que la tondeuse ne tonde et que sa
position et ses cartes de chaleur s'alignent — et uniquement avec la tondeuse sur sa station *(v2.8.0)*. Chaque base a aussi
son propre alignement de l'imagerie satellite : appuyez sur **Aligner l'imagerie** pour chaque base, une fois par fournisseur d'imagerie
*(v2.8.0)*. Un jardin à base unique n'en a jamais besoin.

👉 **[Cartes de chaleur RTK et de liaison](RTK-and-Link-Heat-Maps-fr)**

## 📷 Caméra — niveaux de signal 🧰

Quand la caméra en direct perd son image, elle se reconnecte toute seule, et Auto bascule de lui-même entre Wi-Fi et 4G. Les niveaux qui pilotent les deux se règlent ici, **par tondeuse**, et sont enregistrés sur le Toolkit lui-même : chaque navigateur et appareil avec lequel vous vous connectez utilise les mêmes niveaux, et une mise à jour les conserve. Les valeurs par défaut sont exactement ce que le Toolkit faisait avant ces réglages.

- **Wi-Fi seul — se reconnecter quand le signal Wi-Fi est au moins** (par défaut -70 dBm). Baissez-le vers -95 dBm si votre tondeuse fonctionne avec un signal faible dans une partie du jardin et que la caméra n'y revenait jamais seule.
- **Attendre un signal 4G minimal avant chaque tentative 4G** (désactivé par défaut : une image 4G perdue est retentée toutes les 5 secondes). Activez-le pour que chaque tentative attende le niveau 4G du curseur qui apparaît.
- **Auto — quitter le Wi-Fi pour la 4G sur** : **Images perdues** (par défaut, 5 par seconde par rapport à la cadence normale de l'image) ou **Signal Wi-Fi (dBm)**. Chaque choix affiche son propre curseur. Une image sous 3 images par seconde est toujours une raison de basculer.
- **Auto — revenir au Wi-Fi quand le signal Wi-Fi est au moins** (par défaut -70 dBm). Il reste toujours au moins 5 dBm au-dessus du niveau de départ, pour qu'Auto ne puisse pas osciller ; le Toolkit le dit quand il en déplace un pour garder l'écart.

Une ligne en direct au-dessus des curseurs montre le signal Wi-Fi et 4G actuel de la tondeuse et, pendant qu'une image Wi-Fi Auto tourne, sa cadence et ses images perdues, pour choisir un niveau avec le vrai chiffre sous les yeux. **Restaurer les valeurs par défaut** remet une tondeuse au comportement d'avant 2.1.5. Le dBm est la puissance du signal : plus proche de 0 est plus fort, -65 dBm fort, -95 dBm très faible.

## 🌍 Compte ✅

Connectez-vous depuis **n'importe quelle région** — États-Unis, Europe, Sydney, Hong Kong, Singapour — et un bouton **Se déconnecter**
dans l'en-tête propose **Se déconnecter de cet appareil** pour changer de région ou de compte, ou **Se déconnecter de tous les appareils**
*(v2.8.0)* pour mettre fin d'un coup à toutes les sessions de votre compte Lymow — l'application officielle sur chaque téléphone, chaque
Toolkit et chaque module complémentaire Home Assistant. Chacun doit ensuite se reconnecter avec votre mot de passe. Si votre tondeuse n'apparaît pas dans la liste, la
région en est presque toujours la cause. Voir **[Premier démarrage et connexion](First-Run-and-Sign-In-fr)**.

## 💡 Feux 🧰

La section **Feux** (appelée *Feux de nuit* avant la v2.7.2) contrôle deux feux distincts sur la
tondeuse : les **phares** avec lesquels elle roule la nuit, et les **LED indicatrices** rouge et verte de son châssis.

### 🌙 Rouler de nuit

C'est le **Mode phares** propre à la tondeuse (le même réglage que dans l'application Lymow), réglé d'ici.
Le Toolkit écrit la plage **sur la tondeuse**, vérifie que la tondeuse l'a prise en compte, et la tondeuse
l'applique ensuite d'elle-même — Toolkit ouvert ou non. *(v2.7)*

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

Cochez **Inclure les LED indicatrices** pour que les LED du châssis (ci-dessous) s'allument pendant ces mêmes
heures d'éclairage de nuit tant que la tondeuse travaille — c'est le Toolkit qui s'en charge, il doit donc être en cours d'exécution.

Un appui **manuel** sur les phares les bascule aussitôt, sur la caméra ou dans l'**[Aperçu](Overview-Tab-fr)**.

### 💡 LED indicatrices *(v2.7.3)*

Les **LED d'état du châssis** rouge et verte de la tondeuse — ce que l'application Lymow appelle **Vehicle LED**. L'interrupteur
les **allume ou les éteint**, et affiche toujours l'état que la tondeuse elle-même signale, de sorte qu'une modification
faite ici apparaît aussi dans l'application officielle. Désactivé, elles restent éteintes ; activé, elles s'allument. Utilisez **Inclure les LED
indicatrices** sous *Rouler de nuit* (ci-dessus) si vous voulez qu'elles ne s'allument que pendant vos heures d'éclairage de nuit. En
**mode flotte**, choisissez la tondeuse dans le sélecteur de la section — les LED de chaque tondeuse lui sont propres.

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

### Horloges des tondeuses *(v2.14.9)* ✅

Sous le sélecteur de fuseau, **Horloges des tondeuses** liste chaque tondeuse connectée avec son firmware et le fuseau horaire qu'elle garde pour
ses propres programmations, son éclairage de nuit et ses heures de Recharger et reprendre. C'est **un seul réglage, partagé avec l'application Lymow officielle** :
choisissez un fuseau ici (ou donnez son propre fuseau à l'Emplacement de la tondeuse) et le Toolkit l'écrit sur la tondeuse, l'application l'affiche
donc ; définissez un fuseau dans l'application et la tondeuse le garde, le Toolkit l'affiche et l'utilise donc. **Définir maintenant** écrit immédiatement le fuseau
choisi ici. Les firmwares de tondeuse **v2.1.51.2 et plus récents** gardent le fuseau par son nom et s'adaptent d'eux-mêmes à l'heure d'été ;
les firmwares plus anciens gardent un décalage fixe par rapport à UTC, que le Toolkit corrige à chaque changement d'heure. Les programmations faites
dans l'application officielle apparaissent sur le [Calendrier](Calendar-and-Scheduling-fr) à l'heure où la tondeuse les exécute réellement.

**Tenir compte de l'heure d'été** — laissez-le **activé** et l'horloge suit les saisons comme le fait votre
région, de sorte que 20:00 reste 20:00 été comme hiver. **Désactivez**-le et le
Toolkit garde un seul décalage par rapport à UTC toute l'année : New York reste sur UTC−05:00 même en juillet. Le
panneau affiche le décalage en vigueur en ce moment et vous prévient lorsqu'un décalage fixe s'est écarté d'une heure
des horloges de votre région.

## 🔋 Recharger et reprendre ✅

Deux interrupteurs, tous deux de vrais réglages de la tondeuse — l'application officielle voit aussi chaque modification. La tondeuse applique les heures
Ne pas déranger que Recharger et reprendre automatique soit activé ou non (l'application officielle fait de même), chaque interrupteur est donc indépendant
*(v2.12.1)*.

- **Recharger et reprendre automatique** (interrupteur) — l'interrupteur Recharger et reprendre de l'application officielle. Activé : la tondeuse rentre se recharger à la station à votre
  niveau de retour et repart terminer la tonte une fois votre niveau de reprise atteint, dans les heures Ne pas déranger.
  Désactivé : elle tond jusqu'à ce que la batterie soit faible et reste à la station, et le Toolkit ne la renvoie jamais tondre non plus.
- **Ne pas déranger** (interrupteur) — la fonction Ne pas déranger de l'application officielle. Activé : les tontes ne peuvent démarrer qu'entre **Heure de début** et
  **Heure de fin** (à votre heure locale ; l'application affiche les mêmes heures dans l'autre sens) — aucune tonte n'est démarrée en dehors,
  ni depuis le Toolkit, ni par ses programmations, ni par l'application officielle, et la tondeuse ne repart après une recharge qu'à l'intérieur de ces heures. La
  plage peut passer minuit (06:00 à 23:00 laisse 23:00–06:00 au calme). Désactivé : les tontes peuvent démarrer à toute heure — le Toolkit
  écrit les mêmes Heure de début et Heure de fin sur la tondeuse, ce que l'application officielle écrit elle aussi pour Ne pas déranger désactivé.
- **Retour à la station à** / **Reprendre après une charge à** — 5–95 % par paliers de 5 % ; la reprise est toujours au-dessus du retour.
- **Heures** *(v2.12.0)* — **Heures fixes** = l'Heure de début et l'Heure de fin telles que vous les avez réglées. **Soleil et rosée (automatique)** = le
  Toolkit calcule les heures chaque jour à partir de la position de la tondeuse et les écrit sur la tondeuse, de sorte qu'elles restent valables
  Toolkit fermé. **Démarrer la tonte** : un nombre défini de **Minutes après le lever du soleil**, ou **Quand la rosée a séché** selon la
  prévision météo. **Arrêter la tonte** : **Au coucher du soleil** (moins les **Minutes avant le coucher du soleil**), ou **Quand la rosée se dépose** selon la
  prévision — ce qui peut être bien après la tombée de la nuit par soirée sèche. Un choix basé sur la prévision vous demande d'abord d'accepter de partager le
  **secteur** de votre tondeuse (sa position arrondie à environ 11 km, jamais l'emplacement exact) avec le service météo gratuit
  Open-Meteo ; la prévision n'est demandée qu'après votre accord, toutes les 3 heures et chaque jour, et **Arrêter le partage** y met fin. Si
  la prévision ne peut pas être obtenue ce jour-là, les heures suivent le lever du soleil + vos minutes et le coucher du soleil, et la ligne d'état le dit.
  La ligne d'état affiche les heures du jour, le lever et le coucher du soleil, le moment où la rosée sèche et se dépose, et si la tondeuse
  les a confirmées.

Le panneau affiche ce que la tondeuse elle-même rapporte. **Enregistrer** attend que la tondeuse ait rapporté son réglage actuel,
envoie le réglage complet, puis indique si la tondeuse l'a confirmé. Le Toolkit respecte les mêmes heures quand il
renvoie la tondeuse tondre après une charge. Si les heures apparaissent un jour grisées dans l'application Lymow, réglez-les une nouvelle fois.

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

De vrais réglages de la tondeuse, chacun affichant **le réglage actuel de votre tondeuse** pour que vous puissiez les comparer
avec l'application officielle.

| Réglage | Ce qu'il fait |
|---|---|
| **Tondre sous la pluie** | Si la tondeuse tond sous la pluie. Lorsqu'il est désactivé et que de la pluie est détectée, la tondeuse rentre à la station et vous recevez une notification — et une programmation qui se déclenche pendant la pluie ne démarre pas de tonte. |
| **Frein de stationnement en charge** | Un frein de parking pour la station : **Activé** verrouille les roues de la tondeuse pendant la charge pour qu'elle ne puisse pas rouler ni être poussée hors des contacts de charge. **Désactivé** les laisse libres. *(Appelé « Verrouillage en charge » avant la v1.48.1.)* |
| **Chemin de retour à la station** | L'itinéraire de retour. **Trajet direct** rentre tout droit à travers la pelouse ; **Suivre le périmètre** longe plutôt la bordure de la zone — plus long, mais il reste le long de la limite. *(Nouveau dans la v1.48.1.)* |
| **Ignorer les mauvaises herbes et les jeunes pousses en déplacement** | L'interrupteur de l'application officielle *(v2.12.0)* : avec l'évitement d'obstacles Intelligente, **Activé** laisse la tondeuse rouler sur les mauvaises herbes et les jeunes pousses fines au lieu de les contourner ; **Désactivé** les traite comme des obstacles. Stocké sur la tondeuse ; affiché uniquement quand l'évitement d'obstacles est sur Intelligente. |

Tous trois sont stockés **sur la tondeuse**, ils s'appliquent donc aussi aux tontes programmées et à celles lancées depuis
l'application officielle. Lorsque vous en modifiez un, le Toolkit le relit sur la tondeuse et ne le déclare
enregistré qu'une fois la tondeuse l'a confirmé.

> **Corrigé dans la v1.48.1 :** chacun de ces réglages dont la valeur est un « zéro » — **Tondre sous la pluie → Désactivé**, le
> **Frein de stationnement en charge** et **Suivre le périmètre** — se perdait en route vers la tondeuse, qui
> conservait alors ce qu'elle avait déjà. Les choisir semblait fonctionner et ne changeait rien. Ils s'appliquent
> correctement maintenant.

Les listes déroulantes n'affichent plus « Sélectionner… » — chacune démarre sur le réglage réel de votre tondeuse. Tant que la tondeuse
n'en a pas signalé un, la commande attend plutôt que d'afficher une valeur qu'elle n'a pas confirmée.

## 📱 Accès téléphone et notifications 🧰

Un lien sécurisé gratuit pour atteindre le Toolkit depuis n'importe où — **aucun compte à créer, aucune configuration
de routeur, aucune redirection de port** — plus un **code QR** pour l'ajouter à l'écran d'accueil de votre téléphone comme
une application.

L'adresse est **permanente** : elle reste la même après un redémarrage de la tondeuse ou du Toolkit, et
elle est **vérifiée comme réellement joignable avant que le QR ne soit affiché**, pour que vous ne scanniez jamais un lien mort.

👉 **[Accès à distance et votre téléphone](Remote-Access-and-Phone-fr)** — y compris ce que cela implique pour la
sécurité, et comment le désactiver.

Les **notifications push** vivent dans la même section : des notifications sur l'écran de verrouillage sans application et sans Home
Assistant, par le navigateur du téléphone lui-même, gratuitement. Activez-les depuis le téléphone : ouvrez le Toolkit depuis son
lien à distance https, ajoutez-le à l'écran d'accueil (un geste sur Android ; deux gestes sur iPhone, montrés sur la page),
et appuyez sur **Activer pour ce téléphone**. Mêmes messages et même liste **Quelles notifications** que le
canal Home Assistant ; un seul canal à la fois. Page complète : **[Notifications push](Push-Notifications-fr)**.

**Notifications propres à Lymow** *(v2.8.1)* : les messages que reçoit l'application officielle (tonte démarrée, pluie, défauts de
charge) arrivent par le même canal, un par événement. Le **Niveau de notification** affiché à cet endroit est le réglage de
l'application officielle propre à chaque tondeuse ; le Toolkit le maintient sur **Tout** et il est verrouillé, car le Toolkit se
réveille lui aussi et agit en fonction de ces messages. Ce qui arrive sur votre téléphone se choisit toujours dans **Quelles notifications**.

**Rester connecté en permanence** *(v2.8.1, sous Connectivité)* : un interrupteur, désactivé par défaut. Quand la tondeuse est
arrêtée depuis une minute sans rien à capturer, le Toolkit se déconnecte du cloud Lymow, comme l'application officielle quand elle
est fermée, et se reconnecte dès que Lymow signale que la tondeuse a démarré, repris ou s'est arrêtée sur une erreur, quand vous
ouvrez la page, envoyez une commande, avant une programmation du Toolkit, et pour la caméra. Activé = rester connecté 24 h/24,
comme avant. Voir **[Données avancées](Advanced-Data-Tab-fr)** → Trafic cloud.

**Priorité réseau** *(v2.8.6, sous Connectivité)* : le réglage propre à la tondeuse, identique à Paramètres → Réseau →
Priorité réseau dans l'application officielle, pour chaque tondeuse. **Wi-Fi prioritaire** : la tondeuse utilise le Wi-Fi
lorsqu'il est disponible et bascule d'elle-même sur la 4G si le Wi-Fi se coupe. **4G prioritaire** : elle utilise toujours
les données cellulaires lorsque la 4G est disponible — des frais de données cellulaires peuvent s'appliquer. Le Toolkit
demande confirmation avant de basculer et indique quand la tondeuse l'a confirmé.


## 🌱 Seuils de fraîcheur 🧰

Au bout de combien de jours une zone passe à l'orange, et au bout de combien elle passe au rouge. Expliqué dans
**[Calendrier et programmation](Calendar-and-Scheduling-fr)**.

## 🛰 Précision RTK et limites de liaison 🧰

La précision que doit atteindre la position GPS avant que le Toolkit ne mette la tondeuse en pause, et ce que fait une coupure
de liaison radio — les deux réglables **par zone ou par passage**, pas seulement globalement, plus une distance
« ignorer près de la station » pour chacun. Ces commandes se trouvent dans les réglages **Chaleur de précision (🛰)** et **Chaleur de liaison (📡)**
de la carte, où vous pouvez voir et sélectionner les zones.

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

Il **n'installe jamais pendant qu'une tondeuse travaille** — si **l'une** des tondeuses du compte tond, est en pause,
rentre ou revient à la station, la mise à jour attend qu'elles soient toutes à la station ou en veille au lieu de sauter
la journée (toutes les tondeuses depuis la v2.8.1, pas seulement celle affichée à l'écran).

**La v2.8.1 active les mises à jour automatiques une fois pour chaque installation** (à l'heure réglée ici, quand toutes les
tondeuses sont en veille), avec un avis ; désactivez-les ici et elles restent désactivées. Sous Linux et macOS, une mise à jour
installe les paquets de la nouvelle version avant de remplacer le moindre fichier.

**Installer à** se base sur votre section **Fuseau horaire** ci-dessus, pas sur
l'horloge de la machine qui l'héberge — un NAS ou un serveur est très souvent réglé sur UTC. Corrigé dans la v1.45.0.

Sur **Docker** et **Home Assistant**, le Toolkit ne peut pas se remplacer lui-même, ses propres commandes d'installation
automatique y sont donc masquées : Docker se met à jour avec `docker compose pull` (l'onglet Mises à jour propose des
instructions pas à pas **Activer les mises à jour automatiques** avec Watchtower, v2.8.1), et sur Home Assistant le Toolkit
active la **Mise à jour automatique** et le **Chien de garde** de Home Assistant lui-même pour le module complémentaire (v2.8.1)
et affiche les deux interrupteurs ici.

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
| Niveaux de signal caméra — niveau de reconnexion, 4G minimal, quand Auto part et revient | Section **Caméra** ci-dessus |
| Programmations | **[Calendrier](Calendar-and-Scheduling-fr)** |
