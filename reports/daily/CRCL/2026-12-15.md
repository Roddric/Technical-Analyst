# Daily Technical Report — Circle Internet Group (CRCL)

- Generated: 2026-12-15T16:07:15.238411+00:00
- Latest daily market bar: 2026-12-15
- Explicit data refresh: successful
- Scope: technical analysis only; latest daily bars are not tick-level real-time quotes.

## 1. Stock overview

Price is **41.17**, versus a 2026-06-17–2026-12-15 range of 40.78–103.28. It is -60.14% from the period high and 0.96% from the period low.

## 2. Trend analysis

- SMA20 / SMA50 / SMA200: 47.89 / 65.48 / 84.16.
- Price position: SMA20 **below**, SMA50 **below**, SMA200 **below**.
- EMA20 / EMA50: 49.76 / 60.88; stack **bearish**.
- Latest SMA50/200 event: death_cross (2026-11-05).

## 3. Momentum

- RSI(14): **28.40** (oversold); divergence **none**.
- MACD / signal / histogram: -6.1640 / -6.6363 / 0.4723.
- MACD state: **bullish**, histogram **contracting**.

## 4. Volatility

- Bollinger lower / mid / upper: 41.22 / 47.89 / 54.55; %B -0.004.
- Squeeze: **False**; volatility **contracting**.
- ATR(14): 3.9020 (9.48% of price); expected daily range 3.90.

## 5. Volume

- OBV trend **falling**, strength **moderate**.
- Price confirmation: **True**; divergence **none**.

## 6. Key levels

- Quick 60-bar support / resistance: 40.78 / 97.56.
- Distance to support / resistance: 0.95% / 136.97%; range reward:risk 144.59.

**Confirmed supports**

No confirmed swing-pivot zones on this side.

**Confirmed resistances**

- 43.35 (2 touches; last 2026-12-04; 5.30% from price)
- 51.03 (3 touches; last 2026-12-09; 23.95% from price)
- 55.31 (1 touches; last 2026-02-12; 34.35% from price)

Dominant swing: **down**, 140.00 (2026-05-12) to 43.11 (2026-11-25). Nearest Fibonacci level is 1.272 at 16.76 (-59.29% from price).

## 7. Indicator conflicts and risks

- Trend stack is **bearish** while MACD is **bullish**; disagreement here is a live trend/momentum conflict, not something to smooth over.
- RSI divergence is **none** and price/OBV confirmation is **True**.
- Bollinger squeeze is **False** while ATR-based volatility is **contracting**.
- Circle has a comparatively short public-market history; long-horizon statistics and any validation score require extra caution.

## 8. Mechanical summary and bias

The council state is **long**, conviction **0.124**, effective breadth **1.00**, and veto **False**. The council is the only validated directional verdict; the classic indicators above remain descriptive.

```json
{
  "direction": "long",
  "conviction": 0.124,
  "effective_breadth": 1.0,
  "entry": 41.17,
  "stop": 33.366,
  "target": 56.7779,
  "long_only_suppressed": false
}
```

## 9. Seven-day report review

Compared with **4** prior report(s) from 2026-12-08 through 2026-12-15, price changed **-11.31%**. RSI ranged from 28.40 to 36.90. Council state changed 1 time(s).

| market date | price | RSI | EMA stack | MACD | council | conviction |
|---|---:|---:|---|---|---|---:|
| 2026-12-08 | 46.42 | 31.56 | bearish | bullish | flat | 0.000 |
| 2026-12-09 | 48.78 | 36.90 | bearish | bullish | flat | 0.000 |
| 2026-12-10 | 45.88 | 33.44 | bearish | bullish | flat | 0.000 |
| 2026-12-11 | 44.08 | 31.48 | bearish | bullish | flat | 0.000 |
| 2026-12-15 | 41.17 | 28.40 | bearish | bullish | long | 0.124 |

## 10. Backtesting and validation

Archived-signal scorecard: **insufficient sample**. At a 5-bar horizon, 13 directional report(s) have matured, 1 are pending, and 80 were honest abstentions.
Observed directional hit rate is 53.85% and mean signed forward return is -1.25%.
No performance claim is made until at least 20 directional reports mature. This is prospective validation of archived calls—not a replacement for a cost-aware portfolio backtest with slippage, turnover, and benchmark comparison.
