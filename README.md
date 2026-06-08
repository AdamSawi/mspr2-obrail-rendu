# MSPR ObRail - Observatoire de la Decarbonation Ferroviaire

Ce projet presente une solution complète de Data Science pour l'analyse et la prediction de l'empreinte carbone ferroviaire en Europe.

## Objectifs du Projet
Le projet repond a deux problematiques majeures :
1. **Regression** : Estimation du CO2 futur (`future_kgco2`) selon des scenarios de transition technologique.
2. **Classification** : Identification du potentiel de **Substitution Avion** pour les trajets ferroviaires (Distance > 300km, Duree < 8h).

## Architecture du Rendu
- `notebooks/` :
  - `00_cadrage_eda.ipynb` : Cadrage metier, scenarios et Analyse Exploratoire des Donnees.
  - `01_modelisation_resultats.ipynb` : Benchmark de modeles (Lineaire, KNN, XGBoost) et selection du champion.
- `models/` : Modeles champions exportes au format `.joblib` (XGBoost).
- `reports/` : Rapports de synthese technique et strategique au format PDF.
- `data/` : Jeu de donnees source `eu_trips_v2.csv`.

## Installation et Utilisation
```bash
# Creation de l'environnement
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Lancement de l'API (Optionnel)
cd "Obrail Api"
uvicorn api:app --reload
```

## Choix Techniques
- **Modele Champion** : XGBoost (Gradient Boosting) pour sa precision superieure (R2 ~ 0.99).
- **Interface** : API REST sous FastAPI avec documentation Swagger interactive (`/docs`).
- **Rapports** : Documents PDF integrant les courbes ROC et l'importance des variables.

## Auteur
Adam S. - Etudiant en Data Science
