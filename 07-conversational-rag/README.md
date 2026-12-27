# Conversational RAG

[Collection guide](../README.md) · [Recall walkthrough](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/07-conversational-rag/README.md) · [CLI](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/07-conversational-rag/run.py)

Conversation-aware retrieval uses explicit session context to interpret follow-ups. Use it when a question like “What is the remedy?” depends on a previously named campaign.

## How it works

```mermaid
flowchart TD
    N0["New turn"] --> N1["Resolve subject"] --> N2["Search with current constraints"] --> N3["Return evidence"] --> N4["Retain recent turns"]
    N4 --> N1
```

**Illustrative industry use case.** A service agent asks about a defect, then its remedy and risk without repeating the vehicle name.

**Tradeoffs.** A short history reduces repetition. Ambiguous subject changes can carry forward the wrong scope. Reset the session when switching topics.

## Run in Recall Intelligence AI

Use the prepared historical CLI index. The command retrieves evidence locally without an LLM request. Follow the [collection setup](../README.md#getting-started) and run from the Recall repository root in PowerShell.

```powershell
$py = ".\.venv\Scripts\python.exe"
$q = "What is the remedy for campaign 10V271000?"
& $py -X utf8 07-conversational-rag/run.py $q 'What is the safety risk?' '/reset'
```

**Shared implementation** · [conversation](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/conversation.py) · [phase3_cli](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/shared/phase3_cli.py)

## Historical evidence and limitations

Two three-turn sequences retrieved the relevant record at rank one on all six turns, with a 59.87 ms median. This does not establish general dialogue accuracy. The default history is five turns.

The [published evaluation](https://github.com/yadhulakshmi/recall-intelligence-ai/blob/7aa674eb72eb6b12faf3e5a47836cb71a8f008dc/documentation/evaluation.md) used the separate year-balanced application sample. Its provisional or programmatically derived labels lacked independent human review. These are historical retrieval results, not a fresh run or a measure of generated-answer accuracy.
