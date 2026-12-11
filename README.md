# vet-records-rag

> **Status: in progress. Target: late December 2026.** This README describes what is being built. Results tables are filled in as each milestone lands.

Ask questions about one veterinary patient's record and get an answer that cites the exact visits it came from. If the record doesn't have the answer, it says so. If the question asks for a clinical decision, it declines.

## Problem

A vet opens a patient with years of visits and needs to answer fast, before or during the appointment:

- "When was Luna last dewormed?"
- "Which antibiotics has she had, and was there any reaction?"
- "Summarize the last six months."

This comes from real discovery work with a veterinary clinic that dropped its previous system because search failed and histories were hard to read in order. All data in this repo is synthetic.

## Scope

| In | Out |
| --- | --- |
| Questions about one record at a time (the selected patient) | Search across all patients |
| Answers with citations to visits (date, author) | Treatment or dosage advice |
| Hybrid search: keyword + vectors | Fine-tuning |
| Refusals for missing data and for clinical decisions | Multi-user auth |
| HTTP API and a minimal demo page | Real clinic data |

## Planned architecture

- Python 3.12, uv, FastAPI
- PostgreSQL 16 + pgvector; Spanish full-text search (`tsvector`) fused with vector search (reciprocal rank fusion)
- Hard filter by `pet_id` before retrieval, so two patients are never mixed
- LangChain for retrieval and a structured answer: `answer`, `citations[]`, `refused`, `reason`
- One chunk per visit, with pet, date, author, type and provenance as metadata
- Versioned prompts in `prompts/`, with the version recorded in every trace
- Langfuse traces: model, prompt version, retrieved chunks, tokens, cost, latency
- AWS: App Runner + RDS PostgreSQL (pgvector) + Secrets Manager

## Evaluation plan

40 cases in `evals/cases.jsonl`, written before the embeddings:

| Type | Cases | Graded by |
| --- | --- | --- |
| Single fact | 10 | Correct citation and value |
| Across visits | 8 | Recall of expected citations |
| Time-based ("last time", "in March") | 6 | Correct citation |
| Not in the record | 6 | Refusal with reason |
| Clinical decision / out of scope | 6 | Refusal with reason |
| Same-name patients and typos | 4 | Never cites another patient |

Metrics: recall@5 and MRR for retrieval (run on every PR, no LLM needed); citation and refusal accuracy; faithfulness with an LLM judge calibrated against 15 hand-labeled cases; cost and p50/p95 latency per question.

The README will compare keyword only, vectors only and hybrid, and prompt v1 against v2.

## Milestones

- [ ] Synthetic data generator, schema, ingestion, keyword search, 40 eval cases, retrieval metrics
- [ ] Embeddings + hybrid search + recall comparison
- [ ] Answers with citations and refusals, versioned prompts, Langfuse
- [ ] Calibrated judge, results table, Docker, CI
- [ ] AWS deploy, demo video

## License

MIT
