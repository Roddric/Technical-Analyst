# Daily Technical Report — Circle Internet Group (CRCL)

- Generated: 2026-12-24T02:50:32.742719+00:00
- Latest daily market bar: 2026-12-22
- Explicit data refresh: successful
- Scope: technical analysis only; latest daily bars are not tick-level real-time quotes.

## 1. Stock overview

Price is **46.59**, versus a 2026-06-25–2026-12-22 range of 39.22–103.28. It is -54.89% from the period high and 18.79% from the period low.

## 2. Trend analysis

- SMA20 / SMA50 / SMA200: 46.13 / 61.67 / 82.66.
- Price position: SMA20 **above**, SMA50 **below**, SMA200 **below**.
- EMA20 / EMA50: 47.88 / 57.97; stack **bearish**.
- Latest SMA50/200 event: death_cross (2026-11-05).

## 3. Momentum

- RSI(14): **41.88** (neutral); divergence **bullish**.
- MACD / signal / histogram: -4.4040 / -5.6100 / 1.2059.
- MACD state: **bullish**, histogram **expanding**.

## 4. Volatility

- Bollinger lower / mid / upper: 40.96 / 46.13 / 51.30; %B 0.544.
- Squeeze: **False**; volatility **contracting**.
- ATR(14): 3.5640 (7.65% of price); expected daily range 3.56.

## 5. Volume

- OBV trend **rising**, strength **weak**.
- Price confirmation: **False**; divergence **bullish_accumulation**.

## 6. Key levels

- Quick 60-bar support / resistance: 39.22 / 92.17.
- Distance to support / resistance: 15.82% / 97.83%; range reward:risk 6.18.

**Confirmed supports**

- 43.35 (2 touches; last 2026-12-04; -6.95% from price)
- 39.22 (1 touches; last 2026-12-16; -15.82% from price)

**Confirmed resistances**

- 51.03 (3 touches; last 2026-12-09; 9.53% from price)
- 55.31 (1 touches; last 2026-02-12; 18.72% from price)
- 58.98 (4 touches; last 2026-08-03; 26.59% from price)

Dominant swing: **down**, 140.00 (2026-05-12) to 39.22 (2026-12-16). Nearest Fibonacci level is 0.236 at 63.00 (35.22% from price).

## 7. Indicator conflicts and risks

- Trend stack is **bearish** while MACD is **bullish**; disagreement here is a live trend/momentum conflict, not something to smooth over.
- RSI divergence is **bullish** and price/OBV confirmation is **False**.
- Bollinger squeeze is **False** while ATR-based volatility is **contracting**.
- Circle has a comparatively short public-market history; long-horizon statistics and any validation score require extra caution.

## 8. Mechanical summary and bias

The council state is **flat**, conviction **0.000**, effective breadth **0.00**, and veto **True**. The council is the only validated directional verdict; the classic indicators above remain descriptive.

```json
{
  "direction": "flat",
  "conviction": 0.0,
  "effective_breadth": 0.0,
  "entry": 46.59,
  "stop": 46.59,
  "target": 46.59,
  "long_only_suppressed": false
}
```

## 9. Seven-day report review

Compared with **4** prior report(s) from 2026-12-15 through 2026-12-22, price changed **13.16%**. RSI ranged from 27.95 to 41.88. Council state changed 1 time(s).

| market date | price | RSI | EMA stack | MACD | council | conviction |
|---|---:|---:|---|---|---|---:|
| 2026-12-15 | 41.17 | 28.40 | bearish | bullish | long | 0.124 |
| 2026-12-16 | 40.71 | 27.95 | bearish | bullish | flat | 0.000 |
| 2026-12-17 | 44.86 | 38.00 | bearish | bullish | flat | 0.000 |
| 2026-12-21 | 46.18 | 40.93 | bearish | bullish | flat | 0.000 |
| 2026-12-22 | 46.59 | 41.88 | bearish | bullish | flat | 0.000 |

## 10. Backtesting and validation

Archived-signal scorecard: **insufficient sample**. At a 5-bar horizon, 14 directional report(s) have matured, 0 are pending, and 85 were honest abstentions.
Observed directional hit rate is 57.14% and mean signed forward return is -0.14%.
No performance claim is made until at least 20 directional reports mature. This is prospective validation of archived calls—not a replacement for a cost-aware portfolio backtest with slippage, turnover, and benchmark comparison.
