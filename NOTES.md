Engineering notes: AdvisoryAtlas
D03 Â· PostgreSQL
Migrations (upgrade, downgrade, upgrade)
Command: uv run --active alembic downgrade -1
INFO  [alembic.runtime.migration] Context impl PostgresqlImpl.
INFO  [alembic.runtime.migration] Will assume transactional DDL.
INFO  [alembic.runtime.migration] Running downgrade 30996aea276f -> 6d9bb8be90cd, add gin index on metadata

Command: uv run --active alembic current

INFO  [alembic.runtime.migration] Context impl PostgresqlImpl.
INFO  [alembic.runtime.migration] Will assume transactional DDL.
6d9bb8be90cd

Command: uv run --active alembic upgrade head

INFO  [alembic.runtime.migration] Context impl PostgresqlImpl.
INFO  [alembic.runtime.migration] Will assume transactional DDL.
INFO  [alembic.runtime.migration] Running upgrade 6d9bb8be90cd -> 30996aea276f, add gin index on metadata

Command: uv run --active alembic history

6d9bb8be90cd -> 30996aea276f (head), add gin index on metadata
<base> -> 6d9bb8be90cd, create documents and pages
The loader is idempotent
Run 1:
records=20 inserted=20 updated=0 unchanged=0

Run 2:
records=20 inserted=0 updated=0 unchanged=20

Run 3 (after editing one record):
records=20 inserted=0 updated=1 unchanged=19
EXPLAIN for ?note_id=CIVN-2023-0280
-- 1) What the planner chooses on its own:
Seq Scan on documents  (cost=0.00..11.00 rows=1 width=36) (actual time=0.783..1.437 rows=1.00 loops=1)
  Filter: (metadata @> '{"note_id": "CIVN-2023-0280"}'::jsonb)
  Rows Removed by Filter: 19
  Buffers: shared read=3 dirtied=3
Planning:
  Buffers: shared hit=143 read=8 dirtied=1
Planning Time: 6.855 ms
Execution Time: 1.473 ms

-- 2) Seq scan switched off, to prove the index can be used:
Bitmap Heap Scan on documents  (cost=12.81..16.82 rows=1 width=36) (actual time=1.886..1.888 rows=1.00 loops=1)
  Recheck Cond: (metadata @> '{"note_id": "CIVN-2023-0280"}'::jsonb)
  Heap Blocks: exact=1
  Buffers: shared hit=2 read=2
  ->  Bitmap Index Scan on ix_documents_metadata_gin  (cost=0.00..12.81 rows=1 width=0) (actual time=1.841..1.841 rows=1.00 loops=1)
        Index Cond: (metadata @> '{"note_id": "CIVN-2023-0280"}'::jsonb)
        Index Searches: 1
        Buffers: shared hit=1 read=2
Planning:
  Buffers: shared hit=1
Planning Time: 0.095 ms
Execution Time: 1.953 ms
Why did the planner choose a Seq Scan on my table?

The table has only 20 records, so PostgreSQL considers checking all records cheaper than using an index. A sequential scan is reasonable for such a small table.

When would it switch to the GIN index?

When the table becomes larger and PostgreSQL estimates that using the index is cheaper than scanning every record.
D04 Â· Docker and Testing
Docker image
First Docker build:

Time: 9.4 seconds

Result: SUCCESS (20/20 steps finished)

Image: advisoryatlas:dev

Image ID: 5fa55c4c8840

Disk usage: 300 MB

Content size: 70 MB

Second Docker build:

Time: 12.9 seconds

Result: SUCCESS (20/20 steps finished)
Docker Compose status
Command: docker compose ps

API: Up (healthy)

PostgreSQL: Up (healthy)

Redis: Up (healthy)

All 3 containers are running successfully.
Docker migration logs
Command: docker compose logs migrate

Migrations completed:
- Created documents and pages.
- Added GIN index on metadata.
First loader run:

records=20 inserted=20 updated=0 unchanged=0

Second loader run:

records=20 inserted=0 updated=0 unchanged=20

Result: Migrations and loader completed successfully.
Database stop and recovery
Command: docker compose stop db

Result: PostgreSQL stopped successfully.

Command: docker compose start db

Result: PostgreSQL started successfully.

Verification: docker compose ps

PostgreSQL: Up (healthy)

API: Up (healthy)

Redis: Up (healthy)

Result: Database recovered successfully without recreating the container.
Unit test results
Command: uv run poe test

Test folder: tests/unit

Result: 16 passed, 0 failed

Execution time: 0.41 seconds

Status: All unit tests passed.
Integration test results
Command: uv run poe test-integration

Test folder: tests/integration

Result: 7 passed, 0 failed

Execution time: 4.22 seconds

Status: All integration tests passed.
Unit test coverage
Command: uv run poe cov

Total coverage: 83%

Statements: 254

Missing statements: 36

Tests: 16 passed, 7 skipped

Execution time: 3.78 seconds

Coverage report: 10 files skipped due to complete coverage.
Integration test coverage
Command: uv run pytest tests/integration --cov=advisoryatlas --cov-report=term-missing

TEST_DATABASE_URL: Set to local app_test database.

Total coverage: 85%

Statements: 254

Missing statements: 29

Tests: 7 passed, 0 failed

Execution time: 5.33 seconds

Coverage report: 8 files skipped due to complete coverage.
Explanation of uncovered lines
The integration-only coverage is 85%.

The combined unit and integration coverage is 96%.

The combined report shows 9 uncovered statements.

These represent code paths not executed by the combined test suite.
Non-root Docker verification
Command: docker run --rm advisoryatlas:dev id

Output:

uid=999(app) gid=999(app) groups=999(app)

Result: Container runs as the non-root app user, not root.
Docker build cache
Docker reused these layers (marked CACHED in build output):
- Copying uv binaries.
- Setting the working directory.
- Creating the non-root app user.
API health and readiness verification
With PostgreSQL running:

Command: Invoke-RestMethod http://localhost:8000/health

Output:

status: ok

app: advisoryatlas

env: local

Command: Invoke-RestMethod http://localhost:8000/ready

Output:

status: ready

database: True

With PostgreSQL stopped:

Command: docker compose stop db

Result: PostgreSQL stopped successfully.

Command: Invoke-RestMethod http://localhost:8000/health

Output:

status: ok

Command: Invoke-RestMethod http://localhost:8000/ready

Output:

status: not_ready

database: False

With PostgreSQL restarted:

Command: docker compose start db

Result: PostgreSQL started successfully.

Command: Invoke-RestMethod http://localhost:8000/ready

Output:

status: ready

database: True

Result:

The API remains healthy when the database stops, readiness detects database failure, and readiness returns to ready after database recovery.
Combined test coverage
Command:

Env: Test Database URL = "postgresql://app:YOUR_PASSWORD@localhost:5433/app_test" # pragma: allowlist secret

uv run --active pytest tests/unit tests/integration --cov=advisoryatlas --cov-report=term-missing

Results:

Total coverage: 96%

Statements: 254

Missing statements: 9

Tests: 23 passed

Execution time: 7.30 seconds

Result: Combined coverage exceeded the expected approximately 92%.
Examples of uncovered code and their impact
1. API database dependency (deps.py, lines 37-38):
The exception handler returns False when a database connection fails or times out. This prevents a database failure from crashing the health-check process. Its behaviour was verified by stopping PostgreSQL and checking /ready.
2. API middleware (middleware.py, lines 22-24):
The exception handler logs unexpected errors and returns a clean HTTP 500 response with a request ID. This helps protect internal error details and supports troubleshooting.

These uncovered paths are defensive error-handling code. Their absence from automated coverage does not necessarily indicate a defect.
D05 Â· Production Deployment, Monitoring and Rollback
GitHub Actions CI
Repository:

https://github.com/MADHAN-1305/prince28-sec02-advisoryatlas

Workflow: .github/workflows/ci.yml

Verification:
- Lint and test: PASSED
- Build image: PASSED
- Unit tests: 25 passed
- Code coverage: 92%
Production deployment
Platform: Render

Production URL:

https://advisoryatlas.onrender.com

API documentation:

https://advisoryatlas.onrender.com/docs

Health endpoint:

https://advisoryatlas.onrender.com/health

Readiness endpoint:

https://advisoryatlas.onrender.com/ready

Deployment verification:
- Docker image deployed from GitHub Container Registry.
- Production health endpoint returned HTTP 200.
- Readiness endpoint returned HTTP 200.
- Database readiness check: True.
- Documents API returned HTTP 200.
- Production smoke test: PASSED.
Final deployed commit:

ae29a4db5f3b36ee4158d47467144072e044442a
Uptime monitoring
Service: UptimeRobot

Monitor:
- Type: HTTP(S)
- URL: https://advisoryatlas.onrender.com/health
- Interval: 5 minutes
- Request method: HEAD
- Monitor status: UP
A public status page was created and linked through a README badge.

Public status page:

https://stats.uptimerobot.com/kZCO9kIPKH
Health endpoint verification
Production GET request:

Invoke-RestMethod https://advisoryatlas.onrender.com/health

Result:
- Status: ok
- App: advisoryatlas
- Environment: production
- Version: ae29a4db5f3b36ee4158d47467144072e044442a
GET and HEAD requests both returned HTTP 200.
Rollback and restoration drill
Procedure:
1. Manually deployed the previous production image using the CD workflow.
2. Verified the previous version through the production smoke test.
3. Triggered another manual CD deployment using the latest main commit.
4. Verified that the latest version was restored.
Rollback version:

a36fc5771ac6a20d1c90aba521c9e0b4fbad2747

Restored version:

ae29a4db5f3b36ee4158d47467144072e044442a

Final verification:
- /health: HTTP 200
- /ready: HTTP 200
- Database: True
- /v1/documents?limit=1: HTTP 200
- Smoke test: PASSED
Manual PowerShell verification confirmed the restored production version.

Result: Rollback and restoration drill completed successfully.
D06 Â· Collecting the corpus
- Start target: 300 CERT-In vulnerability notes (last 12 months).
- Collected today: 323 files, 425 pages, 24.8 MB (from DATASET.md).
- Source registry: 323 URLs (322 vulnerability notes and 1 advisory).
- Doors used: URL list (Door 1).
- Current status: 322 vulnerability note URLs registered. All 323 files downloaded and measured; document validation and reuse permission remain pending.
Licence check
Source	Licence or terms, in my words	May I show full text in answers?
CERT-In	Public government cybersecurity notices. Reproduction requires permission and proper attribution to CERT-In.	No, not without permission. Use original summaries, advisory IDs and source links instead.


robots.txt
- Site: https://www.cert-in.org.in/
- robots.txt: Its contents could not be reliably confirmed. The downloader checked the endpoint, but automated collection permission remains unverified.
- Blocked requests: The expanded download reported 0 blocked and 0 failed requests out of 323 sources. No restrictions were bypassed.
- Politeness: Used a 3-second delay in the interruption and resume test. The expanded download used --delay 2 --max-concurrency 1.
Kill and resume
- Run 1: I pressed Ctrl+C after 7 files.
- Run 2: downloaded=3, skipped=7.
- Run 3: downloaded=0, skipped=10.
- Incomplete files: No .part files remained.
- Manifest: 10 entries were recorded during the original resume test.
The downloader successfully resumed without fetching completed files again. Temporary .part files and the manifest help prevent incomplete downloads from being treated as completed documents.
Capacity (from docs/CAPACITY.md)
- Tokens per page, reported: 750.
- Full corpus target: 1,500+ notes and advisories (3+ years).
- Estimated tokens: 1.48 million.
- Estimated chunks: 4,254.
- One-time embedding cost: Approximately â‚¹24.
- Estimated vector storage: 13 MB.
- Estimated PostgreSQL text storage: 7 MB.
- Estimated raw storage: 115 MB.
The number that surprised me most
The estimated embedding cost for 1,500 documents is only â‚¹24, making initial processing affordable.

However, this estimate is based on just 10 files, so a larger representative sample is needed for more reliable capacity planning.
One thing that went wrong today, and how I fixed it
Git initially refused a commit because .pre-commit-config.yaml had unstaged modifications.

I fixed the issue by staging the configuration file and retrying the commit. All pre-commit checks subsequently passed.
Known limitations
- Only 10 documents were measured against the 300-note start target.
- The source registry contains 57 URLs, but these are not equivalent to 57 downloaded documents.
- Automated collection and storage permissions for CERT-In remain unconfirmed.
- Further verified documents and authorization are needed before expanding collection.
Day 7 - Parsing quality observations
- Successfully parsed all 10 available HTML advisory files.
- Extracted 21 pages in 11.8 seconds.
- No parsing failures were reported.
- Verified stored documents and pages using Neon SQL Editor.
Identified parsing issues
- Document titles are generic, such as "Vulnerability".
- Section headings are empty in the inspected pages.
- Extracted text contains navigation links and website footers.
Future improvements
- Extract the actual advisory title.
- Improve section heading detection.
- Remove website navigation and footer content.
- Expand the corpus to at least 20 files for further validation.
Day 7 - Full corpus parsing and failure analysis
- Successfully parsed 10 out of 10 available files.
- Total extracted pages: 21.
- Full corpus parsing command executed twice.
- 0 failures out of 10 files.
- Verified the parse_failures table using Neon SQL Editor.
- No failed files required repair or retry.
- Manual content comparison is required to assess parsing quality.
D07 Â· Parser comparison
<!-- parsers:start -->
File	Parsers (A / B)	Pages	A found	B found	Time (A / B)	Better, why
s2cmainservlet-2ec087d1.html	trafilatura / strip tags	1	2,251 chars, 0 headings, 0 tables	5,927 chars, 0 headings, 0 tables	0.88 s / 0.00 s	Trafilatura preferred: preserves affected versions and removes navigation clutter.
s2cmainservlet-2ac4b1a3.html	trafilatura / strip tags	2	3,125 chars, 0 headings, 0 tables	4,859 chars, 0 headings, 0 tables	0.11 s / 0.00 s	A preferred provisionally: more compact extraction
s2cmainservlet-d862f0df.html	trafilatura / strip tags	3	3,683 chars, 0 headings, 0 tables	5,828 chars, 0 headings, 0 tables	0.11 s / 0.00 s	A preferred provisionally: reduced text volume
s2cmainservlet-1c3ef068.html	trafilatura / strip tags	3	4,548 chars, 0 headings, 0 tables	6,022 chars, 0 headings, 0 tables	0.09 s / 0.00 s	Trafilatura is cleaner but misses the separate affected software list.
s2cmainservlet-142979be.html	trafilatura / strip tags	3	3,299 chars, 0 headings, 0 tables	5,541 chars, 0 headings, 0 tables	0.08 s / 0.00 s	A preferred provisionally: significant text reduction
s2cmainservlet-09e93a67.html	trafilatura / strip tags	1	2,375 chars, 0 headings, 0 tables	4,223 chars, 0 headings, 0 tables	0.09 s / 0.00 s	A preferred provisionally: concise extraction
s2cmainservlet-4189bf22.html	trafilatura / strip tags	3	4,682 chars, 0 headings, 0 tables	6,036 chars, 0 headings, 0 tables	0.15 s / 0.00 s	Trafilatura is cleaner but misses the separate affected system list.
s2cmainservlet-37491826.html	trafilatura / strip tags	1	2,522 chars, 0 headings, 0 tables	4,024 chars, 0 headings, 0 tables	0.11 s / 0.00 s	A preferred provisionally: shorter extraction
s2cmainservlet-d3612498.html	trafilatura / strip tags	3	3,311 chars, 0 headings, 0 tables	4,994 chars, 0 headings, 0 tables	0.09 s / 0.00 s	A preferred provisionally: reduced text volume
s2cmainservlet-3e2e5828.html	trafilatura / strip tags	1	2,907 chars, 0 headings, 0 tables	4,610 chars, 0 headings, 0 tables	0.09 s / 0.00 s	A preferred provisionally: compact extraction


<!-- parsers:end -->

### Comparison findings
- Compared all 10 available HTML documents.
- Trafilatura extracted fewer characters in all 10 files.
- Plain tag-stripping was faster.
- Neither parser detected structured headings or tables.
- Trafilatura is provisionally preferred for HTML extraction.
- Manual content verification is needed to confirm that important
  advisory information has not been lost.
- PDF comparison was not possible because the current corpus
  contains no PDF documents.
Manual parser comparison findings
- Compared all 10 available HTML files.
- Manually inspected 3 original HTML documents against
  their corresponding extracted pages in Neon.
- Advisory IDs, titles, dates and severity ratings
  were preserved in the inspected documents.
- Trafilatura reduced navigation and sidebar clutter.
- Separate affected software lists were missing in
  two inspected documents.
- Neither parser detected structured headings or tables.
- Plain tag-stripping was faster.
- Trafilatura is provisionally preferred, but affected
  software extraction requires improvement.
- The remaining seven verdicts are based on automated
  measurements rather than manual content verification.
D07 Â· Parsing my corpus
- Files in the manifest: 10
- Parsed: 10
- Failed: 0
- Pages in Postgres: 17
- Parsing coverage: 100%
Failures by reason
0 failures out of 10 files.
What I saw when I read my parsed pages
- Correct heading path: Multiple Vulnerabilities in
  Microsoft Products, page 2, References.
- Initial issue: CERT-In headings were not extracted
  correctly, and CIAD advisories were not recognized.
- Fix: Improved HTML extraction and added support
  for both CIVN and CIAD formats.
- Existing pages refreshed while preserving document IDs.
Known gaps
- Only 10 files were collected instead of the target 20.
- The available corpus contains HTML files, not PDFs.
- Real PDF parser performance was not evaluated.
Verification
- Unit tests: 55 passed.
- Integration tests: 11 passed.
- Ruff lint and formatting: passed.
- Page numbers and heading paths verified in Neon.
D08 - English vs Tamil token experiment
- Model: Groq openai/gpt-oss-20b
- Baseline input tokens: 226
- English input tokens: 234
- Tamil input tokens: 248
- English additional tokens: 8
- Tamil additional tokens: 22
- Tamil-to-English ratio: 2.75x
Observation:

For these messages, Tamil required more tokens than English.

Both refund questions were correctly declined as off-topic.

Gemini experienced errors, including HTTP 503.

Groq fallback successfully handled all three requests.
Document-based accuracy testing
- FortiOS affected versions: "I'm not sure."
- CERT-In advisory ID and fix: "I am not sure."
- No invented details observed.
- Both requests used Groq fallback.
- Limitation: Unable to answer document-specific questions.
- Week 3 retrieval is needed to address this limitation.
D08 - Usage and cost verification
- Date: 2026-11-25
- Total LLM calls: 26
- Errors: 11
- Fallbacks: 14
- Input tokens: 3540
- Output tokens: 1489
- Estimated cost: Rs 0.1135
- Neon SQL verification: PASS
- Usage endpoint verification: PASS
- Circuit breaker verification: PASS
- Original Gemini configuration restored.
- Gemini recovery blocked by ReadTimeout.
- Groq fallback remains operational.
- No invented details observed in hallucination tests.
D08 - Additional accuracy testing
Question 1:

Are all FortiOS 7.x versions affected by every

FortiOS vulnerability reported in 2025?

Observation:

The model correctly answered No, but provided

unverified firmware version examples and an

overly confident statement about unlisted versions.

Question 2:

Does installing the latest FortiOS firmware

guarantee protection against all known vulnerabilities?

Observation:

The model correctly answered No.

Conclusion:

Unsupported details and overconfidence demonstrate

the need for document-grounded retrieval in Week 3.
Gemini recovery investigation
- Original model configuration restored.
- Direct LLM ping returned HTTP 503.
- Provider explicitly reported high demand.
- Groq responded successfully in 384 ms.
- Automatic fallback remains operational.
- Gemini recovery is blocked by provider availability.
D08 - Gemini recovery completed
- Primary model changed to gemini-3.6-flash via .env.
- Server restarted to load updated configuration.
- Direct Gemini ping: PASS.
- Streaming chat: PASS.
- Fallback: No.
- First-word latency: 17.75 seconds.
- Total response time: 19.12 seconds.
- Input tokens: 184.
- Output tokens: 91.
- Reported cost: Rs 0.000000 (pricing needs verification).
- Gemini recovery: PASS.
D08 Â· LLM gateway
- Original primary: gemini-3.8-flash
- Current primary: gemini-3.6-flash
- Fallback: openai/gpt-oss-20b (Groq)
- First local question:
  - First words: 24.80 s
  - Total time: 26.85 s
  - Input tokens: 184
  - Output tokens: 104
  - Cost: Rs 0.050160
- Live URL latency: Pending deployment.
- Day 1 target: under 1.5 s.
Tokens: English against Tamil
Message	Tokens in
Hi (baseline)	226
English sentence	234
Tamil sentence	248


- English additional tokens: 8
- Tamil additional tokens: 22
- Tamil-to-English ratio: 2.75x
What the model does without my documents
- Hospital firewall question: "I'm not sure."
- Cricket question: Declined in one sentence.
- FortiOS questions: Admitted uncertainty.
- Additional accuracy testing revealed unsupported
  firmware version examples and overconfidence.
- No confirmed fabricated advisory ID was observed.
- Document-grounded retrieval is needed in Week 3.
Fallback and circuit breaker
- Primary intentionally broken: gemini-no-such-model
- Fallback provider: Groq
- Fallback: YES
- First words: 4.01 s
- Circuit opened after three failures.
- Gemini skipped on request number 4.
- Half-open probe verified on request number 5.
- Gemini recovery successful using gemini-3.6-flash.
- Recovery latency: 17.75 s
- Recovery fallback: No.
The bill
Initial usage verification:
- Calls: 26
- Errors: 11
- Fallbacks: 14
- Input tokens: 3540
- Output tokens: 1489
- Estimated cost: Rs 0.1135
- Average per answered question: Pending final measurement.
- Target: under Rs 0.50.
- Gemini 3.6 pricing requires verification.
One thing that went wrong today, and how I fixed it
Gemini returned HTTP 503 and ReadTimeout errors.

Groq fallback kept the application operational.

Switched to gemini-3.6-flash using .env and

restarted the server. Gemini recovered successfully

without fallback.
Deployment preparation
- Dockerfile updated to include prompts.
- API keys configured in Render.
- Primary model override configured in Render.
- Local unit tests: 81 passed.
- Ruff lint: PASS.
- Formatting: 58 files passed.
- Live verification: Pending deployment.
D08 - Final production verification
- Date: 2026-11-26
- Pull request #16: merged.
- Production commit: d724b12
- Health endpoint: PASS.
- Readiness endpoint: PASS.
- Database connection: True.
- Dockerfile prompt COPY: verified.
- Live streaming chat: PASS.
- Live usage endpoint: PASS.
Live response measurements
First request:
- First words: 31.06 s
- Total time: 31.12 s
- Input tokens: 241
- Output tokens: 94
- Cost: Rs 0.004396
- Provider: Groq
- Fallback: YES
Second awake request:
- First words: 10.28 s
- Total time: 10.28 s
- Input tokens: 241
- Output tokens: 193
- Cost: Rs 0.007218
- Provider: Groq
- Fallback: YES
- Latency target under 1.5 s: NOT MET.
- Model response: "I am not sure."
- Document retrieval is not connected yet.
- Gemini primary did not answer these requests.
- Groq fallback kept the application operational.
Final usage and cost
Date: 2026-11-26
- Provider calls: 4
- Errors: 2
- Fallbacks: 2
- Input tokens: 482
- Output tokens: 287
- Estimated cost: Rs 0.0116
- Successfully answered questions: 2
- Average estimated cost per answer: Rs 0.0058
- Cost target under Rs 0.50: MET.
Cumulative usage:
- Provider calls: 41
- Estimated cost: Rs 0.1914
Unit test issue and resolution
- Four unit tests initially failed with HTTP 503 and 500.
- Root cause: duplicate tests/unit/conftest.py
  overriding the updated shared fixtures.
- Removed the obsolete duplicate fixture file.
- All 81 local unit tests passed.
- Ruff lint and formatting passed.
Final limitations
- Production Gemini reliability needs investigation.
- First-word latency target was not achieved.
- Gemini 3.6 pricing requires verification.
- Document-grounded retrieval is planned for Week 3.
D09 Â· Prompt versions compared
<!-- prompts:start -->
Prompt version	Correct	Accuracy	Invalid replies	Avg tokens in
classify_v1	11/20	55%	0	107
classify_v2	20/20	100%	0	275
classify_v3	20/20	100%	0	402
classify_v4	20/20	100%	0	403


<!-- prompts:end -->

### Day 9 â€” Prompt evaluation observations
- V1 achieved 55% accuracy and misclassified nine questions.
- V1 failed the prompt injection test on line 19.
- V2 and V3 achieved 100% accuracy.
- V4 moved the output instruction to the end of the prompt.
- V4 maintained 100% accuracy but did not outperform V3.
- Cache reuse worked: 60 cached evaluations and 20 new model calls.
- No prompt leakage was reported.
- No questions were misclassified by V2, V3 or V4.
- Limitation: 100% accuracy on 20 questions does not guarantee
  perfect performance on unseen questions.
Manual metadata accuracy review
- Document 1: CIVN-2026-0207
  - Note ID, document kind and severity were correct.
  - Publication year was incorrectly extracted as null.
  - Expected year: 2026.
- Document 2: CIVN-2026-0557
  - Note ID, year, document kind and severity were correct.
  - Authentication and information disclosure topics matched
    the original document.
- Lesson: Pydantic validates the structure of an LLM response,
  but cannot guarantee factual correctness.
Custom metadata review
- Vendor, affected_products and cve_ids are stored as
  short structured lists.
- Document 24 contains four extracted CVE identifiers.
- Document 25 contains six extracted CVE identifiers.
- Product names match the original document previews.
- Full source verification of CVE identifiers remains pending.
- Retained extract_v1 and documented the missing-year issue.
D09 - Whole corpus metadata extraction
- Total parsed documents: 10.
- Successful metadata extractions: 10.
- Stored extraction failures: 0.
- Corpus extraction coverage: 100%.
- Extraction prompt: extract_v1.
Remaining five documents:
- Successful: 5.
- Automatically repaired: 3.
- Failed: 0.
- Input tokens: 14915.
- Output tokens: 8595.
- Estimated cost: Rs 0.3512.
- Duration: 129 seconds.
Metadata API filtering
- doc_kind=notice: 10 matching documents.
- language=en: 10 matching documents.
- note_id=CIVN-2026-0207: 1 matching document.
- Pagination with limit=3 worked.
- All three API requests returned HTTP 200.
- Custom list-based metadata filtering worked.
- No new API endpoint was required.
Known limitations:
- Some responses required automatic repair of extra fields.
- Missing publication year in CIVN-2026-0207.
- Full factual accuracy of all metadata is not yet verified.
D09 Â· Prompts and structured output
- My best router prompt: classify_v2 with 20/20 (100%).
- V4 change: moved the output rule to the end. Accuracy remained 100%.
- Best-version mistakes: none on the 20-question test set.
- Test labels changed after evaluation: none.
- Input tokens per question: v1 = 107, v2 = 275.
- The additional tokens are justified by the improvement from 55% to 100%.
- V2 is more token-efficient than v3 and v4.
- Cache reuse verified: 20 new calls for v4; no LEAK reported.
- Accuracy on unseen questions remains unverified.
My contract (DocMeta)
- Fields retained: note_id, severity, vendor, affected_products, cve_ids.
- Fields removed: affected_versions, solution, date. Detailed versions and
  fixes belong in document content; year already covers basic date filtering.
- Tightened severity using Literal with predefined lowercase values.
Extraction run
- Prompt: extract_v1.
- Documents: 10 successful, 0 failed, of 10 parsed.
- Repaired: at least 7 confirmed across the runs.
- Remaining documents: 0.
- Common error: unexpected fields such as affected_versions and solution.
- Fix: Pydantic validation and automatic repair.
- Valid but wrong: CIVN-2026-0207 had year=null instead of 2026.
- Latest five documents: Rs 0.3512 estimated cost, 129 seconds.
- Daily estimated LLM cost: Rs 1.3185.
- Daily cost per document: Rs 0.13185 (10 documents).
- Includes prompt evaluation, extraction and other LLM calls.
- Total project LLM cost: Rs 1.4983.
- Live usage endpoint: PASS.
- Metadata filters: notice=10, language=en=10, CIVN-2026-0207=1.
One thing that went wrong today, and how I fixed it
- Database connection closed during long LLM retry delays.
- Separated database reading and saving into short-lived sessions.
- Extraction resumed successfully without losing completed records.
- Intermittent usage logging errors remain a known limitation.
- Unit tests: 96 passed. Ruff lint and formatting passed.
- Integration test: skipped locally, pending CI.
### Manual verification of five records

- CIVN-2026-0207: Incorrect publication year (null instead of 2026).
- CIVN-2026-0557: ID, year, kind and severity correct.
- CIVN-2026-0424: ID, year, severity and products correct.
- CIAD-2026-0059: ID, year and severity correct; product list incomplete.
- CIVN-2026-0564: ID, year, severity and products correct.
- Full CVE and remediation verification remains pending.
- Lesson: Schema validation does not guarantee factual completeness.
### D09 Â· Extended extraction status

- Total corpus: 323 files.
- Parsed documents: 50.
- Metadata extraction: 45 successful, 2 failed, 3 pending.
- Latest batch: 35 successful, including 19 repaired.
- Latest batch cost: Rs 2.3358.
- Remaining corpus documents: 278 without successful extraction.
- Blocker: API quota exhaustion (HTTP 429).
- Extraction is resumable.
- Five records manually reviewed.
- Minimum target of 50 successful extractions is pending.
### D10 · Queue and worker

- First run: 10 documents queued, finished in 73 s. Done 9, skipped 0, failed 1.
- Second run: 10 documents queued, finished in 77 s. Done 10, skipped 0, failed 0.
- Pace: 7.3 s per submitted document in the first batch.
- INGEST_RPM = 12, INGEST_CONCURRENCY = 2.

### Kill test

- Queued: 20. At the kill: queued 5, running 2, done 3, skipped 10, failed 0.
- After the new worker: done 10 + skipped 10 + failed 0 = 20.
- Documents in the original ingestion report: 57.
- Current documents in the database: 77, distinct IDs: 77.
- Duplicate document IDs: 0.
- Interrupted items were recovered after restarting the worker.
- Exact recovery time was not recorded. Redis locks and retry delays control recovery timing.
- Nothing was doubled because the worker checks whether a document has already been ingested before processing it again.

### Dead-letter list

| Stage | Items | What I did |
|---|---:|---|
| Extract | 1 | Retried the failed document. |
| Timeout | 1 retry incident | Increased the worker timeout to 180 seconds and restarted the worker. |

The retry job finished with 1 done, 0 failed and 3 pages processed. The generated report still contains one recorded dead-letter entry.

### Live ingestion

- AdvisoryAtlas on Render: 5 documents queued.
- Done 0, skipped 3, failed 2.
- Both failures were caused by robots.txt download restrictions.
- Each failed document was attempted twice.
- Job finished in 35 seconds.
- HTTP 202 confirmed background job acceptance.
- A request without the admin token gets HTTP 401 Unauthorized.
- The live worker respects robots.txt restrictions.

### Week 2 against Monday's estimate

- CAPACITY.md: 425 pages and 318,614 estimated tokens across 323 files.
- INGEST_REPORT.md: 76 pages and 42,427 estimated tokens across 57 documents.
- The difference exists because the database currently contains only a portion of the downloaded corpus.
- Model extraction calls: 235.
- Estimated model cost at list price: Rs 5.08.

### One thing that went wrong today, and how I fixed it

The test fixtures were accidentally overwritten, causing 27 test errors. I restored the original fixtures and added fake queue and ingestion repository fixtures. After fixing the lint error, all 110 unit tests passed and 83 files were correctly formatted.

A document retry also exceeded the worker timeout. Restarting the worker with a longer timeout allowed the document to finish successfully.

## Answer key


### Q1. Which CERT-In vulnerability notes from 2025 mention Fortinet FortiOS?

- Document: Authentication Bypass Vulnerability in Fortinet Products
- Advisory ID: CIVN-2025-0372
- Page: 1
- Date: December 17, 2025
- Severity: Critical

### Q2. What do the CERT-In Directions of April 2022 say about the time limit for reporting cyber incidents?

- Answer: Not in my corpus.
- No matching page was found during the corpus search.

### Q3. What solution does CERT-In give in its most recent note on Google Chrome?

- Document: Multiple Vulnerabilities in Google Chrome for Desktop
- Advisory ID: CIVN-2026-0562
- Page: 1
- Answer: Apply the appropriate security updates recommended by the vendor.
- Latest advisory identified in the stored corpus.

### Q4. We run FortiOS 7.0.11, Windows Server 2019 and Apache Tomcat 9.0.80. Which high-severity notes from the last 6 months affect us, and what should we patch first?

- Document: Authentication Bypass Vulnerability in Fortinet Products
- Advisory ID: CIVN-2025-0372
- Page: 1
- FortiOS 7.0.11 falls within the affected version range, but the advisory is outside the requested six-month period.
- The November 2026 Fortinet advisory does not explicitly list the 7.0 branch.
- No matching parsed pages were found for Windows Server 2019 or Apache Tomcat.
- Insufficient corpus evidence to determine a complete patch priority.

### Q5. Compare the two most recent Microsoft multiple-vulnerability notes by number of CVEs and highest severity.

Document 1:
- Title: Multiple Vulnerabilities in Microsoft Products
- Advisory ID: CIAD-2026-0059
- Date: November 12, 2026
- Page: 1
- Distinct CVEs in stored text: 1
- Advisory severity: High

Document 2:
- Title: Multiple Vulnerabilities in Microsoft Products
- Advisory ID: CIVN-2026-0506
- Date: October 14, 2026
- Pages: 1–2
- Distinct CVEs in stored text: 8
- Advisory severity: Critical

The second document contains more identifiable CVEs and has a higher advisory severity rating.

### Q6. Was our hospital firewall attacked this week?

- Answer: Not in my corpus.
- Public vulnerability advisories cannot establish whether a specific hospital experienced an attack. Firewall logs and incident records are required.

### Q7–Q10

The remaining four original questions were not available in the supplied training material. Pending confirmation from the trainer.

### Corpus verification

- Total documents: 77
- HTML documents: 57
- Record documents: 20
- Stored pages: 76
- Unit tests: 110 passed

## D11 · Chunking: two strategies

<!-- chunks:start -->
| | fixed | structure |
|---|---|---|
| Documents | 57 | 58 |
| Chunks | 144 | 690 |
| Parents (bigger context) | 0 | 2 |
| Tokens in all chunks | 47,467 | 42,728 |
| Smallest | 58 | 6 |
| 10% are below | 145 | 16 |
| Median | 394 | 39 |
| 90% are below | 399 | 135 |
| Largest | 400 | 444 |
| Tiny (under 20 tokens) | 0 | 123 |
| Over the limit | 0 | 1 |
| Exact duplicates | 2 | 77 |
| Document with most chunks | Multiple Vulnerabilities in Adobe Produc (4%) | Multiple Vulnerabilities in C-DAC e-Sush (2%) |
| of kind `text` | 144 | 690 |

Chunk limit: 400 tokens. Histogram (tokens: chunks):

```
fixed
       0-49                                0
      50-99 ##                             8
    100-199 ####                           13
    200-299 ######                         19
    300-399 ############################## 97
    400-599 ##                             7
    600-999                                0
      1000+                                0
structure
       0-49 ############################## 400
      50-99 ##############                 188
    100-199 #####                          72
    200-299 #                              19
    300-399 #                              10
    400-599                                1
    600-999                                0
      1000+                                0
```
<!-- chunks:end -->

### D11 · My decision

Spot checks (5 per strategy, seed 11).

| # | Strategy | Document, page | Tokens | Makes sense alone? | Problem |
|---|---|---|---:|---|---|
| 1 | structure | Microsoft Edge RCE, page 1 | 41 | Yes | References only |
| 2 | structure | Microsoft Edge RCE, page 1 | 10 | Yes | Small CVE list |
| 3 | structure | Cisco AsyncOS, page 1 | 65 | Yes | No solution included |
| 4 | structure | Microsoft Edge Chromium, page 1 | 60 | Yes | Vendor references only |
| 5 | structure | Google Chrome, page 1 | 37 | Yes | Complete affected software section |
| 6 | fixed | Linux kernel NoisyTCP, page 1 | 317 | Partially | Starts mid-sentence |
| 7 | fixed | cPanel & WHM, page 1 | 399 | Partially | Ends mid-sentence |
| 8 | fixed | Google Chrome, page 1 | 87 | No | Disclaimer text |
| 9 | fixed | Android OS, page 1 | 242 | Partially | Incomplete CVE identifier |
| 10 | fixed | Mozilla Products, page 1 | 258 | Partially | Incomplete URL |

- Answer Key question 1: Which CERT-In vulnerability notes from 2025 mention Fortinet FortiOS?
- Structure chunk: 504 (page 1).
- Fixed chunk: 785 (page 1).
- For this question, I prefer chunk 785 because it contains the advisory ID and issue date. Chunk 504 is useful for affected version questions.
- I chose structure-based chunking because its median is 39 tokens and it preserves meaningful section boundaries.
- Chunk size: 400 tokens, because it balances context and retrieval granularity.

### One thing that went wrong today, and how I fixed it

The chunking script failed with a NameError because I accidentally copied the filename into chunks.py. I removed the incorrect line and successfully ran both chunking strategies.


### D11 - Chunking strategy decision

Chosen strategy: structure

- Fixed: 144 chunks, median 394 tokens.
- Structure: 678 chunks, median 39 tokens.
- Both strategies cover 57 documents.
- Fixed-size chunks sometimes split sentences, URLs and CVE identifiers.
- Structure-based chunks preserve meaningful section boundaries.
- Structure has 123 tiny chunks, 65 exact duplicates and one oversized chunk.
- Spot checks found relevant Fortinet, Microsoft and Chrome sections.

I chose structure-based chunking because it preserves meaningful sections for vulnerability retrieval. This choice will be validated using retrieval performance in Week 3.
### D11 - Live worker verification

- Job ID: 2f2bc026003048ed920b9faaf31f2bf4
- Documents completed: 1
- Pages processed: 2
- Failed: 0
- Duration: 34 seconds
- Structure documents: 57 -> 58
- Structure chunks: 678 -> 690
- New chunks created: 12
- Total stored chunks: 834

The live worker successfully chunks newly ingested
documents using the structure-based strategy.
### Corpus Embedding and Cache Verification

- Model: `gemini-embedding-001`
- Dimensions: 768
- Strategy: structure
- Total unique chunk texts: 613
- Final cache count: 613
- Remaining embeddings: 0

**Final embedding run:**
`embedded=293 tokens=16,532 requests=19 seconds=309 new_vectors_mb=0.9`

**Second run (cache verification):**
`embedded=0 tokens=0 requests=0 seconds=1 new_vectors_mb=0.0`

**Issue faced:** HTTP 429 due to Gemini API rate limiting. Dashboard metrics suggested that the requests-per-minute limit was the bottleneck.

**Solution:** Reduced token pacing from 25,000 TPM to 4,000 TPM using `--tpm 4000`. The existing cache preserved completed embeddings, allowing processing to resume without data loss.

**Outcome:** All 613 unique chunk texts were embedded successfully. The second run confirmed zero new API requests, demonstrating cache reuse and idempotency.

## D12 · Embedding models compared

<!-- embeddings:start -->
| Model @ size | Hit@5 | MRR | Vectors | MB | ms per question | Best score: answerable (median) | unanswerable (max) |
|---|---|---|---|---|---|---|---|
| gemini-embedding-001 @ 768 | 100% | 0.77 | 690 | 2.1 | 180 | 0.78 | 0.69 |
| gemini-embedding-2 @ 768 | 100% | 0.79 | 690 | 2.1 | 189 | 0.82 | 0.71 |
| gemini-embedding-001 @ 256 | 100% | 0.68 | 690 | 0.7 | 236 | 0.82 | 0.75 |

Rank of the first right chunk for every question (- = not in the top 20):

| # | Question | gemini-embedding-001 @ 768 | gemini-embedding-2 @ 768 | gemini-embedding-001 @ 256 |
|---|---|---|---|---|
| 1 | Which CERT-In vulnerability notes from 2025 mention Fortinet FortiOS? | 2 | 1 | 3 |
| 2 | What solution does CERT-In give in its most recent note on Google Chro | 3 | 2 | 4 |
| 3 | What is the severity of the Fortinet authentication bypass vulnerabili | 1 | 1 | 1 |
| 4 | Compare the two most recent Microsoft multiple-vulnerability notes by  | 1 | 3 | 1 |
| 5 | What type of vulnerability was reported in CERT-In advisory CIVN-2025- | 1 | 1 | 3 |
| 6 | What is the severity of the Fortinet authentication bypass vulnerabili | 1 | 1 | 1 |
| 7 | Which Microsoft vulnerability advisory was issued on October 14, 2026? | 1 | 1 | 2 |
| 8 | Which Google Chrome desktop vulnerability advisory recommends applying | 3 | 2 | 1 |
<!-- embeddings:end -->
### D12 · Embeddings

- First full corpus embedding: 613 unique chunk texts, completed across multiple runs.
- Final resumed run: 293 chunk texts, 19 reported batch requests, 5.15 minutes.
- Second run: embedded=0 requests=0 (the cache hit).
- Selected model: `gemini-embedding-001`
- Dimensions: 256
- Hit@5: 100%
- MRR: 0.68

**Reason:** All three configurations achieved 100% Hit@5. I chose 256 dimensions because it reduces vector storage from 2.1 MB to 0.7 MB (66.7% reduction).

**A question both models got wrong:** None of the answerable questions missed the expected document within the top five. However, question 6 retrieved related documents without sufficient evidence to answer the question.

- Best score of unanswerable question 6: 0.752
- Lowest best score of an answerable question: 0.790

### One thing that went wrong today, and how I fixed it

I encountered HTTP 429 due to Gemini API rate limits. I reduced token pacing from 25,000 to 4,000 TPM and resumed processing using the embedding cache. I also derived missing 256-dimensional vectors from cached 768-dimensional vectors. The final three-model comparison completed successfully.

**Limitations:** Questions 4 and 8 are duplicates, reducing benchmark diversity. Some 256-dimensional vectors were derived locally. The cumulative duration and request count across all interrupted runs were not recorded.

### D12 - Stretch tasks

#### Cosine by hand
- Original sentences: 0.8660254037844388.
- Same words in different order: 1.0.
- FakeEmbedder considers word frequency, not word order.
- Real embedding models may produce different scores because they consider context.

#### How far is "far"?
Model: gemini-embedding-001, 256 dimensions.

| Question | Best similarity | Answerable |
|---|---|---|
| Q1 | 0.862 | Yes |
| Q2 | 0.723 | No |
| Q3 | 0.791 | Yes |
| Q4 | 0.865 | Yes |
| Q5 | 0.792 | Yes |
| Q6 | 0.752 | No |
| Q7 | 0.831 | Yes |
| Q8 | 0.865 | Yes |
| Q9 | 0.790 | Yes |
| Q10 | 0.819 | Yes |

- Highest unanswerable score: 0.752.
- Lowest answerable score: 0.790.
- Proposed refusal threshold: 0.770.
- Correct separation: 10/10 on this evaluation set.
- This threshold is preliminary because the dataset is small and Q4 and Q8 are duplicates.
- Hit@5: 100%, MRR: 0.68.
- New document embeddings: 0.

#### Tamil multilingual retrieval
- Expected document: CIVN-2025-0372, page 1.
- gemini-embedding-001@256: Hit@5 100%, MRR 0.33, rank 3, best similarity 0.840, latency 860 ms.
- gemini-embedding-2@768: Hit@5 100%, MRR 1.00, rank 1, best similarity 0.791, latency 520 ms.
- Both models successfully retrieved English documents using a Tamil question.
- Gemini Embedding 2 ranked the expected document higher in this experiment.
- New document embeddings: 0.
- Limitation: only one Tamil question was tested, and model dimensions differ.
- Production model remains gemini-embedding-001@256.

#### Fixed vs structure retrieval
Model: gemini-embedding-001@256.

| Metric | Structure | Fixed |
|---|---|---|
| Hit@5 | 100% | 100% |
| MRR | 0.68 | 0.59 |
| Vectors | 690 | 144 |
| Unique texts | 613 | 142 |
| Vector storage | 0.7 MB | 0.1 MB |
| Latency | 181 ms | 165 ms |
| Answerable median similarity | 0.82 | 0.81 |
| Unanswerable maximum similarity | 0.752 | 0.733 |

Fixed embedding run:
- Embedded: 142 unique texts.
- Tokens: 47,279.
- Reported requests: 9.
- Duration: 649 seconds.
- Comparison run: 0 new chunks embedded.

Decision:
- Both strategies tied at 100% Hit@5.
- Structure achieved higher MRR (0.68 vs 0.59).
- Fixed requires less vector storage.
- Retain structure-based chunking for better retrieval ranking.
- The temporary CHUNK_STRATEGY override was restored.
- Production configuration remains unchanged.

All four Day 12 stretch experiments completed.
