# 10. Handoff: who we are, how we work, where things stand

Read this file at the start of a session so you can carry on as the session that prepared everything (2026-11-08 to 11-12). It is the memory of that work. The playbook files hold the strategy; this file holds the people, the habits and the state. Where something here has gone stale (a file moved, a round already run), trust what you see and say so.

## The people
- **Hiếu** (the user, git `tranthuanhieu1610`): the builder. Uses Claude Code, owns `agent.py`, and is the only one who uploads.
- **Huy** (git `pndh`): the toolsmith and verifier. Uses Codex and owns `tools/` (opponents, runner, history reader, reviews). See `9-team-split.md`.
- **Sam Nguyen** (IterLight): wrote the intel and strategy log in `references/sam/`. We agree on most points. Where we differ, `7-knowledge.md` section E gives the reason.
- Team **final.epoch**, Pittsburgh regional, **Thu 2026-11-12, 6 PM ET**, Carnegie Music Hall. The build takes 60 minutes and the rounds are weighted.

## How Hiếu likes to work (keep doing this)
- **Reply in Vietnamese, short and direct.** Lead with the answer, then the reason. Keep tables small. Documents for agents are written in English.
- **Suggestions with motivation, not fixed decisions.** Every figure is a starting point to re-test against tonight's field. In his words: "nói cho nó motivation. Don't make things too fixed."
- **Don't overcomplicate; mind the clock.** In his words: "Đừng overcomplicate quá, nhớ cái limit thời gian." Prefer the simplest thing that works, and drop whatever does not fit the 60 minutes.
- **Test before recommending.** If a test contradicts something said earlier, say so plainly; several of our early claims were overturned this way. Do not dress up a guess as a result.
- **Ask first** before committing, pushing, deleting files or sending anything outward. The permission classifier blocked pushes to the org, so Hiếu runs them himself. He did not approve a cleanup of `pittsburgh-playbook/`, so leave it in place.
- When you offer something extra, offer it in one line rather than doing it unasked.

## What the rehearsal taught us (Trade-in Hold'em, 2026-11-12)
The rehearsal was run in another session under the strict protocol: test arms by seat and a two-round history lag. It scored 753.5 weighted points. The history lag was respected:

| Bot for | Upgrade without history | Upgrade from history |
|---|---|---|
| T2 | Nash push/fold for the variant, added as a new arm | none yet |
| T3 | Hand-strength table v2 | From T1: "reads" arm promoted, probe arm dropped, `_late` bug fixed |
| T4 | | From T2: Nash moved into version 0 |
| T5 | | From T3: jammer range set from its VPIP, trade arm dropped |

Lessons (also in SKILL.md, "What has bitten us"):
- **A swallowed exception hid a dead layer for four rounds.** `Bot._late()` was missing, so the ICM layer and the trade arm never ran, while the simulator reported 0 errors. The safety wrapper must count the exceptions it swallows, and only a count of zero passes.
- **Turning on a layer turns on its assumptions.** Fixing that bug switched on an assumed 25% jam range against a seat with a 4% VPIP, so the bot over-called. Every assumption about the field needs a count behind it.
- **Check a layer's decisions on the machine before you upload it.** For example, run a few hundred tables and count how the bot's all-in calls turn out. This needs no history. The over-call could have been caught before T3 instead of being fixed at T5.
- **Arms were promoted too early** (+2.1 ± 2.5 at T3, +2.7 ± 2.6 at T4). At about 250 tables per arm, points cannot clear two standard errors. Compare arms at the decision level instead, or give them more seats.
- Reads based on decisions beat reads based on points. The trade sampling hit 458 µs, which is over the ~300 µs budget.

## The stance we arrived at (details in `2-playbook.md`)
- Be aggressive preflop: raise or fold, rarely limp. Make one heads-up flop bet after raising. Jam or fold when short.
- **Small-bet defense was our biggest measured gain:** call small bets and automatic bettors with any pair or draw, for about +1.1 to 1.6 points per table where such seats sit and about 0 elsewhere [sim]. The size cut-off is fragile.
- Call all-ins tightly, using ICM and the seat's counted range. Catch bluffs on the river only with evidence.
- Do not use the fast preflop-range pot-odds shortcut: it over-calls, at about −1 point per table [sim]. Raising combination draws and checking top pair on the river both lost against callers.
- Treat the time bank and the work queue as insurance, not as core design.

## Where things are
Local paths, the team's practice server and git details are left out of this public copy. Everything an agent needs on the night is in this skill.

## Open items (ask before acting on any)
1. (internal: commit and push)
2. (internal: practice server setup)
3. Optional: change the rehearsal kit to the real `act(state, memory)` contract.
4. Build a test field written by Codex from naive prompts, which is the most honest test we still lack.
5. Tell Sam: our test supports his entry 20 direction, but his fast form over-calls, and we disagree with making the work queue core design.
6. Ask the organizers or a Gamemaster whether plain-text notes may be open during the build.
