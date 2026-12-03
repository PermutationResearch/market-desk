# Market Desk

Standalone market-data utilities from Permutation Research's Market Desk. They transform observed trades and quotes into time series and keep source coverage visible.

| Module | Purpose |
| --- | --- |
| `candles.mjs` | Group fills into OHLCV candles. |
| `stock-flow.mjs` | Track rolling flow and preserve the distinction between observed swaps and verified settlement. |
| `stock-quote-momentum.mjs` | Measure momentum and intraday volatility from timestamped quote midpoints. |
| `market-snapshot.mjs` | Read chain data at a consistent block. |
| `coverage.mjs` | Summarize feed coverage and freshness. |
| `symbol-key.mjs` | Build ticker keys and labels. |

The modules are native ECMAScript modules. Run `node --test tests/*.test.mjs` from this directory. The tests use local fixtures and require no exchange or brokerage account.
