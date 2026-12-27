# Reranking RAG

[Collection guide](../README.md) · [Recall walkthrough](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/03-reranking-rag/README.md) · [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/03-reranking-rag/run.py)

A cross-encoder scores each question and passage together after initial retrieval. Use it when the first few positions matter and the candidate pool is manageable.

## How it works

```mermaid
flowchart TD
    N0["Hybrid candidates"] --> N1["Pair each with question"] --> N2["MiniLM scores"] --> N3["Reorder shortlist"] --> N4["Inspect original ranks"]
```

**Illustrative industry use case.** A technical support team wants the most relevant troubleshooting paragraph at the top of a shortlist.

**Tradeoffs.** Pairwise scoring can distinguish subtle wording. CPU time grows with the pool, and the English MiniLM model can demote exact campaign matches.

## Run in Recall Intelligence AI

Use the prepared historical CLI index. The command retrieves evidence locally without an LLM request. Follow the [collection setup](../README.md#getting-started) and run from the Recall repository root in PowerShell.

```powershell
$py = ".\.venv\Scripts\python.exe"
$q = "What is the remedy for campaign 10V271000?"
& $py -X utf8 03-reranking-rag/run.py $q --pool 12
```

**Shared implementation** · [retrieval](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/retrieval.py) · [advanced_cli](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/advanced_cli.py)

## Historical evidence and limitations

On the 36 shared answerable questions, record recall@5 was **80.6%**, MRR@5 was **0.599** and median retrieval took **1087.58 ms**. Reranking improved MRR on the 15 vehicle, component and paraphrase questions but lost relevant records overall. The pool cannot recover a passage that initial retrieval missed.

The [published evaluation](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/evaluation.md) used the separate year-balanced application sample. Its provisional or programmatically derived labels lacked independent human review. These are historical retrieval results, not a fresh run or a measure of generated-answer accuracy.
