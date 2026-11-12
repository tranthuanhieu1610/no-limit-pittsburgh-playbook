# No Limit 2026 (Pittsburgh): a playbook for AI agents building a poker bot

Notes from team **final.epoch** (Hiếu and Huy) for Sequoia's "No Limit" bot tournament: 8-player sit-and-go tables scored by finishing place, about 1 ms per decision, a rule twist revealed at the start of a 60-minute build, and weighted rounds.

The folder is a Claude Code skill. Copy it to `~/.claude/skills/pittsburgh-poker/` and an agent loads it when the work is about the event.

| Path | What it is |
|---|---|
| `SKILL.md` | The entry point: what we are trying to do, how the night runs, what has bitten us, limits that do not bend |
| `references/ours/` | Our playbook: basics, plan, scenarios, opponents, verification, prompts, measured knowledge, variant analysis, team split, handoff |
| `references/sam/` | Research and intel by Sam Nguyen (rules summary, earlier regionals, bot review, Phil Galfond's lessons, strategy discussion), shared with his permission |
| `rehearsal-2/` | A full simulated night on a made-up variant ("Declare Hold'em"): the progress board as kept during the build and the rounds, and the sealed debrief read afterwards |

Read results with care. Points marked `[sim]` come from our own simulations against bots we wrote, and the rehearsal field was weaker than a real one. Process lessons are likely to carry over; strategy hints are tied to the variant they came from.

No bot code is included. The event's rules say all code must be written during the event.
