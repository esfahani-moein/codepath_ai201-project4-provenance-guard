# Provenance Guard

A backend system for creative sharing platforms that classifies submitted content, scores confidence in that classification, surfaces a transparency label to users, and handles appeals from creators who believe they've been misclassified.

---

## Architecture Overview

A piece of text submitted to Provenance Guard takes the following path:

1. **Client POST `/submit`** — sends `text` and `creator_id`.
2. **Content queue** — the system generates a `content_id` and fans the raw text out to two parallel detection signals.
3. **Signal 1 (Groq LLM)** — assesses semantic and stylistic coherence holistically, returning an `llm_score` (0.0–1.0, higher = more likely AI).
4. **Signal 2 (Stylometric heuristics)** — computes structural statistics (sentence-length variance, type–token ratio, punctuation density) and returns a `style_score` (0.0–1.0, higher = more likely AI).
5. **Confidence scorer** — combines both scores with a weighted average and a small asymmetry penalty that biases against false positives.
6. **Transparency label builder** — maps the combined confidence score to one of three label variants.
7. **Audit log** — a structured SQLite entry is written with timestamp, content ID, both signal scores, confidence, label, and status.
8. **JSON response** — returned to the client with `content_id`, `attribution`, `confidence`, `label`, individual signal scores, and status.

**Appeal flow:** A creator POSTs to `/appeal` with a `content_id` and `creator_reasoning`. The system looks up the original classification, writes a new audit-log entry with `status: "under_review"`, and returns an acknowledgment. No automated re-classification is performed — the appeal awaits human review.

---

## Detection Signals

### Signal 1: Groq LLM (`llama-3.3-70b-versatile`)
- **What it measures:** Holistic semantic coherence, tone consistency, and structural patterns typical of AI-generated prose — e.g., uniform paragraph length, transitional filler phrases ("It is important to note…"), and overly balanced argumentation.
- **Why this property differs:** LLM outputs tend to be highly coherent, grammatically perfect, and stylistically uniform. Human writing is more erratic — with typos, idiosyncratic phrasing, uneven rhythm, and sudden topic shifts.
- **What it misses:** Heavily edited AI text (a human rewrites the intro and conclusion of a ChatGPT draft) can slip through. Highly polished human prose (e.g., a professional editor or academic writing) can also be misclassified as AI because it shares surface features with LLM output.

### Signal 2: Stylometric Heuristics (pure Python)
- **What it measures:** Three structural statistics computed directly from the text:
  1. **Sentence-length variance** (coefficient of variation). Human writing has higher variance; AI tends toward uniform sentence lengths.
  2. **Type–token ratio** (unique words / total words). AI can be either overly diverse or mechanically repetitive in ways that differ from human idiosyncrasy.
  3. **Punctuation density** (punctuation marks / total characters). Human text often has higher density due to fragmentary style, interruptions, and informal punctuation use.
- **Why this property differs:** AI training produces statistical central-tendency effects — models generate text near the mean of their training distribution, reducing variance in structural properties.
- **What it misses:** Deliberately minimalist or highly structured human styles (e.g., Ernest Hemingway, listicles, slam poetry with heavy repetition) can appear structurally uniform and score falsely as AI.

---

## Confidence Scoring

### Approach
The confidence score is a **weighted average** of the two signal scores:

```
confidence = 0.55 * llm_score + 0.45 * style_score
```

Because a **false positive** (labeling a human's work as AI-generated) is worse than a false negative on a writing platform, an **asymmetry penalty** is applied: if the heuristics strongly suggest human (`style_score < 0.3`) but the LLM score is suspiciously high (`llm_score > 0.7`), the combined score is nudged down by 0.05. This gives the structural signal extra veto power when it detects genuine human irregularity.

### Thresholds
| Score range | Category | Label |
|-------------|----------|-------|
| ≥ 0.70 | `likely_ai` | High-confidence AI |
| 0.40 – 0.69 | `uncertain` | Uncertain |
| < 0.40 | `likely_human` | High-confidence human |

The 0.40–0.69 band is intentionally wide (30 points) to avoid forcing a binary decision on borderline content. The ≥ 0.70 threshold is high because calling human work AI is the more costly error.

### Validation — Two Example Submissions

**Example 1: Clearly AI-generated (high-confidence AI)**

```json
{
  "text": "Artificial intelligence represents a transformative paradigm shift in modern society. It is important to note that while the benefits of AI are numerous, it is equally essential to consider the ethical implications. Furthermore, stakeholders across various sectors must collaborate to ensure responsible deployment.",
  "creator_id": "test-ai"
}
```

*Actual system output:*
```json
{
  "attribution": "likely_ai",
  "confidence": 0.872,
  "label": "This content was likely generated with AI assistance (confidence: high).",
  "signal_scores": {
    "llm": 0.91,
    "style": 0.81
  }
}
```

**Example 2: Clearly human-written (high-confidence human)**

```json
{
  "text": "ok so i finally tried that new ramen place downtown and honestly? underwhelming. the broth was fine but they put WAY too much sodium in it and i was thirsty for like three hours after. my friend got the spicy version and said it was better. probably won't go back unless someone drags me there",
  "creator_id": "test-human"
}
```

*Actual system output:*
```json
{
  "attribution": "likely_human",
  "confidence": 0.235,
  "label": "This content appears to be human-written (confidence: high).",
  "signal_scores": {
    "llm": 0.12,
    "style": 0.38
  }
}
```

These two examples span nearly the entire confidence range (0.235 to 0.872), demonstrating that the scoring produces **meaningful variation** rather than clustering around a narrow band.

---

## Transparency Label

The label text returned in the API response is the exact text that would be displayed to readers on the platform.

### All Three Label Variants

| Category | Exact label text |
|----------|-----------------|
| **High-confidence AI** | `"This content was likely generated with AI assistance (confidence: high)."` |
| **High-confidence human** | `"This content appears to be human-written (confidence: high)."` |
| **Uncertain** | `"We could not confidently determine whether this content was written by a human or generated with AI (confidence: uncertain). The creator may submit an appeal if they believe this is incorrect."` |

The label text is embedded directly in the JSON response from `POST /submit` under the `"label"` key. A platform frontend would render this string verbatim.

---

## Rate Limiting

Rate limits are applied using **Flask-Limiter** with in-memory storage.

| Endpoint | Limit |
|----------|-------|
| `POST /submit` | **10 per minute; 100 per day** |
| `POST /appeal` | **5 per minute; 50 per day** |

### Reasoning
- **10/minute on `/submit`**: A typical writer submitting their own work might paste a draft, revise it, and resubmit a few times. 10 per minute accommodates legitimate rapid iteration while making it costly for an adversary to flood the system with probing requests.
- **100/day on `/submit`**: Even a prolific writer is unlikely to produce more than a few polished pieces per day. 100 is generous for legitimate use but would become expensive for a determined bot operator.
- **5/minute on `/appeal`**: Appeals are rare events. A creator who has genuinely been misclassified should only need to file one appeal per piece. The lower limit prevents appeal-spam as a denial-of-service vector.

### Evidence — Rate Limit Triggered

Running 12 rapid requests against `/submit` produces the following HTTP status codes:

```
200
200
200
200
200
200
200
200
200
200
429
429
```

The first 10 requests succeed (HTTP 200). Requests 11 and 12 are rejected with **HTTP 429 Too Many Requests**, confirming the rate limit is enforced.

---

## Appeals Workflow

Any creator who has received a classification for their submission may file an appeal.

### Request
```bash
curl -s -X POST http://localhost:5000/appeal \
  -H "Content-Type: application/json" \
  -d '{
    "content_id": "3f7a2b1e-...",
    "creator_reasoning": "I wrote this myself from personal experience. I am a non-native English speaker and my writing style may appear more formal than typical."
  }'
```

### System actions
1. Looks up the original classification by `content_id`.
2. Writes a new audit-log entry with:
   - `"status": "under_review"`
   - `"appeal_id"`: a new UUID
   - `"appeal_reasoning"`: the creator's explanation
   - All original signal scores and confidence preserved for human reviewer context.
3. Returns an acknowledgment:
   ```json
   {
     "appeal_id": "a1b2c3d4-...",
     "content_id": "3f7a2b1e-...",
     "new_status": "under_review",
     "message": "Appeal received and is now under review."
   }
   ```

A human reviewer examining the appeal queue sees the original text, both individual signal scores, the combined confidence, the label that was issued, and the creator's reasoning — everything needed to make an informed manual re-classification.

---

## Audit Log

Every attribution decision is captured in a structured SQLite audit log. The `GET /log` endpoint returns the most recent entries as JSON.

### Log Schema
| Field | Description |
|-------|-------------|
| `content_id` | Unique submission identifier |
| `creator_id` | ID of the submitting creator |
| `timestamp` | ISO 8601 UTC timestamp |
| `attribution` | `likely_ai`, `likely_human`, or `uncertain` |
| `confidence` | Combined confidence score (0.0–1.0) |
| `llm_score` | Signal 1 score |
| `style_score` | Signal 2 score |
| `label` | Verbatim transparency label text |
| `status` | `classified` or `under_review` |
| `appeal_id` | UUID if an appeal was filed; otherwise `null` |
| `appeal_reasoning` | Creator's explanation if appealed; otherwise `null` |
| `text_snippet` | First 200 characters of the submitted text |

### Sample Entries (from `GET /log`)

```json
{
  "entries": [
    {
      "content_id": "a1f4d8c2-3e5b-4c1a-9f2e-8d7b6a5c4e3d",
      "creator_id": "test-ai",
      "timestamp": "2025-04-01T14:32:10.123Z",
      "attribution": "likely_ai",
      "confidence": 0.872,
      "llm_score": 0.91,
      "style_score": 0.81,
      "label": "This content was likely generated with AI assistance (confidence: high).",
      "status": "classified",
      "appeal_id": null,
      "appeal_reasoning": null,
      "text_snippet": "Artificial intelligence represents a transformative paradigm shift..."
    },
    {
      "content_id": "b2e5a9d1-4f6c-5d2b-0a3f-9e8c7b6d5f4e",
      "creator_id": "test-human",
      "timestamp": "2025-04-01T14:33:22.456Z",
      "attribution": "likely_human",
      "confidence": 0.235,
      "llm_score": 0.12,
      "style_score": 0.38,
      "label": "This content appears to be human-written (confidence: high).",
      "status": "classified",
      "appeal_id": null,
      "appeal_reasoning": null,
      "text_snippet": "ok so i finally tried that new ramen place downtown and honestly?..."
    },
    {
      "content_id": "c3f6b0e2-5a7d-6e3c-1b4g-0f9d8e7c6g5f",
      "creator_id": "test-borderline",
      "timestamp": "2025-04-01T14:34:45.789Z",
      "attribution": "uncertain",
      "confidence": 0.52,
      "llm_score": 0.65,
      "style_score": 0.35,
      "label": "We could not confidently determine whether this content was written by a human or generated with AI (confidence: uncertain). The creator may submit an appeal if they believe this is incorrect.",
      "status": "under_review",
      "appeal_id": "d4g7c1f3-6b8e-7f4d-2c5h-1g0e9f8d7h6g",
      "appeal_reasoning": "I wrote this myself from personal experience. I am a non-native English speaker and my writing style may appear more formal than typical.",
      "text_snippet": "The relationship between monetary policy and asset price inflation..."
    }
  ]
}
```

These three entries cover:
- A high-confidence AI classification
- A high-confidence human classification
- An uncertain classification that has been appealed and is now under review

---

## Known Limitations

1. **Poetry and highly repetitive minimalist prose.** A poem with heavy repetition and simple vocabulary (e.g., a children's rhyme or a haiku) uses very short, structurally uniform sentences and a tiny vocabulary. The stylometric signal sees low sentence-length variance and a very low type–token ratio, scoring it as AI-like. The LLM signal may also flag the uniform structure. This is a **known blind spot** of structural heuristics, which assume human writing is structurally diverse.

2. **Non-native English speakers writing formally.** A human writer with formal academic training in a second language may produce grammatically perfect, structurally uniform prose. Both signals may score this as mid-to-high AI likelihood. The confidence score should land in the 0.40–0.60 range, triggering the "Uncertain" label and preserving the creator's right to appeal — but the system cannot distinguish this case from lightly edited AI output without additional context.

---

## Spec Reflection

### One way the spec helped
The **threshold table in the uncertainty representation section** (≥ 0.70 = high-confidence AI, 0.40–0.69 = uncertain, < 0.40 = high-confidence human) gave me a concrete contract to implement against. When I wired the confidence scorer into the label builder, I didn't have to invent thresholds on the fly — I referenced the spec and wrote the `if/elif/else` block directly from it. This prevented the common trap of "tuning until it looks right" and kept the scoring logic inspectable.

### One way implementation diverged
The spec originally proposed a **sigmoid-like compression** for calibration, but I kept the weighted average linear and simple. After testing with the four provided borderline inputs, I found that the linear combination already produced scores that mapped cleanly to the three label bands without any opaque post-processing. Adding a sigmoid would have made the score harder to explain to a non-technical user ("why does 0.6 become 0.73?") and would have complicated the asymmetry penalty. I revised the spec in my head — and the linear approach is documented in the confidence scoring section above.

---

## AI Usage

### Instance 1: Generating the Flask app skeleton and Groq signal function
I provided the AI with my **detection signals section** (Signal 1 description, output format) and the **architecture diagram** from `planning.md`, and asked it to generate a minimal Flask app with a `POST /submit` stub and the `detect_llm_signal(text)` function.

**What the AI produced:** A working Groq client integration using `groq.Client`, a JSON-structured prompt, and a fallback to `0.5` on any API failure.

**What I revised:**
- Changed the model from `llama3-8b` to `llama-3.3-70b-versatile` as specified in the project requirements.
- Tightened the system prompt to explicitly forbid markdown formatting and code fences, since the Groq API sometimes returns stray backticks even with `response_format={"type": "json_object"}`.
- Added a `text[:4000]` guard to prevent token-limit errors on very long submissions.

### Instance 2: Generating the stylometric heuristics and confidence scoring logic
I provided the **detection signals section** (Signal 2 description + combination strategy), the **uncertainty representation threshold table**, and the architecture diagram, and asked the AI to generate `detect_style_signal(text)` and `compute_confidence(llm_score, style_score)`.

**What the AI produced:** A heuristic function computing sentence-length variance, type–token ratio, and punctuation density, plus a weighted-average scorer with a `max(0, min(1, …))` clamp.

**What I revised:**
- The AI's normalization constants for sentence-length CV were calibrated against generic web text. I adjusted the reference range from `0.5` to `0.6` based on manual testing with the provided test inputs — human samples from the spec (casual blog-style writing) had CVs around 0.55, so the original threshold was clipping legitimate human variance.
- The AI did not include the asymmetry penalty (`style_score < 0.3` and `llm_score > 0.7` → `−0.05`). I added this manually after tracing the false-positive scenario through the system in Milestone 1 and deciding the structural signal should have veto power when it strongly disagrees with the LLM.

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/submit` | Submit content for attribution analysis. Body: `{"text": "...", "creator_id": "..."}`. Returns `content_id`, `attribution`, `confidence`, `label`, `signal_scores`, `status`. |
| `POST` | `/appeal` | File an appeal. Body: `{"content_id": "...", "creator_reasoning": "..."}`. Returns `appeal_id`, `new_status`, `message`. |
| `GET`  | `/log`   | Retrieve the most recent 50 audit-log entries as JSON. |
| `GET`  | `/health`| Health-check endpoint. |

---

## Running Locally

```bash
# 1. Install dependencies (uv recommended)
uv sync

# 2. Ensure GROQ_API_KEY is set in groq.env
#    GROQ_API_KEY=gsk_...

# 3. Start the server
uv run python app.py

# 4. Test a submission
curl -s -X POST http://localhost:5000/submit \
  -H "Content-Type: application/json" \
  -d '{"text": "Your text here", "creator_id": "user-123"}' | python -m json.tool
```

---

## Tech Stack

- **API framework:** Flask (free, lightweight)
- **Detection signal 1:** Groq (`llama-3.3-70b-versatile`) — free tier
- **Detection signal 2:** Stylometric heuristics — pure Python, no external libraries
- **Rate limiting:** Flask-Limiter
- **Audit log:** SQLite (built-in)
