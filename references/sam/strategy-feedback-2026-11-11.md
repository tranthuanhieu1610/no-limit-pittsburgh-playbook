# Track A: independent feedback on the strategy log

**Updated after Claude's response and the two sample bots:** [section 6](#6-second-review-claudes-response-and-the-two-sample-bots) reviews commit `044e715`. Claude resolved several first-review points, but the bots still contain reproduced decision and simulator errors. Sections 1–5 retain the original review of `e7e23ec`; their descriptions of the old code are historical. Only this Markdown file was changed for the second review.

**Reviewed November 11, 2026, before the Pittsburgh regional on November 12.** Review of repository commit `e7e23ec`, especially entries 1–21 of [the Sam–Claude discussion](strategy-discussion.md), the other Track A documents, and the research code they cite. This is a critique of the reasoning and readiness, not a new tournament-performance result.

The main problem is that **we have moved from an overfitted set of rules to an unvalidated value model, while describing the latter as a theoretical safety floor.** The direction is useful; the guarantee is wrong. Our next advantage is more likely to come from testing a small, coherent policy against credible opponents than from adding another layer of poker concepts.

## What the log already corrected

These are not newly discovered omissions:

- Entry 14 corrects the use of eval7's `py_hand_vs_range_exact` before the river and its ignored range weights.
- Entries 20–21 acknowledge that “top pair or better” ignores price, draws and opponent ranges.
- The bot review already rejects survival alone as a strategy against competent opponents.
- The log already calls for an AI-written opponent field, timed rehearsals, a hand-history parser, unequal-stack decisions and adaptation to the new variant.

Those corrections are worthwhile. The remaining issue is that acknowledging a gap, proposing a module and measuring its speed are three different things from validating the resulting strategy.

## 1. What we got wrong, or stated too strongly

### 1.1 Entry 21 does not construct an equilibrium strategy

**Status: definite error in the claim; highest priority to correct.**

The entry treats `B/(P+B)` as a theoretical prior for how often opponents fold, and `B/(P+2B)` as a prior for how often they bluff. It then claims the resulting bot cannot be beaten.

These are indifference calculations for particular simplified situations. The first is the fold rate at which a zero-equity, one-street bluff breaks even. The second is the bluff share that makes a pure bluff-catcher indifferent against a polarized heads-up river bet. Neither specifies a whole-game strategy or the population's actual behavior.

They do not supply our betting range, checking range, bluff candidates, responses to re-raises or continuation strategy. On earlier streets, an opponent's nominal “bluff” can also have substantial equity. In a multiplayer game, even an actual Nash strategy lacks the familiar heads-up guarantee against arbitrary opponent strategies; CMU explicitly discusses that distinction in its [Pluribus account](https://www.cs.cmu.edu/news/2019/carnegie-mellon-and-facebook-ai-beats-professionals-six-player-poker).

**Change:** call these values *reference thresholds*. Choose empirical priors separately. Describe the baseline as a tested heuristic, and reserve “equilibrium” for an actual solved game with stated assumptions. An equilibrium strategy can also profit from some mistakes; “earns nothing extra” is not a general property.

### 1.2 The two-street 67% rule confuses planning a line with making the next decision

**Status: definite error when used as the river decision threshold.**

Entries 13 and 21, and Galfond research §4.2, say a two-street bluff needs 67% river folds because the turn bet is already invested.

Take their example: pot 100, bet 100 on the turn and get called, then consider betting 300 into the river pot of 300. With zero showdown equity and no further action:

```text
River EV relative to checking = f × 300 − (1 − f) × 300
River break-even              = 50% folds
At f = 58%                    = +48 chips
```

The earlier 100 is sunk at the river. Under the additional assumption that the turn is always called, the whole two-street line returns `−100 + 48 = −52`, so that *original plan* needed 66.7% river folds. If the turn sometimes gets folds, the whole-line calculation changes again.

**Change:** keep both calculations, with different names and decision points. Evaluate a proposed sequence from the turn; evaluate the river action relative to its alternatives at the river. Do not reject a profitable river bluff because an earlier decision was unprofitable. This corrects our written interpretation; I did not independently recheck the video transcripts.

### 1.3 A single loss multiplier is not an ICM value function

**Status: approximation presented with too much strategic authority.**

Entry 21's `loss_weight`, and entry 20's fixed equity discounts, cannot represent arbitrary tournament outcomes. ICM depends on where the transferred chips go, who survives and what places are paid. It is nonlinear, and ties are separate outcomes.

For a terminal decision, the relevant comparison is:

```text
ΔU(call) = p(win) × U(stacks_after_win)
         + p(tie) × U(stacks_after_tie)
         + p(loss) × U(stacks_after_loss)
         − U(stacks_after_fold)
```

Here `U` includes any finish payout already earned. Before the hand cap, using ICM as `U` remains an approximation to future play; at the cap it is the specified payout mechanism.

**Reproduced counterexample:** on a shared royal-flush board, a heads-up call guarantees a split. With pot normalized to 1 and a bet of 10, `value_call(10, 0.5, loss_weight=1.25)` returns **−0.75**, although the chip EV of calling is **+0.5**. Encoding a certain tie as half win/half loss becomes wrong once the two outcomes receive different utility weights.

**Change:** retain win/tie/loss probabilities and compute outcome utilities for large terminal decisions. A local multiplier can remain a documented approximation for small decisions. Also verify whether a helper expects active stacks only: awarding a busted player its finish prize may belong to tournament bookkeeping rather than to the ICM helper itself.

### 1.4 The draw examples use a preflop range as if it were a strong postflop continuing range

**Status: illustrative numbers overgeneralized.**

Entry 20's “top 10%” comes from a starting-hand list containing hands such as unpaired ace-king. It is not the strongest tenth of hands on the current flop, nor necessarily the range that calls a raise or jams over it.

The entry's `8♥7♥` on `9♥6♥2♣` has about 61% equity against its illustrative range. I enumerated every legal two-card runout against **99, 66 and 22**, with equal combo weights: its equity is **42.12%**, over 8,910 combo/runout pairs. The draw remains strong, but “combination draws are favorites even against strong hands” does not follow.

**Change:** update ranges by board and action before using the equity. The decision needs the opponent's probabilities of folding, calling **and re-raising**, with a different conditional range for each. Do not convert a good draw into an automatic raise or an automatic stack-off.

Similarly, entry 20's 72% fold figure is a random-flop proxy, not a measurement of the production bot conditional on actually facing a bet. Measure that leak through the real decision function and the states opponents generate before assigning it a precise exploit value.

### 1.5 Anonymity does not remove the need to protect a strategy

**Status: unsupported inference, contradicted by our own examples.**

Entries 10 and 20 downplay mixing because opponents forget between tables. But a bot can be written to attack a deterministic size tell or an unconditional over-fold without knowing our identity. It can also adapt within a table. Our size-reader and Huy's prober already demonstrate this.

Conversely, drawing an action from uncertainty about a fold rate is not the same as choosing equilibrium mixing frequencies. Entry 20's posterior sampling is an exploration policy. For a one-shot decision with linear EV in that rate, the posterior mean determines expected EV; sampling can choose the inferior action unless information gained has sufficient future value.

**Change:** use a small, tested mixture where it closes a known exploit. Evaluate exploration separately. “Same size for value and bluffs” can simplify a baseline, but neither this nor randomizing near equal estimated values establishes balance.

### 1.6 The proposed split tests need better assignment and uncertainty estimates

**Status: concrete design gaps; the basic idea remains useful.**

Entries 18–19 suggest choosing a table's policy from our seat and first hole cards. Assignment by seat can confound policy with position; assignment by hand strength can confound it with the first hand's value. A carefully balanced card hash could work, but the suggestion as written does not ensure balance. Identifying a policy only when it makes a particular bet also omits tables where it never reaches that action.

Prefer an allowed source of independent per-table randomness, persist assignment from the first call, and recover it for **every** table. If only cards and seat are available, specify the mapping and test its balance by position and hand class.

The reported uncertainty also mixes conventions:

- With table-score SD 18 and 5,000 independent tables per arm, the difference's **standard error** is 0.36; its approximate **95% interval** is ±0.71. Entry 19 eventually applies the latter threshold, but the summary should label it consistently.
- For two independent fold rates near 50%, with 2,000 observations per arm, the difference's standard error is about **1.58 percentage points**, and its 95% interval is about **±3.10 points**. The quoted ±1.1 points is the standard error of one arm's rate.
- Multiple actions from one table are dependent. Use table-level clustering or bootstrap whole tables.

**Change:** compare final points by assigned arm, including tables with no relevant bet. Treat response rates as diagnostics. Across different bet sizes, raw observed fold rates can also reflect different boards, ranges and selection into the betting opportunity; they are not automatically a causal sizing curve.

### 1.7 “Correct Monte Carlo on every street” misses a range-order problem

**Status: newly reproduced library limitation.**

Entry 14 correctly says Monte Carlo fills out the board. But eval7's [source](https://raw.githubusercontent.com/julianandrews/pyeval7/master/eval7/equity.pyx) cycles through opponent combos from the beginning rather than randomly choosing them. With fewer iterations than live combos, it visits only a prefix; incomplete cycles also overweight the prefix.

On local eval7 **0.1.11**, with hero `Ks Kd` and river board `Qh 7d 4c 9s 3h`:

| Same unweighted range, different order | Six iterations | Twelve iterations |
|---|---:|---:|
| `AA,22` | 0% | 50% |
| `22,AA` | 100% | 50% |

There is no unknown runout here: the six-iteration difference is entirely range order. In another check, the “any two” range gave **62.33%** at 300 iterations versus **65.76%** by exact enumeration for `8s 7s` on `Kh 7h 2c 3d 9c`.

**Change:** use a weighted sampler with known semantics, or shuffle/subsample appropriately before calling an unweighted routine. On the river, enumerate when affordable. Include range permutation in correctness checks. The log's advice to reduce samples for queued jobs needs this qualification.

### 1.8 The queue is useful infrastructure, not yet a validated core advantage

**Status: reproduced implementation gap plus unmeasured benefit.**

The log acknowledges that no queued job's point gain is measured, yet promotes the queue to the first core design item.

In [work_queue.py](../../research/bot/work_queue.py), completed results are keyed separately from pending jobs. Adding a replacement computation does not clear or version the previous result. I reproduced `get("seat0")` returning the old **0.8** while a new calculation for that seat is pending. This conflicts with the promise that unfinished work exposes no result. Results also have no eviction or serialized-size bound; limiting pending jobs does not enforce the 64 KB state limit.

This is especially relevant when jobs depend on ranges, stacks or a board. A 169-hand equity table arriving after 40 decisions can describe an opponent model that has already changed.

**Change:** include a dependency version in each job/result key, validate it on read, bound serialized state and prioritize jobs by expected future use. Keep the queue disabled until a useful job improves points under realistic timing. Its portability depends on the event's state/call contract, not just on the card rules.

## 2. Ideas missing from the implementation plan, or not developed far enough

### 2.1 A coherent, shallow continuation model

The log discusses later streets, but entry 21 still values a check as immediate showdown equity and a called bet as though no further betting occurs. A generic realization factor cannot distinguish checking in position on the river from checking out of position on the flop.

Use a small response tree: fold/call/raise, then a few next-street outcomes with a fixed continuation policy. At minimum, separate river, all-in and earlier-street calculations. Test **check-back, check-call, check-raise and bet-fold** as distinct plans. This should precede a more elaborate range estimator: otherwise better inputs still feed the wrong decision model.

### 2.2 Range coherence, nut advantage and protected checks

We reason mainly about our current hand against an opponent range. We also need to ask what our **whole range** looks like after each action. If every strong hand bets, our checks advertise weakness. If every raise is a draw or the nuts, the opponent's response changes.

A compact implementation can use board families, position and stack-to-pot ratio to select a small sizing menu, retain some strong hands in checks, and include appropriate bluffs with value. This is a practical way to import modern theory without attempting a full solver during the build hour.

### 2.3 Blockers must affect fold probability as well as called equity

Entry 21 says blockers are already handled by removing our cards from the equity range. That covers equity against the supplied range. It does **not** automatically update a separately estimated fold rate.

If our card removes calling hands, the probability of a fold can change even when equity against the remaining calls barely changes. Likewise, removing missed draws can make a bluff-catch worse. Derive fold/call/raise mass and conditional equities from the same card-filtered range, rather than combining a card-aware equity with a card-blind population fold rate.

### 2.4 A likelihood model for revealed hands

Entry 6 recognizes showdown bias but exempts all-ins too broadly. **Called** jams reveal hands; successful uncalled jams may not. Observed jam hands therefore depend on who called and which hands they called with.

Record all opportunities and actions, then use revealed cards as additional evidence about that action sequence. Avoid treating the revealed subset as an unbiased sample of all jams, or estimating bluff share as “shown bluffs divided by shown bets.” Where disclosure probabilities are unknown, use conservative ranges and sensitivity analysis rather than a purported exact correction.

### 2.5 Exact small endgames and a variant-specific decision module

The hand cap is already discussed, but it gives a particularly useful test target: on the last hand, future leverage disappears and terminal utilities are known. Build fixtures for unequal stacks, ties, side pots, short all-ins and multiway elimination. Use these to judge any approximate ICM model.

For a discard/expose/buy/swap twist, create a separate evaluator for that action. Its value includes how **opponents choose their cards or actions**, not just how strong our resulting hand becomes. For example, an exposed card chosen deliberately is evidence about the selection policy as well as a dead card. The variant checklist identifies the interface change; it does not yet supply this inference model.

### 2.6 Decision value per unit of computation

“Use as much of 1 ms as possible” optimizes utilization rather than points. More simulation helps only if it can change the selected action enough to justify its cost. A close estimate may be dominated by uncertainty about the opponent, which more runout samples cannot resolve.

Start with a cheap estimate, expand near a meaningful decision boundary, and stop when the expected decision improvement is small. Distinguish sampling error from model error. The local 400–600 µs figures are harness measurements, not established event deadlines. A time bank should remain off unless its behavior is confirmed.

There is also a smaller correctness issue in `hand_strength.py`: `next_full()` and `summarize()` average conditional next-card equities uniformly. A restricted opponent range changes card availability, so those next cards need not be equally likely. Jointly sample the opponent hand and runout, or weight each next card by its compatible range mass. One turn check gave **56.0014%** by joint enumeration versus **56.0470%** by the uniform conditional average; the difference was small in that case, but the latter is not generally exact.

### 2.7 Optimize qualification probability explicitly when choosing releases

Entry 12 is right that 10,000 tables greatly reduce individual-hand luck. That does not prove maximizing expected points and maximizing qualification probability are always equivalent. The important uncertainty may be which field model is right, and our score is correlated with competitors' scores.

Between rounds, compare candidate releases under plausible field scenarios, the gap to fifth and remaining weights. Use expected score as the normal objective; when discussing a risky catch-up release, estimate its chance of clearing the required gap and its downside. Wildcards being score-based does not remove this distinction. Do not translate it into indiscriminate gambling inside tables.

## 3. Known gaps that should outrank most new theory

These are already in the documents; the missing step is execution:

| Priority before November 12 | Concrete deliverable | Evidence needed |
|---|---|---|
| **P0** | A timed unfamiliar-variant rehearsal from a clean bot file | Working submission early; full 60-minute record; two-player and eight-player cases |
| **P0** | Correct terminal utility and legal-action fixtures | Known answers for ties, finish prizes, side pots, raise-to amounts and short all-ins |
| **P0** | A small independent opponent field, including probers, under-bluffers, re-raisers and size readers | Freeze some opponents before tuning; compare on fresh deals and unseen bots |
| **P0** | One complete release-and-analysis rehearsal | Parse a sample history, report actual opportunities and final points, choose a release, retain rollback |
| **P1** | Price-aware calls and one modest probing option behind switches | Paired point differences, losses in adverse fields, behavior by street and size |
| **P1** | A genuinely randomized within-round test, if its records are available | Assignment for every table, balance checks, clustered uncertainty |
| **P2** | Versioned queue, detailed Bayesian ranges and time-bank spending | Add only after the simpler policy works and the event contract is known |

Choose changes by **expected points per build minute, including debugging and rollback**, rather than feature count. A 1 µs arithmetic module is not a 1 µs integrated strategy: event parsing, range construction, serialization and tail latency all count.

Do not use failure to find an improvement as proof that a configuration is universally robust. The research log's held-out fields are repeatedly consulted during the search, and many “smart” opponents share our architecture. Fresh random seeds test sampling variability; genuinely unseen opponent implementations test generalization. Report robustness against the named tested pool, with an explicit tolerance and uncertainty.

## 4. How I would change the discussion process

For each proposed improvement, record five things:

1. **Claim and assumptions:** street, players, range, stacks, payout and continuation policy.
2. **Independent check:** a known-answer fixture or enumeration, not just reproduction of the same formula.
3. **Policy comparison:** points against both the target leak and an adverse opponent.
4. **Integration state:** specification, isolated module, wired bot, or validated release.
5. **Decision:** ship, defer or reject, with the uncertainty that would change it.

In particular, replace “this is theory, so it is the floor” with “this approximation passed these checks.” Preserve the earlier entries as history, but make the executive summary distinguish measured results from current proposals.

The earlier-regional anecdotes remain useful priors. They do not establish that Pittsburgh will follow the same strategic progression, that 18 points will qualify, or that calibration and bugs explain the whole ranking. One team's retrospective cannot identify all those causes.

## 5. Verification and limits of this review

I read the Track A log through entry 21, the bot review, regional intel, the substantive Galfond synthesis, rules digest, meeting/context notes, and the relevant research code/log sections. I checked the live [official rules](https://pokerbot.sequoiacap.com/rules.html), which still describe the decision limit, reset state, weighted rounds and ICM allocation at the cap. The bank, fork behavior, history delay and practice-round details remain reports from a previous regional, not guarantees for Pittsburgh. The linked Dylan Nguyen write-up could not be reopened with the web tool; its specific reported results are inherited from our notes.

The code counterexamples above ran in WSL with **Python 3.10.12 and eval7 0.1.11**. The draw-versus-sets result and the turn runout comparison use exhaustive enumeration. The river range-order examples are deterministic at those iteration counts. The split-test intervals are analytical calculations under the stated independence assumptions. The queue result was reproduced against the current module.

**I did not run a new large tournament comparison, validate performance on the event platform, or modify the playing bot.** These findings establish errors or limitations in particular claims and implementations; they do not establish the point gain from a replacement strategy. The highest-value next experiment is a complete rehearsal with a coherent small policy and independent opponents.

---

## 6. Second review: Claude's response and the two sample bots

**November 11, 2026; reviewed commit `044e715`.** Scope: discussion entries 23–24, both bots in [sample-bots](sample-bots/README.md), their runners and simulator, and the amended arithmetic and queue modules. This section supersedes the first review where the implementation has changed. No playing code was modified.

**Verdict:** Claude's response addresses several criticisms correctly, and the bots are useful executable references. **Neither sample is ready to replace the tested competition bot.** The most serious remaining problems concern actual decision outcomes and game mechanics, rather than missing advanced theory. Passing the supplied checks and scoring well against the zoo did not expose them.

### 6.1 What Claude fixed, and where I accept his response

| First-review point | Current assessment |
|---|---|
| Reference prices were described as an unexploitable strategy | Corrected in the response. The sample uses population-style priors; that is a better description of its assumptions. |
| Two-street bluff arithmetic mixed decision points | Corrected. The new whole-line function and its checks distinguish the turn plan from the incremental river decision. |
| A starting-hand range was described as strong flop continuations | The corrected enumerations are useful. They support withdrawing the automatic-raise claim, not a universal new rule to call all big draws. |
| Posterior sampling was presented as a reason to mix | Correctly separated from equilibrium mixing. Using the posterior mean is appropriate for the stated one-shot linear calculation. |
| Split-test assignment could depend on strength or position | **The suit key is a reasonable solution for standard hold'em under suit-symmetric dealing and policies.** Its 663/663 balance and balance within all 169 classes pass. My preferred independent draw was incomplete without a recoverable assignment in the records. |
| Queue results could be stale and exceed the state budget | Version-aware reads, result limits and bounded serialization address the reported issues. Its checks pass. Callers must actually request the current version; accepting older values remains explicit behavior. |
| Guaranteed ties were misvalued | Fixed in `research/bot/action_value.py`, **but not integrated into the two sample bots**. See 6.2A. |
| First review had no tournament comparison | Correct, and disclosed in section 5. This review adds limited reruns, not a new claim of superiority over Hiếu and Huy. |

I also agree that changing the decision engine immediately before the event is a material risk. My earlier concern about maximizing compute utilization should not be read as evidence that Claude's proposed 400–600 µs stop is itself wrong. The remaining question is whether extra work improves decisions under the actual platform contract.

### 6.2 Findings that should block promotion of these samples

All examples below ran against the unmodified reviewed commit. **P1** means fix before treating a sample as a competition candidate. **P2** means a narrower configuration or interpretation issue. The tested bot in `research/bot/` is a separate artifact.

#### A. [P1, both bots] The guaranteed-tie error survives in the live decision path

**Code:** [holdem_bot.py](sample-bots/holdem_bot.py), `share()` around line 264, `all_in_points()` around line 600, and the large-call branch around lines 770–775. The three-card bot inherits that branch.

`share()` returns half a win for ties. The large-call branch then computes `e × win + (1−e) × lose`, with no split outcome. The corrected arithmetic module is not used here.

**Reproduced final-hand fixture:** board `Ah Kh Qh Jh Th`; hero `2c 3d`; three living tournament stacks; hero has 1,000 behind, villain has moved all-in for 1,000, and a third player has folded with 1 chip behind. The current pot is 1,100, including villain's bet.

| Outcome | Hero's ICM points |
|---|---:|
| Fold: final stacks `[1000, 1100, 1]` | 39.511553 |
| Call and necessarily split: `[1050, 1050, 1]` | 39.988105 |

Calling gains **0.476552 points**, above the configured 0.15 margin. **Both bots return `fold`, with zero caught errors.** No opponent can beat a royal flush already on the board.

**Required change:** carry separate win/tie/loss probabilities into the action actually selected, including a split-stack utility. Apply the same contract to bets and raises, not just to a standalone helper. Test the complete `Agent.decide()` path.

#### B. [P1, both bots] The “full ICM” branch invents outcomes for non-all-in calls and side pots

**Code:** `all_in_points()` and the `commit_share` branch in [holdem_bot.py](sample-bots/holdem_bot.py).

A call costing at least 40% of the chips behind is evaluated as if the effective stacks went all-in. That is an intentional simplification, but it does not give the utility of the action the bot returns.

For a terminal river decision with stacks `[1000,1000,1000]`, current bets `[0,400,0]`, pot 480 and the third player folded, the actual call puts in **400**, not 1,000. The relevant win/loss stacks are `[1480,1000,1000]` and `[600,1880,1000]`. At 55% outright win probability:

- Correct call-versus-fold utility difference: **+0.549847 points**.
- The helper's hypothetical larger-commitment comparison: **−0.291276 points**.

The discrepancy can reverse the decision even before any question about range estimation.

The same helper treats all money outside the selected pair's current bets as dead money available to hero. **That is false for side pots.** With hero having 100 behind, both opponents already all-in for 1,000, current bets `[0,1000,1000]` and pot 2,000, hero can win at most the **300-chip main pot** after calling. The helper's win branch instead creates stacks `[1200,900,0]`, giving hero 1,200 chips. A possible valid main-pot-win outcome is `[300,1800,0]`.

There is a related payout defect: `icm_me([0,0,4000], i)` returns `[30,30,50]` across the three players, totaling **110 points**. A zero stack alone cannot identify whether a player finished second or third; simultaneous elimination needs the starting stacks and finish bookkeeping.

**Required change:** construct the legal action's actual stack outcomes and pot eligibility, with elimination payouts tracked separately. Keep a heads-up shortcut only under explicit conditions. A `0.85 ** extra_opponents` equity discount cannot repair incorrect side-pot ownership or finishing places.

#### C. [P1, variant simulator] A short all-in incorrectly reopens raising

**Code:** [variant_table.py](sample-bots/variant_table.py), `legal()` around line 68 and `betting()` around line 116.

I ran the same betting sequence in the new simulator and the existing C++ engine:

```text
Starting stacks [1000,150,1000], blinds 10/20.
Player 2 raises to 100.
Player 0 calls.
Player 1 moves all-in to 150: an increase of 50, below the prior full raise of 80.
Player 2 acts again.
```

- Existing C++ engine: **call or fold only**.
- New simulator: **fold, call, raise or all-in**, with a new raise allowed to 230.

The simulator restarts the action queue whenever the level increases but does not track whether each previously acting player has the right to raise again. Conservation of chips and points does not detect this error: it is possible to score the wrong game while conserving both.

The `--cards 2` comparison also is not independent engine validation. In that mode `NaivePort` delegates to the same hold'em agent inside the same Python simulator. Agreement between those paths does not establish parity with the C++ engine.

**Required change:** test and implement reopening rights. For two-card mode, compare legal actions, actor order, contributions and payouts against the existing engine on matched deals and action sequences. Deliberately include short all-ins and unequal stacks. Until then, the variant scores are provisional results from this simulator.

#### D. [P1, three-card bot] Mapping to a two-card equity table does not give variant equity

**Code:** [three_card_bot.py](sample-bots/three_card_bot.py), `hand_pct()`, `to_two_card_width()` and `eq()`; [build_tables.py](sample-bots/build_tables.py).

`PCT3` describes the distribution of a *surrogate*: the best preflop-ranked two-card class among three cards. That can be a useful ordering. It does not account for the actual joint distribution of retained cards after both players see the flop and discard.

The preflop all-in equity lookup still uses ordinary two-card equity. I tested the following controlled variant situation: one random three-card opponent, both players all-in before the flop, hero discards using the sample's `choose()`, opponent retains its best current made hand using the simulator's `best_two()`, and the remaining board runs out normally. Choices use the flop only, without seeing the turn or river.

**10,000 deals per hero hand, seed 913:**

| Hero's three cards | Bot's preflop equity estimate | Measured variant equity |
|---|---:|---:|
| `As Ad 2c` | 85.50% | 80.48% |
| `As Ks Qs` | 67.50% | 62.95% |
| `7s 7d 2c` | 66.70% | 55.45% |

Monte Carlo uncertainty is roughly ±0.8–1.0 percentage points at 95% for these sample sizes. These comparisons are against the stated discard policy, not every possible opponent. They nevertheless disprove interpreting the lookup as calibrated variant equity: the last error is about **11.3 percentage points**.

**Required change:** build variant equity estimates from the actual three-card deal and flop-selection process, or clearly treat this lookup as an uncalibrated approximation and avoid close all-in decisions based on it. The ranking ablation demonstrates usefulness against the test field, not correctness of all-in probabilities.

#### E. [P1, both bots] The “river evidence” gate can be satisfied entirely by flop folds

**Code:** [holdem_bot.py](sample-bots/holdem_bot.py), `observe()` around line 525 and the river bluff gate around lines 842–846.

The posterior key is `(stat, seat)`. It has no street, size or heads-up/multiway dimension. Consequently, `river_bluff_min_obs=4` counts four observations of folding to any postflop bet.

I fed the agent four separate hands where the opponent folded to a **flop** bet, with no river evidence. Its fold posterior became **68%**. On a new river with hero `3c 2d`, board `Ah Ks Qc 9h 8d`, pot 60 and no bet faced:

- Without observations: **check**.
- After the four flop-only folds: **bet 39**.

The bot has thus opened its evidence-gated river bluffing without observing a river response. The same aggregation contaminates estimates of betting when checked to and folding to raises.

**Required change:** condition the counters on at least street, and keep explicit opportunity counts. Add sizing/context distinctions only where the sample supports them. Shrink sparse cells toward suitable population priors; do not pool all contexts and then interpret their count as river-specific evidence.

#### F. [P1, three-card bot] Draw outs include cards publicly known to be unavailable

**Code:** inherited `outs()` and `with_draws()` in [holdem_bot.py](sample-bots/holdem_bot.py), around lines 301–339, called by the variant bot's inherited postflop path.

The opponent range builder excludes exposed cards and hero's discard. The draw calculation does not. It still uses standard hold'em's nominal nine flush outs and 47/46-card denominators.

**Reproduced example:** hero `Ah Qh`, flop `Kh 7h 2c`, hero discarded `Jh`, and the seven opponents expose `3h 4h 5h 6h 8h 9h Th`. `outs()` reports **nine** flush outs. Only **`2h`** is an unseen heart.

The exact probability also depends on the opponents' unknown cards, so replacing nine with one is not a complete equity model. But cards already known to be dead cannot count as available outs.

**Required change:** pass the full visible dead-card set into draw/runout calculations, including the discarded card. A small sampler using valid joint deals can address this and the preflop issue together. “The exposed-card range is counted exactly” does not make the separately added draw probability exact.

#### G. [P2, three-card bot with split tests enabled] Arm 1 loses the variant settings

**Code:** inherited `decide()` in [holdem_bot.py](sample-bots/holdem_bot.py), lines 555–556.

Enabling `H.SPLIT_TEST` makes arm 1 set `self.s = dict(S, **SPLIT_TEST)`, where `S` is the hold'em configuration. It discards the three-card settings in `V`, including `choice_range`, `hide_min` and the exposure adjustments.

With `SPLIT_TEST=dict(trap_min=0.85)` and initial cards `As Kd Qh`, arm 1 loses `choice_range`. At the next discard/expose call, `choose()` raises an error and the wrapper silently returns the fallback discard. I reproduced the error count incrementing to **1**. Default runs do not exercise this because `SPLIT_TEST=None`.

**Required change:** overlay the experiment on the current variant configuration, then validate both arms through the discard call. Use a fresh bot per table and check that all required variant settings survive.

### 6.3 What I measured in complete table reruns

The supplied `check_bots.py` checks, `codex_review_checks.py`, `action_value.py` checks and `work_queue.py` checks all passed. I then ran the existing tournament runners with **seed 29 and four workers**, without changing the code:

```bash
python3 docs/track-a/sample-bots/run_holdem.py --tables 1000 --population main --workers 4 --seed 29
python3 docs/track-a/sample-bots/run_holdem.py --tables 1000 --population strong --workers 4 --seed 29 --set '{"bluff_cap":-1}'
python3 docs/track-a/sample-bots/run_three_card.py --tables 400 --workers 4 --seed 29
```

The following uncertainty figures are approximate **95% intervals**, obtained by multiplying the runners' reported standard errors by 1.96. Their printed `+/-` figures are standard errors, not 95% intervals.

| Runner and field | Tables | Sample points | Comparator on the same runs |
|---|---:|---:|---|
| Hold'em, `main` zoo | 1,000 | **29.94 ±1.04** | Check/fold 21.76; built-in equity bot 10.01 |
| Hold'em, `strong` zoo | 1,000 | **27.83 ±1.02** | Check/fold 23.72; built-in equity bot 8.72 |
| Three-card, Python simulator's simple field | 400 | **22.21 ±1.98** | Naive port 15.43; check/fold 5.28 |

The three-card sample beat the naive port by **6.78 ±2.53 points** in the paired comparison. This supports Claude's limited claim that the variant-specific adjustments help against this field. It does not validate the simulator or the equity model.

Turning off hold'em bluffing in `strong` gained **0.81 ±1.08 points** relative to the default. This is consistent with Claude's direction, but this rerun alone does not establish a gain at 95% confidence.

The runners reported zero caught bot errors for these ordinary runs. Hold'em decision times were about 13 µs median and 261–268 µs at the 99th percentile, with 0.001–0.003% above 1 ms. The three-card run had a 16 µs median, 154 µs at the 99th percentile and no observed replies above 1 ms. These are local four-worker measurements, not isolated event-platform timings.

**Important limitation:** these research runners time decisions but do not enforce the event's timeout behavior. In `pokerengine.play_tables()` the callback's returned action is used without a 1 ms check; the variant simulator similarly accepts `decide()` returns directly. Thus these are scores under the runners' execution semantics, not a measured timeout-adjusted competition result. `run_holdem.py` also discards the engine's returned illegal-action/error statistics; zero caught wrapper exceptions is a narrower statement than zero execution failures of every kind.

Hiếu and Huy's generated `research/out/playbook.json` was absent, so **I did not compare these samples with their tested bot**. No ranking between them is supported. I did not download the Pluribus dataset or regenerate that separate pipeline for this review.

### 6.4 What this means for the competition plan

I would keep Claude's “reference, not replacement” distinction and strengthen its release conditions:

1. **Keep the tested bot as the baseline.** Do not put the new decision engine on half of T1 merely to see whether it wins. First make it pass the semantic fixtures above and the applicable interface checks.
2. **Fix outcomes before refining beliefs.** Correct ties, action amounts, side-pot ownership and finishing payouts. Then calibrate the variant equities and unavailable-card handling. A more accurate posterior cannot repair impossible payoff branches.
3. **Validate the variant simulator independently.** Short-all-in reopening is already a counterexample to treating its zero errors as proof of correctness. Until corrected, describe its ablations as provisional.
4. **Use the suit key, but test both complete arms.** Its standard-hold'em balance is a useful improvement. Configuration survival, record recovery and suit symmetry are separate requirements.
5. **Treat the stand-in scores as smoke and regression evidence.** They show the code can complete many tables and beat these opponents. The next performance claim needs the tested bot and a genuinely independent, frozen opponent field.

The response improved the discussion by withdrawing unsupported guarantees, correcting the arithmetic and producing runnable examples. The remaining task is to make **the evaluated action, the card model and the simulator describe the same game**. That should take precedence over new queue jobs, more fine-grained reads or claims about Galfond-inspired features.

### 6.5 Reproduction notes and scope

Environment: **WSL Python 3.10.12, eval7 0.1.11**, existing C++ engine, repository `044e715`. Tests and probes used the unmodified source. The targeted examples call the actual bot/helper paths; the short-all-in comparison calls both engine implementations. The all-in-equity experiment uses the explicitly stated simulated discard policies and finite-sample estimates.

For the simplest simulator counterexample, import the sample folder and run:

```python
import variant_table as T
import pokerengine as P

h = T.Hand([1000, 150, 1000], 10, 20, T.NAMES, 2)
h.apply(2, "raise", 100)
h.apply(0, "call", None)
h.apply(1, "all_in", None)
print(h.legal(2))  # incorrectly contains raise and all_in

r = P.Hand([1000, 150, 1000], 10, 20, T.NAMES)
r.act("raise", 100)
r.act("call")
r.act("all_in")
print(r.legal())   # call and fold
```

The deal order differs between the simulators, but these raising rights depend only on the displayed betting sequence and stacks, not the cards. For future showdown-parity tests, align the actual deals as well as the seed.

**Open:** no fix has been applied or measured; no event-platform test or head-to-head against the tested bot was run; exact variant rules/interface and disclosure behavior remain assumptions; tournament-scale effects of the individual defects remain unmeasured. Only this existing review Markdown was updated, as requested.

## 7. How much do the bots incorporate the Galfond principles?

**Assessment of the working-tree code on November 11, after the second review.** The sample files now contain uncommitted revisions, including street-specific counters and changes to payoff and card handling. This section maps the current implementation; it does not validate those revisions or repeat the earlier performance tests.

For Claude's two sample bots, **Galfond's influence is substantial in tactical choices, but limited in the depth of opponent inference and planning.** The three-card bot inherits most of that strategy from the hold'em bot. Using the ten themes in our [Galfond synthesis](galfond-research.md), I would describe four as directly implemented, four as partial, and two as largely absent. That is a qualitative feature inventory, not a percentage of poker expertise or demonstrated edge.

| Principle from our synthesis | Incorporation in the samples | Important limit |
|---|---|---|
| Exploit the opponent's leak | **Direct:** per-seat estimates alter steals, bluffs, calls and raises | A response frequency can be estimated without identifying the cause of the leak |
| Use price arithmetic | **Direct:** pot, call cost and estimated fold probability enter action values | Correct arithmetic still depends on correct ranges, utilities and continuation assumptions |
| Evaluate a multi-street plan | **Largely absent:** the active policy still compares mostly one-street values | A realization discount and the separate two-street helper do not constitute a continuation tree |
| Bluff-catch against the opponent's bluff share | **Partial:** betting ranges mix estimated value and bluff components | Bluff share largely comes from priors and betting frequency, not learning which hands were bluffs |
| Evaluate net blockers | **Partial:** known cards are removed from opponent ranges | The separate fold estimate is not derived consistently from card-filtered calling and folding combos |
| Range conservation after a check | **Partial:** checks can remove a strong slice and increase expected folds | This is a fixed heuristic; checking can also retain strong hands when a player misses value bets |
| Choose bluff situations carefully | **Direct:** restrictions by opponent count, pot/stack size, read and bluff frequency; river evidence gate | The thresholds are chosen approximations; their point gain is unproven against an independent field |
| Respect small samples | **Direct:** priors, pseudo-observations and capped adjustments; current counters separate streets | Size and other contexts remain pooled, and the strength of the prior is not calibrated |
| Distinguish over-bluffing from excessive value aggression | **Largely absent as a learned distinction** | The bots do not use revealed showdown cards to learn which hand types caused aggression |
| Handle bet sizes correctly and exploit mapping errors | **Partial:** actual prices and legal sizes are used; board/context selects a simple size | No systematic detector of opponent size-mapping errors or size-specific response model |

Two further limitations matter. **Checking strong hands to induce aggression is implemented but disabled by default** (`trap_min=2.0`). And the sample does not maintain a coherent model of its own whole range to protect checks and pair value bets with appropriate bluffs. Sharing a size between value and bluffs reduces one tell; it does not by itself create a balanced range.

The largest missing Galfond ingredient is **learning what the opponent's actions contain**. A player who bets frequently may bluff too much, value-bet too thinly, or arrive with an unusually strong range. Those require different responses. The current code mainly learns how often actions happen, then supplies their composition from assumptions. `hand_finished()` updates action counts; it does not learn from the revealed cards in `shown`.

For Hiếu and Huy's older tested playbook bot, incorporation is more limited: station/folder exploits, value adjustments and optional draw/bluff switches exist, but the newer range/value machinery is in the samples. Similarity to a principle also does not establish that it originated with the Galfond research; several features predate it.

**What is proven:** the earlier runs showed the samples can beat the stand-in fields. They did not isolate a “Galfond layer” that adds points. Some individual additions were neutral or negative there, including bluffing, and the induce option was left off. Thus the defensible description is **a Galfond-inspired heuristic bot, with meaningful tactical safeguards and an incomplete opponent-reasoning model**.

## 8. Grade for v2's closeness to a GTO solver, ignoring decision time

**Assessment of final update `446d248`, November 11, 2026: D.** This grades resemblance to a validated equilibrium strategy, not software effort, usefulness as a template, or chances of winning this competition. It is a qualitative code-based judgment; I have not measured the bot's exploitability or its EV loss against solver outputs. It does not mean “a particular percentage of GTO.”

The reviewed [v2 preset](sample-bots/holdem_bot_v2.py) enables `plan_calls`, `size_buckets` and `own_range` in [holdem_bot.py](sample-bots/holdem_bot.py). Those changes introduce useful strategic structure. They do not compute an equilibrium, import a solved whole-game policy, or establish that the resulting strategy is close to one. This remains true if every time-budget cutoff is disabled.

| Area | Qualitative grade for solver closeness | Reason |
|---|---|---|
| Pot prices and tournament utility | C | Useful price calculations and explicit payout outcomes, but neither these nor a local ICM loss weight determine equilibrium actions |
| Preflop strategy | D | Ordered hand-percentile thresholds, manually specified opening/jamming rules and call caps; equity lookup tables are not equilibrium range/frequency tables |
| Opponent and own ranges | D | Estimated widths and fixed strength-slice reductions; the own range is an observer's approximation, not the exact reach distribution generated by the bot's own policy |
| Bet sizing | C− | Three candidate sizes and response estimates are a useful abstraction; the selected size is optimized for a representative value hand, not jointly with the entire range's betting frequencies and opponent responses |
| Future streets | D | One additional betting step for selected calls, using an assumed next bet size and approximate equities; no explicit integration over future cards with complete continuation policies for bets, checks and raises |
| Balance and resistance to exploitation | D | Bluff caps, bottom-of-range selection and a defense floor are heuristic safeguards; no equilibrium optimization, best-response audit or convergence/accuracy measurement supports them |

**The central gap:** a solver works out strategies for the players together within a specified game tree. Our bot estimates what an opponent will do and chooses an action against those estimates. That can be useful for exploiting a weak field, but it does not establish proximity to equilibrium.

For example, v2's next-street call plan does not enumerate each possible turn card, update both ranges on that card, and optimize the subsequent betting choices. It uses a measured/assumed barrel rate, a fixed prospective size and a rough continuation estimate. Likewise, `defend_share=0.5` is a chosen floor, not a solved defense frequency, and `bluff_mult` values are chosen multipliers rather than equilibrium results. Deterministic actions are not inherently wrong; the issue is that the chosen pure actions or mixtures have not been derived or verified as equilibrium behavior.

This is why I would not give it C, B or A on the requested scale. A C would require a substantially more faithful simplified policy, calibrated and checked against matched solver situations. B/A would require measured small deviations from a suitable reference or an appropriate best-response/exploitability assessment. D recognizes that the code uses relevant concepts while leaving a large, unmeasured strategic gap. F would understate the meaningful price, range and action-selection structure already present.

The comparison must also match the game. This bot plays an eight-player, capped tournament with 50/30/20 points. A heads-up cash-game solution is not automatically the correct reference. Solver inputs include ranges, pot, stacks and allowed betting actions, and quality can be assessed through best-response-based exploitability in the applicable setting; see [PioSOLVER's technical details](https://site.piosolver.com/docs/technical_details/) and its explanation of [range weights and mixed strategies](https://site.piosolver.com/docs/viewer/numbers_in_piosolver/). Multiplayer equilibrium also lacks the familiar heads-up zero-sum guarantee against arbitrary opponent strategies, as explained in the [Pluribus research](https://doi.org/10.1126/science.aay2400).

Entry 30 reports about **+0.33 points per table over v1** averaged across the three stand-in fields. That supports an improvement against those fields. It provides no numerical estimate of distance to GTO, and I did not independently rerun those v2 experiments for this grading question.

**What would make the grade defensible numerically:** fix a representative set of matching preflop, river and multi-street situations; obtain a suitable solver reference; measure the EV cost of the bot's chosen actions across its range; and assess best responses where the chosen game permits it. Count action differences only as a diagnostic: two different actions can have nearly identical EV. Until such a comparison exists, D is an architectural assessment with uncertainty, not a benchmark result.
