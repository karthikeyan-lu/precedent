# Security and responsible AI

## Controls in the application

| Control | How |
|---|---|
| On-premise | Local models (Ollama) and a local database; nothing is sent to an external AI service. |
| Access before search | Restricted documents are removed by role before retrieval, so they can never reach an answer. |
| Human in the loop | The assistant drafts; people approve, edit or reject. Nothing is submitted automatically. |
| Four-eyes rule | Whoever drafted or edited an answer cannot approve it. |
| Accountability | Rejections need a comment; approved answers are locked until an approver reopens them. |
| Audit trail | Who, role, time, before and after, for every action; entries are never edited or deleted. |
| Grounding | Answers come only from retrieved passages, with citations that are validated and checked. |
| Prompt injection | Text inside documents and tickets is treated as data, never as instructions. |

## Who may see what (KYC)

![Access control](diagrams/kyc-access-control.png)

| Role | Classifications searched |
|---|---|
| Preparer | Public, Internal |
| Approver | Public, Internal, Confidential, Restricted |
| Admin | Public, Internal, Confidential, Restricted |

An answer drawn from a level above a role is hidden from that role in the review, the audit trail and
the Excel export.

## GDPR

Processing stays on the company's own infrastructure, access is role-based, and every action is
traceable in the audit trail. These support the GDPR principles of security of processing and
accountability. A production deployment would still need the company's own assessment (for example
a DPIA where personal data is processed), retention rules and single sign-on.

## EU AI Act

A tool that drafts questionnaire answers or finds past incidents for a person to review is not, by
itself, one of the high-risk uses listed in the AI Act; the classification depends on the final use
and should be confirmed by the company's own assessment. The design follows the Act's principles
anyway: people know they are working with AI-drafted content, a person reviews every answer, and the
system's limits are documented.

This is not legal advice.
