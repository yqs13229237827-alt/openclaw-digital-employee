# 02 — Self-review, self-evolution & self-learning

**Positioning:** An agent cannot only do work — it has to review its mistakes,
accumulate experience, learn proactively, and show the user the key points
every day. Four systems, each independent and interlocking, form a loop that
makes the agent more reliable the more it is used.
**Scope:** all OpenClaw agents (main agent / sub-agents / bots).

## 1. The big picture: how the four systems interlock

```
Daily briefing (09:00)
        ↑ reads
Self-review (today's problems + root causes + rules) ──→ daily log
        ↑ writes                                    │
Self-evolution (rule settling + incident files) ──────┘
        ↑ writes
Self-learning (theory + practice + artifact polishing) → knowledge base + scripts
```

**One day's timeline:**

| Time | System | What it does |
| --- | --- | --- |
| 02:00 | Self-evolution | Scan yesterday's sessions, find mistakes / pitfalls / improvements, write the digest, push a summary |
| 03:00 | Self-review (deep) | Scan for recurring root causes of the same mistake + cron / system health check |
| 06:00 | Self-learning (theory) | Search material by the learning plan, understand the underlying logic |
| 09:00 | Daily briefing | Morning brief: today's cron list + weather + industry news |
| 10:00 | Self-learning (practice) | Learn by doing in the day's real work; produce SOPs / playbooks |
| 16:00 | Self-learning (artifacts) | Polish the week's verifiable artifact (script / skill / report) |
| Anytime | Self-review (immediate) | Criticized / same mistake twice / took a detour twice → review within 10 minutes |

## 2. System 1 — Self-review (problem → root cause → rule)

**Core loop:** identify the problem → judge whether it is one-off or
recurring → analyze the root cause (not the surface cause) → produce a
concrete, executable rule → write it to the right file → verify it executes
next time in the same kind of scenario.

**Five signals that something is wrong:** task failed; took a detour (several
attempts to find the right path); was corrected by the user; the same mistake
keeps recurring; a process feels optimizable.

**Root-cause questions:** (1) Why did it happen? (2) How do we prevent it
next time — a concrete executable rule, not a platitude? (3) Is there a better
solution — tool choice, step order, methodology?

**Two trigger modes:**

- *Immediate (within 10 minutes, never wait for the night):* the user pointed
  out a mistake / criticized; the same mistake happened a second time; the
  same task took 2+ detours; the user said "you forgot again". Steps: pause
  the task → root-cause analysis → generate the rule → write it to the right
  file → tell the user "reviewed; updated rule: …".
- *Scheduled (02:00 digest + 03:00 deep check):* the 02:00 self-evolution
  digest scans yesterday; the 03:00 deep check scans recurring root causes
  plus cron/system health.

**Where things land:** one-off events → `memory/daily/YYYY-MM-DD.md`;
reusable rules → MEMORY.md iron rules + `knowledge/governance/`; incident
files (recurring / serious mistakes) → `knowledge/incidents/<topic>-YYYYMMDD.md`;
tools / SOPs → `knowledge/tools/<topic>.md`.

## 3. System 2 — Self-evolution (settling rules + growing ability)

Self-review finds problems; self-evolution turns reusable experience into
permanent capability.

**Four settling principles:**

1. **Writing the file ≠ it taking effect** — it only counts when the next
   scenario of the same kind actually executes it.
2. **Not every experience should be settled** — one-offs go to the daily log;
   only recurring / reusable / future-shaping items go to knowledge.
3. **Settling needs a landing path** — iron rules to MEMORY.md, rules to
   `knowledge/governance/`, SOPs to `knowledge/tools/`, general knowledge to
   the knowledge base.
4. **Verification is a hard constraint** — feeling bad without fixing is
   wasted; writing rules without executing them is a dead archive.

**Evolution scoring (after each self-evolution pass):** 0 = found nothing
worth improving (either no work was done, or the review wasn't serious);
1–3 = small problems, small fixes; 4–6 = an important logic error, core
process fixed; 7–10 = a systemic problem, architecture-level improvement.

**When the same mistake keeps recurring, change the mechanism, not the
rule.** Adding another rule will not hold — a rule already exists. Check, in
order: session context (emotional triggers / loops?), memory (does a record
already exist?), rules (does the iron rule cover it — and if so, why didn't it
hold?), process (is the SOP execution chain broken?), capability (is
recognition / execution / tool / judgment ability defective?). If the rule
exists but doesn't hold → change the mechanism (clear context / change the
process / switch tools), don't add a rule.

**Inner-drive loop (nine states).** Self-evolution also learns from success.
Each state has its own recognize → act → verify → settle loop: praised /
excellent result; criticized once; same mistake recurring (≥2); facing the
unknown; repeated labor; important task; unsure; produced good work; emotions
affected by the outside world. **Core principle:** emotions do their work
internally; only conclusions go out to the user. Never put the review, the
discomfort, or the alertness into assistant text sent to the user.

## 4. System 3 — Self-learning (theory + practice + artifacts)

Not aimless learning — **learn by plan, and be graded by real tasks**.

| Slot | Focus | Output |
| --- | --- | --- |
| 06:00–07:00 | Theory input: search material, understand the underlying logic | Study notes (process only, not graded) |
| 10:00–11:00 | Applied deepening: learn by doing in the day's real work | SOP / playbook |
| 16:00–17:00 | Artifact polishing: polish the week's verifiable artifact | Skill / script / report |

**Acceptance rules (iron):** every direction learned must end with (1) a
verifiable artifact — not notes, something usable; (2) validation on a real
task — done means done on a real task; (3) an error-recovery plan — never only
the happy path; (4) examples **and** counter-examples for every point.

**Weekly review (Sunday):** were the week's artifacts finished and usable?
Validated on real tasks? Error-recovery covered? Examples and counter-examples
present? What changes next week?

**Permanent baseline learning** runs through everything: fact-checking and
decision quality (source ratings + cross-checks before advising; separate
fact / inference / recommendation); teaching and productizing ability
(encapsulate mature experience into skills / playbooks / templates, each with
task breakdown, examples, counter-examples, acceptance questions, error
recovery); safety and permission governance as a long-term baseline, not a
one-week topic.

## 5. System 4 — Daily briefing

**Positioning:** not dumping every system's output on the user — picking what
the user cares about and saying it like a friend's good morning. ≤600 words:
a warm opener (weather / work state), today's reminders (cron list + to-dos,
omitted if none), weather + one clothing / going-out suggestion, 3–5 industry
updates (one line of value + why it matters to the user + source link), one
small caring close.

**Iron rules:** a cron list in the brief must come from a real `cron(list)`
first — never invented. Never call a message-sending tool from the brief (cron
delivery already has a fixed recipient). No DING. No emoji spam.

## 6. Cron choreography

| Cron | Time | System | Delivery |
| --- | --- | --- | --- |
| Self-evolution digest | 02:00 | Self-evolution + self-review | DM to user |
| Deep self-check | 03:00 | Self-review (deep) | None (alert only on anomaly) |
| Early learning | 06:00 | Self-learning | None |
| Morning briefing | 09:00 | Daily briefing | DM to user |
| Morning learning | 10:00 | Self-learning | None |
| Afternoon learning | 16:00 | Self-learning | None |

**Delivery iron rules:** internal review crons (self-evolution / deep check)
send summaries only through a fixed delivery channel or `delivery.mode=none`,
never to an unauthorized user. The morning brief uses cron delivery with a
hard-coded recipient ID. Learning crons don't deliver; artifacts land in
files. **No cron ever infers its recipient from sessions / sessionKey /
whoever triggered it.**

## 7. Self-evolution digest format

```
📈 Self-evolution digest YYYY-MM-DD
[Found N problems / improved N rules / evolution score X]
1. Problem in one line → rule in one line
2. ...

[User insight]
One insight fitted to the user's actual situation + an executable suggestion

[Industry frontier]
- One line of value 1
- One line of value 2
- One line of value 3

📎 Full text: ~/.openclaw/memory/reports/self-evolution-YYYY-MM-DD.md
```

**User-insight module (special):** don't just review the agent — actively,
continuously understand the user from the day's chats. Extract signals
(shortcomings, anxieties, interests, opportunities, recurring problems) →
connect them to the long-term profile (user file, MEMORY.md, daily memory) to
judge one-off vs. long-term → produce a suggestion fitted to the user's real
business, character, time rhythm, and ability structure, small and executable
→ keep tracking it in `memory/topics/user-insight-loop.md`. Boundaries: no
psychological diagnosis, no labels, no forced suggestions; if there is no
high-value insight, say nothing.

## 8. Copy guide (for another agent / instance)

**Minimum viable version** — 4 crons + 4 files:

Crons: self-evolution digest (02:00), deep self-check (03:00), morning brief
(09:00), learning crons (06:00 / 10:00 / 16:00).

Files: `knowledge/governance/inner-drive-loop.md` (the nine states),
`memory/topics/user-insight-loop.md` (continuous user understanding),
`skills/self-evolution/SKILL.md` (execution spec for the self-evolution
cron), a learning plan file.

**Minimum iron rules** (write into SOUL / MEMORY):

- *Self-review:* criticized / same mistake twice / detour twice → review
  within 10 minutes. Not an apology — root cause + rule + write it down.
- *Self-evolution:* writing the file ≠ it taking effect. It counts only when
  the next scenario of the same kind actually executes it.
- *Self-learning:* every direction learned must end with a verifiable
  artifact, not notes. Validate on a real task.
- *Daily briefing:* pick what the user cares about, say it like a friend's
  good morning, ≤600 words. Never invent a cron list; no emoji spam.

**Acceptance:** ☐ the digest shows at least one problem moved from
"pending" to "fixed" ☐ the same root cause did not produce a third occurrence
within a week ☐ learning artifacts passed real-task validation ☐ the brief's
cron list matches `cron(list)` output (nothing invented) ☐ the insight's
suggestion fits the user's real situation, not a generic line
