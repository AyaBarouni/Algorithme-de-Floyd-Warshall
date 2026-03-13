# Algorithme de Floyd-Warshall - Recherche des chemins les plus courts

Projet réalisé dans le cadre du cours **SM501 – Théorie des graphes, automates finis et expressions rationnelles** (2025-2026) – Département de Mathématiques, EFREI Paris.

Réalisé par : **Aya BAROUNI**, **Maëlle EL HAYEK**, **Sara BENHAMMADI**, **Myriam HAJI**, **Kevin JIANG**

---

## Contexte

Dans un réseau (routier, informatique, hospitalier, etc.) on cherche souvent le chemin le plus court entre deux points. Dijkstra résout ce problème depuis une source unique. Mais que faire quand on veut connaître les distances minimales entre tous les couples de sommets simultanément ?

C'est exactement ce que résout **Floyd-Warshall** : en une seule exécution, il calcule l'ensemble des plus courts chemins d'un graphe orienté et valué. L'algorithme est basé sur celui de Warshall, initialement conçu pour calculer la fermeture transitive d'un graphe, et adapté pour conserver, parmi tous les chemins reliant deux sommets, celui de valeur minimale.

Ce projet étant hors programme, il implique un travail de recherche autonome pour comprendre et implémenter l'algorithme en C.

---

## Principe

L'idée est simple, pour chaque sommet intermédiaire `k`, on se demande : est-ce que passer par `k` permet d'aller plus vite de `i` à `j` ?

```
si distance(i → k) + distance(k → j) < distance(i → j)
    alors on met à jour : distance(i → j) = distance(i → k) + distance(k → j)
```

On répète cette vérification pour tous les sommets `k`, dans l'ordre. À chaque étape, les distances s'affinent progressivement jusqu'à obtenir les chemins optimaux.

L'algorithme maintient deux matrices à chaque étape :

| Matrice | Rôle |
|---|---|
| `L` | Distance minimale connue entre chaque paire de sommets |
| `P` | Prédécesseur de chaque sommet sur le chemin optimal - permet de reconstruire les chemins |

---

## Un exemple concret

Prenons un graphe à 3 sommets :

| | 0 | 1 | 2 |
|---|---|---|---|
| **0** | 0 | 3 | INF |
| **1** | INF | 0 | 2 |
| **2** | INF | INF | 0 |

À l'étape `k = 1`, on découvre qu'on peut aller de `0` à `2` en passant par `1` : `3 + 2 = 5 < INF`. La matrice L est mise à jour.

C'est la force de l'algorithme : il explore systématiquement tous les détours possibles et ne garde que les meilleurs.

---

## Cycles absorbants

Un cycle absorbant est un cycle dont la somme des poids est négative. Il rend le problème insoluble : en parcourant ce cycle indéfiniment, le coût tend vers −∞ et il n'existe plus de "plus court chemin".

Le programme les détecte automatiquement en inspectant la diagonale de L après exécution : si `L[i][i] < 0`, un cycle absorbant existe et l'utilisateur est averti.

---

## Fonctionnement du programme

1. L'utilisateur choisit un graphe parmi 13 graphes de test (+ 1 simulation réseau hospitalier)
2. Le graphe est chargé depuis un fichier texte et stocké entièrement en mémoire
3. La matrice d'adjacence initiale est affichée
4. Floyd-Warshall s'exécute : les matrices L et P sont affichées avant et après chaque étape `k`
5. Tous les chemins minimaux sont reconstruits et affichés pour chaque paire `(i, j)`
6. Les cycles absorbants sont détectés et signalés

---

## Utilisation

```bash
gcc Floyd_Warshall.c -o floyd
./floyd
```

```
Choisissez un graphe parmi les graphes allant de 1 a 13 ou 14 pour la simulation :
> 2

Nombre de sommets : 4
Nombre d'arcs : 6

-----------------------------
Etape k = 0

Matrice L avant mise a jour :
       0      INF        3      INF
     INF        0      INF        2
...

Tous les chemins minimaux
=========================

De 0 vers 1 : Cout = 5 | Chemin: 0 -> 2 -> 1
De 0 vers 2 : Cout = 3 | Chemin: 0 -> 2
...
```

---

## Fichiers du projet

| Fichier | Description |
|---|---|
| `Floyd_Warshall.c` | Code source C |
| `Graphes/` | 13 graphes de test + simulation réseau hospitalier (.txt) |
| `traces_execution.txt` | Sorties du programme sur les graphes de test |
| `CompteRendu.pdf` | Rapport du projet |

---

## Ce que j'ai appris

- **Implémenter Floyd-Warshall en C** : comprendre que ce n'est pas juste une triple boucle, c'est de la programmation dynamique où chaque étape `k` raffine progressivement toutes les distances en considérant un nouveau sommet intermédiaire. L'ordre des étapes est fondamental : inverser `i`, `j` et `k` donne un algorithme incorrect.

- **Lire un graphe depuis un fichier texte** : charger une structure complexe en mémoire, puis travailler exclusivement avec cette représentation sans jamais rouvrir le fichier, une contrainte qui force à bien concevoir ses structures dès le départ.

- **Gérer la mémoire dynamique en C** : allouer et libérer des matrices de pointeurs avec `malloc` et `free`. En C, chaque allocation est une responsabilité : un oubli de `free` est une fuite mémoire silencieuse qui ne génère aucune erreur visible.

- **Reconstruire les chemins via la matrice P** : P ne stocke pas le chemin directement, mais le prédécesseur de chaque sommet. Il faut remonter la chaîne de prédécesseurs pour reconstruire le chemin complet, et gérer proprement les cas particuliers comme les cycles négatifs qui peuvent provoquer des boucles infinies.

- **Détecter les cycles absorbants** : comprendre pourquoi un cycle de poids négatif rend le problème mathématiquement insoluble, et comment la diagonale de L permet de les identifier sans calcul supplémentaire.

---

*Projet réalisé dans le cadre de la formation Ingénieur – EFREI Paris, 2025-2026.*