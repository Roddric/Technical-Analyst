# Daily Technical Report — Circle Internet Group (CRCL)

- Generated: 2026-12-31T02:53:05.267387+00:00
- Latest daily market bar: 2026-12-30
- Explicit data refresh: successful
- Scope: technical analysis only; latest daily bars are not tick-level real-time quotes.

## 1. Stock overview

Price is **43.38**, versus a 2026-07-02–2026-12-30 range of 39.22–103.28. It is -58.00% from the period high and 10.61% from the period low.

## 2. Trend analysis

- SMA20 / SMA50 / SMA200: 45.44 / 57.97 / 80.87.
- Price position: SMA20 **below**, SMA50 **below**, SMA200 **below**.
- EMA20 / EMA50: 47.01 / 55.76; stack **bearish**.
- Latest SMA50/200 event: death_cross (2026-11-05).

## 3. Momentum

- RSI(14): **36.80** (neutral); divergence **bullish**.
- MACD / signal / histogram: -3.0797 / -4.0536 / 0.9739.
- MACD state: **bullish**, histogram **contracting**.

## 4. Volatility

- Bollinger lower / mid / upper: 40.90 / 45.44 / 49.99; %B 0.273.
- Squeeze: **True**; volatility **contracting**.
- ATR(14): 3.1907 (7.36% of price); expected daily range 3.19.

## 5. Volume

- OBV trend **falling**, strength **weak**.
- Price confirmation: **True**; divergence **none**.

## 6. Key levels

- Quick 60-bar support / resistance: 39.22 / 92.17.
- Distance to support / resistance: 9.59% / 112.47%; range reward:risk 11.73.

**Confirmed supports**

- 43.35 (2 touches; last 2026-12-04; -0.07% from price)
- 39.22 (1 touches; last 2026-12-16; -9.59% from price)

**Confirmed resistances**

- 50.45 (4 touches; last 2026-12-24; 16.30% from price)
- 55.31 (1 touches; last 2026-02-12; 27.50% from price)
- 58.98 (4 touches; last 2026-08-03; 35.96% from price)

Dominant swing: **down**, 140.00 (2026-05-12) to 39.22 (2026-12-16). Nearest Fibonacci level is 0.236 at 63.00 (45.23% from price).

## 7. Indicator conflicts and risks

- Trend stack is **bearish** while MACD is **bullish**; disagreement here is a live trend/momentum conflict, not something to smooth over.
- RSI divergence is **bullish** and price/OBV confirmation is **True**.
- Bollinger squeeze is **True** while ATR-based volatility is **contracting**.
- Circle has a comparatively short public-market history; long-horizon statistics and any validation score require extra caution.

## 8. Mechanical summary and bias

The council state is **flat**, conviction **0.000**, effective breadth **0.00**, and veto **True**. The council is the only validated directional verdict; the classic indicators above remain descriptive.

```json
{
  "direction": "flat",
  "conviction": 0.0,
  "effective_breadth": 0.0,
  "entry": 43.38,
  "stop": 43.38,
  "target": 43.38,
  "long_only_suppressed": false
}
```

## 9. Seven-day report review

Compared with **3** prior report(s) from 2026-12-24 through 2026-12-30, price changed **-9.46%**. RSI ranged from 36.80 to 45.14. Council state changed 0 time(s).

| market date | price | RSI | EMA stack | MACD | council | conviction |
|---|---:|---:|---|---|---|---:|
| 2026-12-24 | 47.91 | 45.14 | bearish | bullish | flat | 0.000 |
| 2026-12-28 | 46.28 | 41.97 | bearish | bullish | flat | 0.000 |
| 2026-12-29 | 45.03 | 39.67 | bearish | bullish | flat | 0.000 |
| 2026-12-30 | 43.38 | 36.80 | bearish | bullish | flat | 0.000 |

## 10. Backtesting and validation

Archived-signal scorecard: **insufficient sample**. At a 5-bar horizon, 14 directional report(s) have matured, 0 are pending, and 89 were honest abstentions.
Observed directional hit rate is 57.14% and mean signed forward return is -0.14%.
No performance claim is made until at least 20 directional reports mature. This is prospective validation of archived calls—not a replacement for a cost-aware portfolio backtest with slippage, turnover, and benchmark comparison.
