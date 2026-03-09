# Python Exercise – Technical Indicators

This folder contains my solution to a Python exercise.

## Problem statement

> **Which chart-based, so-called “technical” indicators for trading have worked well recently? On which assets? Are they more or less risky than in the past? Use data or packages found online to answer these questions.**

The goal is to use publicly available market data and standard Python packages to:

- Identify a small set of common technical indicators.
- Evaluate how they have performed **recently** on different asset types.
- Compare recent performance and risk to a longer historical baseline.

## Assets and data

The analysis focuses on a small but diverse universe, all pulled from `yfinance`:

- **Equity**
  - `SPY` – US large-cap equity ETF (S&P 500 proxy)
- **Commodities**
  - `GLD` – Gold ETF  
  - `USO` – Oil ETF
- **FX**
  - `EURUSD=X` – EUR/USD spot rate

Data is downloaded at a **daily** frequency over:

- A **historical window** (~15 years) to provide long-run context.
- A **recent window** (~5 years) to answer the “recently” question.

## Methods and indicators

All logic is implemented in the Jupyter notebook:

- `blackrock_technical_indicators.ipynb`

The notebook:

1. Loads and cleans daily price data for the chosen tickers.
2. Computes a set of standard technical indicators, for example:
   - Moving averages (simple / exponential) and MA crossovers (trend-following).
   - RSI (momentum / mean-reversion).
   - MACD (trend/momentum crossover).
   - Bollinger Bands (volatility-based bands).
3. Translates indicators into simple, transparent **long-only or long/flat trading rules**.
4. Backtests these rules on each asset, using daily data and avoiding look-ahead bias.
5. Computes performance and risk metrics, such as:
   - Annualized return and volatility
   - Sharpe-like ratios (return / volatility)
   - Maximum drawdown
   - Hit rate (fraction of positive-return days when in a position)
6. Compares indicator performance **in the recent window vs the full historical window**, by asset.

The emphasis is on clarity and robustness rather than optimization or hyper-tuning.

## How to run

1. Create/activate a Python environment with Jupyter support.
2. Install the required packages (minimum set):

   ```bash
   pip install pandas numpy matplotlib seaborn yfinance
   ```

3. From the repository root, launch Jupyter:

   ```bash
   jupyter lab
   # or
   jupyter notebook
   ```

## Interpretation and limitations

The final section of the notebook summarizes:

- **Which indicators** appear to have performed well recently.
- **On which assets** (SPY, GLD, USO, EURUSD).
- Whether their **risk profile** (volatility, drawdowns, risk-adjusted return) has improved or deteriorated compared to the longer history.

Key limitations to keep in mind:

- Small asset universe chosen for depth within a 3-hour time constraint.
- Simple execution assumptions (no detailed modeling of transaction costs or intraday slippage).
- Technical indicators are evaluated using straightforward rules; results are sensitive to parameter choices and regime changes.

Despite these caveats, the notebook is designed to be:

- **Reproducible** – end-to-end code with documented steps.
- **Explainable** – clear structure and comments to support a live walk-through.

