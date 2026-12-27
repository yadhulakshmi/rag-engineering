# Conversational RAG

Run the interactive session or supply a sequence of questions. Each session keeps a bounded history of retrieval results, original queries, contextualized queries and source citations. The default is five turns. Use --history 1 through 20. Type /reset to clear context or /quit to exit.

```powershell
.venv\Scripts\python.exe -X utf8 07-conversational-rag/run.py
.venv\Scripts\python.exe -X utf8 07-conversational-rag/run.py 'What was recalled on the 2007 All In One Mobility Town & Country in campaign 10V271000?' 'What is the remedy?' 'What is the safety risk?' 'What was recalled on the 2006 Dodge Grand Caravan in campaign 10V338000?' '/reset' 'What is the capital of France?'
```

The session recognizes campaign IDs and explicit make/model phrases in the corpus. A short remedy or risk follow-up reuses the active vehicle constraints. A new subject replaces them. Generated answers never supply context. An injected provider can rewrite a follow-up in Python using a validated JSON query field. The original filters still apply. Only mocked rewrites were tested.

The initial Town & Country query returned record 86294 in 101.64 ms. Remedy and safety follow-ups retained it in 79.11 and 68.67 ms. Changing to the Dodge Grand Caravan and campaign 10V338000 returned record 84286 in 65.08 ms. After reset, the France question returned unrelated candidates in 49.46 ms with no prior constraints. The local rules can miss paraphrases and unusual vehicle names.

## Local execution

Use the existing Windows Python 3.12.4 environment, cached CPU model and saved index. The default corpus is 5,000 records. Use --size 500 for a smaller run, --top-k to adjust results and explicit metadata flags such as --campaign or --year. Timings exclude startup and model loading. The portfolio covers reports from 2010–2019. These checks do not establish VIN eligibility or general accuracy.


## Portfolio guide — Conversational RAG

[Collection guide](../../README.md) · [Recall project](../README.md) · [CLI](run.py)

Conversation-aware retrieval uses explicit session context to interpret follow-ups. Use it when a question like “What is the remedy?” depends on a previously named campaign.

### How it works

```mermaid
flowchart TD
    N0["New turn"] --> N1["Resolve subject"] --> N2["Search with current constraints"] --> N3["Return evidence"] --> N4["Retain recent turns"]
    N4 --> N1
```

**Illustrative industry use case.** A service agent asks about a defect, then its remedy and risk without repeating the vehicle name.

**Tradeoffs.** A short history reduces repetition. Ambiguous subject changes can carry forward the wrong scope. Reset the session when switching topics.

### Run in Recall Intelligence AI

Use the prepared historical CLI index. The command retrieves evidence locally without an LLM request. Follow the [collection setup](../../README.md#getting-started) and run from the `01-recall-intelligence-ai/` project folder in PowerShell.

```powershell
$py = ".\.venv\Scripts\python.exe"
$q = "What is the remedy for campaign 10V271000?"
& $py -X utf8 07-conversational-rag/run.py $q 'What is the safety risk?' '/reset'
```

**Shared implementation** · [conversation](../shared/conversation.py) · [phase3_cli](../shared/phase3_cli.py)

### Historical evidence and limitations

Two three-turn sequences retrieved the relevant record at rank one on all six turns, with a 59.87 ms median. This does not establish general dialogue accuracy. The default history is five turns.

The [published evaluation](../documentation/evaluation.md) used the separate year-balanced application sample. Its provisional or programmatically derived labels lacked independent human review. These are historical retrieval results, not a fresh run or a measure of generated-answer accuracy.
