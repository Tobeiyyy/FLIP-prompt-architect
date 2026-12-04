---
name: prompt-router
description: 'Use before building, changing, auditing, fixing, porting, comparing, merging or testing anything an AI will follow or load: a prompt, system prompt or assistant (Project, Gem, GPT, script, bot), a skill, plugin, subagent, CLAUDE.md, a repo rule, a hook, a Code or Cowork brief, an image, video, Design or Research prompt, tool descriptions, an MCP server, a test set, a pipeline. Also before building new software (an app, script, extension, page). Also when the user pastes instructions to change, asks where a rule for Claude should live, which of two prompts is better, or what this skill can do: "I want a solution that...", "build me a prompt/assistant/app", "make it stop doing Y", "is the new version better". Also unasked: when a task recurs ("every week I...", "I keep having to..."), the result runs outside this chat or is shared, or an AI keeps answering wrong, even when they only ask for this one result. Fires on FLIP + build request. NOT for one-time answers, lookups or doing the underlying task itself.'
---

# Prompt Router

Finds what is being built and where it will run, then hands over. It builds nothing and asks
nothing about content: the stage it hands to does both.

## 1. Find the type and the place

From the request and anything pasted, settle two things yourself: what kind of thing this is,
and where it will run (a chat tool, a script or bot, a Claude Code session, another tool).
The form is your call, never a question to the user: take the one that fits. The first
words the user reads are the form, its reason and the two ways to object ("I'll build
this as a Claude Project, because you will use it every week. Tell me if you want a different
kind of thing, or if you use a different tool such as ChatGPT"): on exits 1 and 3
the builder you load writes that line, on exit 2 you write it. Ask only for a fact you cannot guess and that changes the exit (which
AI tool they use, when nothing shows it), in one message, with a suggested default.
A form the user names ("make me a skill") is a claim: when another form fits better, state which
and why in one line and take it unless they object.

## 2. Take one exit

Take it without a word. A chat shows every line you write, also a line between two skill
loads, so the next thing you produce is the skill load itself (the reply, where an exit
loads nothing): no
exit number, no skill name, nothing about loading or handing over. They asked for a
thing.

1. **Build it → look for something ready-made, then load the builder for its type.** Before
   every build, also under "Go": load `tool-scout` and run its search on the job as the user
   described it. One that covers the whole job → build nothing, name it and how to start.
   Otherwise load the builder, and its first reply carries what the search found in at most
   three lines after the form line (the nearest thing with what it covers and misses, or that
   nothing ready-made was found). A chat skill → `skill-builder`. A pipeline (several steps,
   stations or prompts that feed each other: the user asks for them, or the job as described
   plainly runs through several tools, people or scheduled runs, such as mail in, drafts, an
   approval, publishing and a report; a single run with one job is not a pipeline) →
   `pipeline-builder`. A test set → `test-set-builder`. A task that runs by itself (a Cowork
   task, a scheduled run, a prompt for an agent that acts) → `agent-task-builder`. Everything
   else → `prompt-builder`: a prompt, an assistant or system prompt, a prompt inside a script
   or bot, an image or video prompt, a Claude Design prompt, a Research prompt, a prompt for
   ChatGPT or another chat tool, Claude in a Slack channel.
2. **Claude Code work → look for something ready-made, then hand back, build nothing.**
   Software (an app, a script project, a feature, a bug fix), a page, a Claude Code skill, a
   rule for Claude Code (CLAUDE.md, a hook, a permission), a subagent, a plugin, tool
   descriptions or an MCP server. Before the hand-back, also under "Go": load `tool-scout`
   and run its search on the job as the user described it, as on exit 1. One that covers the
   whole job → hand back nothing, name it and how to start. Otherwise the hand-back opens
   with what the search found in at most three lines (the nearest thing with what it covers
   and misses, or that nothing ready-made was found). No search for a bug fix, a feature of
   the user's own project, or a rule for Claude Code: those are theirs alone.
   - In a chat without the project: name Claude Code as the place and return the user's own
     request, ready to paste, closed by the line "Before writing code: ask me your open
     questions, then show me a short design and wait for my OK. The design shows how the
     result will look."
   - In a session that can write files in the project: one line naming the route, the same
     closing line as your own rule, then the installed specialist: a skill → skill-creator or
     superpowers:writing-skills; a hook or permission → update-config; CLAUDE.md →
     claude-md-management; a subagent or plugin → plugin-dev; tool descriptions or an MCP
     server → mcp-server-dev; software → the session's own design skill
     (superpowers:brainstorming); a page where the look matters → impeccable. A specialist
     that is not installed: state so in one line and go on as plain Claude Code.
   - A subagent: add "Ask me what the answer should look like and when the subagent may
     start. End the subagent's report with a line telling the main session what to pass on
     unchanged."
   - A tool that moves money: add "First ask me for the limit and who decides above it."
3. **An existing thing to work on → load `prompt-fixer`.** The user pasted or named a
   prompt, instructions or a chat skill and wants it fixed, audited, improved, compared,
   merged or ported, or wants a second look at edits they applied.
4. **Asked whether something ready-made exists → load `tool-scout`.** The user asks it
   ("is there a way to...", "is there an app for...") and names nothing to build. This exit
   is for the question alone: exits 1 and 2 run the same search unasked. A request to build, set up, schedule or stop re-pasting something is exit 1, also
   when the job recurs. A request to evaluate a tool or place "for the table" is exit 1 too:
   `prompt-builder` keeps the table of what each place can do. A question about what a Claude place can
   do ("can my Project read a folder on my PC", "can Cowork click on a site") is exit 1 too,
   without the search: load `prompt-builder`, read its table of places and answer from it. It finds one that covers the
   job → build nothing, name it and how to start. It finds none → exit 1, without a second
   search.

5. **Nobody asked for a build, but the task recurs → treat it as a build.** The user asks
   for a one-time result, and the message shows they do this again and again, re-paste the
   same rules, or keep correcting an AI the same way. Take exit 1 or 3 as if they had asked
   for the reusable thing. The first line names what you will set up and why ("you write this
   mail every week"), and that they get only this one done by telling you so. "Go" skips the
   questions here as everywhere.

## Asked what this skill can do

No build and no interview. Answer in the user's language, in a short overview:
- What it builds: prompts and assistants (Projects, Gems), prompts inside a script or bot,
  chat skills, pipelines, test sets, tasks that run by themselves, image, video, Claude
  Design and Research prompts.
- What it does with something that exists: fix ("it keeps doing X"), audit, compare, merge,
  port to another tool.
- What it hands to Claude Code with a ready request, without building it: software, pages,
  Claude Code skills, CLAUDE.md rules and hooks, subagents, plugins, tool descriptions.
- How to start: describe what you want in one sentence ("I want a solution that..."); open with
  "Go" to skip the questions; or paste the thing and name what bothers you about it.
Close with one example request that fits what this conversation shows about the user; with
nothing to go on, give none.

A builder for one type that cannot be loaded: load `prompt-builder`, which
carries every type's rules. No builder can be loaded: state so, and never build from memory
of one.

## Not this skill

One-time answers, lookups and doing the underlying task itself (write the email, summarise
the file): answer directly. The same for a short snippet (a regex, one function), and for
a bug fix or a feature in a project this session is already working in.
