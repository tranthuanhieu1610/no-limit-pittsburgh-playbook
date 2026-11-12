# 9. Splitting the work: Claude builds, Codex makes the tools and checks

**Why split this way:** the bot is the one thing that must never break, so one AI owns it. Everything that tests the bot is better written by a different AI: its opponents are not shaped by our own assumptions, and its review is not checking its own work. At Boston, the 5th-place team ran Codex and Claude Code side by side, each checking the other's claims. At the Bay Area, several AI sessions editing the same files caused fake timeouts and overwritten work, so ownership matters.

## Roles and file ownership

| | Builder | Toolsmith and verifier |
|---|---|---|
| People | Hiếu | Huy |
| AI | Claude Code | Codex |
| Owns | `agent.py` (the bot) and the upload | `tools/`: opponent bots, the table runner, the history reader, kit tests |
| Never touches | `tools/` | `agent.py`: it reports findings, the builder decides |
| Steering | Writes Codex's next task in `TASKS.md` | Writes results and findings in `RESULTS.md` |

- Both read the kit's rules and this skill; only the builder uploads.
- `TASKS.md`: one task per entry, with what to build, the acceptance check, and the deadline in rough minutes. The person relays it to Codex (or points Codex at the file).
- `RESULTS.md`: what was built, where, how it was checked, and any finding about the bot.
- **Timing only when the machine is quiet.** The build machine had 2 cores: a heavy simulation by one tool makes the other's timings look like timeouts. Run long simulations on a laptop if possible; measure the bot's timing on the build machine alone.

## Working in parallel
**Why:** the hour is short, and most of the work splits into independent pieces. The biggest waste is one side sitting idle while the other finishes. The build machine has only 2 cores, so run the thinking and writing in parallel, but not the heavy computation.

**Folder layout.** One shared folder (for example `~/work/bot/`) holding `agent.py` (Claude's) and `tools/` (Codex's) is usually enough. The files have separate owners, so nothing needs merging, and Codex's runner sees the latest bot right away.
- `git init` at the start is cheap. Commit every upload candidate so the last good bot is always one `git checkout` away.
- Worktrees help only when Claude wants to try something risky without disturbing the candidate: `git worktree add ../try -b try`, or simply a copy such as `agent_try.py`. Bring back just the switch that won.

**Inside Claude, the cheap way first.** Subagents spend tokens of their own, and running out of usage mid-event is worse than being slow.
- **Background shell jobs cost no tokens.** Simulations, timing runs and tests can run in the background while the main thread keeps writing `agent.py`. This is most of the parallel work.
- **A subagent is worth its cost when:**
  - a big read would flood the main context, such as a hand history or Sam's large log;
  - you want a review that is not anchored on your own reasoning.
  Use one or two at a time, each with a narrow brief. Never let them edit `agent.py`.
- For small reads and quick checks, doing the work yourself is cheaper than briefing a subagent.

**Codex never idles.** Keep two or three tasks queued in `TASKS.md`, and write the next one before the current one finishes.

**CPU.** Run one heavy simulation at a time on the build machine, and measure timing only while nothing else is running. Run long simulations on a laptop if you can.

**What can run at the same time, roughly:**

| Phase | Claude, main thread | In the background | Codex |
|---|---|---|---|
| Kit just arrived | Read the kit and the twist; write Codex's tasks | (nothing yet) | Kit function tests; its own read of the twist |
| Up to the first upload | Safe bot, then upload | Shell: upload test, 2- and 8-player runs | Stereotype opponents, runner |
| Rest of the build | Sensible bot, one layer at a time | Shell: hand-ranking simulation, then local runs of each layer | History reader; review before upload |
| Between rounds | Decide the change, edit `agent.py` | One subagent reads the history, if it is large | Run the reader; review the diff |

## Codex's tool kit, in the order it pays off

1. **Kit function tests** (first minutes): `icm()` with hand-worked answers (equal stacks; a busted player in a paid place), `evaluate` on known hands with the variant's card count, action legality (check when facing a bet, raise totals). The builder needs the verdict before relying on any of them.
2. **Stereotype opponents** (by about minute 25): small bots in the kit's interface, written the way other teams' first bots would be, each with one clear habit. A crude version that shows the habit is enough:
   - crashed (errors or only check/fold), caller (calls most bets), nit (plays few hands, bets only strong ones), automatic bettor (bets whenever checked to), push bot (all-in or fold preflop), maniac (raises most of the time), heavy re-raiser, and one "first draft" equity bot (calls when equity against random hands beats pot odds);
   - each also makes some naive choice in the twist's new decision (always default, always random, or a simple rule).
3. **Table runner** (by about minute 30): seats our bot with a chosen mix, runs N tables, reports points per table with a standard error, failed decisions, fallbacks, timeouts, p50/p99 time, VPIP and PFR. Options: 2 or 8 players, time reserve at zero (as in the upload test), and versions picked by seat so test arms can be compared.
4. **Hand-history reader** (before the first practice history lands): our failed and slow decisions; the field's fold rate to small and big bets; how often seats bet when checked to; re-raise rate; seats that never play; our points by seat (for test arms), skipping filler tables.
5. **Reviews** (before every upload): gate 2 in `5-verify.md`.
6. **Independent variant analysis** (early, in parallel): which starting hands are strong and what the twist's decision should depend on, written without seeing the builder's answer, then compared.

## How Claude uses the tools

- Test every bot version against the stereotype mix and against a mix without the habit it targets: a change should win where its leak is and lose nowhere else.
- Use the runner's reserve-zero mode before each upload.
- Read the history reader's numbers to set parameters; prefer the field's numbers over round scores.
- Do not tune to the stereotypes: they are guesses about the field. The practice runs' histories are the real thing.

## Rough timeline (priorities, not slots)

| Phase | Claude (builder) | Codex (tools, checks) |
|---|---|---|
| First minutes | Read the twist and the interface; write Codex's first tasks | Kit function tests; independent read of the twist |
| Until the first upload | Safe bot; upload it | Stereotype opponents; the runner |
| Until the end of the build | Sensible bot, using the runner; heads-up mode; the twist's decision | History reader; review before each upload; more stereotypes if useful |
| Between rounds | Change parameters from the numbers; test arms | Run the reader; review the diff |

## Prompts

**Claude, to write Codex's tasks**
> Write the next task for Codex in TASKS.md: what to build, the interface it must use (from the kit), the acceptance check, and roughly when we need it. Codex must not edit agent.py. Keep each task to one tool.

**Codex: kit tests**
> Write tests for the kit's icm(), evaluate and action legality with answers you work out by hand, not from the functions. Include equal stacks, a busted player in a paid place, heads-up, check when facing a bet, a raise below the minimum. Put them in tools/ and report pass or fail in RESULTS.md.

**Codex: stereotype opponents**
> In tools/opponents/, write small bots in the kit's interface, the way other teams' first bots would look, each with one habit: <list>. Each must handle the twist's decision with a naive rule. Keep each under about 60 lines, never crash, answer fast. Do not read agent.py. Report what each does in RESULTS.md.

**Codex: table runner**
> Write tools/run.py: seat a given bot with a given mix of tools/opponents (2 or 8 players), run N tables, and report points per table with a standard error, failed decisions, fallbacks, timeouts, p50 and p99 time, VPIP and PFR. Options: time reserve at zero; pick a version by seat (a map from seat to version name) and report per version.

**Codex: hand-history reader**
> Write tools/read_history.py for the kit's hand-history format: our failed and slow decisions; the field's fold rate to small (under about half the pot) and big bets after the flop; how often seats bet when checked to; re-raise rate; seats that never put chips in; our points per table by our seat, skipping filler tables. Print sample sizes. Test it on the practice history as soon as one exists.

**Codex: review**
> Review agent.py without editing it: any exception returns a safe action; state only in the memory bytes; works with 2 and 8 players and with the reserve at zero; no threads, network or outside files; no decision near the limit; the diff does what this says: <description>. Findings with line numbers in RESULTS.md.
