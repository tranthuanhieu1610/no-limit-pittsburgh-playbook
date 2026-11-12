# 2. Playbook: what we are trying to achieve, and some ways to get there

**How to read this.** Each section starts with the motivation: what matters and why. Then come suggestions that have worked for us or for others, and the situations where they may not fit. None of it is a fixed decision. If the variant, the platform or tonight's field points somewhere else, follow the reasoning, not the wording. The evidence behind every figure is in `7-knowledge.md`; figures are rough starting points.

## 1. What we care about

**Points come from finishing places, not chips.** Busting costs a place, while doubling up earns less than that. So a chip we might lose weighs more than a chip we might win, and waiting has real value: while we fold, others knock each other out. But waiting alone does not win: in the real Bay Area field, bots that never played scored about 10 points per table, below the fair share of 12.5, while the top ten scored about 22 and played 38% of hands, almost always by raising. We are looking for the balance: survive cheaply, and take chips where the risk is worth it.

### Three ideas everything else rests on

**1. Relative strength, not the strength of our cards.**
- What matters is how our hand does **against the hands this opponent could hold right now**, given what they have done. The name of our hand ("top pair", "a flush draw") says little on its own.
- Example: the same top pair is ahead of almost everything a seat that bets every time could hold, so it calls. Against a seat that bets only strong hands it is behind most of what it could hold, so it folds. Same cards, opposite decisions.
- Two numbers usually say more than the hand's name: our chance against **the hands they would bet with**, and against **the hands that would stay if we raised**. A strong draw keeps its chance against both; a weak pair keeps it only against the first. That is what decides call, raise or fold.
- On the river the opponent's range is all that is left: a medium hand beats only bluffs, so it is worth exactly as much as this seat bluffs.
- In the bot this means comparing our equity against an estimated range with the price, not looking up a rule by hand category. Our old rule "continue only with top pair or better" was a rule by hand name, and it is the leak that cost us most.

**2. Level-2 thinking: what we do changes what they do.**
- Level 1 looks only at our own cards. Level 2 asks, before every action: **how will this seat respond to it?** Level 3 asks what they think we are thinking.
- Level 2 examples:
  - a raise makes the hands we beat fold and keeps the hands that beat us, so it pays only when we beat most of the hands that will call;
  - a big bet makes a seat that folds a lot give up, so against it a small bet earns more; against a seat that calls everything, the big bet earns more;
  - a check invites a bet from a seat that bets every time it is checked to, so with a strong hand checking can earn more than betting;
  - a bet we always make with one kind of hand teaches observers what we hold, so the size should follow the seat, not our hand.
- Level 3 is rarely worth it here: bots built in an hour follow fixed rules and forget everything after each table. Finding the rule is enough.

**3. Classify opponents, so we can predict their response.**
- Ideas 1 and 2 both need a guess about this seat: which hands it holds when it acts, and how it reacts to us. That guess comes from classifying it.
- The loop: **observe** its actions and showdowns → **classify** (pulled toward the field average until the evidence is clear) → **predict** its range and its response → **choose** our action → **update** with what it does.
- A few labels cover most of the night: crashed (never plays), caller (rarely folds), folder (folds to most bets), automatic bettor (bets whenever checked to), heavy re-raiser. Each label changes both its likely range and its likely response. Details per style in `4-opponents.md`.
- Before there is evidence, the field's average is the classification. A wrong label costs more than no label, so the evidence asked for should match what rides on it.

### Working principles

**A sound base first, exploits on top.** We want a default that holds up against anyone, then adjustments for seats whose habits are clear. A wrong read can cost more than no read, so the evidence should match the size of the bet on it.

**Theory as the starting point.** Pot odds, break-even fold rates and ICM are true in any field. When we depart from them, it is worth being able to say which observation justifies it; when that observation disappears, the default comes back.

**Simple and correct, then better.** A bot that never fails and plays sensibly is already competitive. Each refinement is worth adding when it is tested, not before.

## 2. Arithmetic that helps (true everywhere)

B is the bet, P the pot before it.
- A bluff pays when they fold more often than B ÷ (P + B): about a quarter for a third-pot bet, a third for half pot, a half for pot size.
- A hand that only beats bluffs gains by calling when their bluff share is above B ÷ (P + 2B): about a fifth, a quarter, a third for the same sizes.
- A second bluff after a called one needs many more folds, because the first bet is already in. Compare everything we have put in (I) with everything in the pot that is not ours (G): folds needed ≈ I ÷ (I + G).
- A raise folds out the hands we beat, which a call would have won anyway. So a raise earns its keep mainly when we beat most of the hands that would call it.
- A value bet earns most where call rate × size is largest.
- Against several opponents, everyone folding is the product of their fold rates, which drops fast.

## 3. Before the flop

**Motivation:** most of our points are protected or lost here, in cheap decisions made many times.

- **Raise first in; do not limp.** In the real Bay Area field, opening went with points (+0.43) and limping against them (−0.46); the top ten limped 2% of the time. Two teams' big blinds limped everything by accident, because `call` is legal there in an unopened pot: worth a test.
- **Opening width by position.** Early seats tight, late seats wide. The leaders opened very wide late (small blind about 90%, button about 67%), and in Sam's simulator wider late opens (small blind 85%, button 60%, cutoff 35%) never lost against the folding mixes (+1.1, 0.0, +0.4). But the 6th-place team lost points widening its steals, so this is a setting to check against Pittsburgh's blinds: how often do they fold, and do they re-raise? Worth watching: our opens with middling hands compared with folding them.
- **Open size.** Opening to 4 big blinds earned about twice what 2.5 did at the Bay Area. A larger open is worth trying when the blinds fold a lot.
- **Stealing.** A steal is a bluff, so it lives or dies by how often the blinds fold. Seats that only check or fold are free money; seats that jam back punish it. How wide to go depends on who sits behind, more than on our cards.
- **Short stacks.** Fields tend to call all-ins tightly, because calling risks elimination, and an all-in removes every later decision. That makes jam-or-fold strong when short, often a bit wider than a solved chart. If tonight's field calls all-ins loosely, jams want to be tighter and more for value.
- **Calling an all-in.** Because busting costs a place, the equity needed is usually above 50%, and it moves a lot with the stacks: lower heads-up or against a short stack we cover, higher when a loss would bust us near the paid places. ICM on the actual stacks gives the bar; the jammer's shown range gives the other half of the decision.
- **Facing a re-raise.** Most re-raises are strong hands, so folding often is reasonable. The exception is a seat that re-raises a lot, which profits from every fold; folding less against it is the natural answer.
- **Re-raising all-in ourselves.** At the Bay Area, all-in re-raises over a single open at 15 to 50 big blinds took the pot three times in four, and top teams' big blinds re-raised late opens 29 to 46% of the time, mostly all-in. But a blunt version (all-in over any raise with the top quarter) lost about 2 points per table in Sam's simulator, and above 50 big blinds the play lost in the real field too. It pays only where the opener folds about three times in four: read that rate first, then try it narrowly (big blind against a late open), on a share of the tables.

## 3b. Few players left, and heads-up

**Motivation:** most tables end by elimination, not at the hand cap (at the Bay Area about 1 table in 10,000 reached the cap), so nearly every table we reach the top two in ends with a heads-up match worth 20 points (50 for first, 30 for second). The upload test is also 20 hands heads-up.

- **Heads-up, ICM stops mattering:** second place is already ours, so every chip is worth the same and the all-in calling bar falls to plain pot odds. Blinds are usually high by then, so most of it is jam or fold.
- A small heads-up mode (when two players remain) tends to pay: open or jam the button with most hands, defend the big blind widely, call all-ins by pot odds. A heads-up jam-or-fold table by stack depth can be simulated quickly during the build. Heads-up first-in jams earned +0.4 to +0.5 points each for the 6th-place team.
- **Three left:** everyone is paid, so ICM pressure eases. **Four left with three paid** is the bubble, where all-in calls need the most (about 65% with equal stacks).
- It is cheap and likely positive, so it fits after the sensible bot and before seat-specific exploits.

## 4. After the flop

**Motivation:** this is where our current bot leaks most, and where bots built in an hour differ most from each other.

- **Value first.** This is pot odds, not an exception to them: a big bet asks for a lot of equity, most bots' big bets are value-heavy, and a call often leads to bigger bets later. So marginal hands usually do not have what the price asks for, and folding them to big bets is usually right. Against a seat whose big bets are often bluffs, the same arithmetic says call.
- **Small bets and automatic bettors.** Our main finding. Small bets, and bets from a seat that bets nearly every time it is checked to, are mostly weak hands; folding a pair to them gives the pot away. Calling those with pairs and decent draws gained about 1.1 to 1.6 points per table where such seats sat and cost about nothing elsewhere in our tests. One lesson from the test: a fixed size cut-off is fragile (half the pot caught a bot betting 48%; 40% caught nothing), so reading the field's real sizes and the seat's habit tends to work better than a single number. The fully general form (every bet decided by pot odds against the bettor's estimated range, which is idea 1 above) scored about the same as this narrow form when the range was ranked on the board, but that took 7 to 30 ms per decision. **The fast shortcut failed:** taking the bettor's range from preflop percentiles instead lost about 0.8 to 1.2 points per table against our test field, because a player who bets on this board holds something stronger than its preflop range, so we overestimate our chance and call too much (the same over-calling leak that cost the 6th-place team). So the narrow form is the better first version; a general form is only worth it with a range that reflects the betting.
- **Combination draws** (a flush draw with a straight draw, a pair with an open-ended straight draw, top pair with a flush draw) keep their chance even when called, so raising them makes sense in theory. In our test it only paid against seats that fold; against a field of callers it cost about 0.9 points per table. So it seems to depend on how this seat responds to raises.
- **Betting the flop after raising, heads-up.** The real field folded too much here: a heads-up flop bet by the preflop raiser took the pot 45% of the time at 40% of the pot and 68% at 70%, where a bluff needs 29% and 41%. The top ten did it 74% of the time and it went with points (+0.40). It stopped paying against two or more players, and a second bet on the turn after a call was about break-even. So one bet, heads-up, once a practice run shows folds above what the size needs; no turn barrel without a hand.
- **Bluffing in general** works where folds are likely: one opponent, a seat that folds more than the bet's break-even, nothing strong showing. It tends to fail against callers and in pots with several players.
- **Bet size.** A size that follows our hand tells the hand (a reader took 0.65 points per table from our bot that way). Sizing by the seat avoids that and earns more: bigger against callers, smaller against folders.
- **Stack depth.** Short behind, a top pair can be worth the stack; deep, it may only be catching bluffs against big bets.

## 5. The river

**Motivation:** no more cards to come, so only relative strength and the opponent's habits matter.

At the Bay Area, river bets were almost always real hands. If that holds tonight, a rough picture:

| Our hand | When they bet | When they check |
|---|---|---|
| Nothing | Usually fold | A small bluff can work against a folder |
| Medium (beats only bluffs) | Usually fold, unless this seat has shown bluffs | Usually check; a small thin bet against a seat that calls almost anything |
| Good | Usually call | Bet for value, sized by the seat |
| Very good | A raise can pay | Bet for value |

- What we bet with wants to be stronger than what we call with: a bet folds out worse hands, a call does not.
- Checking good hands to callers lost about 0.6 points per table in our test, because callers pay. Lower variance only helps when it does not give value away.
- Our own river bluff is untested. The field folded about half the time to a first river bet, but only about one time in ten into visible strength. A practice round is a cheap place to try it.
- If river bettors turn out to bluff often tonight, medium hands become calls.
- **The twist's public information belongs in the river decision.** Two Bay Area teams made hundreds of river calls that could not win given the card the opponent had exposed. Whatever the variant reveals, the call logic should see it.

## 6. Reading opponents

**Motivation:** the field is where the extra points are, and it is the part we know least about.

- Useful things to count per seat: hands played, raises, re-raises, jams, folds to bets by rough size, bets when checked to, folds to raises, what it shows at showdown.
- One table shows little: preflop habits appear within a few dozen hands, post-flop habits need more looks than a table may give. Pulling each count toward the field average (a handful of imaginary observations at the field rate) keeps early reads from swinging.
- A small bet when checked to is both a test of a seat and an exploit of it.
- Showdowns are the best evidence and a biased one: callers and winners show; a bluff that works is never seen. All-in hands show both sides.
- On the night a few labels go a long way: crashed, caller, folder, automatic bettor, heavy re-raiser. `4-opponents.md` has more.

## 7. The variant

**Motivation:** it is new for everyone; the teams that understand it fastest gain the most.

**Where to spend effort: the variant or the poker?** Probably in this order:
1. **The variant's decision, made not broken:** legal, never late, sensible. It comes up every hand, and the platform's default on a timeout is usually poor.
2. **The poker base:** ICM, tight preflop play, not over-calling. These are large and do not depend on the field; the biggest single gain the 6th-place team measured was a plain poker fix (about 2.3 points per table).
3. **Then refining the variant,** in two parts. What can be computed without knowing the field (which card to keep, what an auction win is worth) can be done by simulation in the kit's simulator during the build. What depends on the field (do they believe shown cards, do they overbid) waits for the hand histories. Everyone starts naive here, so this is likely where teams differ most: the Bay Area winner differed from the 6th-place team most visibly in its variant decision (it exposed its higher card 97% of the time, they exposed the lower one 99%). That is a hint, not a proof.

The thinking time goes into the variant; the poker base mostly comes from this playbook through the prompts, so the two can run in parallel. The base is not independent of the variant, though: more hole cards or an auction shift the thresholds, so the base is built for the variant, not for plain hold'em. Each family is worked out in `8-variants.md`.

A rough way to weigh it: how often the decision comes up × how many chips ride on it × how wrong the field is likely to be. If the twist happens every hand with many chips at stake (an auction, for example), step 3 may deserve to come earlier.

**If the twist is an auction or a second chip pool** (the Boston photo hinted at one):
- First question: do those chips count toward points? If unused ones are worth nothing at the end, they are meant to be spent, where our edge is largest. If they come from the stack or count toward points, each one carries an ICM cost.
- What winning is worth: how much our chance in the hand changes if we win compared with if we lose. That is roughly the most worth paying.
- How the auction pays shapes the bid: when the winner pays the second-highest bid, bidding close to that worth is natural; when the winner pays its own bid, bidding somewhat below it keeps a profit; when every bidder pays whether it wins or not, bids want to be small, often zero, unless the worth is large.
- The field will likely bid naively, too high or too low. The first hand history shows typical bids, which is the number to adjust against. A rough version of this is enough; deep auction theory is not worth the build time.

**Other suggestions:**
- Two-card intuitions may not transfer. A quick simulation of starting-hand strength for the variant is worth more than guessing.
- The new decision (discard, expose, swap…) deserves a real valuation by counting or sampling, and it must never time out, since a timeout default is usually poor.
- If cards are exposed: hiding strength tends to get paid (hiding top pair beat showing it at the Bay Area), and a scary shown card tends to get folds. An opponent's shown card is one they chose to show.
- Pass only the cards we may use to `evaluate`.

## 8. Time

**Motivation:** a late reply is a fold, and the machine may be busy.

- **The clock is the host's, not ours.** It includes moving the state and the memory bytes, so in-process timings were optimistic by 0.1 to 0.4 ms; one team kept its real work to about 300 µs. `gc.freeze()` with `gc.set_threshold(50000, 50, 50)` after a throwaway decision at import cut one team's p99 from 1,078 to 144 µs.
- **The time reserve is insurance, not a budget.** The kit gave 100 ms per table, but one timeout emptied it, and the upload test has none, so a bot that leans on it can pass at home and be rejected. Spending it on purpose late in a table is a sound idea in theory, but it costs build time and its gain was never measured. If a heavier computation is worth it anywhere, it is on rare big decisions (an all-in call), measured on the build machine to stay under the limit.
- **State lives only in the memory bytes,** which travel inside the limit; keep them small (a 2.4 KB JSON round trip cost one team 71 µs).
- Everything here fits in a millisecond on an idle machine (a whole decision took about 9 µs typically, 150 µs at the slow end on our build machine). Under load, every extra 100 µs of work added about 2 points of late replies, so keeping common decisions light and saving heavy work for big decisions seems wise.
- **Equity against an estimated range, by variant** (measured on the build machine):
  - The quick way that fits: a few ranges built at import (for example top 10%, 20%, 35%, all hands), the seat's habits pick one, and eval7's C Monte Carlo does the rest: about 30 to 180 µs. **But it is only safe for decisions where overestimating our chance is cheap.** Ranges by preflop strength ignore that a bettor holds something on this board; used for calling decisions they made us call too much and lost about 1 point per table against our test field. If used for calls, pick clearly narrower ranges than the seat's habits suggest, or keep the narrow small-bet rule instead.
  - Ranking every opponent hand by its strength on the board gives the right range but is too slow (about 0.5 ms before any sampling); a naive Python Monte Carlo on top makes it 1 to 2 ms.
  - Where eval7's range function cannot be used (more hole cards, exposed cards), a Python Monte Carlo that samples without rebuilding lists costs about 2.3 µs per sample: 50 to 100 samples fit, with an error of a few points.
  - An exposed card makes it cheap: the opponent's ~45 possible hands can be counted exactly in about 20 µs.
  - Three hole cards, choosing which two to keep: 25 to 50 samples per pair fit (190 to 370 µs).
  - "Use exactly two of four cards" is expensive (2.7 ms and up as written): it would need a cheaper proxy.
- Other slow spots: counting which next cards help or hurt.
- Known traps: `eval7.py_hand_vs_range_exact` is wrong before the river; a random generator created at import repeats at every forked table; a garbage collection with big tables loaded can take 20 ms unless frozen.

## 9. Starting points for the parameters

Rough values to begin from and the direction they tend to move. Tonight's hand histories should replace them.

| Parameter | A starting point | Tends to move when | Because |
|---|---|---|---|
| Opening width | Tight early; wide late (leaders: button about two thirds, small blind most hands) | Blinds fold a lot (wider); opens get re-raised (tighter) | Position and who is behind decide what an open earns |
| Open size | Around 2.5 big blinds | Larger (towards 4) when the blinds fold a lot | 4 earned about twice 2.5 at the Bay Area |
| Flop bet after raising, heads-up | On, about half to three quarters of the pot | Off if the first practice run shows folds below what the size needs | The field over-folded here; not multiway, not a second barrel |
| All-in re-raise over a late open | Off | On, narrowly, if openers fold to it about three times in four, at 15–50 big blinds | Paid in the real field, lost 2 points per table when blunt |
| Steal width | Normal | Seats behind have folded nearly every hand | Their blinds are free |
| Jam-or-fold stack | Around 12 to 15 big blinds (our bot used 15, the 6th-place team 12) | The field folds to jams (higher), or calls (lower) | A jam needs folds |
| All-in calling bar | From ICM on the stacks | Heads-up or against a short stack we cover (lower) | Elimination costs more than doubling earns |
| Fold to re-raises | Most of the time | A seat re-raises a lot (fold less) | Its re-raises are mostly weak |
| Small-bet defense | Pairs and decent draws against bets up to about half the pot | The field's real sizes; automatic bettors | Those bets are mostly weak |
| Combination-draw raise | Only against seats that fold to raises | The seat's fold-to-raise rate | It loses against callers |
| Probing when checked to | Only against folders | The field's fold rate to small bets | Wins against folders, loses against callers |
| Value size | About half the pot on the flop, more later | Callers (bigger), folders (smaller) | Largest call rate × size |
| Field averages | The Bay Area's rough rates | Replace from the first history | A different field |
| Evidence before acting on a read | A few clear observations | Cheap decisions need less, costly ones more | A wrong read is expensive |
| Clock stop for optional work | Around 400 µs | Any late replies (lower) | A late reply becomes a fold |

## 10. Learning from tonight's field

- The field's responses (fold rates by size, call rates against all-ins, re-raise rates, bets when checked to) become precise after one round; points per table stay noisy for longer. Computing settings from the responses with section 2 is usually faster than comparing scores.
- A change is more trustworthy when it holds up against different kinds of opponents and does not lose where nobody has a leak.
- Beating our own bots says little about the real field; ours fold too much, so aggressive versions look better than they are. Self-play is still useful for solving tables, finding bugs and timing, and checking that a detector finds a planted leak.
- How we judged changes before the event, and a good habit on the night too: a change should gain where its target leak exists, **lose nowhere else** (especially against opponents it was not designed for, and where nobody has a leak), and **agree with real-field evidence**. The fast range shortcut was dropped by the second test; small-bet defense passed all three. Bots written by a different AI from naive prompts make a more honest test field than our own variations.
- Practice rounds tend to score higher than scored rounds, and the first tables of a round swing widely.
- **Our own simulator is too kind to passive play:** a check/fold bot scores about 22 there and scored about 10 in the real field, so our stand-in opponents are 5 to 8 points per table weaker than the real one. Our tests say more about directions and relative differences than about absolute scores.

## 11. Improvising

Everything above is a starting point. When the variant makes a suggestion meaningless, when a hand history contradicts a guess, or when the field shows something new, the reasoning in section 1 is the guide. It helps to put a new behaviour behind a switch with a fallback, try it where a mistake is cheap, and note in one line what evidence prompted it so the other person can follow.
