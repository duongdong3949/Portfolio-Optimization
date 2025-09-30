## Portfolio Optimization (MPT vs. Genetic Algorithm)

This project builds and compares two portfolio optimization approaches:
- Mean-Variance (Modern Portfolio Theory - MPT) using `scipy.optimize` to maximize the Sharpe ratio.
- Genetic Algorithm (GA) using `pygad` to search for optimal weights by Sharpe.

All code lives in the `portfolio_optimization.ipynb` notebook. Run it end-to-end to download data, train, evaluate, and plot results.

### What it does
- **Data loading**: uses `yfinance` to fetch daily prices across multiple asset classes (VN/US equities, ETFs, FX, Crypto, Commodities).
- **Preprocessing**: closes are forward-filled; daily returns are computed; expected returns and covariance are annualized (×252).
- **Optimization**:
  - MPT: sum of weights = 1, bounds 0→1 (long-only), maximize Sharpe (by minimizing -Sharpe).
  - GA: individuals are normalized to sum to 1, custom crossover/mutation, fitness = Sharpe.
- **Evaluation**: prints Sharpe on train/test, optimal weight tables, weight allocation plot, and cumulative returns plot on test data.

### Project structure
- `portfolio_optimization.ipynb`: main notebook covering the full workflow.

### How to run
1. Open `portfolio_optimization.ipynb` in Google CoLab/Jupyter Notebook.
2. Execute cells from top to bottom. The notebook will:
   - Load train data (2019-01-01 → 2023-01-01) and test data (2023-01-01 → today)
   - Estimate annualized expected returns and covariance
   - Optimize weights using MPT and GA
   - Print train/test Sharpe, weight tables, and draw charts

### Configurable parameters (inside the notebook)
- `ASSETS_SPACE`: list of tickers, including:
  - Vietnam equities (HOSE, `.VN` suffix): e.g., `FPT.VN`, `VCB.VN`, `HPG.VN`, ...
  - US equities: `NVDA`, `MSFT`, `AAPL`, `GOOGL`, ...
  - ETFs: `SPY`, `QQQ`, `EEM`, `AGG`
  - FX: `EURUSD=X`, `USDJPY=X`, ...
  - Crypto: `BTC-USD`, `ETH-USD`, `SOL-USD`, ...
  - Commodities: `GC=F` (Gold), `SI=F` (Silver), `CL=F` (WTI Crude)
- Dates:
  - `START_DATE_TRAIN`, `END_DATE_TRAIN`
  - `START_DATE_TEST`, `END_DATE_TEST`
- Risk/annualization:
  - `RISK_FREE_RATE = 0.05`
  - `ANNUALIZATION_FACTOR = 252`
- GA parameters (`GA_PARAMS`): generations, population size, mutation rate, random seed, ...

### Outputs
- Optimal weights for both MPT and GA.
- Sharpe ratios on training and testing periods.
- Plots:
  - Weight allocation comparison (MPT vs GA) — shows assets with weight > 1% in at least one portfolio.
  - Cumulative returns on test data for three strategies: MPT, GA, and equal-weight baseline.

### Notes and limitations
- Data relies on `yfinance`; data quality and availability can vary over time.
- No transaction costs, position limits, or advanced constraints (sector caps, turnover) in this baseline.
- Weights are constrained to [0, 1] (long-only). You can extend to allow shorting/additional constraints.
- Results are illustrative and not financial advice.

### Possible extensions
- Add transaction costs and realistic constraints (max weight per asset, sector caps, tracking error).
- Multi-objective optimization (Sharpe, CVaR) or Pareto front exploration.
- Rolling/walk-forward training and rebalancing schedule.
- Persist results/plots to files (CSV/PNG) and/or add a dashboard.
