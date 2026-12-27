# Multilingual RAG

The cached multilingual E5 model embeds the original question and searches English recall passages. Use --language en, ml or hi to specify the requested answer language. Dense is the default. Hybrid adds English keyword ranks through RRF. No translation service or English reranker is used. The source text, citation labels and campaign numbers remain available in JSON.

```powershell
.venv\Scripts\python.exe -X utf8 05-multilingual-rag/run.py 'Which recalls mention VMI/Ricon 6-way power seat bases?' '--language' 'en'
.venv\Scripts\python.exe -X utf8 05-multilingual-rag/run.py 'VMI/Ricon 6-വേ പവർ സീറ്റ് ബേസുകളെക്കുറിച്ച് ഏത് തിരിച്ചുവിളിക്കലുകളിലാണ് പറയുന്നത്?' '--language' 'ml' '--method' 'hybrid'
.venv\Scripts\python.exe -X utf8 05-multilingual-rag/run.py 'किन रिकॉल में VMI/Ricon 6-वे पावर सीट बेस का उल्लेख है?' '--language' 'hi'
```

The six runs asked about VMI/Ricon 6-way power seat bases. The table lists campaigns in rank order. An asterisk marks a matching passage.

| Language | Method | Ranked campaigns | First relevant rank | ms |
|---|---|---|---:|---:|
| English | Dense | 10V271000*, 10V338000*, 10V271000* | 1 | 75.08 |
| English | Hybrid | 10V338000*, 10V270000*, 10V271000* | 1 | 100.10 |
| Malayalam | Dense | 11V462000, 10V271000*, 10V271000* | 2 | 78.19 |
| Malayalam | Hybrid | 10V338000*, 10V271000*, 11V462000 | 1 | 81.15 |
| Hindi | Dense | 11V462000, 10V271000*, 10V271000* | 2 | 82.55 |
| Hindi | Hybrid | 10V338000*, 10V271000*, 11V462000 | 1 | 83.72 |

The shared Latin product name gives English BM25 a useful match here. Other questions may behave differently. The Python function accepts an injected provider for language-specific grounded answers. Only mocked output and citation validation were tested. The CLI is retrieval-only.

## Local execution

Use the existing Windows Python 3.12.4 environment, cached CPU model and saved index. The default corpus is 5,000 records. Use --size 500 for a smaller run, --top-k to adjust results and explicit metadata flags such as --campaign or --year. Timings exclude startup and model loading. The portfolio covers reports from 2010–2019. These checks do not establish VIN eligibility or general accuracy.


## Portfolio guide — Multilingual RAG

[Collection guide](../../README.md) · [Recall project](../README.md) · [CLI](run.py)

A multilingual embedding model searches English passages using questions in English, Malayalam or Hindi. Use it when readers and source documents use different languages.

### How it works

```mermaid
flowchart TD
    N0["Question in supported language"] --> N1["Multilingual E5"] --> N2["Search English passages"] --> N3["Show original evidence"]
    N2 --> N4["Optional approved generation"] --> N5["Check citations"]
```

**Illustrative industry use case.** A service representative searches English recall notices using a customer’s Malayalam question.

**Tradeoffs.** Local retrieval needs no translation service. English keyword matching can miss translated terms, and a retrieved passage may still need explanation.

### Run in Recall Intelligence AI

Use the prepared historical CLI index. The command retrieves evidence locally without an LLM request. Follow the [collection setup](../../README.md#getting-started) and run from the `01-recall-intelligence-ai/` project folder in PowerShell.

```powershell
$py = ".\.venv\Scripts\python.exe"
& $py -X utf8 05-multilingual-rag/run.py 'VMI/Ricon 6-വേ പവർ സീറ്റ് ബേസുകളെക്കുറിച്ച് ഏത് തിരിച്ചുവിളിക്കലുകളിലാണ് പറയുന്നത്?' --language ml --method hybrid
```

**Shared implementation** · [multilingual](../shared/multilingual.py) · [embeddings](../shared/embeddings.py) · [llm_provider](../shared/llm_provider.py)

### Historical evidence and limitations

Dense and hybrid each recovered four of six questions at five. Both missed the Malayalam and Hindi truck-wiring questions. In a separate three-request generation check, English and Hindi returned cited answers. Hindi overstated certainty and lacked repair detail. Malayalam generation failed and returned English evidence only.

The [published evaluation](../documentation/evaluation.md) used the separate year-balanced application sample. Its provisional or programmatically derived labels lacked independent human review. These are historical retrieval results, not a fresh run or a measure of generated-answer accuracy.
