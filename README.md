# Pump.fun 6H Paper Trading Sprint — main + guard paper bot

[![make.fun competition](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5.svg)](https://make.fun/c/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/lixiong8703/pump-6h-tidypanda/rank.svg)](https://make.fun/c/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5/lixiong8703/pump-6h-tidypanda/reward.svg)](https://make.fun/c/u-tidy-panda-57-1115-pump-fun-6h-paper-trading-608f15d5)

Deterministic paper-trading bot for make.fun's `pumpfun-replay`
template, ranked by net PnL on 6 hours of forward pump.fun chain
data recorded after entries close. Paper money only; no real funds
are traded. 10 SOL of paper capital, at most 5 open positions, no
shorts, no leverage. The entry point is `main.ts` (Node 22,
erasable types only) on top of the vendored SDK shim in
`vendor/makefun-bot.ts`, copied unchanged from this competition
kit's `sdk/ts/makefun-bot.ts`. The bot reads no network, no clock,
no randomness and no environment, so its two verification runs
produce byte-identical action logs by construction.

## Strategy in one paragraph

Two sleeves share the five position slots. The **main** sleeve
risks 0.15 SOL only on coins that have already proven demand:
real SOL reserve of at least 20 SOL, spot price at least 1.5x the
creation price, at least 8 distinct buyers with at least 2 SOL of
net inflow over the last 30 slots, and spot still within 5% of
that window's high. A creator sell, or any single sell of 3 SOL
or more, poisons a coin permanently — never bought, sold at once
if held. Main exits fire when spot value (virtual quote reserve
times tokens over virtual token reserve) reaches +25% of actual
cost, falls to -8%, on poison, or after 1500 slots; no fresh
main entry opens after elapsed slot 52500. Spot value overstates
what a sell recovers after curve fees and price impact, so the
profit exit fires slightly early by design; it is not a
liquidation quote. The **guard** sleeve places 0.012 SOL round
trips on a schedule spread over the 6-hour clock (target 22
filled; the guardrail needs round trips on at least 20 coins and
max drawdown of at most 50%), each time taking the deepest
recently-traded unpoisoned curve, and exits at +10% / -5% /
1800 slots — the cut is tight because guard trades are guardrail
filler, not a profit sleeve. Guard trades spare the fifth
position slot until late in the window, and their candidate
freshness limit relaxes late so the guardrail cannot starve.
Sells are queued before buys in every batch, so the 16-order cap
can only truncate entries. Full detail in
[STRATEGY.md](STRATEGY.md).

## Dev-window evidence (this entry, measured)

This exact code, graded locally on this kit's dev window with
`grade-local` (process driver, worktree; the server grades in its
docker sandbox, so the recorded result hash will differ there),
two runs with byte-identical action logs (sha256
`3ebbf748d62d8e8198e03ed1a67b738298160dd0b1783395bc3b455c56a0d38f`,
result sha256
`3bd7fe52c6fc00dd6c12af223c01ad49e5286dd61e9db8c2ccf416fb4d429c9b`):
net PnL **+0.028818983 SOL** (+28,818,983 lamports, +0.288%),
61 fills, 28 distinct mints, 30 round trips, max drawdown
1.10% — the guardrail (20 coins / 50%) is met, and net PnL is
strictly above holding cash on the dev window.

Honest caveats, all from the same grade output: at 2x fees the
net PnL is **-0.018641051 SOL** (the dev profit does not survive
doubled fees); the 3 best coins made 83.9% of all gains, and
without them net PnL is -0.135867078 SOL, so the profit rests
on a few coins; the 90% bootstrap interval is wide,
[-0.220, +0.266] SOL, and includes zero. A bounded neighbour
check on this kit's dev window moved only the reserve floor:
15 SOL graded +0.006310220 SOL and 25 SOL graded
-0.019427253 SOL, so the 20 SOL floor sits next to a cliff on
the high side — raising it starves the main sleeve. That is
dev-window sensitivity, disclosed rather than hidden, and it is
a real overfitting risk.

Where the parameters came from: a sibling entry on the same
template the previous day (same dev dataset, different final
window) scanned 43 variants and settled on this parameter set;
its own dev grade was net PnL +0.028562533 SOL, 61 fills,
28 mints, 30 round trips, max drawdown 1.10%, 2x-fee
-0.018568 SOL, top-3 coins 83.7% of gains. That is the
predecessor's measured result, **not** this entry's — this
entry's code was rewritten for this competition and re-graded
on this kit, giving the numbers above. An earlier sibling
measured +0.0745 SOL on its own dev window; none of these dev
numbers say anything certain about the final.

## Limitations

The final is scored on 6 hours of chain data that do not exist
yet when entries close, and nothing here guarantees a positive
final net PnL: if that window offers few main-sleeve candidates,
the small guard losses and fees dominate and the entry can
finish at or below zero, which takes no paid place (only net
PnL above 0 SOL is prize-eligible). Coins created before the
final window have no CreateEvent and no creation-price baseline,
so the main sleeve never enters them (guard trades are
unaffected). A held coin whose curve completes gets no sell
order from this bot (the harness would reject it as
`token_complete`); per the vendored shim, the harness itself
closes the position, reported as a `_complete_` sell fill. This
entry does not rely on whether such a harness close counts as a
guardrail round trip. The dev profit
depends on a few coins and does not survive doubled fees, as
the concentration, interval and sensitivity numbers above show.

## Layout

- `main.ts` — the whole strategy
- `vendor/makefun-bot.ts` — kit SDK shim, copied unchanged
- `STRATEGY.md` — parameters, scheduling math, failure modes
- `LICENSE` — MIT
- `.makefun/owner.json` — payout wallet claim file
