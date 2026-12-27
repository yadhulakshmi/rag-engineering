# Hybrid RAG

[Collection guide](../README.md) · [Recall walkthrough](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/02-hybrid-rag/README.md) · [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/02-hybrid-rag/run.py)

Hybrid retrieval combines lexical and dense rankings. Use it when a query contains both a part identifier and a description of a symptom.

## How it works

```mermaid
flowchart TD
    N0["Question"] --> N1["E5 candidates"] --> N2["Fuse ranks"] --> N3["Inspect passages"]
    N0 --> N4["BM25 candidates"] --> N2
```

**Illustrative industry use case.** A parts desk searches for a named seat mechanism using an unfamiliar description of its failure.

**Tradeoffs.** BM25 rewards distinctive terms while vectors capture related wording. Two searches cost more than one, and fusion can still bury an exact match.

## Run in Recall Intelligence AI

Use the prepared historical CLI index. The command retrieves evidence locally without an LLM request. Follow the [collection setup](../README.md#getting-started) and run from the Recall repository root in PowerShell.

```powershell
$py = ".\.venv\Scripts\python.exe"
$q = "What is the remedy for campaign 10V271000?"
& $py -X utf8 02-hybrid-rag/run.py $q --dense-k 20 --sparse-k 20
```

**Shared implementation** · [retrieval](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/retrieval.py) · [embeddings](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/embeddings.py)

## Historical evidence and limitations

On the 36 shared answerable questions, record recall@5 was **86.1%**, MRR@5 was **0.664** and median retrieval took **79.45 ms**. BM25 alone reached 83.3% recall@5, .736 MRR@5 and 32.14 ms median. Hybrid improved recall but lowered MRR. Compare the original ranks before choosing a method.

The [published evaluation](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/evaluation.md) used the separate year-balanced application sample. Its provisional or programmatically derived labels lacked independent human review. These are historical retrieval results, not a fresh run or a measure of generated-answer accuracy.
