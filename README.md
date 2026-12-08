# algo-trading-bot

An automated trading system for **stocks and crypto**, written in Python. It runs three risk profiles side by side on the same data, so their returns and risk can be compared fairly. The system includes a historical backtester, a live paper-trading test with virtual money, risk controls, dashboards and an automated test suite.

> **Status:** paper trading only (virtual money). A 30-day live test of all three modes started in November 2026.

---

## Highlights

- **One engine for both backtest and live test.** The same code runs historical simulations and the live paper test, so what gets tested is what actually runs.
- **No look-ahead bias.** Each decision uses only prices up to the previous close, and trades fill at the next close with slippage and fees applied.
- **Three risk modes** (Normal, Aggressive, Extra aggressive), all defined in one config file.
- **Layered risk management:** trailing stops, a drawdown circuit breaker, position caps and volatility targeting.
- **17 automated tests (pytest)** check correctness: no future data, accounting adds up, limits are never broken, and results are reproducible.

---

## How it works

Every trading day, each mode runs the same pipeline:

```
Price data ──► Market regime check ──► Trend filter ──► Momentum ranking
                                                              │
   Orders ◄── Risk checks ◄── Rebalance (only the difference) ◄── Volatility sizing
```

1. **Market regime (crash protection).** When the S&P 500 (SPY) is below its long-term moving average, the stock side moves to defensive assets (bonds and gold) or to cash. When Bitcoin is below its average, the crypto side moves to cash.
2. **Trend filter.** An asset can only be bought while its price is above its own moving average.
3. **Momentum ranking.** Among the eligible assets, the ones with the strongest recent performance are selected. Each mode picks its own top N stocks and coins.
4. **Volatility-based sizing.** Calmer assets get larger positions and volatile ones get smaller positions (inverse-volatility weighting). The whole portfolio is then scaled toward the mode's volatility target, using a covariance estimate of the holdings. Leverage is never used.
5. **Efficient rebalancing.** Stocks rebalance weekly and crypto daily. Small changes are skipped to save on fees.

### Risk controls

| Control | What it does |
|---|---|
| Trailing stops | Follow a winning position up but never down. The stop width adapts to each asset's volatility, and a stopped-out asset has a cooldown before it can be bought again. |
| Circuit breaker | Cuts risk by half after a set drawdown from the peak. After a larger drawdown it sells everything and pauses for 30 days. |
| Position caps | Per-asset limits, a cap on total crypto exposure, and no single buy above 40% of the portfolio. |
| Bad-data filter | Ignores one-day price glitches so they can't trigger false trades, stops or breaker events. |
| Crash-safe state | Saves after every update, so an interruption loses nothing. |

### The three modes

| | Normal | Aggressive | Extra aggressive |
|---|---|---|---|
| Volatility target | ~10% / yr | ~20% / yr | ~35% / yr |
| Circuit breaker (reduce / exit) | −10% / −15% | −20% / −30% | −30% / −45% |
| Defensive fallback | Bonds / gold | Bonds / gold | Cash |

---

## Results so far

**Backtest (2016 to 2026, daily data, including fees and slippage):**

| Mode | Annual return | Note |
|---|---|---|
| Normal | +10.2% / yr | worst drawdown −11.6% |
| Aggressive | +24.0% / yr | |
| Extra aggressive | +51.2% / yr | inflated by survivorship bias (see below) |
| SPY buy & hold (benchmark) | +14.2% / yr | |

**Limitations:**
- The Extra aggressive stock list is made of today's largest companies, so the backtest effectively "knew" which companies would win. Its live results should be expected to be much lower.
- Past performance in a backtest does not predict live results. The live paper test is meant to check how the modes behave on unseen data.

---

## Tech stack

- **Python 3.13**: NumPy and pandas for data and calculations, PyYAML for configuration
- **pytest** for the test suite
- **HTML dashboards** for equity curves, drawdowns and trade logs
- **Telegram bot** (optional) for trade and risk alerts

## Project structure

```
quant/
  config.py      # loads and validates config.yaml
  data.py        # price data sources
  features.py    # moving averages, momentum, volatility, covariance
  strategy.py    # trading rules: target weights for each mode
  engine.py      # executes one day: stops, breaker, rebalancing, fills
  backtest.py    # historical simulation vs. SPY benchmark
  stats.py       # performance metrics and stress tests
config.yaml      # every setting, commented
tests/           # 17 pytest checks
```

## Running it

```bash
pip install -r requirements.txt
python -m pytest -q          # run the test suite
python -m quant backtest     # historical backtest of all three modes
python -m quant test step    # advance the live paper test by one day
python -m quant test status  # show current results
```

## What I learned

- Designing a backtest that avoids look-ahead bias and survivorship bias, and recognizing when results look too good to be true
- Risk management in practice: volatility targeting, drawdown controls and position limits
- Separating strategy logic from execution, so the same engine can run in simulation, in paper trading and eventually against a broker API
- Writing tests for a system where small bugs can silently produce wrong results

## Next steps

- Finish the 30-day live paper test and compare the modes against buy-and-hold
- Connect to a broker's paper-trading API (e.g. Alpaca) for realistic order execution

---

*This project is for learning and research. It is not financial advice and has not traded real money.*
