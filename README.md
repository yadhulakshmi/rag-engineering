# RAG Engineering

This collection is a technical learning guide. The runnable implementations, dependencies and setup scripts live in [Recall Intelligence AI](https://github.com/yadhulakshmi/recall-intelligence-ai). Source links point to the [audited revision](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/README.md).

[Pipeline](#how-rag-works) · [Architecture comparison](#architecture-comparison) · [Benchmark](#historical-benchmark) · [Setup](#getting-started) · [Learning path](#learning-path)

## What is RAG?

Retrieval-augmented generation (RAG) searches a collection for evidence relevant to a question and supplies selected passages to a language model. A recall analyst can ask about a repair and inspect the original remedy statement alongside the answer. Updating the searchable records can change the available evidence without retraining the model.

Retrieval is useful on its own. Recall defaults to showing evidence locally. Generation is optional and requires explicit authorization.

## How RAG works

### Ingestion and indexing

A reliable search starts with a known source snapshot. Recall checks the archive and dictionary, selects vehicle records and preserves the identifiers and source locations needed to audit a result.

```mermaid
flowchart TD
    A[Verify NHTSA snapshot] --> B[Select vehicle records]
    B --> C[Preserve fields and source lines]
    C --> D[Create passages with character spans]
    D --> E[Encode passages with E5]
    E --> F[Store normalized vectors in FAISS]
    D --> G[Build BM25 index in memory]
    C --> H[Connect records and entities in NetworkX]
```

| Concept | How Recall uses it |
| --- | --- |
| Chunking | Keep short records whole. Split longer records by field and then into token windows with 24 tokens of overlap. The 512-token limit includes metadata and the passage prefix. |
| Embeddings | Multilingual E5 Small maps questions and passages to normalized 384-dimensional vectors using distinct query and passage prefixes. |
| Vector search | FAISS IndexFlatIP ranks vectors by inner product. With unit vectors this equals cosine similarity. |
| BM25 | Keyword scoring rewards distinctive matching terms and accounts for document length. It helps when a part number matters. |
| Reciprocal rank fusion | Add contributions of `1 / (60 + rank)` by default. This combines positions without treating BM25 and cosine scores as comparable units. |
| Reranking | An English MiniLM cross-encoder scores the question paired with each shortlisted passage. |
| Metadata filtering | Exact constraints narrow eligible records before top-K selection. A single campaign ID can be inferred from the question. |
| Citations | Stable chunk labels connect results to record IDs, source lines, fields and character spans. A valid label alone cannot prove an answer is faithful. |

### Retrieval and generation

The default application uses metadata-filtered hybrid retrieval. The architecture lab lets readers compare other methods. Retrieved text is untrusted input. When generation is approved, the provider receives a bounded evidence context and the application checks structured output and citation labels.

```mermaid
flowchart TD
    Q[Question and optional filters] --> S[Resolve campaign and vehicle scope]
    S --> D[Dense search]
    S --> K[Keyword search]
    D --> R[Combine eligible ranks]
    K --> R
    R --> E[Select evidence with source references]
    E --> G{Generation authorized and requested?}
    G -->|No| P[Display passages]
    G -->|Yes| C[Build bounded context]
    C --> L[Groq structured response]
    L --> V[Validate answer and citations]
    V --> A[Show cited answer or abstention]
    L -->|Provider failure| P
```

### Why naive retrieval falls short

A nearest-neighbor search can return a match even when the collection contains no answer. Similar campaigns may describe different vehicles, and a paraphrase may hide an important part number. In the historical demo, a question about the capital of France returned a fuel filler pipe remedy. Inspect the source and use explicit constraints when identity matters.

## Architecture comparison

The examples are illustrative industry uses. Each guide includes an original workflow, command, shared module links and historical evidence.

| Guide | Canonical implementation | Use case | Advantage and tradeoff |
| --- | --- | --- | --- |
| [Naive RAG](01-naive-rag/README.md) | [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/01-naive-rag/run.py) | Semantic baseline | Simple search, weak relevance guarantees |
| [Hybrid RAG](02-hybrid-rag/README.md) | [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/02-hybrid-rag/run.py) | Part terms and paraphrases | Broader coverage, two search paths |
| [Reranking RAG](03-reranking-rag/README.md) | [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/03-reranking-rag/run.py) | Shortlist ordering | Fine-grained scoring, higher CPU time |
| [Multi-query RAG](04-multi-query-rag/README.md) | [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/04-multi-query-rag/run.py) | Vocabulary gaps | More formulations, more searches |
| [Multilingual RAG](05-multilingual-rag/README.md) | [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/05-multilingual-rag/run.py) | Cross-language search | English evidence, uneven coverage |
| [Graph-enhanced RAG](06-graph-enhanced-rag/README.md) | [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/06-graph-enhanced-rag/run.py) | Linked records | Visible paths, incidental links |
| [Conversational RAG](07-conversational-rag/README.md) | [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/07-conversational-rag/run.py) | Follow-up questions | Less repetition, stale context risk |
| [Corrective RAG](08-corrective-rag/README.md) | [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/08-corrective-rag/run.py) | Evidence rejection | Explicit checks, frequent false rejection |
| [RAG Evaluation](09-rag-evaluation/README.md) | [Benchmark](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/09-rag-evaluation/benchmark.py) · [Renderer](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/09-rag-evaluation/render.py) | Regression analysis | Comparable metrics, limited labels |
| [Metadata-filtered retrieval](metadata-filtered-rag/README.md) | [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/metadata-filtered-rag/run.py) | Known vehicle or campaign | Precise scope, brittle constraints |

### Choosing an approach

Start with the information the question supplies. Combine methods where needed and evaluate each change on the same cases.

```mermaid
flowchart TD
    A{What does the task require?}
    A -->|Baseline search| B[Naive RAG]
    A -->|Exact vehicle or campaign| C[Metadata filtering]
    A -->|Keywords and meaning| D[Hybrid RAG]
    A -->|Better shortlist order| E[Reranking]
    A -->|Alternative vocabulary| F[Multi-query]
    A -->|Different query language| G[Multilingual RAG]
    A -->|Related records| H[Graph-enhanced RAG]
    A -->|Follow-up context| I[Conversational RAG]
    A -->|Evidence checks and retries| J[Corrective RAG]
    A -->|Compare methods| K[RAG Evaluation]
    C --> D
    D --> K
    J --> K
```

## Recall Intelligence AI

The flagship Streamlit application lets analysts search US automotive recall evidence, compare up to four methods and trace passages to NHTSA records. It is a research prototype. Use the official NHTSA lookup for VIN eligibility and seek professional automotive safety advice.

**Retrieval-only screenshots** · [Overview](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/assets/overview.png) · [Recall Assistant](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/assets/assistant.png) · [Architecture Lab](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/assets/lab.png) · [Knowledge Graph](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/assets/graph.png) · [Evaluation Dashboard](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/assets/evaluation.png) · [Dataset Explorer](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/assets/dataset.png)

[Application guide](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/application/README.md) · [Architecture](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/architecture.md) · [Nine workflow diagrams](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/diagrams.md) · [Dataset audit](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/dataset.md)

## Historical benchmark

These are saved results, not a fresh run. The **historical CLI** uses 5,000 records from 2010–2019 with 5,105 chunks. The **application and benchmark** use a separate year-balanced sample of 5,000 records from 2010–2026 with 5,060 chunks. Each has a 500-record development prefix. Balanced sampling does not estimate recall prevalence.

The comparison used **36 shared answerable questions**. The system retrieved five chunks and deduplicated record IDs in rank order. Recall@5 measures the fraction of labelled records recovered. MRR@5 averages the reciprocal rank of the first relevant record, with zero for a miss. Median latency covers warm retrieval on one machine and excludes startup.

| Method | Record recall@5 | MRR@5 | Median retrieval (ms) |
| --- | ---: | ---: | ---: |
| Dense | 38.9% | 0.389 | 56.94 |
| BM25 | 83.3% | 0.736 | 32.14 |
| Hybrid RRF | 86.1% | 0.664 | 79.45 |
| Reranking | 80.6% | 0.599 | 1087.58 |
| Metadata-filtered hybrid | 100.0% | 0.979 | 76.23 |
| Multi-query | 100.0% | 0.979 | 244.01 |
| Corrective | 13.9% | 0.139 | 132.86 |

Filtered hybrid and multi-query received extra metadata constraints on **five of the 36 cases**. Unfiltered hybrid missed all five. Filtered hybrid matched multi-query recall with lower latency, so it became the default. Labels were provisional or programmatically derived without independent human validation.

### Separate checks

- **Multilingual retrieval** recovered four of six questions at five for both dense and hybrid. Both missed the Malayalam and Hindi truck-wiring questions.
- **Graph retrieval** and filtered hybrid found both expected records by rank three on each of two questions. Conversation found the relevant record at rank one on six turns across two sessions.
- **Corrective retrieval** rejected all eight negatives but accepted only five of 36 answerable questions. Its false rejection rate was **86.1%**.
- **Citation provenance** was independently verified for **991 of 991 occurrences**. The historical counter compared JSON lists with Python tuples and reported zero verified sources. The audit establishes traceability, not answer faithfulness.
- **Live generation** remains partially verified. In the three-request campaign check, English gave the correct remedy but omitted vehicle and campaign details. Hindi overstated certainty and lost repair detail. Malayalam generation failed and returned English evidence. Earlier checks included a provider error, three abstentions and an answer that overstated certainty.

[Evaluation report](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/evaluation.md) · [Saved metrics](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/benchmark-summary.json) · [Cases](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/09-rag-evaluation/cases.json) · [Earlier live checks](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/01-naive-rag/README.md)

## Getting started

Run these PowerShell examples from the **Recall Intelligence AI repository root**. The collection has no runtime. The reference environment used Windows x64, Python 3.12.4 and CPU PyTorch. It previously passed 62 tests with a FAISS/NumPy deprecation warning. A clean installation remains unverified.

### Fresh setup

Use the [reproduction guide](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/reproduction.md) for snapshot and model requirements. Package and model acquisition require network access. The public archive can change. Exact reproduction requires the original pinned bytes and remains unverified for a fresh download. Stop on a hash mismatch.

```powershell
py -3.12 -m venv .venv
$py = ".\.venv\Scripts\python.exe"
& $py -m pip install -r requirements-dev.txt
& $py -m pip check
& $py -X utf8 scripts/verify_data.py --pinned
& $py -X utf8 scripts/smoke.py
& $py -X utf8 01-naive-rag/run.py prepare
& $py -X utf8 01-naive-rag/run.py build --size 500
& $py -X utf8 01-naive-rag/run.py build --size 5000
& $py -X utf8 scripts/plan_phase4.py
& $py -X utf8 scripts/build_phase4.py
```

The historical indexes precede the Phase 4 build. Skip builds on an existing installation. The Phase 4 script refuses to overwrite existing indexes. See [runtime dependencies](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/requirements.txt) and [development dependencies](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/requirements-dev.txt).

### Local retrieval and application

```powershell
$py = ".\.venv\Scripts\python.exe"
$q = "What is the remedy for campaign 10V271000?"
& $py -X utf8 01-naive-rag/run.py ask --size 5000 --top-k 3 $q
& $py -X utf8 metadata-filtered-rag/run.py $q --top-k 3
& $py -m streamlit run application/app.py --server.address 127.0.0.1 --server.port 8501 --server.headless true
```

The application reads saved Phase 4 artifacts, including the benchmark JSON. For a fresh setup, follow the [evaluation guide](09-rag-evaluation/README.md) to produce those artifacts before launch. The app does not build indexes or run benchmarks.

### Optional provider configuration

Local retrieval needs no key. Groq supports the configured `openai/gpt-oss-20b` model. For separately authorized generation, use the [environment template](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/.env.example) in a private, ignored `.env` in Recall. Keep `GROQ_API_KEY` private. The template also defines `LLM_PROVIDER`, `GROQ_MODEL`, `EMBEDDING_MODEL` and `RERANKER_MODEL`. The last two describe fixed local models.

Confirm account limits and authorization before enabling generation or provider-based query expansion. The app requires an explicitly enabled launch, a generation selection and a submitted question. The standard command above remains retrieval-only.

## Repository structure

This collection contains one index and ten guide folders matching Recall’s names. The [architecture comparison](#architecture-comparison) links every guide. Recall holds the executable files.

| Recall path | Purpose |
| --- | --- |
| `01-naive-rag/` through `08-corrective-rag/` and `metadata-filtered-rag/` | Retrieval CLIs |
| `09-rag-evaluation/` | Cases, benchmark and charts |
| `shared/` | Documents, embeddings, ranking, conversation, graph and provider logic |
| `application/` | Streamlit views, services and provenance checks |
| `scripts/`, `tests/`, `documentation/` | Preparation, verification and evidence |

## Learning path

Start with [dense retrieval](01-naive-rag/README.md), then compare [hybrid search](02-hybrid-rag/README.md) and [metadata filtering](metadata-filtered-rag/README.md) on one campaign. Inspect the original ranks before trying [reranking](03-reranking-rag/README.md) or [query expansion](04-multi-query-rag/README.md). Use the [evaluation guide](09-rag-evaluation/README.md) to investigate misses.

The sample omits campaigns. Graph-enhanced retrieval uses bounded record associations and is not full Microsoft GraphRAG. Agentic RAG and Multimodal RAG are outside the implemented scope. Future work should independently review relevance labels, broaden language coverage, investigate false rejections and assess generated claims against source passages.
