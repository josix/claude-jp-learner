---
description: "Initialize a new learner profile and generate a personalized 24-week Japanese study plan."
argument-hint: "[goal] [level] [daily_minutes]"
---

# /jp-init

## Purpose

Set up a brand-new learner profile for the jp-learner plugin. This command collects the learner's goals, current level, and available study time, then generates a complete 24-week structured learning path.

Run this command once when starting the plugin for the first time, or to reset and start a new learning cycle.

## Inputs

Collect the following from the learner, either from command arguments or by asking interactively:

- **goal** (string): What does the learner want to achieve? Examples: "Pass JLPT N4", "Travel communication", "Watch anime without subtitles".
- **level** (string): Current Japanese level — `N5` (beginner), `N4` (elementary), or `N3` (intermediate).
- **daily_minutes** (integer): How many minutes per day can the learner commit? Suggested options: 15, 30, 45, 60.
- **focus_topics** (string[]): Optional preferred topics. Offer choices: greetings, travel, food, daily_life, work. Default to all if not specified.
- **name** (string): Learner's name for personalization.

## Action

Delegate to **Planner** agent, which will:

1. Call `build-study-plan` with the collected inputs to generate the 24-week curriculum structure.
2. Create a new user object following the `storage/users-schema.md` format with a generated `id` (e.g., `user_001`), timestamp, and the generated study plan embedded.
3. Write the new user record to `storage/users.json` (append to the `users` array).
4. Initialize a blank progress record in `storage/progress.json` for the new user.

## Output Format

After completion, display:

1. A welcome message addressing the learner by name.
2. A summary of their profile (level, goal, daily commitment).
3. A visual overview of the 24-week plan broken into 3 phases:
   - Weeks 1–8: Foundation (vocab + listening)
   - Weeks 9–16: Structure (grammar + shadowing)
   - Weeks 17–24: Production (speaking + review)
4. The task counts for week 1 (so the learner knows what to expect on day 1).
5. A prompt to run `/jp-today` to start their first session.

## Completion Behavior

After the profile is saved, confirm: "Your profile has been saved. Run `/jp-today` to begin your first session!"

If a profile for the same name already exists, ask the learner if they want to overwrite or create a second profile.
