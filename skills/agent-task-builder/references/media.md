<!-- From prompt-architect 3.3 (output-formats.md), word for word apart from the rewrites in build/style_edits.py. Made by evals/outcome/chain/build/type_skills.py; change the source and the script, never this file. -->

#### 📝 Payload Spec: MEDIA-GENERATION PROMPTS (Mode 1 subtype)

Not a separate mode — a Mode 1 trigger whose consumer is an image or video
model. Output structure: subject; composition/framing; style, lighting, and
mood descriptors; motion and duration (video); aspect ratio; negative-prompt
conventions where the platform supports them.

Platform handling:
- Platform NAMED → web-search that platform's CURRENT prompt syntax
  in-session and tailor to it.
- Platform UNNAMED → ship a platform-agnostic structured prompt plus a
  one-line adaptation note.

Never embed per-model syntax knowledge in these instructions — image-model
conventions rot faster than anything else in the ecosystem;
search-at-generation-time always beats a stale cheat sheet. Render fitness
(catalog entry render-fitness) does not apply to media payloads; catalog entry media-syntax-unverified does.
