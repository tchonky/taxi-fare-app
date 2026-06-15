# Taxi Fare App

A machine learning project that predicts NYC taxi fares, built during Le Wagon Data Science bootcamp.

## Structure

- `frontend/` — Web interface (HTML/CSS/JS)
- `model/` — TaxiFareModel Python package (data loading, preprocessing, training)
- `api/` — FastAPI backend serving predictions
- `notebooks/` — Exploration and API usage examples

## Stack

- Python, scikit-learn, pandas
- FastAPI
- Vanilla JS frontend

## Usage

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the API:

```bash
uvicorn api.fast:app --reload
```
