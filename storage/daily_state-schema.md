# Daily State Schema

File: `storage/daily_state.json`
Root key: `sessions` (array of daily session objects)

## Fields

| Field | Type | Description |
|-------|------|-------------|
| `user_id` | string | References `users.id` |
| `date` | string | ISO 8601 date string (e.g., `"2026-04-13"`) |
| `plan_id` | string | Reference to the active study plan week (e.g., `"week_01"`) |
| `assigned_tasks` | object[] | All tasks assigned for the day (see Task Object below) |
| `completed_tasks` | string[] | Array of task IDs the learner completed |
| `self_ratings` | object[] | Per-task self-assessments (see Rating Object below) |
| `weak_points` | string[] | Topics or patterns the learner struggled with today |
| `notes` | string[] | Optional free-text notes from the learner |
| `carry_forward_recommendation` | string | Suggested focus for next session based on today's weak points |

## Task Object (within `assigned_tasks`)

| Field | Type | Description |
|-------|------|-------------|
| `task_id` | string | Unique task identifier (e.g., `"vocab_001_20260413"`) |
| `type` | string | `"vocab"`, `"grammar"`, `"listening"`, `"shadowing"`, `"speaking"` |
| `content_ref` | string | ID referencing item in `data/*.json` |
| `estimated_minutes` | integer | Estimated time for this task |

## Rating Object (within `self_ratings`)

| Field | Type | Description |
|-------|------|-------------|
| `task_id` | string | References a task in `assigned_tasks` |
| `rating` | integer | Self-rating 1–5 (1 = very hard, 5 = very easy) |
| `note` | string | Optional note about the difficulty |

## Example

```json
{
  "user_id": "user_001",
  "date": "2026-04-13",
  "plan_id": "week_01",
  "assigned_tasks": [
    { "task_id": "vocab_001_20260413", "type": "vocab", "content_ref": "vocab_001", "estimated_minutes": 10 },
    { "task_id": "listen_001_20260413", "type": "listening", "content_ref": "listen_001", "estimated_minutes": 15 }
  ],
  "completed_tasks": ["vocab_001_20260413"],
  "self_ratings": [
    { "task_id": "vocab_001_20260413", "rating": 3, "note": "Struggled with ありがとう vs すみません" }
  ],
  "weak_points": ["polite expressions"],
  "notes": ["Listened during commute"],
  "carry_forward_recommendation": "Review polite expressions tomorrow; add listening drill on greetings"
}
```
