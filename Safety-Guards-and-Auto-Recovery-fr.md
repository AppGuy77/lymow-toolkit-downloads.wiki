🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · **🇫🇷 Français** · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt)

# Protections de sécurité et récupération automatique

🧰 **Toolkit uniquement.** Cette fonction tourne en arrière-plan, surveille à la fois l'**état** de la tondeuse et ses
**codes d'erreur et d'avertissement**, et intervient automatiquement — en mettant la tonte en pause quand les conditions
se dégradent, et en effaçant les erreurs puis en reprenant quand il s'agit des fausses alertes du quotidien.

Tout se configure dans **[Réglages](Settings-Tab-fr)**. Chaque option a un survol **?** qui l'explique
en français courant, et chaque partie peut être activée ou désactivée indépendamment.

> ### ⚠️ À lire avant de vous fier à quoi que ce soit ici
> - **Cela ne fonctionne que pendant que le Toolkit est en marche.** C'est pour cela que le service d'arrière-plan
>   permanent compte. Toolkit arrêté = pas de protections.
> - **Ce n'est pas un substitut à la surveillance.** Rien ici ne rend la tondeuse sûre à laisser
>   près de personnes, d'animaux ou de mains. Voir **[Sécurité et avertissement](Safety-and-Disclaimer-fr)**.
> - **Le firmware de la tondeuse garde toujours le dernier mot.** Il refusera de bouger tant qu'un vrai
>   danger — comme un soulèvement ou une inclinaison — persiste, quoi que demande le Toolkit. C'est
>   exactement ce qu'il faut.

---

## Chaque système de sécurité a son propre interrupteur

*(v1.55)* Il y a trois systèmes indépendants, et en désactiver un n'en désactive jamais un autre :

| Système | Où | Ce qu'il fait |
|---|---|---|
| **Pause de sécurité automatique** | Réglages → Avertissements & erreurs | Arrête la tondeuse quand un défaut ou une résistance apparaît alors qu'elle roule encore |
| **Effacer les défauts et reprendre automatiquement** | Réglages → Avertissements & erreurs | Efface l'erreur, attend, reprend, confirme, jusqu'à **Tentatives** fois |
| **Garde de précision RTK** et **garde de liaison RTK** | Onglet Carte | Pausent quand le fix ou la liaison radio se dégrade, reprennent quand ça revient |

Un réglage qui a besoin d'un autre interrupteur est **grisé jusqu'à ce que cet interrupteur soit activé, sur le même écran**, et le Toolkit refuse de l'activer sinon. Avant la v1.55, l'interrupteur principal d'Avertissements & erreurs désactivait silencieusement tous les autres quand il était éteint.

## Chaque défaut est redémarré sauf si vous l'excluez

*(v1.55)* Sous **Réglages → Avertissements & erreurs**, un interrupteur (**Effacer les défauts et reprendre automatiquement**), un nombre de **Tentatives** (de 1 à 100 – pas d'« indéfiniment ») et une **Attente avant redémarrage** couvrent chaque défaut. La liste des défauts montre **chaque code que la tondeuse peut signaler**, regroupé par la partie de la machine dont il provient – **Lame & coupe, Traction & roues, Blocage / patinage / obstacles, Station / charge / batterie, Navigation & trajet, RTK & positionnement, Capteurs & caméra, Interne, Autres** – et chacun est redémarré sauf si vous le désactivez là. Une ligne peut avoir son propre nombre de tentatives au lieu du nombre global, si bien qu'un choc de pare-chocs peut réessayer une douzaine de fois quand une caméra morte n'en a qu'une.

**Une erreur DÉSACTIVÉE n'est pas ignorée.** La tondeuse s'arrête quand même, vous êtes quand même alerté, et elle
va quand même dans le journal des événements. Le Toolkit ne la redémarre simplement pas à votre place — ce qui est exactement
le comportement de la tondeuse sans le Toolkit installé.

### Activées par défaut

*(v1.55)* **Tout**, sauf un arrêt qui ne signale aucun code de défaut (« Arrêté, aucun code de défaut signalé » sous Interne), qui démarre exclu parce qu'il n'y a rien à consulter. Si vous aviez configuré des défauts individuels avant la v1.55, vos nombres de tentatives ont été repris comme remplacements par ligne.

### Les erreurs qui ont toujours besoin de vous

**Soulevée, levage bloqué, pente dangereuse, inclinaison excessive, hors limites, et deux avertissements de sécurité des lames.** Tant que l'un d'eux est actif, le Toolkit n'envoie **rien du tout** à la tondeuse – il n'efface pas l'erreur, ne la redémarre pas et ne la met même pas en pause. Le firmware s'est arrêté pour une raison, et une tondeuse soulevée qui redémarre, ce sont des lames qui tournent là où sont les mains. Ils sont listés sous **Critique pour la sécurité**, verrouillés, pour que vous voyiez exactement quels défauts sont les vôtres.

### Comment fonctionne un redémarrage

Le Toolkit **efface l'erreur**, attend votre compte à rebours **Attente avant redémarrage**, envoie **Reprendre**, et
recommence jusqu'au nombre propre à cette erreur avant d'abandonner et de vous alerter. Les alertes nomment l'erreur réelle —
par ex. *« Signal caméra perdu (#32) »*.

Un redémarrage ne peut pas faire disparaître de force une vraie erreur. Si la cause est toujours là, la tondeuse s'arrête simplement à nouveau,
et c'est précisément à cela que sert le nombre de tentatives.

**La reprise est confirmée, pas supposée** (v1.45.0). Envoyer la commande et annoncer un succès n'est
pas la même chose que voir la tondeuse bouger — avant la v1.45.0, le Toolkit faisait le premier, et après un
relevage du plateau de coupe, seule une tondeuse sur quatre environ repartait réellement. Il surveille désormais
l'état de la tondeuse elle-même et **renvoie la commande jusqu'à ce que la tondeuse travaille vraiment**, puis consigne le
résultat dans le journal des événements : **`resume_confirmed`** avec le nombre de tentatives nécessaires, ou
**`resume_not_confirmed`** avec l'état dans lequel la tondeuse est restée. Si votre tondeuse ne redémarre pas,
c'est cette seconde entrée qu'il faut chercher — et elle vaut la peine d'être jointe si vous le signalez.

### Ce qui a changé de place en v1.46

Ces réglages avaient leurs propres cases et sont désormais le réglage de la ligne de leur propre erreur. Vos choix existants
ont été conservés.

| Avant | Maintenant |
|---|---|
| Inclure les avertissements des lames dans la surveillance | Les lignes W#11 / W#12 / W#13 / W#32 sous **Lames et coupe** |
| Effacement auto du pare-chocs coincé (E44) + Tentatives d'effacement E44 max. | La ligne **Pare-chocs coincé (#44)** sous Obstacles et pare-chocs |
| Tentatives de redémarrage max. (un seul plafond pour tout) | Le nombre propre à chaque erreur |
| Sur batterie faible (#31), retour à la station | La ligne **Batterie faible (#31)** — elle rentre charger, elle n'a donc pas de nombre de tentatives |

**Surchauffe moteur (#2)** et **Surchauffe des lames (W#11)** étaient réessayées comme n'importe quelle autre erreur avant
la v1.46 ; elles vous attendent désormais, sauf si vous les activez.

### Récupération des erreurs RTK

*(v1.55)* Les **erreurs** RTK et de positionnement propres au firmware sont des lignes sous **RTK & positionnement** dans la liste des défauts, redémarrées sauf exclusion comme tout le reste. Leur particularité est inchangée : un mauvais fix est un état, pas un événement, donc le Toolkit attend que le fix revienne et **reste** revenu avant chaque tentative, et une tentative retenue ne coûte rien. C'est autre chose que les gardes de précision et de liaison ci-dessous – celles-ci surveillent la qualité mesurée et mettent en pause jusqu'à ce qu'elle **revienne**, sans aucun comptage.

## 🛟 Relever le plateau pour se dégager

Une tondeuse enlisée dans de l'herbe épaisse signale en général un **bourrage des lames** ; une tondeuse qui talonne sur le terrain
signale un **blocage** ou un **patinage de roue**. Dans les deux cas, relever le plateau de coupe suffit normalement
pour qu'elle puisse s'en sortir en roulant.

Avec cette option activée, la récupération devient : **effacer l'erreur → relever le plateau à sa position la plus haute → reprendre**.
Elle revient ensuite à votre hauteur normale une fois que la tondeuse a coupé **proprement** pendant la durée que vous
avez définie — toute nouvelle erreur relance ce chronomètre, si bien que le plateau n'est jamais redescendu directement dans la zone
qui l'a bloqué.

| Réglage | |
|---|---|
| **Relever le plateau pour se dégager** | Activé/désactivé — **désactivé par défaut**, puisqu'il modifie la hauteur de coupe sur votre pelouse |
| **Tentatives de relevage du plateau** | 1–5, par défaut **2** |
| **Retour à la hauteur normale après** | Secondes de tonte propre, par défaut **90** |

- Utilisé **uniquement** pour les erreurs de bourrage / blocage / patinage. Une erreur de pare-chocs, de batterie, de GPS ou de caméra ne relève jamais le
  plateau — un plateau plus haut ne règle aucune de celles-ci.
- **Plafonné à dessein.** Une fois vos tentatives épuisées, le Toolkit s'arrête, laisse la tondeuse en pause et
  vous alerte. Une lame réellement coincée, ou une tondeuse vraiment bloquée même à la hauteur maximale, ne doit
  pas être réessayée indéfiniment.
- La hauteur est **toujours remise en place** — y compris si la tonte se termine, si vous annulez, ou si le Toolkit redémarre
  en plein sauvetage. Elle n'est jamais laissée relevée.
- Chaque relevage et chaque retour figurent dans le **Journal des événements** avec les hauteurs et le numéro de tentative.

## Résistance des lames — bourrage, blocage, surintensité, surchauffe

Détecte une lame qui peine ou qui s'est arrêtée **même quand la tondeuse indique encore qu'elle est « En tonte »**.
Elle met la tondeuse en pause et récupère avec les mêmes réglages que ci-dessus.

C'est celle-ci qui évite à un moteur de lames de cuire dans l'herbe épaisse et mouillée.

## Pare-chocs coincé (erreur 44 / « E44 »)

La **fausse alerte** la plus fréquente sur ces machines. Lorsqu'elle est activée, le Toolkit **l'efface et
reprend**, en réessayant toutes les quelques secondes — vous choisissez le nombre de tentatives, ou illimité.

Depuis la v1.45.0, il attend d'abord la durée **Attente avant redémarrage (secondes)**, comme pour toute autre erreur. Auparavant, il
effaçait instantanément quelle que soit la valeur réglée, ce qui donnait l'impression que le réglage ne fonctionnait pas.

## Blocage / résistance (« Dégagement »)

Met la tondeuse en pause quand elle lutte pour se dégager, plutôt que de la laisser forcer.

*(v1.56.4)* **« Escaping » est la manœuvre propre de la tondeuse**, aussi le Toolkit ne la met plus en pause à l'instant où elle commence. Quand la tondeuse heurte quelque chose et recule pour se dégager, elle dispose de **30 secondes** pour s'en sortir seule avant que la règle de résistance ne la mette en pause — comme le fait l'application officielle. Une tondeuse toujours bloquée après ce délai, ou qui signale un vrai code de blocage ou de bourrage, est mise en pause aussitôt comme avant. C'est ce qui se cachait derrière « des pauses aléatoires que je ne m'explique pas », le plus souvent là où le signal RTK est faible et où la tondeuse dévie et glisse davantage : interrompre cette manœuvre dès son début pouvait laisser la tondeuse à l'arrêt sans erreur affichée et sans notification de l'application Lymow. Le journal des événements enregistre chaque manœuvre — « se dégage », puis soit la tondeuse qui se libère, soit la pause — et nomme, pour chaque pause envoyée par le Toolkit, ce qui a mis la tondeuse en pause (une pause sans motif du Toolkit est nommée comme l'application officielle, Home Assistant ou un second Toolkit sur le même compte). Quitter la commande à distance ne met plus en pause une tonte qui n'était jamais sous commande à distance.

## 🛰 Protection de précision RTK

Met la tonte en pause quand **la qualité de position se dégrade** — mauvaise vue du ciel, position qui dérive — et reprend
quand elle se rétablit, pour que la tondeuse ne coupe pas pendant qu'elle ne sait pas bien où elle est.

Vous choisissez les déclencheurs :

- un curseur de précision **« pire que »**
- **pause en position flottante**
- **pause sur Aucune position** (aucune position satellite, ou seulement un GPS simple précis au mètre). Jugée à partir de deux lectures : l'indicateur de positionnement de la tondeuse et l'état du récepteur RTK lui-même, que la protection demande toutes les quelques secondes — une lecture récente Fixe ou Flottante du récepteur compte comme une position, car l'indicateur seul affiche Point simple pendant 5 à 30 secondes après chaque départ de la station alors que le récepteur reste Fixe avec une précision centimétrique (v1.56.3)

*(v1.55)* **La pause sur Float fonctionne avec les vrais chiffres de qualité de fix de la tondeuse.** Les versions précédentes lisaient un fix Float comme « RTK fixed » (la tondeuse rapporte 0 = pas de signal, 1 = point simple, 2 = RTK Float, 3 = RTK Fixed), donc la règle Float ne pouvait jamais se déclencher et chaque écran affichait un fix Float en vert. Un fix Float s'affiche maintenant comme Float, en orange, partout. La garde rapporte aussi ce qu'elle a fait : une pause que la tondeuse ignore est journalisée comme `rtk_pause_unconfirmed`, et un Float ou Pas de fix dans le rayon de tolérance de la station comme `rtk_guard_blocked` avec la raison. Tant qu'une garde est armée, la tondeuse est surveillée toutes les 5 secondes.

Les seuils peuvent être définis **par zone ou par passage** — stricts le long d'une route, souples en plein champ —
avec un **rayon de tolérance autour de la station** où la vérification est ignorée (la position est normalement mauvaise
juste à la station, et sans cette tolérance la tondeuse ne pourrait jamais en partir). Voir
**[Cartes de chaleur RTK et de liaison](RTK-and-Link-Heat-Maps-fr)**.

Chaque pause et chaque reprise sont **consignées avec la position et la précision** du moment.

## 📡 Protection de liaison RTK

Une protection **distincte et indépendante** qui met la tonte en pause dès que la **liaison radio entre la
station de base RTK et la tondeuse est coupée**.

C'est le mode de défaillance où une tondeuse cesse de recevoir les corrections et **dérive hors des limites**,
et c'est un problème différent d'une mauvaise position satellite — d'où une protection différente.

- Elle **met en pause sur place**, attend, et **reprend automatiquement** une fois la liaison rétablie de façon stable.
- Elle ne **renvoie délibérément pas à la station**, car l'accostage a lui aussi besoin de la liaison.
- En option : *pause aussi quand la liaison est seulement faible*, et pas uniquement complètement coupée.
- **Par zone et par passage :** les zones mortes LoRa suivent le terrain, et dans beaucoup d'entre elles la tondeuse
  se repère très bien avec sa caméra — chaque zone ou passage peut donc être réglé sur **Pause normale**, **Seulement sur
  une coupure totale** (ignorer une liaison faible à cet endroit), ou **Ne jamais mettre en pause ici**. Le plus strict l'emporte là où ils
  se chevauchent, et un réglage par zone ne peut jamais être que plus souple que votre réglage global.
- **Ignorer près de la station :** une station dans un garage ou une grange est une zone morte permanente ; vous pouvez demander à la
  protection de laisser la tondeuse tranquille à une certaine distance de celle-ci, pour qu'elle cesse de rester coincée à
  l'endroit même d'où elle doit pouvoir sortir.

Les deux se règlent dans le 📡 **Chaleur de liaison ⚙️** de la carte — voir
**[Cartes de chaleur RTK et de liaison](RTK-and-Link-Heat-Maps-fr)**.

Utilisez-la avec la protection de précision, seule, ou aucune des deux — elles coopèrent, et ne se
disputent donc jamais le moment de la reprise. Chaque pause et chaque reprise sont consignées avec la position et
les valeurs de liaison.

## Batterie faible (#31) → retour à la station

Une erreur de batterie faible envoie la tondeuse **charger puis reprendre automatiquement**, au lieu de la laisser
en plan quelque part dans le jardin.

---

## 🏠 Le « retour à la station sur erreur » propre à la tondeuse

Votre tondeuse a son **propre** réglage qui la renvoie à la station dès qu'elle rencontre une erreur. C'est le même
réglage que dans l'application Lymow officielle, et le Toolkit l'affiche et le règle désormais (**Réglages → Sécurité**)
pour que les deux ne puissent jamais se contredire.

**Il prend le pas sur la reprise automatique, et il gagne toujours.** La tondeuse agit en quelques secondes après une erreur, alors que
la reprise automatique attend délibérément (15 secondes par défaut) avant d'effacer et de reprendre. Avec ce réglage
activé, le résultat habituel est donc une tondeuse retrouvée **en charge sur la station avec une tonte inachevée** plutôt
qu'une tondeuse qui est repartie d'elle-même.

- Laissez-le **activé** si vous préférez qu'une tondeuse en difficulté se gare en sécurité à la station.
- **Désactivez-le** si vous voulez que la reprise automatique la relance là où elle s'est arrêtée.

Comme les deux ne peuvent pas fonctionner ensemble, **activer Activer la pause automatique de sécurité désactive ce réglage sur la
tondeuse** — l'envoie réellement, et affiche l'interrupteur verrouillé sur désactivé avec la raison. Avant la v1.45.0, le
Toolkit disait l'avoir fait mais n'envoyait jamais rien, si bien que la tondeuse continuait à rentrer d'elle-même pendant que
l'écran affichait le contraire.

Dans les deux cas, le Toolkit consigne la passation dans le journal des événements.

**Qu'elle renvoie ensuite la tondeuse tondre est votre décision, pas celle du Toolkit.** Depuis la v1.46.2, une
tonte inachevée n'est reprise après la charge que si **Activer la recharge et la reprise automatiques** est activé
(**Réglages → Recharge automatique**, enregistré sur la tondeuse) — et elle repart au niveau « Reprendre après une charge à »
que **vous** avez choisi. Avec ce réglage désactivé, la tonte reste garée jusqu'à ce que vous la repreniez vous-même.

**L'accostage est une instruction.** Si vous renvoyez la tondeuse à la station avec le bouton Station, elle y reste même
avec la recharge et la reprise automatiques activées. Seul **Reprendre**, ou le lancement d'une nouvelle tonte, la fait
repartir. Avant la v1.46.2, le Toolkit pouvait la faire ressortir de lui-même une fois chargée — y compris
quand vous l'aviez délibérément renvoyée à la station, pour la mettre à l'abri de la pluie.

## 📡 Signal RTK faible (#15)

Un signal RTK faible est une **condition, pas un événement ponctuel**. Effacer l'erreur pendant que le signal est encore
faible ne fait que la relever, si bien que depuis la v1.46.2 la récupération **attend que la position revienne et reste
revenue** avant d'effacer. Les tentatives retenues pendant cette attente **ne sont pas décomptées de votre limite de tentatives**, pour qu'une
tondeuse qui perd sa position sous un arbre pendant quelques minutes ne soit pas abandonnée après trois essais.

Son interrupteur et son nombre de tentatives se trouvent avec les autres commandes RTK, dans **Chaleur de précision** sur la carte — pas
dans la liste Avertissements et erreurs.

## Ce qui est consigné

Chaque pause de sécurité, reprise automatique et nouvelle tentative va dans le **Journal des événements** de
**[Données avancées](Advanced-Data-Tab-fr)**, avec l'horodatage, la position et les mesures qui
l'ont déclenchée. Les actions de sécurité sont **toujours** consignées, même si vous avez désactivé le flux général
d'erreurs/avertissements.

**Le journal est conservé sur le disque.** Il survit aux redémarrages, aux mises à jour et à la fermeture du navigateur — ainsi « qu'a fait
le Toolkit à 3 h du matin ? » est une question à laquelle vous pouvez réellement répondre le lendemain matin.

**📋 Copier** sur ce journal, c'est ce qu'il faut joindre à un rapport de bug.

## Configuration de départ suggérée

| Protection | Suggestion |
|---|---|
| Effacer les défauts et reprendre automatiquement | **Activé**, **Tentatives** autour de 5 ; excluez tout défaut que vous préférez examiner vous-même d'abord |
| Résistance des lames | **Activé** |
| Protection de précision RTK | **Activé**, souple globalement, strict sur les zones proches des routes ou des dénivelés |
| Protection de liaison RTK | **Activé** si votre tondeuse est déjà passée hors ligne en pleine tonte — puis exemptez les zones mortes précises que vous avez confirmées sur la carte de chaleur de liaison |
| Batterie faible → station | **Activé** |
| Relever le plateau pour se dégager | **Activé** si vous tondez de l'herbe haute ou un terrain irrégulier — 2 tentatives, retour à 90 s |

Commencez prudemment, puis consultez le **Journal des événements** au bout d'une semaine. Si une protection met en pause
constamment, ce n'est pas la protection le problème — elle vous dit quelque chose de réel sur cet endroit.

---

## ⚠️ Aidez à améliorer tout cela

La récupération des erreurs a besoin de **retours du terrain** — il existe plus de codes d'erreur que n'importe quelle
pelouse n'en produira jamais. Si votre tondeuse renvoie un code et que le Toolkit le gère bien, ou
le gère mal, dites-le :

- **Quel code** c'était (le journal des événements le nomme)
- **Ce qui s'est passé** — a-t-elle récupéré, bouclé, ou abandonné ?
- **Ce à quoi vous vous attendiez**

Publiez-le dans le [groupe Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/) ou ouvrez un
[ticket](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose). C'est
vraiment ainsi que la logique de récupération s'améliore.
