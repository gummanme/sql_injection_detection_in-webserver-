# SQL Injection Detection for a Web Server

A learning project that records login requests sent to a Flask web server, so that SQL injection attempts can be reviewed and used as training data for a classifier.

> **Demo only. Do not expose this to a network.** `ALLOW_ANY_LOGIN = True` in `app.py` gives every visitor an admin session, the demo admin passwords are written in the source, and submitted request bodies (including passwords) are saved to CSV files.

## What it does

- `app.py`: Flask login page and admin dashboard. Each login request is saved to `http_requests.csv` and `login_dataset.csv`.
- `train_model.py`: trains a Random Forest on features of the request body (length, special characters, SQL keywords, path traversal, slashes).
- `app_streamlit.py`: Streamlit interface for classifying requests with the trained model.
- `generated_login_dataset.py`: generates the training dataset.

## Current limitation

The web app does not yet use the trained model to label requests. `app.py` loads it, but marks a request `good` only when the credentials equal the demo admin login, and `bad` otherwise. Connecting the model to `/api/login` is the next step.

## Run it

```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py                 # http://localhost:5000
streamlit run app_streamlit.py
python train_model.py         # retrain the model
```

On Windows, `run.bat` offers the same actions once `venv` exists.

Older setup notes are in [`docs/`](docs/); some may be out of date.
