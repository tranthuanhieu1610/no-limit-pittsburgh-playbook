# 7. Knowledge: the evidence behind the playbook

The single place for facts and measurements. Labels as in the README: [BA] Bay Area regional, [sim] our simulator, [calc] arithmetic, [est] judgment.

## A. The event

**Organizers' email (Nov 10):** pre-written code or bots are not allowed, all code must be written during the event; using Codex is not mandatory; all AI tools are allowed. Bring a charged laptop, power bank, photo ID. Thu Nov 12: help desk 4:30 PM, check-in and dinner 5:00, kickoff and variant reveal 6:00 sharp, Carnegie Music Hall (4400 Forbes Ave). Register, claim OpenAI credits, set up the remote machine beforehand.

**Official rules (section numbers):**
- 60-minute build of a Python bot implementing the kit's Agent interface; the starter kit has an agent template, a local simulator, an ICM calculator, the payout and the blind schedule (3.3). The variant is revealed at the build and differs at the Finals (3.2, 5.2).
- 8-bot sit-and-gos, random seating; empty seats filled with copies that score nothing (4.3, 4.6). 2,000 chips; blinds 10/20 rising every 25 hands; 200-hand cap with an ICM split of the remaining points (4.4, 4.5). The payout is announced at the build.
- 6 scored tournaments, 10,000 tables each; score = 1·T1 + 2·T2 + … + 6·T6 (4.7). T4 to T6 = 15 of 21.
- One submission every 5 minutes; the latest accepted is active; frozen when a round starts; files up to 100 MB (3.5, 3.7, 4.2).
- 1 ms per decision; an error or timeout folds, or checks when possible (3.7). No network, no outside services or AI during play (3.6, 7.1). State resets every table; opponents anonymous (3.8).
- Top 5 per regional advance and win $5,000; up to 5 wildcards across regionals by score (5.1).
- Disqualification: collusion, copying another team's code, interfering with the platform, abusing submissions, malicious code (6.1). No public sharing of the variant before the event ends (6.4).
- Rule 3.4 names Astra and Codex; the email says all AI tools are allowed.

## B. The Bay Area regional (Nov 6) [BA]

Source: the 6th-place team ("avalon") write-up, 8 pages, all six rounds re-analyzed (120,947 tables); Sequoia's recap.

**Format as actually played:** three hole cards; after the flop each player discards one and exposes one (chosen simultaneously; a failed choice discards the last card dealt and exposes the first). Blinds every **20** hands, **250**-hand cap. Payout 50/30/20, fair share 12.5. Six rounds 20 minutes apart, practice rounds in between, 5,000 to 20,000 tables each. A round's hand history arrived during the next round (so round k first informs round k+2); it held stacks, the event log, every seat's point equity and our own cards.

**Platform:** Python 3.12 with eval7; SDK `poker_agent_sdk`. 1 ms per decision plus a 100 ms reserve per table. The upload test plays 20 heads-up hands with no reserve and rejects a bot failing more than 10%. Per-table memory: a byte string of at most 64 KB. The module is imported once, then forked. The SDK's `icm()` gave a busted player in a paid place 0: `icm([0, 4000], [50, 30, 20])` returned `[0, 50]`. Their bot was one 150 KB file with tables embedded; freezing the garbage collector removed a 2.6 ms pause.

**Results:** 148 teams, about 127 per round.

| Place | Team | Per-round points per table (T1…T6) | Total |
|---|---|---|---|
| 1 | 2 Curry | 20.40, 20.24, 21.15, 20.47, 20.41, 20.08 | 428.72 |
| 2 | Lemonade | 19.78, 19.34, 20.67, 20.62, 20.09, 19.61 | 421.08 |
| 3 | AZ | 21.22, 19.44, 17.93, 19.06, 18.04, 17.27 | 383.96 |
| 5 | Team 72 | 22.19, 20.23, 17.89, 17.86, 17.83, 17.39 | 381.25 |
| 6 | avalon | 18.10, 16.73, 19.05, 18.26, 17.95, 17.53 | 376.71 |

The top two were steady; 3rd to 5th peaked early and fell as the field adapted. Places 3 to 6 were within noise and their order was set in rounds 1 and 2. About 18 points per table for the top 5, about 20 to win.

**How the field played:**
- Played 22 to 35% of hands, raised 17 to 27%.
- Facing a first bet heads-up the field folded 52% on the flop, 45% on the turn, 48% on the river. Round 2 leaders folded 59 to 69% of flop bets; round 6 leaders folded only 22% to bets under 40% of the pot (avalon 57%).
- Checked to heads-up, the field bet the flop 80% of the time (90% against avalon after it tightened). The weak pairs avalon folded held 54% equity against what bettors showed, where 28% was needed.
- Every preflop jam category beat folding (112,894 jams). Big blind jams over late-position opens: +0.8 to +1.2 points each; heads-up first-in jams +0.4 to +0.5.
- Marginal opens (10 to 45% band, outside the small blind) lost 0.07 points each; each preflop fold gained about 0.05 because others bust each other. Wider late steals: −1.24 ± 0.95 per table.
- Re-raises rose from 6.9% to 12.3% of chances; opens facing a re-raise from 16% to 28%. Strong teams folded 81 to 87% to re-raises (2 Curry 81%). A late entrant re-raised 60%; teams folding more than 62% at its tables lost 1.4 to 1.7 points per table.
- A version of avalon that re-raised 58% regardless of hand (one value function, actions drawn by probability) gained 4.4 points against their earlier versions and finished 100th of 125: the field called 46% of the time and held strong hands when it did.
- The ten weakest teams were each worth 1.2 to 1.85 points per table to a good bot seated with them.
- River bluffs into visible strength drew 10.5% folds and lost 4.3 big blinds each. One pair against an exposed card pairing the board lost 6.3 big blinds per call. Middle-pair calls lost 2.1 to 3.6 big blinds.
- Hiding top pair instead of exposing it: +0.27 points per hand (randomized, about 19,400 hands per arm; the most precise estimate of the event). 2 Curry exposed its higher card 97% of the time with no pair; avalon the lower 99%; untested which is better.
- Leaders bet about half the pot on the flop and more later.
- Sequoia's lessons: bots believe what they see (a shown card that paired the board got 72% folds); nobody bluffs the river; all-in bots no longer win.
- avalon's costly mistakes: over-calling the flop for two rounds (about 2.3 points per table); trusting the SDK's `icm()` (about 1.4 weighted points); tuning against their own bots.
- Their working method: one Claude session built, a second reviewed every release and analyzed histories, a third researched competitors, Codex analyzed the variant.

## B2. Second round of intel (Nov 11 evening; Sam's `intel-earlier-regionals.md` and log entries 34–35)

Sources: Sequoia's Boston recap, a Boston top-5 team's posts and terminal photo, and five public GitHub repositories from Bay Area and Boston teams, two of which contain the organizers' starter kit. Teams' notes can be wrong; the kit is the organizers' own files.

**Boston (Nov 9): flop-auction hold'em.**
- Every player bids "flop chips" on 5 candidate cards; the top 3 become the flop. Flop chips are a separate balance of 1,000, not part of the stack (this was the "FLOP-CHIPS" in the photo). A bid is five numbers; all zeros is legal. Average bids rose from 28 chips in round 1 to 66 in the last round.
- 270 teams, 231 ranked. **Round 6 counted 13 times** (weights were not 1 to 6). Fifth beat sixth by 0.59 weighted points; fifth averaged about 20 points per table.
- The 5th-place team: Codex and Claude Code in separate terminals checking each other; twelve versions; a local arena; a study of the leader from the hand histories ("aggressive play and larger auction payments"). "Poker was only half the game": choosing which version to submit was the other half.

**Pittsburgh gets a new variant.** The kit's engine can express more hole cards, discards and exposed cards, any extra decision phase, more than one board, and exchanging cards. Used so far: an extra card with discard and expose; a bidding phase. Sam's inference: several boards or exchanging cards next.

**The platform contract (from the kit).**
- `class Agent(poker_agent_sdk.Agent)`, `act(self, state, memory) -> (Action, bytes)`. **Nothing in `self` or in globals survives:** the module is forked and any copy may answer any table. The `memory` bytes (up to 64 KB, empty at each table) are the only state, and they travel inside the time limit.
- On an exception or timeout: check, else fold (and the variant's own default), and the **old** memory is kept. On an illegal action: the same, but the new memory is kept.
- Actions: `fold`, `check`, `call`, `raise_to(total)`; an opening bet is a raise; the amount is the total for the round. **Check when facing a bet is illegal and becomes a fold.** `state.can(kind)` gives the legal range.
- `state` includes cards, board, pot, `to_call` (not capped by our stack), seats with stack/bet/status/shown cards, blinds and `hands_until_next_level`, `bust_order`, `phase`, `variant`, `time_bank_ms`, events since our last turn, and `config` (payouts, hand cap, decision time, memory size). **Payouts can differ by table**: always read `state.config.payouts`. No opponent ids beyond the table.
- Time is the host's wall clock, including moving the state and the memory: 1 ms plus a grace (2 ms in the kit's code) plus a 100 ms reserve per table; a timeout empties the reserve. In-process timing is optimistic by 0.1 to 0.4 ms; one team's rule was 300 µs of real work. `gc.freeze(); gc.set_threshold(50000, 50, 50)` took one team's p99 from 1,078 to 144 µs. Start-up may take 30 s: heavy work at import, one throwaway decision, then freeze.
- Blinds every 20 hands (10/20 up to 2000/4000), hand cap 250, no ante by default. Same-hand busts: fewer chips at the start places lower.
- The kit's `icm()` gives a zero stack 0 even in a paid place; give busted seats their place from `bust_order` and call `icm` on live stacks only.
- Upload `agent.py` or a zip; Python 3.12 with numpy, scipy, pandas, scikit-learn, torch (CPU), lightgbm, xgboost, onnxruntime, numba and eval7 0.1.11. **One upload every 30 seconds; a passing upload becomes the active bot by itself; a team with no active bot scores zero for that round.**
- **Practice runs of about 1,000 tables every 10 minutes during the build hour** (the Format page as one team captured it): a bot uploaded by minute 15 has field data by about minute 25.
- An API per team: upload, switch the active bot, a "health" record (decisions, missed, restarts, error log), results (average points, margin of error, places), hand histories. Per-table results are only in the hand history, which arrived minutes after a round; tables are identified by `iteration` and `table`. A round may cull teams part-way and may correct for all-in luck.
- Fillers (which may be our own bot) fill short tables and do not score: leave those tables out of every count. Seats are random each table, so a version test can be keyed on `state.config.seat`.
- Side prizes exist; one team gave up 4.45 points per table chasing one. Ignore them.

**The real Bay Area field (practice round, 123 teams × 10,000 tables, one team's study; and two teams' scored rounds).**
- Field mean 13.0 points per table; top-10 median 22.1; bottom-30 median 6.5. **Bots that never played scored 9 to 11**, below the fair share (our simulator gives such a bot about 22: our stand-in opponents are far weaker and bust each other faster, so our absolute scores mean nothing).
- The top 10: played 38% of hands, open-raised 26%, opened to 2.5 big blinds, bet the flop after raising 74% of the time, limped 2%, jammed 30% of hands at 12 big blinds or less (field 15–18%). Jams were called 10 to 18% of the time.
- Fold to a bet after the flop: field 46%, top 10 55%. The top 10 used small bets (under 40% pot) twice as often as the field.
- With points: opening (+0.43), betting the flop after raising (+0.40), aggression after the flop (+0.27). Against: limping (−0.46), flops seen (−0.47), going to showdown (−0.41), calling (−0.38).
- Heads-up flop bets by the preflop raiser took the pot 45% of the time at 40% of the pot, 60% at 55%, 68% at 70%, 73% at 90% (a pure bluff needs 29, 35, 41, 47%). **Against two or more players about break-even; a second bet on the turn after a call about break-even.**
- All-in re-raises over one open at 15 to 50 big blinds took the pot 74 to 78% of the time (+1.5 to 2.8 big blinds each); above 50 big blinds they lost; each extra player still to act cut folds by 8 to 10 points. Opening to 4 big blinds earned about twice what 2.5 did. Open-jams at 12 to 60 big blinds got 80 to 85% folds.
- Leaders opened very wide late (small blind ~90%, button ~67%) and bet 75% of the pot on the flop; the 6th-place team opened the button 38% and also did well. Sequoia: loose-aggressive bots averaged 14.9, tight-passive 13.0, tight-aggressive 12.4, loose-passive 12.1; "no single dominant strategy". Exposing a card that "misleads both ways" averaged 14.5, "always looks weak" 12.8 (most bots showed their weaker card).
- One team's big blind folded 67% to late opens; top teams re-raised 29 to 46%, mostly all-in. Two teams made hundreds of river calls that could not win given the opponent's exposed card. Median bust: hand 61 (top 10: 79; bottom 30: 33).

**What teams got wrong:** a safety wrapper hid a crash (it folded 70% after the flop for a whole practice run; count every fallback); the big blind limped everything because `call` was legal in an unopened pot; an uncapped re-raise loop; tests against their own bots; small samples (+4.22 on 32 tables was −0.82 on 128); several AI sessions on one laptop caused fake timeouts and overwrote each other's files; three changes at once; a solver chart that never fired in 55,560 decisions; a pre-made plan thrown away when the kit differed.

**Sam's simulator checks of three versions** (3,000 tables, against the three mixes that fold most): wider late opens +1.08, +0.04, +0.42 (never lost); more bluffs +0.34, −0.06, −0.20 (follows the opponents' folding); all-in over any raise up to 50 big blinds with the top 25% **−2.44, −2.48, −1.94**.

## C. Our own measurements [sim]

**Our main bot** (the playbook bot from the research pipeline, against our 10-style test field): about 29 points per table. It folds about 77% to bets after the flop; about 75% to re-raises (the earlier "88%" was its fold rate facing an open); steals 43% when folded to. Among tight bots tables last about 187 hands, so most reach the cap. A check/fold bot scores 1.7 against four copies of it.

**Huy's four counter-bots** (pndh branch): the bluff exploiter (bets about half the pot whenever checked to) scored 15.05 in a 4-versus-4 against our bot; all four lost 0.8 to 1.2 points per table to our bot in the test field. All four share a bug: the small blind always limps when unraised, even with aces or a short stack.

**Defending against small bets and auto-bettors** (8,000 tables per field, same deals for every version, points per table against the main bot):

| Field | Read the seat, then call | Call every bet up to half the pot | Up to 40% of the pot |
|---|---|---|---|
| Test field (three mixes) | about 0 | +0.13 to +0.15 | +0.14 to +0.19 |
| 2 auto-bettors + 5 test bots | +1.32 | +1.52 | +0.10 |
| 3 auto-bettors + 4 main bots | +1.00 | +1.47 | +0.01 |
| Huy's four + 3 main bots | +0.48 | +1.17 | 0.00 |
| 7 main bots, nobody deviates | −0.02 | +0.07 | 0.00 |

A second run combining both (call up to half the pot, or against a seat seen betting most times checked to) gave +1.10 to +1.63 where auto-bettors sat and −0.15 to +0.20 in the test field.

**Sam's broad version (every flop/turn bet decided by pot odds against the bettor's estimated range,** the range being the top share of all hands ranked on the board, its width taken from the seat's betting rate; 6,000 tables per field): about the same as our narrow defense everywhere: +0.12, +0.21 and −0.23 in the three test fields (all within ± 0.5), +1.54 and +1.56 with auto-bettors, +1.21 with Huy's bots, −0.07 where nobody deviates. Same value, but as written it took 7 to 30 ms per decision, far over the limit, because ranking every opponent hand is slow.

**The fast version of the same rule** (the bettor's range taken from preflop percentiles, one of four ranges picked by the seat's betting rate and the bet size, the method that fits in time): −1.21 ± 0.53 in the main test field, −0.79 in the strong one, −0.38 in the held-out one; +1.62, +1.71 and +1.30 where auto-bettors or Huy's bots sat; −0.12 where nobody deviates. A preflop range ignores that the bettor holds something on this board, so it overestimates our chance and over-calls against value bettors. The narrow small-bet rule gets the gains without the losses.

**Sam's ideas, same method:** raising combination draws added about 0.2 against tight bots but cost 0.92 ± 0.34 in the main test field (0.25 to 0.34 in the others). Checking top pair on the river cost 0.64 ± 0.34 in the main test field. Neither cost anything at a table where nobody deviated.

**Other results:** stealing with any hand behind seats that only check or fold: about +1 point per table. Timed-out decisions: 1% costs 0.1 to 0.15 points per table, 10% costs 0.7 to 1.5. Calling all-ins wider against tagged aggressive seats by a flat amount: −2.3 against push-bots. Big isolation raises: −0.54 even with perfect knowledge. Profiler on versus off: +0.06 in the main field, +0.56 in a weak field.

**ICM thresholds** (50/30/20) [calc]: equity needed to call an all-in for the whole stack with equal stacks: 56% (8 left), 61% (5), 65% (4), 57% (3), 50% (2). With 6,000 / 5,000 / 4,000 / 1,000: the 4,000 stack needs 73% against the 6,000, 60% for the 6,000 against the 4,000, 52% for the 4,000 against the 1,000. Points per 1,000 chips fall from 6.9 (at 500 chips) to 4.5 (at 8,000).

**Timing on the event build machine** (2 cores, Xeon Platinum 8488C, Python 3.12.3, eval7):
- Idle: a whole decision 9 µs typical, 150 µs at the slow end, none of 60,000 over 1 ms. ICM for 8 stacks 29 µs; an all-in threshold 82 µs; win chance by the river with 1,000 samples 75 µs; share of a 216-hand range beaten now 69 µs (28 µs grouped by hand class); narrowing a 370-hand range 172 µs; an exposed-card range counted exactly 24 µs.
- Every core busy: 1.2 to 1.7% of decisions over 1 ms; about 2 more points of late replies per 100 µs of work.
- Too slow: help/hurt card counts (1.0 ms and up); a three-pair choice with 100 Python trials per pair (0.72 ms).
- Equity against an estimated range, by variant (idle): ranking all ~1,081 opponent combos on a flop 0.5 ms before sampling, and 1.1 to 2.3 ms with a naive Python Monte Carlo (100% of decisions over 1 ms); eval7's C Monte Carlo against ranges built at import 31 µs (top 10%), 43 µs (20%), 62 µs (35%), 181 µs (all hands) at 300 samples; a Python Monte Carlo without rebuilding lists about 2.3 µs per sample (117 µs at 50, 228 µs at 100); an exposed card's ~45 hands counted exactly 20 µs; two boards with 50 samples 1.1 ms as first written; "exactly two of four cards" 2.7 to 4.7 ms as first written. Naive 50-sample estimates were off by about 4 to 5 points on average, 150 samples about 2.7.
- A full garbage collection with 300,000 table objects alive: 20 ms; after `gc.freeze()`: 0.002 ms.
- `eval7.py_hand_vs_range_exact` was wrong on 61% of flops and 45% of turns; both eval7 range functions ignore weights.
- After a fork, a random generator created at import gives the same numbers at every table; `random.random()` differs.
- A busy background thread delays replies by about 5 ms; starting a thread costs 34 µs, forking 684 µs.

## D. Theory that the playbook uses

- **Exploiting is where the points are; balance is a floor** (Galfond): against a bettor who bluffs 20% where balance is 33%, calling at the balanced rate loses 200 per 100 pot-size bets, always folding loses nothing.
- The price formulas and the two-street rule (`2-playbook.md`, section 2).
- **Blockers are small** (1 to 2 points against about 15 for a wrong frequency estimate); removing known cards from their range already captures them.
- **Ranges are conserved:** a seat that skips bluffs on one street has weak hands left in its checks, so it folds more on the next.
- **Small samples mislead:** 25 observations can show 72% folds when the truth is 50%. Shrink toward a prior and cap how far a read moves a decision.
- **"Aggressive" hides opposite types:** an over-bluffer (call it down) and an over-valuer (fold to it); its showdowns decide.
- **One value calculation instead of rules** (Sam's entry 21): for each action, value from our chance against what they bet with, our chance against what continues, their fold rate, and the ICM cost of a lost chip, with theory's values as the starting point and observations moving them. Clamp it (if it wants an action far more often than the default, fall back) because a wrong estimate is wrong on every table at once.

## E. Where sources disagree, and what is open

| Question | One side | Other side | What settles it |
|---|---|---|---|
| Wide steals | +1 behind crashed bots [sim] | −1.24 at the Bay Area [BA] | The fold rate of the seats behind, live |
| Probing when checked to | +1.3 to +2.4 against tight bots [sim] | −0.6 to −1 against loose ones [sim] | The field's fold rate to small bets |
| "Top pair or better" | Looser calls cost 5 points against our test field [sim] | Folds 72% to any bet where theory allows 25 to 50%; replacing it gained 1.1 to 1.6 against auto-bettors [sim] | Bet size and the seat's betting rate |
| Raising combination draws | Theory: a raise for value | −0.9 against a field of callers [sim] | The seat's fold rate to raises |
| Isolation raises | Fine at a normal size (theory) | −0.54 with big raises [sim] | Low priority |
| Randomizing actions | Protects against being modelled | Opponents forget between tables; the 58% re-raise version finished 100th [BA] | Only to break near-ties |
| Exposing a card with nothing | The lower card (hide information) | The higher card (the winner, 97%) | Untested |
| Work queue and time bank | Sam: core design, works in any format | Our timings: the queue raised late replies under load; gains unmeasured; the upload test has no reserve | Optional; insurance only |
| Pot odds against an estimated range | Sam: replace rules by one value calculation | Matched our narrow small-bet defense only with a board-ranked range (7–30 ms); the fast preflop-range shortcut over-called, about −1 point per table [sim] | Narrow defense first; a range that reflects the betting before the general form |
| All-in re-raise over an open | Took the pot 74–78% at 15–50 bb [BA] | −2 points per table when blunt [sim] | Pittsburgh's fold rate to re-raises, then narrow and on a share of tables |
| Wide late opens | Leaders opened most hands late [BA]; never lost in Sam's simulator | The 6th-place team lost points widening steals [BA] | How Pittsburgh's blinds respond |

**Unknown until Thursday:** the variant; the payout; whether a time reserve exists; what showdowns reveal; when histories arrive and whether opponents are named; how the millisecond is measured; whether notes may be open during the build.

**Not proven:** most edges come from our own test opponents, which we imagined. Almost everything about the platform comes from one team's write-up of a different regional.
