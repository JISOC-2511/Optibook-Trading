# Optibook Trading Algorithms (UNSW MATH2991)

Two automated trading algorithms written in Python for **MATH2991 Data and Algorithms in Trading** at UNSW, a course taught with Optiver. Both run live against other students' algorithms on Optibook, Optiver's simulated exchange.

| Notebook | Strategy | Instruments | Team |
| --- | --- | --- | --- |
| `pair_trading.ipynb` | Dual-listing arbitrage plus passive market making | ASML, ASML_DUAL | Individual |
| `index_arbitrage_and_options.ipynb` | Index arbitrage plus options market making with delta hedging | OB5X ETF, 3 OB5X futures, 5-stock basket, OB5X Dec-26 080 call and put | Team of three |

## 1. Dual-listing arbitrage and market making

ASML and ASML_DUAL are two listings of the same stock, so their prices should match. The algorithm runs two components:

- **Active arbitrage.** When one listing's best bid is above the other's best ask by more than a threshold, it sells the expensive listing and buys the cheap one with immediate-or-cancel (IOC) orders, so no resting order is exposed.
- **Adaptive sizing.** Trade size scales with the z-score of the current spread against the last 300 observations, so the algorithm trades small on ordinary gaps and large on rare ones instead of using up its position limit early.
- **Passive market making.** It quotes both sides around a volume-weighted fair value, requoting when the fair value moves by more than $0.10.

**Result:** total P/L of 743.2 on 897 lots of active volume.

## 2. Index arbitrage and options market making

**Index arbitrage.** The OB5X index trades in four forms: an ETF, three futures and a basket of five stocks. The algorithm converts all of them to one index scale (weighted basket, discounted futures, un-scaled ETF). It then buys the cheapest form and sells the most expensive one when the gap is large enough. Key design choices:

- A gap must persist across consecutive scans before trading, which filters out stale single-tick quotes.
- Trade size is the minimum of book depth, hard position limit headroom, a softer position cap, and an adaptive per-instrument limit based on recent opportunity size.
- Partial fills on multi-leg trades are detected after every trade. Small residuals are chased immediately; large ones go into a tracking-error ledger that is worked down over time, with a circuit breaker on legs whose residual grows too large.

**Options market making.** The algorithm quotes two-sided markets in the OB5X Dec-26 080 call and put:

- Fair value comes from Black-76 off the futures price, using volatility estimated from the market (about 150%) instead of the default assumption.
- Quotes lean against current inventory so the book tends to flatten itself.
- Quotes are only replaced when fair value moves past an absolute or relative threshold, to keep queue priority.
- Portfolio delta is hedged with the Dec-26 future, but only once it exceeds a band, to avoid paying the spread on one-lot adjustments.

## What we learned

- Most apparent arbitrage was noise from stale quotes; requiring persistence mattered more than speed.
- Partial fills turn a "risk-free" arbitrage into an open position, so fill reconciliation is a core part of the strategy, not an afterthought.
- Hedging every tick lost money to the bid-ask spread; a hedge band fixed it.
- The given volatility assumption made our option quotes far from the market; estimating volatility from the market was the biggest single improvement.

## Running the code

The notebooks need access to the Optibook exchange, which was provided through the course, so they cannot be run without course credentials. Install dependencies with:

```
pip install -r requirements.txt
```

## Authors

Nelson Luo (individual notebook). Team notebook: Nelson Luo, Harold Schneider and Jessica Xu.
