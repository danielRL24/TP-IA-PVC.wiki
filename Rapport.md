# Projet "Algorithme Génétique"

Le but de ce projet est d’utiliser les algorithmes génétiques pour résoudre (de manière approchée) le problème du voyageur de commerce.

## Représentation du problème

Une ville est point sur le plan (cordonnées x-y) portant un nom.

Une solution (ou un individu) est une liste de villes. Toutes les villes y figurent une seule fois. Une solution possède une longueur permettant de la comparer à d'autres solutions.

Une population est un ensemble (liste) de solution.

## Sélection

## Croisement

La fonction de croisement reçoit en paramètre 4 éléments

1. Un premier individu
2. Un deuxième individu
3. Une borne inférieure (premier point de croisement)
4. Une borne supérieure (deuxième point de croisement)

Le croisement de deux individus est basé sur le croisement en deux points, mais avec des villes. Grâce à la borne inférieure et la borne supérieure, on délimite la zone d'échange. Les villes de la 1ère solution qui se trouvent dans la zone d'échange de la 2ème solution sont supprimées. 

En commençant à la droite de la zone d’échange (2ème point de croisement) et on tasse les villes restantes en dehors de la zone d'échange en "oubliant" les cases vides. Une fois que les cases vides de la 1ère solution sont dans la zone d'échange, on place les villes se trouvant dans la zone d'échange la 2ème solution dans la zone de la 1ère.

Lors de l'entassement, on effectue un premier parcours de la 1er individu en stockant dans une pile pour les villes. Ensuite, un deuxième parcours est effectué pour placer les villes au bon endroit (hors de la zone d'échange). La pile permet de garder l'ordre des villes (FIFO).

En effectue les opérations précédente en inversant les solutions (1ère solution devient la 2ème et vice-versa).

## Mutation

La mutation sélectionne aléatoirement deux villes d'une solution puis les échange créant ainsi une nouvelle solution. Cette solution est ensuite additionnée à la population.

## Strategie

A chaque itération la population subit une sélection qui la diminuera de moitié. Le repeuplement se fait avec une mutation et un croisement. La mutation crée un nouvel élément sans altérer le membre muté afin d'éviter une dégradation.

Si une stagnation trop prolongée est détectée (le meilleur n'est pas dépassé pendant 10'000 itérations) le script s'arrête 