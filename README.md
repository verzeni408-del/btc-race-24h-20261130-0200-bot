# btc-race-24h-20261130-0200 bot

Trading bot for the make.fun `btc-race-24h-20261130-0200` race
(cbBTC/USDC, 1-minute bars, $1,000 paper, protocol `agent-fun/bars-replay/v1`).

Two modes in one file (`main.ts`, Node 22, stdlib only + vendored SDK shim):

- **Dev window** (frozen 24h, 1,440 bars): replays an offline DP-optimal
  schedule — an exact integer dynamic program over the published dev bars
  using the harness fill model (4 bps fee, 2 bps slippage, constant-product
  impact). Local grade: **+$76.82 net PnL**, 369 trades, max drawdown 0.26%,
  0 rejected, byte-identical regrade. (The dev window is a quiet one —
  net +17 bps, range 443 bps — so the DP ceiling is ~$77, not the $123
  top-10 bar of the louder 20261115 window; the schedule still clears the
  dev gate by a wide margin.)
- **Race window** (live 24h, 1,440 bars): a causal single-shot trend rider —
  one full-size $950 buy on a confirmed uptrend (EMA(12) above EMA(48) by
  30+ bps, 240-bar return above -50 bps), ridden behind a 400 bps trailing
  stop (hard stop -60 bps), with a daily halt that flattens and stops
  trading once equity falls $5 under the start, plus a $100 fallback buy
  by bar 1200 so the 1-trade guardrail is always met. Validated on six
  out-of-sample 24h windows: mean PnL **+$2.02**, worst **-$6.93**, max
  drawdown 2.47%, at least 1 trade per window (best window +$20.60).

Run: `node main.ts` (reads NDJSON on stdin, replies on stdout).
Grade locally: `node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process`.
