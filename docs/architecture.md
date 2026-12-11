# Architecture

Precedent is one application with two workspaces that share the same search engine, local models,
sign-in and audit trail. Everything runs on the company's own machine or server.

![System overview](diagrams/system-overview.png)

Detailed KYC diagrams: [pipeline](diagrams/kyc-pipeline.png) · [review workflow](diagrams/kyc-review-workflow.png) ·
[access control](diagrams/kyc-access-control.png). Full KYC write-up: [kyc-solution.md](kyc-solution.md).

Incident diagram: [incident pipeline](diagrams/incident-pipeline.png). Full incident write-up: [incidents-solution.md](incidents-solution.md).

## Shared components

| Component | Choice | Why |
|---|---|---|
| Keyword search | BM25 | Exact codes, error numbers and names |
| Semantic search | `BAAI/bge-small-en-v1.5` | Small, fast, strong English retrieval on a CPU |
| Fusion and re-ranking | reciprocal rank fusion, then `cross-encoder/ms-marco-MiniLM-L-6-v2` | Reads question and passage together; keeps the best candidates |
| Language model | `qwen2.5:7b` via Ollama (drafting, checking, incident summaries) | Runs locally; no data leaves the company |
| Stores | Incidents: PostgreSQL + pgvector. KYC: index as files (NumPy vectors + JSON), questionnaires, reviews and audit in SQLite | pgvector scales the larger ticket history; the KYC document set is small and the review data needs simple transactions |
| UI / API | Streamlit / FastAPI | Simple to run on-premise; the REST API exposes incident search (KYC is used through the UI) |
| Deployment | Docker Compose | UI, API, database and the incident indexer as containers; the KYC index is rebuilt from the UI |

## KYC questionnaire automation

1. **Ingest.** Each approved document is read page by page and split at its numbered sections. Each
   passage keeps its document, version, section, heading path, page and classification (Public,
   Internal, Confidential, Restricted). Earlier approved answers are indexed as a source too.
2. **Retrieve.** For each question, passages the user's role may not see are removed **before** the
   search. The top 20 candidates are re-ranked and the best 5 are kept.
3. **Evidence gate.** If no passage is relevant enough, the model is not called and the question is
   marked "needs information".
4. **Draft.** The model may use only the numbered passages, must cite them, must keep names and numbers
   exactly as written, and must answer "insufficient" rather than guess. Text inside documents is
   treated as data, not as instructions.
5. **Check.** Citations are validated against the retrieved passages, and a separate model call checks
   that every statement is supported by the cited text. Rules catch answers that only repeat the
   question.
6. **Confidence.** Evidence strength, the grounding check and citation validity are combined into a
   confidence score.
7. **Review.** Preparers draft and edit; approvers approve or reject (a rejection needs a comment).
   Whoever drafted or edited an answer cannot approve it. Approved answers are locked until reopened.
8. **Export.** Excel workbook: every answer with source, confidence and status, plus the audit trail.

## Incident history

1. **Ingest.** ServiceNow and Jira exports are unified. A local model writes a ticket card (symptom,
   root cause, fix) for each ticket, checked against the ticket's own text so it cannot add a fix that
   is not there.
2. **Search.** Keyword and vector search are fused and re-ranked. A calibrated threshold decides
   "nothing similar".
3. **Answer.** The ticket list appears first (about 0.1 s). The model then summarises only the tickets
   found and cites them; invalid citations are repaired or flagged. A second check asks whether the
   question really matches the tickets, and whether it is an incident at all (or a service request).
4. **Without AI.** Ticket lookups, follow-ups ("who fixed it?") and list requests ("high priority
   incidents this year") are answered from the data by rules.
