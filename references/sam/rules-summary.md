# Sequoia "No Limit" — rules digest

Sources: <https://pokerbot.sequoiacap.com/> (home page: schedule, application form, Castle Challenge, FAQ) and <https://pokerbot.sequoiacap.com/rules.html> (Official Rules). Read on **2026-11-09**. Section numbers like (4.4) point into the Official Rules. When the home page and the rules disagree, the rules control. The disagreements are listed at the bottom.

## Who runs it

- **Name:** "No Limit: A Bot Building Tournament"
- **Organizer:** Sequoia Capital Operations, LLC ("Department of Algorithmic Play"), Menlo Park. Contact: pokerbot@sequoiacap.com
- **Hosts:** OpenAI and Citadel Securities.
- **Entry:** free.

## Schedule (2026)

| Event | Date | Registration deadline | Decisions |
|---|---|---|---|
| Applications open | Tue Oct 27 | | |
| Regional: Bay Area (Menlo Park) | Fri Nov 6 | Tue Nov 3, 11:59 PM PT | Thu Nov 5 |
| Regional: Boston (rules say Cambridge, MA) | Mon Nov 9 | Fri Nov 6, 11:59 PM ET | Sun Nov 8 |
| **Regional: Pittsburgh** | **Thu Nov 12** | **Mon Nov 9, 11:59 PM ET** | Wed Nov 11 |
| Finals: San Francisco | Sun Nov 15, 12–8 PM | invitation only | |

- Every regional runs the same way: check-in at 5:30 PM, then the event from 6:00 to 9:00 PM local time. You must be there in person for the whole event.
- Applications are reviewed on a rolling basis, and each regional has a limited number of seats.
- Each participant may compete in **one** regional only (1.4).

## Eligibility and teams

- Current students at a US or Canadian university, or graduates from the class of 2025 or 2026. Participants must be 18 or older; anyone under 18 needs parent or guardian consent.
- Teams have **1 or 2** people, and teammates may attend different schools. Each teammate submits their own application through an emailed link, and the team counts only once both have applied before the deadline.
- The application asks for: name, phone, school email, university, degree, graduation year, date of birth, GitHub (optional), LinkedIn, resume (PDF or Word, under 5 MB), T-shirt size, dietary needs, and accessibility needs. It also asks you to confirm that you will attend the full regional and the SF Finals.
- There is an optional opt-in to share your details with Sequoia, OpenAI and Citadel Securities for recruiting.

## Castle Challenge (optional, in the application)

The Castle Challenge is a Colonel Blotto game: **100 soldiers across 5 castles worth 1, 2, 3, 4 and 5 points.** Allocations must be whole numbers that sum to exactly 100. The site says it takes about 3 minutes in total, is optional, and that "top scorers get priority registration."

- **Game 1, Head to Head:** your allocation is matched against every other applicant's. In each matchup, whoever sends more soldiers to a castle wins its points, and a tie splits them. Your score is the average over all matchups.
- **Game 2, Four-Way Battle:** you are placed in a random group of 4. Each castle goes to whoever sends the most soldiers (ties split). Players are ranked by castle points, and **only the finish counts: 1st = 9, 2nd = 4, 3rd = 2, 4th = 0.** Tied ranks split the payouts. Groups are reshuffled "thousands of times" and the results are averaged.
- **Write-up:** an optional free-text answer to "How did you approach each game, and did your strategy change?"

The site does not say how ties among 3 or more players are split in Game 1, or how priority registration is decided.

## The poker tournament

- **Variant:** no-limit hold'em, according to the home page. The rules (3.2) say the actual variant is **revealed only at the start of the build phase** and is confidential until then. **The Finals use a different variant** (5.2).
- **Build phase:** 60 minutes to write a **Python** bot that implements the provided `Agent` interface. The starter kit includes an agent template, a local simulator, an ICM calculator, the payout structure and the blind schedule (3.3).
- **Tables:** 8-bot sit-and-gos with random seating in every iteration. Empty seats are filled with copies of submitted bots, and those copies score no points (4.3, 4.6).
- **Table end:** a table ends when one bot holds all the chips or after **200 hands**. Each bot starts with **2,000 chips**. **Blinds start at 10/20 and go up every 25 hands**; the size of each increase is not published (4.4).
- **Points:** awarded by finishing position. The exact distribution is announced at the start of the build phase. If a table reaches 200 hands, the remaining points are split among the surviving bots by **ICM** (4.5).
- **Scoring:** there are 6 scored tournaments, T1–T6. T1 starts when the build phase ends, and the rest follow at 20-minute intervals. Each tournament runs **10,000 iterations**, and a team's tournament score is its average points per table. **Final score = 1·T1 + 2·T2 + 3·T3 + 4·T4 + 5·T5 + 6·T6** (4.1–4.7). Later tournaments carry more weight, so the bot can keep improving during the event.
- **Submissions:** at most one every **5 minutes**, and the latest accepted submission is the active bot. The active bot is frozen when each tournament starts (3.5, 4.2). Files can be up to **100 MB** (3.7).
- **Time limit:** each decision must come back **within 1 millisecond**. If the bot errors or times out, it folds, or checks when checking is possible (3.7).
- **Sandbox:** isolated with **no network access**. Bots may not call LLMs, APIs or any outside service during play (3.6, 7.1).
- **AI during the build:** allowed. Rule 3.4 names "Astra and Codex" plus public documentation. Teams must review and test any AI-generated code themselves (7.4).
- **State:** each bot's state resets at the start of every table, and opponents are anonymous (3.8). No humans play.
- **Allowed libraries:** not specified. The `Agent` interface is not published on the site.

## Prizes and advancement

- **Regionals:** the top 5 teams at each regional win **$5,000 per team** and advance to the Finals. Up to 5 wildcard teams are chosen "across the regional games based on their scores" (5.1).
- **Finals:** 1st place $100,000, 2nd $50,000, 3rd $25,000. Prizes are paid per team and split equally between teammates (5.3), though the FAQ says they are "paid to individuals." Travel to the Finals is covered.
- Winners must return tax documents within 14 days of being notified, or the prize is forfeited (5.4).

## Conduct, IP and confidentiality (matters for build-in-public)

- **6.4: unreleased details, including the poker variant, may not be shared publicly until the event ends.** If Hiếu competes, nothing from the event can be tweeted until his regional is over.
- Participants can be disqualified for collusion, copying code, interfering with the platform, abusing the submission endpoint, or malicious code. Disqualification can happen even after results are announced (6.1).
- Participants keep ownership of their code. They grant the Organizer and Hosts a nonexclusive license to run it and to use hand logs and anonymized results in replays and publicity (8.1). Submitted code is **not confidential**.
- Disputes must be raised with a Gamemaster before the next tournament starts, or within 5 minutes of results for T6 (6.3).
- Participants and spectators may not bet on outcomes (3.10).
- California law applies, with venue in San Francisco County. Each Host's liability is capped at $100.

## Inconsistencies and gaps to confirm

1. The home page exhibits show blinds of 50/100 and "stacks reset to 10,000 every hand." The rules say 10/20 blinds and 2,000 chips.
2. The home page exhibits show heads-up formats, but the rules describe only 8-bot tables.
3. The 1 ms decision limit is extremely tight, and the site does not say how time is measured.
4. The point distribution, the size of each blind increase, and the tie-breaker challenge are all announced only on the day.
5. The home page says "build from scratch," but the rules provide a starter kit.
6. Prize payee: the rules say per team, the FAQ says paid to individuals.
7. It is unclear whether wildcards are chosen per regional or across all regionals.

## What the rules imply for bot design

- **1 ms per decision** rules out search at play time. The strategy has to be precomputed (a blueprint or lookup tables from CFR or self-play, plus simple bucketing) and loaded from a file of up to 100 MB.
- **8-handed, short (200 hands), ICM payouts.** This is closer to tournament push/fold play than to deep-stack heads-up. Survival matters, and chip EV is not the same as point EV.
- **No memory across tables and anonymous opponents.** Opponents can only be modeled within the current table (at most 200 hands), so any exploitation has to adapt quickly.
- **The weights rise from T1 to T6.** Use the early tournaments to read the field, then ship improved versions. Plan a 5-minute redeploy loop.
- **The variant is unknown until the day,** so the codebase needs to be variant-agnostic: an engine, an evaluator, and abstractions we can retarget within 60 minutes.
