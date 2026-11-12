# 6. Prompts

Starting points to type or paste into the tools on the night. Adapt them to the kit you are given; they are notes, not code.

## Warm-up: the start of a new session
**Why:** a new session knows nothing until it reads. Asking it to rebuild the picture in its own words, phase by phase, gets the context loaded and shows straight away where its understanding is thin. Reciting rules does neither.

**Main warm-up**
> /pittsburgh-poker
> Warm up trước khi làm việc. Đọc SKILL.md, references/ours/10-handoff.md, 1-plan.md, 2-playbook.md, 7-knowledge.md, và lướt 8-variants.md. File của Sam chỉ mở khi cần tra.
> Rồi dựng lại bức tranh bằng lời của bạn, ngắn, tiếng Việt. Không cần đúng từng chữ trong file, mình muốn xem bạn hiểu và sẽ tự quyết thế nào:
> 1. Bối cảnh: team gồm những ai, bạn đang ở máy nào, hôm nay là gì. Điểm được tính thế nào, và vì thế bot nên chơi ra sao?
> 2. Các phase của đêm nay, từ trước lúc reveal đến sau T6. Với mỗi phase: mục tiêu là gì, việc nào đáng làm nhất, cái gì dễ hỏng, dấu hiệu nào cho biết đã đến lúc chuyển sang phase sau.
> 3. Luồng thông tin: mỗi lúc có thông tin gì mới, nó đi vào bot của vòng nào? Việc gì làm được ngay mà không cần chờ history?
> 4. Team đã đo được những gì, mỗi kết quả tin được đến đâu? Cái nào đã bị bác bỏ? Cái nào mới chỉ là phỏng đoán mà đêm nay phải kiểm?
> 5. Ba cách bot của mình có thể thua mà không ai nhận ra, và bạn sẽ phát hiện mỗi cách bằng gì.
> 6. Chia việc với Huy và Codex: bạn giao cho Codex việc gì đầu tiên, vì sao?
> 7. Bạn còn chưa chắc điều gì? Cần hỏi Gamemaster hoặc mình điều gì?
> Chưa code gì. Cuối cùng hỏi mình: đang ở phase nào?

A good sign: in answering question 2, the session raises on its own the rehearsal's hidden-exception story and the assumed jam range.

**Questions that push for deeper thinking (pick one or two)**
- "Practice run đầu ra 9 điểm/bàn. Liệt kê các nguyên nhân có thể, xếp theo khả năng xảy ra, và mỗi nguyên nhân thì kiểm bằng gì."
- "Giả sử twist là mỗi người 3 lá tẩy, hoặc đấu giá lá flop. Bức tranh bạn vừa dựng thay đổi ở chỗ nào?"
- "Nếu chỉ còn 30 phút build và bot chưa pass test, bạn bỏ gì, giữ gì, vì sao?"
- "Trước T6, mình đứng thứ 7, kém hạng 5 khoảng 6 điểm. Bạn nghĩ thế nào về việc chọn version?"

**When a new phase starts**
- Kit arrives: "Kit ở <đường dẫn>, twist là <…>. Đọc kit trước, rồi cập nhật bức tranh: kit khác những gì skill nói, twist đổi gì, phần còn lại của giờ build bạn định làm gì, và task đầu tiên cho Codex."
- Between rounds: "Vòng <k> xong, history ở <…>. Trước khi đọc, nói xem history này dùng được cho vòng nào và bạn muốn tìm gì trong đó. Đọc xong thì đề xuất thay đổi kèm bằng chứng và mức độ tin."
- Codex (it does not load skills by itself): "Đọc ~/.claude/skills/pittsburgh-poker/SKILL.md và references/ours/9-team-split.md. Vai trò của bạn: viết tools/ (opponents, runner, history reader) và review. Không sửa agent.py. Tóm tắt vai trò và việc đầu tiên bạn sẽ làm, rồi chờ task trong TASKS.md."

## For the build agent (Claude Code)

**Context, at the start**
> We are building a Python poker bot for an 8-player sit-and-go tournament, scored by finishing place (points, not chips). The variant and the kit are in this folder: <paths>. Constraints: about 1 ms per decision (keep our own work under about 400 µs), any error or timeout becomes check or fold, no network, no threads or processes, one file, all code written now. First read the kit and tell me: the Agent interface, what the state gives us each decision, what survives between calls, how the local simulator runs, and what changed from standard hold'em. Do not write the bot yet.

**The safe bot**
> Write the simplest bot that is always legal and never fails: wrap the whole decision so any exception returns check if legal, else fold; map any action to the nearest legal one (an opening bet is a raise to a total; check is illegal when facing a bet); keep every per-table state in the memory bytes, not in self or globals; at import run one throwaway decision, then gc.freeze() and gc.set_threshold(50000, 50, 50); read the payouts from the state. Count every fallback. For the variant's new decision, use this simple rule: <rule>. Then run it in the local simulator with 2 and 8 players and with the time reserve at zero (the upload test has none), and report failed decisions, fallbacks and the slowest decision time.

**The starting-hand ranking**
> For this variant, rank every starting hand by equity against random hands at an 8-player table, by simulation, using eval7's `evaluate` on only the cards we are allowed to use. Output the ranking as a table literal in the bot file (percentile per hand class). Keep the simulation under a few minutes; say how many samples per hand you used.

**The sensible bot**
> Add: open by percentile, wider with fewer players left to act, raise or fold; at short stacks (about 12 to 15 big blinds) jam or fold, a bit wider than a solved chart; after the flop, bet for value with strong hands, fold marginal hands to big bets, and call small bets (up to about half the pot) with any pair or a decent draw; on the river fold medium hands to bets. Do not decide calls by equity against a preflop-strength range: a bettor holds something on this board, so that overestimates our chance and over-calls. Do not rank every opponent hand on the board either: it is too slow. Every threshold is a named constant at the top of the file. Test with 2 and 8 players and report frequencies (share of hands played, raised, folded to bets) and the slowest decision time.

**One layer at a time, later**
> Add <one layer from `2-playbook.md`> behind a switch, with a fallback to the current behaviour on any error. Show me the diff and the test results before I upload.

**Test arms inside a round**
> Add test arms to the bot: version 0 is the current bot; arm k differs in one switch only: <list>. Choose the version from state.config.seat with this map: <seats → versions, e.g. seats 0–4 → v0, 5 → v1, 6 → v2, 7 → v3>. No hash(), no random generator, no memory needed. Record nothing extra. Then write a short script that reads a hand history, finds our seat per table, skips filler tables, and reports per version: tables, points per table with a standard error, timeouts and fallbacks, VPIP, PFR, and the decisions where the versions differ.

## For the verifier (Codex)

**Kit functions**
> Write tests for the starter kit's `icm()`, `evaluate` and action legality with answers you compute by hand, not from the functions themselves. Include equal stacks, a busted player in a paid place, heads-up, and a bet outside the legal range. Report pass or fail with the expected and actual value.

**The variant**
> Here are the variant rules: <paste>. Without looking at any bot code, work out which starting hands are strongest and why, and the rule for the new decision. Give the top hands in order and the rule in one paragraph. Say where you are unsure.

**Before an upload**
> Review this bot file: any exception returns check or fold; works with 2 and 8 players; no threads, network or outside file reads; one file; no decision near the time limit. Then read the diff and say whether each change does what this says: <description>. List findings with line numbers and severity. Do not edit the file.

## For each hand history

> From this hand history, compute quickly: our failed or slow decisions; the field's fold rate to small bets and to big bets after the flop; how often players bet when checked to and the sizes they use; the re-raise rate; seats that never put chips in voluntarily. Give the sample size of each number. Then say which of our parameters these suggest moving, and which way. Keep it to what fits in a few minutes.
