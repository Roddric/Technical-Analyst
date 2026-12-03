# Daily Technical Report — Circle Internet Group (CRCL)

- Generated: 2026-12-03T21:40:06.421242+00:00
- Latest daily market bar: 2026-12-03
- Explicit data refresh: successful
- Scope: technical analysis only; latest daily bars are not tick-level real-time quotes.

## 1. Stock overview

Price is **45.61**, versus a 2026-06-05–2026-12-03 range of 43.11–103.28. It is -55.84% from the period high and 5.80% from the period low.

## 2. Trend analysis

- SMA20 / SMA50 / SMA200: 55.93 / 71.91 / 85.35.
- Price position: SMA20 **below**, SMA50 **below**, SMA200 **below**.
- EMA20 / EMA50: 55.99 / 66.92; stack **bearish**.
- Latest SMA50/200 event: death_cross (2026-11-05).

## 3. Momentum

- RSI(14): **28.34** (oversold); divergence **none**.
- MACD / signal / histogram: -7.5182 / -7.6035 / 0.0853.
- MACD state: **bullish**, histogram **contracting**.

## 4. Volatility

- Bollinger lower / mid / upper: 39.82 / 55.93 / 72.03; %B 0.180.
- Squeeze: **False**; volatility **contracting**.
- ATR(14): 4.5994 (10.08% of price); expected daily range 4.60.

## 5. Volume

- OBV trend **falling**, strength **moderate**.
- Price confirmation: **True**; divergence **none**.

## 6. Key levels

- Quick 60-bar support / resistance: 43.11 / 99.97.
- Distance to support / resistance: 5.48% / 119.18%; range reward:risk 21.74.

**Confirmed supports**

- 43.11 (1 touches; last 2026-11-25; -5.48% from price)

**Confirmed resistances**

- 49.90 (1 touches; last 2026-02-05; 9.41% from price)
- 55.31 (1 touches; last 2026-02-12; 21.27% from price)
- 59.54 (5 touches; last 2026-08-03; 30.54% from price)

Dominant swing: **down**, 140.00 (2026-05-12) to 43.11 (2026-11-25). Nearest Fibonacci level is 0.236 at 65.98 (44.66% from price).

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
  "entry": 45.61,
  "stop": 45.61,
  "target": 45.61,
  "long_only_suppressed": false
}
```

## 9. Seven-day report review

Compared with **3** prior report(s) from 2026-11-27 through 2026-12-03, price changed **-7.47%**. RSI ranged from 28.34 to 33.61. Council state changed 0 time(s).

| market date | price | RSI | EMA stack | MACD | council | conviction |
|---|---:|---:|---|---|---|---:|
| 2026-11-27 | 49.29 | 29.32 | bearish | bearish | flat | 0.000 |
| 2026-11-30 | 48.35 | 28.53 | bearish | bearish | flat | 0.000 |
| 2026-12-02 | 50.73 | 33.61 | bearish | bullish | flat | 0.000 |
| 2026-12-03 | 45.61 | 28.34 | bearish | bullish | flat | 0.000 |

## 10. Backtesting and validation

Archived-signal scorecard: **insufficient sample**. At a 5-bar horizon, 13 directional report(s) have matured, 0 are pending, and 74 were honest abstentions.
Observed directional hit rate is 53.85% and mean signed forward return is -1.25%.
No performance claim is made until at least 20 directional reports mature. This is prospective validation of archived calls—not a replacement for a cost-aware portfolio backtest with slippage, turnover, and benchmark comparison.
