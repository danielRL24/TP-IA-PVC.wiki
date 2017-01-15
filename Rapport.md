# Projet "Algorithme Génétique"

Le but de ce projet est d’utiliser les algorithmes génétiques pour résoudre (de manière approchée) le problème du voyageur de commerce.

## 1. Représentation du problème

Une ville est point sur le plan (cordonnées x-y) portant un nom.

Une solution (ou un individu) est une liste de villes. Toutes les villes y figurent une seule fois. Une solution possède une longueur permettant de la comparer à d'autres solutions.

Une population est un ensemble (liste) de solution.

## 2. Stratégie

A chaque itération la population subit une sélection qui la diminuera de moitié. Le repeuplement se fait avec une mutation et un croisement. La mutation crée un nouvel élément sans altérer le membre muté afin d'éviter une dégradation.

La taille de la population a été établie à 480, car elle donnait des assez bons résultats aux tests. Elle est peut-être moins efficace en cas de nombre élevée de ville. Elle aurait pu varier selon le nombre de ville, mais une fonction de ce type est difficile à trouver

Si une stagnation trop prolongée est détectée (le meilleur n'est pas dépassé pendant 10'000 itérations), le script s'arrête.

## 3. Description de fonctions

### 3.1. Sélection

La fonction de sélection commence tout d'abord par trier les individus de la population selon leurs distances de parcours. Une fois la population triée, on élimine les plus mauvais pour ne garde que la moitié contenant les meilleures solutions. Les individus supprimés seront remplacés plus tard par les solutions résultantes des fonctions de croisement et de mutation.

### 3.2. Croisement

La fonction de croisement reçoit en paramètre 4 éléments :

1. Un premier individu
2. Un deuxième individu
3. Une borne inférieure (premier point de croisement)
4. Une borne supérieure (deuxième point de croisement)

Le croisement de deux individus est basé sur le croisement en deux points, mais avec des villes. Grâce à la borne inférieure et la borne supérieure, on délimite la zone d'échange. Les villes de la 1ère solution qui se trouvent dans la zone d'échange de la 2ème solution sont supprimées. 

En commençant à la droite de la zone d’échange (2ème point de croisement) et on tasse les villes restantes en dehors de la zone d'échange en "oubliant" les cases vides. Une fois que les cases vides de la 1ère solution sont dans la zone d'échange, on place les villes se trouvant dans la zone d'échange la 2ème solution dans la zone de la 1ère.

Lors de l'entassement, on effectue un premier parcours de la 1er individu en stockant dans une file les villes rencontrées. Ensuite, un deuxième parcours est effectué pour placer les villes au bon endroit (hors de la zone d'échange). La file permet de garder l'ordre des villes (FIFO).

### 3.3. Mutation

La mutation sélectionne aléatoirement deux villes d'une solution puis les échange créant ainsi une nouvelle solution. Cette solution est ensuite additionnée à la population.
