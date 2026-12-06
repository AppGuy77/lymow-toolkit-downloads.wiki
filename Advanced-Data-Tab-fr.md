🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · **🇫🇷 Français** · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt) · [🇨🇳 简体中文](Advanced-Data-Tab-zh) · [🇵🇱 Polski](Advanced-Data-Tab-pl) · [🇭🇷 Hrvatski](Advanced-Data-Tab-hr) · [🇸🇮 Slovenščina](Advanced-Data-Tab-sl) · [🇳🇴 Norsk bokmål](Advanced-Data-Tab-nb) · [🇲🇾 Bahasa Melayu](Advanced-Data-Tab-ms) · [🇮🇳 தமிழ்](Advanced-Data-Tab-ta)

# 📜 Onglet Données avancées

Tout ce qui est avancé au même endroit, en sections repliables. Rien ici n'est nécessaire à la tonte
au quotidien — mais c'est là que vous regardez quand quelque chose a mal tourné, et c'est ce qui fait
un bon rapport de bug.

## Historique des tontes et totaux cumulés 🧰

Vos tontes terminées et les totaux cumulés : surface tondue, temps passé, tontes terminées.

**Téléchargez-le.** La section Historique des tontes propose une **Période d'export** — Aujourd'hui, Cette semaine, 30 derniers jours, Tout, ou une plage personnalisée de/à — avec **📋 Copy · ⬇ CSV · ⬇ TXT**. Le fichier est organisé en trois parties : vos **totaux cumulés**, **chaque tonte** de la période (date, zones, surface, %, durée et batterie utilisée) et un **détail par zone**. Les réglages par zone sont vos réglages de carte **actuels**, car la tondeuse mémorise quelles zones chaque tonte a coupées ainsi que sa surface/durée/%, mais pas les réglages qu'elle utilisait à ce moment-là. Un gros export **Tout** lit tout l'historique du cloud, cela peut donc prendre un instant — les boutons affichent un indicateur de chargement et restent désactivés jusqu'à ce que le fichier soit prêt, un seul appui suffit donc.

## Diagnostics en direct 🧰

- **État des moteurs et des lames** — les problèmes de traction et de lames signalés par la tondeuse, en langage clair :
  surchauffe, bourrage/résistance, surintensité, blocage, soulèvement/inclinaison. La température du moteur et le courant consommé
  sont ici aussi ; un courant élevé signifie que le moteur force contre quelque chose.
- **Ordinateur du Toolkit** — espace libre sur le disque où se trouvent les données du Toolkit, en direct. Passe
  au rouge sous 2 Go : sous Home Assistant, c'est le seuil en dessous duquel les mises à jour de modules ne sont
  plus proposées et la base de données peut tomber en panne. Ce panneau s'ouvre même quand la page Stockage de
  Home Assistant ne s'ouvre plus.
  Il indique aussi quand le disque est en **lecture seule** (Linux le fait après une erreur disque — le disque est
  peut-être défaillant) : plus rien ne peut être enregistré, et les commandes envoyées à la tondeuse partent quand même mais signalent qu'aucune sauvegarde n'a été conservée.
- **RTK / GPS** — qualité de la position (Aucune position / Flottante / RTK fixe) comme verdict du Toolkit à partir de l'indicateur de positionnement de la tondeuse et de la lecture récente du récepteur RTK lui-même (une note dit lequel a tranché quand ils divergent), précision horizontale en mètres, satellites suivis par bande, rapport signal/bruit et âge des données de correction de la base (plus bas = plus frais et meilleur).
- **Réseau / cellulaire** — sur quelle liaison se trouve la tondeuse, nom et signal du WiFi, signal LTE, état de la
  SIM.
- **Tout (tous les champs décodés)** — chaque valeur envoyée par la tondeuse, brute. Utile quand quelqu'un vous demande de vérifier
  quelque chose de précis.

Survolez le **?** à côté de n'importe quelle valeur pour une explication en langage clair de ce qu'elle signifie.

## 🔋 Batterie et charge *(v1.46, refait dans la v1.49)*

Une batterie fait trois choses différentes, et jusqu'à la v1.49 ce journal n'en voyait qu'une seule. Il savait
si la tondeuse était en charge, donc **tout le reste était enregistré comme du temps passé sur la station** — y compris
les tontes terminées. Un passage qui avait consommé 63 % de la batterie en deux heures apparaissait comme *« Sur la station, pas
en charge — 99 % → 36 % »*, et il faussait le chiffre de décharge à l'arrêt avec lui.

La tonte, la recharge et le temps passé sur la station sont désormais trois choses distinctes.

**Tonte** — une sortie hors de la station, du départ au retour, y compris le trajet de retour
et toute conduite à la télécommande. Elle indique ce que cette sortie a coûté : batterie consommée par heure, et **quelle surface de pelouse
cela a permis de tondre**, dans vos propres unités. C'est ce dernier chiffre qu'il faut suivre sur une saison — une surface tondue par pourcent
de batterie qui diminue, c'est ainsi que des lames émoussées, une pousse dense ou une batterie vieillissante se manifestent avant de vous
surprendre.

**Recharge** — un plein, du pourcentage auquel la tondeuse s'est mise à la station jusqu'à la charge complète, sur une seule ligne. Une
Lymow à la station ne charge pas jusqu'au plein pour s'arrêter ensuite : elle redescend de quelques pourcents, se recomplète, et
recommence, souvent des dizaines de fois par jour. Un vrai plein est réparti sur beaucoup de ces cycles, ils sont donc
réassemblés — pauses comprises, car ce temps fait partie de la durée qu'il a fallu. Un petit complément sur une
batterie déjà pleine n'est pas compté comme une recharge.

**Sur la station** — la lente décharge à l'arrêt, mesurée uniquement sur le temps réellement passé garée.

En dessous, l'historique complet des connexions et déconnexions est conservé exactement comme avant, car c'est ce qui
rend une erreur de charge lisible : toute erreur signalée par la tondeuse à ce moment-là est affichée sur sa ligne,
ce qui transforme *« encore l'erreur 51 »* en *« erreur 51 après quarante minutes de charge »*.

Il s'ouvre sur un résumé en langage clair de la dernière journée, par exemple :

> La tonte a consommé environ 27 % de batterie par heure sur 2 passages. La recharge a pris environ 1,2 heure pour
> remettre 63 %. Garée sur la station, elle perd environ 3 % par heure. Une erreur a été signalée deux fois pendant la charge :
> Charge non détectée.

Les lignes enregistrées **avant la v1.49** sont laissées telles quelles et ne comptent pour aucun des deux chiffres — elles ne peuvent pas
dire à laquelle des deux catégories elles appartenaient, et deviner remettrait de la tonte dans le chiffre de la station. Désactiver
puis réactiver **Enregistrer la charge** démarre un journal propre.

Une ligne par **changement** d'état de charge, jamais une par relevé, pour qu'une tondeuse garée pendant une semaine ne
remplisse pas le fichier. L'enregistrement est activé par défaut : il lit des données que la tondeuse envoie déjà, donc il n'ajoute aucune
consommation cloud. Un interrupteur permet d'arrêter les nouvelles lignes et un 🗑 d'effacer l'historique.

## ☁️ Trafic cloud 🧰 *(v2.8.1)*

Le volume d'échanges entre le Toolkit et cette tondeuse via le cloud Lymow :

- **Messages envoyés au cours de la dernière heure.**
- **Mode** — ce qu'il fait en ce moment, en une ligne :
  - **En veille** — déconnecté, rien n'est envoyé, comme l'application officielle quand elle est fermée ; le prochain message de Lymow le réveille.
  - **À l'arrêt** — rien à capturer, rien n'est envoyé ; en veille en moins d'une minute.
  - **En charge** — la batterie est lue toutes les 5 minutes pour votre notification *Charge complète*.
  - **En tonte** — un message toutes les 30 secondes (la tondeuse signale d'elle-même sa position et son état) ; avec une carte
    de chaleur activée, chaque mesure que fait le récepteur RTK de la tondeuse ; avec seulement une protection activée, une toutes les 15 secondes.
  - **Cette page est ouverte** — l'état toutes les 3 secondes, et la peinture de la surface tondue toutes les 3 secondes pendant la tonte.
  - **Ne répond pas** — la tondeuse ne répond pas (éteinte, sans signal) : un message par minute, en veille au bout de
    5 minutes, sauf si quelqu'un regarde.
- **Dernière réponse de la tondeuse** et **Connexion** — connecté ou en veille, et pourquoi la connexion est maintenue (« un
  programme du Toolkit doit bientôt démarrer », « une protection attend pour reprendre la tonte », …).

Quand la tondeuse est arrêtée sans rien à capturer, le Toolkit se déconnecte une minute plus tard et se reconnecte dès que
Lymow signale que la tondeuse a démarré, repris ou s'est arrêtée sur une erreur, quand vous ouvrez la page ou envoyez une commande,
avant une programmation du Toolkit et pour la caméra. **Rester connecté en permanence** (Réglages → Connectivité)
le maintient connecté, comme avant. En veille ne signifie pas « hors ligne » pour Home Assistant, qui conserve les dernières valeurs.

## Journal des événements 🧰

**Conserver (jours)** *(v2.9.2)* : le Journal des événements, l'Historique de télémétrie, Batterie et charge et le journal RTK ont chacun une
case **Conserver** à côté de leur interrupteur. Chacun conserve ses 1 à 365 derniers jours (30 si vous ne le modifiez pas) ; les entrées plus anciennes sont
supprimées toutes les heures.

Un historique daté de tout ce qui a compté. En Mode flotte, **Afficher** choisit **Tondeuse de cet onglet** ou **Toutes les tondeuses** — les
événements de toutes les tondeuses dans une seule liste par ordre chronologique, chaque ligne commençant par le nom de la tondeuse *(v2.15.0)* ; un journal téléchargé porte le nom de
la tondeuse dont il contient les événements.

- Chaque **changement de ce que fait la tondeuse** — démarrage, reprise, pause, retour à la station, à la station,
  en charge, charge complète, en attente, télécommande, mise à jour — et **qui l'a provoqué** : la partie du
  Toolkit qui a envoyé la commande (quel bouton, quelle règle ou quelle protection), ou **NON commandé par le Toolkit** lorsque
  l'application officielle, un autre Toolkit sur le même compte ou la tondeuse elle-même en est à l'origine. Un démarrage lancé par le
  propre planning de la tondeuse est désigné comme tel lorsque la tondeuse le signale. *(v2.8.0)*
- Les lignes de démarrage, de reprise et de fin **nomment les zones** — « 2 zones sur 5 », « les 5 zones » ou « zones pas encore
  signalées » suivi d'une ligne qui les nomme dès que la tondeuse le fait — et des marqueurs de couleur les rendent faciles à repérer :
  🟢 démarrée, 🟡 mise en pause, 🟣 reprise.
- Chaque **pause de sécurité, reprise automatique et nouvelle tentative** — avec l'emplacement et les relevés qui
  l'ont déclenchée.
- Chaque **erreur et avertissement signalés par la tondeuse, traduits en langage clair** — « Surintensité des
  lames », « Tondeuse bloquée », « Signal RTK faible », etc.
- **Événements de connexion** — coupures de liaison, reconnexions et conflits de compte (« Une autre application utilise la connexion de ce compte Lymow »).
- **Changements de base RTK**, avec les 4 derniers caractères de chaque numéro de série et qui a effectué le changement.
- *(v2.8.1)* **📤 Envoyé à la tondeuse** — chaque commande envoyée par le Toolkit, avec ce qui l'a envoyée, pour que « sans
  commande du Toolkit » puisse être vérifié d'après la liste. Chaque changement de ce que fait la tondeuse est désormais enregistré
  au moment où il se produit (pas seulement ceux qu'une vérification régulière a repérés), piloter la tondeuse depuis l'onglet
  Télécommande est attribué au Toolkit, une tonte lancée par le propre planning de la tondeuse est désignée comme telle à chaque fois,
  et un démarrage que la tondeuse annonce un instant plus tard reçoit une ligne complémentaire.
- *(v2.8.1)* Les lignes **Messages propres à Lymow** (📲 « La tonte a commencé… »), **Réglages « Avertissements et erreurs » enregistrés** et **Annuler
  les tontes non lancées par le Toolkit : activé/désactivé**, ainsi que les lignes **😴 Déconnecté du cloud jusqu'à ce que ce soit nécessaire / ⏰ Reconnecté au cloud** avec la raison.

Chaque ligne porte sa **date** en plus de son heure.

**Il est conservé sur le disque**, il survit donc à un redémarrage, à une mise à jour ou simplement à la fermeture du navigateur — le
journal que vous lisez le matin contient encore la nuit dernière.

**Enregistrer les événements** active ou désactive les codes d'erreur et d'avertissement de la tondeuse ; **tout le reste est toujours
journalisé** — démarrages, arrêts, retours à la station, les propres commandes du Toolkit et les actions de sécurité. La v2.8.0 l'a activé
une fois pour tout le monde.
Les codes transitoires qui clignotent au démarrage (comme « Délai d'init. du positionnement dépassé ») sont journalisés
avec parcimonie pour ne pas inonder la liste.

**📋 Copier** récupère ce qui est à l'écran ; **⬇️ Télécharger (.txt)** sauvegarde l'intégralité du journal consigné dans un fichier texte —
c'est de loin la chose la plus utile à joindre à un [rapport de bug](Reporting-Bugs-and-Security-fr).

## Journaux RTK 🧰

Pour traquer les problèmes de radio LoRa ou de navigation GPS.

- Un affichage en direct des **bits par seconde** et de la **précision** dans l'en-tête.
- Un **enregistreur** optionnel qui journalise ensemble les données GPS et LoRa, **une ligne par battement**. Il
  continue d'enregistrer **sans aucun navigateur ouvert**.
- Depuis la **v1.48.2**, pendant que l'enregistrement est actif, le Toolkit interroge la tondeuse **environ toutes les 2 secondes**
  au lieu des 30 habituelles quand personne ne regarde — aussi vite que la tondeuse veut bien répondre. C'est important :
  avant, le journal montrait à quelle fréquence *le Toolkit* interrogeait plutôt qu'à quelle fréquence *votre tondeuse*
  rapportait, si bien qu'une tondeuse qui rapportait vite ressemblait exactement à une qui rapportait lentement. **Il consomme
  nettement plus de données tant qu'il est activé — désactivez-le une fois la capture terminée.**
- Triez-le, filtrez par GNSS ou LoRa, **📋 copiez**-le, ou **exportez en CSV ou TXT** — le téléchargement correspond
  à l'onglet sur lequel vous êtes.
- Chaque ligne commence par **Tondeuse** — la machine qui l'a produite, pour que les journaux de plusieurs machines restent
  identifiables — suivi de **État** : ce que cette tondeuse faisait à cet instant (En tonte, En pause,
  Retour à la station, En charge, Télécommande, etc.). L'état est le contexte dont le reste de la ligne a besoin. Une
  position faible pendant que la tondeuse est sur la station sous l'avant-toit est normale ; les mêmes chiffres pendant
  **En tonte** sont l'erreur que vous cherchez. Les deux colonnes figurent aussi dans les téléchargements CSV et TXT, avec
  l'état écrit en toutes lettres.
- Puis l'heure de l'échantillon et les lectures : la qualité de la position comme indicateur propre de la tondeuse (**Qual. pos.**) et comme verdict du Toolkit (**Position** — l'indicateur relevé par une lecture récente du récepteur RTK, la valeur que la protection de précision juge) côte à côte, précision, âge des corrections, débit LoRa par canal, état de la base et taux d'erreur, **total de satellites et nombre par bande (L1/L2/L5)**, **rapport signal/bruit par bande**, **interférences radio (CW)** et **gain du récepteur (PAG)** par canal, et position.
- Les journaux enregistrés **avant la v1.41.1** affichent aussi les deux colonnes — l'état a toujours été
  enregistré, il n'était simplement pas affiché. Rien n'a besoin d'être réenregistré.

> Vous ne savez pas ce que signifie une colonne ? Le **📖 glossaire** (à côté de la version dans l'en-tête) définit chacune
> d'entre elles, développe chaque abréviation et explique les 113 codes d'erreur et d'avertissement de la tondeuse.

Si votre tondeuse perd sa liaison RTK par intermittence et part à la dérive, activez l'enregistreur et laissez-le tourner —
puis exportez la plage autour de l'incident. Voyez aussi le **journal des coupures** automatique dans
**[Cartes de chaleur RTK et de liaison](RTK-and-Link-Heat-Maps-fr)**, qui capture les coupures tout seul sans que
vous ayez à surveiller.

## Historique de télémétrie et analyseurs de champs 🧰

Un historique glissant des données de la tondeuse, plus des outils de recherche qui analysent les données en direct à la recherche de champs nouveaux ou
inconnus — c'est ainsi que le Toolkit continue de s'étoffer au fil des évolutions du firmware de la tondeuse.
**📋 Copier** récupère la sortie complète de l'analyse.

Ce sont des outils d'observation en lecture seule. Ils sont sans danger et ne modifient rien sur
la tondeuse.

## Que joindre à un rapport de bug

1. Votre **version** (affichée dans l'en-tête).
2. Le **Journal des événements** — **⬇️ Télécharger (.txt)** — couvrant le moment où cela a mal tourné.
3. Ce que vous attendiez et ce qui s'est passé, et l'heure à laquelle c'est arrivé.
4. Si c'est lié au RTK ou à la liaison : un **export du journal RTK**.

> ⚠️ **Avant de coller quoi que ce soit en public :** ces exports peuvent contenir vos **coordonnées GPS**,
> c'est-à-dire l'emplacement de votre propriété. Ne collez pas de données brutes de carte ou de position dans un
> ticket public. Voir **[Signaler des bugs et des problèmes de sécurité](Reporting-Bugs-and-Security-fr)**.
