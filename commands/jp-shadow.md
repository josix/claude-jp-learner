---
description: "Run a shadowing drill to train pronunciation, rhythm, and natural speech patterns through structured repetition."
argument-hint: "[topic?]"
---

# /jp-shadow

## Purpose

Shadowing is the core technique for developing natural spoken Japanese. The learner repeats each sentence in 4 progressively challenging modes — from silent reading to recall from memory — building muscle memory for pronunciation, rhythm, and intonation.

## Inputs

- **topic** (optional string): Topic preference for source material — `greetings`, `travel`, `food`, `daily_life`. Defaults to today's plan focus.

## Action

Delegate to **SpeakingCoach** agent, which will:

1. Read the user profile from `storage/users.json` to determine level and topic preference.
2. Call `generate-shadowing-drill` with `level` and `topic`.
3. Receive the drill object with `sentences[]`, `overall_rhythm_note`, and `repetition_instructions`.
4. Guide the learner sentence by sentence through the 4-step repetition protocol.

## Output Format

```
Shadowing Drill — 自己紹介 (Greetings topic, N5)
Source: Self-Introduction passage

Overall rhythm: Keep a steady, polite pace. Short pause between sentences.

Repetition protocol for each sentence:
  Step 1: Read silently and absorb the rhythm.
  Step 2: Echo immediately — say it right after reading.
  Step 3: Shadow — say it while reading simultaneously.
  Step 4: Recall — cover the text and say from memory.

---

Sentence 1/6: はじめまして。
Chinese: 初次見面。
Rhythm note: Short and crisp. Falling tone on て.
Focus: Greeting formula — memorize as a complete chunk.

[Go through Steps 1–4, then signal when ready for next sentence]
```

Proceed sentence by sentence. After each, ask: "Ready for the next? (yes / repeat)"

After all sentences:
```
Full pass complete! Now try the whole passage as one continuous shadow.
```

## Completion Behavior

After the full-passage shadow, prompt the learner: "How did that feel? Run `/jp-complete <task_id> <rating>` to save this session. Rating: 1 = struggled with rhythm, 5 = felt very natural."
