---
description: "Get detailed correction and coaching on a Japanese answer you wrote or spoke."
argument-hint: "<answer_text> [target_pattern?]"
---

# /jp-review

## Purpose

Submit a Japanese answer (from a speaking, grammar, or listening summary task) for expert correction. The review provides: a minimal correction that preserves your style, a natural native version, categorized mistakes with Chinese explanations, and targeted coaching advice.

The review is saved to `storage/reviews.json` for long-term mistake tracking.

## Inputs

- **answer_text** (required string): Your Japanese answer text. Can be a full sentence, a paragraph, or a short conversation.
- **target_pattern** (optional string): The grammar pattern you were trying to practice (e.g., `〜が好きです`). If provided, the review will specifically check whether you used it correctly.

## Action

Delegate to **SpeakingCoach** agent, which will:

1. Read the user profile from `storage/users.json` to get `expected_level` and language preference.
2. Read `storage/progress.json` to check `recurring_mistakes` (so the review can flag patterns that have appeared before).
3. Call `review-answer` with `answer_text`, `expected_level`, `target_patterns`, `user_id`, and `task_id`.
4. Receive the review object with `corrected_text`, `natural_text`, `mistakes[]`, `advice`, and `target_pattern_check`.
5. Append the review record to `storage/reviews.json`.
6. Present the review to the learner in a structured, encouraging format.

## Output Format

```
Answer Review

Your answer: 私は学生です。日本語を勉強するが好きです。

Corrected: 私は学生です。日本語を勉強するのが好きです。
  (Changed: 勉強するが → 勉強するのが)

Natural version: 学生です。日本語の勉強が好きです。

Mistakes found:
  [Grammar] 勉強するが好き → 勉強するのが好き
  説明: 動詞接「が好き」時，需要用「の」將動詞名詞化。

Target pattern check: 〜が好きです — used incorrectly (missing の)

Advice: 整體很好！記住「〜するのが好き」這個固定搭配。下次試著用更自然的名詞化形式。
```

## Completion Behavior

After displaying the review, ask: "Would you like to try rewriting the sentence with the correction in mind? (yes/no)"

If yes, accept the revised answer and provide brief confirmation ("Much better! The の is now in the right place.").

Remind the learner to run `/jp-complete <task_id> <rating>` if they haven't already done so for the associated task.
