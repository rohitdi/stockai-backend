# StockAI Backend API

FastAPI backend for the StockAI research module, featuring stock summaries, periodical charts, scikit-learn headline sentiment inference, signal screener, Q&A, and price alerts.

## Setup

### 1. Install Dependencies
```bash
python -m venv venv
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure Environment Variables
Copy `.env.example` to `.env` and fill in your settings:
```bash
cp .env.example .env
```

## Running Locally
```bash
uvicorn backend.main:app --host 0.0.0.0 --port 8000
```

## Deploying (e.g. Render / Railway / Fly.io)
- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `uvicorn backend.main:app --host 0.0.0.0 --port $PORT`

## Key Endpoints
- `GET /api/health` — Health check & ML model status
- `GET /api/stock/{ticker}/summary` — Stock quote & fundamentals summary
- `GET /api/stock/{ticker}/chart?period=1M` — Periodical price & OHLC chart data
- `GET /api/screener/rank?tickers=AAPL,MSFT,NVDA` — Composite signal screener rankings
- `POST /api/query` — Rule-based stock Q&A endpoint
- `GET /api/alerts` / `POST /api/alerts` — Price alert management
- `GET /docs` — Interactive OpenAPI (Swagger) documentation
