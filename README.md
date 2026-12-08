<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/oddlab-dark.png">
  <img src="assets/oddlab-light.png" width="320" alt="OddLab">
</picture>

# Hyunje Choi

I run OddLab, a one-person company, and I write software by directing AI coding agents. When I took the screenshots on this page, 29 agent terminals were open. I work across a Windows PC and three Macs. My job is the part around them. I decide who does what and check the output before it goes out. The setup also has to keep working at 3 a.m. while I sleep.

This page covers three systems from that work and one from my day job. The code is private, so I describe how each one works and what I measured.

## An operations layer for many agents

Every job goes through one conductor. It picks a worker by role (planning, coding, chores, checked coding), runs the work on a subscription model, a free model or a local Qwen, and only marks the job done after a check reads the real result. Scheduled jobs run on an always-on server, and when one breaks it opens a task with an owner.

```mermaid
flowchart LR
  T[Job] --> C[Conductor]
  C --> R{Pick worker by role}
  R --> S[Subscription agent]
  R --> F[Free-model router]
  R --> L[Local Qwen]
  S --> V[Check against real output]
  F --> V
  L --> V
  V -->|pass| D[Done]
  V -->|fail| B[Task with an owner]
```

Here is a recent example. On 8 December a free provider began replying to busy periods with a Chinese "too many visitors" message. My lane manager read that as a dead model and dropped it for a week. The fix moved those failure decisions into one shared table that the lane manager and the grading job both read. A test now blocks any new lane file from counting errors on its own.

| Measure | Value |
|---|---|
| Commits | 7,441 since 4 Aug 2026, 2,906 in the last 30 days |
| Reusable skills | 247, each with a check |
| Test files | 721 |
| Model roster | 73 models, from paid subscriptions to a local Qwen |

## AllTerminal

I needed to answer my agents from my phone. AllTerminal gives me one private link that opens every live terminal on every machine I own, and what I type goes into the same process my desk is running.

<p align="center"><img src="https://github.com/moneyokey/allterminal/raw/main/docs/phone.png" width="260" alt="Session list on a phone"></p>

The host process that keeps the terminals never restarts. An upgrade starts a new host beside it, and running agents stay where they are. When an agent stops on a usage limit, AllTerminal moves it to another account and continues the same conversation. Releases are checked on a real iPhone. I use it every day and keep building it: 197 commits in the week to 6 December, most of them fixes for things that got in my way on the phone. The architecture and the full scorecard are in the [AllTerminal repository](https://github.com/moneyokey/allterminal).

| Scorecard, 1 to 7 Dec 2026 | Result |
|---|---|
| Ctrl+C stops a running command | 114 of 114 hourly runs |
| Korean input arrives intact | 111 of 114 |
| Typed key appears on screen (median) | 48 ms |
| Session list on first open | 2.0 s median, 6.5 s at p95 (goal 3 s at p95) |
| Agent chat round trip from the phone | 5 of 5 daily runs |
| Checks passing | 3 of 8; the full scorecard is in the repository |

## CutLab

CutLab is a Premiere Pro panel that edits long recordings. It analyzes the recording, proposes cuts with the evidence for each, and after a person approves, writes a native Premiere sequence they can keep editing by hand.

```mermaid
flowchart LR
  M[Footage] --> A[Transcript, audio, content analysis]
  A --> P[Proposed cuts with evidence]
  P --> H{Editor approves}
  H --> E[Edit plan file]
  E --> Q[Premiere sequence]
  Q --> X[Render]
  H -. change one cut .-> E
```

The panel writes its decisions to one edit plan file. Changing one cut rewrites that spot and skips the full pipeline. Every keep or cut call is logged and scored on speakers the model hasn't seen, and a cheaper local model can take over only after it matches the large one on those scores. An AI agent can drive the panel through the same actions as its buttons.

| Measure | Value |
|---|---|
| Engine modules | 185 |
| Test files | 497 |
| One lecture, transcript reused | about 3.5 to 4 minutes |

## A production planner at my day job

The production team at the company where I work plans its weekly work. Collaborators write it in a shared spreadsheet in their own shorthand, and I did not want to make them change. The planner reads that sheet and the team calendar without writing to either. Each row becomes a card with its owner and deadline, and the planner flags anyone booked past a full day. A row it cannot read goes to one review box; once someone answers, the answer is saved and later rows like it are read on their own. It refreshes every 15 minutes with plain scripts and no model calls, and if a source fails it keeps the last good result and says how old it is.

| Measure | Value |
|---|---|
| Commits | 2,802 on the first version since 15 Apr 2026, 438 on the rewrite since 26 Oct |
| Test files in the rewrite | 74 |

## What I would do with Grok

I'm applying to Grok for Builders with three concrete uses in mind.

1. My operations layer tracks model releases and free offers, and most of that news breaks on X. Today I collect it by scraping, which keeps hitting rate limits. Grok reads X natively. With it, I could replace the scraper with one API call.
2. I already have agents from different model families review each other's work, because each family misses different things. Grok would add a family I don't have yet.
3. Grok Build would join the roster as a coding worker. AllTerminal can already start any agent on any machine and hand a conversation from one agent to another, so adding Grok is a small change.

Contact: oddlab.official@gmail.com

Text and images © 2026 OddLab. All rights reserved.
