### I direct a fleet of AI agents, and I build the systems they run on

I started building software with AI coding agents in 2026. Instead of using one assistant, I run many: they write code, test it, edit video, and keep jobs running while I'm away. My work is designing how they're split up, how their output gets checked, and how the whole thing keeps going when one of them fails. Below are the three systems I'm proudest of. Their source is private, so each section covers the problem, what I built, the design decisions, and what has been measured so far.

---

## 1. AI operations system

**Problem.** One AI assistant is easy. Twenty running in parallel aren't: they hit usage limits, quietly drift from rules that exist only in a document, and fail at night when nobody is watching.

**What I built.** A control layer that gives each job to the right worker, checks the result before it counts as done, and runs scheduled work on an always-on server.

**Design decisions**
- **Roles, not models.** Work is assigned to five roles (conductor, thinker, hands, chores, verified hands). Models are swapped in and out of a 73-model roster without changing the jobs.
- **Free first, with a hard stop.** Machine-checkable work goes to free models first, through a router that fails closed before a free quota runs out, so nothing spends money silently.
- **A rule isn't real until a test reads it.** Repeated work is captured as a reusable skill, and every rule ships with a check that reads the actual result.

**Results so far**
- 247 skills and 721 test files, built up over 7,441 commits since August 2026 (2,906 in the last 30 days)
- Hundreds of scheduled jobs on one always-on server, where a failure becomes a tracked task instead of a silent log line

## 2. [AllTerminal](https://github.com/moneyokey/allterminal)

**Problem.** My agents run in terminals on a Windows PC and several Macs. When one stops to ask for approval or hits a usage limit, I need to answer it from wherever I am.

**What I built.** One private link that opens every live terminal on every machine, from a phone, a laptop or the desktop app. It's the same process, not a copy.

**Design decisions**
- **Split the process that owns the terminals from the one that serves the UI**, so upgrades replace the server without killing a running agent.
- **Usage-limit failover.** A stopped agent moves to an account with quota left and continues the same conversation.
- **"Done" means it passed on a real phone.** Releases are checked on a real iPhone and in real Safari, and every failure a person actually hit is counted against a daily target of zero.

**Results so far.** Used every day since September 2026. 1,992 commits and 497 test files.

## 3. CutLab

**Problem.** Rough-cutting a long lecture recording means hours of removing pauses, restarts and filler by hand.

**What I built.** A Premiere Pro panel that transcribes the recording, has an AI decide word by word what to keep, and builds a native Premiere sequence an editor can still adjust, not a flat rendered file.

**Design decisions**
- **One click after setup.** Every choice is made up front, then a single start runs to the end with progress and time remaining shown in the panel.
- **Agents can drive it, but only through the buttons.** An AI can operate the panel through the same path as its buttons, and nothing beyond what the buttons can do.
- **A cheaper judge has to earn its place.** Every keep/cut decision is saved and scored against held-out speakers. A local model replaces the large one only after it measurably matches it.

**Results so far.** One lecture is processed in about 3.5 to 4 minutes when its transcript is reused. Matching a human editor's choices is still in progress, so I'm not claiming editor-level quality yet.

---

**Next.** Add Grok as a first-class worker in the operations system and in AllTerminal, running side by side with the agents I use today.
