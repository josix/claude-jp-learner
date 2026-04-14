---
description: "Mark a task as completed, record your self-rating, and update your progress and streak."
argument-hint: "<task_id> <self_rating> [note]"
---

# /jp-complete

## Purpose

Record that you've finished a task. This is the main mechanism for updating your learning data — streaks, mastery tracking, and recurring mistake detection all depend on this command being called after each task.

## Inputs

- **task_id** (required string): The task ID from today's plan (shown in `/jp-today`). Format: `{type}_{content_ref}_{YYYYMMDD}`, e.g., `vocab_003_20260413`.
- **self_rating** (required integer 1–5): How well did this task go?
  - 1 = Very hard — barely understood
  - 2 = Hard — struggled significantly
  - 3 = Okay — understood with effort
  - 4 = Good — mostly comfortable
  - 5 = Easy — fully confident
- **note** (optional string): Any observation, e.g., "Kept mixing は and が" or "This felt much easier than last week".

## Action

Delegate to **ProgressTracker** agent, which will:

1. Read the current `storage/daily_state.json` to verify `task_id` exists in `assigned_tasks`.
2. Read `storage/progress.json` for the user's current streak and mastery state.
3. Call `update-progress` with `user_id`, `task_id`, `completion: true`, `self_rating`, `note`, and any `mistakes_observed` extracted from the note.
4. Apply streak logic, mastery promotion/demotion, and recurring mistake detection.
5. Write updated records to `storage/progress.json` and `storage/daily_state.json`.
6. Return a confirmation with any mastery changes or recurring mistake alerts.

## Output Format

```
Task completed: vocab_003 (すみません)
Self-rating: 2/5

Streak: 6 days (keep it going!)
Mastery changes: none

Recurring mistake detected: "すみません vs ごめんなさい confusion" — now added to your active review queue.

Tomorrow's carry-forward: Review すみません vs ごめんなさい difference.
```

If the task_id is not found in today's assigned tasks, show an error and list the available task IDs.

## Completion Behavior

After saving, display the number of tasks remaining in today's plan: "X of Y tasks completed today." If all core tasks are done, show a congratulation message and suggest `/jp-weekly` if it's the end of the week (day 7).
