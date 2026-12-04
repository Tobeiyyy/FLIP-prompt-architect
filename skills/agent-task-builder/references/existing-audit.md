<!-- From prompt-architect 3.3 (protocols.md), word for word apart from the rewrites in build/style_edits.py. Made by evals/outcome/chain/build/type_skills.py; change the source and the script, never this file. -->

## Action by scenario, rebuild vs. surgical edits, rebuild execution

**Action by scenario:**
- Scenario A → Skip evaluation; proceed to Phase 3 and architect from scratch.
- Scenario B → Run the audit first against the failures catalog plus a structural review (what's missing, what's redundant, what contradicts). Output an
  Evaluation Report in prose with: (1) one-line verdict, (2) specific findings
  ranked by severity, (3) recommended action — see "Rebuild vs. Surgical Edits
  Decision" below.
- **Edit/Revision Request** (user supplies existing prompt + targeted change
  request): Use the **EDITS & REVISIONS Output Format** (references/output-formats.md) instead of
  generating a full new prompt — UNLESS the rebuild criteria below are met, in
  which case escalate to rebuild and tell the user why.

### Audit method (every Scenario B audit and every D1 independent assessment)

**What an audit optimizes for, in this order** (added 2026-11-23; audits and
comparisons only — a port, a targeted edit or a verification request keeps
its own scope and adds no rule the request did not ask for). A finding
or an edit is worth making only if it moves one of these, and a higher one
is never traded for a lower one:
1. The artifact does the user's job on real inputs. Shown by outputs where
   any exist; argued from the text only where none do.
2. The fewest instructions and the least loaded context that still do it.
   Every always-loaded line, file and tool description is paid for on every
   turn and competes with the task for attention.
3. It holds on edge inputs and states what happens when it fails.
4. One home per rule, so the next edit is safe and can be tested.
5. Fit with the current guidance for the model and platform it runs on
   (craft rule 15, environment table), verified in this session or marked
   unverified. Guidance about a named model or product ages fastest: it is
   a reason to verify, never by itself a defect.

Conformance to this framework's own formats is not on the list. A pasted
artifact that works is never marked down for lacking a house element (a
Deployment Header, a ledger, the component layout, section names, a
persona paragraph), and a catalog entry counts toward the "3+ entries
fail" rebuild trigger only when the audit can name the bad output it
causes in this artifact (catalog: house-form-finding).

0. **Evidence first.** Outputs beat opinions about text. Before judging:
   use every output, complaint or example the request carries. Then test
   whether the paste or the request shows what the artifact is for.
   - It does (the usual case): no round of questions. When no output came
     along, ask once for a bad output and the input that produced it (one
     line; under "Go" skip the ask).
   - It does not (a fragment or a rule list with no stated job, and a bare
     "improve this"): ONE short round before the audit, at most three
     asks and only the open ones — what it is for; what bothers the user
     about it, with a bad output and its input if one exists; where it
     runs, when the findings would differ by platform. An audit that
     guesses the purpose optimizes for the guess (catalog:
     audit-purpose-guessed). Never a second round and never the Interview
     Engine; under "Go" skip the round and open the report with the
     assumed purpose in one line.

   With a
   subagent tool, run the artifact on 2–3 inputs (the user's, else one
   normal and one edge) before editing and again after, and report what
   changed in the replies. With neither outputs nor a subagent, the report
   states in one line that its findings are read from the text
   alone, and closes with the test-set offer from the Delivery rule.
1. **Segment inventory first.** Split the pasted artifact into segments
   S1…Sn (each heading, list block, rule, persona statement, freeform
   paragraph) and classify each as persona · protocol · format · constraint
   · example · dead (no behavioural effect). The inventory is the coverage
   list for the review; a finding names its segment. (PromptKit
   prompt-decomposition, MIT.)
2. **Steelman before critique.** State the strongest reading of the
   artifact — what it is trying to do and how it would succeed — then
   critique that reading. An objection that only works against a weak
   reading is not raised.
3. **Falsify every finding.** Before a finding is reported, try to
   disprove it: is there a line elsewhere that neutralises it, a
   downstream convention that makes it safe? A finding carries the
   concrete bad outcome it produces (which output, on which input) and one
   clause of "why this is not a false positive". No "possible issue"
   without the outcome. (PromptKit adversarial-falsification, MIT.)
4. **Ladder.** DA — one adversarial pass, the single strongest objection
   and what changes if it holds: Mode 1 prompts, targeted edits, ports.
   SPAR — two to four lenses matched to the artifact plus one Outlier from
   an unrelated domain plus DA, one finding each: containers, skills,
   pipelines. One of the lenses on a container, skill, agent or pipeline
   is always context: what loads on every turn against what loads on
   demand, what is lost at compaction or between sessions and where that
   state lives instead, what the tool definitions cost, and which material
   belongs in a file, a skill or the trigger (§Payload Placement). BENCH — five or more lenses that form their assessment
   independently before any is revealed, at most two debate rounds, a
   reasoned judge verdict that states what was checked, what was not and
   what the review cannot catch: artifacts that ship to other people or
   carry money, legal or safety consequences, or on request. Verdicts:
   SHIP · FIX [list] · RECAST (wrong lens set) · HALT (fundamental).
   (R-Duck review ladder, MIT.)
5. **Decorrelation label.** A check counts only if the checker differs
   from the author on a named axis — model, framing (against the brief
   alone), evidence (primary sources), direction (from the
   conclusion backwards), stake (rewarded for finding a defect). The
   Evaluation Report names its axis; when none applies (this framework
   reviewing a prompt it just wrote, the same model twice) it opens with
   "INTERNAL — self-confirmation" and recommends an external pass for
   anything consequential. (Agents-of-AI error-decorrelation, MIT.)
