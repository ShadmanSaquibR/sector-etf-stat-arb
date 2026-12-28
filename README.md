# Sector ETF Statistical Arbitrage

A replication and extension of Avellaneda and Lee (2010) on U.S. common stocks, 2014 to 2025. Each stock's daily returns are regressed on its sector ETF, the cumulative residual is modelled as a mean-reverting Ornstein–Uhlenbeck process, and the strategy buys stocks far below equilibrium, shorts stocks far above it, and hedges every sector daily with its ETF. Nine refinements were tested in two phases, each with a selection rule fixed before any run, and the selected version was tested out of sample.

**Paper:** [`paper/sector_etf_stat_arb.pdf`](paper/sector_etf_stat_arb.pdf)

---

## How It Works

### Pipeline Architecture

```mermaid
graph TD;
	pull([WRDS pull: CRSP, Compustat, Fama-French])
	screen(daily universe screen)
	signal(60-day OLS on sector ETF + AR1 s-score)
	backtest(backtest engine: entries, exits, ETF hedges, costs)
	phase1(Phase 1: 5 refinements, 32 versions)
	phase2(Phase 2: 4 refinements, 24 versions)
	pick(pick rule fixed before the runs)
	oos([locked out-of-sample run, 2024-2025])
	pull --> screen --> signal --> backtest
	backtest --> phase1 --> pick
	backtest --> phase2 --> pick
	pick --> oos
```

### Signal and Trading Rules

| Step | What it does |
|---|---|
| Universe | CRSP point-in-time common stocks above $1B market cap, $5 price and $10M daily volume, top 100 per sector, 10 SPDR sector ETFs (Utilities excluded) |
| Signal | 60-day regression of each stock on its sector ETF; AR(1) fit of the cumulative residual gives the mean-reversion speed κ and the s-score |
| Entry | κ > 8.4 and s < −1.25 (long) or s > 1.25 (short), $1M per name, at most 100 names per side on $50M equity |
| Exit | Long at s > −0.50, short at s < 0.75 |
| Hedge | Each sector's net beta exposure offset daily with its ETF |
| Costs | 2 bps per dollar traded (0 to 10 bps tested) |

### Refinements

| Phase | Refinement | Result |
|---|---|---|
| 1 | TT: signals in trading time (volume-adjusted returns) | Kept |
| 1 | EF: skip entries near earnings | Dropped |
| 1 | OV: SPY overlay from the book's trailing beta | Dropped |
| 1 | IV: inverse residual-volatility sizing | Kept |
| 1 | TS: 30-day time stop | Kept |
| 2 | RB: Huber robust betas | Dropped |
| 2 | HB: 10% hedge rebalancing band | Dropped |
| 2 | ET: entry threshold 1.75 | Dropped |
| 2 | FH: SPY hedge from position-level betas | Dropped |

---

## Results

| Version | Period | Sharpe, net of 2 bps | Sharpe, before costs | Ann. return (net) | Beta to SPY | Max drawdown |
|---|---|---|---|---|---|---|
| Baseline | In-sample, 2014–2023 | 0.31 | 0.54 | 6.6% | 0.33 | 57.4% |
| Final version (TT+IV+TS) | In-sample, 2014–2023 | 0.69 | 1.01 | 11.2% | 0.19 | 45.1% |
| Final version (TT+IV+TS) | Out-of-sample, 2024–2025 | 0.83 | 1.19 | 12.3% | 0.18 | 15.0% |

- The final version beats the baseline in-sample at p = 0.016 (volatility-matched paired test, Newey–West). Its deflated Sharpe ratio is 0.82 with 54 trials.
- Out of sample, the Sharpe ratio is consistent with the in-sample result but not significantly different from zero (p = 0.22).
- The strategy breaks even at about 6.5 bps per dollar traded, and short-term reversal and momentum explain most of the return.

![Out-of-sample](figures/oos_2024_2025.png)

---

## Stack

- **Data**: WRDS (CRSP daily stock file, Compustat GICS history and earnings dates, Fama–French factors), Kenneth French data library
- **Backtest**: pandas, NumPy (point-in-time engine, no backtesting libraries)
- **Statistics**: SciPy (Newey–West tests, deflated Sharpe ratio, factor regressions)
- **Figures**: Matplotlib
- **Environment**: Google Colab with Google Drive storage

---

## Setup

```bash
pip install -r requirements.txt
```

Open `notebooks/stat_arb_backtest.ipynb` in Google Colab. You need a WRDS account with CRSP and Compustat access; Section 2 asks for your login, so the password never goes in the notebook. The data are not included, since the WRDS license does not allow redistribution.

---

## Usage

1. Run Sections 1 to 4 to set up, pull the in-sample data and load the engine.
2. Section 5 runs the baseline; Sections 6 and 8 run the Phase 1 and Phase 2 refinements and apply each pick rule. A backtest takes about one minute per version.
3. Sections 7 and 9 run the out-of-sample tests. Each is gated by flags and writes a lock file, so it runs once and reruns load the saved result.

| Folder | Contents |
|---|---|
| `notebooks/` | Data pull, engine and both phases (Sections 1 to 9) |
| `paper/` | Full write-up (PDF and Word) |
| `figures/` | Main figures from the paper |

---

## Authors

Debby Zhao, Wenhao Tang, Zifeng Gao, Shuning Sabrina Wang, Shadman Saquib Rahman. Phase 2 by Shadman Saquib Rahman.
