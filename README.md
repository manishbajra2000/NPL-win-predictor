# NPL Win Predictor

A simple Streamlit app that estimates the win probability for a team chasing a target in a 20-over Nepal Premier League (NPL) match. Enter the batting and bowling teams and the current match situation to see the model's estimated chances for both sides.

> The result is a model estimate, not a guarantee of the match outcome.

Demo: https://npl-win-predictor-manish.streamlit.app

## Features

- Select the batting and bowling teams from the eight NPL teams.
- Enter the target, current score, completed overs and balls, and wickets lost.
- View the chasing team's estimated win probability and the defending team's complementary probability.
- Reject invalid or completed-innings situations, such as choosing the same team twice, entering a non-positive target, reaching the target, losing all wickets, or completing 20 overs.

## Requirements

- Python 3.10 or later is recommended.
- The packages listed in `requirements.txt`.
- The trained model pipeline file `pipe.pkl`, which is loaded by the app at startup.

## Run locally

From the project directory, create and activate a virtual environment, install dependencies, and launch Streamlit:

```bash
python -m venv .venv
source .venv/bin/activate        # macOS/Linux
# .venv\Scripts\activate       # Windows PowerShell
python -m pip install -r requirements.txt
streamlit run app.py
```

Streamlit will print a local URL to open in your browser (usually `http://localhost:8501`). Run the command from the project directory so `app.py` can find `pipe.pkl`.

## Using the predictor

1. Choose different batting and bowling teams.
2. Enter the target and current score.
3. Enter completed overs (0–19), completed balls in the current over (0–5), and wickets lost (0–10).
4. Select **Predict Probability**.

The app derives runs remaining, balls remaining, wickets remaining, current run rate, and required run rate, then sends those match-state features to the saved model pipeline. The displayed team probabilities come from the pipeline's `predict_proba` output.

## Project files

- `app.py` — Streamlit user interface and prediction logic.
- `pipe.pkl` — serialized, trained scikit-learn pipeline required at runtime.
- `requirements.txt` — pinned Python package dependencies.
- `NPL-2024.csv`, `NPL-2025.csv`, `NPL-2024-2025-combined.csv`, `NPL matches.csv` — match data files.
- `main-notebook.ipynb`, `merging two tables.ipynb` — notebooks for model/data exploration and preparation.

The CSV files and notebooks are included as project data and development materials; the Streamlit app currently loads `pipe.pkl` for predictions and does not read those files at runtime.

## Notes

- The app expects a 20-over innings and calculates remaining deliveries from overs and balls.
- Predictions depend on the training data and preprocessing encoded in `pipe.pkl`.
- Only use a `pipe.pkl` file from a trusted source; Python pickle files can execute code when loaded.
