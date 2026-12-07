# 06 — Long-task progress feedback

**Positioning:** When an agent runs a long task (data scraping, document
migration, batch processing, sub-task orchestration), the user cannot see any
progress — no report = the user assumes it is stuck. This standard solves the
"long-task black box".
**Scope:** all OpenClaw agents (main agent / sub-agents / bots).

## 1. Core rules

| Metric | Standard |
| --- | --- |
| Long-task definition | Estimated > 30 minutes, or actually running > 30 minutes and still going |
| Report frequency | Once every 30 minutes |
| Trigger threshold | ≥ 25 minutes since the last report |
| State file | `memory/long-tasks.json` |
| Report channel | Fixed delivery channel (DM to the authorized user) |

## 2. Decision flow

Before starting, estimate the duration. Estimated > 30 minutes → mark it a
long task and record the start time in `long-tasks.json`. Estimated < 30
minutes → run normally. While running: actual time > 30 minutes and still
unfinished → auto-upgrade to a long task and register it retroactively;
finished within 30 minutes → close normally.

**Duration estimates for reference:**

| Task type | Estimate | Long task? |
| --- | --- | --- |
| Single query / reply | < 5 min | No |
| Create a document | < 10 min | No |
| Small data scrape | 10–30 min | Depends |
| Large data scrape | 1–2 hours | ✅ |
| Bulk document migration | > 1 hour | ✅ |
| Big-data statistics report | > 30 min | ✅ |
| Bulk crawler fetch | > 30 min | ✅ |
| Sub-task orchestration (`sessions_spawn`) | Depends on sub-task count | ✅ |
| Model batch generation (video / image) | > 10 min each | Depends |

## 3. State file format

### `memory/long-tasks.json`

```json
{
  "tasks": [
    {
      "id": "task-2026-07-08-001",
      "name": "Task name",
      "startedAt": "2026-07-08T10:00:00+08:00",
      "estimatedMinutes": 120,
      "lastReportAt": "2026-07-08T10:30:00+08:00",
      "status": "in_progress",
      "progress": "50/200 items done",
      "currentStep": "Processing the second batch",
      "blockers": [],
      "subtasks": [
        { "id": "sub-001", "name": "Sub-task 1", "status": "completed",
          "result": "Done, produced xxx" },
        { "id": "sub-002", "name": "Sub-task 2", "status": "in_progress",
          "result": null }
      ]
    }
  ]
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | string | Unique task ID (`task-<date>-<seq>`) |
| `name` | string | Task name |
| `startedAt` | ISO 8601 | Start time |
| `estimatedMinutes` | number | Estimated total duration (minutes) |
| `lastReportAt` | ISO 8601 | Last report time |
| `status` | string | `in_progress` / `blocked` / `completed` / `failed` |
| `progress` | string | Current progress, human-readable |
| `currentStep` | string | Current step |
| `blockers` | array | Blocking items (empty = none) |
| `subtasks` | array | Sub-tasks (optional) |

## 4. Sub-task tracking

Use sub-tasks when the work splits into independent steps that can run in
parallel or in sequence, executed by spawned sub-agents.

**Sub-task state flow:** `pending → in_progress → completed`, with branches
to `failed` and `blocked`. Register each sub-task in the `subtasks` array:
`in_progress` at start, `completed` + result at finish, `failed` + result
(error message) on failure.

**Parent roll-up:** all sub-tasks `completed` → parent `completed`; any
`failed` → parent marked partially failed, reporting which succeeded and
which failed; any `blocked` → parent `blocked`, reporting the blocking point.

## 5. Progress report templates

**Standard 30-minute report:**

```
📊 [Task progress report]

Task: xxx
Elapsed: xx min / estimated xx min
Status: in progress / has a problem / nearly done
Done:
- xxx
- xxx
Current step: doing xxx
Next:
- xxx
Estimated remaining: xx min
```

**When blocked:**

```
🚫 [Task blocked]

Task: xxx
Elapsed: xx min
Blocking reason: xxx
Tried: xxx
Needs: xxx (what the user must do)
Progress: xx done / xx total
```

**When finished:**

```
✅ [Task finished]

Task: xxx
Total time: xx min
Final result:
- Output 1: xxx
- Output 2: xxx
Sub-task summary (if any):
- Sub-task 1: ✅ done
- Sub-task 2: ✅ done
- Sub-task 3: ❌ failed (reason: xxx)
```

## 6. Report triggers

**Heartbeat check (main path).** Add a "long-task check" to the heartbeat
checklist: read `memory/long-tasks.json` → for each task, compute the time
since `lastReportAt` → ≥ 25 minutes → report and update `lastReportAt` →
check status: `in_progress` → report progress; `blocked` → report the block;
`completed` / `failed` → report the final result and remove it from the list.

**Immediate triggers (don't wait 30 minutes):** task finished; task failed;
blocked and needs user intervention; all sub-tasks finished; estimated
remaining time changed drastically (e.g. from 30 minutes to 2 hours).

**Load at startup.** A new session loads `long-tasks.json` from the memory
directory — but startup loading is passive; the heartbeat is the active check.

## 7. Scenarios that must be registered as long tasks at the start

| Scenario | Why |
| --- | --- |
| Data scraping (video / short-video platforms, etc.) | Usually 1–2 hours; the user can't wait in a black box |
| Bulk document processing / migration | Duration uncertain, easy to stall |
| Big-data statistics reports | Can run long |
| Bulk crawler fetch | Anti-scraping makes duration unpredictable |
| `sessions_spawn` sub-task orchestration | Parallel sub-tasks need roll-up tracking |
| Batch model generation (video / image) | Each run > 10 min; batches longer |

## 8. Execution standard

**Do:** estimate the duration before starting; register immediately when the
estimate is > 30 minutes; check `long-tasks.json` on every heartbeat cycle;
report at ≥ 25 minutes with substantive content (not "still running");
report the final result on completion and remove the task; update sub-task
states promptly.

**Don't:** say only "still running" without specifics; pile jargon into
reports instead of plain language; finish a task without reporting; stall
without reporting; hide a failed sub-task from the user.

## 9. Report channels

Default: DM to the authorized user (IM message). Never post progress in a
group chat (avoids spam). No DING (a progress report is not an emergency).

Emergencies: a failed task that affects later work → report immediately +
mark urgent; blocked and needing a user decision → report immediately and
state clearly what is needed.

## 10. Copy guide (for another agent / instance)

**Minimum viable version** — 1 file + 1 heartbeat item + 1 template:

File: `memory/long-tasks.json` (initial content `{"tasks": []}`).
Heartbeat item: read `memory/long-tasks.json`; for each task — ≥ 25 minutes
since the last report → report + update `lastReportAt`; status change →
report immediately. Template: see section 5.

**Minimum iron rule** (write into SOUL / MEMORY):

**Long-task rule:** tasks estimated > 30 minutes must be registered in
`long-tasks.json` and reported every 30 minutes. Reports must be specific —
never just "still running". Report immediately on completion or blocking; don't
wait for the 30-minute mark.

**Acceptance:** ☐ tasks estimated > 30 minutes are registered at start ☐ a
specific progress report arrives every 30 minutes (not "still running") ☐ the
final result is reported immediately on completion ☐ blocks are reported at
once with the reason and what is needed ☐ sub-task states are tracked ☐ when
the user asks "how is that task going?", the agent can answer from the state file
