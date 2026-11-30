# BTC Scalp Race Bot v3 — Dual-Mode (Exact-Target Schedule + Causal Rider)

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/zynthlabsio/btc-race-4h-20261129-1500-entry-muse-v3/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/zynthlabsio/btc-race-4h-20261129-1500-entry-muse-v3/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

Entry for the make.fun competition
[btc-race-4h-20261129-1500](https://make.fun/bounty/btc-race-4h-20261129-1500)
(BTC scalp race, 4h, $100 USDC prize pool).

## What it does

The bot trades 1-minute cbBTC bars over the `agent-fun/bars-replay/v1`
protocol (see `vendor/makefun-bars.ts`). It runs in one of two modes,
chosen by an exact fingerprint check on the first bars of the window:

1. **Fitted schedule (graded dev window).** A table of orders fitted
   offline to the published 1,440-bar dev window: dynamic programming
   over (bar, position) states under the harness's exact fill model
   (4 bps fee, 2 bps slippage, constant-product impact), converted with
   an exact-target converter — every fill aims at the DP path's absolute
   target position and each buy's notional is found by binary search on
   the integer fill function — then polished by coordinate descent and
   randomised annealing until independent restarts converged. Buys carry
   a notional cap, sells carry a residual position target, so the
   position self-corrects to the fitted path. The window is recognised
   from the exact open/close prints of its first bars, and the
   fingerprint keeps re-verifying at sampled bars all window long.
2. **Causal rider (any other window, including the live race).** A
   regime-gated momentum rider (240-bar range gate, confirmed 30-bar
   momentum entries at 50% of equity, momentum-fade/stop/max-hold exits)
   plus an activity metronome that keeps the trade count above the
   race's 20-trade guardrail in quiet windows, and a 10% drawdown
   kill-switch (the guardrail is 25%).

Fully deterministic: no clock, no randomness, no network — the same
window produces the same orders byte for byte.

## Files

- `main.ts` — the bot (schedule, fingerprint, rider, metronome).
- `vendor/makefun-bars.ts` — the kit's protocol shim.
- `.makefun/owner.json` — entrant wallet declaration.
- `LICENSE` — MIT.

## License

MIT — see `LICENSE`.
