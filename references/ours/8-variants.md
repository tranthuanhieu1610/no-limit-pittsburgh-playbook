# 8. Variants: how we might handle each kind of twist

**Why this file:** the variant is the one part nobody can prepare in detail, and misreading it poisons everything built on top (hand rankings, call thresholds, ICM). These notes are first thoughts per family, so the first ten minutes go into checking them against the real rules instead of starting from nothing. They are suggestions; the real rules decide.

Built from Sam's variant list (strategy log, entry 14), the Bay Area write-up, the second round of intel, and our timings on the build machine. Both regionals kept the 52-card deck, a five-card board and normal rankings, and added **one new decision or one new piece of public information** (Bay Area: an extra card, a discard and an exposed card; Boston: a flop auction). The organizers said "two new variants incoming" for the last two regionals. The kit's engine can also express **more than one board** and **exchanging cards**, which have not been used yet, so Sam's guess is one of those for Pittsburgh. Expect the new phase to arrive with its own `state.phase` name, its own action kind, and a default the engine plays when the bot fails.

## How to approach any twist

1. **Classify it** with the seven questions (`3-scenarios.md`, tree 1).
2. **Make its decision safe first:** legal, never late, better than the platform's timeout default.
3. **Rebuild what it changes:** usually the starting-hand ranking (by quick simulation) and the call thresholds.
4. **Split its refinement in two:**
   - what can be **computed without knowing the field** (which card to keep, what winning an auction is worth): do it by simulation in the kit's simulator during the build;
   - what depends on **how the field plays it** (do they believe shown cards, do they overbid): read it from the hand histories.
5. **Gauge how much it matters, if the kit's simulator is fast enough:** a few hundred tables, naive rule against computed rule. A big gap means more time on the variant; a small one means back to the poker base. If the simulator is slow, skip this and judge by how often the decision comes up and how many chips ride on it.

What carries over to every twist: ICM with the payout as an input, per-seat counters, the price arithmetic, the time discipline, counting with `evaluate` wherever it still ranks hands correctly.

## Hole-card twists (most likely; the Bay Area was one)

**Three or four hole cards, use any.**
- Everyone's hands get stronger, so top pair is weaker than usual. Thresholds by share of the range beaten travel better than thresholds by hand name.
- eval7's range functions take two-card hands only; a small Python Monte Carlo (50 to 100 samples, about 120 to 230 µs) is the realistic substitute.
- Rank starting hands again by simulation, 8-handed.

**Discard one (before or after the flop).**
- The discard is a small search: value each possible keep, take the best. With three cards and 25 to 50 samples per pair it fits (about 190 to 370 µs); 100 per pair does not.
- Pass only the kept cards to `evaluate`, which otherwise uses the best five of everything.
- Everyone keeps a hand chosen to fit the flop, so ranges are stronger than two random cards.
- Never let it time out: the default discard is usually poor.

**Expose a card.**
- A shown card cuts that opponent's range to about 45 hands, which can be counted exactly in about 20 µs.
- At the Bay Area, hiding top pair beat showing it (+0.27 points per hand), and a shown card that paired the board got 72% folds. So: hide strength when we want to be paid, show the scary card when we want a fold.
- Teams may have read the same write-up; scary shown cards may be bluffs more often this time.
- One pair against an opponent's shown card that pairs the board was a costly call there (−6.3 big blinds each).

**Omaha rule: four cards, exactly two used.**
- `evaluate` on all the cards is wrong; the hand is the best of 60 two-plus-three combinations, 60 times the cost. As first written it took 2.7 ms and more, so it needs a cheaper proxy (fewer samples, a precomputed starting-hand table, made-hand checks without full equity).
- Equities run close before the flop, so fewer preflop all-ins make sense.
- Draws to the second-best flush or straight lose big pots; draws to the best are what is worth chasing.

**Swap or redraw a card, free or for chips.**
- Swap when the expected value after a redraw beats the value now; both come from the same counting routine.
- A swap is public information: that player did not like the hand. Worth counting per seat.
- If it costs chips, compare the price with the equity gained times the pot; late in a table the price is in ICM points.

## Board twists

**Two boards, pot split between them.**
- Three numbers matter: chance to win both, one, neither. Winning both is where the money is.
- Bluffs lose value because someone usually holds one board.
- Split pots mean fewer busts, so all-in calls need less than the usual ICM bar.
- Cost: as first written, 50 samples on both boards took about 1.1 ms; it needs the faster sampling loop or fewer samples.

**More or fewer board cards, or the river dealt twice.**
- More shared cards make straights and flushes common; one pair is nearly worthless by the end.
- The number of betting rounds changes sizing: to get a stack in over N rounds, size each bet for N.
- `evaluate` handles 5 to 9 cards; worth testing on the exact count.

**A board card shown before the first betting round.**
- Starting hands depend on it: a pair matching it is already three of a kind. A starting-hand table by hand × that card is a quick simulation.
- Everyone's range tilts toward it.

## Deck and ranking twists (less likely while eval7 is the provided tool)

**Short deck (36 cards, no 2 to 5).** The ranking changes (a flush beats a full house; A-6-7-8-9 is a straight), so `evaluate` needs a wrapper. Equities run closer; more all-ins are right. Every 52-card table is wrong; rebuild by simulation.

**Wild cards or a joker.** `evaluate` cannot score a wild card; trying it as each of the 52 cards and keeping the best costs about 20 µs. Holding the wild card is the biggest blocker in the game. Ask how five of a kind ranks.

**High-low split or low hands.** A low evaluator is easy to write (five different ranks of 8 or below, compared from the top). Hands that can win both halves are worth far more. A quartered low pot is rarely worth a stack.

## Betting twists

**Pot-limit, fixed-limit, or capped bets.** No preflop all-in, so jam tables are useless and post-flop play decides. A caller always gets decent odds, so defense should be wider. Vulnerable strong hands lose value because we cannot price out draws.

**Antes, straddles, or forced pots where everyone sees the flop.** More dead money makes steals pay more. In forced many-way pots one pair is weak, and hand strength must be counted against several hands. Stacks shrink faster in big blinds; count antes into pot odds.

**All-in or fold only.** The whole game becomes one jam/call table under ICM, by hand, stack, position and players left. Calling ranges need more than chip odds. Several players all-in at once is common, so equity against two or three ranges matters. (Sequoia said all-in bots stopped winning, which suggests they may avoid this format.)

**An auction or a second chip pool** (Boston used one: every player bid "flop chips" from a separate balance of 1,000 on 5 candidate cards, and the top 3 became the flop; average bids rose from 28 chips in round 1 to 66 by the last; the leader paid more for auctions and played aggressively).
- First: do those chips count toward points, and **where does an auction payment go** (into the pot, or out of the game)?
  - Unused chips worth nothing at the end are meant to be spent, where our edge is largest.
  - Chips that come from the stack or count toward points carry an ICM cost.
- What winning is worth: how much our chance in the hand changes if we win compared with if we lose.
- How the payment works shapes the bid: paying the second-highest bid → bid near that worth; paying our own bid → bid somewhat below it; everyone pays → bid small, often nothing, unless the worth is large.
- Against a field that overpays, letting them win and burn chips is often better than competing, especially if payments leave the game.
- A rough version is enough. A complicated bidding model written in an hour can be wrong on every table at once.
- Every pool is public: a seat with an empty pool cannot pressure; a full one can.

## Scoring and format twists

**A different payout** (winner takes all, top-heavy, flat, points by chips). Recompute the all-in bars with the payout as input. Winner-take-all or points by chips makes every chip equal: survival adjustments go, gambling is fine. A flat payout makes survival worth even more.

**Bounties for knockouts.** Add the bounty to the pot when calling a shorter stack's all-in; covering others is worth more; our own short-stack jams get called more, so jam for value.

**Stacks reset every hand, or heads-up matches.** No tournament, so no ICM: decisions are on chips. Deep stacks make jam tables irrelevant. Heads-up ranges are far wider (open most hands on the button, defend most in the big blind).

**Another table size, hand cap or blind speed** (likely in small ways; the Bay Area already differed from the published rules). Ranges written by "players left to act" need no change for 6 or 9 seats. Read the cap and the blind schedule from the kit. A shorter cap means more tables end by the ICM split, so the last orbits matter more.

**Different information** (all hands shown or none, no histories, named or anonymous opponents). More shown hands make showdown reads the strongest signal; fewer leave only betting counts. Without histories, practice rounds are the only look at the field. Whatever is public about us is public to everyone.

**A side bonus** (for example, points for winning with a particular hand). Convert it to chips or points and add it to that hand's value; everyone else has the same incentive, so their lines that fit the bonus hand are more likely to be it.

## Cost reference (build machine, Python 3.12 + eval7, idle)

| Computation | Time |
|---|---|
| eval7 Monte Carlo against a range built at import, 300 samples | 31 to 181 µs (narrow to all hands); a preflop-strength range over-calls when used for calling decisions (see `2-playbook.md`, section 8) |
| Python Monte Carlo without rebuilding lists | about 2.3 µs per sample |
| Exposed card: exact count of ~45 hands | about 20 µs |
| Three cards, keep two, 25 / 50 samples per pair | about 190 / 370 µs |
| Ranking every opponent hand on the board | about 500 µs before any sampling (too slow) |
| Exactly two of four cards, as first written | 2.7 ms and more (too slow) |
| Two boards, 50 samples, as first written | about 1.1 ms (needs the faster loop) |
