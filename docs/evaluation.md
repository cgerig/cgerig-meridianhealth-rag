# Evaluation Framework

Every question that goes through Workflow 02 is graded automatically by a second model (`gpt-4.1`, temperature 0) acting as a judge. The judge sees three things: the rep's question, the exact chunks that were retrieved, and the generated answer. It is told to ignore anything not in that material.

## Scores (1–5 each)

| Criterion | Question it answers | What a low score means |
|---|---|---|
| **Relevance** | Did the answer respond to what was actually asked? | The answer drifted or answered a different question |
| **Groundedness** | Is every statement traceable to the retrieved chunks? | The model added facts that aren't in the documents (misrepresentation risk) |
| **Context precision** | How much of what was retrieved was useful? | Retrieval is pulling in noise; consider fewer chunks or better metadata filters |
| **Context recall** | Did retrieval bring back everything needed? | A waiting period, limit, exclusion or claim step was missed; consider chunking or top-K changes |

Relevance and groundedness grade the **generation** step. Context precision and recall grade the **retrieval** step. Splitting them this way shows which half of the pipeline to fix when an answer fails.

## Verdict

- **PASS** only if all four scores are 4 or higher.
- **FAIL** if any score is 3 or lower.
- A groundedness score of 1 or 2 is always a FAIL.

## Storage

Each graded interaction becomes one row in the n8n Data Table `evaluation_results`:

| Column | Content |
|---|---|
| `chatinput` | The rep's question |
| `Answer` | The generated answer |
| `relevance` | 1–5 |
| `groundedness` | 1–5 |
| `context_precision` | 1–5 |
| `context_recall` | 1–5 |
| `verdict` | PASS / FAIL |

## Using the results

- **Pre-rollout gate:** run a fixed test question set and require a target pass rate before expanding to more reps.
- **Regression check:** re-run the same set after every document re-index and compare.
- **Diagnosis:** low precision/recall → tune retrieval; low groundedness/relevance → tune the prompt or model.
