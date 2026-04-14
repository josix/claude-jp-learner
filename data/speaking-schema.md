# Speaking Schema

File: `data/speaking.json`
Root key: `speaking` (array of speaking task items)

## Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique speaking task identifier (e.g., `"speak_001"`) |
| `prompt_zh` | string | Task prompt written in Chinese, describing what the learner should say and for how long |
| `level` | string | JLPT level: `"N5"`, `"N4"`, `"N3"` |
| `topic` | string | Topic category: `"greetings"`, `"food"`, `"travel"`, `"daily_life"`, `"work"` |
| `duration_target_seconds` | integer | Target speaking duration in seconds |
| `hints` | string[] | Sentence starters and scaffolding phrases in Japanese to help the learner begin |
| `target_patterns` | string[] | Grammar patterns the learner should try to include (used by `review-answer` for assessment) |
| `sample_answer_jp` | string | A model answer in natural Japanese (shown after the learner attempts the task) |

## Notes

- `prompt_zh` is in Chinese because the plugin targets Chinese-speaking learners. The learner reads this and responds in Japanese.
- `hints` should be partial sentences or starters, not complete answers.
- `target_patterns` cross-references grammar IDs or pattern strings from `data/grammar.json`.
- `sample_answer_jp` is revealed only after the learner submits their answer, to avoid anchoring.
- `duration_target_seconds` guides the learner on expected length and is used by `generate-speaking-prompt` for time filtering.

## Example

```json
{
  "id": "speak_001",
  "prompt_zh": "用日語做一段30秒的自我介紹。包含：你的名字、你來自哪裡、你的職業。",
  "level": "N5",
  "topic": "greetings",
  "duration_target_seconds": 30,
  "hints": [
    "はじめまして、〜と申します。",
    "〜から来ました。",
    "〜をしています。"
  ],
  "target_patterns": ["〜と申します", "〜から来ました", "〜をしています"],
  "sample_answer_jp": "はじめまして、ウィルソンと申します。台湾から来ました。エンジニアをしています。"
}
```
