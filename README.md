# GTD Skills for Claude

A set of Claude skills that implement a full [Getting Things Done](https://gettingthingsdone.com/) (GTD) workflow, backed by Apple Reminders.

## What is GTD?

GTD is a personal productivity system developed by David Allen. The core idea is simple: your brain is for having ideas, not holding them. By capturing everything into a trusted external system and processing it regularly, you free up mental space to focus on actually doing things.

The system has five steps:

1. **Capture** — collect everything that has your attention into an inbox
2. **Clarify** — decide what each item is and what (if anything) to do about it
3. **Organize** — put it where it belongs (next actions, projects, someday, waiting, reference)
4. **Reflect** — review your system regularly (daily orientation, weekly review)
5. **Engage** — pick the right action based on context, time, and energy

GTD also uses **Horizons of Focus** to connect daily tasks to longer-term commitments:

| Horizon | Timeframe | Examples |
|---------|-----------|---------|
| Ground | Right now | Next actions, calendar |
| Projects | 1–12 months | Any outcome requiring multiple steps |
| Areas | Ongoing | Health, finances, relationships |
| Goals | 1–2 years | Career milestones, major life changes |
| Vision | 3–5 years | Where you want to be |
| Purpose | Long-term | Why you do what you do |

### Learn more

- [Getting Things Done (book)](https://gettingthingsdone.com/what-is-gtd/) — the original by David Allen
- [GTD in 15 minutes](https://hamberg.no/gtd/) — a concise summary of the system
- [r/gtd](https://www.reddit.com/r/gtd/) — active community for questions and discussion
- [GTD Connect](https://www.gtdconnect.com/) — official resources and coaching from the David Allen Company

---

## Skills

These skills work together as a system. `gtd-manager` is the parent that defines shared list structure and behavior; the others handle specific workflows.

| Skill | Purpose |
|-------|---------|
| [`gtd-manager`](./gtd-manager/SKILL.md) | System setup, list structure, shared context |
| [`day-guide`](./day-guide/SKILL.md) | Daily entry point — figures out what you need and routes you there |
| [`morning-startup`](./morning-startup/SKILL.md) | Fast morning orientation: calendar + one MIT |
| [`inbox-processor`](./inbox-processor/SKILL.md) | Clears inbox one item at a time with GTD clarifying questions |
| [`next-action-advisor`](./next-action-advisor/SKILL.md) | Recommends exactly one next action based on context, time, and energy |
| [`natural-planning`](./natural-planning/SKILL.md) | Guides you through David Allen's Natural Planning Model for any project |
| [`weekly-review`](./weekly-review/SKILL.md) | Full system audit: horizon coherence, stuck projects, calendar prep, inbox pressure |

## How to use

These are Claude skills, intended for use with [Claude](https://claude.ai) via the [Cowork](https://www.anthropic.com) desktop app or the Claude Agent SDK.

Each skill is a single `SKILL.md` file. Install by adding the skill directory to your Claude skills path. The skills use Apple Reminders via the `reminder_*` and `event_search_v0` tools — make sure those are connected before running any GTD workflow.

### Recommended first steps

1. Open Claude and say **"set up my GTD system"** — the `gtd-manager` skill will create your lists in Apple Reminders
2. Do a capture sweep: dump everything on your mind into the Inbox
3. Say **"process my inbox"** to triage your captures
4. Say **"good morning"** each day to get oriented

## List structure

The skills expect these lists in Apple Reminders:

| List | Purpose |
|------|---------|
| Inbox | Raw captures |
| Inbox: Manual Review | Share-sheet captures needing visual review |
| @Misc | Default next actions |
| @Reading | Reading/watching queue |
| @Calls | Phone calls |
| @Errands | Out-of-house tasks |
| Projects | Active multi-step outcomes |
| Waiting | Delegated items |
| Someday/Maybe | Future possibilities |
| Areas | Areas of responsibility |
| Goals | 1–2 year goals |
| Vision | 3–5 year picture |
| Purpose/Principles | Values and purpose |
