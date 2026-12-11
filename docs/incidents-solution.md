# Incident history assistant: solution

When something breaks, engineers search ServiceNow and Jira for "has this happened before, and how
was it fixed?". Precedent finds the most similar past incidents in about a second, shows the
documented fix, and adds a short summary that cites the ticket numbers. When nothing similar exists,
it says so.

All data in this demo is synthetic and fictional (102 corporate IT tickets in the video).

**Contents:** [Problem](#problem) · [Inputs and output](#inputs-and-output) · [Architecture](#architecture) ·
[Model choice](#model-choice) · [Prompt design](#prompt-design) · [Controls](#controls) ·
[Answered without AI](#answered-without-ai) · [Evaluation](#evaluation) ·
[Limitations and next steps](#limitations-and-next-steps)

## Problem

- Keyword search misses tickets that describe the same fault in other words.
- Close notes often say only "Resolved"; the real fix sits in work notes or Jira comments.
- Finding the right precedent takes minutes to hours, usually during an outage.

## Inputs and output

**Inputs:** ServiceNow incident exports and Jira issue exports (CSV, Excel, or one ZIP), uploaded by an
administrator on the Incident data page and loaded into the assistant. Open tickets can also be looked
up by number (in the demo from an export file standing in for ServiceNow).

**Output:** the most similar past tickets (problem, root cause, fix, team, dates; "fix documented" or
not), a short summary that cites ticket numbers, or a clear "nothing similar" / "service request"
answer.

## Architecture

![System overview](diagrams/system-overview.png)

![Incident pipeline](diagrams/incident-pipeline.png)

| Stage | What happens |
|---|---|
| Ingest | Exports are cleaned and unified into one ticket format; the upload is checked before it is saved as a dataset. Loading archives the previous data, never deletes it. |
| Ticket cards | A local model writes a card per ticket: symptom, error codes, system, root cause and resolution, the last two only if the ticket's notes state them. A check removes a cause or fix the ticket does not support. Cards are cached, so tickets seen before are not processed again. |
| Index | BM25 keywords plus `bge-small-en-v1.5` vectors, stored in PostgreSQL + pgvector. |
| Search | Spelling corrected against words in the tickets; keyword and vector search (30 candidates each), fused by reciprocal rank fusion; sidebar filters (priority, team, system, source tool, closing period). |
| Re-rank and gate | `cross-encoder/ms-marco-MiniLM-L-6-v2` re-ranks; a threshold calibrated on development questions decides "nothing similar". |
| Answer | The tickets appear first (about 0.1 s). Then an AI check and a short summary from the top 3 tickets. |

## Model choice

| Role | Model | Why |
|---|---|---|
| Embeddings | `BAAI/bge-small-en-v1.5` | Small and fast on a CPU; shared with the KYC workspace |
| Re-ranker | `cross-encoder/ms-marco-MiniLM-L-6-v2` | Reads question and ticket together; much more precise than vectors alone |
| Ticket cards, AI check, summary | `qwen2.5:7b` via Ollama in the demo | Runs locally; the published results were measured with the smaller `qwen2.5:3b`, and the summary is the part a larger model improves |

## Prompt design

Summary prompt rules (paraphrased):

1. Use only the past tickets provided; no outside knowledge, no invented fixes.
2. Cite ticket numbers exactly as written, for every claim.
3. If a ticket differs from the question in a detail (another site or system), say so.
4. If a ticket has no documented resolution, say so instead of guessing.
5. Fix steps must come from a ticket's resolution; if the best match has none, use the next ticket that
   has one and name it; if none has a fix, write no steps.
6. Plain and short: a one- or two-sentence summary, numbered fix steps, and the resolving team.

The AI check asks, in JSON, whether the question is an incident or a service request, and which
candidate tickets describe the same problem. The ticket-card prompt extracts facts only, and leaves
cause and fix empty when the notes only say "resolved".

## Controls

1. **Routing before search:** ticket numbers, follow-ups, lists and "about" questions are answered from
   the data by rules.
2. **Relevance gate:** below the calibrated threshold, the answer is "nothing similar".
3. **AI check:** service requests are recognised; tickets that are not the same problem are not used.
4. **Citation check:** only tickets that were actually found may be cited; invalid citations are
   repaired or flagged.
5. **Fix-step check:** each fix step must be supported by a ticket's resolution or root cause (at least
   half of its words); otherwise it is removed, and the answer says how many steps were removed.
6. **Evidence first:** the ticket list is always shown; the summary can be switched off.

## Answered without AI

- **Ticket lookup** ("tell me about INC…"): that ticket first, then related incidents.
- **Follow-ups** ("tell me about the second one", "who fixed it?"): resolved by rules from the last answer.
- **Lists** ("high priority incidents in 2026", "Network team tickets this year"): filters, counts and a
  breakdown by system.
- **About the data** ("what data do you have?"): counts, sources and period.

## Evaluation

Measured on a 200-ticket synthetic test set with held-out questions and success criteria set before
building: right incident in the top 5 for 95% of generated test questions and 90% of questions written
by an independent tester; no citation to a ticket that was not found. Full table:
[incidents-results.md](incidents-results.md).

## Limitations and next steps

| Limitation | Next step |
|---|---|
| Synthetic tickets only | Pilot on real, anonymised ServiceNow and Jira exports, with the same evaluation |
| English only | Multilingual embeddings and re-ranker |
| Laptop-sized models; summary quality is the weakest metric | Larger model on a GPU server |
| Demo sign-in; no per-user ticket visibility | Single sign-on and ticket permissions |
| Open tickets come from an export file in the demo | Read-only ServiceNow / Jira API connection |
