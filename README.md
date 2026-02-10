# Fantasy Premier League ML Model⚽

This repository contains code and data for training machine learning models to
predict expected Fantasy Premier League points for players. The README below
is organised for easy reading on GitHub and contains plain-text structure
information for the project's files and usage.

###  📖Project structure :
- data/ - raw and processed data
   - data/raw/ - cached FPL API JSON responses (bootstrap, fixtures, player summaries)
   - data/processed/ - processed CSVs used for modeling and predictions
- notebooks/ - Jupyter notebooks for exploration and analysis
- src/ - source modules
   - src/data_collection.py - functions to fetch and cache FPL API data
   - src/preprocessing.py - cleaning and feature engineering logic
   - src/model_training.py - model training, evaluation and persistence
   - src/gameweek_dataset.py - build GW-level dataset from cached summaries
   - src/gw_model_training.py - GW-level training and prediction routines
   - src/utils.py - helper utilities for IO and serialization
- scripts/ - helper scripts (save/export/present predictions)
- models/ - saved model artifacts (pickle files)
- requirements.txt - Python dependencies

## 🛡️Quick installation (Windows / macOS / Linux):
1. Clone the repo
2. Create and activate a virtual environment
    - Windows: python -m venv venv  then  venv\Scripts\activate
    - macOS/Linux: python -m venv venv  then  source venv/bin/activate
3. Install dependencies:
    pip install -r requirements.txt

## Common usage examples (Python):
- Collect FPL data and cache raw JSONs:
   from src.data_collection import fetch_fpl_data
   fetch_fpl_data()

- Build the gameweek dataset (uses cached player summaries):
   from src.gameweek_dataset import build_gameweek_dataset
   build_gameweek_dataset()

- Train or re-train the GW model:
   from src.gw_model_training import train_gw_models
   train_gw_models()

- Load saved GW model and predict top players:
   from src.gw_model_training import load_gw_model, predict_next_gw
   model = load_gw_model('models/gw_best_model.pkl')
   preds = predict_next_gw(model)

## Files of interest:
- data/processed/gameweek_dataset.csv - primary GW-level dataset
- data/processed/top_predictions_gw.csv - full GW predictions (top N saved)
- data/processed/top_predictions_gw.xlsx - Excel export of predictions
- data/processed/top_predictions_gw_trimmed.csv - trimmed top-60 CSV
- models/gw_best_model.pkl - saved GW model chosen by RMSE

## Features and modeling notes (summary):
- Input features include per-GW stats (minutes, goals, assists, bps), lag features
   (previous GW points, rolling averages), and derived indices (influence, threat, ict).
- Modeling approach for GW-level predictions uses a temporal train/test split
   (train on earlier rounds, test on the latest round) and compares several
   regressors (LinearRegression, RandomForest, LightGBM).


## 💻Data source:
Fantasy Premier League Official API: https://fantasy.premierleague.com/api/
