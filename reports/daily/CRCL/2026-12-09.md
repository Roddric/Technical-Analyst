# Daily Technical Report — Circle Internet Group (CRCL)

- Generated: 2026-12-10T10:35:26.695243+00:00
- Latest daily market bar: 2026-12-09
- Explicit data refresh: successful
- Scope: technical analysis only; latest daily bars are not tick-level real-time quotes.

## 1. Stock overview

Price is **48.78**, versus a 2026-06-11–2026-12-09 range of 43.11–103.28. It is -52.77% from the period high and 13.15% from the period low.

## 2. Trend analysis

- SMA20 / SMA50 / SMA200: 51.70 / 68.59 / 85.04.
- Price position: SMA20 **below**, SMA50 **below**, SMA200 **below**.
- EMA20 / EMA50: 52.87 / 63.89; stack **bearish**.
- Latest SMA50/200 event: death_cross (2026-11-05).

## 3. Momentum

- RSI(14): **36.90** (neutral); divergence **none**.
- MACD / signal / histogram: -6.5652 / -7.2636 / 0.6984.
- MACD state: **bullish**, histogram **expanding**.

## 4. Volatility

- Bollinger lower / mid / upper: 39.29 / 51.70 / 64.12; %B 0.382.
- Squeeze: **False**; volatility **contracting**.
- ATR(14): 4.3434 (8.90% of price); expected daily range 4.34.

## 5. Volume

- OBV trend **falling**, strength **moderate**.
- Price confirmation: **True**; divergence **none**.

## 6. Key levels

- Quick 60-bar support / resistance: 43.11 / 99.97.
- Distance to support / resistance: 11.62% / 104.94%; range reward:risk 9.03.

**Confirmed supports**

- 43.35 (2 touches; last 2026-12-04; -11.13% from price)

**Confirmed resistances**

- 50.63 (2 touches; last 2026-12-02; 3.79% from price)
- 55.31 (1 touches; last 2026-02-12; 13.39% from price)
- 59.54 (5 touches; last 2026-08-03; 22.06% from price)

Dominant swing: **down**, 140.00 (2026-05-12) to 43.11 (2026-11-25). Nearest Fibonacci level is 0.236 at 65.98 (35.26% from price).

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
  "entry": 48.78,
  "stop": 48.78,
  "target": 48.78,
  "long_only_suppressed": false
}
```

## 9. Seven-day report review

Compared with **5** prior report(s) from 2026-12-02 through 2026-12-09, price changed **-3.84%**. RSI ranged from 27.56 to 36.90. Council state changed 0 time(s).

| market date | price | RSI | EMA stack | MACD | council | conviction |
|---|---:|---:|---|---|---|---:|
| 2026-12-02 | 50.73 | 33.61 | bearish | bullish | flat | 0.000 |
| 2026-12-03 | 45.61 | 28.34 | bearish | bullish | flat | 0.000 |
| 2026-12-04 | 44.70 | 27.56 | bearish | bullish | flat | 0.000 |
| 2026-12-07 | 45.57 | 29.56 | bearish | bullish | flat | 0.000 |
| 2026-12-08 | 46.42 | 31.56 | bearish | bullish | flat | 0.000 |
| 2026-12-09 | 48.78 | 36.90 | bearish | bullish | flat | 0.000 |

## 10. Backtesting and validation

Archived-signal scorecard: **insufficient sample**. At a 5-bar horizon, 13 directional report(s) have matured, 0 are pending, and 78 were honest abstentions.
Observed directional hit rate is 53.85% and mean signed forward return is -1.25%.
No performance claim is made until at least 20 directional reports mature. This is prospective validation of archived calls—not a replacement for a cost-aware portfolio backtest with slippage, turnover, and benchmark comparison.
