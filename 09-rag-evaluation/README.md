# RAG Evaluation

[Collection guide](../README.md) · [Recall walkthrough](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/09-rag-evaluation/README.md) · [Benchmark](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/09-rag-evaluation/benchmark.py) · [Renderer](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/09-rag-evaluation/render.py)

Evaluation measures retrieval against labelled evidence. Use it to compare changes on the same questions and identify failures before adopting a method.

## How it works

```mermaid
flowchart TD
    N0["Fixed cases"] --> N1["Warm retrieval"] --> N2["Deduplicate records"] --> N3["Score ranks and timing"] --> N4["Inspect misses"]
    N1 --> N5["Audit citations"]
```

**Illustrative industry use case.** A search team checks whether a new ranking rule improves recall without delaying support staff.

**Tradeoffs.** Per-question results expose missed records and latency. Small, provisional labels can favor familiar query patterns and cannot establish answer quality.

## Run in Recall Intelligence AI

Use the prepared Phase 4 sample. These commands generate local evaluation artifacts and charts. Follow the [collection setup](../README.md#getting-started) and run from the Recall repository root in PowerShell.

```powershell
$py = ".\.venv\Scripts\python.exe"
& $py -X utf8 09-rag-evaluation/benchmark.py
& $py -X utf8 09-rag-evaluation/render.py
```

**Shared implementation** · [evaluation](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/evaluation.py) · [retrieval](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/retrieval.py)

## Historical evidence and limitations

Six development cases were separate from 58 benchmark cases. The benchmark covered 36 shared answerable questions, six multilingual questions, six conversational turns, two graph queries and eight negatives. The independent audit verified 991 citation occurrences. Provenance does not establish answer faithfulness.

The [published evaluation](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/evaluation.md) used the separate year-balanced application sample. Its provisional or programmatically derived labels lacked independent human review. These are historical retrieval results, not a fresh run or a measure of generated-answer accuracy.
