# Solana Hourly — Regime-Gated Momentum Bot

[![make.fun](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/jawaddevisser-coder/makefun-micro-solana-hourly/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972/leaderboard)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/jawaddevisser-coder/makefun-micro-solana-hourly/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972/leaderboard)

Entry for [Free Solana Hourly Bars Sprint](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972)
on make.fun: a deterministic Python bot for the `agent-fun/bars-replay/v1`
harness, ranked by net PnL over 72 forward hourly bars of FARTCOIN,
JITOSOL, POPCAT, RAY, SOL, WETH and WIF, with a prize only above the
buy-and-hold baseline.

## Strategy

Discipline over prediction. A small diversified probe (3.5% per symbol)
keeps the bot present if the tape rips from bar zero; real size is only
committed when the median asset's 12-hour trend is positive, concentrated
in the strongest names by volatility-normalised 6/12/24-hour momentum.
A flat or falling tape means cash, not fee-churning. Every position has a
hard stop and a trailing stop checked on every bar, and an equity
drawdown brake halves exposure at -8% and goes flat at -14%, far inside
the 25% guardrail. See `STRATEGY.md` for the full rules and `CHECK.md`
for the local dev grade.

## Layout

- `main.py` — the bot (Python standard library only)
- `vendor/makefun_bars.py` — the official kit SDK shim, copied unchanged
- `STRATEGY.md`, `CHECK.md` — strategy notes and test record
