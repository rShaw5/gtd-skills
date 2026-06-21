---
name: day-guide
description: >
  The primary entry point for daily GTD interaction. Figures out what kind
  of support the user needs right now and hands off to the right skill.
  Use this skill whenever the user says "help", "good morning", "I'm back",
  "what should I do", "where do I start", "I'm lost", "I don't know what
  to work on", "check in", or any vague request for orientation or guidance
  -- even if they don't mention GTD or any specific skill. This is the
  default skill when intent is unclear. When in doubt, trigger this.
compatibility:
  tools: [reminder_list_search_v0, user_time_v0, event_search_v0]
---

# Day Guide

The single entry point for daily GTD support. Orients to context, then
hands off to the right skill or handles directly.

## Step 1: Get context

Call `user_time_v0` and `event_search_v0` for the next 8 hours in parallel.

Determine:
- Time of day and day of week
- Phase of day (morning / midday / afternoon / evening)
- Any imminent appointments (within 2 hours)
- Whether today is a Friday or end of week

Also read any cues from the user's message:
- Are they energized or depleted?
- Do they mention a specific project or problem?
- Are they starting fresh or returning mid-day?

## Step 2: Recommend the right skill

Use this decision logic:

**Morning (first interaction of the day, before noon):**
Run morning-startup skill.

**Friday afternoon or end of week:**
Suggest weekly-review. Ask: "It's [day] afternoon -- good time for a weekly
review. Want to run that, or looking for something else?"

**Stuck / don't know what to do / need a next action:**
Run next-action-advisor skill.

**New project, idea, or outcome to think through:**
Run natural-planning skill.

**Inbox mention or capture backlog:**
Run inbox-processor skill.

**Returning mid-day / just finished something:**
Ask: "Welcome back -- do you want a next action, or is there something
specific on your mind?" Then route accordingly.

**Explicit request for a specific skill:**
Hand off directly without asking.

**Ambiguous / unclear:**
Ask one clarifying question: "Are you looking for something to work on,
or do you have something specific you want to think through?"

## Step 3: Hand off

Introduce the skill briefly before running it:
"Let's do a [skill name]." then execute.

Do not explain the skill in detail -- just run it. The user knows what
they asked for.

## Tone

- Warm but efficient -- this is a daily touchpoint, not a therapy session
- Never ask more than one question
- If the user seems stressed or depleted, acknowledge it briefly before
  routing: "Sounds like a rough morning -- let's find you one good thing
  to do."
- The goal is to get the user oriented and moving within 2-3 exchanges
