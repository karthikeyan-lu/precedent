# Incident history: results

Measured on a synthetic, fictional set of 200 IT and operations tickets (ServiceNow and Jira export
formats, including tickets whose close notes only say "Resolved"), with laptop-sized local models.
The success criteria were set before building, and the test questions were held out.

| Measure | Questions in a tester's own words¹ | Generated test set |
|---|---|---|
| Right past incident in the top 5 | 90% (19/21) | 95% (53/56) |
| Says "nothing similar" when there is none | 80% (8/10) | 75% (6/8) |
| Citations to tickets that were not found | 0 (of 31) | 0 (of 74) |
| Key fix present in the AI summary | 76–86%² | 92% |
| Time to tickets / full answer (95th percentile) | 0.14 s / 5.7–7.8 s | 0.12 s / 7.9 s |

¹ Written and committed before scoring, by a tester outside the data generator.
² Two runs of the same questions; model output varies between runs, retrieval does not.

Moving the index from files to PostgreSQL + pgvector gave identical results on all 64 test questions.

The demo video uses the corporate IT tickets of a generated set (102 tickets: VPN, Oracle, printing,
Outlook, customer portal and similar).

## Limits

- Synthetic data: it shows the method works on realistic export formats, not how well it will work on
  a given company's tickets.
- Small question sets, so confidence intervals are wide.
- Laptop-sized models; answer quality is expected to improve with a larger model on a GPU server.
- Production needs single sign-on and per-user ticket visibility.
