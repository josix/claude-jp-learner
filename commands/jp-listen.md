---
description: "Run a structured listening comprehension drill with vocabulary preview, staged transcript, and comprehension questions."
argument-hint: "[topic?] [duration?]"
---

# /jp-listen

## Purpose

Build listening comprehension through a structured 5-stage drill. The learner previews key vocabulary, reads the transcript in segments (simulating listening), answers comprehension questions, and finally writes a summary.

## Inputs

- **topic** (optional string): Topic preference — `greetings`, `travel`, `food`, `daily_life`. Defaults to today's plan topic.
- **duration** (optional integer): Maximum drill duration in seconds. Used to select a passage of appropriate length.

## Action

Delegate to **Planner** agent, which will:

1. Read the user profile from `storage/users.json` to get level and topic preferences.
2. Call `generate-listening-drill` with `level`, `topic`, and `duration_target`.
3. Receive the structured drill object with `pre_vocab`, `transcript_segments`, `comprehension_questions`, and `summary_task`.
4. Guide the learner through the 5 stages interactively.

## Output Format — 5 Stages

**Stage 1 — Vocabulary Preview:**
```
Before we start, let's review these key words:
1. はじめまして — 初次見面 | はじめまして、よろしくお願いします。
2. 申します — （謙遜說法）我叫... | わたしはリンと申します。
[Continue for all pre_vocab items]
```

**Stage 2 — First Pass (read without translation):**
```
Read through the passage. Note what you understand — no peeking at the Chinese yet.

[Segment 1]: はじめまして。わたしはリンと申します。台湾から来ました。
[Segment 2]: 今日からよろしくお願いします。日本語はまだ勉強中ですが、頑張ります。
```

**Stage 3 — Comprehension Questions:**
Present each question. Wait for learner's Japanese answer before showing the model answer.

**Stage 4 — Second Pass with Full Text:**
Reveal the full transcript again. Learner compares to their comprehension.

**Stage 5 — Summary Task:**
```
Now summarize this passage in 2–3 Japanese sentences.
Run /jp-review <your_summary> for feedback.
```

## Completion Behavior

After the summary task, prompt the learner to run `/jp-complete <task_id> <rating>`. Rating should reflect overall comprehension confidence (1 = understood very little, 5 = understood almost everything).
