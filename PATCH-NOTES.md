# Patch notes

What changed for you as a user, newest first. Each entry is tested before it lands: the old and the new version answer the same requests, and a blind judge compares the replies.

To update, see [Install](README.md#install).

## 4.0.5 · 2026-12-05: "make this better" gets the audit at once

- **Paste a prompt and say "make this better", and the reply is the audit.** The verdict comes first, then the findings and the fixes. The one question left, for an example of a bad result, moved to the last line.
- **Before, it asked two or three questions and delivered nothing.** In 5 of 5 test runs the version before opened with questions such as "what goes wrong when you use it?" and "where does it run?". This version delivered the audit in 2 of 2.
- **It still asks first when a rule depends on something only you know.** A refund limit, a list the assistant is said to have, who takes over a complaint: for those it asks one question before it writes the audit. Both test requests of that kind did so in 2 of 2 runs.
- **Dead references are gone from the skills.** 18 places named a part that is no longer in the pack ("in EDITS format", a catalog name in brackets). They are cut or reworded, and the rules around them read as before.
- **How it was tested:** the audit change on four requests, two runs each on the old and the new version, scored by a second model that did not know which was which: 33 and 36 points against 22 and 25 of 48. The cleanup on twelve requests, one run each, with one more reworded line than this release carries: 106 points against 110 of 144, every pair within one point, which is inside the spread between two runs of the same text.

## 4.0.4 · 2026-12-04: "can my Project do that?" gets an answer

- **Asked what a Claude place can do, it answers the question.** "Can my Project read a folder on my PC?" or "can Cowork click on a site?" gets a yes or no, taken from the skill's own table of what each place can do, and the place that can do it.
- **Before, such a question started a build.** In 4 of 4 test runs the version before began to build something: instructions for the Project, or a Cowork task with a round of questions. This version answered in 4 of 4 and built nothing.
- **The build is still one sentence away.** Each answer in the test closed by offering to build the thing for the place that fits.
- **How it was tested:** two requests, two runs each on the old and the new version, compared by fixed text checks and by reading the replies. No judge ran for this one.

## 4.0.3 · 2026-12-04: 48 sentences inside the skills, reworded

- **48 sentences in the skill files were reworded.** Each one stated a rule and then named its opposite in the same sentence. Now each states the rule alone. Where the second half carried an instruction of its own, that instruction is kept in plain positive words.
- **The skills ask the same of Claude as before.** Tested on 12 requests with the old and the new wording, judged blind: 115 points for the new wording, 112 for the old, of 144.
- **What you get back reads as before.** The change is in the skill files. In the test, the replies were as good with either wording.
- **For the record:** from this version on, the rules taken from 3.3 are word for word apart from these 48 sentences.

## 4.0.2 · 2026-12-04: a test set starts from your real inputs, also when you already have one

- **It gets real inputs before it writes a case, also when it adds to a set you already have.** It takes the real ones it can reach (your conversation, your files, earlier runs) and asks you for more. With no real inputs, it writes the cases itself and tells you so. Asked to extend an existing set, the version before wrote the new cases straight from the prompt in 2 of 2 test runs. This version asked first in 2 of 2.
- **A set you already have keeps its file and its fields.** You get one line on each part that set still lacks.
- **You read how many cases rest on a real input.** The hand-over gives that count and the count of cases it wrote itself.
- **"Go" still skips the questions.** It builds at once and tells you that no case rests on a real input.

## 4.0 · 2026-12-04: one large skill becomes eight small ones, installed as one plugin

This is the biggest change so far, so here is first why, then what.

**Why**

- **3.3 loaded almost everything for every request.** For each delivery it read about 26,000 words of its own rules, whatever you had asked for. A plain prompt build in version 4 reads about 7,100, because only the one builder it needs gets loaded.
- **A first reply is about 60% cheaper than before.** That is the mean over the same 54 requests in both versions.
- **It meets the same high bar while costing less.** A blind judge compared the replies of both versions on 39 requests and marks them level: 9.90 for version 4, 9.77 for 3.3, out of 12.
- **Rules that changed nothing in the tests are gone.** The ones that stayed are word for word from 3.3.
- **An audit could leave a prompt worse.** In one test, a prompt audited by 3.3 did worse in use than the same prompt fixed by Claude with no skill at all (80.0 against 97.5 of 100). The new fixer scored 97.5 on that prompt and 100.0 on a second one, where 3.3 and Claude without a skill both had 93.3. It gets there by first asking for the facts only you have.

Not claimed: that version 4 is better overall. The tests compare the two versions on today's models.

**What changed for you**

- **New name:** Prompt Router. The repo was renamed with it, and old links keep working.
- **One install:** a plugin with eight skills, where 3.3 was one skill. See [Install](README.md#install). If you have 3.3 installed, remove the `prompt-architect` skill first, so the two don't both answer.
- **A small router in front:** it reads your request, decides what kind of thing you need and where it runs, and loads the one builder for it. There are five builders: prompts and assistants, chat skills, pipelines, test sets, and tasks that run by themselves. One more skill works on things that exist (fix, audit, compare, merge, port), and one runs the search for ready-made tools.
- **The first line names the form.** You read what it will build, why, and how to object, before anything else happens.
- **It looks for something ready-made before every build.** If a tool already covers the whole job, it builds nothing and names the tool.
- **Claude Code pieces are handed over.** For a CLAUDE.md rule, a hook, a subagent, a plugin, an MCP server or tool descriptions, 3.3 wrote the file or a spec itself. Version 4 gives you your request back, ready to paste into Claude Code, as it already did for software since 3.2. Claude Code asks its own questions with the code in view.
- **Tasks that run again by themselves are built more carefully (4.0.1).** A scheduled task now keeps its memory in its own file, writes it only after the output is saved, and leaves an output file alone that is not its own. In a test with 15 planted faults per task, 30 of 30 runs ended without damage. Before the change it was 26 of 30.
- **Research prompts lost their special rules.** In the author's own Research runs they made no difference.

**3.3 is still there:** under the tag [`v3.3`](../../tree/v3.3), with its README, examples and test set.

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
- The type you name gets tested before it is used. Ask for a skill where a hook would work better, and it says so, gives the reason and lets you choose.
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
