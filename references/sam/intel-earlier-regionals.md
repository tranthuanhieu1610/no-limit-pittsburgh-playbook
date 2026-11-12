# Intel from the two regionals already played (collected 2026-11-10 and 2026-11-11)

**Read the "Second round of intel" section first.** It is newer and corrects parts of what follows.

Everything here comes from public posts. I searched X, LinkedIn, GitHub and Threads in Sam's signed-in Chrome, plus general web search. Reddit could not be searched (blocked for the browser tool and for web search); someone should check r/poker and r/csMajors by hand. Facebook was not searched.

## Sources

| Source | What it is |
|---|---|
| [Sequoia on X, Nov 9](https://x.com/sequoia/status/2119839104733200785) (same text on LinkedIn) | Official recap of the Bay Area regional, including the variant |
| [Dylan Nguyen on X, Nov 9](https://x.com/dylann4500/status/2119825592027849158), write-up at <https://dylannguyen.xyz/no-limit> (PDF, 8 pages) | Team "avalon", 6th of 148 at the Bay Area regional. By far the richest source. |
| Artem Saraiev (MIT) on LinkedIn, Nov 10 | A Boston regional winner, heading to the Finals |
| [Ethan (@8igeater) on X, Nov 10](https://x.com/8igeater/status/2120202479208214751) | A photo of the big screen during a build phase. Event not stated; the date suggests Boston. |
| Aryan Mukherjee (UC Berkeley) and Forrest Chou (UC Berkeley) on LinkedIn | Bay Area 1st place, and team "Lemonade" (2nd). No strategy detail. |

Sequoia posted its Boston recap on Wed Nov 11; see the second round below.

## Second round of intel (collected 2026-11-11, evening)

A second search, the night before Pittsburgh. It found much more than the first: Sequoia's Boston recap, a Boston winner's screen, and **five public GitHub repositories from teams at the first two regionals, two of which contain the organisers' starter kit**. Each fact below names its source. "Kit" means the organisers' own files as posted by a Bay Area team; "a team's notes" means one team's writing, which can be wrong.

### New sources

| Source | What it is |
|---|---|
| [Sequoia on X, Nov 11](https://x.com/sequoia/status/2120649414691963202) (same text on LinkedIn) | Official recap of Boston |
| [Abhishek Malani (Sequoia) on X, Nov 9](https://x.com/abhishekm1636/status/2119847873051234551) | Two charts from the Bay Area hand logs, and "two new variants incoming" |
| [Artem Saraiev on X, Nov 11](https://x.com/artemsaraiev/status/2120625066253946924) | Team "0_o GTO Slop", 5th in Boston. One photo shows their terminal with the final standings |
| Nicholas Charland Armstrong on LinkedIn, Nov 11 | 37th of 231 in Boston. States the Boston variant in one sentence |
| Bianca Rosini and Alexandros Phardis on LinkedIn, Nov 11 | Boston participants. Short posts |
| [AlexPha45/No-Limit-Pokerbots](https://github.com/AlexPha45/No-Limit-Pokerbots) | **Boston.** Eight versions of one team's bot for the flop-auction variant |
| [nnicholas-c/poker_sequoia](https://github.com/nnicholas-c/poker_sequoia) | **Bay Area**, team "Double G". The starter kit under `kit/`, their prep notes, about 40 bot versions, analysis of real hand histories |
| [juanponcedeleon/PokerBotArena](https://github.com/juanponcedeleon/PokerBotArena) | **Bay Area**, team "room 705". The starter kit under `starter-kit/`, scripts that talk to the platform, a study of the practice round's field |
| [YeziShanYang/ml-poker-bot](https://github.com/YeziShanYang/ml-poker-bot) | **Bay Area.** A bot, and lessons from the real field |
| [denfujita/poker](https://github.com/denfujita/poker) | **Bay Area.** A bot, and a script that tests it with no time reserve |

All five repositories were found with one GitHub code search for `poker_agent_sdk`. Any team in Pittsburgh can find them the same way.

### Rules first

- **The organisers' "Know Before You Go" email, as a Bay Area team quoted it: "Pre-written code or bots are not allowed; all code must be written during the event."** The same team notes that the official rules make prizes and advancement subject to code review (5.4) and allow disqualification after results (6.1). So these repositories are for learning the interface and the platform tonight. **No code from them, and none of ours, goes into the bot on Thursday.**
- **The tournament site needs a sign-in** (pokerbot.sequoiacap.com/tournament). Its Getting Started and Format pages are behind it. Hiếu and Huy should sign in tonight with their own accounts and read both.
- The kit says "using globals to carry information between tables breaks the rules".
- The kit supports AI assistants openly: it ships an `AGENTS.md` and a `CLAUDE.md` for them.
- I read the repositories through the browser and through four reading agents. Nothing was cloned. The reading tool had kept four large outputs as text files in this session's own folder; I deleted them on 2026-11-11 after a last check.

### Boston, Mon Nov 9: now confirmed

**The variant: flop auction hold'em.**
- "Everyone bids flop chips on 5 candidate cards and the top 3 become the flop" (a participant, LinkedIn).
- Sequoia: "In round 1 the bots bid an average of 28 chips for the flop. By the final round it was 66."
- From the Boston team's code: the auction is its own phase (`state.phase == "auction"`). Five cards are in `state.variant["auction_cards"]`. A bid is five numbers, one per card: `Action("bid", cards=(a, b, c, d, e))`. Flop chips are a separate balance in `state.variant["flop_chips"]`, not part of the stack. An all-zero bid is legal.
- This settles the photo from the first search: **FLOP-CHIPS** is the bidding balance, and it started at 1,000.
- "Boston has no starting ante" (a comment in that code).
- Not found anywhere: whether every bidder pays or only the winners, whether bids are public, how ties break, and what the first flop is when nobody bids. That team assumed the first three cards, and that the two cards not chosen leave the deck.

**The numbers.**
- 270 teams and 330+ students from 30 universities (Sequoia). 231 teams ranked; 194 played round 6 (the winner's screen).
- "60 min to build a bot then 2 hours of live rounds iterating between each" (a participant).
- Final standings, from the photo of a winner's terminal:

  | Place | Team | Total |
  |---|---|---|
  | 1 | Du-o | 727.26 |
  | 2 | Situational Awareness | 715.32 |
  | 3 | BHTG | 680.77 |
  | 4 | Preesh | 656.03 |
  | 5 | 0_o GTO Slop | 641.48 |
  | 6 | Magnus RLsen | 640.89 |

- **Fifth beat sixth by 0.59 weighted points.** At the Bay Area the gap was 4.5.
- **Round 6 counted 13 times.** The same screen says: "Round 6, counted 13x", and "beating him by 0.60 per table" gained 7.8, which is 0.60 times 13. So Boston's weights were not 1 to 6. If they were 1, 2, 3, 5, 8, 13 (my guess; only the 13 is shown), the total weight is 32, fifth place averaged 20.0 points per table and first 22.7.
- In round 6 that team was 4th of 194; the teams just behind it scored 19.82 and 19.38 points per table.

**How the winners worked.**
- Artem Saraiev (5th): "couldn't get cfr working well enough in time, but tons of stats, a few good heuristics, and fast testing got the job done." Earlier: "juggling AI coding agents, dealing with usage limits".
- His screen shows Codex in one terminal and Claude Code in another, each checking the other's claims; twelve bot versions (v012 played round 6); a local arena; a second machine for simulations; and a study of the leader's play taken from the hand histories ("early busts, all-in decisions, auction spending, heads-up results"). The note on the leader: "aggressive play and larger auction payments."
- Bryan Chung (a finalist): "proud of my local agents for beating 268 astras and fables".
- A participant in the top third: "Poker was only half the game. With limited opportunities to test our strategies, deciding which version of our bot to submit became its own exercise in decision-making under uncertainty."
- The Boston repo's team scored 8.09 points per table in the one round it reports, below the fair share of 12.5. Its history is useful as a list of what went wrong: playable hands limped because `call` is legal for the big blind in an unopened pot; the first auction budget spread the chips over the whole table and left most of them unspent.

### Pittsburgh gets a new variant

- Abhishek Malani (Sequoia), Nov 9: "Two more regionals to go, two new variants incoming."
- The kit's rules file is headed "# Bay Area", and the engine says "a regional variant names its location" and "a starter kit ships only its competition's module".
- The Finals: "same format, different variant" (a team's capture of the Format page).
- **What the engine can express** (kit, `variant.py` and the hand-history notes): more hole cards, discarded and exposed cards, an extra decision phase of any kind, per-hand options from table state, an action that carries up to 64 numbers, and **more than one board** (`board_count`). A team's notes also list a bidding or pick phase and an **exchange** phase.
- Used so far: extra hole card with discard and expose (Bay Area); a bidding phase with a second chip balance (Boston).
- **My inference, not a fact:** the two features not yet used are **several boards** and **exchanging cards**. Both are worth five minutes of thought tonight. Whatever it is, expect one new decision phase with its own `state.phase` name and its own `Action` kind, and a default the engine plays when the bot fails.

### The platform contract (from the kit)

**The bot.**
- `class Agent(poker_agent_sdk.Agent)` with `def act(self, state, memory) -> (Action, bytes)`. The return must be a real tuple.
- **Nothing in `self` or in globals survives.** The module is imported once and forked into copies, and any copy may answer any table's turn. The `memory` bytes are the only state. Empty at every table, cut at `state.config.memory_bytes` (64 KB). It travels inside the 1 ms, so keep it small: one team measured 71 µs for a 2.4 KB JSON round trip.
- On an exception or a timeout the table plays **check, else fold** (and the variant's default for its new phase), keeps the OLD memory and counts a failed decision. On an illegal action it does the same but keeps the new memory.

**What the bot sees** (`state`).
- `cards`, `board`, `pot` (all chips in this hand), `to_call` (not capped by our stack), `seat`, `button`, `hand_number`, `players_remaining`, `bust_order`, `phase`, `variant` (a dict with the twist's data), `time_bank_ms`.
- `seats`: for every seat `stack`, `bet`, `status` (`active`, `folded`, `all_in`, `busted`), `shown_cards`.
- `blinds` (`small_blind`, `big_blind`, `ante`), `blind_level`, `hands_until_next_level`.
- `events`: everything since our last turn. `history`: this hand so far. Event kinds: `hand`, `ante`, `blind`, `fold`, `check`, `call` (amount = chips added), `raise` (amount = total bet for the round), `board` (new cards only), `win`, `stack`, `show`, `muck`, plus the variant's own.
- `config`: `table_id` (a string), `seat`, `players`, `variant`, `starting_stack`, `blinds`, `hands_per_level`, `hand_cap`, `payouts`, `decision_ms`, `memory_bytes`, `time_bank_ms`.
- **Not visible:** opponents' names or any id that lasts beyond the table, the round, a seed.
- **Payouts can differ by table.** The kit: "a round can give each table its own random split of 100." Always read `state.config.payouts`.

**Actions.**
- `Action.fold()`, `Action.check()`, `Action.call()`, `Action.raise_to(total)`. There is no separate bet: an opening bet is a raise. **The amount is the total bet for the round,** between `state.can("raise").min_amount` and `.max_amount`.
- `state.can(kind)` returns the legal action or `None`. Check and call are never both legal. **Sending check when facing a bet is illegal and becomes a fold.**
- A variant's own action: `Action("select", cards=(...))` at the Bay Area, `Action("bid", cards=(...))` in Boston.

**Time.**
- Measured by the host on the wall clock, from sending the request to reading the reply. It includes moving the state across, decoding it, `act`, and the memory.
- 1 ms per decision, plus a grace the kit's code sets at 2 ms by default (the event's value is not in the kit), plus a **reserve of 100 ms per table**. Time over the free part is taken from the reserve. A timeout empties the reserve.
- **The upload test has no reserve:** up to 20 hands heads-up against a bot that checks and folds, rejected above 10% failed decisions. The local `play` command always gives the reserve, so a bot can pass at home and fail the upload. One team's script sets the reserve to zero to test this.
- Timing inside our own process is optimistic by 0.1 to 0.4 ms (one team's measurement). Their rule: 300 µs of real work.
- Start-up may take up to 30 seconds. Do the heavy work at import, run one throwaway decision there, then `gc.freeze()`. One team's 99th percentile went from 1,078 µs to 144 µs with `gc.freeze(); gc.set_threshold(50000, 50, 50)`.
- One team measured `eval7.evaluate` on 7 cards at 0.5 µs, and 45 x 100 flop run-outs at 7 ms (too slow).
- No network, no subprocesses, no files for state, no work between decisions.

**The table.**
- 8 players, 2,000 chips, payouts 50/30/20 by default.
- **Blinds, 20 hands per level:** 10/20, 20/40, 30/60, 50/100, 80/160, 125/250, 200/400, 300/600, 500/1000, 800/1600, 1200/2400, 2000/4000. No ante by default.
- Hand cap 250; survivors then split the remaining places by ICM. In the Bay Area practice round 1 table in 10,000 reached the cap.
- Players who bust in the same hand: the one with fewer chips at the start of the hand places lower; equal stacks split.
- Short tables are filled with fillers that play and do not score. **A filler can be our own bot** (the history marks it in `fillers`). A team "out of contention" in a round can also keep playing as a filler. Leave filler tables out of every count of our points.
- Seat order within a table is random, and so is the first button.
- Ties in the standings: countback on the share of tables won (a team's capture of the Format page).

**The kit's `icm(stacks, payouts)`.** A zero stack always gets 0, even when its place is paid: `[1000, 500, 0]` with 50/30/20 hands out only 80. The engine works around this itself. In the bot, give busted seats their place from `state.bust_order` and call `icm` on the live stacks only. It is plain Python; time it with 8 players.

**Uploading.**
- `agent.py` alone, or a zip with `agent.py` at the top level and any data or `.py` files beside it. 50 MB zipped, 200 MB unpacked, `agent.py` up to 1 MB. Python 3.12 with numpy, scipy, pandas, scikit-learn, torch (CPU), lightgbm, xgboost, onnxruntime, numba and `eval7` 0.1.11.
- The kit's commands: `poker-agent check`, `poker-agent pack SRC DEST.zip`, `poker-agent play DIR... --tables 20`, `poker-agent redzone` (a replay viewer). `play` seats as many bots as folders given: repeat folders to get 8.
- One upload every 30 seconds. **An upload that passes becomes the active bot by itself.** Each round takes the bot that is active when it starts. **A team with no active bot scores zero for that round.** During a freeze, uploads and switches are refused. Keep the last good upload's id at hand. One team was caught by auto-activation with a quick test upload.
- **Practice runs during the build hour** (the Format page as one team captured it): about 1,000 tables every 10 minutes, never counted. "Upload v1 by minute 15 and read the practice results and hand histories from minute 25 onward."
- **A build machine per team,** reached by SSH, "set up like the machines the tournament runs bots on" (the kit). That is the place to time the bot.
- Scored rounds at the Bay Area: 20 minutes apart, at least 5,000 tables per bot, results in the following 20-minute window.
- The platform has an API with a key per team (one team's scripts): upload, switch the active bot, read a team "health" record (`decisions`, `missed`, `restarts`, `error_log`), read results, download hand histories. Results per team: `average_points`, `margin_of_error`, `places[8]`. **No results by table; those are only in the hand history.**
- A round's record carries `weight`, `icm_luck_correction` and `culling`; a result row carries `contender` and `culled_at_look`. So a round may drop teams part-way and may correct for all-in luck. Both were off in the practice round.

**Hand histories.**
- Offered when a round completes. At the Bay Area the practice round finished at 03:05 and one team had its file by 03:10. A full round was about 2.5 GB; `?tables=N` gives the first N tables.
- Gzipped JSON lines. Per table: `iteration`, `table`, the seats' team ids and names, `payouts`, and each hand's stacks before and after, events, and every seat's points equity. A private line gives our seat, our cards and our automatic actions.
- **Tables are identified by `iteration` and `table`, not by `table_id`.** See "What this changes" below.

**Side prizes ("mystery prizes").** At the Bay Area: Empty Bluffer (hands won without showdown after exposing a low card and betting), The Shover (hands with an all-in bet or raise), Calling Station (share of decisions that were calls). Counted over all scored rounds, unweighted. One team gave up 4.45 points per table chasing one. **Ignore them.**

### The real field at the Bay Area

From the practice round, 123 teams, 10,000 tables each (one team's study), and from two teams' reading of scored rounds:

- **Field mean 13.0 points per table; top-10 median 22.1; bottom-30 median 6.5.**
- **Five bots that never put a chip in scored 9.25 to 10.77.** That is below the fair share. Our simulator gives a check-and-fold bot 22. Our stand-in opponents knock each other out far more than the real field did.
- **The top 10:** played 38% of hands and open-raised 26%, opened to 2.5 big blinds, bet the flop after raising 74% of the time, almost never limped (2%). At 12 big blinds or less they jammed 30% of hands, the field 15 to 18%. **Jams were called 10 to 18% of the time.**
- **Folding to a bet after the flop:** the whole field 46%, the top 10 55%, the top 30 49%. The 6th-place write-up gives 52% for flop bets in the scored rounds, and 59 to 69% for the leaders.
- The top 10 used small bets (under 40% of the pot) twice as often as the field: 24% of their bets against 12%.
- **The bottom 30:** limped 15% of hands and played 48%.
- **What went with points:** opening (+0.43), betting the flop after raising (+0.40), aggression after the flop (+0.27). **Against:** limping (-0.46), flops seen (-0.47), going to showdown (-0.41), calling (-0.38).
- **The field folds too much** (one team's count from a scored round). Heads-up flop bets by the raiser took the pot 45% of the time at 40% of the pot, 60% at 55%, 68% at 70%, 73% at 90%. A pure bluff needs 29, 35, 41 and 47%. **Against two or more players the same bet was about break-even. A second bet on the turn after a call was about break-even too.**
- All-in re-raises over one open, at 15 to 50 big blinds, took the pot 74 to 78% of the time and earned 1.5 to 2.8 big blinds each. The fold rate fell 8 to 10 points for every extra player still to act, the callers were strong, and above 50 big blinds the play lost.
- Opening to 4 big blinds earned about twice what opening to 2.5 did, in every seat. Open-jams at 12 to 60 big blinds got folds 80 to 85% of the time.
- **Leaders opened very wide from late seats:** one opened 93% from the small blind and 67% from the button, another 90% and 67%, and bet 75% of the pot on the flop. But the 6th-place team opened the button 38% and scored well, and Sequoia's own chart says winners were in every corner.
- **One team's leak, from scored rounds:** its big blind folded 67% to late opens and re-raised 2%, where top teams re-raised 29 to 46%, mostly all-in.
- **Calls that could not win:** one team made 630 river calls (7% of its heads-up river calls) with no chance of winning given the card the opponent had exposed. Another counted 335. The twist's public information has to be in the river decision.
- **Bust timing:** the median bust was hand 61 for the field, 79 for the top 10, 33 for the bottom 30. A quarter of field busts came in the first blind level.

**Sequoia's two charts (Bay Area, round 6, one dot per bot):**
- By style before the flop, average points per table: loose and aggressive 14.9, tight and passive 13.0, tight and aggressive 12.4, loose and passive 12.1. The field's medians were about 30% of hands played and 81% of those raised. The darkest dots (17+ points) sit mostly at 32 to 40% played and 85 to 93% raised.
- By which card was shown: "misleads both ways" 14.5, "always looks strong" 13.3, "always looks weak" 12.8. Most bots always showed their weaker card.
- His words: "No single dominant strategy."

### What the teams got wrong

- **A safety wrapper hid a crash.** One team's first bot raised an error on every decision after the flop; the wrapper caught it and folded. It folded 70% after the flop for a whole practice run. **Count every fallback and look at the count.**
- **The big blind limped everything,** because `call` is legal there in an unopened pot (two teams).
- **A re-raise loop with no cap** bust one team's first bot on hand 1 in 4.9% of tables.
- **Tests against their own bots misled them.** A check-and-fold bot won every local ladder. The kit's two example bots are a 100% caller and a 100% folder, and wins against those did not carry over.
- **Small samples misled them.** A gain of 4.22 on 32 tables was -0.82 on 128. A gain of 5.08 on development seeds was 0.26 on fresh ones.
- **Several AI sessions on one laptop made fake timeouts,** and changed the bot file under each other. Two different files were both called "v6".
- **Changing three things at once** made a 5-point loss impossible to trace.
- **A solver's jam-or-fold chart fired 0 times in 55,560 real decisions.**
- **A plan made before the event was thrown away** when the kit turned out different (table length, no state in the bot object).

### What this changes for Thursday

1. **Ask for the round weights in the first minute.** Boston's last round counted 13 times. If Pittsburgh's does too, round 6 is about 40% of the total.
2. **The bar is higher than we wrote.** About 20 points per table for fifth in Boston, and fifth and sixth were 0.59 apart.
3. **All per-table state goes in the `memory` bytes.** Nothing in `self`. Our sample bots keep state in the object; that design does not run on the platform as written.
4. **Version test: assign by seat, not by table number.** The bot sees `state.config.seat` (0 to 7, random per table) and the hand history gives our seat for every table. `table_id` is visible but the history does not carry it. Seats give shares in eighths.
5. **Results by table come from the hand history only.** It was available minutes after a round at the Bay Area. Have the reader ready: prompt D.
6. **Count fallbacks, and read the health record after every practice run.**
7. **Test with the reserve at zero** before the first upload.
8. **An upload goes live by itself.** Never upload an experiment in the minutes before a round.
9. **Our simulator is too kind to passive play.** Real check-and-fold scored about 10, not 22. The real field folded too much and called too little. Of the three "bets on the field" in the log's entry 33, tight all-in calls and folding rivers fit the Bay Area field, and "few bluffs" points the wrong way. The field's own leak, folding too much, is one our bot does not use. Entry 34 has the detail.
10. **Do not write the twist's rule last.** In both regionals the twist's decision carried information (the exposed card, the auction) that the ordinary hold'em logic then ignored.

## Bay Area regional, Fri Nov 6: confirmed facts

This section and the next three are the first search, of 2026-11-10, left as written.

**Variant** (Sequoia's own post): hold'em with **three hole cards**. After the flop, each player **discards one and exposes one** to the table.

**Format, from the 6th-place write-up:**
- 8-player sit-and-gos, 2,000 chips, blinds from 10/20 rising **every 20 hands**, a **250-hand cap**, then ICM. The official rules page says 25 hands and 200.
- Payout **50/30/20**. Fair share 12.5 points per table.
- Six scored rounds weighted 1 to 6, 20 minutes apart, **with practice rounds in between**. Each round had 5,000 to 20,000 tables.
- A round's **hand history arrives during the next round**, so what you learn from round k first helps in round k+2.
- Hand histories hold stacks before and after each hand, the full event log, every seat's point equity, and your own cards.

**Technical setup:**
- **Python 3.12 with `eval7`** (a hand evaluator) available. An SDK called `poker_agent_sdk`.
- **1 ms per decision plus a 100 ms reserve per table.** The upload test plays 20 heads-up hands with no reserve and rejects a bot that fails more than 10% of decisions.
- **Per-table memory is a byte string of at most 64 KB.** No sharing across tables.
- The module is imported once and then forked.
- **The SDK's `icm()` had a bug:** a busted stack gets 0 points even when its place is paid. `icm([0, 4000], [50, 30, 20])` returned `[0, 50]`.
- Their bot was a **single 150 KB file with every table embedded in the code**, "written from scratch during the event."
- Freezing the garbage collector at import removed a 2.6 ms pause.

**How that team worked (from the write-up's acknowledgments):**
- One Claude session built each release. A second reviewed and approved every release and analyzed each round's hand histories. A third researched competitors.
- Astra, which they call Codex, did the variant analysis and one review.
- So Claude Code was in use at the first regional alongside the OpenAI tools.
- Their limitations section notes that 200 samples gives an equity error of about 3.5 percentage points, and that with two or three players left their final bot played for chips, not points.

**Scores:**
- 148 teams ranked; about 127 played each round.
- 1st scored 20–21 points per table in every round. 5th finished on 381.25 weighted points, about **18.2 per table on average**. 6th had 376.71.
- Places 3 to 6 were within 7 weighted points. For the 6th-place team the order was set in rounds 1 and 2, before they fixed a leak.

**How that field played:**
- Typical bots put money in on 22–35% of hands and raised 17–27%.
- The leaders folded to 59–69% of flop bets; the field average was about 52%.
- **Every preflop jam category made money.** Big-blind jams against late-position opens were worth +0.8 to +1.2 points each.
- Wider late-position steals lost for them (−1.2 ± 0.95).
- 3-bets grew through the night, from 6.9% to 12.3%. Strong teams folded to 81–87% of them, and a late entrant that 3-bet 60% of the time took 1.4–1.7 points from the teams that kept folding.
- Each of the ten weakest teams was worth 1.2–1.85 points per table to a good bot seated with it.

**Sequoia's three lessons:** bots believe what they see (showing a card that pairs the board made opponents fold 72% of the time); nobody bluffs the river; all-in bots do not win any more.

**The 6th-place team's own mistakes:**
- A version tuned against their earlier versions gained 4.4 points against those and then finished 100th of 125 against the real field.
- They over-called on the flop for two rounds before the hand histories showed it. That alone cost them 5th place.
- They trusted the SDK's `icm()` without testing its edge cases.

## Boston regional, Mon Nov 9: what is known

- A winner's post: "We had 60 minutes and **access to any AI tool** to build a pokerbot **from scratch**… A lot of juggling AI coding agents, **dealing with usage limits**, tweaking strategy parameters, and adapting to opponents between rounds."
- **The photo.** It shows "PRACTICE REPLAY · TABLE 1 · HAND 15" with a build-time countdown at 4:26. Eight seats, two hole cards each, an ordinary board (A♣ 4♠ 3♥ 5♥ on the turn). Each player's panel lists **STACK** and a second figure, **FLOP-CHIPS**: 1,000, 1,000, 991, 1,000, 942, 751 and 0 beside stacks of 176 to 5,096.
  - The first regional's write-up mentions no second chip figure, and its players held three cards before the flop.
  - My reading on Nov 10: a **different variant with a second pool of chips tied to the flop**. Confirmed on Nov 11: a flop auction, paid for with flop chips.

## What this means for Thursday

1. **Expect a variant nobody has seen.** Two regionals, apparently two different twists. Pittsburgh will likely get a third. Preparing a hold'em bot is not enough; preparing a method that survives a twist is.
2. **Plan for "from scratch."** Both first-hand accounts say the bot was built from scratch at the event. Of the three scenarios, the third looks most likely. The first-regional team still brought nothing but skill and built precomputed tables during the hour.
3. **Any AI tool, and usage limits bite.** Have Codex and Claude Code both ready, on separate accounts, with a fallback if one hits its limit.
4. **Do not write a hand evaluator.** `eval7` was installed. Practice with it.
5. **Tables go inside the single bot file** as literals. Practice generating a table offline in a few minutes and pasting it in.
6. **Opponent memory must fit in 64 KB of bytes,** passed in and out each decision. The profiler has to serialize.
7. **The plan for the six rounds matters as much as the bot.** Practice rounds and hand histories exist. The team that reads its own hand histories fastest wins places. Have the analysis script ready in advance, at least as a prompt.
8. **Test every SDK helper** with a known answer before relying on it, `icm()` first.
9. **The bar:** about 18 points per table to reach the top 5, about 20 to win, in a field of roughly 150.
10. **Never tune against your own bots alone.** This is the write-up's hardest lesson, and it applies directly to the bluff-exploiter result in `bot-review-2026-11-10.md`.

## Rules note

Rule 6.4 bars participants from publicly sharing the variant "before the event ends." Sequoia published the first variant itself, and the write-up's authors posted after their event. Reading public posts is fine. Hiếu and Huy should not post or pass on anything from Thursday until their event is over.

## Every link used (added 2026-11-11)

Recovered from the session record. Everything was opened on Nov 10 unless a date is given. X, LinkedIn and Threads pages were opened in Sam's signed-in Chrome; they need a login to view.

### Pages read

| Link | What it is | Used for |
|---|---|---|
| <https://pokerbot.sequoiacap.com/> | Tournament home page: schedule, application, Castle Challenge, FAQ | `sequoia-no-limit/rules-summary.md` (read Nov 9 and Nov 10) |
| <https://pokerbot.sequoiacap.com/rules.html> | Official Rules | The rules digest; re-read on the night of Nov 10 for entry 12 of the strategy log (nothing on threads, cores or how the millisecond is measured) |
| <https://x.com/sequoia/status/2119839104733200785> | Sequoia's recap of the Bay Area regional | The variant (three hole cards, discard one, expose one) and the three lessons |
| <https://x.com/sequoia> | Sequoia's profile | Checked for a Boston recap; none yet |
| <https://x.com/dylann4500/status/2119825592027849158> | Dylan Nguyen's post announcing the write-up | Led to the write-up |
| <https://dylannguyen.xyz/no-limit> | The write-up, a PDF of 8 pages, from team "avalon" (6th of 148, Bay Area) | Format, technical setup, scores, how the field played, their mistakes. The main source for strategy log entries 1 to 12. |
| <https://dylannguyen.xyz/> | The author's home page | Checked for code or more material; none |
| <https://x.com/8igeater/status/2120202479208214751> | Ethan's post with a photo of the big screen during a build phase | The STACK and FLOP-CHIPS reading |
| <https://pbs.twimg.com/media/HWx4wRVWwAAHgRI?format=jpg&name=4096x4096> | The full-size photo from that post | Enlarged to read the screen |

Not captured as links: the LinkedIn posts by Artem Saraiev, Aryan Mukherjee and Forrest Chou. They came up in the LinkedIn searches below and I read them in the results list without opening each post, so no post address was recorded. Search LinkedIn for the name plus "No Limit" to find them again.

### Searches run

X, newest first:
- [sequoia pokerbot, since Nov 5](https://x.com/search?q=sequoia%20pokerbot%20since%3A2026-11-05&src=typed_query&f=live)
- [sequoia pokerbot with boston, cambridge, regional, variant or finals](https://x.com/search?q=sequoia%20pokerbot%20(boston%20OR%20cambridge%20OR%20regional%20OR%20variant%20OR%20finals)%20since%3A2026-11-05&src=typed_query&f=live)
- ["no limit" pokerbot, since Nov 5](https://x.com/search?q=%22no%20limit%22%20pokerbot%20since%3A2026-11-05&src=typed_query&f=live)
- [posts from @sequoia since Nov 4](https://x.com/search?q=from%3Asequoia%20since%3A2026-11-04&src=typed_query&f=live)
- [posts from @8igeater since Nov 1](https://x.com/search?q=from%3A8igeater%20since%3A2026-11-01&src=typed_query&f=live)
- ["flop chips", since Nov 6](https://x.com/search?q=(%22flop%20chips%22%20OR%20%22flop-chips%22%20OR%20flopchips)%20since%3A2026-11-06&src=typed_query&f=live)
- Five longer queries of the same kind, combining: pokerbot or "poker bot" with sequoia, openai or citadel and a city or "finals"; "three hole cards", "discard reveal" and `flop_discard_reveal`; mentions of @sequoia or @citsecurities by others; and "bot building" since Nov 8 without replies.

LinkedIn, newest first:
- ["No Limit" pokerbot](https://www.linkedin.com/search/results/content/?keywords=%22No%20Limit%22%20pokerbot&sortBy=%22date_posted%22)
- ["Bot Building Tournament"](https://www.linkedin.com/search/results/content/?keywords=%22Bot%20Building%20Tournament%22&sortBy=%22date_posted%22)
- [pokerbot Sequoia Boston](https://www.linkedin.com/search/results/content/?keywords=pokerbot%20Sequoia%20Boston&sortBy=%22date_posted%22)
- ["No Limit" Sequoia Citadel OpenAI regional](https://www.linkedin.com/search/results/content/?keywords=%22No%20Limit%22%20Sequoia%20Citadel%20OpenAI%20regional&sortBy=%22date_posted%22)
- One more: pokerbot tournament with MIT, Harvard or Boston and "from scratch".

Elsewhere:
- [Threads: sequoia pokerbot](https://www.threads.com/search?q=sequoia%20pokerbot&serp_type=recent). Nothing useful.
- [Reddit: sequoia pokerbot](https://www.reddit.com/search/?q=sequoia+pokerbot&sort=new&t=month). Blocked for the browser tool, so not searched.
- GitHub repository search (public API) for: `poker_agent_sdk`, `flop_discard_reveal`, "sequoia no limit pokerbot", "sequoia pokerbot", "pokerbot three hole cards discard", "no limit bot building tournament", "avalon no-limit pokerbot", "sequoia no limit agent eval7", and the public repositories of the write-up's author. Nothing from these searches is used in our notes; the five most specific queries returned no repositories at all.
- Four general web searches: regional results and winners; a regional recap; posts on X, LinkedIn or Reddit about teams advancing; a Reddit recap of Boston. They returned announcements only.

### Links that appeared in search results and were not opened

These are leads, not sources. Nothing in our notes rests on them.

| Link | What the result said it is |
|---|---|
| <https://x.com/cadenbuild/status/2116220038147661901> | Caden Li: he and a teammate "found the optimal solution" for the Castle Challenge and ranked first. **Worth reading for our castle game.** |
| <https://x.com/sequoia/status/2115111389501218868> | Sequoia's announcement of the tournament |
| <https://x.com/sequoia/status/2117313159342268468> | Sequoia: no poker experience needed; the starter kit handles the rules and the ICM math |
| <https://x.com/sequoia/status/2115126043556319602>, <https://x.com/sequoia/status/2117774628299121035> | Sequoia: who can apply; Bay Area deadline reminder |
| <https://x.com/shaunmmaguire/status/2115131879452295182> | Shaun Maguire (Sequoia) on the tournament, promising "some plot twists" |
| <https://digg.com/ai/smdduv3c>, <https://www.zeniteq.com/sequoia-and-openai-open-a-100k-pokerbot-tournament-6aycef>, <https://podkey.fm/stories/sequoia-announces-a-60-minute-poker-bot-tournament>, <https://runtimewire.com/article/sequoia-offers-100-000-to-the-winning-student-pokerbot-team>, <https://agihunt.info/en/p/1a17e4a21050fe9ab28d5460046> | News coverage of the announcement |

### Not from the web

- **eval7** was installed with `pip install eval7` and tested directly (strategy log entry 3). No documentation page was read.
- **The timing numbers** in entries 7 and 12 come from scripts in `research/review/`, run on Sam's machine.
- **Hiếu's and Huy's results** come from their own logs in `research/`.

### Second round, 2026-11-11 (evening)

Pages read in Sam's signed-in Chrome:

| Link | Used for |
|---|---|
| <https://x.com/sequoia/status/2120649414691963202> | Sequoia's Boston recap: 270 teams, bids from 28 to 66 chips |
| <https://x.com/sequoia> | Checked for other posts; none beyond the recap and the Finals invitation |
| <https://x.com/abhishekm1636/status/2119847873051234551> and its two charts | "Two new variants incoming"; style and shown-card charts for the Bay Area |
| <https://x.com/artemsaraiev/status/2120625066253946924> and its second photo | The Boston standings, "Round 6, counted 13x", how the team worked |
| <https://x.com/bryanchunng/status/2120652050853937527> | A Boston finalist's one line about local agents |
| <https://x.com/flenrik/status/2119997406318321812> | Hearsay that the Bay Area winner "let claude max figure it out". Not used |
| LinkedIn search results for "Bot Building Tournament" and for pokerbot Sequoia with Boston, Harvard, auction or finals, newest first | Posts by Nicholas Charland Armstrong, Bianca Rosini, Alexandros Phardis, Artem Saraiev. Read in the results list; no post address recorded |
| <https://github.com/search?q=poker_agent_sdk&type=code> | Found the five repositories |
| <https://github.com/AlexPha45/No-Limit-Pokerbots> | README, the evaluation summary, `agent.py` and `core.py` of the last version read directly; versions 01 and 05 and `policy.json` read by an agent |
| <https://github.com/nnicholas-c/poker_sequoia> | The kit (31 files) and the team's notes and benchmark write-ups (27 files), read by two agents from the raw file addresses |
| <https://github.com/juanponcedeleon/PokerBotArena> | The team's scripts, strategy notes and practice-round study, read by an agent |
| <https://github.com/YeziShanYang/ml-poker-bot>, <https://github.com/denfujita/poker> | READMEs, bots and notes, read by an agent |

Searches on X, newest first: posts from @sequoia since Nov 9; pokerbot or "No Limit" with sequoia, boston, harvard, auction, regional or finals since Nov 9; posts from and replies to three Boston participants; pokerbot with flop, bid, auction, variant, cfr, codex or claude since Nov 9. Three general web searches. GitHub code searches for `poker_agent_sdk`, `flop_chips` or `auction_cards`, and `poker_agent_sdk auction`.

Not searched this time either: Reddit, Facebook, Discord.

**Checked against the original files on 2026-11-11 (log entry 35):** the kit's `AGENTS.md` and `icm.py` in full; the state's field list in `game.py`; seats, payouts, the reserve, the hand cap and fillers in the engine; the hand-history field table; the practice-round study's main table; the scored-round response rates; and the two lines on pre-written code and on the upload test. One figure of mine was wrong and is corrected above (folding to bets: 46% for the field, not 52 to 55%). Not re-checked: the platform's API details, the timing constants in `process.py`, and the teams' own local test results. The kit handed out in Pittsburgh is the authority.

Facebook was searched on 2026-11-11: nothing about the tournament. Reddit is refused by both of my tools under a safety restriction, so someone has to look by hand. Discord cannot be searched from outside its servers.
