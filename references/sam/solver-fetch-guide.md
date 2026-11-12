# What to fetch from a GTO solver before Thursday

For Hiếu and Huy. Written 2026-11-11, the evening before the Pittsburgh regional. Log entry 31.

A solver gives the play that cannot be exploited. Our field is not that: it is bots with leaks. So the solver is useful for three things only, in this order:

1. **All-in decisions by ICM.** This is where our measured points are. Hiếu's cap on calling all-ins was worth 1.5 to 7 points per table in the simulator.
2. **Starting values** for the numbers the bot now guesses (how often a seat folds to a bet of each size, how often it bets again, how many bluffs a bet size carries).
3. **The best reply to a known leak,** by locking the opponent's strategy.

It is not useful for storing play hand by hand after the flop. The bot has 1 ms, the twist will change the cards, and a solver plays two players after the flop while our tables have up to eight.

**Three rules for everything you save:**
- **Save a percent next to every range.** "Jam the top 23% of hands" survives a twist, because the bot ranks the variant's hands itself. A grid of 169 hold'em hands does not.
- **Save numbers, not strategies.** One line per situation: a frequency, a size, a threshold.
- **Save it tonight in the format of section 10,** so that it pastes into the bot in the build hour without thinking.

---

## Contents

1. Check these three things first
2. The game to enter into the solver
3. What to fetch, in order, with a time budget
4. Set A: all-in or fold, with ICM
5. Set B: two players left
6. Set C: opening raises with ICM
7. Set D: after the flop, as frequencies
8. Set E: the same spot with ICM switched on
9. Set F: the opponent locked to a leak
10. How to save it
11. Twenty known answers for our tests
12. How to use it on the day
13. What not to fetch
14. Checklist

---

## 1. Check these three things first

1. **The solver's terms.** Some services do not allow bulk export or use of their output in software. Read the terms of the tool you use before exporting. I have not checked any tool's terms.
2. **The event's rules on stored data.** Tables inside the bot's own file are what other teams used at the first regional (their write-up mentions solved all-in charts). Still ask a Gamemaster tomorrow: is there a limit on file size, and is pre-computed data allowed? Keep the whole set under about 200 KB so the answer does not matter much.
3. **The real structure is not known yet.** Payout, blinds and starting stack are revealed in the build hour. Everything below uses our simulator's settings (section 2). If the payout tomorrow is different, the percents shift, the direction does not. Section 4 asks for a small second set at two other payouts so we know which way.

**Which tool for what** (check what yours can do; I have not verified these):

| Need | Kind of tool |
|---|---|
| All-in or fold with ICM, several players (sets A, B) | A push/fold ICM calculator such as HoldemResources Calculator or ICMIZER |
| Opening and re-raising with ICM (set C) | A preflop solver with ICM (HoldemResources Calculator; GTO Wizard's tournament solutions if a similar structure exists) |
| After the flop, two players (sets D, F) | PioSOLVER, GTO+, or GTO Wizard's custom solves and aggregate reports |
| After the flop with ICM (set E) | Only some tools. Skip it if yours cannot |

---

## 2. The game to enter into the solver

| Setting | Value | Note |
|---|---|---|
| Players | 8 | Seats in order: UTG, UTG+1, LJ, HJ, CO, BTN, SB, BB |
| Starting stack | 2,000 chips | 16,000 chips at the table in total |
| Blinds | 10/20, 15/30, 25/50, 50/100, 75/150, 100/200, 150/300, 200/400 | Up every 25 hands. No ante |
| Payout | 50 / 30 / 20 points for 1st / 2nd / 3rd | Enter it as prizes of 50, 30, 20 |
| ICM model | Malmuth-Harville (the usual one) | The same formula the bot uses |
| Opening raise | 2.2 big blinds | The bot's size |
| Re-raise | 3 times the raise | The bot's size |
| Hand cap | 200 hands | Not something a solver needs |

Typical stacks late in a table, from the blind schedule: 5 players left at 75/150 is 21 big blinds each on average; 4 left at 100/200 is 20; 3 left at 150/300 is 18; 2 left at 200/400 is 20. **So the late game is played at 10 to 30 big blinds. Fetch most for that range.**

---

## 3. What to fetch, in order, with a time budget

| Order | Set | What | Time | Why it is here |
|---|---|---|---|---|
| 1 | A | All-in or fold with ICM, 17 stack setups | 45 min | Our largest measured gain is in these decisions |
| 2 | B | Two players left: jam and call charts | 15 min | Two 169-number tables decide 1st against 2nd, 20 points |
| 3 | G (section 11) | Twenty known answers from A and B | 10 min | Tests found bugs that 10,000 tables did not |
| 4 | C | Opening and re-raising with ICM, 7 setups | 45 min | Replaces the bot's guessed opening table |
| 5 | D | After the flop: 14 frequencies from 3 spots | 60 min | Starting values for counters that are guesses today |
| 6 | F | Locked opponents: 4 leaks | 60 min | The best reply to what the field actually does |
| 7 | E | One spot with ICM on | 20 min | Checks entry 29's claim about streets |

**If you have one hour: A, B and the known answers. Stop there.** Everything after is worth less than a night's sleep.

---

## 4. Set A: all-in or fold, with ICM

**Tree:** each player in turn may go all-in or fold. Later players may call or fold. Prizes 50/30/20. Stacks are in big blinds; enter them as chips at a 100/200 blind (20 bb = 4,000) or let the tool scale.

**The 17 setups.** Stacks are listed in seat order, first to act on the left, big blind on the right.

| Id | Players | Stacks in big blinds (first to act … SB, BB) | What it is for |
|---|---|---|---|
| A1 | 8 | all 10 | The start of all-in-or-fold |
| A2 | 8 | all 15 | Re-jamming over a raise becomes possible |
| A3 | 8 | all 20 | The upper edge |
| A4 | 6 | all 13 | Mid-table |
| A5 | 5 | all 16 | Two from the points |
| A6 | 5 | all 8 | The same, short |
| A7 | 4 | all 20 | **The bubble.** One more out and everyone is paid |
| A8 | 4 | all 10 | The bubble, short |
| A9 | 4 | all 6 | The bubble, very short |
| A10 | 4 | 10, 35, 20, 15 | Short stack first to act, big stack on the button |
| A11 | 4 | 35, 10, 15, 20 | Big stack first to act, short stack on the button |
| A12 | 4 | 28, 26, 23, 3 | **A stack that is nearly out, in the big blind.** The others should fold almost everything |
| A13 | 4 | 3, 28, 26, 23 | The same, the tiny stack first to act |
| A14 | 3 | all 18 | Every place paid: nearer to chips |
| A15 | 3 | 30, 15, 8 | Big stack on the button |
| A16 | 3 | 8, 15, 30 | Short stack on the button |
| A17 | 8 | 5, 30, 20, 20, 20, 20, 20, 25 | Early: one stack crippled, the rest healthy |

**What to record for each setup:**

1. **For every seat, when everyone before it has folded: the percent of hands it jams.** One number per seat.
2. **For every seat behind a jam: the percent of hands it calls with,** for each jammer. In an 8-player setup record only: the big blind against each jammer, and the button against UTG and against CO.
3. **For a second caller** (one player has jammed, one has called): the percent of hands. Record it for the big blind only.
4. The 169-hand grid for each of the above (the tool's export).

**Then the part that matters most: the same calls against a jammer who is not at equilibrium.** The first regional's write-up says their solved charts were "far too loose" because real bots jam tighter than theory. So, for setups **A1, A5, A7, A8 and A12 only:**

5. Fix the jammer's range at **half** of his equilibrium percent (for example 12% where equilibrium says 24%) and ask for the caller's best reply. Record the call percent for the big blind.
6. Fix it at **twice** his equilibrium percent, capped at 100%. Record the same.
7. Fix every caller's range at **the top 2.5% of hands** (what a tight field calls with) and ask for each seat's best jam. Record the jam percent per seat. This is how wide we may jam into bots that call too little.

**A small second set for the payout.** Repeat A7 and A12 only, items 1 and 2, with:
- prizes 65 / 35 (two places paid: the bubble moves to three players, so also run three players, all 18);
- prizes 40 / 30 / 20 / 10 (four places paid: also run five players, all 16).

**What we expect to see, so you can spot a wrong setup:** in A12 the three big stacks call very little against each other (well under 10% of hands). In A7 the big blind calls a small blind jam with clearly fewer hands than he would by chips alone, and fewer than in A14 at a similar stack. If a tool shows the bubble calling as wide as chips, the prizes are entered wrong.

---

## 5. Set B: two players left

With two left, points are a straight line in chips (50 for first, 30 for second), so plain chip values are right. No ICM needed.

1. **The small blind's jam chart:** for each of the 169 hands, the largest stack in big blinds (1 to 25) at which jamming is right. One table of 169 numbers.
2. **The big blind's calling chart:** the same, for calling a jam. One table of 169 numbers.
3. **Deeper than all-in or fold,** at 15, 25 and 40 big blinds: the small blind's percent for raise, limp, fold and jam; the big blind's percent for re-raise, call and fold against a raise of 2.2; and the percent he raises over a limp. Twelve numbers per stack depth. No grids.
4. **Against a big blind who calls too little:** fix his calling range at half the equilibrium percent, at 8, 12 and 16 big blinds. Record the small blind's jam percent. Expect "almost everything".

---

## 6. Set C: opening raises with ICM

**Tree:** open to 2.2 big blinds or fold or jam; behind an open: fold, call, re-raise to 3 times, or jam; against a re-raise: fold, call or jam. The small blind may also limp. Stop the tree there. If the tool wants a postflop model, use its default.

| Id | Players | Stacks (big blinds) | 
|---|---|---|
| C1 | 8 | all 100 (the first hand of a table) |
| C2 | 8 | all 40 |
| C3 | 8 | all 25 |
| C4 | 5 | all 30 |
| C5 | 5 | all 20 |
| C6 | 4 | all 25 (the bubble) |
| C7 | 3 | all 25 |

**What to record for each:**

1. **Percent of hands each seat opens** when folded to. This replaces the bot's table `open_pct` (now 10% first to act with seven behind, up to 40% with one behind).
2. **How the opens split** between a raise and a jam, per seat.
3. **Against an open from UTG, from CO and from the button: what the button (where it is behind) and the big blind do.** Percent fold, call, re-raise, jam. The bot now re-raises the top fifth of the opener's range and calls the top half in position; this checks both.
4. **How often the opener folds to a re-raise.** One number per opener seat. The bot's starting value is 70%, taken from the first regional (strong teams folded 81 to 87%).
5. **The small blind against the big blind alone:** percent raise, limp, fold, jam.

**The question to answer with C6 against C4 and C7:** how much tighter is opening on the bubble than before it and after it? Write the three button percents side by side.

---

## 7. Set D: after the flop, as frequencies

The bot does not look anything up after the flop. It computes. What it lacks is honest starting values. Each number below replaces one guess in the settings.

**Tree, the same for every spot.** It matches the bot's three size buckets (small under 45% of the pot, big 85% or more):
- bets of **33%, 66% and 100%** of the pot on every street, and all-in when less than a pot is left;
- one raise size, about 3 times the bet, and all-in;
- no bets by the caller into the raiser on the flop if the tool makes that easy to exclude. Otherwise leave it in.

**The three spots:**

| Id | Before the flop | Stacks |
|---|---|---|
| D1 | Button opens 2.2, big blind calls | 100 big blinds |
| D2 | The same | 40 |
| D3 | The same | 20 |

If time allows, a fourth: **D4**, small blind limps and big blind checks, 40 big blinds. Bot fields limp a lot.

**The flops.** Use the tool's weighted set of 25 flops if it has one. If not, these twelve, which include the boards our tests use:

`A♠7♦2♣` `K♠8♦3♣` `Q♠7♦2♣` `T♠9♦4♣` `7♠5♦2♣` (dry) · `J♠T♦9♠` `8♠7♠6♦` `K♠Q♦T♠` `5♠4♦3♣` (connected) · `K♠K♦4♣` `7♠7♦2♣` (paired) · `K♠8♠4♠` (one suit)

**Record these 14 numbers per spot,** as an average over the flops. Where it says "by size", give one number for each of 33%, 66% and 100%.

| # | The number | The bot's setting it replaces | Today's guess |
|---|---|---|---|
| 1 | How often the raiser bets the flop when checked to | `bet_chk` | 50% |
| 2 | His sizes on the flop: share of 33 / 66 / 100, on dry boards and on the others | `bet_dry`, `bet_wet` | half pot dry, two thirds wet |
| 3 | **How often the caller folds to a flop bet, by size** | `fold_small`, `fold_bet`, `fold_big` | 40%, 52%, 62% |
| 4 | The same on the turn, by size | the same, turn | the same |
| 5 | The same on the river, by size | the same, river | the same |
| 6 | **After his flop bet is called: how often he bets the turn** | `barrel` | 45% |
| 7 | After his turn bet is called: how often he bets the river | `barrel`, river | 45% |
| 8 | **Bluffs as a share of his bets,** flop / turn / river. Count a bet as a bluff when the hand wins less than half the time it is called | `bluff_prior` | 30%, 22%, 8% |
| 9 | The same on the river, by size | `bluff_mult`, and the "river with no pair" table of the playbook | 1 bluff per 3 value hands at half pot |
| 10 | How often the bettor folds when raised, flop | `fold_raise` | 45% |
| 11 | How often the caller raises a flop bet, and the share of those raises that are bluffs | `raise_bluff_prior` | 10% |
| 12 | **The weakest hand that bets the river for value, by size.** Name it by kind: "top pair, weak kicker", "second pair" | the value threshold | wins 50% when called |
| 13 | The weakest hand that calls a river bet, by size. By kind | the bluff-catching rule | priced from his bluff share |
| 14 | What each player's range wins as a share of the pot, divided by its raw chance of winning | `realize_ip`, `realize_oop` | 92% in position, 82% out |

**The three that matter most are 3, 6 and 8.** If time is short, record those for D2 and stop.

Read every one of these as **what an unexploitable player does**, which is a starting value. The field's own numbers replace them as soon as a round has been played. In our simulator the stand-in opponents fold to a small bet 7% of the time; a solver will say something near 30%.

---

## 8. Set E: the same spot with ICM switched on

Only if the tool solves after the flop with tournament prizes.

1. Take **D3** (button against big blind, 20 big blinds).
2. Solve it once with chips only (already done) and once with: **4 players left, all 20 big blinds, prizes 50/30/20.**
3. Record numbers 1, 2, 3, 6, 8 and 12 of the table above for both.

**The question:** entry 29 says that late in a table a river bet of half our stack must win 57% when called, not 50%, and that both players should put fewer chips in on later streets. Does the solver agree? We expect: smaller bets, more folds to big bets, fewer second and third bets, and thinner value bets dropped. Write the two columns side by side.

---

## 9. Set F: the opponent locked to a leak

This is where a solver meets our field. Lock one player to a leak we have measured, solve the other player, and record what the best reply does. All in spot **D2** (40 big blinds), flop set as above.

| Id | Lock this | To this | Then record for the other player |
|---|---|---|---|
| F1 | **A caller who never folds.** The big blind's folding to a bet, every street | 7% to a 33% bet, 23% to 66%, 26% to 100% (our simulator's field) | How often he bets each street; his sizes; the weakest hand he bets for value, by kind; his bluff share (expect near zero) |
| F2 | **A caller who folds too much.** The big blind's folding on the flop | 57% to a 33% bet, 73% to 66% and more (close to one team at the first regional: 57% to small bets, 73% overall) | How often the button bets the flop and which size (expect: nearly always, small); what he does on the turn when called |
| F3 | **A bettor who never bluffs the river.** The button's river betting range | Value only: the top 30% of the hands he reaches the river with | Which hands the big blind still calls the river with, by kind; and whether his flop and turn calls get tighter (they should: this is entry 29's "does he bet again") |
| F4 | **A player who bets almost every time it is checked to him.** The button's flop bet | 90%, at 66% of the pot | The big blind's reply: how often he raises, calls, folds; the weakest hand he calls with; the weakest he raises for value. The first regional's field did this |

**How to use the answers:** each becomes one small dictionary of settings, a version for the table-number test (playbook, section 10). For example F1 gives the bet sizes and the value threshold of a "against callers" version.

Before the flop, the same idea is items 5 to 7 of set A.

---

## 10. How to save it

**One JSON file per solve**, named by its id: `A07.json`, `C06.json`, `D2.json`, `F1.json`. Put them in `research/solver/` (not committed anywhere public).

```json
{
  "id": "A07",
  "players": 4,
  "stacks_bb": [20, 20, 20, 20],
  "prizes": [50, 30, 20],
  "tool": "name and version",
  "lines": [
    {"seat": "BTN", "after": "folded to", "action": "jam", "pct": 31.4, "grid": {"AA": 1.0, "AKs": 1.0, "72o": 0.0}},
    {"seat": "BB", "after": "SB jam", "action": "call", "pct": 12.8, "grid": {"AA": 1.0}},
    {"seat": "BB", "after": "SB jam at half his range", "action": "call", "pct": 7.1}
  ]
}
```

- **`pct` is the percent of all starting hands:** sum over the grid of (how often the hand is played) × (its combinations: 6 for a pair, 4 suited, 12 offsuit), divided by 1,326. **This number is the one the bot uses.**
- `grid` is optional. Keys are the usual names (`AKs`, `AKo`, `77`), values from 0 to 1.
- For sets D, E and F there is no grid: `"lines"` holds `{"number": 3, "street": "flop", "size": 33, "value": 28.5}`.

**The prompt that turns the files into a table for the bot** (paste the files after it):

```text
Below are solver results as JSON, one object per file.
Write one Python file, solver_tables.py, with no imports:
1. JAM = {(players, stack_bb, shape, seats_behind): percent}    # shape is "equal" or the id for unequal stacks
2. CALL = {(players, stack_bb, shape, caller_seat, jammer_seat, jammer): percent}   # jammer is "nash", "half" or "double"
3. OPEN = {(players, stack_bb, seats_behind): percent}
4. HU_JAM and HU_CALL: lists of 169 numbers, the largest stack in big blinds at which the hand jams or calls.
   Index of a hand, with ranks 2 = 0 up to A = 12, hi >= lo:
   a pair: (12 - hi) * 14;  suited: (12 - hi) * 13 + (12 - lo);  offsuit: (12 - lo) * 13 + (12 - hi)
5. POSTFLOP = {(spot, number, street, size): value}
Then write a function nearest(table, key) that returns the entry whose players and stack are closest to the key.
Then write ten asserts from the values you were given, so a wrong paste is caught.
Do not invent any value. If a file lacks a line, leave it out and list what is missing at the end.
```

The index rule in item 4 is the one `holdem_bot.py` uses (`cls`), so the two charts can be read with the bot's own function.

---

## 11. Twenty known answers for our tests

A test with a known answer catches a bug that 10,000 tables hide. From sets A and B, write down these twenty. Pick hands that are **clearly in or clearly out** (played 100% or 0%); a hand on the edge is a bad test.

| # | Setup | The question | Answer (fill in) |
|---|---|---|---|
| 1 | A1 | First to act (UTG), 10 bb: jam A9o? | |
| 2 | A1 | UTG: jam K7o? | |
| 3 | A1 | Button, folded to: jam K7o? | |
| 4 | A1 | Small blind, folded to: jam Q4s? | |
| 5 | A1 | Big blind against a button jam: call KTo? | |
| 6 | A1 | Big blind against a UTG jam: call AJo? | |
| 7 | A3 | Button, 20 bb, folded to: jam 76s? | |
| 8 | A5 | Big blind against a small blind jam, 16 bb: call A8o? | |
| 9 | A7 | The same on the bubble, 20 bb: call A8o? | |
| 10 | A7 | Bubble, button folded to: jam Q9s? | |
| 11 | A8 | Bubble, 10 bb, big blind against a button jam: call 66? | |
| 12 | A12 | 26 bb stack against the 28 bb stack's jam, the 3 bb stack still in: call TT? | |
| 13 | A12 | The same: call AKs? | |
| 14 | A13 | The 3 bb stack first to act: jam 72o? | |
| 15 | A14 | Three left, 18 bb, small blind folded to: jam J8o? | |
| 16 | A15 | Three left, the 8 bb stack in the big blind against the 30 bb button's jam: call K5s? | |
| 17 | B | Two left, 10 bb, small blind: jam J3s? | |
| 18 | B | Two left, 10 bb, big blind: call K2o? | |
| 19 | B | Two left, 20 bb, small blind: jam 54s? | |
| 20 | B | Two left, 5 bb, big blind: call 93o? | |

Also from any setup: **the ICM value of each stack as the tool shows it** (for A10, A12 and A15). Our `icm_me` function should give the same numbers to two decimals. That tests our ICM against an outside source.

---

## 12. How to use it on the day

**If the game is standard hold'em:**
1. `JAM`, `CALL` and `OPEN` replace the bot's own tables as **version 1** in the table-number test, on 20% of tables. The tested bot stays version 0. Hiếu's rule (call all-ins with the top 2.5%, 15% with two left) was measured to beat looser calling; the solver's table has to beat it on points before it replaces it.
2. `HU_JAM` and `HU_CALL` go in directly. With two left there is no ICM and no third player to model.
3. `POSTFLOP` gives the starting values of the counters. They stay worth 8 observations each.

**If the game has a twist** (it has had one at both earlier regionals):
1. **The percents stay, the grids go.** The bot ranks the variant's hands itself (entry 24: that ranking was worth 3.8 points per table) and plays "the top 23%".
2. **ICM does not care about the cards.** Every bubble effect in set A carries over: how much tighter to call, how much wider to jam into a stack that cannot call.
3. The postflop frequencies are rougher but still better than a guess.
4. The 169-number charts for two players are wrong for a new hand ranking. Use their percents by stack instead: "at 10 big blinds the small blind jams X%".

**Between rounds, choose the column.** From the hand histories, count how often the field jams when folded to at 10 to 15 big blinds, and how often it calls a jam.
- The field jams about as often as equilibrium: use the `"nash"` calls.
- About half as often: use `"half"`. This is what the first regional looked like.
- The field calls with almost nothing: use the wide jams of set A, item 7.

**What to expect from all of it.** Against our stand-in opponents, changing the sample bot's starting values moved its score by half a point per table or less (entry 24). The all-in tables may be worth more; they are untested. Treat the solver's output as a better first guess, entered as a version and judged by points.

---

## 13. What not to fetch

- **Play hand by hand after the flop.** Too large, too slow to look up in 1 ms, and wrong the moment the twist changes the cards.
- **Cash-game ranges at 100 big blinds without ICM,** as the bot's opening table. They are far too loose for a game where survival is the score. C1 is asked for only as the upper edge.
- **Pots with three or more players after the flop.** Solvers do not do them well. The bot's rule stays: no bluff into two or more players.
- **More than three bet sizes.** The bot reads three buckets. A tree with seven sizes gives numbers that fit nowhere.
- **Anything you cannot name the setting for.** Every line of sections 4 to 9 points at a table or a number the bot has. If a result has no place to go, leave it.

---

## 14. Checklist

- [ ] The tool's terms allow what we export.
- [ ] Set A: 17 setups, items 1 to 4; items 5 to 7 for A1, A5, A7, A8, A12; the two other payouts for A7 and A12.
- [ ] Set B: two charts, and the numbers at 15, 25 and 40 big blinds.
- [ ] The twenty known answers written down, and three sets of ICM values.
- [ ] Set C: 7 setups, 5 items each.
- [ ] Set D: 14 numbers for D2 at least; 3, 6 and 8 for D1 and D3.
- [ ] Set F: four locks.
- [ ] Set E, if the tool can.
- [ ] Every file saved as section 10 says. `solver_tables.py` built and its asserts pass.
- [ ] Nothing from this leaves the team before the event ends (rule 6.4).
