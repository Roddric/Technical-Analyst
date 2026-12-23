# Daily Technical Report — Circle Internet Group (CRCL)

- Generated: 2026-12-23T02:41:05.389091+00:00
- Latest daily market bar: 2026-12-21
- Explicit data refresh: successful
- Scope: technical analysis only; latest daily bars are not tick-level real-time quotes.

## 1. Stock overview

Price is **46.18**, versus a 2026-06-24–2026-12-21 range of 39.22–103.28. It is -55.29% from the period high and 17.75% from the period low.

## 2. Trend analysis

- SMA20 / SMA50 / SMA200: 46.37 / 62.42 / 82.98.
- Price position: SMA20 **below**, SMA50 **below**, SMA200 **below**.
- EMA20 / EMA50: 48.01 / 58.43; stack **bearish**.
- Latest SMA50/200 event: death_cross (2026-11-05).

## 3. Momentum

- RSI(14): **40.93** (neutral); divergence **bullish**.
- MACD / signal / histogram: -4.8525 / -5.9114 / 1.0589.
- MACD state: **bullish**, histogram **expanding**.

## 4. Volatility

- Bollinger lower / mid / upper: 40.72 / 46.37 / 52.02; %B 0.483.
- Squeeze: **False**; volatility **contracting**.
- ATR(14): 3.6851 (7.98% of price); expected daily range 3.69.

## 5. Volume

- OBV trend **falling**, strength **weak**.
- Price confirmation: **True**; divergence **none**.

## 6. Key levels

- Quick 60-bar support / resistance: 39.22 / 92.17.
- Distance to support / resistance: 15.07% / 99.59%; range reward:risk 6.61.

**Confirmed supports**

- 43.35 (2 touches; last 2026-12-04; -6.13% from price)
- 39.22 (1 touches; last 2026-12-16; -15.07% from price)

**Confirmed resistances**

- 51.03 (3 touches; last 2026-12-09; 10.50% from price)
- 55.31 (1 touches; last 2026-02-12; 19.77% from price)
- 59.54 (5 touches; last 2026-08-03; 28.93% from price)

Dominant swing: **down**, 140.00 (2026-05-12) to 39.22 (2026-12-16). Nearest Fibonacci level is 0.236 at 63.00 (36.42% from price).

## 7. Indicator conflicts and risks

- Trend stack is **bearish** while MACD is **bullish**; disagreement here is a live trend/momentum conflict, not something to smooth over.
- RSI divergence is **bullish** and price/OBV confirmation is **True**.
- Bollinger squeeze is **False** while ATR-based volatility is **contracting**.
- Circle has a comparatively short public-market history; long-horizon statistics and any validation score require extra caution.

## 8. Mechanical summary and bias

The council state is **flat**, conviction **0.000**, effective breadth **0.00**, and veto **True**. The council is the only validated directional verdict; the classic indicators above remain descriptive.

```json
{
  "direction": "flat",
  "conviction": 0.0,
  "effective_breadth": 0.0,
  "entry": 46.18,
  "stop": 46.18,
  "target": 46.18,
  "long_only_suppressed": false
}
```

## 9. Seven-day report review

Compared with **4** prior report(s) from 2026-12-14 through 2026-12-21, price changed **6.53%**. RSI ranged from 27.95 to 40.93. Council state changed 2 time(s).

| market date | price | RSI | EMA stack | MACD | council | conviction |
|---|---:|---:|---|---|---|---:|
| 2026-12-14 | 43.35 | 30.69 | bearish | bullish | flat | 0.000 |
| 2026-12-15 | 41.17 | 28.40 | bearish | bullish | long | 0.124 |
| 2026-12-16 | 40.71 | 27.95 | bearish | bullish | flat | 0.000 |
| 2026-12-17 | 44.86 | 38.00 | bearish | bullish | flat | 0.000 |
| 2026-12-21 | 46.18 | 40.93 | bearish | bullish | flat | 0.000 |

## 10. Backtesting and validation

Archived-signal scorecard: **insufficient sample**. At a 5-bar horizon, 13 directional report(s) have matured, 1 are pending, and 84 were honest abstentions.
Observed directional hit rate is 53.85% and mean signed forward return is -1.25%.
No performance claim is made until at least 20 directional reports mature. This is prospective validation of archived calls—not a replacement for a cost-aware portfolio backtest with slippage, turnover, and benchmark comparison.
