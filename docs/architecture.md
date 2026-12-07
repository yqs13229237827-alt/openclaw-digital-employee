# Architecture — the role-based digital employee framework

## Problem

When OpenClaw (or any agent runtime) is installed in a company, the default
pattern is "an employee writes a prompt every time they want something done".
That makes the agent a tool you have to drive. The framework's goal is the
opposite: an agent that understands a job role, learns the work, calls on
company knowledge and tools, and gradually takes over the repetitive execution
that people used to have to learn and repeat.

## Core judgment

**A single skill is not enough to constitute a digital employee.**

A skill answers "what can it do". A digital employee needs a complete
operating framework. The components:

| Component | Role |
| --- | --- |
| Soul / Identity | Who the agent is, its behavioral boundaries, its working principles. Not just a system prompt — the basis for long-term behavioral consistency. |
| Long-term memory | Not chat logs. Separates stable facts, working rules, people, project state, experience, and reviews — retrievable, verifiable, correctable. |
| People / group profiles | What the agent knows about the people it works with, extracted from real collaboration. Work-relevant facts only. |
| Skills | What the agent can do. A skill never carries identity, memory, scheduling, or governance on its own. (Working notes sketch a catalog of 17 categories / 164 skills — a planning figure from working notes, not a verified count.) |
| Cron / Heartbeat | Proactive triggers, periodic work, checks, and continuous operation. The shift from "a person calls the AI each time" to "the digital employee runs on its own responsibilities". |
| Long-task feedback | Long work is never a black box: staged progress, promise closure, exception feedback, result confirmation. |
| Permissions & firewall | In a real company, permission boundaries must come before "maximizing capability". Data access, operation scope, sensitive behavior, incident recovery. |
| Self-review | Problem → root cause → rule → write it down → verify it. Writing a file is not completion; the rule must actually execute next time. |
| Self-evolution | "Written to a file ≠ in effect." Only a behavior change in the next real task counts as evolution. |
| Self-learning | Learning must produce a verifiable artifact (a skill, a playbook, a script) — not just "I have learned". |
| Multi-agent collaboration | How agents in different roles share information, divide responsibilities, hand off tasks, and reason together. |

## How the pieces interact

```
Daily briefing (09:00)            ← reads
        ↑
Self-review (finds problems, root causes, rules) → daily log
        ↓ writes
Self-evolution (settles rules, incident files, iron rules) → knowledge/governance/
        ↓ writes
Self-learning (theory + practice + artifact polishing) → knowledge base + scripts
        ↑
Cron / Heartbeat (scheduled triggers, health checks)
        ↑
Permissions & firewall (every action passes the three layers first)
```

A working day in the reference schedule runs six scheduled passes: a
self-evolution digest (02:00), a deep self-check (03:00), theory learning
(06:00), the morning briefing (09:00), applied learning (10:00), and artifact
polishing (16:00). Immediate self-review fires within 10 minutes of a
correction, a repeated mistake, or a task going off track twice.

## Design decisions

### 1. Permissions before capability

The single most consequential ordering choice in the framework. See
[permissions.md](permissions.md). In short: an agent that can reach something
will eventually reach it, whatever the prompt says — so the boundary has to be
enforced by the runtime.

### 2. Verification over documentation

Every learning and evolution mechanism in this framework carries the same
rule: **writing a file is not evidence**. A rule counts as adopted only when
the agent executes it in the next real scenario of the same kind. This is
also why the promise ledger (skills/03) exists: commitments are tracked until
there is evidence, not until someone says "done".

### 3. Memory in three layers

Raw records, a boot index, and structured knowledge are kept separate,
because the boot index is injected into system context at session start. If
raw records leak into it, context bloats and the session chokes. The boot
index stays under 10KB and holds iron rules plus pointers; detail lives
behind the pointers. See skills/04.

### 4. Smallest viable scheduled surface

The full reference schedule runs about 12 crons a day. For a small or
medium business that is too heavy. The recommended MVP slice is four: a
promise-ledger check, the morning briefing, memory archiving, and one learning
slot — plus the minimal firewall (identity + credential red line). People
profiles and the nine-state inner-drive loop come in a second phase.

### 5. Rules need a sunset, not just growth

A known open issue in the current standards: rules only accumulate. There is
no pruning mechanism yet, and evolution self-scoring (0–10) risks becoming
ritual. The fix proposed in the working notes is to tie evolution scoring to
hard numbers from the promise ledger.

### 6. Runtime-specific bindings need an abstraction layer

Many iron rules are bound to OpenClaw runtime specifics (memory paths,
heartbeat, isolated-cron limits). Porting the framework to another runtime
needs an abstraction layer over those bindings. That layer does not exist yet.

## Positioning against adjacent work

- **OpenClaw Enterprise (OCE)** — announced 2026-09-29, open source (MIT), a
  persistent agent control plane ("Kubernetes for agents"), with multi-tenancy,
  hard security boundaries, RBAC, sandboxing, and audit logs. OCE is the
  **runtime governance substrate**; this framework is the **operating
  standards and business methodology that runs on top of it**. The framework's
  permission chapter is designed to be compatible with OCE's IAM / RBAC /
  audit primitives rather than to compete with them. (OCE was pre-1.0 as of
  October 2026; its security reference architecture had not yet been
  published at the time of writing.)
- **ServiceNow AI Passport** — announced 2026-10-15, a cryptographically
  signed runtime credential checked before every agent action. It validates
  the framework's credential-first position from the enterprise side. The
  framework's answer for smaller organizations is a lightweight, open
  implementation of the same idea — not a copy of ServiceNow's product. See
  [permissions.md](permissions.md).

## The long-term proposition

Enterprises used to codify SOPs. In the future they may increasingly codify
agents. The open question this framework is built around: does an
organization's real asset shift from "employees know how to do it" to "the
organization itself owns an executable, learning, governable intelligent work
system"? This repo is a working attempt at the second half of that sentence.

## Open questions (not dodged)

1. Should "digital employee" stay as the framing, or is a steadier term
   (e.g. "governed execution unit") needed given the regulatory direction?
   See [permissions.md](permissions.md).
2. Is the MVP slice permissions-first, or does the promise ledger + memory
   come first? The working notes lean permissions-first; the decision is open.
3. Multi-agent collaboration is the least developed part of the standards and
   the next direction to fill in.
4. People profiles record work-relevant facts (preferences, communication
   style, role) but also carry "personality / trust circle" fields. In an
   enterprise version, employees' right to know what is recorded about them
   needs an explicit answer.
