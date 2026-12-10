# Distrilog – Relance des commandes fournisseurs en retard

Prototype statique d'un outil pour le service Achats de Distrilog, distributeur de matériel de 120 salariés.

## But du prototype

Distrilog revend à ses clients ce qu'il achète à ses fournisseurs : un retard fournisseur peut donc devenir un retard client.

Le prototype répond à la user story suivante :

> En tant qu'acheteuse, je veux voir d'un coup d'œil les commandes fournisseurs en retard et relancer le fournisseur, afin de recevoir la marchandise à temps et de pouvoir livrer nos clients.

Il sert à **faire réagir le service Achats** sur l'ergonomie et sur les règles métier avant tout développement. Ce n'est pas une application en production :

- toutes les données sont **fictives** (entreprises, personnes et adresses e-mail inventées, domaines en `.example`) ;
- **aucun e-mail n'est envoyé** : l'envoi est simulé ;
- **rien n'est enregistré** : les relances et réponses saisies disparaissent quand on recharge la page ;
- les dates sont **calculées à partir du jour où l'on ouvre la page**, pour que les retards restent réalistes quel que soit le jour de la démonstration.

## Comment l'ouvrir

1. Double-cliquez sur `index.html` : il s'ouvre dans votre navigateur (Edge, Chrome, Firefox ou Safari récents).
2. C'est tout : il n'y a rien à installer, ni étape de compilation, ni serveur nécessaire.

La police Inter est chargée depuis Google Fonts. Sans connexion internet, la page s'affiche avec la police du système, sans autre différence.

Facultatif : pour le servir depuis un petit serveur local, lancez cette commande dans le dossier du projet (Python doit être installé) :

```powershell
python -m http.server 8000
```

puis ouvrez <http://localhost:8000/>.

## Les deux écrans

### 1. Liste des commandes fournisseurs en retard

- **Compteurs** en haut : commandes en retard, liées à une commande client, pour le stock, jamais relancées. Cliquer sur un compteur filtre la liste ; cliquer à nouveau sur le même compteur revient à « toutes ».
- **Recherche** par n° de commande, fournisseur ou client.
- **Filtres du tableau** : une barre de boutons dont chacun ouvre un sous-menu de cases à cocher. Le nombre de commandes concernées s'affiche à côté de chaque choix.

  | Filtre | Choix proposés |
  |---|---|
  | Fournisseur | les fournisseurs qui ont au moins une commande en retard |
  | Priorité | Critique, Haute, Normale |
  | Retard | 1 à 3 jours, 4 à 10 jours, plus de 10 jours |
  | Livraison client | date client dépassée, dans les 7 prochains jours, dans plus de 7 jours, aucun client (stock) |
  | Réception | rien reçu, reçue en partie |
  | Relance | jamais relancée, dernière relance par e-mail, dernière relance par téléphone, nouvelle date annoncée |

  Fonctionnement :
  - dans un même sous-menu, les choix s'additionnent : « Lumitech » **ou** « Ferrand » ;
  - d'un sous-menu à l'autre, ils se combinent : fournisseur **et** priorité ;
  - ils se combinent aussi avec les compteurs et la recherche ;
  - les filtres actifs s'affichent sous forme de puces, chacune avec une croix pour la retirer, à côté du total « X commandes sur 13 » ;
  - un lien « Réinitialiser les filtres » les retire tous d'un coup ;
  - au clavier, Échap ferme le sous-menu, et les filtres restent appliqués quand on ouvre une commande puis qu'on revient à la liste.

  Les tranches de retard et de date client servent seulement à faciliter la lecture : ce ne sont pas des règles métier.
- **Tri par priorité** : les commandes liées à un client passent en premier, puis les commandes pour le stock. Chaque ligne indique son rang et son niveau (« Critique », « Haute », « Normale »), avec un point et un trait de couleur.
- Pour chaque commande : le retard en jours, la date de livraison confirmée, les livraisons partielles, le client concerné et la date à laquelle on doit le livrer, l'état de relance, et un bouton pour ouvrir le détail.
- Sur mobile, chaque commande s'affiche sous forme de carte, sans défilement horizontal.

### 2. Détail d'une commande, avec relance du fournisseur

- **Informations** : fournisseur, date confirmée, montant, nombre de relances, articles (commandé, reçu, reste à livrer) et commandes clients concernées.
- **Relancer le fournisseur**, au choix :
  - **par e-mail** : destinataire, objet et message préremplis à partir de la commande (références, quantités restantes, date confirmée, client à livrer sans le nommer, demande d'une date ferme), modifiables avant l'envoi ;
  - **par téléphone** : saisie du compte rendu de l'appel.

  L'envoi est simulé et ajoute une ligne à l'historique.
- **Réponse du fournisseur** : saisie de la nouvelle date de livraison annoncée. Si cette date tombe après la date promise à un client, une **alerte** s'affiche aussitôt, avec le client concerné et le nombre de jours de retard prévus. Elle reste ensuite affichée en haut de la fiche, et la commande porte le badge « Client livré en retard » dans la liste.
- **Historique** des relances et des réponses.

## Hypothèses à valider avec Distrilog

Le brief ne précisait pas ces règles. Ce sont donc des **propositions**, qu'il faut valider avec le service Achats de Distrilog. Elles sont toutes visibles dans le prototype : encadré « hypothèses à valider » en haut de page, et étiquettes « Hypothèse Hx » aux endroits où elles s'appliquent.

| N° | Sujet | Proposition | Question à valider |
|---|---|---|---|
| H1 | Définition du retard | Une commande est en retard dès que la date de livraison confirmée par le fournisseur est dépassée et que tout n'a pas été reçu. Une commande reçue en partie reste en retard. | Faut-il prévoir une tolérance de quelques jours avant de parler de retard ? |
| H2 | Commande liée à un client | Une commande fournisseur est « liée à un client » dès qu'au moins un de ses articles a été acheté pour une commande client précise. Sinon, elle est « pour le stock ». | Ce lien existe-t-il dans vos outils actuels, et sous quelle forme ? |
| H3 | Ordre des commandes liées à un client | D'abord celle dont la livraison promise au client est la plus proche, puis, à date égale, la plus en retard. | D'autres critères doivent-ils compter (importance du client, montant, pénalités de retard) ? |
| H4 | Ordre des commandes pour le stock | D'abord la plus en retard, sans tenir compte du niveau de stock ni du montant. | Le risque de rupture de stock doit-il entrer en compte ? |
| H5 | Mode et contenu de la relance | Relance par e-mail au contact de la fiche fournisseur, ou par téléphone avec compte rendu. Le message type mentionne un client à livrer, sans le nommer, et demande une date ferme. | Le ton du message et la mention d'un client en attente conviennent-ils ? |
| H6 | Fréquence des relances | Aucun délai minimum entre deux relances, aucune relance automatique : l'acheteuse décide. | Faut-il un rappel, ou une relance automatique, au bout d'un certain délai ? |
| H7 | Calcul des jours | Retards et délais comptés en jours calendaires (week-ends et jours fériés compris). | Faut-il plutôt compter en jours ouvrés ? |
| H8 | Nouvelle date annoncée | Elle est enregistrée à côté de la date confirmée d'origine, sans la remplacer. Le retard reste calculé sur la date d'origine et la commande reste dans la liste jusqu'à réception complète. | La nouvelle date doit-elle au contraire remplacer la date confirmée ? |
| H9 | Alerte « client livré en retard » | Elle s'affiche si la date annoncée tombe strictement après la date promise au client, sans compter le délai de préparation et de transport. | Quel délai prévoir entre la réception chez Distrilog et la livraison au client ? |
| H10 | Niveau de priorité | « Critique » : commande liée à un client dont la date promise est dépassée, ou dont la date annoncée tombe après (H9). « Haute » : autres commandes liées à un client. « Normale » : commandes pour le stock. | Ces trois niveaux et leur définition conviennent-ils ? |

## Jeu de données fictif

Il contient 15 commandes fournisseurs, chacune avec son fournisseur, ses articles, ses dates, sa commande client éventuelle et son historique de relances :

- **13 en retard** : 7 liées à un client et 6 pour le stock. Les retards vont de 1 à 30 jours. On y trouve des livraisons partielles, des commandes jamais relancées et d'autres déjà relancées, une commande touchant deux clients et une commande dont la date client est déjà dépassée.
- **2 qui ne sont pas en retard**, pour vérifier qu'elles n'apparaissent pas dans la liste :
  - `CF-1210` : date confirmée encore à venir ;
  - `CF-1195` : date dépassée, mais tout a été reçu.

## Accessibilité

Le prototype vise le niveau AA des WCAG 2.2, base du RGAA :

- **Lecture :** contrastes suffisants, l'information n'est jamais portée par la couleur seule, et les tailles suivent le réglage de taille de police du navigateur.
- **Clavier :** navigation complète au clavier, focus toujours visible, lien d'évitement vers le contenu.
- **Lecteurs d'écran :** annonces des filtres, confirmations, erreurs et alertes ; erreurs de saisie affichées sous le champ concerné.
- **Confort :** animations coupées si le système demande de réduire les mouvements, affichage compatible avec le mode « contraste élevé » de Windows.

Un test avec un vrai lecteur d'écran (NVDA, VoiceOver) reste à faire.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | Le prototype complet : HTML, CSS et JavaScript, sans framework. |
| `README.md` | Ce document. |
