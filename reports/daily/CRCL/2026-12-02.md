# Daily Technical Report — Circle Internet Group (CRCL)

- Generated: 2026-12-02T17:40:33.944725+00:00
- Latest daily market bar: 2026-12-02
- Explicit data refresh: successful
- Scope: technical analysis only; latest daily bars are not tick-level real-time quotes.

## 1. Stock overview

Price is **50.73**, versus a 2026-06-04–2026-12-02 range of 43.11–103.28. It is -50.88% from the period high and 17.68% from the period low.

## 2. Trend analysis

- SMA20 / SMA50 / SMA200: 57.47 / 72.84 / 85.44.
- Price position: SMA20 **below**, SMA50 **below**, SMA200 **below**.
- EMA20 / EMA50: 57.12 / 67.80; stack **bearish**.
- Latest SMA50/200 event: death_cross (2026-11-05).

## 3. Momentum

- RSI(14): **33.61** (neutral); divergence **none**.
- MACD / signal / histogram: -7.4934 / -7.6194 / 0.1260.
- MACD state: **bullish**, histogram **contracting**.

## 4. Volatility

- Bollinger lower / mid / upper: 39.88 / 57.47 / 75.05; %B 0.308.
- Squeeze: **False**; volatility **contracting**.
- ATR(14): 4.5386 (8.95% of price); expected daily range 4.54.

## 5. Volume

- OBV trend **falling**, strength **moderate**.
- Price confirmation: **True**; divergence **none**.

## 6. Key levels

- Quick 60-bar support / resistance: 43.11 / 99.97.
- Distance to support / resistance: 15.02% / 97.06%; range reward:risk 6.46.

**Confirmed supports**

- 49.90 (1 touches; last 2026-02-05; -1.64% from price)
- 43.11 (1 touches; last 2026-11-25; -15.02% from price)

**Confirmed resistances**

- 55.31 (1 touches; last 2026-02-12; 9.03% from price)
- 59.54 (5 touches; last 2026-08-03; 17.37% from price)
- 76.11 (14 touches; last 2026-11-04; 50.03% from price)

Dominant swing: **down**, 140.00 (2026-05-12) to 43.11 (2026-11-25). Nearest Fibonacci level is 0.236 at 65.98 (30.06% from price).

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
  "entry": 50.73,
  "stop": 50.73,
  "target": 50.73,
  "long_only_suppressed": false
}
```

## 9. Seven-day report review

Compared with **3** prior report(s) from 2026-11-25 through 2026-12-02, price changed **5.10%**. RSI ranged from 27.29 to 33.61. Council state changed 0 time(s).

| market date | price | RSI | EMA stack | MACD | council | conviction |
|---|---:|---:|---|---|---|---:|
| 2026-11-25 | 48.27 | 27.29 | bearish | bearish | flat | 0.000 |
| 2026-11-27 | 49.29 | 29.32 | bearish | bearish | flat | 0.000 |
| 2026-11-30 | 48.35 | 28.53 | bearish | bearish | flat | 0.000 |
| 2026-12-02 | 50.73 | 33.61 | bearish | bullish | flat | 0.000 |

## 10. Backtesting and validation

Archived-signal scorecard: **insufficient sample**. At a 5-bar horizon, 13 directional report(s) have matured, 0 are pending, and 73 were honest abstentions.
Observed directional hit rate is 53.85% and mean signed forward return is -1.25%.
No performance claim is made until at least 20 directional reports mature. This is prospective validation of archived calls—not a replacement for a cost-aware portfolio backtest with slippage, turnover, and benchmark comparison.
