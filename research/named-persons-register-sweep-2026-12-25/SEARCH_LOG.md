# Search log — Named Persons Register sweep (25 December 2026)
**Target:** all 349 entries in `THE-NAMED-PERSONS-REGISTER.csv`.
**Repository base:** `main` at `5a01fb922542872f62854db44bb2af93e32f39f8`.
**Outputs:** `REPORT.md`, `REGISTER-SWEEP.csv`; updated `THE-NAMED-PERSONS-REGISTER.md` (review column).
## Method
- Names were read from the source register CSV; the supplied spelling plus up to three normalized variants were tested (comma-form inverted to “First Last”; pair entries split into individuals; selected titles/spellings normalized, listed in each row's `tested_variants`).
- For each variant, queried `https://epstein-data.com/api/corpus/count?q="VARIANT"` (exact-phrase count) and `https://epstein-data.com/api/corpus/flights/person/VARIANT` (merged flight-index count). The row records the highest-document variant and the maximum flight count across variants.
- For the highest-document variant, queried `https://epstein-data.com/api/corpus/search?q="VARIANT"&limit=5` and recorded up to five top document/page references. Raw snippets were used only for internal screening and are not reproduced in the report.
- Existing repository research was mapped to dedicated/related review paths (see table in `REPORT.md`); these entries were not re-analyzed here.
- Queries were run on 25 December 2026. API counts are a moving snapshot as the index grows. No DOJ PDFs were downloaded or newly hashed in this pass; `SOURCE_HASHES.csv` is unchanged.
## Caveats
- Exact-phrase counts can reflect namesakes, common names, news/aggregator copies, quotations and OCR errors; they are index leads, not findings.
- Name variants are not exhaustive (nicknames, title forms, married names, transliterations and OCR splits were not systematically resolved).
- Flight-index counts are the site's merged index, not exhibit-verified counts; prior work found unsupported rows for Donald Trump. Treat flight counts as leads requiring source-exhibit verification.
- `top_documents` page values are API `page_number` fields as returned (0-based index); confirm against the PDF page before citation.
- Names on the register are supplied entries; inclusion or a search hit does not establish contact, association, knowledge, criminal conduct or guilt. Private individuals are not identified beyond names already in the supplied register.
## Sources
- Register: `THE-NAMED-PERSONS-REGISTER.csv` (349 rows; source labels preserved).
- Search API: `https://epstein-data.com/api/corpus/count`, `/api/corpus/search`, `/api/corpus/flights/person/{name}`.
- Repository coverage paths: as listed in `REPORT.md` §3 and `REGISTER-SWEEP.csv`.
