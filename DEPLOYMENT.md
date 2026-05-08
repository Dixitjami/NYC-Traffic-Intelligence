# Deployment Guide

This repository can be deployed in two practical modes.

## Recommended: app-only dashboard deploy

Use this for Streamlit Community Cloud, Render, Railway, or any Python web host.
The raw taxi parquet files and intermediate monthly feature files are large, so
the deploy package includes only the small runtime artifacts used by the app:

- `data/processed/viz_data_precomputed.parquet`
- `data/raw/taxi_zone_centroids.csv`
- `models/model.pkl`
- `models/scaler.pkl`
- `outputs/metrics.json`
- `outputs/*.png`

Entrypoint:

```text
app/app.py
```

Local smoke test:

```powershell
python -m streamlit run app/app.py
```

Render-style start command:

```bash
streamlit run app/app.py --server.address=0.0.0.0 --server.port=$PORT --server.headless=true --browser.gatherUsageStats=false
```

## Full pipeline rebuild

Use this on a machine or container with enough disk and memory for the raw TLC
files. This regenerates processed data, model artifacts, metrics, and charts.

```powershell
python main.py
python -m streamlit run app/app.py
```

The raw/intermediate files stay ignored by git. If a production host must
rebuild the pipeline, use persistent storage mounted at `data/`, `models/`, and
`outputs/`.

## Streamlit Community Cloud

1. Push the repository to GitHub.
2. Create a new app from the repository.
3. Set the entrypoint file to `app/app.py`.
4. Keep `requirements.txt` at the repository root.
5. Select Python 3.11 or 3.12 in advanced settings.

Community Cloud runs from the repository root, so the app paths are already set
up for that layout.

## Docker

If Docker is installed:

```bash
docker build -t traffic-congestion .
docker run --rm -p 8501:8501 traffic-congestion
```

For a full pipeline container run with host-mounted data:

```bash
docker compose run --rm app python main.py
docker compose up --build
```
