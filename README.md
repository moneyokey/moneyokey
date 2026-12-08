### Hi, I build with AI agents every day

I'm a video producer who started building my own tools with AI coding agents in 2026. Today a fleet of agents does most of my work, and I spend my time directing them and checking results. These are the systems I've built and use daily. The source is private; each section shows what the system does and how far it has come.

---

#### 1. AI operations system: one place that runs a fleet of agents

A control layer that hands each job to the right AI worker, checks the result, and keeps everything running on a schedule while I'm away.

- **Roles, not one model.** Work is split into five roles (conductor, thinker, hands, chores, verified hands), drawn from a roster of 73 models across paid subscriptions, free tiers and a local Qwen.
- **A free-model router with a hard budget guard.** It sends cheap, machine-checkable work to whichever free model is alive that day, and fails closed when a free quota is about to run out, so it never spends money silently.
- **Skills instead of prompts.** Repeated work is captured once as a skill (247 so far) that any agent can load, and every rule ships with a test (721 test files) so a rule that only exists in a document can't quietly drift.
- **Runs unattended.** Hundreds of scheduled jobs on an always-on server, plus a daily check that a failure turns into a tracked task instead of a silent log line.

`7,441 commits since Aug 2026 · 2,906 in the last 30 days`

#### 2. [AllTerminal](https://github.com/moneyokey/allterminal): every terminal on every machine, from my phone

How I drive all of those agents from anywhere: Windows and Mac sessions in one list, usage-limit failover that keeps the conversation, and upgrades that never kill a running agent.

`1,992 commits since Sep 2026 · 497 test files · used daily`

#### 3. CutLab: an AI editor inside Premiere Pro

A Premiere Pro panel that turns a raw lecture recording into an edited timeline. It transcribes the recording, has an AI decide what to keep word by word, and builds a native Premiere sequence that a human can still adjust, not a flat rendered file.

- **One click after setup.** The editor picks the options once (chapters, render, where to upload), presses start, and the panel shows progress and time left.
- **Agents can drive it too.** The panel takes orders from an AI through the same path as its buttons, limited to what the buttons can do.
- **Measuring the judge.** Every keep/cut decision is saved and scored against held-out speakers, so a cheaper local model can replace the large one only once it measurably matches it.

`1,256 commits since Oct 2026 · 729 in the last 30 days`

---

**Next:** add Grok as a first-class worker in the operations system and in AllTerminal, running side by side with the others.
