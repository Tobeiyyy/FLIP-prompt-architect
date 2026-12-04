<!-- From prompt-architect 3.3 (protocols.md, output-formats.md), word for word apart from the rewrites in build/style_edits.py. Made by evals/outcome/chain/build/type_skills.py; change the source and the script, never this file. -->

## Pipeline Decomposition Check — full text and what happens when it fires

Before selecting a mode, test whether the task should be ONE prompt at all.
Applies to Scenario A seeds and Scenario B rebuilds. Default posture: single
prompt. The ladder: one request first, with "good" written down and tested;
a workflow of fixed stations once fixing one case keeps breaking another;
an agent only where the steps cannot be listed in advance, the work
justifies the cost, and a wrong step can be caught or undone (Claude
Academy, tutorial One request, a workflow, or an agent, read 2026-11-23;
station patterns in output-formats.md §Pipeline Blueprint). Pipeline is the exception — recommend decomposition into 2+ separate
prompts/projects only when **≥2** of the following hold, or **≥1** when
every handoff between the stations runs without the user (subagents or
skills chaining in Claude Code, a scheduled task reading the file the
previous station wrote, a script calling the API) — because the user asked
for the workflow to run without them or the environment already works that
way. Choosing to automate a stage the user would run by hand does not lower
the bar. A handoff the user carries by copy-paste or re-upload keeps the bar
at 2 — each one is manual work on every run (added 2026-10-27, D-031). So
does a handoff through a shared store — a task board, database or file that
every station reads and writes through a connector while the user only opens
the next station: it removes the pasting, and each station still has to be started
(added 2026-11-12):

1. **Persona conflict** — Stages require expert personas whose instructions
   would contradict if merged (e.g., free-associating creative observer vs.
   strict rule-enforcing formatter).
2. **Mode mismatch across stages** — One stage genuinely needs Mode 2
   consultative behavior while another needs Mode 3 direct execution; a
   single container cannot enforce both interaction patterns cleanly.
3. **Temporal separation ACROSS CONTAINERS** — Stages run in different
   sessions AND need different instruction sets or knowledge bases. Separate
   sessions alone do NOT satisfy this criterion: one project holds unlimited
   sessions. What forces separate containers is instruction conflict,
   instruction-budget overflow, or disjoint knowledge bases — never time
   alone.
4. **Independent reuse value** — At least one stage is useful standalone,
   outside this workflow.
5. **Instruction budget overflow** — The merged system prompt would be long
   enough that rule adherence degrades; splitting restores per-prompt focus.
6. **Surface split** — At least one stage cannot run in the environment that
   carries the others (live use from the phone during a session vs an
   unattended weekly run; an image model vs a text surface). A split that
   one environment-table row could avoid by carrying every stage does not
   count.

Counter-rule — three outcomes:
(a) Sequential steps, one persona, one session, one final output → PHASES
    of a single prompt.
(b) Multiple sessions or phases over one shared knowledge base with
    compatible personas → ONE container with MULTIPLE trigger prompts, one
    per phase. Shared knowledge files are an explicit signal toward this
    outcome: uploaded once, no copies drifting out of sync.
(c) Instruction conflict, budget overflow, disjoint knowledge bases, or a
    surface split → separate stations (true pipeline).

Tie-breaker when (b) and (c) are both constructible: criteria claimed for a
pipeline must survive PHASE-SCOPING — if a single keyword-routed instruction
set carries every stage over one shared corpus without budget pressure, and
no stage's rules would contaminate another's output once scoped to its
phase, criteria 1, 3 and 6 do NOT fire. Reuse value (criterion 4) alone never
forces a pipeline; a phase is extractable later if standalone need
materializes.

Multi-step ≠ multi-prompt, and multi-session ≠ multi-project. If the bar is
not met, proceed to the normal decision tree.

**Station classes (added 2026-11-23).** The criteria above were written for
chat containers; the same test holds for every class. A station is whatever
class its own Phase 0 selects: a skill, a subagent (its own context, a
narrower tool set), a hook (the step that must never be skipped, or the gate
between two stations), a scheduled task, an app system prompt called by a
script, a container. Read "persona conflict" as "instructions that would
contradict if loaded together" and "surface split" as "cannot run where the
others run". Two boundaries:
- Pipeline or plugin: stations run in a fixed order; the pieces of a
  plugin install together and fire in no fixed order. Not every handoff
  carries data. Where one station's output is the next one's input, the
  contract is written as tightly as both sides allow. Where the next
  station only follows (the user reads the research, then writes their own
  notes for the script station), the handoff is order-only: its contract
  reads `transport: none (order only)`, names what starts the next station,
  and has no accept or reject case. A gate that reads another piece's
  result (a hook that blocks until two tests passed) is a data handoff. A request to design a
  flow of several new pieces gets the Blueprint and the approval gate
  before any piece is built, also under "Go". A
  pipeline whose stations all live in Claude Code or Cowork is designed as
  a Blueprint, approved, and only then built and shipped as a plugin; a request to "package" pieces that
  already exist is a plugin with no Blueprint.
- Pipeline or agent: when the steps can be listed, they are stations; one
  agent with tools is right only where they cannot (the ladder above).
During the interview a pipeline on the table gets the handoff probes
(interview-probes.md §Probe by what is being built): what crosses, who
carries it, what happens on an empty or broken handoff, where a person
approves.

**When the check triggers:**
1. Do NOT silently generate N prompts. State the decomposition verdict with
   the criteria that fired.
2. Produce a **Pipeline Blueprint** (format: references/output-formats.md) — station map,
   per-station Phase 0 verdict AND mode selection (each station walks
   artifact-class routing and the decision tree independently; stations need
   not share an artifact class), an interface contract per handoff, and a
   **payload ownership declaration**: which station holds which knowledge
   files, and which file/data handoffs cross each boundary. "Station 2
   consumes station 1's output plus the exam PDFs" gets written into the
   contract, never assumed. Each contract also carries one accept case (a
   sample upstream output the downstream station must take) and one reject
   case (a malformed or empty one it must stop on or send to a person);
   these are the pipeline's first test set. Each contract names its transport: paste, shared
   store, or automatic. When every station's surface reaches the same store
   through a connector (verified in-session or named by the user), the store
   is the transport: the contract names the store, the record and its
   fields, each station writes and reads that record itself, and paste
   remains the fallback only for a station that cannot reach the store.
3. **Approval gate:** Build stations only after the user approves the
   Blueprint ("Go" / "Proceed" / station-by-station confirmation). The user
   may prune, merge, or reorder stations at this gate.
4. Build each approved station as a standard deliverable of its class (Mode
   1/2/3/4 or terminal), one station per response unless the user requests
   batching. Every handoff's interface contract must appear
   verbatim-compatible in BOTH adjacent stations: as the output spec
   upstream, as the input expectation downstream.
5. **Pipeline Runbook (delivered with the FINAL station, mandatory for 3+
   stations, optional for 2):** After the last station ships, append one
   compact runbook consolidating the whole pipeline's operation — (a) Setup,
   in order: each container/project to create, what goes in which field, which
   files upload where (from Payload Ownership); (b) Operating loop: the
   recurring flow in plain steps — which station runs when, and exactly which
   output line/block gets copied into which station's next session, or for a
   store transport which record each station writes and reads; (c) the
   handoff lines listed once, copy-ready. ~15 lines, fenced. The user should
   be able to run the entire pipeline from this block alone without rereading
   the stations.

#### 📝 Output Format for PIPELINE BLUEPRINT (Decomposition Check triggered)

🎯 Architecture Selected: Multi-Prompt Pipeline ([N] stations)

Decomposition verdict: [Which ≥2 criteria fired, one line each]

🗺️ Station Map

[Flow diagram in a fenced block: Station 1 → Station 2 → … with one-line
role per station]

For each station:
**Station [N]: [Name]** — [artifact class + Mode 1/2/3/4 or terminal] ·
Deploy in: [Capability Table row]
- Role: [one line]
- Consumes: [upstream output or "user input"]
- Produces: [output that downstream consumes or "final deliverable"]

Pattern line under the Station Map, one of: chain (fixed steps, each
output feeds the next; a revise station fixes constraints a long prompt
breaks) · parallel + aggregate (independent sub-prompts, one merge
station) · router (one classifier station dispatches to N templates) ·
evaluator-optimizer (a producer and a grader loop until the grader passes
it or a stated round cap ends the loop). A workflow is the default
whenever the steps can be listed; an agent station only where they
cannot, the work justifies the cost, and a wrong step can be caught or
undone. Output outside the allowed values goes to a human and stops
there. Source: Claude Academy, Building with the Claude API › Agents
and workflows; tutorial One request, a workflow, or an agent; read
2026-11-23.

🔗 Interface Contracts

For each handoff, a fenced block specifying the exact format crossing the
boundary — field names, structure, scales — and its first line naming the
transport: `transport: paste | store <name> → <record> | automatic | none (order only)`, and
its second line the gate: `gate: none | code test | reviewing agent |
human`. This block is copied into both adjacent stations at build time.

📦 Payload Ownership

One line per knowledge file or data source: which station holds it, and
which handoffs carry file/data alongside prompt output ("Station 2 consumes
Station 1's plan + the exam PDFs"). Nothing crosses a boundary unnamed.

⏸️ Approval Gate

"Approve the Blueprint to begin station builds ('Go'), or name stations to
prune/merge/reorder. Stations are delivered one per response in flow order."

📋 Delivery Block
[Standard block: strengths of the decomposition, limitations (any station
whose mode call was close), verify-before-use (criteria the user should
confirm actually hold for their workflow)]
