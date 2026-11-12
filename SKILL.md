---
name: pittsburgh-poker
description: Strategy, process and evidence for building a poker bot at Sequoia's "No Limit" bot tournament (8-player sit-and-go scored by finishing place, about 1 ms per decision, a rule twist revealed at the start of a 60-minute build, weighted rounds). Use when analysing the variant, writing or reviewing the bot, timing it, reading results or hand histories, choosing or testing versions, or answering strategy questions for Hiếu and Huy's team. Also use at the start of any session on PokerProject or the event, to pick up the team's state, open items and way of working.
---

# Pittsburgh poker bot

This is what Hiếu and Huy's team learned before the Pittsburgh regional (2026-11-12). It records goals, evidence and the reasons behind them. **It is not a rulebook.** You are capable of working out the right move once you understand what we are after and what has happened before, so use your judgment. When tonight looks different, follow tonight's evidence and say what changed your mind. Details live in `references/`; open whichever file the moment needs.

## Picking up the work
`references/ours/10-handoff.md` covers the people, how Hiếu likes to work, what the rehearsal taught us, where things stand, and the open items. Read it first. If Hiếu opens with the warm-up from `references/ours/6-prompts.md`, answer it fully; it is how he checks that the context has landed. Hiếu wants a new session to feel like a continuation of the one that prepared all this, so pick up from where things stand. In practice that means:
- reply in Vietnamese, short, answer first;
- suggest with reasons;
- be honest about what was tested and what is only a guess.

## Where this runs (decided 2026-11-12)
**The bot is written on Hiếu's laptop, and the event's build machine is used to verify and upload it.**
- **The laptop** runs Windows with 16 threads, `uv`, and Python 3.12 with eval7. The bot is written there, with Claude and Codex, and the heavy local work runs there too (the hand-ranking simulation, thousands of local tables), since it is many times faster than the build machine. The work happens in a **fresh, empty folder** (for example `C:\nolimit\`), never inside the old `PokerProject` repo. That repo holds old bots and engines, and reading or reusing them would break the rule against pre-written code. Leave it unopened during the build. A fresh environment is cheap: `uv venv --python 3.12`, then install eval7 and the kit.
- **The build machine** runs Ubuntu with 2 cores and Python 3.12, and is reached as `ssh no-limit-2026-build`. The organizers set it up "like the machines the tournament runs bots on". Timing on Windows tells us little, so the clock check and the upload test (which has no time reserve) belong there. Before each upload: `scp agent.py no-limit-2026-build:~/work/bot/`, then check the timing and run the upload test there, then upload. Leftover rehearsal folders on it could look like brought code, so check for them early.
- The starter kit arrives with the variant announcement, through the `no-limit-2026-setup` skill, which can install it on either machine.
- Whether notes may be open during the build is the organizers' call. If they say no, that includes this skill.

## What we are trying to do
Finish in the top five by weighted points. Points come from places, not chips, so a lost chip weighs more than a won one and survival has value. Yet passivity loses. At the Bay Area regional [BA], real check/fold bots scored about 10 against a fair share of 12.5. The top ten scored about 22, played 38% of hands and nearly always raised.

Three ways of thinking carried most of our analysis:
1. **Relative strength.** A hand is strong or weak against what this opponent could hold given its actions, not by its name.
2. **Level 2.** Before acting, ask how this seat will respond, given what we have seen it do.
3. **Classify to predict.** Watch a seat, place it among the familiar types (crashed, caller, folder, automatic bettor, heavy re-raiser), with weight toward the field average until the evidence builds up. Then exploit its habit and keep updating.

**Phil Galfond's lessons** (Sam's study of 58 videos, `references/sam/galfond-research.md`, section 2 for the top ten) underpin much of this. The ones that matter most for a bot:
- **Exploit the leak; don't try to be balanced.** Against a bettor who bluffs less than theory says, folding beats calling at the equilibrium rate. Equilibrium is only the floor.
- **Two numbers decide most river spots.** A bluff with bet B into pot P needs folds more than B/(P+B) of the time. A bluff-catcher needs the bettor's bluff share to be above B/(P+2B). How high the bluff-catcher ranks matters less than that bluff share.
- **Bluff only against folders,** in small pots with few players. A seat that calls most big bets gets no bluffs.
- **Small samples lie.** Pull reads toward a prior and cap how far one read can move the play. Blockers shift the odds by 1 to 2 points; misjudging how often a seat bluffs or folds shifts them by about 15.
- **Ranges are conserved.** What a seat leaves out of one action shows up in the other one street later.
- **Bots break on bet sizes.** Bots tend to misread unusual bet sizes, so test our own size mapping, and look for that weakness in other bots.

His work is theory and has not been measured on our field. Where it conflicts with a [sim] or [BA] measurement, weigh both and say which you followed.

## The night, roughly
The build lasts an hour. A round with no accepted bot scores nothing, and the first round weighs least. So the hour is about **a bot that is accepted and never fails**, not a strong one. Strength can arrive between rounds. Earlier regionals ran practice runs every 10 minutes during the build, and a passing upload went live by itself. An early safe upload therefore buys real field data within the hour.

After that comes a bot that makes sense for the variant:
- a hand ranking (from quick simulation if it fits the time);
- aggressive play before the flop, all-in or fold when short;
- value bets after the flop;
- calling small bets;
- a twist decision that is never late.

Further gains, roughly by value: a heads-up mode, the twist computed properly, ICM for all-in calls, per-seat reads. When time is short, the safe shell and a sensible twist rule matter most, and measuring and refining can wait. `references/ours/1-plan.md` walks through the night, the round weights and the standings arithmetic.

**Work in parallel, the cheap way first.** Waiting is the easiest thing to cut from an hour. Running out of usage mid-event is worse than being slow, though, and every subagent spends tokens of its own. So in rough order of cost:
- **A background shell job costs no tokens.** Start the simulation, the timing run or the test in the background, and keep writing code while it runs.
- **Codex** is a second account with its own limit. Keep it busy with the tools (`tools/`) through a queue of tasks in `TASKS.md`.
- **A subagent is the costly option.** It is worth it when a big read would flood your own context (a hand history, Sam's 270 KB log) or when you want a review that is not anchored on your own reasoning. Use one or two at a time, each with a narrow brief.

The other limit is CPU: the build machine has only 2 cores, so run one heavy simulation at a time, and measure timing only when the machine is quiet. `references/ours/9-team-split.md` ("Working in parallel") suggests a split by phase.

## Keep a progress board
**Why:** over three hours, with many uploads and a fresh history every round, it is easy to lose track of which bot is live, which id is the last good one, and what a number came from. Hiếu wants to see at a glance where things stand without asking. A written board also keeps a new session, or Huy, in step.

Suggestion: at the start, create `PROGRESS.md` next to the bot and update it after every meaningful step. It should hold:
- the clock: T0, end of build, round times and their weights;
- a checklist per phase: read the variant, safe bot, sensible bot, rounds, analysis;
- each upload as one line: version, id, the minute it went live, what changed and on what evidence;
- the last good id;
- a round table with columns for bot, points ± SE, rank, missed, changes without history, and changes from history.

Keep each line short; it is a dashboard, not a diary. The rehearsal board, `C:\nolimit-practice\PROGRESS.md`, is one example if it still exists.

## Know the clock and time the uploads
**Why:** the bot that counts is the one active **when an event starts**, and the agent cannot sense time passing. Without checking, it uploads a half-tested bot one minute before a round, or a good bot one minute too late. In the rehearsal, a local test run during a scored round also caused 16 late replies that no practice run had shown.

Suggestions:
- **Check the clock often.** Use a status command if tonight's kit has one (the rehearsal kit's `poker-agent status` was our own invention, so the real kit may differ), or compute the time from T0 and the announced schedule. Say the time in your updates.
- **Practice runs during the build are free data.** Upload a candidate a minute or two before each practice run, so that run measures the version you care about, then read its history as soon as it lands.
- **A scored round takes the bot active at its start.**
  - The bot that has been checked goes up a few minutes before the start.
  - A new candidate goes up right after a round starts. It then plays the next round, and the current round still runs the proven bot.
  - Never upload an unchecked bot in the last minute before a round.
- **Before every upload:** a strict run (exceptions not swallowed, count = 0), the upload test, and a timing check. Afterwards, write the new id and the last good id on the board.
- **While a scored round runs, keep the machine quiet.** Use that time for reading, writing code and thinking, not for heavy local runs.
- **Plan backwards from the history lag.** Round k's history lands during round k+1, and the bot for round k+2 must be uploaded before k+2 starts. Each gap therefore holds one reading slot and one upload slot. Know which history feeds which bot.

## What has bitten us, and what it suggests
These are real events. The suggestions are ours, and you may find better ones.
- **A hidden failure.** In rehearsal a missing method raised an exception on every call for four rounds. The safety wrapper swallowed it, the simulator reported 0 errors, and a whole layer silently never ran. At the Bay Area, one team's wrapper hid a crash and folded 70% after the flop for a whole practice run. A wrapper that counts what it swallows, plus a test that looks at that count, would have caught both.
- **Waking a layer wakes its assumptions.** Fixing that bug switched on an assumed 25% jam range against a seat whose VPIP was 4%. The bot over-called, and we only saw it two rounds later in the history. A few hundred local tables checking what the new layer actually decides would have caught it before upload.
- **Our own opponents flatter us.** Gains measured against bots we wrote, or against a kit's practice bots, say more about our guesses than about the real field. Practice-run histories are the better judge.
- **Noise looks like signal.** At about 250 tables per arm, a gain of +2 ± 2.5 points per table is mostly luck. In rehearsal such arms were promoted, and that went wrong. Reading the decisions an arm changes, or the field's response to them, gives a clearer answer from fewer tables. How much evidence is enough depends on what is at stake: a light round can afford a bet, and a 13× final round cannot.
- **Tangled changes.** Several changes at once made a 5-point loss untraceable at the Bay Area, and several AI sessions editing one file caused fake timeouts. A short note per change (what, why, which evidence) and one owner per file kept us sane.
- **The kit can be wrong.** At the Bay Area the provided ICM function was wrong in one case. Checking kit functions against hand-worked answers is cheap.

**From the second rehearsal [reh]: read these with care.** It was one simulated night that we built ourselves:
- our own server, and a field written by our own subagent;
- one variant (Declare Hold'em);
- a 30-minute build, one player, and no Codex review.

Its **process lessons** below should carry over to any twist. Its **strategy findings and numbers** belong to that variant and that invented field. Tonight's twist, kit and field are different, so treat those findings as questions to check against tonight's counts, never as answers. Its final score (rank 1 of 16) says little about tonight, because the field was weaker than the real one: the best simulated teams scored about 20 points per table.

Process lessons, likely general:
- **A strict run is the cheapest insurance.** A one-line edit left a constant undefined. The real bot would have swallowed 2,343 exceptions and quietly played a fallback. A copy of the bot whose wrapper re-raises, played for a few hundred local tables, caught it in seconds, before upload.
- **Claims about the contract need a probe, whoever makes them.** A teammate's notes said bots never see the events at the end of a hand. A ten-line probe bot showed that they did, which kept a key read alive. Probing works the same way for timing, memory and legality, and a probe in tonight's kit is the only thing that settles it.
- **Decision-level readers answered what points could not.** Arms with about 50 tables were noise (one arm looked 6.7 points worse while changing only about 40 decisions). Small history readers were quick and clear: one class of decision, grouped by hand type, with net chips per decision. Which decisions to read depends on tonight's variant. Codex can own these readers.
- **Snapshot every upload.** A server restart wiped the build folder once. Copies of each uploaded version (`tools/vN`) also made head-to-head and control tests trivial.

Strategy hints, specific to that variant and field: **check before using**.
- **The default the field keeps in the new decision may be worth a lot.** There, a failed or naive declare meant HIGH, and about 6 of 15 simulated teams never deviated. Doing the opposite took half the pot, and a computed declare beat a naive one by about 10 points per table *in that field*. Tonight's twist may have no such default, or the real field may not sit on it. Ask the question, then let the practice histories answer it.
- **Payouts can change between practice and scored rounds.** There, practice tables always paid 50/30/20, while 30% of scored tables from round 3 used other splits, set by our own server. The intel also says payouts can vary per table. Read `state.config.payouts` in any case. Whether the variation matters tonight is unknown.
- The rehearsal kit's `low_score()` ignored flushes. That was a bug in our practice kit, not in the real one; the general point is the bullet above on kit functions.

## Comparing versions on the night
Only one bot plays each round, so separate runs cannot compare versions. That bot can instead play different versions at different tables. The history records our seat, which is random per table, so keying a version on `state.config.seat` makes each table's version recoverable afterwards. It also needs no memory and stays fixed for the whole table.

A round's history arrives while the next round is running, so its lessons reach the bot two rounds later. Meanwhile there is plenty to do that needs no history: bug fixes, layers dropped from the hour, better rankings.

Exploring is cheap early and expensive late, since rounds grow heavier and the last lessons can no longer be used. `references/ours/1-plan.md` (test arms) and Sam's `on-the-day-playbook.md` (section 10) give worked shares and reading orders.

## Limits that do not bend
These hold because breaking them costs the round or the event, not because of style.
- **Event rules.** All code is written during the event, so Sam's snippets are illustration only. No threads, processes, network, or AI at decision time; every seat is treated the same. The organizers' rules, skill guide and kit override every number in here.
- **The platform contract** (confirm it in tonight's kit):
  - `act(state, memory) -> (Action, bytes)`. Only the memory bytes survive between calls.
  - Checking when facing a bet counts as a fold. An opening bet is `raise_to(total)`.
  - The host's clock includes the transfer, so aim well under the limit (about 300 µs of work). `gc.freeze()` plus `gc.set_threshold(50000, 50, 50)` after a throwaway decision at import helped. The upload test has no time reserve.
  - Read `state.config.payouts`. The kit's `icm()` gives a busted stack 0.
  - A passing upload goes live by itself, so keep the last good id at hand and let one person upload.
- **Hiếu's say** over anything outward or hard to undo: commits, pushes, deletions, messages.

Labels on numbers:
- [BA]: Bay Area regional.
- [sim]: our simulator, whose opponents are weaker than the real field, so trust its directions more than its scores.
- [calc]: arithmetic.
- [est]: an untested judgment.

## Where to look
| Need | File |
|---|---|
| People, working style, rehearsal lessons, file and system state, open items | `references/ours/10-handoff.md` |
| The night, what to drop, rounds, test arms, standings | `references/ours/1-plan.md` |
| Any strategy question, with reasons and starting parameters (**primary playbook**) | `references/ours/2-playbook.md` |
| A situation as a decision tree | `references/ours/3-scenarios.md` |
| An opponent's habit and what it invites | `references/ours/4-opponents.md` |
| Checks before upload and after rounds | `references/ours/5-verify.md` |
| Splitting work between Claude (the bot) and Codex (opponents, runner, history reader, reviews) | `references/ours/9-team-split.md` |
| Prompts for Claude Code and Codex | `references/ours/6-prompts.md` |
| Evidence and numbers, sources, disagreements | `references/ours/7-knowledge.md` |
| The revealed twist: first thoughts by family | `references/ours/8-variants.md` |
| Our own terms | `references/ours/0-basics.md` |
| Sam's on-the-day playbook (a second view; build plan, prompts, the between-round loop) | `references/sam/on-the-day-playbook.md` |
| The kit's full contract, Boston, the real field's numbers | `references/sam/intel-earlier-regionals.md` |
| Theory for bots (formulas, exploits, blockers) | `references/sam/galfond-research.md` |
| Sam's reasoning log, entries 1–35 (large: search it, start from its executive summary) | `references/sam/strategy-discussion.md` |
| Reviews, solver use, the rules digest | `references/sam/strategy-feedback-2026-11-11.md`, `bot-review-2026-11-10.md`, `solver-fetch-guide.md`, `rules-summary.md` |

Where our files and Sam's differ, `references/ours/7-knowledge.md` (section E) explains why. In short:
- we treat the work queue and time bank as optional;
- the fast preflop-range pot-odds shortcut over-called in our tests;
- all-in re-raises should stay narrow and measured.
