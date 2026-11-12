# Strategy discussion log (Sam and Claude), for Hiếu and Huy

A running record of the strategy conversation, starting 2026-11-10. Newest entries are at the bottom. Sam's questions are quoted as he wrote them.

## Executive summary (updated 2026-11-11, through entry 35)

**For the day itself, use [on-the-day-playbook.md](on-the-day-playbook.md).** It is the short version of this log, in the order things happen.

The most important points from the entries below. Numbers in brackets are entry numbers. "Measured" means in our simulator or on my machine; nothing here has been tested on the event's platform.

**Independent review [22]:** the value calculation in [21] is an unvalidated heuristic, not an equilibrium or an unexploitable default. Its river price thresholds are reference calculations, not population priors. The 67% two-street bluff threshold evaluates a particular whole line; it must not replace the 50% incremental river threshold in that example. See [the full feedback](strategy-feedback-2026-11-11.md) for reproduced range-sampling and queue issues, ICM/tie counterexamples, and preparation priorities. Earlier entries below remain the historical conversation.

**Claude's reading of that review [23]:** every check in it that can be re-run holds, and its main point is accepted. The price formulas are reference prices; starting values for how a field plays have to come from a field. The corrected draw numbers and the fixes to the queue and the value module are in [23].

**Two sample bots [24]:** `docs/track-a/sample-bots/` holds the log's design as working code, one bot for standard hold'em and one for the first regional's three-card variant. They are references, not replacements for the tested bot, and they have not played against it. A second review found seven defects in them; all seven are fixed and each now has a test that goes through the whole decision [25].

**Version 2 of the hold'em sample bot [29, 30]:** three additions, each one switch: a flop or turn call that looks one street ahead, bet sizes read and made in three buckets, and a model of our own range. Against the simulator's stand-in opponents version 2 scored 0.33 points per table more than version 1 on the same tables (one standard error 0.08). It is a template for Hiếu and Huy and a candidate for the table-number version test, not a replacement.

**If Hiếu and Huy have a solver tonight [31]:** [solver-fetch-guide.md](solver-fetch-guide.md) lists exactly what to run and write down. First the all-in tables with ICM (17 stack setups, and the calls against a jammer tighter than equilibrium), then the two charts for two players, then twenty known answers for our tests. Save a percent next to every range: percents survive a twist, hand grids do not.

**How close the sample bot is to a GTO solver [32, 33]:** D, by my estimate and by Codex's separate review. First-in play before the flop is the one part above that. The bot is built as the best reply to a field with leaks, not as equilibrium. Entry 33 labels every difference: a deliberate exploit, the prizes, protection, a build shortcut or a guess. **Three exploits are fixed bets on the field and must be checked between rounds:** tight calls of all-ins, folding to river bets, and few bluffs. Moving the two largest gaps toward equilibrium changed nothing against our stand-ins (wider calls of a raise -0.10 points per table, s.e. 0.12; wider all-in calls 0.00) [32].

**Second round of intel, the night before [34]:** Boston's variant was a flop auction, its last round counted 13 times, and fifth place needed about 20 points per table. A Sequoia partner says Pittsburgh gets a new variant. Five teams have posted their repositories, two with the organisers' starter kit, so the platform's contract is now known: [intel-earlier-regionals.md](intel-earlier-regionals.md). All code must be written during the event. **Our simulator is too kind to passive play:** real bots that never played scored about 10 points per table, ours 22. The real Bay Area field folded too much, so "bluff little" was wrong there. **Three versions to test, in this order [35]:** open wider from late seats; bet the flop heads-up after raising, once the practice round shows enough folds; re-raise all-in from the big blind last and on few tables, because in our simulator a blunt form of it lost two points per table. The key facts of [34] were then checked against the original files [35].

**What Thursday is likely to be**

- **A variant nobody has seen, built from scratch in 60 minutes.** Two regionals, two different twists, and Sequoia has said the third is new too [34]. Both kept the normal deck, board and hand ranking and added one new decision or one new piece of public information. Classify the twist with the seven questions in [14].
- **A previous regional's bar:** about 18 points per table to reach the top 5 and about 20 to win, where a fair share is 12.5. At that event 5th and 6th were 4.5 weighted points apart. This is context, not a Pittsburgh qualification target [22].
- **Boston's bar was higher:** about 20 points per table for fifth, with fifth and sixth 0.59 weighted points apart. Its last round counted 13 times, not 6. Ask for the weights first [34].
- **One team's retrospective emphasizes calibration and bugs.** The 6th-place team had ICM, ranges and per-seat statistics and attributed its missed qualification to a late leak fix and an ICM-related fault [11]. This does not establish what determined the whole field's ranking [22].

**How to spend the six rounds**

- **Test early, lock late.** Rounds 4 to 6 carry 15 of the 21 weight points with weights 1 to 6. Boston's last round counted 13 times; with weights like that, rounds 5 and 6 are about two thirds of the total [34]. A test in round 1 costs about a fifth of the same test in round 3. Test in practice rounds, T1 and T2; make only confirmed changes after that [18].
- **Split tests need independent assignment and a per-table record.** With score SD 18 and 5,000 independent tables per arm, the score difference's standard error is 0.36 and its approximate 95% interval is ±0.71. Two fold rates near 50%, with 2,000 independent observations each, have a difference interval of about ±3.1 percentage points at 95%; repeated actions need table-level clustering [18, 19, 22]. Assign tables by the suits of our first hand: that splits all 169 hand classes exactly in half and can be read back from the hand history [23]. **Sam and Hiếu's method is the first choice when the bot can see a table number:** up to five versions, each table given one by its number, with chosen shares of the tables. Points by version can then be added up as soon as results by table exist, one round sooner than with hand histories. Few versions and big differences: five versions on 10,000 tables can find about 1.2 points per table, not 0.3 [27]. **The kit shows how to assign: by `state.config.seat`.** The hand history records our seat at every table and does not record the table id the bot sees. Results by table come only from the hand history [34].
- **Take or avoid risk between rounds, never inside a table.** Luck at single tables averages out over 10,000 tables. The real bet is which version to submit [12].
- **Never choose the default strategy by how it beats our own bots.** That put the 6th-place team 100th of 125 for a round. Planting a known leak in a copy to test the detector is fine [5].

**How to play**

- **ICM matters most when calling an all-in.** The equity needed runs from 52% to 73% depending on the stacks, against 50% by chips alone. It works whatever the variant is [1].
- **ICM by street: weigh the line, not the call.** Early in a table ICM adds 1 to 5% to the cost of a lost chip on any street; late it adds 15 to 90% on the river, where few hands still get that far. Of "over-fold early, over-bluff early, over-check the river", one form paid in our test: fold early only to seats that bet again on the next street, +0.17 points per table. Over-folding to everyone lost 0.2 to 1.5 [29].
- **Survival is worth more than chips.** Big isolation raises won chips and lost points [2, 4].
- **The "top pair or better" rule is too blunt and should be replaced.** It folds 72% of the time to any bet of any size, where pot odds allow 25% to 50%. It was right against test opponents that only bet strong hands (looser calls cost about 5 points per table there) and it is wrong against a field that bets 90% of the time when checked to [20].
- **Use conditional ranges for bets, calls and re-raises.** Equity against a starting-hand range is not equity against strong hands that continue on this board. Strong draws may raise or call; the response tree, stacks and price decide. Entry 20's two-range examples are illustrations, not validated action frequencies [20, 22]. The straight flush draw in that example has 62% against the hands he bets with, about 51% against the sets and overpairs that continue after a raise, and 42% against sets alone. That withdraws the automatic raise. It is not a rule to always call: price, stacks and how he answers a raise decide [23, 25].
- **Seats that only fold or check are worth about 1 point per table** to a bot that steals from them. Expect them in the early rounds [7, 18].
- **Small bets when checked to are the biggest swing we measured:** +1.3 to +2.4 points per table against tight bots, −0.6 to −1 against weak ones. Measure the field's fold rate by bet size before leaning on it [7].
- **One value calculation is a proposal, not a safety floor.** `research/bot/action_value.py` contains one-street arithmetic. It needs validation of continuation play, response ranges and tournament utility before replacing the bot. A single loss multiplier mishandles some ICM outcomes and ties [21, 22].
- **In our simulator the basics earn the points.** The hold'em sample bot scores 27 to 31 points per table against the simulator's stand-in opponents, where check-and-fold scores 22 to 23. Switching off its bluffs, its ICM chip weight, its cap on all-in calls or its field-based starting values moves that by about half a point or less either way [24]. **Caution [34]:** in the real Bay Area field, bots that never played scored about 10, not 22. Our stand-ins bust each other too fast, so our numbers flatter passive play.
- **For the first regional's variant, two changes carried the gain:** ranking three-card hands as three-card hands (3.8 points per table) and building his range from his exposed card (1.9). Choosing which card to expose measured nothing. That is our own small simulator against opponents we invented [24].
- **Let the situation choose the bet size, never the hand.** The current bot bets the pot for value and half the pot as a bluff, which costs 0.65 points per table against a team that reads it. That matters from round 3 [9]. The version 2 sample bot does this from public information only: the size a typical value hand of ours wants against that seat's folding by size [30].
- **A weak pair and a strong draw are opposite hands.** A nut flush draw beats 43% of a strong range now and wins 65% by the river; middle pair goes from 57% to 48%, with 5 cards that help and 17 that hurt [3, 14].
- **Showdowns are the best read on a seat,** and a wrong tag costs more than no tag. Keep the confidence gate and pull every per-seat number toward the field's average [4, 6, 13]. The sample bots can now learn a seat's river bluff share from the cards it shows. Against our stand-in opponents it changed nothing, because only 2% of their shown river bets were weak hands. The share of weak hands among shown river bets is the number to read from the field between rounds [28].

**How to build**

- **Do not use `eval7.py_hand_vs_range_exact` before the river.** It was wrong on 61% of flops, and both of eval7's range functions ignore range weights. Count hands with `evaluate`, grouped by starting-hand class: exact, 23 µs against a top-20% range [14].
- **eval7's sampling walks a range in list order.** A low-sample call only meets the hands at the top of the list. Use a number of samples that is a whole multiple of the range size, or our own sampler [22, 23].
- **No threads, processes or async.** A background thread missed the limit on every reply; an async background task missed about 10% on a busy machine [12, 15].
- **The work queue remains optional.** The local prototype can use spare time on folds and checks, but no job's point gain is established. Version result dependencies and bound saved state before integrating it; its state/call contract must be confirmed [15, 16, 22].
- **Local timing suggests leaving substantial headroom.** At a 900 µs stop, about 18% of replies were late in our harness. The 400–600 µs proposal is a local measurement, not a verified event-platform deadline [17, 22].
- **The time reserve, if there is one, is insurance.** Spend it only late in a table, on decisions that are both large and close [17].
- **Wrap the whole decision** so any error returns the simple rule's action, and upload a minimal working bot in the first 15 minutes [18].
- **Test every SDK helper against a known answer,** the ICM function first [11].

**Lines not to cross** [18]

- The bot treats every seat the same: no recognizing our own copies, no signals to other bots.
- No work outside our own calls, nothing that loads the machine, no looking around the sandbox.
- Nothing from the event goes public before it ends (rule 6.4).

**First minutes on Thursday**

1. The variant: the seven questions [14].
2. The round weights, the payout and the blind schedule. Read the payout from `state.config.payouts` at every table [1, 34].
3. Ask a Gamemaster: is there a time reserve and how is it charged; what survives between calls; when do hand histories arrive and what do they contain; what happens when an upload is rejected [18].
4. Upload a minimal bot that passes the test.

**What is not proven**

- Most edges above are estimates or come from our own test opponents. The ideas in [10] and [14] to [19] are not tested in the tournament simulator.
- What is known about the platform now comes from the organisers' starter kit as two Bay Area teams posted it, and from four teams' notes [34]. It was the kit of a different regional; Pittsburgh's own kit is the authority.

Background for the numbers used here:
- `bot-review-2026-11-10.md`: review of the playbook bot and Huy's counter-bots, with new measurements.
- `intel-earlier-regionals.md`: what public posts reveal about the Bay Area and Boston regionals. Its last section lists every link used, with what each one supplied.

The outside sources behind these entries:
- [Official Rules](https://pokerbot.sequoiacap.com/rules.html) and the [tournament home page](https://pokerbot.sequoiacap.com/).
- [The 6th-place team's write-up](https://dylannguyen.xyz/no-limit) (PDF, 8 pages), announced in [this post](https://x.com/dylann4500/status/2119825592027849158). Whenever an entry says "the 6th-place team" or "the first regional", this is the source.
- [Sequoia's recap of the Bay Area regional](https://x.com/sequoia/status/2119839104733200785): the variant and the three lessons quoted in entry 11.
- [The photo of the big screen](https://x.com/8igeater/status/2120202479208214751), probably from Boston.

Terms: **ICM** is the formula that converts chip stacks into expected points for a given payout. All numbers below use the 50/30/20 payout, 8 players and 2,000 starting chips, where a fair share is 12.5 points.

## Core design: reusable candidates and their conditions

These ideas can survive changes to the cards, but depend on the event's scoring and state/call contract. Prioritize a working baseline and rehearsal before optional infrastructure; entry 22 reviews what is and is not validated. Each item links to its original discussion.

1. **An optional work queue inside our own calls (entries 15, 16 and 22).** Compute the action first, then run bounded work only on folds or checks. The local prototype suggests about 50 ms per table at a 400 µs stop, conditional on enough passive decisions and persistent state. Version dependencies and bound serialized results before use. No job's point gain is validated. Code: `research/bot/work_queue.py`.
2. **ICM with the payout as an input (entry 1).** It depends on stacks and the payout only.
3. **Opponent counters updated one event at a time (entries 4 and 6).** They feed the queue's jobs.
4. **Counting hands with `evaluate`, grouped by class (entry 14).** Works wherever `evaluate` scores hands correctly. Do not use `py_hand_vs_range_exact` before the river.
5. **The clock check (entry 12).** Every optional step looks at the time first and falls back to the simple rule.
6. **The time-bank ledger (entry 17).** The bot keeps its own count of the per-table reserve it has used. Early in a table the reserve is insurance and is never spent on purpose. In the last quarter it is released to the few decisions that are both large and close. Code: `research/bot/time_bank.py`. Unconfirmed for Pittsburgh: that a reserve exists.
7. **Test early, exploit late (entries 18 and 22).** Under the assumed history delay, a T1 test has a better cost-to-future-benefit ratio than a T3 test. Within-round comparisons need independent assignment, recoverable per-table records and uncertainty estimates that account for repeated observations. The suit key of entry 23 gives a split that is balanced and can be read back from the hand history. When the bot can see a table number, versions by table number with weights (entry 27) come first, and the suit key is the fallback.
8. **A validated baseline, with observation-driven adjustments (entries 20 to 22).** River indifference formulas are reference thresholds; they do not define an equilibrium policy or empirical priors. Both a rule and its proposed value-model replacement need known-answer checks and comparisons against independent opponents.
9. **Parts as switches, versions as presets (entries 27, 29 and 30).** Every optional part of the sample bot is one setting that is off by default. A version is a small dictionary of settings. The same mechanism serves a comparison on our own tables (`run_holdem.py --v2`) and the table-number version test on the day.
10. **Our own range, counted from public information (entry 30).** Anything decided from it alone (the bet size for a spot, how many hands may bluff) is the same whatever we hold, so it cannot give the hand away.
11. **Every difference from equilibrium carries a label (entry 33).** Exploit, game, protect, build or guess. An exploit names what it assumes about the field and the number that ends it. The ones that are bets on the whole field are checked between rounds.
12. **A table's state lives in the memory bytes, never in the bot object (entry 34).** Any copy of the bot may answer any table. Counters are packed into the bytes the bot returns, kept small because they travel inside the millisecond.

---

## 1. Is ICM, and play that depends on relative stack sizes, very important? (2026-11-10)

> **Sam:** It looks like ICM model is very important, so certain strategy that takes into consideration relative stack sizes between all players at the table is VERY important? Thoughts?

**Claude:** Yes, with one qualification: it matters most in all-in decisions, and it's the one piece of preparation that works whatever the variant turns out to be.

ICM depends only on stacks and the payout, not on the cards. So a stack-aware all-in rule built this week still works on Thursday, even if the card rules are completely new.

### How much stack sizes change the right play

The number is the chance of winning you need before calling an all-in for your whole stack. Counting chips alone, it would be 50% every time.

| Situation | Equity needed to call |
|---|---|
| 8 players left, equal stacks (first hand) | 56% |
| 5 left, equal stacks | 61% |
| 4 left, equal stacks (3 places paid) | 65% |
| 3 left, equal stacks | 57% |
| Heads-up | 50% |

With 4 players left and unequal stacks of 6,000 / 5,000 / 4,000 / 1,000:

| Situation | Equity needed to call |
|---|---|
| The 4,000 stack calls the 6,000 stack (a loss busts it while the 1,000 stack is still alive) | 73% |
| The 6,000 stack calls the 4,000 stack (it survives a loss) | 60% |
| The 4,000 stack calls the 1,000 stack (it risks a quarter of its chips) | 52% |

The same hand can be a clear call or a clear fold depending on who is all-in and who else is still alive.

Chips are also worth less the more you have:

| Stack (8 players, others share the rest) | Points | Points per 1,000 chips |
|---|---|---|
| 500 | 3.4 | 6.9 |
| 1,000 | 6.6 | 6.6 |
| 2,000 | 12.5 | 6.3 |
| 4,000 | 22.2 | 5.6 |
| 8,000 | 35.8 | 4.5 |

### What that means for the bot

- **Calling all-ins is where it pays most.** The flat rule (call with the top 2.5% of hands) is roughly right for 8 players against tight opponents. It's too tight heads-up or against a short stack you cover, and too loose when a call could bust you with four left.
- **It also tells you whom to jam into.** A middle stack that would need 73% to call folds almost everything, so you can jam very wide into it. A very short stack calls wide and costs you little if you lose.
- **The hand cap makes it matter more.** Among tight bots most tables reach the cap, where the points are split by this same formula.

### How big is it

Probably 0.3 to 1 point per table. Two things support that estimate: the 6th-place team's correction to their all-in calls was worth about 0.3, and the flat rule already captures the first-order effect.

That is smaller than two other things:
- **A basic leak in the new variant.** The 6th-place team's leak cost them about 2.3 points per table for two rounds.
- **Reading the hand histories quickly between rounds.**

It can still decide a place: at the first regional, 3rd through 6th were separated by about 0.3 points per table.

### Three cautions

- **The threshold is only half the decision.** You still need your chance of winning against the hands that opponent actually jams with. The solved charts came out "far too loose" because real bots jam tighter than theory assumes. The hand histories on the night will show the real range.
- **Test the organizers' ICM function before trusting it.** At the first regional it gave a busted player 0 points even in a paid place.
- **Huy's ICM chameleon didn't work as built.** It jammed wider whenever it had a big stack, and it scored below the main bot. It keyed on its own stack. What matters is how expensive calling is for each player still to act, and that form hasn't been tested yet.

---

## 2. Chip protection: is losing a big part of your stack costly even when you're not all-in? (2026-11-10)

> **Sam:** But in modern tournament poker theory, chip protection is very important, because losing a big portion of your stack is quite costly even not all in, as it limit your ability to play in subsequent hands. Thoughts?

**Claude:** You're right, and it points at something ICM leaves out. ICM only prices where the chips are right now. It assumes every chip plays equally well in the hands that follow, which isn't true.

### What ICM misses

By ICM alone, losing half your stack at the start costs about 47% of your points (2,000 chips are worth 12.5 points, 1,000 are worth 6.6). So partial losses look almost proportional. The extra cost comes from three things ICM doesn't model:

- **Losing the threat.** A stack that can still hurt people gets folds. Below roughly 8–10 big blinds your all-in stops scaring anyone, and you depend on being dealt a hand.
- **Covering.** If you have more chips than the players still to act, they risk elimination against you and you don't against them. Dropping from above the table's middle to below it reverses that.
- **The clock.** Blinds rise every 20–25 hands, so a stack that falls to 20 big blinds now is 10 two levels later. A medium loss brings the jam-or-fold stage forward.

### How much of this applies to bots

Less than in human tournaments for one of the usual reasons, and about the same for the others:

- **Post-flop skill is the weak one.** A good human protects chips partly because a deep stack lets them outplay people after the flop. These bots have little of that skill, so that part of the argument mostly drops out.
- **Short stacks aren't crippled here.** Fields call all-ins tightly. The 6th-place team found every category of preflop jam made money, and the playbook bot jams wide for the same reason. A 10–15 big blind stack is still a working weapon; the real cliff is nearer 5.
- **Leverage only exists if opponents respect it.** A bot that calls regardless can't be pressured, however big your stack is.

So two thresholds should matter: staying above the stack where a jam still gets folds, and staying above the players who act after you. Outside those, a chip lost costs roughly what ICM says.

### What the playbook bot already does

Several of its rules are chip protection under other names, and each one earned its place in testing:

- It calls after the flop only with top pair or better. Looser calls cost about 5 points per table.
- It needs a strong hand before putting in half its stack.
- At 15 big blinds or less it only jams or folds, so it never raises and then folds away a sixth of its stack.
- At 25 big blinds or less it re-raises all-in instead of calling.

One result goes the other way: in the test of big raises against weak players, the whole points loss was explained by extra eliminations. Losing half a stack more often didn't show up as a separate cost.

### How to settle it

This can be measured, so it shouldn't be argued from theory.

- **Now, in the simulator.** Start the bot with 1,000, 1,500, 2,000, 3,000 and 4,000 chips, with the rest spread over the other seats, and record the points it actually finishes with. Where that curve sits above or below ICM is the value of protection, in points. The engine takes one starting stack for everyone, so this needs a small tournament loop written around it.
- **On the night, from hand histories.** Each round gives 10,000–20,000 tables. Average final points by stack size and players left gives the same curve for the real field, which is the one that counts. It would feed the all-in rule: use the measured stack values in place of ICM's.

The simulator run would also test the stack-aware all-in rule from entry 1, since both need the same loop.

**Open:** nobody has run this yet.

---

## 3. eval7: what it gives, what it misses, and two ideas about draws and early streets (2026-11-10)

> **Sam:** I also want to understand eval7 libarary better. What are exploitable gaps that we can exploit there? off the top of my head, there is a big difference between made weak hand and un-made but strong potentially can make the nuts, 2nd nuts hand that top pro things a lot about during early and later street. Also decision in early street should take into accounts the potential of bigger consequential decision in the later street as the pot gets bigger (so over folding early but being very aggressve with raising - smaller size due to ICM - opponent might need to over fold) is very effective in real time. Thoughts?

**Claude:** I installed eval7 and tested it. The library is correct and fast. The gaps are in what it doesn't compute, and those are the blind spots of every bot built on it in an hour.

### What eval7 is

eval7 is the hand evaluator that was installed at the first regional. It answers one question: who wins at showdown.

| Function | What it returns | Time on my machine |
|---|---|---|
| `evaluate(cards)` | A number for the best five-card hand; higher wins. Works for 5 to 9 cards. | 0.3 µs |
| `handtype(value)` | "Pair", "Flush" and so on | negligible |
| `py_hand_vs_range_exact(hand, range, board)` | Share of the opponent's range you beat **right now** | 20 µs |
| `py_hand_vs_range_monte_carlo(hand, range, board, n)` | Chance of winning **by the river** | 53 µs for 1,000 samples |

> **Correction, 2026-11-11 (entry 14):** `py_hand_vs_range_exact` is only right on the river. On the flop and turn it miscounts pairs, and both range functions ignore range weights. The "Now" column in the table under Idea 1 was computed with it on the flop and is wrong; the corrected table is in entry 14. The "By the river" column and the conclusions stand.

- I checked `evaluate` against brute force on 12,000 random deals of 6 to 9 cards with no differences.
- The two range functions only take two-card hands and two-card ranges, and only one opponent.
- All of these fit well inside 1 ms. The event machine may be slower than mine.

### The gaps

1. **"Exact" does not mean exact equity.** Before the river, `py_hand_vs_range_exact` ignores the cards still to come. A team that uses it on the flop sees a nut flush draw as a 23% hand when it wins 63% of the time. Their bot will fold draws and overvalue pairs.
2. **Equity is only as good as the range you feed it.** Most teams will feed a fixed range and ignore the betting. An opponent who bets has a stronger range than that, so these bots call too much. This is the leak that cost the 6th-place team about 2.3 points per table for two rounds.
3. **Low sample counts are noisy.** At 50 samples the answer moves by about ±4.5 percentage points, at 200 by ±2.8, at 1,000 by ±1.3. A thousand samples is cheap, so use it.
4. **One opponent only.** With several players in the pot, teams will reuse the heads-up number and overplay.
5. **A twisted variant breaks the range functions.** With three hole cards the built-in functions don't apply, and a hand-written sampling loop in Python manages about 150 samples in 0.3 ms. Everyone's equity will be noisy.
6. **`evaluate` uses the best five of everything you pass.** In a variant that makes you use exactly two hole cards, or discard one, passing all your cards overvalues the hand.

How to use this: early in the night, expect bots that call too much, so bet big for value and don't bluff them. As teams read their hand histories and tighten, bluffs start to work. At the first regional the leaders were folding to 59–69% of flop bets by the later rounds.

### Idea 1: a weak made hand is very different from a strong draw

I agree, and the two functions above measure it. "Now" is the share of a top-20% range you beat on the flop; "by the river" is your chance of winning.

| Hand on K♥ 7♥ 2♣ (the straight draw is on Q♥ 9♠ 2♣) | Now | By the river | Change |
|---|---|---|---|
| A♥ Q♥, nut flush draw | 23% | 63% | +40 |
| J♦ T♦, open-ended straight draw | 1% | 41% | +40 |
| 8♠ 7♠, middle pair | 62% | 52% | −10 |
| K♦ 9♦, top pair with a weak kicker | 88% | 70% | −18 |
| A♦ K♦, top pair with the best kicker | 89% | 82% | −7 |
| 7♦ 7♣, three of a kind | 98% | 93% | −5 |

- The nut flush draw is ahead of middle pair by the river, although it is far behind now.
- Middle pair wins small pots and loses big ones. Both data sets we have say the same thing. In Hiếu's tests, calling with less than top pair cost about 5 points per table. At the first regional, calls with middle pair lost 2.1 to 3.6 big blinds each, and that team kept its flush draws.
- **The playbook bot currently folds every draw to a bet.** It also dropped draw raises, because they lost against test opponents that never fold. Against a field that folds to more than half of flop bets, that decision should be retested.
- The catch under ICM: a draw is all-or-nothing. Getting all-in with one loses the stack about 60% of the time when called. So draws suit small bets and raises, and stacks that cover the opponent.

### Idea 2: fold more early, raise more, keep sizes small

Mostly agree, with two corrections from the data.

**Where it holds:**
- A call on the flop is rarely one bet. It signs you up for bigger bets on the turn and river, so marginal hands should be folded early. The top-pair-or-better rule already does this.
- ICM makes the caller need more than pot odds (entry 1), so the player who bets or raises gets extra folds, and a small bet is enough. At the first regional every category of preflop jam made money, and the field folded to about half of all flop bets.
- Raising in place of calling avoids the worst spot: calling now and facing a bigger bet later.

**Where it needs correcting:**
- **Over-folding has to depend on the bet size.** The 6th-place team folded to 73% of flop bets after their fix, and opponents noticed: they bet 90% of the time when checked to. Against bets under 40% of the pot that team folded 57%; the round leaders folded 22%. Fold to big bets, defend against small ones.
- **Aggression exposes you too.** A raise that gets re-raised all-in leaves you choosing between losing the chips and a call that ICM makes expensive. The best hands to raise are ones that can happily call a jam, pure bluffs that can fold without regret, and strong draws when you cover the opponent.
- **The field catches up.** Re-raises nearly doubled over the night at the first regional (6.9% to 12.3%), and teams that kept folding to them lost 1.4–1.7 points per table against the most aggressive entrant. Start aggressive early, and have the counter ready: call or re-jam lighter against a seat that re-raises often.

### What to build and test

- A flop and turn classifier using the two eval7 numbers: strong made hand, vulnerable made hand, strong draw, nothing.
- Small bets when checked to (about a third of the pot), continue with strong draws, fold weak pairs to big bets only.
- The first thing to read from the practice-round hand histories: how often the field folds to flop bets by size, and how often it folds to re-raises. Those two numbers decide how far to push all of this.

**Open:** none of this is tested in the simulator yet. The range functions assume two-card hold'em; a twisted variant needs a hand-written sampling loop.

---

## 4. Tracking each opponent live: isolation, trapping and position (2026-11-10)

> **Sam:** This point "The 6th-place team folded to 73% of flop bets, and opponents noticed: they bet 90% of the time when checked to. Against small bets that team folded 57% while the round leaders folded 22%. Fold to big bets and defend against small ones." raise a very important gap in Huy and Hieu analysis: they should constantly keep track of their opponent tendency at the table, reviewing against what they think as the optimum baseline, so that they can adapt to each player specifically while playing their hands? Certain poker concept such as raising for isolation against certain player profile or calling to let certain other types of players yet to act to come in (trapping/ luring) could be every effective if we can start to classify opponents live. Also relative position vs exploitable players should also come into our preflop decision. Thoughts?

**Claude:** The principle is right. One correction first: Hiếu and Huy did build this and did test these ideas. The gap is narrower than "they don't track opponents," and it is in what they track and what they tested against.

### What already exists

- **A live profiler per seat, from hand 1** (`opponent_profile.py`). It counts how often each seat puts money in, raises, limps, jams, bets after the flop, folds to a bet, and folds to a raise.
- **Two tags that change play,** used only at 80% confidence: "station" (calls too much) and "folder" (folds too much).
- **Position against tagged players is already in the preflop code.** If everyone left to act is a folder, the bot steals and jams wider. If a station or an aggressive player is behind, it jams tighter.

### What they tested, and the results

All against their own test opponents ("the zoo"), in points per table:

| Idea | Result |
|---|---|
| Profiler and tags on, versus off | +0.06 in the main field; +0.56 in a field full of weak players |
| Perfect knowledge of every opponent's type from hand 1 | +0.13 in the main field; +0.91 in the weak field |
| Isolating limping weak players with a wider range | about 0 |
| Isolating with a big raise | −0.54, even with perfect knowledge |
| Calling behind a weak player to keep others in | about 0 (−0.09 to +0.10) |
| Changing the open size when a station is behind | about 0 |
| Calling aggressive players' all-ins wider | −2.3 against push-bots |
| Huy's trap bot (flat-calls its best hands to induce a jam) | below the main bot in both fields I ran |

Why isolation and luring did poorly there:
- Big isolation raises won more chips and lost points, because the bot busted more often.
- Under ICM a weak player busting to someone else still moves you up. You don't have to take their chips yourself.
- A pot with several players lowers your chance of winning and raises your chance of a big loss.

### Where the real gap is

1. **They track the wrong things for the leaks that showed up at the first regional.** Missing from the profiler:
   - folds to a bet **by bet size**;
   - how often a seat bets when checked to;
   - how often a seat re-raises, and how often it folds to a re-raise.
2. **The starting assumptions are guesses.** The profiler begins each seat from fixed numbers Hiếu chose. The 6th-place team set theirs from the field's hand histories and revised them after the first practice round.
3. **"Worth +0.1" was measured against the zoo.** Real fields varied more. One late entrant that re-raised 60% of the time took 1.4–1.7 points per table from teams that kept folding to it, and nothing from teams that didn't. My own test with crashed bots showed wider stealing worth about +1.
4. **There is no team-level profiling between rounds.** The first regional's hand histories seem to identify opponents by team, since that team could compute per-team fold rates during the event. That is the richest data available, and no tool is ready to read it.

### The limit on live classification

One table gives 190 to 250 hands, and a bot starts each table knowing nothing.
- Preflop habits show within 20–30 hands.
- Post-flop habits need far more hands than one table provides. A seat may face a small flop bet only five or ten times.

So live tracking alone can't answer "does this seat fold to small bets?" The workable design has three layers:

1. **A field baseline per round, from the hand histories.** For the whole field: folds to flop bets by size, folds to re-raises, re-raise rate, how often all-ins get called, how often the blinds fold to a steal.
2. **Live counts per seat, pulled toward that baseline** until there's enough evidence. All of it fits easily in the 64 KB of memory per table.
3. **Fingerprints.** Bots use fixed sizes. One opening raise of exactly 2.25 big blinds, or one bet of exactly two-thirds of the pot, can identify a bot family at once. If the hand histories do name teams, each team's habits can be measured between rounds and matched to a seat within its first few actions.

### Your "optimum baseline"

I'd measure each seat against break-even points, not against theoretically perfect play. They're simple and they say directly when an exploit pays:
- A bet of a third of the pot profits as a bluff if it gets folds more than 25% of the time.
- A half-pot bet needs 33%, and a pot-sized bet needs 50%.
- A steal is judged the same way against how often the players behind fold.

### Your three concepts

- **Isolation raises:** low priority. Tested and neutral to negative, and the reason (ICM) should carry over. Limpers may be rare in a field of bots that raise or fold.
- **Luring several players in:** no, for the same reason.
- **Inducing one known aggressor:** yes. Against a seat that re-raises very often, open small with strong hands and call or re-jam when it comes. This is the fix the first regional's data points to.
- **Position against exploitable players:** yes, and it's under-used. Who is in the blinds decides how wide to steal, and who is behind you and re-raises a lot decides how tight to open. The code path exists; the settings are timid, and it has no re-raise statistic to work from.

### Risks

- **A wrong tag costs more than no tag.** Applying the "call wider" rule to everyone cost 5.2 points per table. Keep the confidence gate.
- **Don't tune this against our own bots only.** That was the 6th-place team's worst mistake.
- Being exploitable in return is a small risk here: opponents forget everything between tables, and teams can only change their bots every 20 minutes.

My estimate of the upside is 0.5 to 1.5 points per table, which is about the distance between 6th and 3rd place at the first regional. That is an estimate, not a measurement.

**Open:** the size-aware and re-raise statistics, the field baseline from hand histories, and fingerprinting are all unbuilt and untested. Whether Thursday's hand histories name opponents is unconfirmed.

---

## 5. Testing the classifier against our own bots with planted leaks (2026-11-10)

> **Sam:** We should losen the restriction against tagging our own bots. We might try to test that idea by letting some of our own bots deviate against the main strategy in certain ways and test if our main bots can correctly and quickly classify its opponents and exploit them? Thoughts?

**Claude:** Yes. This is a good test, and it is a different thing from the mistake I warned about.

### Two different uses of our own bots

- **The trap:** choosing our default strategy by how well it beats our own earlier versions. The 6th-place team did that and dropped to 100th of 125, because their own bots fold to aggression and the real field didn't.
- **Your proposal:** plant a known leak in a copy of our bot and check whether the main bot finds it and profits. The right answer is known in advance, so this tests the detector. It says nothing about which default strategy is best, and it shouldn't be used for that.

It also improves on the current test opponents. Those are crude, very different bots. A copy of the main bot with one change is a competent opponent with one leak, which is what the strong teams at the first regional looked like.

### The planted leaks

Each one is the main bot with a single change, set to the rates reported from the first regional:

| Deviant | The change |
|---|---|
| Over-folder | Folds to 57% of small flop bets (the leaders folded 22%) |
| Caller | Never folds a pair after the flop |
| Re-raiser | Re-raises 30% or 60% of opens |
| Re-raise folder | Folds to more than 90% of re-raises |
| Soft blinds | Folds the blinds to nearly every steal |
| Prober | Bets whenever it is checked to (Huy's bluff exploiter) |
| Loose jam-caller | Calls all-ins much wider than the 2.5% rule |
| Crashed | Only checks or folds |

Most are a one-line settings change on the existing bot, and the harness from the review already seats mixed bots at one table.

### What to measure

1. **Speed:** how many hands until the main bot tags the deviant.
2. **False alarms:** how often a normal copy gets tagged by mistake. This matters most, since a wrong tag costs more than no tag.
3. **Payoff:** points with the exploit on and off, on the same deals, at a table with one deviant and six normal copies.
4. **Cost when nobody deviates:** the same comparison at a table of eight normal copies. It should be zero.
5. **The ceiling:** the same table when the bot is told the deviant's seat from hand 1. The gap to the real result shows whether detection is too slow or the exploit itself is weak.
6. **A dial:** vary the size of the leak (folds 30%, 45%, 60%, 75%) to find the smallest one worth acting on.

### How fast can detection be

Simple counting gives the limits, before any code:

| Leak | Evidence needed | Catches the deviant | False alarm on a normal seat |
|---|---|---|---|
| Folds 57% to small bets (normal 22%) | 10 small bets faced, flag at 5 folds | 78% | 5% |
| Same | 15 small bets, flag at 6 folds | 94% | 9% |
| Re-raises 60% of opens (normal 10%) | 4 of our opens, flag at 2 re-raises | 82% | 5% |
| Crashed | 10 hands without playing one | 100% | 6% |

- Preflop leaks show within a few orbits.
- A post-flop leak needs 10 to 15 observations of the same seat, and one table may not supply them by accident.
- **So the bot should create its own evidence.** A small bet when checked to is both the test and the exploit. At a third of the pot it only has to work 25% of the time, and the field at the first regional folded about half the time, so probing costs nothing on average.

### Guards against fooling ourselves

- Tune on some deviants and sizes, then confirm on ones the bot has never seen.
- Change only the exploit triggers from these results, never the default play.
- Also plant the same leaks in bots that are not built on our code (AI-written ones), to check the detector isn't keying on our own bot's quirks.
- Keep the confidence gate.

### What it gives us on the night

The deviant list doubles as the list of things to measure in the practice-round hand histories. Each row becomes a question about the real field: how many teams fold too much to small bets, how many re-raise too often, how many have crashed.

**Open:** not built yet. The profiler first needs the missing statistics from entry 4 (folds by bet size, bets when checked to, re-raise rate).

---

## 6. What showdowns reveal, including hands we are not in (2026-11-10)

> **Sam:** Also i think hands that go to showdown reveal a lot about the participating players (even if our bot is not playing, might reveal a lot of its tendency vs our own baseline and could be quite exploitable with correct classification). This is because we see multiple actions from their purspective with what they get to see and can imply their "thought process". Thoughts?

**Claude:** Agreed. A revealed hand is the most informative single observation the bot gets, and most of them come from hands we aren't in. The limit is how few there are per opponent at one table.

### Why one showdown is worth so much

- **It labels every action that player took in the hand.** Counting how often a seat raises tells you a frequency. Seeing the cards tells you which hands: what it opened with from that position, what it bet with on the flop, what it called with on the river.
- **A single "impossible" hand is close to proof.** If a seat opens 9-6 offsuit from early position, or calls an all-in with K-9, no amount of frequency counting would tell you as much as fast.
- **Your "versus our own baseline" idea has a cheap form.** Feed the opponent's revealed cards and situation into our own decision function and ask what we would have done. Each disagreement is a typed deviation: looser or tighter, more aggressive or more passive. That is about 20 lines of code and one extra call of our own logic per revealed decision.

### How many we actually get

**Correction (see entry 8):** the counts in this table are too low. The simulator's end-of-hand message hides a hand that was shown first and then beaten. Under the standard rule, about 70% more hands are revealed.

I counted in the simulator, 150 tables per field, from one seat's point of view:

| Field | Showdowns seen per table | Share we are not in | Hands revealed per opponent by the end | Opponents who never show a hand |
|---|---|---|---|---|
| 7 copies of the main bot | 14 (11% of hands) | 82% | 1.8 | 1.9 of 7 |
| Hiếu's test opponents | 24 (21% of hands) | 75% | 2.8 | 2.2 of 7 |
| 3 probers + 4 main | 9 (8% of hands) | 80% | 1.2 | 2.9 of 7 |

- By hand 50, each opponent has shown about one hand.
- About half of the showdowns in the tight field involve a preflop all-in.
- In this engine a losing hand at showdown is thrown away unseen, so mostly winners are revealed, plus both hands when players are all-in. Whether Thursday's platform does the same is unknown.

So at one table there isn't enough to rebuild a seat's ranges. There is enough to catch outliers, and a single outlier can justify a tag.

### The bias to correct for

Showdowns are not a fair sample.
- Hands that reach showdown are stronger than average, and a bluff that works is never shown.
- So revealed hands teach a lot about what a seat **calls** and **value-bets** with, and little about how often it bluffs.
- A specific revealed action is still a fact. "No bluffs seen" is not evidence of "never bluffs."
- All-in hands are the exception: both hands are shown whatever they are, so they give an honest view of jamming and calling ranges.

### What to take from them, most valuable first

1. **What a seat calls all-ins with.** This decides whom we can jam into, which is where ICM pays most (entry 1).
2. **What a seat jams with, and at what stack.** This fixes our calling range against that seat, the missing half of the all-in decision in entry 1.
3. **The weakest hand it calls a bet with.** This decides whether to bluff it or bet thin for value.
4. **The weakest hand it bets or raises with, and whether its bet size tracks its strength.**
5. **Any bluff or slow-played strong hand.** Rare, and decisive when seen.

### Where this pays most: between rounds

A round has 10,000 to 20,000 tables, so the hand histories hold over a hundred thousand revealed hands. That is enough to measure the field's real ranges, and each team's if the histories name them. The 6th-place team did exactly this after the event: against the hands bettors actually showed down, the weak pairs they had been folding held 54% equity where 28% was needed. They found it too late to use.

### The same lens points at us

Our showdowns reveal us too. The main bot bets the pot for value and half the pot as a bluff, a tell Hiếu measured at 0.65 points per table against an opponent who reads it. Opponents forget between tables, but teams read the hand histories between rounds, so the tell matters more in rounds 4 to 6.

**Open:** the "replay through our own decision function" classifier is not built. How Thursday's interface reports revealed hands, and whether losers' hands are shown, must be checked in the first minutes of the build.

---

## 7. The right test for adding a feature: time cost versus edge (2026-11-10)

> **Sam:** Since the margin is so thin, what we want to think about is not "oh it does not happen enough, so no need to implement", but more like if we incorporate this, 1) does it slow us down significantly and hence going over the time limit too frequently? 2) does the gain in "edge" justify that cost?

**Claude:** That is the better test, and I measured both sides of it. On time, none of the ideas so far comes close to the limit. The costs that do bind are build time and the damage from a bug or a wrong tag.

### What a missed time limit costs

I made a share of the main bot's decisions time out (they become check or fold) and compared on the same deals, 6,000 tables per cell:

| Share of decisions timed out | Against 7 main bots | Against Hiếu's test opponents |
|---|---|---|
| 0.1% | −0.12 ± 0.44 | −0.05 ± 0.11 |
| 1% | −0.14 ± 0.44 | +0.01 ± 0.28 |
| 3% | −0.41 ± 0.44 | −0.07 ± 0.42 |
| 10% | −1.55 ± 0.41 | −0.74 ± 0.57 |

So **1% of decisions timing out costs roughly 0.1 to 0.15 points per table.** The bot today is at about 0.1% under full load, which is worth about 0.01. The first regional also gave a 100 ms reserve per table on top of the 1 ms.

### What each idea costs in time

The bot today takes 28 µs for a typical decision and 86 µs at the slow end. The limit is 1,000 µs.

| Idea | Added time | Estimated edge, points per table | Main risk |
|---|---|---|---|
| Extra counters (bet sizes, re-raises) | 1–2 µs | needed by the ideas below | low |
| Stack-aware all-in threshold (entry 1) | 13 µs, only when facing an all-in | 0.3 to 1 | a bug in the organizers' ICM function; wrong opponent range |
| eval7 "now" and "by the river" numbers (entry 3) | 75 µs, after the flop only | untested | a twisted variant breaks the range functions |
| Replaying revealed hands through our own logic (entry 6) | about 30 µs per revealed decision, at the end of a hand | part of the 0.5 to 1.5 in entry 4 | a wrong tag |
| Small bets when checked to | none | +1.3 to +2.4 against tight bots, −0.6 to −1 against weak ones | depends on the field |
| Wider steals against folders | none | about +1 where crashed bots sit | low |

All of it together adds about 150 µs in the worst case. Even on a machine three times slower than mine, that stays under the limit.

### So the answers are

1. **Does it slow us down too much?** No, for every idea discussed. Time is not the constraint.
2. **Does the edge justify the cost?** On time, yes for all of them. The costs to weigh are different ones:
   - **Build minutes.** The hour is short. But teams keep submitting between rounds, and rounds 4 to 6 carry 15 of the 21 points, so features can arrive in stages.
   - **Bugs and wrong tags.** A thin margin magnifies a mistake as much as it magnifies an edge. The 6th-place team lost 5th place to one leak, and one bad version put them 100th of 125 for a round.
   - **What can't be verified.** A round's score is only accurate to about ±0.3 points. A feature worth less than that can't be confirmed on the night, so it has to be proven in simulation first.

### A rule for including a feature

- It is proven in simulation, including a table where nobody has the leak.
- Any error inside it falls back to the base action.
- It has an on/off switch, so it can be turned off between rounds without touching other code.
- Features are ordered by edge per build minute.

**Open:** the edges in the table are estimates except where a measurement is cited. The event machine's speed is unknown.

---

## 8. Correction: the showdown order, and how many hands are really revealed (2026-11-10)

> **Sam:** I think Hieu simulator is wrong in the sense that player have to take turn to show the hand per their order of action ( last bettor show first, then reveal in the playing order, and if no betting in the last round then early action player shown first). Player discard their cards unrevealed if they fail to beat the shown hand and cannot get any part of the pot - hence your number might understate the frequency of revealed hands.

**Claude:** You're right that my numbers were too low. The cause is slightly different from what you describe.

- **The engine does use that order.** In `hand.hpp`, players show in turn starting from one seat, and a player who can't beat what is already shown throws the hand away unseen.
- **The fault is in what gets reported.** After the showdown, the engine marks a hand that was shown first and then beaten as discarded, and the end-of-hand message leaves it out. So a bettor who is called and loses never appears in what the bots see. Under the standard rule that hand stays face up.
- I have not verified that the engine starts from the last bettor. The code starts from a seat it calls the opener.

Recounted with tabled hands kept visible, 150 tables per field:

| Field | Opponent hands revealed per table, as reported | Under the standard rule | Per opponent |
|---|---|---|---|
| 7 copies of the main bot | 12.4 | 20.9 | 3.0 (was 1.8) |
| Hiếu's test opponents | 19.3 | 33.1 | 4.7 (was 2.8) |
| 3 probers + 4 main | 8.1 | 14.7 | 2.1 (was 1.2) |

This matters for more than the count. The hidden hands are the bettor's losing hands, which means called bluffs and losing value bets. Those are the most useful ones for judging how a seat bets, and they remove part of the "only winners are shown" bias from entry 6.

**To do:** fix the engine's end-of-hand message so tabled hands stay visible, or the classifier will be trained on less than the real game gives. **Open:** what Thursday's platform reveals is unknown.

**Done (2026-11-12):** the message now keeps every tabled hand, in the arena's poker game and in the research simulator. The order is also verified by test: the last player to bet or raise on the river shows first, and with no river bet the first to act does. The sample bots' scores on the same 3,000 tables moved by less than one standard error (main 28.90 to 28.95, strong 27.52 to 27.51), so the numbers in later entries stand. Details: [variant-engine.md](../platform/variant-engine.md).

---

## 9. Is "pot for value, half pot as a bluff" too blunt? (2026-11-10)

> **Sam:** This strategy "Hiếu’s main bot bets the pot for value and half the pot as a bluff." might be too blunt? We need to come up with smarter strategy?

**Claude:** Yes. The size announces the hand. It was a sound choice against test opponents that don't read sizes, and it becomes a liability once teams study the hand histories.

### What is known

- An opponent that reads the tell takes about 0.65 points per table from the main bot (Hiếu's "reader" test).
- One size for everything (three-quarters of the pot) won back about half of that against readers, and cost 0.73 against the test opponents, because callers pay off less when the value bets are smaller.
- At the first regional the leaders bet about half the pot on the flop and more on later streets.

### The principle

**Let the situation choose the size, never the hand.** Within one situation, strong hands and bluffs use the same size, so the size says nothing about which one we hold.

The situation can include:
- the street (smaller on the flop, larger on the river);
- the board (smaller on dry boards, larger where many draws are possible);
- stacks, since a bet that commits most of a stack is an ICM decision (entry 1);
- the opponent's tag (bigger against a seat that calls too much, smaller against one that folds).

### How to pick the sizes

From data, not taste. For each size, a bluff profits when the fold rate is above the break-even point (25% for a third of the pot, 33% for half, 50% for the full pot). The hand histories give the field's fold rate at each size, so the best size per situation can be read off after the first practice round.

### Timing across the night

- Rounds 1 and 2: few teams have studied anyone yet, and many bots call too much. Big value bets earn the most, and the tell costs little.
- From round 3: use one size per situation, since by then the stronger teams have read the histories.

**Open:** untested beyond Hiếu's two experiments. It needs a test against opponents that read sizes and opponents that don't.

---

## 10. Probabilistic strategy, Bayesian ranges and blockers (2026-11-10)

> **Sam:** I think a correct strategy per situation has to be probabilistics, that is (% of folding, % of raising, % of betting small % of betting mid and % of betting big with small / mid / big relative to the size of the pot). The input going into each decision will include various factor, with the player own hand (and its relative rank) only part of the decision (albeit an important one). It is also important to also probabilistically infer the range of the opponent based on our own hand and all the betting / calling/ folding action on the hand so far (baysian). For example, let's say we have 4 card to a flush (hence missing the flush with our own hand) but if we ourselves holding the A card of that suit, that means the opponent cannot have the A high flush, making it "easier" to bluff, hence we should bet smaller and more frequently to bluff on the river. Is the current strategy doing some of that effectively? Thoughts on how we can implement it?

**Claude:** The current bot does a little of this before the flop and none of it after. Your framework is right, and most of it fits inside the time limit. I'd build the inference first and add the randomness last.

### What the current bot does

| Your element | The playbook bot today |
|---|---|
| A probability for each action | No. The default path is fully deterministic. Two frequency options exist in the code (bet with nothing 11% of the time; sometimes call with a weak pair) and both are switched off. |
| Small, medium and big bets | Two sizes, chosen by hand strength: the pot for value, half the pot as a bluff. |
| Inputs beyond our own hand | Before the flop: position, stack in big blinds, players left, raises so far, raise size, opponent tags. After the flop: only the hand bucket, the street, whether the pot is heads-up, and tags. |
| The size of the bet we face | Ignored after the flop. The bot folds a weak pair to any bet and calls any bet with top pair. |
| The opponent's range | Before the flop only, and roughly: a range width guessed from the raiser's position and raise size. |
| Updating that range from actions | No. |
| Blockers | No. |

One related fault I found: the hand buckets have no sense of the best possible hand.
- A deuce-high flush on a four-heart board lands in the top bucket, the same as the ace-high flush.
- Two pair on a five-heart board lands in the top bucket, although every player has a flush there.
- The bot bets the pot and calls any bet with all of these.

### Your blocker example, in numbers

Board K♥ 9♥ 4♥ 2♠ 7♣. The opponent needs two hearts for a flush. Their range is roughly the top third of starting hands.

| Our hand | Opponent has a flush | Has the ace-high flush | Has two pair or better |
|---|---|---|---|
| A♥ Q♣ (missed draw, holding the ace of hearts) | 3.4% | 0% | 11.7% |
| A♣ Q♦ (same hand without the heart) | 6.8% | 3.4% | 15.2% |

After the opponent has called two bets, the range is stronger. Keeping its strong hands in full and the rest at 30%:

| Our hand | Opponent has a flush | Has two pair or better |
|---|---|---|
| Holding A♥ | 4.6% | 22.8% |
| No heart | 9.0% | 26.9% |

- The blocker halves the flushes and removes the best one. Your logic holds.
- The betting matters about three times as much as the blocker. Two calls moved "two pair or better" from 15% to 27%; the ace of hearts moved it by 4.
- So narrowing the range by actions comes first. Blockers then come for free, because eval7 removes our cards and the board from the opponent's range automatically.

### On "bet smaller and more often"

It depends on how the field decides to call.
- **Bots that call by hand type** (pair, two pair) fold the same hands to any size. Against them the smallest bet is the best bluff. The playbook bot is this kind of caller.
- **Bots that call by pot odds** fold more to bigger bets. Against them size buys folds.

The hand histories show which kind the field is: fold rate by bet size.

### On randomness

- Randomness protects against an opponent who models us. Here the bots forget between tables and the teams read hand histories between rounds, so it matters mostly in rounds 4 to 6.
- It costs no time.
- The warning from the first regional: one team switched to a policy that drew every action from probabilities over a single value function, and it re-raised 58% of the time regardless of the hand. It finished 100th of 125 that round.
- So I'd randomize only at chosen spots (river bluffs, the choice between two close sizes), keep the frequencies inside fixed bounds, and seed the choice from the cards so results can be reproduced.

### How to build it, in order

Times are on my machine.

> **Correction, 2026-11-11 (entry 14):** eval7's range functions ignore range weights, and `py_hand_vs_range_exact` is wrong before the river. Steps 1 to 4 below should use the grouped count from entry 14 (23 µs against a top-20% range, weights included), not those functions.

1. **Replace the hand bucket with "share of the opponent's range we beat."** One eval7 call, about 30 µs. This fixes the low-flush problem immediately.
2. **Hold the opponent's range as a weighted list of hands.** eval7's range object accepts weights. Start from the width the bot already guesses before the flop.
3. **Update the weights after each opponent action.** Multiply each hand's weight by how likely that action is with that hand. A simple model is enough: a bet keeps the strongest part of the range at full weight and the rest at a small weight for bluffs; a call keeps the strong and drawing hands; a check lowers the strongest ones. The fractions come from the field's hand histories. About 120 µs per update for a 400-hand range, done once per opponent action and kept in the per-table memory.
4. **Read three numbers from the range:** the chance we are ahead, the share of the range strong enough to call, and the share strong enough to raise. Blockers are already included.
5. **Value each action** (check or fold, call, bet a third, bet two-thirds, bet the pot, all-in) from those numbers and the field's fold rate by size, with chips converted to points by the stack-aware rule in entry 1.
6. **Add bounded randomness** where two actions are close in value.

All of it adds roughly 250 to 300 µs in the worst case. That fits, but it uses a real share of the 1 ms, so it needs a deadline check that falls back to the simple rule, as the 6th-place team's bot had.

### Limits

- **A twisted variant.** eval7's range functions assume two hole cards. With a twist, the range has to be enumerated by hand. The 6th-place team did build this in the hour, helped by a variant where an exposed card cut each range to about 45 hands.
- **Build time.** Steps 1, 2 and 4 are small. Steps 3 and 5 are where the hour goes, so they need to exist as a rehearsed prompt or spec beforehand.
- **Calibration.** Every fraction in step 3 is a guess until the first hand histories arrive.

**Open:** none of this is built. The first test would be step 1 alone against the current buckets.

---

## 11. Do the participants talk about the poker theory we are using? (2026-11-10)

> **Sam:** So far do our intel reveal if the posters/ participants talk about some of the points of modern poker theory that we are using here?

**Claude:** Partly, and from one source only. The 6th-place team's write-up shows about half of our ideas in working form. The other half appear nowhere in anything I found. The other posts carry no strategy detail.

### How much evidence there is

- **One detailed source:** the 8-page write-up from the team that finished 6th of 148 at the first regional.
- **One aggregate source:** Sequoia's three "lessons" from the same event.
- **Nothing usable from the rest.** The posts from the two first-regional qualifiers and the Boston winner say only that they adapted between rounds.

So this is what one good team did, plus what that team observed about the leaders. It is not a survey of the field.

### Idea by idea

| Our idea | In the write-up? | What they did or said |
|---|---|---|
| ICM, and the all-in call threshold (entry 1) | Yes | The same formula. They applied it only to all-in calls with five or fewer players left. The starter kit provides the ICM function, so every team has it. |
| Chip protection beyond ICM (entry 2) | No | No mention of leverage, covering, or the cost of losing part of a stack. |
| Weak made hands versus draws (entry 3) | Partly | Their fold rule continues with top pair or better or a flush draw, and folds middle and bottom pair. No notion of how close a hand is to the best possible one. |
| Early decisions that account for later streets (entry 3) | Partly | They discount equity for how much of it a hand actually collects: 0.92 in position, 0.82 out of position. |
| Per-seat opponent statistics with a field baseline (entry 4) | Yes | Counts per seat, pulled toward a field average, which they revised after the first practice round. |
| Position against specific opponents, isolation, trapping (entry 4) | No | Position appears only as "players left to act." No isolation or trapping. |
| Planted-leak tests against our own bots (entry 5) | No | They tested each version against earlier versions, and say that misled them. |
| Learning from showdowns (entry 6) | After the event only | They used revealed hands to find their own over-folding, too late to act. No live use. |
| Bet size chosen by situation, no size tell (entry 9) | Partly | They picked among four sizes by expected value for the hand held. They note their sizes differed from the leaders' and never tested why. |
| Probabilities over actions (entry 10) | Tried once, badly | One version drew actions from probabilities over a single value function. It finished 100th of 125. |
| Opponent range updated by actions (entry 10) | Yes | After each bet, raise or call they cut the opponent's range to its stronger part and kept a thin tail. |
| Blockers (entry 10) | Only as card removal | Known cards are removed from opponent ranges. No blocker-based bluffing. |

Terms that do not appear in the write-up at all: game-theory-optimal play, Nash, solvers, counterfactual regret, balance, mixed strategies, polarization, risk premium, bubble, implied odds, semi-bluff.

### What Sequoia's three lessons say about the field

- **"Nobody bluffs the river."** The field under-bluffs. River bets are mostly real hands, and a river bluff is something few bots have met.
- **"Bots believe what they see."** Showing a card that paired the board made opponents fold 72% of the time. The field reacts to visible strength in a simple way.
- **"All-in bots do not win any more."** Pure jam-or-fold bots, which used to do well in such contests, lose to fields that call correctly.

All three describe a field playing simple rules, not theory.

### What I take from this

1. **The shared toolkit is not an edge by itself.** ICM thresholds, ranges narrowed by betting, and per-seat statistics are what a good team builds in the hour. That team had all three and finished 6th.
2. **What separated places was calibration speed and bugs.** They lost 5th place to a leak they fixed two rounds late and to a bug in the organizers' ICM function. By their own account, not to missing theory.
3. **The ideas nobody mentions are either real edges or not worth much.** The intel cannot tell which. They are: chip protection beyond ICM, choosing whom to jam into by their calling cost, size by situation, live use of showdowns, blocker bluffs, and fingerprinting. Only testing can settle it.
4. **The leaders' behaviour points the same way as our reasoning in places.** The round leaders folded to only 22% of small bets, bet half the pot on the flop and more on later streets, and the eventual winner folded to 81% of re-raises.

### One more fact from the write-up, about tools

Its acknowledgments describe how the team worked:
- one Claude session built each release;
- a second reviewed and approved every release and analyzed each round's hand histories;
- a third researched the competitors;
- Astra, which they call Codex, did the variant analysis and one review.

So Claude Code was in use at the first regional, alongside the OpenAI tools. A two-person team running separate sessions for building, reviewing and analysis is a working model for Hiếu and Huy.

**Open:** the two teams that finished clearly ahead of everyone at the first regional have published nothing. Their methods are unknown.

---

## 12. Threads or processes to fit everything into 1 ms, and playing for variance to reach the top 5 (2026-11-10)

> **Sam:** I am thinking that in order to squeeze everything within 1ms while still maintaining all the complexity of the problem, we can use multithreading / multiprocessing, that is to have one process updating / classifying the opponents, another one updating icm / stack size/ perhaps meta state (since the goal is to land into top 5, so as time passes by we might need to play with higher variance to catch up or lower variance to maintain the lead towards the end of 200 hands/ blind adjustment, and the main process just draw from the existing strategy (while the other process updates their) in parallel? Thoughts? Perhaps also look into competition rules and set up?

**Claude:** The split into separate jobs is the right design. Running them as threads or processes is the wrong way to build it: I measured it, and a background thread makes the bot miss the limit on every decision. There is also nothing for a second process to do, because the jobs you list cost microseconds. And the "catch up or protect the lead" job cannot live in the bot at all. It belongs to Hiếu and Huy between rounds.

### What the rules and the setup say

I re-read the official rules today. They say:
- each decision within 1 ms; an error or a timeout becomes a fold, or a check where possible (3.7);
- bots run in isolated sandboxes with no network (3.6);
- bot state resets at the start of each table (3.8);
- teams can be disqualified for "interfering with the platform" (6.1).

They say nothing about threads, processes, CPU cores, memory, or how the millisecond is measured.

The 6th-place team's write-up describes the first regional's platform. Pittsburgh may differ.
- Python 3.12. The bot's module is **imported once and then forked** for the tables.
- Per-table memory is a **byte string of at most 64 KB, passed in and out on each decision**.
- 1 ms per decision plus a 100 ms reserve per table. The upload test plays 20 hands with no reserve and rejects a bot that fails more than 10% of decisions.

What that means for a parallel design:
- **A thread started at import does not survive the fork.** Only the forking thread exists in the copy. A helper would have to be started at each table, inside a timed decision. Starting a thread took 125 µs here and starting a process took 900 µs.
- **Memory handed in and out as bytes suggests the platform treats the bot as a function with no life between calls.** A helper holding state anywhere else may not be there at the next call.
- **There is no thinking time between our turns.** A round plays 10,000 tables in under 20 minutes. The gap between two of our decisions is the other seats' decisions, usually well under a millisecond.
- **A helper needs its own CPU core to help at all.** Whether a sandbox gets more than one is unknown, and on machines running thousands of tables it is unlikely.
- **A helper that burns CPU slows the other teams' bots on the same machine.** That could be read as interfering with the platform. I would not go near it.

### What a background thread does to reply time

I ran the bot in one process and timed its replies from another, as the platform does, with 0.3 ms between requests. Python 3.10 on my machine; the test harness adds about 65 µs to every reply.

| Bot process | Typical reply | Slowest 1% | Replies over 1 ms |
|---|---|---|---|
| No background thread | 78 µs | 189 µs | 0% |
| Busy background thread, Python's default settings | 15,161 µs | 15,548 µs | 100% |
| Same, thread switching set to every 1 ms | 1,982 µs | 3,331 µs | 98% |
| Same, thread switching set to every 0.1 ms | 430 µs | 655 µs | 0.02% |
| Same, thread switching set to every 0.01 ms | 240 µs | 434 µs | 0.02% |
| Background thread working in short slices, then yielding | 16,006 µs | 70,578 µs | 93% |
| Background work in C code that releases Python's lock | 79 µs | 216 µs | 0% |

Why: Python runs only one thread at a time. A thread that wants to run waits up to 5 ms for the other to give way, and one reply needs three of those handoffs. The setting can be lowered, but the best setting I tried still adds about 160 µs to every reply, to save work that costs far less.

A helper process avoids that lock and has other costs:
- Asking it a question and waiting for the answer took 39 µs typically and 134 µs at the slow end. That is more than doing the work in place.
- Reading numbers it writes into shared memory took 0.2 µs, but 4% of reads caught a half-written update (8,486 of 200,000) without a lock.

### The jobs are too small to need it

| Job | Time |
|---|---|
| Update the opponent counters for one action | 0.2 µs |
| Pack and unpack all counters into the per-table memory | 4 µs |
| Hands left, blind level, stack in big blinds, rank at the table | 0.5 µs |
| ICM for 5 stacks, three places paid, in plain Python | 10 µs |
| ICM for 8 stacks | 41 µs |
| The bot's whole decision today (entry 7) | 28 µs typical, 86 µs at the slow end |
| Everything in entries 1 to 10 together (entry 10) | 250 to 300 µs in the worst case |

The misses that do happen are not caused by the bot's work. With every core busy, 0.12% of plain 13 µs decisions took over 1 ms, with spikes up to 7 ms. That is the operating system pausing the process, and more threads make it worse.

### The same design, built safely

Your three jobs do run at different speeds. They just don't need to run at the same time.

| Your component | Where it runs | How often |
|---|---|---|
| Classify opponents | Inside the decision call: add to counters as events arrive, kept in the 64 KB | Every action |
| What counts as normal for this field | The analysis session between rounds, from hand histories, pasted into the file as constants | Every round |
| ICM, stacks, hands left | Inside the call. ICM only when a big bet is in play. | Every decision |
| Our standing and how much risk to take | Hiếu and Huy, when choosing which version to submit | Every 20 minutes |
| The main strategy | The decision reads its tables and the results above | Every decision |

How to keep it inside the limit:
1. **Precompute before the event and during the hour.** Tables go in the file as literals.
2. **Compute at import.** Import happens once per round, before the fork, so every table shares the result. Lookup grids (ICM thresholds by stack shape, equities) can be built there. Whether import has a time limit is unknown; the upload test will show it.
3. **Update incrementally.** Add one count per event; never recompute from the start of the table.
4. **Compute only when needed and keep the answer.** ICM is needed when someone is all-in or a bet commits a large share of a stack, not on every fold.
5. **Check the clock before each optional step.** Past about 400 µs, skip to the simple rule.
6. **If something heavy is ever needed, spread it over cheap decisions.** A preflop fold uses a few microseconds of its 1,000. A short work queue that runs while budget remains gives what your parallel design wanted, with one thread and no locks.
7. **Leave the 100 ms reserve alone.** It is there for the operating-system spikes.
8. **Freeze the garbage collector at import**, as the 6th-place team did.

### Variance: catching up and protecting a lead

This mixes two things, and they have opposite answers.

**Inside a table: no.**
- The bot cannot know the standings. It has no network, its state resets every table, and opponents are anonymous. A "risk mode" could be set by hand in each submission, but it would not work, for the next reason.
- A round's score is the average of 10,000 tables. One table's points vary by about 18 (payout 50/30/20, 8 players), so the round average varies by about 0.18.
- The most extreme style possible (win the table a quarter of the time, score nothing otherwise) raises that to about 22 per table, or 0.22 for the round. So a high-variance style changes the luck in a round score by 0.04 points per table, and it costs expected points to do it, because ICM penalizes gambling.
- In trading terms: per-table luck is idiosyncratic and diversifies away over 10,000 tables. Variance can't be bought there.
- Wildcards are also chosen by score, not rank. Inside the table the bot should maximize expected points at all times.

**Across the night: yes, and this is the real lever.**
- The risk that does not diversify is whether the bot is right about the field. That is the same on all 10,000 tables.
- Example from entry 7: small bets when checked to scored +1.3 to +2.4 points per table against tight bots and −0.6 to −1 against weak ones. In round 6 (weight 6) that is +14 to −6 weighted points. At the first regional, 5th and 6th were 4.5 apart.
- So the choice of which version to submit is where variance is taken or avoided.
  - **Behind:** submit the version that bets more on a reading of the field.
  - **Ahead:** resubmit the proven version and change only what the hand histories have confirmed. The 6th-place team's one untested version put them 100th of 125 for a round.
- A rule of thumb: if the gap to 5th place is G weighted points and the rounds left carry weight W, we need to beat 5th place by G ÷ W points per table from here on.
  - After round 3 (W = 15), 6 points behind needs +0.4 per table.
  - After round 5 (W = 6), 6 points behind needs +1.0 per table. Only a bet on the field can deliver that.
- Luck alone moves a team's weighted total by about 1.7 points (one standard deviation, if every round has 10,000 tables). A lead of 3 or 4 points is not safe, and a gap that size can close without any change.
- Two timing limits: a round's hand histories arrive during the next round, and the bot is frozen when each round starts.

### What does belong in the bot: the table's own clock

The bot already works in big blinds, so the blind level is covered. It does not use **hands left before the cap**; it reads the hand number only to reset per-hand flags.

- Among tight bots, tables last 187 hands on average against a cap of 200, so most tables end at the cap and are split by ICM. The first regional used a 250-hand cap with blinds rising every 20 hands.
- A capped table is not a normal tournament near its end. In a normal one a short stack must gamble before the blinds finish it. Here the blinds still to pay are a known number, and whatever is left converts to points at the cap.
- So late in the table the reasons for chip protection in entry 2 (future threat, future blinds) shrink to nothing, and the decision becomes plain ICM on the stacks as they will stand at the cap. The last hand is a one-shot ICM game.
- The direction I expect: fewer marginal gambles in the last orbit or two, and wider steals against opponents who reason the same way. This is untested.
- It costs 0.5 µs.

### To check in the first minutes on Thursday

- How the SDK passes memory, and whether anything survives between calls.
- Whether the state includes the hand number and the cap.
- How long import may take.
- Whether a reserve exists and how the millisecond is measured.

**Open:** the value of using hands left is unmeasured; it needs the same tournament loop as entries 1 and 2. I did not test on Python 3.12 or on the event's hardware. Whether Pittsburgh's platform forks, limits import time or gives more than one core is unknown.

---

## 13. What Phil Galfond's videos teach a bot (2026-11-11)

> **Sam:** I would like you to study https://www.youtube.com/@PhilGalfond. Some of his more philosophical videos (read of the video transcripts, offer many game theory principle of poker that might be very relevant to our bot (advanced concept of range / blocker/ how to exploit sup-optimum behavior etc...). Give me a full research in a md and commit and push

**Claude:** The full research is in [galfond-research.md](galfond-research.md): 58 videos read from their captions (about 180,000 words), with a link to each, an index, a ranked build list and 12 simulator experiments. The short version:

- **Exploitation is where the money is; equilibrium is a floor.** His clearest arithmetic: against a bettor who bluffs 20% where theory says 33%, a caller who defends at the exact equilibrium rate loses 200 per 100 river bets and a caller who always folds breaks even.
- **Two formulas carry the river.** A bluff needs folds above B / (P + B). A hand that only beats bluffs needs the opponent's bluff share above B / (P + 2B). A pot-size bet gives 50% and 33%.
- **A two-street bluff needs about 67% folds,** not 50%, because the turn bet is already in.
- **Blockers are small and net.** About 1 to 2 points against about 15 for a wrong frequency estimate; a card that blocks the opponent's bluffs makes a call worse.
- **Ranges are conserved.** An opponent who skips bluffs on one street over-folds on the next; one extra statistic per seat captures it.
- **Gate every bluff** by the seat's fold rate for that street and size, by number of opponents (none at three or more), and by its call rate against big river bets (a seat that calls about 75% gets none).
- **Do not trust small samples:** 25 observations can show 72% folds when the truth is 50%. Shrink toward a prior and cap how far a read can move the baseline.
- **Bots break on bet-size mapping:** the one bot he describes treated a tenth-pot bet as a 40% bet. Test ours, and every opponent's.

It also disagrees with parts of the log: he does not randomize and says it barely matters against opponents who cannot track you (entry 10), he is pro-isolation in cash games where our tests said no (entry 4), and he would call with second pair where the bot only continues with top pair or better.

**Open:** nothing here is simulated. His numbers come from human cash games at 100 to 600 big blinds, so only the ideas and the arithmetic transfer; the 75% station figure, the blocker figure and the "about 10% confidence" rule are judgments, not measurements of bots.

---

## 14. Every variant Pittsburgh might use, and a fast "who beats us" count, now and after one more card (2026-11-11)

> **Sam:** Going back to the competition. I think we need to 1) come up with all potential variation that the team might encounter in Pittsburg (either official poker variation or quirky twist in the format). For each variation help me to come up with 3 points that the team might need to think about for that variation 2) i am thinking one important update for eval7 libarary is the fast ability to process, in probabilistic / percentile how many hands  can beat our current hand vs how many hand the current hand can beat, both currently and with one more card reveal? Perhaps some light caching can help. Perhaps in order to do this effectively we need some short cut to group card combination vs exact card combination? Thoughts. Start logging this brainstorm discussion again into the main logging

**Claude:** Both parts are below. Three things matter most:

- **eval7's "exact" function is wrong before the river.** I found this while measuring your second idea. It is right on the river only, and it ignores range weights. Anyone who calls it on the flop or turn gets wrong numbers, including the table I gave in entry 3.
- **Your grouping idea works and is exact.** Counting the opponent's hands by starting-hand class, not combo by combo, gives the same answer about 2.5 to 3 times faster: 23 µs against a top-20% range.
- **"One more card" does not fit in a decision if done in full.** The cheapest exact version I built takes about 0.75 ms. There are cheaper routes, listed below.

The script is `research/review/hand_strength.py`. All times are Python 3.10 on my machine.

### Part 1: the variants

**What the two earlier regionals tell us about the third**

- Bay Area: three hole cards; after the flop each player discards one and exposes one.
- Boston (my reading of one photo, unconfirmed): two hole cards, an ordinary board, and a second chip figure per player called FLOP-CHIPS.
- Both kept the 52-card deck, the five-card board and the normal hand ranking. `eval7` was installed, and it only scores normal high hands. So a twist that needs a different ranking (short deck, wild cards, low hands) is less likely.
- Both added **one new decision or one new piece of public information** on top of hold'em.
- The Finals use a different variant again (rule 5.2).

The likelihood labels below are my judgment from those two data points, nothing more.

**First ten minutes: seven questions that classify any twist**

| Question | What it touches in the bot |
|---|---|
| How many cards are we dealt, and how many may we use? | The starting-hand table; what we pass to `evaluate` |
| Is there a new action (discard, expose, swap, buy)? | A new decision function; the SDK's action format |
| Is the board different (count, order, two boards)? | Street logic; draw values |
| Is the ranking or the deck different? | Whether `evaluate` can be used at all |
| Are bet sizes limited or is there a second chip pool? | The all-in tables; bet sizing |
| What do we see of other players (exposed cards, showdowns)? | The opponent counters; ranges |
| How are points paid, and do stacks carry over between hands? | ICM on or off; all-in thresholds |

What survives every twist: ICM with the payout as an input (entry 1), the opponent counters (entry 4), the time discipline (entry 12), and counting hands with `evaluate` (Part 2).

**A. Hole-card twists (most likely; Bay Area was one)**

1. **Three or four hole cards, keep them all, use any.** Likelihood: medium.
   1. Hands get stronger for everyone. Top pair is a weak hand. Set thresholds by share of the range beaten, not by the hand's name.
   2. eval7's range functions only take two-card hands. Use the grouped count in Part 2 or sampling.
   3. The starting-hand table has to be rebuilt by simulation in the first ten minutes. Rank hands by equity against random hands, 8-handed.
2. **Discard one hole card (before or after the flop).** Likelihood: medium, already used once.
   1. The discard rule is a small search: for each card we could drop, compute the value of what is left and keep the best.
   2. Pass only the kept cards to `evaluate`. It takes the best five of everything it is given.
   3. After the discard, everyone holds a hand chosen to fit the flop. Ranges are stronger than two random cards; raise the bar for calling.
3. **Expose a hole card.** Likelihood: medium, already used once.
   1. Sequoia's lesson from the Bay Area: bots believe what they see. Showing a card that pairs the board made opponents fold 72% of the time. Choose the card to show for its effect, not at random.
   2. A shown card cuts that opponent's range to hands containing it. Rebuild their range from the card and count against that.
   3. Expect the field to have read the same lesson. A shown board-pairing card will be a bluff more often than on Nov 6.
4. **Omaha rule: four hole cards, must use exactly two.** Likelihood: low to medium.
   1. `evaluate` on all the cards is wrong here. The right value is the best of 60 five-card hands (6 pairs of ours × 10 triples of the board). That is 60 times the cost per hand, so count by sampling.
   2. Hands run close in equity before the flop. All-in tables from hold'em do not apply; fewer preflop all-ins.
   3. Only draws to the best possible hand are worth chasing. Second-best flushes and straights lose big pots.
5. **Swap or redraw a hole card, free or for chips.** Likelihood: medium. It fits "one new decision".
   1. Swap when the hand's expected value after a redraw beats its value now. Both come from the same counting function.
   2. A swap is public information: that player did not like their hand. Count it per seat.
   3. If it costs chips, compare the price with the gain in equity times the pot. Late in a table the price is in ICM points, not chips.

**B. Board twists**

6. **Two boards, pot split between them.** Likelihood: medium.
   1. Compute three numbers: chance to win both, one, or neither. Winning both is where the money is.
   2. Bluffs lose value because someone usually has one board. Bet for value with a strong hand on one board and a fair one on the other.
   3. Split pots mean fewer busts. All-in calls need less than in entry 1's table; recompute with half-pot outcomes.
7. **A different number of board cards or streets (a two-card flop, a sixth card, the river dealt twice).** Likelihood: low to medium.
   1. More board cards make straights and flushes common. One pair is nearly worthless by the end.
   2. The number of betting rounds changes bet sizing. To get a stack in over N rounds, size each bet for N, not for three.
   3. `evaluate` works for 5 to 9 cards (checked in entry 3). Test it on the exact card count in the first minutes.
8. **A board card shown before the first betting round.** Likelihood: low.
   1. Starting hands depend on that card. A pair matching it is three of a kind already.
   2. Build the starting-hand table as hand class × the shown card's rank and suit match. It is a quick simulation.
   3. Everyone's range is tilted toward the shown card. Flops that pair it or connect with it favor the callers.

**C. Deck and ranking twists (less likely while eval7 is the provided tool)**

9. **Short deck: 36 cards, no 2 to 5.** Likelihood: low.
   1. The ranking changes: a flush beats a full house, and A-6-7-8-9 is a straight. Wrap `evaluate`: swap the two categories and add the special straight.
   2. Equities run closer and draws hit more often. More all-ins are right.
   3. Every table built for 52 cards is wrong. Rebuild by simulation.
10. **Wild cards or a joker.** Likelihood: low.
    1. `evaluate` cannot score a wild card. Try the wild card as each of the 52 cards and keep the best value (52 calls, about 20 µs).
    2. Holding the wild card is the biggest blocker in the game. Without it, assume the strongest hands are more likely out there.
    3. Five of a kind may exist. Ask how it ranks.
11. **High-low split or a low-hand game.** Likelihood: low.
    1. A low evaluator is easy to write: five different ranks of 8 or below, compared from the top.
    2. Hands that can win both halves are worth far more than hands that can win one.
    3. Splitting the low half with another player returns a quarter of the pot. Don't put a stack in for it.

**D. Betting twists**

12. **Pot-limit, fixed-limit, or a cap on each bet.** Likelihood: medium.
    1. No preflop all-in means the jam tables are useless. Play after the flop decides the table.
    2. A caller always gets at least 2 to 1 against a pot-size bet. Defend wider than against an all-in.
    3. Protection matters more: we cannot bet enough to price out a draw, so strong but vulnerable hands lose value.
13. **Antes, a big-blind ante, a straddle, or "bomb pots" where everyone pays in and the flop comes with no betting.** Likelihood: medium.
    1. More chips in the pot before anyone acts makes steals pay more. Widen opening ranges with the size of the dead money.
    2. In a bomb pot there is no preflop information and up to 8 players see the flop. Hand strength has to be counted against several random hands, and one pair is weak.
    3. Stacks shrink faster in big blinds. Check whether the SDK reports antes; count them into pot odds.
14. **All-in or fold only.** Likelihood: low to medium. Sequoia said all-in bots stopped winning, which suggests they do not want this.
    1. The whole game is one table: jam or fold by hand, stack, position and players left. Build it under ICM.
    2. Calling ranges need more than chip odds (entry 1's table). Most of the field will call too wide early.
    3. Several players all-in at once is common. Equity against two or three ranges, not one.
15. **A second chip pool (the Boston photo's FLOP-CHIPS).** Likelihood: medium, since it may simply be repeated.
    1. Find out first whether unused pool chips count toward points. If not, they should be spent.
    2. Every player's remaining pool is public. A seat with an empty pool cannot pressure on the flop; a full one can.
    3. Treat it as a budget: spend where our equity edge is largest, and count how the field spends in the first histories.

**E. Scoring and format twists (independent of the cards)**

16. **A different payout: winner takes all, top-heavy, flat, or points by chip count.** Likelihood: medium. The payout is only announced on the day.
    1. Keep the payout as an input to the ICM function. Recompute the all-in thresholds once it is known.
    2. Winner takes all, or points by chips, makes a chip worth the same everywhere. Remove the survival adjustments and gamble more.
    3. A flat payout makes survival worth more. Tighten calls; steal more from players who tighten.
17. **Bounties for knocking a player out.** Likelihood: low to medium.
    1. Add the bounty to the pot when calling an all-in from a shorter stack. Calls get wider.
    2. Only a stack that covers the other can win a bounty. A big stack is worth more than ICM says.
    3. Our own short-stack jams get called more. Jam for value, not as a bluff.
18. **Stacks reset every hand, or heads-up matches (the home page exhibits show both).** Likelihood: low for regionals; possible for the Finals.
    1. No tournament, so no ICM. Every decision is on chips alone. The bot needs a switch for this.
    2. Stacks are deep (100 big blinds in the exhibit). Jam tables do not apply; play after the flop decides it.
    3. Heads-up ranges are far wider: open most hands on the button, defend most in the big blind.
19. **A different table size, hand cap or blind speed.** Likelihood: high for small changes. The Bay Area already differed from the published rules (250 hands, blinds every 20).
    1. Write ranges as a function of players left to act, not seat names. Then 6 or 9 seats need no change.
    2. Read the cap and the blind schedule from the starter kit and feed them to the "hands left" logic (entry 12).
    3. A shorter cap means more tables end by ICM split. The last orbits matter more.
20. **Different information: all hands shown at showdown or none, no hand histories, opponents identified or not.** Likelihood: medium.
    1. If more hands are shown, the showdown replay (entry 6) becomes the strongest read. If fewer, fall back to bet counts only.
    2. If histories are delayed or missing, the practice rounds are the only look at the field. Log our own decisions for them.
    3. Whatever is public about us is public to everyone. Check what our own histories reveal (entry 6, last section).
21. **A side bonus (for example, points for winning a pot with 7-2).** Likelihood: low.
    1. Convert the bonus to big blinds and add it to the value of bluffing with that hand.
    2. Everyone else has the same incentive. Call bluffs more often when their line fits the bonus hand.
    3. Late in a table the bonus is in ICM points, not chips. Check it is still worth a stack.

### Part 2: who beats us, now and after one more card

**What eval7 gets wrong**

I compared `py_hand_vs_range_exact` with a direct count: evaluate our hand, evaluate each hand in the opponent's range, count ahead, tied and behind. Top-20% range, 400 random deals per street.

| Street | Deals where eval7's answer is wrong | Average error | Worst |
|---|---|---|---|
| Flop | 61% | 7.9 points | 67.7 |
| Turn | 45% | 2.7 points | 73.7 |
| River | 0% | 0 | 0 |

- The cause is in its source ([equity.pyx](https://github.com/julianandrews/pyeval7/blob/master/eval7/equity.pyx)). The function expects a complete board and scores every hand as seven cards. The evaluator ([evaluate.pyx](https://github.com/julianandrews/pyeval7/blob/master/eval7/evaluate.pyx)) finds pairs as "cards minus different ranks", so with five or six cards it invents pairs.
- Both range functions also **drop the weights**. A comment in the source says so. KK against a range of 20% AA and 100% 22 on a dry river: eval7 says 0.500; the weighted answer is 0.833. A range that has been narrowed by the betting (entry 10) cannot go through them.
- `evaluate` itself is right for 5 to 9 cards. `py_hand_vs_range_monte_carlo` is right on every street, because it deals the board out to five cards first. It ignores weights too.
- Our bot does not call the faulty function. `research/review/blockers.py` (entry 10) used it on a river board, so those numbers stand.
- The errors do not lean one way that I can see, so I would not build an exploit on them. A team that uses the function on the flop is playing with noise of about 8 points.

**The count, done correctly, and your grouping shortcut**

Your shortcut: opponents' hands in the same starting-hand class (all the A-K offsuit combos, say) have the same value unless a flush is possible. A flush needs three board cards of one suit. So evaluate one hand per class and multiply by the number of live combos. When the board does have three of a suit, split each class by which of its cards are of that suit. The answer matched the combo-by-combo count on every one of 4,800 random deals.

Time for "ahead / tied / behind" on the flop (turn and river are within 30%):

| Opponent's range | Combos | Classes | Every combo | Grouped |
|---|---|---|---|---|
| Top 10% | 128 | 20 | 36 µs | 14 µs |
| Top 20% | 216 | 35 | 59 µs | 23 µs |
| Top 35% | 370 | 60 | 103 µs | 38 µs |
| Any two cards | 1,326 | 169 | 351 µs | 112 µs |

- These are typical times. The slowest 1% are 3 to 4 times higher (94 µs for the top 20%).
- It handles weighted ranges at no extra cost, which eval7's functions cannot.
- It returns three numbers. Ties matter on paired boards and when the board plays.

**One more card**

For each card that can come next, I recomputed the count. Top-20% range, our hand drawn from the top 35%, 300 random deals.

| Method | Flop to turn | Turn to river | Exact? |
|---|---|---|---|
| Every next card, every combo | 2,801 µs | 2,899 µs | yes |
| Next cards grouped exactly (same rank, suits that hold the same cards) | 1,217 µs | 1,455 µs | yes; about 44 groups of 47 |
| Next cards grouped by rank, split only when the card puts a third of its suit on the board | 750 µs | 876 µs | within 0.17 points; 19 to 24 groups |
| eval7's C function for each river card | not valid | 891 µs | yes, unweighted only |

- None of these fits beside the rest of the decision. Against any two cards the best is about 4 ms.
- Exact grouping of next cards saves almost nothing: our own two cards and the board make most suits different.
- The next card moves the number a lot: 16 points on average (standard deviation across the possible cards). So the count has to be redone on every street; it cannot be carried forward.

What the full picture looks like, against the top 20%. This replaces the table in entry 3, whose "Now" column came from the faulty function:

| Hand, board | Ahead / tied / behind now | Average after one card | Cards that help / hurt by 10+ points | Wins by the river | eval7 "exact" |
|---|---|---|---|---|---|
| A♥ Q♥ on K♥ 7♥ 2♣, nut flush draw | 40 / 6 / 54 | 56% | 15 / 6 of 47 | 65% | 33% |
| J♦ T♦ on Q♥ 9♠ 2♣, open-ended straight draw | 0 / 2 / 98 | 24% | 14 / 0 | 39% | 1% |
| 8♠ 7♠ on K♥ 7♥ 2♣, middle pair | 57 / 0 / 43 | 53% | 5 / 17 | 48% | 57% |
| K♦ 9♦ on K♥ 7♥ 2♣, top pair, weak kicker | 78 / 1 / 21 | 75% | 5 / 4 | 70% | 86% |
| A♦ K♦ on K♥ 7♥ 2♣, top pair, best kicker | 92 / 4 / 4 | 90% | 0 / 2 | 84% | 87% |
| 7♦ 7♣ on K♥ 7♥ 2♣, three of a kind | 98 / 0 / 2 | 96% | 0 / 0 | 92% | 98% |

- Entry 3's conclusion holds with smaller gaps. The nut flush draw goes from 43% now to 65% by the river; middle pair from 57% to 48%.
- The help and hurt counts are the new information. Middle pair has 5 cards that help and 17 that hurt. That is the "weak made hand" you described, as a number.
- On the turn, "one more card" is the river, so the average is plain equity. The Monte Carlo function gives it in 53 µs for 1,000 samples.

**What I would build**

| Number | How | Cost | When |
|---|---|---|---|
| Preflop strength | A table in the file, per starting-hand class and range | lookup | Always |
| Ahead / tied / behind now | The grouped count | 14 to 38 µs | First decision of each street |
| Wins by the river | eval7 Monte Carlo, 1,000 samples | 53 µs | Flop and turn, first decision |
| Cards that help / hurt | Next cards grouped by rank | 750 µs as built | Not in the first version; see below |

On caching:
- Our cards and the board do not change within a street. Store the result under (hand number, street, which range) in the per-table memory. It is four numbers. Later decisions on the same street cost nothing.
- Recompute only when the opponent's range changes, for example after a raise. That is at most once per opponent action.
- Build the class lists for each range (five or six ranges, tight to loose) at import, so the fork shares them.
- Preflop needs no computing at all.

On the help and hurt counts, three ways to make them affordable, none built yet:
1. **Only when the decision is close.** Compute them when "now" is between about 30% and 80% and the clock shows room (entry 12, rule 5).
2. **A leaner inner loop.** Each next card repeats work that could be done once per street. I estimate about 300 µs, unmeasured.
3. **A cheap proxy.** Count our own improving cards by checking only our hand's category after each next card (47 evaluations, about 20 µs), and count board-danger cards by texture. How well it tracks the true counts is unmeasured.

On twisted variants:
- With three hole cards there are 22,100 opponent hands, too many to count one by one. Sampling 200 of them takes 247 µs and is off by ±3 points.
- The same grouping should cut that to at most 455 rank classes when no flush is possible, which with three hole cards means a board with no two cards of a suit. That is an estimate; I have not built it.
- The grouping only needs `evaluate`, so it works for any variant where `evaluate` scores hands correctly (Part 1, families A, B, D and E).

**Open:**
- Nothing here is tested in the simulator; these are speed and correctness measurements only.
- The help/hurt counts are too slow as built. The three cheaper routes are unmeasured.
- Several opponents in the pot: the count is against one range. Multiplying the "ahead" shares is an approximation I have not checked.
- The three-hole-card grouping is not built.
- Python 3.12 and the event's hardware are untested.
- The variant likelihoods are judgment from two regionals.

---

## 15. Would async work, and can work be queued for when the bot is not playing? (2026-11-11)

> **Sam:** Early we discard multi processing as a possible design. Would async work? Also perhaps we can "queue" a lot of work to be done when the bot is not playing (after folding their hands and watching the opponent playing)? Thoughts?

**Claude:** Async as a way to run things at the same time: no. The queue: yes, and it is the right design, with one change. The bot cannot work while it watches, because it only runs when the platform calls it. What it can use is the unused part of its own millisecond, mostly on hands it folds. I measured all of it; the script is `research/review/latency_async.py`.

### What "async" can mean here

Python's async runs one thing at a time on one thread. It saves time only when a program is waiting on a network or a disk, and the bot waits on neither. So there are three separate questions.

1. **Async code inside our decision.** No gain, and a small cost.
2. **A background task that works while the platform waits for other seats.** It works on an idle machine and fails on a busy one. It also needs the platform's SDK to be built on async, which we do not know.
3. **Jobs that can pause and resume.** This is the useful part of async, and it is what makes the queue work. A job written as a Python generator can stop at any point when the clock says so and continue on a later call.

### The measurements

Same set-up as entry 12: one process plays the platform and times each reply over a pipe, with 0.3 ms between requests. The harness adds about 65 µs to every reply. Python 3.10, two runs; where the runs differ I give both. The background-task rows are from one run; an earlier run with smaller chunks (6 to 56 µs) missed 9.7% to 10.8% on the busy machine.

| Design | Typical reply | Replies over 1 ms, idle machine | Replies over 1 ms, every core busy | Extra work done per decision |
|---|---|---|---|---|
| Plain: answer and reply | 84 µs | 0% | 0.2% to 0.8% | none |
| Async inside each call, loop kept open | 109 µs | 0% | 0.4% to 1.2% | none |
| Async inside each call, new loop each time | 198 µs | 0% | 0.7% to 1.5% | none |
| Background task, 20 µs chunks | 84 µs | 0% | 9.9% | 294 µs idle, 158 µs busy |
| Background task, 50 µs chunks | 129 µs | 0% | 11.5% | 365 µs idle, 191 µs busy |
| Background task, 200 µs chunks | 317 µs | 0.02% | 6.5% | 578 µs idle, 245 µs busy |
| Queue inside the call, stop at 200 µs | 258 µs | 0% to 0.02% | 0.6% to 0.9% | 148 µs idle, 65 µs busy |
| Queue inside the call, stop at 400 µs | 460 µs | 0% to 0.03% | 2.0% to 2.1% | 308 µs idle, 130 µs busy |
| Queue inside the call, stop at 600 µs | 662 µs | 0% to 0.07% | 3.2% to 3.7% | 467 µs idle, 204 µs busy |
| Queue inside the call, stop at 800 µs | 862 µs | 0.4% to 0.7% | 3.0% to 3.6% | 629 µs idle, 273 µs busy |

The queue rows run queued work on 3 of every 4 decisions, standing in for the hands we fold.

What the table says:
- **Async inside the call costs 25 to 115 µs and buys nothing.**
- **The background task is free on an idle machine and misses about 10% of replies on a busy one.** A process that never rests gets paused by the operating system more often, and the request waits. Entry 7 measured 10% missed decisions at −0.7 to −1.5 points per table. The event machines run thousands of tables at once, so "busy" is the case to plan for.
- **The queue inside the call is predictable.** The reply takes the budget plus the harness time. On a busy machine a longer call is more exposed to pauses: about 2% of replies over 1 ms at a 400 µs stop, against under 1% for the plain bot.
- My "every core busy" test is harsh (20 busy processes on 20 cores, plus the two test processes). The real machine is unknown.

### Why the bot cannot work while it watches

- The bot is code that runs when the platform calls it and stops when it returns. Between calls it has no processor time.
- At the first regional, memory was a byte string passed in and out on each decision (entry 12). That points to plain function calls, not a process with a life of its own.
- A round plays 10,000 tables in under 20 minutes. The time other seats take is well under a millisecond per decision.
- A helper that keeps running outside our calls would be using the machine during other teams' turns. Rule 6.1 allows disqualification for interfering with the platform.
- One thing could change this: if the SDK calls the bot for every event at the table, including hands it has folded, each of those calls is time we can use. Whether it does, and whether those calls are timed, is unknown.

### The queue that does work

After the bot has its answer, it keeps working on queued jobs until a clock check says stop, then replies.

How much time that gives per table:
- Tables last about 187 hands. The bot folds before the flop on roughly 70% to 78% of them, and that decision takes a few microseconds.
- At a 400 µs stop: about 140 folds × 370 µs = **about 50 ms per table.** At 200 µs: about 24 ms.
- For scale, the whole bot today uses about 28 µs per decision, and the 100 ms reserve is left alone.

What is worth queuing: work whose inputs are already known and whose result is needed later.

| Job | Size | Needed when |
|---|---|---|
| Replay a revealed hand through our own logic (entry 6) | about 30 µs per revealed decision | Next time we face that seat |
| Re-estimate one seat's range from its counters | small | Next time we face that seat |
| Our 169 starting hands against one seat's estimated range | about 9 ms (169 × 53 µs), so about 25 folds | Next time that seat opens or calls |
| ICM thresholds for the current stacks (entry 1) | 41 µs for 8 stacks | When someone is all-in |
| A table of all-in thresholds by stack shape | tens of ms, once | All night |

What cannot be queued: anything that depends on cards not yet dealt. The help/hurt counts in entry 14 (750 µs) are needed on the street they describe, so the queue does not rescue them.

Rules for building it:
1. **Answer first, then work.** The action is ready before any queued job starts.
2. **Queue only on decisions where our answer is fold or check.** A timeout is played as a fold, or a check where possible (rule 3.7), so a late reply there plays the same action.
3. **Stop at about 400 µs to start with.** Lower it if the practice rounds show late replies.
4. **Small jobs, each checked against the clock.** A job is a generator that yields every 20 to 50 µs.
5. **Jobs must be restartable from data.** A generator cannot be saved into the 64 KB byte string. If only the bytes survive between calls, keep a list of pending jobs and their progress there.
6. **Never let the queue hold something a decision needs.** If the result is not ready, the decision uses the simple rule.

### To check in the first minutes on Thursday

- Is there a call for table events when we are not acting, and is it timed?
- Do module-level variables survive between calls within a table, or only the byte string?
- When a reply is late, is the returned memory kept or thrown away?
- How is the reserve charged: does every microsecond over 1 ms come out of the 100 ms?
- Is the SDK synchronous or async? If it is async, do not start background tasks; the busy-machine row above is why.

**Open:**
- None of the queued jobs is built, so their edge is unmeasured. The queue only moves work; whether the work is worth points is entries 4, 6 and 10.
- The busy-machine figures vary between runs and my load test is harsher than a real server is likely to be.
- Python 3.12 and the event's hardware are untested.
- The fold share and hands per table come from our simulator and the first regional, not Pittsburgh.

---

## 16. The work queue as a core design (2026-11-11)

> **Sam:** That "queue that works" is a great idea. We should highlight it as a core design since it would work for any format

**Claude:** Agreed. I added a "Core design" section at the top of this log with the queue first, built the queue as a small module, and ran it with a real job. It holds up. It is format-independent for a specific reason, and it has three limits worth knowing.

### Why it works in any format

The queue depends on how the bot is called, not on what the cards mean:
- there is a time limit per decision, and most decisions use a small part of it;
- a late reply is played as a fold or a check;
- something survives between calls (at the first regional, a byte string of up to 64 KB).

None of that changes with three hole cards, two boards or a second chip pool. What changes is the list of jobs.

### The module

`research/bot/work_queue.py`, about 80 lines of plain Python including comments. Inside the decision function:

```python
t0 = time.perf_counter()          # first line of the call
q.load(blob)                      # if only bytes survive between calls
action = decide(...)              # the answer comes first, always
q.run(t0, passive=action in ("fold", "check"))
blob = q.dump()
return action
```

- A job is a name, its arguments and its progress, all plain data. A handler does one slice of 20 to 70 µs and reports whether it is finished.
- `q.add(key, name, args)` queues a job; `q.get(key)` returns its result, or nothing until the job has finished.
- A job that raises an error is dropped. It cannot break a decision.
- The team may have to rewrite this at the event. The six rules in entry 15 and the snippet above are the specification; it is small enough to rebuild in a few minutes.

### Measured with a real job

The job: the chance of winning for each of our 169 starting hands against one seat's estimated range (eval7 Monte Carlo, 1,000 samples each). In one go it takes **12.1 ms**, twelve times the limit. I queued it for all seven opponents and let 75% of decisions be folds or checks. Script: `research/review/work_queue_demo.py`.

| Stop | First seat's table ready after | All seven seats after | Slowest 1% of fold/check replies |
|---|---|---|---|
| 200 µs | 76 decisions | 537 decisions | 286 µs |
| 400 µs | 40 decisions | 295 decisions | 469 to 513 µs |
| 600 µs | 24 decisions | 196 decisions | 679 µs |

- While jobs are waiting, a fold or check reply takes the stop plus about 30 µs (429 µs typical at the 400 µs stop). Once the queue is empty it is back to 32 µs.

- Decisions that are not a fold or check were never slowed: 32 µs typical, 75 µs at the slow end.
- A reply overshoots the stop by at most one slice. The worst single reply at the 400 µs stop was 748 µs. So the stop plus the largest slice must stay well under 1 ms.
- Packing the queue and its results into bytes takes 8 µs, and the state for seven finished tables is 6 KB of the 64 KB.
- With only half of decisions as folds or checks, the first table is ready after 67 decisions instead of 40.
- The result is sensible: against one seat, AA 83%, KK 74%, QQ 66% at the top; 72 offsuit 22% at the bottom.
- Checks that passed: no work on a real decision; a broken job is dropped; an unfinished job shows no result; a job resumes after being packed into bytes.

By my estimate a table has roughly 250 decisions of ours (not measured), so seven full tables at 1,000 samples just about fit in one table at the 400 µs stop. In practice use fewer samples (300 is three times faster) or queue only the seats that keep entering pots.

### Three limits

1. **It moves work; it does not create value.** A queued job is worth points only if the decision that reads its result gets better. None of the jobs has been tested for edge yet.
2. **The budget shrinks where folds are rare.** Heads-up, or pots where everyone pays in and sees a flop, leave fewer cheap decisions. In those formats a "check" decision is the main source of spare time.
3. **A late reply may lose the saved state.** If the platform discards the returned memory when a reply is late, that call's counter updates are lost with it. That is why the stop sits at 400 µs and not 900. It is on the Thursday checklist in entry 15.

### Jobs to queue first, in order

1. Replay revealed hands through our own logic to tag each seat (entry 6): small, and the read is the strongest we get.
2. Our starting hands against each active seat's range (measured above): improves steals, calls and re-raises against that seat.
3. All-in thresholds by ICM for the current stacks (entry 1): 41 µs, ready before anyone is all-in.

**Open:**
- No job's edge is measured; that needs the tournament simulator.
- The stop value should be set from the practice rounds: start at 400 µs and lower it if replies come back late.
- Whether module-level state survives between calls decides whether `load` and `dump` are needed on every call (8 µs each way either way).
- Python 3.12 and the event's hardware are untested.

---

## 17. Using the whole millisecond, and spending the time bank late in the table (2026-11-11)

> **Sam:** The gist that we should try to use the 1ms time alloted for us as long as possible. I think there is a 100 (was it 250) ms time bank that we should be careful not to unneccesarily tap into in this design? I think as the table progress we should also try to utilize this time bank as much as possible (i.e the bot should try to think longer as the table gets nearer to the end and highly critical phase?)

**Claude:** The reserve is 100 ms per table; 250 was the hand cap at the first regional. Both of your points are right, with a number attached to each. "As long as possible" stops at about 600 µs of our own time, because the platform's clock runs longer than ours and the cost jumps beyond that. And the bank should be spent late, on a few big close decisions, because that is when its insurance value is gone. I measured the drain and built a small ledger for it.

One caution first. The reserve is known from one source, the 6th-place team's write-up of the Bay Area regional. The official rules do not mention it. If Pittsburgh has none, the queue still works and the rest of this entry does not apply.

### How far the millisecond can be pushed

I played "tables" of 300 decisions, with the queue running on 3 of every 4, and added up every microsecond a reply took beyond 1 ms. That total is what would come out of the reserve. 40 tables per row; script `research/review/latency_bank.py`.

| Bot | Late replies, idle machine | Bank used per table, idle | Late replies, every core busy | Bank used per table, busy: average | Worst table, busy |
|---|---|---|---|---|---|
| Plain, no queue | 0% | 0 ms | 1.0% | 7.6 ms | 82 ms |
| Queue, stop at 400 µs | 0.01% | 0.01 ms | 1.9% | 12.4 ms | 104 ms |
| Queue, stop at 600 µs | 0% | 0 ms | 2.7% | 12.9 ms | 100 ms |
| Queue, stop at 800 µs | 1.2% | 0.2 ms | 2.4% | 5.4 ms | 19 ms |
| Queue, stop at 900 µs | 17.8% | 2.1 ms | 6.7% | 14.8 ms | 112 ms |
| Queue, stop at 950 µs | 74.9% | 9.3 ms | 26.5% | 16.7 ms | 135 ms |

What it says:
- **There is a cliff between 800 and 900 µs.** The platform's clock includes the time to hand the request over and take the reply back, which the bot cannot see. In my harness that is about 65 µs. Stop at 950 µs of our own time and three replies in four are late.
- **Up to 600 µs the queue costs nothing on an idle machine.** Going from 400 to 600 gives half as much queue time again. From 600 to 800 gives a third more and starts to show late replies.
- **On a busy machine the pauses come in bursts, and they are not ours.** The plain bot, with no queue at all, lost 82 ms of a 100 ms bank on its worst table. The queue adds about 5 ms to the average. The busy rows vary a lot between runs (the 800 µs row looks better than 400, which is noise).
- So the reserve is not spare time. It is insurance against pauses we do not cause. My busy test is harsh (every core loaded); the real machines are unknown.

The stop I would use: **400 µs to begin, 600 µs once the practice rounds show no late replies.** The gain beyond that is small and the cliff is close.

### Why the bank should be spent late

- The bank resets every table. Whatever is left at the last hand is thrown away.
- Early in a table it has to cover every pause that might still come. With a few hundred decisions ahead that could be most of it.
- Each hand played leaves fewer decisions to insure. So the amount that is safe to spend grows through the table, and on the last hand almost all of what remains is free.
- This is separate from decisions being more important late. That is also true (the blinds are bigger and the finishing order is being settled), but the trigger should be the size of the decision, not the hand number alone.

### What a longer think buys

These are the calculations that do not fit in 1 ms and cannot be queued, because they depend on the cards in front of us (entry 14).

| Calculation | Time | Against the 1 ms version |
|---|---|---|
| Cards that help or hurt on the next street, top-20% range | 0.75 ms | Not available at all in 1 ms |
| The same against any two cards | 3.9 ms | Not available |
| Chance of winning by the river, 20,000 samples | about 1.1 ms | Error ±0.3 points against ±1.3 at 1,000 |
| An all-in call under ICM: equity against a weighted range, then ICM for each outcome | about 2 ms (estimate, not built) | The 1 ms version uses a fixed range and a threshold table |

Entry 1 showed the equity needed to call an all-in moving between 52% and 73% with the stacks. An error of 3 points decides close calls, and those calls are for a whole stack.

How many the bank pays for: 100 ms less a 40 ms floor leaves 60 ms. That is 30 thinks of 2 ms in a table, far more than the number of large close decisions in its last quarter.

### The ledger

The bot cannot see the platform's clock, so it keeps its own count. Code: `research/bot/time_bank.py`, checks included.

- **Charge every call.** Time taken, plus a margin of 150 µs for what the platform adds, less 1 ms. Anything positive comes off the estimate. Pauses that land inside our call are charged too; pauses outside it are invisible, which is why there is a floor.
- **No release before hand 150 of 200.** Until then the bank is never spent on purpose.
- **A floor that shrinks.** 40 ms is held back at hand 150, falling in a straight line to 5 ms on the last hand.
- **Only for critical decisions.** Facing an all-in or a bet for a third of our stack or more, and the simple rule's answer is close. A decision the simple rule answers clearly gains nothing from more time.
- **A cap per decision** (5 ms) and a share of the surplus per expected think (10), so one decision cannot empty it.
- **If the bank is already low, no release.** On a table where pauses took 70 ms, the ledger grants nothing at hand 160 and 2.5 ms on the last hand.
- The state is 12 bytes in the per-table memory.

All of these values are starting points, not measurements.

### Three things that could make this wrong

1. **The upload test has no reserve.** At the first regional it played 20 heads-up hands and rejected a bot that failed more than 10% of decisions. A release that starts at hand 150 never fires in a 20-hand test. Keep it that way; do not tie the release to the number of players left, which would fire at once heads-up.
2. **There may be a hard cap on one decision.** A 5 ms think is only safe if the platform allows it. Unknown.
3. **A late reply may lose the saved memory** (entry 16). A long think is a late reply by design. If the platform discards the returned bytes, the think still plays its action but that call's updates are lost.

### How to find out in a practice round

Practice rounds do not count. Submit a probe for one:
- On a fixed hand late in the table, sleep 3 ms before a normal action, then on later hands 10 ms and 30 ms.
- Use an action that is easy to find in the hand history, such as a raise to an unusual size.
- The history then shows whether each action was played or turned into a fold, and whether the bot's memory survived.
- Read whatever the SDK or the history reports about time used.

That settles in 20 minutes whether a reserve exists, how it is charged, and whether one decision has a cap.

### To check on Thursday, added to entry 15's list

- Is there a reserve, how big, per table or per round?
- Is it charged by the microsecond over 1 ms?
- Is there a cap on a single decision?
- Does the starter kit's local simulator enforce the same timing as the platform?

**Open:**
- The value of a longer think is unmeasured. It needs the tournament simulator with the two versions of the all-in decision.
- All ledger values (floor, release hand, cap, margin) are untested starting points.
- The 300 decisions per table is an estimate.
- The busy-machine figures are from a harsh test and vary between runs.
- Python 3.12 and the event's hardware are untested.

---

## 18. Using the rules as part of the game: what to test early, and why early (2026-11-11)

> **Sam:** What are some ideas that we can exploit the official rule and regulation as part of the meta game? I think the team should try to test them out as much as possible during practice run (and perhaps some of it in the first round) to confirm our hypothesis + making adjustment (because the cost of doing so is low then) so that we can have real edge in subsequent rounds with much higher weights?

**Claude:** Yes, and the scoring rule makes the case for you in numbers: a test in round 1 costs about a fifth of the same test in round 3. Below are the arithmetic, a way to run a controlled test inside a single round, fourteen rule-based ideas each with the test that confirms it, and the lines not to cross.

Sources: section numbers such as (4.2) are the Official Rules. "First regional" means the 6th-place team's write-up of the Bay Area event; Pittsburgh may differ on any of those points.

### Why early: the price of a test, round by round

Three rules set the price:
- the final score is 1·T1 + 2·T2 + ... + 6·T6 (4.7), so the six rounds carry 21 weight points;
- the active bot is frozen when a round starts (4.2);
- at the first regional a round's hand histories arrived during the next round. So what round k teaches is first used in round k+2.

Say a test costs c points per table in the round where it runs, and its lesson is worth g points per table in every round that can use it.

| Test runs in | It costs | Rounds that can use the lesson | Their weight | Worth it when g is above |
|---|---|---|---|---|
| A practice round | nothing | depends on when its history arrives | up to 20 | anything |
| T1 | 1 × c | T3 to T6 | 18 | c ÷ 18 |
| T2 | 2 × c | T4 to T6 | 15 | c ÷ 7.5 |
| T3 | 3 × c | T5 and T6 | 11 | c ÷ 3.7 |
| T4 | 4 × c | T6 | 6 | c ÷ 1.5 |
| T5 or T6 | 5 or 6 × c | none | 0 | never |

- A test that costs a full point per table in T1 pays for itself if the lesson is worth 0.06 per table afterwards.
- The same test in T3 needs 0.27, and in T4 it needs 0.67.
- So: test in the practice rounds, T1 and T2. Make only confirmed changes for T3 and T4. Change nothing unproven for T5 and T6, which carry 11 of the 21 points.
- Running a test on half the tables halves its cost (next section).

### A controlled test inside one round

A round is 10,000 tables with the same bot, and the bot starts fresh at each table (3.8). So the bot can play setting A on some tables and setting B on others. Both settings then face the same field in the same round, which a comparison between rounds never gives.

How to build it:
- **Pick the setting from something the hand history records,** so the tables can be sorted afterwards. Our seat number plus our first hole cards works. Or let the setting show itself, such as two different bet sizes.
- **Do not use a random generator made at import.** The platform imports the bot once and forks a copy per table. I tested what happens to randomness after a fork (`research/review/fork_random.py`): Python's own `random.random()` differs per table, but a generator the bot creates itself gives the same numbers on every table, and so does eval7's Monte Carlo. A test split by such a generator puts every table in the same group.

What it can and cannot measure:

| Measured | Accuracy with 5,000 tables per setting |
|---|---|
| Points per table, A against B | ±0.36 (one table varies by about 18 points) |
| How often the field folds to a given bet, 2,000 examples per setting | ±1.1 percentage points |

- Points are too noisy to settle a small difference in one round. A gap under about 0.7 points per table cannot be told from luck.
- The field's responses are precise. Fold rates by bet size, call rates against all-ins and re-raise rates go straight into the formulas in entry 13 (a bluff needs folds above B ÷ (P + B)).
- So design tests to measure what the field does, and compute the best setting from that.

### Fourteen ideas, each with its test

**Scoring and schedule**

| # | Rule | Idea | Test, in practice rounds or T1 | If confirmed |
|---|---|---|---|---|
| 1 | Weights 1 to 6 (4.7) | Treat T1 and T2 as paid research | The table above | Explore early, lock late |
| 2 | Bot starts fresh each table (3.8) | Split tables between settings inside a round | Check the split is even in the first history | Run one test per early round |
| 3 | One submission every 5 minutes; the latest accepted is active; frozen at round start (3.5, 4.2) | About three submissions fit between rounds. Keep a proven bot active at all times | Time the upload test. See what stays active when an upload is rejected | Submit the candidate early in the gap, never in the last 5 minutes |
| 4 | T1 starts when the build ends (4.1) | A team with no accepted bot at that moment scores nothing in T1 | Upload a minimal working bot in the first 15 minutes of the build | There is always something active |
| 5 | Wildcards go by score across regionals (5.1) | Every point counts even outside the top 5 | none needed | Never trade expected points for a shot at rank |

**The platform**

| # | Rule | Idea | Test | If confirmed |
|---|---|---|---|---|
| 6 | A timeout or an error is played as a fold, or a check where possible (3.7) | A bug becomes a fold, not a disqualification. Wrap the whole decision so any error returns the simple rule's action | Make the bot raise an error on one hand in a practice round and read the history | Every feature can be added behind the wrapper |
| 7 | 1 ms per decision; a reserve at the first regional | The queue and the time bank (entries 15 to 17) | The probe in entry 17: 3, 10 and 30 ms on fixed late hands | Set the stop and the release |
| 8 | Files up to 100 MB (3.7) | Large precomputed tables are allowed. A laptop can compute them during the hour while the coding continues | Upload a bot with a 20 MB table. Time the upload and the import | Equity tables for the new variant, built on every core we have |
| 9 | Per-table memory; import once, then fork (first regional) | Compute shared tables at import, keep per-table state small | Does anything outside the byte string survive between calls? | Decides how the queue saves its jobs |
| 10 | The upload test: 20 heads-up hands, rejected above 10% failures (first regional) | Most bots are only ever tested heads-up by this. Ours must not crash with 2 players or with 8 | Run both locally before every upload | No rejected upload inside a gap |

**The field**

| # | Rule | Idea | Test | If confirmed |
|---|---|---|---|---|
| 11 | Empty seats are filled with copies of submitted bots (4.3); errors become folds (3.7) | Early rounds have seats that only fold or check. Stealing from them was worth about 1 point per table in our tests | Count seats in the first histories that never put chips in by choice | Widen steals fully against a seat that has folded every hand so far |
| 12 | Opponents are anonymous and seats are random (3.8, 4.3) | Nobody can track us from table to table, and we are one team in about 150. What we show in practice rounds barely changes what the field sees | none needed | Do not hold back in practice rounds. Test everything |
| 13 | Histories arrive one round late for everyone (first regional) | The field moves in a known direction with a known delay. At the first regional re-raises rose from 6.9% to 12.3% and folding to flop bets rose through the night. Aim at where the field will be two rounds on, not where it was | Measure both rates in each history and compare with the first regional's path | Bluff more as folding rises; trap and call lighter as re-raising rises |
| 14 | A table ends at the hand cap and the remaining points are split by ICM (4.4, 4.5) | The last orbits are a different game (entry 12). Bots that ignore the cap play them as usual | In the histories, compare the field's last 10 hands with its middle hands | Steal wider at the end if the field does not adjust |

One more for idea 13: teams in Pittsburgh may have read the same public write-up. If so, they start where the Bay Area ended, with more folding to flop bets and more re-raises from the first round. The first practice history answers that.

### Free information: ask a Gamemaster

Asking is allowed and costs nothing. Ask at the start:
- Is there a time reserve per table, and how is it charged?
- Is there a cap on a single decision?
- What survives between calls: only the memory the SDK passes, or the whole process?
- When do hand histories arrive, and do practice rounds produce them?
- What happens to the active bot when an upload is rejected?
- If two players go out on the same hand, who gets the higher place?
- May a copy of our own bot sit at our table?

Rule 6.3 says a dispute must be raised before the next round starts. One of the two should look at each round's result as it lands, so that a platform fault is raised in time.

### Lines not to cross

Rule 6.1 allows disqualification, even after results, for collusion, copying code, interfering with the platform, abusing the submission endpoint, or malicious code. So:
- **No recognizing our own copies.** If a copy of our bot can sit at our table, playing softly against it or passing it chips is collusion. The bot must treat every seat the same.
- **No signals to another team's bot,** by bet sizes or any other channel.
- **No background work outside our own calls,** and nothing that loads the machine (entries 12 and 15).
- **No looking around the sandbox:** no reading files that are not ours, no network attempts (3.6).
- **No scripted or rapid uploads.** One submission every 5 minutes, by hand.
- **The probes are slow replies and a deliberate error in practice rounds only.** If in doubt, ask a Gamemaster before running one.
- Rule 6.4 still applies: nothing from the event goes public before it ends.

### A plan for the night

| When | What |
|---|---|
| Build, first 15 minutes | Read the variant with the seven questions in entry 14. Upload a minimal bot that passes the test. Ask the Gamemaster questions |
| Build, rest | The real bot behind the error wrapper. Tables computed on the laptop in parallel |
| Practice rounds | The timing probe, the deliberate error, the memory check, the large-file upload |
| T1 (weight 1) | The real bot, with tables split between two bet sizes when checked to |
| T2 (weight 2) | A second split, chosen from what the practice history showed. Histories from T1 arrive: read fold rates, re-raise rates, folding seats |
| T3 and T4 (weights 3 and 4) | Only changes the histories have confirmed. No new split after T3 |
| T5 and T6 (weights 5 and 6) | The proven bot. Change only to fix a fault |

**Open:**
- The one-round delay for histories, the practice rounds, the reserve and the upload test are all from the first regional. Each needs confirming on the night.
- Whether practice rounds produce histories, and how fast, decides how much they are worth.
- The size of each idea's edge is unmeasured, except stealing from folding seats (about +1 point per table in our simulator).
- The split test relies on the history showing our cards and seat. If it does not, use bet sizes that identify the setting.

---

## 19. Can we read an A/B/C test from our own results, without the hand histories? (2026-11-11)

> **Sam:** Hang on, we can actually do some A B testing within the same round? So we know exactly how our A/B/C setting strategies performed based on our own pl? (no need hand history?)

**Claude:** Yes to the test inside one round. No to reading it without a per-table record, and "exactly" is too strong. The bot can run three settings at once, but it has no way to tell us how each one did. We need one line per table saying which setting it played and what it scored.

### Why the round score alone is not enough

- The platform reports one number per round: our average points over all tables. If a third of the tables played A, a third B and a third C, that number is the blend of the three.
- The bot cannot report anything itself. It has no network (3.6) and its state is wiped at each table (3.8), so it cannot add up results across tables or send them out.
- So the split has to be rebuilt afterwards from a record that shows, for each table, the setting and the result.

### What record is enough

It does not have to be a study of the hands. Per table we need two things:

| Needed | Where it could come from |
|---|---|
| Which setting the table played | Something the record shows and the bot can also see: our seat number, our first hole cards, or a table number if the SDK gives one |
| What we scored at that table | Our finishing place or points, or our final stack |

- At the first regional the hand histories held stacks before and after each hand, every seat's point equity, and our own cards. That is enough. Adding up points by setting is a script of about 20 lines, and it should be written before the event.
- If the platform shows a per-table result list, that is enough too, as long as the setting is keyed to something in that list.
- If neither exists, the only fallback is to submit A for one practice round and B for the next and compare the two scores. That mixes the settings with any change in the field between the two rounds.

### How exact it is

One table's score varies by about 18 points, so luck does not wash out as fast as 10,000 tables suggests.

| Split | Tables per setting | Accuracy of the difference between two settings |
|---|---|---|
| A / B | 5,000 | ±0.36 points per table |
| A / B / C | 3,333 | ±0.44 |
| A / B / C / D | 2,500 | ±0.51 |

- Treat a gap as real only when it is about twice that: 0.7 points with two settings, 0.9 with three.
- For scale, 5th and 6th place at the first regional were 4.5 weighted points apart over the whole night, which is about 0.2 points per table. Most real differences between settings are smaller than one round can show by points.
- That is why entry 18 says to measure the field's responses as well. How often the field folds to each bet size is accurate to about ±1 percentage point from the same tables, and the best setting can be computed from it.

### Could the bot learn from its own results during a table?

That is the one version that needs no record at all: the bot tries settings hand by hand and keeps the one that wins more chips. Hiếu already tested it (`research/bot/bandit_bot.py`), and the research log's finding is that it captures almost nothing, because one hand's chip result is too noisy and a table has at most 200 hands. What the bot can learn inside a table is how each seat responds, which is the opponent counters in entry 4, not which of our settings is best.

### So the plan from entry 18 stands, with two additions

- In the first minutes, find out what per-table record exists and when it arrives. That decides whether split tests are possible at all.
- Have the tally script ready: read the record, sort tables by setting, print points per table and the field's fold rates for each.

**Open:**
- What record Pittsburgh provides, and when, is unknown.
- Whether the SDK gives the bot a table number is unknown. Seat and hole cards are the fallback key.

---

## 20. Where our conclusions conflict with modern poker theory (2026-11-11)

> **Sam:** Some of the conclusion we have their might be contradictory with modern poker theory. Thoughts?
>
> **Sam:** For example calling the flop with less than top pair is suboptimal is way too simplistics? How about raising? How about straight flush draw? Straight draw with a pair?
>
> **Sam:** Or flush draw wiht 2 over cards? Sometimes we might raise, sometimes we should call? Some probabilistic answer would be nice?

**Claude:** You're right, and the example you picked is the worst one. The "top pair or better" rule folds 72% of the time to any bet, where theory allows 25% to 50%. Your hands (straight flush draw, a pair with a straight draw, a flush draw with two overcards) are all hands the rule folds and theory raises. Below: why the conflict exists, the numbers, a way to choose between raising and calling with a probability, the other conflicts, and the ones that are justified.

Scripts: `research/review/fold_rule_vs_theory.py` and `research/review/draws_and_raises.py`.

### Why the conflict exists

Most of the playing rules in this log came from tests against Hiếu's test opponents. Those opponents bet when they have a hand and do not read us. A rule tuned there is the best reply to them, not a sound default. Theory is the opposite: it is the play that cannot be beaten whoever sits down. When the two disagree, the rule is only right while the field looks like the test opponents.

### The top-pair rule, in numbers

Our hand from a top-35% opening range, 4,000 random flops:
- top pair or better: 27.9% of the time;
- a flush draw or open-ended straight draw without it: another 6.8%;
- **so the rule folds 72% of the time to any bet, whatever its size.** The 6th-place team used the same rule, folded 73%, and their opponents answered by betting 90% of the time when checked to.

| Bet | Folds theory allows before a bluff with any two cards profits | The rule folds | What a pure bluff earns against us, per bet |
|---|---|---|---|
| A third of the pot | 25% | 72% | 0.63 pots |
| Half the pot | 33% | 72% | 0.58 pots |
| Two thirds | 40% | 72% | 0.54 pots |
| The pot | 50% | 72% | 0.44 pots |

How many of our hands have the chance of winning that pot odds ask for. "After discounts" takes off two things theory also counts: ICM asks for about 6 points more (entry 1), and a hand out of position collects about 82% of its chance (the 6th-place team's figure).

| Bet | Chance needed | He bets nearly everything | He bets only his top 10% |
|---|---|---|---|
| A third of the pot | 20% | 96% of hands qualify (76% after discounts) | 78% (56%) |
| Half the pot | 25% | 90% (64%) | 68% (47%) |
| Two thirds | 29% | 82% (56%) | 61% (41%) |
| The pot | 33% | 72% (45%) | 54% (33%) |

- The rule continues with 28%. Even against a bettor who only has strong hands, and after both discounts, pot odds say 33% to 56%.
- The hands the rule folds win 39% of the time against the wide bettor and 29% against the strong one.
- **Why Hiếu's test said looser calls cost 5 points per table:** his opponents bet strong hands and keep betting. A call on the flop there is followed by bigger bets on the turn and river, which this table does not count. Against that field the rule is right.
- **Where the rule is right in the real field:** the river. Sequoia's own lesson was "nobody bluffs the river". Against a range with no bluffs, folding everything that only beats a bluff is correct.
- **Where it is wrong:** the flop, against a field that bets most of the time when checked to.

So the rule has to depend on the street, the size of the bet, and how often that seat bets. It depends on none of them today.

### A hand is two numbers, not a name

The useful pair: our chance of winning against **the hands he bets with**, and against **the hands that continue if we raise**. A raise folds out his weak hands, so what is left is his strong ones. Here he bets the top 35% and continues with the top 10%.

| Hand, flop | Wins against his bets | Wins against what continues | It keeps |
|---|---|---|---|
| 8♥ 7♥ on 9♥ 6♥ 2♣, straight flush draw | 62% | 61% | all of it |
| 8♠ 7♠ on 9♦ 8♥ 6♣, pair with an open-ended straight draw | 67% | 67% | all of it |
| J♥ T♥ on J♣ 9♥ 4♥, top pair with a flush draw | 79% | 72% | most |
| A♥ K♥ on Q♥ 7♥ 2♣, nut flush draw with two overcards | 69% | 60% | most |
| A♥ Q♥ on K♥ 7♥ 2♣, nut flush draw with one overcard | 67% | 57% | most |
| 7♥ 6♥ on K♥ 7♣ 2♥, middle pair with a flush draw | 70% | 59% | most |
| K♦ 9♦ on K♥ 7♥ 2♣, top pair, weak kicker | 74% | 63% | most |
| 6♥ 5♥ on K♥ 9♥ 2♣, small flush draw | 44% | 41% | most, from a low start |
| J♦ T♦ on Q♥ 9♠ 2♣, open-ended straight draw | 43% | 36% | some |
| 8♠ 7♠ on K♥ 7♥ 2♣, middle pair and nothing else | 54% | 37% | little |
| A♦ J♦ on K♥ Q♠ 4♣, gutshot with one overcard | 47% | 30% | little |

This is the theory behind your examples:
- **Combination draws are favourites even against strong hands.** The straight flush draw wins 61% against his top 10%. Raising it is a raise for value. The rule folds it.
- **A draw's chance does not depend much on what he holds,** because it wins by making a hand that beats almost everything. A weak pair's chance depends entirely on what he holds: middle pair is ahead of his bluffs and behind everything that calls a raise.
- So the three plays sort themselves:
  - **Raise** hands that keep their chance when called. A raise wins the pot when he folds and is still fine when he doesn't.
  - **Call** hands that beat what he bets and lose to what continues: middle pair, top pair with a weak kicker, ace-high. A raise would fold out exactly the hands they beat. Call if the price is right, and expect to fold to a second big bet.
  - **Fold** hands that do neither.

### Raise or call, as a probability

Against a half-pot bet, raising to three times the bet. "Folds needed" is how often he must fold for the raise to beat the call. I used cautious values: 85% of our chance collected, and each chip lost counted as 1.25 chips as a rough stand-in for ICM.

| Hand | Value of calling, in pots | Value of raising when he calls | Folds needed |
|---|---|---|---|
| Pair with an open-ended straight draw | +0.59 | +0.61 | 0% |
| Top pair with a flush draw | +0.80 | +0.79 | 2% |
| Straight flush draw | +0.49 | +0.40 | 9% |
| Nut flush draw with two overcards | +0.63 | +0.36 | 24% |
| Middle pair with a flush draw | +0.64 | +0.34 | 26% |
| Nut flush draw with one overcard | +0.58 | +0.24 | 27% |
| Small flush draw | +0.16 | −0.35 | 28% |
| Open-ended straight draw | +0.16 to +0.19 | −0.53 to −0.60 | 34% to 38% |
| Middle pair and nothing else | +0.34 | −0.49 | 42% |
| Gutshot with one overcard | +0.23 | −0.78 | 44% |

Your "sometimes raise, sometimes call" has two possible sources, and only one applies to us.
- **Mixing so that nobody can read us.** That is what theory's mixed strategies are for. Nobody tracks us from table to table, so it buys little here (entries 10 and 13).
- **Mixing because we do not know how often this seat folds to a raise.** That is our real uncertainty, and it gives a rule: hold a belief about the seat's fold rate (the field's average, pulled by what the seat has done), draw one value from that belief, and raise if it is above the hand's "folds needed".

What that rule does, starting from a field that folds 45% to raises (a placeholder until the first history gives the real figure):

| Folds needed | Nothing seen from this seat | It folded 0 of 3 raises | It folded 2 of 3 | It folded 5 of 6 |
|---|---|---|---|---|
| 15% (combination draws) | raise 98% | 91% | 100% | 100% |
| 30% (nut flush draws, small flush draws) | raise 80% | 54% | 92% | 99% |
| 45% (middle pair, gutshots) | raise 49% | 19% | 65% | 90% |
| 60% | raise 19% | 3% | 27% | 57% |

- Combination draws get raised nearly always. Nut flush draws are raised most of the time and called the rest. Weak pairs are mostly called and become raises only against a seat that keeps folding.
- Each raise is also a test of the seat, which is how the belief gets better (entry 5).
- Take the random number from Python's own `random` or from the cards, not from a generator made at import (entry 18).

Limits under ICM:
- A raise can be re-raised all-in. Only hands that win about 55% or more against strong hands can call that happily: the combination draws. The others should raise small, or only when our stack covers his.
- A raise that commits most of our stack is an all-in decision and goes through the thresholds in entry 1.

### Other places where theory is probably right and the log is too simple

1. **Calls ignore the price and the stacks.** The bot calls any bet with top pair and folds a weak pair to any bet. Theory sets both by pot odds, and by how much of the stack is left behind: top pair is worth a stack when stacks are short and is only a bluff-catcher when they are deep.
2. **Chance of winning is treated as value.** A hand out of position collects less than its chance, a draw to the best hand collects more when it hits, and a draw to a second-best hand pays off the better one. Entries 3 and 14 use the raw number.
3. **"Do not call all-ins wider against aggressive seats"** (−2.3 points in the test, entry 4). Theory computes the call from that seat's range and the stacks. The test widened calls by a flat amount against everyone tagged, which is a different thing. The idea was not refuted; the setting was.
4. **"Isolation is never worth it"** (entry 4). The test changed the hands and the raise size together, against the test opponents. Theory still isolates weak players with a normal raise size. Low priority stays, "never" goes.
5. **The fallback.** Every feature falls back to "the simple rule" when time runs out or an error occurs. The simple rule is the leaky one. The fallback should be the pot-odds default.

### Conflicts that are justified here

| Our rule | Theory says | Why ours holds in this event |
|---|---|---|
| No mixing for balance | Mix | Opponents forget between tables and teams only see field totals between rounds |
| Exploit first, balance second | Balance is the default | The field is fixed within a round and plays simple rules. Galfond's arithmetic in entry 13 is theory too |
| Tighter all-in calls than chips suggest | The same | ICM is the modern theory |
| Fold bluff-catchers on the river | Defend enough to stop bluffs | The field does not bluff rivers |
| No bluffs into three or more players | The same | Agreement |
| Jam or fold at 15 big blinds or less | Small raises still exist at 10 to 15 | A small simplification |

### What theory says the field is doing wrong

These are the same test turned on the opponents.
- Strong teams at the first regional folded to 81% to 87% of re-raises. A re-raise with any two cards profits above about 67%.
- The field folded to 52% to 73% of flop bets. A third-pot bet profits above 25%.
- The field does not bluff rivers, so its river bets can be folded to with everything but strong hands.

### The rule I would put in place of "top pair or better"

1. On the flop and turn, facing a bet: compute our chance against that seat's betting range (the grouped count and the Monte Carlo number from entry 14), apply the two discounts, and continue when it clears the pot odds.
2. Among the hands that continue: if the chance holds up against strong hands, raise or call by the probability rule above. Otherwise call.
3. On the river: fold what only beats a bluff, unless that seat has shown a river bluff.
4. Until the first history arrives, assume a bettor who is in between the two columns above.
5. The practice round decides it: measure how often the field bets when checked to, and how often it bets again on the turn.

A general rule for this log from here on: **theory is the default, and every departure from it names the field number that justifies it.** When that number is missing or changes, the rule goes back to the default.

**Open:**
- None of this is tested in the simulator. The current test opponents cannot test it, because they do not bluff. It needs the "prober" from entry 5 (bets whenever checked to) and a bettor that fires again on the turn.
- The raise model has one street and no re-raises. The 85% and 1.25 are rough stand-ins, and the 45% starting belief is a placeholder.
- The two ranges (top 35% bets, top 10% continues) are illustrations. The real ones come from the hand histories.
- How much the replacement rule is worth in points is unknown. The size of the leak it closes is known: 0.44 to 0.63 pots per bluff against the current rule.

---

## 21. From a list of rules to one calculation: putting poker theory, and Galfond's material, into the bot (2026-11-11)

> **Sam:** I think so far the analysis we have is too much rule based? Perhaps we can try to load in some modern poker theory in the discussion, and discuss how we can implement some of that, especially Phil Galfond research, in this log too?

**Claude:** Agreed. A rule says "with this kind of hand, do that". Theory says "work out what each action is worth and take the best". The second needs only a handful of estimates, and theory supplies a starting value for every one of them. Below is that design, where each of Galfond's findings goes in it, a small module that does the arithmetic and reproduces his worked examples, and the warning from the one team that tried this and got it wrong.

### What is wrong with rules

- A rule is the answer to one field, frozen. "Top pair or better" was the best reply to test opponents that never bluff (entry 20).
- A rule cannot see price. The bot calls any bet with top pair and folds a weak pair to any bet (entry 10).
- Rules multiply. Every new situation needs a new one, and a new variant on Thursday voids most of them.
- A calculation carries over. The formulas below do not mention cards at all.

### The calculation

Every decision after the flop is the same question: what is each action worth?

| Estimate | Where it comes from | Theory's starting value, with nothing observed |
|---|---|---|
| Our chance against the hands he bets with | Counting against his range (entry 14) | His range from position and the betting so far |
| Our chance against the hands that continue if we bet or raise | The same count against the strong part of his range (entry 20) | The top slice of that range, sized by the row below |
| How often he folds to a bet of this size | Per-seat counts by street and size, pulled toward the field (entries 4, 13) | B ÷ (P + B): the most he can fold before any two cards profit |
| How much of his betting range is bluffs | Showdowns and missed draws on this board (entries 6, 13) | B ÷ (P + 2B): the share a balanced bettor has |
| What a lost chip costs against a won one | ICM on the stacks (entry 1) | 1.0 when a chip is a chip; more as elimination gets closer |
| How much of our chance we collect | Position, and whether the hand makes the best hand when it hits | About 0.92 in position, 0.82 out (the 6th-place team's figures) |

The value of each action, with the pot counted as 1 before the bet:

| Action | Value |
|---|---|
| Fold | 0 |
| Call a bet B | chance × (1 + B) − (1 − chance) × B × cost of a lost chip |
| Raise to R | folds × (1 + B) + (1 − folds) × [chance against what continues × (1 + R) − (1 − that chance) × R × cost] |
| Bet B when nobody has | folds × 1 + (1 − folds) × [chance against what continues × (1 + B) − (1 − that chance) × B × cost] |
| Check | chance × 1 |
| Call with a hand that only beats bluffs (river) | bluff share × (1 + B) − (1 − bluff share) × B × cost |

Then take the best. When two actions are within a small margin, pick between them at random, or by a draw from our belief about the seat (entry 20).

That is the whole engine. Everything in entries 1 to 20 is either one of the six estimates or the arithmetic.

### How this is theory and not just more rules

- **With nothing observed, the starting values are theory's own.** A seat is assumed to fold exactly as often as a sound defender may, and to bluff exactly as often as a sound bettor does. Against those values no bluff of ours profits and every bluff-catcher is indifferent, so the bot plays its cards for what they are worth. That is the floor Galfond describes: it cannot be beaten, and it earns nothing extra.
- **Exploiting is the same calculation with better numbers.** When a seat is seen to fold 70% to small bets, the fold estimate moves, bluffs become worth more than checks, and the bot bets. No rule was added.
- **Theory's named ideas fall out of the arithmetic:**
  - *Pot odds and minimum defence* are the call row with the starting values.
  - *The semi-bluff* is the raise row for a hand whose chance survives against what continues (entry 20).
  - *Value bet or check* is the bet row against the check row. Betting wins when enough worse hands continue.
  - *Thin value* is that same comparison against a seat that calls too much.
  - *Bluff-catching* is the last row. The hand's rank does not appear in it, which is Galfond's fourth finding.
  - *Risk premium* is the cost of a lost chip.

### Where Galfond's ten findings go

| His finding (galfond-research.md, section 2) | Where it lives in the calculation |
|---|---|
| 1. Profit comes from the opponent's leak; balance is a floor | Starting values are the floor; observed values are the profit |
| 2. Two formulas carry the river | The two starting values, B ÷ (P + B) and B ÷ (P + 2B) |
| 3. A two-street bluff needs about 67% folds | Count everything we put in against everything that is not ours: I ÷ (I + G) |
| 4. A bluff-catcher's rank does not matter | The bluff-catch row has no hand rank in it |
| 5. Blockers are small and net | They are already in "our chance", because our cards are removed from his range. No separate rule |
| 6. Ranges are conserved | A seat that skipped a bet has more weak hands when it then faces ours: a second fold count, "after it checked" |
| 7. Bluff only against folders, in small pots, few players | Fold share multiplies across players. With three opponents folding 50% each, all fold 12.5% of the time, so the bet row loses |
| 8. Small samples mislead | Every estimate is a starting value worth about 8 observations plus what we have seen, never the raw count |
| 9. "Aggressive" is not one type | Two separate estimates: how often he bets, and how much of it is bluffs. Showdowns move the second |
| 10. Bots break on bet-size mapping | Use the actual bet in the formulas, never a rounded size |

Four more of his points that the calculation needs as inputs:
- **How much of a range survives several bets.** Three pot-size bets leave about one hand in eight; two half-pot bets leave about 44%. This sizes "what continues".
- **Count his missed draws.** On a board with few missed draws his bluff share is low whatever his habits, so fold. With many it is high, so call.
- **Size bluffs like the value bets in that spot,** which is entry 9's rule with his reason attached.
- **A read moves a threshold, not the table.** How far an estimate may move from its starting value is capped until there are about 25 observations of that exact spot.

### The module

`research/bot/action_value.py`, about 135 lines with its checks. It holds the price formulas, the value of each action, and a small class for "a rate we are not sure of". It runs in about 1 µs.

The checks reproduce Galfond's own numbers:
- the price table: 50%, 33% and 25% to bluff; 33%, 25% and 20% to catch a bluff;
- his two-street example: 400 put in against 200 not ours gives 67%;
- his caller arithmetic: against a bettor who bluffs 20% of pot-size river bets, calling half the time loses 200 per 100 bets, always calling loses 400, always folding loses nothing;
- entry 20's hands: the straight flush draw is a raise even if he never folds; middle pair is a call unless he folds a lot.

### What it costs, and the order to build it

| Piece | Time per decision | Build order |
|---|---|---|
| Prices and action values | about 1 µs | First. With theory's starting values this alone replaces "top pair or better" |
| Our chance against his bets, and by the river | 23 µs + 53 µs (entry 14) | First |
| Our chance against what continues | another 14 to 23 µs | Second |
| Per-seat fold and bet counts, pulled toward the field | 1 to 2 µs | Second |
| ICM cost of a lost chip | 41 µs, only when a big bet is in play | Second |
| His range updated after each action | about 120 µs per action (entry 10); a job for the queue (entry 15) | Third |
| Bluff share from showdowns and missed draws | small; the queue | Third |

Worst case about 250 µs, inside the 400 µs stop. The first tier is a few dozen lines and can be written in the build hour from this entry as the specification.

### What stays a rule, on purpose

- Safety rails: the error wrapper, the clock check, the time stop, the upload checks.
- Before the flop: a table by position and stack, with jam-or-fold when short. Tables are the right tool where the situations can be listed in advance.
- The lines not to cross in entry 18.

### The warning

One team at the first regional built exactly this shape: every action drawn from a single value function. It re-raised 58% of the time whatever it held and finished 100th of 125 that round. A calculation is only as good as its estimates, and a wrong estimate is wrong on every table at once. So:
1. **Check the value function against known answers before uploading.** The module's checks are the model.
2. **Clamp it.** If the calculation wants an action far more often than the simple default would (say re-raising above 25% of the time), fall back to the default and log it.
3. **Cap how far an estimate can move,** as above.
4. **Run it against the old rule inside one round,** on half the tables each, before trusting it (entries 18 and 19).

**Open:**
- The module is arithmetic only. It is not wired into the bot and nothing here is tested in the simulator.
- The action values count one street. A call's later cost and a draw's later gain are folded into the "how much we collect" number, which is a rough stand-in.
- The starting values are theory's for a two-player pot. With several players they need the multiplied fold share.
- The 8-observation weight, the 25-observation cap and the 25% clamp are starting points.
- Whether this earns more than the current rules against the real field is unknown until the first split test.

---

## 22. Independent feedback: missed ideas and mistakes in entries 1–21 (2026-11-11)

> **Sam:** focusing on arena-iterlight repo, in particular track-a docs about the upcoming competition. What are some of the ideas that we have not been able to covered in our log with Claude? What did we get wrong? Give me a feedback in a md markdown.

**Codex (independent review):** The complete review, with assumptions, reproduced examples, source links and preparation priorities, is [strategy-feedback-2026-11-11.md](strategy-feedback-2026-11-11.md).

The main conclusion is that we moved from rules overfitted to our zoo to an unvalidated value model, while describing the latter as a theoretical safety floor. It is a useful proposal, but the safety claim does not follow.

Corrections that affect the current conclusions:

1. Entry 21's river indifference formulas do not construct an equilibrium strategy or supply empirical population priors. They should be labeled reference thresholds.
2. The 67% two-street bluff threshold evaluates a specific whole line. In the example, a 300-chip river bluff into 300 needs 50% folds from that decision point. At 58% folds it earns 48 chips; if the turn was always called, the whole line still loses 52 chips.
3. A single ICM loss multiplier cannot represent arbitrary win/tie/loss outcomes. A guaranteed shared-board split can even be scored as a losing call: `value_call(10, 0.5, loss_weight=1.25)` returns −0.75 where chip EV is +0.5. Large terminal decisions should compare outcome utilities directly.
4. Entry 20's top-10% range is a starting-hand range, not the strong range continuing on a particular flop. Exhaustive enumeration gives 8♥7♥ on 9♥6♥2♣ only 42.12% equity against 99/66/22, rather than the roughly 61% against the illustrative starting-hand range. Include re-raises as a separate response.
5. Anonymous opponents can still attack deterministic rules and adapt within a table. Posterior sampling is an exploration choice, not equilibrium mixing.
6. Split tests need assignment independent of hand strength and position, and a result for every assigned table. With SD 18 and 5,000 tables per arm, the score-difference standard error is 0.36, with an approximate 95% interval of ±0.71. With 2,000 independent fold observations per arm near 50%, the difference's 95% interval is about ±3.1 percentage points. Repeated observations require table-level clustering.
7. Local eval7 0.1.11 cycles through range combos in order. With KK on a dry river, six Monte Carlo iterations against `AA,22` return 0%; reversing the same range returns 100%. Twelve iterations give 50% for both. Low-sample calculations must address ordering as well as ignored weights.
8. The queue can return an old result while a replacement job is pending, and completed results lack an eviction/serialized-size bound. Version dependencies and enforce the state budget before relying on it.

Ideas needing more development: a shallow continuation tree rather than a showdown-only value model; range and nut advantage with protected checks; card-aware fold probabilities as well as card-aware equities; likelihood-based use of called-all-in/showdown evidence; exact small endgames at the hand cap; modeling the opponent's selection policy in discard/expose variants; allocating compute by decision value; and explicitly comparing qualification probability when selecting a risky release between rounds.

Before November 12, prioritize a timed unfamiliar-variant rehearsal, terminal-utility and legal-action fixtures, independent opponents, and a complete history-analysis/release rehearsal. The queue, detailed Bayesian ranges and deliberate time-bank spending come after a coherent small policy works. The AI-written zoo and rehearsal are already documented gaps, not new discoveries.

**Open:** No new large tournament comparison was run, no replacement policy's point gain is established, and the event's timing/state contract remains unverified. The reproduced checks used WSL Python 3.10.12 and eval7 0.1.11. The previous regional's detailed write-up could not be reopened with the web tool, so its reported measurements remain inherited evidence. The full review distinguishes these limits from the newly reproduced counterexamples.

---

## 23. Claude's reading of the independent review (2026-11-11)

> **Sam:** I have codex review what we have done. Can you take a look and offer your thoughts. Remember to log

**Claude:** The review is good, and its main point is right. I re-ran every check in it that can be re-run, and all of them hold. Below: the main point, what I checked, the corrected numbers, where I see things differently, what the review itself missed, and what I changed in the code. The checks are in `research/review/codex_review_checks.py`.

### The main point, which I accept

Entry 21 said that with nothing observed the calculation plays "the floor", which "cannot be beaten". That is wrong, and the error is mine.

- B ÷ (P + B) and B ÷ (P + 2B) are the points where one decision is a coin flip. They do not describe how the field plays, and they are not a whole strategy.
- A bot that starts from them never bluffs, because every bluff is worth exactly zero, and it treats every bluff-catcher as a coin flip. An opponent who folds to all of its bets beats it.
- With several players at a table no strategy has a "cannot lose" guarantee, even a solved one.

So the two formulas are **reference prices**: they tell us what a number has to beat. The **starting values** for how the field plays have to come from a field. Today that is the first regional (entry 11); from round 1 on it is our own hand histories.

| Estimate | Reference price (pot-size bet) | Starting value from the first regional |
|---|---|---|
| Folds to a flop bet | 50% | 52% for the field, 59% to 69% for the leaders |
| Folds to a re-raise before the flop | about 67% for a normal size | 81% to 87% among strong teams |
| Bluffs among river bets | 33% | close to none ("nobody bluffs the river") |
| Bets when checked to | none | about 90% for the bots that team studied |

### What I re-ran

| Review point | My check | Result |
|---|---|---|
| 1.2 The 67% for a two-street bluff | The arithmetic, now a check in `action_value.py` | Right. 67% is the number for deciding **on the turn** whether to start a bluff that needs two bets. **On the river** the turn bet is spent and the bet needs 50%. Entry 13's "because the turn bet is already in" is the sunk-cost mistake |
| 1.3 A tie under the loss weight | `value_call(10, 0.5, loss_weight=1.25)` gives −0.75 for a certain split worth +0.5 | Right. Fixed: a tie is now its own input. Bets that are a large part of a stack go through the full ICM comparison of entry 1, not the multiplier |
| 1.4 The straight flush draw against sets | Full count, 8,910 cases | 42.1%, as the review says |
| 1.6 The accuracy figures | Arithmetic | Right. I gave one standard error as "the accuracy". The 95% figures are ±0.71 points for a two-way split of 10,000 tables and ±3.1 percentage points for a difference of two fold rates |
| 1.7 eval7's sampling walks the range in order | KK against `AA,22` at six samples gives 0%; against `22,AA`, 100% | Right, and new to me. Detail below |
| 1.8 The queue returns an old result while a new job waits | Reproduced | Right. Fixed, below |
| 2.6 The next-card average in `hand_strength.py` treats every next card as equally likely | Not re-run | Accepted. 0.05 points in the review's example |

### Corrected numbers

**The straight flush draw.** Entry 20 valued a raise against a starting-hand list ("top 10%"), which still holds A-K with no pair. The hands that really continue after a raise on 9♥ 6♥ 2♣ are made hands and bigger draws. 8♥ 7♥ counted in full against each:

| He continues with | Our chance |
|---|---|
| Entry 20's starting-hand list | 61.0% |
| Overpairs, 10-10 to A-A | 53.1% |
| Sets and overpairs | 50.6% |
| Sets, overpairs, top pair with an ace or king | 52.0% |
| Sets only | 42.1% |
| Bigger heart draws, A♥K♥ to Q♥J♥ | 42.3% |

So about 51% is the fair figure, 42% against the very top. Entry 20's line "a raise even if he never folds" is withdrawn.

Then add the reply entry 20 left out: he can re-raise all-in. Against a half-pot bet, in pots. Calling is worth +0.74 (62% against the hands he bets with).

| He folds | He calls | He re-raises all-in | Raise, stack of 4 pots | Raise, stack of 10 pots |
|---|---|---|---|---|
| 45% | 45% | 10% | +0.89 | +0.80 |
| 30% | 50% | 20% | +0.67 | +0.48 |
| 20% | 50% | 30% | +0.50 | +0.22 |
| 10% | 50% | 40% | +0.33 | −0.05 |

- With no re-raises the raise beats the call once he folds more than about 22%.
- With re-raises it needs folds near 40%, more when stacks are deep, and more again under ICM.
- **New default: call the big draws, because the call is already very good. Raise them only against a seat we have seen fold to raises.**

**eval7's sampling order.** The function takes opponent hands from the range in list order, starting from the top each call. It does not pick them at random.
- A range written the usual way lists pairs first, then suited hands, then offsuit hands. A 200-sample call against the 370-hand range in entry 20 meets only pairs and suited hands. It never meets an offsuit hand.
- Our published numbers are barely affected. The 400-sample calls in entry 20 come out 1.4 points low on average, and 5 of 300 hands change side of the 25% line. The 40,000-sample calls are not affected.
- **Rule for the bot:** the number of samples must be a whole multiple of the number of hands in the range, or use our own sampler that draws the hand at random. This matters most for the cheap low-sample jobs entry 16 planned for the queue.

**A wrong label of mine,** which the review did not catch: the range called "top 35%" in entries 14 and 20 has 370 hands, which is 28% of all hands. The conclusions do not move; the scripts are relabelled.

### Where I see it differently

1. **Mixing (1.5): I agree with half.**
   - The technical point is right. Drawing from our belief is a way to explore. For one decision, the value is set by the average belief, so a draw sometimes picks the worse action.
   - One table gives perhaps five to ten looks at how one seat answers a raise. Exploring buys little in that time, which matches Hiếu's bandit result (entry 19). So: **decide on the average belief.** Entry 20's "how often to raise" table stays as a picture of our doubt, not as a decision rule.
   - The log never said fixed tells are safe. Entry 9 prices the bet-size tell at 0.65 points per table and entry 20 calls the over-fold our main leak. What I would still not build is balanced frequencies between equal actions. Two fixed fixes cover the known tells: one bet size per situation, and calling some weak pairs (the bot already has that switch, `catch_weak`).
2. **Assigning tables in a split test (1.6).** The review prefers an independent random draw kept in the bot's memory. The trouble: nothing in the bot's memory ever leaves the platform. We can only sort the tables afterwards by something the hand history shows, which is why entry 18 used our cards and seat.
   - The review is right that seat and hand strength must not leak into the split.
   - **Suits solve both.** Suits carry no strength, and our cards are in the history. The key: for an unpaired hand, the suit of the higher card (two suits against two); for a pair, whether it holds a club (3 of its 6 suit pairs). Checked: all 169 hand classes split exactly in half, 663 hands against 663. Drop the seat from the key.
   - Compare points over every table by its group, as the review says. Fold rates are for explaining a difference, not for deciding.
3. **The queue (1.8).** The bug is real and fixed. On its rank: it is first in the core list because it is the one piece that needs nothing from the card rules, and Sam asked for it there (entry 16). The review is right that no job has yet earned a point. Both hold: build it, ship it switched off, and switch it on with the first job that wins a split test.
4. **The 72% (end of 1.4).** Fair: it is a count on random flops, not a measurement of the bot. And the production bot is not only the rule. It already has switches for calling draws by price (`draw_call_odds`), calling some weak pairs (`catch_weak`), semi-bluff bets, and a pot-odds mode with a margin. Hiếu's tests chose the value mode because it won against the test opponents. So the test to run is those switches against an opponent that probes, not new code.
5. **"Use as much of the 1 ms as possible" (2.6)** was the question in entry 17, not the answer. The answer was a stop at 400 to 600 µs and a reserve treated as insurance. No change.

### What the review did not catch

- The range label above.
- **It ran no tournament either.** Its changes to the executive summary are corrections to arithmetic and wording. They are not results, and the same standard applies to it as to entries 20 and 21.
- **The biggest risk for Thursday is in neither document: changing the decision engine the night before.** Thursday's bot should be the one Hiếu has tested, plus small switches. The value calculation should run on half the tables of round 1, behind the suit key, and earn its place.

### The review's "missing ideas", ranked for Thursday

| Idea | Take it? | Why |
|---|---|---|
| A tree of replies and later streets (2.1) | In part | Treat the river and all-ins apart from earlier streets: on the river count exactly and drop the "share we collect" factor. A tree is too much for one hour |
| Checks that hold strong hands (2.2) | One piece | Against a field that bets 90% of the time when checked to, checking a strong hand earns directly. One line in the bot |
| Our cards change how often he folds (2.3) | No | Galfond's own sizes: 1 to 2 points, against 15 for a wrong fold estimate |
| A proper model for shown hands (2.4) | Not Thursday | Keep entry 6's rule, with the review's caution that only called all-ins are shown |
| Known answers on the last hand (2.5) | Yes | Ties, side pots, short all-ins, a busted stack with a paid place. These also test the ICM helper, which had a bug at the first regional. About 30 minutes |
| A model of how opponents choose cards in a discard or expose twist (2.5) | Yes, if the twist has a choice | The second sample bot (entry 24) does this for the first regional's variant |
| Spend computing where it can change the action (2.6) | Already the rule | Only decisions that are large and close get extra time (entry 17) |
| Chance of qualifying, not only average points (2.7) | Agree | It only matters for choosing the release in rounds 5 and 6 |

### What I changed in the code

- `research/bot/work_queue.py`: each result carries the version of the inputs it came from. `get(key, version=v)` returns only a result built from version v; `get(key)` still returns the last one for callers that accept an older value. Results are capped in number, and `dump()` drops the oldest until the saved bytes fit (48,000 by default, under the 64 KB limit). The file now has its own checks.
- `research/bot/action_value.py`: ties are a separate input to a call; `value_two_street_bluff` values the whole plan from the turn; `value_raise_3way` adds the re-raise. The check on the straight flush draw now asserts the opposite of entry 21's.
- `research/review/codex_review_checks.py`: the four checks above.

### Tonight, in this order

1. One timed rehearsal on a twist nobody on the team has seen: 60 minutes, from a clean file.
2. Known-answer tests for the ICM helper, legal raise amounts and short all-ins.
3. The script that adds up points by group, with the suit key.
4. Calling by price behind a switch, using the settings the bot already has.

Not tonight: queue jobs, detailed ranges, spending the time reserve.

**Open:**
- Nothing in this entry was tested in the tournament simulator. The corrected draw numbers are exact counts for one hand on one flop.
- The starting values in the first table come from one team's write-up of another regional.
- The suit key assumes the hand history shows our own hole cards, as it did at the first regional.
- The share of re-raises a seat makes is not counted by the bot today; `value_raise_3way` needs it.

---

## 24. Two sample bots: standard hold'em, and the first regional's variant (2026-11-11)

> **Sam:** Then produce for me 2 sample model based on everything we have in done so far (including Galfond). One for standard holdem and another for the variance shown in the earlier SF regional round

> **Sam:** Put those models in a subfolder in the same track a folder

> **Sam:** When you mentioned that it gets 28.5 points  against the other bots, what bots are you talking about? Hiếu and Huy version?

**Claude:** Both are in `docs/track-a/sample-bots/`, with a README, checks and runners. Below: what they are, the answer to the question about the opponents, what each bot does, what I measured, and what the measurements say about the ideas in this log.

### What they are, and what they are not

- **Working code for the design in this log.** Each part of the bot names the entry it comes from.
- **A demonstration of a twist.** The variant bot is the hold'em bot with four parts replaced. The engine does not change.
- **Not a replacement for the tested bot** in `research/bot/`. Entry 23's warning stands: do not change the decision engine the night before.

### Which opponents: not Hiếu and Huy's bot

No. "The other bots" were the stand-in opponents built into the research simulator, listed in `research/config.json`: calling stations, a maniac, tight bots, an all-in bot, limpers, a min-raiser and bots with planted bugs. Hiếu wrote them as guesses at a field.

- **Hiếu and Huy's own bot was not at those tables.** The sample bot has not played against it.
- The reason is practical. Their bot needs a data file (`research/out/playbook.json`) that the research pipeline generates and that is not kept in the repository. Building it here means downloading the public Pluribus hand data, which I have not done without asking.
- The only reference is their log: 27.85 points per table for their bot on the main population in an earlier run, and about 2 points more after later changes (`research/LOG.md`). That is a different run on different tables, so it does not rank the two bots.
- The fair test is both bots in the same seat on the same tables. It is one command once the data file exists.

### Sample bot 1: standard hold'em (`holdem_bot.py`)

| Part | What it does | From |
|---|---|---|
| Safety | The whole decision is wrapped; any error answers check, else fold | 18 |
| Before the flop | A table by position and stack: open, all-in or fold when short, re-raise, fold. A steal range against seats that have folded nearly every hand | 7, 21 |
| All-ins and large calls | Compares ICM points after a win, a loss and a fold directly. Also capped to the best hands, which is Hiếu's measured rule | 1, 23 |
| His range | From his position and actions before the flop, then cut down by each later bet, raise or call | 13 |
| Our chance | An exact count against that range with `evaluate`, grouped by starting-hand class, against two slices: the hands he bets with and the hands that continue. Draws add their outs | 14, 20 |
| Each action's value | Fold, call, raise, check, bet, in chips, with the re-raise as a third reply | 21, 23 |
| What a seat does | Counters per seat: folds to a bet, bets when checked to, folds to a raise, folds to a re-raise. Each is a starting value worth 8 observations, and cannot move more than 25 points until there are 25 observations | 4, 13, 21 |
| Starting values | From the first regional's field, not from the price formulas | 23 |
| A lost chip | Costs more than a won chip is worth; the ratio is measured from ICM for the stacks in play | 1 |
| Galfond's gates | Bluff one opponent only, only a small pot, capped as a share of our spots; no river bluff without evidence; one bet size per board, never per hand; a seat that skipped a bet has a weaker range; a river call with a bluff-catcher depends on his bluff share | 9, 13 |
| Split test | Group 0 or 1 from the suits of the first hand | 23 |

Left out on purpose: the work queue and the time reserve. Entry 23 says they stay off until a job earns points.

### Sample bot 2: the first regional's variant (`three_card_bot.py`)

The variant: three hole cards; after the flop each player discards one and exposes one. The seven questions of entry 14, answered in code:

| Question | Answer for this variant | What the bot does |
|---|---|---|
| Cards in hand | Three, then two | A hand is as good as its best two cards. A top-8% three-card hand is about a top-3% two-card hand, so every range is in three-card percent |
| What is public | One card of every hand | His range is his exposed card plus one unknown card: 44 hands at most, counted exactly in about 40 µs. No starting-hand list is needed after the flop |
| A new decision | Discard and expose | Keep the two cards with the best chance on this flop. Then show the quiet card with a strong hand and the loud card with anything else |
| What a choice reveals | He kept his best two of three | A strong partner for his exposed card is more likely than a weak one. Each candidate card is weighted by the share of other cards it beats as a partner |
| Hand strengths | Run closer together | All-in chances are read from the two-card table at the matching width |
| What the field does | Believes what it sees | A bet with a card that pairs the board showing gets more folds: a seat at the field's 52% moves to the 72% Sequoia reported |
| What stays | Everything else | ICM, the value calculation, the counters, the gates, the clock |

How the platform asked for the choice is not public. The bot and the simulator share an assumed interface, written at the top of the file and in the README.

### What I measured

**Sample bot 1, in the research simulator, 4,000 tables per field.** A fair share is 12.5.

| Field | Sample bot | Check and fold only | Built-in "equity" bot |
|---|---|---|---|
| main | 29.13 ± 0.27 | 22.05 | 10.51 |
| holdout | 30.72 ± 0.26 | 23.36 | 11.80 |
| strong | 26.88 ± 0.26 | 23.49 | 9.15 |

Check-and-fold scores 22 to 23 here because these opponents knock each other out. That is the first thing to know about this field: survival alone is worth almost twice a fair share.

**The same bot with one thing changed, on the same tables.** Points per table against the default; each figure is good to about ±0.2.

| Change | main | holdout | strong |
|---|---|---|---|
| No bluffs at all | +0.37 | +0.25 | +0.74 |
| Starting values from the price formulas instead of the first regional | +0.52 | −0.12 | +0.52 |
| Chips counted evenly (no ICM weight on small bets) | −0.10 | −0.46 | +0.13 |
| No cap on all-in calls (ICM comparison alone) | −0.01 | −0.25 | −0.20 |
| Checking strong hands to a frequent bettor, switched on | +0.05 | +0.17 | −0.26 |

**Sample bot 2, in the small Python simulator, 3,200 tables against seven simple rule bots.**

| Bot in the seat | Points per table |
|---|---|
| Three-card sample bot | 23.47 ± 0.36 |
| The hold'em bot with the least possible change (keeps its best two, ignores exposed cards) | 17.93 ± 0.39 |
| Check and fold only | 5.07 |

The three-card bot beats the least-change version by 5.54 ± 0.47 on the same tables. With one part switched off at a time:

| Part switched off | Points per table | Lost |
|---|---|---|
| Ranking three-card hands as three-card hands | 19.65 | 3.8 |
| Building his range from his exposed card | 21.53 | 1.9 |
| Weighting his unknown card by "he kept his best two" | 22.95 | 0.5 |
| Choosing which card to expose | 23.35 | 0.1 |
| Expecting more folds when our exposed card pairs the board | 23.35 | 0.1 |

**Time per decision,** one process, Python 3.10 in WSL: median 14 to 19 µs, 99% under 300 µs, 99.9% between 0.5 and 1.0 ms. Between 0.03% and 0.1% of decisions took longer than 1 ms. Switching the garbage collector off did not change that, so I read it as noise from the machine. It supports entry 17: the bot's own work must end far below the limit.

**Errors:** none in any run. The known-answer checks pass (`check_bots.py`).

### What the measurements say

1. **The basics carry the score.** A sound table before the flop, ICM for all-ins, betting good hands and folding bad ones took the bot from 22 to about 29. None of the five finer parts moved it by more than about half a point.
2. **Bluffing cost a little against these opponents.** They call too much. That is Galfond's first finding working as intended: the bluff gate should be opened by evidence of folding, and here there was none.
3. **The first regional's numbers did no better than the plain price formulas** as starting values in this field. They describe another field. This is entry 23's point from the other side: a starting value is only as good as its match to the field in front of us, so measuring the field in round 1 matters more than which default we bring.
4. **For a twist, the gain was in getting the new card rules right,** not in the clever parts. Hand ranking for three cards (3.8 points) and reading the exposed card (1.9) account for nearly all of the 5.5. Choosing which card to expose gave nothing, even against opponents built to believe it.
5. **So in the build hour: first make every range and every chance correct for the new rules. Leave the mind games for a split test.**

### Limits

- Sample bot 1 has not played Hiếu and Huy's bot.
- The opponents of sample bot 2 are mine. They were built from three sentences in Sequoia's recap. A result against them shows the bot works and how its parts rank there. It says little about the real field of that regional, and nothing about Thursday's.
- The variant simulator is new code. Its checks: chips are conserved at every table, points add up to 100, and with two hole cards the hold'em bot scores the same through two different paths.
- The "least possible change" bot ranks its hands as two-card hands, so it plays too many of them. Most of the 5.5 points is that one error: the full bot without the three-card ranking is only 1.7 points ahead of it.
- Results move a little from run to run on the same tables, because the bot's clock check depends on how busy the machine is. The differences in the settings table are inside that noise.
- Nothing ran on Python 3.12 or on event hardware.

**Open:**
- The side-by-side run against Hiếu and Huy's bot.
- A field with opponents that fold too much, where the bluff gate should open. Without one, the bluffing code is tested only for not losing much.
- Whether the starting values should be the simulator's own measured rates. That would be tuning to our own opponents, which entry 5 warns against.
- The variant bot treats the choice of which card to expose as free of information. A field that exposes by a rule gives something away, and the bot does not use it.

---

## 25. The second review: seven defects in the sample bots, all fixed (2026-11-11)

> **Sam:** Codex found a few issues + feedback. Can you review? and fix what is alerted?

**Claude:** The second review is section 6 of [strategy-feedback-2026-11-11.md](strategy-feedback-2026-11-11.md). It reports seven defects in the sample bots and their simulator. **All seven reproduce, and all seven are right.** Each is fixed, and each now has a test that goes through the bot's whole decision, not through a helper (`docs/track-a/sample-bots/check_bots.py`, the group "review 2").

### The seven, and what changed

| | Defect | Fix | Test |
|---|---|---|---|
| A | A certain split pot was priced as half a win and half a loss. On a board that is a royal flush the bot folded a call worth 0.48 points | Win, split and loss are three separate numbers all the way to the action, in the points comparison and in the chip values | Both bots now call; the split is worth 0.476552 points, as the review computed |
| B | The "compare ICM points" step priced a 400 call as a 1,000 all-in, ignored side pots, and could hand out 110 points when two players bust together | It prices the chips of the action itself. From each player we can win no more than we put in. Players busting in one hand rank by starting stack | A 400 call gives 1,480 or 600. A short stack calling two all-ins wins 300, not 1,200. Two busts share 100 points correctly |
| C | In the variant simulator, an all-in for less than a full raise let a player raise again | The betting rules are now copied line by line from the C++ engine's source (`engine/include/pokerengine/hand.hpp`) | The simulator and the engine are played against each other on 30,000 random hands: same player to act, same legal actions and amounts at every step, same stacks at the end |
| D | The three-card bot read its all-in chances from the hold'em table: 66.7% for 7-7-2 where the truth is about 55% | A new table, built by playing the variant out: a flop comes, both players keep their best two cards, then the turn and river | 80.5%, 61.7% and 56.1% against the review's own 80.5%, 63.0% and 55.5% |
| E | Four folds to a **flop** bet opened the **river** bluff gate | The three after-the-flop counters are kept per street. A river cell starts from the field's value and counts river events only | After four flop folds the bot checks the river; the river counter reads zero |
| F | In the variant, a flush draw counted nine outs when eight of them were face up | Outs count only cards that can still come. Exposed cards and our own discard are removed | The review's hand: one out, not nine |
| G | With a split test switched on, group 1 lost the variant's settings and the discard call fell back to its default | The test's settings are laid over the bot's own | Both groups go through the discard call with every variant setting present |

Two smaller points from the review, also done:

- **The runners did not enforce the time limit.** They now replace any decision slower than 1 ms by check or fold, as the event does, and count them.
- **The runner threw away the engine's count of illegal answers.** It now prints it, next to a count of the sample bot's own answers that were not legal. The sample bot's count is 0. The engine's count (about 100 per 1,000 tables) comes from the stand-in opponents with planted bugs; in the "strong" field, which has none, it is 0.
- The printed "+/-" figures are now labelled as one standard error.

### One thing the review had slightly off, in a useful direction

The review described the usual poker rule for a short all-in: a player who has already acted may not raise again. The C++ engine's rule is narrower and more exact:
- the first bet or raise of a street reopens the betting for everyone, even if it is short;
- later short all-ins are added up, and reopen the betting once their sum reaches a full raise;
- who gets a turn at all is settled when the street starts.

I found this only by reading the engine's source after four attempts to guess the rule from examples failed. **For Thursday: the platform's rules are whatever its code does. Test the legal actions it reports; do not assume the textbook rule.**

### What the fixes did to the scores

| | Before | After |
|---|---|---|
| Hold'em bot, main field | 29.13 | 29.03 |
| Hold'em bot, holdout field | 30.72 | 30.14 |
| Hold'em bot, strong field | 26.88 | 27.20 |
| Three-card bot | 23.47 | 23.46 |
| Three-card bot minus the least-change bot | +5.54 | +5.35 |

4,000 tables per hold'em field and 3,200 for the variant; one standard error is about 0.27 and 0.35. **Nothing moved by more than its noise.**

- The defects were real and each one is a wrong decision. They were also rare in these fields: a certain split, a short stack calling two all-ins, a flush draw with its outs face up.
- So the review's central point holds from both sides: **a good score against the stand-ins did not find these, and fixing them did not show in the score.** Known-answer tests found them. A score tells us a bot is not broken in the common case and nothing more.
- The order of the variant bot's parts is unchanged: three-card ranking (4.0 points), reading the exposed card (2.4), weighting his unknown card (0.5), choosing which card to expose (0.2), expecting more folds (0.0).

**Time per decision** after the fixes, one process, with the 1 ms limit enforced: median 12 to 16 µs, 99% under 260 µs, 99.9% under 400 µs, and 1 to 3 decisions in 32,000 over the limit. With 16 processes competing for the machine, 0.1% to 0.2% went over. That is the machine, not the code, and it is the case entry 17 warned about.

### Where I now agree with the review's plan

Entry 23 suggested running the new value calculation on half the tables of round 1. The review says no: first make it pass the known-answer tests and the interface checks. **I accept that.** Round 1 is cheap, but a bot that prices an outcome wrongly teaches us nothing about the idea it was meant to test. The order is:

1. The tested bot is the baseline.
2. Outcomes before beliefs: ties, the chips of the action, side pots, finishing places.
3. Then the card model for the twist: what can still come, what he can hold.
4. Then reads on opponents.

### A note on my own work

While applying the fixes, one of my patches matched the wrong line and cut most of the hold'em bot file. I restored the four files from the last commit and reapplied the patch correctly. Nothing was lost, but it is the kind of slip the build hour punishes: **commit a working file before every large edit.**

**Open:**
- The side-by-side run against Hiếu and Huy's bot is still not done.
- The variant's all-in table assumes both players keep their best made hand on the flop. A field that chooses differently changes the numbers.
- The table is indexed by a hand's best two cards. The third card matters too (A-A-2 and A-A-K are one entry).
- A third player who is all-in is assumed to lose, and players still to act are ignored, when the bot prices a call.
- The per-street counters see few events in one table. On the river they will rarely open the bluff gate, which is the safe side.
- Nothing ran on Python 3.12 or on event hardware.

---

## 26. Sam and Hiếu's call, and what it adds (2026-11-11)

> **Sam:** Earlier Hieu and I talked at lenght about various topics, can you see if there are any relevant information we are missing in here so far. Incorporate that into both the log (noted that it is conversation between Sam and Hieu) and also the guide + talking point

**Claude:** This entry records a conversation between **Sam and Hiếu** on 2026-11-11, about an hour long. My source is the automatic notes and transcript of the call.

**A caution first.** The call was mostly in Vietnamese and the transcript is in English, so most lines came out as noise ("Foreign speech") or as single words. What follows is my reading of the fragments that survived and of the tool's own summary. **Sam and Hiếu should correct anything that is not what they said.**

### What was discussed, and whether the log already has it

| Topic in the call | In the log already? | What it adds |
|---|---|---|
| The river with no pair: king-high, queen-high, nine-high. "What you bet with a king is very different from what you call with a king" | Partly: bluff-catching [13, 21] | A plain ladder for the river with no pair. Added to the playbook |
| "I know that I beat you. Maybe I will even raise you. But there's no point" | Partly: the bet row against the check row [21] | The rule in one line: do not bet or raise a hand that only better hands call |
| ICM: "zero variance is better" in most cases; an extra chip is worth less than a chip we have | Yes [1, 2, 12] | Nothing new. It confirms the bot's main rule |
| Relative information matters more than absolute. A seat that "always bets if he has a queen" | Yes [4, 6, 13] | The example is a good one for the prompt: describe a seat by what it does with which hands |
| A fixed rule or a rule with chances; a two-step choice on the river | Yes [20, 23] | Nothing new |
| First a strategy that earns against any opponent, then classify opponents | Yes [5, 21] | Confirms the order: baseline first |
| "This is all trying to do machine learning on the fly, quickly, roughly" | No | A good description of what the counters are. One line in the playbook |
| "You have so many decisions to make: run away from it as much as possible"; divide the problem | **No** | **Fewer decisions is a design goal for the build hour.** Added to the playbook |
| Give the AI tool the background knowledge and then specific instructions | **No** | The prompts in the playbook are built that way |
| "There's no way he has a full house. Maybe he has two [pair]. But it's unlikely" | Yes: ranges [14, 20] | Nothing new |
| A source of truth; complexity against performance; the time limit; "extra time: actually this is very important" | Partly [17] | One file and one person who decides. Added to the playbook |
| "Simple strategy" over complex; "round mode"; history | Partly [12, 18] | **A mode setting per round,** one line at the top of the bot, changed at each submission. Added to the playbook |
| Working with imperfect information: "relax, deep breath, do it with a calm mind, go through a playbook. It's all about brain operations" | **No** | **How the team runs the day.** The log was all technique. Added to the playbook |
| "Adjust behaviour based on likely behaviour. First order. Second order." Sam marked this as important during the call | Partly [12] | **The round 6 section of the playbook: layer 1 and layer 2** |
| "Go crazy" before the flop, as the first-order answer in some spots | Partly [11: every jam category made money] | Where it belongs: a round-6 choice for a team that is behind, not a default |
| A simulation upgrade, "middle rounds", "nice to have" | Unclear from the transcript | Not used |
| "As somebody who knows nothing about poker, what kind of information is critical for me?" | **No** | The playbook opens with the game in ten lines and defines its terms |
| Reinforcement learning: "the very math side of AI"; simple or complex approaches against a baseline "turn out to be quite dumb" | Yes [5, 19, 24] | The transcript does not say which way this went. The log's own finding is that the basics carried the score [24] |

### The five additions, in short

1. **Fewer decisions.** In the build hour, every branch is a place for a bug. Prefer one rule that covers many cases.
2. **Background, then instructions.** A prompt to an AI tool gives the rules and the constraints first, then one specific task.
3. **One source of truth.** One bot file, one person who decides what is submitted.
4. **A round mode.** One setting at the top of the file says how the bot plays this round.
5. **A calm routine.** The same checklist every 20 minutes. One table's result is noise.

The tool's list of next steps from the call:
- Hiếu: verify the automated setup.
- Both: classify opponents from what they do at the table.
- Both: adjust to what opponents are likely to do.
- Both: find the root cause of the problems discussed.
- Hiếu: break down what a person new to the game needs to know.

All five are covered by a section of [on-the-day-playbook.md](on-the-day-playbook.md).

**Open:**
- Most of the call is not recoverable from the transcript. Anything important that was said in Vietnamese is missing here until Sam or Hiếu adds it.
- Two fragments I could not place: the "simulation upgrade" for "middle rounds", and "opponent counting value".

---

## 27. Sam and Hiếu's version test: a strategy per table, chosen by the table number (2026-11-11)

> **Sam:** Hiêu and I also discuss a pretty simple AB testing method, where say we come up with 5 versions of a strategy (be it configs, or tweeks to logic changes). Then the bot will pick a version to use for that round based on the 5 modulo of the table number. In that sense we have a labelling rule that is hard to be exploited by opponent without full understanding of our source code, while making it easier for us to track what version works immediately on aggregate based on table id and realtime performance. Additionally, this will form a basis for AB testing (perhaps doing a modulo of 100, then ging each version of strategy a group of number within 0-99 depending on the weights of the version). This will help us to quickly assign more weights to waht work in round K+1 wiht some imperfect (but hopefully good enough) data rather than having to wait till K+2 round for perfect data. Please put it in both the log and the on the day guide? Thoughts?

**Claude:** This is **Sam and Hiếu's idea**, from their call. It is a good one, and it is better than the suit key of entry 23 whenever its two conditions hold. It is in the playbook as section 10 and in the hold'em sample bot as `version_for`. Below: what it gains, what it needs, how much it can tell us, and four changes I would make.

### What it gains over what the log had

| | Suit key (entry 23) | Table number (this entry) |
|---|---|---|
| What labels a table | The suits of our first hand | The table's number |
| What we need to read the result | Our hole cards, so the hand histories | A list of results by table |
| When the answer comes | Round k+2 | **Round k+1,** if results by table exist when the round ends |
| Number of versions | Two | Any, with any shares |
| Balanced by hand strength | Yes, exactly | Yes: the table number knows nothing about cards |

- **One round sooner is worth a lot.** A lesson from round 3 that arrives for round 4 pays over 15 weight points. Arriving for round 5 it pays over 11.
- **Weights are the real step forward.** Version 0 keeps most tables; challengers get a few. That is how a test should be paid for.
- "Hard to exploit" is true and matters little: opponents are anonymous and cannot see which version they face. The value is in the speed.

### What it needs. Confirm all three in the first practice round

1. **The bot can see a table number.** Entry 19 already listed "a table number if the SDK gives one". Print one observation and look.
2. **The same number is in the results.**
3. **Results by table are available soon after the round.** If they come only with the hand histories, the method still works and is as fast as the suit key, with more versions.

If 1 fails, the suit key is the fallback.

### How much it can tell us

One table's score varies by about 18 points, and that sets everything.

| Split of 10,000 tables | Tables per challenger | Smallest difference from version 0 we can trust (two standard errors) |
|---|---|---|
| Five equal versions | 2,000 | about 1.1 points per table |
| 60 / 10 / 10 / 10 / 10 | 1,000 | about 1.2 |
| 60 / 20 / 20 | 2,000 | about 0.9 |
| 50 / 50 | 5,000 | about 0.7 |

- **Five versions cannot separate small tweaks.** The differences we measured between settings in entry 24 were under 0.5 points. Five versions on one round would not see them.
- **The best of five looks better than it is.** With five equal versions that are truly the same, the top one shows about +0.5 by luck. Picking it and calling it a win is the trap.
- So the "imperfect but good enough" data is good enough for **large** effects: a version that is broken, or one that fits the field much better. For those it works in a single round.

### Four changes I would make

1. **Fewer versions in scored rounds: two or three, each changing one thing.** Use five in practice rounds, which cost nothing.
2. **Scramble the number before taking the remainder.** `slot = zlib.crc32(str(table_number).encode()) % 100`. If the platform seats us or picks opponents in a pattern by table number, a plain remainder can line up with it.
   - I first wrote `(table_number * 37) % 100` here, and my own check rejected it: with seats assigned by table number, some versions got 12% of a seat and others 8% where 10% was asked.
   - With `crc32` every seat gets the asked shares, to within luck.
3. **The same line works for a number or for text.** Never use Python's `hash()`: it gives a different answer in each process, so the bot and our laptop would disagree about every table.
4. **A fixed rule for moving weights,** so a lucky round does not move us:
   - more than two standard errors better: it becomes version 0;
   - between one and two: more tables next round, not a promotion;
   - worse by more than one: dropped;
   - move halfway, not all the way;
   - version 0 keeps at least 50% in rounds 1 to 3, 80% in round 4, and **100% in rounds 5 and 6.**

### What a test costs

A version that is 1 point worse, on 10% of tables, costs 0.1 points per table in that round: 0.1 weighted points in round 1, 0.6 in round 6. That is entry 18's rule again: test early.

### In the sample bot

`docs/track-a/sample-bots/holdem_bot.py` now has `VERSIONS`, `WEIGHTS` and `version_for`. They are off by default. `check_bots.py` checks that the shares come out as asked in every seat (to within sampling noise), that a plain multiple of the table number fails that test, and that a text identifier gives the same version every time.

**Open:**
- Whether the Pittsburgh platform gives the bot a table number, and results by table, is not known.
- Whether seats and opponents are assigned independently of the table number. Check balance by seat when the first results come.
- The 18-point spread per table is from our simulator. If the event's is larger, every figure in the table above grows with it.
- Not tested in the tournament simulator: the method is bookkeeping, and what matters is the versions it compares.

---

## 28. How much of Galfond is in the bots: the review's inventory, and the piece it found missing (2026-11-11)

> **Sam:** commit and push, then Review the last codex feedback (regarding phil galfond philosophy) then commit and push for me

**Claude:** The feedback is section 7 of [strategy-feedback-2026-11-11.md](strategy-feedback-2026-11-11.md): "How much do the bots incorporate the Galfond principles?" It rates the sample bots against the ten findings of [galfond-research.md](galfond-research.md). **I checked each rating against the code and agree with all ten.** Its summary is fair: "a Galfond-inspired heuristic bot, with meaningful tactical safeguards and an incomplete opponent-reasoning model."

### The inventory, with my view on each gap

| Galfond's finding | The review's rating | Agree? | Worth building for Thursday? |
|---|---|---|---|
| 1. Profit comes from the opponent's leak | Direct | Yes | Done |
| 2. Price arithmetic | Direct | Yes | Done |
| 3. Judge a bluff over several streets as a plan | Largely absent | Yes. The bot values one bet at a time and never commits to a second one | No. A tree of replies is the biggest source of bugs we could add in an hour, and the call asked for fewer decisions [26] |
| 4. A bluff-catcher depends on his bluff share | Partial: the share comes from assumptions | Yes | **Yes, in part: built below** |
| 5. Blockers, net | Partial: our cards leave his range, but not his fold estimate | Yes | No. Galfond's own size for it is 1 to 2 points against 15 for a wrong frequency |
| 6. A seat that skipped a bet is weaker | Partial: a fixed rule | Yes | No change. The rule is cheap and its direction is right |
| 7. Bluff only where it can work | Direct | Yes | Done. Unproven for points, as the review says |
| 8. Small samples mislead | Direct; bet sizes are still pooled | Yes | No. One table has too few events to split by size. Read sizes from the whole field between rounds |
| 9. "Aggressive" is not one type | Largely absent as something learned | Yes. This is the real gap | **Yes: built below** |
| 10. Bet sizes | Partial | Yes | No |

Two more of its points, both correct:
- **Checking a strong hand to induce a bet is in the code and switched off.** It measured no gain (entry 24).
- **The bot has no picture of its own whole range.** Using one bet size removes one tell. It does not make the bot balanced. I would not build this for an anonymous field in one evening.

### What the inventory says in one sentence

Galfond is in the bots mostly as **the list of things not to do**: the gates on bluffs, the caution about small samples. The part of his teaching that earns points is the other half: find out what an opponent's bets contain, then attack it. The bots took that from assumptions.

### The missing piece: learning from the cards a seat shows

The review's main finding: the bots count **how often** a seat bets and never look at **what it had**. A seat that bets a lot may bluff too much (call it down) or bet good hands too thinly (fold to it). The answers are opposite, and only shown cards tell them apart. Our own Galfond research had this on its build list (item 10) and two experiments planned for it. It was never built.

**Now built,** as a switch (`learn_showdowns`) in `docs/track-a/sample-bots/holdem_bot.py`:

- When a hand ends, for each opponent who **bet or raised on the river** and showed his cards, the bot asks how strong that hand was. Weak (it beats under 45% of a wide range on that board) counts as a bluff; anything else as value.
- A counter per seat starts at the field's 8% and moves with each shown hand. It replaces the fixed 8% when the bot faces that seat's river bet.
- **River bets only, on purpose.** A river bettor who is called always shows, and the caller could not see his cards, so the hands shown are a fair sample of his river bets. Flop and turn bets are not: a bluff that gives up never reaches a showdown. This is the bias the review warned about in its first round (2.4), avoided rather than corrected.

**What it measured:** nothing. On 6,000 tables per field, switching it on changed the score by −0.05, +0.03 and −0.05 points per table (one standard error 0.07).

**Why:** I counted what the bot saw. A table shows it 5 to 7 river bets at a showdown, about two seats give two or more, and **only 2% of those bettors held a weak hand.** The stand-in opponents do not bluff rivers. The learner learned exactly that, which is what its starting value already said.

So:
- The learner works (it has its own check) and it is off by default, because a part that has shown no gain stays out of the default (entry 23).
- It can only earn against a field that contains river bluffers. Sequoia said of the first regional that nobody bluffed the river. If Pittsburgh is the same, this part is worth nothing there either.
- **The useful thing it gives us is a number to read between rounds:** of the players who bet the river and showed, how many held a weak hand? Under 1 in 20: fold hands that only beat a bluff. 1 in 4 or more: call them, and switch the learner on as a version. This is in the playbook now (section 11 and prompt D).

### Where I would add to the review

1. **"No Galfond layer was shown to add points" is right, and entry 24 already says so from the other side:** switching off bluffs, the ICM chip weight or the field-based starting values moved the score by half a point or less. This entry adds one more part with no measured gain.
2. **That is a statement about our opponents as much as about the ideas.** Stand-ins that never bluff a river and call too much give nothing to a bluff-catcher or a bluffer. The same code against a field with real leaks could be worth points. We cannot know from here.
3. **On the day, Galfond's method is the loop between rounds, not code in the bot:** measure what the field does, find the largest leak, aim one version at it, and check that it paid. Sections 10 and 11 of the playbook are that method.
4. **For Hiếu and Huy's tested bot** the review says less of Galfond is in it. True, and no reason to change it tonight. Its exploits of seats that call too much or fold too much are the two that our measurements support.

**Open:**
- The learner is untested against any opponent that bluffs rivers, because we have none. A stand-in that bluffs a set share of rivers is the missing test opponent (the "caller duel" planned in the Galfond research).
- "Weak" is one threshold on one range. A thin value bet that looks weak would be counted as a bluff.
- Flop and turn bets are not learned from at all.
- In a variant, the range used to judge a shown hand is still the hold'em one.

---

## 29. Under ICM, do the later streets matter more? A plan across streets, measured (2026-11-11)

> **Sam:** Under icm model is this somewhat important to have multi street plan knowing that in later street decisions become more significance (hence we should over fold + over bluff early streets,, then over check more in the river to keep decision less significant/ induce bluff? Just a thought? Can you fix whatever gaps you find appropriate, then commit and push?

**Claude:** Half of it holds. **The later streets do carry the chips, and a call should be judged by the line it starts, not by its own price. But ICM is a small part of the reason, and of your three moves one survived the test, in a narrower form.** I built that one and it is in the sample bot as a switch.

### 1. How much ICM adds, by the share of our stack at risk

ICM makes a lost chip cost more than a won chip is worth. How much more depends on how much of our stack is in play. Chips lost per chip won (equal stacks unless noted, 50/30/20 payout):

| Share of our stack at risk | 5% | 10% | 25% | 50% | all of it |
|---|---|---|---|---|---|
| 8 players left | 1.01 | 1.02 | 1.06 | 1.12 | 1.25 |
| 5 left | 1.02 | 1.04 | 1.11 | 1.23 | 1.53 |
| 4 left (one more out and we are paid) | 1.03 | 1.05 | 1.14 | 1.32 | 1.86 |
| 4 left, we are second shortest and one stack is nearly out | 1.03 | 1.07 | 1.18 | 1.43 | 2.83 |
| 3 left (every place paid) | 1.01 | 1.02 | 1.06 | 1.13 | 1.33 |

What a weight does to a decision:
- A call at 2 to 1 needs 33% by chips. At weight 1.14 it needs 36%; at 1.32, 40%; at 1.86, 48%.
- A river value bet must win 50% of the times it is called. At 1.14 it must win 53%; at 1.32, 57%; at 1.86, 65%.

Now the streets. Bets of 60% of the pot on three streets cost 0.6, 1.3 and 2.9 flop pots. **The river bet is 60% of the whole line.**

| | Flop bet | Turn bet | River bet | The whole line |
|---|---|---|---|---|
| Early: 100 big blinds each, flop pot 6 | 4% of the stack | 8% | 17% | 29% |
| Late: 30 big blinds each, flop pot 6 | 12% | 26% | the rest | all of it |

- **Early in a table ICM adds 1 to 5% on any street.** It is not a reason to play the flop differently from the river.
- **Late in a table it adds 15 to 90% on the river.** There you are right. But at 30 big blinds or less most hands end before the flop, all-in or folded. ICM is strongest where the fewest streets are left.
- **The part ICM does support: weigh the line, not the call.** A flop call of 4% of the stack looks free. The line it opens is 29%.

### 2. Where the bot's chips go, by the line it took

New tool: `docs/track-a/sample-bots/street_report.py`. Big blinds won or lost per table, main field, 2,000 tables. The strong field gives the same picture.

| What the bot did after the flop | Hands per table | Big blinds per table |
|---|---|---|
| Bet at least once and never folded | 5.2 | **+52.6** |
| of which: bet the flop, the turn and the river | 0.7 | +17.2 |
| Only called and never folded | 0.6 | +5.4 |
| Only called, then folded on a later street | 0.9 | **−7.2** |
| of which: called the flop, folded the turn | 0.5 | −3.6 |
| of which: called flop and turn, folded the river | 0.2 | −2.8 |
| Bet, then folded on a later street | 1.4 | −9.7 |

- **All the profit comes from betting, and a third of it from betting all three streets.** Against these opponents the river is where we are paid.
- **The bot's calling loses.** About 1.4 hands a table, a net 1.8 big blinds lost. "Called the flop, folded the turn" is the worst single line.
- That line is your point in chips. The flop call was cheap, the turn bet was not, and the flop chips were given away.

### 3. Your three moves, each tested

The same tables with and without the change. Points per table, one standard error in brackets. 12,000 tables per field for the first three rows, 6,000 for the rest.

| Move | How it was tested | main | holdout | strong |
|---|---|---|---|---|
| Over-fold early, for every hand | on the flop and turn every chance of winning is multiplied by 0.80 in position and 0.70 out of position (the default is 0.92 and 0.82). It makes the bot bet less as well as call less | −0.53 (0.16) | −0.24 (0.15) | −0.32 (0.15) |
| The same, harder | multiplied by 0.60 and 0.50 | −1.50 (0.18) | −1.51 (0.17) | −0.91 (0.18) |
| **Over-fold early, only to seats that bet again** | the call looks one street ahead (below) | **+0.17 (0.13)** | **+0.20 (0.11)** | **+0.14 (0.12)** |
| The opposite: call and bet more early | multiplied by 1.00 and 0.95 | −0.16 (0.21) | not run | −0.46 (0.20) |
| Over-bluff early | bluffs allowed in 60% of spots (was 25%) and in pots up to half our stack (was 35%) | −0.10 (0.10) | not run | −0.19 (0.11) |
| Over-check the river | no value bet that wins under 65% when called | −0.21 (0.13) | not run | −0.08 (0.12) |

Reading it:
- **Over-folding early for every hand loses.** The simulator's opponents fold to a bet only 20 to 30% of the time. Folding more to them, and betting less into them, gives chips away. Playing looser than the default loses as well (−0.16 and −0.46), so the default sits near the best blunt setting: the gain has to come from choosing whom to fold to.
- **Over-folding to the seats that bet again gains a little: +0.17 on average (one standard error 0.07).** It is the same sign in all three fields. This is the narrow form of your idea, and the only one that paid.
- **Over-bluffing early loses a little: −0.10 and −0.19.** These opponents fold to a small bet 7% of the time and to a bigger one about a quarter of the time (entry 30). More bluffs into them are more chips given away. Against a field that folds to half its flop bets the sign could turn. That is a version to test on the day, not a default.
- **Over-checking the river loses a little: −0.21 and −0.08.** The value bets it removes were being called by worse hands. The ICM weight of part 1 is already inside every bet the bot makes, so the thin bets that ICM forbids were already gone.
- **Inducing a bluff by checking** was tested in entry 24 (the trap check: no gain) and in entry 28 (2% of the river bets these opponents showed were weak hands). There is nothing to induce from a field that does not bluff rivers.

### 4. What was built: a call that looks one street ahead

Switch `plan_calls` in `docs/track-a/sample-bots/holdem_bot.py`. It changes one decision: a call on the flop or the turn.

1. **A new counter per seat: after betting one street, how often does it bet the next?** It starts at 45% (a guess) and moves with what the seat does.
2. If he bets again, he does it with the better part of the hands he bet now. We then call again or give up, whichever is better. If he checks, he has the rest, and we usually see a showdown.
3. The call is worth: (he checks) × (our chance against the hands that check) + (he bets again) × (the better of calling again and giving up the flop chips).
4. **The ICM weight is taken for the chips of both streets together,** not for this call alone. That is the "weigh the line" point of part 1.

Example from the test (`check_plan_calls`): a pair of nines on K 8 3, facing a third of the pot. Version 1 calls. With the switch on, it folds to a seat that bets the turn nearly every time, and calls a seat that gives up on the turn.

What it does not do: it looks one street ahead, not two. It plans calls, not our own bets. A bluff planned over two streets (Galfond's point 3) is still absent, and part 1 says ICM argues against it: a second and third bet are where the weight is highest.

### 5. Your question in one line each

- **Is a plan across streets important under ICM?** For calls, yes, and it is measurable: +0.17 points per table. Most of the reason is chips, not ICM: the flop call buys a turn decision that costs twice as much.
- **Over-fold early?** Only against seats that keep betting. Not as a rule.
- **Over-bluff early?** Not against this field: about −0.15. Worth one version if the field folds to half its flop bets.
- **Over-check the river?** No: about −0.15 for dropping thin value bets, beyond what the ICM weight already removes. Never check the strong hands: three streets of betting is the bot's best line.
- **Keep decisions small late in a table?** Yes, and the bot already does: at 4 players left a river bet of half our stack needs 57% when called, not 50%, and that weight is in every bet and call it makes.

**Open:**
- All of this is against the simulator's stand-in opponents, who fold to a bet 20 to 30% of the time. A field that folds 52% (the first regional's average) changes the size of every number here, and possibly the sign of "over-bluff early".
- The "bets again" counter starts from a guess. The field's real figure is one more number to read between rounds (playbook, section 11).
- One street ahead only. Nothing here was run on the event's platform.

---

## 30. Version 2 of the sample bot: bet-size buckets, our own range, and the plan across streets (2026-11-11)

> **Sam:** Bet size buckets would be important to implement too i believe
> Model of our own range is good to build to for this mock excercise. This gives Hiếu Huy some template to build from?
> I am thinking we should have this as v2 model for the last 3 requests so that we can test it vs v1?
> Remember to log these part of our discussion

**Claude:** Built, as you describe it. **Version 1 is `holdem_bot.py` as it was. Version 2 is the same file with three switches on (`holdem_bot_v2.py`).** Because each part is one switch, the two versions play the same tables, and each part can be tested alone. In entry 28 I said I would not build the size buckets or our own range for Thursday. As a template for Hiếu and Huy, and tested as a version against version 1, that objection does not apply, so both are built.

### 1. What version 2 adds

| Switch | What it adds | Entry |
|---|---|---|
| `plan_calls` | A flop or turn call looks one street ahead | 29 |
| `size_buckets` | Bets are read, and made, in three sizes | this one |
| `own_range` | The range an observer would give us, and where our hand sits in it | this one |

### 2. Bet-size buckets

**Three sizes by share of the pot:** small (under 45%), mid, big (85% or more). A raise is measured against the pot after calling.

Reading the opponents:
1. **Folds are counted by the size the seat faced,** per seat and per street, next to the count for all sizes. The by-size count starts from a guess (folds to a small bet 12 points less often than to a mid one, to a big bet 10 points more) and moves with what the seat does.
2. **A big bet is given a narrower range** than a small one (three quarters as many hands; a small bet, a quarter more). This is a guess.

Making our bets:
3. **One size per situation, never per hand** (entry 9). The bot asks: against this seat's folding by size, which size does a typical value hand of ours want? Every hand we bet in that spot, strong or bluff, then uses that size.
4. **Only public information goes into the choice:** his range counted without knowing our cards, his folds by size, the stacks. So the size cannot give our hand away. My first build broke this: holding two kings on a king-high board changed the count of his hands and the bot bet a different size. The check `check_size_buckets` now holds eight hands in one spot and requires one amount.

What the stand-in field does by size (600 tables per field, counted from hand histories):

| | Folds to a small bet | to a mid bet | to a big bet |
|---|---|---|---|
| Main field, flop / turn / river | 7% / 5% / 7% | 23% / 20% / 23% | 26% / 17% / 24% |
| Strong field, flop / turn / river | 6% / 6% / 9% | 32% / 30% / 33% | 33% / 26% / 33% |

- **These opponents almost never fold to a small bet, and fold no more to a big bet than to a mid one.** So a small bet cannot be a bluff here, and a big bet with a strong hand costs no folds.
- The first regional looked different: one team folded 57% to bets under 40% of the pot, the leaders 22% (entry 3). **How a field folds by size is a number to read on the day, not to assume.**

### 3. A model of our own range

Until now the bot knew the opponent's range and its own two cards. It did not know what it looks like from outside.

**How it is built:** exactly as we build an opponent's range. Our seat and action before the flop set how wide it starts (the same table the bot opens from). Each bet or call since has narrowed it. On every board the bot can then say: **of everything we could hold here, this hand is in the top 5%, or the middle, or the bottom.**

It is used in three places:
1. **Which hands bet.** The top of our range bets for value. The bottom may bluff. **The middle checks:** hands that can win a showdown do not turn themselves into bluffs. Version 1 has no such notion: against a seat that folds to everything it bets any two cards.
2. **How many hands bluff.** No more than the size can carry: on the river, a bet of half the pot supports one bluff for every three value hands. More on earlier streets, and more against a seat that folds more than the bet needs. This replaces "bluffs are at most 25% of our spots", which was a count with no reason behind it.
3. **A floor under folding.** Against a bet of half the pot, theory says two thirds of our range must continue, or any two cards can bet us out. The bot never folds the top half of that share to one bet. In practice version 1 already calls with those hands, so this floor changed no decision in my test hands. Raised to the full share it lost 0.50 and 0.14 points per table in the main and strong fields: these opponents do not bluff enough to be called that wide.
4. It also supplies the "typical value hand" that picks the bet size in part 2.

### 4. Version 2 against version 1

The same tables, the same opponents, version 1's seat. Points per table, version 2 minus version 1, one standard error in brackets. 8,000 tables per field; version 2's own row is two sets of 8,000, and the last row is 6,000. No decision was replaced for being slow in these runs, so this is strategy alone.

| | main | holdout | strong | Average |
|---|---|---|---|---|
| **Version 2 (all three)** | **+0.42 (0.13)** | **+0.49 (0.13)** | +0.07 (0.13) | **+0.33 (0.08)** |
| Size buckets alone | +0.40 (0.18) | +0.19 (0.16) | +0.11 (0.18) | +0.23 (0.10) |
| Our own range alone | −0.13 (0.08) | −0.01 (0.08) | −0.04 (0.08) | −0.06 (0.05) |
| Plan across streets alone (entry 29, 12,000 tables) | +0.17 (0.13) | +0.20 (0.11) | +0.14 (0.12) | +0.17 (0.07) |
| Size buckets, every size given the same range | +0.29 (0.19) | not run | +0.02 (0.19) | |

- **Version 2 is ahead by a third of a point per table, four standard errors.** It is ahead in the main and holdout fields and level in the strong one. Its row is two separate sets of 8,000 tables per field; they gave +0.56 and +0.27, +0.44 and +0.54, −0.02 and +0.15.
- **The size buckets and the plan across streets each add about 0.2, and they add up:** 0.23 + 0.17 − 0.06 is 0.34.
- **Our own range adds nothing against these opponents and may cost a little.** Its job is to make us hard to read, and stand-in bots do not read. It also makes the bot bet less often: against a seat that folds, version 1 bets any two cards and the range model checks the middle.
- The narrower range for a big bet is about 0.1 of the buckets' gain, which is inside the noise.
- **Where the gain is, by line** (`street_report.py`, main field, 2,000 tables): the lines where the bot only calls went from −1.8 to −0.2 big blinds per table. "Called the flop, folded the turn" went from 0.54 hands per table to 0.31.

**Time.** One process, 300 tables: version 1's decisions take 14 µs at the median, 272 µs at the 99th percentile and 398 µs at the 99.9th. Version 2: 14, 515 and 638 µs. Two decisions in 48,000 went over 1 ms in each. Version 2 counts up to two more ranges on the first decision of a street; it skips them once a decision has used 350 µs. **Version 2 is about twice as slow where it is slow.** On a platform with a 1 ms limit that margin has to be measured there.

A note on the test itself: my first timing of version 2 showed 17 slow decisions against 2. The cause was the test runner, which kept 300 finished bots in memory while the second version played, and Python's memory clean-up paused on them. The runner now frees them first.

### 5. How Hiếu and Huy can use it

- **As a template.** Each part is one switch and one or two marked blocks in `holdem_bot.py`. The docstring of `holdem_bot_v2.py` and the README say where each block is. The three ideas carry over to the tested bot one at a time.
- **As a version on the day,** never as a replacement: `VERSIONS = [dict(), V2]` with `WEIGHTS = [80, 20]` in the table-number test (entry 27). A difference of 0.33 points per table is too small to see on 2,000 tables in one round (that needs about 0.9). It can only be confirmed over several rounds, or by a field that suits it better than our stand-ins do.
- **The two numbers version 2 needs from the field:** folds by bet size, and how often a seat that bet one street bets the next. Both are in the playbook's list for between rounds.

**Open:**
- Every starting value in the buckets and the range model is a guess: the by-size fold offsets, the narrower range for a big bet, 45% for betting again, the bluffs-per-value-hand multipliers. None is tuned.
- Our own range is the range a careful observer would give us. The stand-in opponents are not careful observers, so the parts that protect us from being read (one size per spot, a bluff count the size can carry) can show no gain against them. They are insurance against teams that read hand histories, from round 3 on.
- Version 2 has not been tried in the three-card variant. The variant bot inherits the switches, but our own range there would need the exposed card.
- Version 2 has not played Hiếu and Huy's tested bot, and nothing has run on the event's platform.

---

## 31. What to fetch from a GTO solver the night before (2026-11-11)

> **Sam:** Hiếu Huy might have access to gto solver and hence can store some output / scenarios for standard holdem. Can you help build a guide on what they can fetch that will be most useful for their task tomorrow. Be specific with your requests in your guides. Put that guide in a md format

**Claude:** The guide is [solver-fetch-guide.md](solver-fetch-guide.md). It is a list of exact solves to run and exact numbers to write down, with the file format and a prompt that turns the files into a table for the bot. This entry is the reasoning behind it.

### What a solver is good for here, and what it is not

A solver gives play that cannot be exploited. Our field is bots with leaks. So it is useful for three things, in this order:

1. **All-in decisions by ICM.** Our largest measured gain is here: Hiếu's cap on calling all-ins was worth 1.5 to 7 points per table.
2. **Starting values** for numbers the bot now guesses: folds by bet size, how often a seat bets again, how many bluffs a size carries. Version 2 (entry 30) added three such guesses today.
3. **The best reply to a known leak,** by locking the opponent to what we measured and solving the other side.

It is not useful for storing play hand by hand after the flop: 1 ms per decision, a twist that changes the cards, and up to eight players where a solver plays two.

### Three rules for everything saved

- **A percent next to every range.** "Jam the top 23%" survives a twist, because the bot ranks the variant's hands itself. A 169-hand grid does not.
- **Numbers, not strategies.** One line per situation.
- **In the bot's format tonight,** so the build hour spends no thought on it.

### What the guide asks for

| Set | What | Size | Time |
|---|---|---|---|
| A | All-in or fold with ICM | 17 stack setups: 8, 6, 5, 4 and 3 players, equal and unequal stacks, the bubble, a stack that is nearly out. Jam percent per seat, call percent per caller | 45 min |
| A, items 5 to 7 | **The same calls against a jammer at half and at twice his equilibrium range, and jams into callers who call the top 2.5%** | 5 setups | in the 45 |
| B | Two players left | Two charts of 169 numbers, and 12 numbers at each of 15, 25 and 40 big blinds | 15 min |
| section 11 | Twenty known answers, and ICM values for three setups | For `check_bots.py` and for testing our ICM against an outside source | 10 min |
| C | Opening and re-raising with ICM | 7 setups, 5 numbers each | 45 min |
| D | After the flop, as frequencies | 3 spots, 14 numbers each. Every number names the bot setting it replaces | 60 min |
| F | The opponent locked to a leak | 4 leaks: never folds, folds too much, never bluffs the river, bets 90% when checked to | 60 min |
| E | One spot with ICM on and off | Checks entry 29 against a solver | 20 min |

**With one hour: A, B and the known answers.**

### The three points I would stress to Hiếu and Huy

1. **Equilibrium calling ranges are too loose for this field.** The first regional's write-up said so of their own solved charts: real bots jam tighter than theory. That is why set A asks for the call against a jammer at half his range. Between rounds, the field's jam and call rates choose the column.
2. **The solver's table enters as a version, not as the bot.** Hiếu's measured rule (call with the top 2.5%, 15% with two left) stays version 0 until a table beats it on points.
3. **Expect little from the postflop numbers.** Changing the sample bot's starting values moved its score by half a point or less (entry 24). A solver will say a caller folds 30% to a small bet; our stand-ins fold 7%. The field's number replaces the solver's after one round.

### What I left out, and why

- Play by hand after the flop, pots with three or more players, cash-game ranges without ICM, trees with more than three bet sizes. Each is in section 13 of the guide with its reason.

**Open:**
- I do not know which solver they have. The guide names kinds of tools and says to check; I have not verified any tool's features or its terms on exporting.
- The payout, blinds and stack are our simulator's assumptions. The guide asks for two other payouts for the two bubble setups so the direction of a change is known.
- Whether stored tables are allowed, and how large a file may be, is a question for a Gamemaster (added to the playbook).
- None of this is tested. The all-in tables in particular could be worth more than the half point the other starting values showed, or nothing.

---

## 32. How close is version 2 to a GTO solver? A grade by part (2026-11-11)

> **Sam:** This was all to prepare for the actual day. On the day they will follow our playbook to start everything from scratch per competition rules. Per your estimate, how close would this v2 standard holdem bot to GTO solver. Give me a A-F grade? This is ignoring the constraint for 1ms per decision

**Claude:** **D overall.** I first answered D+. Codex's separate review gave D, and three of its points changed part grades below; entry 33 has the comparison. First-in play before the flop is the one part above D. This is an estimate: I read the bot's rules against equilibrium numbers, and no solver was run. The bot is built as the best reply to a field with leaks, so the largest gaps are there by design. The last column of the table says which, and entry 33 lists every one. Moving the two largest toward equilibrium changed nothing against our stand-in opponents (tests at the end).

### The scale, and what "GTO" can mean here

- **A:** a solver's own output. **B:** a bot built from solver tables, or a strong professional. **C:** a sound simplified strategy. **D:** sensible rules with holes a solver does not have. **F:** far from equilibrium.
- A solver solves two players. For eight players with prizes there is no single equilibrium to be close to, and no public tool solves play after the flop for eight. So each part is graded against the two-player or before-the-flop solution for that part.

### By part

The last column says why the part differs from equilibrium. **Exploit:** on purpose, to take points from the field we expect. **Game:** the prizes; a solver given the prizes would move the same way. **Build:** a shortcut for the build hour and the time limit. **Guess:** a starting value nobody chose on evidence. Entry 33 has the full list.

| Part | What version 2 does | What equilibrium does | Grade | Why it differs |
|---|---|---|---|---|
| All-in first, at 10 big blinds or less | With two players left: top 50% at 10 big blinds, 64% at 6. With more seats behind: 36% down to 13% | With two players left, by chips: 59% at 10 big blinds, 70% at 6 (computed, entry 33). Other seats not checked | B- | Guess, on the tight side |
| Opening raise | 2.2 big blinds with 10% (seven behind) up to 30% (button) and 40% (small blind) | About 13% up to 45% by chips at 100 big blinds (from memory); tighter with ICM | C+ | Guess, on the tight side. **Exploit** where it widens to 60% against seats that always fold |
| ICM count | Malmuth-Harville on every all-in, a loss weight on other bets | The same model in the before-the-flop ICM solvers. A count is an input, not a strategy | C (the arithmetic alone: B+) | Game |
| Calling an all-in | Top 4% of hands; 15% with two players left; 30% against a jam of 6 big blinds or less | With two players left, by chips: 38% against a 10 big blind jam, 56% against 6 (computed). Fewer with ICM; not measured | D to F | **Exploit** (the field jams tight), and Game |
| Facing a raise | Calls with the top half of the raiser's range, in position or in the big blind: 15% against a 30% button raise. The small blind continues with 6% | The big blind continues with more than half his hands against 2.2 big blinds (from memory) | D | Guess. Tested below: level |
| Which hands bet, and what size | Chance of winning against an estimated range; one of three sizes per situation; nothing above the pot; no planned check-raise | Small bets with the whole range on dry boards, bets above the pot with strong-or-nothing ranges, mixes | C- | Build |
| Bluffs | At most 25% of spots, none against two or more players, on the river only after four observed folds | A river bet of 66% of the pot carries 28% bluffs | D | **Exploit** (the field calls too much) |
| Facing a bet after the flop | Calls when the chips say so against a range that bluffs the river 8% of the time. Version 2 adds a floor at half of what theory must defend, and looks one street ahead | Continues with 60% of hands against a bet of 66% of the pot, with every later card and bet counted | D+ (version 1: D-) | **Exploit** on the river (the field does not bluff it). Build for the rest |
| Ranges, his and ours | Widths narrowed by a fixed share after each action. Our own range is what an observer using that same method would give us, not what our rules really produce | Exact ranges that follow from both players' strategies | D | Build |
| Mixing | None. The same cards in the same spot always give the same action | The same hand takes two or three actions at set frequencies | not graded | Build. A fixed action is not wrong in itself |

### What a perfect opponent would do to it

1. **Jam any two cards with two players left at 10 big blinds.** We call with 15%, so he wins the blind 85% of the time: +0.39 big blinds per hand he has the button. Against the equilibrium caller the same play loses 0.12. (Computed from the bot's own tables, entry 33.)
2. **Raise any two cards on the button.** Both blinds fold about 80% of the time; he needs 59%. About +0.75 big blinds each time until our read of that seat widens (after 12 of his hands), then about level. (A hand calculation.)
3. **Bet two thirds of the pot on most rivers.** He needs us to fold 40%. Version 2 only promises to call with the top 30% of its range.

A program that computes the best reply would find more. The published test of this kind (Lisy and Bowling, 2017, from memory) beat the leading solver-built bots of its day by more than a bot that folds every hand loses, 0.75 big blinds per hand. By that strict measure every hand-written bot is an F, ours included. The D is for how much the play resembles a solver's, part by part.

### Why the 1 ms limit is not what holds it back

- The limit decides how wide a range the bot counts (60% of hands at most) and cuts off slow decisions. Lifting it changes no grade above.
- The design is the reason. The bot estimates what each seat does and plays the best reply to that. A solver assumes a perfect opponent.
- With no time limit, a bot near GTO would be a different program: search during the hand from stored solutions, as Pluribus did. It would not be this bot with more time.

### Does moving toward GTO pay? Two tests

Version 1 with one gap moved toward equilibrium, against version 1 on the same tables. Each figure is one run of 3,000 tables, in points per table with one standard error in brackets:

| Change | Main | Holdout | Strong | Average |
|---|---|---|---|---|
| Calls a raise with twice as many hands (`flat_share` 1.0) | +0.73 (0.31), +0.06 (0.30) | -0.56 (0.27), -0.29 (0.26) | -0.24 (0.31), -0.33 (0.31) | **-0.10 (0.12)** |
| Three times as many (`flat_share` 1.5) | +0.38 (0.35) | -0.36 (0.33) | +0.02 (0.35) | +0.01 (0.20) |
| Calls all-ins with up to the top 20%, 37% with two players left | +0.00 (0.14) | not run | -0.02 (0.15) | -0.01 (0.10) |

- **Wider calls of a raise: no gain.** The first run showed +0.73 and five more did not repeat it. The main field is up, the holdout and strong fields are down, and the average over 18,000 tables is level. Version 2 with the same change gave the same pattern (+0.87, -0.06, +0.02 against version 1, where version 2 alone gave +0.56, +0.44, -0.02).
- **Wider all-in calls: no change at all.** In the sample bot the cap does not decide. The ICM count, against the tight range we give a jammer, already refuses the same calls. So the distance from equilibrium sits in that assumed range. (The 1.5 to 7 points for the cap were measured on Hiếu's bot, not this one.)
- **Reading:** against opponents that do not look for the gaps, moving toward equilibrium neither pays nor costs. No setting was changed.

### What this means for tomorrow

- They start from an empty file, so what carries over is the list of parts and the order to build them. The parts nearest equilibrium are also the cheapest to rebuild: the all-in table and the ICM count on all-in calls. Those are sets A and B of [solver-fetch-guide.md](solver-fetch-guide.md).
- The gaps cost points only against a team that finds them. The signs between rounds: a seat that jams or raises far more often than cards allow, or a seat that bets most rivers against us. The reply is a wider call against that seat, not a move toward GTO everywhere.
- Asked by a judge, the accurate description is "the best reply to the field we measured, with ICM", not "GTO".

**Open:**
- This is an estimate. No solver was run. The numbers for two players at 6 and 10 big blinds were computed afterwards (entry 33); the opening ranges, the big blind's defence and the 2017 test are from memory.
- No best-reply program was run against the bot, so its loss to a perfect opponent is not measured.
- The two tests are against stand-in opponents, which do not look for these gaps.

---

## 33. Codex's grade compared with mine, and every deviation labelled (2026-11-11)

> **Sam:** Codex did the same analysis. Can you review to see if you agree / disagree. Also make sure that we clearly label the intentional deviation for exploitative purpose in the log

**Claude:** I agree with Codex's grade and its main point. Its review is [section 8 of the feedback file](strategy-feedback-2026-11-11.md): **D**, where I had D+. The log now carries one grade, D. Three of its points changed part grades in entry 32. It does not separate the gaps we chose from the ones we did not, so that list is below.

### Where we agree

- **The central gap.** A solver works out both players' strategies together. Our bot estimates what a seat will do and answers that. Lifting the time limit changes nothing.
- **Bet sizing C-,** for the same reason: the size is chosen for one typical value hand, not for the whole range.
- **Looking ahead, balance and defence: D.** One street, a fixed next bet, chosen floors and multipliers.
- **The reference has to match the game.** Eight players and prizes; the two-player chip solution is not automatically the target.
- **+0.33 against version 1 says nothing about distance to GTO.**

### Where Codex is right and I changed entry 32

| Codex's point | What I had | Now |
|---|---|---|
| An ICM count is an input, not a strategy | ICM count B+ | C as a part of the strategy; B+ for the arithmetic alone |
| The chip solution is the wrong reference for all-in calls | F against 37% by chips | D to F. With prizes the equilibrium caller is tighter too; how much is not measured |
| A list of hands by strength is not an equilibrium range | First-in grades from percentages alone: B+ and B- | B- and C+. The percent can match while the hands differ |
| Our "own range" is an observer's estimate, not what our rules really produce | Not graded | A row of its own, D |
| A fixed action is not wrong in itself | Mixing: D | Not graded |

With those changes the plus has nothing left to stand on.

### Where I would add to Codex's review

1. **One D for all play before the flop hides two different things.** First in, the bot is near the chip solution. Facing a raise or an all-in, it is far from it, mostly on purpose.
2. **A few things are now measured.** Codex says nothing is, which was true of its review.
   - The two-player jam-or-fold solution by chips, from the bot's own equity tables. Both sides are limited to "the top X% of hands" and card removal is ignored.

     | Stack | Equilibrium jam | The bot jams | Equilibrium call | The bot calls |
     |---|---|---|---|---|
     | 6 big blinds | 70% | 64% | 56% | 30% |
     | 8 big blinds | 65% | 57% | 46% | 15% |
     | 10 big blinds | 59% | 50% | 38% | 15% |

   - Jamming any two cards into our 15% call at 10 big blinds earns +0.39 big blinds per hand. Into the equilibrium caller it loses 0.12.
   - Moving two gaps toward equilibrium changed nothing against the stand-ins (entry 32).
3. **What Codex asks for before a number can be given is right,** and tonight it is not possible without a solver: the points lost by the bot's action across its whole range in matched spots, and a best reply against it. Sets A and B and the twenty known answers of [solver-fetch-guide.md](solver-fetch-guide.md) are the first step.

I have not opened the three outside links Codex cites.

### Every difference from equilibrium, with its label

Five labels:

- **EXPLOIT:** on purpose, to take points from the field we expect. It is a bet on the field and can be wrong.
- **GAME:** the prizes. A solver given the prizes would move the same way.
- **PROTECT:** on purpose, toward equilibrium, as insurance against a team that reads us.
- **BUILD:** a shortcut for the build hour and the 1 ms limit. Not a view about the field.
- **GUESS:** a starting value nobody chose on evidence.

**EXPLOIT, fixed. These three are bets on the whole field and do not correct themselves. Check each between rounds.**

| | What the bot does | Equilibrium | What it assumes about the field | It ends when |
|---|---|---|---|---|
| E1 | **Calls all-ins with few hands.** It gives a jammer a tight range (55% of hands for a jam of 5 big blinds or less, then 40, 28, 18, 10 and 6% as the jam grows; half that after a re-raise). On top: `jam_call_cap` 4%, 15% with two players left, 30% against 6 big blinds or less | 38% at 10 big blinds with two players left, by chips | Bots jam tighter than theory: the first regional's write-up [1, 31]. Hiếu measured the cap at +1.5 to 7 points per table on his bot | The field's first-in jams at 10 big blinds or less come from more hands than the range we give them. Read the hands shown at all-in showdowns |
| E2 | **Folds to river bets a solver would call.** It assumes 8% of river bets are bluffs (`bluff_prior`, river) | 28% bluffs in a bet of 66% of the pot | "Nobody bluffs the river": Sequoia's own lesson [20, 23]. Our stand-ins showed 2% weak hands [28] | Weak hands are more than about 15% of shown river bets. Then switch on `learn_showdowns`, or raise the 8% |
| E3 | **Bluffs little.** `bluff_cap` 25% of spots, none against two or more players, on the river only after four observed folds, none once the pot is 35% of our stack | A quarter to a third of bets are bluffs | The field calls too much. The stand-ins fold 20 to 30% to a bet [30]; bluffing more early lost 0.10 and 0.19 points per table [29] | Folds to a bet are more than the size needs: 25% for a third of the pot, 40% for two thirds, 50% for the pot |

**EXPLOIT, by seat. These follow what each seat does, so they end by themselves when the seat changes.**

| | What the bot does | Source |
|---|---|---|
| E4 | Raises 60% of hands (`steal_pct`), and jams 1.5 times wider, when every seat behind folds nearly always | [7]: about 1 point per table |
| E5 | Re-raises as a bluff only after four observed folds to re-raises, never outside the top 25%. Starts at 70% folds (`fold_3bet`) | [21]; the first regional's strong teams folded 81 to 87% |
| E6 | Calls lighter against a seat that bets when checked to more often than it can have a hand. The trap check (`trap_min`) is the same read and is off | [23] |
| E7 | Folds on the flop and turn to seats that bet again on the next street (`plan_calls`) | [29]: +0.17 |
| E8 | Picks the bet size from this seat's folds by size (`size_buckets`) | [30]: +0.23 |

**GAME**

- The ICM count on every all-in and the loss weight on other bets. Tighter than the chip solution, as it should be. The extra `icm_margin` of 0.15 points on top is a guess.

**PROTECT**

- One bet size per situation, never per hand [9].
- Our own range, the floor on folding (`defend_share`) and bluffs taken from the bottom of the range [30]. Against the stand-ins this cost 0.06 points per table. It is there for teams that read us.

**BUILD**

- No mixing. One street ahead, not every later card. The bet size chosen for one typical value hand. Ranges narrowed by fixed shares. Our own range as an observer would see it. A flat 15% off per extra player. No range wider than 60% counted. Three sizes, none above the pot. No planned check-raise. One list of hands by strength for every purpose.

**GUESS**

- The first-in tables (`open_pct`, `jam_pct`): tighter than the chip solution, 50% against 59% with two players left. The direction is the one ICM pushes; the size was not derived.
- Calls and re-raises facing a raise (`flat_share`, `threebet_value_share`). Tested in entry 32: wider is level.
- `size_q`, the starting rate for betting again, the starting folds to small and big bets, `bluff_mult`, `defend_share`.
- `realize_ip` and `realize_oop`: the 6th-place team's figures from another regional.

### One line for the team

The bot is far from GTO in three places on purpose (E1, E2, E3). Each is a bet on the field with a number that ends it. The rest of the distance is shortcuts and guesses, and against the stand-ins closing it earned nothing.

**Open:**
- The thresholds that end E1 to E3 are judgments, not measured switch points.
- The jam-or-fold check is for two players, by chips, top-X% strategies only. With prizes and more players the equilibrium is tighter; by how much needs a solver.
- Codex's review and mine are both readings of the code. Neither measured the points lost to a solver's play.

---

## 34. Second round of intel: Boston, the public starter kit, and the real field (2026-11-11)

> **Sam:** Once done, do another round of intel hunting, especially for the 2nd contest in Boston that we got some but not a lot intel in the last search. Feel free to use Sam personal profile chrome for this task.

**Claude:** This search found far more than the first. Everything is in [intel-earlier-regionals.md](intel-earlier-regionals.md), under "Second round of intel", with a source for each fact. This entry is what it changes for us.

### What was found

- **Sequoia's Boston recap** and posts by five Boston participants, one with a photo of the final standings.
- **Five public GitHub repositories** from teams at the first two regionals. Two contain the organisers' starter kit: the rules file, the SDK, the engine. One is a Boston team's eight bot versions.
- **Two charts from Sequoia** on how the Bay Area field played.

One rule frames all of it. A Bay Area team's capture of the organisers' pages says **all code must be written during the event**, with code review. The repositories are for learning the interface tonight. No code from them, and none of ours, goes into Thursday's bot.

### Boston

- **The variant was a flop auction.** Five candidate cards are shown. Each player bids from a separate balance of 1,000 "flop chips", one number per card. The top three become the flop. No ante.
- **Bids rose all night:** 28 chips on average in round 1, 66 in the last (Sequoia). The team that won the regional was noted for "aggressive play and larger auction payments".
- **231 teams ranked. Fifth place 641.48, sixth 640.89.**
- **Round 6 counted 13 times,** not 6. The photo says so, and its arithmetic checks: 0.60 points per table gained 7.8.
- **About 20 points per table for fifth place** in round 6 (the teams just behind scored 19.82 and 19.38). The Bay Area's fifth place averaged 18.2.
- **How a qualifying team worked:** Codex and Claude Code side by side, each checking the other; twelve versions in the night; a local arena; a study of the leader's play from the hand histories. Its member's summary: "couldn't get cfr working well enough in time, but tons of stats, a few good heuristics, and fast testing got the job done."

### Pittsburgh's variant

- **It will be new.** A Sequoia partner on Nov 9: "Two more regionals to go, two new variants incoming."
- The engine can deal more hole cards, hide and expose cards, add any decision phase, and run **more than one board**. One team's notes add an **exchange** phase.
- Used so far: an extra card with discard and expose; a bidding phase with a second chip balance.
- **My inference:** several boards, or exchanging cards, are the features left. Tonight's rehearsal could use one of them.

### What it changes in our conclusions

**1. The round weights.** With 1 to 6, rounds 5 and 6 are 52% of the total. If Pittsburgh uses Boston's last weight and the others are 1, 2, 3, 5, 8 (my guess for the others), rounds 5 and 6 are 66% and round 6 alone is 41%. "Test early, lock late" [18] gets stronger: rounds 1 to 3 together would be 19% of the total. Ask for the weights in the first minute.

**2. The bar.** About 20 points per table for fifth, and a 0.59 gap. We wrote 18 [11, 22].

**3. Our simulator is too kind to passive play.** In the Bay Area practice round, five bots that never put a chip in scored 9.25 to 10.77 points per table. In our simulator the same play scores 22 [24]. Our stand-in opponents knock each other out much faster than the real field did: the real field's median bust was hand 61, and the top teams' was hand 79.

- This does not undo "survival is worth more than chips" [2]. ICM still says so.
- It does undo any reading of our numbers as "doing little scores well". In the real field doing little scored below the fair share.
- It weakens every result of ours that depends on how often opponents fold or bust. That includes the two tests in entry 32.

**4. The three fixed exploits of entry 33, against the real Bay Area field.**

| | Our bet | What the real field did | Verdict |
|---|---|---|---|
| E1 | Call all-ins with few hands | At 12 big blinds or less the field jammed 15 to 18% of hands, the top ten 30%. Our assumed range is 28% at 10 big blinds | **Holds** |
| E2 | Fold to river bets | Sequoia: "nobody bluffs the river" | **Holds** |
| E3 | Bluff little, because the field calls too much | The field folded to 46% of bets after the flop (corrected in entry 35). Heads-up flop bets by the raiser took the pot 45 to 78% of the time, depending on size. The top ten bet the flop 74% of the time after raising | **Wrong for that field.** Its "ends when" number, 40% folds to a two-thirds bet, was passed |

And one leak of that field we do not use at all: **it folded too much before the flop.**
- Jams were called 10 to 18% of the time.
- All-in re-raises over one open, at 15 to 50 big blinds, took the pot 74 to 78% of the time. Top teams re-raised 29 to 46% of the time from the big blind against late opens, mostly all-in. One mid-table team re-raised 2%.
- Two leaders opened 90% of small blinds and 67% of buttons. Our table opens 40% and 30%.
- Against this: the 6th-place team lost points with wider steals (-1.2, s.e. 0.95) and opened the button 38% [11]. Sequoia's chart puts winners in every corner.

**So three candidate versions for the first rounds, each one switch:**
1. **Bet the flop** heads-up when we raised before it, about three times in four, half to three quarters of the pot.
2. **Re-raise all-in from the big blind** against a late open with the top quarter of hands, at 15 to 50 big blinds.
3. **Open wider late:** button 55 to 65%, small blind 75 to 90%.

I did not test these in our simulator, on purpose. Its opponents fold to 20 to 30% of bets, so it would say no to all three, and point 3 above says why that answer cannot be trusted. Pittsburgh's field decides: read the fold rates in the first practice round.

**5. What correlated with points in the real field.** Opening (+0.43), betting the flop after raising (+0.40). Against: limping (-0.46), seeing flops (-0.47), going to showdown (-0.41), calling (-0.38). In short: raise or fold, rarely call.

### What it changes in the build

1. **All state for a table lives in the `memory` bytes.** Any copy of the bot may answer any table. Our sample bots keep counters in the object; that does not run on the platform.
2. **A raise is "raise to": the total bet for the round.** There is no bet action. Check is illegal when facing a bet and becomes a fold.
3. **Payouts can differ by table.** Read `state.config.payouts` every time.
4. **The kit's `icm()` gives a busted stack 0** even when its place is paid. Pay busted seats from `state.bust_order`; call `icm` on live stacks only.
5. **The 100 ms reserve is real, and the upload test does not have it.** Test with the reserve at zero.
6. **Count fallbacks.** One team's wrapper hid a crash and the bot folded 70% after the flop for a whole run.
7. **`call` is legal for the big blind in an unopened pot.** Two teams limped every playable hand because of it. Handle the open before the call.
8. **An upload that passes goes live by itself.**
9. **The version test assigns by seat.** The bot sees `state.config.seat`, and the hand history gives our seat at every table. It does not give the `table_id` the bot sees. Results by table exist only in the hand history, which was ready minutes after a round at the Bay Area.

### What the teams got wrong, in one list

- Tested against their own bots and the kit's two examples; the gains did not carry over.
- Trusted 32 tables.
- Ran several AI sessions on one laptop and got fake timeouts and two files both named "v6".
- Changed three things at once.
- Wrote the twist's rule last, then ignored the twist's information in the ordinary decisions (630 river calls that could not win).
- Chased a side prize at 4.45 points per table.
- Spent prep on a plan the kit then made useless.

**Open:**
- Four agents read the repositories; I checked only the Boston bot's main file myself. On the day the kit handed out in Pittsburgh is the authority.
- The field facts are from the Bay Area's practice round and two teams' scored rounds, with a different twist. Pittsburgh's field is new, and it has had the same repositories to read.
- Only the 13 in Boston's weights is shown. The other five are my guess.
- Our simulator was not recalibrated. Its opponents should fold more and bust later; that is a day's work we do not have.
- The three candidate versions are untested.
- Boston's auction: who pays, whether bids are public and how ties break were not found.

---

## 35. Checking the second round of intel, and the three versions run in our simulator (2026-11-11)

> **Sam:** can you overcome those limits yourself?

**Claude:** Partly. Entry 34 ended with four limits. Two are now closed, one is closed as far as my tools allow, and one cannot be closed by anyone before Thursday.

### 1. "The agents' readings were not re-checked": closed for everything a decision rests on

I read the original files myself for each fact the playbook now depends on.

- **Confirmed word for word:** no state in the bot object; the 64 KB memory; 1 ms and a 100 ms reserve per table; check, else fold, on failure; a raise amount is the round's total bet; payouts can differ by table; the kit's `icm()` gives a busted stack 0; seat order within a table is random; the hand history gives our seat.
- **The rule on code is firmer than I wrote.** It is the organisers' "Know Before You Go" email, as a team quoted it: "Pre-written code or bots are not allowed; all code must be written during the event."
- **One figure of mine was wrong.** The Bay Area field folded to **46%** of bets after the flop in the practice round, not "52 to 55%". (55% is the top ten's own rate; 52% is the 6th-place team's figure for flop bets in scored rounds.) The conclusion holds: a bluff of two thirds of the pot needs 40%. Entry 34, the intel file and the playbook are corrected.
- **The top ten played 38% of hands,** not 35%.

**New from the same files:**
- Practice runs of about 1,000 tables came **every 10 minutes during the build hour** at the Bay Area. A bot uploaded at minute 15 has field data by minute 25.
- Each team gets a **build machine** set up like the tournament's. Time the bot there.
- A team with **no active bot scores zero** for the round.
- **Our own bot can sit at a table as a filler** that does not score. Leave those tables out of the version count.
- Flop bets against **two or more players** were about break-even, and so was a **second bet on the turn**. The gain was in the first bet, heads-up.
- All-in re-raises paid at 15 to 50 big blinds and **lost above 50**. The fold rate fell 8 to 10 points per extra player still to act.
- Opening to 4 big blinds earned twice what 2.5 did.

### 2. "Reddit, Facebook and Discord were not searched": Facebook done, the others not possible

- Facebook: searched, nothing about the tournament.
- Reddit: both of my tools refuse it under a safety restriction. I did not look for a way around that. Someone should search r/poker and r/csMajors by hand.
- Discord: not searchable from outside.
- The tournament site's own Getting Started and Format pages need a sign-in. Hiếu and Huy can read them tonight; I cannot.

### 3. "Text files with kit source were left on disk": closed

Deleted, after one last check against them.

### 4. "The field numbers come from another regional": cannot be closed. What I could do instead

**First, is our simulator's blind schedule the reason check-and-fold scores 22?** No.

| Opponents | Blinds | Sample bot | Check and fold |
|---|---|---|---|
| Main | ours | 29.3 | 22.0 |
| Main | the event's | 30.2 | 21.3 |
| Strong | ours | 27.3 | 23.5 |
| Strong | the event's | 26.7 | 23.0 |
| Tight mix | the event's | 26.7 | 19.4 |
| Only tight styles (nit, tight, fixedtag) | the event's | 27.0 | 13.5 |

1,600 tables each; one standard error is 0.2 to 0.5. The real figure for check-and-fold was about 10.

- The opponents are the reason. Even our tightest styles bust each other faster than the real field.
- Our sample bot scores 26 to 30 against all of them. The real top ten scored 22. **Our stand-ins are weaker than the real field by something like 5 to 8 points per table,** so no absolute score of ours means anything on the day.

**Second, the three versions of entry 34, run anyway** against the three mixes that fold most. Version 1 is the base; 3,000 tables each; points per table with one standard error.

| Version | Only tight styles | Tight mix | Strong |
|---|---|---|---|
| No cap on bluffs | +0.34 (0.17) | -0.06 (0.16) | -0.20 (0.14) |
| Wider late opens (small blind 85%, button 60%, cutoff 35%) | +1.08 (0.48) | +0.04 (0.44) | +0.42 (0.42) |
| All-in over any raise up to 50 big blinds with the top 25% | **-2.44 (0.36)** | **-2.48 (0.31)** | **-1.94 (0.28)** |

What this says, and what it does not:
- **Wider late opens never lost.** It becomes the first version to try.
- **More bluffs follows the opponents' folding:** up against the tightest, down against the rest. That is the playbook's rule already: measure folds, then lift the cap.
- **The all-in re-raise lost heavily.** My switch is blunter than the idea (every seat, every raise, not the big blind against a late open), and these opponents call more than the Bay Area field did. But it shows the cost of being wrong: two points per table. **It moves to last, on one seat's worth of tables, and only after Pittsburgh's fold rate to re-raises has been read** (three in four at the Bay Area).
- None of this says what Pittsburgh's field will do.

**The order to try, corrected:**
1. Wider late opens.
2. Bet the flop heads-up after raising, once the practice round shows folds above what the size needs. One bet; no second bet on the turn without a hand.
3. All-in re-raise from the big blind against a late open, 15 to 50 big blinds, only if folds to re-raises are near 75%.

**Open:**
- Not re-checked: the platform's API details, the timing constants, and the teams' local test results.
- A simulator that matches the real field would need new stand-in opponents built from the practice-round table in the intel file. Not done.
- Reddit.
