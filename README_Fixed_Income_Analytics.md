# Fixed Income Analytics Platform

A full-stack fixed-income analytics application for deterministic bond valuation, yield-to-maturity analysis, interest-rate risk measurement, batch pricing, and an additional machine-learning market-intelligence layer.

The platform separates **financial calculations that must be deterministic and explainable** from **ML outputs that are indicative and dependent on synthetic training data**. This distinction is important: ML estimates and anomaly flags are supporting analytical signals, not investment recommendations or validated forecasts of live market prices.

## Project at a glance

| Area | Technology | Responsibility |
|---|---|---|
| Frontend | React, Vite, JavaScript, CSS | Interactive dark-theme analytics dashboard |
| Backend API | Python, FastAPI, Uvicorn | Request validation and application endpoints |
| Financial engine | Python `Decimal` | Bond cash flows, valuation, YTM and risk calculations |
| ML layer | NumPy, scikit-learn | Indicative yield regression and anomaly screening |
| Persistence | SQLite | Stores submitted bond valuations for history retrieval |
| Testing and runtime | Pytest, Docker Compose | Automated tests and containerized API/smoke-test workflow |

## Main capabilities

### 1. Deterministic bond valuation

- Calculates **clean price**, **dirty price**, and **accrued interest**.
- Generates regular coupon and principal cash-flow schedules.
- Supports annual, semi-annual, quarterly, and monthly coupon frequencies.
- Supports the day-count conventions `ACT/360`, `ACT/365F`, `ACT/ACT-ISDA`, and `30E/360`.
- Uses decimal arithmetic for core monetary calculations.
- Validates instrument dates, coupon frequency, day-count convention, and numeric input ranges.

### 2. Yield and risk analytics

- Solves for the **yield to maturity (YTM)** implied by a target dirty price.
- Calculates **modified duration** and **convexity** to describe price sensitivity to yield changes.
- Exposes an arc-elasticity calculation through the API.

### 3. Batch valuation

- Accepts a batch of bond valuation requests through one API call.
- Returns an individual success or error result for each instrument.
- Enforces a batch-size limit of 10,000 requests.

### 4. Machine-learning market intelligence

- Uses a Random Forest regression model to produce an indicative yield estimate from supplied market features.
- Uses an Isolation Forest model to flag unusual combinations of input features.
- Returns model status and feature-importance information for inspection.
- Trains lazily when an ML endpoint is first used; the training pipeline can also be run explicitly.

**Data limitation:** The included ML pipeline creates 12,000 deterministic synthetic scenarios using a disclosed formula and fixed random seed, with a held-out split. It does not include a real historical bond-market dataset or a live market-data feed. Therefore, ML outputs and synthetic holdout metrics demonstrate the implementation workflow only; they must not be described as proven real-market predictive accuracy. A production deployment would require licensed market observations and chronological, leakage-safe model evaluation.

### 5. Valuation history

Successful single and batch valuation results are saved in SQLite. The history endpoint returns recent records, with a configurable result limit.

## Application architecture

```text
                         +---------------------------+
                         |     React + Vite UI       |
                         |  Valuation / Analytics     |
                         +-------------+-------------+
                                       |
                                  HTTP REST
                                       |
                         +-------------v-------------+
                         |       FastAPI API          |
                         | Validation / Routing       |
                         +------+----------------+----+
                                |                |
                 +--------------v---+    +-------v----------------+
                 | Deterministic    |    | ML Intelligence        |
                 | Bond Engine      |    | Random Forest          |
                 | Price / YTM      |    | Isolation Forest       |
                 | Cash flows / Risk|    | Indicative outputs     |
                 +---------+--------+    +------------------------+
                           |
                    +------v------+
                    | SQLite      |
                    | Price history|
                    +-------------+
```

The frontend communicates with the backend over HTTP. Financial calculations run in the Python backend; the browser is responsible for presentation and user interaction, not financial-model execution.

## Quick start

### Option A — Docker Compose (API and automated smoke test)

Requirements: Docker Engine or Docker Desktop with the Docker Compose plugin.

From the project root, run:

```bash
docker compose up --build
```

This builds the API image, starts the API on port `8000`, waits for its health check, and runs the smoke-test service against sample ML input. The API remains available while Compose is running.

- API health: <http://localhost:8000/health>
- Interactive API documentation: <http://localhost:8000/docs>
- OpenAPI schema: <http://localhost:8000/openapi.json>

The React frontend is run separately in development mode (see below). To stop the containers, press `Ctrl+C`, then run:

```bash
docker compose down
```

The named Docker volume `bond-data` preserves SQLite data between container restarts. To remove the volume and its stored history as well, use `docker compose down -v`.

### Option B — Run the frontend

In a second terminal, from the project root:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite, normally <http://localhost:5173>.

The frontend expects the API at `http://localhost:8000`. Keep the API running while using the dashboard.

### Option C — Run the backend locally

Requirements: Python 3.12 recommended.

Create and activate a virtual environment, then install the pinned dependencies:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Install and start the API:

```bash
pip install -r requirements.txt
uvicorn src.main:app --reload
```

The API will be available at <http://localhost:8000>.

## API reference

Interactive request and response schemas are available at <http://localhost:8000/docs> when the API is running.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | API health and version |
| `POST` | `/v1/price` | Price one bond and save the result |
| `POST` | `/v1/price/batch` | Price multiple bonds in one request |
| `POST` | `/v1/ytm` | Solve implied yield to maturity from a target dirty price |
| `GET` | `/v1/history` | Retrieve recent saved valuations |
| `GET` | `/v1/elasticity` | Calculate arc elasticity from two price/quantity observations |
| `POST` | `/v1/ml/estimate-yield` | Estimate indicative yield from market features |
| `POST` | `/v1/ml/anomaly` | Screen market features for unusual combinations |
| `GET` | `/v1/ml/status` | Inspect ML model status |

### Example bond-pricing request

```json
{
  "bond_id": "BOND-DEMO-01",
  "face_value": "1000",
  "coupon_rate": "0.08",
  "yield_rate": "0.075",
  "issue_date": "2024-01-01",
  "maturity_date": "2029-01-01",
  "settlement_date": "2025-01-01",
  "frequency": 2,
  "convention": "ACT/ACT-ISDA",
  "end_of_month": false
}
```

Rates are expressed as decimals: `0.08` represents 8%. The request requires the issue date to precede the settlement date, and the settlement date to precede maturity. Supported coupon frequencies are `1`, `2`, `4`, and `12`.

### Example ML market-feature request

```json
{
  "coupon_rate": 0.08,
  "years_to_maturity": 5,
  "clean_price_pct": 98,
  "benchmark_yield": 0.04,
  "credit_spread_bps": 120,
  "liquidity_score": 0.8,
  "volatility": 0.02
}
```

`clean_price_pct` is expressed as a percentage of face value; `credit_spread_bps` is in basis points; the liquidity score ranges from 0 to 1.

## Testing, smoke test and benchmarks

Run the automated test suite from the project root:

```bash
python -m pytest tests/test_engine.py tests/test_ml.py tests/test_z_api.py -q
```

Run the end-to-end API smoke test while the API is available:

```bash
python scripts/smoke_test.py
```

The Docker Compose `smoke-test` service runs this script automatically after the API health check succeeds. The script exercises API health, deterministic pricing, ML yield estimation, and anomaly screening using `sample_data/ml_market_scenario.json`.

Run the benchmark script:

```bash
python scripts/benchmark.py
```

Run the ML training pipeline and reproduce synthetic holdout metrics:

```bash
python scripts/train_ml.py
```

Record benchmark results together with the machine, operating system, Python version, and test conditions. No performance figures are claimed in this README; report only measurements reproduced on the submission environment.

## Reproducibility

- Python dependencies are pinned in `requirements.txt`.
- Frontend package versions are pinned in `frontend/package.json`.
- ML scenario generation uses a fixed random seed.
- Sample smoke-test input is stored in `sample_data/ml_market_scenario.json`.
- Docker Compose defines the API and smoke-test services.

For repeatable frontend installs, generate and commit the npm lockfile (`frontend/package-lock.json`) using the npm version used for the project, then use `npm ci` in clean environments.

## Scope, assumptions and limitations

The engine currently supports regular, equal coupon schedules and the day-count conventions listed above. Irregular stub periods are rejected. The implementation does not currently provide market holiday calendars, ex-coupon rules, amortizing or floating-rate bonds, callable/puttable bonds, yield-curve bootstrapping, tax treatment, live market feeds, or market-specific settlement conventions.

The application is an engineering and analytics prototype, not a trading system, investment recommendation service, or substitute for validating instrument terms against the relevant market convention. Confirm all inputs and conventions before relying on a valuation in a real financial workflow.

## Repository layout

```text
.
├── frontend/              # React + Vite dashboard
├── src/
│   ├── engine/            # Pricing, schedules, day count, YTM and risk
│   ├── ml/                # ML yield estimation and anomaly screening
│   ├── storage/           # SQLite persistence
│   ├── schemas.py         # Request validation models
│   └── main.py            # FastAPI application and endpoints
├── tests/                 # Engine, ML and API tests
├── scripts/               # Training, smoke-test and benchmark scripts
├── sample_data/           # Reproducible sample ML scenario
├── data/                  # Local SQLite data (not source-controlled)
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── Makefile
└── SUBMISSION.md          # Technical submission report
```

## License and project information

Add the license, author details, institution information, and repository URL here if required by the submission process. Do not include private credentials, personal access tokens, or confidential market data in the repository.
