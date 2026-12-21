# Alexander Acosta — Source Verification Register

**Branch:** `investigation/alexander-acosta-dossier-2026-12-21`  
**Updated:** 2026-12-21  
**Purpose:** Track exact source IDs, source types, current verification state, and the next retrieval action. This register is intentionally conservative: a reference in a research note is not equivalent to an opened original.

## Status definitions

- **VERIFIED-PRIMARY:** original or official primary document opened and text reviewed.
- **VERIFIED-COURT:** court-filed copy or published judicial opinion opened and relevant passage reviewed.
- **VERIFIED-SECONDARY:** reputable reporting opened; use as a lead, not as a substitute for the underlying record.
- **IDENTIFIED-NOT-OPENED:** exact source ID / document identified, but original not yet retrieved and reviewed.
- **ATTRIBUTED-ONLY:** claim appears in an author's memo, witness statement, or advocacy filing; attribute to that author.
- **OPEN:** material question unresolved.

## Verified source index

| ID / citation | Date | Type | Verified content | Status |
|---|---|---|---|---|
| NPA, Cornell copy | 24 Sep 2007 | Primary agreement copy | Authority clause; federal offenses under consideration; sentence structure; evidence preservation; co-conspirator language | VERIFIED-PRIMARY |
| EFTA00213453 | 23 Sep 2007 | Email-chain record | 79-page late-stage correspondence chain; version and negotiation history | IDENTIFIED-NOT-OPENED in full |
| EFTA00013494 | 6 Sep 2007 | Email | Acosta copied on email saying a federal §371 plea route had been considered and “nixed” | VERIFIED-PRIMARY |
| EFTA00013499 | 12 Oct 2007 | Email chain | Acosta was copied on addendum drafting; email says sender had just spoken with Alex and revised paragraph 1 | VERIFIED-PRIMARY |
| EFTA00214796 | 30 Nov 2007 | Email chain | Acosta forwarded a “placeholder” letter to defense counsel; not proof that all victim letters were mailed | VERIFIED-PRIMARY |
| EFTA00023059 / EFTA00011475 | Nov 2020 | OPR executive summary | 14-page summary of OPR conclusions; not the full report | VERIFIED-PRIMARY (summary only) |
| Document 293-1, DOJ-OGR-000043xx–000046xx | 25 May 2021 | Full OPR report filed in federal court | 346-page report; reviewed relevant findings, computer evidence, victim-notification history, email gap and methodology | VERIFIED-COURT |
| EFTA00013833 | 3 Nov 2008 | Email | Bar counsel could not advise on federal victim-notification duties; sender planned to wait for related inquiry before sending final letters | VERIFIED-PRIMARY |
| EFTA00014011 | 4 Nov 2008 | Florida Bar letter | Bar declined past-conduct/federal-law opinion; offered limited general rules and recommended represented victims be contacted through counsel | VERIFIED-PRIMARY |
| EFTA00098414 | 21 Feb 2019 | District-court opinion | Marra district-court CVRA findings | VERIFIED-COURT |
| *In re Wild*, 994 F.3d 1244 | 15 Apr 2021 | Published en banc appellate opinion | CVRA rights do not attach before federal criminal proceedings are initiated | VERIFIED-COURT |
| *United States v. Maxwell*, 118 F.4th 256 | 17 Sep 2024 | Published appellate opinion | Epstein NPA did not bind USAO-SDNY | VERIFIED-COURT |
| EFTA01201657 | 28 Oct 2014 | Epstein-authored draft memo | Epstein's own characterization of Villafaña's financial-crimes investigation and citations to privilege-log folders / bank subpoenas | ATTRIBUTED-ONLY |
| Bloomberg / Rep. Garcia office | 31 Oct 2025 | News report and congressional republication | 18-month money-laundering investigation reported from 18,000 Yahoo emails and source familiar with matter; Acosta counsel response | VERIFIED-SECONDARY |
| House Acosta transcript | 19 Sep 2025 | Congressional interview transcript | Acosta's later sworn account | IDENTIFIED; obtain full transcript file and hash |
| *The Price of Non-Prosecution* | 12 May 2026 | Democratic staff report | 15-page report on Epstein's post-2008 international trafficking network and NPA's consequences | VERIFIED-SECONDARY / official staff report |
| House Oversight majority staff report | 10 Nov 2026 | Congressional staff report | Majority assessment and recommendations | VERIFIED-SECONDARY / official staff report |

## High-priority source IDs not yet opened

| Source ID | Expected subject | Current state | Next action |
|---|---|---|---|
| EFTA00215311 | 13 Sep 2007 misdemeanor-statute email | IDENTIFIED-NOT-OPENED | Retrieve DOJ PDF and entire thread; compare with EFTA00074029 / court quotation |
| EFTA00014065 | 17 Sep 2008 sealing/public-records thread | IDENTIFIED-NOT-OPENED | Retrieve DOJ PDF, inspect both page images and full chain |
| EFTA00014009 / EFTA00014014 | Florida Bar inquiry and follow-up | IDENTIFIED-NOT-OPENED | Retrieve originals and attachments |
| DOJ-OGR-00023190 | Formal recusal approval | IDENTIFIED-NOT-OPENED | Retrieve original approval record and associated correspondence |
| Second Addendum, Nov–Dec 2008 | Post-breach conditions / authority | IDENTIFIED-NOT-OPENED | Retrieve original execution copy, signatures and dates |
| EFTA00215289 | Early state-plea draft | IDENTIFIED-NOT-OPENED | Retrieve and compare with all later drafts and final copy |
| EFTA00213487–00213494 | NPA version / signing chain | IDENTIFIED-NOT-OPENED in full | Retrieve attachment originals and metadata |
| EFTA00040577 / EFTA01648170 | Computer evidence context (as identified in broader archive) | OPEN | Do not assume relevant to Acosta without crosswalk |
| EFTA00023059 / EFTA00011475 | OPR report copies | VERIFIED summary only | Preserve full Document 293-1 separately |

## Claims requiring source-level reconciliation

1. **34 / 6 / 31 / 32 counts:** never collapse these categories. Protect identities; reconcile by stable anonymous serial.
2. **30 Nov / 7 Dec 2007 letters:** distinguish the placeholder letter to counsel, Acosta's December 7 deadline, FBI form letters, and July 2008 §2255 notices.
3. **Computer evidence:** distinguish Villafaña's pursuit, supervisors' postponement decisions, Acosta's knowledge/notice from NPA wording, and the later failure to pursue the evidence.
4. **Financial investigation:** distinguish existence and scope of financial subpoenas, Villafaña's investigative role, Acosta's receipt/knowledge, and the decision to stop.
5. **Email gap:** distinguish missing inbox, preserved sent mail, 11,248 recovered messages, and OPR's conclusion about technical error.
6. **Recusal / Second Addendum:** verify approval date, effective date, execution date, authority, and who signed.
7. **Menchel / Reinhart:** identify exact conflicts, disclosure, dates and decisions affected; association is not proof of improper influence.
8. **Intelligence claim:** maintain as disputed hearsay unless independently corroborated.
9. **CVRA:** preserve the 2019 district-court findings and the 2021 en banc appellate holding as separate procedural events.
10. **Co-conspirator clause:** territorial scope was adjudicated in *Maxwell*; do not imply the clause was the sole reason Maxwell was prosecuted.

## Hashing and preservation

No original DOJ PDF has been downloaded into the repository or hashed as part of this web-based verification pass. The next archival operation should:
1. download each official DOJ PDF from its exact source URL;
2. preserve the untouched bytes under a stable `sources/DOJ_EFTA/<dataset>/` path;
3. calculate SHA-256 locally;
4. record byte length, retrieval timestamp, official URL, EFTA ID, and any duplicate relationships;
5. compare OCR/text extraction with page images for signatures, handwriting, redactions, and attachment boundaries;
6. never overwrite an earlier version or substitute a mirror for the official source without recording that fact.
