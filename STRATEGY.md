# Strategy notes

Paper only: 10 SOL of paper capital on the `pumpfun-replay`
harness, ranked by net PnL after every fee on a future 6-hour
window that starts when entries close. Guardrail: round trips
of at least 0.01 SOL on at least 20 coins and max drawdown of
at most 50%, or the entry ranks below every entry that meets
it. Caps: 5 open positions, one reply's buys on a coin at most
1% of its real reserve, 16 orders per batch, 2-slot latency,
about 1.25% curve fees plus 0.000105 SOL transaction fee per
order, and about 2% of transactions failing with the fee still
paid. Only net PnL strictly above 0 SOL (above holding cash)
takes a paid place.

## Main sleeve (where the PnL has to come from)

Entry, all conditions at the decision batch, 0.15 SOL, once per
coin, and never after elapsed slot 52500 — a position opened
later could not finish its 1500-slot maximum hold inside the
roughly 54000-slot window:

- real SOL reserve at least 20 SOL, so the curve is already
  proven and the 1% size cap (0.2 SOL at the floor) still
  admits the 0.15 SOL order
- spot price at least 1.5x the creation price, which needs the
  CreateEvent baseline; coins born before the window are never
  main entries
- over the last 30 slots, at least 8 distinct buyers and at
  least 2 SOL of net inflow
- spot price at least 95% of that 30-slot window's high, so the
  move is not already rolling over
- not poisoned: the creator has never sold and no single sell
  of 3 SOL or more has printed

Exit, whichever comes first: poison appears; spot value
(virtual quote reserve times tokens over virtual token
reserve) reaches 125% of actual cost; spot falls to 92% of
cost; or 1500 slots pass. Spot is a mark, not a liquidation
quote — it ignores sell-side fees and impact, so exits fire a
little early. That bias is deliberate and disclosed.

Refused buys back off (25 slots after a rejection, 120 after a
failed transaction). Failed or rejected sells wait 60 slots
instead of re-firing every batch and paying transaction fees
into the same wall — except a poison exit, which is urgent and
bypasses that cooldown. Sells are queued before buys in every
batch, so the 16-order cap truncates entries, never exits. A
held coin whose curve completes (graduates) gets no sell order
from this bot, since the harness would reject it as
`token_complete`; per the vendored shim (`CompleteEvent`:
positions in it are closed; harness closes arrive as sell fills
with client_id `_complete_<n>`), the harness closes the
position itself. Whether that harness close counts as a
guardrail round trip is not asserted or relied on here; the
guard margin below is sized to absorb it either way.

## Guard sleeve (the guardrail, at minimum bleed)

0.012 SOL round trips, target 22 filled against a 20-coin
guardrail, so a couple of failed transactions or harness-closed
completions (whose round-trip counting is not relied on) still
clear the bar. The schedule is anchored to the first
batch slot: the first guard trade is due after 2000 slots and
one more falls due every 700 slots, so the full set is due by
about slot 16700 of a roughly 54000-slot window — early enough
that a thin late window cannot starve the guardrail, spread
enough that guard trades do not cluster on one moment's coins.
When one is due, the bot picks the deepest real reserve among
unpoisoned coins traded within the last 1500 slots (relaxed to
4000 slots after elapsed slot 40000) that it has not already
guard-traded or main-traded, subject to the 1% size cap
covering 0.012 SOL. Guard exits are spot +10% / -5% / 1800
slots; the tight stop exists because these trades are
guardrail filler, and every extra point of bleed comes
straight off net PnL. Guard trades never take the fifth
position slot before elapsed slot 40000, and at most 3 guard
buys are in flight at once. Counting is by filled plus
in-flight guard buys, so a failed guard trade is re-attempted
later on another coin. A guard coin that later passes every
main gate can be topped up into a main position.

## Determinism

No clock, randomness, environment or network reads, and no
floating-point price math: every comparison is a bigint
cross-multiplication, iteration follows insertion order, and
order ids are a plain counter with a sleeve prefix. The
harness executes the entry twice in a sandbox with no network
and the two action logs must match byte for byte.

## Dev evidence and its limits

This exact code on this kit's dev window (`grade-local`,
process driver, two runs, identical action-log sha256
`3ebbf748d62d8e8198e03ed1a67b738298160dd0b1783395bc3b455c56a0d38f`):
net PnL +0.028818983 SOL, 61 fills, 28 distinct mints,
30 round trips, max drawdown 1.10%, guardrail met, 3 failed
transactions, 0 rejected orders, fees 0.040806226 SOL of which
0.006720000 SOL is transaction fees. The 2x-fee sensitivity is
-0.018641051 SOL, the 3 best coins made 83.9% of gains
(without them -0.135867078 SOL), and the 90% bootstrap
interval is [-0.220, +0.266] SOL. The dev profit rests on a
few coins, does not survive doubled fees, and is statistically
consistent with zero.

Parameter provenance, honestly: the parameter set comes from a
sibling entry on the same template whose 43-variant bounded
scan on the same dev dataset settled on a 20 SOL reserve
floor, guard target 22, guard stop -5% and main stop -8%
(its dev grade: +0.028562533 SOL, 2x-fee -0.018568 SOL,
top-3 83.7%). This entry rewrote the code and re-validated on
this kit rather than trusting those numbers. A bounded
neighbour check here moved only the reserve floor: 15 SOL
graded +0.006310220 SOL (64 fills, 30 mints) and 25 SOL
graded -0.019427253 SOL (54 fills, 24 mints), both with the
guardrail met. So the floor is not a smooth plateau on this
window — 25 SOL already starves the main sleeve into a loss —
and the chosen 20 SOL carries dev-window overfitting risk.
The final window is unseen 6-hour data: if it offers few main
candidates, guard losses and fees dominate and net PnL can be
zero or negative, which wins nothing. No positive final
result is claimed or guaranteed.
