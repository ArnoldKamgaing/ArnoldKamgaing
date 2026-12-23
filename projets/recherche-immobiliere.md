# Recherche sémantique de logements et prédiction des loyers au Canada

**Arnold Ulrich Kamgaing Koudjou — UQTR, science des données (2026)**

Application web associant recherche vectorielle, gestion de données et apprentissage automatique sur des annonces immobilières canadiennes.

## Résumé des résultats

| Indicateur | Résultat documenté |
|---|---:|
| Observations retenues pour la régression | 25 544 |
| Identifiants distincts d'annonces | 9 614 |
| Dimensions des embeddings | 384 |
| Nombre maximal de résultats de recherche | 5 |
| Meilleure MAE sur le test (XGBoost) | 363,37 CAD |
| Diminution de la MAE par rapport au loyer médian de référence | ≈ 47,5 % |

## 1. Architecture

```mermaid
flowchart TD
    A[Interface Web] --> B[API Node.js / Express]
    B --> C[Encodage de la requête]
    C --> D[MongoDB Atlas Vector Search]
    D --> E[Résultats classés et filtrés]
    E --> A
    B --> F[Gestion des annonces et embeddings]
    F --> D
    D --> G[Export de données]
    G --> H[Prétraitement Python]
    H --> I[Random Forest / XGBoost / MLP]
    I --> J[Comparaison MAE et RMSE]
```

### Recherche vectorielle

- Encodage de la requête en langage naturel en un vecteur de 384 dimensions.
- Comparaison des embeddings dans MongoDB Atlas avec la similarité cosinus et un filtre provincial.
- Affichage des cinq premiers résultats au maximum avec scores et caractéristiques.
- Seuil minimal de pertinence de 0,60 dans les essais documentés.
- Création, consultation, modification et suppression d'annonces ; recalcul de la description et du vecteur lors des changements de données.

Exemples d'essais du projet :

| Requête | Premier score affiché |
|---|---:|
| quebec | 0,8128 |
| appartement une chambre Quebec | 0,9126 |
| Je cherche un appartement avec une chambre au Québec | 0,9310 |
| chocolat (hors sujet, avant filtrage) | 0,5449 |

Le seuil de 0,60 a éliminé les résultats de l'essai hors sujet. Les scores ne sont pas des probabilités de pertinence, et une contrainte exacte (ex. nombre de chambres) nécessite un filtre explicite.

## 2. Modélisation et qualité des données

Objectif : estimer le loyer mensuel à partir du type, de la ville, de la province, du nombre de chambres et de salles de bains.

- Exclusion des 227 loyers nuls ou négatifs parmi 25 771 observations avec prix numérique.
- Exclusion des descriptions et embeddings des variables explicatives afin de limiter les fuites de cible.
- Séparation par identifiant d'annonce pour éviter qu'une même annonce apparaisse dans différents ensembles.
- Encodage des catégories et imputation médiane des valeurs numériques manquantes, transformations ajustées sur l'entraînement.
- Sélection des réglages avec la validation et comparaison finale sur le même test.

| Ensemble | Observations | Part |
|---|---:|---:|
| Entraînement | 17 891 | 70,04 % |
| Validation | 3 879 | 15,19 % |
| Test | 3 774 | 14,77 % |

## 3. Comparaison des modèles

Les résultats suivants proviennent du rapport final du projet, et les erreurs sont exprimées en dollars canadiens par mois.

| Modèle | MAE de test | RMSE de test |
|---|---:|---:|
| Référence : médiane d'entraînement | 691,87 | — |
| Random Forest | 382,08 | 982,41 |
| **XGBoost** | **363,37** | **959,45** |
| Réseau de neurones MLP | 371,46 | 964,70 |

XGBoost présente les erreurs les plus faibles sur ce test. Cependant, la différence de MAE entre le réseau neuronal et XGBoost (8,09 CAD) n'est pas statistiquement établie : l'intervalle de confiance à 95 % du gain du réseau par rapport à XGBoost est de −20,90 à 4,63 CAD.

L'étude utilise un bootstrap apparié par groupes d'annonces (5 000 tirages). La comparaison au modèle de référence montre des gains pour les trois modèles.

## 4. Bilan technique

- **Développement :** JavaScript, HTML/CSS, Node.js, Express, API REST.
- **Données :** MongoDB Atlas, index vectoriel, embeddings, similarité cosinus.
- **ML :** Python, scikit-learn, XGBoost, régression et évaluation.
- **Rigueur :** prévention des fuites de données, séparation par groupes, comparaison statistique et analyse des limites.

## 5. Limites et pistes d'amélioration

- Tester des filtres numériques stricts en complément de la recherche sémantique.
- Examiner les erreurs élevées et la généralisation à de nouvelles périodes.
- Évaluer un arrêt anticipé du réseau de neurones sur la validation.
- Les résultats de prédiction sont présentés dans l'interface ; le rapport ne décrit pas une estimation individuelle en temps réel.

## 6. Disponibilité

Cette étude de cas synthétise un projet universitaire à partir de ses résultats documentés. Le [dépôt public du projet](https://github.com/ArnoldKamgaing/Canada-Housing-Data-Science) contient le code nettoyé, la documentation et les graphiques. Les données brutes et les identifiants de connexion ne sont pas publiés. Les résultats sont ceux de l'expérience du projet, non des résultats réexécutés lors de la rédaction de cette page.

[Retour aux projets](../PROJETS.md) · [Profil GitHub](../README.md)
