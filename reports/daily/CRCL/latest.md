# Daily Technical Report — Circle Internet Group (CRCL)

- Generated: 2027-01-01T02:59:35.397847+00:00
- Latest daily market bar: 2026-12-31
- Explicit data refresh: successful
- Scope: technical analysis only; latest daily bars are not tick-level real-time quotes.

## 1. Stock overview

Price is **43.89**, versus a 2026-07-06–2026-12-31 range of 39.22–103.28. It is -57.50% from the period high and 11.91% from the period low.

## 2. Trend analysis

- SMA20 / SMA50 / SMA200: 45.12 / 57.13 / 80.43.
- Price position: SMA20 **below**, SMA50 **below**, SMA200 **below**.
- EMA20 / EMA50: 46.72 / 55.30; stack **bearish**.
- Latest SMA50/200 event: death_cross (2026-11-05).

## 3. Momentum

- RSI(14): **38.28** (neutral); divergence **bullish**.
- MACD / signal / histogram: -2.9872 / -3.8403 / 0.8531.
- MACD state: **bullish**, histogram **contracting**.

## 4. Volatility

- Bollinger lower / mid / upper: 41.14 / 45.12 / 49.09; %B 0.345.
- Squeeze: **True**; volatility **contracting**.
- ATR(14): 3.1555 (7.19% of price); expected daily range 3.16.

## 5. Volume

- OBV trend **rising**, strength **weak**.
- Price confirmation: **False**; divergence **bullish_accumulation**.

## 6. Key levels

- Quick 60-bar support / resistance: 39.22 / 92.17.
- Distance to support / resistance: 10.64% / 110.00%; range reward:risk 10.34.

**Confirmed supports**

- 43.35 (2 touches; last 2026-12-04; -1.23% from price)
- 39.22 (1 touches; last 2026-12-16; -10.64% from price)

**Confirmed resistances**

- 50.45 (4 touches; last 2026-12-24; 14.95% from price)
- 55.31 (1 touches; last 2026-02-12; 26.02% from price)
- 58.98 (4 touches; last 2026-08-03; 34.38% from price)

Dominant swing: **down**, 140.00 (2026-05-12) to 39.22 (2026-12-16). Nearest Fibonacci level is 0.236 at 63.00 (43.54% from price).

## 7. Indicator conflicts and risks

- Trend stack is **bearish** while MACD is **bullish**; disagreement here is a live trend/momentum conflict, not something to smooth over.
- RSI divergence is **bullish** and price/OBV confirmation is **False**.
- Bollinger squeeze is **True** while ATR-based volatility is **contracting**.
- Circle has a comparatively short public-market history; long-horizon statistics and any validation score require extra caution.

## 8. Mechanical summary and bias

The council state is **flat**, conviction **0.000**, effective breadth **0.00**, and veto **True**. The council is the only validated directional verdict; the classic indicators above remain descriptive.

```json
{
  "direction": "flat",
  "conviction": 0.0,
  "effective_breadth": 0.0,
  "entry": 43.89,
  "stop": 43.89,
  "target": 43.89,
  "long_only_suppressed": false
}
```

## 9. Seven-day report review

Compared with **4** prior report(s) from 2026-12-24 through 2026-12-31, price changed **-8.39%**. RSI ranged from 36.80 to 45.14. Council state changed 0 time(s).

| market date | price | RSI | EMA stack | MACD | council | conviction |
|---|---:|---:|---|---|---|---:|
| 2026-12-24 | 47.91 | 45.14 | bearish | bullish | flat | 0.000 |
| 2026-12-28 | 46.28 | 41.97 | bearish | bullish | flat | 0.000 |
| 2026-12-29 | 45.03 | 39.67 | bearish | bullish | flat | 0.000 |
| 2026-12-30 | 43.38 | 36.80 | bearish | bullish | flat | 0.000 |
| 2026-12-31 | 43.89 | 38.28 | bearish | bullish | flat | 0.000 |

## 10. Backtesting and validation

Archived-signal scorecard: **insufficient sample**. At a 5-bar horizon, 14 directional report(s) have matured, 0 are pending, and 90 were honest abstentions.
Observed directional hit rate is 57.14% and mean signed forward return is -0.14%.
No performance claim is made until at least 20 directional reports mature. This is prospective validation of archived calls—not a replacement for a cost-aware portfolio backtest with slippage, turnover, and benchmark comparison.
