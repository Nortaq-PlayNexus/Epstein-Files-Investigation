# Supplemental recovery update — FBI index attachments and Sullivan notes

**Prepared:** 21 December 2026  
**Branch:** research/five-priority-evidence-audit-2026-12-21  
**Status:** Supplemental update. This document supersedes earlier three-reference attachment counts and the earlier incomplete appellate docket list. The XLSX, ZIP and DOCX attachments have not been recovered as native files in this workspace.

> **25 December 2026 primary-source verification (applied inline below):**
> - EFTA01648916's visible attachment is `Case_Index_-_50D_72_31E_90A_90C9A_-_UNREDACTED.xlsx` (multi-case filename), **not** the July 22 `Updated_Case_Index_-_50D-NY3027571_-_UNREDACTED.xlsx`. The “same July XLSX re-sent” label is withdrawn; EFTA01648916 is a separate multi-case workbook candidate.
> - The 3501.045 schedule table is on **PDF page 8** of EFTA00095751 (page stamp **EFTA00095758**), not page 7. Page-image transcription confirms **-003 is dated 2019.08.07**, not 24 July 2019; -002 remains 2019.07.24.
> - A direct DOJ download of EFTA01684300 (166 pages, SHA-256 `33f461604c0703de5d7f5a740b81587f1e68e2077213b405830e3ba4bc151187`) shows no “altered after release” banner in extracted text or on page 1; the reported banner was not reproduced here.
> - Full hashes, page citations and the consolidated pass are in `research/primary-record-verification-2026-12-25/REPORT.md`.

## 1. Workbook family: six EFTA references

The target is now six EFTA records/attachment references, not merely the three initially identified. They do not necessarily represent six unique files; hashes and metadata are required to distinguish duplicate forwards from revisions.

| EFTA | Date | Attachment / record | Significance |
|---|---|---|---|
| EFTA01684202 | 12 Mar 2025 | Multi-case REDACTED and UNREDACTED Excel index attachments | Initial six-case workbook family |
| EFTA01684203 | 12 Mar 2025 | Updated multi-case index attachments | Follow-up says updated index includes 72 and 31E cases |
| EFTA01649038 | 16 Mar 2025 | ZIP: Case_Index_-_50D_72_31E_90A_90C9A_-_UNREDACTED.zip | ZIP-wrapped delivery route |
| EFTA00164566 | 16 Mar 2025 | 50D_Case_Summary_with_Production_of_1_to_240.docx and Serials_1-240 Index v.1 (002).docx | Parallel DOCX index covering serials 1–240 |
| EFTA00161528 | 22 Jul 2025 | Updated_Case_Index_-_50D-NY3027571_-_UNREDACTED.xlsx | July updated workbook named in “Names in JE file” email |
| EFTA01648916 | 30 Jul 2025 | Attachment printed on page: `Case_Index_-_50D_72_31E_90A_90C9A_-_UNREDACTED.xlsx` (multi-case filename). **Not** the July 22 `Updated_Case_Index_-_50D-NY3027571_-_UNREDACTED.xlsx`. | Additional transmission/custody checkpoint; separate multi-case workbook candidate. Earlier “same July XLSX re-sent” label withdrawn 25 Dec 2026. |

The March six-case index reportedly covers SOD-NY-3027571, 72-MM-113327, 31E-MM-108062, 90A-NY-3151227, 90C-NY-3154599 and 9A-NY-3144791. The July workbook has its own filename and must be treated as a later version unless hashes or workbook metadata establish identity.

### Recovery targets

Request and search for:
- March redacted XLSX twin;
- March unredacted XLSX;
- March ZIP wrapper and every member;
- July updated XLSX;
- July 30 re-send and its original message;
- both DOCX files at EFTA00164566;
- all extracted/converted derivatives and attachment-ingestion logs.

The redacted workbook may retain serials, case identifiers, dates, document categories and row relationships. Its value must be assessed from the actual file; do not assume it contains every field needed for a name-to-serial crosswalk.

Request original files, SHA-256 hashes, byte sizes, message IDs, sent/received timestamps, attachment metadata, and conversion, exemption-review, redaction and production logs. Ask for all segregable non-identifying fields. Do not request survivor names, contact details, dates of birth or identifying circumstances.

## 2. 3501.045: index schedule versus public release versus in-camera notes

EFTA00095751's page image lists the 15 sub-records. The relevant entries are:
- -001: interview 302, 24 July 2019;
- -002: interview notes, 24 July 2019 (verified from the page image on PDF p.8 / EFTA00095758; see Section 25);
- -003: interview 302, **7 August 2019** (page image reads 2019.08.07; earlier 24 July 2019 entry corrected 25 Dec 2026);
- -004: interview notes, 7 August 2019;
- -005: interview 302, 20 August 2019;
- -006: interview notes, 20 August 2019;
- -007: interview 302, 16 October 2019;
- -008 to -010: photographs;
- -011 and -012: FBI intake reports;
- -013: FBI report;
- -014: law-enforcement report;
- -015: license records.

The index's “Produced to Defense” dates do not establish public release.

### ECF 59 — notes delivered to chambers

D.D.C. case 1:26-cv-01417-EGS, ECF 59, filed 16 October 2026, says DOJ hand-delivered a binder to Judge Sullivan's chambers containing handwritten notes underlying EFTA01245620, EFTA02858481 and EFTA02858491, identified respectively as 3501.045-002, -004 and -006. It says the binder included fully redacted and redaction-marked versions. This confirms the three note sets exist and were lodged for in-camera review. Source: https://www.plainsite.org/courts/district-of-columbia-district-court/phang-v-blanche/5yuf9vjim/40e7kyhs1n/

DOJ represented that no handwritten notes existed for the fourth interview; the court withdrew that portion of its order. The fourth 302 is EFTA02858495 / 3501.045-007. Record this as DOJ's representation accepted for purposes of the order, not as an independently verified forensic finding.

The three released 302s are:
- EFTA02858481 = 3501.045-003;
- EFTA02858491 = 3501.045-005;
- EFTA02858495 = 3501.045-007.

Thus -002/-004/-006 are not simply missing from DOJ custody: they were delivered to chambers for in-camera review. Their public status depends on the court's subsequent orders and appeal.

### Remaining record-level gaps

- 3501.045-014: law-enforcement report, listed as produced to defence on **11 October 2021** (2021.10.11 per the p.8 page image; earlier “12 April 2021” reading corrected 25 Dec 2026); public counterpart not identified in the searched corpus.
- 3501.045-015: license records, listed as produced to defence on **11 October 2021** (2021.10.11 per the p.8 page image; earlier “12 April 2021” reading corrected 25 Dec 2026); public counterpart not identified in the searched corpus.
- 3501.045-002/-004/-006: court-held notes, subject to litigation disclosure orders.
- Grand-jury material: subject to Rule 6(e), not an ordinary attachment omission.

## 3. Appellate docket correction

The earlier draft's reference to 26-5299 and 26-5334 alone is incomplete for the handwritten-note publication dispute.

- D.C. Cir. Nos. 26-5299 and 26-5334 concern earlier orders. The D.C. Circuit denied the government's stay motion on 28 October 2026. Official order: https://media.cadc.uscourts.gov/orders/docs/2026/10/26-5299LDSN2.pdf
- The 9 November 2026 note-publication order generated a separate appeal, No. 26-5389. That appeal was subsequently consolidated with 26-5299 and 26-5334. The separate stay issue concerning the November note-publication order must be tracked in 26-5389 as well. Docket chronology: https://publictrusttracker.org/case/pwr-021-court-orders-on-the-attorneys-generals-compliance-with-the/

Do not treat the October 28 stay denial in 26-5299/26-5334 as having resolved the later stay application in 26-5389.

## 4. Revised oversight and retrieval plan

### FBI / DOJ records request
Seek all six EFTA references, all original attachment bytes, hashes, file sizes, message IDs, transmission timestamps, ingestion/conversion/withholding logs, and the DOCX/ZIP companion files. Request redacted and unredacted workbook versions and all reasonably segregable serial-level fields.

### Court docket monitoring
Monitor D.D.C. 1:26-cv-01417-EGS, especially ECF 59, ECF 64 and later orders, plus D.C. Cir. Nos. 26-5299, 26-5334 and 26-5389. Court-held notes are a litigation disclosure issue; workbook, DOCX and ZIP omissions remain separate agency-record retrieval issues.

### Remaining records
Request -014 and -015 directly from DOJ/FBI by exact internal identifier, with a record-by-record search and segregability analysis. For -002/-004/-006, cite ECF 59 and seek public/redacted versions only through the applicable court order or agency process. Request case-index serials 252, 264 and 312 separately; do not map them to the 3501.045 system without an explicit source crosswalk.

## 5. Status and limitations

- Six EFTA attachment/record references are in the target register.
- March redacted/unredacted XLSX family, ZIP wrapper, DOCX pair, July revision and July re-send are separate retrieval targets.
- ECF 59 confirms the three note sets were delivered to chambers for in-camera review; three corresponding sets are also reportedly in public circulation, but remain unauthenticated in this workspace.
- -014 and -015 remain public-release gaps on present evidence; index production dates do not prove public release.
- No XLSX, ZIP or DOCX attachment has been recovered as a native file in this workspace.
- No FOIA request has been submitted.
- Do not claim six unique workbooks or official DOJ release/authentication of the circulating note copies.


---

# Addendum — verified stamp-window occupancy and corrected 3501.045 residual

**Added:** 21 December 2026  
**Status:** Researcher-reported corpus-table result incorporated; raw query output and underlying corpus snapshot should be retained as audit artifacts before this is described as independently reproduced by the repository maintainer.

## 6. Stamp-window query: 57,700–57,780

A direct query of the corpus stamp table for `efta_underscore` values from 57,700 through 57,780 reportedly returned exactly nine document rows across a 784,353-row per-document stamp table:

| Start stamp | EFTA document | Pages | Sub-serial | FBI serial |
|---:|---|---:|---|---:|
| 57,704 | EFTA01245619 | 1 | 3501.043-001 | 207 |
| 57,707 | EFTA01245620 | 9 | 3501.045-001 | 216 |
| 57,731 | EFTA02858481 | 10 | Not populated in stamp table | 252 |
| 57,759 | EFTA02858491 | 4 | Not populated in stamp table | 264 |
| 57,767 | EFTA02858495 | 2 | Not populated in stamp table | 312 |
| 57,769 | EFTA01245629 | 1 | 3501.045-008 | — |
| 57,770 | EFTA01245630 | 1 | 3501.045-009 | — |
| 57,771 | EFTA01245631 | 1 | 3501.045-010 | — |
| 57,773 | EFTA01245637 | 1 | 3501.047-001 | 253 |

The observed occupancy is 57,704; 57,707–57,715; 57,731–57,740; 57,759–57,762; 57,767–57,771; and 57,773. The three note intervals are therefore bounded by published document anchors:

- 57,716–57,730 = 15 pages, between -001 ending at 57,715 and -003 beginning at 57,731.
- 57,741–57,758 = 18 pages, between -003 ending at 57,740 and -005 beginning at 57,759.
- 57,763–57,766 = 4 pages, between -005 ending at 57,762 and -007 beginning at 57,767.

**Total reconstructed note interval: 37 pages.** The three published 302s occupy 16 pages within the 53-number interval 57,716–57,768; 53 minus 16 equals 37. The 37-page interval is treated as verified against the reported stamp-table query, subject to preserving the query, table schema, corpus snapshot/version and result export for independent reproduction.

Two additional vacancies in the wider query window, 57,705–57,706 and 57,772, are associated with neighbouring sub-files 3501.043 and 3501.047/adjacent material. They are not part of 3501.045 and must not be added to its missing-page total.

## 7. Corrected index dates and defence-production date

The earlier summary misread the production-date column. Page-image inspection of EFTA00095751 PDF p.8 (EFTA00095758) on 25 December 2026 shows: -011 = 2021.07.23, -012 = 2021.07.23, -013 = 2021.10.11, -014 = 2021.10.11, -015 = 2021.10.11. Use the index's event dates and production dates as distinct fields:

| Sub-serial | Event/document date in index | Description | Produced-to-defence date |
|---|---|---|---|
| 3501.045-012 | 2019-10-29 | FBI intake report | 2021-07-23 |
| 3501.045-013 | 2019-07-10 | FBI report | 2021-10-11 |
| 3501.045-014 | 2019-07-10 | Law-enforcement report | 2021-10-11 |
| 3501.045-015 | 2019-07-19 | License records (plural) | 2021-10-11 |

The EC header date for the -012 item is 13 November 2019; that is not the index's event/document date. Likewise, EFTA01245635's visible header date is 19 July 2019, while the index dates -013 to 10 July 2019. Preserve both dates where relevant; do not overwrite the index date with an email-header date.

**Correction (superseded 25 Dec 2026 by page-image inspection):** the earlier entries below stating that -012 through -015 are “shown as produced to the defence on 12 April 2021” misread the table. The p.8 page image (EFTA00095758) reads: -011 = 2021.07.23; -012 = 2021.07.23; -013 = 2021.10.11; -014 = 2021.10.11; -015 = 2021.10.11. The original October 2021 production date for -013/-014/-015 is restored. The index's defence-production dates do not themselves establish public DOJ release.

## 8. Separate evidentiary status of -014 and -015

A corpus search reportedly found no page carrying the identifiers 3501.045-014 or 3501.045-015; the only full-text hit was the index page EFTA00095751. A `discovery_ref` query reportedly returned six documents for the 3501.045 prefix: -001, -008, -009, -010, -012 and -013. However, the three DS12 302s (-003, -005 and -007) and -011 also lack `discovery_ref` values. Therefore absence of a `discovery_ref` row alone is not proof of non-production.

The current bounded conclusion rests on the conjunction of reported findings:
1. no full-text occurrence of either sub-serial outside the index;
2. no identified public document carrying either sub-serial;
3. no adjacent Bates/document position identified for either record;
4. the index affirmatively lists both records and their descriptions.

This supports classifying -014/-015 as **indexed records with no public counterpart identified in the searched corpus**, not as records conclusively proven never to have been produced or retained. The search scope and corpus version must accompany any claim of corpus-wide absence.

The FBI integer serial system is not sequentially joinable to the 3501.xxx sub-serial system. In particular, serial 160 (EFTA01249623) and serial 161 (EFTA01249523) are described as unrelated NTOC intake records. Do not infer that -014/-015 must be serials below 159 merely because -013 is serial 159. The master serial log EFTA01684300 is a separate numbering system; any proposed 1–158 search range is a hypothesis, not an established location.

The absence of a typed match for “Law Enforcement Report” plus 3027571, and the absence of a located Portland/Multnomah County/Oregon law-enforcement record in the reported July 2019 corpus search, are negative search results. They do not establish the originating agency or contents of -014. Likewise, the proposition that -015 contains identity/residence verification is a lead, not a verified description beyond “License records.”

## 9. Revised residual and compliance rule

The 3501.045 residual is **at least 39 pages**: 37 pages in the verified reconstructed notes intervals, plus two separately indexed records (-014 and -015) whose page counts are unknown. The actual total cannot be calculated until those two records are produced or their page counts are established from an authoritative source.

The 37-page stamp interval and the -014/-015 record gap are disjoint. A statement that the 37-page interval has been accounted for does not resolve -014 or -015. Compliance must be assessed row by row against all 15 index entries, not by aggregate page count.

## 10. Updated request particulars

For -014 and -015, request:
- exact internal identifiers 3501.045-014 and 3501.045-015;
- index event dates 10 July 2019 and 19 July 2019, respectively;
- descriptions “Law enforcement report” and “License records” (plural);
- index-listed defence-production date 11 October 2021 (2021.10.11);
- EFTA00095751, PDF p.8 (page stamp EFTA00095758), as the schedule locator (corrected from “page 7” on 25 Dec 2026);
- all associated FBI serials, Bates/EFTA page ranges, attachments, source-agency identifiers, record-custody and production metadata;
- the search and withholding history explaining why no public counterpart has been identified;
- a record-specific page count or confirmation that the record is withheld, sealed, destroyed, transferred or otherwise unavailable.

Do not represent the inferred Portland/Seattle origin, DMV purpose, or serial range as established facts. Do not treat a 37-page resolution as full 3501.045 compliance.


---

# Addendum — custody-route limits and offline database targets

**Added:** 21 December 2026  
**Status:** Incorporates researcher-reported searches of the published serial-log/corpus surface. Offline SQLite database files have not been supplied to or queried by this workspace.

## 11. Published serial-log join attempts: bounded negative result

Four possible join keys were tested against the published FBI serial log and associated corpus surface. None identifies a serial assignment for 3501.045-014 or -015.

### Document type

The serial-log Type vocabulary reportedly includes FD-302, Crisis Intake, FD-71A, FD-1057, FD-1023, FD-794, Letter Incoming, Collected Item, Tactical, LHMFDR and FDR. It does not include the index's natural-language description “Law Enforcement Report.” The index description therefore cannot be joined directly to a serial-log Type value.

### Serial adjacency

Sub-serial -013 is associated with FBI serial 159. Serial 160 (EFTA01249623) and serial 161 (EFTA01249523) are reported as unrelated crisis-intake records. Case-wide serials are not contiguous by 3501.045 sub-file, so serial adjacency does not establish assignments for -014 or -015.

### Date

The serial-log date field is reportedly redacted as `########`; the published log therefore supplies no usable date join for these entries.

### Title and synopsis

A corpus search for “Law Enforcement” and “Portland” reportedly returned 122 hits, none in EFTA01684300. The log's synopsis field is truncated, further limiting title-based matching.

**Finding:** serial assignments for -014 and -015 remain unresolved and cannot be derived from the published serial log using the tested fields. Do not infer a serial range from -013's serial number.

## 12. Defence production is not public-release custody

EFTA00095751 is a defence-discovery index. Its relevant columns are serial, date, description and "Produced to Defense." The page image on PDF p.8 (EFTA00095758) shows -011 and -012 as 2021.07.23 and -013 through -015 as 2021.10.11 (not 2021.04.12). The row following -015 is N/A / Attorney.

Because the index predates the DOJ public EFTA disclosure, it cannot itself establish subsequent public posting, removal, redaction or withholding. It establishes the indexed records and their defence-production notation; public-release status requires a separate post-2021 custody trail.

The Dataset 12 tail-append pattern is reported as circumstantial evidence of selective later publication: the three 302s were appended near the end of the dataset's EFTA range, followed by EFTA02858497 as the final page in that production. This pattern is consistent with a targeted append of selected records, but does not by itself prove why -014 and -015 were not included or whether they were withheld, omitted, removed, or never selected for public release.

## 13. Offline database route: required next-stage examination

The following local research databases and audit exports have been identified as the next route. They have not been queried in this workspace because the database files and CSVs were not provided.

| Resource | Reported contents / scale | Required examination |
|---|---|---|
| `document_status.db` | DOJ website availability tracking | Query exact EFTA IDs and any mapped source identifiers; distinguish never posted, removed, unavailable and unknown states |
| `secondary_stamps.db` | Approximately 835,000 rows of parallel stamp systems | Find records with stamps in relevant 3501.045-associated ranges and null/mismatched `discovery_ref`; inspect all alternate identifiers |
| `native_files.db` | More than 3,800 non-PDF native files | Search attachment names, file hashes, source EFTA references and extracted metadata for XLSX, ZIP and DOCX targets |
| `spreadsheet_corpus.db` | Spreadsheet corpus | Search workbook contents and metadata for case IDs, sub-serials, exact attachment names and row structures |
| `doj_audit/CONFIRMED_REMOVED.csv` | Reported 67,784 entries | Test exact EFTA IDs and alternate identifiers for documented removal |
| `doj_audit/SIZE_MISMATCHES.csv` | Reported 23,989 entries | Test exact EFTA IDs and any attachment/native-file candidates for size or replacement anomalies |

Suggested initial SQL searches, to be adapted to the actual schemas after inspection:

```sql
-- Full-text page table (verify table and column names first)
SELECT *
FROM pages
WHERE text_content LIKE '%3501.045-014%'
   OR text_content LIKE '%3501.045-015%';

-- Repeat exact-string searches against native-file metadata/content
-- and document-status records after confirming their schemas.
```

For `secondary_stamps.db`, first inspect schema and indexes, then query all rows associated with the relevant EFTA documents and stamp ranges. Do not assume that a null `discovery_ref` means a missing public document: the three DS12 302s and EFTA01245632 are reported examples of records without that field.

### Required audit outputs

The offline examination should produce:
1. database file names, byte sizes, modification dates and SHA-256 hashes;
2. schema dumps and exact SQL statements;
3. raw query results in CSV/JSON;
4. a mapping table linking EFTA IDs, internal sub-serials, FBI serials, secondary stamps, native-file IDs and public availability status;
5. explicit distinctions among never posted, posted then removed, replaced, withheld/redacted, inaccessible and not represented in the database;
6. workbook candidates with hashes and archive-member paths, not filename-only matches.

## 14. Revised custody finding and legal qualification

**Current finding:** for -014 and -015, the available index establishes defence-production notation dated 11 October 2021. The published DOJ corpus searches and public serial-log joins described above have not identified public counterparts or FBI serial assignments. Public-release custody after the defence production remains unestablished.

The claim that the records were “never pulled into” Dataset 12 should remain a qualified inference from the reported tail-append pattern, not a proven internal DOJ selection decision.

The enactment of EFTA II may provide statutory standing or an enforcement route to qualifying plaintiffs, subject to the Act's actual text, covered records, procedural requirements, jurisdiction and any applicable limitations. Do not state that standing automatically compels release of these particular records or that it resolves separate appellate stays and court-controlled in-camera material. Cite the operative statutory provisions and relevant orders in any legal filing.

**Operational next step:** obtain read-only copies of the six offline resources listed above, preserve hashes before analysis, inspect schemas, then run the targeted joins. This is now the highest-value technical route; further attempts to infer the missing serials from the public serial-log surface are unlikely to succeed.


---

# Addendum — native-spreadsheet publication pattern and custody-table limits

**Added:** 21 December 2026  
**Status:** Incorporates researcher-reported queries against `native_files` and `document_status`. The database files, schemas, SQL and raw exports have not yet been independently inspected in this workspace.

## 15. Native spreadsheet distribution

The `native_files` table is reported to contain 3,926 rows covering non-PDF EFTA records. Filtering for spreadsheet extensions (`xls`, `xlsx`, `xlsm`, `xlsb`, `csv`) reportedly produced the following distribution:

| Dataset | Reported spreadsheet-native records | Detail |
|---|---:|---|
| DS8 | 15 | 9 XLSX, 4 CSV, 2 XLS |
| DS9 | 1 | EFTA00547564, XLS; `has_native_file = 0`, placeholder PDF only |
| DS10 | 0 | None identified |
| DS11 | 0 | None identified |
| DS12 | 0 | None identified |
| House Oversight | 8 | XLS |

**Count reconciliation:** the detailed rows sum to 24 records across all listed dataset classes, comprising 16 DOJ bulk-dataset rows (15 in DS8 and one in DS9) plus eight House Oversight rows. Thus “15 records in total” is accurate for DS8 alone, not for the full distribution shown. Preserve the dataset-level counts unless the raw query establishes a different inclusion rule.

The reported distribution indicates that DOJ bulk datasets DS9–DS12 expose no spreadsheet-native files in this table. The single DS9 row is not backed by a native file according to its `has_native_file = 0` flag. This is consistent with a production/publication pipeline in which spreadsheet source material is rendered to PDF, or otherwise not made available as a native attachment, from DS9 onward.

This is a **pipeline-level pattern**, not proof that every individual workbook was deliberately withheld. It reframes the missing case-index workbook: the absence of an XLSX from the public bulk corpus is consistent with the reported post-DS8 publication practice and cannot, by itself, establish a document-specific withholding decision.

The same caution applies to the reported examples of 1B136 review workbooks, minor-victim and combined-victim lists, contact lists, the NTOC table, redaction workbooks and the case index. The table supports a lack of spreadsheet natives in DS9–DS12; it does not independently establish the disposition or exact format of each named source workbook.

### Consequence for records requests

Requests should expressly seek the **original native workbook**, including all sheets, formulas, hidden rows/columns, filters, sort state, named ranges, metadata and embedded objects where retained. Also request:
- the corresponding PDF rendition, if one was created;
- original filename, extension, byte size and SHA-256 hash;
- attachment/message identifiers and transmission metadata;
- conversion/rendering logs and any intermediate files;
- redacted and unredacted versions, with a field-by-field explanation of any unavailable version;
- any workbook schema, sheet names, formulas or structural metadata retained separately.

A PDF may be adequate to read a serial map, but it is not equivalent to the native workbook and cannot preserve all workbook functionality or structure. Do not describe a PDF rendition as production of the original XLSX.

## 16. Public availability table: deployed stub limitation

The deployed `document_status` table is reported to contain 94,048 rows, all using DOJ-OGR Bates identifiers with status “available”; the `dataset`, `classification`, `sensitivity` and `anomaly` fields are empty. EFTA-prefix queries reportedly return zero rows. Mirror columns for RollCall and Geeken are also reported as unpopulated.

Accordingly, this deployed table cannot currently establish public availability, removal, classification or anomaly status for the EFTA records at issue. A zero-result EFTA query is a limitation of the deployed table's coverage, not evidence that an EFTA record was never posted.

The populated offline `document_status.db` and `doj_audit/` exports remain necessary for that inquiry. In particular, query `doj_audit/CONFIRMED_REMOVED.csv` and `SIZE_MISMATCHES.csv` by exact EFTA identifier and alternate identifiers, after validating their schemas, coverage and provenance.

## 17. Consolidated evidence position

| Question | Current status | Basis / limitation |
|---|---|---|
| Serial assignment for 3501.045-014/-015 | **Unresolved** | Published serial-log joins by type, adjacency, date and title have not yielded a match. |
| Defence-track custody | **Established by index** | EFTA00095751 PDF p.8 (stamp EFTA00095758) lists both records and a 2021.10.11 defence-production date. |
| Public-track custody for -014/-015 | **Unestablished** | No public counterpart identified in the reported corpus searches; deployed status table is not EFTA-capable. |
| DS12 non-inclusion | **Structural indicator, not proof of cause** | Tail-append pattern is consistent with selective append but does not establish DOJ's internal selection or withholding rationale. |
| Native spreadsheet availability in DS9–DS12 | **None reported** | Researcher-reported `native_files` query; DS9 has one unbacked placeholder row. |
| Case-index native XLSX in public bulk datasets | **Not identified** | Absence is consistent with the reported post-DS8 native-spreadsheet shutdown; it does not prove the original was never created or is not retained by FBI/DOJ. |
| Native workbook custody in agency records | **Unresolved** | Email/attachment references establish a transmission trail, but original bytes have not been recovered here. |

The defensible consolidated conclusion is that the case-index workbook is documented in the email/attachment trail, but no native copy has been recovered from the public corpus. The reported native-file distribution makes this absence consistent with a broader post-DS8 publication pattern. The exact agency custody, retention, conversion and withholding history still requires the offline databases and original attachment records.

## 18. Offline work queue — narrowed

The next technical pass should prioritize, in this order:

1. Preserve and hash the actual `native_files.db`, `document_status.db`, `doj_audit/CONFIRMED_REMOVED.csv` and `doj_audit/SIZE_MISMATCHES.csv`; record file sizes, timestamps, schemas and query provenance.
2. Reproduce the spreadsheet-extension distribution with an explicit SQL query and export all 24 reported dataset-level matches, including `has_native_file`, EFTA, dataset, extension, filename, native path/ID and source-message fields. Resolve the 15-versus-24 count explicitly.
3. Query the populated offline status/audit resources for EFTA00095751, EFTA01245620, EFTA02858481, EFTA02858491, EFTA02858495, EFTA01245629–31, EFTA01245637 and the exact attachment-reference EFTA IDs listed in Section 1.
4. Run the exact-string FTS pass for `3501.045-014` and `3501.045-015` against `full_text_corpus.db`, preserving the index page hit and complete search scope.
5. Recover original XLSX/ZIP/DOCX bytes from the six email/attachment references or agency attachment stores; compare hashes and workbook metadata to distinguish original, redacted twin, revision and resend.

Until those files are supplied and queried, the results in this addendum remain researcher-reported database findings rather than independently reproduced analysis by this repository workspace.


---

# Addendum — public circulation provenance and revised status of the 37-page notes

**Added:** 21 December 2026  
**Status:** Researcher-supplied provenance reconstruction incorporated. The underlying reporter correspondence, Scribd capture, Signal message, August publication, OCR package and three PDFs have not been independently acquired or forensically authenticated in this repository workspace. This addendum supersedes earlier wording that treated the three note sets as not publicly circulating.

## 19. Three note sets reportedly circulated publicly

The current research account identifies a multi-stage provenance chain, beginning with DOJ disclosure to selected reporters and followed by public or semi-public circulation:

1. **February–March 2026:** DOJ reportedly supplied unredacted handwritten interview notes to a select group of reporters, identified in the research record as Breitbart, Guardian freelancer Jacqueline Sweet, Washington Examiner reporter Kaelan Deese, and the Post and Courier. The reported DOJ explanation to other requesters was that the notes were duplicative.
2. **6 March 2026:** Deese reportedly uploaded two of the three note sets to a public Scribd account under the account name “reportoftheday.” The files were reportedly unredacted. The upload was reportedly removed after he was contacted.
3. **Third set:** A researcher who identified the account reportedly contacted Deese, who then sent the remaining set over Signal, with the message “It should be this one, right?” and a further statement that no credit was needed because it was public. Preserve the original message export and attachment bytes before treating this as authenticated.
4. **August 2026:** Ellie Leonard reportedly published material based on the notes, with the images redacted.
5. **25 August 2026:** Rye reportedly OCR-processed and packaged three PDFs identified as Interview #1, Interview #2 and Interview #3 notes.

On the supplied account, the three sets comprise **37 pages in total**, matching the independently reconstructed stamp gaps:
- 3501.045-002: 15 pages;
- 3501.045-004: 18 pages;
- 3501.045-006: 4 pages.

This materially changes the public-circulation assessment. The earlier figure of 22 pages describes only the initial partial upload, not the total of the three sets later identified. The 37-page match is a strong cross-check between the stamp-window reconstruction and the reported leak package. It is not, by itself, cryptographic authentication of the PDFs or proof that every page is complete and unaltered.

### Authentication standard and evidence preservation

The notes should now be described as **reportedly publicly circulated in all three sets, with a 37-page package matching the reconstructed intervals; official authentication remains unresolved**.

Preserve and compare:
- original Scribd URLs, account identifiers, upload timestamps, page counts and available archive captures;
- the two original uploaded files and any download copies, with SHA-256 hashes and byte sizes;
- the Signal message export, attachment bytes, timestamps and relevant message context, with unrelated personal information minimized;
- the three August PDFs and the OCR package, including tool/version, processing date and page-level mapping;
- the Leonard publication and image files, including redaction state and publication timestamps;
- per-page image comparisons against the official copies held by the court, once they become lawfully accessible;
- document metadata, handwriting/format consistency, page numbering, stamp/serial references and any signs of cropping, recompression, omission or alteration.

Do not expose survivor-identifying details in the public repository. Keep sensitive originals in controlled storage and use redacted working copies. Do not reproduce unredacted names or identifying circumstances in the research narrative.

## 20. Superseded date interpretation for -002 (retained for audit trail)

This section records the now-superseded 14 July hypothesis for audit history. Page-image verification of EFTA00095751 PDF p.8 (stamp EFTA00095758) on 25 December 2026 confirms that -001 and -002 both carry the date 2019.07.24. See Section 25 for the current controlling interpretation. The 14 July reading should not be treated as an established correction.

The earlier claim of two independent readings supporting 14 July is not sufficient to override the clean index OCR result and has been withdrawn pending direct examination of the note-page image.

**Current treatment:**
- The index date is 24 July 2019 for both -001 and -002.
- The 14 July interpretation is withdrawn as an unsupported correction.
- The date visible on the circulating notes should be checked directly against the page image; it is not currently established as 14 July.
- Unless that image demonstrates otherwise, use the index date 24 July 2019 and describe -002 as same-day notes associated with Interview One.

This date correction does not change the 15-page stamp interval or the three-set 37-page total. It changes the likely function and chronology of -002.

## 21. Production history: DS12 expansion and note/302 asymmetry

The reported DS12 reconstruction is:
- the initial dataset ended at EFTA02731789, the last page of a seven-page document beginning at EFTA02731783;
- a contiguous expansion began at EFTA02731790;
- the sequence then jumped from the EFTA02731853 region to EFTA02857523;
- the appended range continued through EFTA02858497;
- the expansion was reportedly posted on or around 5 March 2026, approximately nine days after Congress announced its investigations, without a corresponding press release or disclosure-page update;
- the three 302s were appended near the tail of the expanded range, while the handwritten notes themselves were not included in that public dataset sequence.

These are researcher-reported production-history findings. Preserve the exact dataset manifests, first/last-page records, publication timestamps, archived disclosure-page captures and file hashes to make the chronology independently reproducible. The date coincidence with congressional announcements is contextual; it does not establish motive or causation.

The reported DOJ explanation was that the handwritten notes were “duplicative,” later characterized as “mistakenly coded as duplicative.” The research account further reports that Judge Sullivan rejected the equation of handwritten notes with FD-302s in September and referred to nearly 100 counter-examples in which DOJ had released redacted handwritten notes. The precise quotations, dates and scope should be tied to the operative order/transcript before use in a formal filing.

The reported sequence supports a clear distinction: three interview 302s appeared in the DS12 expansion, while the corresponding handwritten notes did not appear in that production. The later reporter circulation is a separate route and should not be conflated with DOJ's formal public release.

## 22. Revised status of the two residuals

### Handwritten notes -002/-004/-006

**Substantive page-gap status: closed by reported public circulation; official authentication and formal-release status remain open.**

The reported three-PDF package accounts for all 37 pages in the three reconstructed intervals (15 + 18 + 4). This supersedes the earlier conclusion that the 37 pages had not been found in public circulation. The remaining questions are authenticity, completeness, provenance, redaction status, and the legal significance of the copies circulating outside the formal DOJ disclosure process.

Phang's reported position is that the authenticity of the published notes remains an open question answerable through FBI compliance with the Act. The official copies reportedly remain with Judge Sullivan's chambers and are subject to the separate appeal, No. 26-5389. Publicly circulating copies do not themselves resolve the court-controlled authentication or disclosure process.

Do not describe the notes as “officially released by DOJ” merely because DOJ-originated copies were reportedly supplied to reporters or later circulated. Use “reportedly leaked/circulated” unless and until the agency or court authenticates and formally releases the copies.

### 3501.045-014 and -015

**Unchanged: unresolved and not accounted for by the notes leak.**

No serial assignment, page count, public counterpart, leak copy, reporter access or dataset position has been identified for either record in the reported research. The notes provenance chain does not establish that -014 or -015 were distributed to reporters.

The fact that the reported reporter distribution included three handwritten-note sets but no identified -014/-015 records is an asymmetry worth recording. It is not proof that the records were never processed into the release. That stronger conclusion requires a complete distribution/custody record, internal selection logs or a reliable record-level search across the populated offline databases.

The next searches remain:
- populated `document_status.db` and `doj_audit/CONFIRMED_REMOVED.csv` for exact sub-serials and alternate identifiers;
- `secondary_stamps.db` for any row in the relevant 3501.045 block, including null-`discovery_ref` rows;
- `full_text_corpus.db` FTS for both exact sub-serial strings;
- original FBI/DOJ attachment and reporter-distribution records for any mention of -014/-015.

The deployed public `document_status` stub described in Section 16 cannot answer this question. Do not treat its zero EFTA matches as evidence of non-publication.

## 23. Updated consolidated status table

| Issue | Revised status | What remains open |
|---|---|---|
| 37-page notes gap (-002/-004/-006) | **Substantively accounted for by reported three-set circulation** | Authentication, completeness, original provenance, formal DOJ/court release |
| Initial 22-page figure | **Superseded** | It represented only the initial partial upload |
| -002 date | **2019.07.24 per clean index OCR** | Direct comparison with circulating notes remains a one-page check; 14 July hypothesis withdrawn |
| DS12 placement of three 302s | **Reported tail-append pattern** | Preserve manifest and publication chronology |
| Official status of leaked notes | **Not established by circulation alone** | FBI/court authentication and appeal outcome |
| -014/-015 | **Unresolved** | Serial, page count, custody, public counterpart and disposition |
| Native case-index workbook | **Not recovered; post-DS8 native-file gap remains the reported pipeline pattern** | Agency attachment stores and offline audit databases |

## 24. Immediate evidence priorities

1. Obtain the three 25 August PDFs and record their exact filenames, page counts, byte sizes and SHA-256 hashes.
2. Preserve the earliest available Scribd captures and the two uploaded originals; separately preserve the Signal-delivered third set and message context.
3. Build a 37-row page concordance: leaked-PDF page, interview set, reconstructed stamp interval, any visible internal stamp, OCR confidence and redaction state.
4. Compare the three sets against the court-held copies when lawfully available; record every mismatch, missing page, crop, redaction and metadata difference.
5. Inspect the original index page image for -002's date and publish a small, non-identifying image-level verification note; do not rely on OCR alone.
6. Keep -014/-015 as a separate workstream. Do not let resolution of the notes leak be presented as resolution of the remaining two index entries.
7. Preserve the offline database work queue and native-workbook request as separate investigations.

**Repository limitation:** the provenance, publication and production-history details in this addendum are supplied research findings. The underlying PDFs, screenshots, correspondence, message export, dataset manifests and database files have not been independently acquired or authenticated by this workspace. No new claim of forensic authentication is made.


---

# Addendum — verification corrections and alteration-forensics leads

**Added:** 21 December 2026  
**Status:** Incorporates the latest researcher-reported verification. The underlying index image, alteration report, DS13 search output, and altered serial-log versions have not been independently acquired in this workspace.

## 25. Controlling correction: -002 date is 24 July 2019

The proposed 14 July 2019 correction is withdrawn.

Page-image verification of EFTA00095751 PDF p.8 (page stamp EFTA00095758; corrected from “page 7” on 25 Dec 2026) reads:
- 3501.045-001 — 2019.07.24;
- 3501.045-002 — 2019.07.24;
- 3501.045-003 — 2019.08.07 (not 24 July 2019);
- 3501.045-004 — 2019.08.07.

The two index entries therefore carry the same date. The earlier 14 July reading reported from the DS12 analysis and prior dossier table is not supported by this index entry and must not be presented as a correction to it.

**Current schedule treatment:** -002 is dated 24 July 2019 according to the clean OCR of the index. The circulating note-page image is the remaining direct check: inspect the date on that page itself and compare it with the index. Until that image is examined, do not infer a 14 July pre-interview function. The working interpretation returns to same-day notes associated with Interview One.

The 15-page interval and 37-page aggregate are unaffected by this date correction.

## 26. Dataset 13 search

A search reportedly returned zero results for Dataset 13 references. On the current search, DS12 remains the terminal published dataset; EFTA02858498 is reported as the last stamped page. No later DS13 publication has been identified.

Record this as **no DS13 located in the searched reference universe**, rather than an unqualified claim that no Dataset 13 can exist in any source. Preserve the exact search expressions, indexed fields, corpus snapshot and zero-result output. The current working conclusion is that there has been no identified public dataset expansion after the 5 March 2026 DS12 expansion.

## 27. EFTA00095751 text-layer degradation and index-search limitations

The alteration-forensics pass reportedly flags EFTA00095751 as a text-layer degradation case: the page image is visually intact, while searchable text has been partially stripped. This creates a material methodological limitation.

Consequences:
- Searchable-text absence on EFTA00095751 is not a reliable negative test for strings visibly present in its page image.
- The page image, not extracted text, is the controlling source for the -014/-015 schedule entries and their dates/descriptions.
- Any index-wide null based on OCR or FTS must be downgraded unless the page image and text layer have been compared.
- The earlier three-part negative argument for -014/-015 must be revised: the index-text search is the weakest component; the reported absence of a `discovery_ref` row and absence of an adjacent Bates position remain separate reported nulls, but neither alone proves non-publication.

The evidence register should identify, for each relevant page, both image inspection and text-layer status. Do not use a partially stripped OCR layer as proof that a record or identifier was absent from the source document.

## 28. Other alteration findings and the serial-log anomaly

The same alteration-forensics pass reportedly identifies:
- **EFTA01660651**, described as the NTOC spreadsheet, with grand-jury numbers and subpoena records stripped;
- **EFTA01684802**, with approximately 1.45 million characters removed;
- **EFTA01684300**, the serial log, reportedly bearing an "altered after release" banner, although the alteration report reportedly does not discuss it. The post-release change is presently unclassified. **25 Dec 2026 check:** the file downloaded directly from DOJ on 25 December 2026 (166 pages; SHA-256 `33f461604c0703de5d7f5a740b81587f1e68e2077213b405830e3ba4bc151187`) shows no such banner in extracted text or on the page 1 image; the reported banner was not reproduced here and requires the original researcher capture/version for comparison.

EFTA01684300 remains an integrity target because it is the only identified published log that might contain FBI serial assignments for -014/-015. If a banner exists in another version or capture, it would evidence only that a post-release alteration is being asserted or recorded; it does not identify what changed, when, by whom, or whether the change affected the relevant rows.

Required work:
1. Preserve every available version of EFTA01684300, including the initial release, current download, archived copies and any OCR/text derivatives.
2. Hash each version and compare page images, page count, file size, PDF objects, text layers and metadata.
3. Identify the banner's location, exact wording, source and first appearance.
4. Diff all pages and text objects; isolate any changed, removed, inserted or re-rendered content.
5. Determine whether the serial-log rows, redacted date column, synopsis field or page ordering changed.
6. Compare the alteration report's scope and exclusions against the banner and the actual file-level differences.
7. Do not infer that -014/-015 serials were removed until a version-to-version diff demonstrates that the relevant entries existed and were later removed or altered.

## 29. Reported corpus-wide alteration statistics: denominator check required

The alteration pass reportedly classifies 46.9% of changes as outright content removal and 2.6% as defensible victim-PII redaction. These percentages imply a ratio of approximately **18.0:1**, not 16:1, if both percentages share the same denominator and classification basis.

Accordingly, do not repeat the “16:1” ratio without reconciling the underlying counts, denominator, weighting and category definitions. Record the two percentages as researcher-reported pending raw-table reproduction; distinguish document counts from page counts, character counts and individual alteration events.

These aggregate figures do not establish the reason for any particular edit to EFTA00095751, EFTA01660651, EFTA01684802 or EFTA01684300. Each file requires its own version history and alteration-level evidence.

## 30. Revised residual and immediate priorities

The current residual is:
1. **Two indexed records:** 3501.045-014 and -015 — serials, page counts, custody and public status unresolved.
2. **One serial-log integrity question:** EFTA01684300 — post-release alteration banner reported but not reproduced in the 25 Dec 2026 direct DOJ copy; alteration scope and effect unexamined.
3. **One authentication question:** whether the three circulating note sets are complete and faithful to the official copies held by the court.
4. **One page-level date check:** compare the circulating -002 page image with the clean index date of 24 July 2019. The 14 July correction is withdrawn unless the source page itself establishes it.

### Narrow offline work queue

- Query populated `document_status.db` and `doj_audit/CONFIRMED_REMOVED.csv` for -014/-015 and alternate identifiers.
- Query `secondary_stamps.db` for every row in the 3501.045-associated stamp blocks, explicitly retaining null-`discovery_ref` rows.
- Inspect the image of EFTA00095751 p.8 (stamp EFTA00095758) and preserve it alongside the OCR output and text-layer alteration finding. (Image inspected 25 Dec 2026; text layer is visibly OCR-corrupted, page image legible.)
- Acquire and version-diff EFTA01684300 before relying on its serial-log nulls.
- Obtain and hash the three circulating note PDFs; inspect the date on the -002 page and build the page concordance.
- Preserve the DS13 zero-result search query and corpus scope.

**Limitations:** all alteration findings, dataset search results and new negative results in this addendum are researcher-reported. The source files, version pairs, alteration report and raw database outputs have not been independently examined by this workspace.


---

# Addendum — three-stream stamp exhaustion for 3501.045-014/-015

**Added:** 21 December 2026  
**Status:** Researcher-reported reconstruction incorporated. The raw stamp-table exports, query text, schema and corpus snapshot have not yet been independently reproduced in this repository workspace. This section records the supplied three-stream result and narrows the remaining inference accordingly.

## 31. Three disjoint stamp streams occupied by 3501.045

The latest reconstruction identifies three disjoint stamp-counter streams in which published 3501.045 records occur. The supplied occupancy map reports no stamp attributable to -014 or -015 in any of them.

### Stream A — 57,7xx

Reported 3501.045 occupancy:
- 57,707–57,715;
- 57,731–57,740;
- 57,759–57,762;
- 57,767–57,771.

The remaining vacancies at 57,705–57,706 and 57,772 are reported to resolve to neighbouring sub-files: 3501.043-001 at 57,704 and 3501.047-001 at 57,773. No unassigned vacancy in this mapped interval is attributed to 3501.045.

### Stream B — 103,58x

Reported occupancy:
- 3501.045-011 at 103,583;
- 3501.045-012 at 103,584–103,585;
- 3501.047-019 immediately follows at 103,586.

On this reconstruction, the next stamp after -012 belongs to another sub-file. There is no intervening stamp position for -014 or -015 in the mapped Stream B sequence.

### Stream C — 91,3xx

Reported occupancy:
- 3501.042-011 at 91,378;
- 3501.042-012 at 91,380;
- 3501.045-013 at 91,386–91,387;
- 3501.060-018 at 91,490.

The 102-stamp interval 91,388–91,489 is reported vacant. Stream C therefore moves from -013 to another sub-file without a subsequent 3501.045 record. The large vacancy is not itself evidence that -014/-015 occupy it; no corresponding page image, stamp or record identifier has been located there.

## 32. What the three-stream result establishes — and what it does not

If the supplied stream inventory is complete for the relevant export runs, the combined result is materially stronger than a failed EFTA/Bates lookup:

1. Stream A's apparent vacancies are assigned to neighbouring sub-files.
2. Stream B closes immediately after -012 with a stamp assigned to 3501.047-019.
3. Stream C contains a large vacant interval after -013, but the next located record belongs to 3501.060 and no 3501.045 continuation is identified.
4. No page carrying -014 or -015 has been identified in any of the three mapped streams.

The defensible conclusion is: **3501.045-014 and -015 are absent from all three mapped stamp streams in the supplied reconstruction.** This substantially weakens the hypothesis that the records were merely assigned an unlinked EFTA/Bates number while remaining present in one of those streams.

The evidence does not yet establish that the records were never imaged anywhere in the EFTA pipeline. Two principal explanations remain within the stated production model: (a) the records were not imaged into the relevant EFTA export process; or (b) they were imaged or otherwise held upstream but withheld, excluded or not assigned before the relevant export. Other unexamined export runs, alternate stamp namespaces or source systems remain possible until the stream inventory and database scope are documented.

Accordingly, avoid the categorical wording "public custody: never entered the pipeline." Use **"no public counterpart or page image identified; absent from the three mapped stamp streams."** The defence index's 11 October 2021 production notation remains evidence of an indexed defence-production entry, not proof of later public-release custody.

## 33. Structural implication: streams are export groupings, not sub-file sequences

3501.047 reportedly appears in both Stream A (3501.047-001 at 57,773) and Stream B (3501.047-019 at 103,586). This is direct counterevidence to treating the stamp streams as a single linear sub-file sequence. The streams should be modelled as separate export/counter groupings containing records from multiple 3501.0xx sub-files.

This explains why simple serial adjacency and cross-stream stamp arithmetic are unsafe. Any future reconstruction must first assign each stamp to its counter stream, then analyse occupancy only within that stream. Do not infer a missing sub-file record from a numerical gap in another stream.

## 34. Last defined offline query: null-discovery-reference sweep

The next secondary_stamps.db pass now has a narrower target signature. After confirming the actual schema, identify rows that satisfy all available conditions:

- belong to a 3501.0xx sub-file block or one of the three mapped stamp-counter streams;
- have a null or empty discovery_ref;
- have no matching fbi_serial where that field is available;
- retain the raw stamp, source document/page, EFTA identifier, sub-serial, stream/counter identifier and ingestion provenance.

Do not assume that null discovery_ref plus null fbi_serial means a missing or withheld record. The query is a candidate-discovery filter. Each hit must be checked against page images, neighbouring sub-files, export manifests and known examples of legitimate null fields. Preserve both positive and negative query results, including the exact SQL, row counts, database hash and schema version.

The other offline checks remain:
- exact -014/-015 and alternate-identifier searches in populated document_status.db;
- exact and alternate-identifier checks in doj_audit/CONFIRMED_REMOVED.csv and SIZE_MISMATCHES.csv;
- full 3501.0xx sweep in secondary_stamps.db, including null-discovery_ref rows;
- page-image/text-layer comparison for EFTA00095751 p.8 (stamp EFTA00095758);
- acquisition and version diff of EFTA01684300 before drawing conclusions from its serial-log contents.

## 35. Revised status table

| Issue | Current position | Remaining qualification |
|---|---|---|
| 37-page notes interval (-002/-004/-006) | Reportedly accounted for by three circulating sets | Authentication, completeness and formal release remain open |
| -014 and -015 | Absent from all three mapped stamp streams; no page, stamp or serial identified | Stream inventory and offline databases require independent reproduction; upstream exclusion versus non-imaging unresolved |
| Defence custody | Index lists both records as produced to defence on 11 October 2021 (2021.10.11) | Index notation does not establish public release |
| Public counterpart | None identified in the searched corpus or three mapped streams | Do not state categorical nonexistence outside searched sources |
| Native workbook | No native workbook recovered; post-DS8 native-file gap is the reported pattern | Offline native-file and attachment stores remain unexamined |
| Dataset 13 | No DS13 located in the searched reference universe | Preserve search scope and exact query |
| Integrity leads | EFTA00095751 text-layer degradation; EFTA01684300 post-release alteration banner reported (not present in 25 Dec 2026 direct DOJ copy; requires capture comparison) | Source files and version diffs remain outstanding |

**Bottom line:** the three-stream exhaustion is a strong, bounded negative finding. It shifts the live question from “where was the public counterpart filed?” to “at what stage did the indexed records cease to appear in the public-production chain?” The records' indexed defence-production notation and their absence from the three mapped public stamp streams justify a precise, record-specific question to DOJ/FBI about imaging, export selection, withholding and assignment history. The present evidence does not identify which of those stages explains the absence.



---

# Addendum — Stream C orphan-stamp interval and falsifiable -014 placement hypothesis

**Added:** 21 December 2026  
**Status:** Researcher-reported corpus reconstruction and explicit hypothesis. The underlying stamp-table export, SQL, schema, corpus snapshot and page images have not yet been independently reproduced in this repository workspace. This addendum separates observed stamp occupancy from the proposed record assignment.

## 36. Stream C: five consecutive stamps without a corpus document row

The latest reconstruction reports the following local sequence in the 91,3xx counter stream:

| EFTA document | Pages | Reported stamp(s) | Sub-file |
|---|---:|---:|---|
| EFTA01245616 | 2 | 91,378–91,379 | 3501.042-011 (reported) |
| EFTA01245618 | 1 | 91,380 | 3501.042-012 |
| No document row identified | — | **91,381–91,385** | Unassigned in the searched corpus |
| EFTA01245620 | 2 | 91,386–91,387 | 3501.045-013 |
| No document row identified | — | 91,388–91,489 | Unassigned in the searched corpus |
| Next located record | — | 91,490 onward | 3501.060-018 |

The next EFTA number in the cited sequence, EFTA01245619, is reported to carry stamp 57,704 in Stream A rather than continuing Stream C. This reinforces that EFTA numbering and stamp-counter numbering cannot be treated as one linear sequence.

The reported five-stamp interval 91,381–91,385 is therefore a **bounded orphan-stamp block**: the stamp values are present in the reconstructed counter sequence, but no document/page row has been identified for them in the searched corpus. This is distinct from a mere absence of a sub-serial string in OCR. Its force depends on confirming that the underlying stamp inventory is complete and that the five values are genuinely present as allocated counter values rather than inferred from numeric continuity alone.

## 37. Hypothesis: -014 may occupy 91,381–91,385

The proposed assignment is:

- **3501.045-014:** candidate interval 91,381–91,385, estimated five pages;
- **3501.045-015:** candidate position at or near the beginning of the subsequent 91,388–91,489 vacancy, with page count unknown.

The -014 hypothesis is supported circumstantially by:
1. its index event/document date of 10 July 2019, matching the date reported for -013;
2. the five orphaned stamps immediately preceding -013 in this stream;
3. the index description “Law-enforcement report,” which is consistent with (but does not prove) a report antecedent to the FBI report;
4. the absence of a located document row for those five stamp values.

The proposed -015 placement is weaker. Its index date of 19 July 2019 is later than the 10 July entries, and the large subsequent vacancy provides ample possible space. But no observed row, page image, stamp or ordering key currently places -015 at 91,388 or anywhere else in that interval. “At the head of the vacancy” is a testable estimate, not a recovered assignment.

The date-order argument also requires care: the local stream sequence is compatible with the proposed chronology, but a date-sorted property of the entire stream has not been independently demonstrated here. Do not describe the stream as definitively date-ordered until the full stream is tested against known dated records.

## 38. Falsifiable production test

The most useful prediction to put to DOJ/FBI is:

**If 3501.045-014 is the five-page record hypothesised here, its first page should carry stamp 91,381, and its pages should occupy 91,381–91,385.**

A production that does not match this prediction would falsify this particular placement hypothesis, but would not by itself prove that -014 was never imaged. It would redirect the search to another stamp stream, export run, counter namespace or upstream record system.

For -015, request the original page count and all page-level stamps without presenting 91,388 as an established location. Ask the agency to identify whether it appears in the 91,388–91,489 interval and, if not, to identify the actual counter/export assignment or explain why none exists.

The request should seek:
- original record and page count for each sub-serial;
- page-level stamp values and counter/stream identifier;
- EFTA/Bates assignment and any prior or alternate identifiers;
- source-system record ID, imaging date, export batch and ingestion logs;
- any exclusion, withholding, segregation, destruction or transfer disposition;
- the full stamp-allocation ledger for the 91,378–91,490 region, including unassigned, voided, reserved or suppressed values.

## 39. Residual accounting: conditional estimate, not verified minimum

The previously reported 37-page notes interval remains a separate reconstruction. The new five-stamp block adds a **five-page candidate** for -014, not a confirmed page count. The proposed -015 placement contributes at least one page only if it is established that -015 was imaged in the mapped stream and occupies that interval.

Accordingly:
- 37 pages: reported reconstructed notes interval;
- +5 pages: candidate -014 interval, pending record-level confirmation;
- +1 or more pages: conditional minimum for -015 only if its presence in the stream is established.

The arithmetic **37 + 5 + 1 = 43** is therefore a conditional working estimate, not a verified minimum for the unresolved records. Use “candidate residual of at least 43 pages under the current placement hypothesis,” not “43 pages proven missing.” The actual page count remains unknown until -014/-015 are produced or authoritative page-level allocation records are obtained.

## 40. Updated evidence position

| Question | Current assessment | Confidence boundary |
|---|---|---|
| Are stamps 91,381–91,385 associated with a document row in the searched corpus? | No matching row reported | Reproduce query and establish stamp-table completeness |
| Could this interval be -014? | Plausible, specific five-page hypothesis | No page image or direct identifier links the interval to -014 |
| Does -014 begin at 91,381? | Explicit falsifiable prediction | Must be tested against an original produced page or allocation ledger |
| Does -015 begin at 91,388? | Possible placement at head of large vacancy | Weaker inference; no direct locator |
| Is the residual at least 43 pages? | Conditional estimate only | Depends on both candidate assignments and a minimum one-page -015 record in the same stream |
| Does the date sequence prove stream sorting? | Not yet | Full-stream chronology test required |

**Bottom line:** Stream C now contains a sharply bounded five-stamp orphan interval immediately before the located -013 pages. That is the strongest current lead for -014, but the assignment remains a hypothesis. The best request is one that states the 91,381–91,385 prediction explicitly, demands page-level stamp and imaging records, and makes a mismatch informative rather than treating any production as confirmation. Keep -015 separate: its 91,388+ placement is a weaker search lead, not an established location.
