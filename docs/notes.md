
Check all the tech stack on their website

1. qdrant-ai 
1. fastembeded
1. fastapi
1. jev
1. jiter
1. pydantic-logs

Then asking AI if I understood it properly, here is my "prompt"

> * the open data will provide me the data to play with
* i will put them in a qdrant db (using python fastembed)
* i will have a fastapi server in python to get requests
* once request arrives, it may / will spawn an agent (using pydantic-ai)
* agent work in sandbox (pydantic-ai)
* agent parse the question and querry the qdrant db as knowledge base to craft good answer
* use jiter to prase json from qdrant on the fly (pydantic-ai)
* pydantic-ai logs to get some stuff to feed graphs
* jev to assess answer accuracy

Mostly right, next step was to create a flow diagram to wire everything.

[link diagram]()
[link diagram]()

Then first plan:

> Now i want to discuss my plan step by step
1. Create dockerfile + docker qdrant
2. init python / uv folder
3. structure an example query to opendata (just to understand)
4. build query to get everything (AI assisted)
5. init qdrant + fastembed (dl model etc.)
6. Wire querying everything into vectorization into qdrant (AI assisted)


AI answer:

> Phase 0 — Scaffold
1. [TDD] uv project scaffold + config

Test: uv sync installs deps; uv run pytest passes a smoke test; Settings loads QDRANT_URL, DEEPSEEK_API_KEY, model name, grader thresholds.
2. [TDD] Qdrant — Dockerfile + compose.yml

Test: docker compose up -d qdrant, then /readyz returns 200; volume persists across restarts.
Phase 1 — Ingest (your 6 steps, reordered)
3. [Spike] opendata example query — done. Recorded: base URL ckan.opendata.swiss, User-Agent header required. Goes in the README, not a build step.

4. [TDD] Normalize the raw CKAN record

Test: trim_record() keeps only embeddable fields (id, title, description, keywords, org, url); multilingual dicts flattened; empty en:"" dropped.
5. [TDD] Ingest fetch → snapshot — AI-assisted

Test: mocked HTTP; pagination over group soci terminates; row count matches fixture; writes JSONL snapshot.
6. [TDD] Chunking

Test: chunker emits chunks with deterministic IDs + payload metadata (dataset id, lang, org); no chunk over max tokens.
7. [TDD] Embedding client (fastembed bge-m3)

Test: embedder returns a 1024-dim vector. Spike part: model download ~2.3GB — cache it.
8. [TDD] Qdrant collection + upsert

Test: create collection (dense + sparse + payload), upsert points, read back payloads by id.
9. [TDD] Ingest pipeline glue — AI-assisted

Test: seeded fixture → normalize → chunk → embed → upsert; retrieve() returns the correct dataset in top-k.
10. [TDD] Retrieval: hybrid + filter + rerank

Test: hybrid query respects org/lang filter; rerank moves a known-better doc to rank 1.
Phase 2 — Serve
11. [TDD] pydantic-ai agent — AI-assisted

Test: agent (fake DeepSeek + real retriever) returns typed {answer, citations[]}; retrieval tool is actually invoked; every citation id points to a retrieved doc.
12. [TDD] FastAPI POST /ask

Test: valid body → 200 typed JSON (answer, citations, trace id); invalid body → 422.
Phase 3 — Eval (the differentiator)
13. [TDD] Graders + StubJevGrader

Test: faithfulness, grounding, relevance, citation_resolve each map (question, answer, docs) → {score, verdict}; known-good ≥ threshold, known-hallucinated < threshold.
14. [TDD] Eval runner + threshold gate

Test: static eval set runs end-to-end, writes JSON report, exits non-zero when a metric is under threshold.
15. [TDD] CI workflow

Test: GH Actions runs unit + integration (Qdrant service container) per PR; real Jev gated to merge-to-main.
(Eval-set authoring — LLM-generate + human review — parked as a later phase, like the dashboard.)

Contract going forward: for each TDD step I'll (1) write the failing test, (2) show it to you, (3) write implementation only after you say go.


