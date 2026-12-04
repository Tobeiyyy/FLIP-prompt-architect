# Prompt Router

A Claude plugin for everything an AI follows: prompts, assistants, skills, pipelines, test sets and task briefs.

You say what you want in one sentence. The plugin works out what kind of thing that should be and where it will run, checks whether something ready-made already does the job, asks only for the facts it cannot know, and then builds it.

Up to version 3.3 this was one large skill called FLIP Prompt Architect. Version 4 splits it into eight small skills that install together as one plugin. The reasons, with the numbers, are in the [patch notes](PATCH-NOTES.md). Version 3.3 stays available under the tag [`v3.3`](../../tree/v3.3).

## What you can ask for

| You say | What happens |
|---|---|
| "I want a prompt for X" or "build me an assistant for X" (a Claude Project, a Gem, a GPT, a prompt inside your own script or bot, an image, video, Claude Design or Research prompt) | It builds it, ready to copy, and tells you where it goes and how to start it |
| "Claude should do X whenever it comes up" | It builds a chat skill |
| "First this, then that, then a report" | It plans the steps as a pipeline, shows you the plan, and builds each step after your OK |
| "How do I know this works?" or "Is the new version better?" | It builds a test set: real inputs with the results they should give |
| "Every Monday, go through my inbox" | It builds a task brief for a run nobody watches (Cowork, a scheduled task, an agent) |
| You paste a prompt and write "it keeps doing X", "improve this", "which of these is better" or "make this work in ChatGPT" | It fixes, audits, compares, merges or ports it |
| "Is there a tool for X?" | It searches and names what exists, with a link, the date and how it knows |
| An app, a script, a bug fix, a Claude Code skill, a hook, a CLAUDE.md rule, a subagent, an MCP server | It builds nothing. You get your own request back, ready to paste into Claude Code, which asks its questions with the code in view |

It also speaks up when nobody asked for a build. If your message shows that you do the same task again and again, it offers to set up the reusable thing, and you can tell it you only want this one result.

## How a request runs

1. **The first line names the form.** You read what it will build, why, and how to object: "I'll build this as a Claude Project, because you will use it every week. Tell me if you want a different kind of thing, or if you use a different tool such as ChatGPT."
2. **It looks for something ready-made.** Before every build it runs a live search. If a tool covers the whole job, it builds nothing and names the tool.
3. **It asks only what changes the result.** Open with `Go` and it skips the questions and lists its assumptions at the top.
4. **You get the whole thing.** Complete and ready to copy, with where it goes and how to start. After that, one line offers a test set.

## Install

Pick one of the two ways. A plugin added on claude.ai also shows up in Claude Code on the same account, so doing both gives you the plugin twice.

### Claude Code

```
/plugin marketplace add Tobeiyyy/prompt-router
/plugin install prompt-router@tobeiyyy
```

To update later:

```
/plugin marketplace update tobeiyyy
```

### claude.ai and the desktop app

1. Download `prompt-router-plugin.zip` from the newest [release](../../releases/latest).
2. In Claude, open **Customize**, then **Plugins**, click **Add** and choose **Upload plugin**. Pick the zip.
3. To update, upload the newer zip the same way and choose **Replace**.

## The eight skills

| Skill | Its job |
|---|---|
| `prompt-router` | Reads the request, decides what kind of thing it is and where it runs, and hands over. It builds nothing itself |
| `prompt-builder` | Prompts, assistants and system prompts, prompts inside a script or bot, image, video, Claude Design and Research prompts |
| `skill-builder` | Chat skills |
| `pipeline-builder` | Jobs that run as several steps handing work to each other |
| `test-set-builder` | Test sets for a prompt, an assistant or a skill |
| `agent-task-builder` | Things that act by themselves: Cowork tasks, scheduled runs, prompts for agents |
| `prompt-fixer` | Work on something that exists: fix, audit, compare, merge, port |
| `tool-scout` | The search for something ready-made. It also starts by itself when you look for a tool in a normal chat |

Only the router starts on a build request. The other skills load when the router sends the request to them, so a request loads only the one builder it needs.

## Using it well

- Describe the result you want and leave the form to it. "I want a solution that sorts my receipts" routes better than "write me a prompt for receipts". If you name a form and another one fits better, it says which and why.
- When a prompt misbehaves, paste it and describe what goes wrong. Don't prescribe the fix. It finds the line that causes the problem and changes only that line.
- Ask "what can this do" for a short overview with an example that fits your chat.

Nothing else has to be installed. In a Claude Code session the router names a specialist skill for some jobs (for example Anthropic's skill-creator for a Claude Code skill). If you don't have it, it says so in one line and carries on as plain Claude Code.

## What was tested

Version 4 was compared with 3.3 on the same requests, in clean sessions that held only the skills.

- **Cost:** a first reply is about 60% cheaper than in 3.3 (mean over 54 requests).
- **Quality:** it meets the same high bar while costing less. A blind judge marks the two versions level: 9.90 for version 4 and 9.77 for 3.3, out of 12, on 39 requests.
- **Routing:** with the plugin installed, the router started and picked the right builder in 10 of 10 test requests. On twelve requests the author typed on claude.ai, it started on 11.
- **Runs nobody watches:** tasks built for a schedule were run with 15 planted faults each, such as a lost memory file or an output file that cannot be written. 30 of 30 runs ended without damage.

Not claimed: that version 4 is better overall. The tests compare two versions on today's models.

## Limits

- It cannot see whether the thing it built works once you use it. That is what the test set is for.
- Research prompts get less special treatment than in 3.3. In the author's own Research runs the extra rules made no difference, so they were removed.
- The claude.ai install is by hand, and so is every update there. In Claude Code, a marketplace that is not Anthropic's own does not update by itself unless you turn that on under `/plugin`.
- Your account's memory changes the result. With memory on, the questions and the build lean on what Claude knows about you, so two people can get different results from the same request.

## Feedback

Issues and pull requests are welcome. The most useful reports: a request that went to the wrong builder, a question it should have asked and didn't, and a built thing that failed in use.

## License

[MIT](LICENSE)
