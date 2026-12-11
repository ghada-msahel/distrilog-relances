# Distrilog – Relance des commandes fournisseurs en retard

Prototype statique d'un outil pour le service Achats de Distrilog, distributeur de matériel de 120 salariés.

## But du prototype

Distrilog revend à ses clients ce qu'il achète à ses fournisseurs : un retard fournisseur peut donc devenir un retard client.

Le prototype répond à la user story suivante :

> En tant qu'acheteuse, je veux voir d'un coup d'œil les commandes fournisseurs en retard et relancer le fournisseur, afin de recevoir la marchandise à temps et de pouvoir livrer nos clients.

Il sert à **faire réagir le service Achats** sur l'ergonomie et le fonctionnement avant tout développement. Ce n'est pas une application en production :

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
- **Tri par priorité** : les commandes liées à un client passent en premier, puis les commandes pour le stock. Chaque ligne indique son rang et son niveau (« Critique », « Haute », « Normale »), avec un point et un trait de couleur.
- Pour chaque commande : le retard en jours, la date de livraison confirmée, les livraisons partielles, le client concerné et la date à laquelle on doit le livrer, l'état de relance, et un bouton pour ouvrir le détail.
- **Colonnes « Livraison fournisseur » et « Livraison client »** :
  - « Livraison fournisseur » donne la date confirmée par le fournisseur, et en dessous la nouvelle date annoncée s'il y en a une ;
  - « Livraison client » donne la date promise au client (la plus proche s'il y a plusieurs clients), ou « — » pour une commande pour le stock ;
  - ces deux colonnes sont triables : un clic sur l'en-tête trie par date croissante, un deuxième par date décroissante, un troisième revient à l'ordre de priorité ;
  - une flèche dans l'en-tête indique le sens du tri, qui s'applique à l'intérieur de chaque groupe (liées à un client, pour le stock) ;
  - les commandes sans date client vont à la fin ;
  - le même tri se choisit aussi dans le menu « Trier par », juste au-dessus du tableau (Priorité, Fournisseur : date la plus proche ou la plus lointaine, Client : date la plus proche ou la plus lointaine) ; il reste synchronisé avec les en-têtes et fonctionne aussi sur mobile ;
  - les en-têtes sont des boutons utilisables au clavier, avec l'attribut `aria-sort`, et le tri choisi est annoncé au lecteur d'écran ;
  - sur mobile, les deux dates s'affichent dans la carte de chaque commande, avec leur libellé.
- Sur mobile, chaque commande s'affiche sous forme de carte, sans défilement horizontal.

### 2. Détail d'une commande, avec relance du fournisseur

- **Informations** : fournisseur, date confirmée, montant, nombre de relances, articles (commandé, reçu, reste à livrer) et commandes clients concernées.
- **Relancer le fournisseur**, au choix :
  - **par e-mail** : destinataire, objet et message préremplis à partir de la commande (références, quantités restantes, date confirmée, client à livrer sans le nommer, demande d'une date ferme), modifiables avant l'envoi ;
  - **par téléphone** : saisie du compte rendu de l'appel.

  L'envoi est simulé et ajoute une ligne à l'historique.
- **Réponse du fournisseur** : saisie de la nouvelle date de livraison annoncée. Si cette date tombe après la date promise à un client, une **alerte** s'affiche aussitôt, avec le client concerné et le nombre de jours de retard prévus. Elle reste ensuite affichée en haut de la fiche, et la commande porte le badge « Client livré en retard » dans la liste.
- **Historique** des relances et des réponses.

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
| `PROMPTS.md` | Les prompts qui permettent d'obtenir ce prototype, dans l'ordre. |
