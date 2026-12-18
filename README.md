# Cross-Asset Quantitative Trading Engine

An inventory-aware algorithmic trading system developed for UNSW's MATH2991 trading course using the Optibook simulated exchange. The project combines active relative-value arbitrage across an equity index, ETF and futures with passive market making in ASML options.

The primary design objective is to identify executable pricing discrepancies while managing inventory, directional exposure, liquidity constraints and multi-leg execution risk.

## Strategy overview

### 1. OB5X index arbitrage

The engine compares three representations of the OB5X index:

- A weighted synthetic basket of ASML, AAPL, SAP, TSLA and NVDA.
- The OB5X ETF, converted to index units using its contractual multiplier and cash component.
- OB5X futures, discounted to present index units.

The normalized prices are calculated as follows:

$$B = \frac{\sum_i w_i S_i}{1000}, \qquad I_{ETF} = \frac{P_{ETF}-2.50}{0.25}, \qquad I_F = Fe^{-rT}.$$

The signal engine searches across tradable pairs using executable bid and ask prices:

$$E^* = \max_{i \ne j}\left(P_i^{bid}-P_j^{ask}\right).$$

A candidate is eligible when its edge exceeds the configured entry threshold after an inventory penalty. Before executing immediate-or-cancel (IOC) orders, the engine checks both legs for sufficient position capacity and available liquidity in the intended ratio. A futures balancing order can reduce incremental directional exposure resulting from asymmetric fills.

### 2. ASML option market making

The passive strategy quotes the ASML December 2026 strike-100 call and put. The Black-76 model supplies theoretical option prices and Greeks.

$$C=e^{-rT}[F\Phi(d_1)-K\Phi(d_2)], \qquad P=e^{-rT}[K\Phi(-d_2)-F\Phi(-d_1)].$$

Quote prices incorporate inventory skew, estimated volatility and portfolio gamma. Long inventory shifts the quote midpoint downward to encourage selling, while short inventory shifts it upward to encourage buying. The engine widens spreads as risk increases and suppresses inventory-increasing quote sides near exposure limits.

Rolling and exponentially weighted (EWMA) volatility estimates inform quotation width and hedge urgency. The pricing model retains the volatility assumptions specified by the course.

## System architecture

```mermaid
flowchart TD
    A["Market snapshot"] --> B["Pricing and Greeks"]
    B --> C["Portfolio and inventory state"]
    C --> D["Catch-up hedging"]
    D --> E["OB5X arbitrage and fill balancing"]
    E --> F["Refresh passive option quotes"]
    F --> G["Hedge new exposure"]
    G --> H["Trade and risk logging"]
    H --> A
```

The strategy is coordinated by a single orchestrator that refreshes market and position information after transactions.

| Component | Responsibility |
| --- | --- |
| `MarketState` | Collect order books, positions and account P&L |
| `PricingState` | Normalize index prices and calculate option fair values and Greeks |
| `generate_signal` | Identify executable relative-value opportunities |
| `InventoryManager` | Apply inventory penalties, position limits and quotation skew |
| Execution functions | Validate orders, check liquidity, submit IOC orders and confirm fills |
| Quote engine | Construct, cancel and replace passive quotes |
| Hedge engine | Route ASML exposure to ASML stock and residual index exposure to OB5X futures |
| `TradeLogger` | Record signals, fills, exposures and P&L |
| `StrategyOrchestrator` | Coordinate trading cycles and recovery from connection failures |

## Risk management

| Control | Configuration or behaviour |
| --- | --- |
| Per-instrument position limit | ±100 units |
| Maximum order size | 20 units |
| Standard IOC order size | 5 units |
| Minimum arbitrage entry edge | 0.35 before inventory penalty |
| Maximum projected cash delta | 8,000 |
| Base cash-delta hedge trigger | 2,000 |
| Portfolio gamma ceiling | 2.0 |
| Passive quote size | 5 units per side |
| Trading cycle interval | 10 seconds |
| Multi-leg capacity check | Reject opportunities when required legs cannot be traded in the intended ratio |
| Session protection | Process-level lock and bounded reconnect attempts |

The hedge engine accounts for underlying-specific exposure, remaining position capacity and executable market liquidity. It performs a bounded number of hedge attempts and refreshes positions after fills.

## Observed simulation results

The final reported observation window lasted **50 minutes 34 seconds**, covering 274 completed cycles.

| Metric | Observed result |
| --- | ---: |
| Candidate arbitrage signals | 91 |
| Capacity/liquidity rejections | 85 |
| Executed active transactions | 6 |
| Confirmed private trades | 13 |
| Active ETF volume | 120 units |
| Active futures volume | 30 units |
| Confirmed passive option fill | 5 lots |
| Cash-delta range | -546.58 to -276.62 |
| Account-wide P&L change | +39.00 |

The high rejection count illustrates the importance of pre-trade capacity controls. Account P&L included legacy positions, so its change cannot be attributed exclusively to the submitted strategy. The simulation also experienced repeated connectivity interruptions, limiting continuous passive quoting. A complete uninterrupted one-hour benchmark was unavailable.

## Repository contents

| File | Purpose |
| --- | --- |
| [MATH2991_Assignment2_Report_and_Algorithm.ipynb](MATH2991_Assignment2_Report_and_Algorithm.ipynb) | Full project report, mathematical derivations, development history, diagnostic results and executable algorithm |
| [Assignment2_FINAL_CLEAN_SUBMISSION.ipynb](Assignment2_FINAL_CLEAN_SUBMISSION.ipynb) | Consolidated final implementation in a single executable code cell |

## Getting started

### Requirements

- Python 3.10 (the notebook was developed with Python 3.10.17)
- Jupyter Notebook or JupyterLab
- NumPy and pandas
- Access to the course-provided Optibook Python client and simulated exchange
- A Unix-like environment (the session lock uses Python's `fcntl` module)

Install the general Python dependencies:

```bash
python -m pip install jupyter numpy pandas
```

Configure the Optibook client using the course-provided environment and authorized exchange access.

### Running the simulation

1. Open the consolidated final notebook in Jupyter.
2. Confirm that only one notebook kernel and one Optibook exchange session are active.
3. Review the global trading and risk parameters.
4. For a short diagnostic run, change the final `run_trading_loop` call from `max_cycles=None` to a small positive integer, such as `5`.
5. Execute the code cell and monitor the printed cycle summaries, P&L, delta, fills and quotation status.

The default configuration runs continuously against the simulated exchange. Running the cell submits simulated orders when the relevant conditions are satisfied. Verify order status and clear outstanding quotes through the exchange after stopping a session.

## Limitations and future development

- Evaluate performance on an uninterrupted session with a clean starting portfolio.
- Improve multi-leg execution synchronization and transaction-cost-adjusted signal selection.
- Calibrate an implied-volatility surface across option strikes and maturities.
- Improve quote-state reconciliation after connection loss and measure continuous quoting uptime.
- Extend inventory management to account for concentration across individual basket constituents.

## Technologies

Python · Jupyter · NumPy · pandas · Optibook API · Black-76 · IOC execution · market microstructure · portfolio risk management

## Project context

UNSW MATH2991 coursework | 2026

The implementation is intended for an educational simulated trading environment.
