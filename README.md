# OTTO – Multi-Objective Recommender System

Solution pour la compétition Kaggle [OTTO](https://www.kaggle.com/competitions/otto-recommender-system).

## Objectif
Prédire, pour chaque session, les 20 produits les plus probables à être
cliqués, ajoutés au panier et commandés.

## Méthode
- 3 matrices de co-visitation (clics, paniers/commandes, buy2buy)
- Score pondéré selon la récence et le type d'événement
- Complétion par les produits populaires

## Résultat
| Score privé | Score public |
|---|---|
| 0.55820 | 0.55779 |

Métrique : 0.10 × R_clics + 0.30 × R_paniers + 0.60 × R_commandes (Recall@20).

## Fichiers
- `otto_covisitation_baseline.ipynb` : notebook complet

## Données
Les données ne sont pas incluses (règlement Kaggle).
Télécharge-les sur la page de la compétition.

## Pistes d'amélioration
Validation locale, Word2Vec, reranking LightGBM.
