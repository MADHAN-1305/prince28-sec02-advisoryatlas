# Ingestion report

<!-- generated:start -->
_Generated 27 Nov 2026 15:28 from the database._

| What | Count |
|---|---|
| Documents in the database | 57 |
| Pages | 76 |
| Tokens of text (characters ÷ 4) | 42,427 |
| Files the parser gave up on | 0 |
| Documents with an extracted record | 57 |
| Documents whose extraction failed | 0 |

| Queue | Count |
|---|---|
| Ingest jobs started | 5 |
| Items finished (done or skipped) | 60 |
| Items that needed more than one try | 10 |
| Items in the dead-letter list | 1 |

Model calls for extraction: 235 · tokens in 247,683 · tokens out 130,259 · cost at list price Rs 5.08

Last job `a1592d782fb842f597c56cc2f67c6b63`: 1 requested, 1 ok, 0 failed, 29.0 minutes.

Dead-letter list by stage: extract 1
<!-- generated:end -->

## What I learnt


- I learned how Redis and ARQ process documents in the background without blocking the API.
- I learned how worker recovery, retries and idempotency prevent lost tasks and duplicate documents.
- I learned that model rate limits, token usage and schema validation affect ingestion performance.
