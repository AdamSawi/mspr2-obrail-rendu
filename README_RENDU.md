# LIVRABLES MSPR 2 - ADAMS - PROJET OBRAIL

Ce dossier contient l'ensemble des livrables pour la validation des Blocs E6.2 (Model Predictive) et E6.4 (MLOps/API).

## 1. Structure du Rendu
- **models/** : Modèles champions exportés au format `.joblib` (XGBoost).
- **notebooks/** : 
  - `00_cadrage_eda.ipynb` : Analyse exploratoire et moteur de simulation.
  - `01_modelisation_resultats.ipynb` : Benchmark détaillé et sélection du champion.
- **production_api/** : Code source de l'API FastAPI et scripts de prédiction (`predict.py`).
- **reports/** :
  - `technical_report.pdf` : Rapport technique détaillé.
  - `Rapport_Final_ObRail.pdf` : Synthèse stratégique.
  - `veille_technique.md` : **NOUVEAU** - Risques, Limites et Biais de l'IA.
  - `benchmark_services_ai.md` : **NOUVEAU** - Comparatif Cloud (AWS, Azure, Google).
  - `benchmark_modeles.md` : **NOUVEAU** - Résumé des performances algorithmiques.
- **data/** : Jeu de données source `eu_trips_v2.csv`.

## 2. Points Forts Techniques
- **Modèle Champion** : XGBoost (R2: 0.99, F1: 0.98).
- **Problématique Avion** : Intégration d'une classification de substitution Avion -> Train.
- **Déploiement** : API REST avec documentation Swagger interactive.

## 3. Installation Rapide
1. Installer les dépendances : `pip install -r requirements.txt`
2. Lancer l'API : `cd production_api && uvicorn api:app --reload`
3. Swagger : `http://localhost:8000/docs`
