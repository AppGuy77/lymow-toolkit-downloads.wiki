🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · **🇫🇷 Français** · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt) · [🇨🇳 简体中文](Push-Notifications-zh) · [🇵🇱 Polski](Push-Notifications-pl) · [🇭🇷 Hrvatski](Push-Notifications-hr) · [🇸🇮 Slovenščina](Push-Notifications-sl) · [🇳🇴 Norsk bokmål](Push-Notifications-nb) · [🇲🇾 Bahasa Melayu](Push-Notifications-ms) · [🇮🇳 தமிழ்](Push-Notifications-ta)

# Notifications push 🔔

Des notifications sur l'écran de verrouillage de votre téléphone — **Tonte démarrée**, **Zone terminée : Pelouse avant**, **Retour à la station pour charger — tâche restante**,
**Erreur : …** — **sans application à installer et sans Home Assistant**. Elles passent par le navigateur de votre
téléphone lui-même, ce qui est gratuit. *(v2.7.0)*

Le Toolkit envoie chaque message au service push intégré à votre téléphone (géré par Google pour Android,
Apple pour iPhone, Mozilla pour Firefox), chiffré de sorte que seul votre téléphone puisse le lire. Il n'y a de
compte chez personne et aucun service tiers de notre part entre les deux.

## Activation — depuis le téléphone

Ouvrez **Réglages → Accès téléphone et notifications** *sur le téléphone* et faites défiler jusqu'à **Notifications push**. La page vérifie quatre choses et affiche un ✅ ou
un ❌ avec ce qu'il faut faire pour chacune :

1. **Adresse sécurisée (https).** Les navigateurs n'autorisent le push que sur une page https, ouvrez donc le Toolkit depuis
   son **lien à distance** (l'adresse `mower-xxxx.lymowtk.cc` — voir **[Accès à distance et votre téléphone](Remote-Access-and-Phone-fr)**),
   pas l'adresse locale `http://192.168…`. Un VPN n'y change rien : vous arrivez quand même en http.
2. **Ouvert depuis l'icône de l'écran d'accueil.** Les téléphones doivent lancer le Toolkit depuis son icône.
   - **Android :** touchez **Installer sur ce téléphone** — un seul geste, le téléphone propose l'installation.
   - **iPhone :** Apple n'a pas de bouton d'installation. Touchez **Montrez-moi comment ajouter l'icône** pour les deux gestes
     (Partager ⬆️ → **Sur l'écran d'accueil**), puis ouvrez le Toolkit depuis la nouvelle icône. L'interrupteur
     se déverrouille tout seul.
3. **Ce navigateur prend en charge le push.** L'iPhone a besoin d'iOS 16.4 ou plus récent.
4. **Pas à l'intérieur de Home Assistant.** Depuis le module complémentaire, ouvrez plutôt le lien à distance.

La page ne montre que ce qui convient à l'appareil que vous utilisez : un téléphone voit sa propre carte d'activation et la
liste des téléphones ; un ordinateur voit le **QR pour configurer un téléphone**, l'adresse et sa propre carte
**Cet ordinateur**.

Quand les quatre sont ✅, touchez **Activer pour ce téléphone**. Le téléphone demande une seule fois si le Toolkit peut
afficher des notifications ; répondez Autoriser. Ce téléphone apparaît alors sous **Téléphones recevant les notifications**, et
le canal s'active.

## Ce que vous recevez, et où le choisir

Les **mêmes messages courts** que le canal Home Assistant, depuis la même liste : **Quelles
notifications → Choisir…** ouvre chaque message avec son propre interrupteur et un bouton **Tester**. **Envoyer
un test** sur la page envoie un test à chaque téléphone de la liste et rapporte ce que chacun a répondu.

**Les messages envoyés** *(v2.8.5)* : **Tonte démarrée** (avec les zones en cours de tonte), **Zone terminée** (avec le nom de la zone),
**un seul message par retour à la station**, dès que son issue est connue — *Retour à la station pour charger — tâche restante* (une
pause de recharge ; « ne reprendra pas d'elle-même » quand elle ne repartira pas seule), *— tâche terminée*, *— tâche annulée* ou
*— fin de la tâche à N %* — **Reprise de la tâche**, les erreurs et avertissements, les actions manuelles requises, et **Charge complète**.
**Tâche terminée** uniquement quand la tâche est vraiment terminée (la progression propre à la tondeuse a atteint la fin) ;
sinon **Fin de la tâche à N % — inachevée**. Les propres messages de Lymow pour les mêmes événements ne sont pas répétés.
**En pause**, **Arrêtée dans le jardin**, **Erreur effacée**, **Toolkit mis à jour** et **Multi-passes** (passe terminée) ont été
désactivés une seule fois, lors du passage à la v2.8.5 — réactivez ceux que vous voulez dans **Quelles notifications**.

## Messages propres à Lymow *(v2.8.1)*

Les messages que reçoit l'application Lymow officielle — **tonte démarrée**, **pluie**, **défauts de charge** et les autres — arrivent
aussi ici, sur le canal activé, avec le nom de la tondeuse en titre et dans les propres mots de Lymow. Chaque événement ne donne
qu'**une seule** notification : quand Lymow envoie un message à propos de quelque chose, le propre message du Toolkit pour le même
événement n'est pas envoyé en plus. Il n'y a pas d'interrupteur séparé — les notifications sont activées ou désactivées.

Pour cela, le Toolkit maintient le **Niveau de notification** de votre tondeuse sur **Tout** (Réglages → Accès téléphone et
notifications → **Notifications propres à Lymow**). C'est le même réglage que dans l'application officielle, donc les deux affichent toujours
la même valeur, et il est verrouillé sur cette valeur parce que le Toolkit utilise aussi ces messages pour se réveiller et agir (voir
**[Données avancées](Advanced-Data-Tab-fr)** → Trafic cloud). Ce qui arrive sur votre téléphone se choisit toujours dans **Quelles
notifications**.

## Les règles

- **Un seul canal à la fois.** Activer celui-ci désactive les **notifications sur téléphone Home Assistant**,
  et activer celles-ci désactive celui-ci. La page dit lequel est actif.
- **Chaque téléphone de la liste reçoit chaque message** jusqu'à ce que vous appuyiez sur **Supprimer** en face de lui. L'idée, c'est
  deux ou trois téléphones dans un foyer.
- **Un téléphone qui efface ses données de navigation ou supprime l'icône** est retiré de la liste de lui-même la
  première fois qu'un message ne peut pas l'atteindre, et la liste dit pourquoi. Réactivez-le depuis ce téléphone.
- **Les ordinateurs aussi.** Chrome, Edge ou Firefox sur un PC peuvent les recevoir sans étape d'installation : appuyez sur
  **Activer pour cet ordinateur** sur cet ordinateur. Depuis la **v2.8.1**, il n'y a plus d'interrupteur séparé pour les
  navigateurs d'ordinateur. Un navigateur qui bloque le push (Brave, par exemple) le dit avec ce qu'il faut changer, au lieu
  d'échouer en silence.
- **Adresse pour les téléphones.** Le lien à distance, ou **Ma propre adresse https** si vous faites tourner votre propre https
  devant le Toolkit (un reverse proxy avec un vrai certificat). Une simple adresse http est refusée —
  le téléphone la refuserait aussi.

## Dépannage

- **Le bouton reste gris.** Lisez la ligne ❌ au-dessus : elle nomme la seule chose à corriger.
- **« Les notifications sont bloquées pour ce site dans les réglages du navigateur — autorisez-les, puis réessayez ».** Vous avez répondu Ne pas autoriser une fois. Autorisez-les dans les
  réglages du navigateur du téléphone pour l'adresse du Toolkit, puis revenez.
- **Un téléphone ne reçoit plus de messages.** Regardez sa ligne : un message qui n'a pas pu être remis y indique
  la raison. Si le service push a refusé l'abonnement du téléphone (Apple indique
  *VapidPkHashMismatch*), le téléphone le renouvelle de lui-même la prochaine fois que vous ouvrez le Toolkit depuis son
  icône *(v2.8.1)*. Si la ligne a disparu, le téléphone a abandonné son abonnement — réactivez-le depuis
  ce téléphone.
- **L'iPhone n'affiche rien.** Assurez-vous d'avoir ouvert le Toolkit depuis l'icône de l'écran d'accueil, et que
  l'icône a été ajoutée depuis le lien à distance https (une icône ajoutée depuis l'adresse locale http ne peut pas recevoir
  de push).
