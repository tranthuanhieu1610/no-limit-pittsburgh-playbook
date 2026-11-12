# 5. Verification

**Why bother:** one model checking its own work tends to repeat its own wrong assumption, and a bug that reaches a round costs that whole round. A second pair of eyes with a different tool is cheap insurance. The checks below are the ones we expect to matter most; on the night, use as many as time allows and skip the rest without guilt.

## Roles
- **Builder:** Hiếu with Claude Code. Writes and fixes the bot, and is the only one who uploads.
- **Verifier:** Huy with Codex. Checks, recomputes numbers independently, finds faults. Does not edit the bot directly, so only one version is ever in flight; reports findings and the builder decides.
- Swap roles if one tool hits its usage limit.
- Each finding is one line in a shared file: what, where, evidence, severity.

**Independence:** for numbers, give the verifier the problem and the data, never the builder's code or results. For code, give the diff or the file with the checklist. For a parameter change, give the history and the question, not the hoped-for answer.

Why a second checker: two models make different mistakes. The 6th-place team ran a building session, a reviewing session, and Codex for the variant; both errors that cost them 5th place (over-calling on the flop, a wrong ICM function) were the kind an independent check catches.

## Checks worth doing (the short form is often enough)

| Gate | When | Check | Short form |
|---|---|---|---|
| 0. Kit functions | First 10 minutes | Tests with hand-worked answers: equal stacks share ICM equally; a player busted in a paid place still gets that place; `evaluate` on known hands with the variant's card count; an out-of-range bet maps to the nearest legal action | `icm()` only |
| 1. Variant | While the safe bot is being built | Derive independently which starting hands are strong and the rule for the new decision; compare; a small simulation settles differences | Top hands and the rule |
| 2. Before each upload | Every upload | (1) an error mid-decision falls back to a safe action; (2) 2 and 8 players, zero failed decisions; (3) no decision near the limit; (4) no threads, network or outside files, one file; (5) play frequencies close to the previous version unless intended; (6) the diff does what the builder said | Items 1, 2, 4 |
| 3. Each hand history | Between rounds | One script, run by one person: our failed or late decisions; fold rate to small and big bets; bets when checked to; re-raise rate; seats that never play. The other person spot-checks one or two numbers by hand before a parameter moves on them | Failed decisions and the first two rates |

Left out on purpose, because a 20-minute gap between rounds does not fit them: two independent analysis scripts per round, and reviewing the worst-losing hands one by one. Test arms across tables (`1-plan.md`) fit if the histories give per-table results; reading them is one more grouping in the same script.

## When the two disagree
- Safety fault (crash, timeout, rule breach): fix before uploading, no debate.
- A number computed differently: find the cause; do not change a parameter on it yet.
- A tactic judged differently: keep the proven version; test the tactic in an early round.
- Under 5 minutes before a round: upload nothing new.

## Rehearsal (today, if there is time)
Running gates 0 and 2 once on our current bot with Codex shows how long they take, so we know what fits on the night. Scripts written today are practice only and are not brought to the event.
