# Metadata-filtered retrieval

[Collection guide](../README.md) · [Recall walkthrough](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/metadata-filtered-rag/README.md) · [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/metadata-filtered-rag/run.py)

Exact metadata constraints restrict which results can enter the shortlist. Use them when a campaign ID, model year or component is known.

## How it works

```mermaid
flowchart TD
    N0["Question and filters"] --> N1["Resolve campaign ID"] --> N2["Identify eligible records"] --> N3["Select ranked candidates"] --> N4["Return distinct records"]
    N2 --> N5["Report insufficient evidence"]
```

**Illustrative industry use case.** A fleet manager narrows a campaign to the affected model year while retaining separate vehicle records.

**Tradeoffs.** Filtering avoids irrelevant vehicle associations. A wrong value can eliminate useful evidence. Multiple constraints combine with AND.

## Run in Recall Intelligence AI

Use the prepared historical CLI index. The command retrieves evidence locally without an LLM request. Follow the [collection setup](../README.md#getting-started) and run from the Recall repository root in PowerShell.

```powershell
$py = ".\.venv\Scripts\python.exe"
$q = "What is the remedy for campaign 10V271000?"
& $py -X utf8 metadata-filtered-rag/run.py $q --top-k 3
```

**Shared implementation** · [retrieval](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/retrieval.py) · [advanced_cli](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/advanced_cli.py)

## Historical evidence and limitations

On the 36 shared answerable questions, record recall@5 was **100.0%**, MRR@5 was **0.979** and median retrieval took **76.23 ms**. Filtered hybrid and multi-query both received extra metadata on five of 36 questions. Unfiltered hybrid missed all five. The dense search scores the saved index before selecting eligible candidates. A single campaign ID can be inferred from the question.

The [published evaluation](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/evaluation.md) used the separate year-balanced application sample. Its provisional or programmatically derived labels lacked independent human review. These are historical retrieval results, not a fresh run or a measure of generated-answer accuracy.
