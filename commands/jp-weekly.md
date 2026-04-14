---
description: "Generate a weekly review summary with performance stats, weak and strong areas, and a recommended focus for the coming week."
argument-hint: ""
---

# /jp-weekly

## Purpose

Review the past 7 days of study in one comprehensive report. This command surfaces patterns in your performance — what you're mastering, what keeps tripping you up, and what to focus on next week. Run this at the end of each study week.

## Inputs

No arguments required. The command reads all necessary data from storage.

If the user has fewer than 3 sessions in the past 7 days, still generate a review but note the low activity in the summary.

## Action

Delegate to **ProgressTracker** agent, which will:

1. Read `storage/users.json` to identify `user_id` and current week index.
2. Read `storage/daily_state.json` and collect all session records for the past 7 days.
3. Read `storage/reviews.json` and collect all reviews from the past 7 days.
4. Read `storage/progress.json` for current mastery state, recurring mistakes, and score trends.
5. Call `build-weekly-review` with the aggregated weekly data.
6. Present the full review report.

## Output Format

```
Weekly Review — Week 3 of 24
Period: April 7–13, 2026

Summary:
這週你完成了5天的學習，重點練習了打招呼詞彙和聽力。すみません的用法已經進步很多！
は和が的區別還需要多練習，下週我們會專門加強這個。連續學習6天，很棒！

Stats:
  Tasks completed: 12/15 (80%)
  Average self-rating: 3.2/5.0
  Streak days: 6

Weak areas:
  - は vs が particle usage (appeared 3× in weak points; 2 review mistakes)
    Action: Add dedicated は/が drill to next week's sessions

Strong areas:
  - Greeting vocabulary (avg rating 4.5/5 across 4 sessions)
    You've mastered: vocab_001 (こんにちは), vocab_002 (ありがとう)

Items retired (mastered): こんにちは, ありがとう
New items next week: 〜が好きです grammar, 〜に行きます grammar

Next week's focus: grammar+shadowing — emphasize は vs が distinction.
Recommended: Run /jp-grammar at least 3 times next week.
```

## Completion Behavior

After the review, prompt the learner: "Ready for next week? Run `/jp-today` to start week 4." If the weekly review reveals a very low completion rate (< 40%), gently ask if the daily time budget should be adjusted and offer to update the profile.
