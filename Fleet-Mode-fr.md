🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · **🇫🇷 Français** · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt) · [🇨🇳 简体中文](Fleet-Mode-zh) · [🇵🇱 Polski](Fleet-Mode-pl) · [🇭🇷 Hrvatski](Fleet-Mode-hr) · [🇸🇮 Slovenščina](Fleet-Mode-sl) · [🇳🇴 Norsk bokmål](Fleet-Mode-nb) · [🇲🇾 Bahasa Melayu](Fleet-Mode-ms) · [🇮🇳 தமிழ்](Fleet-Mode-ta)

# Mode flotte

Le mode flotte fait fonctionner **deux tondeuses ou plus comme une seule**. C'est la raison d'être de la v2. Tout ici passe par l'interrupteur 🚜 de l'en-tête, qui n'apparaît que si votre compte Lymow compte plus d'une tondeuse.

## L'interrupteur

🚜 dans l'en-tête. **Activé :** chaque tondeuse de l'emplacement choisi est affichée sur une seule carte et les commandes de tonte agissent sur la flotte. **Désactivé :** le Toolkit mono-tondeuse exactement comme avant, avec le sélecteur de tondeuse dans l'en-tête. Le choix est mémorisé sur le serveur : il survit aux redémarrages, aux autres navigateurs et aux mises à jour.

## Emplacements

**Réglages → Emplacements.** Créez des sites nommés (« Maison », « Location ») et affectez chaque tondeuse à l'un d'eux. En mode flotte, le sélecteur de tondeuse de l'en-tête devient un **sélecteur d'emplacement** : la carte, les caméras, les sélecteurs de flotte et chaque sélecteur de tondeuse ne montrent que les tondeuses de cet emplacement. « Tous les emplacements » montre chaque tondeuse. Une tondeuse non affectée n'apparaît que sous « Tous les emplacements ».

**Réglages → Fuseau horaire → Fuseaux horaires des emplacements :** chaque emplacement peut garder son propre fuseau. Les tontes programmées, l'éclairage nocturne et les programmes de l'application officielle des tondeuses de ce site s'y conforment. Laissez un emplacement sur « Fuseau horaire du Toolkit » pour utiliser le fuseau ci-dessus ; sans aucun emplacement, ce seul fuseau couvre chaque tondeuse.

## La carte de flotte

Les zones de chaque tondeuse sur une seule carte, le contour de chaque tondeuse dans sa **propre couleur**, plus sa position en direct pendant la tonte ou sa base au repos. La carte s'ajuste à l'emplacement à l'ouverture. Les calques que vous activez — surface tondue, fraîcheur, chaleur de précision, chaleur de liaison — sont dessinés pour chaque tondeuse. Surface tondue et fraîcheur viennent de l'historique cloud de chaque tondeuse, donc chaque installation montre la même image.

**Couleurs des tondeuses :** le point à côté du nom d'une tondeuse dans le récapitulatif est un sélecteur de couleur. Une couleur déjà utilisée par une autre tondeuse est refusée. La couleur est enregistrée sur le serveur et utilisée sur la carte, la légende, le calendrier et la grille des caméras.

**La pastille d'état** au-dessus de la carte compte la flotte : « 1 Tonte · 1 Charge · 0 Pause », plus En attente, Retour à la base, Défaut ou Télécommande quand une tondeuse est dans cet état.

## Commandes de tonte en mode flotte

La barre flottante reste. Ce qui change, c'est où va une commande :

- **Démarrer la tonte :** le bouton Démarrer la tonte est toujours dans la barre, même pendant qu'une autre tondeuse est sortie ou en pause, pour que vous puissiez faire sortir les tondeuses une à une. Choisissez des zones sur la carte de flotte — de n'importe quelle tondeuse — et chaque zone est envoyée à la tondeuse à qui elle appartient. Rien de choisi = vous choisissez quelles tondeuses tondent toutes leurs zones. Dans les deux cas, le sélecteur ne propose que les tondeuses qui peuvent démarrer maintenant — une qui tond déjà, est en route vers la station ou a une tonte inachevée à reprendre n'est pas listée.
- **Qui tond quoi** *(v2.15.0)* : quand les zones choisies figurent sur la carte de plusieurs tondeuses, Démarrer la tonte ouvre **Démarrer la tonte — qui
  tond quoi** : une ligne par partie de la pelouse avec la tondeuse qui la tond (sa propre tondeuse si elle est libre ; une tondeuse occupée ne peut pas être
  choisie) et **Ensuite**, une **deuxième passe** facultative par une autre tondeuse sur le même terrain — par exemple une Lymow One
  d'abord, puis une Lymow One Plus. La deuxième passe démarre dès que la première tondeuse signale cette zone terminée ; elle attend
  tant que cette tondeuse est occupée ou dans ses heures Ne pas déranger, et elle est abandonnée, avec une ligne dans le journal des événements, si la première
  tonte s'arrête avant d'avoir fini la zone ou au bout d'une journée.
- **Pause, Reprendre, Retour à la base, Annuler la tâche, Effacer le défaut :** un sélecteur s'ouvre avec **uniquement les tondeuses concernées par l'action à cet instant** — celles qui tondent pour Pause, celles en pause pour Reprendre, celles en défaut pour Effacer le défaut. Touchez pour choisir, confirmez. Une tondeuse en pause a toujours un bouton **Reprendre**, sur chaque page, même pendant qu'une autre tond.
- Une tondeuse en charge avec une **tonte inachevée** se voit proposer **Reprendre**, jamais Démarrer la tonte (Démarrer jetterait le reste de la coupe). Retour à la base est masqué tant qu'une tondeuse rentre, charge ou est chargée.
- **Multi-passes** en mode flotte : choisissez des zones, réglez les passes, Démarrer — chaque tondeuse exécute son propre multi-passes avec ses zones.

Chaque commande envoyée par la flotte est consignée dans le journal des événements de cette tondeuse : *🧹 « Effacer l'erreur » envoyé — par le sélecteur de flotte*.

## Onglets par tondeuse

En mode flotte, **Télécommande**, **Données avancées** et **Réglages** reçoivent en haut un sélecteur **Tondeuse** listant les tondeuses de l'emplacement choisi. Choisissez une tondeuse et tout l'onglet se recharge pour elle : Télécommande reconnecte sa socket et sa caméra, Données avancées recharge chaque journal et panneau, Réglages recharge ses sections par tondeuse (Avertissements et erreurs, Recharger et reprendre, Options de tonte, Cartes). Changer l'emplacement dans l'en-tête remplit à nouveau les sélecteurs et place chaque onglet sur une tondeuse de cet emplacement.

## Le calendrier

Le calendrier liste les zones de chaque tondeuse. Choisissez des zones de n'importe quelle tondeuse — chacune fait les siennes — ou programmez « toutes les zones » pour chaque tondeuse de l'emplacement. Le programme est enregistré par tondeuse (une copie chacune, liées entre elles), donc Activer / désactiver, ▶ Maintenant, Ignorer et Supprimer agissent sur la copie de chaque tondeuse. Les choix multi-cartes sont aussi groupés par tondeuse.

## Caméras

- **Sélecteur de caméra :** la caméra de la carte a une liste de tondeuses — pointez-la sur n'importe laquelle.
- **Grille des caméras :** 📷 sur la carte en mode flotte ouvre la caméra de chaque tondeuse en même temps. Touchez une image pour ne voir que cette caméra en plein écran (les autres flux s'arrêtent) ; ⊞ Grille ramène la grille et les redémarre. Chaque tuile a sa propre liaison **Auto / WiFi / 4G** (un réglage par tondeuse, partagé avec l'onglet Télécommande et la caméra de l'Aperçu, enregistré sur le serveur), un **✕** rouge pour retirer un flux, un interrupteur **Maintenir** (cette caméra reste en direct quand la page est en arrière-plan ; les autres s'arrêtent et redémarrent à votre retour), le bouton de la lampe, la pastille de télémétrie et les boutons de tâche de la tondeuse.
- **Hors de chez vous** (le lien distant, Nabu Casa), chaque tuile passe tout de suite par le relais du Toolkit au lieu d'essayer
  une liaison directe qui ne peut pas traverser le tunnel (v2.1.8) — les images arrivent en quelques secondes, pas au bout d'une demi-minute.
- **Téléphones :** la grille est en une colonne à la verticale et deux à l'horizontale ; faites défiler pour le reste. Le plein écran est **horizontal uniquement** : touchez ⛶ à la verticale et l'image est présentée de côté jusqu'à ce que vous tourniez le téléphone ; revenez à la verticale et le plein écran se termine.
- Les flux 4G utilisent le forfait de données de la tondeuse. Aucune limite côté Toolkit — chaque tuile décide pour elle-même.

## Enregistrement et envoi des réglages de coupe

En mode flotte, **Enregistrer** sans sélection s'applique à **toutes les zones de chaque tondeuse de la carte** ; avec des zones sélectionnées,
il demande **Zones sélectionnées** ou **Toutes les zones**, et les réglages de chaque zone vont à la tondeuse qui la possède *(v2.10.3)*.
**Réglages → Envoyer aux autres tondeuses** envoie les réglages de coupe affichés dans Aperçu à toutes les zones des tondeuses que vous choisissez
(toutes sont sélectionnées au départ) avec un seul bouton, **Envoyer à toutes les zones**. L'écriture sur chaque tondeuse est relue et
confirmée dans son journal des événements. **Démarrer la tonte** sans sélection demande toujours d'abord quelles tondeuses, afin que vous puissiez tondre toutes les zones d'une
seule.

## Avertissements et erreurs (par tondeuse)

**La reprise automatique après un arrêt** fonctionne désormais seule. Un défaut arrête la tondeuse, le Toolkit attend votre délai, efface le défaut et envoie Reprendre, jusqu'à **Tentatives** fois. La liste des défauts est l'endroit où vous **désactivez un défaut** (la tondeuse vous attend alors) ou lui donnez son propre nombre de tentatives. **Activer la pause automatique de sécurité** ne régit que le fait que le Toolkit arrête lui-même la tondeuse quand un défaut ou une résistance apparaît en pleine tonte. Chaque défaut est consigné par son nom quels que soient les interrupteurs, avec ce que le Toolkit a fait.
