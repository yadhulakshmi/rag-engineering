# Multilingual RAG

[Collection guide](../README.md) · [Recall walkthrough](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/05-multilingual-rag/README.md) · [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/05-multilingual-rag/run.py)

A multilingual embedding model searches English passages using questions in English, Malayalam or Hindi. Use it when readers and source documents use different languages.

## How it works

```mermaid
flowchart TD
    N0["Question in supported language"] --> N1["Multilingual E5"] --> N2["Search English passages"] --> N3["Show original evidence"]
    N2 --> N4["Optional approved generation"] --> N5["Check citations"]
```

**Illustrative industry use case.** A service representative searches English recall notices using a customer’s Malayalam question.

**Tradeoffs.** Local retrieval needs no translation service. English keyword matching can miss translated terms, and a retrieved passage may still need explanation.

## Run in Recall Intelligence AI

Use the prepared historical CLI index. The command retrieves evidence locally without an LLM request. Follow the [collection setup](../README.md#getting-started) and run from the Recall repository root in PowerShell.

```powershell
$py = ".\.venv\Scripts\python.exe"
& $py -X utf8 05-multilingual-rag/run.py 'VMI/Ricon 6-വേ പവർ സീറ്റ് ബേസുകളെക്കുറിച്ച് ഏത് തിരിച്ചുവിളിക്കലുകളിലാണ് പറയുന്നത്?' --language ml --method hybrid
```

**Shared implementation** · [multilingual](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/multilingual.py) · [embeddings](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/embeddings.py) · [llm_provider](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/llm_provider.py)

## Historical evidence and limitations

Dense and hybrid each recovered four of six questions at five. Both missed the Malayalam and Hindi truck-wiring questions. In a separate three-request generation check, English and Hindi returned cited answers. Hindi overstated certainty and lacked repair detail. Malayalam generation failed and returned English evidence only.

The [published evaluation](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/evaluation.md) used the separate year-balanced application sample. Its provisional or programmatically derived labels lacked independent human review. These are historical retrieval results, not a fresh run or a measure of generated-answer accuracy.
