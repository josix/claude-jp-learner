---
description: "Generate today's personalized study task list based on current week focus, recent progress, and available time."
argument-hint: "[available_minutes?]"
---

# /jp-today

## Purpose

Show the learner exactly what to study today. This command reads the current week in the study plan, checks yesterday's carry-forward recommendations, and produces a concrete, time-bounded task list.

Run this at the start of every study session.

## Inputs

- **available_minutes** (optional integer): Override today's time budget. If not provided, defaults to `user_profile.daily_minutes`.

If no user profile exists, prompt the learner to run `/jp-init` first.

## Action

Delegate to **Planner** agent, which will:

1. Read the user profile from `storage/users.json` to get current week index and time budget.
2. Read `storage/progress.json` to check current `active_vocab_ids`, `active_grammar_ids`, and `recurring_mistakes`.
3. Read `storage/daily_state.json` to find yesterday's `carry_forward_recommendation` (if any).
4. Call `generate-daily-tasks` with the above context to produce today's ordered task list.
5. Write the new session stub to `storage/daily_state.json` (with today's date, `assigned_tasks`, and `plan_id`).

## Output Format

Display the task list as a numbered, interactive plan:

```
Today's Study Plan — Week X, Day Y
Time budget: 30 minutes

1. [Vocab] こんにちは, ありがとう, すみません — 10 min (CORE)
2. [Listening] 自己紹介 — Self-Intro at Work — 15 min (CORE)
3. [Speaking] 30-second self-introduction — 5 min (BONUS)

Carry-forward from yesterday: Review は vs が particle usage.
```

After presenting the list, tell the learner which commands to run for each task type:
- Vocab → `/jp-vocab`
- Grammar → `/jp-grammar`
- Listening → `/jp-listen`
- Shadowing → `/jp-shadow`
- Speaking → `/jp-speak`
- Complete a task → `/jp-complete <task_id> <rating>`

## Completion Behavior

After displaying the plan, wait for the learner to start their first task. Do not begin tasks automatically — let the learner choose their order.
