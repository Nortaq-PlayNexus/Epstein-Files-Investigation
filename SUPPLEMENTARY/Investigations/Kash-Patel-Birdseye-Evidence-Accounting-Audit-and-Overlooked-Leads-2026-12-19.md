# Kash Patel — bird's-eye evidence-accounting audit and overlooked leads

**Audit date:** 19 December 2026  
**Scope:** Cross-document review of the Patel investigation, with emphasis on the six FBI case files, 1B evidence, 1A media, 1D/ELSUR, 1B136/144/145/146, DOJ transfers, public-release decisions and the Director's access/briefing record.

**Method:** Cross-read the repository's Patel dossiers and compared their shared identifiers, dates, counts and evidence states against the FBI's eight-page overview EFTA00172473, the March 16 status email EFTA01649036, the March 31 dashboard EFTA01657136, the April 15 status chain in EFTA00163971, the March 25 FD-597 receipt EFTA00161465, and the May 19 follow-up EFTA00163991.

**Evidence labels:** FACT = statement in a released record; ATTRIBUTED EXPLANATION = an FBI/DOJ official's stated explanation; INFERENCE = a reasoned cross-document interpretation; OPEN = missing record or unresolved issue. This audit does not infer guilt from a name appearing in an index, slide, email or evidence record. No victim identities or sensitive imagery are reproduced.

## Executive assessment

The repository has built a strong chronology of Patel's direct involvement in the 2025 review and later transparency work. The biggest remaining vulnerability is **not a lack of narrative; it is the absence of a reconciled evidence-accounting system**.

The records repeatedly use “complete”, “reviewed”, “processed”, “restored”, “provided” and “no outstanding reviews” to describe different operations. They cannot safely be treated as synonyms.

The most consequential new cross-document finding is that **1B146 — the 347-file CART log/FTK-report disc — was fully reviewed by 18 March 2025**, while 1B144 and 1B145 were technically restored to differing extents but remained at 0% substantive review. Those 1B146 logs are the most direct available route to reconstructing the source-to-derivative chain, including how 1B136 was produced and which original devices/submissions were represented.

The audit also identifies a scope limitation in the FBI's “all material” assurance: the overview describes a six-case collection and searches of specified systems, offices and legacy indices. It does not, by itself, prove a universe-wide search of every FBI office, every alias, every related investigation or every record concerning Epstein's associates.

---

## 1. The four evidence states must be separated

| State | What it means | Example in this record set | What it does not mean |
|---|---|---|---|
| Held / in custody | The agency has the original or a copy | FBI's 20 March assertion that 50D/90A evidence remained in FBI custody | That it was reviewed |
| Restored / processed | Data was extracted, imaged, converted or made technically accessible | LTO restoration of 1B144/1B145; 1A extraction to SSD | That a human reviewed its contents |
| Substantively reviewed | A person or team examined the material under an identified scope | 1B136's responsive 85 GB derivative; 1B146's CART logs | That every byte in source backups was examined |
| Disclosed / transferred | Material was sent to DOJ, Congress, counsel or the public | 25 March FD-597 package; 15 April 1B136 workbook | That the recipient opened it, that it was public, or that it was unredacted |

Any repository summary saying “all files were reviewed” should specify the item, data set, warrant scope, reviewer, date, and whether the statement refers to technical processing or substantive examination.

---

## 2. New primary record: EFTA01649036 clarifies the 1B sequence

**Primary record:** [EFTA01649036, 16 March 2025, Dataset 10](https://www.justice.gov/epstein/files/DataSet%2010/EFTA01649036.pdf)  
**Searchable transcription:** [EFTA01649036](https://efta.threats.watch/documents/EFTA01649036)

The 16 March email says:
- 1B136 was “complete” and available in DCAP for review, with 85 GB of content from a 2 TB portable drive;
- reviewers were to begin the substantive review the following morning;
- 1B144 contained about 8 TB and was “mostly non-human readable”;
- 1B145 was 82% restored, with a possible further 11 days before review could begin;
- 1B146 was ready for review and contained logs and administrative material;
- the team was to review 1B146 first, then divide 1B136 folders, prioritizing 1B136;
- after 1B136 was complete or close, the team was to continue with 1B144–1B146.

This resolves a terminology trap: **“1B136 complete” on 16 March meant prepared/available for review, not that the human review had already been completed.** The same message explicitly directs reviewers to start the review the next morning.

### 2.1 The March 31 dashboard supplies the progress numbers

The March 31 dashboard EFTA01657136 records:
- 1B136: 34,203/34,203 files reviewed, 30/30 folders complete;
- 1B144: 8 TB, restoration complete, 0% reviewed;
- 1B145: 2.5 TB, 83% restored / awaiting CART upload to New York, 0% reviewed;
- 1B146: 347/347 files reviewed, 100%, with review completion dated 18 March.

It also records a 1B136 denominator change: 33,985 files on 28 March, rising to 34,203 on 31 March. That is 218 additional files. The same dashboard records 34 reviewers on 28 March (31 NY, three HQ) and four on 31 March (two NY, two HQ). The page does not explain either change.

**New open questions:**
1. What were the 218 added files, and when/how were they added?
2. Why did the listed review personnel fall from 34 to four between 28 and 31 March?
3. Does “reviewed” mean every file opened, or only each file categorized under the responsive-review protocol?
4. Which exact 1B136 folders and file classes were covered by the 34,203 total?
5. Where is the native dashboard/workbook and its audit history?

### 2.2 1B146 is an unusually important overlooked evidence source

The March 4 processing request describes 1B146 as a DVD containing CART image-log files and FTK reports, including administrative logs that could explain the processing of digital evidence. The March 16 email says it was ready to view. The dashboard records 347 files reviewed by 18 March.

This is potentially the best available technical audit trail for:
- which source devices and submissions were imaged;
- when each image was created;
- which examiner and forensic tools were used;
- whether imaging or parsing failed;
- which source files fed the 1B136 derivative;
- whether any source material was omitted, excluded or duplicated;
- whether later reprocessing occurred.

The repository has identified 1B146 but should elevate it from a side note to a central retrieval target. Obtain the native 347 files, their hashes, file-system metadata, FTK report set, examiner notes and any index/summary of the 1B146 review.

---

## 3. 1B144/1B145: restored backups, not substantively reviewed

The March 4 WFO request in the 2025 OIP release identifies:
- 1B144: two LTO-6 tapes containing an Arcserve backup associated with Submission ID 215974;
- 1B145: three LTO-6 tapes containing an Arcserve backup associated with Submission ID 219407;
- estimated combined tape capacity: approximately 12.5 TB (five tapes at 2.5 TB each);
- the FBI believed the tapes might contain backups of all digital evidence in the case file, but said restoration was required to confirm;
- the FBI requested ODAG approval to begin processing and said it had held off reviewing all 1B items delivered pending the conversation/approval.

The March 16 status email later described 1B144 as about 8 TB and 1B145 as 82% restored. The March 31 dashboard described 1B144 as 8 TB, fully restored, and 1B145 as 2.5 TB, 83% restored. Both remained at 0% substantive review.

The April 15 FBI status email in EFTA00163971 says 1B144 and 1B145 contained complete images of processed evidence, including non-responsive data, and were not reviewed because a new search warrant would be required. That is the FBI writer's stated legal explanation, not a judicial ruling.

### 3.1 Important source-scope correction

The March 4 request's preliminary belief that the tapes might contain a backup of “all digital evidence in the case file” must be read against the evidence inventory's more specific descriptions: 1B144 and 1B145 are backups from two named CART submission IDs (215974 and 219407).

Do not describe the tapes as a proven backup of every digital item from all six FBI cases. The source-item manifests and submission records must establish the actual coverage.

### 3.2 Capacity, restored volume and reviewed content are different measures

The current public record includes:
- five physical tapes with stated nominal capacity of 12.5 TB;
- a March status description of 8 TB for 1B144 and 2.5 TB for 1B145;
- 83% restoration for 1B145;
- 0% substantive review for both items.

These figures are not necessarily contradictory, but the record does not reconcile native capacity, compressed Arcserve size, restored output size, deduplication, partial restoration, or the meaning of the dashboard's 8 TB and 2.5 TB labels.

Request per-tape serials, LTO generation/capacity, Arcserve catalogue, restore logs, byte counts before/after decompression, hashes, file counts and submission-ID manifests.

### 3.3 The missing authorization chain

The March 4 email explicitly asks ODAG to approve processing of 1B136, 1B144, 1B145 and 1B146 and says all 1B review had been held pending discussion. By 16 March, 1B136 and 1B146 were available for review and tape restoration was underway.

The public records reviewed here do not yet identify the formal ODAG approval, the exact permitted processing scope, the decision-maker, or whether the approval distinguished restoration from substantive content review.

Retrieve the formal email response promised after the March 4 call, any written warrant/privilege advice, and any approval conditions. This is a chain-of-authority and scope question; the gap alone does not prove unauthorized processing.

---

## 4. The “no outstanding reviews” statement has a defined boundary

The April 15 status email says there were no outstanding reviews. In the same status material, 1B144 and 1B145 were expressly excluded from substantive review because a new warrant would be required.

Therefore, the statement cannot be read as “every byte of every FBI-held digital evidence source was examined.” It means there were no outstanding reviews within the review scopes then authorized and reported.

This also clarifies the meaning of “all media reviewed” in the other project summaries: the exact source item and scope must accompany the claim.

---

## 5. A major crosswalk: February recording sources versus the 1B tapes

The 25 February FBI response to Senator Blackburn identified recording sources requiring detailed review:
- 1B71, an iPhone seized from Epstein at arrest, with recordings attributed to Epstein located on it;
- 1B42, Manhattan home-surveillance equipment;
- 1B111, 1B112 and 1B115, Little St. James surveillance equipment/servers;
- a Palm Beach Police Department video walkthrough.

The March 4 WFO request says the 1B materials might contain:
- Epstein's iPhone;
- exterior footage from the front door of the Manhattan home;
- exterior surveillance from the island;
- the Palm Beach Police Department walkthrough.

This is a meaningful cross-document connection: the March 4 email suggests that the 1B backup material could contain some of the same source categories identified in the February Blackburn response.

**But the item-to-submission crosswalk is not yet proved.** In particular:
- 1B71 is separately listed as an iPhone evidence item;
- 1B144/1B145 are backups from Submission IDs 215974 and 219407;
- 1B42 and 1B111/112/115 are separate physical surveillance-system items;
- no native manifest yet shows which source item is inside which tape backup.

Do not claim that all February recording sources were in 1B144/145. Obtain the CART submission manifest, source-item-to-submission table, and 1B146 logs.

---

## 6. The “all media reviewed” chronology needs three separate tracks

EFTA00172473 says the FBI timeline recorded a 21 March review of all ELSUR (1D) material. The same overview later states:
- IMD did not review audio/video;
- IMD's role was limited to extracting files from 1A media and delivering copies to New York;
- IMD did not process, scan, redact or review 1D/ELSUR, which was managed by OTD;
- OTD/C-20 received 1D material through DCAP and reported on 1 April;
- a 19 May email then asked New York whether it had reviewed seven videos and five audio files in 1D/ELSUR.

These statements are not automatically contradictory because they concern different units, roles and dates. But the repository should keep three tracks separate:

### 6.1 1A non-evidentiary media

IMD extracted files and delivered them to New York for review. IMD expressly says it did not itself review any audio or video. The 46 CD09 audio files that could not be opened on 8 May are part of this 1A stream, not the 1D/ELSUR stream.

### 6.2 1D / ELSUR

OTD manages ELSUR. The 25 March receipt lists four CDs of 1D evidence: 1D1–1D6 for 50D and 1D1 for 31E. The 19 May question concerns seven videos and five audio files in 1D/ELSUR, and the attachment “Epstein Digital Inventory.pdf” remains missing. The response to that question is not located.

### 6.3 1B digital evidence

1B136 is a responsive derivative; 1B144/145 are backup images not substantively reviewed; 1B146 is CART processing logs. These are not interchangeable with the 1A or 1D sets.

**Required reconciliation:** one table with case, evidence item, source device, submission ID, file type/count, custodian, extraction date, review unit, review date, legal scope, result and destination.

---

## 7. The 31E 1B inventory question is not fully answered

The 19 May request asks whether a 1B inventory exists for 31E-MM-108062. The April FBI Q&A says IMD's 1B table showed only two cases because OTD had only been involved with 50D and 90A; IMD had no visibility into other 1B cases, and CID deferred to New York as case owner.

The evidence transfer receipt EFTA00161465 separately confirms that a CD of photographs of 1B evidence for both 50D and 31E was delivered on 25 March. That proves some 31E 1B evidence was photographed; it does not prove a complete 31E inventory existed in the table.

A partial explanation is that 31E and 72 items were migrated/split into 50D under new item numbers, including Miami 31E 1B1 being split into New York 1B127–1B132. The full old-to-new item crosswalk is still required.

**Do not say 31E had no 1B evidence.** The record instead shows the inventory was fragmented across case ownership, migration and OTD/IMD visibility.

---

## 8. The 2025 collection assurance has a defined search perimeter

EFTA00172473's executive summary says FBI New York provided all material in the Epstein investigation and that IMD/CID/NY checked inventory completeness. Its methods section, however, describes:
- six identified Epstein-related case files: 50D, 72, 31E, 90A, 90C and 9A;
- two main Transparency Project focus files: 50D and 31E;
- Sentinel and Guardian searches;
- CRS indices and subfiles for the six identified case files;
- a subject-term search for “Jeffrey Epstein” in Sentinel, ACS and Pre-UCFN manual index cards;
- offices of origin correlated to the initial case files;
- physical searches of the C-20 squad area, workspaces and drives;
- contact with Miami/Palm Beach, OTD, SDNY and SDFL.

This is a documented collection methodology, not proof that every FBI office, every related investigation, every alias, every associate's file or every record with a tangential Epstein reference was exhaustively searched.

The overview also lists four Sentinel case discs from C-19, including 282B-NY-3156749, a civil-rights case in which Epstein is referenced, while the six-case summary lists 90C and 9A but not 282B. The timeline has a separate “282A” reference. The discrepancy between 282A and 282B and the reason the additional 282B disc sits outside the six-case list require a case-number crosswalk.

### 8.1 High-value missing inventory artifacts

- 4 March exported list of all Epstein evidence / 1A / 1C items;
- 7 March evidence summary across cases;
- 12 March redacted and unredacted indices for all six cases;
- 24 March Sentinel final discrepancy results;
- full old/new serial crosswalk and any missing-serial resolution log;
- complete “List of Absent Items” delivered to ODAG on 25 March;
- the native 3/25 redaction and evidence manifests.

These records would test the “all material” assurance more directly than another general statement about completeness.

---

## 9. The 25 March FD-597 has two especially important missing attachments

EFTA00161465 confirms 16 transfer entries to ODAG, including:
- two Samsung drives with 1A media, labelled as containing possible CSAM;
- four CDs of 1D evidence for 50D and 31E;
- one CD of photographs of 1B evidence for 50D and 31E;
- a memorandum for the Attorney General and Deputy Attorney General;
- a “List of Absent Items”.

The last two are not incidental. The memorandum could document the AG/DAG briefing, project scope and evidence exceptions. The “List of Absent Items” could identify known gaps at the point of transfer.

Neither should be treated as a list of proven missing evidence until its contents are recovered and interpreted. They are, however, among the highest-priority missing primary records.

---

## 10. Numerical and date discrepancies to preserve, not smooth over

| Issue | Public-record figures | Correct handling |
|---|---|---|
| 1B136 file total | 33,985 on 28 March; 34,203 on 31 March | 218-file increase unexplained |
| 1B136 size | 85 GB derivative from a 2 TB portable drive | Not the full source image or tape volume |
| 1B144/145 | 8 TB and 2.5 TB dashboard labels; 12.5 TB nominal five-tape capacity | Need per-tape restore logs and byte-level explanation |
| 1B144/145 review | 0% on 31 March; April 15 says not reviewed | Restoration is not substantive review |
| 1B146 | 347 files, 100% reviewed by 18 March | Obtain native logs and reviewer record |
| 1A media | 170 videos in IMD inventory versus Patel's “approximately 31K videos” wording; 952 GB / 2.59m files also reported | Reconcile units, case scope, file types and exact email page image |
| 1A audio | 46 CD09 audio files could not be opened in May | Separate technical exception; do not merge with 1D |
| 1D/ELSUR | 21 March “review all ELSUR” timeline; 19 May asks about seven videos/five audio | Identify which unit reviewed what and when |
| 1D inventory | Four CDs, 1D1–1D6 for 50D and 1D1 for 31E | Distinguish physical items from underlying media files |
| Case numbering | 282A / 282B; six-case list vs four-disc C-19 delivery | Obtain authoritative case crosswalk |
| 1B71 seizure date | February email says 6 July 2018, while Epstein's arrest was 6 July 2019 | Preserve as likely year error pending item record |

---

## 11. Director-level knowledge: separate access, transmission and personal review

The repository establishes several different levels of Patel involvement:
- 19 March: Patel was added to DCAP access for 1B136;
- 20 March: Patel participated in a call where FBI NY was asked about seized videos;
- 15 April: Patel emailed the 1B136 workbook to Blanche and Bove, copying Bongino;
- 26 June–5 July: Patel participated in drafting/approval communications for the DOJ/FBI public statement;
- 3–4 July: the Director and Deputy Director had access to a SharePoint photo repository;
- 24 July: Patel received the 31E and 50D flagged-item lists;
- 7 August: a “Prominent Names” presentation was reportedly transmitted to Patel, with exact version and direct receipt requiring attachment verification;
- 2026: Wyden directly addressed Patel with a demand for Epstein-related FD-302s.

These are not interchangeable. DCAP access does not prove he opened a file; receiving a workbook does not prove he reviewed every underlying record; access to a photo share does not prove he selected each public image; and a deck with names does not make those names suspects.

A final Patel responsibility matrix should record for each event: **sender, recipient, date/time, exact attachment/version, access log, decision requested, response, decision owner and implementation record.**

---

## 12. New retrieval priorities — ranked by expected evidentiary value

### Tier 1 — obtain first

1. **1B146 native CART logs and FTK reports (347 files):** complete source-to-derivative reconstruction, examiner identities, tool versions, failed/omitted files and the origin of 1B136.
2. **Formal ODAG authorization after the 4 March request:** what processing was authorized for 1B136/144/145/146 and under what conditions.
3. **1B144/145 Arcserve catalogues and per-tape restore manifests:** submission IDs 215974/219407, source-item lists, file counts, byte sizes, hashes and restore logs.
4. **The 25 March “List of Absent Items”:** identify every item listed, the reason it was absent, responsible custodian and later disposition.
5. **The native 24 March Sentinel final discrepancy results:** determine what serial/document gaps were detected and how each was resolved.
6. **The 3/4, 3/7 and 3/12 master evidence indices:** establish the actual six-case search perimeter and the serial-level crosswalk.
7. **The 31E/72 old-to-new 1B migration crosswalk:** resolve the apparent absence of separate 31E 1B inventory entries.

### Tier 2 — review and disclosure reconciliation

8. Native 1B136 review workbook and audit log, including the 218-file denominator increase and reviewer roster changes.
9. “Epstein Digital Inventory.pdf” and the response to the 19 May 1D/ELSUR questions.
10. The full 1D manifests and OTD/C-20 review logs for the seven videos and five audio files.
11. 1A CD09 original discs, Teleporter manifest, hashes and CART read-failure ticket for the 46 unreadable audio files.
12. The exact 1A native file/video inventory that reconciles 170 videos, 31K wording, 952 GB and 2.59m files.
13. The native 1B evidence-photo CD from FD-597 entry 14 and the April 30 photo packages, with hashes and item-level mapping.

### Tier 3 — executive decision and external oversight

14. The Bondi-directed 14-day report, distinct from Patel's March 17 serial/page transmittal memo.
15. Patel's Director's Office access logs for DCAP and the SharePoint photo repositories.
16. The native July 22 unredacted case-index workbook, August 6 victim-description spreadsheet and both August 7 PowerPoint versions.
17. The complete INSD outcome for the 21 March potential unauthorized-disclosure referral.
18. The full NARA UD-2025-0040 file and C-20 shared-drive manifest/access logs.
19. The Director's Office routing/response to Wyden's September 30, 2026 FD-302 demand.
20. The underlying banker FD-302 and any related bank-employee interviews, without assuming the banker is Paul Morris absent primary linkage.

---

## Conclusion

The strongest Patel-specific conclusion remains institutional and documentary: Patel had direct access to the 1B136 review platform, participated in an operational video briefing, transmitted the final 1B136 workbook to DOJ leadership, and was involved in the 2025 public-statement and disclosure workflow. The evidence does not show that he personally watched every file, directed every technical decision, or knowingly concealed a specific item.

The biggest overlooked opportunity is 1B146. Its 347 reviewed CART logs may allow the investigation to move beyond broad descriptions and reconstruct exactly which source devices were imaged, how the 85 GB derivative was created, and what the 1B144/145 backups actually contain. The next most important missing items are the 25 March absent-items list, the 24 March Sentinel discrepancy results, and the formal ODAG approval for processing the 1B evidence.

The project should now prioritize a **source-item → CART submission → forensic image → derivative output → review decision → DOJ transfer → public-release** crosswalk. Until that is built, claims of complete review or missing evidence should remain tightly scoped.


## 13. Later FBI Vault Parts 12–16 add missing records and correct several audit priorities

The full FBI Vault collection now includes Parts 12–16. Their records materially extend this audit:
- Part 15 contains 10–11 March tasking/status emails, including Director's Office-level instruction to begin work, 1B145 at about 93% restored, 1B144 at about 6 TB in process, 1B146 complete, and 1B136 awaiting policy confirmation before upload.
- Part 15 identifies two missing native workbooks: “Epstein Videos.xlsx” and “Epstein Digital Evidence.xlsx”.
- Part 12 contains the victim/family identifier-list consolidation trail. The lists are privacy controls, not suspect lists; no names or identifying data are reproduced.
- Part 13 states the March 22 total was 116,792 pages across six cases after victim-name-only redactions, then broader witness/law-enforcement/AUSA/grand-jury redaction scope was applied to 50D and 31E. It lists a separate 84,246-page, two-case March 25 delivery.
- Part 13 confirms Sentinel final discrepancy results were provided to DOJ on 24 March. The underlying result set is still absent from the repository, but DOJ receipt is established.
- Part 13 shows Patel received the 15 April video summary, including the 1B53 MCC camera status (147 cameras / 8.08 TB; SHU cameras said not active), and asked for daily updates.
- Part 13 adds Patel's July 3–5 statement/photo sign-off messages and a December 2025 congressional-letter acknowledgment.
- Part 13 also documents late-December 2025 Everlaw ingestion of two FBI 1A media drives and a separate unresolved 1B item-count question.
- Part 14 contains the January 4 2026 EFTA first-level review protocol. Its privilege instructions predate the December 17 2026 EFTA II amendment and need post-enactment reconciliation.

See [Kash Patel — FBI Vault Parts 12–16: new records audit and cross-document findings](Kash-Patel-FBI-Vault-Parts-12-to-16-New-Records-Audit-2026-12-19.md).


## 14. March 2025 inventory and Sentinel records add further corrections

The March 22 IMD email reports 23,378 pages for 50D and 78,301 for 31E (101,679 combined), with grand-jury subfiles in both. Compared with the 116,792-page six-case figure in Part 13, the mathematical residual is 15,113 pages across the other four case files if the dates/counting rules match. This is a reconciliation target, not a missing-page finding.

The March 21–23 inventory estimates 1,561,351 then 1,710,883 labor hours to redact all inventoried media. On March 23, OTD's 1B extraction/inventory count moved from 11/78 to 37/78; the March 21 email said only 14% of 1B media had been reconstituted. These are estimates and technical-processing counts, not actual labor or substantive review.

A March 19 email separately identifies 90A-NY-3151227 / 1B55 as an approximately 8-TB item not yet processed. This is distinct from 50D-NY-3027571 / 1B55, the white iPhone 5. Always use case-qualified item numbers.

EFTA01649074 records 50D serials 407/411 absent from Sentinel, 1A238 and 1A258 as physical-only, and the 31E 1A47 corporate-record locator issue. These do not prove destruction. EFTA02730468 adds the 2025 “complete scrub” of Epstein-associated records outside the 50D case file, including 1996/2016 FD-71s and 2019 operations-order attachments. The 2016 FD-71 candidate is EFTA01683870, but the exact attachment match is not hash-verified; its Sentinel query returning 31E-HQ-C1461253 does not prove that all named people were subjects of the 2007 case.

See [Kash Patel — March 2025 six-case inventory, processing estimates and Sentinel discrepancies](Kash-Patel-March-2025-Six-Case-Inventory-Processing-Estimate-and-Sentinel-Discrepancies-2026-12-19.md).


## 15. 90A MCC-video custody creates a new high-priority crosswalk

The 90A death-investigation case has three separately numbered MCC-video items:
- 90A-NY-3151227 / 1B53: 8.08 TB of footage from 147 cameras, reviewed by 15 April 2025; the FBI summary says SHU cameras were not active at the relevant time.
- 90A-NY-3151227 / 1B55: about 8 TB, not yet processed in the 19 March email; its later status is not identified in the 15 April review summary.
- 90A-NY-3151227 / 1B60: two LTO-6 tapes holding the archive of MCC video images and CART work product under Submission ID 112048; an August 2024 AUSA concurrence authorized destruction, but EFTA00132207 is not proof the destruction was carried out.

These items may be source, duplicate, archive or derivative copies of related footage, but that relationship is unproved. Obtain the full 90A item register, CART Submission 112048 manifest, hashes, 1B55 final status, 1B60 destruction certificate and proof of any retained source/duplicate. Also compare the July 18 2025 OIG-to-FBI CD-R transfer EFTA00141684, labelled “Footage from MCC DVR”.

The serials 1B53, 1B55 and 1B60 are reused across case files: in 50D they refer to an Apple desktop, a white iPhone 5 and an 80-GB Seagate drive respectively. Never cite a 1B number without its case ID.

See [March 2025 six-case inventory, processing estimates and Sentinel discrepancies](Kash-Patel-March-2025-Six-Case-Inventory-Processing-Estimate-and-Sentinel-Discrepancies-2026-12-19.md).


## 16. July 18 2025 email identifies a continuous USAFx version and a public-release QC gap

EFTA00163706–00163707, addressed to the FBI Director's Office, says the original FBI “UK” upload of MCC video had no missing minutes. It says OIG and SDNY received a hard-drive copy around late 2019/early 2020; after OIG closed its investigation following the June 2023 report to Congress, OIG returned evidence to FBI New York. It further says all Epstein evidence was then at WFO Evidence Control under an HQ request earlier in 2025.

The second page says an OIG case agent later uploaded a video to USAFx; FBI New York downloaded it and reported that it showed no missing minutes on the night Epstein died. The same email says New York did not know the video was being prepared for public release, was not given a quality-control opportunity, and had not asked OTD to strip metadata. It attributes gaps in the public derivative to enhancement/reformatting, but the source files and hashes are absent.

This is not proof of intentional deletion. It is a testable provenance gap: UK source → OIG/SDNY copy → OIG return → USAFx upload → FBI NY download → OTD public-release derivative. Obtain all versions, hashes, timecode/frame counts, camera channels, transfer receipts, OTD conversion logs and the public-release manifest. Also reconcile the 90A 1B53/1B55/1B60 and CART 112048 chain.

The header identifies the recipient only as the Director's Office; do not state Patel personally read it without an access/receipt record.

See [July 18, 2025 FBI New York MCC video summary — continuous USAFx copy, OIG custody and public-release quality control](Kash-Patel-July-18-2025-MCC-Video-Continuous-USAFx-Copy-and-Public-Release-Integrity-2026-12-19.md).


## 17. OIG-to-FBI, OIG-to-BOP and USAFx transfers add separate custody layers

The 90A 1A/1C evidence report EFTA01730634 page 84 records 1A99 / serial 205 (31 May 2024), a submission of CART derivative evidence NYC033797 for CART Submission ID 112048, and 1A100 / serial 207 (25 June 2024), an FD-1004 chain-of-custody record for 1B60.

Additional transfer records:
- EFTA00035798 (17 October 2024): OIG disposition to FBI, including 18 drives described as DVR1 system-clone data, plus other cloned-drive folders/material.
- EFTA00141682–00141683 (19 December 2024): OIG disposition to BOP investigative staff, listing MCC NiceVision drives and related records. This is a separate transfer and should not be assumed to be the same 18 drives.
- EFTA00141684 (18 July 2025): OIG CD-R transfer to FBI labelled “Footage from MCC DVR”.
- EFTA00163706–00163707 (18 July 2025): FBI NY says OIG later uploaded a continuous video to USAFx and NY downloaded it.

These are multiple evidence classes and handoffs, not one simple chain. The 18-drive counts in separate memoranda are not necessarily the same physical drives. Match serials, hashes, recipients, source items and destination receipts. The 1B60 destruction authorization must be reconciled against its FD-1004, any actual destruction certificate, and the later WFO inventory.


## 18. The original 11 March AUSA email is located; its attachment is the missing item

The original SDNY/FBI email chain is EFTA01649081. It records a Director-originated request on 11 March 2025 asking whether videos contained images of individuals who should be considered for prosecution, and a follow-up question about child sexual abuse material. The consolidated request was forwarded at 4:36 p.m. The SDNY response is the source quoted in EFTA00164742.

The 24 March forwarding references a specific missing attachment: **Responsive_Materials_Index_for_AY_2021.01.11.xlsx**. This corrects the earlier assumption that the original AUSA email itself had not been found. The original email is found; the index workbook is not.

Retrieve the native workbook, item counts, Protective Order designations, iPhone/six-iPad supplementary records and exact review cut-off. The March 11 AUSA review and March 20 statement that the 50D digital-media review was still ongoing must be reconciled by data set and legal scope, not treated as contradictory without the underlying inventory.



## 19. Redaction policy, 5.7-TB question and the 1A audio exception must be reconciled together

Three separate issues intersect in the March–May 2025 review:

### 19.1 21 March WSJ inquiry and INSD referral

FBI Vault Part 06 records a 21 March Wall Street Journal inquiry reporting, on the basis of unnamed sources, that initial instructions were to redact only victim names/direct identifiers while leaving other third-party names and context visible. It also reported 12-hour shifts and attributed pressure to Patel. FBI OPA referred the inquiry internally for potential unauthorized-disclosure review. The outcome of that INSD referral is still missing.

The 22 March DOJ instruction expanded redactions beyond victim names to include witnesses, law enforcement and AUSAs, with the broader project limited to 50D and 31E. The timing is important but does not prove the WSJ inquiry caused the change or that its account exactly matched the written instructions.

### 19.2 The unidentified 5.7 TB

The 26 March OGC exchange asks what the 5.7-TB figure refers to. FBI New York says it does not know. It must remain separate from:
- 1B144 (~8 TB restored) and 1B145 (~2.5 TB);
- 1B53 (90A MCC video, 8.08 TB);
- the 90A 1B55 (~8 TB item);
- the 1A media output (two Samsung drives, approximately 952 GB).

No source-item manifest currently ties the 5.7-TB figure to any of these. Retrieve the original question, response, attachment, storage-unit description and source-to-CART mapping.

### 19.3 1A video-count and audio-readability mismatch

The April 6 IMD inventory says 170 videos across six cases (159 from 50D/31E). Patel's 15 April email text says approximately 31,000 videos. The same 1A output is described elsewhere as two Samsung drives, approximately 952 GB and 2.59 million files. On 8 May, 46 audio files on CD09 could not be opened.

These are not safely comparable until units and scope are defined. “Video files”, “all files”, “evidence items”, “clips”, “audio files” and “pages” must not be interchanged. The 46 unreadable audio files also require reconciliation with the 15 April “no outstanding reviews” statement and the exact set of 1A files that had actually been sent to DOJ versus HQ.

### Retrieval priorities

1. Complete INSD outcome for the 21 March potential unauthorized-disclosure referral.
2. Written 21 March redaction instructions and 22 March scope-change directive.
3. Native 1A Inventory Summary, Video_Audio_Count workbook and both Samsung-drive manifests.
4. Original 15 April email page image and the exact “31K videos” wording.
5. CD09 original disc, 46-file manifest, read-error logs and later recovery attempts.
6. Exact 5.7-TB source record, device/item ID, file system, CART submission and later status.


## 20. Victim-list count and media-delivery counts have small but important version differences

The March 22 overview EFTA00172473 reports **1,114** names in the victim/family redaction list. A separate FBI Vault Part 13 version reports **1,115**. Both descriptions include victims and family members. This is a one-entry version-control discrepancy, not proof of two different victim counts; neither number should be described as a count of distinct victims without the native workbook and version history.

A second count issue concerns media:
- the two 1A Media Out Samsung drives are described as 906 GB and 46 GB, totalling 952 GB, 2,594,543 files and 27,371 folders;
- the 25 March FD-597 includes two Samsung drives for 1A media, two separate generic thumb drives, two classified CDs, four 1D CDs, and one 1B photo CD;
- the FBI overview separately reports **four thumb drives** with DOJ redaction processing for 50D and 31E, delivered to BD and CID SC.

Do not assume the four redaction thumb drives are the same as the two Samsung 1A drives or the two generic thumb drives in the FD-597. Obtain drive serials, hashes, recipients, receipts and file manifests for every delivery.


## 21. Patel's 17 March DOJ memo explicitly warned that its redactions were not safe for public release

The March 17 memorandum from Director Patel to the AG/DAG says the first tranche comprised 240 serials / 851 pages and that the FBI applied only limited FOIA-style redactions. It expressly says:
- Privacy Act-protected information was not redacted;
- third-party names, state/local law-enforcement names, witness names and potentially executive-branch privileged material remained visible;
- the “see-through” version was **not suitable for public dissemination**;
- DOJ was asked to coordinate with FBI before any public disclosure.

This is a critical scope distinction. It documents a deliberately limited **internal DOJ-facing** version, not a safe public-release version. The later 22 March redaction expansion and 25 March final processing must be compared to this first tranche. Do not claim the March 17 version was publicly released solely because it was sent to DOJ.

The same production records a 24 March overnight QC push: 1,764 of 1,839 products (96%) complete, with 74 reported remaining; the arithmetic leaves 75, so even that status count needs its underlying product tracker. The 25 March “Final Files” email names two missing native workbooks:
- Case 50D_31E file inventory 3.25.25.xlsx
- DOJ Document_Flag_List_Final 3.25.25.xlsx

The 25 March DOJ contents list also has 11 entries, which is not identical to the separate 16-entry FD-597 receipt or the eight-item March 25 list in Part 13. Reconcile all three manifests by recipient, media serial, timestamp, hash and attachment.

Sources: [FBI processing production, Patel memo and 24–25 March transfer chain](https://documents2.theblackvault.com/documents/epstein/EpsteinReview1-15.pdf#page=183), especially FBI(25-cv-4270)-213–230.


## 22. 1B145's restoration percentage moves backwards before rising again

The new Part 15 March 11 status says 1B145 was approximately **93% restored**. EFTA01649036 on 16 March says **82% restored**. The March 31 dashboard says **83% restored** and 0% substantively reviewed.

This is not proof that data was lost or that restoration regressed. The denominator, unit of measure or estimate may have changed. But the sequence 93% → 82% → 83% needs the native restoration logs, total tape/file counts, bytes restored, failed-file counts and the exact definition of “percent restored”. Also obtain the policy-confirmation email that allowed 1B136 to move from “upload pending” on 11 March to available for review by 16 March.


## 23. DOJ's statutory officials/PEPs list includes Patel, with an explicit no-implication caveat

The DOJ's 14 February 2026 Section 3 Report to Congress includes Kash Patel in its list of government officials and politically exposed persons named or referenced in the released materials. The Department expressly says this means only that a name appears at least once; some people had direct contact, while others are mentioned only incidentally, including in press reporting unrelated on its face. It says omissions may result from review volume/speed and law-enforcement-sensitive names are excluded.

This is not a suspect list and does not imply wrongdoing or investigative subject status. It is a statutory name index without document-level context. The January 2026 review protocol's Notes-field instruction appears to be the operational basis for this list.

The same DOJ report/related January 30 letter records about 200,000 pages redacted or withheld under deliberative-process, work-product and attorney-client privileges. EFTA II, enacted 17 December 2026, expressly bars common-law privileges as withholding grounds except where the Act permits. The post-enactment question is what DOJ has done with that 200,000-page universe and what revised guidance now governs; do not assume a violation before the new process or any court ruling is known.

Sources: [DOJ Section 3 Report](https://www.justice.gov/opa/media/1434856/dl?inline=), [Federal Register Notice](https://www.govinfo.gov/content/pkg/FR-2026-08-27/html/2026-17533.htm), [January 30, 2026 DOJ letter](https://www.justice.gov/opa/media/1426091/dl?inline=).
