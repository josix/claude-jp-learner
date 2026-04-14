# Reviews Schema

File: `storage/reviews.json`
Root key: `reviews` (array of review entries)

Each entry records one `/jp-review` invocation — the learner's answer, the corrected version, and coaching feedback.

## Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique review ID (e.g., `"review_001"`) |
| `user_id` | string | References `users.id` |
| `task_id` | string | The speaking/writing task this answer was for |
| `answer_text` | string | The learner's original Japanese answer |
| `corrected_text` | string | Grammatically corrected version (minimal changes) |
| `natural_text` | string | A more natural/native-sounding version of the same meaning |
| `mistakes` | object[] | Identified errors (see Mistake Object below) |
| `advice` | string | Brief coaching advice (1–3 sentences) summarizing key takeaways |
| `created_at` | string | ISO 8601 timestamp of when the review was created |

## Mistake Object

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | Error category: `"grammar"`, `"vocab"`, `"particle"`, `"conjugation"`, `"naturalness"` |
| `original` | string | The erroneous phrase from `answer_text` |
| `correction` | string | The corrected phrase |
| `explanation_zh` | string | Brief explanation in Chinese |

## Example

```json
{
  "id": "review_001",
  "user_id": "user_001",
  "task_id": "speak_001_20260413",
  "answer_text": "私は学生です。日本語を勉強するが好きです。",
  "corrected_text": "私は学生です。日本語を勉強するのが好きです。",
  "natural_text": "学生です。日本語の勉強が好きです。",
  "mistakes": [
    {
      "type": "grammar",
      "original": "勉強するが好き",
      "correction": "勉強するのが好き",
      "explanation_zh": "動詞後接「が好き」時，需要加「の」將動詞名詞化：〜するのが好きです。"
    }
  ],
  "advice": "記得用「〜するのが好き」而不是「〜するが好き」。整體表達清楚，再多練習自然語序就能進步！",
  "created_at": "2026-04-13T21:00:00Z"
}
```
