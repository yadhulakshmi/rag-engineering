# Corrective RAG

[Collection guide](../README.md) · [Recall walkthrough](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/08-corrective-rag/README.md) · [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/08-corrective-rag/run.py)

Corrective retrieval checks evidence before accepting it. Use this experimental path to study when a system should retry or return insufficient evidence.

## How it works

```mermaid
flowchart TD
    N0["Dense results"] --> N1["Check fields and overlap"] --> N2["Accept evidence"]
    N1 --> N3["Retry within budget"] --> N1
    N1 --> N4["Return insufficient evidence"]
```

**Illustrative industry use case.** A compliance reviewer wants remedy questions backed by corrective-action text rather than a description of the defect.

**Tradeoffs.** Explicit rejection reasons make failures inspectable. Lexical checks can reject synonyms and legitimate differences between statements.

## Run in Recall Intelligence AI

Use the prepared historical CLI index. The command retrieves evidence locally without an LLM request. Follow the [collection setup](../README.md#getting-started) and run from the Recall repository root in PowerShell.

```powershell
$py = ".\.venv\Scripts\python.exe"
$q = "What is the remedy for campaign 10V271000?"
& $py -X utf8 08-corrective-rag/run.py $q --attempts 2
```

**Shared implementation** · [corrective](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/corrective.py) · [retrieval](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/retrieval.py)

## Historical evidence and limitations

On the 36 shared answerable questions, record recall@5 was **13.9%**, MRR@5 was **0.139** and median retrieval took **132.86 ms**. All eight negatives were rejected, but only five of 36 answerable questions were accepted. The false rejection rate was 86.1%. The default allows two corrections after dense retrieval, following filtered hybrid, BM25 and then multi-query if the budget permits. No external search is used.

The [published evaluation](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/evaluation.md) used the separate year-balanced application sample. Its provisional or programmatically derived labels lacked independent human review. These are historical retrieval results, not a fresh run or a measure of generated-answer accuracy.
