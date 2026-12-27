# Naive RAG

[Collection guide](../README.md) · [Recall walkthrough](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/01-naive-rag/README.md) · [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/01-naive-rag/run.py)

Dense retrieval ranks passages by vector similarity. Start here to see what a single search can recover before introducing other ranking signals.

## How it works

```mermaid
flowchart TD
    N0["Question"] --> N1["E5 query vector"] --> N2["FAISS inner product search"] --> N3["Top passages"] --> N4["Source references"]
```

**Illustrative industry use case.** A help desk searches for a repair described in different words from the manual.

**Tradeoffs.** One index makes the baseline easy to inspect. A close vector can still describe the wrong vehicle or an unrelated topic.

## Run in Recall Intelligence AI

Use the prepared historical CLI index. The command retrieves evidence locally without an LLM request. Follow the [collection setup](../README.md#getting-started) and run from the Recall repository root in PowerShell.

```powershell
$py = ".\.venv\Scripts\python.exe"
$q = "What is the remedy for campaign 10V271000?"
& $py -X utf8 01-naive-rag/run.py ask --size 5000 --top-k 3 $q
```

**Shared implementation** · [embeddings](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/embeddings.py) · [vector_store](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/vector_store.py) · [documents](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/documents.py)

## Historical evidence and limitations

On the 36 shared answerable questions, record recall@5 was **38.9%**, MRR@5 was **0.389** and median retrieval took **56.94 ms**. The historical demo returned a fuel filler pipe remedy for a question about the capital of France. Inspect the source before treating a hit as evidence.

The [published evaluation](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/evaluation.md) used the separate year-balanced application sample. Its provisional or programmatically derived labels lacked independent human review. These are historical retrieval results, not a fresh run or a measure of generated-answer accuracy.
