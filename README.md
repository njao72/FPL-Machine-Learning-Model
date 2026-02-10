# Fantasy Premier League ML Model

A machine learning model to predict expected points (xPoints) for Fantasy Premier League players.

## Project Structure

```
├── data/                      # Data storage
│   ├── raw/                   # Raw data from FPL API
│   └── processed/             # Processed data for modeling
├── notebooks/                 # Jupyter notebooks for exploration
├── src/
│   ├── data_collection.py     # Fetch data from FPL API
│   ├── preprocessing.py       # Data cleaning and feature engineering
│   ├── model_training.py      # Model training and evaluation
│   └── utils.py               # Helper functions
├── models/                    # Trained models
├── requirements.txt           # Python dependencies
└── README.md
```

## Installation

1. Clone the repository
2. Create a virtual environment:
   ```bash
   python -m venv venv
   ```
3. Activate the environment:
   - Windows: `venv\Scripts\activate`
   - macOS/Linux: `source venv/bin/activate`
4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### 1. Collect Data
```python
from src.data_collection import fetch_fpl_data
fetch_fpl_data()
```

### 2. Preprocess Data
```python
from src.preprocessing import prepare_training_data
X_train, X_test, y_train, y_test = prepare_training_data()
```

### 3. Train Model
```python
from src.model_training import train_model
model = train_model(X_train, y_train)
```

### 4. Make Predictions
```python
predictions = model.predict(X_test)
```

## Features Used

- Player performance stats (goals, assists, appearances)
- Form metrics
- Team strength indicators
- Fixture difficulty ratings
- Positional multipliers

## Model Options

- Linear Regression (baseline)
- Random Forest
- Gradient Boosting (XGBoost, LightGBM)
- Neural Networks (optional)

## Next Steps

1. Run `notebooks/exploration.ipynb` to explore the data
2. Check `src/data_collection.py` to understand data sources
3. Modify feature engineering in `src/preprocessing.py` as needed
4. Train models in `src/model_training.py`

## Data Source

Fantasy Premier League Official API: https://fantasy.premierleague.com/api/
