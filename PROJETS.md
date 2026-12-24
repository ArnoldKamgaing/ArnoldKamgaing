# Projets universitaires | Selected academic projects

Université du Québec à Trois-Rivières (UQTR) — Baccalauréat en informatique, cheminement science des données.

Ce portfolio présente des études de cas de projets universitaires. Certains travaux ont été réalisés en équipe ; les résultats présentés correspondent aux expérimentations du projet, et non à des résultats individuels ou à des performances en production. Les codes sources disponibles sont liés depuis les fiches correspondantes.

## Recherche immobilière et prédiction des prix

[Consulter le code et les graphiques](https://github.com/ArnoldKamgaing/Canada-Housing-Data-Science) · [Étude de cas détaillée](projets/recherche-immobiliere.md)

**Objectif :** rechercher des logements par une requête en langage naturel et étudier la prédiction de leur prix.

- Modélisation des données immobilières dans MongoDB Atlas.
- Encodage des descriptions en vecteurs (embeddings) et recherche selon la similarité cosinus.
- Interface web, API REST, filtres et présentation des scores de similarité.
- Modélisation du prix par régression, séparation entraînement/test et évaluation MAE et RMSE.

**Technologies :** MongoDB Atlas, Python, JavaScript, Node.js, Express, Transformers.

## Optimisation génétique de réseaux neuronaux

[Consulter le notebook et la documentation](https://github.com/ArnoldKamgaing/Genetic-Algorithm-Neural-Network)

**Objectif :** explorer les hyperparamètres d'un MLPClassifier pour reconnaître des chiffres manuscrits (jeu Digits de scikit-learn).

- Séparation des données : 75 % entraînement, 25 % évaluation.
- Sélection, croisement et mutation de configurations sur trois générations.
- Évaluation par accuracy.

| Résultat observé | Valeur |
|---|---:|
| Meilleur score de sélection | 97,78 % |
| Couche cachée | 100 neurones |
| Solveur | Adam |
| Maximum d'itérations | 1 000 |
| Taux d'apprentissage | 0,001 |

**Limite :** le jeu d'évaluation a servi pendant la sélection des hyperparamètres. Il ne s'agit donc pas d'un score sur un test final indépendant. Certaines configurations ont déclenché des avertissements de convergence.

**Technologies :** Python, NumPy, scikit-learn, Matplotlib, Jupyter.

## Analyse et cartographie géospatiales

[Consulter l'étude de cas et les résultats enregistrés](https://github.com/ArnoldKamgaing/Geospatial-Data-Analysis) — données et notebook non publiés.

**Objectif :** exploiter des données géographiques (villes, pays et coordonnées) pour en faciliter l'interprétation.

- Collecte, nettoyage, transformation et structuration.
- Analyse exploratoire des données (EDA), tendances et anomalies spatiales.
- Production de cartes et de graphiques.

**Technologies :** Python, Pandas, GeoPandas, Matplotlib, Jupyter.

## Jeu de la vie neuronal

[Consulter la démonstration indépendante et ses graphiques](https://github.com/ArnoldKamgaing/Neural-Game-of-Life) — préparée pour le portfolio avec assistance de ChatGPT, sans le squelette pédagogique d'origine.

**Objectif :** comparer un automate cellulaire classique et une approche utilisant un réseau neuronal pour estimer le nombre de voisins vivants.

- 100 exemples synthétiques de huit caractéristiques binaires ; séparation entraînement/test de 80/20.
- MLPRegressor à une couche cachée de huit neurones.
- Simulation sur une grille de 100 × 100, en mode standard et en mode neuronal.

| Métrique sur le test synthétique | Valeur |
|---|---:|
| MSE | 0,0203 |
| R² | 0,9884 |

Ces métriques évaluent l'estimation du nombre de voisins, pas la fidélité de toute la simulation.

**Technologies :** Python, NumPy, scikit-learn, Matplotlib, Jupyter.

## Sérialisation et désérialisation JSON

[Consulter la fiche du projet](https://github.com/ArnoldKamgaing/Java-JSON-Serialization) — code non publié dans l'attente de l'autorisation de l'enseignant.

**Objectif :** étudier la conversion d'objets Java en JSON et leur reconstruction, sans bibliothèque JSON externe.

- Introspection et réflexion.
- Annotations personnalisées et métadonnées de champs.
- Traitement des types simples, objets imbriqués et collections.

**Technologies :** Java, programmation orientée objet, réflexion.

## Moteur de jeu de cartes en C#

[Consulter la fiche du projet](https://github.com/ArnoldKamgaing/CSharp-Card-Game-Engine) — code non publié dans l'attente de l'autorisation de l'enseignant.

**Objectif :** simuler des parties de cartes entre joueurs automatisés à l'aide d'une architecture orientée objet et événementielle.

**Technologies :** C#, .NET, LINQ, événements, programmation asynchrone.

## Gestionnaire de mémoire en C

[Consulter l'étude de cas](https://github.com/ArnoldKamgaing/C-Memory-Allocator) — documentation uniquement.

Projet en équipe : allocation de mémoire, fragmentation et mémoire virtuelle. Ma contribution documentée porte sur l'allocateur réel et l'analyse théorique. **12/12 vérifications réussies** après recompilation.

## Serveur multithread en C

[Consulter l'étude de cas](https://github.com/ArnoldKamgaing/C-Multithreaded-File-Server) — documentation uniquement.

Projet en équipe : architecture client-serveur TCP, threads POSIX, synchronisation et file de tâches. Contribution personnelle documentée : lots B, C et E et analyse technique. **8/8 groupes de tests réseau réussis**, ainsi que les tests unitaires exécutés.

## Mini-shell Linux

Projet universitaire de programmation système : création de processus, tâches en arrière-plan et récupération de processus avec waitpid. Cette fiche reste à compléter.


---

[Retour au profil](README.md) · [LinkedIn](https://www.linkedin.com/in/arnold-ulrich-kamgaing-koudjou-b89a03328)
