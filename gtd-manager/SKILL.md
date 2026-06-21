---
name: gtd-manager
description: >
  Full GTD (Getting Things Done) system manager using Apple Reminders as the backend.
  This is the parent skill — it holds shared context (list IDs, sheet structure, contexts)
  used by all GTD sub-skills. Use this skill whenever the user mentions GTD, wants to
  set up their system, asks how the system works, or asks about list structure.
  For specific workflows, the sub-skills trigger directly: inbox-processor, weekly-review,
  next-action-advisor, natural-planning, morning-startup, day-guide.
  Also trigger this skill for "what lists do I have", "how is my GTD set up", or
  "initialize my GTD system".
compatibility: >
  Requires Apple Reminders via reminder_* tools. Sub-skills use reminder_search_v0,
  reminder_create_v0, reminder_update_v0, reminder_delete_v0, reminder_list_search_v0,
  user_time_v0, event_search_v0.
---

# GTD Manager

Full GTD (Getting Things Done) system built on Apple Reminders. This parent skill
holds shared reference context used by all sub-skills. Sub-skills handle specific
workflows — read their SKILL.md when one of those workflows is triggered.

---

## Sub-Skills

| Sub-Skill | When to use |
|-----------|-------------|
| `gtd-manager:day-guide` | Orientation, "help", "what should I do", vague requests |
| `gtd-manager:morning-startup` | "Good morning", start of day, daily orientation |
| `gtd-manager:inbox-processor` | "Process inbox", inbox triage, clearing captures |
| `gtd-manager:weekly-review` | Weekly review, system audit, horizon check |
| `gtd-manager:next-action-advisor` | "What should I do next", task selection, focus |
| `gtd-manager:natural-planning` | Planning a project, new outcome, "help me think through" |

---

## List Structure

Standard GTD lists in Apple Reminders:

| List | Purpose |
|------|---------|
| **Inbox** | Raw captures, unprocessed |
| **Inbox: Manual Review** | Share-sheet captures (videos, links) needing visual review |
| **@Misc** | Default context list for next actions |
| **@Reading** | Reading/watching queue |
| **@Calls** | Phone calls to make |
| **@Errands** | Out-of-house tasks |
| **Projects** | Multi-step outcomes with desired result in notes |
| **Waiting** | Delegated items / pending others |
| **Someday/Maybe** | Future possibilities, not yet committed |
| **Areas** | Areas of responsibility (horizon 2) |
| **Goals** | 1-2 year goals (horizon 3) |
| **Vision** | 3-5 year picture (horizon 4) |
| **Purpose/Principles** | Why / values (horizon 5) |

> Note: Lists in the `Claude::*` namespace and Shopping are internal/system lists — ignore
> them during GTD operations.

---

## Contexts Reference

Standard GTD contexts used in @-prefixed lists:

- `@Misc` — default, no specific context constraint
- `@Reading` — reading, watching, or listening queue
- `@Calls` — requires a phone call
- `@Errands` — out-of-house, requires travel
- `@Waiting` — delegated (goes to Waiting list, not an @ list)
- `@Agenda:[person]` — to discuss with a specific person

---

## General Behavior Guidelines

- **Always read before writing**: Confirm current state before any write operation
- **Confirm destructive changes**: Tell the user what you're changing before doing it
- **Stay in GTD mode**: Actively apply GTD logic, not just note-taking
- **Special case — "New Reminder" with no content**: Likely a share-sheet capture
  (video, link) whose URL isn't visible via API. Move to Inbox: Manual Review,
  never trash automatically
- **Vague item titles**: Always rewrite as concrete verb + object before filing
  ("Call Dr. Smith to schedule blood draw", not "health stuff")

---

## First Run / Setup

If the user has no GTD lists yet or says "set up my GTD system":

1. Use `reminder_list_search_v0` to check if lists already exist
2. If not, create each list from the List Structure table above
3. Confirm creation and explain the structure briefly
4. Ask: "Want to start by capturing what's on your mind, or jump into a specific workflow?"
