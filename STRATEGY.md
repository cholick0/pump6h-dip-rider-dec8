# Strategy notes

## What the dev data showed

- 1,222 sampled coins; 35 completed their bonding curve (price ~14.7x the create
  price), but 28 of those completed within 20 slots of creation (bundled launches no
  2-slot-latency bot can reach). Seven organic completions took 345-2,205 slots.
- The median coin peaks at 1.24x within ~3 slots and then bleeds: buying launch
  spikes is exit liquidity for snipers. Forward-drift studies over 25k decision
  points found negative drift after surges, and positive drift mainly for
  dip-bounces of coins that had already run (drawdown 20-35% from a peak of at
  least ~3x, fresh buy inflow absorbing the dip).
- Completions at age 50-100 slots showed real reserves of 30-40 SOL, price 4-5x,
  strongly positive recent net inflow, many distinct recent buyers, small drawdown
  from peak, and a creator who had not sold.

## Tuning path

1. Momentum/spike-riding variants and the kit's pilot baselines all lost money on
   this dev window (momentum pilot -9.4 SOL, sniper pilot -0.48 SOL); per-mint
   studies of entry families (snipe, spike-ride, breakout, completion-approach,
   dip-buy) singled out dip-bounces of proven runners as the only family with
   positive expectancy after fees and 2-slot latency.
2. Portfolio sweeps over the local engine port then tuned the dip band (20-35%
   below a >= 3.2x peak), the flow filters, stake pyramiding with a surge multiplier,
   the +18% partial take-profit, the -16% stop, and the hold-extension rule that
   lets winners ride toward completion. Parameters were chosen in flat regions of
   the grids, preferring settings whose profit survives removing the single best
   coin.
3. Robustness checks: eight sub-windows of the dev data (mimicking the 6h final
   draw), several failed-transaction draws, and a 2x-fee sensitivity run.
4. Risk hardening after the first submission round: a per-coin loss circuit
   breaker (a coin whose position exits through the -16% stop is never
   re-entered; the single re-entry is reserved for coins whose first exit was
   not a loss cut), and a profit-protection stop (after the +18% partial, the
   remainder exits if it falls back to 98% of its remaining cost instead of
   riding down to the full stop). On the dev window the breaker lifted net
   PnL from +3.993 to +4.040 SOL, and the profit-protection stop then brought
   it to +3.987 SOL while cutting max drawdown from 12.5% to 6.7%.

## Local results

See the final numbers recorded after `makefun grade-local` in the build notes:
dev net PnL, stress median/p10, sub-window profile, and the hold-cash baseline (0)
comparison. The strategy's profit is concentrated in a small number of runner coins
by design; the loss side is kept small (dev max drawdown ~7% after the
profit-protection stop).
