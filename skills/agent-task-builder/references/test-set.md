<!-- From prompt-architect 3.3 (terminals-extended.md), word for word apart from the rewrites in build/style_edits.py. Made by evals/outcome/chain/build/type_skills.py; change the source and the script, never this file. -->

## Eval pack

Selected when the user asks how to know a prompt, skill or assistant works ("test this", "is the new version better", "build evals for X"), and when the user takes up the test-set offer that closes every build or audit of a reused artifact (SKILL.md, Delivery rule). The pack is how "better" stops being an opinion: without it, every later edit to the artifact is a guess. Sources: Claude Academy, Introduction to evals (all four lessons); Building with the Claude API › Prompt evaluation; AI-native SDLC playbook › Continuous evals in CI; Tool use with the Messages API › `creating-tools-that-claude-picks`; read 2026-11-23.

Deliver one fenced block per file:
1. **Accuracy floor** — one line derived from the cost of a wrong output ("a wrong price reaches a customer → 0 tolerated on the price field; tone misses → 1 in 10"). Ask for the cost when the interview did not settle it. A case counts as passed only when every graded field passes.
2. **Cases** (`cases.jsonl`) — 10–30 to start, each `{id, category, input, expected | null, grader}`. Inputs come from the user's real history where it exists, sample inputs only where it does not; categories mirror their share in real use, plus at least one adversarial case. Expected answers are written before any run.
3. **Graders** — per criterion, the cheapest grader that can decide it: `code` (parse the JSON, match a regex, count words, compile) with the snippet; `judge` for free text; `human` only for open-ended quality. The judge prompt puts the input, the reply and the rubric in separate XML tags, asks for strengths, weaknesses and reasoning before the score, and returns `{"verdict": "pass" | "fail" | "unknown", "reason": "…"}` — `unknown` routes the case to a human instead of a guess. The judge runs on a different model than the one under test.
4. **Run recipe** — the same prompt and cases on each candidate model; every setup run at least twice, a case that flips between runs counts as unstable; the cheapest model that clears the floor wins; one change per iteration (prompt first, effort next, model last); after a change, a regression diff: any case that passed before and fails now blocks the change.
5. **Judge calibration** — before trusting judge scores: hand-grade 5 replies and record agreement with the judge; where code can also grade a case, compare both.
6. **Smoke subset** — about 10 cases, one per category, for a fast run after every edit; the full set before a release.

Deployment Test: the pack run once against the current prompt, with its baseline score recorded. Never ship the expected answers inside the prompt under test.
