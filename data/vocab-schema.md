# Vocab Schema

File: `data/vocab.json`
Root key: `vocab` (array of vocabulary items)

## Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique vocab identifier (e.g., `"vocab_001"`) |
| `kana` | string | Hiragana/katakana reading of the word |
| `kanji` | string | Kanji form of the word (empty string `""` if none) |
| `romaji` | string | Romanized pronunciation for reference |
| `meaning_zh` | string | Chinese meaning and usage notes |
| `level` | string | JLPT level: `"N5"`, `"N4"`, `"N3"` |
| `topic` | string | Topic category: `"greetings"`, `"food"`, `"travel"`, `"basics"`, `"daily_life"`, `"work"` |
| `example_jp` | string | Example sentence in Japanese |
| `example_zh` | string | Chinese translation of the example sentence |

## Notes

- `kana` is required and is the primary lookup key for selection.
- `kanji` may be empty for words with no kanji form (e.g., こんにちは).
- `meaning_zh` may include usage clarifications, register notes (formal/informal), or comparisons with similar words.
- `topic` is used by `select-vocab-items` to filter by learner preference.
- `level` is used to match the learner's current JLPT target level.

## Example

```json
{
  "id": "vocab_003",
  "kana": "すみません",
  "kanji": "済みません",
  "romaji": "sumimasen",
  "meaning_zh": "對不起／打擾一下／不好意思（多用途禮貌用語）",
  "level": "N5",
  "topic": "greetings",
  "example_jp": "すみません、駅はどこですか？",
  "example_zh": "不好意思，請問車站在哪裡？"
}
```
