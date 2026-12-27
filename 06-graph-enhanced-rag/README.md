# Graph-enhanced RAG

[Collection guide](../README.md) · [Recall walkthrough](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/06-graph-enhanced-rag/README.md) · [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/06-graph-enhanced-rag/run.py)

Graph-enhanced retrieval expands search hits through recorded relationships. Use it to investigate which vehicles or components connect to a campaign.

## How it works

```mermaid
flowchart TD
    N0["Filtered hybrid seeds"] --> N1["Traverse typed links"] --> N2["Recheck constraints"] --> N3["Rank linked records"] --> N4["Show paths"]
```

**Illustrative industry use case.** A fleet analyst traces several vehicle associations under one campaign before reviewing the individual notices.

**Tradeoffs.** Paths explain why a record was reached. Shared attributes can introduce irrelevant neighbors and cannot establish a shared defect.

## Run in Recall Intelligence AI

Use the prepared historical CLI index. The command retrieves evidence locally without an LLM request. Follow the [collection setup](../README.md#getting-started) and run from the Recall repository root in PowerShell.

```powershell
$py = ".\.venv\Scripts\python.exe"
$q = "What is the remedy for campaign 10V271000?"
& $py -X utf8 06-graph-enhanced-rag/run.py $q --depth 2 --candidates 12 --seeds 2
```

**Shared implementation** · [graph](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/graph.py) · [retrieval](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/retrieval.py)

## Historical evidence and limitations

Both graph and filtered hybrid recovered both records per question by rank three on two questions. Median retrieval was 225.75 ms versus 63.25 ms. This bounded NetworkX association graph is not full Microsoft GraphRAG.

The [published evaluation](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/evaluation.md) used the separate year-balanced application sample. Its provisional or programmatically derived labels lacked independent human review. These are historical retrieval results, not a fresh run or a measure of generated-answer accuracy.
