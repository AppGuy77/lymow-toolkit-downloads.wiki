🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · **🇫🇷 Français** · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt) · [🇨🇳 简体中文](Safety-Guards-and-Auto-Recovery-zh) · [🇵🇱 Polski](Safety-Guards-and-Auto-Recovery-pl) · [🇭🇷 Hrvatski](Safety-Guards-and-Auto-Recovery-hr) · [🇸🇮 Slovenščina](Safety-Guards-and-Auto-Recovery-sl) · [🇳🇴 Norsk bokmål](Safety-Guards-and-Auto-Recovery-nb) · [🇲🇾 Bahasa Melayu](Safety-Guards-and-Auto-Recovery-ms) · [🇮🇳 தமிழ்](Safety-Guards-and-Auto-Recovery-ta)

# Protections de sécurité et récupération automatique

🧰 **Toolkit uniquement.** Cette fonction tourne en arrière-plan, surveille à la fois l'**état** de la tondeuse et ses
**codes d'erreur et d'avertissement**, et intervient automatiquement — en mettant la tonte en pause quand les conditions
se dégradent, et en effaçant les erreurs puis en reprenant quand il s'agit des fausses alertes du quotidien.

Tout se configure dans **[Réglages](Settings-Tab-fr)**. Chaque option a un survol **?** qui l'explique
en français courant, et chaque partie peut être activée ou désactivée indépendamment. Avec plus d'une tondeuse,
**Mêmes réglages pour toutes les tondeuses**, en haut de « Avertissements et erreurs » *(v2.8.1)*, donne à toutes les tondeuses un seul jeu
de ces réglages ; désactivé, vous choisissez dans une liste les tondeuses que vous modifiez, et chaque enregistrement les nomme.

> ### ⚠️ À lire avant de vous fier à quoi que ce soit ici
> - **Cela ne fonctionne que pendant que le Toolkit est en marche.** C'est pour cela que le service d'arrière-plan
>   permanent compte. Toolkit arrêté = pas de protections.
> - **Ce n'est pas un substitut à la surveillance.** Rien ici ne rend la tondeuse sûre à laisser
>   près de personnes, d'animaux ou de mains. Voir **[Sécurité et avertissement](Safety-and-Disclaimer-fr)**.
> - **Le firmware de la tondeuse garde toujours le dernier mot.** Il refusera de bouger tant qu'un vrai
>   danger — comme un soulèvement ou une inclinaison — persiste, quoi que demande le Toolkit. C'est
>   exactement ce qu'il faut.

---

## Chaque erreur a son propre réglage de redémarrage

*(v1.46)* Sous **Réglages → Avertissements et erreurs**, les erreurs et avertissements que la tondeuse peut signaler sont
regroupés selon la partie de la machine dont ils proviennent — **Lames et coupe, Transmission et roues, Blocage, patinage et
obstacles, Accostage, charge et batterie, Navigation et trajet, RTK et positionnement, Capteurs et caméra, Arrêts internes et
inconnus**, **Autres défauts** (tous les autres codes que la tondeuse peut signaler), ainsi qu'un groupe verrouillé **Critique pour la sécurité (aucun redémarrage)**.
Ouvrez une catégorie pour voir ce que signifie chaque erreur et choisir deux choses : si le Toolkit redémarre la
tonte pour celle-ci, et **combien de fois**.

Ainsi, un choc de pare-chocs peut réessayer une douzaine de fois alors qu'une caméra morte ne réessaie jamais. Avant
la v1.46, un seul interrupteur et une seule case « tentatives de redémarrage max. » couvraient toutes les erreurs à la fois.

**Une erreur DÉSACTIVÉE n'est pas ignorée.** La tondeuse s'arrête quand même, vous êtes quand même alerté, et elle
va quand même dans le journal des événements. Le Toolkit ne la redémarre simplement pas à votre place — ce qui est exactement
le comportement de la tondeuse sans le Toolkit installé.

### Activées par défaut

La plupart des erreurs redémarrent par défaut — **désactivez** celles que vous préférez examiner
vous-même. Celles-ci sont **désactivées** au départ : **Arrêtée, aucun code d'erreur signalé**, **Un code que le Toolkit ne
reconnaît pas** *(v2.8.0)*, **Surintensité des lames (E#78)**, **Échecs répétés de l'initialisation (E#85)**, **Lames bloquées
dans l'herbe épaisse (E#89)**, **Surchauffe des lames (E#90)**, ainsi que les codes que le Toolkit a nommés pour la première fois dans la v2.8.6 — erreurs de batterie, de mise à jour, de WiFi,
de Bluetooth, de carte, de passage et de capteur sous **Autres défauts** — qui continuent de se comporter comme un code non reconnu
(elles ne sont donc redémarrées que si vous aviez activé **Un code que le Toolkit ne reconnaît pas**). Chaque ligne
indique si elle est activée.

**Un code que le Toolkit ne reconnaît pas** couvre tout code d'erreur pour lequel il n'a pas de nom. Personne ne peut dire si
redémarrer sur un tel code est sûr — deux d'entre eux se sont révélés signifier « hors de la carte » et ont envoyé une tondeuse contre une
porte de garage encore et encore — il n'y est donc pas touché, sauf si vous activez la ligne.

### Les erreurs qui ont toujours besoin de vous

**Soulèvement, relevage bloqué, chute dangereuse, inclinaison excessive, sortie des limites, sortie de la carte (#86, #87) et perte de
la position de la tondeuse par le planificateur de trajet (#88)** *(les trois dernières depuis la v2.8.0)*. Tant que l'une d'elles est active,
le Toolkit n'envoie **absolument rien** à la tondeuse — il n'effacera pas l'erreur et ne la redémarrera pas.
Le firmware s'est arrêté pour une raison, et une tondeuse soulevée qui redémarre, ce sont des lames qui tournent là où se
trouvent des mains. Elles ne figurent pas dans les catégories, car il n'y a rien à configurer.

### Comment fonctionne un redémarrage

Le Toolkit **efface l'erreur**, attend votre compte à rebours **Attente avant redémarrage**, envoie **Reprendre**, et
recommence jusqu'au nombre propre à cette erreur avant d'abandonner et de vous alerter. Les alertes nomment l'erreur réelle —
par ex. *« Signal caméra perdu (#32) »*.

Un redémarrage ne peut pas faire disparaître de force une vraie erreur. Si la cause est toujours là, la tondeuse s'arrête simplement à nouveau,
et c'est précisément à cela que sert le nombre de tentatives.

**Un incident, un seul compte** *(v2.8.0)*. La même erreur qui revient dans les 10 minutes suivant son dernier redémarrage
poursuit le compte de ce redémarrage au lieu d'en commencer un nouveau, et le compte ne repart de zéro qu'après 30
secondes de tonte réelle. Auparavant, toute reprise qui roulait 3 secondes le remettait à zéro, si bien qu'une tondeuse pouvait être renvoyée
dans le même obstacle encore et encore.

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
| Effacement auto du pare-chocs coincé (E44) + Tentatives d'effacement E44 max. | La ligne **Pare-chocs coincé (E#44)** sous Obstacles et pare-chocs |
| Tentatives de redémarrage max. (un seul plafond pour tout) | Le nombre propre à chaque erreur |
| Sur batterie faible (#31), retour à la station | La ligne **Batterie faible (E#31)** — elle rentre charger, elle n'a donc pas de nombre de tentatives |

**Surchauffe moteur (E#2)** et **Surchauffe des lames (W#11)** vous attendaient depuis la v1.46 ; depuis la v1.55.0, elles
redémarrent par défaut comme les autres erreurs nommées — désactivez leurs lignes si vous préférez les vérifier vous-même.

### Récupération des erreurs RTK

Les **erreurs** RTK et de positionnement propres au firmware sont désormais des lignes ordinaires dans la liste des défauts, sous **RTK et positionnement**, redémarrées sauf si vous les excluez — il n'y a plus de commutateur séparé sur l'onglet Carte *(v1.55.0)*. Ce qu'elles ont de particulier ne change pas : un mauvais fix est une **condition, pas un événement**, donc en effacer un pendant que le fix est encore mauvais ne fait que le relancer. Le Toolkit attend donc que le fix revienne et **reste** avant chaque tentative, et une tentative retenue ne coûte rien. C'est différent des gardes de précision et de lien ci-dessous — ceux-ci surveillent la qualité mesurée et attendent qu'elle **se rétablisse**, sans compter.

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

## Pare-chocs coincé (E#44)

La **fausse alerte** la plus courante sur ces machines. Sa ligne est **Pare-chocs coincé (E#44)** sous **Blocage,
patinage et obstacles → Obstacles et pare-chocs**, activée par défaut : le toolkit **l'efface et reprend**, jusqu'au
nombre de tentatives de cette ligne (1–100 ; vide = les **Tentatives** globales).

Depuis la v1.45.0, il attend d'abord la durée **Attente avant redémarrage (secondes)**, comme pour toute autre erreur. Auparavant, il
effaçait instantanément quelle que soit la valeur réglée, ce qui donnait l'impression que le réglage ne fonctionnait pas.

## Blocage / résistance (« Dégagement »)

« Bloquée – se dégage » est la **manœuvre propre** de la tondeuse : elle a heurté quelque chose, recule, tourne et réessaie — généralement libre en quelques secondes. **Arrêter la tondeuse quand elle rencontre une résistance** lui laisse d'abord **30 secondes** pour se dégager seule, comme le fait l'application officielle, et ne la met en pause que si elle est encore bloquée ensuite. Toutes les versions antérieures à v2.2.3 la mettaient en pause dès que cet état apparaissait. Un code de blocage de lame (une lame coincée) est toujours traité immédiatement. Le redémarrage ensuite dépend de la ligne « Tondeuse bloquée – tente de se dégager » sous Blocage, patinage & obstacles.

Le journal des événements enregistre le moment où cela commence : **La tondeuse a rencontré une résistance — on la laisse se dégager**. Si vous voyez cela plusieurs fois par jour au même endroit, cet endroit a un obstacle ou un rebord que la tondeuse accroche sans cesse.

## 🛰 Protection de précision RTK — Pause sur perte RTK

Met la tonte en pause quand **le RTK est perdu** — aucune position, ou seulement un GPS simple — et la reprend quand il revient, pour que la tondeuse ne coupe pas
pendant qu'elle ne sait pas bien où elle est.

*(v2.14.9)* Son interrupteur, **Pause sur perte RTK** (Carte → Précision RTK), est le **même interrupteur que Pause sur perte RTK dans
l'application Lymow officielle**, stocké sur la tondeuse : activez-le ou désactivez-le dans l'un et l'autre l'affiche. Activé, la tondeuse
s'arrête aussi d'elle-même si le RTK reste perdu (elle roule d'abord sur sa caméra pendant jusqu'à 30 minutes), et le Toolkit met la tonte en pause
dès que le RTK est perdu, puis la reprend quand le RTK est de nouveau bon. La ligne sous l'interrupteur indique ce que la tondeuse signale.

La protection fonctionne seule : rien dans les Réglages n’a besoin d’être activé. Vous pouvez ajouter des déclencheurs *(v2.14.11)* :

- **Pause aussi si la précision est mauvaise** — désactivé par défaut — avec sa limite **Pause si la précision est pire que** : met en pause tant que
  la tondeuse a encore le RTK mais que son estimation de précision est pire que la limite (une tondeuse en RTK fixe peut indiquer
  ±0,40 m sous les arbres). L'option est restée activée pour vous si vous aviez modifié la limite avant la v2.14.11. Une limite enregistrée sur une zone ou un
  passage s'y applique dans tous les cas.
- **Pause aussi en position flottante** (la lecture Float de la tondeuse, environ 40 cm)
- **Pause aussi sans position** (aucune position satellite, ou seulement un GPS simple précis au mètre). Jugée à partir de deux lectures : l'indicateur de positionnement de la tondeuse et l'état du récepteur RTK lui-même, que la protection demande toutes les quelques secondes — une lecture récente Fixe ou Flottante du récepteur compte comme une position, car l'indicateur seul affiche GPS seul pendant 5 à 30 secondes après chaque départ de la station alors que le récepteur reste Fixe avec une précision centimétrique (v2.2.2)

Les deux règles supplémentaires sont grisées tant que la protection elle-même n’est pas activée — une option n’est
jamais activable sans l’interrupteur dont elle a besoin, et un appui sur une option grisée nomme cet interrupteur. La
fenêtre montre en direct ce que la protection voit et ferait, chaque pause est confirmée par l’état En pause de la
tondeuse elle-même, et une pause que la protection a retenue (dans le rayon d’exclusion de la station, pendant
l’accostage) ou n’a pas pu confirmer est écrite dans le journal des événements.

Les seuils peuvent être définis **par zone ou par passage** — stricts le long d'une route, souples en plein champ. Voir
**[Cartes de chaleur RTK et de liaison](RTK-and-Link-Heat-Maps-fr)**.

**Stations dans un abri ou un garage** *(v2.14.11)* : la position est normalement mauvaise juste à la station, la protection ne met donc jamais en pause sur
le **passage d'accostage** de la carte, ni pendant la sortie de la station jusqu'à la première bonne position de la tonte — aucun réglage
nécessaire. **Ignorer près de la station** ajoute une distance de votre choix (jusqu'à 15 m). Une limite que vous avez enregistrée sur le passage d'accostage
s'y applique toujours.

Chaque pause et chaque reprise sont **consignées avec la position et la précision** du moment.

**Vous avez toujours le dernier mot** *(v2.8.1)* : quand vous appuyez sur **Annuler**, **Pause** ou **Station** alors que la protection RTK ou de liaison
maintient sa propre pause, la protection lâche prise — elle ne relancera pas la tondeuse plus tard quand le signal reviendra. Le
journal des événements l'indique (« Reprise automatique par la protection annulée »).

**Votre reprise l'emporte aussi** *(v2.14.11)* : relancez la tondeuse — depuis l'application officielle, un autre Toolkit ou celui-ci — pendant que
la protection RTK ou de liaison la retient ou la mettrait en pause, et cette protection **se met en retrait** au lieu de la remettre en pause. Elle surveille
de nouveau dès que son signal est bon depuis quelques secondes, ou que la tondeuse est revenue sur sa station. Le journal des événements indique
« Protection en retrait » et « Protection de nouveau active ».

**Ce que vous voyez à l'écran** *(v2.14.11)* : une pause envoyée par la protection et acceptée par la tondeuse n'est jamais affichée comme
« Une commande n'a pas pu être envoyée », même quand le cloud tarde à la confirmer (par exemple avec l'application officielle ouverte sur le même compte)
— l'état En pause de la tondeuse elle-même fait foi. Une alerte qui se répète s'affiche une seule fois, avec un compteur (×3). Chaque modification des
réglages d'une protection figure dans le journal des événements avec son ancienne et sa nouvelle valeur.

## 📡 Protection de liaison RTK

Une protection **distincte et indépendante** qui met la tonte en pause dès que la **liaison radio entre la
station de base RTK et la tondeuse est coupée**.

C'est le mode de défaillance où une tondeuse cesse de recevoir les corrections et **dérive hors des limites**,
et c'est un problème différent d'une mauvaise position satellite — d'où une protection différente.

- Elle **met en pause sur place**, attend, et **reprend automatiquement** une fois la liaison rétablie de façon stable.
- Elle ne **renvoie délibérément pas à la station**, car l'accostage a lui aussi besoin de la liaison.
- En option : *pause aussi quand la liaison est seulement faible*, et pas uniquement complètement coupée.
- **Par zone et par passage :** les zones mortes LoRa suivent le terrain, et dans beaucoup d'entre elles la tondeuse
  se repère très bien avec sa caméra — chaque zone ou passage peut donc garder votre réglage global (aucun remplacement, par défaut) ou
  être réglé sur **Seulement sur coupure totale (ignorer faible)** ou **Ne jamais mettre en pause ici**. Le plus strict l'emporte là où ils
  se chevauchent, et un réglage par zone ne peut jamais être que plus souple que votre réglage global.
- **Ignorer près de la station :** une station dans un garage ou une grange est une zone morte permanente ; vous pouvez demander à la
  protection de laisser la tondeuse tranquille à une certaine distance de celle-ci (jusqu'à 15 m), pour qu'elle cesse de rester coincée à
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
réglage que dans l'application Lymow officielle, et le Toolkit l'affiche et le règle désormais (**Réglages → Avertissements et erreurs**)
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
tonte inachevée n'est reprise après la charge que si **Recharger et reprendre** est activé
(**Réglages → Recharger et reprendre**, enregistré sur la tondeuse) — elle repart au niveau « Reprendre après une charge à »
que **vous** avez choisi et, avec **Ne pas déranger** activé, uniquement entre l'Heure de début et l'Heure de fin de la tondeuse, comme la tondeuse elle-même.
Avec ce réglage désactivé, la tonte reste garée jusqu'à ce que vous la repreniez vous-même.

**L'accostage est une instruction.** Si vous renvoyez la tondeuse à la station avec le bouton Station, elle y reste même
avec « Recharger et reprendre » activé — depuis la v2.7.4 également après un redémarrage ou une mise à jour du Toolkit, et un code de défaut
sur la station n'est jamais « effacé puis repris » pour l'en faire sortir. Seul **Reprendre**, ou le lancement d'une nouvelle tonte, la fait
repartir. Quand un autre Toolkit ou une autre application continue d'utiliser le même compte Lymow, le Toolkit ne relance rien de
lui-même tant que cela dure (un bandeau l'indique). Avant la v1.46.2, le Toolkit pouvait la faire ressortir de lui-même une fois chargée — y compris
quand vous l'aviez délibérément renvoyée à la station, pour la mettre à l'abri de la pluie.

## 📡 Signal RTK faible (E#15)

Un signal RTK faible est une **condition, pas un événement ponctuel**. Effacer l'erreur pendant que le signal est encore
faible ne fait que la relever, si bien que depuis la v1.46.2 la récupération **attend que la position revienne et reste
revenue** avant d'effacer. Les tentatives retenues pendant cette attente **ne sont pas décomptées de votre limite de tentatives**, pour qu'une
tondeuse qui perd sa position sous un arbre pendant quelques minutes ne soit pas abandonnée après trois essais.

Depuis la v1.55.0, son interrupteur et son nombre de tentatives sont une ligne ordinaire, **Signal RTK faible (E#15)**, sous **RTK et
positionnement** dans **Réglages → Avertissements et erreurs**.

## 🚫 Annuler les tontes non lancées par le Toolkit *(v2.8.1)*

Désactivé par défaut, dans « Avertissements et erreurs ». Quand il est activé, une **nouvelle** tonte lancée à la main depuis l'application officielle, avec
le bouton de la tondeuse elle-même, ou par un autre Toolkit sur le compte est interrompue en quelques secondes, et **Après l'annulation**
décide de ce que fait la tondeuse : **La renvoyer à la station** (la tâche est abandonnée, « Recharger et reprendre » ne peut donc pas la faire
ressortir) ou **La laisser là où elle s'est arrêtée**. Le Toolkit apprend le démarrage par le propre message « Tonte démarrée » de Lymow,
même lorsqu'il est déconnecté pour économiser le trafic cloud.

Elle n'est **jamais** annulée quand :
- ce Toolkit l'a lancée (boutons, ses propres programmations, mode flotte, multi-cartes, Home Assistant via ce Toolkit) ;
- la tondeuse continue après une charge (Recharger et reprendre) ou après une pause ;
- une **programmation créée dans l'application officielle** l'a lancée — le Toolkit lit ces programmations sur la tondeuse et écoute aussi
  le message « Tonte programmée démarrée » de Lymow, relit la liste des programmations avant d'annuler quoi que ce soit,
  et n'annule rien du tout s'il ne peut pas la lire.

Le journal des événements indique ce qui s'est passé (« 🚫 Tonte annulée — non lancée par le Toolkit », puis si la tondeuse
l'a confirmé), et la liste des notifications a sa propre ligne **Tonte annulée**. Laissez-le désactivé si vous lancez des tontes à la main
depuis l'application officielle ou si vous partagez le compte avec un second Toolkit ou le module complémentaire Home Assistant.

**La récupération automatique ne relance jamais une tondeuse sur sa station** *(v2.8.1)* : une erreur que la tondeuse signale alors qu'elle est
à la station reste à traiter par vous, même avec la batterie pleine. *(v2.8.6)* **Charge non détectée (#51)** compte comme étant à la
station — le journal des événements indique de vérifier les contacts de charge — et après une erreur sur le chemin du retour, la
tondeuse reprend son retour, sans jamais repartir tondre ; après une erreur en pleine tonte, la tonte reprend toujours.

## Ce qui est consigné

Chaque pause de sécurité, reprise automatique et nouvelle tentative va dans le **Journal des événements** de
**[Données avancées](Advanced-Data-Tab-fr)**, avec sa date et son heure, la position et les mesures qui
l'ont déclenchée — et chaque démarrage, pause et reprise indique qui l'a provoqué. **Enregistrer les événements** désactivé ne masque que les
codes d'erreur et d'avertissement de la tondeuse ; tout le reste est **toujours** consigné.

**Le journal est conservé sur le disque.** Il survit aux redémarrages, aux mises à jour et à la fermeture du navigateur — ainsi « qu'a fait
le Toolkit à 3 h du matin ? » est une question à laquelle vous pouvez réellement répondre le lendemain matin.

**⬇️ Télécharger (.txt)** sur ce journal, c'est ce qu'il faut joindre à un rapport de bug.

## Configuration de départ suggérée

| Protection | Suggestion |
|---|---|
| Ligne **Pare-chocs coincé (E#44)** | **Activé** (par défaut) — c'est presque toujours une fausse alerte |
| Redémarrages de défaut | Tout redémarre par défaut maintenant — désactivez les défauts que vous préférez examiner vous-même, et gardez les **Tentatives** globales modestes (une poignée, pas des dizaines) |
| Résistance des lames (**Arrêter la tondeuse quand une erreur survient en pleine tonte** / **…quand elle rencontre une résistance**) | **Activé** |
| Protection de précision RTK | **Activé**, souple globalement, strict sur les zones proches des routes ou des dénivelés |
| Protection de liaison RTK | **Activé** si votre tondeuse est déjà passée hors ligne en pleine tonte — puis exemptez les zones mortes précises que vous avez confirmées sur la carte de chaleur de liaison |
| Ligne **Batterie faible (E#31)** — retour à la station | **Activé** |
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
