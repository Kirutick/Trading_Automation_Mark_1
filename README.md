# AI Trading Agent 🤖

**A professional, modular, autonomous paper trading system built with Python 3.12+.**

> ⚠️ **Paper trading only.** This system never connects to a live brokerage and never executes real orders.

---

## Architecture

```
trading-agent/
├── config/           # YAML config — all settings live here, zero hardcoded values
├── data/             # Raw (Parquet cache) and processed (feature-engineered) data
├── database/         # SQLAlchemy ORM models + repository layer
├── ingestion/        # Data providers (CCXT crypto + Yahoo Finance stocks)
├── features/         # Technical indicators + normalisation (Phase 2)
├── models/           # ML models — RF, XGBoost, LightGBM, LSTM, Transformer (Phase 3)
├── training/         # Walk-forward training + retraining (Phase 3, 6)
├── agents/           # Decision agent + AI reasoning loop (Phase 4, 8)
├── paper_trading/    # Simulator — fills, slippage, PnL, metrics (Phase 5)
├── strategies/       # Pluggable strategy layer
├── backtesting/      # Backtrader / VectorBT runner (Phase 5)
├── dashboard/        # Streamlit live dashboard (Phase 7)
├── api/              # FastAPI REST endpoints (Phase 8)
├── utils/            # Logger, config loader, decorators, time utilities
├── tests/            # Pytest unit + integration tests
└── main.py           # Typer CLI entry point
```

---

## Quick Start

### 1. Clone / open the project

```powershell
cd "e:\trad Automation"
```

### 2. Create a virtual environment

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```powershell
# Core dependencies
pip install -r requirements.txt

# PyTorch (CPU — no GPU required)
pip install torch --index-url https://download.pytorch.org/whl/cpu

# Optional: WebSocket streaming
pip install ccxt[pro]
```

### 4. Configure (optional)

Edit `config/settings.yaml` to change symbols, timeframes, or exchange. All settings are documented inline.

For exchange API keys (required for private endpoints — not needed for public OHLCV data):

```powershell
$env:BINANCE_API_KEY="your_key_here"
$env:BINANCE_API_SECRET="your_secret_here"
```

### 5. Initialise the database

```powershell
python main.py db-init
```

### 6. Download historical data

```powershell
# Single symbol
python main.py download --symbol BTC/USDT --timeframe 1h --days 365

# Single stock
python main.py download --symbol AAPL --exchange yahoo --timeframe 1d --days 730

# All configured symbols and timeframes at once
python main.py download --all
```

### 7. Check status

```powershell
python main.py status
```

### 8. Run tests

```powershell
pytest tests/ -v
```

---

## Phase Progress

| Phase | Description | Status |
|-------|-------------|--------|
| **1** | Data Collection (CCXT + Yahoo + Cache + DB) | ✅ Complete |
| 2 | Feature Engineering (RSI, MACD, EMA, VWAP…) | 🔜 Pending |
| 3 | Machine Learning (XGBoost, LSTM, Transformer) | 🔜 Pending |
| 4 | Decision Agent (Buy/Sell/Hold + Risk Management) | 🔜 Pending |
| 5 | Paper Trading Engine (simulator, PnL tracking) | 🔜 Pending |
| 6 | Learning System (post-trade analysis, retraining) | 🔜 Pending |
| 7 | Streamlit Dashboard (live charts, AI reasoning) | 🔜 Pending |
| 8 | Autonomous AI Agent (full event loop) | 🔜 Pending |

---

## CLI Reference

```
python main.py --help

Commands:
  download    Download historical OHLCV data
  stream      Start real-time WebSocket streaming
  status      Show cache and database status
  db-init     Initialise / migrate the database schema
```

```
python main.py download --help

Options:
  --symbol    -s   Symbol (e.g. BTC/USDT, AAPL)
  --timeframe -t   Bar timeframe: 15m, 1h, 1d  [default: 1h]
  --days      -d   Days of history              [default: 730]
  --exchange  -e   Exchange ID or 'yahoo'       [default: binance]
  --all       -a   Download all configured symbols
  --cache / --no-cache   Use disk cache         [default: cache]
  --db / --no-db         Save to database       [default: db]
```

---

## Supported Exchanges

**Crypto** (via [CCXT](https://github.com/ccxt/ccxt) — 100+ exchanges):
- Binance, Kraken, OKX, Bybit, Coinbase, and many more
- Change `default_exchange` in `config/settings.yaml`

**Stocks / ETFs** (via [yfinance](https://github.com/ranaroussi/yfinance)):
- Use `--exchange yahoo`
- Supports any Yahoo Finance ticker: AAPL, MSFT, SPY, QQQ, GLD, BTC-USD…

---

## Tech Stack

| Layer | Library |
|-------|---------|
| Data providers | `ccxt`, `yfinance` |
| Data storage | `pandas`, `pyarrow` (Parquet), `SQLAlchemy` |
| ML | `scikit-learn`, `xgboost`, `lightgbm`, `torch` |
| Technical indicators | `pandas-ta` |
| Dashboard | `streamlit`, `plotly` |
| CLI | `typer` |
| Logging | `loguru`, `rich` |
| Config | `pydantic-settings`, `pyyaml` |
| Testing | `pytest`, `pytest-asyncio`, `pytest-mock` |

---

## Configuration

All configuration lives in `config/settings.yaml`. Key sections:

| Section | Controls |
|---------|---------|
| `app` | App name, environment, paper_trading flag |
| `data.symbols` | Which crypto + stock symbols to trade |
| `data.timeframes` | Which timeframes to download/analyse |
| `data.cache` | Cache directory, TTL per timeframe |
| `database` | SQLite path (or PostgreSQL DSN) |
| `risk` | Max position size, stop-loss ATR multipliers |
| `paper_trading` | Initial balance, fee %, slippage % |
| `ml` | Active model, train/test split, walk-forward folds |

Model hyperparameters are in `config/models.yaml`.

---

## Safety

- `paper_trading: true` is enforced at startup by a Pydantic validator — setting it to `false` raises an error.
- No order execution code exists in Phase 1-5 (only a paper trade simulator).
- Exchange API keys are read from environment variables — never stored in config files.
