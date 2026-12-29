# Notes de version

## 0.1.30

- Caméras : les images prises pendant un direct et les photos de passage gardent leurs vraies
  couleurs ; elles sortaient en bandes violettes.

## 0.1.29

- Caméras : le direct s'ouvre aussi depuis une tablette Android ; il restait bloqué sur « Réveil de
  la caméra… ».

## 0.1.28

- Caméras : une image republiée par l'intégration Eufy garde l'heure de sa vraie détection, au lieu
  de paraître toute récente.
- Caméras : plus d'image abîmée (rayures) prise pendant le réveil d'une caméra à l'ouverture de
  Sécurité.

## 0.1.27

- Activer l'accès à distance depuis l'app, à la maison, pour un téléphone installé avant les
  comptes.

## 0.1.26

- Accueil de la tablette murale : la consommation de la maison en ce moment (compteur Linky avec
  module ZLinky), la filtration de la piscine (kit Domocasa), la température du dehors et les
  ambiances (scènes) de la pièce de vie.
- « Tout rallumer » rallume d'un geste les lumières éteintes par « Tout éteindre », chacune à son
  intensité d'avant ; le compte à rebours de l'alarme suit le vrai délai de sortie.
- Une tablette partagée (sans compte) loin de la maison est annoncée « à la maison seulement »
  plutôt que hors ligne.
- Les ambiances qui touchent une serrure, l'alarme ou un autre logement ne sont plus proposées.
- Une ambiance n'agit plus que sur les lumières, les prises, les volets et stores, la
  climatisation, les ventilateurs et le son : celles qui touchent une aide de Home Assistant, un
  interrupteur qui n'est pas une prise ou un ouvrant sans nature déclarée ne sont plus proposées.
- La tablette murale affiche la consommation de la maison.

## 0.1.25

- Caméras Eufy : quand une image de la HomeBase ne peut pas être remise en état, le journal de
  l'application dit pourquoi (caméra, taille, raison), sans jamais l'image elle-même.
- Fonctionnement plus fluide : la date des images et la remise en état des photos ne retiennent
  plus le reste de la box, et la mémoire des dates d'images n'entre plus dans les sauvegardes.

## 0.1.24

- Activité : les photos des passages gardées avant la 0.1.23, rayées de bandes grises, s'affichent
  désormais nettes ; une photo qui ne peut pas être remise en état n'est plus montrée.

## 0.1.23

- Caméras Eufy sur HomeBase : les photos des passages et les images de l'écran Sécurité ne sont
  plus rayées de bandes grises. L'image envoyée par la HomeBase est remise à sa vraie taille, nette ;
  une image qui ne peut pas être remise en état n'est jamais montrée.
- Écran Sécurité : une image republiée à l'identique par Home Assistant garde l'heure où elle a été
  prise, au lieu de paraître récente.

## 0.1.22

- Plusieurs logements sur une même box : un logement ajouté pendant que la box tourne est pris en
  compte en quelques minutes, avec son abonnement, au lieu d'attendre jusqu'à une heure (il restait
  en pause entre-temps).

## 0.1.21

- Écran Sécurité : l'image d'une caméra réveillée est prise à l'instant dans son direct ; celle
  d'une caméra qui dort garde l'heure où elle a été prise, au lieu d'afficher « à l'instant » sur
  une vieille image.
- Clips des passages : le début abîmé d'un clip (caméra qui se réveille) est retiré, et un clip
  qui ne se lit pas n'est plus gardé. La photo d'un passage n'est plus jamais une image grise.
- Plusieurs logements sur une même box : la nouvelle option « Logements indépendants » ajoute un
  logement séparé de la maison, par exemple une location à un autre étage. Il a son propre code QR,
  avec son code à copier pour l'ajouter depuis le même téléphone, et ses propres téléphones ; on
  n'y voit et on n'y commande que ses appareils et ses caméras, jamais ceux de la maison, et ses
  notifications ne partent qu'à ses téléphones. Il n'a pas d'alarme. Sans cette option, rien ne change. Demande une application Domocasa à jour.

## 0.1.20

- Sonnette : le clip démarre dès qu'une personne est vue devant la porte, même quand quelqu'un
  est à la maison ; on la voit arriver puis sonner, et l'Activité n'en garde qu'une ligne.
- Le clip d'un passage est demandé dès la détection, sans attendre la photo : il commence
  environ 4 secondes plus tôt.
- La vignette d'un passage vient du clip quand la caméra n'a pas de photo récente : plus jamais
  d'ancienne image.

## 0.1.19

- Les notifications des caméras arrivent tout de suite, sans attendre la photo ; la photo reste
  dans l'Activité.
- L'Activité garde aussi les personnes vues sans notification (quand quelqu'un est à la maison),
  avec leur photo.

## 0.1.18

- Les notifications des caméras montrent l'image prise au moment de la détection, même quand la
  caméra s'est rendormie.
- Chaque coup de sonnette envoie sa notification, même s'il suit de près le précédent.

## 0.1.17

- Le direct des caméras ne s'arrête plus quand la connexion du téléphone saute un instant (4G,
  5G) : il reprend tout seul.
- La maison reste réactive pendant le chargement des caméras : les images lentes ne bloquent plus
  le reste. Demande une application Domocasa à jour.

## 0.1.16

- Caméras plus rapides : à l'ouverture de l'écran Sécurité, l'application réveille les caméras à
  l'avance et les rendort dès qu'on quitte l'écran. Demande une application Domocasa à jour.
- Plus de blocage quand deux personnes regardent deux caméras différentes : une caméra déjà
  regardée n'est jamais coupée.
- Un identifiant RTSP changé dans l'app Eufy est pris en compte sans redémarrer la box.

## 0.1.15

- Passer d'une caméra à l'autre est plus rapide et ne coupe plus les autres personnes qui
  regardent.

## 0.1.14

- Le son arrive dans le direct des caméras : la box convertit le son de la caméra pour le
  téléphone ; l'image, elle, arrive telle que la caméra l'envoie.
- Direct des caméras plus rapide : l'application réveille la caméra dès qu'on la touche, et la
  caméra principale dès l'ouverture de l'écran Sécurité ; une caméra réveillée que personne ne
  regarde se rendort après 30 secondes. Demande une application Domocasa à jour.
- Le direct s'ouvre dès que la caméra est prête : quand sa base n'est pas encore prête, la box
  redemande l'image quatre fois par seconde pendant les trois premières secondes (la base est
  prête en une à deux secondes), puis chaque seconde, pour ne pas la solliciter sans fin.
- Journal sans identifiants : l'identifiant et le mot de passe des caméras n'apparaissent plus
  jamais dans le journal de l'app, même quand une caméra ne répond pas.
- Quand un direct ne s'ouvre pas, le journal de l'app dit pourquoi (caméra, raison), pour
  aider à le dépanner.

## 0.1.12

- Direct des caméras Eufy en 5 secondes : quand le RTSP d'une caméra est activé dans l'app Eufy,
  la box prend sa vidéo directement à la HomeBase, sans passer par le P2P de l'intégration Eufy
  (20 à 40 secondes, souvent trop tard pour le téléphone). Les autres caméras gardent le P2P.

## 0.1.11

- Direct et clips des caméras Eufy : la box n'abandonne plus le réveil d'une caméra quand Home
  Assistant met plus de 3 secondes à le confirmer ; elle attend l'image jusqu'à 20 secondes.

## 0.1.10

- Direct des caméras corrigé sur Home Assistant OS : la box ne propose plus au téléphone que
  ses chemins utiles, et sa réponse n'est plus refusée pour sa taille. Hors de chez soi, le
  relais sécurisé prend la suite quand le réseau bloque le chemin direct.
- Une caméra lente à se réveiller a 20 secondes au lieu de 15 pour envoyer son image.

## 0.1.9

- Le journal de l'app indique, pour chaque direct ouvert, refusé ou fermé, les chemins proposés
  par le téléphone et par la box (réseau local, Internet, relais), sans jamais écrire une
  adresse. Il aide à comprendre un direct qui ne s'ouvre pas hors de chez soi.

## 0.1.8

- Le direct des caméras passe par le port 28555 : il n'entre plus en conflit avec l'intégration
  WebRTC Camera, qui occupe déjà le port 8555 sur beaucoup d'installations.

## 0.1.7

- Vue Sécurité : les caméras Eufy de la maison dans l'application Domocasa. Image tout de suite,
  puis le direct en 5 à 9 secondes, en pleine qualité, directement de la box au téléphone (la
  vidéo ne passe par aucun serveur). Le direct s'arrête seul après 5 minutes sans activité pour
  ménager les batteries. Une caméra intérieure n'est visible que lorsque l'alarme est en
  « Absent ». Les caméras se règlent dans les options de l'app (voir la documentation).
- Notifications chiffrées avec la photo du passage : une personne détectée quand la maison est
  vide ou l'alarme en « Absent », la sonnette toujours ; 2 minutes de silence ensuite. Ni Apple,
  ni Google, ni Domocasa ne voient l'image.
- Historique des passages sur 7 jours, avec la photo et un clip de 15 secondes enregistré par la
  box elle-même ; tout reste dans la box. Sur la tablette « Partagée », l'historique s'ouvre avec
  le code de l'alarme.
- Quand on sonne, la box prévient aussitôt les applications ouvertes (appel de la sonnette en
  plein écran).
- Tout cela demande une application Domocasa à jour. Les apps Domocasa déjà installées
  continuent de fonctionner, sans les caméras.
- Un téléphone de technicien perdu peut être coupé : Domocasa publie la liste des certificats
  révoqués, l'app la récupère chaque heure et refuse aussitôt ces certificats, même sans
  Internet ensuite. Les téléphones de la famille ne sont pas concernés.
- Les certificats de technicien durent 90 jours au plus.
- La vidéo passe par go2rtc 1.9.14, intégré à l'app (mot de passe exigé même depuis la box).
- La page Domocasa de Home Assistant sert à l'installation avec Domocasa Pro ; les téléphones
  de la famille s'ajoutent depuis Domocasa Pro ou l'application Domocasa. Les apps Domocasa
  déjà installées continuent de fonctionner.

## 0.1.5

- La température d'une pièce et de la maison ne prend plus la sonde intégrée d'une
  climatisation pour un capteur de la pièce : cette sonde mesure l'air près de la sortie de la
  clim, en haut du mur, et donnait une maison trop chaude. La température d'une clim reste
  affichée sur sa fiche.

## 0.1.4

- Le technicien Domocasa peut renommer un appareil depuis son app, sans ouvrir Home Assistant :
  le nouveau nom est écrit dans Home Assistant lui-même, et l'app Domocasa, Alexa et la tablette
  murale l'utilisent aussitôt. Seuls les appareils montrés dans l'app peuvent être renommés, et
  seulement par le technicien. Les apps Domocasa déjà installées continuent de fonctionner.

## 0.1.3

- Arrosage : quand le programme d'arrosage Domocasa est posé dans Home Assistant, l'app Domocasa
  montre et règle tout le programme (automatique, heure, fréquence et durée de chaque saison,
  pluie), lance un arrosage de 15, 30 ou 60 minutes, lève la pause de pluie, et montre la pile
  et le dernier arrosage de la vanne. Sans ce programme, l'arrosage reste une simple mise en
  marche et un arrêt. Les apps Domocasa déjà installées continuent de fonctionner.
- Le mode technicien de l'app connaît l'adresse locale de la maison même quand il y entre à
  distance.

## 0.1.2

- Les comptes, l'accès hors de chez soi et l'abonnement sont en service : l'app Domocasa peut
  désormais se connecter à la maison.
- Arrosage : une vanne d'eau de Home Assistant paraît dans l'app Domocasa, dans sa pièce, avec
  sa mise en marche et son arrêt. Un arrosage commandé par un interrupteur s'ajoute par le
  réglage **Arrosage** de l'app.
- Les capteurs techniques (température d'une antenne, d'un module…) ne sont plus pris pour la
  température d'une pièce.
- Premier démarrage sur Home Assistant OS corrigé (création de la clé de la maison).

## 0.1.1

Première version publiée, à titre d'essai (la 0.1.0 n'a pas été publiée).

## 0.1.0

Première version, à titre d'essai.

- La passerelle Domocasa devient une app Home Assistant : installation, démarrage, surveillance
  et sauvegarde par Home Assistant lui-même.
- Page **Domocasa** dans la barre latérale pour jumeler un téléphone, voir les téléphones
  jumelés et en retirer un.
- L'identité de la maison est créée au premier démarrage et incluse dans les sauvegardes.
- Aucun accès demandé aux dossiers de Home Assistant : seuls les réglages de l'app sont
  accessibles à l'app.
