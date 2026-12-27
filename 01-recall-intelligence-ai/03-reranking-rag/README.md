# Cross-encoder reranking

The cached English-oriented MiniLM cross-encoder scores the original question paired with each hybrid candidate. Use --pool 12 to limit CPU work. The output preserves dense, keyword and fusion ranks and scores. The model can demote exact campaign matches. Apply a campaign constraint when the identifier matters.

```powershell
.venv\Scripts\python.exe -X utf8 03-reranking-rag/run.py 'Which recalls mention VMI/Ricon 6-way power seat bases?' --pool 12
```

Run from the root. Use --size 500 or 5000 and --top-k 3. JSON includes ranks, scores, source lines, original fields, spans, snapshot hash and NHTSA citation labels. See the [comparison](../documentation/phase2-retrieval.md) for timings, limitations and optional generation requirements.


## Portfolio guide — Reranking RAG

[Collection guide](../../README.md) · [Recall project](../README.md) · [CLI](run.py)

A cross-encoder scores each question and passage together after initial retrieval. Use it when the first few positions matter and the candidate pool is manageable.

### How it works

```mermaid
flowchart TD
    N0["Hybrid candidates"] --> N1["Pair each with question"] --> N2["MiniLM scores"] --> N3["Reorder shortlist"] --> N4["Inspect original ranks"]
```

**Illustrative industry use case.** A technical support team wants the most relevant troubleshooting paragraph at the top of a shortlist.

**Tradeoffs.** Pairwise scoring can distinguish subtle wording. CPU time grows with the pool, and the English MiniLM model can demote exact campaign matches.

### Run in Recall Intelligence AI

Use the prepared historical CLI index. The command retrieves evidence locally without an LLM request. Follow the [collection setup](../../README.md#getting-started) and run from the `01-recall-intelligence-ai/` project folder in PowerShell.

```powershell
$py = ".\.venv\Scripts\python.exe"
$q = "What is the remedy for campaign 10V271000?"
& $py -X utf8 03-reranking-rag/run.py $q --pool 12
```

**Shared implementation** · [retrieval](../shared/retrieval.py) · [advanced_cli](../shared/advanced_cli.py)

### Historical evidence and limitations

On the 36 shared answerable questions, record recall@5 was **80.6%**, MRR@5 was **0.599** and median retrieval took **1087.58 ms**. Reranking improved MRR on the 15 vehicle, component and paraphrase questions but lost relevant records overall. The pool cannot recover a passage that initial retrieval missed.

The [published evaluation](../documentation/evaluation.md) used the separate year-balanced application sample. Its provisional or programmatically derived labels lacked independent human review. These are historical retrieval results, not a fresh run or a measure of generated-answer accuracy.
