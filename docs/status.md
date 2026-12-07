# Status ledger — what is design, what is built, what is verified

This repo deliberately labels the maturity of each piece. The framework's
working rule is: distinguish **idea / document / implemented / verified**, and
never upgrade a summary into "shipped".

| Piece | Status | Evidence |
| --- | --- | --- |
| Seven execution standards (skills/) | **Written, reviewed, in daily use** in a real OpenClaw setup | Full text reviewed 2026-10-15; used as the operating rules of a live personal agent since then |
| Framework architecture (docs/architecture.md) | **Design** | Core judgments and component map written; MVP slice not yet chosen |
| Permissions chapter (docs/permissions.md) | **Draft v0.1, undecided** | Three open decisions (own chapter? framing? MVP slice?) |
| Task Contract Gate v0.1 | **Offline reference implementation** | 19/19 synthetic unit tests passed in isolation (SHA-256 recorded in working notes). Not an OpenClaw plugin, not a permissions service, not connected to a real identity adapter, employees, customer data, or production systems. |
| Promise-ledger v0.3 | **Offline reference implementation** | 7/7 synthetic tests in isolation; 6/6 combination tests with the Task Contract Gate. Same limits as above. |
| Multi-agent collaboration | **Least developed** | Explored in practice (three-AI working setup); the standards cover it least and it is the next direction to fill in |
| Enterprise deployment | **None** | No customers, no production rollout, no enterprise pilot claimed |

## What "verified" means here

- **Synthetic tests** (19/19, 7/7, 6/6) ran in an isolated fixture. They prove
  interface behavior in the fixture — authorization re-checks, idempotency-key
  passing, blocking new side effects after revocation, read-only reconciliation
  of existing receipts, blocking unknown states. They do **not** prove the
  behavior in OpenClaw, against a real authorization service, or in production.
- **"In daily use"** for the seven standards means they are the operating
  rules of the author's live personal OpenClaw agent. That is real usage of
  the documents, not an enterprise deployment.
- A historical snapshot (2026-10-11) records an earlier version of the
  framework as restored and verified; the current project state is recorded
  in the working notes as "to be planned / history unverified", and this repo
  does not present the old snapshot as the current state.

## What is missing (gaps)

- **No demo or screenshots.** The framework is documentation and reference
  implementations; there is no recorded demo video or deployment screenshot to
  show. They are not included because they do not exist — not because they
  were left out.
- **No public code repository of the framework itself.** The standards are
  documents; the reference implementations live as attachments in the working
  notes. Publishing them is a separate decision for the author.
- **No measured results.** No metrics on error reduction, time saved, or
  adoption are claimed, because none have been measured.
