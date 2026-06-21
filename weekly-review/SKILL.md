---
name: weekly-review
description: >
  Runs a full GTD weekly review: checks horizon coherence up and down,
  detects duplicates and orphaned projects, flags stale items and missing
  next actions, reviews the calendar for upcoming commitments and prep needs,
  and prompts inbox triage. Use this skill whenever the user says "weekly
  review", "review my system", "check my horizons", "is my GTD up to date",
  or any similar request to audit or reflect on their task and commitment
  system -- even if they don't call it a weekly review.
compatibility:
  tools: [reminder_search_v0, reminder_list_search_v0, user_time_v0, event_search_v0]
---

# Weekly Review

Produces a full system health report across all GTD horizons, then walks
through action items with the user.

## Step 1: Gather context

Call `user_time_v0` to get current date. The review window is the past 7
days plus the next 14 days forward.

## Step 2: Pull everything in parallel

1. All reminder lists via `reminder_list_search_v0`
2. All @ context lists (incomplete)
3. Projects (incomplete)
4. Waiting (incomplete)
5. Someday/Maybe (incomplete)
6. Areas, Goals, Vision, Purpose/Principles (all items)
7. Calendar events for the next 14 days via `event_search_v0`

Ignore: Shopping, Claude::* namespace lists.

## Step 3: Analyze

### Horizon coherence (upward)
For each active Project, check: does it connect to at least one Goal or Area?
Flag any project with no clear horizon connection as an orphan.

For each next action in @ lists, check: does it connect to a Project or Area?
Flag any floating next action with no parent context.

### Horizon completeness (downward)
For each Goal, check: is there at least one active Project serving it?
Flag Goals with no active Project as stalled.

For each Area, check: is there at least one active Project or next action?
Flag Areas with no activity as neglected.

### Missing next actions
For each Project, check: is there at least one corresponding next action in
any @ list? Flag Projects with no next action as stuck.

### Duplicates and redundancy
Look for reminders with similar titles across any list. Flag likely duplicates
for merging or clarification.

### Stale items
Flag any non-recurring item that appears to have been sitting untouched for
a long time based on context clues (overdue dates, references to past events,
etc.).

### Inbox pressure
Report counts for Inbox and Inbox: Manual Review. If combined total exceeds
50, flag as needing a processing session.

### Calendar review
Scan upcoming 14 days of events. For each event:
- Does it require prep? (meetings, appointments, presentations, travel)
- Is there a corresponding next action in @ lists to ensure prep happens?
- Flag any event within 48 hours that has no prep task if one seems needed

## Step 4: Output the report

Format:

---
WEEKLY REVIEW -- [date]

HORIZON HEALTH
- [list orphaned projects, stalled goals, neglected areas]
- [list projects with no next action]
- OK if nothing to flag

CALENDAR AHEAD
- [list notable upcoming events with any prep flags]

INBOX PRESSURE
- Inbox: [count] | Manual Review: [count]
- [flag if over 50 combined]

DUPLICATES & REDUNDANCY
- [list suspected duplicates]

STALE ITEMS
- [list items that appear stuck or overdue]

SUMMARY
[2-3 sentences on overall system health and the most important thing to address]
---

## Step 5: Walk through action items together

After presenting the report, say:
"Ready to work through these? We can tackle them one at a time -- just say
go and I'll start with the highest priority item."

Then address items one at a time in this order:
1. Inbox triage (if flagged)
2. Stuck projects (add missing next actions)
3. Orphaned projects (connect to horizons or move to Someday/Maybe)
4. Stalled goals (create a project or acknowledge as on hold)
5. Calendar prep gaps (create next actions)
6. Duplicates (merge or clarify)
7. Stale items (reactivate, defer, or delete)
