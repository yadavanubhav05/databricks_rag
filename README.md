# Agentic AI on Databricks: end-to-end RAG agent (Free Edition)

My learning notes and working code for the DataBeli course video *"Agentic AI for Beginners: Build an E2E Agentic Solution in Databricks Free Edition"* (instructor: Narendra Kumar). Course material and data belong to DataBeli; this repo is for personal learning.

**One-line idea:** a vector index for what the agent *reads*, Unity Catalog functions for what it *looks up*, and one agent that picks between them.

## Where this fits in the ML map

Classical ML predicts -> LLMs generate -> **RAG** gives LLMs private data -> **Agents** let the LLM choose which tool to call -> **Serving + App** puts it in users' hands.

## Architecture

```mermaid
flowchart LR
    PDF["509 product PDFs"] --> VS["Vector Search index<br/>(embeddings, hybrid search)"]
    CSV["3 CSVs<br/>customers, policies, products"] --> DT["Delta tables +<br/>UC functions"]
    VS -->|tool| AG["DB agent<br/>(LLM + tools)"]
    DT -->|tool| AG
    AG --> MS["Model Serving endpoint"]
    MS --> APP["Databricks App<br/>(chat UI)"]
    APP --> U["End user"]
    UC[["Unity Catalog governs tables, functions, model<br/>MLflow traces every step"]] -.-> AG
```

| Layer | Data | Mechanism |
|---|---|---|
| Unstructured KB | 509 product PDFs | Text extraction -> embeddings -> Vector Search index |
| Structured KB | 3 CSVs | Delta tables -> UC functions |
| Agent | LLM + both KBs as tools | Playground -> registered model |
| Serving | Agent as endpoint | Model Serving (scale-to-zero on Free Edition) |
| UI | Chat for end users | Databricks App ("Chat UI for existing agent") |

## Repo layout

```
01_Data_Files/      products.csv, customer service + policies CSVs, product_docs/ (PDFs)
02_Notebooks/
  01_LLM_Interaction.py              call an LLM via OpenAI-compatible client and ai_query()
  02_Parse_PDF_Docs.py               PyPDF2 text extraction -> Delta table
  03_Enrich_PDF_Files.py             join with products, build the index_doc column
  04_Query_VS_Index.py               query the Vector Search index from Python
  05_Create_User_Defined_Functions.py  UC functions: get policy, get service history
```

## Core concepts

- **AI agent** = LLM (brain) + tools (hands) + memory (short-term session, long-term history). Loop: reason -> call tool -> read result -> reason again.
- **Agentic AI** = a team of agents with an orchestrator and governance, each with a role (generator, reviewer, consolidator).
- **RAG** = Retrieve relevant chunks -> Augment the prompt with them -> Generate the answer.
- **Embedding:** text as a 1024-number vector, so similar meaning means nearby numbers. The query is embedded with the same model and matched against the index.
- **Token:** the chunk of text an LLM reads or writes. Cost is quoted per million tokens. **Context size** is the max input tokens.

## Build steps

1. **Talk to an LLM:** Playground (system vs user prompt) -> "Get code" -> OpenAI-compatible client, or SQL `ai_query()`.
2. **Land data:** Catalog -> schema -> Volume for PDFs; CSVs via the Create Table UI.
3. **PDFs to table:** PyPDF2 extracts text, one row per document (small enough to skip chunking).
4. **Enrich:** join with products; build one `index_doc` column (category, subcategory, name, content in tags) because the index embeds a single column.
5. **Vector index:** enable Change Data Feed -> create Vector Search endpoint -> create index (default embedding model, 1024 dims, hybrid search, 550 rows).
6. **Structured tools:** SQL UDFs in Unity Catalog, e.g. policy by name, service history by email.
7. **Combine in Playground:** add the index and UC functions as tools; the model picks the right one.
8. **Productionize:** Get code -> Create agent notebook -> set catalog/schema/model name -> Run all (registers and deploys).
9. **App:** Compute -> Apps -> Chat UI for existing agent -> point at the serving endpoint.
10. **Observe:** MLflow Traces show LLM call -> tool execution -> LLM summary, with tokens and failure points.

## Gotchas hit in the demo

- `databricks-vectorsearch` is not preinstalled; install it in the notebook.
- Free Edition needs `scale_to_zero` set on deployment.
- App failed with a missing-scope error. Fix: Settings -> User authorization -> add the **model serving** scope, redeploy, open in incognito.
- Re-ranker is unavailable on Free Edition.
- First call after idle takes about 30 seconds (cold start).

## Code cheat sheet

```python
from openai import OpenAI
client = OpenAI(api_key=TOKEN, base_url=".../serving-endpoints")
client.chat.completions.create(model=..., messages=[{"role": "user", "content": ...}], max_tokens=...)

from PyPDF2 import PdfReader

from databricks.vector_search.client import VectorSearchClient
VectorSearchClient().get_index(endpoint_name, index_name) \
    .similarity_search(query_text=..., columns=[...], num_results=3, query_type="hybrid")
```

```sql
SELECT ai_query('<model-name>', 'question');
CREATE OR REPLACE FUNCTION cat.schema.fn(p STRING) RETURNS TABLE(...) LANGUAGE SQL RETURN SELECT ...;
ALTER TABLE t SET TBLPROPERTIES (delta.enableChangeDataFeed = true);
```

## Gaps between this demo and production

- PDFs are not chunked (fine for small docs, not for large ones).
- No system prompt, evaluation or guardrails.
- Access control and cost limits are left at defaults.

## Credits

Course and data: DataBeli (Narendra Kumar). Slides in the video are adapted from Databricks documentation.
