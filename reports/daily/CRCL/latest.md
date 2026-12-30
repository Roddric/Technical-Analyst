# Daily Technical Report — Circle Internet Group (CRCL)

- Generated: 2026-12-30T02:53:00.683381+00:00
- Latest daily market bar: 2026-12-29
- Explicit data refresh: successful
- Scope: technical analysis only; latest daily bars are not tick-level real-time quotes.

## 1. Stock overview

Price is **45.03**, versus a 2026-07-01–2026-12-29 range of 39.22–103.28. It is -56.40% from the period high and 14.81% from the period low.

## 2. Trend analysis

- SMA20 / SMA50 / SMA200: 45.75 / 58.73 / 81.28.
- Price position: SMA20 **below**, SMA50 **below**, SMA200 **below**.
- EMA20 / EMA50: 47.40 / 56.27; stack **bearish**.
- Latest SMA50/200 event: death_cross (2026-11-05).

## 3. Momentum

- RSI(14): **39.67** (neutral); divergence **bullish**.
- MACD / signal / histogram: -3.1010 / -4.2971 / 1.1961.
- MACD state: **bullish**, histogram **contracting**.

## 4. Volatility

- Bollinger lower / mid / upper: 40.98 / 45.75 / 50.52; %B 0.424.
- Squeeze: **True**; volatility **contracting**.
- ATR(14): 3.2039 (7.11% of price); expected daily range 3.20.

## 5. Volume

- OBV trend **falling**, strength **weak**.
- Price confirmation: **True**; divergence **none**.

## 6. Key levels

- Quick 60-bar support / resistance: 39.22 / 92.17.
- Distance to support / resistance: 12.90% / 104.69%; range reward:risk 8.11.

**Confirmed supports**

- 43.35 (2 touches; last 2026-12-04; -3.73% from price)
- 39.22 (1 touches; last 2026-12-16; -12.90% from price)

**Confirmed resistances**

- 51.03 (3 touches; last 2026-12-09; 13.32% from price)
- 55.31 (1 touches; last 2026-02-12; 22.83% from price)
- 58.98 (4 touches; last 2026-08-03; 30.98% from price)

Dominant swing: **down**, 140.00 (2026-05-12) to 39.22 (2026-12-16). Nearest Fibonacci level is 0.236 at 63.00 (39.91% from price).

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
  "entry": 45.03,
  "stop": 45.03,
  "target": 45.03,
  "long_only_suppressed": false
}
```

## 9. Seven-day report review

Compared with **3** prior report(s) from 2026-12-22 through 2026-12-29, price changed **-3.35%**. RSI ranged from 39.67 to 45.14. Council state changed 0 time(s).

| market date | price | RSI | EMA stack | MACD | council | conviction |
|---|---:|---:|---|---|---|---:|
| 2026-12-22 | 46.59 | 41.88 | bearish | bullish | flat | 0.000 |
| 2026-12-24 | 47.91 | 45.14 | bearish | bullish | flat | 0.000 |
| 2026-12-28 | 46.28 | 41.97 | bearish | bullish | flat | 0.000 |
| 2026-12-29 | 45.03 | 39.67 | bearish | bullish | flat | 0.000 |

## 10. Backtesting and validation

Archived-signal scorecard: **insufficient sample**. At a 5-bar horizon, 14 directional report(s) have matured, 0 are pending, and 88 were honest abstentions.
Observed directional hit rate is 57.14% and mean signed forward return is -0.14%.
No performance claim is made until at least 20 directional reports mature. This is prospective validation of archived calls—not a replacement for a cost-aware portfolio backtest with slippage, turnover, and benchmark comparison.
