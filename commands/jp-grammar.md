---
description: "Run a grammar pattern training session tailored to your current week focus and recent performance."
argument-hint: "[pattern?]"
---

# /jp-grammar

## Purpose

Study and practice one or two grammar patterns with full Chinese explanations, example sentences, and a production prompt. Sessions adapt based on whether the pattern is new (introduce mode) or previously seen (reinforce mode).

## Inputs

- **pattern** (optional string): Specific grammar pattern to study (e.g., `〜です`, `〜が好きです`). If omitted, Planner selects based on the current week and recurring mistakes.

## Action

Delegate to **Planner** agent, which will:

1. Read the user profile, progress, and current week plan from `storage/users.json` and `storage/progress.json`.
2. If `pattern` is specified, find the matching item in `data/grammar.json`.
3. Otherwise, call `select-grammar-items` with `level`, `current_week_focus`, and `recent_performance`.
4. Receive 1–2 grammar items with `session_mode` and `selection_reason`.
5. Run the grammar session for each item:
   - **Introduce mode:** Full explanation (Chinese), all example sentences, then practice prompt.
   - **Reinforce mode:** Skip long explanation; show 2 examples; jump to practice prompt; offer explanation on request.

## Output Format

For each grammar pattern:

```
Grammar: 〜が好きです / 〜が嫌いです [N5]
Mode: Reinforce (you've seen this before)
Selected because: matches your recent mistake — omitting の before が好き

Examples:
  1. 音楽が好きです。 → 我喜歡音樂。
  2. 日本語を話すことが好きです。 → 我喜歡說日語。

Practice prompt:
說說你的喜好：你喜歡什麼食物？用「〜が好きです」造3句話。

[Type your answer below, then run /jp-review to get feedback]
```

## Completion Behavior

After the practice prompt, wait for the learner's response. Once they submit their sentences, recommend `/jp-review <their_answer>` for correction. Then prompt `/jp-complete <task_id> <rating>` to save progress.
