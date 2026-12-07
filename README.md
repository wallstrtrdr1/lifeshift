# LifeShift

LifeShift is a personal planner for shift workers, especially nurses with irregular schedules. It protects sleep and recovery time, schedules tasks around work, and cuts down the mental load of figuring out *when* something can actually get done.

The product is being planned in [Grok](https://grok.com) and built in [Cursor](https://cursor.com) with Flutter.

## What's working

- **Plain-English task entry.** Type what you need to do (for example, "Get engagement ring cleaned"). An on-device keyword estimator suggests how long it may take and whether it looks like a home or out-of-the-house task.
- **Four color-coded priorities:** Purple, Red, Orange, and Green.
- **Today's Plan** on the home screen, with:
  - today's fullness (planned time vs free waking time)
  - the next few hours of work, sleep, and tasks
  - this week's load, shown as a percent full (or Overbooked)
  - a work-status banner that opens the shift schedule
- **Work schedule** for night, day, or mixed shifts, including first-launch onboarding (usual shift, work days, and bedtime).
- **Sleep that the scheduler respects.** Configurable sleep hours, off-day bedtime, and optional recovery sleep after a night shift. Sleep blocks are kept clear of tasks.
- **Calendar tab** with a month view of daily fullness. Tap a day to plan it.
- **Smart slot suggestions.** When you add a task, the app looks for an open gap around work and sleep. You can use the suggestion, pick a date and time yourself, or leave the task unscheduled. Task length can be a preset or a custom number of minutes.
- **Home vs out tasks**, overlap handling, and an **I'm leaving the house** flow that helps group errands into a trip.
- **Big-job steps.** Project-sized titles can be split into scheduled steps (for example, buy supplies, do the work, clean up).
- **Dark and light themes**, saved locally.
- **Hive** for on-device persistence (tasks, shifts, sleep settings, and theme).
- **Android notifications:** 15 minutes before a scheduled task, "Time to sleep" when an overnight shift ends, and a notice when the week is more than 80% full.

## Screenshots

Screenshots coming soon.

## Stack

- Flutter (Dart 3)
- Hive / hive_flutter for local storage
- flutter_local_notifications, flutter_timezone, and timezone (Android reminders)

Firebase is planned and is not in the project yet.

## Roadmap

- **Phase 2 — smarter assistance.** An AI Insight card is not in the app yet. Next up: richer insights, more helpful task breakdown, and automatic rescheduling when a plan slips.
- **Phase 3 — daily life around the shift.** Meal planning, location-aware reminders, and linking a partner or family schedule.
- **Phase 4 — polish and iOS distribution.** TestFlight and broader iOS support. Notifications today are implemented for Android only.

## Status

In active development. The app runs on the Android emulator. A nurse on iPhone is the intended first real-world tester; iOS notification support and TestFlight are still ahead.

## Built with Grok + Cursor

LifeShift's product direction and planning live in a Grok project. The Flutter app is written and iterated in Cursor.

## Source

The full source is in a private repository and is available to reviewers on request.
