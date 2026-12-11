# KYC questionnaire automation: results

All data is synthetic and fictional. Each generated data set has a different company, different
facts and different wording: a company profile, five policies and procedures (one restricted), a
15-question questionnaire, five earlier approved answers and an answer key with the expected section
and facts for every question.

Model: `qwen2.5:7b` (drafting and grounding check), local via Ollama.

## Loaded data set (86 questions: 68 answerable, 18 not answerable from the documents)

| Measure | Result |
|---|---|
| Right section in the top 5 passages | 68 / 68 (100%) |
| Right section ranked first | 62 / 68 (91%) |
| Answer correct, with all key facts | 66 / 68 (97%) |
| Unanswerable questions flagged "needs information" | 17 / 18 |
| Restricted passages retrieved for a role without access | 0 / 86 |
| Answers with confidence 85–100% that were correct | 55 / 55 |

## Ten newly generated data sets

Generated with seeds that were not used while building the system. The last fix (an answer that only
described the document) was checked against these sets too (122 → 124 of 130 correct), so they are not
fully independent of the development.

| Measure | Result |
|---|---|
| Answer correct, with all key facts | 124 / 130 (95%) |
| Unanswerable questions flagged | 20 / 20 |
| Restricted passages leaked | 0 / 150 |
| Answers with confidence of 85% or more that were correct | 100 / 103 |

## Remaining failure types

- A key fact missing from an otherwise correct answer (for example a percentage or a deadline).
- A broad question ("Do you screen clients?") answered from a narrower passage.
- Flagging errors: an answerable question marked "needs information", or an unanswerable one answered
  from a related passage.

## Limits

- Synthetic documents only: a pilot on a compliance team's own policies is the real test.
- English only for now.
- The same model family drafts and checks; a different family for the check is a next step.
- Scanned PDFs (images) are not read (no OCR).
