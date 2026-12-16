# Local check record

Kit: `u-kestrel-forge-free-solana-hourly-51dd9972` (solana-bars-1h replay,
7 symbols, 136 dev bars, 10,000 USDC paper capital).

## Grade-local (dev window, run twice, identical)

Command: `node cli/makefun.mjs grade-local --kit . --bot <entry> --driver process --worktree`
(process driver with the local Python standing in for the pinned 3.13;
the bot is standard-library only and uses no 3.13-only features.)

- status: finished, guardrails met (trades, symbols, drawdown)
- net PnL: **-447.074282 USDC** (return -4.47%)
- 40 trades over 7 symbols, max drawdown 4.47%, exposure 14.9%
- fees 57.77 USDC; at 2x fees net PnL -504.34 USDC
- 2 rejected orders
- action_log_sha256 `cc759b2d5d554c58b1c2c05f2d5784d1f1f7d57b943dbf2db274695212d38fbe`
  on both runs; L1 regrade reproduced byte for byte

## Baseline on the same dev window

Buy-and-hold: **-869.338396 USDC**, 7 trades, max drawdown 10.92%.
Margin over baseline: **+422.26 USDC**. The dev window fell 3–14% per
asset, so this mostly proves the cash gate and stops work; it says
nothing about a rising final window.

## Tuning note

One parameter iteration from the dev grade: rebalance band 5% -> 8%
moved net PnL from -456.72 to -447.07 USDC (44 -> 40 trades). No further
tuning, to avoid fitting one falling window.

## Protocol smoke

Synthetic hello/batch/done over stdin (`python3 -P -s main.py`): exit 0,
probe buys on seq 0, empty replies after, exactly one reply per batch.
