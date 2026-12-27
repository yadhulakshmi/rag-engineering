# Multi-query retrieval

The original query is retained. Local expansion appends recall, injury and remedy terms in order. Use --queries 3 for the original and two variants, or up to four total. Each formulation contributes dense and keyword ranks to one RRF calculation. Use --rerank for the English cross-encoder. Optional --llm-expand requires separate approval and --confirm-free. The provider must return a JSON queries list. Invalid shapes, excess queries and conflicting IDs fail. Campaign constraints apply to all variants.

```powershell
.venv\Scripts\python.exe -X utf8 04-multi-query-rag/run.py 'What is the safety risk associated with the defective weld between the pivoting plate and pin?' --queries 3
```

Run from the root. Use --size 500 or 5000 and --top-k 3. JSON includes ranks, scores, source lines, original fields, spans, snapshot hash and NHTSA citation labels. See the [comparison](../documentation/phase2-retrieval.md) for timings, limitations and optional generation requirements.


## Portfolio guide — Multi-query RAG

[Collection guide](../../README.md) · [Recall project](../README.md) · [CLI](run.py)

Search several formulations and fuse their ranks. Use this when the original wording might omit terms common in the source.

### How it works

```mermaid
flowchart TD
    N0["Original question"] --> N1["Local variants"] --> N2["Search each formulation"] --> N3["Fuse ranks"] --> N4["Review evidence"]
    N0 --> N2
```

**Illustrative industry use case.** A warranty analyst searches a complaint alongside variants emphasizing injury or remedy.

**Tradeoffs.** The original question remains searchable and all variants share constraints. Extra searches increase latency and added terms may distract from the original intent.

### Run in Recall Intelligence AI

Use the prepared historical CLI index. The command retrieves evidence locally without an LLM request. Follow the [collection setup](../../README.md#getting-started) and run from the `01-recall-intelligence-ai/` project folder in PowerShell.

```powershell
$py = ".\.venv\Scripts\python.exe"
$q = "What is the remedy for campaign 10V271000?"
& $py -X utf8 04-multi-query-rag/run.py $q --queries 3
```

**Shared implementation** · [retrieval](../shared/retrieval.py) · [advanced_cli](../shared/advanced_cli.py)

### Historical evidence and limitations

On the 36 shared answerable questions, record recall@5 was **100.0%**, MRR@5 was **0.979** and median retrieval took **244.01 ms**. Three formulations mean the original plus two local variants. The shared benchmark supplied extra metadata on five cases. Optional provider expansion requires separate approval and is outside this example.

The [published evaluation](../documentation/evaluation.md) used the separate year-balanced application sample. Its provisional or programmatically derived labels lacked independent human review. These are historical retrieval results, not a fresh run or a measure of generated-answer accuracy.
