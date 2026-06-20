## Strategy note: why we pair Bollinger Bands with RSI

Both bots in this repo (NSQ Overnight Breakout and NSQ ATR Channel Scalper) use volatility envelopes as a core component of their entry logic. Here's the reasoning:

**Bollinger Bands (20 SMA, 2σ) tell you WHERE price is:**
- Touching the lower band = price is 2 standard deviations below its 20-period average
- This is a statistical condition, not a directional signal by itself

**RSI (14) tells you WHEN momentum is shifting:**
- RSI < 35 at band touch = selling pressure is exhausted
- RSI curl upward = buyers are beginning to absorb supply

The ATR Channel Scalper uses a variation of this logic — mean reversion entries when ES extends beyond its expected intraday range, confirmed by momentum exhaustion.

**Entry template (long):**
```
price <= lowerBand AND rsi < 35 AND rsi > rsi[1]  // RSI turning up
```

**Why not just the band?**
In backtesting 2022–2024 on ES (287 trades), using band touch alone as the entry filter resulted in a win rate ~51%. Adding the RSI confirmation filter raised it to 62.3% with a meaningful improvement in profit factor (1.74 vs ~1.1 unfiltered).

See full code and backtest stats in the bot pages linked in the README.
