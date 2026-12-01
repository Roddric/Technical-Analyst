# Daily Technical Report — Circle Internet Group (CRCL)

- Generated: 2026-12-01T11:02:13.388999+00:00
- Latest daily market bar: 2026-11-30
- Explicit data refresh: successful
- Scope: technical analysis only; latest daily bars are not tick-level real-time quotes.

## 1. Stock overview

Price is **48.35**, versus a 2026-06-02–2026-11-30 range of 43.11–103.77. It is -53.41% from the period high and 12.15% from the period low.

## 2. Trend analysis

- SMA20 / SMA50 / SMA200: 59.82 / 74.61 / 85.54.
- Price position: SMA20 **below**, SMA50 **below**, SMA200 **below**.
- EMA20 / EMA50: 58.66 / 69.28; stack **bearish**.
- Latest SMA50/200 event: death_cross (2026-11-05).

## 3. Momentum

- RSI(14): **28.53** (oversold); divergence **none**.
- MACD / signal / histogram: -8.1826 / -7.5884 / -0.5942.
- MACD state: **bearish**, histogram **contracting**.

## 4. Volatility

- Bollinger lower / mid / upper: 40.56 / 59.82 / 79.09; %B 0.202.
- Squeeze: **False**; volatility **expanding**.
- ATR(14): 4.7715 (9.87% of price); expected daily range 4.77.

## 5. Volume

- OBV trend **falling**, strength **moderate**.
- Price confirmation: **True**; divergence **none**.

## 6. Key levels

- Quick 60-bar support / resistance: 43.11 / 102.79.
- Distance to support / resistance: 10.84% / 112.59%; range reward:risk 10.39.

**Confirmed supports**

No confirmed swing-pivot zones on this side.

**Confirmed resistances**

- 49.90 (1 touches; last 2026-02-05; 3.21% from price)
- 55.31 (1 touches; last 2026-02-12; 14.40% from price)
- 59.54 (5 touches; last 2026-08-03; 23.14% from price)

Dominant swing: **up**, 49.90 (2026-02-05) to 140.00 (2026-05-12). Nearest Fibonacci level is 0.786 at 69.18 (43.08% from price).

## 7. Indicator conflicts and risks

- Trend stack is **bearish** while MACD is **bearish**; disagreement here is a live trend/momentum conflict, not something to smooth over.
- RSI divergence is **none** and price/OBV confirmation is **True**.
- Bollinger squeeze is **False** while ATR-based volatility is **expanding**.
- Circle has a comparatively short public-market history; long-horizon statistics and any validation score require extra caution.

## 8. Mechanical summary and bias

The council state is **flat**, conviction **0.000**, effective breadth **0.00**, and veto **True**. The council is the only validated directional verdict; the classic indicators above remain descriptive.

```json
{
  "direction": "flat",
  "conviction": 0.0,
  "effective_breadth": 0.0,
  "entry": 48.35,
  "stop": 48.35,
  "target": 48.35,
  "long_only_suppressed": false
}
```

## 9. Seven-day report review

Compared with **4** prior report(s) from 2026-11-23 through 2026-11-30, price changed **-5.82%**. RSI ranged from 26.23 to 29.32. Council state changed 0 time(s).

| market date | price | RSI | EMA stack | MACD | council | conviction |
|---|---:|---:|---|---|---|---:|
| 2026-11-23 | 51.34 | 28.80 | bearish | bearish | flat | 0.000 |
| 2026-11-24 | 47.72 | 26.23 | bearish | bearish | flat | 0.000 |
| 2026-11-25 | 48.27 | 27.29 | bearish | bearish | flat | 0.000 |
| 2026-11-27 | 49.29 | 29.32 | bearish | bearish | flat | 0.000 |
| 2026-11-30 | 48.35 | 28.53 | bearish | bearish | flat | 0.000 |

## 10. Backtesting and validation

Archived-signal scorecard: **insufficient sample**. At a 5-bar horizon, 13 directional report(s) have matured, 0 are pending, and 72 were honest abstentions.
Observed directional hit rate is 53.85% and mean signed forward return is -1.25%.
No performance claim is made until at least 20 directional reports mature. This is prospective validation of archived calls—not a replacement for a cost-aware portfolio backtest with slippage, turnover, and benchmark comparison.
