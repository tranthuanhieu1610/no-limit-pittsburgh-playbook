# 1. The night

A sketch of how the evening might go and what we are aiming for at each stage. It is a guide for priorities, not a schedule; things will take longer than expected, and that is fine.

## Before we arrive
- Team registered with the applied email; OpenAI credits claimed; the remote build machine reachable (`ssh no-limit-2026-build`). Worth checking that `eval7` imports once the kit is installed.
- Claude Code and Codex on separate accounts, so a usage limit on one does not stop us.
- Laptop and power bank charged, photo ID, VPN off, phones on cellular.
- Help desk from 4:30 PM, check-in 5:00, variant reveal 6:00 sharp. Carnegie Music Hall, 4400 Forbes Ave.

## The few things we hold firm, and why
These are the only parts that do not bend, because each guards against a loss that cannot be undone.
- **A failure inside the bot should never cost a decision.** Wrapping the whole decision so any error returns a safe action means a bug becomes a fold, not a crash for the whole round.
- **Replies well inside the limit.** A late reply is played as a fold, and the machine may be busy. A clock check before optional work, and a frozen garbage collector, keep us safe.
- **Always a proven bot running.** The latest accepted upload plays the next round. An untested upload just before a round can sink a whole round, which is why we avoid it.
- **Kit functions checked before we trust them.** At the Bay Area the provided ICM function was wrong in one case; together with a flop leak it cost the 6th-place team more than its margin to 5th.
- **The event rules.** No code brought in; no threads, processes or background work; no network or AI at decision time; every seat treated the same; nothing public before the event ends. Breaking these risks disqualification, so they are not trade-offs.

## The build hour

**What we want from the hour:** a bot that is accepted, correct and never fails. It does not need to be good yet. Uploads stay open through the night, and the first round carries little weight, so the better play can arrive later.

**What the kit told the earlier regionals (check tonight's version):**
- **Practice runs of about 1,000 tables every 10 minutes during the build hour.** A first bot uploaded around minute 15 brings real field data by about minute 25: that is the main reason to upload early.
- **A passing upload becomes the active bot by itself,** and a team with no active bot scores zero for a round. Uploads were allowed every 30 seconds. So a quick test upload can replace a good bot: keep the id of the last good upload at hand.
- **Only the `memory` bytes survive between calls** (`act(state, memory) -> (Action, bytes)`); nothing kept in `self` or in globals does. Per-seat counters and anything else per table go into those bytes.
- **The upload test has no time reserve.** Test with the reserve at zero before uploading.
- **Count fallbacks.** One team's safety wrapper hid a crash and folded 70% after the flop for a whole practice run. The health record (decisions, missed, restarts, error log) after each practice run shows this.
- **Round weights may not be 1 to 6:** Boston's last round counted 13 times. Ask in the first minutes; it changes how much the late rounds matter.
- **One AI session per file.** Several sessions on one laptop caused fake timeouts and overwrote each other's work. One change at a time, too: three at once made a 5-point loss untraceable.

**A rough order of priorities** (the times are guesses to help pace ourselves):
1. **Understand first.** The variant (the seven questions in `3-scenarios.md`), the Agent interface, what the local simulator can do. Coding before understanding the new rule is the easiest way to lose the hour. Meanwhile the verifier can check the kit's `icm()` and ask the Gamemaster questions.
2. **A safe bot, accepted.** Legal moves, no errors, fast replies, and some sensible handling of the variant's new decision (better than whatever default the platform applies on a timeout). This is the one thing with a real deadline: without an accepted bot when the build ends, T1 scores nothing. Earlier is better; somewhere in the first half of the hour feels realistic.
3. **A sensible bot, built for this variant.** A starting-hand ranking for the variant, raise-or-fold before the flop, jam-or-fold when short, bets and calls after the flop by strength against the price, and calls against small bets (our best-tested gain, and it needs no reads).
4. **Refinements**, roughly by value: a heads-up mode (most tables end heads-up, and the upload test is heads-up); the variant's own decision computed properly (which card to keep or show, what an auction win is worth) where a quick simulation can settle it; all-in calls from ICM; per-seat counters, which unlock the reads (automatic bettors, heavy re-raisers, crashed seats). Whatever does not fit moves to the gaps between rounds.

**Two kinds of work run side by side.** Thinking goes into the variant: what it changes, and what its new decision is worth. The poker base mostly comes from this playbook through the prompts, so the builder's agent can type it while the people think. The verifier does not need a script: checking each candidate before upload (no crash with 2 or 8 players, nothing against the rules) and working out the variant independently are the most useful things.

**If the hour goes badly:** keep the last accepted bot, fix one thing at a time, remember that T1 is the cheapest round.

### When time runs short: decided in advance, so nobody has to weigh it under pressure

**Never dropped** (without these the hour is lost):
1. Understanding the variant's rules.
2. The safe shell, uploaded and accepted.
3. A sensible rule for the variant's new decision (not random, never late).
4. A starting-hand ranking. If the simulation is slow, a rough formula (pairs, high cards, suited, connected) is enough for now.
5. Raise-or-fold before the flop, jam-or-fold when short, call by pot odds after the flop (which includes calling small bets).

**Dropped first, in this order** (each moves to the gaps between rounds):
1. Measuring how much the variant matters in the simulator.
2. Per-seat counters and reads (automatic bettor, re-raiser, crashed seat).
3. The all-in bar from ICM: until it is in, a flat rule "call all-ins only with very strong hands" is safe.
4. Raising combination draws, probing, river bluffs: off until the histories support them.
5. Computing the variant's decision by simulation: the sensible simple rule stays until then.

**Tests worth running inside the hour** (a few minutes each):
- 2 players and 8 players in the local simulator: zero failed decisions.
- The slowest decision time, under the clock stop.
- One glance at the frequencies (share of hands played and raised) to catch something absurd.

**Tests that do not fit the hour:** comparing versions by points, accuracy checks of equity estimates, split tests, sparring against preset styles. They either need far more tables than the hour allows or give answers too noisy to act on.

### Choosing between versions during the night

A formal multi-armed bandit does not fit: one active bot per round, about 6 to 8 rounds in all, each confounded with a field that changes, and lessons arriving a round late. (A bandit inside one table, trying settings hand by hand, was tested and captured almost nothing.) The spirit still applies: explore while rounds are cheap, settle as they get heavy.

- **Choose by the field's numbers, not by round scores.** Fold rates to small bets, bets when checked to and re-raise rates are precise to about a percentage point after one round, and the price arithmetic turns them into a setting. Round scores need a gap of most of a point per table before they mean anything, and the field changes between rounds.
- **Practice rounds are free pulls:** a riskier version can go there, but their scores run 1.5 to 2 points high, so read the field's numbers rather than the score.
- **A round's score is mainly a disaster check:** a collapse means returning to the proven version at once.
- **Test arms inside a round (a real bandit).** The one submitted bot can choose, per table, which version to play: most tables the main version, the rest a few test arms. Every table starts fresh, so this works, and all arms meet the same field in the same round.
  - **Size it for what we want to learn.** One table's points swing by about 18, so with 10,000 tables a round: 5% for one arm (500 tables) only separates differences of about 1.6 points per table; 5% split five ways tells almost nothing by points. 20 to 40% for two or three arms separates about 1 point. Reading the arm at the level of the decisions it changes (what each changed decision earned against folding there), or reading the field's response to it, works with far fewer tables, so 5% is enough for those.
  - **It is cheap early.** An arm 1 point worse on 30% of T1's tables costs 0.3 weighted points; 5th and 6th at the Bay Area were 4.5 apart. So T1 can explore boldly, T2 a little less; from T3 shift tables toward what won (T1's history has arrived by then); T5–T6 nearly all on the best.
  - **Two conditions.** The history must show which arm each table played and its result: key the arm on something it records (our seat, which is random each table, or our first cards), never on a random generator created at import (it repeats at every forked table). And arms are combinations of switches already in the bot (probing on or off, the small-bet cut-off, steal width), not new bots; there is no time to write those.
  - **How Sam's version does it** (his `on-the-day-playbook.md`, section 10, the method from our 11 November call):
    - **Key the arm on `state.config.seat`.** The history names tables by iteration and table, not by the `table_id` the bot sees, but it does give our seat. Seats are random per table, so eight seats give shares in eighths (for example seats 0–4 on the main version, one seat each for three arms). The suits of our first hand give finer shares if needed. Python's `hash()` differs between processes, so it cannot be recomputed later.
    - The arm depends only on the seat, so it needs no memory and stays the same for the whole table.
    - **Version 0 is the bot we would submit anyway; each arm differs from it in one thing.**
    - **Read timeouts and fallbacks by arm before points by arm**: a slower arm can lose on time, not on play.
    - Leave filler tables out of every count, and check the arms came out balanced by seat.
    - **Moving tables between rounds:** an arm more than two standard errors better becomes version 0; between one and two, give it more tables; worse by more than one, drop it; move shares halfway, not all the way. Sam keeps version 0 at 50% or more in rounds 1–3, 80% in round 4 and all tables in rounds 5–6.
    - **Few arms, big differences.** With five equal arms, the best-looking one looks about half a point better than it is by luck alone.
    - **Check in the first practice run** that the bot sees its seat, that the history gives the same seat for a table we can recognise (by our first cards), and that the history is ready before the next round.

## Questions worth asking a Gamemaster
- **What are the round weights?** (Boston's last round counted 13 times.)
- Do practice runs happen during the build hour, and how often?
- Is there a time reserve per table, how is it charged, is there a cap on one decision?
- When do hand histories arrive, what is in them, are opponents named?
- Can payouts differ by table this time?
- May notes be open during the build?

## The six rounds

**The idea:** learn early when mistakes are cheap, and protect what works when the rounds weigh most. T4 to T6 carry 15 of the 21 points. At the Bay Area the two leaders were steady every round, while the teams just behind them started higher and faded as the field adapted.

**How information flows.** Rounds are 20 minutes apart and a round's hand history arrives during the next one. So T1's history lands while T2 is running, and whatever we upload then plays from T3 (the bot is frozen when a round starts). The moment a history arrives is the moment to read it and upgrade; there is no reason to wait. If the leaderboard shows a round's score as soon as it ends, that is an earlier disaster check.

| Round running | New information during it | An upload now plays in |
|---|---|---|
| T1 | practice history, if any | T2 |
| T2 | T1's history | T3 |
| T3 | T2's history | T4 |
| T4 | T3's history | T5 |
| T5 | T4's history | T6 |
| T6 | T5's history (too late to use) | — |

**Two kinds of upgrade, and neither has to wait for the other.**
- **Upgrades that need no hand history**, ready for T2 or any later round: the layers dropped from the build hour (all-in bar from ICM, per-seat counters and reads, the variant's decision computed by simulation); bug fixes; anything slow; a better starting-hand ranking once the simulation has run. These come from our own work and the local simulator, so they can go in as soon as each one is tested.
- **Upgrades that need a hand history**, from T3 on: parameters set from the field's real numbers (fold rates by size, bets when checked to, re-raise rate); exploits switched on where the field shows a leak; more tables moved to the test arms that won; fixes for leaks only the history reveals (late decisions, a costly decision type).
So T2 is usually the bot as it should have been at the end of the hour, and T3 is the first bot tuned to the real field.

**How much to test in each round.** A lesson from round k pays from round k+2 on, so exploring is worth most early:

| Test in | Its cost (weight) | Lesson pays in | Weight left to benefit | Share of tables for test arms |
|---|---|---|---|---|
| T1 | 1 | T3–T6 | 18 | Bold: 20 to 40% |
| T2 | 2 | T4–T6 | 15 | Moderate |
| T3 | 3 | T5–T6 | 11 | Small, mainly to read the field's responses |
| T4 | 4 | T6 | 6 | Almost none |
| T5, T6 | 5, 6 | — | 0 | None |

T2's arms are chosen before T1's history arrives, so they either continue T1's arms (more data) or follow what a practice history suggested.

**T6 is the meta game.** It carries the most weight (6 of 21 with weights 1 to 6; about 40% of the total if it counts 13 times as in Boston) and nothing learned after it can be used, so it is pure exploitation, in three ways:
1. **Pick the version by the standings.** Comfortably inside the top 5: the proven version. Near the line or behind: a bolder version that bets on our reading of the field (about 6 weighted points behind means needing about 1 point per table more than 5th in T6, which only a bold version can deliver).
2. **Aim at T6's field, not the field we last saw.** T6's upload is built from T4's history, and fields keep moving (at the Bay Area re-raises rose and folding to flop bets grew through the night). Extend the trend from T1 to T4 one step.
3. **Expect late exploiters.** A team entered a bot that re-raised 60% in the Bay Area's last round; teams that kept folding lost 1.4 to 1.7 points per table at its tables. By T6 the others have also read their histories, so our own habits are more exposed. Having the heavy-re-raiser read switched on helps.

The meta game lives in which version we submit. Inside each table the bot still just maximizes expected points, as in every round; gambling inside a table does not buy rank.

**Between rounds**, the most useful first look (`5-verify.md`) is usually: our failed or late decisions, how often the field folds to small bets, how often it bets when checked to, how often it re-raises, and which seats never play.

**Thinking about the standings:** if we are G weighted points behind 5th with weight W left, we need about G ÷ W points per table more than them. A small gap can close with confirmed improvements; a gap near a point per table only closes with a bolder version that bets on a reading of the field. Inside a table, expected points are always the aim, because luck at single tables averages out over thousands of tables.

## Staying calm
The playbook is there so nobody has to decide everything under pressure. One person uploads, so we always know what is running. A one-line note for each change (what, why, which evidence) keeps the two of us in step.
