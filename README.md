# 🛒 OTTO – Multi-Objective Recommender System

Système de recommandation pour la compétition Kaggle
[**OTTO – Multi-Objective Recommender System**](https://www.kaggle.com/competitions/otto-recommender-system),
basé sur des **matrices de co-visitation**.

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Kaggle](https://img.shields.io/badge/Kaggle-OTTO-20BEFF)
![Score](https://img.shields.io/badge/Score%20priv%C3%A9-0.5582-brightgreen)

---

## 📑 Table des matières

1. [Contexte du projet](#-1-contexte-du-projet)
2. [Le problème à résoudre](#-2-le-problème-à-résoudre)
3. [Les données](#-3-les-données)
4. [La métrique d'évaluation](#-4-la-métrique-dévaluation)
5. [La méthode : co-visitation](#-5-la-méthode--co-visitation)
6. [Structure du dépôt](#-6-structure-du-dépôt)
7. [Installation et prérequis](#-7-installation-et-prérequis)
8. [Utilisation](#-8-utilisation)
9. [Résultats](#-9-résultats)
10. [Limites](#-10-limites)
11. [Pistes d'amélioration](#-11-pistes-damélioration)
12. [Problèmes fréquents](#-12-problèmes-fréquents)
13. [Références](#-13-références)
14. [Données et licence](#-14-données-et-licence)

---

## 🎯 1. Contexte du projet

OTTO est le plus grand site e-commerce allemand : plus de 10 millions de produits
de plus de 19 000 marques. Avec un catalogue aussi vaste, un client peut vite
se perdre. Un bon système de recommandation l'aide à trouver rapidement ce qui
l'intéresse.

Ce dépôt contient ma solution à la compétition Kaggle organisée par OTTO.
C'est un **projet d'apprentissage** : l'objectif est de comprendre les systèmes
de recommandation par sessions, de manipuler un jeu de données de grande taille
(plus de 200 millions d'événements) et de produire une soumission valide.

---

## 🧩 2. Le problème à résoudre

Pour chaque **session** d'un utilisateur, on connaît le début de son activité
(produits cliqués, ajoutés au panier, commandés). Il faut **prédire la suite**.

Pour chaque session de test, on produit **3 listes de 20 produits** :

| Liste | Ce qu'on prédit |
|---|---|
| `clicks` | le prochain produit **cliqué** |
| `carts` | les produits qui seront **ajoutés au panier** |
| `orders` | les produits qui seront **commandés** |

On parle de problème **multi-objectifs** car il faut optimiser trois objectifs
en même temps, qui n'ont pas la même importance (voir la métrique).

---

## 📦 3. Les données

Les données sont fournies par la compétition (fichiers `train.jsonl` et
`test.jsonl`). Elles ne sont **pas incluses** dans ce dépôt.

| | Train | Test |
|---|---|---|
| Sessions | ≈ 12,9 millions | ≈ 1,67 million |
| Produits distincts | ≈ 1,86 million | — |
| Événements | ≈ 216 millions | — |

Dans le train : ≈ 194,7 M de clics, ≈ 16,9 M d'ajouts au panier, ≈ 5,1 M de commandes.

**Format d'une session :**

```json
{
  "session": 42,
  "events": [
    {"aid": 0, "ts": 1661200010000, "type": "clicks"},
    {"aid": 1, "ts": 1661200020000, "type": "clicks"},
    {"aid": 2, "ts": 1661200040000, "type": "carts"}
  ]
}
```

| Champ | Signification |
|---|---|
| `session` | identifiant de la session |
| `aid` | identifiant du produit (article) |
| `ts` | date de l'événement (timestamp en millisecondes) |
| `type` | `clicks`, `carts` ou `orders` |

Les sessions de test sont **tronquées** : on voit le début, il faut deviner la suite.
Tous les produits du test apparaissent aussi dans le train.

---

## 📏 4. La métrique d'évaluation

Le score est une moyenne pondérée de trois **Recall@20** :

```
score = 0.10 × R_clics + 0.30 × R_paniers + 0.60 × R_commandes
```

**Recall@20** : parmi les bons produits, quelle proportion apparaît dans
mes 20 propositions ? Exemple : si l'utilisateur commande 4 produits et que 2
sont dans mes 20 propositions, le recall est de 0,5.

- Pour les **clics**, il n'y a qu'un seul bon produit (le prochain clic).
- Pour les **paniers** et **commandes**, le bon résultat est l'ensemble des
  produits concernés dans la suite de la session.
- Les **commandes pèsent 60 %** de la note : c'est la partie la plus importante.

---

## 🧠 5. La méthode : co-visitation

### L'idée

> Si beaucoup d'utilisateurs ont vu le produit **A** et le produit **B** dans la
> même session, alors **B** est une bonne recommandation pour quelqu'un qui
> regarde **A**.

On compte donc, pour chaque produit, avec quels autres produits il est vu,
et on garde les **voisins les plus fréquents**.

### Les trois matrices

| Matrice | Événements utilisés | Fenêtre de temps | Pondération |
|---|---|---|---|
| **Clics** | tous | 24 h | les événements récents comptent plus |
| **Paniers** | tous | 24 h | clic = 1, panier = 6, commande = 3 |
| **Buy2buy** | paniers + commandes | 14 jours | poids égaux |

Pour chaque produit, on garde ses 20 meilleurs voisins. Pour limiter la mémoire,
on ne garde que les **30 derniers événements** de chaque session, et on traite
les sessions par blocs.

### La prédiction pour une session

1. **Score des produits déjà vus** : plus un produit est récent, plus il pèse.
   Un ajout au panier pèse beaucoup plus qu'un simple clic (9 contre 0,5).
2. **Ajout des voisins** : on récupère les voisins des produits vus dans les
   matrices (clics pour la liste `clicks`, paniers + buy2buy pour `carts` et `orders`).
3. **Complétion** : si on n'a pas 20 produits, on complète avec les produits
   les plus populaires.
4. **Sessions longues** (20 produits distincts ou plus) : on se contente de
   classer les produits déjà vus selon leur score.

Les listes `carts` et `orders` sont identiques dans cette version.

---

## 📁 6. Structure du dépôt

```
.
├── otto_covisitation.ipynb   # notebook Kaggle (cellule par cellule, commenté)
├── otto_covisitation.py      # même logique en un seul script structuré
├── README.md                 # ce fichier
└── .gitignore                # exclut les gros fichiers (CSV, données)
```

### Organisation du code (`otto_covisitation.py`)

| Section | Contenu |
|---|---|
| 1. Configuration | chemins, constantes, modes `QUICK` / `MEDIUM` / `FULL` |
| 2. Chargement | `load_jsonl`, `load_data` |
| 3. Co-visitation | `build_covisit` et fonctions d'aide |
| 4. Recommandeur | classe `Recommender` (`fit`, `predict_clicks`, `predict_buys`) |
| 5. Soumission | `make_submission`, `check_submission` |
| 6. Point d'entrée | `run()` et `main()` (ligne de commande) |

---

## ⚙️ 7. Installation et prérequis

**Bibliothèques :** `numpy` et `pandas` (déjà installées dans les notebooks Kaggle).

**Python :** 3.9 ou plus.

```bash
pip install numpy pandas
```

**Matériel :** aucun GPU n'est nécessaire. Le code utilise uniquement pandas.
La mémoire est le point sensible : voir les modes ci-dessous.

---

## 🚀 8. Utilisation

### Option A : dans Kaggle (recommandé)

1. Rejoins la compétition : https://www.kaggle.com/competitions/otto-recommender-system
2. Crée un notebook depuis l'onglet **Code → New Notebook** de la compétition,
   puis importe `otto_covisitation.ipynb` (**File → Import Notebook**).
3. Vérifie que les données de la compétition apparaissent dans le panneau **Input**.
4. Lance **Run All** avec `MODE = "QUICK"`.
5. Pour soumettre : **Save Version → Save & Run All (Commit)**, choisis
   **Run without an accelerator**, puis onglet **Output → Submit to Competition**.

### Option B : en ligne de commande

```bash
python otto_covisitation.py --mode QUICK
python otto_covisitation.py --mode MEDIUM --parts 4
python otto_covisitation.py --mode FULL --input /chemin/vers/donnees --output submission.csv
```

| Option | Rôle |
|---|---|
| `--mode` | `QUICK`, `MEDIUM` ou `FULL` |
| `--input` | dossier contenant `train.jsonl` et `test.jsonl` |
| `--output` | chemin du fichier CSV produit |
| `--parts` | découpage mémoire (plus grand = moins de RAM, plus lent) |
| `--train-sessions` | nombre de sessions de train à utiliser |

### Les trois modes

| Mode | Sessions de train | Parts | Usage |
|---|---|---|---|
| `QUICK` | 1 million | 1 | test rapide (c'est le mode de mon score) |
| `MEDIUM` | 5 millions | 2 | meilleur score attendu |
| `FULL` | tout le train | 4 | long et gourmand en mémoire |

### Format du fichier produit

`submission.csv` contient deux colonnes, 3 lignes par session de test :

```
session_type,labels
12899779_clicks,59625 1460571 108125 ...
12899779_carts,...
12899779_orders,...
```

Le script vérifie automatiquement le format (nombre de lignes, 20 produits au maximum).

---

## 📊 9. Résultats

Soumission faite en mode **QUICK** (1 million de sessions de train) :

| Score privé | Score public |
|---|---|
| **0,55820** | **0,55779** |

- La soumission a été faite **après la date limite** de la compétition (*late
  submission*) : elle donne un score pour s'évaluer, mais ne compte pas dans le
  classement officiel et ne donne pas de médaille.
- Les scores privé et public sont très proches, ce qui suggère que la méthode
  généralise bien.
- Je n'ai pas encore testé `MEDIUM` ni `FULL`.

---

## ⚠️ 10. Limites

- **Pas de validation locale** : le score n'est connu qu'après soumission.
- **Échantillon du train** : en mode `QUICK`, seul 1 million de sessions sur
  12,9 millions est utilisé pour construire les matrices.
- **Paniers = commandes** : les deux listes sont identiques, alors que les
  produits mis au panier et ceux commandés ne sont pas exactement les mêmes.
- **Paramètres choisis à la main** (poids, fenêtres de temps, nombre de voisins),
  sans optimisation systématique.
- **Vitesse** : pandas et des boucles Python rendent le mode `FULL` lent.
- **Pas d'apprentissage supervisé** : aucun modèle n'apprend à classer les candidats.

---

## 🔭 11. Pistes d'amélioration

| Idée | Difficulté | Intérêt |
|---|---|---|
| Valider en local (découpage temporel train/validation) pour tester sans soumettre | Facile | Indispensable pour itérer vite |
| Utiliser plus de données (`MEDIUM`, `FULL`) | Facile | Plus de produits couverts |
| Régler les poids, fenêtres de temps et `top_k` | Facile | Gain modéré |
| Séparer les prédictions `carts` et `orders` | Facile | Gain probable |
| Ajouter des candidats **Word2Vec** (sessions comme des phrases) | Moyenne | Candidats plus variés |
| **Reranking** avec LightGBM/XGBoost : générer ~100 candidats par session puis les classer avec un modèle | Difficile | Approche des meilleures solutions |
| Accélérer avec GPU (RAPIDS cuDF) | Difficile | Calcul bien plus rapide |

---

## 📚 12. Problèmes fréquents

| Message / symptôme | Cause probable | Solution |
|---|---|---|
| `FileNotFoundError` sur `/kaggle/input/...` | données non ajoutées, ou chemin différent | Ajoute la compétition dans **Input** et vérifie avec `os.listdir('/kaggle/input')`. Sur Kaggle, le chemin peut être `/kaggle/input/competitions/otto-recommender-system` |
| `NameError: name 'xxx' is not defined` | cellules lancées dans le désordre | Exécute les cellules de haut en bas |
| Notebook qui plante ou redémarre (mémoire) | trop de données | Augmente `--parts`, diminue `train_sessions` ou `chunk_sessions` |
| Commit très long à démarrer | accélérateur GPU choisi | Choisis **Run without an accelerator** |
| `submission.csv` refusé | mauvais format | Relance le script, la vérification de format indique le problème |

---

## 🔗 13. Références

- Page de la compétition : https://www.kaggle.com/competitions/otto-recommender-system
- Jeu de données OTTO et script d'évaluation : https://github.com/otto-de/recsys-dataset
- Tutoriel NVIDIA sur les matrices de co-visitation : https://developer.nvidia.com/blog/?p=86997
- Article OTTO sur le multi-objectif (MultiTRON) : https://arxiv.org/abs/2407.16828
- Exemple de solution complète avec génération de candidats et reranking : https://github.com/Fedorov-Artem/kaggle_OTTO

---

## 📄 14. Données et licence

- Les **données OTTO ne sont pas redistribuées** ici. Télécharge-les depuis la
  page de la compétition et respecte son règlement (onglet **Rules**).
- Vérifie la licence du jeu de données sur https://github.com/otto-de/recsys-dataset
  avant tout autre usage que la participation à la compétition.
- Le code de ce dépôt est destiné à l'apprentissage. Ajoute un fichier `LICENSE`
  de ton choix (par exemple MIT) si tu souhaites le partager officiellement.

---

## 👤 Auteur

**Ton nom** – [GitHub](https://github.com/TON_NOM) – [Kaggle](https://www.kaggle.com/TON_NOM)

*N'hésite pas à ouvrir une issue pour toute question ou suggestion.*
