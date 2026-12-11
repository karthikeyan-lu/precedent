# Precedent

**Answers from your own records, with the evidence.**

Precedent is an on-premise AI assistant with two workspaces:

- **KYC questionnaire automation**: drafts answers to KYC and due-diligence questionnaires from a
  company's own approved documents, cites the document, section and page, flags what the documents
  do not contain, and leaves every decision to a person (four-eyes approval, audit trail, Excel export).
- **Incident history**: finds how similar past incidents were fixed in ServiceNow and Jira exports,
  in about a second, with a short summary that cites ticket numbers.

This repository holds the **demo videos and documentation**. The demo site is published with GitHub
Pages from `index.html`.

All companies, people, tickets and documents shown are **synthetic and fictional**.

## Demo videos

| Workspace | Video | Transcript | Slides | Write-up |
|---|---|---|---|---|
| KYC questionnaire automation | [video](videos/precedent-kyc-demo.mp4) | [.srt](videos/precedent-kyc-demo.en.srt) | [PDF](slides/precedent-kyc-deck.pdf) | [kyc-solution.md](docs/kyc-solution.md) |
| Incident history | [video](videos/precedent-incidents-demo.mp4) | [.srt](videos/precedent-incidents-demo.en.srt) | [PDF](slides/precedent-incidents-deck.pdf) | [incidents-solution.md](docs/incidents-solution.md) |

## Contents

```
index.html          demo site (GitHub Pages)
videos/             demo videos and English transcripts
assets/             video posters
docs/
  kyc-solution.md   KYC: architecture, model choice, prompts, controls, workflow, limits
  incidents-solution.md  Incidents: architecture, models, prompts, controls, limits
  architecture.md   how both workspaces work
  diagrams/         system overview, KYC pipeline, review workflow, access control, incident pipeline (SVG + PNG)
  kyc-results.md    KYC evaluation results
  incidents-results.md  incident search evaluation results
  responsible-ai.md security, GDPR and EU AI Act notes
slides/             presentation decks (PDF)
```

## Technology

Python, Streamlit, FastAPI, PostgreSQL + pgvector, BM25 + `BAAI/bge-small-en-v1.5` embeddings,
`cross-encoder/ms-marco-MiniLM-L-6-v2` re-ranker, `qwen2.5` via Ollama (local), Docker.

## Author

Built by Karthikeyan Marimuthu as a proof of concept.
