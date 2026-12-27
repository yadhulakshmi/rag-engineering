# Hybrid and BM25 retrieval

BM25 scores matching terms using frequency, document length and rarity. Tokenization preserves identifiers such as F-150 and VMI/Ricon and indexes their parts. Common question words are excluded. Use --bm25 for keyword retrieval alone. Hybrid combines BM25 and FAISS ranks using reciprocal rank fusion. Each list contributes 1 / (60 + rank). BM25 has a corpus-dependent scale and cosine is bounded, so adding raw scores would give arbitrary weight to the larger scale. Change the constant with --constant. Equal scores use chunk ID order.

```powershell
.venv\Scripts\python.exe -X utf8 02-hybrid-rag/run.py 'What was recalled on the 2007 All In One Mobility Town & Country?' --dense-k 20 --sparse-k 20
```

Run from the root. Use --size 500 or 5000 and --top-k 3. JSON includes ranks, scores, source lines, original fields, spans, snapshot hash and NHTSA citation labels. See the [comparison](../documentation/phase2-retrieval.md) for timings, limitations and optional generation requirements.


## Portfolio guide — Hybrid RAG

[Collection guide](../../README.md) · [Recall project](../README.md) · [CLI](run.py)

Hybrid retrieval combines lexical and dense rankings. Use it when a query contains both a part identifier and a description of a symptom.

### How it works

```mermaid
flowchart TD
    N0["Question"] --> N1["E5 candidates"] --> N2["Fuse ranks"] --> N3["Inspect passages"]
    N0 --> N4["BM25 candidates"] --> N2
```

**Illustrative industry use case.** A parts desk searches for a named seat mechanism using an unfamiliar description of its failure.

**Tradeoffs.** BM25 rewards distinctive terms while vectors capture related wording. Two searches cost more than one, and fusion can still bury an exact match.

### Run in Recall Intelligence AI

Use the prepared historical CLI index. The command retrieves evidence locally without an LLM request. Follow the [collection setup](../../README.md#getting-started) and run from the `01-recall-intelligence-ai/` project folder in PowerShell.

```powershell
$py = ".\.venv\Scripts\python.exe"
$q = "What is the remedy for campaign 10V271000?"
& $py -X utf8 02-hybrid-rag/run.py $q --dense-k 20 --sparse-k 20
```

**Shared implementation** · [retrieval](../shared/retrieval.py) · [embeddings](../shared/embeddings.py)

### Historical evidence and limitations

On the 36 shared answerable questions, record recall@5 was **86.1%**, MRR@5 was **0.664** and median retrieval took **79.45 ms**. BM25 alone reached 83.3% recall@5, .736 MRR@5 and 32.14 ms median. Hybrid improved recall but lowered MRR. Compare the original ranks before choosing a method.

The [published evaluation](../documentation/evaluation.md) used the separate year-balanced application sample. Its provisional or programmatically derived labels lacked independent human review. These are historical retrieval results, not a fresh run or a measure of generated-answer accuracy.
