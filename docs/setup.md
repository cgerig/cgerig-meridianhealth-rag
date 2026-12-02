# Setup Guide

## Prerequisites

- n8n (cloud or self-hosted) with the AI / LangChain nodes and Data Tables available
- Pinecone account and API key
- OpenAI API key with access to `text-embedding-3-small`, `gpt-4.1-mini` and `gpt-4.1`

## 1. Pinecone index

Create a serverless index named `insurancepolicy` (cosine metric).

**Dimension:** `text-embedding-3-small` returns 1,536-dimensional vectors by default. Either:
- create the index with dimension **1536**, or
- create it at **512** and set the **Dimensions** option to 512 on both OpenAI embedding nodes (one in each workflow).

The embedding settings in Workflow 01 and Workflow 02 must be identical, or queries won't match the stored vectors.

Note the index host URL shown in the Pinecone console; you'll only need it if your n8n version asks for it.

## 2. n8n credentials

Create:
- **Pinecone account** — Pinecone API key
- **OpenAI account** — OpenAI API key

The workflow files contain placeholder credential IDs (`PINECONE_CREDENTIAL_ID`, `OPENAI_CREDENTIAL_ID`, `N8N_CREDENTIAL_ID`). After importing, open each Pinecone, OpenAI and Data Table node and pick your own credential.

## 3. Documents

Upload the policy PDFs to the location the **Read Files from Disk** node reads (`/data/shared/*`). On self-hosted n8n this is a path inside the container; change it to wherever your files live.

## 4. Index the documents

Import `workflows/01_vector_indexing.json` and click **Execute Workflow**. Check the Pinecone console to confirm vectors were added.

## 5. Create the results table

In n8n, create a Data Table named `evaluation_results` with these columns:

`chatinput` (string), `Answer` (string), `relevance` (number), `groundedness` (number), `context_precision` (number), `context_recall` (number), `verdict` (string)

## 6. Ask questions

Import `workflows/02_retrieval_qa_evaluation.json`, select the Data Table in the `evaluation_results` node, then click **Chat** on the canvas. Each question returns an answer in the chat and adds a scored row to the table.

### Example questions to try
- What documents do I need to submit for a reimbursement claim?
- Are toiletries payable during a hospital stay?
- Is there a waiting period for pre-existing conditions?
- What add-ons are available on the family plan?
- Does the policy cover cosmetic surgery?
