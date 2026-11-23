<!-- prompt-architect reference. Loaded when an interview reaches category 3 (Specific Requirements) or when any answer carries a vague quantifier, a subjective adjective, an unanchored comparative, a missing bound, or an if without an else. Probe table adapted from PromptKit's input-clarity-gate (Microsoft, MIT); wording is this framework's own. -->

# Interview probes — turning a vague requirement into a countable one

The Interview Engine's category 3 collects requirements. A requirement
stated as "fast", "many users", "good error handling" or "if X then Y"
is not yet a requirement; it is a placeholder the deliverable would have
to guess at. These probes convert it before the ledger closes.

Probes count toward the 2–3-questions-per-round cap; they are never
extra. A probe cites the phrase it targets, says in half a sentence what
goes wrong if it stays vague, and offers concrete options. One probe per
phrase, one round; if the answer stays vague ("keep it flexible"), record
it as an announced assumption in the deliverable instead of asking again.

## Always probe (when the phrase sits in a requirement, a success criterion or a constraint)

| Pattern | The user says | Probe |
|---|---|---|
| Vague quantifier | "handle many concurrent users", "a few examples" | "How many — 100, 1,000, 10,000+?" / "Exactly how many examples per answer?" |
| Subjective adjective | "good error handling", "a clean layout", "professional tone" | "Which behaviour makes it good here — catch-and-log, retry, structured error? / Which three things would make it look wrong?" |
| Unanchored comparative | "faster than now", "better than the old prompt" | "What is the current number, and what target counts as done?" |
| Conditional without an else | "if the user is logged in, show the dashboard" | "And when they are not — redirect, public view, error?" |
| Missing bound | "keep it short", "recent posts", "limit the size" | "Short as in how many words or lines? / Recent as in the last 7 days, 30, the current season?" |

## Probe when the phrase is the main description of the task

| Pattern | The user says | Probe |
|---|---|---|
| Open-ended enumeration | "formats like PDF, Word, etc." | "Is that the full list, or should it accept anything of that kind?" |
| Hedge or weak modal | "maybe add caching", "it could also summarise" | "Firm requirement or nice-to-have? Under what condition does it apply?" |
| Passive without actor | "errors should be handled", "the draft gets reviewed" | "By whom or what — the assistant, a human step, another tool?" |
| Missing output specification | "generate a report", "give me an overview" | "Which sections, in what order, and what format — table, prose, file?" |
| Implicit context dependency | "follow the usual conventions", "like we always do" | "Which conventions — is there a file or an example I can anchor to?" |

## Probe when building a persistent assistant (Mode 2/3, skill, agent) — categories 1, 4 and 5

Each probe below closes a gap the model would otherwise fill from its own training defaults (Claude Academy, AI capabilities and limitations › Knowledge, Working memory; AI Fluency › Description; AI Fluency for creative work › Roles, read 2026-11-23).

| Gap | Fires when | Probe |
|---|---|---|
| Outsider default | the domain has local or niche norms | "What does someone new to this get wrong — the one 'normal' a stranger would assume?" |
| Collaboration stance | the assistant gives feedback, advice or reviews | "Should it challenge you or support you, and how much detail — when your idea looks weak, push back or go along?" (feeds craft rule 17) |
| Durable vs volatile facts | the user lists facts the assistant must know | "Which of these hold for months, and which change weekly?" — volatile ones go into the trigger or a looked-up source, never the system prompt |
| Audience and disclosure | the output reaches other people in the user's name | "Does the text go out as yours, and should anyone know AI helped?" |

## Probe by what is being built (added 2026-11-23, IE-v4)

Each class takes a few answers that requests rarely carry and that the five
categories do not ask for by name. When the shape is one of these, the
fields below are open questions until answered (Interview Engine, Depth
follows the stakes). Skip a field the request or the workspace already
answers. They count inside the 2–3 questions per round.

| Being built | Ask, in the user's words |
|---|---|
| Persistent assistant (Project, Gem, GPT) | What stays the same in every session, and what changes each time? Which files should it always have? |
| Skill | When must it stay quiet although the topic matches? Have you done this by hand at least a few times? Where does it run (chat, Claude Code, Cowork)? |
| Rules for a repo (CLAUDE.md) | Which mistake did Claude make more than once? Which commands, and what does a healthy run look like? Just for you or for the team? |
| A rule that must never be skipped (hook) | Which exact action, at which moment (before it happens, after, at the end)? When it blocks: who can approve, and how? Does this also run unattended? |
| Subagent | What must come back to the main chat, in what form? Which tools must it not have? |
| Prompt inside a script or bot | Where does the text appear (SMS, e-mail, a UI field) and what renders there? Does anyone read it before it goes out? What must never appear in it? What changes per call? |
| MCP server | For each thing it should do: does Claude decide to use it, does the app load it, or do you start it? Local or remote? Which paths or data are off limits? |
| Plugin | Which pieces, and what does each add? Who updates it? Who installs it, and with which plan and connectors? |
| Claude in a Slack channel (Tag) | Which channel, and who is in it? When should it answer without being tagged? Which decisions stay with a person? |
| Scheduled or unattended run | How often? What happens on a day with nothing to report? What may it do without asking (send, move, remove, post)? |
| Test set (eval pack) | What does one wrong output cost you? Where are real past inputs? Who or what decides whether free text is right? |
| Pipeline (handoff probes) | What exactly crosses from each step to the next, and who carries it? What happens when a step returns nothing or something broken? Which step's output do you approve before it goes on? Which steps should run without you? |

A field the user cannot answer ("no idea what it costs") becomes a named
assumption with the safe default; a field nobody asked about is not an
assumption, it is a skipped question.

## Rules

1. Do not probe words in background or nice-to-have context; probe what the deliverable will enforce.
2. Batch: at most three probes in a round, ordered by how much of the output they change; the rest wait for the next round or become announced assumptions.
3. Phrase as "to get this right" and offer options; never "your input is vague".
4. When the user already gave a number, a list or an anchor, confirm it in the ledger line and move on. A probe on an answered phrase is the failure this file exists to prevent.
5. An answered probe lands in the ledger line for category 3 as the number or rule it produced, not as the original adjective.
