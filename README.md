# MeridianHealth RAG — Live Policy Q&A for Insurance Sales Reps

![n8n](https://img.shields.io/badge/n8n-workflow_automation-EA4B71?logo=n8n&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-vector_database-000000?logo=pinecone&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-gpt--4.1_%7C_gpt--4.1--mini-412991?logo=openai&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-n8n_AI_nodes-1C3C3C?logo=langchain&logoColor=white)
![RAG](https://img.shields.io/badge/Pattern-RAG_%2B_LLM--as--a--Judge-2E7D32)

A no-code retrieval-augmented generation (RAG) system, built in n8n, that lets a health insurance sales rep ask a policy question in the middle of a customer call and get a short, source-backed answer in seconds. Policy documents are chunked, embedded with OpenAI, and stored in Pinecone. Each question pulls the 10 most relevant passages, `gpt-4.1-mini` writes an answer that may only use those passages, and a separate `gpt-4.1` "judge" scores every answer on relevance, groundedness, context precision and context recall, then logs a PASS/FAIL verdict to an n8n Data Table. The result is a working proof of concept for answering questions in a regulated sales setting, with a built-in way to measure how far the answers can be trusted.

> Built as a project for the UT Austin postgraduate program (delivered with Great Learning). MeridianHealth is the program's case-study company; the figures below come from that case brief.

---

## The Business Problem

MeridianHealth is a mid-sized health insurer: **2.4 million covered lives**, about **$4.1 billion in earned premium**, licensed in **22 states**, selling **47 active plan designs** through roughly **4,800 direct sales reps**, **28,000 independent agents and brokers**, and **14 regional employer-group partnerships**.

During live sales conversations, customers ask pointed questions: Is maternity covered on this plan? Is Type 2 diabetes covered from day one? Is this oncologist in network? The answers sit in thousands of pages of Evidence of Coverage documents, benefit summaries, underwriting bulletins and training material, and reps can't search them fast enough mid-call.

| Pain point | Impact from the case brief |
|---|---|
| Reps can't find answers mid-call | **18–22%** of sales conversations stall or drop at the question-handling stage |
| Back-office helpdesk overloaded | **11,000–13,000** internal queries per month, **6–14 minutes** each to resolve |
| Reps guess or paraphrase | **~$1.7M** last year in claim disputes, goodwill payouts and remediation, plus **3** state Department of Insurance market-conduct inquiries |
| High turnover, slow ramp | **~35%** of reps are new at any time (**28–30%** annual attrition); new reps need **9–12 months** to reach full productivity |
| Experts stuck answering repeats | Senior product specialists spend **40–55%** of their time on repetitive field questions |

## How We Solved It

| Problem | How the solution addresses it |
|---|---|
| Answers are buried in long policy documents | All documents are split into small chunks, embedded and indexed in Pinecone, so a plain-English question retrieves the 10 most relevant passages in one step |
| Guessing leads to misrepresentation | The answer prompt only allows facts from the retrieved passages. If the answer isn't there, the system says so and tells the rep to escalate instead of guessing. Temperature is set to 0 |
| Compliance needs an audit trail | Every answer quotes the supporting wording and names the source document, and every question, answer and score is written to the `evaluation_results` table |
| Exclusions and waiting periods get missed | The prompt makes the model check the retrieved passages for exclusions, waiting periods, sub-limits and conditions on every coverage question |
| Helpdesk volume | Reps get a self-serve chat answer instead of a 6–14 minute helpdesk ticket for routine lookups |
| New reps don't know where answers live | Every rep gets the same lookup tool, regardless of experience |
| The company has to prove answers are trustworthy before rollout | A separate, stronger model grades every answer on four criteria and gives it a strict PASS/FAIL, so quality can be tracked over time and after document updates |

## Architecture

The system is two n8n workflows: one to build the knowledge base, one to answer and grade questions.

```mermaid
flowchart LR
    subgraph W1["Workflow 01 · Indexing (run once per document update)"]
        A[Policy PDFs] --> B[PDF loader]
        B --> C["Recursive text splitter<br/>500 chars · 50 overlap"]
        C --> D["OpenAI embeddings<br/>text-embedding-3-small"]
        D --> E[("Pinecone index<br/>insurancepolicy")]
    end

    subgraph W2["Workflow 02 · Answer + evaluate (every question)"]
        Q[Rep question in n8n chat] --> R["Retriever<br/>top-K = 10"]
        E -.-> R
        R --> G["Answer generation<br/>gpt-4.1-mini · temp 0<br/>grounded prompt"]
        G --> ANS[Answer + source wording to rep]
        G --> X[Extract retrieved chunks]
        G --> M[Merge]
        X --> M
        M --> J["LLM-as-a-Judge<br/>gpt-4.1 · temp 0"]
        J --> P[Parse scores]
        P --> T[("n8n Data Table<br/>evaluation_results")]
    end
```

### Workflow 01 — Vector indexing ([`workflows/01_vector_indexing.json`](workflows/01_vector_indexing.json))
Manual trigger → read all PDFs from disk → Pinecone Vector Store (insert mode), fed by a PDF data loader, a Recursive Character Text Splitter (chunk size 500, overlap 50) and OpenAI `text-embedding-3-small` embeddings.

### Workflow 02 — Retrieval, answering and evaluation ([`workflows/02_retrieval_qa_evaluation.json`](workflows/02_retrieval_qa_evaluation.json))
1. **Chat trigger** receives the rep's question.
2. **Question and Answer chain** retrieves the top 10 chunks from Pinecone and generates an answer with `gpt-4.1-mini`.
3. **Retrieve Chunks** (JavaScript code node) pulls the source documents out of the chain's output so the judge can see exactly what the answer was based on. If nothing was retrieved, it passes a clear "no source documents" placeholder instead of failing.
4. **Merge** combines the answer branch and the chunk branch into one item.
5. **LLM-as-a-Judge** (`gpt-4.1`) scores the answer 1–5 on four criteria and returns JSON.
6. **Edit Fields** parses the JSON into columns, and the **Data Table** node writes the row to `evaluation_results`.

More detail: [docs/architecture.md](docs/architecture.md) · [docs/evaluation.md](docs/evaluation.md)

## Data

Four PDF reference documents provided with the project (not included in this repo; see [data/README.md](data/README.md)). Together they hold roughly 26,000 words of text.

| Document | What it covers |
|---|---|
| Health Insurance Claim Guide | Step-by-step reimbursement and cashless claim procedures, claim tracking FAQs |
| Health Insurance Policy Terms & Conditions | Legal definitions, base and optional benefits, exclusions, waiting periods, renewal and cancellation rules |
| List of Standard Claim Exclusions | Itemised list of non-payable charges, personal-care items and hospital services |
| Policy Brochure | Features, benefits and eligibility for family, individual and senior plans; add-ons; buying process |

These are generic reference documents standing in for MeridianHealth's real Evidence of Coverage and benefit summaries.

## Key Design Decisions

| Decision | Why |
|---|---|
| Two separate workflows (index vs. query) | Documents change rarely, questions come constantly. Re-indexing is a single manual run when plan documents are updated, and doesn't touch the live chat |
| 500-character chunks with 50-character overlap | Small chunks keep each retrieved passage focused on one clause, which makes source quoting cleaner. The overlap stops a sentence from being cut in half at a chunk boundary |
| Retrieve top 10 chunks | Coverage answers often depend on details spread across documents (a benefit in the brochure, an exclusion in the T&Cs). Pulling 10 favours completeness; the judge's context-precision score shows how much of that is noise |
| `gpt-4.1-mini` for answers | Fast and inexpensive, which matters when a rep is waiting on a live call |
| `gpt-4.1` for the judge | A stronger model grading a smaller one gives a more reliable check than a model grading itself |
| Temperature 0 on both models | The same question should get the same answer, which matters for compliance and for comparing scores over time |
| Strict "not found → escalate" rule | In a regulated setting, a refusal is far cheaper than a confident wrong answer |
| Strict PASS bar (every score ≥ 4, groundedness ≤ 2 always fails) | An answer that is relevant but not grounded in the documents is exactly the misrepresentation risk the business is trying to remove |
| Log every interaction to a Data Table | Creates the audit trail compliance needs and a dataset for spotting regressions after document changes |

## Results & Evaluation

The evaluation framework is built and wired end to end: each answer is scored on **relevance**, **groundedness**, **context precision** and **context recall** (1–5 each) and receives a PASS/FAIL verdict, stored in `evaluation_results`. See [docs/evaluation.md](docs/evaluation.md) for the rubric.

Aggregate scores from test runs are not included yet. They will be added here once a test question set has been run and the `evaluation_results` table exported.

## Challenges & How We Fixed Them

| Problem | Symptom | Root cause | Fix |
|---|---|---|---|
| The judge couldn't see what the answer was based on | Groundedness and context scores would have nothing to compare against | The Q&A chain outputs the answer, and the retrieved passages sit in a nested `sourceDocuments` field | Added a JavaScript code node that extracts each source document into its own item with clean `pageContent` and metadata |
| Empty retrieval could stop the evaluation step | Downstream expressions have nothing to read when no chunks come back | `sourceDocuments` can be an empty array | The code node returns a "No source documents retrieved" placeholder so the judge still runs and scores the answer low on recall |
| Answer and chunks arrived on separate branches | The judge needs the question, answer and chunks together in one call | The workflow splits after the Q&A chain | A Merge node (combine all) joins both branches before the judge |
| Judge output had to become table columns | Free-text scores can't be stored or charted | LLM output is a string | The judge is told to return JSON only at temperature 0; an Edit Fields node parses it into numeric columns and a verdict |
| Unstable answers between runs | The same question could be phrased differently each time | Default sampling temperature | Temperature set to 0 for both the answer model and the judge |

## Known Limitations

- **Embedding dimension must match the index.** The Pinecone index is set up at 512 dimensions, while `text-embedding-3-small` returns 1,536 by default. Either set the embedding node's Dimensions option to 512 on both embedding nodes, or create the index at 1,536.
- **Source labels are not stored as metadata.** Indexing doesn't tag each chunk with its source document, so the answer has to name the document from the text itself. Adding a document-type field at indexing time would make source citations exact.
- **Chat only.** Spoken input and cross-plan comparison questions from the brief are not covered yet.
- The code node is named "Retreive Chunks" (sic); later expressions reference that exact name, so it was left unchanged.

## Business Recommendations & Next Steps

1. **Build a gold-standard test set.** Write 50–100 real rep questions with answers checked by product specialists, including out-of-scope and "should refuse" questions, and run them through Workflow 02 before each rollout phase.
2. **Track refusal behaviour.** Add a fifth score for whether the system correctly declined out-of-scope or unsafe questions, which the brief calls out as a requirement.
3. **Tag chunks with document, plan, state and plan year.** This allows filtered retrieval ("only Plan X in Ohio, 2027") and exact citations, and is the foundation for cross-plan comparisons.
4. **Re-index and re-test on every document update** so regressions show up in the scores before reps see them.
5. **Pilot with new reps first.** They make up about 35% of the field force and stand to gain the most; compare helpdesk ticket volume and call drop-off against a control group.
6. **Load the real portfolio.** Replace the reference PDFs with MeridianHealth's Evidence of Coverage documents, Summaries of Benefits and Coverage, and underwriting bulletins.

## Run It Yourself

**You'll need:** an n8n instance (cloud or self-hosted, with AI/LangChain nodes and Data Tables), a Pinecone account, and an OpenAI API key.

1. **Create a Pinecone index** named `insurancepolicy`. Make its dimension match your embedding setting (see Known Limitations).
2. **Add credentials in n8n:** a Pinecone API credential and an OpenAI credential. After import, select them on each Pinecone and OpenAI node.
3. **Upload your PDFs** to the n8n file location the Read Files node points at (`/data/shared/*` by default; change the path to match your instance).
4. **Import and run Workflow 01** (`workflows/01_vector_indexing.json`) once to index the documents.
5. **Create a Data Table** named `evaluation_results` with columns: `chatinput`, `Answer`, `relevance`, `groundedness`, `context_precision`, `context_recall`, `verdict`.
6. **Import Workflow 02** (`workflows/02_retrieval_qa_evaluation.json`), select the Data Table and credentials, then click **Chat** on the canvas and ask a question.

Step-by-step notes: [docs/setup.md](docs/setup.md)

## Skills Demonstrated

- Retrieval-augmented generation (RAG) design: chunking, embeddings, vector search, grounded generation
- Vector databases (Pinecone)
- LLM workflow orchestration in n8n (LangChain AI nodes, code nodes, merges, Data Tables)
- Prompt engineering for grounded, compliance-safe answers
- LLM evaluation with an LLM-as-a-Judge (relevance, groundedness, context precision, context recall)
- JavaScript data handling inside workflows
- Turning a business case into measurable requirements for a regulated industry
