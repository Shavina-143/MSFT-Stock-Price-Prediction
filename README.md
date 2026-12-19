# MSFT Stock Price Prediction — 6BUIS017W CWK2 (Task A)

Next-trading-day prediction of Microsoft (MSFT) adjusted close, run as a gated, pre-registered experiment.

## Data
- Source: Yahoo Finance daily bars for MSFT, extracted 19 Dec 2026
- Window: 17 Dec 2021 – 18 Dec 2026 (1,256 trading days); price field: `Adj Close`
- Snapshot: `data/MSFT_daily_2021-12-17_2026-12-18.csv` (dividends in `data/MSFT_dividends.json`)

## Design
| Block | Dates | Rows |
|---|---|---|
| Train | 2022-03-01 → 2024-12-30 | 713 |
| Validation | 2025-01-02 → 2025-12-30 | 249 |
| Test (scored once) | 2026-01-02 → 2026-12-17 | 242 |
| Inference | features of 2026-12-18 → forecast for 2026-12-21 | 1 |

Target = next trading day's adjusted close. Random seed = 42.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook MSFT_CWK2_TaskA.ipynb   # Run All
```
The notebook reads the CSV snapshot so results are reproducible. Set `REFRESH = True` to re-download with yfinance.

## Outputs
- `figures/` — every chart in the notebook
- `outputs/test_results.csv`, `outputs/gate_summary.csv`, `outputs/frozen_decisions.json`, `outputs/results_summary.json`
