# 05 — Cron governance

**Positioning:** Scheduled tasks (crons) are the skeleton of agent
automation — morning briefs, self-checks, memory maintenance, learning,
reports all run on them. If cron governance is bad, the agent either doesn't
work or works chaotically.
**Scope:** all OpenClaw agents (main agent / sub-agents / bots).

## 1. Two run modes

| Mode | sessionTarget | Character | Use when |
| --- | --- | --- | --- |
| Main-session cron | `main` | Runs in main-session context, sees full conversation history | The task genuinely needs main-session context |
| Isolated cron | `isolated` | Independent session, isolated context, restricted permissions | The vast majority of scheduled tasks |

**Default to `isolated`** — clean context, doesn't pollute the main session,
controllable permissions. Only tasks that truly need main-session context use
`main`.

## 2. Isolated cron permission matrix

| Operation | Allowed? | Correct approach |
| --- | --- | --- |
| `read` files | ✅ | Read directly |
| `write` files | ✅ | Absolute path + unique filename |
| `edit` existing files | ❌ | Read the whole file → change it in memory → write the whole file back |
| `exec` commands | ✅ | Local operations fine |
| `memory_search` | ✅ | Allowed |
| `message` sending | ⚠️ restricted | Only to a fixed recipient (see delivery rules) |
| `sessions_spawn` sub-agents | ❌ | Local-only tasks don't spawn |
| `sessions_send` cross-session messages | ❌ | Local-only tasks don't send outward |

**Why `edit` is banned:** an isolated cron gets intercepted by the
restricted-cron policy, which marks the cron `error` (even when the business
result succeeded), accumulates consecutive errors, and triggers false health
alarms. The correct file change is read → modify in memory → write whole file.

## 3. Prompt-length optimization iron rules

| Metric | Cap | Why |
| --- | --- | --- |
| Total prompt length | ≤ 400 words | Includes steps + iron rules + template |
| Steps | ≤ 4 | One tool call per step |
| Iron rules | ≤ 3 | Only the most critical for this cron's scenario |
| `toolsAllow` count | ≤ 9 | Only necessary tools |

Over-long prompts + too many steps → the model runs out of context →
timeouts, badly wrong data, mid-way interruptions, days with no output.

**Split multi-step flows.** Don't stuff "collect → analyze → write → push"
into one cron. Split into several isolated crons, each doing one thing:
cron-1 (02:00) collects + analyzes → writes the report to a file; cron-2
(02:30) reads the report → pushes the summary; cron-3 (23:00) reads the day's
files → updates the index.

**Diagnosis signals** — when a cron times out with no output, outputs data
wildly wrong (e.g. wrong order of magnitude), stops halfway, or produces
nothing for days, check prompt length first.

## 4. File-write path rules

**Three iron rules:** (1) absolute paths — never `~/...`; (2) filenames carry
a date or UUID — never a permanent same-name file like `pending-*.md`;
(3) never assume nobody else holds the name — it may be hand-written or
grabbed by another cron.

| File type | Path template |
| --- | --- |
| Daily report | `.../reports/<task>-YYYY-MM-DD.md` |
| Daily log | `.../daily/YYYY-MM-DD.md` |
| Temp file | `.../tmp/<task>-YYYY-MM-DD-HHMM.md` |
| Durable knowledge | `.../knowledge/<category>/<topic>.md` |

## 5. Delivery rules

| Delivery mode | Use when | Config |
| --- | --- | --- |
| `announce` | The cron's output should be pushed to the user directly | `delivery.mode=announce` + `to=<user ID>` |
| `none` | The cron itself calls a message tool to deliver | `delivery.mode=none` + the prompt names the delivery tool |
| unset | No delivery needed (local-only task) | No delivery; finish with `NO_REPLY` |

**Delivery-conflict prevention.** A common failure: the outer delivery and
an in-prompt message push conflict, causing failed or duplicated delivery.
Fix: if the prompt pushes via a message tool → outer `delivery.mode=none`; if
the outer delivery delivers → the prompt calls no message tool. **Take exactly
one of the two paths, never both.**

**Recipient hard-coding iron rule: never infer the recipient from
sessions / sessionKey / context / whoever triggered it.** ✅ Correct: hard-code
`message(action="send", target="<fixed ID>", message=summary)`. ❌ Wrong:
parsing a person out of session history or the sessionKey. Inferring the
recipient from the sessionKey sends the message to "whoever talked to you
most recently" instead of "who should receive it" — the most common root cause
of delivery-boundary incidents.

**Failure handling:** set `failureAlert.after` generously (e.g. 3) so one
failure doesn't spam alerts; on failure, guarantee the file is landed first
and don't retry alerts repeatedly; alert channels (e.g. DING) must be
verified as working regularly — never assume quota is sufficient.

## 6. Local-only task boundary

Local-only tasks: memory maintenance, knowledge promotion, index organizing,
health checks — local file-organizing work that should not touch any external
channel.

**Local-only iron rules:** (1) never call any external message channel (no
message / DingTalk / Feishu / DING / attachment sending / `sessions_send`);
(2) never start a sub-agent (`sessions_spawn`); (3) only local file reads /
writes, organizing, promotion, index updates; (4) finish with `NO_REPLY`, no
outward summary; (5) if the user needs a notification, a different task with
explicit delivery triggers it — never open an external channel ad hoc inside a
local-only cron.

Allowed tools: `read` / `write` / `exec` (local file ops) / `memory_search` /
`memory_get`.

## 7. Scheduling stagger & mutual exclusion

Multiple maintenance crons firing near-simultaneously → concurrent writes to
the same file → overwrites, unclosed `in_progress` states, inconsistent index
state.

| Task | Suggested slot | Exclusion rule |
| --- | --- | --- |
| Memory archiving (curator) | 23:00 | Write daily first |
| Knowledge promotion (promoter) | 23:30 | Read daily after, promote to knowledge |
| Deep self-check | 03:00 | Avoid the maintenance window |
| Idle organizing (dream) | 03:30 | Avoid the self-check |
| Health check | 07:50 | Avoid all maintenance tasks |
| Morning briefing | 09:00 | Avoid all maintenance tasks |

**If races appear** (overwrites, duplicate writes, multiple unclosed
`in_progress`): first check task logs for which tasks started in the same
window and whether they closed; then check cron scheduling for staggering;
fix the schedule order rather than staring at one task's logic; before
changing a schedule, check existing cron state and preserve existing
delivery / sessionTarget / payload boundaries — don't rebuild with one crude
command.

## 8. Health checks & status wording

**An isolated session can only see the tasks it created** — a permission
isolation mechanism, not lost tasks. In an isolated session, `cron list`
returns only its own tasks. To check global cron state: (1) `cron list` (own
tasks), (2) `sessions list` (session activity, verifying crons are firing).
Both together confirm the full state.

**Status wording in health reports — avoid qualitative labels:**

| ❌ Don't say | ✅ Say instead |
| --- | --- |
| "Task X failed" | "Task X history state pending observation; scheduling unaffected" |
| "All core crons lost" | "Permission isolation; needs main-session verification" |
| "Alert / anomaly" | "N tasks have history state pending observation" |

**False-alarm prevention:** a runtime diagnostic event ≠ a real tool failure —
judge by actual artifacts, run history, and file-write results. Only
multi-source agreement counts as a real failure. After a self-check task
finishes, don't spawn a temporary push cron — if a push is needed, do it
inside the current task.

## 9. Mass-outage recovery SOP

**Core judgment: backfill ≠ restart.** After a mass cron stall (model 429 /
timeout / disconnect / migration), the job is not to restart the cron system —
it is to **backfill the missed tasks that still have delivery value today**.

Recovery steps: (1) re-enable all disabled own crons, model on the current
default; (2) filter backfill candidates — only tasks from the outage window
that still have delivery value; (3) exclude: tasks others asked to build (don't
restore), one-offs already expired; (4) force-run the filtered tasks one by one.

| Type | Backfill? | Why |
| --- | --- | --- |
| Morning / daily brief | ✅ | Time-sensitive; the user is waiting |
| Self-learning / memory organizing | ✅ | Affects later capability |
| Self-evolution / deep self-check | ✅ | Affects later stability |
| People-profile daily updates | ✅ | Time-sensitive |
| Internal check tasks | ❌ | Timeliness passed; backfill is pointless |
| Expired one-offs | ❌ | Expired is expired |

**Prevent recurrence:** after a model migration, immediately run a smoke test
(quota probe / fallback smoke / primary smoke); confirm the model is unified
before bulk recovery; configure a fallback model to avoid a single point of
failure.

## 10. Duplicate-task dedup SOP

Crons can duplicate (same name + schedule + payload) through debugging,
migration, or rebuilds — causing duplicate reports, duplicate notifications,
wasted resources, and same-name file overwrites.

Flow: (1) **export a full backup first** — never bulk-delete directly;
(2) build a duplicate-task diff table (compare name + schedule + payload +
delivery + agentId / sessionTarget); (3) prefer keeping the most recently
successful one, the one with correct payload boundaries, compliant delivery,
and a clear agentId / sessionTarget; (4) clean the old copies — keep the new
one; (5) verify — run a health check after cleanup.

## 11. Cron prompt templates

**Generic template (≤400 words):**

```
[Task name] — one sentence on what it does.

Steps (one tool call per step, no long text):
1. Tool call → artifact
2. Tool call → artifact
3. Tool call → artifact
4. Tool call → artifact

Iron rules:
- Iron rule 1 (most critical)
- Iron rule 2 (most critical)
- Iron rule 3 (most critical)

Delivery:
- After finishing: message(action="send", target="<fixed ID>", message=summary)
- Summary ≤ 500 words
- On failure, protect the file landing first; don't retry alerts repeatedly
```

**Local-only template:** same shape, plus the local-only iron rules (only
`read` / `write` / `exec` / `memory_search`; no `message` / `sessions_send` /
`sessions_spawn`; finish `NO_REPLY`) and the artifact path
`/absolute/path/<name>-YYYY-MM-DD.md`.

## 12. Copy guide

**Minimum viable version** — 5 iron rules + 1 template:

1. Isolated crons never use `edit` — read + write in three steps.
2. Prompt ≤400 words, ≤4 steps, ≤3 iron rules, ≤9 `toolsAllow`.
3. File writes use absolute paths + unique filenames (date or UUID).
4. Recipients are hard-coded — never inferred from sessionKey / context.
5. Local-only tasks never send outward, never spawn sub-agents, finish with
   `NO_REPLY`.

**Acceptance:** ☐ all isolated crons use read+write, not `edit` ☐ all prompts
≤400 words ☐ all file writes use absolute paths + unique filenames ☐ all
delivery recipients are hard-coded ☐ local-only tasks finish `NO_REPLY` ☐ no
duplicate tasks (same name + schedule + payload) ☐ maintenance tasks are
staggered, no concurrent writes to one file ☐ after an outage, recovery
follows the backfill SOP
