# Hospital Service Performance Dashboard — Render package

This package contains the original Jupyter notebook and the original uploaded CSV, plus a web-app entry point and Render deployment configuration.

## Files
- `app.py` — Dash web application entry point (adapted from the notebook).
- `Hospital_Service_Performance_original.ipynb` — original notebook preserved.
- `hospital_data_clean_original.csv` and `hospital_data_clean(1).csv` — uploaded CSV preserved under original/backup names.
- `hospital_data_clean.csv` — deployment copy with the filename expected by the original app.
- `requirements.txt` — Python dependencies.
- `render.yaml` — Render Blueprint configuration.

## Deploy on Render
1. Extract this ZIP or push its contents to a GitHub repository.
2. In Render, choose **New + → Blueprint** and connect the repository containing `render.yaml`.
3. Accept the detected service and deploy. Alternatively create a **Web Service** with:
   - Build command: `pip install -r requirements.txt`
   - Start command: `gunicorn app:server`
4. Open the public URL Render provides after deployment.

## Run locally
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python app.py
```
Then open `http://127.0.0.1:8050`.

## Data note
The dashboard loads `hospital_data_clean.csv` from the project root. Keep this file beside `app.py`. The original uploaded CSV is also retained as `hospital_data_clean_original.csv`.
