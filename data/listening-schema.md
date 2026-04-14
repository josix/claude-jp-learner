# Listening Schema

File: `data/listening.json`
Root key: `listening` (array of listening drill items)

## Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique listening item identifier (e.g., `"listen_001"`) |
| `title` | string | Descriptive title in English with Japanese subtitle (e.g., `"Self-Introduction at Work"`) |
| `level` | string | JLPT level: `"N5"`, `"N4"`, `"N3"` |
| `topic` | string | Topic category: `"greetings"`, `"food"`, `"travel"`, `"daily_life"`, `"work"` |
| `duration_seconds` | integer | Approximate audio duration in seconds (used for time budgeting) |
| `transcript_jp` | string | Full Japanese transcript of the listening passage |
| `transcript_zh` | string | Full Chinese translation of the transcript |
| `key_vocab` | string[] | Important vocabulary words/phrases appearing in the passage |
| `questions` | object[] | Comprehension questions (see Question Object below) |

## Question Object (within `questions`)

| Field | Type | Description |
|-------|------|-------------|
| `q` | string | Comprehension question in Japanese |
| `a` | string | Model answer in Japanese |

## Notes

- `transcript_jp` may use `\n` to separate speaker turns in dialogue.
- `key_vocab` lists items that appear in `data/vocab.json` where possible, enabling cross-linking.
- `duration_seconds` is used by `generate-listening-drill` to filter drills that fit the learner's available time.
- Agents should present the transcript in segments and ask comprehension questions before revealing the full translation.

## Example

```json
{
  "id": "listen_001",
  "title": "自己紹介 — Self-Introduction at Work",
  "level": "N5",
  "topic": "greetings",
  "duration_seconds": 45,
  "transcript_jp": "はじめまして。わたしはリンと申します。",
  "transcript_zh": "初次見面。我叫林。",
  "key_vocab": ["はじめまして", "申します"],
  "questions": [
    { "q": "この人の名前は何ですか？", "a": "リンさんです。" }
  ]
}
```
