# Rehearsal progress: Declare Hold'em (clock x0.5)

T0 02:48:50 · build ends 03:18:50 · T1 03:18:50, then a round every 10 minutes · T6 about 04:09

## Phase 1: read the variant (done, 02:49)
- [x] RULES, SDK, engine read
- [x] Kit check: `low_score` ignores flushes, while the engine counts them for LOW. We use our own low.
- [x] Key insight: a lone LOW (or lone HIGH) declarer always gets half the pot.

## Phase 2: a safe bot, early (done)
- [x] v0 check/fold + declare LOW, ACTIVE at 0:18 (id 1)
- [x] Upload test passed, 0 failed

## Phase 3: a sensible bot (in progress)
- [x] v1: two-way preflop (high + low), river and declare by sampling (id 2, 2:20)
- [x] v2: per-seat declare reads in memory bytes (id 3, 4:30)
- [x] Strict run (exceptions not swallowed): 0 errors · 0 missed
- [x] Practice 1: **23.94 ± 1.19**, missed 0 · field: 6/15 teams always HIGH, the rest LOW with no pair
- [x] v3: declare priors from the counts (0.55 / 0.21), test arms by seat: 6 = wide preflop, 7 = naive declare (id 4, 8:46)
- [x] v4: heads-up mode (id 5, 10:03). Against v3 heads-up: 41.2 vs 38.8 over 800 tables (weak evidence: our own bot)
- [x] Practice 2 (v3): **20.8 ± 1.2**, missed 0. Arms: v0 20.3 ± 1.2 · wide 23.7 ± 2.3 · naive **9.8 ± 2.0**
  - Variant gauge (`8-variants.md` step 5): computed declare beats naive by about 10 points per table (about 4 SE). Naive arm dropped.
  - Concern: v0 is 3.2 below practice 1 (about 2 SE), possibly from the new priors, so seat 7 now tests the old priors.
- [x] v5: all-in calls (premium always; strong low = "freeroll"; AA no longer folds to big jams) (id 6)
- [x] v6: arms 6 = wide, 7 = old priors (id 7, 12:39)
- [x] Decision check before the change (practice 2): premium +3.9 BB per call, strong low +1.5, small pairs −3.8 (29 calls), other −0.2
- [x] Practice 3 (v6): **24.05 ± 1.22**, missed 0. Arms: v0 23.4 ± 1.1 · wide 24.3 ± 3.0 · oldprior 20.4 ± 3.1 (dropped, −1 SE)
  - All-in calls at the decision level: strong low **333 calls, +10.7 BB each** (before: 84 calls, +1.5); premium 147 calls, +4.6; unpaired non-premium 50 calls, −2.6
- [x] Payouts: every practice table was 50/30/20, so a different split is untested. ICM stays out (3rd on the drop list).
- [x] v7: seat 7 = tightcall (fold AQ/KQs to commitments) (id 8, 17:58). Last good id: 7
- [x] Loss analysis (practice 3): **river call with two pair declaring HIGH: −3,309 BB, 71 busts**. Cause: opponent hands were sampled at random, ignoring the bet (the playbook's over-call warning). Also: preflop calls that end without a showdown, −4,431 BB.
- [x] v8: river bettors are sampled only from strong highs or good lows (id 9, 20:11)
- [x] Practice 4 (v7): **24.39 ± 1.23**, missed 0. Points per arm at 40–60 tables are noise (tightcall −6.7 from about 40 changed decisions), so arms are now read by decisions.
  - River calls (no bettor range yet): −2.3 BB per call; pair or two pair declaring HIGH −18 BB per call
- [x] v9: seat 7 = control without the bettor range; v0 and wide have it (id 10, 22:37)
- [x] Practice 5 (v9): **27.27 ± 1.22**, missed 0. River calls: v0 **+2.38 BB per call** (practice 4: −2.50); pair or two pair declaring HIGH 88 calls at −6.4 (practice 4: 235 at −19). The control seat improved too (+2.51), so part of the gain is field variance, but bad HIGH calls fell from 30% to 12% of river calls.
- [x] Huy's pack: it holds no opponent bots (spec only). Its claim "the bot cannot see declare/show events" is **wrong** for this kit: the probe saw 754 such events in 480 decisions through `state.events`.
- [x] Timing (Huy's `qc.py`, separate process): v9 p50 306 / **p99 1,210** / max 2,017 µs; caller p50 260 / p99 440. Our own work at p99 ≈ 770 µs: over a 300 µs budget (safe here only thanks to the grace and reserve).
- [x] **T1 bot: v9 (id 10).** Last good id: 10 (fallback 8)
- [x] Huy's 28 opponents (second zip): v10 scored 36.8 / 37.8 / 37.6 against Field-real, Shark tank and Hybrid stress, with 0 missed. Their best bots score about 11–13, weaker than the server's field (top about 20). All share an illegal `call()` when `to_call == 0` in the limp branch (a4_low_thief 17 times in 200 tables).
- [x] Huy's improved pack (third zip): limp bug fixed (0 illegal), a `lone_low` declare (LOW unless straight or better), wider opens. v10: **42.2 / 38.9 / 39.5** (before 36.8 / 37.8 / 37.6), so the bots got weaker against us. Their best are now c2_draw_chaser at 13.2 and h10 at 12.3.
- [x] Strict run caught a real bug before the T3 upload: an edit left `RIVER_HIGH_DISCOUNT` undefined, giving 2,343 exceptions that the wrapper would have swallowed (the `_late` story again). Fixed, 0 errors, p99 823 µs.
- [x] Ready for T5/T6 (the meta game): a heavy-3-bettor read in memory (seat 3-bet rate pulled toward 7%, threshold 25%). With it, the bot widens calls and jams premiums. Function check against our own 60% 3-bettor: 34.6 vs 32.5, 0 errors (weak evidence: our own bot).
- [x] Lesson: local runs during a scored round cost 16 late replies in T1. On the night, no heavy runs while a round is running.
- [ ] Check `state.config.payouts` (some rounds use another split) and the all-in calls
- [ ] Final T1 bot before 03:18:50, last good id noted

## Phase 4: rounds (history of round k arrives during k+1, shapes the bot of k+2)
| Round | Weight | Bot (id) | Points | Rank | Missed | Changes without history | Changes from history |
|---|---|---|---|---|---|---|---|
| T1 | 1 | v9 (10) | **26.71 ± 0.54** | **1/16** | 16 late (CPU: Huy's bots tested locally during the round) | bettor range, all-in calls, HU mode, arms 6 = wide, 7 = control | practice 1–5 |
| T2 | 2 | v10 (11) | **26.88 ± 0.55** | **1/16** | 0 (machine kept quiet) | samples 36→14 (timing: p99 1,210→868 µs incl. control seat); seat 7 = 36 samples (control) | — |
| T3 | 3 | v11 (12) | **24.87 ± 0.57** | **1/16** | 0 | wide arm dropped | from T1: bettor range confirmed (v0 +2.27 vs control −0.29 BB per river call); river HIGH share discounted ×0.75 (pair HIGH calls −2,819 BB), seat 6 = control |
| T4 | 5 | v12 (13) | **23.53 ± 0.56** | **1/16** | 0 | back to the proven v10 setup (T3 fell 2 points with the unproven discount); seat 6 = discount arm | from T2: 14 samples are fine (river +1.62 vs +1.25 BB per call with 36); wide dropped; field 3-bet flat at 6.5–6.8% |
| T5 | 8 | v13 (14) | **23.31 ± 0.56** | **1/16** | 0 | no arms; heavy-3-bettor read on (rarely fires: field max 21% raw) | from T3: scores fall each round with the field (T4 used the proven setup and still fell); discount +2.12 vs +1.28 BB per river call (one round, not yet firm); field 3-bet 6.5→7.1% |
| T6 | 13 | v13 (14), unchanged | **22.66 ± 0.56** | **1/16** | 0 | meta game: first by a wide margin (459.2), so the proven version with no arms; 3-bet read on in case of a late exploiter | from T4: discount +1.71 vs +1.68 BB per river call, so not adopted; field 3-bet 6.5→6.8→7.1→7.9% (about 9% expected in T6); no last-minute change |

**Final: 753.75 weighted points, rank 1/16.** Missed: 16 in T1 (local runs), 0 in every other round.

## Phase 5: analysis
- [x] Read DEBRIEF.md (after T6)
- [x] Compare what we caught with what was hidden (see the chat summary)
- [x] What the skill helped with and what it lacked → lessons added to SKILL.md
