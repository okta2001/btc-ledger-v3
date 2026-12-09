# BTC Ledger v3

Defensive core/satellite bot for the make.fun BTC Ledger competition
(ETH/SOL/RAY quoted in BTC, 15-minute candles, score = final BTC ×
(1 − worst drawdown)).

- ETH core 65%, gate: 8-candle return ≥ +0.5% and close ≥ EMA16.
- Satellite 35% in the stronger of SOL/RAY, gate: 12-candle return
  ≥ +0.5% and close ≥ EMA16; one satellite at a time.
- Exits: 5% trailing stop or 12-candle return below −5%; 16-candle
  re-entry cooldown.
- Account brake: equity 2.2% below peak sells everything for good.

See STRATEGY.md for the reasoning. `main.ts` speaks the line
protocol on stdin/stdout (Node 22, no dependencies).
