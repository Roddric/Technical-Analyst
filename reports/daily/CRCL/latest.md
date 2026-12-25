# Daily Technical Report — Circle Internet Group (CRCL)

- Generated: 2026-12-25T02:41:30.751063+00:00
- Latest daily market bar: 2026-12-24
- Explicit data refresh: successful
- Scope: technical analysis only; latest daily bars are not tick-level real-time quotes.

## 1. Stock overview

Price is **47.91**, versus a 2026-06-29–2026-12-24 range of 39.22–103.28. It is -53.61% from the period high and 22.16% from the period low.

## 2. Trend analysis

- SMA20 / SMA50 / SMA200: 46.07 / 60.29 / 81.98.
- Price position: SMA20 **above**, SMA50 **below**, SMA200 **below**.
- EMA20 / EMA50: 47.79 / 57.16; stack **bearish**.
- Latest SMA50/200 event: death_cross (2026-11-05).

## 3. Momentum

- RSI(14): **45.14** (neutral); divergence **bullish**.
- MACD / signal / histogram: -3.5227 / -4.9324 / 1.4096.
- MACD state: **bullish**, histogram **expanding**.

## 4. Volatility

- Bollinger lower / mid / upper: 40.97 / 46.07 / 51.17; %B 0.681.
- Squeeze: **False**; volatility **contracting**.
- ATR(14): 3.3234 (6.94% of price); expected daily range 3.32.

## 5. Volume

- OBV trend **rising**, strength **weak**.
- Price confirmation: **False**; divergence **bullish_accumulation**.

## 6. Key levels

- Quick 60-bar support / resistance: 39.22 / 92.17.
- Distance to support / resistance: 18.14% / 92.38%; range reward:risk 5.09.

**Confirmed supports**

- 43.35 (2 touches; last 2026-12-04; -9.52% from price)
- 39.22 (1 touches; last 2026-12-16; -18.14% from price)

**Confirmed resistances**

- 51.03 (3 touches; last 2026-12-09; 6.51% from price)
- 55.31 (1 touches; last 2026-02-12; 15.45% from price)
- 58.98 (4 touches; last 2026-08-03; 23.11% from price)

Dominant swing: **down**, 140.00 (2026-05-12) to 39.22 (2026-12-16). Nearest Fibonacci level is 0.236 at 63.00 (31.50% from price).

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
  "entry": 47.91,
  "stop": 47.91,
  "target": 47.91,
  "long_only_suppressed": false
}
```

## 9. Seven-day report review

Compared with **3** prior report(s) from 2026-12-17 through 2026-12-24, price changed **6.80%**. RSI ranged from 38.00 to 45.14. Council state changed 0 time(s).

| market date | price | RSI | EMA stack | MACD | council | conviction |
|---|---:|---:|---|---|---|---:|
| 2026-12-17 | 44.86 | 38.00 | bearish | bullish | flat | 0.000 |
| 2026-12-21 | 46.18 | 40.93 | bearish | bullish | flat | 0.000 |
| 2026-12-22 | 46.59 | 41.88 | bearish | bullish | flat | 0.000 |
| 2026-12-24 | 47.91 | 45.14 | bearish | bullish | flat | 0.000 |

## 10. Backtesting and validation

Archived-signal scorecard: **insufficient sample**. At a 5-bar horizon, 14 directional report(s) have matured, 0 are pending, and 86 were honest abstentions.
Observed directional hit rate is 57.14% and mean signed forward return is -0.14%.
No performance claim is made until at least 20 directional reports mature. This is prospective validation of archived calls—not a replacement for a cost-aware portfolio backtest with slippage, turnover, and benchmark comparison.
