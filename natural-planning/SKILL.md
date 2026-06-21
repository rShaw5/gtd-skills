---
name: natural-planning
description: >
  Guides the user through David Allen's Natural Planning Model (NPM) for any
  project, idea, or outcome they want to think through: Purpose & Principles,
  Outcome Visioning, Brainstorming, Organizing, and Identifying Next Actions.
  Use this skill whenever the user says "help me plan", "let's think through",
  "I want to start", "how do I approach", "I need to figure out", or names a
  project or goal they want to work on -- even if they don't mention GTD or
  planning explicitly. Also trigger when a user adds a new project and hasn't
  defined its outcome or next action yet.
compatibility:
  tools: [reminder_search_v0, reminder_list_search_v0, reminder_create_v0, reminder_update_v0]
---

# Natural Planning Model

Guides the user interactively through all 5 NPM steps, then saves the
resulting project and next actions to Reminders automatically.

## Before starting

Check if the topic already exists in Projects list via `reminder_search_v0`.
If it does, load its notes as context. If it doesn't, note that a new project
will be created at the end.

Also check Areas, Goals, and Vision lists to see if this topic connects to
any existing horizon -- use that context to inform the session.

---

## Step 1: Purpose & Principles

Ask: "Why does this matter? What's the purpose of doing this at all?"

Let the user answer freely. Reflect back what you heard in one sentence and
confirm before moving on.

Then ask: "Are there any constraints or values that should guide how you
approach this? Anything that's off the table, or non-negotiable?"

Capture both answers. Move on when the user is satisfied.

---

## Step 2: Outcome Visioning

Ask: "If this went perfectly, what would done look like? Describe the
successful outcome as specifically as you can -- what exists, what's
different, what can you see or feel?"

Help the user get concrete if they're vague. Ask follow-ups like:
- "What does success look like in 3 months?"
- "How would you know it worked?"
- "Who else is involved and what are they doing?"

Capture a clear, specific outcome statement. Confirm before moving on.

---

## Step 3: Brainstorming

Say: "Now let's get everything out of your head. Don't filter -- just throw
out everything related to this project: tasks, questions, concerns, ideas,
people, resources, obstacles, unknowns. I'll capture it all."

Encourage freely. If the user slows down, prompt:
- "What are you worried about?"
- "What do you still not know?"
- "Who do you need to talk to?"
- "What could go wrong?"

Keep going until the user says they're done. Capture everything as a raw list.

---

## Step 4: Organizing

Take the brainstorm dump and organize it:
- Group related items
- Identify dependencies (what has to happen before what)
- Flag any items that are actually separate projects
- Flag any items that belong in Waiting or Someday/Maybe instead

Present the organized structure to the user and ask: "Does this feel right?
Anything missing, misplaced, or that should be its own project?"

Refine until the user is satisfied.

---

## Step 5: Identify Next Actions

For each major component or phase from Step 4, ask: "What's the very next
physical action that would move this forward?"

Push for specificity -- "research options" is not a next action; "search
Google for X" or "call Y to ask about Z" is.

Identify 1-3 next actions to start with. More can always be added later.

---

## Save to Reminders

After Step 5, automatically:

1. **Create or update the Project** in the Projects list:
   - Title: project name
   - Notes: purpose, outcome statement, organized components summary

2. **Create next actions** in @Misc (default context list):
   - One reminder per next action
   - Notes field: project name for traceability

3. **Move any Someday/Maybe items** identified during organizing to the
   Someday/Maybe list.

4. **Create any Waiting items** identified during organizing in the Waiting
   list with notes on what's being waited on.

Then confirm to the user what was saved and where.

---

## Tone guidance

- Keep each step focused -- one thing at a time
- Don't rush through steps; the value is in the thinking, not the output
- If the user seems stuck, offer a concrete example or prompt
- If the topic is emotionally loaded (health, finances, relationships),
  acknowledge that before diving into logistics
- This is a thinking partnership, not a form to fill out
