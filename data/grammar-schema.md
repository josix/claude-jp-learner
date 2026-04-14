# Grammar Schema

File: `data/grammar.json`
Root key: `grammar` (array of grammar pattern items)

## Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique grammar identifier (e.g., `"grammar_001"`) |
| `pattern` | string | The grammar pattern in abstract form (e.g., `"〜です"`, `"〜が好きです"`) |
| `level` | string | JLPT level: `"N5"`, `"N4"`, `"N3"` |
| `explanation_zh` | string | Full Chinese explanation of the pattern, including structure, usage, and variants |
| `examples` | object[] | Array of example objects (see Example Object below) |
| `topic` | string | Topic area this grammar is most relevant to: `"basics"`, `"preferences"`, `"travel"`, `"daily_life"` |
| `practice_prompt` | string | Chinese-language prompt instructing the learner what to produce in order to practice this pattern |

## Example Object (within `examples`)

| Field | Type | Description |
|-------|------|-------------|
| `jp` | string | Japanese example sentence using the grammar pattern |
| `zh` | string | Chinese translation of the example |

## Notes

- `pattern` uses `〜` as a placeholder for variable content.
- `explanation_zh` should explain when to use the pattern, how to form it, and common mistakes.
- `practice_prompt` is what gets shown to the learner during a `/jp-grammar` session. It should guide production, not just recognition.
- `topic` is used by `select-grammar-items` to match learner's current focus area.

## Example

```json
{
  "id": "grammar_003",
  "pattern": "〜が好きです / 〜が嫌いです",
  "level": "N5",
  "explanation_zh": "表達喜歡或討厭某事物。注意動詞後需接「の」名詞化：〜することが好きです。助詞用「が」而非「を」。",
  "examples": [
    { "jp": "音楽が好きです。", "zh": "我喜歡音樂。" },
    { "jp": "日本語を話すことが好きです。", "zh": "我喜歡說日語。" }
  ],
  "topic": "preferences",
  "practice_prompt": "說說你的喜好：你喜歡什麼食物？用「〜が好きです」或「〜が嫌いです」造3句話。"
}
```
