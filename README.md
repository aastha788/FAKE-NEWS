# Fake News Detection Web Application (AI + Full Stack)

A professional project for classifying news as FAKE or REAL with confidence score, explainability, URL extraction, multilingual support (English + Hindi), and history dashboard.

## Core Capabilities

- Input by pasted text or article URL
- Output verdict: FAKE or REAL
- Confidence percentage + fake/real probability split
- Suspicious/influential word highlighting
- Basic explanation for why prediction was made
- Search history and dashboard charts
- Optional MySQL support (SQLite default for local setup)

## Project Architecture

```text
fake news/
├─ artifacts/                         # trained model + metrics + local DB
├─ data/
│  ├─ raw/                            # dataset files (Fake.csv / True.csv / merged news.csv)
│  └─ processed/                      # train/test split outputs
├─ scripts/
│  ├─ prepare_dataset.py              # merge real Fake/True datasets
│  ├─ train.py                        # train + evaluate model
│  ├─ run_api.py                      # run FastAPI server
│  ├─ batch_predict.py                # batch inference CLI
│  └─ test_with_results.py            # sample evaluation report
├─ src/fakenews/
│  ├─ api/main.py                     # API + web routing
│  ├─ config/settings.py              # app constants
│  ├─ data/preprocess.py              # cleaning + tokenization + stopword removal
│  ├─ db/                             # SQLAlchemy models/session/repository
│  ├─ features/vectorizer.py          # TF-IDF vectorizer
│  ├─ models/                         # training, prediction, explainability
│  ├─ services/                       # URL extraction + language translation
│  ├─ utils/                          # IO and logging helpers
│  └─ web/static/                     # HTML/CSS/JS frontend
├─ tests/
├─ requirements.txt
└─ Dockerfile
```

---

## 1) Dataset Selection (Real Dataset)

Recommended: ISOT Fake and Real News Dataset

- Download `Fake.csv` and `True.csv`
- Place them in `data/raw/`

Then merge and prepare:

```bash
python scripts/prepare_dataset.py --fake data/raw/Fake.csv --real data/raw/True.csv
```

This creates:

- `data/raw/news.csv` with columns: `title`, `text`, `label`
- Label mapping: `1 = FAKE`, `0 = REAL`

---

## 2) Model Training

### Setup environment

```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### Train the model

```bash
python scripts/train.py
```

Training pipeline includes:

- Text preprocessing:
  - cleaning
  - tokenization
  - stopword removal
- TF-IDF features (uni + bi-grams)
- Model selection via cross-validation (LogReg / SGD / SVM / NB)
- Evaluation metrics:
  - accuracy
  - precision
  - recall
  - F1
  - confusion matrix
- Model artifact save as `.pkl`

Outputs:

- `artifacts/model_pipeline.pkl`
- `artifacts/metrics.json`
- `artifacts/model_comparison.csv`
- `artifacts/feature_importance.json`

---

## 3) Backend API (FastAPI)

Run backend:

```bash
python scripts/run_api.py
```

Open:

- Web app: `http://localhost:8000`
- API docs: `http://localhost:8000/docs`

### Main endpoints

- `POST /predict`
- `POST /predict/batch`
- `GET /history`
- `GET /dashboard`
- `GET /model/info`
- `GET /health`

Example `POST /predict` request:

```json
{
  "text": "Breaking story text goes here",
  "url": null,
  "language_hint": "auto",
  "save_history": true
}
```

You can send either `text` or `url`.

---

## 4) Frontend UI (Modern + Animated)

The frontend is served by FastAPI static files and built with:

- HTML
- CSS (glassmorphism dark theme)
- JavaScript (fetch + dynamic rendering)
- Chart.js for analytics charts

UI features:

- Text mode and URL mode
- Check News button
- Verdict card (FAKE/REAL)
- Confidence + fake/real percentages
- Suspicious word chips
- Highlighted text preview
- Recent searches table
- Dashboard charts

Responsive and mobile-friendly.

---

## 5) Integration Flow

End-to-end flow:

1. User enters text or URL.
2. If URL is provided, backend extracts article content automatically.
3. Language is auto-detected.
4. Hindi text is translated to English for model inference.
5. Model predicts FAKE/REAL + confidence.
6. Explainability returns influential words.
7. Result is saved to DB history.
8. Frontend updates result card, highlights words, and refreshes dashboard.

---

## Database Configuration (Optional MySQL)

Default local database is SQLite:

- `artifacts/queries.db`

To use MySQL, set environment variable:

```powershell
$env:DATABASE_URL="mysql+pymysql://username:password@localhost:3306/fakenews"
```

Then run API again. Tables are auto-created.

---

## One-command Local Run (Windows)

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\setup.ps1
powershell -ExecutionPolicy Bypass -File .\scripts\run_local.ps1
```

Optional Streamlit dashboard mode:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\run_local.ps1 -WithStreamlit
```

---

## Testing

```bash
pytest
```

Sample prediction report:

```bash
python scripts/test_with_results.py
```

---

## Deployability Notes

- Ready for local demo and college viva
- Docker-ready via existing Dockerfile
- Easy cloud deployment target: Render, Railway, Azure App Service, or EC2
- For production:
  - use larger dataset
  - add authentication/rate-limit
  - add CI/CD and monitoring
