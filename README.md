# Analyse des scores SAT des écoles publiques de New York

![New York City schoolbus](schoolbus.jpg)

Photo by [Jannis Lucas](https://unsplash.com/@jannis_lucas) on [Unsplash](https://unsplash.com).

Projet DataCamp analysant les résultats du SAT (Scholastic Assessment Test)
dans les lycées publics de New York City (NYC). Le SAT évalue les élèves sur
trois sections — lecture, mathématiques et écriture — chacune notée sur
800 points.

## Objectifs

Le projet répond à trois questions clés sur les performances au SAT dans les
lycées publics de NYC :

1. Quelles écoles obtiennent les meilleurs résultats en mathématiques
   (au moins 80 % du score maximal) ?
2. Quelles sont les 10 meilleures écoles selon le score SAT combiné
   (maths + lecture + écriture) ?
3. Quel arrondissement (borough) présente l'écart-type le plus élevé pour
   le score SAT combiné ?

## Outils

- Python
- pandas

## Résultats

| Variable | Contenu |
|---|---|
| `best_math_schools` | Écoles avec ≥ 80 % du score max en maths, triées par score décroissant |
| `top_10_schools` | Top 10 des écoles selon le score SAT total |
| `largest_std_dev` | Arrondissement avec la plus grande variabilité des scores SAT |

## Données

Source : `schools.csv` (fourni par DataCamp), contenant les scores moyens en
maths, lecture et écriture pour les lycées publics de NYC, ainsi que leur
arrondissement.

## Fichier

- `notebook.ipynb` — notebook Jupyter contenant l'analyse complète
