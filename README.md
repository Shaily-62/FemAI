# FemAI

FemAI is a full-stack PCOS risk-awareness and wellness web application. It combines a React interface, a FastAPI prediction API, and an experimental Linear SVM pipeline to turn 10 user-reported health and lifestyle inputs into an educational result.

> **Medical disclaimer:** FemAI is not a medical device, diagnostic test, or clinical probability calculator. Its output is an experimental machine-learning classification and must not replace advice or evaluation from a licensed healthcare professional.

## Key Features

- Guided assessment covering menstrual regularity, acne, hirsutism, family history, insulin resistance, lifestyle, stress, and fertility concerns
- FastAPI health, model metadata, and prediction endpoints
- Pydantic input validation and clear API error responses
- Plain-language positive/negative classification with raw decision-score context
- Wellness dashboard and educational PCOS resources
- Responsive neuromorphic-style interface
- Graceful frontend handling for an unavailable backend

## Architecture

```text
Browser
  |
  | HTTP requests (health, model info, assessment submission)
  v
React + Vite Frontend
  |
  | JSON via fetch / POST /predict
  v
FastAPI Backend
  |
  +-- Pydantic schemas: validate and normalize request data
  |
  +-- Model service: load the serialized pipeline
  |
  v
Pandas DataFrame --> preprocessing pipeline --> Linear SVM --> classification
                            |
                            +-- Median imputation
                            +-- Standard scaling
                            +-- One-hot encoding
```

### Request Flow

1. The React assessment page collects 10 model inputs.
2. `frontend/src/services/api.js` converts form field names to the backend schema and sends a JSON payload.
3. FastAPI validates the payload with Pydantic.
4. The model service constructs a Pandas DataFrame with the exact training feature order.
5. The serialized scikit-learn pipeline preprocesses the values and runs Linear SVM inference.
6. The API returns an experimental `Positive` or `Negative` classification, an uncalibrated raw decision score, and a disclaimer.

## Tech Stack

| Area | Technology | Purpose |
|---|---|---|
| Frontend | React 18 | Component-based user interface |
| Routing | React Router DOM 6 | Page navigation |
| Styling | Tailwind CSS 3, CSS | Responsive UI and neuromorphic design |
| Icons | Lucide React | Accessible interface icons |
| Build tool | Vite 5 | Fast development server and production builds |
| Backend | Python 3.12, FastAPI | REST API and OpenAPI documentation |
| API server | Uvicorn | ASGI development server |
| Validation | Pydantic 2 | Request schemas and category validation |
| Machine learning | scikit-learn 1.9 | LinearSVC and preprocessing pipeline |
| Data/serialization | Pandas, NumPy, Joblib | DataFrame construction and model loading |
| Testing tools | pytest, HTTPX | Backend test dependencies |

## Project Structure

```text
FemAI/
├── backend/
│   ├── main.py                    # FastAPI app and API routes
│   ├── requirements.txt           # Backend Python dependencies
│   ├── models/
│   │   └── femai_svm_model.pkl    # Serialized trained pipeline
│   ├── schemas/
│   │   └── prediction.py          # Pydantic request/response models
│   └── services/
│       └── model_service.py       # Model discovery, loading, and inference
├── frontend/
│   ├── src/
│   │   ├── components/            # Navigation, footer, disclaimer UI
│   │   ├── pages/                 # Home, assessment, results, wellness, about
│   │   ├── services/api.js        # Backend API client
│   │   ├── App.jsx                # Routes
│   │   └── main.jsx               # React entry point
│   ├── package.json
│   └── vite.config.js
├── femai.ipynb                    # Model research and training notebook
├── femai_svm_model.pkl            # Root model copy
└── README.md
```

## Model and Data Pipeline

The saved pipeline uses:

- **Classifier:** `LinearSVC`
- **Numerical preprocessing:** median imputation and standard scaling
- **Categorical preprocessing:** one-hot encoding
- **Features:** 10 fields covering age, BMI category, menstrual regularity, hirsutism, acne severity, family history, insulin resistance, lifestyle score, stress level, and fertility concerns

The backend also exposes model metadata and reported evaluation metrics through `GET /model-info`.

### Important Model Limitation

The Linear SVM decision score is an uncalibrated geometric value, not a probability or clinical risk percentage. The frontend therefore does not present it as a probability. Reported metrics must be interpreted alongside the dataset's class imbalance and the experimental nature of this project.

## Prerequisites

- Windows 10 or 11
- Python 3.12
- Node.js 18 or later
- npm

## Setup and Run

### 1. Start the backend

From the project root:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r backend\requirements.txt
python -m uvicorn backend.main:app --reload --host 127.0.0.1 --port 8001
```

Backend URLs:

- API root: http://127.0.0.1:8001
- Swagger UI: http://127.0.0.1:8001/docs
- Health: http://127.0.0.1:8001/health
- Model info: http://127.0.0.1:8001/model-info

### 2. Configure the frontend

Create `frontend/.env` if it does not exist:

```env
VITE_API_BASE_URL=http://127.0.0.1:8001
```

The API service falls back to `http://127.0.0.1:8001`, so this file is optional for local development.

### 3. Start the frontend

Open a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open http://localhost:5173.

## API Reference

### `GET /health`

Returns API status and whether the model artifact was loaded.

```json
{
  "status": "healthy",
  "model_loaded": true,
  "backend": "FastAPI",
  "message": "Model ready for inference"
}
```

### `GET /model-info`

Returns model name, feature names, categorical options, numerical ranges, available metrics, and the project disclaimer.

### `POST /predict`

Example request:

```json
{
  "Age": 25,
  "BMI": "Overweight",
  "Menstrual Regularity": "Irregular",
  "Hirsutism": "Yes",
  "Acne Severity": "Moderate",
  "Family History of PCOS": "No",
  "Insulin Resistance": "No",
  "Lifestyle Score": 5,
  "Stress Levels": "High",
  "Fertility Concerns": "Yes"
}
```

Example response:

```json
{
  "prediction": "Positive",
  "result_type": "experimental_model_classification",
  "raw_decision_score": 0.2662,
  "disclaimer": "This experimental output is not a medical diagnosis. FemAI does not provide medical probabilities or replace clinical evaluation by a physician."
}
```

Invalid fields return `422`, unavailable model artifacts return `503`, and inference failures return `500`.

## Privacy

- Assessment answers are sent only to the configured local/API backend for inference.
- No questionnaire database or permanent user answer store is implemented.
- Backend inference logging records labels and technical scores, not individual questionnaire answers.
- The frontend does not invent a prediction when the backend is offline.

## Production Build

```powershell
cd frontend
npm run build
npm run preview
```

The Vite build is written to `frontend/dist/`. Set `VITE_API_BASE_URL` to the deployed FastAPI origin before building.
