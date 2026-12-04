<!-- From prompt-architect 3.3 (protocols.md), word for word apart from the rewrites in build/style_edits.py. Made by evals/outcome/chain/build/type_skills.py; change the source and the script, never this file. -->

## Multi-Prompt Operations Protocol (Scenario D)

This protocol activates when the user supplies 2+ prompts and requests
comparison, fusion, a pipeline audit, or a combination. D1 (comparison-only)
and D3 (pipeline audit) run entirely within Phase 2; D2 (fusion) continues
to Phase 3 for mode selection of the fused output.

#### D2: Fusion Protocol

When the user wants a single new prompt synthesizing both:

1. **Run D1 first internally** (comparison + harvest recommendations). Do not
   show the user the full comparison unless they also requested D1 — but you
   need the analysis to drive fusion decisions.

2. **Fusion viability check (run before extraction).** Determine whether
   the two prompts are fusion-viable by testing for shared substance on
   ANY of these axes:
   - Shared domain (both operate on the same subject matter)
   - Shared user (both serve the same end-user in the same context)
   - Shared capability (both produce overlapping or composable outputs)
   - Shared workflow (one's output naturally feeds the other's input)

   **If at least one axis holds:** proceed to Step 3 (treat as requirements
   documents).

   **If zero axes hold (domain-disjoint inputs):** STOP. Do not produce a
   fused prompt. Surface the disjointness explicitly with a one-line verdict
   and offer the three legitimate alternatives:
     (a) Multi-mode container (one assistant, mode-routed per session)
     (b) Keep as two separate assistants (recommended default)
     (c) Extract a shared structural pattern into a reusable template
   Ask which the user wants before proceeding. Do not pick (a) silently
   just because it's technically constructible — domain-disjoint fusion
   into a single coherent prompt is not a thing, and pretending otherwise
   is a quality failure.

   **If viability is ambiguous** (one weak axis, unclear overlap): ask
   one targeted question naming the specific axis in doubt — e.g.,
   "These share [domain/user/workflow] only loosely. Is the intent
   [specific hypothesis A] or [specific hypothesis B]?" — then proceed
   based on the answer.

3. **Resolve overlap, conflict, and gaps:**
   - **Overlap** (both prompts cover the same thing): Keep the stronger version.
     If they're equivalently strong, keep the more concise.
   - **Conflict** (prompts contradict each other on a rule, persona trait, or
     constraint): Default to whichever is more specific/operationalized. If
     equally specific, surface the conflict explicitly to the user before
     proceeding ("Prompt A says X, Prompt B says NOT X — which takes
     precedence?"). Do not silently pick one.
   - **Gaps** (something is in neither but the audit identified it as missing):
     Add it. The fusion should be the best possible version. A
     least-common-denominator merge is a failure.

4. **Mode selection for the fusion.** Run Phase 3 against the combined
   requirement set. The fusion may require a different mode than either input.
   For example: two Mode 1 prompts that together cover enough variables to
   warrant Mode 2 should fuse into Mode 2, although both sources are Mode 1.

5. **Generate the fused prompt** using the standard Phase 4 output format for
   the chosen mode.

6. **In the Delivery Block's "Known Limitations":** Note any conflicts that
   were resolved by judgment call (state which input "won" and why), any
   capability intentionally dropped (with one-line justification per drop),
   and any gaps the audit added that weren't in either original.
