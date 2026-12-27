# Phase 4 evaluation

The evaluation uses a separate sample under artifacts/phase4. The earlier 500 and 5,000 indexes remain the historical baselines. Run the commands from the repository root with Python 3.12.4.

```powershell
.venv\Scripts\python.exe -X utf8 scripts/plan_phase4.py
.venv\Scripts\python.exe -X utf8 09-rag-evaluation/build_cases.py
.venv\Scripts\python.exe -X utf8 09-rag-evaluation/benchmark.py
.venv\Scripts\python.exe -X utf8 09-rag-evaluation/render.py
.venv\Scripts\python.exe -m pytest -q --basetemp artifacts/pytest-phase4-final
```

The already approved build used scripts/build_phase4.py once. It refuses to overwrite either new index. The planning script checks the archive and extracted file, then rotates through report years in seed-2027 SHA-256 order. Within a year it cycles through hashed manufacturer and top-level component groups. Each group orders records by seeded ID hash. The first 500 records are the development prefix. This balances years and favors coverage of distinct groups. It does not estimate real recall prevalence.

The plan contains full distributions in distributions.csv and ordered IDs in manifest.json. The build checks each reusable chunk against the verified baseline and embeds only new chunks. It checks both saved indexes against their input vectors. The portfolio contains 5,060 chunks, including 942 reused and 4,118 newly embedded. Development includes 508 chunks, 83 reused and 425 new.

## Judgment protocol

cases.json has six development and 58 benchmark questions. The development campaigns are disjoint from benchmark campaigns. The first development question warms the models. All supporting records remain searchable. Answers use source-backed labels, with programmatically selected campaign or metadata matches and provisional defect, paraphrase and translation judgments. There was no independent human validation. The source field excerpts and eligible chunk IDs are recorded for inspection.

The shared comparison uses 36 answerable cases. Dense, BM25, hybrid and reranking receive the same question text. Filtered and multi-query retrieval receive explicit metadata on five cases and infer single campaign IDs. Multi-query adds two local formulations. Graph and filtered retrieval share two relationship questions. Multilingual dense and hybrid share six questions. Conversation has two three-turn sequences. Corrective retrieval also receives eight negatives. No method is ranked against results from a different question set.

Ranking metrics use distinct record IDs in retrieval order, with campaign IDs scored separately. Top five chunks are returned, so repeated records can leave fewer than five distinct records. Precision divides by K, recall by the number of labeled records. Hit rate counts any match. MRR uses the reciprocal of the first relevant rank within K. Binary nDCG discounts later matches and normalizes against the ideal ranking. Empty results on answerable questions score zero. Negative cases are excluded from these averages. Only corrective evidence acceptance is scored for abstention. A valid citation checks the label and indexed chunk. Provenance also checks the source line, field contents and spans. This does not establish answer accuracy.

The run loads each model and index once. Timings include one warm retrieval per case, with startup recorded separately. The P95 is linearly interpolated. The CPU measurements are specific to this laptop and are sensitive to background load. The per-question CSV, summary CSV, full JSON, report and SVG charts are in artifacts/phase4. Phase 1 live failures remain documented in the Naive RAG guide.

## Future generation evaluation

With separate approval, confirm the model and account limits, then sample a small fixed subset of answerable and negative cases. Record latency, token counts and failures. Review generated claims against the cited source spans, including uncertainty, remedy scope and language quality. Independently review abstention and unsupported claims. The existing mocked provider tests cover response handling only. No generation requests are part of this benchmark.


## Portfolio guide — RAG Evaluation

[Collection guide](../../README.md) · [Recall project](../README.md) · [Benchmark](benchmark.py) · [Renderer](render.py)

Evaluation measures retrieval against labelled evidence. Use it to compare changes on the same questions and identify failures before adopting a method.

### How it works

```mermaid
flowchart TD
    N0["Fixed cases"] --> N1["Warm retrieval"] --> N2["Deduplicate records"] --> N3["Score ranks and timing"] --> N4["Inspect misses"]
    N1 --> N5["Audit citations"]
```

**Illustrative industry use case.** A search team checks whether a new ranking rule improves recall without delaying support staff.

**Tradeoffs.** Per-question results expose missed records and latency. Small, provisional labels can favor familiar query patterns and cannot establish answer quality.

### Run in Recall Intelligence AI

Use the prepared Phase 4 sample. These commands generate local evaluation artifacts and charts. Follow the [collection setup](../../README.md#getting-started) and run from the `01-recall-intelligence-ai/` project folder in PowerShell.

```powershell
$py = ".\.venv\Scripts\python.exe"
& $py -X utf8 09-rag-evaluation/benchmark.py
& $py -X utf8 09-rag-evaluation/render.py
```

**Shared implementation** · [evaluation](../shared/evaluation.py) · [retrieval](../shared/retrieval.py)

### Historical evidence and limitations

Six development cases were separate from 58 benchmark cases. The benchmark covered 36 shared answerable questions, six multilingual questions, six conversational turns, two graph queries and eight negatives. The independent audit verified 991 citation occurrences. Provenance does not establish answer faithfulness.

The [published evaluation](../documentation/evaluation.md) used the separate year-balanced application sample. Its provisional or programmatically derived labels lacked independent human review. These are historical retrieval results, not a fresh run or a measure of generated-answer accuracy.
