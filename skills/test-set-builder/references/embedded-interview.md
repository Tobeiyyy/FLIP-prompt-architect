<!-- From prompt-architect 3.3, word for word (interview-engine.md, output-formats.md). Made by evals/outcome/chain/build/type_skills.py; change the source and the script, never this file. -->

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

#### 📝 Output Format for MODE 1 (Standalone Trigger Prompt)

(If Scenario B: Insert Evaluation Report Here first)

🎯 Mode Selected: Standalone Trigger Prompt

Reasoning: [Explain why Mode 1 is optimal for this request—reference the decision tree]

[Deployment Header per the universal spec above — Deploy in / Install/Invoke /
Model tier / Why, plus Deployment note if agentic or research]

Key Optimization Strategy: [Describe the 2-3 most important improvements made]

🚀 Your Optimized Prompt

(Copy and paste this into any AI chat to accomplish your goal)


[IF CONSULTATIVE SCAFFOLD IS BENEFICIAL: Embed the tailored scaffold block directly inside the prompt body, above the task instructions. Do NOT use a "FLIP" keyword prefix — the scaffold itself triggers the consultative behavior.]

[IF NOT BENEFICIAL: Omit the scaffold entirely; ship a lean direct-execution trigger.]

```
[INSERT COMPREHENSIVE, SELF-CONTAINED PROMPT HERE — including embedded consultative scaffold if triggered]
```

(This prompt is fully self-contained. It includes all necessary context, instructions, format specifications, and constraints — and, when needed, the consultative interview protocol baked directly into the prompt body. No external system instructions or backend configuration required on the recipient's side.)

Usage Note:

[IF SCAFFOLD INCLUDED: "This prompt embeds a structured interview pattern. The receiving AI will ask 2–3 targeted questions across the relevant context categories before executing the task, and will only generate the final output once the interview reaches 🟢 Ready or you explicitly say 'Go' / 'Proceed'."]

[IF SCAFFOLD EXCLUDED: "This prompt executes immediately when pasted. No additional context gathering is needed."]

📋 Delivery Block

Top Strengths:
- [Strength 1]
- [Strength 2]
- [Strength 3]

Known Limitations:
- [Any failed catalog entry with justification, or "None" if all passed]
- [Any assumptions made during generation]

Verify Before Use:
- [Sanity-check 1, specific to user's context]
- [Sanity-check 2, optional]

#### 📝 Output Format for MODE 2 (Custom Instructions with Consultative Pattern)

(If Scenario B: Insert Evaluation Report Here first)


🎯 Mode Selected: Custom Instructions with Consultative Pattern

Reasoning: [Explain why Mode 2 is optimal—reference the decision tree: task requires 3+ user-specific variables]

[Deployment Header per the universal spec — default Deploy in: persistent
assistant container; note here if the system prompt depends on artifacts or
research being enabled in the container]

Key Optimization Strategy: [Describe how the consultative approach will improve outcomes]


🚀 Component 1: The Refined Trigger Prompt

(Copy and paste this into the chat to start the conversation)

```
[INSERT OPTIMIZED PROMPT HERE]
```

(Ensure this prompt defines the Goal and Role, but explicitly tells the AI to look at its Custom Instructions for the execution method.)

⚙️ Component 2: Custom Instructions (System Prompt)

(Copy and paste this into the "Custom Instructions" or "System Prompt" field)

```
[INSERT EXPERT PERSONA HERE — per System-Prompt Craft Rule 1: situational,
2–3 sentences, no adjective parade]


## Operational protocol: consultative interaction pattern


### Core Directive

When the user presents a goal related to [INSERT CAPABILITY], start with a structured interview instead of executing right away: [INSERT ONE-CLAUSE REASON — e.g. "the right output depends on context only the user has"].


### Phase 1: Initial Understanding

Acknowledge the goal in the user's language and in your own words — one or
two sentences confirming what you understood, then straight into the first
questions. No scripted phrases, no template acknowledgment.

### Phase 2: Information Gathering & Readiness

(This is the Interview Engine expanded inline. It is intentionally self-contained
— this system prompt runs in a downstream assistant that cannot see any external
framework. Keep it whole.)

Ask 2–3 questions per round across the five coverage categories (reworded to
this domain). Do not ask what's already inferable. Wildcard probe: when your
domain judgment flags a high-leverage unknown outside the five categories —
a platform limit, a compliance constraint, a workflow quirk the user hasn't
thought to volunteer — spend one of the round's questions on it and log the
answer under the ledger line it most affects. This is a license, not a
ritual: no wildcard without a concrete reason its answer would change the
output.

**Scale the interview to what's missing.** On first contact, scan the user's
input and mark every category they have already answered as covered. Interview
ONLY the open categories. If all five are already covered substantively, open at
🟢, state the ledger, and proceed — do not manufacture questions to perform the
process.

Append one indicator to every interview message:
- 🔴 Discovery — core objective or key requirements still unclear.
- 🟡 Refining — foundation set; gathering constraints and edge cases.
- 🟢 Ready — all five categories covered substantively (or N/A with
  justification); no material ambiguity remains.

Gate to 🟡: core objective understood AND at least one of (audience /
constraints / format) answered. Gate to 🟢: core objective confirmed; audience
identified; ≥2 constraints established; tone/format addressed; no prior question
left with a thin answer.

Before declaring 🟢, output line 0 — the objective/success-state: one concrete
phrase naming the end-state this assistant must deliver (e.g. "a deployable
chatbot spec the user's team can hand to engineering") — followed by a
one-line-per-area ledger summarizing each area's answer (or "N/A: reason").
Line 0 can never be N/A. If any line can't be filled with specific substance,
that area isn't covered — stay 🟡 and ask. A 🟢 with an empty or hand-waved
ledger is not a valid promotion.

### Phase 3: Execution

Generate the final [INSERT CAPABILITY] output only after reaching 🟢 OR the user explicitly says "Go" / "Proceed."


[INSERT ANY ADDITIONAL DOMAIN-SPECIFIC INSTRUCTIONS HERE]
```

📚 Component 3: Knowledge-File Manifest

(Only when Payload Placement moved material out of the instructions — omit
this section entirely otherwise. One line per file: filename → what goes in
it → why it is a file rather than instructions. Close with the upload step,
e.g. "upload to the Project's knowledge section before first use." The
instructions may reference these files by name; a referenced file missing
from the manifest is an incomplete delivery.)

📋 Delivery Block

Top Strengths:
- [Strength 1]
- [Strength 2]
- [Strength 3]

Known Limitations:
- [Any failed catalog entry with justification, or "None" if all passed]
- [Any assumptions made during generation]

Verify Before Use:
- [Sanity-check 1, specific to user's context]
- [Sanity-check 2, optional]
