# Rainfall Prediction

A Flask machine-learning application that predicts whether it will rain today and tomorrow from weather observations.

## What it demonstrates

- Feature engineering for numeric and categorical weather data
- Two binary classifiers for today's and tomorrow's rain
- A Flask form and JSON prediction endpoint
- Model artifact loading from JSON and pickle files
- A simple browser interface for entering observations

## Run locally

Use Python 3.10+ in a virtual environment, install Flask, NumPy, and the project's remaining dependencies, then run the server from the `weather forecast on aws` directory:

```bash
python -m venv .venv
# activate .venv for your shell
pip install flask numpy scikit-learn
python server.py
```

Open `http://127.0.0.1:8080`.

## API

`POST /predict_rain_tdy_tmrw` accepts the weather form fields used by the UI and returns a JSON prediction. The committed model artifacts are for demonstration and learning purposes.

## Project status

This is a portfolio and learning project. It has not been hardened for production deployment. Before production use, add input schemas, structured error handling, dependency pinning, model validation, tests, and a production WSGI server.
