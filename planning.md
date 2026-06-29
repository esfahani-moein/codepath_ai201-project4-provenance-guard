# Provenance Guard – Planning Document

## Architecture

```
                     ┌─────────────────┐
                     │   Client POST   │
                     │   /submit       │
                     │  {text, id}     │
                     └────────┬────────┘
                              │ raw text
                              ▼
                    ┌───────────────────┐
                    │  Content Queue     │
                    │  (content_id)      │
                    └─────────┬─────────┘
                              │ raw text
              ┌───────────────┼───────────────┐
              ▼                               ▼
     ┌─────────────────┐           ┌─────────────────┐
     │   Signal 1:      │           │   Signal 2:      │
     │   Groq LLM       │           │   Stylometric    │
     │   (semantic)     │           │   Heuristics     │
     │   llm_score      │           │   style_score    │
     │   0.0 – 1.0      │           │   0.0 – 1.0      │
     └────────┬────────┘           └────────┬────────┘
              │ score 0–1                    │ score 0–1
              └───────────────┬───────────────┘
                              ▼
                    ┌───────────────────┐
                    │ Confidence Scorer  │
                    │ weighted average   │
                    │   confidence       │
                    │   0.0 – 1.0        │
                    └─────────┬─────────┘
                              │ confidence
              ┌───────────────┼───────────────┐
              ▼                               ▼
     ┌─────────────────┐           ┌─────────────────┐
     │  Transparency   │           │   Audit Log     │
     │  Label Builder │           │  (JSON/SQLite)  │
     │  (3 variants)   │           │  structured     │
     └────────┬────────┘           └─────────────────┘
              │ label text
              ▼
     ┌─────────────────┐
     │  JSON Response   │
     │  {id, attr,      │
     │   conf, label}   │
     └─────────────────┘


                     ┌─────────────────┐
                     │   Client POST   │
                     │   /appeal       │
                     │  {content_id,   │
                     │   reasoning}    │
                     └────────┬────────┘
                              │ content_id
                              ▼
                    ┌───────────────────┐
                    │ Lookup Original     │
                    │ Classification      │
                    └─────────┬─────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼                               ▼
     ┌─────────────────┐           ┌─────────────────┐
     │  Update Status  │           │   Audit Log     │
     │  → "under_review"│           │  Appeal entry   │
     └────────┬────────┘           └─────────────────┘
              │
              ▼
     ┌─────────────────┐
     │  JSON Response   │
     │  {appeal_id,      │
     │   new_status}     │
     └─────────────────┘
```

**Submission flow narrative:** A client sends `POST /submit` with `text` and `creator_id`. The system generates a `content_id`, fans the raw text out to both detection signals in parallel. The Groq signal returns a semantic `llm_score` (0–1) based on the model's assessment of whether the prose reads as human or AI-generated. The stylometric signal returns a `style_score` (0–1) derived from statistical properties of the text. The confidence scorer weights and combines these two scores into a single `confidence` score, which is then mapped to one of three transparency labels. Finally, a structured audit-log entry is written and the JSON response is returned.

**Appeal flow narrative:** A creator sends `POST /appeal` with a `content_id` and `creator_reasoning`. The system looks up the original classification record, flips its status to `"under_review"`, appends an appeal entry to the audit log, and returns an acknowledgment with the new status. No automated re-classification occurs — the appeal awaits human review.

---

## 1. Detection Signals

### Signal 1 – Groq LLM (semantic / stylistic coherence)
- **What it measures:** Holistic semantic coherence, tone consistency, and structural patterns typical of AI-generated prose (e.g., uniform paragraph length, transitional phrases like "It is important to note…").
- **Output format:** A float `llm_score` between 0.0 and 1.0, where higher values indicate higher likelihood of AI generation. Derived from a prompt that asks the model to return a structured JSON assessment.
- **Why this property differs:** LLM outputs tend to be highly coherent, grammatically perfect, and stylistically uniform. Human writing is more erratic — with typos, idiosyncratic phrasing, and uneven rhythm.
- **Blind spot:** The LLM can be fooled by heavily edited AI text or by highly polished human writing (e.g., a professional editor's prose). It also struggles with non-English idioms translated into English.

### Signal 2 – Stylometric Heuristics (structural statistics)
- **What it measures:** Three pure-Python metrics computed directly from the text:
  1. **Sentence-length variance** (coefficient of variation). Human writing has higher variance; AI tends toward uniform sentence lengths.
  2. **Type–token ratio** (unique words / total words). Human writing is often more idiosyncratic and repetitive in distinct ways, while AI can be overly diverse or overly repetitive.
  3. **Punctuation density** (punctuation marks / total characters). AI text often has lower density due to its preference for longer, flowing sentences.
- **Output format:** A float `style_score` between 0.0 and 1.0, produced by normalizing each metric against empirically tuned reference ranges and averaging.
- **Why this property differs:** AI training produces statistical central-tendency effects — models generate text near the mean of their training distribution, reducing variance in structural properties.
- **Blind spot:** Deliberately minimalist or highly structured human styles (e.g., Ernest Hemingway, listicles, slam poetry) can appear structurally uniform and thus score falsely as AI.

### Combination strategy
- **Weighted average** with a small asymmetry penalty. Because a false positive (human labeled as AI) is worse on a writing platform than a false negative, the human-prior signal (heuristics) gets a slightly elevated weight when it strongly disagrees with the LLM.
- Formula (simplified): `confidence = 0.55 * llm_score + 0.45 * style_score`, with a 0.05 downward nudge applied when `style_score < 0.3` and `llm_score > 0.7` (a heuristic strongly suggesting human, overridden by a suspiciously high LLM score — we bias toward caution).

---

## 2. Uncertainty Representation

### What does a confidence score of 0.6 mean?
A score of 0.6 means "weakly likely AI." The system is not sure. Both signals lean AI, but at least one is below a strong threshold. To a user, this maps to the **"Uncertain"** transparency label, not the high-confidence AI label. The score is designed so that values in the 0.40–0.60 range represent genuine ambiguity.

### Calibration approach
- Raw signal scores are first clamped to [0, 1].
- The weighted average is computed.
- A sigmoid-like compression is **not** applied — the linear weighted average is kept intentionally simple and inspectable. Calibration is achieved by tuning the weights and thresholds on representative test inputs rather than by opaque post-processing.

### Thresholds separating label variants
| Score range | Label category | Meaning |
|-------------|----------------|---------|
| ≥ 0.70 | High-confidence AI | Both signals strongly agree on AI. |
| 0.40 – 0.69 | Uncertain | Mixed or weak signals; genuine ambiguity. |
| < 0.40 | High-confidence Human | Both signals lean human, or heuristic strongly disagrees with a high LLM score. |

The 0.40–0.69 band is intentionally wide (30 points) to avoid forcing a binary decision on borderline content. The ≥ 0.70 threshold is high because calling human work AI is the more costly error.

---

## 3. Transparency Label Design

Exact text strings returned by the label builder:

- **High-confidence AI:**
  > "This content was likely generated with AI assistance (confidence: high)."

- **Uncertain:**
  > "We could not confidently determine whether this content was written by a human or generated with AI (confidence: uncertain). The creator may submit an appeal if they believe this is incorrect."

- **High-confidence Human:**
  > "This content appears to be human-written (confidence: high)."

These strings are surfaced in the API response and would be rendered verbatim on the platform.

---

## 4. Appeals Workflow

### Who can submit an appeal?
Any creator who has received a classification for one of their submissions. No extra authentication is enforced in this prototype (the `content_id` acts as the lookup key).

### Information provided
- `content_id` (required)
- `creator_reasoning` (required, free-text explanation of why the creator believes the classification is wrong)

### System actions on receipt
1. Lookup the original classification by `content_id`.
2. If found, update its status to `"under_review"`.
3. Append a new structured audit-log entry containing:
   - `appeal_id` (new UUID)
   - `content_id`
   - `creator_reasoning`
   - `original_attribution`
   - `original_confidence`
   - `timestamp`
   - `status`: `"under_review"`
4. Return JSON: `{ "appeal_id": "…", "content_id": "…", "new_status": "under_review", "message": "Appeal received and is now under review." }`

### What a human reviewer sees
When a reviewer opens the appeal queue, they see a list of entries where `status == "under_review"`. Each entry shows the original text, the two individual signal scores, the combined confidence score, the label that was issued, and the creator's reasoning. The reviewer can then manually re-classify or mark the appeal as resolved.

---

## 5. Anticipated Edge Cases

1. **Poem with heavy repetition and simple vocabulary.** A poem like a haiku or a children's rhyme uses very short, structurally uniform sentences and a tiny vocabulary. The stylometric signal will see low sentence-length variance and a very low type–token ratio, scoring it as AI-like. The LLM signal might also flag the uniform structure. Result: a false positive. This is a known blind spot of structural heuristics.

2. **Lightly edited AI output passed through a human revision pass.** A creator takes a ChatGPT draft, rewrites the first and last paragraph, and tweaks adjectives. The LLM signal may still detect residual AI patterns in the untouched middle paragraphs, while the stylometric signal may see increased variance due to the human patches. The scores can diverge, landing the content in the "Uncertain" band. This is acceptable behavior — the system acknowledges uncertainty honestly rather than forcing a binary verdict.

3. **Non-native English speaker writing formally.** A human writer with formal academic training in a second language may produce grammatically perfect, structurally uniform prose. Both signals may score this as mid-to-high AI likelihood. The confidence score should land in the 0.40–0.60 range, triggering the "Uncertain" label and preserving the creator's right to appeal.

---

## 6. AI Tool Plan

### M3 – Submission endpoint + first signal
- **Spec sections provided:** Detection signals (Signal 1 description, output format), Architecture diagram, API contract (POST /submit fields).
- **Request to AI:** Generate a minimal Flask app with `POST /submit` stub, Groq client integration, and the `detect_llm_signal(text)` function that returns a float in [0, 1].
- **Verification:** Call `detect_llm_signal()` directly with 2–3 sample inputs before wiring it into the route. Inspect the returned float. Confirm the route returns `content_id`, `attribution`, `confidence`, and `label`.

### M4 – Second signal + confidence scoring
- **Spec sections provided:** Detection signals (Signal 2 description + combination strategy), Uncertainty representation (threshold table), Architecture diagram.
- **Request to AI:** Generate `detect_style_signal(text)` (pure Python, no external libs) and the `compute_confidence(llm_score, style_score)` function that implements the weighted average + asymmetry penalty and returns the label category.
- **Verification:** Run the 4 provided test inputs through both signals independently, then through the combined scorer. Confirm:
  - Clearly AI input → confidence ≥ 0.70
  - Clearly human input → confidence < 0.40
  - Borderline formal human → 0.40–0.69
  - Borderline edited AI → 0.40–0.69

### M5 – Production layer (label, appeals, rate limiting, audit)
- **Spec sections provided:** Transparency label design (verbatim strings), Appeals workflow, Architecture diagram.
- **Request to AI:** Generate `build_label(category, confidence)` that returns the exact strings defined above, `POST /appeal` endpoint that updates status and logs, Flask-Limiter configuration with `storage_uri="memory://"`, and `GET /log` endpoint returning the last N structured entries.
- **Verification:**
  - Submit inputs that hit each of the three score bands and assert the label text matches the spec exactly.
  - Submit an appeal against a known `content_id`, then call `GET /log` and assert the latest entry has `"status": "under_review"` and `"creator_reasoning"` populated.
  - Fire 12 rapid `/submit` requests and assert the last 2 return HTTP 429.

---

## 7. Stretch Feature Ideas

- **Ensemble detection (extra credit):** Add a third signal — e.g., repetition-pattern detection (n-gram repetition rate) — and document a simple voting/weighting scheme.
- **Analytics dashboard (extra credit):** A `GET /analytics` endpoint returning detection-pattern aggregates (total submissions, appeal rate, average confidence per category).

These will be added to this document before any implementation begins.
