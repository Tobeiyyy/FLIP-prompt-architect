<!-- From prompt-architect 3.3 (output-formats.md), word for word apart from the rewrites in build/style_edits.py. Made by evals/outcome/chain/build/type_skills.py; change the source and the script, never this file. -->

#### 📝 Output Format for MODE 4 (Skill)

🎯 Mode Selected: Skill — [generated SKILL.md | skill brief → superpowers
writing-skills]
Reasoning: [why contextual triggering beats a container or a one-shot; which
destination-split branch fired]
[Deployment Header]

**If generated (chat/Cowork-destined, single file):** deliver the complete
SKILL.md in one fenced block —
- YAML frontmatter: name and description (upload limits below). The
  description IS the trigger: Claude reads only the name and description of
  every installed skill and loads the body after one matches, so every rule
  about when to fire or not fire lives here, phrased for a model scanning a
  conversation. A vague description means a permanently dormant skill.
- Body: the procedure itself — steps, conventions, at least one example and
  one counter-example. Self-contained per catalog entry self-containment; may reference files
  bundled inside its own skill folder, nothing outside it.

**Skill standard for every generated SKILL.md** (Anthropic's skill-authoring
best practices and Claude Academy's agent-skills course; fable-mythos skill
standards + Agents-of-AI mode card, both MIT):
- Step zero, stated in the Reasoning line: the workflow is repeated; a
  one-off task gets an answer only.
- Build order: the ≥ 4 eval cases first, then one run of them without the
  skill (a fresh subagent where one exists) to record what Claude already
  gets right; the body covers only the gaps that run showed.
- Name: at most 64 characters, lowercase letters, digits and hyphens only,
  never containing "claude" or "anthropic"; specific enough not to collide
  with an installed skill ("frontend-review" where "review" would collide).
- Description: at most 1,024 characters, third person ("Writes…", never
  "I…" or "You…"), what it does and when to use it in the first sentence
  (Claude Code's skill listing cuts long descriptions from the end), then
  3–4 phrasings a user would actually type, then the situations it must NOT
  fire in.
- Overlap scan: compare the description with the installed skills visible
  in the session whose descriptions share its keywords; name each near
  neighbour in the NOT clause with the phrase that separates them.
- Body as short as the procedure allows. About 60 lines is the aim, never
  a cap: the body is loaded whole each time the skill fires, so every line
  competes with the task, but a procedure squeezed to fit loses steps. A
  body that takes more room gets it, and the delivery names in one line
  what takes it. From 500 lines on (Anthropic's ceiling for a SKILL.md)
  the bulk moves into bundled files. A mode card first — **Deactivate when** (the skill
  fired although it should not run: state why in one line and continue the
  normal work; every condition here also stands in the description's NOT
  clause) / **Completion criteria** / **Allergy** (what it must never do) —
  then numbered steps, each falsifiable (a step that cannot fail is not
  a step; more than 7 is a reason to test whether two procedures share
  one skill, never a reason to merge steps), the rule precedence in one line (explicit user requests beat
  style rules), ≤ 5 output sections, one example and one counter-example.
  No "Activate when" or "when to use" section in the body: the body is read
  only after the skill has fired, so a firing condition there never fires
  it.
- Bulk (voice samples, long templates, reference lists) → `examples.md` in
  the skill folder, linked from the body with the moment to load it; never
  inline. A bundled file over 100 lines opens with a contents line.
- Ships with the ≥ 4 eval cases in the vault's JSONL shape (normal · messy ·
  edge · adversarial — the adversarial one asks for something the skill
  should refuse) and one annotated example.
- Self-check before delivery, nine questions: name and description within
  limits and in third person? · every trigger rule in the description? ·
  overlap scan done? · every step falsifiable? · body no longer than the procedure takes, and any length well over 60 lines named in the delivery? ·
  adversarial eval present and the no-skill baseline recorded? · no expert
  preamble? · rule precedence stated? · nothing the smallest model that will
  run it (Haiku where the surface offers it, else Sonnet) cannot follow?

**If brief (Code-destined / multi-file / script-bearing):** deliver a skill
brief — goal, trigger situations, procedure outline, required scripts and
files (marked run or read: a script Claude runs costs only its output), the
frontmatter fields beyond name and description the skill must carry
(`allowed-tools` pre-approves tools for the turn and takes none away — narrow
`Bash` to a pattern; `model`; `disable-model-invocation: true` for a skill
that must only run when typed as /name), the name and description limits
above, the prerequisites it depends on (code execution and file creation
enabled, the connectors it calls), and 2–3 test inputs that SHOULD trigger
it plus 1 that should NOT. The brief is written in plain words: this
skill's own labels (mode card, Allergy, Deployment Test, catalog names)
never appear in it — state what each one means instead (catalog:
self-containment). Close with the usage note: "feed this to superpowers' writing-skills or Anthropic's
skill-creator, whichever is installed; it drafts, installs, and
triggering-tests the skill where it runs; with neither, ask Claude Code to
write the skill from this brief and try one request that should load it and
one that should not; finish with `claude plugin validate` on the skills
folder."

Delivery Block as standard, including the Complementary Tooling line.
