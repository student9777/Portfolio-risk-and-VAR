# Driftline - stock scenario lab

A fintech-style dashboard for **stock analysis, Monte Carlo simulation, GBM forecasting, interactive charts and risk analysis**.
Python/Flask backend (all maths in NumPy/SciPy) + a dependency-free frontend (custom canvas charts, works fully offline).

> Forecast ranges are hypothetical model scenarios, **not predictions or investment advice**.

## Run it
```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py                                          # open http://127.0.0.1:5000
python -W ignore -m unittest discover -s tests -v      # 21 tests
```

## Features
| Page | What it does |
|---|---|
| **Overview** | 20 PSX stocks (2008-2026 daily history bundled): price, 1D/1M/1Y change, sparkline, sector filter, sorting |
| **Analysis** | Line/candlestick chart, SMA 20/50, volume, 1D/1W/1M frames, 1Y-All periods; return, volatility, GBM mu/sigma, drawdown, skew, kurtosis; return histogram vs normal curve, rolling volatility, drawdown chart |
| **Simulator** | GBM Monte Carlo (100-10,000 paths), fan chart (5-95%, 25-75%, median, sample paths), scenario cards, final-price distribution, summary table, seed, mu/sigma/start overrides, CSV export |
| **Risk** | Probability of loss, VaR and Expected Shortfall (95/99%), simulated max drawdown, probability of reaching a target price |
| **Backtest** | Walk-forward test: how often the real price landed inside the predicted 5-95% range (no look-ahead) |

Also: upload your own CSV (`Date, Close` required; `Open, High, Low, Volume` optional; max 2 MB), light/dark theme, mobile layout.

## Mathematics
* GBM (exact discretisation): `S(t+dt) = S(t)·exp[(mu - sigma^2/2)·dt + sigma·sqrt(dt)·Z]`, `Z ~ N(0,1)`; mu, sigma annualised; dt = 1/252 (day), 5/252 (week), 21/252 (month).
* Calibration: `sigma = sd(log returns)·sqrt(252)`, `mu = mean(log returns)·252 + sigma^2/2`, so that `E[S_T] = S0·exp(mu·T)`.
* VaR = -(100-c)th percentile of simulated returns; Expected Shortfall = mean loss at or beyond VaR; both reported as % of start price and per share.
* Max drawdown = largest peak-to-trough fall, computed on history and on every simulated path.
* The tests check the simulator against closed-form moments (mean, median, log-variance), VaR/probability of loss against the exact lognormal quantile, calibration recovery, time-step independence, drawdown on hand-computed paths, and that the backtest covers ~90% on data that really is GBM.

## Layout
```
app.py            Flask API + static hosting        core/gbm.py, montecarlo.py, risk.py, analytics.py, backtest.py
data/store.py     SQLite access, CSV cleaning       data/market.db  (daily_bars)     data/stocks.json
static/           index.html, css/style.css, js/app.js, js/charts.js (chart engine)
manage.py         status | sync | import-db         tests/test_core.py
```
API: `GET /api/meta, /api/watchlist, /api/dataset, /api/backtest` · `POST /api/simulate, /api/export, /api/upload`.

## Data
`python manage.py status` shows coverage. `python manage.py sync` (needs `pip install yfinance` and internet) merges newer history; history only grows, nothing is deleted. Add stocks by editing `data/stocks.json`.
Caveats: the bundled history contains weekday rows where the price did not change (about 12% zero-return days for some stocks, likely market holidays), which makes estimated volatility slightly low. The `Demo series` is synthetic.

## Limits of the model
Constant drift and volatility, normal log-returns, no jumps, dividends, costs or liquidity. Real returns have fatter tails, so real outcomes will escape the 5-95% range more often than 10% of the time in turbulent periods.
