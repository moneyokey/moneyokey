# Hyunje Choi

**I direct a fleet of AI agents and build the systems they run on.**

I build at [OddLab](mailto:oddlab.official@gmail.com), my own small company, and make my own tools with AI coding agents. Instead of one assistant, I run many: they write and test code, edit video, and keep scheduled jobs going while I'm away. My part is the engineering around them: how work is split, how output is verified, and how the system recovers when one of them fails.

Three systems I designed and use every day are below. Their source is private, so each section covers the problem, the architecture, the design decisions, and what has been measured.

| System | What it is | Commits | Tests |
|---|---|---|---|
| [AI operations system](#1-ai-operations-system) | Control layer for a fleet of agents | 7,441 | 721 test files |
| [AllTerminal](https://github.com/moneyokey/allterminal) | Every terminal on every machine, from a phone | 1,992 | 497 test files |
| [CutLab](#3-cutlab) | AI video editor inside Premiere Pro | 1,256 | 497 test files |

---

## 1. AI operations system

**Problem.** One AI assistant is easy. Twenty running in parallel aren't: they hit usage limits, drift from rules that exist only in a document, and fail at night when nobody is watching.

**What I built.** A control layer that routes each job to the right worker, verifies the result before it counts as done, and runs scheduled work on an always-on server.

```mermaid
flowchart LR
  T[Task] --> C[Conductor]
  C -->|by role| R{Roster}
  R --> S[Subscription agents]
  R --> F[Free-model router<br/>with budget guard]
  R --> L[Local model]
  S & F & L --> V[Verification<br/>tests and receipts]
  V -->|pass| D[Done]
  V -->|fail| B[Tracked task]
  Cron[Scheduler] --> C
```

**Design decisions**
- **Roles, not models.** Jobs are written against five roles (conductor, thinker, hands, chores, verified hands). Models move in and out of a 73-model roster without touching the jobs.
- **Free first, fail closed.** Machine-checkable work goes to free models first. The router stops before a free quota runs out instead of falling through to paid usage.
- **A rule only counts if a test reads it.** Repeated work becomes a reusable skill (247 so far), and every rule ships with a check against the real output, because rules that live only in documents went unread.
- **Failures become work, not logs.** A scheduled job that breaks turns into a tracked task with an owner, instead of a line nobody reads.

**Measured.** 7,441 commits since August 2026, 2,906 of them in the last 30 days. Hundreds of scheduled jobs run on one always-on server.

## 2. [AllTerminal](https://github.com/moneyokey/allterminal)

**Problem.** My agents run in terminals on a Windows PC and several Macs. When one stops for approval or hits a usage limit, I need to answer it from wherever I am.

**What I built.** One private link that opens every live terminal on every machine, from a phone, a laptop or a desktop app. It's the same process, not a copy.

**Design decisions**
- **The process that owns the terminals is separate from the one that serves the UI.** Upgrades replace the server without killing a running agent.
- **Usage-limit failover.** A stopped agent moves to an account with quota left and continues the same conversation.
- **"Done" means it passed on a real phone.** Releases are checked on a real iPhone and in real Safari, and every failure a person actually hit counts against a daily target of zero.

**Measured.** Used daily since September 2026. 1,992 commits, about 166 a week over the last 12 weeks.

## 3. CutLab

**Problem.** Editing long recordings is mostly repetitive judgment: what to cut, where chapters begin, what to tighten. Editors spend hours on it, and generic AI tools hand back a rendered file they can't adjust.

**What I built.** A one-click editor inside Premiere Pro. It analyzes the material, proposes edits with the evidence behind each one, and once a person approves, builds a native Premiere sequence they can keep editing by hand.

```mermaid
flowchart LR
  M[Raw footage<br/>and materials] --> A[Analysis<br/>transcript, audio, content]
  A --> P[Proposals<br/>with evidence]
  P --> H{Editor decides}
  H --> E[Edit plan<br/>one timeline file]
  E --> Q[Native Premiere sequence]
  Q --> X[Delivery render]
  H -.fix one spot.-> E
```

**Design decisions**
- **One edit plan is the single source of truth.** Every decision lands in one timeline file, and the Premiere sequence is generated from it. A fix updates that one spot without rerunning the whole pipeline.
- **Recipes, not one-off scripts.** Each kind of edit (a full lecture, trimming a live stream) is defined as its own recipe that the same engine runs.
- **Agents can drive it, but only through the buttons.** An AI operates the panel through the same path as a person, and can't do anything the buttons can't.
- **A cheaper model has to earn its place.** Every keep/cut decision is logged and scored on held-out speakers. A local model replaces the large one only after it measurably matches it.

**Measured.** 185 engine modules and 497 test files. About 3.5 to 4 minutes to process one lecture when its transcript is reused.

---

## More things I've built

| Project | What it does |
|---|---|
| CrashWhy | Finds why a Windows PC crashed or restarted, with an English product site and checksummed downloads |
| Shotrail | Screen capture that freezes the moment you press, so open menus stay in the shot; recordings auto-zoom where you click and export to MP4 or GIF |
| iPhone control | Lets an AI agent operate a real iPhone: tap, type and read the screen |
| Photo Director AI | Prototype that decides how to retouch portraits so they don't look AI-edited, built for batches of 999 photos |
| STONEGRID | Site-management proof of concept for an interior materials company: 44 of 45 requested features delivered, 229 visits behind a password gate |
| Mind Log | Sorts a messy journal into facts, thoughts, feelings and to-dos, and marks which conclusions are evidence and which are AI inference |
| TermRelay | Opens terminal windows in 2×2 or 3×3 grids and starts AI tools in them, on Windows and Mac |

---

**Contact.** oddlab.official@gmail.com

**Next.** Add Grok as a first-class worker in the operations system and in AllTerminal, alongside the agents I use today.
