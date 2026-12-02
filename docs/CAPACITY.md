# Capacity plan: AdvisoryAtlas

Full corpus target: 1,500+ notes and advisories (3+ years)

<!-- generated:start -->
## Measured on my start corpus (2026-11-25 04:17 UTC)

| What | Value |
|---|---|
| Files | 323 |
| Size on disk | 24.8 MB |
| Pages (PDF pages + 1 per 3,000 characters of text/HTML) | 425 |
| Characters of text | 1,274,458 |
| Estimated tokens (characters / 4) | 318,614 |
| Tokens per page | 750 |
| PDFs with almost no text (scanned? OCR is Day 7) | 0 |
| Files not measured (zip, xlsx, unreadable) | 0 |

## Estimate for the full corpus (target: 1,500 files)

| What | How | Value |
|---|---|---|
| Scale factor | target / measured | x 4.6 |
| Tokens | measured tokens x scale | 1.48 M |
| Raw files | measured MB x scale | 115 MB |
| Chunks | tokens / 400 x 1.15 overlap | 4,254 |
| Embedding cost, one time | tokens x 1.15 x $0.15 per 1M | $0.26 = Rs 24 |
| Vector storage | chunks x 768 numbers x 4 bytes | 13 MB |
| Text in Postgres | characters x scale x 1.2 | 7 MB |

Assumptions: 4 characters per token, 400-token chunks, 768-dimension embeddings at $0.15 per 1M tokens, Rs 95 per US dollar.
<!-- generated:end -->

## What I conclude

1. **Is embedding cost a problem?**
   No. The estimated one-time embedding cost for 1,500 documents is $0.26 (approximately Rs 24).

2. **Do vectors and text fit in free Postgres?**
   Estimated vector storage is 13 MB and text storage is 7 MB, totaling 20 MB before indexes and database overhead. This fits within the previously recorded 1 GB allowance, subject to dashboard verification.

3. **Which number am I least sure about?**
   The estimated 1.48 million tokens depends on the characters-per-token assumption and corpus composition. I will measure actual tokenizer output after parsing.

4. **What changes if the corpus grows 10 times?**
   At 15,000 documents, estimated tokens increase to 14.8 million and chunks to approximately 42,540.
   Embedding costs approximately $2.60 (Rs 240), with 130 MB of vectors and 70 MB of text, excluding database overhead.

## Vectors (Day 12)

<!-- vectors:start -->
Measured today: 690 chunks from 58 files = 11.9 chunks per file, 42,728 tokens.

| | Today | Full target (1,500 files) |
|---|---|---|
| Chunks | 690 | 17,845 |
| Vectors at 256 numbers | 0.7 MB | 18.3 MB |
| The same at 3072 numbers | 8.5 MB | 219.3 MB |
| The same at 256 numbers | 0.7 MB | 18.3 MB |
| Embedding everything once, list price | Rs 0.61 | Rs 15.75 |

Rule: memory = chunks x numbers per vector x 4 bytes. Allow the same again for the index.
For 1,000,000 chunks at 256 numbers: 1.0 GB of vectors.
<!-- vectors:end -->
## Day 6 vs Day 12 Capacity Comparison

| Metric | Day 6 estimate | Day 12 estimate |
|---|---:|---:|
| Measured files | 323 | 58 |
| Full corpus target | 1,500 | 1,500 |
| Estimated total chunks | 4,254 | 17,845 |
| Vector dimensions | 768 | 256 |
| Estimated vector storage | 13 MB | 18.3 MB |
| One-time embedding cost | Rs 24 | Rs 15.75 |

### Conclusion

Day 6 estimated capacity using fixed 400-token chunks with overlap. Day 12 used measured structure-based chunking, resulting in approximately 4.2 times more chunks at full scale.

Selecting 256-dimensional embeddings reduces the estimated vector storage from 54.8 MB at 768 dimensions to 18.3 MB.

The estimated one-time embedding cost decreased from Rs 24 to Rs 15.75. These estimates are based on different corpus samples and assumptions, so they are not directly equivalent.

The estimated raw vector storage, including an equivalent allowance for the index, is approximately 36.6 MB at the full target.
