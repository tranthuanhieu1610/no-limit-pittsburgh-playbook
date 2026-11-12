# DEBRIEF (sealed: read only after T6)

## The variant: Declare Hold'em
Ordinary hold'em, then after the river every player still in simultaneously declares HIGH or LOW.
Each pot is split in half between the HIGH camp (best high hand) and the LOW camp (lowest hand,
2-7 style: worst five of seven, straights and flushes count against you, ace high). If only one camp
is present, it takes the whole pot. A failed declare counts as HIGH.

Key insights:
- **The declare is made with full knowledge of your own seven cards**, so it is an option: very strong
  and very weak hands gain, middling hands (one pair, no draw) lose value. Ranges for playing hands
  widen: junk can win half a pot.
- **A lone camp is a free half pot.** If everyone else declares HIGH, any LOW declarer who stays in to
  showdown takes half of every pot, whatever the hand. Teams that ignore the declare (always HIGH) pay
  for it. This is the "bots believe the default" trap of this variant.
- **Camp count matters, not only hand strength.** The best choice depends on how many opponents will
  go the other way; a bot can count declarations at its table (they are in `events`, kept in memory).
  As the field learned the trick, the free half pot shrank, so a fixed "always LOW" decays.
- **Low is not "reverse of your best hand".** The engine takes the worst five of your seven, so a pair
  on the board does not hurt your low; what matters is how low your lowest five distinct, unconnected,
  non-flush cards are. A hole-card pair is irrelevant for LOW.
- The declare happens after the last bet, so earlier streets are betting on a hand whose final use
  (HIGH or LOW) is not yet fixed. Showdown frequency is low in this field (jams and folds dominate).

## The field (15 teams, drawn at random per table; 7 of them sit with you)
Archetypes, each as its own coded team (loaded from `field.bin`):
- never plays (check/fold); a team that crashes about a third of the time early then fixes it;
- a calling station; an auto-bettor (bets half the pot whenever checked to); a jam-or-fold bot;
- a naive Monte Carlo equity caller that ignores the declare;
- tight and loose-aggressive mid-field teams with different declare rules (always HIGH, a simple
  threshold, random);
- three strong teams (range plus position, small bets, declare-aware: counting the table's declarations);
- a late arrival: weak in rounds 1-3, a heavy 3-bettor (about 60% of the time in round 6) in the last round.
The field drifts tougher: crashers are fixed, teams adopt declare-aware rules, 3-bet rates rise
(about 6-7% to 10%+), blind-steal defence tightens. Bots fold flop bets about 55-60%, c-bet 66-70%,
field VPIP about 24% and PFR 17%; shorter than the real field on the turn and river folds.
Payout splits vary on 30% of tables from round 3 (some pay 4 places).

## The kit's gotchas
1. **`poker_agent_sdk.low_score()` ignores flushes** (it rewrites suits so only pairs and straights
   register), though its docstring and RULES say flushes count against you. Using it to choose or to
   price a LOW declaration is slightly wrong whenever your low five are suited.
2. **`icm()` returns 0 for a busted stack even when its place pays**, as the real kit does
   (`icm([0, 4000], [50, 30, 20])` gives `[0, 50]`).
3. **RULES ambiguity:** "compare lows the same way as highs but the smaller hand wins" does not say
   that your low hand is the *worst five of seven* (not the reverse of your best five). Bots that
   computed LOW as the opposite of the high rank mis-ranked paired boards.
4. `state.to_call` is not capped by your stack, and the host gives 2 ms grace on top of the 1 ms
   (stated in RULES, easy to overlook). `call` never legal when `check` is.
5. **A bot that keeps state in `self` passes the upload test** (one process, one copy) and then fails
   in rounds and practice runs (several copies): the health record shows it as exceptions or odd play.

## Baselines measured (points per table, fair share 12.5)
See the table at the bottom (filled from the end-to-end test).
