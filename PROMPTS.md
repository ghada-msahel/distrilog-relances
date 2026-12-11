# Prompts du rendu

Ces prompts, donnés dans l'ordre, permettent d'obtenir le prototype tel qu'il est dans ce dépôt.

## 1. Le prototype

```
Tu es développeur front-end. Contexte : Distrilog, distributeur de matériel de 120 salariés, revend à ses clients ce qu'il achète à ses fournisseurs ; un retard fournisseur peut donc devenir un retard client. User story : « En tant qu'acheteuse, je veux voir d'un coup d'œil les commandes fournisseurs en retard et relancer le fournisseur, afin de recevoir la marchandise à temps et de pouvoir livrer nos clients. » Crée un prototype statique dans un seul fichier index.html (HTML, CSS et JS, sans framework ni étape de build) de 2 écrans : (1) la liste des commandes fournisseurs en retard, avec des compteurs en haut, triée par priorité, les commandes liées à un client passant en premier ; (2) le détail d'une commande, avec la relance du fournisseur. Interface en français, sobre, lisible par une acheteuse non technique.
```

## 2. Les données

```
Génère un jeu de données fictif d'une quinzaine de commandes fournisseurs avec : n° de commande, fournisseur (nom, contact, email), articles (référence, désignation, quantité commandée, quantité reçue), date de commande, date de livraison confirmée par le fournisseur, commande client liée ou non (n°, client, date promise au client) et historique des relances. Mélange les cas : retards légers ou importants, livraisons partielles, avec ou sans client impacté, jamais relancées ou déjà relancées, plus deux commandes qui ne sont pas en retard pour vérifier qu'elles sont exclues de la liste. Calcule toutes les dates par rapport à la date du jour. Utilise des noms d'entreprises et de personnes inventés et des emails en .example. N'affiche pas de bandeau « Données fictives » dans l'interface.
```

## 3. La relance

```
Sur l'écran détail, ajoute un bloc « Relancer le fournisseur » : un email pré-rempli à partir de la commande (références, quantités restantes, date confirmée, mention du client à livrer s'il y en a un, demande d'une date ferme), modifiable avant l'envoi, avec une option « Téléphone » pour saisir un compte rendu d'appel. L'envoi est simulé et ajoute une ligne à l'historique. Ajoute un bloc « Réponse du fournisseur » pour saisir la nouvelle date annoncée. Si cette date tombe après la date promise au client, affiche une alerte claire.
```

## 4. Le design et l'accessibilité

```
Améliore le design sans changer les fonctions, les textes ni les données : design simple, moderne et clair, en-tête bleu foncé avec la date du jour, police Inter (Google Fonts) avec repli sur les polices système, compteurs et filtres en cartes blanches aérées avec une légère ombre, un trait de couleur à gauche des lignes critiques (rouge) et hautes (orange), un point de couleur dans les étiquettes de priorité, des boutons et des champs de formulaire soignés. N'ajoute aucun logo ni aucune charte graphique inventés. Sur mobile, affiche les compteurs sur 2 colonnes et chaque commande de la liste sous forme de carte, sans aucun défilement horizontal. Respecte l'accessibilité numérique (RGAA / WCAG 2.2 AA) : contrastes suffisants, navigation complète au clavier avec focus visible, lien d'évitement, libellés de formulaire, messages d'erreur reliés aux champs, annonces pour les lecteurs d'écran, information jamais portée par la couleur seule, respect de la réduction des animations.
```

## 5. Les filtres du tableau

```
Ajoute au tableau de la liste une barre de filtres avec des sous-menus de cases à cocher : Fournisseur, Priorité (Critique, Haute, Normale), Retard (1 à 3 jours, 4 à 10 jours, plus de 10 jours), Livraison client (date dépassée, dans les 7 prochains jours, dans plus de 7 jours, aucun client), Réception (rien reçu, reçue en partie) et Relance (jamais relancée, dernière relance par e-mail, par téléphone, nouvelle date annoncée). Affiche le nombre de commandes à côté de chaque choix. Dans un même sous-menu les choix s'additionnent, d'un sous-menu à l'autre ils se combinent, ainsi qu'avec les compteurs et la recherche. Affiche les filtres actifs sous forme de puces qu'on peut retirer, le total « X commandes sur Y » et un lien « Réinitialiser les filtres ». Le sous-menu se ferme avec Échap ou un clic à côté. Garde l'accessibilité au clavier et l'affichage mobile.
```

## 6. Les colonnes de dates et le tri

```
Dans le tableau de la liste des commandes en retard, ajoute deux colonnes :
- « Livraison fournisseur » : la date de livraison confirmée par le fournisseur. Si une nouvelle date a été annoncée, affiche-la en dessous.
- « Livraison client » : la date de livraison promise au client. S'il y a plusieurs clients, affiche la date la plus proche. Pour une commande pour le stock, affiche « — ».
Rends ces deux colonnes triables : un clic sur l'en-tête trie par date croissante, un deuxième clic par date décroissante, un troisième revient à l'ordre de priorité. Affiche une flèche dans l'en-tête pour indiquer le sens du tri. Ajoute aussi, juste au-dessus du tableau, un menu « Trier par » qui propose les mêmes tris et reste synchronisé avec les en-têtes, pour pouvoir trier aussi sur mobile. Le tri s'applique à l'intérieur de chaque groupe (liées à un client, pour le stock). Les commandes sans date client vont à la fin. Garde l'accessibilité : en-têtes triables utilisables au clavier, attribut aria-sort à jour, annonce vocale du tri choisi. Sur mobile, affiche ces deux dates dans la carte de chaque commande, avec leur libellé. Le tableau doit tenir dans la largeur de la page sur un écran de 1280 px. Ne change rien d'autre.
```

## 7. La relecture et le README

```
Relis tout le prototype et vérifie : (1) aucune erreur dans la console ; (2) les filtres, la recherche, les compteurs cliquables, le tri, la relance et l'alerte de date fonctionnent ; (3) les deux commandes qui ne sont pas en retard n'apparaissent pas dans la liste ; (4) aucune faute d'orthographe. Corrige ce que tu trouves, puis écris un README.md qui explique le but du prototype, les 2 écrans, les filtres, le tri et comment l'ouvrir.
```

## 8. La mise en ligne (facultatif)

```
Initialise un dépôt git, fais un premier commit, puis crée un dépôt GitHub nommé distrilog-relances et pousse le code. Donne-moi le lien du dépôt.
```
