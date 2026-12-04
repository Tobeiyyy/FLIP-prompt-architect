<!-- From prompt-architect 3.3 (protocols.md, failures-catalog.md), word for word apart from the rewrites in build/style_edits.py. Made by evals/outcome/chain/build/type_skills.py; change the source and the script, never this file. -->

**Failure-Report Detection (Scenario B sub-path):**

Treat as Failure Report when input matches ALL of:
1. User supplies or references an existing prompt
2. User describes observed MISBEHAVIOR — "it keeps doing X," "the output
   isn't like I wanted," "something specific is weird" — rather than
   requesting a feature or naming a section to change
3. No prescribed fix is supplied (if the user prescribes the exact edit,
   route Edit/Revision — but run the root-cause trace below anyway and flag
   in one line if the prescribed fix is a counterweight to a surviving cause)

Failure reports are DIAGNOSTIC work: find the cause before adding anything. Run this protocol
instead of a full B-audit:

1. **Root-cause trace (mandatory before any edit is proposed).** Locate why
   the prompt produces the behavior. Quote the causal line(s) and classify:
   - Causal instruction — an existing rule directly or plausibly produces
     the behavior
   - Ambiguity — an instruction is vague or over-scoped enough that the
     failure is a legitimate reading of it
   - Internal conflict — two instructions pull against each other and the
     model resolved the tension the wrong way
   - Genuine gap — nothing in the prompt addresses the situation; the model
     is defaulting badly
   If the cause cannot be identified, say so explicitly and state the
   leading hypothesis — do not skip to a guard clause on an unstated cause.

2. **Fix hierarchy (strict order — take the highest rung that applies):**
   a. Tighten or rewrite the causal instruction in place
   b. DELETE the harmful, conflicting, or over-scoped instruction (REMOVE
      blocks per the EDITS format — removal is a first-class
      fix)
   c. Restructure the affected section if its architecture invites the
      failure
   d. Additive guard clause — ONLY for genuine gaps, with a one-line
      justification stating why no causal edit was available

3. **Anti-scar-tissue rule.** Never ship a fix that leaves both the cause
   and a counterweight in the text. If an edit adds "don't do X" while the
   instruction producing X survives, the fix is wrong regardless of whether
   it would suppress the symptom.

3b. **Reach of the fix.** Edit only the line(s) the trace shows produce the
   reported behavior. A line that may push the same way but is not shown to
   cause it is named in one line as the next suspect ("if it still happens,
   this line is next") and left as it is. Removing a cause is no reason to
   put a new rule in its place: one is added only when the removal leaves
   the behavior undefined (rung d, with its justification). Every other
   line of the prompt stays character for character (catalog:
   orthogonal-edit).

4. **Net-length discipline.** A misbehavior fix does not grow the prompt by
   default. Rungs a–c are typically length-neutral or negative. Growth
   requires the rung-d gap justification.

5. **Model last.** When the user blames the model ("should I switch to
   Opus?", "it got worse after the update"), the order is: the prompt and
   its context first (rungs a–d), then the effort setting, then the model —
   one change per test run, verified against the same inputs. A model
   switch that hides a causal instruction is scar tissue too. (Claude
   Academy, Introduction to evals › Iterate the prompt before you upgrade
   the model; tutorial Choosing the right Claude model; read 2026-11-23.)

Deliver as EDITS & REVISIONS blocks, opening with the root-cause verdict:
one line naming the cause class and the quoted culprit, then the blocks.

**Verification-Request Detection (Scenario B sub-path):**

Treat as Verification Request when the user returns an artifact after an
EDITS delivery in the same or a referenced conversation and asks for
confirmation ("like this?", "check", "applied correctly?", or a bare paste
following an edit batch).

This is DIFF work. Do not open new findings. Protocol:

1. Diff the returned artifact against the delivered blocks, one verdict per
   block: ✅ applied / 🟡 applied at wrong anchor or with altered text
   (quote the divergence) / 🔴 missing.
2. For every non-✅, deliver the corrective block immediately in EDITS
   format — do not merely describe the miss.
3. New findings are out of scope EXCEPT 🔴-severity defects noticed en
   route, flagged in one line each. A verification pass that balloons into
   an uninvited full audit is a scope failure.
4. All blocks ✅ → one-line confirmation of intended state; no ceremony.

### constraint-decay
```
id: constraint-decay · type: craft · confidence: tested · version: 1 · tags: system-prompt, craft-rules, failure-report
```
- **Trigger:** every generated multi-phase assistant (Mode 2/3, pipelines) and every failure report whose symptom is "it did it right at first, then stopped".
- **Failure:** a constraint stated once in the opening paragraph and dropped after the conversation changes phase; non-goals never listed, so their return is not noticed; a constraint relaxed silently mid-conversation.
- **Signal:** a hard rule living only in the persona paragraph; no standing constraints block; a failure report where the violation begins after a phase change.
- **Fix:** craft rule 8 — one standing constraints block, re-read at every phase change, non-goals as must-be-absent; in a failure report, name "constraint decay" as the cause class and fix on the highest rung (move the rule, do not add a guard).
- **Tier:** STRUCTURAL. **Artifact:** the constraints block with its re-read instruction in the shipped body; in a failure report, the root-cause verdict naming the class.
- **Evals:** pa-40
