🌐 [🇬🇧 English](Push-Notifications) · [🇳🇱 Nederlands](Push-Notifications-nl) · [🇩🇪 Deutsch](Push-Notifications-de) · **🇫🇷 Français** · [🇪🇸 Español](Push-Notifications-es) · [🇩🇰 Dansk](Push-Notifications-da) · [🇫🇮 Suomi](Push-Notifications-fi) · [🇸🇪 Svenska](Push-Notifications-sv) · [🇨🇿 Čeština](Push-Notifications-cs) · [🇸🇰 Slovenčina](Push-Notifications-sk) · [🇭🇺 Magyar](Push-Notifications-hu) · [🇪🇪 Eesti](Push-Notifications-et) · [🇱🇻 Latviešu](Push-Notifications-lv) · [🇱🇹 Lietuvių](Push-Notifications-lt) · [🇮🇹 Italiano](Push-Notifications-it) · [🇵🇹 Português](Push-Notifications-pt)

# Notifications push 🔔

Des notifications sur l'écran de verrouillage de votre téléphone — **Tâche démarrée**, **Pelouse avant terminée**, **À la station, en charge**,
**Erreur : …** — **sans application à installer et sans Home Assistant**. Elles passent par le navigateur de votre
téléphone lui-même, ce qui est gratuit. *(v2.7.0)*

Le Toolkit envoie chaque message au service push intégré à votre téléphone (géré par Google pour Android,
Apple pour iPhone, Mozilla pour Firefox), chiffré de sorte que seul votre téléphone puisse le lire. Il n'y a de
compte chez personne et aucun service tiers de notre part entre les deux.

## Activation — depuis le téléphone

Ouvrez **Réglages → Accès téléphone et notifications** *sur le téléphone* et faites défiler jusqu'à **Notifications push**. La page vérifie quatre choses et affiche un ✅ ou
un ❌ avec ce qu'il faut faire pour chacune :

1. **Une adresse sécurisée (https).** Les navigateurs n'autorisent le push que sur une page https, ouvrez donc le Toolkit depuis
   son **lien à distance** (l'adresse `mower-xxxx.lymowtk.cc` — voir **[Accès à distance et votre téléphone](Remote-Access-and-Phone-fr)**),
   pas l'adresse locale `http://192.168…`. Un VPN n'y change rien : vous arrivez quand même en http.
2. **Installé sur l'écran d'accueil.** Les téléphones doivent lancer le Toolkit depuis son icône.
   - **Android :** touchez **Installer sur ce téléphone** — un seul geste, le téléphone propose l'installation.
   - **iPhone :** Apple n'a pas de bouton d'installation. Touchez **Montrez-moi comment ajouter l'icône** pour les deux gestes
     (Partager ⬆️ → **Sur l'écran d'accueil**), puis ouvrez le Toolkit depuis la nouvelle icône. L'interrupteur
     se déverrouille tout seul.
3. **Un navigateur qui prend en charge le push.** L'iPhone a besoin d'iOS 16.4 ou plus récent.
4. **Pas à l'intérieur de Home Assistant.** Depuis le module complémentaire, ouvrez plutôt le lien à distance.

La page ne montre que ce qui convient à l'appareil que vous utilisez : un téléphone voit sa propre carte d'activation et la
liste des téléphones ; un ordinateur voit le **QR pour configurer un téléphone**, l'adresse, l'interrupteur des navigateurs d'ordinateur et —
seulement tant que les navigateurs d'ordinateur sont autorisés — sa propre carte **Cet ordinateur**.

Quand les quatre sont ✅, touchez **Activer pour ce téléphone**. Le téléphone demande une seule fois si le Toolkit peut
afficher des notifications ; répondez Autoriser. Ce téléphone apparaît alors sous **Téléphones recevant les notifications**, et
le canal s'active.

## Ce que vous recevez, et où le choisir

Les **mêmes 31 messages courts** que le canal Home Assistant, depuis la même liste : **Quelles
notifications → Choisir…** ouvre chaque message avec son propre interrupteur et un bouton **Tester**. **Envoyer
un test** sur la page envoie un test à chaque téléphone de la liste et rapporte ce que chacun a répondu.

## Les règles

- **Un seul canal à la fois.** Activer celui-ci désactive les **notifications sur téléphone Home Assistant**,
  et activer celles-ci désactive celui-ci. La page dit lequel est actif.
- **Chaque téléphone de la liste reçoit chaque message** jusqu'à ce que vous appuyiez sur **Supprimer** en face de lui. L'idée, c'est
  deux ou trois téléphones dans un foyer.
- **Un téléphone qui efface ses données de navigation ou supprime l'icône** est retiré de la liste de lui-même la
  première fois qu'un message ne peut pas l'atteindre, et la liste dit pourquoi. Réactivez-le depuis ce téléphone.
- **Autoriser les navigateurs d'ordinateur** permet à Chrome, Edge ou Firefox sur un PC de les recevoir aussi, sans étape
  d'installation. Désactivé par défaut ; les PC déjà dans la liste sont ignorés tant que c'est désactivé. À partir de la **v2.7.1**, l'interrupteur
  prend effet dès que vous l'activez — activez-le, puis **Activer pour cet ordinateur** — et
  un navigateur qui bloque le push (Brave, par exemple) le dit avec ce qu'il faut changer, au lieu d'échouer en silence.
- **Adresse pour les téléphones.** Le lien à distance, ou **Ma propre adresse https** si vous faites tourner votre propre https
  devant le Toolkit (un reverse proxy avec un vrai certificat). Une simple adresse http est refusée —
  le téléphone la refuserait aussi.

## Dépannage

- **Le bouton reste gris.** Lisez la ligne ❌ au-dessus : elle nomme la seule chose à corriger.
- **« Les notifications sont bloquées pour ce site ».** Vous avez répondu Ne pas autoriser une fois. Autorisez-les dans les
  réglages du navigateur du téléphone pour l'adresse du Toolkit, puis revenez.
- **Un téléphone ne reçoit plus de messages.** Regardez sa ligne : un message qui n'a pas pu être remis y indique
  la raison. Si la ligne a disparu, le téléphone a abandonné son abonnement — réactivez-le depuis
  ce téléphone.
- **L'iPhone n'affiche rien.** Assurez-vous d'avoir ouvert le Toolkit depuis l'icône de l'écran d'accueil, et que
  l'icône a été ajoutée depuis le lien à distance https (une icône ajoutée depuis l'adresse locale http ne peut pas recevoir
  de push).
