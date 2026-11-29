# Zomato Restaurant Data Analysis

Mini-projet universitaire d’analyse exploratoire des données de restaurants référencés sur Zomato. Le projet s’appuie sur un notebook Python et le fichier de données CSV fourni.

## Objectifs

Explorer les caractéristiques des restaurants et répondre notamment aux questions suivantes :

- Comment les notes et les votes sont-ils distribués ?
- Les notes varient-elles selon la gamme de prix, la cuisine ou la ville ?
- Les restaurants ayant davantage de votes ont-ils tendance à obtenir une note différente ?
- Les réservations de table et la livraison en ligne sont-elles associées aux notes, en tenant compte de la gamme de prix ?

Les résultats sont descriptifs : ils montrent des associations et ne permettent pas d’établir des relations de causalité.

## Fichiers du projet

```text
.
├── mini_projet.ipynb   # Notebook d’analyse
├── zomato.csv          # Données utilisées
└── README.md
```

Le notebook charge le CSV avec le chemin relatif `zomato.csv`.

## Données et préparation

Le fichier contient 9 551 restaurants et 21 colonnes. L’inspection initiale relève 9 valeurs manquantes dans `Cuisines` et aucune ligne dupliquée.

Les opérations de préparation documentées dans le notebook sont :

1. Retirer la colonne `Switch to order menu`.
2. Remplacer les valeurs manquantes de `Cuisines` par `Inconnu`.
3. Pour les analyses de notes, exclure les restaurants dont `Aggregate rating` vaut 0. Le notebook relève 2 148 restaurants non notés (texte `Not rated`, avec au plus 3 votes) et analyse ainsi 7 403 restaurants notés.

Le coût moyen pour deux personnes est exprimé dans 12 devises différentes. Ces montants ne sont donc pas directement comparables ; le notebook ne les normalise pas.

## Analyses réalisées

Le notebook présente des statistiques descriptives et des distributions des notes, des votes et des gammes de prix, puis plusieurs comparaisons :

- **Gamme de prix :** notes moyennes de 3,24 (gamme 1), 3,38 (gamme 2), 3,78 (gamme 3) et 3,89 (gamme 4).
- **Cuisine :** comparaison après séparation des cuisines multiples, limitée aux cuisines représentées par au moins 50 restaurants. La cuisine indienne arrive en tête avec une moyenne de 4,16 sur 66 restaurants.
- **Votes et notes :** corrélation de Spearman de 0,68. La note moyenne est de 2,98 pour les restaurants ayant au plus 10 votes et de 4,13 pour ceux ayant au moins 500 votes.
- **Villes :** comparaison des villes ayant au moins 15 restaurants (80 villes). Les moyennes vont de 3,10 à Ghaziabad à 4,54 à London ; la taille des échantillons doit être prise en compte dans l’interprétation.
- **Réservation et livraison :** comparaison des notes selon la disponibilité de ces services, avec contrôle par gamme de prix. La moyenne générale est de 3,59 avec réservation contre 3,41 sans réservation, mais l’écart n’est pas constant à gamme de prix égale. Ces comparaisons ne démontrent pas d’effet causal.

## Outils

- Python
- Jupyter Notebook
- pandas et NumPy pour la préparation et l’analyse des données
- Matplotlib et Seaborn pour les visualisations
- SciPy pour les analyses statistiques

## Installation et exécution

Depuis la racine du projet, installez les dépendances puis lancez le notebook :

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scipy
jupyter notebook mini_projet.ipynb
```

Ouvrez le notebook dans Jupyter et exécutez ses cellules. Vérifiez que `zomato.csv` reste dans le même dossier que le notebook afin que son chemin relatif soit résolu.
