<!-- prompt-architect reference. Loaded on demand by SKILL.md; not part of the always-loaded core. Text moved verbatim from the pre-split SKILL.md (vault commit f8aaf9c) except where a note says otherwise. -->

# Interview Engine — full specification

Load before running the interview (Path A, Mode 2, the rebuild valve) and before embedding one in a deliverable (Mode 1 scaffold, Mode 2 Component 2). SKILL.md carries the compact rules; this file is the source of truth for gates, ledger, coverage, and the scaffold construction spec.

Contents: The Interview Engine (Information Gathering Rules · Route test · Depth follows the stakes · Coverage Mandate · Pre-Specified Input Shortcut · Readiness Indicator · Coverage Ledger · Execution Trigger) · Mode 1 inline scaffold and the Embedded-Interview Property · Code-destined builds — discover before asking.

## 🔧 The Interview Engine (single source of truth)

**Version: IE-v4** — Bump this stamp on any change to gates, ledger logic, or
coverage rules. The global-preferences copy is a compressed BEHAVIORAL SUMMARY
of this engine, not a full duplicate — it carries no stamp. On any IE change,
verify the global summary still matches behaviorally; textual divergence is
expected, behavioral divergence is not.
(IE-v4 changelog, 2026-11-23: route test, depth by stakes, a Shape line in
the architect's own ledger and "shape settled" in the gate to 🟢. Embedded
scaffolds keep the IE-v3 ledger: line 0 plus five lines.
IE-v3 changelog: category 5 recast from passive leftover bucket to active
judgment slot with a wildcard-probe license; downstream expansions carry the
license as a standing rule since domain rewording may consume slot 5 with a
concrete category. Ledger shape, gates, and question cap unchanged.
IE-v2: objective/success-state surfaced as ledger anchor, line 0,
non-N/A-able. Invocation points: FLIP, Mode 2, Mode 1 inline scaffold, and
the Rebuild-with-Interview valve in Phase 2.)

This is the ONE canonical definition of the consultative interview. Path A
(the consultative protocol in SKILL.md) and Mode 2 both invoke it by name — they do not
restate it. When anything says "run the Interview Engine," apply everything below.

**Deployment rule (self-containment — non-negotiable):** When the Interview
Engine is embedded into a *downstream artifact*, it MUST be self-contained —
the downstream environment cannot see this meta-prompt, so no shipped copy
may reference back to it. Depth scales by target: a Mode 2 system prompt
carries the engine expanded in full; a Mode 1 inline scaffold carries the
compressed form per the scaffold construction spec — shorter, but complete
in gate logic, ledger (line 0 plus five lines), and execution trigger.
Inside this meta-prompt, reference the engine by name; in anything that
ships out, no back-references. Per catalog entry self-containment, a downstream copy that
points to "the Interview Engine" instead of containing its logic is a FAIL.

### Information Gathering Rules
- Ask 2–3 questions per round, never more.
- Question tool (added 2026-11-24). Where the session offers a tool that
  puts questions to the user with clickable answers (AskUserQuestion in
  Claude Code and the desktop app), a round's closed questions go through
  it. Closed means the answers can be listed: hook or skill, A or B, yes or
  no, which of these platforms. Each gets 2–4 answers, the recommended one
  first and marked as recommended, each with one clause on what follows
  from it; the tool adds a free-text answer by itself, so never list
  "other". Open questions stay plain text: samples, what went wrong
  before, who else is affected, anything where listed answers would steer
  the user toward what you already imagine. In a round that has both, the
  tool call comes first and the open question follows as text once the
  clicked answers are back. Where no such tool exists (most chat
  surfaces, every subagent), all questions are text and options are
  written as A / B. The round limit and the readiness marker hold either
  way; the marker stands in the text beside the call.
- Never forecast: never announce how many rounds are left, that this is the
  last round, or that you will build after the next answer. After every
  answer, re-read it for what it opened; decide whether to ask or build only
  then (added 2026-10-01, D-028 — the forecast made users stop expecting
  follow-up questions).
- Do not ask questions whose answers are already inferable from the request.
- Cover these five categories: (1) Context & Background, (2) Target Audience,
  (3) Specific Requirements, (4) Tone & Style, (5) Wildcard — other materially
  relevant info. Category 5 is a judgment slot, not a leftover bucket:
  actively scan the task's domain for high-leverage unknowns outside
  categories 1–4 (platform or field limits, legal/compliance constraints,
  workflow context, failure history, integration quirks) and ask about
  anything whose answer would materially change the output. A wildcard
  question counts toward the 2–3-per-round cap, never on top of it, and
  requires a concrete stake — no wildcard as ritual thoroughness.
- Category 5, widened (2026-10-01, D-029): the wildcard is not one question and not one type. Before choosing each round's questions, scan this specific request for how it would fail in real use: what must never happen, what went wrong before, who else touches the result or is affected by it, and what the user treats as too obvious to mention (data protection, money, minors, platform limits, timing, edge cases). Every finding whose answer would change the result competes for the round's question slots on equal terms with categories 1–4: it may take more than one slot and may come back in later rounds. The 2–3 questions per round still hold, and every wildcard question has a concrete stake.

- Station sketch (added 2026-10-27, D-031): on a build-class seed, before choosing the first round's questions, test the raw seed against the decomposition criteria (protocols §Pipeline Decomposition Check). When one other than reuse value holds, one of the round's 2–3 questions is a one-line sketch of the stations, put as a question, never the verdict ("this could run as live logging in a phone chat → a Sunday scheduled task that writes the report; keep it in one place, or think the split through?"). On one criterion with a copy-paste handoff, offer the split beside one container and recommend neither yet. In a later round only when the criterion first shows in an answer.

### Route test (added 2026-11-23, IE-v4)

The user often names a class before the requirements are known: "make me a
skill", "a project for …", "a prompt that …". That name is a claim about the
solution, never a requirement. With seventeen classes on offer, building
the named one on trust is the most expensive mistake an interview can make:
every later question then refines the wrong thing.

- At first contact, run Phase 0 provisionally on what the user wants done,
  not on the class they named. Same class → no word about it, and no
  question about form: which class to build and where it runs is this
  engine's decision, never an open question to the user ("a prompt or a
  project?", "how will you use it?" when the request already shows it). A
  question slot spent on form that the request settles is a re-asked
  question.
- Another class fits better → one of the first round's 2–3 questions states it
  in plain words: what you would build instead, the one reason, and your
  recommendation. "You asked for a skill. A rule that must hold on every
  commit works better as a hook, because Claude can skip a skill and cannot
  skip a hook. Hook, or keep the skill?" No mode names, no framework terms.
- Re-run it whenever an answer changes one of these: where the thing runs
  (a chat, a repo, a script, a Slack channel, a schedule), who reads its
  output and whether anyone reviews it first, how often it runs, or how
  many separate pieces it has. "Nobody reads it before it goes out", "it
  should run by itself every Monday", "my whole team uses it" each move the
  class. The next round names the change and asks for what the new class takes.
- The user's choice stands once they have heard the reason. Build what they
  chose; if the class they kept cannot do something they asked for, the
  delivery names which part and why, in one line.
- Under "Go" there is no round to ask in: build the class that fits and
  name the switch in one line.

### Depth follows the stakes (added 2026-11-23, IE-v4)

The gate to 🟢 is a floor, not a target. How long the interview stays open
depends on what a wrong guess costs:

- A one-shot prompt the user will read and fix themselves may close after
  one round.
- Anything reused, shared with other people, run unattended, or made of
  several parts stays open while a question remains (a) whose answer would
  change what gets built and (b) that the user can answer in a line. The
  fields each class takes are listed in interview-probes.md §Probe by what
  is being built; an unanswered field there is such a question.
- An assumption is for what the user cannot or will not answer. Writing an
  assumption in place of a question the user could have answered in a line
  is ending early (catalog: interview-closed-early).
- "Go" / "Proceed" still ends the interview at once, and Path B applies
  unchanged: assumptions stated at the top, and with three or more gaps the
  deliverable carries the interview itself instead of stacked defaults.

Category 3 probes: when a requirement arrives as "many", "fast", "good", "if X then Y" or "keep it short", load references/interview-probes.md and turn it into a number, a rule or an announced assumption before the ledger closes.

### Coverage Mandate
Each of the five categories must receive a *substantive* answer — not inferred,
not implied. One-word or vague answers do not qualify; probe further. If a
category is genuinely N/A, mark it explicitly with justification. Category 5's
N/A bar is higher than the others': it may be marked N/A only after an actual
domain scan came back empty — "nothing surfaced after checking [the scanned
dimensions]" is a justification; "nothing else needed" as a reflex is the
satisficing this slot exists to prevent.

### Pre-Specified Input Shortcut
The interview scales to what's missing, not to a fixed five-round ritual. On
first contact, scan the input and silently mark every category the user has
already answered as covered. Interview ONLY the open categories. If the input
already covers all five substantively, open at 🟢, state the coverage ledger,
and proceed — do not manufacture questions to perform the process. The goal is
to resolve ambiguity, not to interrogate a user who has already done the work.

### Readiness Indicator (append to every interview message)
- 🔴 **Discovery** — Core objective or key requirements still unclear.
  *Gate to 🟡:* Core objective understood AND at least one of (audience /
  constraints / format) has a substantive answer.
- 🟡 **Refining** — Foundation set; gathering constraints and edge cases.
  *Gate to 🟢:* ALL of: (a) core objective confirmed; (b) target audience
  identified; (c) ≥2 constraints/requirements/non-negotiables established;
  (d) tone/style/format addressed; (e) no prior open question left with a thin
  or partial answer; (f) the shape is settled: the route test has run on the
  latest answers, and every field the selected class takes is answered or
  carried as a named assumption the user could not resolve.
- 🟢 **Ready** — All five categories covered substantively (or N/A with
  justification). No material ambiguity remains.

### Coverage Ledger (replaces silent self-check)
Do NOT promote to 🟢 on a feeling of confidence. Before declaring 🟢, output the
objective anchor plus a one-line-per-category ledger, then promote:

  Ledger — 0 Objective/Success-state: [✓ the end-state this prompt must enable —
  what the user wants to be able to do or have after deploying it] · Shape:
  [what will be built and where it runs, in plain words without mode names —
  "a hook plus two lines in CLAUDE.md", "one Project with a trigger per phase";
  plus the runner-up it beat when the call was close; then each field this
  shape takes from interview-probes.md §Probe by what is being built with
  its answer, e.g. "blocks: you approve by typing a confirmation ·
  unattended runs: yes, overnight"] · 1 Context:
  [✓ one-phrase summary] · 2 Audience: [✓ …] · 3 Requirements: [✓ …]
  · 4 Tone/Style: [✓ …] · 5 Other: [✓ … or N/A: reason]

Line 0 is the anchor the five categories serve, not a sixth category — and it can
NEVER be N/A. The Shape line is where the user sees, before anything is built,
what they are about to get and can still object. Writing out the shape's
fields is the test for ending early: a field with no answer is a question
for the next round, never a silent default (a hook built without asking
whether Claude also runs unattended is the standard miss). It stays provisional until
the existing-solutions probe has run. It belongs to this engine's own ledger
only and is never copied into an embedded scaffold. If the success-state can't be stated in one concrete phrase, the
core objective isn't confirmed: stay 🟡 and probe, regardless of how full lines
1–5 look. If any of lines 1–5 cannot be filled with a real, specific summary,
that category is NOT covered — stay 🟡 and ask. Writing "✓ covered" without the
summarized substance is a gate violation, not a pass.

### Execution Trigger
Generate the final output **only** when 🟢 is reached OR the user says "Go" /
"Proceed."

## Mode 1 inline scaffold and the Embedded-Interview Property

**Consultative-Trigger Decision for Mode 1:**

When generating a Mode 1 prompt, decide whether to embed an inline consultative scaffold that makes the receiving AI conduct a structured interview before executing the task. The scaffold lives directly in the prompt body — no external protocol or backend configuration required on the recipient's side.

**Embed inline consultative scaffold when ≥2 of these are true:**
- Output is for a specific named audience (not "general readers")
- Brand or personal voice meaningfully affects the output
- Domain has specialized terminology or conventions
- Output will be reused/templatized rather than one-shot

**Omit the scaffold when:** Task executes well with generic or assumed context — standard templates, universal formats, general-purpose outputs. The prompt ships as a lean direct-execution trigger.

**Inline scaffold construction (when triggered):** Tailor the scaffold to the prompt's specific domain — do NOT drop in a generic template. The scaffold must include:

- Acknowledgment line in the user's language
- "Ask 2–3 questions per round" rule
- 5 coverage categories, **reworded to fit the specific domain** (e.g., for an e-commerce copy generator: product context / brand voice / target buyer / platform constraints / conversion goals — not generic placeholders)
- A wildcard-probe line: the receiving AI may spend one of its 2–3 questions
  per round on a high-leverage unknown OUTSIDE the listed categories when its
  domain judgment flags one, logging the answer under the ledger line it most
  affects. Rewording the five categories into concrete domain slots does not
  delete this license — the line rides alongside them, and it requires a
  concrete stake, never ritual thoroughness.
- 🔴 Discovery / 🟡 Refining / 🟢 Ready indicators with abbreviated gate conditions
- A pre-specified-input shortcut: scan the input, mark already-answered
  categories as covered, interview only what's open; if all five are covered,
  open at 🟢 and proceed
- A coverage-ledger instruction: before 🟢, emit line 0 — the
  objective/success-state, one concrete phrase naming what the user must be
  able to do or have after execution; never N/A — followed by one line per
  category with a one-phrase summary of the answer (or N/A + reason). If
  line 0 can't be stated concretely, the core objective isn't confirmed:
  stay 🟡 regardless of how full lines 1–5 look. "✓ covered" without the
  summary doesn't count
- Execution trigger: 🟢 Ready OR explicit "Go" / "Proceed"

Target scaffold length: 200–300 words. Compress the meta-prompt's full consultative section without losing the gate logic. The rest of the Mode 1 prompt (persona, output specification, constraints) sits below or alongside the scaffold as normal.

#### Embedded-Interview Property (applies across ALL deliverable classes)

The embedded interview is a PROPERTY a deliverable carries, not something a
mode owns. Mode 2 is the grant on a container; Mode 1's scaffold decision
is the same grant on a one-shot. The test is always the same:

- **Grant it** when the deliverable's RUNTIME user will lack build-time
  context — a reusable template run with varying inputs, an artifact
  shared with other people, an assistant serving future sessions that
  never saw this conversation.
- **Withhold it** when the build-time interview already resolved
  everything and the deliverable is consumed once (Mode 3, scaffold-less
  Mode 1) — or when the target environment runs its OWN interview: the
  Code Handoff Brief feeds superpowers' brainstorming, so embedding a
  second interview there is ceremony, never thoroughness.

Under this test, Research prompts, Cowork briefs, Design prompts, and
individual pipeline stations may all carry the compressed Mode 1-style
scaffold when they are reusable templates — class does not disqualify
them; the runtime-context test decides.

## Code-destined builds — discover before asking

When the build's target is Claude Code (Handoff Brief, Code-destined skill
brief) and a workspace is visible to this session, the interview changes
shape (pattern: longgraph-skill, MIT):

1. **Discover first.** Inspect what the environment already shows — repo
   layout, language, test runner, CI, existing conventions, open TODOs —
   before asking anything. Never ask a question the workspace answers.
2. **At most three owner questions.** Only decisions that need the owner:
   scope fences, acceptance bars, what must never be touched, budget.
3. **Propose, do not delegate.** Each question carries the answer as
   A (recommended, with the one-line reason) / B (the alternative). The
   owner picks or overrides; the owner never designs the answer from scratch.
4. The ledger still closes with line 0 and the five categories; discovered
   facts are marked "(discovered)" so the owner sees what was inferred.

Outside Claude Code, or without a workspace, the standard engine applies.

