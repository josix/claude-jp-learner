# Progress Schema

File: `storage/progress.json`
Root key: `progress` (array, one entry per user)

Merges `UserProgress` (completion counts, streaks) and `LearningProfile` (mastered/active item IDs, mistake patterns).

## Fields

| Field | Type | Description |
|-------|------|-------------|
| `user_id` | string | References `users.id` |
| `current_level` | string | Current assessed level: `"N5"`, `"N4"`, `"N3"` |
| `completed_vocab_count` | integer | Total vocabulary items completed across all sessions |
| `completed_grammar_count` | integer | Total grammar patterns completed |
| `completed_listening_count` | integer | Total listening drills completed |
| `completed_shadowing_count` | integer | Total shadowing drills completed |
| `completed_speaking_count` | integer | Total speaking tasks completed |
| `mastered_vocab_ids` | string[] | Vocab IDs rated 5 for 3+ consecutive sessions |
| `active_vocab_ids` | string[] | Vocab IDs currently in rotation (not yet mastered) |
| `mastered_grammar_ids` | string[] | Grammar IDs rated 5 for 3+ consecutive sessions |
| `active_grammar_ids` | string[] | Grammar IDs currently in rotation |
| `recurring_mistakes` | object[] | Patterns that have appeared as errors 2+ times (see below) |
| `listening_score_trend` | number[] | Last 7 session comprehension scores (0.0–1.0) |
| `speaking_score_trend` | number[] | Last 7 session speaking self-ratings (1–5, normalized) |
| `streak_days` | integer | Current consecutive days with at least one completed task |
| `last_updated_at` | string | ISO 8601 timestamp of last progress write |

## Recurring Mistake Object

| Field | Type | Description |
|-------|------|-------------|
| `pattern` | string | Description of the error pattern (e.g., `"mixing は and が"`) |
| `occurrence_count` | integer | How many times this has appeared across sessions |
| `first_seen_date` | string | ISO date when first recorded |
| `promoted_to_drill` | boolean | True if already added to active drills (triggered at count >= 2) |

## Promotion Rule

When `occurrence_count` reaches 2–3 for a recurring mistake, `update-progress` sets `promoted_to_drill: true` and adds the related grammar/vocab ID to `active_grammar_ids` or `active_vocab_ids` for targeted review.

## Example

```json
{
  "user_id": "user_001",
  "current_level": "N5",
  "completed_vocab_count": 25,
  "completed_grammar_count": 8,
  "completed_listening_count": 5,
  "completed_shadowing_count": 3,
  "completed_speaking_count": 4,
  "mastered_vocab_ids": ["vocab_001", "vocab_002"],
  "active_vocab_ids": ["vocab_003", "vocab_004", "vocab_005"],
  "mastered_grammar_ids": [],
  "active_grammar_ids": ["grammar_001", "grammar_002"],
  "recurring_mistakes": [
    {
      "pattern": "Omitting subject particle は in self-introductions",
      "occurrence_count": 2,
      "first_seen_date": "2026-04-10",
      "promoted_to_drill": true
    }
  ],
  "listening_score_trend": [0.6, 0.65, 0.7, 0.68, 0.75],
  "speaking_score_trend": [2.5, 3.0, 3.0, 3.5, 3.5],
  "streak_days": 5,
  "last_updated_at": "2026-04-13T20:00:00Z"
}
```
