# On the day: playbook for the Pittsburgh regional

**Thursday 12 November 2026.** For Hiếu and Huy. Written 2026-11-11 from the strategy log ([strategy-discussion.md](strategy-discussion.md), entries 1 to 27), the two independent reviews, and Sam and Hiếu's call of 11 November.

**How to use it.** Read it once tonight. On the day, open the section for the moment you are in. Every item is short on purpose.

**What is known and what is not.**
- **Known** (the official rules): a 60-minute build, a Python bot, six scored rounds with rising weights, points by finishing place, 1 ms per decision, memory resets at every table, the top 5 teams advance, up to 5 wildcards across regionals by score.
- **Known from the organisers' starter kit, as two Bay Area teams posted it** (section 0): the bot's interface, what it sees, the timing, the upload, the blind schedule. It was the kit of another regional; Pittsburgh's own kit is the authority.
- **Changed between regionals:** the variant, the ante, and the round weights. Boston's last round counted 13 times.
- **Unknown until the build hour:** the variant. Sequoia has said it will be new.

**All code must be written during the event.** The organisers' "Know Before You Go" email, as a Bay Area team quoted it: "Pre-written code or bots are not allowed; all code must be written during the event." The rules add code review. Nothing is pasted from our repo, from the sample bots or from anyone's repository. This playbook is ideas and checklists.

**Rule 6.4.** Nothing from inside the event goes public or to anyone outside the team until the event has ended. That includes the variant.

---

## Contents

0. [The platform in one page](#0-the-platform-in-one-page)
1. [The game in ten lines](#1-the-game-in-ten-lines)
2. [The night before](#2-the-night-before)
3. [How the team works on the day](#3-how-the-team-works-on-the-day)
4. [The build hour, minute by minute](#4-the-build-hour-minute-by-minute)
5. [A brand-new version of the game: what to ask](#5-a-brand-new-version-of-the-game-what-to-ask)
6. [Prompts to paste into the AI tools](#6-prompts-to-paste-into-the-ai-tools)
7. [The first bot: what goes in, what stays out](#7-the-first-bot-what-goes-in-what-stays-out)
8. [Tests before the first upload](#8-tests-before-the-first-upload)
9. [The poker rules the bot needs](#9-the-poker-rules-the-bot-needs)
10. [Testing versions inside a round](#10-testing-versions-inside-a-round)
11. [Between rounds: the 20-minute loop](#11-between-rounds-the-20-minute-loop)
12. [The six rounds](#12-the-six-rounds)
13. [Round 6, layer 1: what our position asks for](#13-round-6-layer-1-what-our-position-asks-for)
14. [Round 6, layer 2: everyone else is thinking too](#14-round-6-layer-2-everyone-else-is-thinking-too)
15. [If something breaks](#15-if-something-breaks)
16. [Questions for the Gamemaster](#16-questions-for-the-gamemaster)
17. [Talking points for the last team call](#17-talking-points-for-the-last-team-call)

---

## 0. The platform in one page

From the organisers' starter kit of the Bay Area regional and four teams' notes (log entry 34; sources in [intel-earlier-regionals.md](intel-earlier-regionals.md)). Check each line against Pittsburgh's kit in the first five minutes.

**The bot**
1. `class Agent(poker_agent_sdk.Agent)`, one method: `act(self, state, memory)` returns `(Action, bytes)`.
2. **Nothing kept in `self` or in globals survives.** Any copy of the bot may answer any table. The `memory` bytes are the only state: empty at each new table, 64 KB at most, and they travel inside the millisecond. Keep them under a few KB, packed with `struct`.
3. On an error or a timeout the table plays check, else fold, keeps the OLD memory and counts a failure.
4. Do heavy work at import (up to 30 seconds). Run one throwaway decision there, then `gc.freeze()`.

**What it sees**
5. `state.cards`, `board`, `pot`, `to_call`, `seat`, `button`, `hand_number`, `players_remaining`, `bust_order`, `phase`, `variant`, `time_bank_ms`.
6. `state.seats[i]`: `stack`, `bet`, `status`, `shown_cards`. `state.blinds`: `small_blind`, `big_blind`, `ante`.
7. `state.events`: everything since our last turn. Update counters from this. `state.history`: this hand.
8. `state.config`: `table_id`, `seat`, `players`, `starting_stack`, `hand_cap`, `payouts`, `memory_bytes`.
9. **`state.config.payouts` can differ from table to table.** Read it every time.
10. No opponent names. A seat number means something only inside one table.
11. The twist arrives as a new `state.phase`, data in `state.variant`, and its own action, such as `Action("select", cards=(...))` or `Action("bid", cards=(...))`.

**Actions**
12. `Action.fold()`, `Action.check()`, `Action.call()`, `Action.raise_to(total)`. There is no bet: the first bet is a raise.
13. **The raise amount is the total bet for the round,** between `state.can("raise").min_amount` and `.max_amount`.
14. `state.can(kind)` is `None` when the action is not legal. **Check when facing a bet is illegal and becomes a fold.**
15. **`call` is legal for the big blind in an unopened pot.** Decide the raise before the call, or every playable hand limps.

**Time**
16. Measured outside the bot, around the whole exchange. Our own timer reads 0.1 to 0.4 ms low. Aim for 300 µs of work.
17. A reserve of 100 ms per table covers overruns. A timeout empties it.
18. **The upload test has no reserve:** 20 hands heads-up, rejected above 10% failures. Test locally with the reserve set to zero.

**The table**
19. 8 players, 2,000 chips. Blinds every 20 hands: 10/20, 20/40, 30/60, 50/100, 80/160, 125/250, 200/400, 300/600, 500/1000 and up. Hand cap 250, almost never reached.
20. Two players bust in one hand: fewer chips at the start of the hand places lower.
21. **The kit's `icm()` gives a busted stack 0 points** even when its place is paid. Pay busted seats from `bust_order` and call `icm` on live stacks only.

**Uploading**
22. `agent.py`, or a zip with `agent.py` at the top and data files beside it. `poker-agent check`, `pack`, `play`.
23. One upload every 30 seconds. **A passing upload becomes the live bot by itself.** A round takes whichever bot is live when it starts.
24. Results come per team: average points and places. **Results by table are only in the hand history,** which was ready minutes after a round at the Bay Area.
25. The team page has a health record: decisions, missed, restarts, the last error. Read it after every run.
26. **No active bot when a round starts means zero for that round.**
27. **Practice runs came every 10 minutes during the build hour** at the Bay Area, about 1,000 tables each. A bot uploaded at minute 15 has field data by minute 25.
28. **Each team gets a build machine** set up like the tournament's, by SSH. Time the bot there, not only on the laptop.
29. **Our own bot can sit at a table as a filler that does not score** (the history marks it). Leave those tables out when adding up points by version.

**Ignore the side prizes** (most all-ins, most calls and so on). One team gave up 4.45 points per table for one.

---

## 1. The game in ten lines

For anyone who has not played. Hiếu asked for this in the call.

1. Eight bots sit at a table with the same number of chips. They play hands until one is left or a hand limit is reached.
2. **Points go by finishing place** (50, 30, 20 at the first regional, nothing for 4th to 8th). Chips are only a way to get a place.
3. A fair share is **12.5 points per table**. Fifth place needed about 18 at the Bay Area and about 20 in Boston.
4. So **staying alive is worth more than winning chips.** But doing nothing is not staying alive: in the real Bay Area field, bots that never played scored about 10. (Our simulator said 22. Its opponents bust each other too fast.) The top teams raised a lot and called little.
5. In a hand each bot gets hidden cards. Five shared cards come in three steps: the **flop** (3), the **turn** (1), the **river** (1). Best five-card hand wins the chips in the middle (the **pot**).
6. Before each step the bots bet. A bot can **fold** (give up), **check** or **call** (stay in), **bet** or **raise** (put in more), or go **all-in**.
7. Two forced bets, the **blinds**, start every hand and grow during the table. A stack is measured in big blinds (BB).
8. **ICM** is the formula that turns chip stacks into expected points. Its main message: a chip we lose costs more than a chip we win is worth.
9. A **range** is the set of hands a player can have, given what he has done. We never know his cards; we count against his range.
10. A round is thousands of tables with the same bot. One table is luck. Ten thousand tables are a measurement.

---

## 2. The night before

1. Sleep. The day is eight hours long and the last round counts most.
2. Both laptops: charger, the repo pulled, WSL working, `eval7` importable.
3. Run the tested bot's checks once and see them pass. (The tested bot is for understanding and rehearsal. On the day its ideas are rewritten, not pasted.)
4. Two AI tools logged in on each laptop, with paid limits. A Boston winner wrote that usage limits were a real problem.
5. This file open offline. The prompts in section 6 in a text file, ready to paste.
6. Agree who is the **driver** (section 3).
7. Do one 60-minute rehearsal on a twist you have not seen, from a clean file. If there is time for only one thing tonight, do this.
8. If you have a GTO solver and an hour to spare after the rehearsal: [solver-fetch-guide.md](solver-fetch-guide.md) says exactly what to run. All-in tables with ICM first. [31]
9. **Sign in to the tournament site tonight** (pokerbot.sequoiacap.com/tournament) and read its Getting Started and Format pages. Look for the round weights, the build machine and the practice runs. [35]
10. **Read the Bay Area starter kit's three documents once:** `README.md`, `AGENTS.md` and `RULES.md`, in either public repository listed in [intel-earlier-regionals.md](intel-earlier-regionals.md). Twenty minutes. It is the same kit with another twist. Read; copy nothing. [34]
11. For the rehearsal's twist, try one the engine supports and no regional has used: **two boards**, or **a round of exchanging cards**. That is a guess at what is left, not a prediction. [34]

---

## 3. How the team works on the day

From Sam and Hiếu's call: "relax, deep breath, do it with a calm mind, go through a playbook."

1. **One source of truth.** One bot file. One person, the **driver**, edits it and submits. The other is the **checker**: reads the rules, writes tests, reads results, reviews every change before it is submitted.
2. **Nothing is submitted that the checker has not seen run.**
3. **Commit a working file before every large edit.** Name the files `bot_r1.py`, `bot_r2.py` and so on. The previous one is always ready to submit again.
4. **The same loop every round** (section 11). A routine saves thinking for the decisions that need it.
5. **Fewer decisions.** Every branch in the code is a place for a bug. Prefer one rule that covers many cases. From the call: "you have so many decisions to make: run away from it as much as possible."
6. **One table is noise.** A replay where the bot loses with aces says nothing. Only the average over the round speaks.
7. **When stuck for five minutes, go back to the last file that worked.**
8. **Say the plan out loud before each submission:** what changed, why, and what we expect to see.
9. Eat and drink water between rounds 3 and 4.

---

## 4. The build hour, minute by minute

| Minutes | Do | Done when |
|---|---|---|
| 0 to 5 | Both read the rules page and the starter kit. Checker answers the seven questions of section 5 on paper. **Ask for the round weights** | The twist is written in two sentences. The weights are written down |
| 5 to 15 | Driver: the template bot with a wrapper that answers check, else fold. **Upload it** | The platform accepts a bot from us |
| 5 to 15 | Checker: print one observation from the local simulator. List its fields. Test the kit's ICM helper (section 8) | We know what the bot can see |
| 15 to 35 | Driver: the logic of section 7, written fresh on the kit's interface. Before-the-flop table, ICM rule for all-ins, bet good hands, fold bad ones. A counter for fallbacks | It plays 20 local tables with no error and no fallback |
| 15 to 35 | Checker: the twist. What new decision is there? What is the simplest sound answer? | A rule for the new decision, in words |
| 35 to 50 | Add the twist's rule. Run the tests of section 8. Time the decisions, **with the reserve set to zero** | Tests pass; slowest decision far under 1 ms; no failed decision |
| 50 to 55 | Add the version line (section 10), by seat | Two or three versions differ in one setting each |
| 55 to 60 | **Upload. Confirm it was accepted. Stop editing** | The accepted file is saved as `bot_r1.py` |

Rules for the hour:
- **A working simple bot at minute 15 beats a clever broken one at minute 59.**
- If at minute 45 the twist's rule is not working, submit without it.
- The upload test at the first regional rejected a bot that failed more than 10% of decisions. Leave time for a second upload.
- **A passing upload goes live by itself.** In the last minutes before a round, upload only what you want played.
- **Start the twist's rule by minute 15, in words.** At both regionals the twist carried information that the ordinary decisions then ignored.

---

## 5. A brand-new version of the game: what to ask

Two regionals had two different twists. Both kept the normal deck, board and hand ranking, and added **one new decision** or **one new piece of public information**.

### The seven questions

| | Question | Why it matters |
|---|---|---|
| 1 | How many cards do I hold, and when? | Hand strength before the flop changes. With three cards, a top-8% hand is about a top-3% two-card hand |
| 2 | What can everyone see that they could not before? | A shown card turns his range from hundreds of hands into a few dozen. Count them exactly |
| 3 | Is there a new decision? When, and what are the legal answers? | It needs its own rule, and a legal default if anything fails |
| 4 | What does an opponent's choice tell me? | A player who kept two of three cards kept his best two |
| 5 | Do hands run stronger, weaker or closer together? | Every threshold moves. All-in bots stopped winning in the three-card game |
| 6 | Is there a second resource (extra chips, a budget, a purchase)? | It has a price. Work out what it is worth in points before spending it |
| 7 | What did **not** change? | Keep it. ICM, the time limit, the wrapper, the counters all carry over |

### What to do with the answers

1. **Get the new card rules right first.** In our test of the first regional's variant, ranking three-card hands properly was worth 4.0 points per table and reading the shown card 2.4. Choosing cleverly which card to show was worth 0.2.
2. **Then the new decision, with the simplest sound rule.** "Keep the two cards that make the best hand now."
3. **Leave mind games for a version test** (section 10).
4. **The rules are whatever the platform's code does.** Print the legal actions it reports in odd spots (a short all-in, a blind bigger than a stack). Do not assume the textbook rule. Our own simulator had this wrong until it was compared with the engine line by line.
5. **Anything you can see cannot come later.** Shown cards and discards are out of the deck: for his range, and for our own draws.
6. **A tie is its own outcome.** Do not count it as half a win.
7. **Rebuild any number table that depends on the cards.** The hold'em all-in table was up to 11 points wrong for three-card hands.

---

## 6. Prompts to paste into the AI tools

From the call: give the tool the background first, then one specific instruction. Each prompt below is written that way. Fill the brackets.

### Prompt A: understand the twist (minute 0)

```text
Background. We are in a 60-minute bot-building contest. The game is an 8-player poker sit-and-go scored by
finishing place ([payout]). The bot is one Python file with 1 ms per decision, no network, and memory that
resets every table. Here are the rules of today's variant and the starter kit's interface:
[paste rules and the agent template]

Task. Answer these seven questions, each in two lines, and nothing else:
1. How many cards does a player hold, and when does that change?
2. What is public now that is hidden in ordinary hold'em?
3. Is there a new decision? When is it asked, what are the legal answers, what is a safe default?
4. What does an opponent's choice in that decision tell us about his hand?
5. Do hands run stronger, weaker or closer together than in hold'em? Why?
6. Is there a second resource besides chips? What is it worth?
7. What is unchanged?
Then list every rule that is ambiguous, as a question for the organizers.
```

### Prompt B: build the first bot (minute 5)

```text
Background. [same first paragraph]. Here is the interface and one real observation printed from the local
simulator: [paste]. Here are our rules for ordinary hold'em, in words: [paste section 9 of the playbook].
(All code must be written during the event: paste rules and numbers, never our old code.)

Task. Write ONE Python file that:
- keeps nothing in self or in globals: all state for a table is packed into the memory bytes it returns;
- wraps the whole decision in try/except and answers check if legal, else fold, on any error, and counts
  every such fallback in the memory so we can see the count;
- decides a raise before a call (call is legal for the big blind in an unopened pot); a raise amount is
  the total bet for the round;
- reads the payout from state.config.payouts on every decision;
- never returns an action that is not in the legal list, and clamps every bet between the legal minimum and maximum;
- keeps our before-the-flop table and our all-in rule (compare ICM points after win, split, loss and fold);
- after the flop bets top pair or better and folds the rest to a bet, unless the price is very good;
- answers the new decision with this rule: [the rule in words], and with [safe default] if anything fails;
- has one settings dictionary at the top and a line MODE = "normal".
Do not add opponent modelling, bluffs or search. Do not import anything outside the standard library and eval7.
Then list the three most likely bugs in what you wrote.
```

### Prompt C: review before upload (minute 35, a different tool or a fresh session)

```text
Here is a bot for [variant, two sentences] and the platform's interface: [paste both].
Find defects only. For each: the input that triggers it and the wrong output. Check in this order:
1. Can it ever return an illegal action or amount? (all-in for less, a blind bigger than a stack, heads-up)
2. Can it raise an exception the wrapper does not catch? Can it loop or take more than 1 ms?
3. Are ties, side pots and the chips of the actual action handled when it compares outcomes?
4. Does it treat any card it can see as still in the deck?
5. Does any counter mix situations that are not the same (flop and river, heads-up and multiway)?
6. Does state from one hand leak into the next?
Do not suggest features.
```

### Prompt D: read a round's results (between rounds)

```text
Here are our results for round [k]: [paste the per-table list or the hand-history sample].
Our bot's versions were assigned by [rule]. Report, in a table:
- points per table for each version, with the number of tables and one standard error;
- how often we finished 1st, 2nd, 3rd, and how often we busted first;
- timeouts, errors and illegal actions;
- for the field: how often opponents fold to a bet on the flop, turn and river, by bet size
  (small: under 45% of the pot; mid; big: 85% or more);
- of the players who bet the flop: how often they bet the turn as well; the same for turn and river;
  how often they bet when checked to; how often they re-raise before the flop; how often they go all-in;
- of the players who bet the river and then showed their cards: how many held a weak hand (less than a pair
  of the board's second card), how many a strong one;
- the three situations where we lost the most chips.
Say which differences are larger than two standard errors. Do not recommend a change for one that is not.
```

---

## 7. The first bot: what goes in, what stays out

### In

1. **The wrapper.** Any error answers check, else fold.
2. **Legal answers only.** One function turns "what we want" into something in the legal list.
3. **Before the flop: a table by position and stack.** Open, fold, all-in or fold when short.
4. **All-ins by points, not chips.** Compare ICM after a win, a split, a loss and a fold. Call all-ins with very few hands: Hiếu's measured rule was the top 2.5%, and 15% heads-up, worth 1.5 to 7 points per table in the simulator.
5. **After the flop: value only.** Bet top pair or better. Fold the rest to a bet, except draws at a good price.
6. **One bet size per situation,** never per hand.
7. **A mode line** at the top: `MODE = "normal"`. Changed by hand at each submission (section 12).
8. **A version line** chosen by our seat number (section 10).
9. **A clock check** before anything optional. Our own work should end by 400 to 600 µs.

### Out, until a round's results ask for it

- Bluffs. In our tests they cost a little against opponents that call too much.
- Opponent modelling beyond three counters per seat.
- Anything that uses the time reserve.
- The work queue.
- A new decision engine. **The tested bot is the baseline.** New ideas enter as versions.

---

## 8. Tests before the first upload

Fifteen minutes. Each one found a real bug in our own work.

| Test | Known answer |
|---|---|
| The kit's ICM helper, a busted stack | `icm([0, 4000], [50, 30, 20])` must give the busted player 30, not 0. The first regional's helper returned 0 |
| ICM adds up | For any stacks, everyone's points sum to the payout |
| Two players bust in one hand | The bigger starting stack gets the better place |
| A certain split | A board that plays for everyone: calling cannot lose. The bot must not fold |
| A call is priced as that call | A 400 call from a 1,000 stack leaves 600 on a loss, not 0 |
| A short stack against two all-ins | It can only win the main pot |
| Legal answers | Feed the bot 1,000 random observations from the local simulator. Every answer must be in the legal list, every amount between the minimum and the maximum |
| A short all-in | Print what the platform lets the next player do. Believe the platform |
| A blind bigger than a stack | The hand must still run |
| The clock | Time 1,000 decisions on one process. Look at the slowest, not the average |
| The new decision | Three hand-made cases with an obvious answer, and one with bad input that must return the default |

---

## 9. The poker rules the bot needs

Each is one line of logic. Entry numbers point to the reasons.

### What the real field did, and three versions to try first

From the Bay Area's practice round and two teams' scored rounds (log entry 34). Another twist, another city: read Pittsburgh's own numbers in the first practice round before trusting these.

- **The field folded too much.** It folded to 46% of bets after the flop. A heads-up flop bet by the raiser took the pot 45% of the time at 40% of the pot and 68% at 70%; a bluff needs 29% and 41%. Jams were called 10 to 18% of the time. All-in re-raises over one open, at 15 to 50 big blinds, took the pot three times in four.
- **Where it did not fold enough to pay:** bets into two or more players, a second bet on the turn after a call, and all-in re-raises above 50 big blinds.
- **What went with points:** raising first in, and betting the flop after raising. **Against:** limping, calling, seeing many flops, going to showdown.
- **The top ten:** played 38% of hands, open-raised 26%, bet the flop 74% of the time after raising, jammed 30% of hands at 12 big blinds or less, limped 2%.
- **Bots that never played scored about 10.** The fair share is 12.5.

Three versions, one switch each, **in this order** [35]:
1. **Open wider late:** button 55 to 65%, small blind 75 to 90%. In our simulator it never lost against the three opponent mixes that fold most (+1.1, 0.0, +0.4 points per table). Two leaders did this; the 6th-place team lost points doing it.
2. **Bet the flop** heads-up after raising before it, three times in four, half to three quarters of the pot, **once the practice round shows folds above what the size needs.** One bet. No second bet on the turn without a hand.
3. **Re-raise all-in from the big blind** against a late open, with the top quarter of hands, at 15 to 50 big blinds. **Last, and on one seat's tables only.** A blunt form of it lost 2 to 2.5 points per table in our simulator, whose opponents call more than the Bay Area field did. Try it only if Pittsburgh's field folds to re-raises about three times in four.

Our simulator cannot settle these. Its opponents are weaker than the real field and bust each other faster [35].

### Before the flop
1. Fewer hands in early seats, more in late seats. [21]
2. With 10 big blinds or less: all-in or fold. [21]
3. **Calling an all-in needs a much better hand than making one.** By ICM it needs 52% to 73% against his range, not 50%. [1]
4. Steal the blinds from seats that have folded nearly every hand. Each such seat is worth about 1 point per table. [7]
5. A re-raise as a bluff only against a seat we have seen fold to re-raises, and never with a hand outside the top quarter. One team re-raised 58% of the time with anything and finished 100th of 125. [21]

### After the flop
6. Judge a hand against **the hands he bets with**, and separately against **the hands that continue if we raise**. [20]
7. A weak pair and a strong draw are opposite hands. The pair is ahead now and loses ground; the draw is behind now and gains. [3, 14]
8. **Do not bet or raise a hand that only better hands call.** From the call: "I know that I beat you. Maybe I will even raise you. But there's no point." Check it, and call if the price is right.
9. The situation chooses the bet size. Same size for strong hands and bluffs. [9]
10. No bluff into two or more players. No bluff in a big pot. [13]
11. A seat that could have bet and did not has a weaker range. [13]
12. **Before calling the flop or the turn with a middling hand, ask: does this seat bet again?** If it bets the next street more than half the time, fold now, unless we would call again. "Called the flop, folded the turn" is the sample bot's worst line. [29]
13. **Bets come in three sizes:** small (under 45% of the pot), mid, big (85% or more). Count each seat's folds by the size it faced. Choose one size per spot from that count, the same for every hand we bet there. [30]
14. **Know where the hand sits in our own range.** The top bets. The bottom may bluff, and no more hands than the size can carry. The middle checks: a hand that can win a showdown is not a bluff. [30]

### By street: what ICM changes
1. **Early in a table: nothing.** A bet of 5 to 15% of our stack costs 1 to 3% more than its chips. Play the chips on every street.
2. **With 4 or 5 players left,** a bet or call needs more than its price says: a quarter of our stack, 3 points more; half our stack, 7 more; all of it, 15 more.
3. **A river value bet of half our stack with 4 left must win 57% when called,** not 50%. Check the thin ones.
4. **Never check a strong hand on the river to keep the pot small.** Betting three streets is the best line the bot has.
5. **Weigh the line, not the call.** A flop call of 4% of our stack opens a line worth 29% of it. [29]

### The river with no pair
From the call: "what you bet with a king is very different from what you call with a king."

| Our hand | Nobody has bet | He bets |
|---|---|---|
| Ace-high or king-high | **Check.** It may win a showdown. Betting only gets called by better | Call only if this seat bluffs rivers more than the price needs: 20% for a third of the pot, 25% for half, 33% for the pot. With no evidence, **fold**: this field does not bluff rivers |
| Queen-high and lower | Check. A bluff only with river evidence that this seat folds | Fold |

- Our cards hardly matter when we call with a hand that only beats bluffs. **His bluff share decides.** [13]
- Evidence about the river comes from the river. Folds on the flop do not count. [25]

### Reading seats
15. Count per seat and per street: folds to a bet, bets when checked to, folds to a raise. This is "machine learning on the fly, quickly, roughly" (the call). [4, 13, 25]
16. Every count starts from the field's average and moves slowly. Twenty-five observations can still be wrong by 20 points. [13]
17. A wrong label costs more than no label. [4]

---

## 10. Testing versions inside a round

**Sam and Hiếu's method** (the call of 11 November; log entry 27). It answers one question fast: which of our versions earns more against today's field?

### The idea
1. Write up to five versions of the bot: different settings, or small changes in logic. They live in the same file.
2. Each table gets one version, chosen from **our seat number** at that table.
3. After the round, add up points by version. Every version met the same field in the same round.
4. Results by table are only in the hand history. At the Bay Area it was ready minutes after a round, so we can know **before round k+1**. [34]

### The assignment

```python
VERSION_BY_SEAT = [0, 0, 0, 0, 0, 1, 2, 3]      # seats 0 to 4 play version 0 (the proven one)

def version_for(state):
    return VERSION_BY_SEAT[state.config.seat % len(VERSION_BY_SEAT)]
```

- **Why the seat, and not the table number?** The kit shows the bot a `table_id`, but the hand history names tables by `iteration` and `table` and does not carry that id. The history does give our seat at every table. So a version chosen by seat can always be read back. [34]
- Seats are dealt at random for every table and the first button is random, so no seat is a better position than another.
- Eight seats give shares in eighths: 62.5% for version 0 above, 12.5% for each of three others.
- For a finer split, add the suits of our first hand (entry 23): the history has our cards too.
- **Never use Python's `hash()`** for anything that must be recomputed later: it differs from process to process.
- The version depends only on the seat, so it needs no memory and is the same on every decision of the table.
- Version 0 is always the one we would submit if we were not testing.
- Each other version differs from version 0 in **one thing**.

### A version that is already written
`holdem_bot_v2.py` is version 2 of the sample bot: three switches on top of version 1 (a call that looks one street ahead, bet sizes in three buckets, a model of our own range; entries 29 and 30).

```python
V2 = dict(plan_calls=True, size_buckets=True, own_range=True)
VERSIONS = [dict(), V2]
WEIGHTS = [80, 20]
```

- Against our stand-in opponents it scored 0.33 points per table more than version 1. **That is too small to confirm in one round** (2,000 tables can trust about 0.9). Read it over several rounds, or drop it.
- Its slow decisions take about twice as long as version 1's. **Look at timeouts by version before points by version.**
- The same pattern serves any idea of Hiếu's and Huy's: one switch, off by default, on in one version.

### What it needs. Check in the first practice round
1. **The bot can see its seat:** `state.config.seat`. Confirm in Pittsburgh's kit.
2. **The practice round's hand history gives the same seat number** for a table we can recognise (by our first hand's cards). Check once.
3. **The hand history is ready before the next round starts.** At the Bay Area it was ready within minutes. Results by table exist nowhere else.
4. If 2 fails: use the suits of our first hand (entry 23).
5. If 3 fails: the method still works, one round later.

### How much it can tell us

One table's score varies by about 18 points. So:

| Tables for a version | One standard error | A difference from version 0 we can trust |
|---|---|---|
| 500 | 0.80 | about 1.7 |
| 1,000 | 0.57 | about 1.2 |
| 2,000 | 0.40 | about 0.9 |
| 6,000 | 0.23 | (this is version 0 at 60% of 10,000) |

- **Five versions on 10,000 tables can find a difference of about 1.2 points per table. They cannot find 0.3.**
- With five equal versions, the best-looking one will look about half a point better than it is, by luck alone.
- So: **few versions, big differences.** Two or three is usually right. Five in practice rounds, where it costs nothing.

### Changing the weights between rounds

1. A version that is **more than two standard errors better** than version 0: it becomes version 0.
2. **Between one and two:** give it more tables next round (10 to 30). Do not promote it yet.
3. **Worse by more than one:** drop it.
4. Move weights **halfway**, not all the way. The data is rough.
5. Keep version 0 at 50% or more in rounds 1 to 3, 80% in round 4, **100% in rounds 5 and 6.**

### What testing costs
A version that is worse by 1 point, on 10% of tables, costs 0.1 points per table for that round. In round 1 that is 0.1 weighted points. In round 6 it is 0.6. **Test early.**

### Cautions
- Check that the versions are balanced by seat when the first results come.
- Compare **points per table**. Fold rates and the like explain a difference; they do not decide.
- A result from round 2 describes round 2's field. The field changes as teams resubmit.

---

## 11. Between rounds: the 20-minute loop

| Minute | Checker | Driver |
|---|---|---|
| 0 to 3 | Read the score: ours, the cut line (5th), the top | Save the submitted file under the round's name |
| 3 to 8 | Points by version. Timeouts, errors, illegal actions | Open one replay where we busted early. Bug or bad luck? |
| 8 to 12 | Field numbers from whatever histories have arrived (prompt D) | List the one or two changes the numbers support |
| 12 to 16 | Review the change. Run the tests of section 8 | Make the change. One thing at a time |
| 16 to 19 | Say the plan out loud | Upload. Confirm it was accepted |
| 19 to 20 | Write one line in the notes: what changed, what we expect | Breathe |

### What to look at, in order

1. **Did it run?** Timeouts, errors, illegal actions. Any of these comes before strategy.
2. **Score against 12.5 and against the cut line.** At the first regional 18 per table reached the top 5. That is context, not a target for Pittsburgh.
3. **How we finish:** share of 1st, 2nd, 3rd, and how often we are the first out. First out often means calling all-ins too wide.
4. **Versions** (section 10).
5. **The field:** folds to a bet by street and size; bets when checked to; re-raises before the flop; all-ins.
   - **Folds by bet size** (small, mid, big). If small bets get under 15% folds, a small bet is never a bluff. If big bets get no more folds than mid ones, bet big with strong hands. Our stand-ins: 7% to small, 23% to mid, 26% to big. [30]
   - **Bets again.** Of the seats that bet the flop, how many bet the turn? Over half: fold middling hands on the flop. [29]
   - **What river bettors show at a showdown.** If under 1 in 20 of them shows a weak hand, this field does not bluff rivers: fold hands that only beat a bluff. If it is 1 in 4 or more, call them. This is the one number that tells "bets a lot because he bluffs" from "bets a lot because he has it". [28]
6. **Our own leaks:** the three situations where we lose the most chips.

### Our three bets on the field, and what ends each

The bot is far from a solver's play in three places on purpose. Each is right only while the field behaves as assumed. Check all three after every round. [33]

| Our bet | It assumes | Change it when |
|---|---|---|
| Call all-ins with few hands | Bots jam tighter than theory | First-in jams at 10 big blinds or less come from more hands than we assume (about 28% at 10 big blinds, 40% at 8, 55% at 5). Read the hands shown at all-in showdowns. Then use the "twice equilibrium" column of the solver tables |
| Fold to river bets unless we beat value hands | Nobody bluffs the river (we assume 8%) | Weak hands are more than about 15% of shown river bets. Then raise the 8% toward what was shown |
| Bluff little | The field calls too much | Folds to a bet are more than the size needs: 25% for a third of the pot, 40% for two thirds, 50% for the pot. Then lift the bluff cap for that size. **The Bay Area field passed this line** (46% folds to bets after the flop) [34, 35] |

### When to change the bot

- A bug: always, now.
- A setting: when a version beat version 0 by two standard errors, or the field number is far from what the setting assumes.
- New logic: only as a new version at 10%, never as the whole bot.
- **Nothing:** a fine answer. Submitting the same file again is a decision, not a failure.

### What not to do

- Do not rewrite after one bad round. One round of 10,000 tables is good to about ±0.4 points.
- Do not tune against our own earlier bots. That put a team 100th of 125.
- Do not change two things at once. We will not know which one worked.
- Do not chase a replay.

---

## 12. The six rounds

Weights 1, 2, 3, 4, 5, 6 at the Bay Area: total 21. **Rounds 4 to 6 carry 15 of the 21.**

**Boston's last round counted 13 times** [34]. If the weights were 1, 2, 3, 5, 8, 13 (only the 13 is known), the total is 32, round 6 is 41% of it, and rounds 1 to 3 together are 19%. **Write Pittsburgh's weights here before round 1:** ____. The steeper they are, the cheaper early tests are and the more round 6 decides. Use the real weights in every sum of sections 13 and 14.

If hand histories arrive one round late, what we learn in round k first helps in round k+2. With results by table (section 10) it helps in round k+1.

| Round | Weight | Purpose | Version 0 share | `MODE` |
|---|---|---|---|---|
| Practice | 0 | Does it run? Any fallbacks? Does the history show our seat? The field's fold rates. Up to four versions | 25% | normal |
| 1 | 1 | Measure the field. Widest testing | 50 to 60% | normal |
| 2 | 2 | Confirm round 1's best. Test the next ideas | 60% | normal |
| 3 | 3 | Last round for real tests | 70% | normal |
| 4 | 4 | Lock what is confirmed. One small test at most | 80 to 90% | normal |
| 5 | 5 | The best version only | 100% | normal |
| 6 | 6 | See sections 13 and 14 | 100% | by position |

**The mode line.** One word at the top of the file, changed by hand at each submission:
- `safe`: no bluffs, no steals beyond the table, the tightest all-in calls. For protecting a lead.
- `normal`: the tested bot.
- `push`: wider steals and re-raise all-ins against seats seen folding. For a team that must gain.

The mode changes settings. It does not change code paths, so every mode has been running all day.

---

## 13. Round 6, layer 1: what our position asks for

Round 6 is 6 of the 21 weight points with weights 1 to 6. **One point per table in round 6 is 6 weighted points.** With Boston's weight it is 13. In Boston fifth beat sixth by 0.59 weighted points: 0.05 points per table in round 6.

### Step 1: do the arithmetic

1. Take the standings after the last round we can see.
2. **Gap** = our weighted points minus the 5th-placed team's (or the 6th's if we are in the top 5).
3. **Divide the gap by 6.** That is how many points per table round 6 must change by, between us and that team.
4. Compare with what one round's luck can do: about **±0.4 points per table**, which is ±2.4 weighted points.

At the first regional 5th and 6th finished 4.5 weighted points apart: 0.75 points per table in round 6.

### Step 2: find our row

| Where we stand | What round 6 has to do | What we submit |
|---|---|---|
| **Safe:** in the top 5, more than 6 weighted points ahead of 6th | Not go wrong | The round 5 file, unchanged. `MODE = "safe"` only if that mode has already run in an earlier round. No new code, no testing |
| **On the line:** within 3 weighted points of 5th, either side | Be a normal good round | The best measured version, 100% of tables, `normal`. Only changes confirmed by two rounds |
| **Chasing:** 3 to 12 behind 5th | Beat the teams above by 0.5 to 2 points per table | `push`, built from the exploits the field has confirmed all day. Accept a wider spread of outcomes |
| **Far behind:** more than 12 | Something unusual | The boldest version we have. Nothing to lose. Also try what we want to learn for later |

### Three things that hold in every row

1. **The risk is taken in the choice of file, never inside a table.** A bot that gambles at the table loses points on average. The bet is which version to submit. [12]
2. **Wildcards go by score across regionals.** A team in 6th to 8th still has a way in, and it is paid in total points. For those places the best **average** version is usually right, not the wildest one. Go wild only when the top 5 is the only way and it is far.
3. **Upload early and confirm.** The most expensive mistake in round 6 is a file that was not accepted.

### Inside a table: what ICM asks by stack

The bot does this itself. It helps to know why it folds.

| Our stack at the table | What the bot should do |
|---|---|
| Biggest | Raise the middle stacks, who cannot afford to bust. Stay out of all-ins with the other big stack |
| Middle, with a short stack about to bust | Fold nearly everything until he busts. Each place is worth points |
| Middle, no short stack | Play the table. Avoid all-ins against stacks that cover us |
| Short (10 big blinds or less) | All-in or fold. Waiting costs blinds |
| Two others are all-in before us | Fold all but the very best hands. One of them is about to hand us a place |
| Three players left | Every place is paid now. Play nearer to chips |

---

## 14. Round 6, layer 2: everyone else is thinking too

Sam marked this in the call: "adjust behaviour based on likely behaviour. First order. Second order."

Layer 1 was what we should do. Layer 2 is what the other 150 teams do with the same reasoning, and what that does to the tables we sit at.

### Three kinds of team in round 6

| Kind | What their bot does in round 6 | How we know them at a table |
|---|---|---|
| **Frozen leaders** | Exactly what it did in round 5. They are protecting a lead | They play as the field's best did in the histories |
| **Chasers** | More all-ins, more re-raises, more bluffs than before. They need a jump | A seat that raises and re-raises far more than the field's average |
| **Gone** | Whatever was submitted hours ago, or a bot that only checks and folds, or one that times out | A seat that has folded or checked every hand so far |

Do not guess the mix. At the first regional about 127 of 148 teams played each round, re-raises before the flop went from 6.9% to 12.3% over the night, and each of the ten weakest teams was worth 1.2 to 1.85 points per table to a good bot.

### What that means for us, item by item

1. **Do not be the folder.** Strong teams folded to 81% to 87% of re-raises, and a team that re-raised 60% of the time took 1.4 to 1.7 points from them. Chasers will do this in round 6. Against a seat seen re-raising a lot, continue with the top hands instead of folding everything.
2. **Call all-ins by ICM, not by fear and not by anger.** Against a seat seen going all-in often, the range to call widens a little. It never becomes "call because he is bluffing".
3. **Let the chasers knock each other out.** Two all-in before us: fold. Their war pays us a place.
4. **Keep stealing from the seats that are gone.** They did not change. Find them in the first 15 to 20 hands by their fold counts.
5. **Open a little tighter with a raiser behind us, a little wider with dead seats behind us.**
6. **No new bluffs against chasers.** A team that needs chips calls and raises more.
7. **Per seat, never for the whole table.** The field is a mix of the three kinds. A setting that assumes "everyone gambles now" is wrong at most seats. Let the counters decide seat by seat.
8. **The frozen leaders' leaks are still there.** Whatever the histories showed about the best teams (they folded to 59% to 69% of flop bets) holds in round 6.
9. **Everyone is working from old news.** Round 5's histories arrive too late. Every team's round 6 file answers round 4. So round 4's field, plus round 5's scores, is the freshest picture anyone has.

### The two traps of second-order thinking

| The thought | Why it fails | Instead |
|---|---|---|
| "Everyone will gamble in round 6, so we fold more" | It makes us the folder that chasers farm (item 1). And two thirds of seats are not gambling | Per-seat counters; correct calls |
| "Everyone will tighten up against the gamblers, so we steal more" | The chasers are still there and they re-raise steals | Steal from seats that have shown they fold, not from an idea of the field |

**The safe summary:** our best answer to a field we cannot see is a bot that reads each seat for 20 hands and answers that seat. That is what the counters are for. Layer 2 changes two settings (how we answer re-raises, how wide we call all-ins from a frequent jammer) and nothing else.

### If we are the chaser

1. Use `push`, not a new bot.
2. Aim at the two softest targets: seats that are gone, and seats that fold to re-raises.
3. Do not widen all-in **calls**. Widen all-in **raises**. The first regional's write-up: every kind of all-in raise before the flop made money; calling them did not.
4. Check that `push` has run in an earlier round or a practice round. An untested mode in round 6 is a coin flip on a bug.

---

## 15. If something breaks

| What happens | Do |
|---|---|
| The upload is rejected | Submit the last accepted file again at once. Then look for the cause |
| Timeouts in the results | Remove the newest optional step. Check the slowest decision locally |
| Errors or illegal actions | The wrapper should have caught them. Find the path that skipped it. Until then, the previous file |
| The score fell off a cliff in one round | Look for a bug first: bust rate, timeouts, a version that crashed. Then the field |
| A version shows 0 tables | The seat number in the history is not the one the bot saw. Compare one table by our first hand's cards |
| The AI tool hits its limit | The other tool. The prompts are in a text file |
| We disagree and the clock is running | The driver decides. Discuss it after the upload |
| We do not understand a rule | Ask the Gamemaster. Asking is free |

---

## 16. Questions for the Gamemaster

Ask early. The answers decide what is worth building.

The Bay Area kit answered most of the old list (section 0). These are still open:

1. **What are the six round weights?**
2. Is the payout the same at every table, or a different split of 100 at each?
3. How much grace is there beyond 1 ms before the reserve is charged?
4. Can a round drop teams part-way ("culling")? Is there a correction for all-in luck? The platform's records have fields for both.
5. When is a round's hand history available, and may we fetch it with the API key?
6. How many tables in a scored round? Are there practice rounds between them?
7. Is the final standing shown after every round?
8. May a bot's zip include data tables we generate during the event? (The kit allows data files; this asks about the rule.)
9. For the twist: every rule we marked as ambiguous in prompt A. Who pays, what is public, how ties break, and what happens when a bot fails in the new phase.

---

## 17. Talking points for the last team call

For Sam, Hiếu and Huy, the evening before. Ten minutes.

1. **The tested bot is the baseline.** New ideas enter as versions on a small share of tables. Nothing replaces the engine the night before.
2. **Survival is the score.** Check-and-fold alone scored 22 in the simulator. Everything else is built on not busting.
3. **The twist: get the card rules right first.** That was worth about 5 points per table in our test. The clever parts were worth less than 1.
4. **The table-number version test** (section 10). Confirm three things in the first practice round: the bot sees the number, the results show it, and the results come quickly. Few versions, big differences.
5. **Believe the platform, not the textbook.** Test its ICM helper and its legal actions before trusting them.
6. **Known-answer tests found bugs that 10,000 tables did not.** Fifteen minutes on section 8 before the first upload.
7. **Roles:** who drives, who checks. One file. Commit before every large edit.
8. **Rounds 4 to 6 are 15 of 21.** Test in rounds 1 to 3. Lock in 5 and 6.
9. **Round 6:** do the arithmetic (gap divided by 6), find the row, and remember the three kinds of team. Read each seat; do not guess the field.
10. **Version 2 of the sample bot exists** (a call that looks one street ahead, bet sizes in three buckets, our own range). It is a template and a 20% version. It is not a replacement, and its gain against our stand-ins is small.
11. **Calm.** The same loop every 20 minutes. One table is noise. Submitting the same file again is a decision.
12. **Rule 6.4:** nothing leaves the team until the event is over.

---

## Where the detail is

| Topic | Log entry |
|---|---|
| ICM and all-in calls | 1, 2, 12 |
| Reading seats, showdowns | 4, 6, 13 |
| Variants and the seven questions | 14 |
| Time: the limit, the reserve, the queue | 12, 15, 16, 17 |
| Using the rules; testing early | 18, 19 |
| Draws, raises, theory | 20, 21, 23 |
| The two reviews and what they fixed | 22, 23, 25 |
| The sample bots | 24, 25, and [sample-bots/README.md](sample-bots/README.md) |
| Sam and Hiếu's call | 26 |
| How much of Galfond is in the bots; learning from shown cards | 28 |
| ICM by street; a call that looks one street ahead | 29 |
| Version 2: bet-size buckets and our own range | 30 |
| What to fetch from a solver | 31, and [solver-fetch-guide.md](solver-fetch-guide.md) |
| How close the sample bot is to GTO, and which gaps are on purpose | 32, 33 |
| Second round of intel: Boston, the starter kit, the real field | 34, and [intel-earlier-regionals.md](intel-earlier-regionals.md) |
| That intel checked at its sources; the three versions in our simulator | 35 |
| The table-number version test | 27 |
| What other regionals looked like | [intel-earlier-regionals.md](intel-earlier-regionals.md) |
