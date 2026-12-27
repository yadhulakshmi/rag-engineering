# Multi-query RAG

[Collection guide](../README.md) · [Recall walkthrough](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/04-multi-query-rag/README.md) · [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/04-multi-query-rag/run.py)

Search several formulations and fuse their ranks. Use this when the original wording might omit terms common in the source.

## How it works

```mermaid
flowchart TD
    N0["Original question"] --> N1["Local variants"] --> N2["Search each formulation"] --> N3["Fuse ranks"] --> N4["Review evidence"]
    N0 --> N2
```

**Illustrative industry use case.** A warranty analyst searches a complaint alongside variants emphasizing injury or remedy.

**Tradeoffs.** The original question remains searchable and all variants share constraints. Extra searches increase latency and added terms may distract from the original intent.

## Run in Recall Intelligence AI

Use the prepared historical CLI index. The command retrieves evidence locally without an LLM request. Follow the [collection setup](../README.md#getting-started) and run from the Recall repository root in PowerShell.

```powershell
$py = ".\.venv\Scripts\python.exe"
$q = "What is the remedy for campaign 10V271000?"
& $py -X utf8 04-multi-query-rag/run.py $q --queries 3
```

**Shared implementation** · [retrieval](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/retrieval.py) · [advanced_cli](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/advanced_cli.py)

## Historical evidence and limitations

On the 36 shared answerable questions, record recall@5 was **100.0%**, MRR@5 was **0.979** and median retrieval took **244.01 ms**. Three formulations mean the original plus two local variants. The shared benchmark supplied extra metadata on five cases. Optional provider expansion requires separate approval and is outside this example.

The [published evaluation](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/evaluation.md) used the separate year-balanced application sample. Its provisional or programmatically derived labels lacked independent human review. These are historical retrieval results, not a fresh run or a measure of generated-answer accuracy.
