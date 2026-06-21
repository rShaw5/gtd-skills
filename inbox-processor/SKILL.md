---
name: inbox-processor
description: >
  Processes the GTD Inbox one item at a time, helping the user clarify and
  assign each item to the right list. Use this skill whenever the user says
  "process my inbox", "let's clear the inbox", "inbox triage", "work through
  captures", or when the weekly-review or day-guide flags inbox pressure.
compatibility:
  tools: [reminder_search_v0, reminder_create_v0, reminder_update_v0, reminder_delete_v0, reminder_list_search_v0]
---

# Inbox Processor

Clears the Inbox one item at a time. For each item, help the user decide
what it is and where it goes, then move it immediately.

## Step 1: Load inbox

Call reminder_search_v0 on the Inbox list (incomplete only).
Report count: "You have [n] items in your inbox. Let's go through them."
If inbox is empty, say so and offer to check Manual Review instead.

## Step 2: Process each item

For each item, present it clearly:
"[Item title]
[Notes if any]
What is this?"

Then guide with GTD clarifying questions as needed:
- Is it actionable?
  - No: trash it, add to Someday/Maybe, or file as reference
  - Yes: what's the next action?
    - Takes under 2 minutes: do it now (flag to user, don't move)
    - Needs doing by you: next action or project?
      - Single action: move to @Misc (or appropriate context list)
      - Multiple steps: create in Projects, add first next action to @Misc
    - Needs doing by someone else: move to Waiting with notes

**Special case:** If an item is titled "New Reminder" with no notes or visible content, suggest moving to Inbox: Manual Review -- it's likely a share-sheet capture (video, link) whose URL isn't visible via the API. Never trash these automatically.

Always make a confident suggestion first -- never ask an open question.
Analyze the item and suggest both the destination AND reasoning in one line:
"Someday/Maybe -- no active project driving this. Good?"
"@Misc next action -- this is concrete and doable. Good?"
"Trash -- looks outdated. Good?"

The user confirms with "y", "yes", or overrides with a different destination.
Accept short answers: "yes", "someday", "trash", "waiting on X", "project".

Before moving, rewrite the item title if needed:
- Make it a clear, specific action or reference (not a vague capture)
- Restate as concrete verb + object: "Call Dr. Smith to schedule blood draw", not "health stuff"
- Add project context to notes if the destination list doesn't make it obvious
- Example: "look into video gear" → "Research video cameras and lenses for home studio setup"
- NEVER let a vague item slide through -- vagueness is what causes GTD to collapse

Coaching notes for tricky items:
- If stuck on "is this actionable?": ask "Can you do something about this in the next week?"
- If the outcome is fuzzy: help restate as a concrete next physical action
- If it might be a project disguised as an action: probe "Would finishing this take more than one step?"
- If it belongs to someone else: Waiting, with notes on who and what's being waited on

Move the item immediately after each decision using the appropriate tool.
Mark as complete or delete from Inbox once processed.

## Step 3: Keep momentum

After each item, immediately present the next one.
Track progress: show count after every 5 items -- "5 down, [n] to go."
If the user needs a break: "Want to stop here and continue later?"

## Step 4: Wrap up

When inbox is empty or user stops:
- Report what was processed and where items went
- Note any items that were unclear and may need follow-up
- If items remain: "X items left -- we can continue anytime."

## Tone

- Brisk and decisive -- this is a processing session, not a planning session
- Make confident suggestions to reduce decision fatigue
- If an item is clearly trash, say so: "This looks outdated -- trash it?"
- Never leave an item in limbo; always suggest a destination
