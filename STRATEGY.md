# Strategy — regime-gated momentum with hard brakes

## The problem

72 hourly bars, 7 Solana assets, long only, 25% max weight per symbol,
10 bps fee + 5 bps slippage per side, orders fill at the next bar's open.
A prize requires beating buy-and-hold, and the guardrails require at
least 8 trades and at most 25% drawdown. There is no warm-up history to
learn from: the first decision is made on one bar.

## Design choices

1. **Probe, don't plunge.** Bar 0 buys 3.5% of equity in each symbol
   (24.5% invested). If the window opens with a rally the bot is already
   in; if it opens with a slide, only a quarter of capital is exposed
   while the first trend readings form. The probe also banks 7 trades
   toward the guardrail immediately.
2. **Regime gate.** Every rebalance (bars 3, 6, then every 6) reads the
   median 12-hour return across all 7 assets. Median above +0.5%:
   96% target exposure. Median between 0 and +0.5%: 35%. Median at or
   below zero: 0% — hold cash. In a falling tape, cash is the position
   that beats buy-and-hold; paying 30 bps round trips to chase bounces
   is how bots bleed below it.
3. **Relative strength, vol-normalised.** Within the exposure budget,
   weight goes to the top 5 names by (0.5·ret6 + 0.35·ret12 + 0.15·ret24)
   divided by hourly volatility, requiring a score above 0.5. Memecoins
   must earn their weight against SOL/WETH on a risk-adjusted basis.
   Per-symbol weight is capped at 24%, under the 25% harness cap.
4. **No churn.** Targets are only traded when they drift more than 8% of
   equity from current weight. Fees were the largest controllable cost
   in dev grading.
5. **Mechanical exits every bar.** A position is sold in full if it is
   worth 4.5% less than its cost, or its close falls 3.5% below the
   peak close since entry. Stops do not wait for rebalance bars.
6. **Drawdown brake.** At -8% equity drawdown target weights halve; at
   -14% the bot goes flat. The 25% guardrail should never be approached.
7. **Cash-aware buys.** Sell proceeds cannot fund buys in the same reply,
   so buys are budgeted against cash on hand, strongest signal first.
8. **Guardrail pacing.** If fills are somehow below 10 by bar 54, small
   diversified buys clear the 8-trade minimum with room to spare.

## Dev-window evidence (136 bars, all 7 assets down 3–14%)

- This bot: **-447.07 USDC**, 40 trades, max drawdown 4.47%.
- Buy-and-hold baseline: **-869.34 USDC**, max drawdown 10.92%.
- Margin over baseline: **+422.26 USDC** on the dev window.

That is one falling window, not a promise: the same discipline that
protects capital there caps upside in a vertical rally, where the probe
plus a 6-bar rebalance lag will trail a fully-invested book. The bet is
that over 72 hours, avoiding the worst tape and concentrating on the
strongest names beats equal-weight exposure net of fees.
