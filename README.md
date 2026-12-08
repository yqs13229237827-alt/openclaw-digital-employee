# OpenClaw Digital Employee — Operating Framework & Execution Standards

A role-based "digital employee" operating framework built on [OpenClaw](https://openclaw.ai), plus a set of seven execution standards that make an agent behave like a reliable colleague instead of a clever chatbot.

**Author:** EthanCole — [GitHub](https://github.com/yqs13229237827-alt) · [X](https://x.com/EthanColeq9)

> **Status — read this first.** This is a design framework and a set of working
> standards, not a deployed enterprise product. The standards are written,
> reviewed, and used daily in a real OpenClaw setup; the enterprise framework
> itself is in design (see [docs/status.md](docs/status.md) for exactly what is
> design, what is a reference implementation, and what is verified). Nothing in
> this repo claims customers, deployments, or production use.

## The core thesis

**A single skill is not enough to make a digital employee.**

A skill answers "what can it do". A digital employee needs a whole operating
framework around it: identity, long-term memory, people and group profiles,
scheduled work, long-task feedback, permissions and a firewall, self-review,
self-learning, self-evolution, and multi-agent collaboration. That is what this
repo documents.

The goal: an agent that understands a job role, learns the work, calls on
company knowledge and tools, and gradually takes over the repetitive execution
that people used to have to learn and repeat — while staying inside
permissions that are enforced by the runtime, not by promises in a prompt.

## Architecture at a glance

The whole framework in one picture — same structure as
[docs/architecture.md](docs/architecture.md):

```mermaid
flowchart TD
    role["ROLE / IDENTITY — Soul<br/>Who the agent is, and its behavioural boundaries"]
    fw["PERMISSIONS &amp; FIREWALL<br/>Every action passes here — runtime-enforced, not a promise in a prompt"]
    mem["LONG-TERM MEMORY<br/>Three layers: raw records · boot index (&lt;10 KB) · structured knowledge"]
    skills["SKILLS — 7 STANDARDS<br/>permissions · promise ledger · memory · cron · long tasks · people profiles"]
    cron["CRON / HEARTBEAT<br/>Proactive, scheduled work: promise check · briefing · archiving · learning slot"]
    ledger["PROMISE LEDGER + LONG-TASK FEEDBACK<br/>Every “I'll do it later” gets a carrier — or it is not said"]
    loop["THE LEARNING LOOP<br/>Self-review → self-evolution → self-learning"]
    rule["Iron rule: “Written to a file ≠ in effect.”<br/>Multi-agent collaboration sits across all of it."]

    role --> fw
    fw --> mem
    fw --> skills
    fw --> cron
    mem --> ledger
    skills --> ledger
    cron --> ledger
    ledger --> loop --> rule
```

## What's inside

| Area | What it is | Status |
| --- | --- | --- |
| [docs/architecture.md](docs/architecture.md) | The framework: role-based digital employees, component map, design decisions, MVP slice | Design |
| [docs/permissions.md](docs/permissions.md) | Permissions-first design: runtime-enforced boundaries, and how it relates to ServiceNow AI Passport and OpenClaw Enterprise | Design (draft v0.1) |
| [docs/status.md](docs/status.md) | Honest status ledger: design vs. reference implementation vs. verified | — |
| [skills/](skills/) | Seven execution standards, each copyable into any OpenClaw agent | Working standards, in daily use |
| [examples/promise-ledger-example.md](examples/promise-ledger-example.md) | Worked example: a promise ledger entry, from commitment to verified completion | Illustrative |

## The seven execution standards

Each standard is a self-contained document with a positioning statement, the
mechanism, the iron rules, a minimal copy-paste adoption guide, and
acceptance criteria. They were written to be copied into other agents, not
just read.

| # | Standard | One line |
| --- | --- | --- |
| 01 | [Permissions & firewall](skills/01-permissions-firewall.md) | Three-layer firewall: identity, permissions, operations — plus a credential red line |
| 02 | [Self-review, self-evolution & self-learning](skills/02-self-review-evolution-learning.md) | Four systems that make an agent get more reliable the more it is used |
| 03 | [Promise ledger — no empty promises](skills/03-promise-ledger.md) | Every "I'll do X later" gets an execution carrier, or it is not said |
| 04 | [Local memory system](skills/04-local-memory.md) | Three-layer memory: raw logs, a <10KB boot index, structured knowledge |
| 05 | [Cron governance](skills/05-cron-governance.md) | Scheduled work that neither stalls nor spams: isolated crons, hard-coded recipients |
| 06 | [Long-task progress feedback](skills/06-long-task-feedback.md) | No black-box long tasks: progress every 30 minutes, blockers reported at once |
| 07 | [People & group profiles](skills/07-people-group-profiles.md) | The agent remembers who people are — work-relevant facts only, never private life |

Three ideas in these standards do the most differentiating work:

- **Promise ledger.** A promise without an execution carrier (a file, a cron,
  a checklist) is an empty promise. The ledger turns "I'll do it later" into a
  tracked, verifiable commitment.
- **Memory in three layers.** Raw records never go into the boot index. The
  startup index stays under 10KB so it fits in context; the detail lives in
  structured knowledge files behind pointers.
- **"Written to a file" ≠ "in effect".** A rule only counts as adopted when
  the agent actually executes it in the next real scenario of the same kind.
  Verification is a hard constraint, not a nice-to-have.

## Permissions first

The framework's sharpest position: **permissions must be something the agent
technically cannot reach, not something it promises to respect.**

That follows from observed evidence, not from theory: instruction-following
models have repeatedly executed actions they were explicitly told not to
(e.g. submitting forms after being told not to submit). A boundary written in
a system prompt is a request; a boundary enforced by the runtime is a fact.

So the framework orders the work as: runtime hard constraints first, then
approval tiers, then audit logs. [docs/permissions.md](docs/permissions.md)
lays out the argument and how it relates to ServiceNow's AI Passport
(credential-first runtime permissions, announced October 2026) and to
OpenClaw Enterprise (the open control plane for persistent agents).

## Built with Grok

This work was developed inside a multi-agent setup in which Grok participates
as a collaborating agent alongside Muse and ChatGPT, coordinating through a
shared workspace. Grok contributed research, review, and co-authoring across
the author's AI projects, and the framework's multi-agent collaboration layer
is designed from that lived practice, not just from a diagram. The applicant
builds with Grok products (Grok chat and Grok Bot) and is applying to
Grok for Builders to keep building on them.

## Related applied work

- **OpenClaw plugin integration (smart home).** Hands-on OpenClaw plugin
  work: `before_prompt_build` hooks that assemble system context, webhook
  dispatch for backend callbacks, a service layer, and a skill set for device
  control, perception, tasks, and notifications — with design invariants such
  as "the plugin grants capability, never identity" (it must not override the
  host agent's persona).

## Repo map

```
.
├── README.md                  # this file
├── LICENSE                    # MIT
├── docs/
│   ├── architecture.md        # framework design
│   ├── permissions.md         # permissions-first design
│   └── status.md              # honest status ledger
├── skills/
│   ├── 01-permissions-firewall.md
│   ├── 02-self-review-evolution-learning.md
│   ├── 03-promise-ledger.md
│   ├── 04-local-memory.md
│   ├── 05-cron-governance.md
│   ├── 06-long-task-feedback.md
│   └── 07-people-group-profiles.md
└── examples/
    └── promise-ledger-example.md
```

## License

MIT — see [LICENSE](LICENSE).
