# Architecture

## Workflow 01 — Vector Indexing

| Node | Type | Configuration |
|---|---|---|
| When clicking 'Test workflow' | Manual trigger | Run on demand, e.g. after a plan document update |
| Read Files from Disk | Read/Write File | Reads every file matching `/data/shared/*` |
| Pinecone Vector Store | Pinecone (insert) | Index `insurancepolicy` |
| Default Data Loader | Document loader | Binary input, PDF loader, pages not split |
| Recursive Character Text Splitter | Text splitter | Chunk size 500, overlap 50 |
| Embeddings OpenAI | Embeddings | `text-embedding-3-small` |

Data flow: PDFs → loader → splitter → embeddings → Pinecone.

## Workflow 02 — Retrieval, Answering and Evaluation

| Node | Type | Role |
|---|---|---|
| When chat message received | Chat trigger | Entry point; rep types a question in the n8n chat panel |
| Question and Answer Generation | Retrieval QA chain | Combines retrieved chunks and the question into the grounded prompt |
| OpenAI Chat Model | LLM | `gpt-4.1-mini`, temperature 0 |
| Vector Store Retriever | Retriever | top-K = 10 |
| Pinecone Vector Store1 | Pinecone (load) | Index `insurancepolicy` |
| Embeddings OpenAI1 | Embeddings | `text-embedding-3-small` (must match indexing) |
| Retreive Chunks | Code (JavaScript) | Splits `sourceDocuments` into one item per chunk; returns a placeholder if empty |
| Merge | Merge (combine all) | Joins answer branch and chunk branch |
| OpenAI - Evaluate Response | OpenAI message | `gpt-4.1`, temperature 0; LLM-as-a-Judge, JSON output |
| Edit Fields | Set | Parses judge JSON into `relevance`, `groundedness`, `context_precision`, `context_recall`, `verdict` |
| evaluation_results | n8n Data Table | Inserts one row per question |

## Answer prompt (summary)

The answer model is told to:
- use only the retrieved excerpts, with no outside knowledge;
- reply with a fixed "not found — escalate to the product helpdesk" line when the excerpts don't hold the answer;
- check for exclusions, waiting periods, sub-limits and conditions on every coverage question;
- flag partial answers so the rep confirms before speaking;
- answer in short read-aloud bullets, followed by the quoted supporting wording and the document name.

The full prompt is in `workflows/02_retrieval_qa_evaluation.json`.
