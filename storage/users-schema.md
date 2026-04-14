# Users Schema

File: `storage/users.json`
Root key: `users` (array of user objects)

## Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique user identifier (e.g., `"user_001"`) |
| `name` | string | Display name of the learner |
| `goal` | string | Learning goal (e.g., `"Pass JLPT N4"`, `"Travel communication"`) |
| `level` | string | Current JLPT level: `"N5"`, `"N4"`, `"N3"` |
| `daily_minutes` | integer | Target study time per day in minutes |
| `focus_topics` | string[] | Preferred topic areas (e.g., `["greetings", "travel", "food"]`) |
| `streak_days` | integer | Consecutive days studied (incremented by `update-progress`) |
| `created_at` | string | ISO 8601 timestamp of profile creation |
| `preferences` | object | Learner preference settings (see below) |

## Preferences Object

| Field | Type | Description |
|-------|------|-------------|
| `preferred_topics` | string[] | Topics to prioritize in daily task selection |
| `preferred_feedback_style` | string | `"detailed"` or `"concise"` — controls review-answer verbosity |
| `preferred_language_of_explanation` | string | `"zh"` (Chinese) or `"en"` (English) for grammar/vocab explanations |
| `preferred_task_order` | string[] | Preferred ordering of task types, e.g., `["vocab", "listening", "speaking"]` |

## Example

```json
{
  "id": "user_001",
  "name": "Wilson",
  "goal": "Travel communication in Japan",
  "level": "N5",
  "daily_minutes": 30,
  "focus_topics": ["greetings", "travel", "food"],
  "streak_days": 5,
  "created_at": "2026-04-13T08:00:00Z",
  "preferences": {
    "preferred_topics": ["travel", "food"],
    "preferred_feedback_style": "detailed",
    "preferred_language_of_explanation": "zh",
    "preferred_task_order": ["vocab", "listening", "speaking"]
  }
}
```
