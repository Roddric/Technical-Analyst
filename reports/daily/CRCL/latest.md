# Daily Technical Report — Circle Internet Group (CRCL)

- Generated: 2026-12-19T01:34:08.037511+00:00
- Latest daily market bar: 2026-12-17
- Explicit data refresh: successful
- Scope: technical analysis only; latest daily bars are not tick-level real-time quotes.

## 1. Stock overview

Price is **44.86**, versus a 2026-06-22–2026-12-17 range of 39.22–103.28. It is -56.56% from the period high and 14.38% from the period low.

## 2. Trend analysis

- SMA20 / SMA50 / SMA200: 46.75 / 63.89 / 83.56.
- Price position: SMA20 **below**, SMA50 **below**, SMA200 **below**.
- EMA20 / EMA50: 48.48 / 59.48; stack **bearish**.
- Latest SMA50/200 event: death_cross (2026-11-05).

## 3. Momentum

- RSI(14): **38.00** (neutral); divergence **none**.
- MACD / signal / histogram: -5.7616 / -6.3920 / 0.6304.
- MACD state: **bullish**, histogram **expanding**.

## 4. Volatility

- Bollinger lower / mid / upper: 40.63 / 46.75 / 52.87; %B 0.346.
- Squeeze: **False**; volatility **contracting**.
- ATR(14): 3.8334 (8.55% of price); expected daily range 3.83.

## 5. Volume

- OBV trend **falling**, strength **moderate**.
- Price confirmation: **True**; divergence **none**.

## 6. Key levels

- Quick 60-bar support / resistance: 39.22 / 95.39.
- Distance to support / resistance: 12.57% / 112.64%; range reward:risk 8.96.

**Confirmed supports**

- 43.35 (2 touches; last 2026-12-04; -3.37% from price)

**Confirmed resistances**

- 51.03 (3 touches; last 2026-12-09; 13.75% from price)
- 55.31 (1 touches; last 2026-02-12; 23.29% from price)
- 59.54 (5 touches; last 2026-08-03; 32.72% from price)

Dominant swing: **down**, 140.00 (2026-05-12) to 43.11 (2026-11-25). Nearest Fibonacci level is 0.236 at 65.98 (47.08% from price).

## 7. Indicator conflicts and risks

- Trend stack is **bearish** while MACD is **bullish**; disagreement here is a live trend/momentum conflict, not something to smooth over.
- RSI divergence is **none** and price/OBV confirmation is **True**.
- Bollinger squeeze is **False** while ATR-based volatility is **contracting**.
- Circle has a comparatively short public-market history; long-horizon statistics and any validation score require extra caution.

## 8. Mechanical summary and bias

The council state is **flat**, conviction **0.000**, effective breadth **0.00**, and veto **True**. The council is the only validated directional verdict; the classic indicators above remain descriptive.

```json
{
  "direction": "flat",
  "conviction": 0.0,
  "effective_breadth": 0.0,
  "entry": 44.86,
  "stop": 44.86,
  "target": 44.86,
  "long_only_suppressed": false
}
```

## 9. Seven-day report review

Compared with **5** prior report(s) from 2026-12-10 through 2026-12-17, price changed **-2.22%**. RSI ranged from 27.95 to 38.00. Council state changed 2 time(s).

| market date | price | RSI | EMA stack | MACD | council | conviction |
|---|---:|---:|---|---|---|---:|
| 2026-12-10 | 45.88 | 33.44 | bearish | bullish | flat | 0.000 |
| 2026-12-11 | 44.08 | 31.48 | bearish | bullish | flat | 0.000 |
| 2026-12-14 | 43.35 | 30.69 | bearish | bullish | flat | 0.000 |
| 2026-12-15 | 41.17 | 28.40 | bearish | bullish | long | 0.124 |
| 2026-12-16 | 40.71 | 27.95 | bearish | bullish | flat | 0.000 |
| 2026-12-17 | 44.86 | 38.00 | bearish | bullish | flat | 0.000 |

## 10. Backtesting and validation

Archived-signal scorecard: **insufficient sample**. At a 5-bar horizon, 13 directional report(s) have matured, 1 are pending, and 83 were honest abstentions.
Observed directional hit rate is 53.85% and mean signed forward return is -1.25%.
No performance claim is made until at least 20 directional reports mature. This is prospective validation of archived calls—not a replacement for a cost-aware portfolio backtest with slippage, turnover, and benchmark comparison.
