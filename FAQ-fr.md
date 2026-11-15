🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · **🇫🇷 Français** · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt) · [🇨🇳 简体中文](FAQ-zh) · [🇵🇱 Polski](FAQ-pl) · [🇭🇷 Hrvatski](FAQ-hr) · [🇸🇮 Slovenščina](FAQ-sl) · [🇳🇴 Norsk bokmål](FAQ-nb) · [🇲🇾 Bahasa Melayu](FAQ-ms) · [🇮🇳 தமிழ்](FAQ-ta)

# FAQ

## Les bases

**Qu'est-ce que c'est ?**
Un tableau de bord compagnon gratuit pour la Lymow One. Vous l'exécutez sur votre propre ordinateur ; il se
connecte avec votre compte Lymow et pilote votre vraie tondeuse — en plus d'ajouter une programmation, un
calendrier de l'historique des tontes, une carte de fraîcheur, des cartes de chaleur RTK et de liaison radio, et des
protections de sécurité automatiques.

**Est-ce fabriqué par Lymow ?**
Non. C'est un projet communautaire indépendant — **ni affilié à, ni approuvé, ni pris en charge par
Lymow**. Ne posez pas de questions à ce sujet au support Lymow.

**Est-ce payant ?**
Non. C'est gratuit et open source (GNU AGPL v3).

**Remplace-t-il l'application officielle ?**
Non — il la complète. Certaines choses, comme les mises à jour du firmware, se font toujours dans l'application officielle. La
modification de la carte fonctionne dans les deux : depuis la v2.11.0, l'**[onglet Télécommande](Remote-Tab-fr)** du Toolkit renomme, supprime, fusionne et divise
les zones et, avec **✏️ Modifier la carte**, crée des zones, des zones interdites et des passages en pilotant la tondeuse.

**Cela annule-t-il ma garantie ?**
Il communique avec votre tondeuse de la même manière que l'application officielle, avec votre propre compte. Mais
il vous appartient de respecter les conditions de votre garantie et la législation locale. Voir
**[Sécurité et avertissement](Safety-and-Disclaimer-fr)**.

---

### Puis-je utiliser le Toolkit dans ma propre langue ?

Oui. Réglages → **Langue** propose 24 langues, et l'écran de connexion offre le même sélecteur.
Le choix est enregistré sur le serveur, de sorte que chaque appareil qui ouvre le Toolkit le suit. Les pages du wiki
qui existent dans votre langue sont liées depuis le bouton 📚 dans votre langue ; les pages pas encore traduites
s'ouvrent en anglais. Voir [Réglages](Settings-Tab-fr#-langue-).

## Fonctionnement

**Mon ordinateur doit-il rester allumé ?**
**Oui, pour tout ce qui est automatique.** La programmation, les protections de sécurité, les cartes de chaleur et la
capture de l'historique s'exécutent tous depuis votre ordinateur. **L'onglet du navigateur n'a pas besoin d'être ouvert** — mais le
programme doit bien être en cours d'exécution.

**Quelle est la meilleure machine pour l'exécuter ?**
Quelque chose de toujours allumé et silencieux : un Raspberry Pi, un NAS ou Home Assistant. Un PC de bureau convient
très bien si vous ne le mettez pas en veille.

**Doit-il être sur le même réseau que la tondeuse ?**
**Non** — tout passe par le cloud. La **seule** exception est le chemin gratuit de la caméra en WiFi.
Installez-le ailleurs et la caméra utilise toujours les **données 4G/cellulaires**. Voir
**[Onglet Télécommande](Remote-Tab-fr)**.

**Puis-je l'exécuter sur deux ordinateurs à la fois ?**
Pas vraiment — le cloud Lymow n'autorise qu'**une connexion par compte**, donc deux instances (ou une
instance plus l'application officielle) se déconnecteront mutuellement à tour de rôle. Choisissez-en une.

**Fonctionne-t-il avec plusieurs tondeuses ?**
Oui. Choisissez la tondeuse dans l'en-tête. La carte de chaque tondeuse est strictement isolée, si bien qu'une commande ne
peut jamais atteindre la mauvaise.

**Quelles régions sont prises en charge ?**
États-Unis Est (Ohio) — Amériques, Europe (Irlande), Asie-Pacifique (Sydney), Asie-Pacifique (Hong Kong) et Asie-Pacifique (Singapour) — choisissez celle à laquelle appartient votre compte Lymow.

---

## Sécurité et contrôle

**Peut-elle tondre pendant mon absence ?**
Oui — c'est à cela que sert la programmation. Mais lisez
**[Sécurité et avertissement](Safety-and-Disclaimer-fr)** : un robot à lames fonctionnant sans surveillance, c'est
votre décision et votre responsabilité.

**Que se passe-t-il si ma connexion Internet tombe en pleine tonte ?**
La tondeuse continue de tondre — elle est autonome. Ce qui s'arrête, c'est la *supervision* du Toolkit : les protections
ne peuvent pas la mettre en pause et vous ne la voyez plus. Quand la connexion revient, le Toolkit se reconnecte et
récupère l'historique.

**Les lames tourneront-elles si la caméra se coupe pendant la télécommande ?**
Non. La rotation manuelle des lames dans l'onglet Télécommande n'est autorisée que **pendant qu'une image de la caméra
en direct arrive**, et c'est le Toolkit lui-même qui l'impose. Perdez la vidéo et les lames s'arrêtent. La tonte
autonome normale n'est pas concernée.

**Peut-il arrêter la tondeuse si le GPS se dégrade ?**
Oui — c'est la **protection de précision RTK**, avec une **protection de liaison** distincte pour le cas où la connexion
radio avec la station de base tombe. Voir
**[Protections de sécurité](Safety-Guards-and-Auto-Recovery-fr)**.

---

## Fonctionnalités

**Pourquoi la vitesse des lames s'affiche-t-elle en Éco/Standard/Puissance/Turbo plutôt qu'en tr/min ?**
Parce que c'est ce que la tondeuse accepte réellement — quatre niveaux. Les versions précédentes proposaient un nombre
de tr/min que la tondeuse plafonnait au maximum, ce qui signifie que les lames tournaient **tout le temps en Turbo**.
Afficher des noms est honnête. Le régime *mesuré* se trouve dans les diagnostics de
**[Données avancées](Advanced-Data-Tab-fr)**.

**Puis-je changer la vitesse de tonte pendant une tonte ?**
Oui, depuis la v2.13 : pendant qu'une tonte est en cours, **Réglages de la tondeuse** affiche un panneau **Cette tonte uniquement** — hauteur de coupe,
vitesse de tonte et vitesse des lames pour la tonte en cours, sans toucher aux réglages enregistrés de vos zones. Appliquez pendant que la
tondeuse coupe : elle se met en pause, effectue le changement et reprend ; le panneau indique si la tondeuse l'a accepté.

**Pourquoi parle-t-on de « précision » et non d'« exactitude » ?**
Parce que ce sont deux choses différentes, et que le nombre rapporté par la tondeuse est la première. La **précision**
est le degré de certitude avec lequel la tondeuse croit connaître sa position — le chiffre de ±0,02 m. L'**exactitude** est
la proximité réelle de cette position avec l'endroit où se trouve vraiment la machine. On peut être extrêmement précis et
complètement à côté : une position affirmée avec assurance mais décalée d'un mètre est précise et inexacte. Le Toolkit ne
voit jamais que l'estimation de précision de la tondeuse elle-même, c'est donc ainsi qu'il l'appelle.

**Puis-je régler les protections différemment selon les parties de mon jardin ?**
Oui — toutes les deux, par zone et par passage. Les limites de précision peuvent être plus souples en terrain dégagé et
plus strictes près d'une route ; la protection de liaison peut être réglée pour ignorer les liaisons faibles, ou ne pas mettre en pause du tout, dans une
zone morte LoRa confirmée où la tondeuse se repère bien grâce à sa caméra. Là où des zones se chevauchent, le
réglage le plus strict l'emporte. Voir **[Cartes de chaleur RTK et de liaison](RTK-and-Link-Heat-Maps-fr)**.

**Ma station est dans un garage et la tondeuse ne part pas. Que régler ?**
Depuis la v2.14.11, la protection de précision la laisse déjà tranquille sur le passage d'accostage et pendant la sortie de la station
jusqu'à la première bonne position. Si elle s'arrête encore, augmentez **Ignorer près de la station** — disponible pour la protection de précision
et la protection de liaison, jusqu'à 15 m. Dans ce rayon les protections restent silencieuses, et c'est correct : l'accostage et le
départ propres à Lymow utilisent la caméra, pas le fix satellite.

**J'ai ouvert une fenêtre de réglages juste pour regarder et mes réglages ont changé.**
Utilisez **Annuler** au lieu de Terminé — chaque fenêtre de réglages en a un, et il remet tout exactement
comme vous l'avez trouvé, y compris les couleurs de la carte et les interrupteurs de calques. (Ces fenêtres appliquent les changements en direct pour
que l'aperçu de la carte se mette à jour pendant que vous faites glisser, c'est pourquoi Annuler existe.)

**Pourquoi une zone reste-t-elle rouge dans Fraîcheur alors que je l'ai tondue ?**
La fraîcheur ne crédite que les zones qu'une tonte **terminée** a effectivement déclaré avoir coupées. Elle ne
devine jamais. Une tonte interrompue ne compte pas.

**Pourquoi la photo satellite est-elle décalée par rapport à mes zones ?**
L'imagerie satellite est généralement décalée d'un ou deux mètres. Utilisez **🔓 Déverrouiller l'imagerie** pour faire glisser la
*photo* à sa place — **vos zones ne bougent jamais**. L'alignement est un réglage unique par lieu et par fournisseur
d'imagerie, partagé par toutes les tondeuses qui s'y trouvent, tous les navigateurs et les mini-cartes des caméras. Avec deux bases RTK
ou plus, chaque base a le sien : **Réglages → Multiple RTK → Aligner l'imagerie** *(v2.8.0)*.

**Puis-je tondre des zones de deux cartes différentes en une seule fois ?**
Oui — **Utiliser plusieurs cartes**. Les deux cartes doivent partager la même station et la même base RTK. L'application officielle
en est totalement incapable.

**Puis-je renommer une zone sans Bluetooth ?**
Oui, via le cloud, et le Toolkit relit la carte pour confirmer que le changement a bien été appliqué. Le nouveau nom
apparaît aussi dans l'application officielle. Depuis la v2.11.0, l'**[onglet Télécommande](Remote-Tab-fr)** supprime, fusionne et divise aussi
les zones, et **✏️ Modifier la carte** crée de nouvelles zones, des zones interdites et des passages et redessine les limites en pilotant la
tondeuse avec l'image en direct — le tout sans Bluetooth.

**Prend-il en charge la tonte du périmètre seul ou de l'intérieur seul ?**
L'ordre de tonte propose **Intérieur d'abord**, **Bordure d'abord** et **Intérieur seulement**. Voir
**[Réglages de coupe](Cutting-Settings-Explained-fr)**.

**Puis-je exporter mes données ?**
Oui — les journaux RTK s'exportent en CSV/TXT, le journal des événements propose **📋 Copier** et **⬇️ Télécharger (.txt)**, et **Réglages → Sauvegarde
et restauration → Télécharger les réglages** enregistre chaque réglage ainsi que la peinture de tonte, l'historique de fraîcheur et les cartes de chaleur dans un seul
fichier. Les sauvegardes de carte sont des points de restauration conservés dans votre compte Lymow (**Réglages → Cartes**).

---

### Pourquoi ma caméra WiFi bascule-t-elle toujours en 4G ?

Presque toujours à cause des **réglages multicast de votre routeur**. L'image WiFi va directement de votre
téléphone/PC à la tondeuse, et les deux se trouvent grâce au multicast — donc si le routeur le bloque,
ils ne se rencontrent jamais et la caméra se rabat sur la 4G (qui passe par le cloud à la place).

Activez **les deux** : le **multicast routing** (généralement LAN → IPTV) et l'**IGMP Snooping**
(généralement Wireless → Professional). Désactiver l'IGMP Snooping casse la caméra WiFi.

Vous pouvez reconnaître cette cause au fait que **la caméra WiFi de l'application Lymow officielle échoue aussi** — elle
a besoin de la même chose. Détails et exemple de configuration qui fonctionne : **[Dépannage](Troubleshooting-fr)**.

Depuis la v2.1.8, le Toolkit essaie d'abord son propre relais (« WiFi via le Toolkit » : le Toolkit récupère la caméra
sur votre réseau domestique et vous la retransmet), si bien qu'un routeur qui bloque le multicast obtient malgré tout
une image WiFi dans la plupart des cas — la 4G n'est plus qu'un dernier recours.

## Confidentialité et sécurité

**Où vont mes identifiants ?**
Vers le cloud Lymow, comme avec l'application officielle. Ils sont stockés sur **votre** machine. Personne
d'autre ne les reçoit.

**Mes données sont-elles envoyées quelque part ?**
Aucune analyse tierce, aucune télémétrie vers le projet. Votre carte, votre historique et vos réglages restent dans
le dossier de données du Toolkit sur votre ordinateur.

**Le lien distant est-il sûr ?**
Il expose votre tableau de bord sur Internet, protégé par le mot de passe de votre tableau de bord. Utilisez-en un fort et
unique, ou limitez-vous à un accès LAN/VPN. Il est activé par défaut ; désactivez **Accès à distance** (dans la barre en haut du
tableau de bord) et le lien est fermé, pas seulement masqué. Voir
**[Accès distant](Remote-Access-and-Phone-fr)**.

**Pourquoi Windows Defender signalait-il le .exe ?**
Faux positif dû à un installateur non signé. Le `.exe` n'est plus publié — le **`.msi`** est l'installateur Windows,
et Defender le laisse tranquille. Détails dans **[Installation sur Windows](Install-Windows-fr)**.

---

## Mises à jour et assistance

**Comment mettre à jour ?**
Retéléchargez depuis la [dernière version](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)
et installez par-dessus. Vos données sont conservées. Voir **[Mise à jour](Updating-fr)**.

**Comment savoir ce qui a changé ?**
**[Historique des versions](Release-History)** — rédigé en anglais simple.

**Où obtenir de l'aide ?**
Le [groupe Facebook](https://www.facebook.com/share/g/1Jc7YfPStf/) pour les questions,
les [issues](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose) pour les bugs, et
un [avis privé](https://github.com/AppGuy77/lymow-toolkit-downloads/security/advisories/new)
pour les problèmes de sécurité. Voir **[Signaler des bugs](Reporting-Bugs-and-Security-fr)**.

**Puis-je contribuer ou demander une fonctionnalité ?**
Oui — ouvrez une
[demande de fonctionnalité](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose).
Les retours du terrain sur la **récupération après erreur** sont particulièrement précieux : quel code d'erreur, et ce qui
s'est passé.
