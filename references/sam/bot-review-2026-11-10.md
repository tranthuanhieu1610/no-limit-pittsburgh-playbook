# Track A: review of the bot work so far (2026-11-10)

Hiếu and Huy are invited to the Pittsburgh regional (Thu Nov 12, 6–9 PM ET). This reviews what exists in `Edge-Playbook-Inc/poker-arena` (branch `main` at `9de6e88`, Huy's branch `pndh` at `ad8e4f5`) and what I measured myself by building the engine and running it.

## Bottom line

The work is strong and well measured. The method is better than most teams will bring: paired seeds, confidence intervals, a stopping rule written before the search, and several opponent fields and payout structures.

Three things I measured change the picture:

1. **Huy's "bluff exploiter" beats Hiếu's main bot.** Seated alone among seven copies of the main bot, it scores 14.9 against a fair share of 12.5. The main bot folds about 71% of the time to a bet after the flop, and betting whenever it is checked to collects that. The log's bluff test did not find this, because it used a different bluffing bot.
2. **"A check/fold bot scores 22–24" is only true against weak bots.** Against four copies of the main bot, a check/fold bot scores 1.7. Survival alone is not a strategy once the field is competent.
3. **Among tight bots, tables run about 187 hands,** close to the 200-hand cap. So against good teams the result is decided late: short stacks, high blinds, and the chip-based split at the cap. That part is the least developed (equal stacks only, assumed blind schedule).

## Update, same day: intel from the earlier regionals

See `intel-earlier-regionals.md`. It changes the order of the gaps below:
- The first regional's variant was **not plain hold'em** (three hole cards, discard one and expose one after the flop). A photo that is probably from Boston shows a different twist again. The hold'em-only engine and tables will not carry over as they are. The method will: one ranking by percentile, push/fold when short, value-only play after the flop, tight all-in calls, and the round-by-round loop.
- Both first-hand accounts say bots were built **from scratch** at the event, with any AI tool. Scenario 3 is the one to rehearse most.
- The top-5 bar at the first regional was about 18 points per table in a field of about 150.

## What exists

| Piece | Where | State |
|---|---|---|
| C++ engine, 8-player no-limit hold'em, exact ICM | `engine/` | Built and tested here. NLHE only. |
| Research pipeline: preflop equity tables, ICM push/fold solve, Pluribus statistics, playbook build, 10,000-table evaluation | `research/pipeline.py` | Reproduced here in about 2 minutes. |
| The bot: pure Python, lookups only, 420 lines plus a 450 KB playbook file | `research/bot/playbook_bot.py` | Runs clean. |
| Opponent profiler: per-seat stats, "station" and "folder" tags | `research/bot/opponent_profile.py` | Works; worth about +0.1 against the zoo. |
| Opponent zoo: 10 hand-written archetypes of 60-minute bots | `engine/include/pokerengine/zoo.hpp` | Good variety, but all imagined, none AI-written. |
| Robustness search across 8 fields and 6 structures, 19 rounds | `research/LOG.md` | Thorough and honest about limits. |
| Per-payout presets (3+ paid, 2 paid, winner-take-all) | `research/build_playbook.py` | Switch in about a minute. |
| One-page cheat sheet and a build order with minutes per level | `research/out/playbook.md` | Designed for rebuilding by hand. |
| Huy's four counter-bots built on the main bot | `bots/my_agents.py` on `pndh` | Not merged. His branch is based on the old WebSocket arena. |

The main conclusions in the log, which I agree with as far as the zoo goes:
- Call an all-in only with the top 2.5% of hands (8% when the call is cheap, 15% heads-up).
- Jam wider than the chart.
- After the flop, bet and call only with top pair or better.
- Do not call maniacs wider, and do not isolate weak players with big raises: both win chips and lose points.
- Levels beyond L3 (c-bets, semi-bluffs, the in-bot bandit) lost points against the zoo.

## What I verified

Built the engine and ran the full pipeline in WSL (g++ 11, Python 3.10, 20 threads).

| Claim in the repo | My run |
|---|---|
| 29.3 points per table in the main field | 29.0 ± 0.4 |
| 0 exceptions | 0 in 1.37 million decisions |
| Latency p50 25 µs, p99 76 µs | p50 28 µs, p99 86 µs |
| Copies of the bot score a fair share against each other | 12.50 |

Not in the repo's numbers: about **0.1% of decisions took longer than 1 ms** on my machine with every core busy, with spikes of 12 ms and a few of 100 ms. Freezing the garbage collector moved that from 0.13% to 0.10%, so most of it is operating-system scheduling, not the bot. Hiếu's own 1 ms runs show 0.01–0.08%. At the event a slow decision becomes a check or fold. How the organizers measure the millisecond is unknown.

One note for anyone rerunning: `pluribus_stats.py` needs Python 3.11+ (`tomllib`).

## New measurements

All at 3,000–4,000 tables per cell, 50/30/20 payout, 2,000 chips, the repo's assumed blinds. Points per table; fair share 12.5.

### Huy's counter-bots against the main bot

| Field | Result |
|---|---|
| 1 bluff exploiter + 7 main | **bluff exploiter 14.88 ± 0.56**, main 12.16 |
| 4 main + one of each counter | bluff exploiter 15.22, main 12.82, the other three 11.1–11.2 |
| 1 three-bet hunter + 7 main | 11.16 (loses) |
| 1 trap nit + 7 main | 10.91 (loses) |
| 1 ICM chameleon + 7 main | 10.91 (loses) |
| 3 bluff exploiters + 4 main + hero | hero as bluff exploiter 13.14; hero as main 11.87 (**+1.27 ± 0.35**) |
| 7 bluff exploiters + hero | hero as main loses 0.96; calling every bet with a weak pair breaks even |

Against the zoo, the bluff exploiter does slightly worse than the main bot: −0.6, −0.9 and −1.0 in the main, held-out and strong fields. Each is within noise at this sample (± 0.9), but all three point the same way, and it matches the log's finding that c-bets lose against the zoo.

**Reading:** probing is worth +1.3 to +2.4 against tight bots and costs up to about 1 against loose, weak ones. It is a choice that depends on the field, which makes it a natural thing to switch between tournaments, or to gate on the opponent (probe tight players, never loose ones).

### Dead money: crashed or check/fold bots

In early tournaments many bots will crash or time out, which turns them into check/fold bots.

| Field | Main bot | Stealing with any hand when everyone behind is a folder |
|---|---|---|
| hero + 2 dead + 5 zoo | 29.05 | +0.91 ± 0.64 |
| hero + 4 dead + 3 zoo | 33.92 | +0.97 ± 0.65 |
| hero + 6 dead + 1 zoo | 41.52 | +1.28 ± 0.53 |
| hero + 3 dead + 4 main | 19.20 | +1.04 ± 0.68 |

The current setting widens steals by 15 percentage points against folders. Widening all the way is worth about +1 point wherever dead bots sit. With the exploit layer off, the bot loses about 0.5 in these fields, so the profiler earns more here than the log's +0.1 suggests.

In "4 main + 4 dead" the main bots score 23.3 and the dead bots 1.7.

### Table length

| Field | Hands per table |
|---|---|
| Zoo fields | 125–138 |
| 8 copies of the main bot | 187 |
| Main bots with dead bots | 160–187 |

`OPPONENTS.md` says tables last about 53 hands. I could not reproduce that; it may predate the current bot.

## Readiness for the three scenarios

| Scenario | Ready | Missing |
|---|---|---|
| **1. We can bring our own code** | Bot, playbook, pipeline that re-solves for the announced payout in about a minute, upload wrapper. | An adapter to the official `Agent` interface, rehearsed against an unfamiliar message format. A compiler on the event laptop for the push/fold solve. Anything that is not hold'em. |
| **2. Internet, but not our code** | The cheat sheet and build order exist. | A decision on what counts as allowed. Rule 3.4 permits "publicly available documentation"; the rules do not mention prepared code, and the home page says "from scratch." Ask a Gamemaster before using anything pulled from the web. Do not plan around a loophole. |
| **3. Restricted internet, from scratch** | A build ladder with measured value per step: L0 safe wrapper (5 min), L1 opens and value-only play (10), L2 push/fold (10), L3 play against raises (10). L3 holds nearly all the points. | The hand ranking has 169 entries and the jam charts have about 250 numbers; nobody can type those from memory. This needs a compact form: a ranking formula and a jam formula, with the cost measured. No timed rehearsal is logged. |

For all three: rule 3.4 names **Astra and Codex** as the tools for the build. Rehearse with Codex, since that is what will be on the table.

## Gaps, most important first

1. **The opponent model.** The zoo is ten archetypes we imagined. The real field is bots written by Codex for students near CMU, in 60 minutes. Nobody has built those and played them. Have Codex write 15–20 bots from the kind of prompt a team would actually type, and make them the main test field. This is the largest uncertainty in every number above.
2. **The variant.** The rules say it is revealed at the build, and the Finals use a different one. The engine, the 169 hand classes and the hand buckets are hold'em only. Decide now what survives a change (antes, 6 players, short deck, four hole cards) and what gets rebuilt.
3. **No timed rehearsal on record.** The practice plan calls for at least two. With two days left this matters more than further tuning.
4. **The best bot is split across two branches.** The probing layer is on `pndh`, which is based on the old arena. Bring it into `main` as a switchable option and test it there.
5. **The late game.** Push/fold assumes equal stacks, and the blind schedule past level 1 is a guess. Against tight fields nearly every table reaches that stage.
6. **A plan for T1–T6.** Later tournaments carry more weight: T4–T6 are 15 of 21 points. Prepare the variants ahead (main, probing, wide stealing) and a rule for choosing between them from what the leaderboard shows after T1 and T2.
7. **The 1 ms limit.** Unknown measurement, unknown hardware. Keep the fallback: any error or doubt returns check or fold.

## Rules that bind us this week

- **Teams are 1 or 2 people.** Hiếu and Huy are the team. Sam, Linh and Claude can help prepare; nobody else can help during the event.
- **6.4:** no public sharing of the variant or other unreleased event details before the event ends. The X campaign holds until then.
- **6.1:** copying another team's code and collusion are disqualifying.
- **3.6 and 7.1:** no AI or network at decision time.
