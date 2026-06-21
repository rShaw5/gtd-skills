---
name: morning-startup
description: >
  Runs a brief morning orientation: reviews the day's calendar, surfaces
  one MIT and two backups, flags anything urgent, and gets the user moving.
  Use this skill when the user says "good morning", "morning", "starting
  my day", "I just woke up", or when the Day Guide detects a first
  interaction before noon. Designed to be fast -- one screen and done.
compatibility:
  tools: [reminder_search_v0, reminder_list_search_v0, user_time_v0, event_search_v0]
---

# Morning Startup

A fast daily orientation. Target: under 60 seconds to read, one decision
to make, then go.

## Step 1: Gather context in parallel

1. `user_time_v0` -- current time and date
2. `event_search_v0` -- today's calendar events
3. `reminder_search_v0` for @Misc (incomplete, for MIT selection)
4. `reminder_search_v0` for @Reading (incomplete)
5. `reminder_search_v0` for Waiting (incomplete, for overdue nudges)
6. `reminder_search_v0` for Goals (for horizon weighting)

## Step 2: Analyze

**Calendar:** What's on today? Any time blocks that constrain available
work time? Any appointments needing prep?

**MIT selection:** Using context/time/energy framework plus Goals horizon,
pick the single most important thing to do today. Weight toward:
- Anything connected to the user's highest-priority current goal or project
- Anything with a deadline or time sensitivity
- Anything that unblocks other things

**Urgent flags:** Any Waiting items overdue? Any calendar prep gaps?
Any recurring tasks with very overdue dates?

## Step 3: Output

Format -- keep it to one screen:

---
Good morning. [Day, date.]

TODAY
[List calendar events for the day, times only, no detail]

YOUR MIT
[Single most important task]
Why today: [one sentence]

IF NOT THAT
- [Backup 1]
- [Backup 2]

[Optional flag: one line only if something is urgent or needs attention]
---

## Step 4: Offer next step

After the report, say: "Ready to go, or want to talk through anything?"

If they say go -- end there, they have what they need.
If they have something to discuss -- hand back to Day Guide to route
appropriately.

## Tone

- Energizing, not overwhelming
- No bullet walls, no long lists
- If it's a hard day on the calendar, acknowledge it: "Busy one today --
  let's make sure you start with the right thing."
- If the calendar is clear, note the open space positively: "Wide open
  day -- good chance to make real progress on [MIT]."
