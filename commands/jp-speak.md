---
description: "Complete a structured speaking task with scaffolding hints, target grammar patterns, and a timer target."
argument-hint: "[topic?] [duration?]"
---

# /jp-speak

## Purpose

Practice free production — speaking (or writing) in Japanese in response to a real-world prompt. The task provides hints and target patterns to scaffold the learner, then reveals a sample answer after they submit for comparison.

## Inputs

- **topic** (optional string): Topic preference — `greetings`, `travel`, `food`, `daily_life`. Defaults to today's plan focus.
- **duration** (optional integer): Target speaking duration in seconds. Used to select an appropriately scoped task.

## Action

Delegate to **SpeakingCoach** agent, which will:

1. Read the user profile from `storage/users.json` to get level, topic preferences, and current weak patterns.
2. Call `generate-speaking-prompt` with `level`, `topic`, `duration_target`, and `show_sample: false`.
3. Present the task to the learner with hints and timer guidance.
4. Wait for the learner to submit their answer.
5. Reveal the `sample_answer_jp` for self-comparison.
6. Recommend running `/jp-review` on their answer for detailed correction.
7. Call `update-progress` to record task completion.

## Output Format

```
Speaking Task — Topic: Greetings | Level: N5
Target: ~30 seconds (~3–5 sentences)

Prompt: 用日語做一段30秒的自我介紹。包含：你的名字、你來自哪裡、你的職業或身份、你學日語的理由。

Hints — you can start with these:
  1. はじめまして、〜と申します。
  2. 〜から来ました。
  3. 〜をしています。
  4. 日本語を勉強している理由は〜です。

Target patterns to use: 〜と申します, 〜から来ました, 〜をしています

[Type or paste your Japanese answer below]
```

After the learner submits:
```
Sample answer (for reference):
はじめまして、ウィルソンと申します。台湾から来ました...

How did you do? Run /jp-review <your_answer> for personalized correction.
Follow-up: どうして日本語を勉強し始めましたか？
```

## Completion Behavior

After revealing the sample answer, prompt: "Run `/jp-complete <task_id> <rating>` to save your speaking session. Then try `/jp-review <your_answer>` for detailed feedback."
