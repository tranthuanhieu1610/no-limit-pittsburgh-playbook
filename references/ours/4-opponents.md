# 4. Opponent styles

What a team with one hour and an AI tool might end up with. **The point is not to sort every seat into a box**, but to have the counter-ideas half-thought before we need them: when a seat shows a habit, we already know what that habit invites. These are guesses; the first hand history will show which styles really exist. (Building sparring bots from this list is not planned on the night: there is no time for it.)

Confidence: **seen** = reported from the Bay Area; **likely** = the natural result of a short prompt; **possible** = a guess.

| # | Style | How a team gets it | Signs | What it invites |
|---|---|---|---|---|
| 1 | Dead seat (seen) | Crashes or times out, so every action becomes check or fold; the heads-up upload test can miss an 8-player bug | Has not played a hand after an orbit or two | Steal its blinds every time it sits behind us |
| 2 | First-draft caller (seen) | "Call when my chance beats the pot odds", with the chance measured against random hands | Sees many flops, folds to few bets, shows weak pairs | Bet big for value; bluffs rarely work on it. It fades as teams read histories |
| 3 | Tightened bot (seen) | Style 2 after its team saw calls losing; now continues only with strong hands. Our own bot's style | Folds to most bets and re-raises; shows strong hands when it continues | Bet small when it checks; give up when it calls or raises. Expect others to probe us the same way |
| 4 | Auto-bettor (seen) | "Bet whenever nobody has bet": the natural counter to style 3 | Has bet nearly every time a pot was checked to it | Call its bets with any pair; check strong hands to it |
| 5 | All-in bot (seen, fading) | A jam-or-fold chart at every stack | Two or three all-ins in the first orbits, sometimes weak at showdown | Call by the ICM bar against what it has shown; let it bust into others |
| 6 | Heavy re-raiser (seen, late) | Noticed that the field folds to re-raises | Re-raised two or more of the first few opens it faced | Open strong hands small, then jam or call; open fewer weak hands in front of it; do not keep folding |
| 7 | Wild bot (likely) | "Play aggressively" taken literally, or a ranking bug | In most pots, raising | Tighten, then call down with good hands. Its showdowns tell whether its big bets are bluffs or medium hands; the counters are opposite |
| 8 | Passive or odd-sized (likely) | Limps, min-raises, or sizes bets by a buggy formula | Calls the big blind preflop; sizes with no pattern | Raise its limps for value with good hands; no big isolation raises |
| 9 | Solid bot (seen: the leaders) | Tight ranking, jam-or-fold when short, ICM calls, value-heavy, calls small bets, folds to big ones | Plays about a quarter of hands, almost always raising | Little to gain; avoid marginal pots; take points from the weaker seats |
| 10 | Size-teller (likely) | Picks the size by its hand. Our bot started this way | Big bets show strong hands, small ones weak | Fold to its big bets; call or raise its small ones |
| 11 | Believer (seen, variant-dependent) | Takes public information at face value | Folds whenever a shown card connects with the board | Show the scary card for folds; hide strength to get paid |
| 12 | Clock-blind (possible) | Never reads the hand number or the cap | No change near the cap | Steal more in the last orbits |
| 13 | Write-up copy (possible) | Built the 6th-place team's published recipe | Folds most flop bets but not small ones; big-blind jams over late opens; no river bluffs | Open tighter from late position when it is in the big blind; treat its river bets as real |

**Likely mix through the night:** early rounds have more of 1, 2, 5, 8; middle rounds more of 3, 4, 10; late rounds more of 6, 9, 13.

**On the night, a few labels probably cover most of it:** crashed (1), caller (2), folder (3), automatic bettor (4), and heavy re-raiser (6) if it appears. The others help when reading histories between rounds.