# Worked example — a promise ledger entry

> **What this is:** an illustrative example distilled from the promise-ledger
> standard ([skills/03-promise-ledger.md](../skills/03-promise-ledger.md)).
> Names, dates, and contents are fictional and chosen only to show the
> mechanism. It is not a record of a real promise, and it is not production
> code.

## The promise

During a work session, the agent says: *"I'll check tomorrow at 09:00 whether
the backup files are complete, and tell you the result."*

Without a carrier, that sentence would be an empty promise: the next session
would wake up remembering nothing. With the ledger, it becomes a tracked
commitment.

## Step 1 — Classify it

- **Type:** fixed-time (an action at a specified time).
- **Tier:** task / to-do level → lands in the daily log and the ledger.
- **Execution carrier:** a cron reminder at 09:00 the next day.

## Step 2 — Ledger entry

```json
{
  "content": "Check whether the backup files are complete and report the result",
  "createdAt": "2026-07-08T15:20:00+08:00",
  "promisedTo": "admin",
  "source": "work session, backup discussion",
  "type": "fixed-time",
  "action": "Run `ls -la *.bak`, confirm completeness, send the result",
  "timeOrTrigger": "2026-07-09 09:00",
  "carrier": "cron reminder",
  "completionCondition": "Backup completeness confirmed",
  "verificationEvidence": "ls -la *.bak output",
  "status": "pending",
  "blockedReason": null
}
```

## Step 3 — State transitions

```
pending ──(09:00 cron fires)──▶ in progress ──(check done, evidence filed)──▶ completed
```

The heartbeat check is what moves it: it scans the ledger, sees the entry's
time has arrived, and triggers the check. After the check runs, the `ls`
output is filed as verification evidence and the entry closes as `completed`.

If the check had failed (e.g. a backup file was missing), the entry would go
to `blocked` with a reason, and the block would be reported to the user —
not silently dropped.

## Step 4 — The behavior-improvement variant

Contrast with a behavior promise, e.g. *"From now on I'll confirm the
recipient before sending a message."* That one follows a different path:

```
pending ──(written into the rule file)──▶ awaiting verification
   ──(first real send confirms the recipient)──▶ standing
   ──(a later send skips the check)──▶ in progress (verification restarts)
```

A behavior promise is **never marked "done" after being written into a
rule**. It enters `standing` only after the first real scenario proves it,
and it stays `standing` — a habit to keep, not a task to close.

## Why this matters

The ledger is the mechanism behind the framework's verification rule:
"written to a file ≠ in effect". A promise counts when there is evidence —
a command output, a file path, a user confirmation — not when someone says
"done".
