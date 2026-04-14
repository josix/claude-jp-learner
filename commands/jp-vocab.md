---
description: "Run a vocabulary training session with items selected for your level, topic, and current mistake patterns."
argument-hint: "[count?] [topic?]"
---

# /jp-vocab

## Purpose

Deliver a focused vocabulary training session. Items are selected to maximize relevance — prioritizing words the learner has recently struggled with, then high-frequency items matching their level and topic preference.

## Inputs

- **count** (optional integer): Number of vocabulary items to cover. Defaults to the number from today's study plan (typically 3–7).
- **topic** (optional string): Narrow to a specific topic: `greetings`, `travel`, `food`, `daily_life`, `work`. Defaults to the learner's `preferred_topics`.

## Action

Delegate to **Planner** agent, which will:

1. Read the user profile and progress from `storage/users.json` and `storage/progress.json`.
2. Call `select-vocab-items` with `level`, `topic`, `count`, and `recent_mistakes` from the progress record.
3. Receive the ordered list of vocab items with `selection_reason` and `drill_mode`.
4. Present the items in an interactive drill session based on each item's `drill_mode`:
   - `recognition`: Show kana + meaning, then example sentence. Ask learner to confirm understanding.
   - `production`: Show Chinese meaning only. Ask learner to produce the Japanese.
   - `usage`: Show the word. Ask learner to use it in an original sentence.

## Output Format

For each vocabulary item, display:

```
[Item 1/5] — recognition mode
Kana: こんにちは
Meaning: 你好（白天打招呼用）
Example: こんにちは、田中さん！→ 你好，田中先生！

Do you know this word? (yes/no/not sure)
```

After all items:
- Summary: X/Y items felt confident (rated themselves 4–5)
- Prompt the learner to run `/jp-complete <task_id> <rating>` to save their progress.

## Completion Behavior

After the drill, remind the learner: "Run `/jp-complete <task_id> <your_rating>` to save today's vocab session. Rating 1 = very hard, 5 = very easy."
