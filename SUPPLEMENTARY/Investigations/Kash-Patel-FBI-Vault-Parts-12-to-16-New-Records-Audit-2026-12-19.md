# Kash Patel — FBI Vault Parts 12–16: new records audit and cross-document findings

**Audit date:** 19 December 2026  
**Sources:** FBI Vault “Records regarding the review of the Investigative Holdings related to Jeffrey Epstein”, Parts 12–16. This supplements the earlier Dataset 8–10 / Part 02–06 analysis.

**Evidence labels:** FACT = released record; ATTRIBUTED ASSESSMENT = agency statement; OPEN = unresolved; INFERENCE = cross-document reading. Victim names, family names, phone numbers and identifying details are intentionally not reproduced. The victim-identification spreadsheets are not suspect lists.

## Why these later Vault parts matter

The repository's earlier chronology did not yet integrate FBI Vault Parts 12–16. Those parts include new contemporaneous March–April 2025 evidence and redaction records, later July 2025 Patel correspondence, a December 2025 congressional-letter approval chain, and January 2026 DOJ review instructions.

Primary collection:
- [FBI Vault — full “Records regarding the review…” collection](https://vault.fbi.gov/records-regarding-the-review-of-the-investigative-holdings-related-to-jeffrey-epstein/)
- [Part 12](https://vault.fbi.gov/records-regarding-the-review-of-the-investigative-holdings-related-to-jeffrey-epstein/records-regarding-the-review-of-the-investigative-holdings-related-to-jeffrey-epstein-part-12/view)
- [Part 13](https://vault.fbi.gov/records-regarding-the-review-of-the-investigative-holdings-related-to-jeffrey-epstein/records-regarding-the-review-of-the-investigative-holdings-related-to-jeffrey-epstein-part-13/view)
- [Part 14](https://vault.fbi.gov/records-regarding-the-review-of-the-investigative-holdings-related-to-jeffrey-epstein/records-regarding-the-review-of-the-investigative-holdings-related-to-jeffrey-epstein-part-14/view)
- [Part 15](https://vault.fbi.gov/records-regarding-the-review-of-the-investigative-holdings-related-to-jeffrey-epstein/records-regarding-the-review-of-the-investigative-holdings-related-to-jeffrey-epstein-part-15/view)
- [Part 16](https://vault.fbi.gov/records-regarding-the-review-of-the-investigative-holdings-related-to-jeffrey-epstein/records-regarding-the-review-of-the-investigative-holdings-related-to-jeffrey-epstein-part-16/view)

---

## 1. Part 15 — March 10–11 Director's Office tasking and evidence movement

Part 15 includes a contemporaneous March 10 email chain. One message says the Director's Office wanted the team to start moving that day. The chain describes a broad effort to move evidence, including digital evidence and backup tapes, to IMD for redaction work and to have CART decompress the 1B materials.

The same chain describes:
- physical evidence being moved to IMD for photography/inventory;
- approximately 150 boxes being part of the evidence-photography effort;
- four 1B items being sent to WFO CART for decompression/restoration;
- work to begin redactions in Sentinel;
- OTD handling additional media from boxes.

**Important attribution limit:** “Director's Office” is an office-level reference. It does not by itself prove Patel personally issued the tasking or approved each technical operation.

### 1.1 March 11 technical status

A March 11 FBI response to DOJ's questions states:
- 1B145 was approximately 93% restored;
- 1B144 had approximately 6 TB in process;
- 1B146 was complete;
- 1B136 contained sensitive/“obscene” material and would be uploaded after policy confirmation.

This is a new contemporaneous status snapshot. It predates the March 16 and March 31 dashboards and should be reconciled with them rather than overwritten by later figures.

| Date/source | 1B136 | 1B144 | 1B145 | 1B146 |
|---|---|---|---|---|
| 11 Mar, Part 15 | Sensitive material; upload pending policy confirmation | ~6 TB in process | ~93% restored | Complete |
| 16 Mar, EFTA01649036 | Ready/available for substantive review to begin next day | ~8 TB, mostly non-human-readable | 82% restored | Ready for review |
| 31 Mar, EFTA01657136 | 34,203/34,203 reviewed | Restoration complete; 0% reviewed | 83% restored; 0% reviewed | 347/347 reviewed |

These statuses may reflect different measurement points and technical stages. They do not support treating “complete” as synonymous with substantive review.

### 1.2 Early redaction purpose needs to be split into two stages

The March 10 email refers to redaction for public release. The March 11 response describes an approach that did not apply all FOIA exemptions and instead used a limited subset similar to criminal discovery, to maximize transparency to DOJ. That suggests at least two different intended audiences/stages:
1. a broad internal DOJ review/transfer with limited redactions; and
2. a later public-release process requiring a different legal and privacy review.

The native March 10–11 emails, their attachments and the final processing guide should be compared before claiming the same redaction standard applied to both stages.

---

## 2. Part 15 — two missing inventories may be key source documents

The March 11 response identifies attachments named:
- **Epstein Videos.xlsx**
- **Epstein Digital Evidence.xlsx**

They are described as a list/description of electronic evidence seized in 50D and a video inventory/summary. They are not reproduced as native workbooks in the public email chain reviewed here.

These are high-value recovery targets because they may supply:
- the full video list, source item and date ranges;
- the full digital-evidence item list;
- 1B item numbers and source device identifiers;
- crosswalks to the 1B136, 1B144/145 and 1B146 processing work;
- which material was considered responsive or sensitive.

Do not assume these are identical to later 1B136 review workbooks or the July/August case-index workbook. Compare filenames, sheet names, timestamps, metadata, serials and hashes.

---

## 3. Part 12 — victim-identification lists and the actual scope of privacy redaction

Part 12 includes March 18–20 emails about consolidating victim-identification material. The records describe source lists drawn from SDNY witness lists, victim and family-member lists, Sentinel exports, VNS, CACHTU, IMD review lists and other investigative materials. They refer to combined/deduplicated spreadsheets, including a file named “Epstein Vic Identifiers-Final-Combined-DeDuped.xlsx”.

The list was described as containing victims and family members. Family-member identities were included because disclosure could identify victims. A later FBI overview states the total victim list was 1,115 names, including victim families.

**Critical caution:** this is a privacy/redaction control list, not a list of alleged perpetrators, suspects, associates under investigation, or people accused of wrongdoing. The source spreadsheets contain highly sensitive victim/family identifiers and must not be reproduced or mined as a public names list.

### Recovery tasks
1. Obtain the native combined/deduplicated workbook under protected handling.
2. Preserve its original metadata and version history.
3. Determine the number of source lists, unique entries, duplicate entries, and additions by date.
4. Identify the exact list version used by each redaction team and each production batch.
5. Compare the list to the 1,115-name total in the March 22 overview without exposing names.
6. Establish whether later changes, corrections or new victim identifications were propagated into all earlier review batches.

---

## 4. Part 13 — 22 March change in redaction scope and six-case production

The March 22 FBI overview in Part 13 states that:
- victim-name-only redactions were initially applied across all six identified case files;
- the total delivered at that point was 116,792 pages;
- a new DOJ ODAG direction expanded redactions beyond victim names for the 50D (SDNY) and 31E (SDFL) cases to include witnesses, law enforcement, AUSAs and grand-jury subfiles;
- grand-jury subfiles were excluded from the redaction project under DOJ's scope direction, while grand-jury material appearing elsewhere in the investigative case was to be redacted in accordance with the guidance;
- the FBI distributed the Transparency Project Processing Guide to participating personnel on March 23.

This is an important scope transition. The six-case collection and the later public-redaction project were not coextensive: the new broader redaction rules were expressly limited to 50D and 31E.

### 4.1 The 116,792 and 84,246 page totals are not directly comparable

The March 22 overview reports 116,792 pages delivered across six cases after victim-name-only redaction. The March 25 ODAG delivery list separately reports 84,246 pages on two thumb drives containing redaction processing for 50D and 31E.

The totals cover different dates/scopes and should not be subtracted as if 32,546 pages were missing. The correct task is to obtain the case-by-case page-count workbook and the March 25 final-page-count attachment.

### 4.2 The March 25 delivery has two different inventories to reconcile

Part 13 lists an eight-item March 25 ODAG delivery:
1. inventory sheets/page counts and red lines for classified material (two copies);
2. classified material;
3. final redaction page count;
4. project sample;
5. two thumb drives with DOJ redaction processing for 50D and 31E (84,246 pages);
6. 31E flagged items;
7. 50D flagged items;
8. Adobe Redactions Guide.

The separate FD-597 receipt EFTA00161465 records 16 transfer entries, including a memorandum for the AG/DAG, a “List of Absent Items”, 1A/1D/1B media, photo CDs and other material.

These may be separate transfers, different levels of inventory, or overlapping descriptions. Do not merge them without comparing the actual receipt IDs, recipient, transfer time, media serials and attachments.

### 4.3 24 March Sentinel discrepancy results — correction to the earlier gap description

The Part 13 overview says the Sentinel final discrepancy results were provided to DOJ on 24 March. It describes WFO as adding serials to New York's case file that mentioned Epstein but were not germane to the investigation.

Therefore, the gap is not whether DOJ received any results; the overview says it did. The unresolved issue is that the underlying results, serial list, rationale and disposition are not yet reconciled in the repository.

---

## 5. Part 13 — Patel's 15 April email also included the MCC 1B53 camera summary

The 15 April exchange reproduced in Part 13 shows FBI infrastructure leadership sent Patel the current Epstein video summary and the 1B136 review workbook. Patel replied asking to be kept updated daily and inviting updated documents.

The attached/forwarded summary says:
- 1B136 contained responsive data obtained from more than 12,000 evidence items seized through sealed warrants;
- New York was reviewing media content from the 1A case file and expected to provide a similar overview, with the total described as approximately 31,000 videos;
- MCC item 1B53 contained 8.08 TB of footage from 147 cameras;
- the cameras were positioned throughout the prison, but the cameras in the Special Housing Unit where Epstein was housed were not active at the relevant time;
- the summary says there were no outstanding reviews.

This is direct evidence that Patel received a summary of the MCC video situation, not evidence that he personally watched the footage. The camera statement is an FBI summary, not an independent technical inspection of every camera or a complete explanation of the recording system.

**New follow-up:** obtain the native 1B53 inventory, camera map, system logs, retention/overwrite records, maintenance/outage records, exact recording periods, and the full source of the “147 cameras / 8.08 TB” figure. Compare with BOP OIG and MCC incident records.

---

## 6. Part 13 — July 3–5 Patel sign-off chain

Part 13 supplies additional direct messages in the July joint-statement chain:
- on 3 July, Patel told Bongino the document was ready to go to Taylor once the DOJ-hosted link was generated;
- later that day, Patel wrote “We solved it”;
- on 4 July, Patel wrote “Good to go from our end. Thank you” in the photo-release chain;
- on 5 July, the final draft was circulated under both DOJ and FBI letterhead.

These messages strengthen the existing chronology of Patel's involvement in finalizing the public statement and photo-release communications. They do not establish that he selected every photo, personally reviewed every underlying file, or made every legal redaction decision.

---

## 7. Part 15 — December 18, 2025 letter-to-Congress approval

A later email chain in Part 15 shows a draft DOJ letter to Congress about the next day's file release was sent to FBI Director Patel on 18 December 2025 for edits by 10 a.m. the next day. FBI OGC said it had no substantive edits; Patel replied “Good thank you.”

This is a separate later oversight event from the July 2025 joint statement. It documents Patel's receipt of and acknowledgment of a draft congressional communication. It does not establish the contents of the final signed letter or that Patel authored its substantive legal positions.

**Needed:** final signed letter, exact attachment/version, recipient list, any edits made after Patel's response, and the 19 December 2025 release record.

---

## 8. Part 13 — late-December 2025 Everlaw ingestion and file-path metadata

The final pages of Part 13 contain a 23 December 2025 DOJ email chain about two FBI hard drives containing the 1A media output. One drive was described as approximately 1 TB; DOJ was importing the material directly into Everlaw, with an estimated load still in progress. DOJ asked for a FileTree index of the hard-drive material, described in the email as approximately two million documents.

The chain also says:
- DOJ OCIO did not modify metadata;
- for some SDNY documents, staff had to manually recreate file paths where drag-and-drop into OneDrive did not preserve the path;
- file paths were retained on upload to Everlaw;
- DOJ staff had previously developed a script to remove metadata from files before posting to the Epstein Library.

This creates a valuable chain-of-custody and deduplication question: which original path, file metadata and source identifier survived each transfer, and what was intentionally removed before public posting?

A separate question in the same chain asks for an expected item count for 1B materials. This indicates that the 1B count remained a live issue in December 2025. The two 1A media hard drives must not be confused with the separate 1B item-count request.

### Recovery tasks
1. Obtain the native FileTree index for both 1A hard drives.
2. Obtain the Everlaw ingestion log and source-to-Everlaw mapping.
3. Identify whether the two drives contain duplicate or overlapping files.
4. Preserve the original paths, source IDs, timestamps, hashes and transformation history.
5. Obtain the response to the question whether FBI redacted the materials before transfer.
6. Locate the 1B item-count answer and underlying item-level inventory.

---

## 9. Part 14 — DOJ's 4 January 2026 EFTA First-Level Review Protocol

Part 14 contains a DOJ memorandum dated 4 January 2026 titled **“Attorney Review Protocol for Epstein Files.”** It sets a first-level responsiveness and redaction framework under the original EFTA.

The protocol lists nine responsive topics, including:
- Epstein and Maxwell investigations/prosecutions/custodial matters;
- flight and travel records;
- individuals named in connection with criminal activity, settlements or investigations;
- entities with known or alleged ties to trafficking or financial networks;
- immunity deals and non-prosecution agreements;
- internal DOJ decisions to charge, not charge, investigate or decline to investigate;
- destruction, deletion, alteration, misplacement or concealment of records;
- detention/death records.

It instructs reviewers to tag all FBI FD-302s and to use a Notes field to identify government officials and politically exposed persons named or referenced in released material. The Notes field is not to be used for general comments. It also distinguishes responsive, non-responsive, duplicate, error and foreign-language documents.

### 9.1 The protocol creates a new official index of officials/PEPs

The protocol's instruction to note government officials and politically exposed persons named in released materials may generate a useful disclosure-compliance index. That index must be interpreted contextually: being named or referenced does not mean the person is accused, implicated or a subject of an investigation.

Obtain the final Notes-field export, reviewer guidance, quality-assurance checks and the final list of named officials/PEPs. Cross-check each entry against the exact document and surrounding context.

### 9.2 The protocol's privilege instructions need a post-Act-II check

The January 2026 protocol discusses deliberative-process, work-product and attorney-client privilege as possible redaction bases. The Epstein Files Transparency Act II was enacted on 17 December 2026 and amended the original EFTA's disclosure rules, including the treatment of common-law privileges.

The January protocol predates that amendment. It must not be assumed to govern current post-enactment review unchanged. Obtain any revised DOJ review protocol, legal guidance and redaction decision log issued after 17 December 2026, and determine how the January privilege instructions were reconciled with the amended statute.

### 9.3 The protocol itself has privacy and quality-control safeguards

It directs reviewers to check images and spreadsheets manually because automated highlighting does not work for those formats, and to consider whether names of family members or associates could reveal a victim's identity. This is important context for the 2025 victim/family lists and for the later public-release quality-control problems.

---

## 10. Parts 15–16 — later release-quality and privacy-control leads

Part 16 includes a 2026 email stating that FBI staff had sent DOJ a spreadsheet of **75 documents believed to require takedown**. DOJ was to remove the documents identified as containing FBI personnel names and PII; the FBI was still awaiting direction on documents considered nonresponsive but not containing FBI personnel PII. This is an employee-privacy and release-quality issue, not evidence of Patel's personal action and not the same as victim-privacy exposure.

Part 15 also contains the 18 December 2025 Patel acknowledgment of the draft letter to Congress. Both records should be incorporated into the broader oversight chronology but kept separate from the March 2025 evidence-handling decisions.

**Needed:** obtain the 75-document spreadsheet under protected handling, identify the affected EFTA document IDs without reproducing personal data, recover the takedown/correction log, determine whether the nonresponsive documents were removed, and compare the QA controls to the EFTA public library.

---

## 11. Revised high-priority retrieval list

1. Native Epstein Videos.xlsx and Epstein Digital Evidence.xlsx from the March 11 response.
2. March 10–11 Director's Office tasking emails and all attachments, including exact 1B CART processing/restoration instructions.
3. Formal ODAG approval and scope conditions for 1B processing.
4. The March 23 Transparency Project Processing Guide and its version history.
5. Native combined victim/family redaction spreadsheet, under protected handling only.
6. March 22 case-by-case page-count and redaction-scope workbook.
7. The March 25 eight-item delivery manifests and the separate 16-entry FD-597 receipt crosswalk.
8. The 24 March Sentinel discrepancy results and serial-level disposition.
9. 1B53 camera map, system logs, outages and retention/overwrite records.
10. Final July 3–5 joint statement, photo release and hosting/link decision records.
11. Final 19 December 2025 congressional letter and Patel's exact edits/approval chain.
12. FileTree index, Everlaw ingestion logs and hashes for the two 1A media hard drives.
13. The 1B item-count response requested in December 2025.
14. Final EFTA first-level review Notes-field export listing officials/PEPs, with context and no assumption of wrongdoing.
15. Post-17 December 2026 DOJ protocol and privilege/redaction guidance.
16. Part 16 PII correction/takedown records.

## Conclusion

Parts 12–16 add important missing layers to the Patel investigation. They show the March 2025 project moved from broad evidence transfer and limited DOJ-facing redaction toward a more defined 50D/31E public-redaction process; that the victim-identification list was a protected privacy tool including family members; that Patel received the 1B136/MCC video summary and later acknowledged a congressional letter; and that DOJ continued to ingest large FBI media sets into Everlaw while still asking for a 1B item count.

The key caution is to keep distinct: six-case evidence delivery, two-case redaction processing, 1B technical restoration, substantive review, 1A media ingestion, 1D/ELSUR review and final public release. The newly located workbooks, processing guide, 1B count, FileTree index and updated post-Act-II review protocol are the records most likely to resolve the remaining discrepancies.


## 12. DOJ's Section 3 report formally lists Patel — but the list is not an allegation index

The DOJ's **14 February 2026 Section 3 Report to Congress** (publicly posted and later noticed in the Federal Register on 27 August 2026) includes a six-page list of government officials and politically exposed persons named or referenced in the released materials.

The list includes **Kash Patel**. The Department expressly explains that inclusion means only that a person's name appears at least once in the released materials. Contexts vary: some had extensive direct email contact with Epstein or Maxwell; others appear only in a portion of a document, including press reporting that is facially unrelated. The report also says omissions may result from the volume and speed of review, and that law-enforcement-sensitive names are not included.

**Interpretation limit:** Patel's appearance on this statutory list is not evidence that he was a subject, suspect, associate or person accused of wrongdoing. It is an official index of named/referenced officials and PEPs, not a suspect list. The list provides no document-by-document context.

Primary sources:
- [DOJ Section 3 Report to Congress, 14 February 2026](https://www.justice.gov/opa/media/1434856/dl?inline=)
- [Federal Register Notice 2026-17533, 27 August 2026](https://www.govinfo.gov/content/pkg/FR-2026-08-27/html/2026-17533.htm)

### 12.1 The report also documents common-law privilege withholding

The February 2026 DOJ letter stated that approximately **200,000 pages** had been redacted or withheld under deliberative-process, work-product and attorney-client privileges. The Section 3 report repeats the Department's common-law privilege rationale.

EFTA II was enacted on 17 December 2026 and expressly prohibits common-law privilege as a ground to withhold, delay or redact covered records, except where the statute itself permits withholding. The February 2026 protocol and Section 3 report therefore require a post-enactment review: identify the 200,000-page universe, determine which pages are now releasable, and obtain DOJ's revised protocol or litigation position.

This is not proof the Department has failed to comply with EFTA II as of 19 December; it is a newly created statutory review obligation and a high-value records request.
