# July 18, 2025 FBI New York MCC video summary — continuous USAFx copy, OIG custody and public-release quality control

**Updated:** 19 December 2026  
**Primary record:** EFTA00163706–EFTA00163707, FBI New York email, 18 July 2025.  
**Scope:** The custody and processing path of MCC surveillance video from the original FBI upload through OIG/SDNY copies, OIG's return of evidence, the USAFx copy, and the later public-release derivative.

**Evidence labels:** FACT = released email statement; ATTRIBUTED ASSESSMENT = sender's account of another unit's work; OPEN = missing source media, hash or custody record. No claim is made here about the identity of any person in footage.

## Executive findings

1. On 18 July 2025, FBI New York sent the Director's Office a summary of the MCC video. The header identifies the recipient as the FBI Director's Office (“DO”), but the named recipient is redacted. This establishes transmission to the office, not proof Director Patel personally read it.
2. The email says the original video extracted from the MCC DVR systems was uploaded by FBIHQ OTD to the FBI's OPWAN “UK” system, where the case team could view but not download it. The sender says that original upload had no missing minutes.
3. DOJ OIG requested a copy because it could not access the FBI software. OTD produced a hard-drive copy and gave it to OIG and SDNY around late 2019 or early 2020. FBI New York says it did not request that copy back and OIG did not return it at that time.
4. FBI New York says it closed its investigation in May 2022; after OIG closed its investigation following its June 2023 report to Congress, OIG returned evidence to FBI New York. The July 2025 email says all Epstein evidence was then at WFO Evidence Control under an HQ request earlier that year.
5. The second page says OIG's case agent later uploaded a video to a folder in USAFx. FBI New York downloaded it and the sender says it showed no missing minutes on the night Epstein died.
6. The same email says FBI New York did not know the video was being prepared for public release, was not given an opportunity to quality-control it, and had not requested OTD to strip metadata before release. The sender attributes small gaps in the public version to enhancement/reformatting over the preceding five years, while deferring to OTD for the technical explanation.
7. The OIG case agent reportedly did not know whether the old derivative hard drive still existed or who possessed it. The email says hard drives are often erased and reused after a case closes. That is an attributed explanation, not proof this particular drive was erased.
8. The available record does not include the UK master file, the OIG/SDNY hard-drive copy, the USAFx source, the FBI New York download, the OTD public-release master, their hashes, or an exact camera/channel/time-range crosswalk. Therefore the continuous USAFx version and the public version have not been independently byte- or frame-matched.

---

## 1. What the July 18 email says

**Primary DOJ release:** [EFTA00163706 PDF](https://www.justice.gov/epstein/files/DataSet%209/EFTA00163706.pdf)

**Readable two-page transcription:**
- [EFTA00163706, page 1](https://files.zerolog.ch/documents/efta00163706/pages/1)
- [EFTA00163707, page 2](https://files.zerolog.ch/documents/efta00163706/pages/2)
- [Document overview and original SHA-256 shown by the mirror](https://files.zerolog.ch/documents/efta00163706)

The email was sent on 18 July 2025 at 11:38:57 UTC, subject “Re: NYO Summary of Epstein BOP Video”, to the FBI Director's Office with FBI New York and OTD copied. The sender is identified only as FBI New York in the released header.

### 1.1 Original FBI “UK” upload

The sender says:
- MCC DVR systems were seized in August 2019;
- OTD uploaded extracted video to a system within OPWAN called “UK”;
- the case team could review the video but could not download it;
- the original upload had no missing minutes.

This is the sender's description of the source system and original upload. The native file, ingest manifest, camera-channel map and integrity hashes are not attached.

### 1.2 OIG and SDNY copies

The sender says OIG requested a copy because it did not have access to the FBI software. The download was requested through OTD and placed on a hard drive delivered to OIG and SDNY around late 2019 or early 2020.

The sender says FBI New York did not ask for the copy back and OIG did not return it at that time. The same email later says that, after OIG closed its investigation following its June 2023 report to Congress, OIG returned evidence to FBI New York.

These are two different stages:
1. the original OIG/SDNY copy was not returned while OIG's investigation remained open; and
2. after OIG closed, the email says evidence was returned to FBI New York.

The item-level transfer receipt, drive serial, hash and return inventory are not included.

### 1.3 Current WFO custody statement

The email states that all Epstein evidence was located at WFO Evidence Control under an HQ request earlier in 2025. This is a broad institutional assertion. It must be tested against:
- the 90A item register;
- the 1B53/1B55/1B60 source and derivative chain;
- the separate 1B136/1B144/1B145/1B146 processing records;
- any evidence retained by OIG, SDNY, BOP or another custodian.

It does not prove that every source copy, derivative copy or backup was present at WFO.

---

## 2. The USAFx continuous copy

The second page says that after the news reported missing minutes, FBI New York's case agent spoke with the OIG case agent. OIG's agent uploaded a video to a USAFx folder. FBI New York downloaded it, and the sender says it showed no missing minutes on the night Epstein died.

This is the most important new source lead in the email.

### What is established

- A video was uploaded by an OIG case agent to a USAFx folder after the missing-minutes issue arose.
- FBI New York downloaded a copy.
- The sender reports that the downloaded copy showed no missing minutes during the relevant night.

### What is not established

- Whether the USAFx file is byte-identical to the original UK upload.
- Whether it contains the same camera channel(s), date range and time span as the public release.
- Whether it is the same copy originally provided to OIG/SDNY in 2019–2020.
- Whether the OIG upload was sourced from its old hard drive, a preserved network share, a later export or another source.
- Whether any timecode gaps exist in the underlying camera stream versus only in the public derivative.
- Whether the public derivative's gaps were introduced by export, reformatting, enhancement, segmentation or some other processing step.

No one should describe the USAFx file as “the original” until its provenance and hashes are established.

---

## 3. Public-release quality-control problem

The email states that FBI New York was unaware the video was being prepared for public release and was not given an opportunity to quality-control the video. It also says New York had not requested OTD to strip metadata before release.

The sender attributes the small missing-minute gaps to enhancement and reformatting processes used to make the video viewable on different platforms over five years. The sender defers to OTD for the technical details.

This is evidence of an internal quality-control and coordination gap. It is not evidence that someone intentionally removed footage. The actual transformation history is needed.

### Required OTD records

1. Original export from the UK system, with source ID and hashes.
2. Every intermediate export or conversion used from 2019 to 2025.
3. Enhancement/reformatting scripts, software names and versions.
4. File segmentation and transcoding logs.
5. Frame-count and timestamp comparison for each version.
6. Metadata-removal instruction, decision and audit record.
7. Final public-release files, hashes and release manifest.
8. The technical explanation promised by OTD in a separate response.

---

## 4. Crosswalk with the 90A 1B53, 1B55 and 1B60 records

This email must be read alongside the 90A death-investigation evidence records:
- **90A-NY-3151227 / 1B53:** 8.08 TB of MCC footage from 147 cameras, reviewed by 15 April 2025; the FBI summary says the SHU cameras were not active at the relevant time.
- **90A-NY-3151227 / 1B55:** approximately 8 TB, not yet processed in the 19 March 2025 email; the later review summary does not state its final status.
- **90A-NY-3151227 / 1B60:** two LTO-6 tapes holding the archive of MCC video images and work product under CART Submission ID 112048. EFTA00132207 says destruction was authorized after AUSA concurrence in August 2024, but does not prove destruction was carried out.
- **90A 1A99 / serial 205:** 31 May 2024 submission of CART derivative evidence NYC033797, with admin documents for submission ID 112048.
- **90A 1A100 / serial 207:** 25 June 2024 FD-1004 chain-of-custody record for 1B60.

These records make the following question unavoidable: how does the continuous USAFx copy relate to 1B53, 1B55, the 1B60 LTO archive and CART derivative NYC033797? The available descriptions do not establish that they are the same content or copies of the same source.

### Separate OIG transfers

The 90A case also records evidence transferred to OIG in 2022 and later OIG-to-agency evidence transfers. Those transfer lists must be compared item by item; a general statement that “evidence was returned” does not establish which drive, tape or derivative was returned.

### Highest-value missing custody records

1. 1B53/1B55/1B60 full item descriptions and barcode/serial numbers.
2. CART Submission ID 112048 manifest and hashes.
3. 1A99 and 1A100 native attachments, including FD-1004 chain-of-custody form.
4. 1B60 destruction certificate or proof of retained duplicate.
5. OIG-to-FBI and FBI-to-OIG item-level transfer receipts.
6. OIG USAFx upload log and FBI download log.
7. Any OIG-held copy that was not returned, and its current custodian.
8. July 18 2025 CD-R “Footage from MCC DVR” transfer EFTA00141684, with hash and contents compared to USAFx and public-release files.

---

## 5. What Patel's involvement can and cannot be said to be

The July 18 email was addressed to the FBI Director's Office. That is relevant to the Director's oversight chain because it documents:
- New York's account of the missing-minute issue;
- the existence of a continuous USAFx version;
- New York's lack of notice and quality-control opportunity for the public release;
- the OTD processing responsibility;
- the broad WFO evidence-custody statement.

The released header does not identify Patel as the named recipient, and there is no reply from him in this two-page email. Therefore it establishes that the Director's Office was sent the summary, not that Patel personally read it or made a decision based on it.

### Questions for the Director's Office and OTD

1. Who in the Director's Office received EFTA00163706–00163707, and was Patel briefed?
2. Did Patel receive the continuous USAFx version or a summary of its existence?
3. Who decided to publish the OTD-prepared video without NYO quality-control?
4. Why was the NYO team not told the video was being prepared for public release?
5. What exact metadata was retained in the public version, and why was it not stripped?
6. Which conversion or enhancement step introduced each missing-minute gap?
7. Did OTD compare the public version to the original UK upload or the USAFx continuous copy?
8. What source video did OIG upload to USAFx, and what chain of custody supports it?
9. Where is the OIG/SDNY hard-drive copy, and was it erased or reused?
10. What item-level evidence was returned to FBI New York after OIG closed its investigation?
11. Does the 90A 1B60 destruction authorization relate to any source/derivative now represented by the USAFx file?
12. What was the relationship between 1B53/1B55 and the public-release clips?

## Conclusion

EFTA00163706–00163707 materially changes the video-provenance investigation. The FBI New York account says the original UK upload had no missing minutes, and that a later USAFx copy downloaded by New York also showed no missing minutes. It says the public-release derivative was prepared by OTD without NYO quality control and that the OIG hard-drive copy's current status was unknown to the OIG case agent.

The evidence does not establish deliberate deletion or alteration. It establishes a verifiable technical question: which source file was used for public release, what transformations occurred, and why the version sent to the public had gaps when other agency-held versions were reported as continuous?

The next step is to obtain and hash the UK, OIG/SDNY, USAFx, WFO and public-release copies, then compare their frame counts, timestamps, metadata and camera channels. Until that comparison is done, the missing-minute explanation remains an attributed technical account rather than a verified reconstruction.


## 4.1 Additional OIG custody transfers and the 1B60 chain

The 90A evidence report EFTA01730634, page 84, records:
- 1A99 / serial 205, acquired 31 May 2024: “Submission of CART Derivative Evidence NYC033797”, summary “NY-3151227 SID 112048 Admin Documents”;
- 1A100 / serial 207, acquired 25 June 2024: FD-1004 “Chain of Custody of 1B60”.

EFTA00132207 describes 1B60 as two LTO-6 tapes containing the archive of MCC video images and work product under CART Submission ID 112048, described as the master copy. It records AUSA concurrence in August 2024 and authorization to destroy. The actual FD-1004 and destruction certificate are still required.

Two separate OIG disposition records add custody layers:
- **EFTA00035798, 17 October 2024:** OIG evidence disposition to FBI, including 18 drives described as holding DVR1 system-clone data, alongside other clone folders/material.
- **EFTA00141682–00141683, 19 December 2024:** OIG evidence disposition to BOP investigative staff, listing MCC NiceVision hard drives and related prison records. This is a separate transfer; do not assume these are the same 18 drives as the October FBI transfer.
- **EFTA00141684, 18 July 2025:** OIG CD-R transfer to FBI, labelled “Footage from MCC DVR”. The file hash and exact content have not been matched to the USAFx file or the public video.

These records show multiple custodians and multiple classes of copies: original DVR hardware, cloned drives, CART derivative archives, LTO master copies, OIG/SDNY hard-drive copies, USAFx uploads, and a CD-R transfer. The 18-drive counts in different transfer memoranda are not automatically the same physical drives.

### Custody reconciliation table

| Date | From → to | Described material | Missing proof |
|---|---|---|---|
| 2019/2020 | FBI/OTD → OIG and SDNY | Hard-drive copy of extracted MCC video | Drive serial, hash, camera channels, time range |
| June 2023 onward | OIG → FBI New York | Evidence returned after OIG investigation closed | Item-level receipt and return manifest |
| 31 May / 25 June 2024 | FBI CART / evidence control | CART derivative NYC033797; FD-1004 chain for 1B60 | Full submission manifest and signed custody form |
| 26 Aug 2024 | AUSA concurrence | Authorization to destroy 1B60 | Actual destruction certificate and retained-copy proof |
| 17 Oct 2024 | OIG → FBI | 18 drives described as DVR1 clone data | Drive serials, hashes and destination receipt |
| 19 Dec 2024 | OIG → BOP | 18 NiceVision drives plus records | Drive serials and relationship to original DVR hardware |
| 2025 | OIG → USAFx → FBI NY | Continuous video uploaded/downloaded after missing-minutes issue | USAFx audit log, source hash and exact footage period |
| 18 July 2025 | OIG → FBI | CD-R “Footage from MCC DVR” | CD-R hash and contents |
| July 2025 | OTD → public | Raw/enhanced public video derivative | Master, conversion log and frame/timecode comparison |

### Distinguish the July 2025 and December 2025 public video releases

The July 18 email concerns the public video release that triggered the “missing minutes” discussion and the NYO/OTD quality-control exchange. It should not automatically be equated with the separate December 2025 publication of hundreds of one-hour MCC clips. The July raw/enhanced video, December clip library, 1B53 147-camera dataset, 1B60 CART archive and USAFx continuous file each need their own source identifier and hash.

---

## 4.2 1B60 destruction versus July 2025 “all evidence at WFO” statement

EFTA00132207 says destruction of 1B60 was authorized after AUSA concurrence. EFTA00163706–00163707 later says all Epstein evidence was at WFO Evidence Control after OIG returned evidence to FBI New York. The two statements do not prove a contradiction because:
- the 1B60 destruction authorization may not have been carried out;
- the later WFO statement may describe only retained evidence;
- 1B60 may have been a duplicate/master copy while other source copies remained;
- the 2025 email does not list individual item numbers.

The only way to resolve this is the signed destruction certificate, 1B60 evidence-room movement history, CART 112048 manifest, and WFO inventory as of the 2025 HQ transfer.


### Additional source links and HQ centralization directive

Primary DOJ links for the transfer records:
- [EFTA00035798 — 17 October 2024 OIG-to-FBI evidence disposition](https://www.justice.gov/epstein/files/DataSet%208/EFTA00035798.pdf)
- [EFTA00141682 — 19 December 2024 OIG-to-BOP evidence disposition](https://www.justice.gov/epstein/files/DataSet%209/EFTA00141682.pdf)
- [EFTA00141684 — 18 July 2025 OIG CD-R transfer](https://www.justice.gov/epstein/files/DataSet%209/EFTA00141684.pdf)
- [EFTA00132207 — 1B60 destruction-authorization note](https://www.justice.gov/epstein/files/DataSet%209/EFTA00132207.pdf)

The July 18 email also refers to an HQ request earlier in 2025 that placed all Epstein evidence at WFO Evidence Control. The request itself is not identified in the email. Obtain the original HQ directive, issuer, recipients, date, item scope, WFO intake inventory and item-level chain-of-custody receipts. This is the missing authority record behind the broad WFO custody statement.
