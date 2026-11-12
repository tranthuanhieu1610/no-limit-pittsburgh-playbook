# 3. Scenario trees

These trees show **how we would think** about the situations we expect, so the reasoning is quick to recall under pressure. They are illustrations, not instructions: each branch is a likely good answer given its reason, and the arrow means "probably", not "always". When a reason does not hold tonight, the branch does not either. New situations deserve new branches.

Each tree runs top to bottom; an indented line is a branch of the line above.

## The night

### Tree 1. The variant (first 10 minutes)

Seven questions classify any twist:
1. How many cards are we dealt, and how many may we use?
2. Is there a new action (discard, expose, swap, buy)?
3. Is the board different (count, order, two boards)?
4. Is the ranking or the deck different? Can `evaluate` still be used?
5. Are bet sizes limited, or is there a second chip pool?
6. What do we see of other players (exposed cards, showdowns)?
7. How are points paid, and do stacks carry over between hands?

```
What changed?
├─ Hole cards (more, discard, expose, swap)
│   → rank starting hands again by simulation; pass only usable cards to evaluate
│   → expose: hide strength to get paid, show the scary card for folds; count their range from their shown card
│   → discard: value each possible keep and take the best; raise the bar for calling (everyone keeps their best)
├─ Board (two boards, extra card, early card)
│   → fix the street logic; one pair is worth less with more shared cards
│   → two boards: chances to win both, one, neither; bluffs lose value
├─ Betting (pot-limit, capped bets, a second chip pool, antes)
│   ├─ no preflop all-in → drop the jam tables; post-flop play decides
│   ├─ second chip pool or an auction → first ask whether those chips count toward points
│   │   ├─ they do not → spend them, where our edge is largest
│   │   └─ they do, or come from the stack → each carries an ICM cost; spend sparingly
│   │   → bid roughly what winning is worth (how much our chance changes); shade below it if we pay our own bid;
│   │     bid little or nothing if everyone pays; adjust to the field's typical bids from the first history
│   └─ antes → steals pay more; count antes in pot odds
├─ Scoring (another payout, bounties, points by chips)
│   ├─ still by finishing place → recompute the ICM bars with the new payout
│   ├─ winner-take-all or by chips → drop survival play; play for chips
│   └─ bounties → add the bounty to the pot when calling a shorter stack
└─ Plain hold'em → the build priorities in `1-plan.md`, with no variant decision to add
```

What survives every branch: ICM with the payout as an input, per-seat counters, the price arithmetic, the time discipline, counting hands with `evaluate`. Each family is worked out in more detail in `8-variants.md`.

### Tree 2. What the platform gives us (before minute 15)

```
Hand histories
├─ arrive during the next round [BA] → a lesson from round k is used from round k+2
├─ practice rounds have them too      → test there; it costs no points
└─ none                               → rely on live counters only
Are opponents named in them?
├─ yes → measure each team's habits between rounds
└─ no  → field averages only
Which hands does a showdown reveal?
├─ losing hands too → caught bluffs can be counted
└─ winners only     → we learn only what they call and value-bet with
What survives between calls?
└─ at the earlier regionals, only the memory bytes (nothing in self or globals) → all state packs into them
Time reserve per table
├─ exists (100 ms plus a small grace at the earlier regionals) → keep it as insurance; a timeout emptied it
└─ none                            → everything under the clock stop
Practice runs during the build hour?
├─ yes (every 10 minutes at the Bay Area) → upload a first bot early; read its field data from the next run
└─ no                                     → the first scored round is the first look at the field
Round weights
├─ 1 to 6 → T4–T6 carry most of the score
└─ steeper (Boston's last round counted 13×) → the last round alone can decide; keep the last two rounds for the proven bot
```

### Tree 3. How the field plays (from the first hand history)

Compare each number with the break-even from the price arithmetic, not with a fixed figure. A number close to the break-even settles nothing: keep the default and measure again.

```
Fold rate to small flop bets
├─ clearly above the break-even → probe when checked to, small size. Why: every fold wins the pot cheaply. It usually falls round by round.
└─ below it → no probes; bet bigger for value. Why: if they do not fold, bluffs give money away and value gets paid.
How often the field bets when checked to
├─ most of the time → call small bets with weak pairs; check strong hands to them. Why: nobody holds a hand that often.
└─ rarely → a bet means a hand; keep folding marginal hands.
Re-raise rate
├─ high or rising → open tighter; call or jam back against heavy re-raisers. Why: weak opens must fold; their re-raises are mostly weak.
└─ low → keep opening. Why: a rare re-raise is usually real.
Blinds' fold rate to steals
├─ above the raise's break-even → steal wide
└─ below → steal tight
Seats that never put chips in by choice
└─ steal every time they sit behind us. Why: they never fight back.
Share of shown river bets that are bluffs
├─ above what a bluff-catcher needs → call medium hands
└─ below → fold medium hands to river bets
Fold rate to flop raises
├─ high → raise combination draws
└─ low → call them
```

At the Bay Area re-raises doubled through the night, folding to flop bets rose, and a wild bot appeared in the last round. Aim at where the field will be two rounds on.

### Tree 4. Our standing after each round

G is the gap to 5th place in weighted points; W the weight of the rounds left.
```
├─ in the top 5 by more than about 4 points → resubmit the proven version; add only confirmed changes
├─ within about 4 points either side → this is the range of luck; keep the proven version
└─ behind by G → need G ÷ W points per table more than 5th
    ├─ under about 0.4 → confirmed changes are enough
    └─ around 1 → submit the version that bets on a reading of the field (tree 3)
```

### Tree 5. When something breaks

```
Upload rejected → keep the running version; fix and resubmit, ideally not in the last minutes before a round
Upload test failures → fall back to the last version that passed
A round's score collapses → return to the proven version at once
Late decisions in a history → lower the clock stop; remove the heaviest step; check the garbage collector is frozen
An AI tool hits its limit → switch tools and accounts
A kit function looks wrong → do not use it; write our own (ICM is about 15 lines)
```

## One hand

### Tree 6. Before the flop

```
Short stack (jam-or-fold range)
└─ jam or fold; wider if the seats behind fold a lot. Why: tight callers; no later decisions.
Nobody has raised
├─ hand inside the opening width (wider with fewer players behind) → raise, a moderate size
│   ├─ they all fold → take the blinds
│   ├─ they call → tree 7 as the raiser
│   ├─ they re-raise
│   │   ├─ best hands → jam or call
│   │   ├─ the rest → fold. Why: most re-raises are real.
│   │   └─ this seat re-raises a lot → fold clearly less
│   └─ they jam → call only above the ICM bar
└─ outside the width → fold. Why: waiting has value.
One player has raised
├─ best hands → re-raise; with a fairly short stack, re-raise all-in
├─ we are the big blind, the raise came from late position, a decent hand → jam. Why: late openers cannot call wide.
└─ the rest → fold
Someone is all-in
├─ many players left → only very strong hands
├─ heads-up, or a short stack we cover → wider. Why: a loss does not bust us.
└─ a loss busts us near the paid places → tighter still
```

### Tree 7. Flop and turn, heads-up

```
We raised before the flop, and it is heads-up
└─ bet the flop most of the time, half to three quarters of the pot, if the practice runs show folds above what
   the size needs (the Bay Area field over-folded here); if called, a second bet on the turn needs a real hand
They check to us
├─ strong hand → bet, sized by the seat
│   ├─ fold → take it
│   ├─ call → bet again if still strong
│   └─ raise → continue only with a very strong hand
├─ combination draw
│   ├─ this seat folds to bets → bet (semi-bluff)
│   └─ otherwise → check
├─ weak pair or plain draw → check. Why: a bet folds worse and gets called by better.
└─ nothing
    ├─ this seat folds clearly more than the break-even → bet small
    │   └─ called → usually stop. Why: a second bluff needs far more folds.
    └─ otherwise → check
They bet into us
├─ small bet, or a seat that bets most times it is checked to
│   ├─ any pair or good draw → call (combination draw: raise if this seat folds to raises)
│   └─ nothing → fold
├─ big bet from a seat that bets only with a hand
│   ├─ very strong → raise
│   ├─ strong → call
│   └─ the rest → fold
├─ big bet from a seat we know little about (common early in a table)
│   └─ use the field's average habit; early in the night that usually means big bets are value-heavy,
│      so marginal hands rarely have the equity the price asks for
│      (if the first history shows the field bluffs big often, this flips)
└─ a bet that is a large share of our stack → ICM decision; strong hands only
```

Three or more players: bet and call only with a really strong hand; no bluffs.

### Tree 8. The river

```
They bet into us
├─ nothing → fold
├─ medium (beats only bluffs)
│   ├─ this seat has shown river bluffs → call
│   └─ otherwise → fold
├─ good → call
└─ very good (beats most hands that call a raise) → raise big; higher bar if losing busts us
They check to us
├─ nothing
│   ├─ one opponent, nothing strong showing, not a caller, folds above the break-even → bet small (test it in a practice round first)
│   └─ otherwise → check
├─ medium → usually check; against a seat that calls almost anything, a small thin value bet can pay
└─ good or better → bet for value, sized by the seat (do not check it to callers)
```
