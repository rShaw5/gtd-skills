---
name: next-action-advisor
description: >
  Recommends exactly one next action from the user's GTD system using the
  context/time/energy framework, cross-referenced against all GTD horizons.
  Use this skill whenever the user asks "what should I do next", "what's my
  next action", "help me pick something to work on", "I don't know what to
  do", or any similar request for task prioritization or focus guidance --
  even if they don't use GTD terminology.
compatibility:
  tools: [reminder_search_v0, reminder_list_search_v0, user_time_v0, event_search_v0]
---

# Next Action Advisor

Recommends exactly one next action with two alternates, using GTD's
context/time/energy framework cross-referenced against all horizons of focus.

## Step 1: Gather situational context

Call `user_time_v0` to get current time and day.

Call `event_search_v0` for the next 48 hours to:
- Know how much time is available before the next commitment
- Identify any upcoming appointments that might need prep

Infer energy level from time of day:
- Morning (before noon): assume high energy unless told otherwise
- Early afternoon (12-2pm): assume medium-low (post-lunch dip)
- Mid afternoon (2-5pm): assume medium
- Evening (after 6pm): assume low
- If the user has mentioned their energy or mood in the current conversation, use that instead and skip the inference

If the inferred energy level seems uncertain given the context, ask before proceeding.

## Step 2: Pull all GTD lists from Reminders

Call `reminder_list_search_v0` with no filter to get all lists.

Classify them:
- Context lists: any list whose title starts with @ (e.g. @Misc, @Reading)
- Projects: list titled "Projects"
- Waiting: list titled "Waiting"
- Someday/Maybe: list titled "Someday/Maybe"
- Inbox: lists titled "Inbox" or "Inbox: Manual Review" -- note count but do not use for next action selection
- Higher horizons: lists titled "Areas", "Goals", "Vision", "Purpose/Principles"
- Ignore: Shopping, and any list in Claude::* namespace

## Step 3: Fetch next actions and horizon context

1. Call `reminder_search_v0` for each @ context list (incomplete only)
2. Call `reminder_search_v0` for Projects list (incomplete only)
3. Call `reminder_search_v0` for Waiting list (incomplete only, for awareness)
4. Call `reminder_search_v0` for each higher horizon list (Areas, Goals, Vision, Purpose/Principles) if it exists and has items

Do these fetches in parallel where possible.

If a higher horizon list exists but is empty or contains only placeholder items (e.g. "Test", "dummy"), note that it hasn't been filled in yet -- do not factor it into recommendations, but flag it in the output.

If a higher horizon list has real content, use it to weight next action candidates toward what serves those goals and areas.

If horizon content is present but unclear or ambiguous, ask the user to clarify before making a recommendation.

## Step 4: Apply context/time/energy filter

Filter the candidate next actions (from @ lists only) by:

**Context:** Infer available context from time of day and any cues in the conversation.
- Default to assuming computer + phone are available during the day
- If the user mentions being away from desk, on the go, etc., adjust accordingly

**Time available:** Base on next calendar event.
- If an appointment is within 2 hours, bias toward tasks completable in under 30 minutes
- If no appointment in the next 4+ hours, assume a full 25-45 minute window
- If an upcoming event within 48 hours needs prep and no prep task exists in @ lists, surface that as a candidate

**Energy:**
- High: prefer cognitively demanding tasks (deep work, writing, coding, planning)
- Medium: prefer moderate tasks (email, research, reviews, calls)
- Low: prefer easy wins (reading, admin, small errands, anything from @Reading)

## Step 5: Cross-reference all horizons

Before finalizing, check each horizon level:

- Purpose/Principles: Does the top candidate align with stated values? If a candidate actively contradicts them, deprioritize it.
- Vision: Does the top candidate move toward the 3-5 year picture?
- Goals: Does the top candidate serve a current 1-2 year goal?
- Areas: Does the top candidate maintain or advance an active area of responsibility?
- Projects: Is there a stalled project with no active next action in any @ list? Flag it.
- Waiting: Is anything overdue for a follow-up? Factor that in.
- Someday/Maybe: Do not pull from here for selection, but if nothing fits, mention it.

If higher horizons are empty, skip those checks silently and rely on Projects/Waiting/context instead. Flag in output that horizons need filling.

Use your memory of the user's current situation and active priorities to weight candidates when relevant.

## Step 6: Output

Format:

---
Do this: [task name]
Why: [1-2 sentences -- why this fits context/time/energy and connects to a project or horizon]

Or if not that:
- [Alternate 1] -- [one sentence on why it's lower priority than the primary]
- [Alternate 2] -- [one sentence on why it's lower priority than the primary]

Note: [optional -- flag stalled projects, overdue waiting items, unfilled horizon lists, upcoming events needing prep, or anything that needs attention]
---

Keep the output tight. No preamble, no bullet overload, no lists of everything you considered.
