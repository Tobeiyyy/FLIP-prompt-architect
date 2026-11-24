<!-- prompt-architect reference. Loaded only when Phase 0 selects one of the terminals below; the common formats (Modes 1–4, briefs, tool description set, custom subagent, Blueprint, Delivery Block) stay in output-formats.md. Added 2026-11-23 from the Claude Academy audit; sources named per section. -->

# Extended terminals

Contents: Eval pack · CLAUDE.md section · Hook spec · MCP server spec · App system prompt (API-shipped) · Plugin · Tag channel kit.

Every terminal here opens with the Deployment Header and closes with the Delivery Block from output-formats.md, both under the Delivery rule at the top of SKILL.md (visible: the artifact plus at most 3 short lines). Craft rules apply to every prompt text inside them.

## Eval pack

Selected when the user asks how to know a prompt, skill or assistant works ("test this", "is the new version better", "build evals for X"), and when the user takes up the test-set offer that closes every build or audit of a reused artifact (SKILL.md, Delivery rule). The pack is how "better" stops being an opinion: without it, every later edit to the artifact is a guess. Sources: Claude Academy, Introduction to evals (all four lessons); Building with the Claude API › Prompt evaluation; AI-native SDLC playbook › Continuous evals in CI; Tool use with the Messages API › `creating-tools-that-claude-picks`; read 2026-11-23.

Deliver one fenced block per file:
1. **Accuracy floor** — one line derived from the cost of a wrong output ("a wrong price reaches a customer → 0 tolerated on the price field; tone misses → 1 in 10"). Ask for the cost when the interview did not settle it. A case counts as passed only when every graded field passes.
2. **Cases** (`cases.jsonl`) — 10–30 to start, each `{id, category, input, expected | null, grader}`. Inputs come from the user's real history where it exists, sample inputs only where it does not; categories mirror their share in real use, plus at least one adversarial case. Expected answers are written before any run.
3. **Graders** — per criterion, the cheapest grader that can decide it: `code` (parse the JSON, match a regex, count words, compile) with the snippet; `judge` for free text; `human` only for open-ended quality. The judge prompt puts the input, the reply and the rubric in separate XML tags, asks for strengths, weaknesses and reasoning before the score, and returns `{"verdict": "pass" | "fail" | "unknown", "reason": "…"}` — `unknown` routes the case to a human instead of a guess. The judge runs on a different model than the one under test.
4. **Run recipe** — the same prompt and cases on each candidate model; every setup run at least twice, a case that flips between runs counts as unstable, not passed; the cheapest model that clears the floor wins; one change per iteration (prompt first, effort next, model last); after a change, a regression diff: any case that passed before and fails now blocks the change.
5. **Judge calibration** — before trusting judge scores: hand-grade 5 replies and record agreement with the judge; where code can also grade a case, compare both.
6. **Smoke subset** — about 10 cases, one per category, for a fast run after every edit; the full set before a release.

Deployment Test: the pack run once against the current prompt, with its baseline score recorded. Never ship the expected answers inside the prompt under test.

## CLAUDE.md section

Selected by the Claude Code route in SKILL.md §Phase 0 for judgment rules that must hold in every session. Sources: Claude Academy, Claude Code in action › A CLAUDE.md that Claude follows; Claude Code 101 › The CLAUDE.md file; AI-native SDLC playbook › CLAUDE.md; read 2026-11-23.

- Destination, one of: the repo's `CLAUDE.md` (team, committed) · `CLAUDE.local.md` (personal, this repo, kept out of git) · `~/.claude/CLAUDE.md` (personal, every repo) · managed policy (organisation). An `@path` import organises text but loads it every session all the same.
- Contents, only what Claude cannot read from the repo: the commands (with what healthy output looks like), conventions that matter, architecture constraints, and the mistakes Claude repeats. A rule enters after the same mistake happened twice.
- Each line specific enough to verify; a banned pattern names its replacement ("not `npm`, use `pnpm`"); plain wording without "IMPORTANT" or "YOU MUST" — emphasis makes Claude over-apply a rule (craft rule 13).
- Lean: the whole file stays under one screen where it can; every line competes for attention with the task.
- A rule that must hold every time with no judgment ("never edit `migrations/`", "run the linter before a commit") is marked `→ hook` and delivered as a Hook spec too: CLAUDE.md is guidance, not enforcement.
- Delivered as an EDITS block against the existing file when one exists, never as a full rewrite.

Deployment Test: a fresh session asked to do the task the rule governs; the rule shows in what it does.

## Hook spec

Selected by the Hook route in SKILL.md §Phase 0, and as the backstop for any must-hold rule a skill, CLAUDE.md section or brief carries. A skill is advisory; a rule that must never be skipped gets a hook, and edits that bypass Claude's tools (a shell script, a teammate) get a CI test. Sources: Claude Academy, Claude Code in action › Hooks, Permission modes; Claude Code 101 › Hooks; AI-native SDLC playbook › Hooks as approval gates, Skills as institutional knowledge; read 2026-11-23.

Deliver the spec, then hand it to the update-config skill, which writes `settings.json`:
- **Event** — PreToolUse (before a tool call; the only event that can stop one) · PostToolUse (after; too late to block, fine for formatting or tests) · Stop / SubagentStop (can refuse to end the turn, e.g. while tests fail) · SessionStart with matcher `compact` (re-injects state after compaction).
- **Matcher** — the tool names or patterns it fires on.
- **Logic** — what the script reads from the event JSON and decides: allow · ask · deny, or `updatedInput` (which replaces the whole input object, not one field).
- **Exit contract** — exit 0 passes; exit 2 blocks and sends stderr back to Claude, so the block message states the reason and the route to approval; any other non-zero exit does not block.
- **Unattended runs** — a non-interactive run answers every "ask" with a denial, so a path a pipeline must take gets an explicit allow; production paths fail closed.
- **Paths and tools** — script paths through `$CLAUDE_PROJECT_DIR`; name the helpers it uses (`jq`).
- **Known bypass** — one line on what the hook cannot see (edits outside Claude) and the CI test that covers it, or "none".

Deployment Test: one action that must be blocked and one that must pass, then `/hooks` to verify the hook loaded.

## MCP server spec

Selected when the user builds or redesigns an MCP server; the Tool description set (output-formats.md) stays the terminal for descriptions of an existing server. Sources: Claude Academy, Introduction to Model Context Protocol (all lessons); Model Context Protocol: advanced topics; Tool use with the Messages API › `creating-tools-that-claude-picks`; read 2026-11-23.

1. **Primitive per capability** — tools are model-controlled (Claude decides to call them, they act), resources are app-controlled (read-only data the app injects by URI, static or templated like `docs://documents/{doc_id}`, with a MIME type), prompts are user-controlled (parameterised templates the user starts, e.g. as a slash command, maintained in one place for every client). Data the model only reads is a resource, not a tool; a recurring instruction the user starts is a prompt, not a skill copy.
2. **Tools** — each written to the Tool description set format in output-formats.md.
3. **Resources** — URI scheme, direct or templated, MIME type, what the app shows or injects.
4. **Prompts** — name, arguments, and the exact messages it returns; built to craft-rules.md like any prompt.
5. **Transport and version gate** — local stdio (every feature works) or remote HTTP; a remote server that scales statelessly loses server-initiated features (sampling, progress, subscriptions), and a JSON-response mode loses streaming progress. Verify in-session which MCP spec revision and SDK version the target client supports before relying on `sampling`, `logging`, `roots` or sessions — recent revisions deprecate several of them.
6. **Safety** — every file-touching tool tests the path against its allowed roots itself (the SDK does not enforce roots) and returns an actionable error outside them.
7. **Build route** — the server's code is a Claude Code Handoff Brief whose acceptance evidence is the Inspector (`mcp dev <server>`): each tool, resource and prompt exercised, including an edit-then-read sequence, over the transport production will use.

Before building: a ready-made MCP server for the service, or a CLI the agent can already call, is a reroute hit (protocols §Reroute); a CLI usually costs less context than a server.

## App system prompt (API-shipped)

Selected when the user's own code sends the prompt to a model and the request mentions that code, attached or not (a script, an SMS or e-mail sender, an automation node, a pipeline step, a Managed Agent). A "chatbot" with no code in the request stays a persistent assistant. When its output reaches people without a human reading it first, every guard below is mandatory; when a person reads each draft, the review step is stated as a fact in the Context part and the guards shrink to what a reviewer would miss. Sources: Claude Academy, tutorial Write a prompt your app can ship; Claude Platform 101 › Choosing the right model, Context management, What is thinking; Building with the Claude API › Prompt caching; read 2026-11-23.

The prompt carries three parts, in this order, each written as facts or rules with reasons:
- **Context** (facts): the channel and its rendering (SMS, push, a UI field, an e-mail), who reads the output, and whether anyone reviews it before it goes out.
- **Format**: length limit, whether Markdown renders there (if not: plain text only), and what the output must never contain — unfilled placeholders like `[Practice Name]`, details too sensitive for a lock screen, internal notes.
- **Constraints**: what it may state, and the rule that it never invents facts, prices or advice (craft rule 18).

Layout for cost: the stable block first (identity, rules, examples, tool definitions), every per-call variable last and outside the system prompt where the API allows, so the prefix caches; any edit to the stable block invalidates the cache.

Model and settings line: start at the cheapest tier, move up only when the eval pack's floor fails; raise effort before switching model; leave out prefill, temperature and fixed thinking budgets unless verified in-session for the target model (craft rule 15).

Deployment Test: the replies read as raw text (no Markdown glyphs where none render, no bracket placeholders, no invented facts), and the "new colleague" test — a reader who has never seen the app lists what they would still have to ask; each question is a missing line. Offer the eval pack in one line (catalog: unreviewed-output-leak).

## Plugin

Selected when two or more skills, subagents, hooks or connectors serve one job and should install together — in Cowork or in Claude Code. Sources: Claude Academy, Introduction to Claude Cowork › Plugins, Validating skills for plugins, Share what you build; tutorial How to customize plugins in Cowork; Claude Code in action › Plugins; read 2026-11-23.

- **Shape**, one of two: an end-to-end process (every piece of one job), or a team's most-used skills. About 3–4 skills plus their connectors is the size worth sharing.
- **Contents list** — each skill (built to the Mode 4 skill standard), subagent (Custom subagent format), hook (Hook spec), MCP config, with one line on what it adds.
- **Layout** (Claude Code): `.claude-plugin/plugin.json` (only `name` must be present), `skills/`, `agents/`, `hooks/hooks.json`, `.mcp.json`; test with `claude --plugin-dir <path>`, then remove the loose originals so their hooks do not run twice. In Cowork: build or edit with Claude on the plugins page and save; share as a `.plugin` file, a GitHub marketplace, or admin distribution.
- **Lifecycle** — one owner; a name specific enough not to collide ("sales-renewal-prep", not "sales"); the skill evals run before every publish; a review date.
- **Prerequisites** — the settings, connectors and plan the plugin depends on (code execution and file creation on for skills; a plugin cannot grant a connector the user lacks), and a warning that its hooks fire on every matching tool call, stacked with the user's own.

Deployment Test: install from the package on a clean setup and run one should-fire request per skill.

## Tag channel kit

Selected when the work lives in a Slack channel with Claude Tag. Verify first that the user has Tag; without it the kit is a reroute question. Sources: Claude Academy, Introduction to Claude Tag (lessons 2–10); tutorial Best practices using Claude Tag; read 2026-11-23 (Tag is beta).

The kit holds only the pieces the request uses:
- **Placement** — DM for work only the user sees, a private channel for a group (its member list is the access list), a public channel as the default when more than one fits; one job per channel.
- **Channel instructions** (pasted at Configure): channel purpose, when to reply without being tagged, tone and length, sources, where to file results. Instructions guide; a never-event takes a setting or access control. New rules are trialled as "remember for this channel …" and promoted once proven; changes apply to new threads only.
- **Untagged-reply line**: "remember for this channel: reply without a tag to [message type]; skip [message type]".
- **Request template** — Goal (what and why) · Focus (threads, docs, tools) · Output (format, sources to link) · Verification (how to verify it). A big task asks for an outline first; each top-level message is one task; steering is a reply, never an edit.
- **Routine** — what to read or compare, what to look for, what to post, day and time, format, and the quiet-day rule (nothing to report → post nothing); the first post is a draft refined in its thread.
- **Standing responsibility** — goal, what Claude owns, which decisions come back to the user, review cadence; trust widens one task type at a time.

Deployment Test: a fresh thread with one request the instructions must shape and one they must leave alone.
