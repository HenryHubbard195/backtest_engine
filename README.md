# Simple Backtesting Engine

A lightweight Python backtesting framework for evaluating trading strategies on daily OHLCV data. Built around a clean separation between **strategy signal generation**, **trade execution**, and **performance analytics**, so new strategies can be dropped in without touching the execution logic.

## Features

- **Strategy interface** — abstract `Strategy` base class; strategies only need to implement `generate_signals()`. Signals are automatically shifted forward one bar to avoid lookahead bias.
- **Moving Average Crossover strategy** — classic dual-MA crossover (long when fast MA > slow MA), with optional short-selling.
- **Execution engine** — simulates percentage-of-equity position sizing, executes at the next bar's open, and applies realistic transaction costs (commission, slippage, spread). No margin interest is modeled on short positions.
- **Performance analytics** — CAGR, annualized volatility, Sharpe ratio, max drawdown (and duration), win rate, average win/loss, and profit factor.
- **Visualization** — equity curve vs. buy-and-hold, drawdown chart, and a Sharpe ratio heatmap across a parameter grid.
- **Parameter sweeps** — grid search over fast/slow window combinations to compare risk-adjusted performance.
- **Synthetic data generator** — geometric Brownian motion-based OHLCV generator for testing without needing real market data.
- **Unit tests** — pytest coverage for signal generation, execution edge cases (mismatched indices, invalid allocation), cost modeling, and short-selling behavior.

## Installation

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt
```

**Dependencies:** `pandas`, `numpy`, `matplotlib`, `pytest`

## Usage

```python
from strategies.new_synthetic_data import generate_synthetic_ohlcv
from strategies.moving_average import MovingAverageCrossover
from strategies.execution import ExecutionEngine
from strategies.analytics import compute_performance_metrics, print_performance_report

# Generate data
data = generate_synthetic_ohlcv(n_days=300)

# Define and run a strategy
strategy = MovingAverageCrossover(fast_window=10, slow_window=30)
signal = strategy.tradable_signal(data)

engine = ExecutionEngine(initial_capital=100_000, allocation_pct=1.0)
result = engine.run(data, signal)

# Analyze performance
metrics = compute_performance_metrics(result)
print_performance_report(metrics)
```

### Parameter sweep

```python
sweep_results = sweep_parameters(
    data,
    fast_windows=[5, 10, 15, 20, 25],
    slow_windows=[20, 30, 40, 50, 60],
)
sweep_results.head(10)
```

## Running tests

```bash
pytest tests/
```

## Design notes

- Position sizing is **percentage-of-equity**, rebalanced daily rather than executed as discrete round-trip trades. As a result, trade-level win/loss statistics are approximated using daily returns on days the strategy holds a non-flat position, rather than matched entry/exit P&L.
- Execution occurs at each bar's **open**, using the signal already shifted from the prior bar — this avoids using information not yet available at decision time.
- Transaction costs (commission, slippage, spread) are configurable via `TransactionCosts` and are applied per trade based on notional value.

## Development notes

This project was built iteratively in a Jupyter notebook before being organized into modules. Some early friction points (import path errors, duplicate function definitions across cells) came from working across the notebook and standalone `.py` files simultaneously.

I used AI assistance (Claude) to help debug several of these issues along the way — notably `NameError` on `__file__` in notebook contexts, import path resolution, and a subtle bug where two differently-cased versions of the same synthetic data function silently overwrote one another and caused a `KeyError`. The core strategy logic, execution model, and analytics design are my own; AI was used as a debugging aid rather than to generate the trading logic itself.

## Possible next steps

- Replace synthetic data with real historical OHLCV data (e.g. via a CSV loader or an API).
- Add more strategies (mean reversion, momentum, breakout).
- Extend cost modeling to include margin interest on short positions.
- Add walk-forward or out-of-sample validation to reduce overfitting risk from parameter sweeps.
