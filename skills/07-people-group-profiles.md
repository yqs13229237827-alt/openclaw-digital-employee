# 07 — People & group profiles

**Positioning:** An agent wakes up across sessions forgetting the people on
the user's team — who is who, what their character is like, how to
communicate, what their background is, how to collaborate. People profiles let
the agent "know" the other person in every conversation, entering with existing
understanding instead of asking what it already knows.
**Scope:** all OpenClaw agents (main agent / sub-agents / bots).

## 1. The big picture

```
People index (people.md)              Group index (_INDEX.md)
   ↓ index points                        ↓ CID mapping
Single-person profile (Name.md)        Group profile (GroupName.md)
   ↓ updated daily                       ↓ updated after conversations
Daily cron (22:00)                      Update after a conversation
   ↓ scans the day's sessions
New understanding extracted → appended to the profile
   ↓
Profile organizing log (records the updates)
```

**Core logic:** one profile per conversation partner, one profile per group,
daily automatic scanning of sessions to extract new understanding, so profiles
keep getting richer and the agent keeps understanding people better.

## 2. File organization

```
knowledge/
├── 03_People/                    ← people profiles
│   ├── people.md                 ← full index
│   ├── Profile organizing log.md ← update records
│   ├── Alice.md                  ← single-person profile
│   └── Bob.md
├── 03_Groups/                    ← group profiles
│   ├── _INDEX.md                 ← CID → group-name index
│   ├── GroupA.md
│   └── GroupB.md
└── 01_Index/
    └── Agent Knowledge Index.md  ← knowledge master index (People + Groups sections)
```

**People index (`people.md`):** full roster, grouped by department, names
link to detail profiles.

**Group index (`_INDEX.md`):** CID → group-name mapping, so a group can be
found fast without scanning.

## 3. Single-person profile — standard structure

```markdown
# Name

## Basic identity
- Real name / team nickname / usual form of address / display name
- userId / open_id (only in the admin's profile; not stored for others)
- Employee ID (if any) / company / department / role / rank
- Direct manager / start date / assigned bot (if any)
- Work focus / team scope
- Recognition note: how to address them in a group chat, how to tell them apart

## Career history
- YYYY.MM–YYYY.MM Company · Role — key results

## Capabilities
- Core skill 1: explanation
- Core skill 2: explanation

## Work preferences
- What kind of answers they like
- Preferred output format (framework / table / checklist / SOP)
- What they dislike (waffle / perfunctory answers / pretending to know / no delivery)
- Core expectations of AI
- Model / tool preferences

## Character
- Trait 1: explanation
- Trait 2: explanation

## Relationships
- Direct manager / reports / collaborators / trust circle

## Role positioning
- Core role 1: one line
- Core role 2: one line

## Work content & common needs
1. Need type 1: what it is + how the agent should respond
2. Need type 2: ...

## Communication style
- Style trait 1: explanation
- Style trait 2: explanation

## AI usage habits
- How they use it / what they focus on / what they ask

## Expression habits
- Catchphrases / tone / emoji habits

## Concrete work scenarios
- YYYY-MM-DD: event + how the agent handled it + the rule that was settled

## Collaboration rules
- Rule 1: explanation

## Management style & system-governance preferences (management only)
### Management style
- Decision style / rule-iteration style / coaching-style management
### System-governance preferences
- Incident-handling / rule-design / tool-choice preferences

## New understanding over time
### YYYY-MM-DD new understanding
- Concrete observation (with session source)
- New work preference / capability / character trait
```

| Section | Required? |
| --- | --- |
| Basic identity, work preferences, character, relationships, role, work content & needs, communication style | ✅ |
| Career history, capabilities | Required for management |
| AI usage habits, expression habits, collaboration rules | If present |
| Management style & governance preferences | Management only |
| Concrete scenarios, new understanding | Appended continuously |

## 4. Group profile — standard structure

```markdown
# Group name

## Basic info
- Group name / platform (DingTalk / Feishu / WeChat)
- openConversationId: `cidxxx==`
- Group type: internal / external / announcement / casual
- Created date / member count / owner / tags (confidential / core / training / temporary / project)
- Confidentiality level: normal / confidential / highly confidential

## Members (N people)
| Name | Employee ID | openDingtalkId | Role in group |

## Purpose — one line on what the group is for

## Bots in the group
- Bot A (role) / Bot B (role)

## Group attributes
- Confidential? Core? Training? / speaking rules / @ rules / notification rules

## Group rules
- Rule 1 / Rule 2

## History
### YYYY-MM-DD
- What happened

## New understanding over time
### YYYY-MM-DD new understanding
- Concrete observation
```

## 5. Daily update mechanism

**Cron:** daily 22:00, isolated mode, DM a summary to the authorized user
(if there is new understanding), prompt ≤ 400 words.

**Steps:** (1) pull today's meaningful sessions (`sessions_list`, limit 20);
(2) extract new understanding per person — newly expressed work preferences /
communication style, newly shown capabilities, newly mentioned relationships /
project roles, new catchphrases, newly revealed character traits / emotional
patterns, newly involved business areas / knowledge interests; (3) read the
existing profile and compare — only append what is new, never repeat what is
already there; (4) enrich the profile by appending a
"### YYYY-MM-DD new understanding" section per person with new understanding;
(5) update the index if a brand-new person appears — create the file and
register it; (6) write the organizing log; (7) report: send a summary if there
is new understanding; skip if there is none.

**Daily-update iron rules:** only append new understanding, never edit
existing content; every new understanding needs a session source — no
invention; privacy red lines hold (no keys / tokens / passwords / login QR
codes / complete raw chat records); report once, then stop, no re-sends;
control context (≤ 50 messages per session, ≤ 15 sessions total); skip when
there is no new understanding — don't force it.

## 6. Profile organizing log

Records when whose profile was updated, for traceability and audit.

```markdown
# People profile organizing log

## YYYY-MM-DD, session N: XXX

Done:
- [[Name]]: what understanding was added
- [[Name]]: what understanding was added

Principles: only settle portraits, communication strategies, and reusable
understanding — never save complete raw chat transcripts.

Main evidence:
- Session source 1
- Session source 2
```

**Log iron rules:** write the log on every daily update; record date, who was
updated, what was added, evidence sources; never save complete raw chat
records — only cite sources.

## 7. Creating a profile for a new person

**When:** a new person appears in conversation, and the interaction with them
is ongoing (not a one-off mention).

**Steps:** (1) read the index first to confirm there is no profile; (2) create
the file with the standard structure from section 3; (3) register it in the
index (grouped by department); (4) register it in the knowledge master index
(People section); (5) record it in the organizing log.

**Iron rules:** check the index first — no duplicates. **Creating a profile
means registering it** — the new file, the index, and the master index are
updated in the same turn. Never invent information — write only known facts,
leave unknown fields blank. First profile content is extracted from
conversations — never from third-party relay.

## 8. How profiles are used

**Before a conversation, read the profile first.** Before the first message of
each new session:

| Scenario | Read |
| --- | --- |
| Admin DM | The admin's profile |
| A team member chats | That member's profile |
| Group @ | The group profile + the speaker's profile |
| A new person | Check the index; no profile → create one after the conversation |

**Group chats:** on receiving a group message, first use the session CID to
find the group profile and read: group name, purpose, tags; members present
(name + role); bots in the group; group attributes (confidential? core?
training?). Then start replying.

**Can't read it → skip it.** Profile file missing or unreadable → don't block
the conversation; start directly and build the profile after.

**Update after the conversation.** New information (member preferences, group
events) → go back and update the profile afterward.

**Purpose:** enter the conversation with existing understanding; don't ask
again what is already known; build a profile for a new person immediately —
no gaps, no delays.

## 9. Privacy tiers

**Never store (red line):** phone numbers; DingTalk userId / Feishu open_id
(except the admin's profile); API keys, tokens, passwords; login QR codes;
complete raw chat records; personal private life (family, relationships,
health).

**May store:** name, nickname, department, role, rank; work preferences,
communication style; business capability, role positioning; catchphrases,
expression habits; working relationships with other members; career history,
capabilities; concrete work scenarios (work-related).

**Admin profile exception:** the admin's profile may record userId / open_id,
because those IDs are how the agent recognizes the admin. Still never store
passwords, tokens, or login QR codes.

**Red-line principle:** a people profile is working memory, not a personal
privacy investigation. Record only work-collaboration matters — never private
life, never negative judgments, never hearsay.

## 10. People ↔ group linkage

- Group members cross-reference their people profiles: names in the group
  profile use `[[Name]]` links pointing at the person file.
- Important group events involving a person are written back to that person's
  profile under "Concrete work scenarios", as well as in the group profile.
- The "Relationships" section of a person profile should cross-check against
  group membership — who shares a group with whom, who manages whom, who
  collaborates most.

## 11. Copy guide (for another agent / instance)

**Minimum viable version** — 2 indexes + N profiles + 1 cron + 1 log:

Files: `people.md` (full index), `_INDEX.md` (group CID index), `Name.md`
(one per conversation partner), `GroupName.md` (one per group),
`Profile organizing log.md`.

Cron: people-profile daily update (22:00).

**Minimum iron rules** (write into SOUL / MEMORY):

- *People profiles:* before the first message of each new session, read the
  profile first. Group chats read the group profile first. Can't read it →
  skip, don't block. New information → update the profile after the
  conversation. A new person gets a profile immediately — no gaps, no delays.
- *Daily update:* only append new understanding, never edit existing content;
  every new understanding needs a session source; no invention; skip when
  there is nothing new — don't force it.
- *Privacy:* never store phone numbers / userIds / passwords / complete chat
  records. Record only work-collaboration matters — never private life, never
  negative judgments, never hearsay.
- *Create = register:* a new profile file must be registered in the index and
  the knowledge master index in the same turn.

**Acceptance:** ☐ before the first message of a new session, the agent can
state the other person's identity and preferences ☐ on a group @, the agent
reads the group profile before replying ☐ the daily cron scans sessions and
appends new understanding when there is any ☐ a new person has a profile
within 24 hours of first contact ☐ a new group has a profile within 24 hours
☐ profiles contain no phone numbers, passwords, or other sensitive identifiers
☐ profiles contain nothing invented; every new understanding has a session
source ☐ the organizing log records each update's time, person, and content
☐ people profiles and group profiles cross-reference each other ☐ when the
user asks "who is X?", the agent can answer from the profile
