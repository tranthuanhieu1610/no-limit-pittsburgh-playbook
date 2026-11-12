# Phil Galfond's YouTube channel: what it teaches a poker bot (2026-11-11)

Research for Track A (Hiếu and Huy's bot for Sequoia's No Limit tournament). Source: the channel [youtube.com/@PhilGalfond](https://www.youtube.com/@PhilGalfond), Phil Galfond being a high-stakes professional and the founder of Run It Once. This document is for reading before the build hour and between rounds.

## 1. Method, scope and limits

- **What was read.** The channel lists 179 videos. I chose **58** with the most theory in them and read their **automatic captions in full** (about 180,000 words). The captions were downloaded with `yt-dlp`, cleaned to plain text, and read by six reading agents in themed batches. I then read all six sets of notes and wrote this document. The index in section 9 lists every video used, with a link.
- **What was left out.** The other 121 videos are mostly vlogs, tournament diaries, long hand compilations, podcast interviews about careers, and clips of televised games with no teaching in them. Appendix A lists the categories.
- **Quality of the source text.** Auto-captions garble names and card ranks, so any hand-specific detail below is approximate. The principles are robust to that; individual hands are not.
- **Wording.** Everything here is paraphrase and summary. No transcript is reproduced. Numbers are Galfond's own illustrative figures unless a line says "my arithmetic" or "my mapping".
- **Who he is talking to.** Human players in **cash games, 100 to 600 big blinds deep**, plus a few tournament videos. Our game is 8-handed, 2,000 chips, 200 hands, ICM-scored, one millisecond per decision, anonymous opponents and no memory across tables. Section 6 sorts what transfers from what does not. Most of the postflop numbers do not transfer; the **ideas** do.
- **What he does not cover.** ICM and bubble payouts appear in two videos only. Hold'em variants with a twist are never discussed. Opponents that are programs appear in one video, as a historical anecdote.

## 2. The ten findings that matter most for our bot

Ranked by how much each changes what we build. Details and sources are in section 4.

1. **Profit comes from deviating toward the opponent's leak, not from being balanced.** His clearest demonstration: against a bettor who bluffs 20% of the time where theory says 33%, a caller who defends at the exact equilibrium rate loses 200 per 100 river bets, and a player who folds every time loses nothing. Equilibrium play is a floor. (HfuXD0YADIM, vqDXxNSD4BY)
2. **Two formulas carry most of the river.** Alpha = bet / (pot + bet). A bluff needs the opponent to fold more than **B / (P + B)** of the time. A bluff-catcher (a hand that only beats bluffs) needs the opponent's bluff share of their betting range to exceed **B / (P + 2B)**. A pot-size bet gives 50% and 33%; a half-pot bet gives 33% and 25%. (4D4t4qFpgBA, rEL6WxH1wJM, 0FxcfA6Xa1I)
3. **A multi-street bluff needs a higher fold rate than the last street alone suggests.** Pot-size turn bet that gets called, then pot-size river bet: you risk 400 to win 200, so you need about **67%** folds, not 50%. (hXyMpt_S9PI, hhNGybG7W6w)
4. **A bluff-catcher's rank does not matter; the opponent's bluff share does.** Fold king-queen against an under-bluffer, call bottom pair against an over-bluffer. The decision is one comparison of two numbers. (E5WmfI3q9zY, TMDZo_js9IU, rEL6WxH1wJM)
5. **Blockers are a net effect and a small one.** A card is good for calling if it removes the opponent's value hands and leaves their bluffs alive; a card that removes their bluffs makes calling worse, even if it looks like the "nut" card. He puts a typical blocker's effect at **1 to 2 percentage points**, against about **15 points** for errors in estimating how often the opponent bluffs or folds. (SRcZqEqh1o8, GE8BGWjUDYs)
6. **Ranges are conserved.** Hands an opponent leaves out of one action end up in the opposite action. A player who under-bluffs a bet has weak hands sitting in his checking range, so he over-folds to your later bets. Every anomaly has a mirror image one street later. (hXyMpt_S9PI, JzO54uXsvLc)
7. **Bluff only against folders, only in small pots with few opponents.** With five or more players in the pot, no bluffs. Heads-up, bluff often. A seat that calls about 75% of big river bets gets no bluffs at all, whatever theory says. (z9Kfy3lhkAg, GE8BGWjUDYs, 0FxcfA6Xa1I)
8. **Do not trust small samples or showdown-only reads.** 25 observed chances to fold can show 72% folds when the true rate is 50%. Revealed hands are the best single evidence, and also a biased sample. Shrink toward a prior and cap how far a read can move the baseline. (JzO54uXsvLc, dJmKlGJr_LQ, QmxPBfKWrvU, PtidlwbI69U)
9. **"Maniac" and "station" are not single types.** An over-aggressive seat may be over-bluffing (call it down), over-investing with good hands (fold your bluff-catchers), or bluff-loving (never slow-play, induce bluffs). The counters are opposite. The showdown content decides which. (J0oAMV-zsqg, hXyMpt_S9PI)
10. **Bots break on action abstraction.** The only bot exploit he describes: a program from about 2009 read a bet of roughly a tenth of the pot as roughly 40% and folded far too often. Our own bet-size mapping needs a test for that, and so does every opponent's. (2t38gImghoo)

## 3. What this adds to the strategy log (entries 1 to 12)

The log already covers ICM thresholds (1), chip protection (2), eval7 (3), per-seat tracking (4), planted-leak tests (5), showdowns (6, 8), time cost (7, 12), sizing (9), Bayesian ranges and blockers (10) and what other teams do (11). Galfond **confirms** several of those, **sharpens** some, and **adds** a few things the log did not have.

| Topic | Verdict | What changes |
|---|---|---|
| Per-seat fold-to-bet by bet size (entry 4) | Confirmed, and made more specific | Also split by **street**, by **heads-up vs multiway**, and by **river call rate against big bets** (the "75% caller" rule) |
| Size by situation, never by hand (entry 9) | Confirmed | He gives a reason: hand-fitted sizes let good opponents read the hand and raise correctly. Against weak opponents it costs nothing, so it is cheap insurance, not a priority |
| Blockers (entry 10) | **Sharpened** | Net value minus net bluff removal, tiebreaker only, about 1 to 2 points. The log's "about a third as important as betting" is consistent with his numbers |
| Opponent range from actions (entry 10) | Confirmed | He describes it as elimination: remove the hands that would have acted differently at each earlier step. The same weighted list does this |
| Revealed hands (entries 6, 8) | Confirmed, with a warning | Showdowns are the best evidence and a **selection-biased sample** (winners and callers show; folded bluffs do not) |
| Isolation raises (entry 4: neutral to negative in our tests) | **Tension** | He is pro-isolation in cash games. His own caveat: variance rises, and ICM penalises variance. Our measurement stands |
| Bounded randomization (entry 10) | **Weakened** | He does not randomize himself and says a static strategy loses to a dynamic exploiter. Against anonymous, memory-less opponents over 200 hands, randomization buys little. Keep it for breaking ties only |
| "Top pair or better after the flop" (the existing bot) | **Tension** | He would call second pair when the opponent's bluff share clears the price, and bet thin value against under-bluffers. The rule is safe but leaves money on the table |
| Alpha, MDF, and the caller's break-even | **New** | Two lines of code, listed in section 5 |
| Multi-street bluff break-even (67% vs 50%) | **New** | Prevents a specific, common leak |
| Range conservation ("domino") | **New** | One extra statistic per seat: how it plays the street **after** it skipped a bet |
| Natural bluffs vs value counting on the river | **New** | Uses the weighted range we already planned |
| Heads-up vs multiway gating of bluffs | **New** | A counter pair per seat and a hard rule |
| Off-grid bet-size mapping | **New** | Both a test of our bot and a statistic about opponents |
| A "confidence ramp" for deviating from baseline | **New** | How far to move depends on how sure we are (section 5.3) |

One observation from entry 11 gets stronger. The sixth-place team's write-up never used words like balance, mixed strategy, polarization or semi-bluff. Galfond's material is exactly that vocabulary. But his own conclusion is that **against weak or non-adapting fields the money is in exploitation**, which is what a bot in a bot tournament faces. So the theory is a source of formulas and a baseline, not a source of edge.

## 4. The principles, by theme

### 4.1 Equilibrium is a floor; exploitation is the edge

- **Game-theory-optimal (GTO)** play is a strategy that cannot be beaten even if the opponent knows it. It guarantees a tie against a perfect counter and beats most deviations, but it earns nothing extra from mistakes. His rock-paper-scissors analogy: one third each cannot lose, and cannot win against someone who always plays rock. (vqDXxNSD4BY, 2t38gImghoo)
- **Worked arithmetic (HfuXD0YADIM).** River, pot-size bet. The bettor bluffs 20% of his bets where equilibrium has 33%. Over 100 bets the exact-equilibrium caller folds 50 and calls 50. Of those 50 calls, about 10 are bluffs (she wins 20 each, +200) and 40 are value (she loses 10 each, -400). Net **-200**. A caller who folds always nets 0. A caller who calls always nets -400. His summary: the player closest to the solver is the hardest to exploit, not the biggest winner.
- **The catch.** The always-folder collapses against an aggressive bluffer, and every exploit costs money if the opponent adapts. He says exploit fully against a non-adapting opponent and expect to be exploited back only if noticed. (HfuXD0YADIM, GE8BGWjUDYs)
- **A static near-solver strategy loses to a dynamic exploiter** who studies showdowns and deviates, as long as the exploiter is not countered. He explains this as the reason to study solvers for their reasons rather than memorize their output. (vqDXxNSD4BY, WUzDiOTB78I)
- **Solver output is conditional on how the opponent reached the spot.** Real opponents arrive with different ranges, often off the solver's tree. In those spots "the solver says fold" does not carry over; count the combos for the line actually taken. (J2G92TAnUTM, WUzDiOTB78I)
- **When two actions are near equal in solver value, the choice is free.** Use the read to pick. Deviating there costs almost nothing. (FNIMJbAWvSs, NZTImIDsMcs)
- **Bot implication.** The tournament field is bots and AI-assisted entries with fixed strategies. Spend the build effort on **estimating each seat's deviation and shifting away from equilibrium**, and keep the equilibrium-like tables as the default prior. (My mapping.)

### 4.2 The arithmetic of price (for code)

All of these are one-line table lookups.

| Quantity | Formula | Pot-size bet | Half-pot bet | Third-pot bet |
|---|---|---|---|---|
| Opponent must fold for our bluff to profit | B / (P + B) | 50% | 33% | 25% |
| **Alpha** (share of range the defender must continue with) | 1 - B/(P+B) | 50% | 67% | 75% |
| Bluff share of a balanced betting range | B / (P + 2B) | 33% | 25% | 20% |
| Win rate a bluff-catcher needs (same number) | B / (P + 2B) | 33% | 25% | 20% |
| Value hands per bluff in a balanced range | (P + B) / B | 2 | 3 | 4 |

(The last four rows are my arithmetic from his definitions; he gives the pot-size case and the one-third case.)

- **Multi-street break-even.** Let I be the total chips we put in across the streets and G the chips in the pot that are not ours. The final-street fold rate needed is I / (I + G). His example: pot 100, bet 100 on the turn and called, bet 300 on the river into 300. I = 400, G = 200, so 67%. A 58% river fold rate "looks fine" and loses. (hhNGybG7W6w, hXyMpt_S9PI)
- **How much of a range survives several bets.** Three pot-size bets leave about 12.5% of the original range (half survives each street, 0.5 cubed). Two half-pot bets leave about 44% (two thirds survive each). So a hand that is a clear value bet at a low stack-to-pot ratio (SPR, stack left divided by pot) may be too weak when three big bets are needed. (OSJz25To8yE)
- **Call price in the multiway, drawing case.** Facing a bet that offers just under 3 to 1 needs 25% equity; a hand with 19% folds even if it "looks like a great draw". (3lv-UvHF_cA, PtidlwbI69U)
- **Minimum defense frequency (MDF), the fallback.** With no read on a spot, continue with about alpha of your range (the top slice). His non-random way to do it: call with roughly the top half of your range against a pot-size bet. It is a worst-case floor, not what he plays, and it ignores blockers and how hands realize their equity. (4D4t4qFpgBA)
- **MDF exceptions.** Fold far more than MDF when the opponent has a range advantage; call more on draw-heavy boards; and when the opponent's range is already **polarized** (only very strong hands or air, for example after raising the turn with flush-or-nothing hands), a check on the river deserves a massive over-fold, because he has no bluff-catchers in his checking range. His example: about 90% folds facing an 84% pot bet. (vqDXxNSD4BY, MNKa3AsRqxE)
- **Break-even bluff share depends on a size mix too.** At a size of 1.5 times the pot, balanced bluffs are about 37.5% of the betting range (1.5 / (1 + 3)); his rule is to size bluffs like the most common value bet in that spot. (TMDZo_js9IU, GE8BGWjUDYs; the 37.5% is my arithmetic.)

### 4.3 Reading the opponent: counting value and bluffs

- **Bluff-catching is a count.** At the point of the bet, list the hands the opponent could have that take this line. Split them into **value** (beat us) and **bluffs** (lose to us). Compare the bluff share with B / (P + 2B). A hand that beats only bluffs has no other property. (E5WmfI3q9zY, rEL6WxH1wJM, J2G92TAnUTM)
- **His worked count (J2G92TAnUTM).** Opponent's plausible value hands: about 17 to 18 combinations (a combination is one specific pair of cards; ace-king has 16). A pot-size bet needs one bluff per two value hands, so about 9 bluffs. He could find at most 6 reasonable bluffs, fewer once people skip bluffs at several steps. Fold.
- **Natural bluffs.** A natural bluff is a hand that missed its draw and has no showdown value. To judge whether an opponent over- or under-bluffs, count his natural bluffs against his natural value hands on this exact board. Few missed draws and many value hands: under-bluffing, fold. Many missed draws and few value hands: he bluffs far too much (his example: about 70%), call with everything that beats a bluff. (zhSWoO6iyeo)
- **Earlier actions eliminate hands.** A set would probably have raised the flop. A hand that would have three-bet preflop did not. A flat call removes premium hands. By the river the range is the product of all those filters. (KIpXh2hEYh8, Om68xfRoRP8, SRcZqEqh1o8, ptg7iTT_uIU)
- **A line can be inconsistent.** If none of the strong hands would play a hand this way, then it is a bluff or a mistake; before running our own multi-street bluff, count how many value hands would have taken the same line. (Om68xfRoRP8, ptg7iTT_uIU)
- **Gut feel moves frequencies, not conclusions.** Take the read, then run it through the count. If bluffs are scarce, only a very strong read justifies calling. His rule for close decisions: about **10% confidence** in a read is enough to break a near-tie; big departures from the baseline need much more. (D73czvNnNWw, QmxPBfKWrvU)
- **Bet size is information.** A smaller bet with a medium hand and a larger bet with a monster lets you treat a small bet as capped and raise. Leaving chips behind invites a raise; an overbet leaves nothing to raise with. (0C-zjQxnccQ, D73czvNnNWw, Om68xfRoRP8)
- **Solver mixtures across opponent types.** When unsure whether the opponent plays like the solver or like a human population, average the two decisions. In his example the call is slightly profitable against solver-like play and a clear fold against human-like play, so fold. (M2H6Zdqup-E)
- **Bot implication.** The weighted range list in entry 10 does this update; what is new is to **split the river range into value and natural bluffs** and compare to the price. Keep roughly ten hand classes rather than exact combinations; he says rough ranges are enough. (GE8BGWjUDYs; my mapping.)

### 4.4 Range conservation (the "domino")

- If an opponent fails to put a hand type in one range, it lands in the complementary range. An under-bluffer's checks are weaker than balanced, so he **over-folds later**. A player who does not value-bet thin hands leaves strong hands in his checking range, so his check range is **too strong** and you should stop bluffing into it and respect his bets more. (hXyMpt_S9PI, JzO54uXsvLc)
- His arithmetic: a balanced check range of 60% of hands becomes 75% when the player skips bluffing. Facing a pot-size bet he should call about half of a balanced range, 30 of 60, but now 45 hands are weak and fold.
- He suggests finding the **root cause** of any odd statistic (a high fold-to-bet figure can mean "he folds good hands" or "he arrives with weak hands"). The counter often attacks a **later street** rather than the leak itself. (JzO54uXsvLc, ainFd47rafo)
- **Bot implication (my mapping).** Add one statistic per seat: its fold rate to our bet **after it declined to bet** the previous street, next to its plain fold-to-bet. If the two differ, the seat skips bluffs and our later bets work better. Cheap: one extra counter pair.

### 4.5 Blockers

- **What a blocker is.** A card in our hand that removes combinations from the opponent's range. A pair has 6 combinations, so holding one of its cards cuts a three-of-a-kind holding from 3 combinations to 1: pairs and sets are changed by a lot, suited combinations only by a little. (ptg7iTT_uIU)
- **For a bluff-catch, a card is good if it removes his value hands and leaves his bluffs alive.** The king or ace of the flush suit looks like the best card to hold but blocks the bluffs the opponent would make, so it is a worse calling hand than a low card of the suit. (SRcZqEqh1o8, rEL6WxH1wJM)
- **For a bluff, the card should remove the hands that would call**, so that his folds stay alive. In a pre-flop four-bet, ace-queen offsuit is a good bluff because it removes aces, queens and ace-king from the hands that continue. (qyR8BJDFBTo)
- **Blocker logic fails when many other value hands exist.** Holding one card of the hand you fear does not make a bluff likely. He called a large bet because his hand blocked one feared holding, and the opponent had the nuts. (9CSQC1CSgqY)
- **Blockers are secondary to the frequency read.** One blocker moves the right decision by 1 to 2 points; an error in the estimate of how often the opponent bluffs or folds is about 15. A confident read beats a perfect blocker. (GE8BGWjUDYs, Vc9CWD7AVBs)
- **A strong hand can check to induce.** On the river, when our hand blocks the opponent's calling range, worse hands rarely call a bet, but bluffs would come if we check. (KIpXh2hEYh8)
- **Bot implication.** Blocker value = (value combinations removed) minus (bluff combinations removed), after removing our cards and the board. Use it as a tiebreaker among bluff candidates and calls, never as the lead input. In a wide checked-down spot, in position, bluff from the **bottom** of the range rather than by blocker. (MNKa3AsRqxE; my mapping.) Because eval7 removes known cards from ranges automatically (entry 10), the cost is already paid.

### 4.6 Bet sizing

- **Size bluffs like your most common value bet in that spot**, so the size tells nothing. Do not custom-fit each hand: if the range's only river size is 1.5 times the pot, a thin hand that wants a small bet should check. Against weak opponents it matters less. (BEG and RIV tips in GE8BGWjUDYs; TMDZo_js9IU, 9CSQC1CSgqY)
- **Keep the menu small.** When three sizes (33%, 50%, 75%) are close in value, use half pot with the whole range. Balancing three sizes is not worth it. A mid-sized bet that is neither small nor large leaves awkward later decisions. (NZTImIDsMcs, E5WmfI3q9zY, 9CSQC1CSgqY)
- **Small bets are far more important than a decade ago**, especially out of position: they let many hands bet and force wide defense. Some boards want big bets only; the player with the range advantage bets often. (F7B9juvhK_c, OSJz25To8yE)
- **Large bets come from strong one-pair hands, not only the nuts**, at low SPR; the nuts bet to keep worse hands in. (E5WmfI3q9zY, YFjxFbz1DqQ)
- **At SPR about 1 with a very strong hand,** a shove can make the opponent's draws fold; a smaller bet keeps them in. (YFjxFbz1DqQ)
- **Multiway pots:** small bets, tight calls, passive play with vulnerable strong hands. (3lv-UvHF_cA, KIpXh2hEYh8)
- **Bot implication.** A fixed size menu, for example small (about a third), medium (about two thirds) and large (about 150%) of the pot, chosen by board texture, street and SPR; the same range uses it. Map every opponent's bet to the nearest menu size by bet / (pot + bet) and **never map a small bet to a big one**. (2t38gImghoo; my mapping.)

### 4.7 Opponent types and the counters

| Seat looks like | What it usually means | Counter | Source |
|---|---|---|---|
| Under-bluffer (bets are almost all value) | Weak hands are in its **checking** range | Fold bluff-catchers. **Do not bluff-raise** (the raise only works if value hands fold, which is expensive). Value-bet thinner on earlier streets because you can fold later | AGKlOcYkE0Y, hXyMpt_S9PI |
| Over-caller / "sticky" (calls flop and turn with junk) | Folds river often, or never | Bluff less before the river; value-bet two streets; **do not double-barrel on a 50% river fold rate** (need 67%) | hhNGybG7W6w |
| River station (calls about 75% of big river bets) | Never folds enough | **No bluffs**, whatever theory says | 0FxcfA6Xa1I |
| Over-aggressive, bluffs a lot | Calling down is right | Never slow-play; check marginal hands; call down with bluff-catchers; induce bluffs | J0oAMV-zsqg |
| Over-aggressive, value-heavy | Raises with good-but-not-great hands | Fold bluff-catchers once he puts in a lot; thin-bet hands that can fold to a raise; bluff later streets | J0oAMV-zsqg |
| Aggressor, type unknown | Cannot tell yet | Tight and polarized; only hands that are comfortable facing a raise; watch showdowns | J0oAMV-zsqg |
| Raises too often with medium hands (wide check-raiser) | Under-bluffs the raise | **Fold more to it**; attack the next street (his check-calls lost their thin hands) | QCUasMCYvb4, hXyMpt_S9PI |
| Bets the flop far above baseline | Depends what the extra bets are | If extra bets are air: call and raise more, over-fold later bets after a check. If extra bets are value pairs: fewer bluff-raises, bluff when he checks | W1PgIIpumrQ |
| Over-folds the big blind | Steals profit | Open wider, up to any two cards if the fold rate is high enough. If the blinds are loose or re-raise a lot, open **tighter** | fLGKnqdlfbc |
| Tight three-bettor | Range is almost all strong | **Fold hands the solver would defend**, such as king-queen offsuit | GE8BGWjUDYs |
| Folds a lot to three-bets from late-position opens | Defends 80% early, 30% late (his illustration) | Three-bet a wide mix, including good hands, against late-position opens | FONRfuMmL_0 |
| Soft field in a tournament | Folds too much on every street, rarely re-raises | Constant bounded aggression. Beating an aggressor needs **counter-aggression**, because only calling lets him break even on his bluffs | jAMqeLJGoDg |

- **Use the same rule for all:** deviate in proportion to the evidence and only on the street where the leak lives.
- **Do not overreact to one side of a stat.** A raw "high aggression" tag leads to the wrong response about half the time, because the same behavior hides different types. (J0oAMV-zsqg)
- **Cheap tests.** Because close decisions are near break-even anyway, they double as experiments: log the outcome of each read-driven close call to update the same counters. (QmxPBfKWrvU)

### 4.8 Samples, shrinkage and not overcorrecting

- **Small samples mislead.** 25 observed chances to fold, 18 of them folds (72%), is easily noise around a true 50%. Memory over-weights painful hands. (JzO54uXsvLc, dJmKlGJr_LQ)
- **Showdown data is the best evidence and a biased sample.** Hands that reach showdown are the winners and the callers; successful bluffs are never shown. A single showdown of an unexpected hand (a thin value bet, a bluff with no blocker) tells more than a hundred unseen hands, but a count of bluffs shown understates how often the opponent bluffs. (JzO54uXsvLc, dJmKlGJr_LQ)
- **Overcorrecting is expensive.** After being criticized for playing too tight, he swung to aggression for its own sake in a televised game and lost over $400,000, making plays with no equity or range reason. The lesson for a bot: do not swing parameters after a few observations. (PtidlwbI69U)
- **One framework per decision.** Judging a play by "the solver approved it" in one case and "my read justified it" in another gives two sets of excuses. Use one consistent metric. (plU1-6G-zPE)
- **Every hand is a new sample.** Probabilities for a fixed sample understate how often rare-looking drawdowns happen to someone over a year. The same warning applies to **testing many bot variants**: the best of many on the same sample looks lucky. Re-test the winner on fresh seeds. (87y7aIKr-yI; the second sentence is my mapping.)
- **A bot version of "lock off your C-game".** He says it is often better to avoid playing at low quality than to raise your best. For a profiler that means: when confidence in a seat is low, fall back to the baseline rather than exploit. (plU1-6G-zPE; my mapping.)

### 4.9 Tournaments, stacks and ICM

- **The steal arithmetic (NUso9Q53TzU).** At about 10 big blinds, blinds plus ante of about 2.5 big blinds are a 25% gain on the stack. When called, the stealer still has at least about 20% equity and often 40 to 50%. That is why shoving widens as stacks shrink: the dead money is fixed and the risk is capped. He recommends stack-depth charts for 8, 10, 15 and 20 big blinds.
- **Players who survive long but never build a stack are usually too tight.** On the bubble everyone is scared; attacking the blinds and re-jamming over wide openers works. Call off lighter than feels comfortable. He tells humans to go beyond theory as a correction for timidity; for a bot the right push is whatever the computed break-even says.
- **Reset after every stack change.** A chip leader who drops to average must change strategy at once; consider who covers whom, payout proximity and who just doubled. No persistent "I am the chip leader" mode. (NUso9Q53TzU)
- **ICM falls on the covered player.** The stack that can be eliminated should avoid building big pots; the stack that covers can attack. Ignoring ICM works as a bluff if opponents respect it ("a game of chicken"). (J1j2hkyEOTI)
- **Tournament risk raises the equity needed to call** above the raw pot-odds figure. (wTwlpDjr1pQ, J1j2hkyEOTI)
- **Short-handed play exposes tight-passive styles.** When seats drop out, widen opening and defending ranges. (NUso9Q53TzU)
- **Survivor bias.** Maniacs hold the big stacks in tournaments partly because variance produces both big stacks and early busts. Chip rank is noisy evidence of skill, so do not tag a big stack as good. (jAMqeLJGoDg)
- **His 2005 tool is a template.** He used a shove-or-fold calculator that took every stack, a guessed calling range for each opponent and the payouts, and returned the shove's value in big blinds. It taught him which factors move the value of a shove most (position and who is behind). Our profiler can supply the calling ranges live. (2t38gImghoo)

### 4.10 Bots

- **Only one bot weakness is described (2t38gImghoo).** A 2009 university heads-up bot could not handle every bet size: he bet about a tenth of the pot and it treated that like about 40% and folded too much. That is an **action-abstraction flaw**, a mismatch between a real bet and the grid the strategy knows.
- **How bot accounts are caught on poker sites** (statistics shared across rings of accounts, mouse and timing patterns, identity and payment weak points) is not relevant to us. The one transferable point: **identical statistics across instances are the flag.**
- **Static solver-like bots are easy to out-earn.** A bot that follows a fixed strategy never notices opponents' leaks. His estimate is that cash-game bots are already close to as good as they will get (his opinion).
- **Solver strategies can be memorized only at very short stacks** (about 8 big blinds multiway, about 15 heads-up). Deeper, the tree is too large for a human, and a bot's precomputed tables are the equivalent. (2t38gImghoo)

### 4.11 Things that only work against humans

Recorded so nobody builds them by mistake:

- **Table image.** A wild image buys action with strong hands; a bluffy image makes opponents call more, not less. Anonymous, memory-less opponents have no image of us. (PBFjhm7Dlec, 0FxcfA6Xa1I)
- **Tells.** Hesitating then raising as a strength signal, speed of calls, speech. (Vc9CWD7AVBs, 5H3Mt_f_CJw)
- **Emotional states.** Tilt, comfort leaks, fear of failed bluffs, wealth and disregard for money. A bot has none of these, which is an edge in itself. (QmxPBfKWrvU, 8g5KefDK7k0)
- **Bankroll and session management**, including stop-losses. A bot cannot leave a table.
- **A rough proxy that may be testable:** if an opponent bot reacts to its own recent chip loss, condition its profile on recent stack change. Untested.

## 5. What to build, in order

The rule from entry 7 applies: a feature is included if it is proven in simulation, falls back to the base action on any error, has an on/off switch, and is ordered by edge per build minute. Times are estimates for a Python bot (entry 12 measured 0.2 µs for a counter update, 4 µs for packing all counters into the 64 KB state, 41 µs for 8-stack ICM in plain Python); none of the items below comes near the 1 ms limit. Edges are **not measured**: Galfond's numbers are human cash-game illustrations.

### 5.1 First tier: small, high confidence

1. **Price table.** Precompute B/(P+B), B/(P+2B), alpha and the multi-street break-even for the menu sizes. About 5 minutes to build, effectively free to run.
2. **Per-seat counters, split three ways.** Fold-to-bet by **street** (flop, turn, river) × **size bucket** (small, medium, large) × **heads-up vs multiway**, plus river **call rate against large bets**, plus fold-to-three-bet or fold-to-jam, plus the **"after it skipped a bet"** variant from 4.4. About 80 bytes per seat; room for 7 opponents is under 1 KB. Extends entry 4's gap list.
3. **Gate every bluff.** Bluff only if (a) the shrunken fold-rate estimate for that seat, street and size exceeds the break-even **plus a margin**, (b) for multi-street lines the I / (I + G) version holds, (c) the number of opponents still in the pot is at most one (zero bluffs at three or more), and (d) the seat's big-bet river call rate is below the break-even.
4. **Gate every bluff-catch.** Call only if the posterior bluff share for that line exceeds B/(P+2B). Until there is evidence, use a prior at or below the balanced share; Galfond says most fields under-bluff, so the default leans to fold. This puts a rule behind the existing "top pair or better" habit and also lets second pair call against a seat shown to over-bluff.
5. **Size mapping test.** Map any observed bet to the nearest menu size by bet / (pot + bet) and add a test that no bet below the grid ever maps to a larger one. Also record, per opponent, whether it folds to small bets as often as to large ones, which marks a size-blind bot.
6. **Shrinkage and a cap.** Each seat statistic is a Beta-style estimate with a prior of about 8 to 12 pseudo-observations at the population value. Cap how far any exploit may move a decision from the baseline until there are about 25 observations for the specific spot. Revert toward baseline if recent behavior drifts. All of these numbers are guesses to be tuned in simulation.
7. **ICM cover term.** Required equity for a call goes up against an opponent who covers us and down against one we cover (entry 1 already has the thresholds; this adds the "who covers whom" input). Cost 13 µs when facing an all-in.

### 5.2 Second tier: moderate build, needs the weighted range

8. **Value versus natural-bluff split on the river,** from the weighted opponent range, compared with the price. This replaces "pretty good hand" as a reason to call.
9. **Net blocker delta as a tiebreaker.** Only at the boundary of a decision; never to override a frequency read.
10. **Aggressor classification by showdown content.** Over-bluffer (shows weak hands after aggression), over-value (shows good-but-not-great hands), unknown. Weight revealed hands above frequency counts and correct for the fact that only some hands are ever shown (weight by the probability a hand type reaches showdown).
11. **The domino rule as an update,** not just a counter: when a seat shows it skips bluffs, raise the weight of weak hands in its checking range.
12. **Minimum-defense layer for aggressive fields.** The existing after-flop rule is thin: a field of bots that bet every flop will profile it. Add enough continues with draws and bluff-catchers, plus a bounded check-raise frequency, when the seat's aggression is high and the sample is large enough. (SxBbD-MYdlI, F7B9juvhK_c)
13. **Check-induce with a strong hand that blocks the calling range,** on the river. Small and situational.

### 5.3 A controller for how far to deviate (proposal, untested)

Galfond gives the shape but no numbers: close decisions can follow a weak read (about 10% confidence); large departures need strong evidence; many "exploits" cost money when the opponent adapts. One concrete way to encode that:

- For each seat and spot, keep the posterior mean m and an effective sample size n.
- Shift = clip( (m - m_baseline) × n / (n + n0), -cap, +cap ).
- Apply the shift to the relevant decision threshold (call threshold, bluff frequency, steal width), never to the base charts themselves.
- n0 ≈ 10 and cap ≈ 0.25 of the baseline value are starting guesses. A decision whose two actions are within a small value margin follows the sign of the shift even at low n.
- If the seat's recent window (last 30 hands) diverges from its table-long average by more than a set amount, halve n.

This is design, not evidence. Experiment 4 below tests it.

### 5.4 Do not build

Image and tell logic; mood and tilt proxies (until a simulation shows bots react); isolation raises beyond what entry 4's tests supported; heavy randomization (use a hash of cards and table seed only to break ties); deep-stack multi-street lines (overbets, geometric three-street sizing) as defaults, because our stack-to-pot ratios rarely allow them.

## 6. What transfers and what does not

| Galfond's material | Transfers to our game? | Why |
|---|---|---|
| Price arithmetic, alpha, break-even | **Yes, exactly** | Pure arithmetic |
| Counting value and bluff combinations | **Yes** | Works with any hole-card rule if the range is enumerated by hand |
| Net blocker logic | Yes, small effect | Needs the actual card set of the variant |
| Range conservation | Yes | A statistics idea |
| Opponent-type counters | **Directionally** | The directions hold; the magnitudes come from humans |
| Size-as-information | Yes | Bots use fixed sizes, so fingerprints may be stronger than in humans |
| Postflop multi-street lines | **Mostly no** | 100 to 600 big blind stacks; ours are 20 to 100 and most pots are decided preflop or all-in |
| Isolation and implied-odds play | Weakly | Needs depth, and ICM penalises variance |
| "Be more aggressive than theory" | Only if the break-even says so | He says it to correct human timidity |
| Table image, tells, mood | **No** | Anonymous, memory-less opponents |

Also note the **hole-card twist** risk from entry 3. Anything that assumes two-card hold'em (natural bluffs from flush and straight draws, blocker counts) must be computed from the real hand set in the variant, not hard-coded. One video makes the same point from the other side: a bounty rule changed the value-to-bluff ratio, and his fix was to recount combinations and recompute the break-evens rather than reuse a standard table. (5H3Mt_f_CJw)

## 7. Experiments to run (consolidated)

Ordered by how much each would change the build. Each can be run in the existing simulator harness (`research/review/`), with paired seeds and a table of eight normal copies as the "no leak" control.

1. **Caller duel.** Fixed bettors with bluff share 10%, 20%, 33%, 50% at pot-size river bets. Compare a caller that always uses alpha, one that always folds, and one that estimates the bluff share from showdowns with a 33% prior. Measure chips per bet and **points per table** over 200 hands. Reproduces his arithmetic and shows how many showdowns the estimator needs.
2. **Station-aware bluff gating.** Add a seat that calls 75% of big river bets. Compare a fixed bluff share, zero bluffs once the seat's call rate exceeds the break-even, and the same with a minimum of 10 observations. Measure the learning cost.
3. **Multi-street break-even.** Against over-callers that fold the river at 50%, 58% and 70%, compare bluffing by single-street fold rate and by I / (I + G).
4. **The deviation controller.** Opponents that switch style at hand 100. Compare raw counters, shrinkage with a cap, and always-exploit. Measure points and hands to adapt. Includes the "overcorrection" check.
5. **Heads-up vs multiway bluffing.** Compare a constant bluff rate with "never at three or more opponents, more heads-up against folder-tagged seats".
6. **Net blocker ablation.** Raw hand strength, "blocks the nuts", and net blocker delta, on rivers with known opponent ranges. Then compare against simply improving the fold-rate estimate, to test his claim that the frequency read matters about ten times more.
7. **Size mapping and size-blind opponents.** Opponent bots that fold to bets mapped to the nearest grid size, at 10%, 25% and 40% pot. Compare nearest-size mapping with price-aware mapping and a no-bet-below-grid clamp.
8. **Domino exploit.** Opponents that skip bluffs on an earlier street. Compare a bot that raises its fold-to-bet estimate for them next street with one that does not.
9. **Showdown bias correction.** Estimate bluff share from revealed hands with and without weighting by the probability of reaching showdown, against known opponent types. Needs the engine's end-of-hand message fixed first (entry 8).
10. **Jam charts with cover-awareness.** At 8, 10, 15 and 20 big blinds, chip-EV charts vs ICM-adjusted charts with a cover term and a bubble risk premium, split by whether we cover the shover.
11. **Defense layer.** Against bots that bet every flop, "top pair or better only" vs versions with minimum-defense calls, small bets and a bounded check-raise.
12. **Variance sizing.** Per-table standard deviation of points and the tables needed to detect a 1% edge; then pick the best of 20 equal variants on 1,000 tables and re-run on fresh seeds to measure the winner's curse.

**Open:** none of this has been simulated yet. In particular the 1 to 2 point blocker figure, the 75% station figure and the "about 10% confidence" figure are Galfond's judgments for human opponents and should not be taken as measurements of bots.

## 8. Questions for Hiếu and Huy

- Which of section 5.1 can be in the first submission? Items 1, 3, 4 and 5 need no opponent range at all.
- Does Thursday's platform report revealed hands the way our engine does? Items 10 and 11 in 5.2 depend on it (entries 6 and 8).
- Is the field mostly fixed-strategy bots? The exploit layer depends on that, and the answer comes from the first practice round's hand histories.

## 9. Index of the 58 videos used

Rating: **High** = direct content for a bot; **Medium** = useful in part; **Low** = mostly human psychology or entertainment. Length is the video's running time.

| Rating | Theme | Video | Length | What it gives us |
|---|---|---|---|---|
| High | Bots | [Is Online Poker Still Beatable With Bots and RTA?](https://www.youtube.com/watch?v=2t38gImghoo) | 21 min | Solvers, bots and real-time assistance; a 2009 bot misread a tiny bet as a medium one and over-folded. |
| High | Compilation | [100+ Poker Tips From a High Stakes Pro (3+ Hours)](https://www.youtube.com/watch?v=GE8BGWjUDYs) | 3h 22m | Three-hour compilation of top-five lists: exploits, river, sizing, tournaments, variance. |
| High | Exploit | [The Loose Opponent Expert / Exploits](https://www.youtube.com/watch?v=hhNGybG7W6w) | 7 min | Against a sticky caller bluff less, value-bet two streets, and mind the 67% double-barrel break-even. |
| High | Exploit | [Why the Most GTO Player Doesn’t Always Win](https://www.youtube.com/watch?v=HfuXD0YADIM) | 8 min | Arithmetic proof that exact-equilibrium defense loses to an under-bluffer while folding always breaks even. |
| High | Exploit | [Crush Under-Bluffers / Expert Exploits](https://www.youtube.com/watch?v=AGKlOcYkE0Y) | 11 min | Against under-bluffers fold every bluff-catcher, do not bluff-raise, value-bet thinner earlier. |
| High | Exploit | [How to Play Against a Poker Maniac: 3 Types, 3 Adjustments](https://www.youtube.com/watch?v=J0oAMV-zsqg) | 12 min | Three kinds of maniac need three opposite counters; showdown content tells which. |
| High | Exploit | [Poker Adjustments Masterclass: How to Beat Everyone](https://www.youtube.com/watch?v=hXyMpt_S9PI) | 1h 9m | Compilation of the adjustments series; adds the range-conservation idea and how to build reads. |
| High | Hand reading | [Linus Loeliger vs Ike Haxton: How Elite Pros Think on the River](https://www.youtube.com/watch?v=SRcZqEqh1o8) | 10 min | Best blocker video: good calling cards remove value and keep bluffs alive; the suit king can be a bad one. |
| High | Hand reading | [Poker Strategy: How I Think Through Every Hand in 5 Questions](https://www.youtube.com/watch?v=OSJz25To8yE) | 14 min | Five questions per hand; range survival after repeated bets (12.5% and 44%); SPR sets the bar for stacking off. |
| High | Hand reading | [Building Reads in Live and Online Poker](https://www.youtube.com/watch?v=JzO54uXsvLc) | 15 min | Range conservation (the domino); why showdowns beat impressions; 25 observations is too few. |
| High | Reads | [Never Get Fooled by Bluffs Again / How to Spot Bluffs](https://www.youtube.com/watch?v=zhSWoO6iyeo) | 3 min | Count natural bluffs against value to see who over- or under-bluffs. |
| High | Reads | [Top 5 Signs It’s Time to Bail on a Bluff](https://www.youtube.com/watch?v=0FxcfA6Xa1I) | 8 min | Five reasons not to bluff (many missed draws, a seat that calls 75%, your image); most people still bluff too little. |
| High | Reads | [Poker TOP 5: River Mistakes](https://www.youtube.com/watch?v=TMDZo_js9IU) | 9 min | Five river mistakes: decide on ranges and price, not on how good the hand feels; size by range, not by hand. |
| High | Theory | [Solver Thinks it's a Mix / Poker Hand Breakdown](https://www.youtube.com/watch?v=J2G92TAnUTM) | 11 min | Off-tree line: count value against plausible bluffs for a pot-size bet (needs one bluff per two value hands). |
| High | Theory | [Poker Theory: One Minus Alpha](https://www.youtube.com/watch?v=4D4t4qFpgBA) | 12 min | Defines alpha and the defender frequency; the two formulas to code; a top-half rule replaces coin flips. |
| High | Theory | ["Block Bet or Check-Call?" / Phil vs. Solver](https://www.youtube.com/watch?v=E5WmfI3q9zY) | 12 min | Simplify sizing; a pure bluff-catcher decides on the opponent bluff share, not on its own rank. |
| High | Theory | [2nd Pair Facing Heat in 3bet Pot / Phil vs. Solver](https://www.youtube.com/watch?v=NZTImIDsMcs) | 13 min | Use one bet size for most hands; compare the opponent value-to-bluff ratio with the balanced 2 to 1. |
| High | Theory | [Bluff-Catching With Ace-Queen: Phil vs. the Solver](https://www.youtube.com/watch?v=rEL6WxH1wJM) | 14 min | Third-pot bet needs about 20% bluffs; a card that blocks the bluffs makes the call worse. |
| High | Theory | [Poker Pro Explains GTO Poker in 5 Levels](https://www.youtube.com/watch?v=vqDXxNSD4BY) | 14 min | Toy river game that derives bluff ratios and defense rates from the price; study solvers for reasons, not output. |
| High | Tournament | [Plug These 5 Poker Tournament Leaks NOW (and Start Winning!)](https://www.youtube.com/watch?v=NUso9Q53TzU) | 13 min | Steal arithmetic at 10 big blinds, stack-depth charts, reset after every stack change. |
| Medium | Exploit | [The Check-Raiser / Expert Exploits](https://www.youtube.com/watch?v=QCUasMCYvb4) | 6 min | A wide check-raiser under-bluffs: fold more to it and attack the next street. |
| Medium | Exploit | [How to Attack Flop Continuation Bettors](https://www.youtube.com/watch?v=W1PgIIpumrQ) | 7 min | A high flop-bet rate matters only through what the extra bets contain. |
| Medium | Exploit | [Making the Right Pre-Flop Adjustments / Expert Exploits](https://www.youtube.com/watch?v=fLGKnqdlfbc) | 7 min | Preflop: widen steals against over-folding blinds; tighten against loose or re-raising blinds. |
| Medium | Exploit | [Top 5 Low Stakes Poker Hacks](https://www.youtube.com/watch?v=z9Kfy3lhkAg) | 8 min | Tight preflop, fast-play strong hands, fold to late aggression from passive players, no bluffs multiway. |
| Medium | Exploit | [Low Stakes Cash Game Strategy: 5 More Exploits to Try](https://www.youtube.com/watch?v=FONRfuMmL_0) | 9 min | Tighter against re-raises from weak fields, wider re-raises against late-position opens, isolate weak players. |
| Medium | Hand reading | [Can Berkey FOLD Two Pair? (SICK Poker Hand Analyzed)](https://www.youtube.com/watch?v=3lv-UvHF_cA) | 10 min | Multiway pots: tiny bets, passive play with vulnerable hands, strict price checks on draws. |
| Medium | Hand reading | [Jason Koon's Ultra High Stakes Move vs. Top Set EXPLAINED [Record-Breaking Pot!]](https://www.youtube.com/watch?v=qyR8BJDFBTo) | 10 min | Blockers pick the bluffs (offsuit ace-queen as a four-bet); bluffing is what lets value hands get paid. |
| Medium | Hand reading | [How One Bet Size Let Jungleman Bluff Top Pair](https://www.youtube.com/watch?v=0C-zjQxnccQ) | 11 min | Bet size caps a range; check two things before a river bluff. |
| Medium | Hand reading | [Should Phil Ivey CALL Tom Dwan's Bluff with BOTTOM PAIR?](https://www.youtube.com/watch?v=D73czvNnNWw) | 12 min | A gut read adjusts frequencies; the combinatorial count of bluffs still decides. |
| Medium | Hand reading | [$2,000,000+ Pot with a Straight Flush Draw?! [EXPLAINED]](https://www.youtube.com/watch?v=ptg7iTT_uIU) | 12 min | Card removal changes pair and set combinations a lot; a river check after a strong line signals a miss. |
| Medium | Hand reading | [Why I'd Check Top Set In a $1,000,000 Pot](https://www.youtube.com/watch?v=KIpXh2hEYh8) | 18 min | A strong hand that blocks the callers can do better checking than betting on the river. |
| Medium | Mindset | [What Makes an ELITE Poker Player](https://www.youtube.com/watch?v=ainFd47rafo) | 7 min | Hand reading is deduction; the counter to a leak is often on a later street. |
| Medium | Reads | [The Easy Poker Plays That Quietly Cost You Money](https://www.youtube.com/watch?v=QmxPBfKWrvU) | 9 min | Comfort habits create predictable leaks; take a weak read in near-ties, demand more for big departures. |
| Medium | Reads | [How Bill Klein OWNS High Stakes Poker Pros (Including Me!)](https://www.youtube.com/watch?v=wTwlpDjr1pQ) | 10 min | A hand changes role across streets; unblock the bluffs when calling; tournaments raise the equity needed. |
| Medium | Reads | [$300,000+ Pots vs High Stakes Legend Patrik Antonius (Poker Hand Review)](https://www.youtube.com/watch?v=9CSQC1CSgqY) | 16 min | Few sizes per board; a blocker to one feared hand is not enough; line consistency. |
| Medium | Theory | [Top 5 Updates to My Own Poker Strategy](https://www.youtube.com/watch?v=F7B9juvhK_c) | 10 min | Solvers changed his play: fewer flop bets, linear re-raises, many more small bets. |
| Medium | Theory | [Phil vs. Solver / Facing a River Jam with 3rd Pair](https://www.youtube.com/watch?v=M2H6Zdqup-E) | 11 min | Average the decision over solver-like and human-like opponents; draw-bettors reach the river with more value. |
| Medium | Theory | [The Solver Likes This Play. I Don't. Who's Right?](https://www.youtube.com/watch?v=FNIMJbAWvSs) | 11 min | Credibility check before raising; near-equal actions are free choices; size leaks strength in opponents. |
| Medium | Theory | [Free Lesson From My Solver Course: 3 GTO Heuristics](https://www.youtube.com/watch?v=MNKa3AsRqxE) | 13 min | Turn overbets with strong pairs; bottom-of-range bluffs in wide spots; a polarized checker should over-fold hugely. |
| Medium | Tournament | [Why do Maniacs Always have Big Stacks in Poker Tournaments?](https://www.youtube.com/watch?v=jAMqeLJGoDg) | 9 min | Maniacs hold big stacks partly by survivor bias; aggression pays against soft fields; fight back with counter-aggression. |
| Medium | Variance | [I Overcorrected on High Stakes Poker. It Cost Me $400K](https://www.youtube.com/watch?v=PtidlwbI69U) | 15 min | Overcorrecting to aggression for its own sake cost him; changes need an equity or range reason. |
| Medium | Variance | [5 Keys to Survive Poker Downswings and Variance](https://www.youtube.com/watch?v=87y7aIKr-yI) | 18 min | Drawdowns are likelier than expected; every hand starts a new sample; do not blame variance for a negative edge. |
| Low | Hand reading | [Folding Top Set in a $1M+ Pot? (Poker Vlogger's WILD Bluff Analyzed)](https://www.youtube.com/watch?v=Om68xfRoRP8) | 10 min | Judge whether a multi-street line is credible by what the real strong hands would have done. |
| Low | Hand reading | [Craziest Live Poker Hands Explained: What Were They Thinking?](https://www.youtube.com/watch?v=5H3Mt_f_CJw) | 16 min | Mostly read-driven hands; the useful part is recounting combinations when a bounty changes the payoffs. |
| Low | Mindset | [Top 1 Tips the Poker Pros Don't Want You to Know](https://www.youtube.com/watch?v=ObC_fiJF9WE) | 6 min | Measure your real edge; do not assume the opposition is weaker. |
| Low | Mindset | [“Why Are You Making Poker Harder!?"](https://www.youtube.com/watch?v=ZTtglDODvx0) | 7 min | Why he teaches for free; poker is nearly zero-sum. |
| Low | Mindset | [Poker Mindset: Stop Hoping, Fearing and Regretting](https://www.youtube.com/watch?v=8g5KefDK7k0) | 7 min | Plan the response to each runout in advance so later streets are lookups. |
| Low | Mindset | [Why You Feel Unluckier Than You Are at Poker](https://www.youtube.com/watch?v=XXNG6wGzI8Y) | 9 min | Complaining about bad luck feeds tilt; human psychology. |
| Low | Mindset | [Top 5 Poker Delusions](https://www.youtube.com/watch?v=dJmKlGJr_LQ) | 10 min | Selective memory about luck and reads; revealed hands are a biased sample. |
| Low | Mindset | [Why You’re Stuck (How to Improve at Poker)](https://www.youtube.com/watch?v=plU1-6G-zPE) | 11 min | Judge decisions by one framework; reduce mistakes rather than chase perfection. |
| Low | Mindset | [What Makes an ELITE Poker Player?](https://www.youtube.com/watch?v=fPlAeAzucCw) | 12 min | Interview montage on discipline, study and grit. |
| Low | Reads | [Do I HAVE to Bluff Here?](https://www.youtube.com/watch?v=N2data4d00g) | 4 min | Never bluffing lets good opponents fold to your strong hands; a bluff must still clear the break-even. |
| Low | Reads | [Record-Breaking Pot: What Made Eric Persson Pull the Trigger?](https://www.youtube.com/watch?v=YFjxFbz1DqQ) | 11 min | Raising ranges built from hands that beat the opponent; size at SPR near 1 so draws stay in. |
| Low | Reads | [Casino Owner Eric Persson Bluffs JRB in a Massive Pot](https://www.youtube.com/watch?v=Vc9CWD7AVBs) | 13 min | A confident read beats a perfect bluff hand; the acting part is human-only. |
| Low | Reads | [How Tom Dwan's Loose Image Gets Him Paid With Big Hands](https://www.youtube.com/watch?v=PBFjhm7Dlec) | 18 min | Image buys action with strong hands; at huge depth stack-committing needs a different value logic. |
| Low | Theory | [A Bedtime Story for Poker Players](https://www.youtube.com/watch?v=SxBbD-MYdlI) | 7 min | Satire: a charts-only or aggression-only strategy collapses; layer defense, sizing and reads. |
| Low | Theory | [I Was Intimidated by Solvers. Here's What I Got Wrong](https://www.youtube.com/watch?v=WUzDiOTB78I) | 16 min | Solver output assumes solver ranges; keep the old skill of reasoning about the opponent actually in front of you. |
| Low | Tournament | ["Best in the World" vs. Human Robots for $1,292,000](https://www.youtube.com/watch?v=J1j2hkyEOTI) | 17 min | Final-table commentary (not about bots); the covered stack should avoid big pots. |

## Appendix A. What else is on the channel (not used)

- **Podcast interviews** (Heads Up with Phil Galfond, 60 to 140 minutes each): career, business and personal growth.
- **Beyond the Game Q&As:** sleep, fitness, relationships and mindset with guests.
- **Hand reviews of televised games, compilations and vlogs:** WSOP vlogs, High Stakes Poker clips, Galfond Challenge episodes, heads-up sessions against Jungleman, solver comparisons from older streams. Useful as stories, not as theory.
- **PLO (four-card Omaha) shorts and strategy videos.**
- **A documentary and a docuseries about the Galfond Challenge.**

If the first practice round shows opponents who behave like humans (frequent over-folds, under-bluffing), the PLO and live-cash videos are not worth more time. If it shows fixed-size bot opponents, the best next reading is not Galfond but the hand histories.
