# Patch notes

What changed for you as a user, newest first. Each entry is tested before it lands: the old and the new version answer the same requests, and a blind judge compares the replies.

To update, pull the repo and install again (see [Install](README.md#install)).

## 3.3 · 2026-11-26: a fix changes only what causes the problem

- **Fixing a prompt that misbehaves:** the skill now changes only the line that causes the problem. A line that might also play a part is named as the next suspect and left alone. Before, it sometimes rewrote a second line nobody had asked about.
- **Checked on real output:** a newsletter prompt that kept adding a summary did so in 4 of 4 drafts. With only the causing line removed, it did so in 0 of 4.

## 3.2 · 2026-11-26: software requests go straight to the coding session

- **Software:** for an app, a tool or a bug fix that you build in a coding session, the skill no longer interviews you and no longer writes a long brief. It sends you to Claude Code and gives your request back, ready to paste. Two tests showed that its interview in front of the coding session's own questions roughly doubled cost and time for little gain.
- **Works with or without superpowers:** the text you paste ends with one line that makes Claude Code ask its questions and show a short design first. In a test this lifted plain Claude Code from 50% to 83% of what the user wanted. With superpowers installed, its brainstorming takes over as before.
- **Handover note:** if your chat already holds what you want, you get a short note with those points in your own words.
- **Full brief:** kept for builds nobody watches, such as overnight runs.
- **Tests now run in a clean session** that holds only the skill. Earlier comparisons ran inside the author's own setup. Rechecked clean, the current version is level with or better than the one before 3.0 (209 against 189 points on ten cases, two runs each).

## 3.1 · 2026-11-24: fixes from testing the interview over several rounds

- **Pipelines:** a station may simply follow the previous one without taking anything from it. Before, the skill did not treat such a flow as a pipeline.
- **Interview:** before it builds, it lists the points this kind of build depends on, each with your answer. A point nobody answered is asked instead of assumed. In tests, a "never touch this folder" rule now gets the question whether Claude also runs unattended.
- **Clickable questions:** where the session offers them, questions with a fixed set of answers come as choices to click, recommended one first. Open questions stay plain text. Confirmed in Claude Code and in chat in the desktop app.
- **Audits:** if a pasted prompt does not show what it is for, it asks up to three short questions first instead of guessing the purpose. `Go` skips them.
- **Skills it writes for you:** the hard 60-line limit is gone. Short stays the aim, and a longer skill says what needs the room.
- **It loads for more requests:** "what can this skill do", and designs for MCP servers.
- **Prompts for your own script:** mentioning the script is enough. You do not have to attach it.
- **Tried and dropped because the tests got worse:** a shorter core file, and a rule of one question mark per question (twice the rounds, worse results).

## 3.0 · 2026-11-23: more things it can build, a sharper interview, audits that start from real outputs

**New things it can build**
- A test set for a prompt or skill: example inputs, the results they should give, and a way to run them.
- A CLAUDE.md section for rules Claude Code should follow in a repo.
- A hook for rules that must never be skipped ("never touch this folder", "always run the tests first").
- A subagent file for work Claude Code should hand off.
- A spec for your own MCP server.
- A system prompt for your own script or bot that calls the Claude API.
- A plugin that installs several skills, subagents and hooks in one go.
- A setup for Claude working in a team Slack channel.

**It loads by itself more often.** The skill's description now names these request types. In a test with eight new kinds of request, it loaded for seven. Before, it loaded for one.

**It offers a test set.** After it builds, audits or compares something you will keep using, one line offers a test set, so a later change can be shown to be better or worse instead of guessed.

**Interview**
- The type you name is tested, not taken on trust. Ask for a skill where a hook would work better, and it says so, gives the reason and lets you choose.
- Things that get reused, shared or run unattended get more questions than a one-off prompt.
- Before it builds, it shows in plain words what you are about to get.

**Pipelines.** A station can now be any type (a skill, a hook, a scheduled task, a Project), chosen per station. You see the plan and approve it before anything is built, also when you said `Go`.

**Audits.** Real outputs come before opinions about the text. A prompt that works is never marked down for not looking like this framework's own output. Every finding has to name the bad result it causes.

**Skills it writes for you** now follow Anthropic's guidance for skills: name and description limits, and a description that says when the skill should load.

## 2.7 · 2026-11-12: pipeline stations can share one store

When every station of a pipeline can reach the same place (a database, a board, a shared doc), the stations write and read their handoff there by themselves. Copy and paste between stations is only the fallback. Also new: entries for n8n and for image and video models in the environment table.

## 2.6 · 2026-10-27: better pipeline decisions, hooks, tool descriptions

- It decides more carefully between one prompt and a pipeline, and sketches the stations as a question during the interview instead of deciding alone.
- New: hooks for rules without judgment, and descriptions for tools a model can call.
- With a subagent available, it runs what it built on a few inputs before handing it over.
- Writing rules updated for current models.

## 2.5 · 2026-10-01: shorter deliveries

- You get the artifact plus at most three short lines. The internal labels and checklists are no longer printed. In a test over whole conversations they doubled the reading without improving the result.
- The interview no longer announces how many rounds are left.
- The "anything else?" slot of the interview became an active search for how your request could fail in real use.

## 2.4 · 2026-09-24: test set published

The regression set (51 cases at the time) and its scoring rubric are in [`evals/`](evals/).

## 2.3 · 2026-09-20: safer briefs for Claude Code

Briefs for Claude Code now carry what the build may touch, what proves it is done, when to roll back, and the decisions it must always ask you about.

## 2.2 · 2026-09-19: one file became a folder

The 2,670-line `SKILL.md` was split into a short core that is always loaded and a `references/` folder that is read only when needed. Same behaviour, less text loaded per request.

## 2.1 · 2026-09-01: interviews inside deliverables

- A built prompt or assistant carries its own interview when the person using it later will lack context the build had.
- Briefs for Claude Code pre-answer the questions the coding agent would ask.
- Material goes into knowledge files, behaviour into instructions.

## 2.0 · 2026-08-13: now a skill

The framework moved from a prompt you paste into a skill you install.

## 1.0 · 2026-07-13: first release
