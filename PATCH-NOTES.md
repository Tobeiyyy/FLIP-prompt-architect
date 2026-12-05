# Patch notes

What changed for you as a user, newest first.

To update, see [Install](README.md#install).

## 4.0.5 · 2026-12-05

- Paste a prompt and say "make this better", and you get the audit right away, with one question for an example of a bad result in its last line. Before, it asked two or three questions and delivered nothing.
- When a rule depends on something only you know, such as a refund limit or who takes over a complaint, it still asks one question before it writes the audit.
- Cleanup: 18 mentions of parts that are gone from the pack were removed from the skills.

## 4.0.4 · 2026-12-04

- Ask what a Claude place can do, for example "Can my Project read a folder on my PC?" or "can Cowork click on a site?", and you get a yes or no and the place that can do it. Before, such a question started a build.
- The answer offers to build the thing for the place that fits.

## 4.0.3 · 2026-12-04

- Sentences inside the skill files were reworded, and what you get back reads as before.

## 4.0.2 · 2026-12-04

- Before it writes a test case, it takes the real inputs it can reach (your conversation, your files, earlier runs) and asks you for more, also when it adds to a set you already have. Before, it wrote the new cases for an existing set straight from the prompt.
- With no real inputs, it writes the cases itself and tells you so, and the hand-over says how many cases rest on a real input.
- A set you already have keeps its file and its fields, and you get one line on each part it still lacks.
- "Go" still skips the questions: it builds at once and tells you that no case rests on a real input.

## 4.0 · 2026-12-04

- The skill is now called Prompt Router and installs as one plugin with eight skills, where 3.3 was one skill. The repo was renamed with it, old links keep working, and 3.3 is still there under the tag [`v3.3`](../../tree/v3.3).
- To install, see [Install](README.md#install). If you have 3.3 installed, remove the `prompt-architect` skill first, so the two don't both answer.
- A small router reads your request, decides what kind of thing you need and where it runs, and loads the one builder for it. There are five builders (prompts and assistants, chat skills, pipelines, test sets, tasks that run by themselves), one skill that fixes, audits, compares, merges or ports things that exist and first asks for the facts only you have, and one that searches for ready-made tools.
- Only the one builder a request needs gets loaded, where 3.3 loaded almost all of its rules for every request. A first reply is about 60% cheaper than before, and in the comparison the replies of both versions came out level.
- The first line names what it will build, why, and how to object. Before every build it looks for something ready-made, and if a tool already covers the whole job, it builds nothing and names the tool.
- For a CLAUDE.md rule, a hook, a subagent, a plugin, an MCP server or tool descriptions, you get your request back, ready to paste into Claude Code, where 3.3 wrote the file or a spec itself. Since 4.0.1, a scheduled task keeps its memory in its own file, writes it only after the output is saved, and leaves alone an output file that is not its own.

## 3.3 · 2026-11-26

- When it fixes a prompt that misbehaves, it changes only the line that causes the problem. Before, it sometimes rewrote a second line nobody had asked about.
- A line that might also play a part is named as the next suspect and left alone.

## 3.2 · 2026-11-26

- For an app, a tool or a bug fix that you build in a coding session, it sends you to Claude Code and gives your request back, ready to paste. Before, it interviewed you and wrote a long brief, which roughly doubled cost and time for little gain.
- The text you paste ends with one line that makes Claude Code ask its questions and show a short design first. With superpowers installed, its brainstorming takes over as before.
- If your chat already holds what you want, you get a short note with those points in your own words.
- The full brief is kept for builds nobody watches, such as overnight runs.

## 3.1 · 2026-11-24

- Before it builds, it lists the points this kind of build depends on and asks about any point nobody answered. In Claude Code and in chat in the desktop app, questions with a fixed set of answers come as choices to click, recommended one first.
- If a pasted prompt does not show what it is for, it asks up to three short questions before the audit. `Go` skips them.
- A flow where one station simply follows the previous one without taking anything from it now counts as a pipeline. Skills it writes for you no longer have a hard 60-line limit, and a longer skill says what needs the room.
- It now also loads for "what can this skill do" and for MCP server designs. For a prompt for your own script, mentioning the script is enough, so you do not have to attach it.

## 3.0 · 2026-11-23

- It can now build a test set for a prompt or skill, a CLAUDE.md section, a hook, a subagent file, a spec for your own MCP server, a system prompt for your own script or bot, a plugin, and a setup for Claude in a team Slack channel. It loads by itself for these requests more often, and after it builds, audits or compares something you will keep using, one line offers a test set.
- Ask for a skill where a hook would work better, and it says so, gives the reason and lets you choose. Things that get reused, shared or run unattended get more questions than a one-off prompt, and before it builds it shows in plain words what you are about to get.
- A pipeline station can now be any type (a skill, a hook, a scheduled task, a Project), chosen per station. You see the plan and approve it before anything is built, also when you said `Go`.
- Audits start from real outputs, every finding names the bad result it causes, and a prompt that works is never marked down for looking different from this framework's own output. Skills it writes for you now follow Anthropic's guidance for skills: name and description limits, and a description that says when the skill should load.

## 2.7 · 2026-11-12

- When every station of a pipeline can reach the same place (a database, a board, a shared doc), the stations write and read their handoff there by themselves. Copy and paste between stations is only the fallback.
- The environment table has new entries for n8n and for image and video models.

## 2.6 · 2026-10-27

- It decides more carefully between one prompt and a pipeline, and it sketches the stations as a question during the interview, where before it decided alone.
- New: hooks for rules without judgment, and descriptions for tools a model can call.
- With a subagent available, it runs what it built on a few inputs before handing it over.
- The writing rules were updated for current models.

## 2.5 · 2026-10-01

- You get the artifact plus at most three short lines. The internal labels and checklists are no longer printed, because they doubled the reading without improving the result.
- The interview no longer announces how many rounds are left.
- The "anything else?" slot of the interview became an active search for how your request could fail in real use.

## 2.4 · 2026-09-24

- The test set and its scoring rubric are published in [`evals/`](evals/).

## 2.3 · 2026-09-20

- Briefs for Claude Code now carry what the build may touch, what proves it is done, when to roll back, and the decisions it must always ask you about.

## 2.2 · 2026-09-19

- The single skill file was split into a short core that is always loaded and a `references/` folder that is read only when needed, with the same behaviour and less text loaded per request.

## 2.1 · 2026-09-01

- A built prompt or assistant carries its own interview when the person using it later will lack context the build had.
- Briefs for Claude Code pre-answer the questions the coding agent would ask.
- Material goes into knowledge files, behaviour into instructions.

## 2.0 · 2026-08-13

- The framework moved from a prompt you paste into a skill you install.

## 1.0 · 2026-07-13

- First release.
