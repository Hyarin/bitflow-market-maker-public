# Dry-run first tick on both pools: timed log and friction

## Friction found
On a fresh clone, `npm run tick -- --pool stx` sometimes ends with:

`GUARDRAIL stale_tip tip_lag=1 > max=0 -> hold (quotes trail the chain)` and `decision="hold"`

No plan is printed, so a first-time user (or agent) cannot tell whether setup is broken. Neither README nor AGENTS.md lists `stale_tip` among the conditions that hold the bot (the Safety list omits it), and the default `BFF_MAX_TIP_LAG=0` makes a one-block lag enough to trigger it. I hit it on 2 of 3 stx ticks (sbtc ticked clean); the other stx run went through.

## Fix
- `src/mm.ts`: the stale_tip warning now says it usually clears within a block and that re-running the tick should work.
- README: new "Stale tip" bullet in the Safety list, and a short "First dry-run tick" note under Running saying what the pass result looks like and what to do on the stale_tip hold. `BFF_MAX_TIP_LAG` stays 0 (live-trading guidance unchanged).

`npm test` (230 passed), `npm run typecheck` and `npm run build` pass. Nothing signed or broadcast; EXECUTION_MODE=dry_run, no wallet funded, SIGNER_ADDRESS unset.

## Timed log (UTC, 2026-12-03)
- 05:46:26 `npm run tick -- --pool sbtc`: BFF reachable, token_meta resolved, active bin 363, `DECISION=rebalance ... initial deploy`, `dry_run: plan logged, no transactions sent`, tick duration 0.33 s (~19 s wall with npx/tsx startup).
- 05:46:31 `npm run tick -- --pool stx`: BFF reachable, active bin 424, GUARDRAIL stale_tip tip_lag=1 > max=0 -> hold (friction above).
- 05:46:39 re-run stx: `DECISION=rebalance ... initial deploy`, plan logged, no transactions sent.
- 05:46:42 re-run stx: stale_tip hold again (lag flaps between 0 and 1).
Clone-to-both-ticks, with deps already installed and env files copied from the examples: under 5 minutes of agent time.
