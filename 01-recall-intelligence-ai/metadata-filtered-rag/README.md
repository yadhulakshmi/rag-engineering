# Metadata-filtered retrieval

Use --dense for FAISS alone or omit it for hybrid. A single campaign ID in the question is recognized automatically. Filters combine with AND and apply before candidate selection. Text matches exactly after case and whitespace normalization. Use --campaign, --manufacturer, --make, --model, --year, --unknown-year, --component, --report-date YYYY-MM-DD or --report-year. Missing matches produce an explicit insufficient_evidence result. Distinct vehicle records remain separate.

```powershell
.venv\Scripts\python.exe -X utf8 metadata-filtered-rag/run.py 'What is the corrective action for NHTSA campaign 10V271000?' --top-k 3
```

Run from the root. Use --size 500 or 5000 and --top-k 3. JSON includes ranks, scores, source lines, original fields, spans, snapshot hash and NHTSA citation labels. See the [comparison](../documentation/phase2-retrieval.md) for timings, limitations and optional generation requirements.


## Portfolio guide — Metadata-filtered retrieval

[Collection guide](../../README.md) · [Recall project](../README.md) · [CLI](run.py)

Exact metadata constraints restrict which results can enter the shortlist. Use them when a campaign ID, model year or component is known.

### How it works

```mermaid
flowchart TD
    N0["Question and filters"] --> N1["Resolve campaign ID"] --> N2["Identify eligible records"] --> N3["Select ranked candidates"] --> N4["Return distinct records"]
    N2 --> N5["Report insufficient evidence"]
```

**Illustrative industry use case.** A fleet manager narrows a campaign to the affected model year while retaining separate vehicle records.

**Tradeoffs.** Filtering avoids irrelevant vehicle associations. A wrong value can eliminate useful evidence. Multiple constraints combine with AND.

### Run in Recall Intelligence AI

Use the prepared historical CLI index. The command retrieves evidence locally without an LLM request. Follow the [collection setup](../../README.md#getting-started) and run from the `01-recall-intelligence-ai/` project folder in PowerShell.

```powershell
$py = ".\.venv\Scripts\python.exe"
$q = "What is the remedy for campaign 10V271000?"
& $py -X utf8 metadata-filtered-rag/run.py $q --top-k 3
```

**Shared implementation** · [retrieval](../shared/retrieval.py) · [advanced_cli](../shared/advanced_cli.py)

### Historical evidence and limitations

On the 36 shared answerable questions, record recall@5 was **100.0%**, MRR@5 was **0.979** and median retrieval took **76.23 ms**. Filtered hybrid and multi-query both received extra metadata on five of 36 questions. Unfiltered hybrid missed all five. The dense search scores the saved index before selecting eligible candidates. A single campaign ID can be inferred from the question.

The [published evaluation](../documentation/evaluation.md) used the separate year-balanced application sample. Its provisional or programmatically derived labels lacked independent human review. These are historical retrieval results, not a fresh run or a measure of generated-answer accuracy.
