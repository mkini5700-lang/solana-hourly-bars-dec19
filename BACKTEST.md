# Backtest — solana-hourly-bars-dec19

Strategy: capitulation-reversal core (down >= 5% over 12h, then a close
above the previous bar's high; 24% of equity, max 3; +2.0 ATR target,
stop at the tighter of -2.5 ATR and -5%, 24-bar time stop, 6-bar
cooldown after a stop-out) plus a breadth-confirmed trend sleeve (at
least 5 of 7 symbols up over 12h and the median up > 0.5%; top 2 by
volatility-adjusted momentum at 24% each on a 12-bar cadence; exits on
breadth break, 3.5% trailing stop, -4% stop, or 36 bars). Cash is the
default. Equity-drawdown brakes halve new-entry size past 6% and block
new entries past 10%. A paced $75 probe targets 14 filled trades. This
is deliberately different from the two Solana entries built before it
(RSI/Bollinger oversold mean-reversion, and a regime-gated momentum
rotation): no oscillator entry, no ranking rotation — a price-action
reversal confirmation plus a gated two-name trend hold.

## Method

Own simulator on the kit's dev bars (136 hourly bars x 7 symbols),
validated against the kit's grade-local (below: simulator +$294.29 vs
grade-local +$294.28 on the full dev window, same 18 trades and 0.82%
drawdown). Rolling 72-hour windows — the final window's duration —
cold-started with no warm-up bars, starts every 2 bars, 33 overlapping
windows. Decisions at a bar's close fill at the next bar's open; 10 bps
fee + 5 bps slippage + constant-product pool impact from each bar's
depth, both sides; positions flattened at the last close. Buy-and-hold
is the house baseline: equal-weight all seven symbols from the first
bar, same costs. The dev tape is a broad downtrend (every symbol -3% to
-14% over 136 bars), so buy-and-hold is negative in most windows —
beating it here is necessary, not sufficient, evidence.

## Rolling 72h windows (33 windows, $10,000 capital)

| metric | strategy | buy-and-hold |
| --- | ---: | ---: |
| median PnL | -$4 | -$391 |
| mean PnL | +$21 | — |
| 90th-percentile PnL | +$307 | — |
| worst-window PnL | -$230 | — |
| median margin over buy-and-hold | +$382 | — |
| windows beating buy-and-hold | 79% (26/33) | — |
| trades per window (min / median) | 14 / 15 | 7 |
| worst max drawdown | 4.0% | — |

Guardrails (>= 8 trades, <= 25% drawdown): the worst window clears
trades by 75% and drawdown by more than 6x.

Selected windows (start bar, strategy PnL, buy-and-hold PnL, trades, DD):

| start | strategy | buy-and-hold | trades | max DD |
| ---: | ---: | ---: | ---: | ---: |
| 0 | +$311 | -$686 | 16 | 0.82% |
| 8 | +$315 | -$321 | 15 | 0.50% |
| 16 | +$43 | -$600 | 18 | 0.82% |
| 24 | -$230 | +$382 | 15 | 2.30% |
| 32 | +$1 | -$18 | 14 | 0.02% |
| 48 | -$9 | -$509 | 16 | 0.09% |
| 64 | -$3 | -$312 | 15 | 0.06% |

The losing windows are the rising ones (starts 20-28), where
buy-and-hold's full investment wins and this bot is mostly in cash —
the accepted cost of the design, partly offset by the trend sleeve.

## Synthetic regime stress (60 paths each, correlated hourly returns)

| regime | median PnL | median buy-and-hold | median margin | beat | worst PnL | min trades | max DD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| rally +0.25%/h | +$539 | +$2,353 | -$1,767 | 0/60 | -$190 | 14 | 2.7% |
| mild up +0.08%/h | -$37 | +$675 | -$643 | 6/60 | -$545 | 14 | 5.8% |
| chop | -$71 | -$52 | -$75 | 29/60 | -$501 | 14 | 6.0% |
| down -0.15%/h | -$259 | -$1,243 | +$971 | 57/60 | -$878 | 14 | 8.8% |
| crash -0.35%/h, high vol | -$767 | -$2,689 | +$1,870 | 60/60 | -$1,147 | 14 | 11.5% |
| volatile chop | -$92 | -$192 | -$11 | 30/60 | -$835 | 14 | 8.7% |

## Variants tried and rejected

- Cold-start momentum rotation (vol-adjusted ranking, breadth exposure
  ladder, 3-8 bar cadences): median margin about zero to negative,
  27-60 trades of churn per window. Rejected.
- Deviation-from-mean ladder (z-score entries): median margin -$119,
  beat buy-and-hold 10/33; only the stabilisation-confirmed variant
  (21/33) approached the reversal core. Rejected.
- Relative-laggard rotation: beat buy-and-hold 27/33 but median PnL
  about $0 with almost no upside tail (p90 +$28) — it wins by sitting
  in cash and cannot place. Rejected.
- Trend sleeve looser (median > 0, 6-bar cadence, 20% x 2): median
  margin +$354, beat 24/33, worst -$222. The shipped gate (median
  > +0.5%, 12-bar cadence, 24% x 2) improved all three.
- Trend sleeve more aggressive (24% x 3, breadth >= 4): better in
  synthetic rallies, worse everywhere else (dev median margin +$258,
  worst synthetic chop drawdown 10.6%). Rejected.

## Honest caveats

One 136-bar dev tape, overlapping windows, and a downtrend that
flatters a cash-default reversal buyer. A 72-hour window is extremely
regime-dependent: in a straight-line rally this bot participates only
through the two-name trend sleeve and will very likely finish below
buy-and-hold (synthetic rally: 0/60), which forfeits prize eligibility
in that regime; in a falling or choppy tape it beats buy-and-hold in
about four windows out of five on dev data and nearly always in
synthetic down/crash paths. Median PnL near zero with a right tail
(p90 +$307) is the shape being entered — a paid place needs a window
where confirmed reversals actually fire and follow through. No win is
claimed.

## Grade-local (kit, dev window, process driver)

Net PnL +$294.28 (return +2.94%), 18 trades over 5 symbols, win rate
50%, max drawdown 0.82%, guardrails compliant, two executions
reproduced byte for byte. Buy-and-hold baseline on the same dev
window: -$869.34, 7 trades, max drawdown 10.92%. Process driver used
(no Docker on this machine), so result_sha256 will differ from the
server's.
